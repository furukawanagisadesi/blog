---
title: 'Fedora 安装后设置教程'
description: 'Fedora 45 GNOME 的换源与常用设置'
pubDate: '2026-11-04'
updatedDate: '2026-12-09'
tags: ['Linux', 'VMware']
---

本文记录 VMware 17 下 Fedora 45 GNOME 的换源与常用设置流程。

## 1. 换源

从官方默认源换到 NYIST（南阳理工学院）镜像。

```bash
# 1. 创建覆写文件（目录：/etc/dnf/repos.override.d/）
sudo dnf config-manager setopt \
fedora.baseurl='https://mirrors.nyist.edu.cn/fedora/releases/$releasever/Everything/$basearch/os/' \
fedora.metalink= \
updates.baseurl='https://mirrors.nyist.edu.cn/fedora/updates/$releasever/Everything/$basearch/' \
updates.metalink=

# 2. 清缓存并重建（验证新源是否可用）
sudo dnf clean all
sudo dnf makecache
```

执行更新并清理无用依赖，然后检查是否有需要重启的软件。

```bash
sudo dnf upgrade
sudo dnf autoremove
sudo dnf needs-restarting
```

## 2. 设置 ssh 开机自启

```bash
sudo systemctl enable --now sshd
```

## 3. 安装 git

```bash
sudo dnf install git
nano ~/.gitconfig
```

在文件中填写代理地址：

```text
[http]
proxy = http://your_ip:port
```

## 4. 安装 Rime 输入法

1. 安装 `ibus-rime` 与 `librime-lua`（后者给 Rime 的 lua 插件用）：

   ```bash
   sudo dnf install ibus-rime
   sudo dnf install librime-lua
   ```

2. 重启 IBus：

   ```bash
   ibus restart
   ```

3. 添加 RIME 为输入源：

   - 打开系统 **“设置”** → **“键盘”**（或“区域与语言”）。
   - 在“输入源”部分点击 **“+”** 号。
   - 选择 **“汉语 (中国)”**，然后找到并添加 **“中文 (Rime)”**。

4. 安装雾凇拼音（Rime 的配置目录 `~/.config/ibus/rime/`）：

   ```bash
   # 雾凇拼音
   git clone --depth 1 https://github.com/iDvel/rime-ice.git /home/fedora/下载/rime-ice
   cp -r /home/fedora/下载/rime-ice/* ~/.config/ibus/rime/
   ```

5. 自定义拼音方案：

   ```bash
   nano ~/.config/ibus/rime/default.custom.yaml
   ```

   在文件内填写：

   ```yml
   patch:
     schema_list:
       - schema: rime_ice # 雾凇拼音
     menu/page_size: 9 # 候选词数量
   ```

## 5. 更换 flatpak 仓库

1. 检查当前 flatpak 仓库：

   ```bash
   flatpak remotes --show-details
   ```

2. 禁用 Fedora Flatpaks 仓库：

   ```bash
   flatpak remote-modify --no-filter --disable fedora
   ```

   > 很多人打开 gnome-software 一直显示正在加载，就是因为访问不到 Fedora Flatpaks 仓库，禁用即可进入。

3. 修改 flathub 仓库：

   ```bash
   # 这里用的 USTC（中科大）源
   sudo flatpak remote-modify flathub --url=https://mirrors.ustc.edu.cn/flathub
   ```

   或添加用户级 flathub 仓库：

   ```bash
   flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   flatpak remote-modify --user flathub --url=https://mirrors.ustc.edu.cn/flathub
   ```

## 6. 安装插件

1. 安装 ExtensionManager：

   ```bash
   # 系统级
   flatpak install flathub com.mattjakeman.ExtensionManager
   ```

   或者：

   ```bash
   # 用户级
   flatpak install --user flathub com.mattjakeman.ExtensionManager
   ```

2. 安装 Dash to Dock：

   ```text
   在 ExtensionManager 的「浏览」中搜索 Dash to Dock
   ```

3. 安装 gnome-tweaks：

   ```bash
   # ExtensionManager 中可能搜不到，所以用命令行安装
   sudo dnf install gnome-tweaks
   ```

4. 推荐扩展组合（按需装）：

   > 原则：只装明确声明支持当前 GNOME Shell 版本（`gnome-shell --version`）的扩展，宁缺毋滥。本文环境是 GNOME 51.1。

   | 扩展 | UUID | 作用 | 额外依赖 |
   | --- | --- | --- | --- |
   | Tiling Assistant | `tiling-assistant@leleat-on-github` | 半屏 / 四分之一平铺、窗口组 | 无 |
   | Vitals | `Vitals@CoreCoding.com` | 顶栏显示 CPU、内存、网速、温度 | `lm_sensors` |
   | Clipboard Indicator | `clipboard-indicator@tudmotu.com` | 剪贴板历史，支持图片、搜索、置顶 | 无 |

   在 ExtensionManager 的「浏览」里按名字搜索即可安装

5. Vitals 的依赖：

   ```bash
   sudo dnf install lm_sensors
   ```

   > 温度不显示时先跑 `sudo sensors-detect --auto`，再注销或重启。

6. 限制剪贴板历史条数（默认只有 15 条）：

   ```bash
   GSETTINGS_SCHEMA_DIR=~/.local/share/gnome-shell/extensions/clipboard-indicator@tudmotu.com/schemas \
     gsettings set org.gnome.shell.extensions.clipboard-indicator history-size 50
   ```

   > 历史以明文 JSON 保存在 `~/.cache`，复制过密码、验证码之类的内容建议随手点一下清空。

### 6.1 Tiling Assistant 的常用配置

扩展的 schema 不在系统 GSettings 路径里，读写设置要显式带上 `--schemadir`：

```bash
S=~/.local/share/gnome-shell/extensions/tiling-assistant@leleat-on-github/schemas
SC=org.gnome.shell.extensions.tiling-assistant
gsettings --schemadir $S set $SC enable-tiling-popup false
gsettings --schemadir $S set $SC window-gap 0
gsettings --schemadir $S get $SC enable-tiling-popup
```

| 配置项 | 值 | 作用 |
| --- | --- | --- |
| `enable-tiling-popup` | `false` | 关掉半屏后弹出的窗口选择面板（Snap Assist） |
| `window-gap` | `0` | 平铺时窗口之间不留缝 |
| `enable-tiling-animations` | `true` | 平铺动画，默认开启 |

默认键位（数字小键盘对应 `Super+KP_*`，`KP_4` / `KP_6` 等价于 `←` / `→`）：

| 按键 | 效果 |
| --- | --- |
| `Super+←` / `Super+→` | 左半屏 / 右半屏 |
| `Super+↑` | 上半屏（mutter 的 semi-maximize） |
| `Super+↓` | 取消最大化 / 还原窗口 |
| `Super+KP_7` `KP_9` `KP_1` `KP_3` | 四角四分之一 |
| `Super+KP_5` | 最大化 |

> **注意**：`Super+↑` 走的是 mutter 的 semi-maximize，视觉上接近最大化但不是同一状态；真正的最大化用 `Super+KP_5`。

### 6.2 数字小键盘按键不生效

按 `Super+KP_3` 本意是平铺到右下角，实际却切换了工作区。原因不是键位冲突，而是 NumLock 没开：

- NumLock 关闭时，小键盘 `3` 发出的是 `KP_Next`（Page Down），GNOME 原生把 `KP_Next` 绑给了 `switch-to-workspace-right`；
- 开了动态工作区（`dynamic-workspaces=true`，Fedora 默认）后，右侧还没有工作区，于是顺手新建一个再切过去，看上去就像换了张桌面。

打开 NumLock 后 `Super+KP_3` 立刻恢复平铺，其余 `Super+KP_*` 同理。让它开机保持开启：

```bash
gsettings set org.gnome.desktop.peripherals.keyboard numlock-state 'on'
gsettings set org.gnome.desktop.peripherals.keyboard remember-numlock-state true
```

## 7. 代理设置（可选）

> IP 地址和端口号需自行修改，下文只做演示
> 可开关式代理和全局代理按需二选一

1. 可开关式代理（环境变量只影响当前 Shell 及其子进程）：

   ```bash
   # ~/.bashrc 末尾（zsh 放 ~/.zshrc）

   _PROXY_HTTP="http://127.0.0.1:17897"
   _PROXY_SOCKS="socks5://127.0.0.1:17897"
   _PROXY_NOPROXY="localhost,127.0.0.0/8,::1"

   proxon() {
       export http_proxy="$_PROXY_HTTP"  https_proxy="$_PROXY_HTTP"  all_proxy="$_PROXY_SOCKS"
       export HTTP_PROXY="$http_proxy"   HTTPS_PROXY="$https_proxy"  ALL_PROXY="$all_proxy"
       export no_proxy="$_PROXY_NOPROXY" NO_PROXY="$no_proxy"
       echo "proxy on  → $http_proxy (all: $all_proxy)"
   }

   proxoff() {
       unset http_proxy https_proxy all_proxy no_proxy
       unset HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY
       echo "proxy off"
   }

   proxstatus() {
       env | grep -iE '^(http|https|all|no)_proxy=' || echo "no proxy set"
   }
   ```

2. dnf 配置代理：

   ```bash
   sudo dnf config-manager setopt proxy=http://127.0.0.1:17897
   ```

   ```bash
   # 验证
   dnf --dump-main-config | grep '^proxy'
   ```

3. 全局默认代理：

   ```bash
   sudo mkdir -p /etc/environment.d
   sudo tee /etc/environment.d/99-proxy.conf >/dev/null <<'EOF'
   http_proxy=http://your_ip:port
   https_proxy=http://your_ip:port
   all_proxy=socks5://your_ip:port
   HTTP_PROXY=${http_proxy}
   HTTPS_PROXY=${https_proxy}
   ALL_PROXY=${all_proxy}
   no_proxy=localhost,127.0.0.0/8,::1
   NO_PROXY=${no_proxy}
   EOF
   ```

## 8. 命令行效率工具

Fedora 仓库里都有现成包，一次装齐：

```bash
sudo dnf install fzf zoxide ripgrep fd-find eza bat btop tldr trash-cli atuin
```

| 命令 | 替代 | 作用 |
| --- | --- | --- |
| `fzf` | `Ctrl+R` / `Ctrl+T` / `Alt+C` | 模糊搜索历史命令、文件名，`Ctrl+T` 把选中文件插进命令行 |
| `zoxide` | `cd` | 按访问频率跳目录，`z 项目名` 直达 |
| `rg` | `grep` | 递归搜索，自动跳过 `.gitignore` 里的路径 |
| `fd` | `find` | 参数更短，默认忽略隐藏目录 |
| `eza` | `ls` | 目录优先、带 git 状态、支持树形 |
| `bat` | `cat` | 语法高亮的 `cat` |
| `btop` | `top` | 图形化资源监视 |
| `tldr` | `man` | 只给常用示例，先跑一次 `tldr --update` 拉词条 |
| `trash-cli` | `rm` | `trash-put` 丢进回收站，误删可捞回 |
| `atuin` | `Ctrl+R` | sqlite 存历史，支持同步与全文搜索 |

把下面的块追加到 `~/.bashrc` 末尾，改之前先备份：

```bash
cp ~/.bashrc ~/.bashrc.bak.$(date +%Y%m%d-%H%M%S)
```

```bash
# fzf：bash 补全由 /etc/bash_completion.d/fzf 自动加载，这里只要键位
[ -f /usr/share/fzf/shell/key-bindings.bash ] && . /usr/share/fzf/shell/key-bindings.bash
# zoxide：用 z 代替 cd
command -v zoxide >/dev/null && eval "$(zoxide init bash)"
# atuin：保留 ↑ 的原行为，全文搜索走 Ctrl+R
command -v atuin >/dev/null && eval "$(atuin init bash --disable-up-arrow)"

alias ls='eza --group-directories-first'
alias ll='eza -l --git --group-directories-first'
alias lt='eza --tree -L2'
alias grep='rg'
alias find='fd'
alias cat='bat --paging=never'
```

> 每段都用 `command -v` 守卫，某个包没装也不会让整份 `.bashrc` 报错。`fzf` 和 `atuin` 都抢 `Ctrl+R`，这里 atuin 在后、最终生效；`--disable-up-arrow` 保证 `↑` 仍是原生的按前缀搜索。

首次使用补两条初始化（`tldr --update` 要联网，先开第 7 节的代理）：

```bash
tldr --update
atuin import bash
```
