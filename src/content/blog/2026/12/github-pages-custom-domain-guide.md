---
title: 'GitHub Pages 绑定自定义域名教程'
description: '把 GitHub Pages 站点从 username.github.io 迁到自定义域名根路径的完整流程，含 Cloudflare 代理顺序与旧链接 301'
pubDate: '2026-12-05'
tags: ['Cloudflare', 'Network']
---

站点跑在 `https://your_username.github.io/your_repo/` 上，想换成自己的域名，并且在根路径提供服务。步骤本身都不复杂，容易出错的是顺序：签证书要求解析还停在灰云，旧链接的 301 又要求解析走代理，顺序颠倒会让证书和旧链接一起失效。

本文按顺序走完整个流程，适用于 GitHub Pages + Cloudflare DNS 的组合。文中以 Astro 为例，换用其他静态生成器时只有第 3 节不同。

## 1. 前置条件

- 一个可以修改 DNS 的域名，NS 已托管到 Cloudflare；
- 已经在 GitHub Pages 上正常部署的仓库，默认地址形如 `https://your_username.github.io/your_repo/`；
- 可以修改 `site` 与 `base` 的静态站点项目。

实测环境：Astro 7.2.0、GitHub Pages、Cloudflare 托管 NS，2026-12 验证通过。

## 2. 先搞清楚两条链路和一条顺序

### 2.1 正常访问链路

```text
浏览器 → Cloudflare 边缘 → GitHub Pages 源站
```

域名解析到 Cloudflare 之后，请求先到边缘再到源站。这条链路成不成立只取决于那条 DNS 记录有没有开代理（橙云）。灰云状态下请求直接打到 GitHub，边缘完全不参与。

### 2.2 旧链接的两条 301

站点从子路径搬到根路径，旧地址不能直接废弃，需要两条 301 接力：

| 旧地址 | 跳转目标 | 由谁完成 |
| --- | --- | --- |
| `https://your_username.github.io/your_repo/<path>` | `https://your_domain/<path>` | GitHub Pages，绑上自定义域名后自动生效 |
| `https://your_domain/your_repo/<path>` | `https://your_domain/<path>` | Cloudflare Redirect Rule，需要手工建 |

第一条不需要配置，GitHub 会剥掉仓库名再跳到自定义域名。第二条必须自己建，因为 `github.io` 那台服务器不经过 Cloudflare，规则管不到它。

### 2.3 顺序为什么不能颠倒

这六步有先后依赖：

| 步骤 | 能否跳过 | 跳过的后果 |
| --- | --- | --- |
| 1. 加 DNS 记录，保持灰云 | 不能 | 没有解析，后面全做不了 |
| 2. GitHub Pages 绑定域名 | 不能 | 后台不知道要为什么域名申请证书 |
| 3. 等 GitHub 签发证书 | 不能 | 橙云下拿不到源站证书，或证书与域名不匹配 |
| 4. 勾 Enforce HTTPS | 可以 | 勉强能用，但 `http://` 不会被强制跳转 |
| 5. 把记录翻成橙云 | 不能 | 灰云下 Redirect Rule 不执行 |
| 6. 加 Redirect Rule | 可以 | 新域名能用，旧链接 404 |

关键是第 3 步和第 5 步互相打架：签证书要求那条解析还停在灰云，Redirect Rule 又要求它被代理。所以只能先灰云做完证书，再翻橙云。

## 3. 改站点侧配置

### 3.1 去掉 base 并把 site 指到新域名

部署在子路径时的配置：

```javascript
export default defineConfig({
  site: 'https://your_username.github.io',
  base: '/your_repo',
});
```

改成：

```javascript
export default defineConfig({
  site: 'https://your_domain',
});
```

`base` 删掉之后页面生成在 `/` 下，`site` 决定 canonical、`og:url`、RSS 与 sitemap 里的绝对地址。想保留原来的子路径，就改成 `site: 'https://your_domain'` 加 `base: '/your_repo'`；本文按根路径走。

### 3.2 新增 CNAME 文件

在 `public/` 下新建 `CNAME`，内容只有一行域名：

```text
your_domain
```

构建时会原样带到产物根目录，GitHub Pages 每次部署后按它设置自定义域名，等价于在后台那个输入框里填一次。两处要保持一致，改了一边记得改另一边。

### 3.3 修正 robots.txt 里的 sitemap 地址

```text
User-agent: *
Allow: /

Sitemap: https://your_domain/sitemap-index.xml
```

### 3.4 核对产物

构建后检查这几处，全部指向新域名才算改完：

- `dist/CNAME` 的内容等于 `your_domain`；
- 任意页面的 `<link rel="canonical">` 与 `property="og:url"`；
- `dist/rss.xml` 中的 `<channel><link>`；
- `dist/sitemap-0.xml` 里没有旧域名残留。

## 4. Cloudflare 加 DNS 记录（灰云）

### 4.1 apex 记录

| 字段（界面原文） | 值 |
| --- | --- |
| Type（类型） | `CNAME` |
| Name（名称） | `@` |
| Target（目标） | `your_username.github.io` |
| Proxy status（代理状态） | **DNS only（仅 DNS）** |

Cloudflare 会自动把 apex 的 CNAME 扁平化成 A 记录返回，不需要手工拆。等价的写法是填四条 A 记录：`185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`。CNAME 的好处是 GitHub 换 IP 时不用管。

### 4.2 别急着开代理

`Proxy status` 必须是 `DNS only`。代理打开后解析结果变成 Cloudflare 的地址，GitHub 拿不到真实解析，证书会一直签不下来。

### 4.3 www 记录按需添加

`www.your_domain` 要不要，是一个取舍：

- 加：再建一条 `CNAME www → your_domain` 并翻成橙云，同时补一条 `https://www.your_domain/*` → `https://your_domain/${1}` 的 301。必须开代理，否则 GitHub 只为 `your_domain` 签证书，`www` 访问会证书不匹配。
- 不加：`www.your_domain` 直接解析失败。

个人博客通常不加，少一条记录也少一处维护。

## 5. GitHub Pages 绑定域名并签证书

> **菜单路径**：Settings → Pages（设置 → 页面）

### 5.1 填自定义域名

在 `Custom domain`（自定义域名）里填 `your_domain`，点 `Save`（保存）。如果仓库里已经有 `public/CNAME`，这里可能已经自动填好。

### 5.2 等 DNS 检查与证书

页面出现 `DNS check successful`（DNS 检查通过）后，GitHub 开始为域名申请证书，通常几分钟到一小时。这段时间不要动代理开关。

### 5.3 勾 Enforce HTTPS

证书签发完成后 `Enforce HTTPS`（强制 HTTPS）才可用，勾上，让 `http://` 请求也跳到 `https://`。

证书迟迟签不下来时按顺序排查：

1. Records 里那条解析还是橙云，改回 `DNS only`；
2. 后台填的域名与 `public/CNAME` 内容不一致；
3. `Target` 写成了 `https://your_username.github.io/`，多出来的协议头和斜杠会让 DNS 检查失败。

## 6. 翻开代理并锁死 TLS

### 6.1 把 apex 记录翻成橙云

回到 DNS 记录，把 apex 那条的 `Proxy status` 改成 `Proxied（已代理）`。

### 6.2 SSL/TLS 模式设 Full (strict)

> **菜单路径**：SSL/TLS → Overview（SSL/TLS → 概述）

| 模式（界面原文） | 含义 | 结论 |
| --- | --- | --- |
| Off（关闭） | 不加密 | 不可用 |
| Flexible（灵活） | 边缘到源站走 HTTP | 会和源站的 HTTPS 跳转拼成循环 |
| Full（完全） | 加密但不校验证书 | 能用，源站证书过期也不报错 |
| Full (strict)（完全严格） | 加密并校验证书 | 选这个 |

GitHub Pages 的证书是有效的，`Full (strict)` 不会有问题。选 `Flexible` 会出现 `ERR_TOO_MANY_REDIRECTS`，因为源站又把你跳回 HTTPS。

### 6.3 打开 Always Use HTTPS

> **菜单路径**：SSL/TLS → Edge Certificates（SSL/TLS → 边缘证书）

打开 `Always Use HTTPS`（始终使用 HTTPS）。以 `.dev` 结尾的域名在 HSTS 预加载列表里，浏览器不接受 HTTP 访问，这个开关让 `http://` 请求在边缘就 301 到 `https://`，不用等浏览器自己升级。

### 6.4 回退方法

任何一步出问题，把 apex 记录改回 `DNS only` 即可。站点照常访问，代价是 Redirect Rule 失效、旧链接开始 404。

## 7. 旧链接的 301

### 7.1 GitHub 侧不用配置

`https://your_username.github.io/your_repo/<path>` 在绑定自定义域名后会自动 301 到 `https://your_domain/<path>`，仓库名被剥掉。这一条没有开关，也改不了。

### 7.2 建两条 Redirect Rule

> **菜单路径**：Rules → Redirect Rules → Create rule（规则 → 重定向规则 → 创建规则）

两条都是 `Single Redirect`（单一重定向），状态码 `301`，`Preserve query string`（保留查询字符串）开启。

第一条处理带子路径的旧链接：

| 字段（界面原文） | 值 |
| --- | --- |
| When incoming requests match（匹配请求） | `Wildcard pattern`（通配符模式） |
| Request URL（请求 URL） | `https://your_domain/your_repo/*` |
| Type（类型） | `Dynamic`（动态） |
| Target URL（目标 URL） | `https://your_domain/${1}` |
| Status code（状态码） | `301` |

`*` 捕获仓库名之后的部分，`${1}` 把它接回根路径。

第二条处理不带尾斜杠的仓库路径：

| 字段（界面原文） | 值 |
| --- | --- |
| When incoming requests match（匹配请求） | `Wildcard pattern`（通配符模式） |
| Request URL（请求 URL） | `https://your_domain/your_repo` |
| Type（类型） | `Static`（静态） |
| Target URL（目标 URL） | `https://your_domain/` |
| Status code（状态码） | `301` |

`Request URL` 里没有 `*` 时只匹配这个精确地址，不影响其它路径。

### 7.3 为什么必须是两条

`https://your_domain/your_repo/*` 的 `*` 前面有一个斜杠，匹配的是 `/your_repo/` 开头的一切，恰好漏掉 `/your_repo` 本身。少了第二条，手输和外链带来的 `https://your_domain/your_repo` 会直接 404。

### 7.4 规则的前提

Redirect Rules 只在代理开启时执行。灰云下请求不经过 Cloudflare 边缘，规则不会生效。

## 8. 验证

```bash
curl -sS -o /dev/null -D - https://your_domain/ | head -n 5
curl -sS -o /dev/null -D - https://your_domain/your_repo/some-post/ | head -n 5
curl -sS -o /dev/null -D - https://your_domain/some-post/ | head -n 5
curl -sS -o /dev/null -D - http://your_domain/ | head -n 5
```

Windows 的 PowerShell 里把 `curl` 换成 `curl.exe` 可以避开别名，`head -n 5` 换成 `Select-Object -First 5`：

```bash
curl.exe -sS -o NUL -D - https://your_domain/ | Select-Object -First 5
```

逐项对照：

| 地址 | 期望结果 |
| --- | --- |
| `https://your_domain/` | `200`，响应头含 `Server: cloudflare` |
| `https://your_domain/your_repo/some-post/` | `301`，`Location` 指向根路径同地址 |
| `https://your_domain/your_repo` 与 `/your_repo/` | `301`，指向 `https://your_domain/` |
| `http://your_domain/` | `301`，指向 `https://` |
| `https://your_domain/sitemap-index.xml` | `200` |
| `https://your_domain/rss.xml` | `200`，`<link>` 是新域名 |
| `https://your_domain/no-such-page/` | `404` |
| `https://your_username.github.io/your_repo/some-post/` | `301`，直接指向 `https://your_domain/some-post/` |

首页返回 `200` 但响应头里没有 `Server: cloudflare`，说明代理没开，Redirect Rule 也不会生效。

## 9. 常见问题

| 现象 | 原因 |
| --- | --- |
| 开了代理后证书一直签不下来 | 顺序颠倒，签证书阶段必须 `DNS only` |
| 打开域名报 `ERR_TOO_MANY_REDIRECTS` | SSL/TLS 模式是 `Flexible`，改为 `Full (strict)` |
| `http://` 地址完全打不开 | HSTS 预加载 TLD 禁止 HTTP，需要 `Always Use HTTPS` 在边缘跳转 |
| 旧链接 404 | 规则没执行：记录是灰云，或 `Request URL` 的斜杠写错 |
| 文章列表还是旧的 | GitHub 返回 `Cache-Control: max-age=600`，边缘沿用，等十分钟或清缓存 |
| 页面能开但站内链接指向旧域名 | 只改了部署没改 `site`，canonical 与 RSS 从 `Astro.site` 推出来 |
| `www` 访问证书报错 | 为 `www` 建了记录却没开代理，GitHub 只为一个域名签证书 |
