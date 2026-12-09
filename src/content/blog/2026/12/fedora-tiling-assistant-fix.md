---
title: 'Tiling Assistant 最大化窗口首次平铺失效的排查与修复'
description: 'GNOME Shell 51 下从最大化状态按 Super+← 第一次无反应，定位到同一帧内 unmaximize 与 move_resize 的时序竞态，并给出本地补丁与验证方法'
pubDate: '2026-12-09'
tags: ['GNOME', 'Linux']
---

窗口已经是最大化时，第一次按 `Super+←` 没有任何反应，再按一次才进左半屏。这个现象在 Tiling Assistant 56 + GNOME Shell 51 上稳定复现，上游当前版本未修复。本文记录定位过程、根因、补丁与验收方法。

## 1. 问题现象

| 项 | 值 |
| --- | --- |
| 系统 | Fedora 45 |
| 桌面 | GNOME Shell 51.1（mutter 51，Wayland 会话） |
| 扩展 | Tiling Assistant 56（`tiling-assistant@leleat-on-github`，Extensions 站安装） |
| 显示 | 单显示器 `3840x2160`，缩放 `1.5` |
| 扩展设置 | `enable-tiling-popup=false`、`window-gap=0`、键位全默认 |

复现步骤：

1. 把窗口平铺到左下角：`Super+KP_1`。
2. 最大化：`Super+↑`。
3. 按 `Super+←`。

实际：窗口保持最大化，什么都没发生，journal 里也没有 JS 异常；再按一次 `Super+←` 才进左半屏。期望：第一次就该进左半屏。

## 2. 三组对照实验

先做对照实验，把可能性一个个排掉，再动代码：

| 实验 | 操作 | 结果 |
| --- | --- | --- |
| A | 最大化后连按两次 `Super+←` | 第二次才平铺 |
| B | 最大化后按 `Super+KP_1` | 第一次就进左下角 |
| C | 最大化后先 `Super+↓` 还原，再 `Super+←` | 第一次就平铺 |

这几组实验说明：

1. 键位没被占用。同一条按键序列第二次生效，排除快捷键冲突、输入法拦截、小键盘 NumLock 之类的可能。
2. 动画无关。把 `enable-tile-animations` 与 `enable-untile-animations` 都关掉，行为不变。journal 里那串 `Error in size change accounting.` 是扩展配合动画做 hack 时 mutter 的抱怨，和这个问题无关。
3. 把「撤销最大化」和「移动窗口」拆到两个事件里就正常（实验 C），说明至少有一条路径是时序问题。

## 3. 根因

`Twm.tile()`（`src/extension/tilingWindowManager.js`）处理一次平铺时，在同一个函数调用里依次做三件事：

1. 窗口是最大化状态时，先 `window.unmaximize(<flags>)`；
2. `window.move_frame()` 加 `window.move_resize_frame()`，把窗口摆到目标矩形；
3. 半屏时补打 `window.set_maximize_flags(Meta.MaximizeFlags.VERTICAL)`。

这里其实有两条独立的毛病。

第一条在第 3 步：窗口刚从完全最大化撤销下来，`set_maximize_flags()` 会按撤销前保存的最大化矩形重建几何，把第 2 步刚提交的半屏尺寸盖回去，于是看起来什么都没发生。四分之一平铺为什么躲得过：它不满足「整屏高」或「整屏宽」的判断，第 3 步不执行，只剩纯几何路径（实验 B）。

第二条出在「已经处于半屏」的场景：最大化 → 左半屏 → 右半屏之后，窗口是垂直 semi-maximize（右半屏、满高），再按 `Super+←` 得先 `unmaximize(VERTICAL)` 再移动，这两步挤在同一帧里，`move_resize_frame()` 的几何就被丢掉，窗口停在原地。这一路与第 3 步无关，去掉标记也没用。

第一次按键没反应、第二次才正常（实验 A），是因为第二次时窗口已经不是最大化，第 1 步直接跳过。

> 半屏在 GNOME 46 之后是 mutter 的 semi-maximize（`set_maximize_flags`），不是「把窗口手动摆成半屏」。所以 `Super+↑` 与 `Super+KP_5` 不是同一个状态：`Super+↑` 之后按 `Super+←` 撞的是第一条，半屏之间来回切撞的是第二条。

## 4. 改代码前先踩的坑：扩展的 ESM 模块缓存

第一版补丁改完文件，跑一遍 `gnome-extensions disable` 再 `enable`，看着像生效了，其实没有。GNOME Shell 45 起扩展是 ESM 模块，加载只走一次 `import()`，见 `js/ui/extensionSystem.js`：

```javascript
extensionModule = await import(extensionJs.get_uri());

// Extensions can only be imported once, so add a property to avoid
// attempting to re-import an extension.
```

模块按 URI 缓存，禁用再启用不会重新读文件（同文件注释原话：`The extension is now cached and it's impossible to load a different version`）。由此有两条硬规则：

- 改扩展的 `.js` 必须重启会话，Wayland 下没有 `Alt+F2 r`，只能注销或重启；
- 只改 GSettings 的值不用重启，设置是实时读的。

第一版补丁改的是「窗口刚撤销最大化时不打 semi-maximize 标记」。当时用 `disable`/`enable` 测，结论是「还是失败」，但那两次根本没加载新文件。真正注销重登再测才发现，它只修好了「完全最大化 → 半屏」这一路，半屏之间来回切仍然切不动（第 3 节的第二条）。补丁最后选了延迟方案。

## 5. 补丁

先备份原文件：

```bash
EXT=~/.local/share/gnome-shell/extensions/tiling-assistant@leleat-on-github/src/extension
mkdir -p ~/tiling-assistant.bak
cp $EXT/tilingWindowManager.js ~/tiling-assistant.bak/tilingWindowManager.js.orig
```

在 `tile()` 里撤销最大化那段之后、`window.unmake_fullscreen()` 之前插入延迟：

```text
@@ -169,6 +169,13 @@
         else if (wasMaximized)
             window.unmaximize();
 
+        // 让 mutter 先把撤销最大化处理完，再移动和缩放
+        if (wasMaximized) {
+            await new Promise(resolve => {
+                GLib.timeout_add(GLib.PRIORITY_DEFAULT, 60, () => {
+                    resolve();
+                    return GLib.SOURCE_REMOVE;
+                });
+            });
+        }
+
         window.unmake_fullscreen();
```

几点说明：

1. `tile()` 本身是 `async`，`await` 直接可用；`GLib` 在文件头已经 import，不用改导入。
2. 60 ms 只作用在窗口原本处于最大化或 semi-maximize 的路径上，普通窗口平铺、从普通状态切四分之一都不受影响；半屏之间来回切也会走这条路径，正好需要。
3. 不用 idle 回调而用固定延迟，是因为 idle 仍可能落在同一帧的尺寸处理里；实测 60 ms 足够，且肉眼看不出来。
4. 另一种改法是 `!wasMaximized` 时不补打 semi-maximize 标记。它能让「完全最大化 → 半屏」一次到位，但半屏之间切换照样卡住，所以没采用 —— 它只消掉了第一条。

## 6. 部署与验收

```bash
node --check $EXT/tilingWindowManager.js
```

> 校验通过后必须注销再登录，理由见第 4 节。

逐项验收：

| 操作 | 期望 |
| --- | --- |
| `Super+KP_1` → `Super+↑` → `Super+←` | 按一次即进左半屏 |
| 未最大化的窗口按 `Super+←` | 照常进左半屏 |
| 最大化窗口按 `Super+KP_1` | 照常进左下角 |
| `Super+KP_1` → `Super+↑` → `Super+←` → `Super+→` → `Super+←` | 半屏之间来回切，不会卡在右半屏 |

再把动画开回去复测（设置实时生效，不用重启）：

```bash
S=~/.local/share/gnome-shell/extensions/tiling-assistant@leleat-on-github/schemas
SC=org.gnome.shell.extensions.tiling-assistant
gsettings --schemadir $S set $SC enable-tile-animations true
gsettings --schemadir $S set $SC enable-untile-animations true
```

动画开着时，这几次按键同样都该生效。

## 7. 代价与回滚

- 代价：从最大化或 semi-maximize 出发平铺时要多等 60 ms，半屏之间来回切也算在内，肉眼无法感知；semi-maximize 标记照常打，半屏状态与原来一致。
- 补丁会被扩展更新覆盖：Extensions 站推送新版本时整个扩展目录会被替换，更新后需要重新打，或者等上游合并。
- 回滚：

```bash
cp ~/tiling-assistant.bak/tilingWindowManager.js.orig \
   ~/.local/share/gnome-shell/extensions/tiling-assistant@leleat-on-github/src/extension/tilingWindowManager.js
```

回滚后同样要注销重登。

## 8. 延伸

- 复现步骤、三组对照实验和这个补丁，连同「改 JS 必须重启会话」的提醒，已经提交给上游 Tiling Assistant 仓库（issue 编号 511）。上游修好后就能删掉本地补丁。
- 数字小键盘 `Super+KP_*` 完全没反应、或者变成切换工作区，是另一码事：NumLock 没开时小键盘数字发出的是方向键码位。见 [Fedora 安装后设置教程](/2026/11/fedora-setup-guide/)的第 6.2 节。
- 「第一次没反应、第二次正常」这类现象，优先怀疑状态机里的时序竞态；快捷键被占用通常表现为每次都失效。
