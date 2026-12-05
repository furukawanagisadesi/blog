# 设计记录

> 只记**现在仍生效**的设计结论，以及当时为什么没走另一条路。变更过程查 `git log`。
> 操作手册见 [`PUBLISH.md`](PUBLISH.md)，格式规范见 [`WRITING.md`](WRITING.md)。

## 1. 标签（2026-10-15）

- 平铺多标签，不是分类：一篇可挂多个标签，URL 为 `/tags/` 与 `/tags/<slug>/`。
- 标签用英文、直接作 slug（`RouterOS` → `routeros`）；词表在 `WRITING.md` 第 7 节，新标签必须先登记再使用。
- `tags` 在 schema 里是可选字符串数组（默认空），缺标签不影响构建。
- 列表复用 `PostList.astro`，首页与标签页同一套渲染。
- 没做：首页分页、单一分类、标签的中文显示名、RSS 输出标签。

## 2. 修改日期（2026-10-27）

- `updatedDate` **手填**，不用文件 mtime，也不用 git 提交时间：Syncthing 同步、checkout、浅克隆都会让时间失真。
- schema 校验 `updatedDate` 不早于 `pubDate`，写反直接构建失败。
- 未填则整篇不显示更新日期，详情页与列表页都不渲染。

## 3. 列表排序（2026-10-27）

- 排序键是「最近活动日」：`updatedDate` 晚于 `pubDate` 时取 `updatedDate`，否则取 `pubDate`，降序。
- 同一天按 `pubDate` 降序，再按文章 `id` 升序，保证多次构建顺序一致。
- 首页、标签页、RSS 共用 `src/lib/posts.ts` 的 `sortByRecentActivity()`，不各写一套。
- 代价：批量修订旧文会让它们同时上浮到首页最前，这是预期行为。

## 4. 正文排版（2026-10-28）

依据：中文正文 14–18px、行高 1.5–1.8（CJK 取 1.7）、每行 30–45 字（W3C 横排 ≤48 字）。

| 元素 | 值 |
| --- | --- |
| `body` | 18px / 1.7 |
| `h1` / `h2` / `h3` / `h4` / `h5` | 2em / 1.5em / 1.25em / 1.1em / 1em |
| `.prose p` 下边距 | 1.3em |
| `blockquote` | 1.1em |
| `≤720px` 的 `body` | 17px |

- 列宽保持 820px：18px 下约 45 字/行，仍在 ≤48 字内，所以没跟着缩。
- 当时的取舍是「以通行建议为准」，不是「更紧凑」（17px / 1.7）。
- 若仍嫌大，把 `body` 降到 17px 即可，布局不受影响。

## 5. 内容列宽（2026-10-28）

- `--content-width: 820px`（正文与封面图）、`--list-width: 1000px`（首页与列表）。
- 封面图与正文同宽并居中，避免「图宽字窄」。
- `≤720px` 断点与 `max-width: calc(100% - 2em)` 保持不变。
- 没做：铺满宽屏、目录栏、侧栏。

## 6. 评论区（2026-10-28 设计，当天起关闭）

- 后端是 Twikoo 云函数（Vercel）+ MongoDB Atlas。**大陆直连 Vercel 约 16–27 秒超时**，没有域名时无法稳定提供 HTTPS 后端，所以先关掉。
- 前端：1.7.20 的 JS/CSS **同源自托管**在 `public/vendor/twikoo/1.7.20/`，不再引用 unpkg / jsdelivr。
- 兜底：15 秒未收到 `onCommentLoaded` 显示「加载较慢」；识别 Twikoo 的假空态（「没有评论」+「查看更多」同时出现）显示失败提示并可重试；重试用递增 `attempt` 忽略旧实例的迟到回调。
- 当前 `src/consts.ts` 的 `COMMENTS_ENABLED = false`，评论 DOM 与脚本都不渲染；资源与兜底逻辑保留，改回 `true` 即恢复。
- 恢复前提：后端可达（绑域名或迁后端）；Vercel 的 Deployment Protection 必须设为 **Disabled**，否则预检请求被重定向，提交报「评论失败：0」。

## 7. 自定义域名（2026-12-05）

- 域名 `lizhen.dev`，Cloudflare Registrar 注册、5 年期，DNS 也在 Cloudflare（`aaden` / `amber` 两台 NS）。
- 选 `.dev` 的理由：`lizhen.com` / `.net` 已被占，可选项里 `.dev` 续费最低（约 12 美元/年）；`.me` 每年多 5 美元，`.blog` / `.site` 首年 2 美元但续费 21 / 29 美元，`.io` 续费 51 美元，`.top` / `.xyz` 有垃圾站印象，`.cn` 需 ICP 备案且与 GitHub Pages 托管冲突。
- `.dev` 是 HSTS 预加载 TLD，全站强制 HTTPS。以后给自建服务挂子域必须用有效证书（Cloudflare 代理或 Let's Encrypt），内网自签证书方案不可用。
- 博客占**根路径**：`astro.config.mjs` 的 `base` 已删除，`site` 改为 `https://lizhen.dev`，`public/CNAME` 写 `lizhen.dev`。理由：个人博客是这域名的主内容，根路径 URL 最短、分享和记忆成本最低，也避免"根路径空白页 + 二级路径才是正文"的重复内容问题；`blog.lizhen.dev` 这类子域会把权重拆到两个主机上，没收益。注意根路径只被 `/<年>/<月>/<slug>/` 占用，`/about/`、`/lab/` 这类非日期路径可以并存，不存在"根路径只能放博客"的限制。
- 若将来要一个与文章列表分离的门户页：把博客挪到子域（如 `notes.lizhen.dev`，改 `site` + `base` 即可），门户留在根；或把博客挪到 `/blog/` 再走一次 301（`base: '/blog'` + Cloudflare 反向改写）。两种都要再做一轮链接迁移，所以必须真有必要才动。
- 站名从 `furukawanagisadesi 的博客` 改为 `李真的博客`（`src/consts.ts`），页脚版权署 `李真`；GitHub 账号与提交作者不变（`github.com/lizhen` 已被他人占用，改名这条路不通）。
- 旧链接护航（已实测）：`https://furukawanagisadesi.github.io/blog/<path>` 由 GitHub 直接 301 到 `https://lizhen.dev/<path>`（GitHub 会剥掉项目名 `blog`，一跳到位），`https://lizhen.dev/blog/<path>` 再由 Cloudflare Redirect Rule 301 到 `/` 下的同路径。旧的 `github.io` 主机不经过 Cloudflare，规则管不到，所以两条路径都要留。
- Redirect Rules 一共两条（均 301、保留查询串）：`blog-path-to-root` 用 Wildcard pattern `https://lizhen.dev/blog/*` → `https://lizhen.dev/${1}`；`blog-index-to-root` 用不带通配符的 `https://lizhen.dev/blog` → 静态目标 `https://lizhen.dev/`。第二条是补漏：只写 `/blog/*` 时，手输的 `https://lizhen.dev/blog`（无尾斜杠）匹配不上会 404。
- 代理与 TLS：apex 的 CNAME 扁平化记录开**橙云**，`www` 也建了记录并开橙云（直接 301 到 apex），SSL/TLS 模式 **Full (strict)**，Edge Certificates 打开 **Always Use HTTPS**（`http://` 在边缘就 301）。
- **Redirect Rules 只在橙云下生效**：灰云的请求直接打 GitHub，规则等于不存在，而站点是根路径构建、`/blog/…` 没有对应文件，会直接 404。另外 GitHub 签发自定义域名证书时必须先灰云，代理开着签不下来；顺序只能是「灰云加记录 → 绑域名 → 等证书 → Enforce HTTPS → 翻橙云 → 加规则」。
- 验证记录（2026-12-05，推送 `13ecb7d` 之后）：apex 200 且 `server: cloudflare`、`/blog` 与 `/blog/` 301 到首页、`/blog/<path>` 301 到 `/` 下同路径、`www` 301 到 apex、`http` 301 到 https、`sitemap-index.xml` 200、不存在的路径 404；首页 `<title>` 为 `李真的博客`、`canonical` 与 RSS 全部指向 `https://lizhen.dev/`，`sitemap-0.xml` 36 条 `loc` 无 `github.io` 残留。HTML 由 GitHub 返回 `Cache-Control: max-age=600`，Cloudflare 侧 `cf-cache-status: DYNAMIC`（不缓存 HTML）。
- 已发布文章里的旧 `github.io` 内链已改为站内根路径（实际只有 `rime-user-dictionary-lag-fix.md` 两处），并给该文补了当天的 `updatedDate`。
- 没做：买 `.com` 的溢价（现持有者是域名投资人）、为 `.dev` 之外的 TLD 做防御性注册、给 HTML 加自定义 Cache Rule（先观察一周真实速度，没有数据前不加规则）。
