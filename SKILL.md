---
name: xhs-poster-to-wechat-api
name_en: XHS Poster to WeChat (Official API)
name_zh: 小红书配图到公众号贴图·官方API
description: 用微信开放平台官方服务端接口把本地配图做成微信公众号「图片消息(newspic)」草稿并回读核验。走 AppID + AppSecret + IP 白名单，不需要浏览器、不需要扫码登录。**本地默认走这条路线**；浏览器 CDP 路线是另一套技能 `wechat-tietu-publish`（开源仓库 xhs-poster-to-wechat）。当用户说"公众号贴图""发到公众号""做贴图草稿"，或明确要"官方 API""配服务器""AppID Secret"时使用。
description_en: Create a WeChat Official Account image-post (newspic) draft from local images via the official WeChat Open Platform server API (material/add_material + draft/add). Uses AppID + AppSecret + IP whitelist; no browser and no QR login required. This is the default route locally; the browser CDP route is a separate skill (wechat-tietu-publish). Use when the user asks for 公众号贴图 / WeChat image post draft / the official API route.
description_zh: 用微信开放平台官方服务端接口（material/add_material + draft/add，article_type=newspic）把本地配图做成微信公众号「图片消息」草稿并回读核验。需要 AppID + AppSecret 与 IP 白名单，不需要浏览器、不需要扫码登录。**本地默认路线**；浏览器 CDP 路线是另一套技能 `wechat-tietu-publish`。当用户说"公众号贴图""发到公众号""做贴图草稿"，或明确要"官方 API""配服务器"时使用。
argument-hint: 附上图片路径、标题与描述
argument-hint-en: Attach image paths, title and description
argument-hint-zh: 附上图片路径、标题与描述
user-invocable: true
---

# 小红书配图 → 公众号贴图（官方 API 路线 · **默认路线**）

2026-12-10 实测全链路跑通；本技能独立成包（开源仓库 `xhs-poster-to-wechat-api`），
与浏览器 CDP 路线（另一套技能 `wechat-tietu-publish`，开源仓库 `xhs-poster-to-wechat`）互不依赖。

## 这是哪条路

做「微信公众号贴图草稿」有**两条互不依赖**的路，各有各的前提：

| | **本技能（官方 API · 默认）** | `wechat-tietu-publish`（浏览器 CDP） |
|---|---|---|
| 要浏览器 | **不需要** | 需要，且要带调试端口起 |
| 要扫码 | **不需要** | 要，登录态会过期 |
| 要密钥 | **要 AppID + AppSecret** | 不要 |
| 要白名单 | **要加本机公网 IP** | 不要 |
| 抗网络/IP 变动 | 弱（IP 变了就 40164） | 强 |
| 上手门槛 | 高（4 步前置） | 低（扫码即可） |

**选哪条**（本地默认走本技能）：
- 默认 → **用本技能**（官方 API，不用浏览器、不用扫码）。
- 用户明确说「走浏览器」「CDP」「不开浏览器」「我没有 AppID Secret」→ 用 `wechat-tietu-publish`。

两者产出的都是**草稿**，都不群发。

## 铁律

1. **只存草稿，绝不发表。** 本技能**没有**发表功能，也不调用 `freepublish/submit`。
2. **密钥只从环境变量读**，不接受命令行明文，日志里永不打印 secret 与完整 access_token。
3. **每次都回读核验**：以 `draft/get` 的返回为准，不以「请求返回成功」当完成。
4. **不覆盖用户已有草稿**：先 `batchget` 看现状再决定。
5. **IP 白名单是硬门槛**：没加白名单直接 `errcode 40164`，别去猜别的原因。

## 前置条件（4 步，缺一不可）

### ① 拿 AppID / AppSecret

公众平台 →「设置与开发」→「基本配置」→ 公众号开发信息（AppID）/ 开发者密码（AppSecret）。
AppSecret 只在生成时可见一次。

### ② 把 AppID / AppSecret 放进环境变量

```bash
export WECHAT_APPID=xxxx
export WECHAT_APPSECRET=xxxx
```

Windows 也可写进注册表 `HKCU\Environment`（脚本会自动读）。

### ③ 把本机公网 IP 加进白名单

公众平台 →「设置与开发」→「基本配置」→「IP 白名单」→ 加上本机**公网出口 IP**。
没加 = `errcode 40164 invalid ip`。IP 会变（家宽/移动），变了要回来改。

### ④ 确认接口权限

公众平台 →「开发者中心」→「接口权限」。
官方文档标注 `draft/add` 的适用范围是**公众号 ✔ / 服务号 ✔**（2026-12-10 查官方文档）。
若报 `errcode 48001`，是账号类型/认证状态不支持，不是脚本问题。

## 工作流

### 第 1 步 · 验密钥与白名单（永远先跑这步）

```bash
python scripts/mp_draft_api.py --mode token
```

通了会打印 `access_token` 的掩码和有效期。**这步不通就别往下走**，错误码表见文末。

### 第 2 步 · 看草稿箱现状（可选但建议）

```bash
python scripts/mp_draft_api.py --mode batchget
```

列出最近草稿的 `article_type` / 标题 / `media_id`。
**这一步也用来回答一个关键问题**：后台「贴图文章」在官方 API 眼里是什么 `article_type`
（若看到 `newspic`，说明两条路产出的是同一类文章）。

### 第 3 步 · 建草稿

```bash
python scripts/mp_draft_api.py --mode draft \
  --images "P1.png" "P2.png" "P3.png" \
  --title "标题（≤32字）" \
  --desc "简短描述" \
  --out result.json
```

内部流程：每张图先上传**永久素材**（`material/add_material`，`image_media_id` 必须是永久 MediaID）
→ 再 `draft/add` 建 `article_type=newspic` 草稿 → 最后 `draft/get` 回读核验。

| 参数 | 说明 |
|---|---|
| `--mode` | `token` / `batchget` / `draft` |
| `--images` | 图片路径，按此顺序；第一张即封面 |
| `--title` | 标题，官方上限 32 字（超 20 字会告警） |
| `--desc` | 描述文案 |
| `--out` | 结果 JSON 输出路径 |
| `--appid-var` / `--secret-var` | 换环境变量名，默认 `WECHAT_APPID` / `WECHAT_APPSECRET` |

### 第 4 步 · 交付

报告：`media_id`、回读核验的 `article_type` / 标题 / 图片数，并明确说「**已存草稿，未发表**」。
核验不过就不要报成功。

## 脚本清单

| 脚本 | 作用 |
|---|---|
| `scripts/mp_draft_api.py` | 三模式：`token` 验密钥 / `batchget` 列草稿 / `draft` 建草稿+回读 |

零第三方依赖，Python 3.10+ 标准库就够。

## 错误码速查

| errcode | 含义 | 处理 |
|---|---|---|
| `40013` | AppID 不正确 | 核对 `WECHAT_APPID` |
| `40125` | AppSecret 不正确 | 核对 `WECHAT_APPSECRET` |
| `40164` | **IP 不在白名单** | 公众平台加本机公网 IP |
| `48001` | 接口无权限 | 查开发者中心的接口权限与账号认证状态 |
| `45009` | 频次超限 | 等一会儿 |
| `41001` | 缺 access_token | 重跑 `--mode token` |
| `41002` | 缺 media_id | 参数问题 |

## 合规红线

- 图文里不得出现微信号、QQ、加群、"私我"外链等站外导流；改成「评论区扣 1」。
- 不得使用「最」「第一」「国家级」「绝对有效」等绝对化用语。
- **只存草稿**；发表需要用户在对话中明确要求，且本技能不提供该功能。
- 不把 AppID / AppSecret / access_token 写进仓库、日志或交付报告。

## 参考资料

- [references/wechat-official-api.md](references/wechat-official-api.md) — 官方接口权威口径、字段、限额、错误码与出处链接

## 已验证记录

### ✅ 2026-12-10 实机跑通（官方 API 全链路）

| 步骤 | 结果 |
|---|---|
| `--mode token`（验密钥 + IP 白名单） | ✅ access_token 拿到，有效期 7200 秒 |
| `--mode batchget`（列草稿箱） | ✅ 草稿箱条目可列出，`article_type` / 标题 / 图数全部正确读取 |
| `--mode draft`（建草稿） | ✅ 3 张图上传永久素材 → `draft/add` 建草稿成功 → `draft/get` 回读核验全过 |
| 回读核验 | ✅ `article_type=newspic`、`title` 一致、`image_count` 与上传数一致 |
| **只存草稿** | ✅ 全程未调用 `freepublish/submit`，草稿在箱未发表 |

**关键结论（解决了此前的未核实项）**：
用 `draft/batchget` 列出后台已建的贴图草稿 —— 贴图文章的 `article_type` 全是 **`newspic`**
（图片数读取正确），而普通图文是 `news`。
⇒ **官方 API 的 `newspic` 与后台 `type=77` 贴图文章是同一类文章，两条路线产出等价。**

**踩过的坑**：
1. `draft/get` 是 **POST**，用 GET 会报 `errcode 43002 require POST method`。
2. `batchget` 返回的 `article_type` / `title` / `image_info` 在 **`content.news_item[0]`** 里，
   不在顶层 —— 取错位置会全读到 `None`。
3. `errcode 40164 invalid ip xxx, not in whitelist` = 本机公网 IP 不在白名单，
   需在「设置与开发 → 基本配置 → IP 白名单」加好；家宽/移动 IP 会变。

### 仍然未验证

- 官方文档说「接口应在服务器端调用，不可在前端直接调用」——
  本地 Python 脚本属哪一类**未在生产环境验证**（本机跑通但未在服务器验证）。
- 官方 API 路线在**服务器/容器**环境的稳定性未测。
- 贴图文章**发表**（`freepublish/submit`）本技能**不提供**，也未测。
