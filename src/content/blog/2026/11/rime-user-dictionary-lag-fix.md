---
title: 'Rime 输入法词汇不跟手解决方案'
description: 'Rime 选词后用户词不立即生效、需按 Esc 才出现的原因与 lua 补丁解决方案。'
pubDate: '2026-11-06'
updatedDate: '2026-12-03'
tags: ['Rime']
---

> 本文记录 Rime 输入法（雾凇拼音 / 白霜拼音）词汇不跟手的解决流程。

## 1. 问题现象

在 Rime 中选定一个词（例如「你好」）后，**立刻**再次输入同样的编码：

- 候选项没有立即带上 `*`（用户词标记）；
- 也没有立即靠前，感觉「没有记忆」；
- 但按一下 **Esc**（或切换窗口）之后，`*` 就出现了，调频也生效了。

> `*` 是「用户词标记」、`∞` 是「整句联想标记」，由 `lua_filter@*user_dict_mark` 提供
> （移植自白霜的 `lua/is_in_user_dict.lua`）。白霜默认挂载该过滤器，雾凇默认不挂载；
> 另外两份同名 `is_in_user_dict.lua` 实现并不同（雾凇版靠开关、且没有 `∞`），
> 所以本配置包改用单独命名的 `user_dict_mark.lua`。本文的配置包已包含该过滤器。

## 2. 根因

并非输入法没有记忆，而是**用户词典的 LevelDB 事务提交延迟**。

Rime 把用户词写进一个事务里，默认要等到：

- 下一次事务切换；
- 会话结束；
- 按下未被处理的按键（例如 Esc）。

才真正提交。提交之前，下一次查词看不到刚写入的词条，所以表现为「不跟手」。

## 3. 解决方案

做法是**每次上屏后，立即提交用户词典事务**。

关键在 `Memory::OnCommit`：

1. `Memory` 在构造时就注册了 `commit_notifier`，上屏时回调 `OnCommit`；
2. `OnCommit` 开头是 `StartSession()`，它内部走 `UserDictionary::NewTransaction()`：当前有事务就先 `CommitTransaction()` 提交掉，再 `BeginTransaction()` 开新事务；
3. 之后才写入本次词条。所以主方案自己写完就结束了，这次写入要等下一次 `StartSession()` 或 `FinishSession()` 才落盘，下一个按键仍在旧事务里找词；
4. 我们额外创建一个 `Memory` 实例：
   - 它和主方案共享同一个 `UserDictionary` 与底层 LevelDB（`UserDictionaryComponent::db_pool_` 按词典名共享 `Db`，`UserDictionary` 的 `pending_`/`cache_` 也按 `Db` 共享）；
   - 它**没有设置 `memorize` 回调**，所以 `LuaMemory::Memorize()` 直接返回 `false`，**不会重复写用户词**；
   - 但它的 `OnCommit` 一样会先执行 `StartSession()`，把当前事务提交掉——主方案刚写入的词条就在这一次提交里落盘；
5. 两个 `Memory` 的回调都挂在 `commit_notifier` 上，我们那个比主方案晚构造，回调也就排在后面，顺序正好够用。代码里 group 1 的 `finish_session()` 属于冗余保险：它确实也能提交，但提交在第 4 步已经完成了。

由此有个推论：只要有别的插件也建了一个 `Memory`，这个「立即提交」就已经生效。比如[用户词简拼教程](https://furukawanagisadesi.github.io/blog/2026/11/rime-user-shortcut-guide/)里的 `user_shortcut.lua` 就会建一个，两个补丁同时挂着时 `commit_userdb` 是重复保险；只有不启用简拼时，才必须靠它。

最终效果：选完词后，下一次输入无需按 Esc 就能看到 `*`。至于是否**排到前面**，取决于排序策略——本配置包用 `user_phrase_order` 按累计次数排序（默认 `min_count: 2`，选满 2 次才置顶）。

## 4. 改动清单

共两处：新增一个 lua 翻译器，再挂到方案里。合起来就是上文说的「配置包」。

### 4.1 新增 `lua/commit_userdb.lua`

路径：

- Windows：`%APPDATA%\Rime\lua\commit_userdb.lua`
- Linux（iBus）：`~/.config/ibus/rime/lua/commit_userdb.lua`
- Linux（Fcitx5）：`~/.local/share/fcitx5/rime/lua/commit_userdb.lua`

```lua
-- 路线一：上屏后立即提交用户词典事务
--
-- 原理（对照 librime 源码核对过）：
--   Rime 的用户词写在 LevelDB 事务里。主方案的 Memory::OnCommit 只做两件事：
--   StartSession()（先提交上一个事务、再开新事务）和写入本次词条；本次写入
--   要等下一次 StartSession/FinishSession 才落盘，所以刚选完的词下一次输入
--   还看不到。
--
--   关键在于：Memory 构造时就会注册 commit_notifier → OnCommit，而 OnCommit
--   开头的 StartSession() 会提交上一个事务；UserDictionary 的 pending_/cache_
--   又是按 Db 共享的（librime user_dictionary.cc 的 cache_state_）。所以只要
--   再建一个 Memory（本文件或 user_shortcut.lua 建的都算），它的 OnCommit
--   就会顺带把主方案刚写入的词条提交——这才是"立即提交"的真正来源。
--   下面 group 1 里的 finish_session() 只是再补一刀，属于冗余保险。
--
--   这个 Memory 没有设置 memorize 回调，因此不会重复写用户词。

local M = {}

function M.init(env)
    -- 第三个参数 "translator" 对应方案里的 translator/user_dict 配置。
    -- 包 pcall：引擎版本差异导致 Memory 构造失败时，只让本插件失效，
    -- 不要拖垮整个 translator 的初始化。
    local ok, memory = pcall(function()
        return Memory(env.engine, env.engine.schema, "translator")
    end)
    if not ok or not memory then
        return
    end
    env.commit_memory = memory

    -- group 1：在所有默认 group 0 的 commit 回调之后执行，
    -- 保证主方案 Memory::OnCommit 已经写完本次词条。
    pcall(function()
        env.conn = env.engine.context.commit_notifier:connect(function(ctx)
            if env.commit_memory then
                pcall(function()
                    env.commit_memory:finish_session()
                end)
            end
        end, 1)
    end)
end

function M.func(input, seg, env)
    -- 本翻译器不产出候选，只借用 init 里的 Memory 提交事务
end

function M.fini(env)
    if env.conn then
        pcall(function()
            env.conn:disconnect()
        end)
        env.conn = nil
    end
    env.commit_memory = nil
end

return M
```

### 4.2 修改方案补丁 `rime_ice.custom.yaml`

> 白霜拼音对应 `rime_frost.custom.yaml`，雾凇拼音对应 `rime_ice.custom.yaml`，两者写法完全相同。

在 `patch:` 下追加（放在文件末尾即可）：

```yml
# 上屏后立即提交用户词典事务
'engine/translators/@after last': lua_translator@*commit_userdb
```

> **注意**：同一个 YAML 键在一个文件里只能出现一次。要是你的补丁已经用 `@after last` 挂了别的组件，再写一条会把前一条覆盖掉而不是追加，这种情况改用列表追加：

```yml
'engine/translators/+':
  - lua_translator@*commit_userdb
```

完整文件示例：

```yml
patch:
  # 上屏后立即提交用户词典事务
  'engine/translators/@after last': lua_translator@*commit_userdb
```

## 5. 部署

在输入法状态栏或托盘中点击「重新部署」即可；Windows Weasel 也可直接运行：

```bash
& "C:\Program Files\Rime\weasel-0.17.4\WeaselDeployer.exe" /deploy
```

**注意**：这次改的是 Lua 文件，只部署不重启没用。librime-lua 在服务进程启动时 `require` 一次并缓存模块，必须重启输入法服务：

```bash
Stop-Process -Name WeaselServer -Force
Start-Process "C:\Program Files\Rime\weasel-0.17.4\WeaselServer.exe"
```

Linux 对应先 `pkill -x ibus-engine-rime` 再 `ibus engine rime`。

## 6. 验收

1. 选一个**用户词典里没有的新词**并上屏；
2. **不要按 Esc**；
3. 立刻再输入同一个编码；
4. 预期：候选项**立即出现**并带 `*`（说明事务已提交，不用等 Esc）；
5. 若配置了 `user_phrase_order/min_count: 2`（本包默认），置顶要选第 2 次才生效——只选 1 次时「立即出现」即算通过，「没靠前」不算失败。

想判断这个补丁还有没有用，可以临时把 `@after last` 那一行注释掉、部署后再测一次：如果照样立刻跟手，说明别处已经有第二个 `Memory` 在做同样的提交（最常见的就是简拼插件）。

## 7. 代价与回滚

事务被提前提交，代价是下面三项：

| 项目 | 说明 |
| --- | --- |
| 退格撤销学习 | 事务已提交，上屏后立刻按退格不会再撤销这次学习 |
| 删除词条 | 两个 `Memory` 都响应删除事件，可能把词条计数扣两次 |
| 启动开销 | 多构造一个 `Memory`，会多打开一次词典与用户词典 |

回滚：删掉 `lua/commit_userdb.lua`，删掉补丁里下面这行，再按 §5 重新部署（改过 Lua 的还要重启一次服务）。

```yml
'engine/translators/@after last': lua_translator@*commit_userdb
```

## 8. 延伸：用户词的简拼输入

上面的补丁只解决「上屏后立即可见」，不解决「简拼能不能查到用户词」。

`wmgs` 敲不出刚上屏过的「我们公司」，跟事务提交无关：`script_translator` 是先用词库的 prism 切分音节，再拿切分结果去查用户词典；用户词典里的编码（`wo men gong si`）不在 prism 里，所以简拼根本走不到查用户词那一步。这是 librime 的原生限制，改 `algebra` 也绕不过去。

本配置包用单独的 `user_shortcut.lua` 插件补上这块：直接遍历用户词典、读上屏时记下的 `custom_code`，在 Lua 层做首字母匹配。它和本文的 `commit_userdb.lua` 互不依赖，可以同时启用；同时启用时，按 §3 的推论，`commit_userdb` 只是重复的那层保险。

实现原理、部署与验收见：[Rime 用户词简拼输入教程](https://furukawanagisadesi.github.io/blog/2026/11/rime-user-shortcut-guide/)。
