---
name: wechat-tietu-oneclick
name_en: WeChat Tietu One-Click
name_zh: 微信贴图一键生成发布草稿
description: 一句话生成小红书笔记和配图（AI 出无文字底图 + 本地精确排版中文），再通过微信开放平台官方服务端接口把配图做成微信公众号「图片消息(newspic)」草稿并回读核验。走 AppID + AppSecret + IP 白名单，不需要浏览器、不需要扫码登录。**本地默认走这条路线**；浏览器 CDP 路线是另一套技能 `wechat-tietu-publish`（开源仓库 xhs-poster-to-wechat）。当用户说"微信贴图""小红书配图""公众号贴图""发到公众号""一键生成贴图草稿"，或明确要"官方 API""配服务器""AppID Secret"时使用。
description_en: One-click production of a Xiaohongshu (RedNote) post — caption and images — then file the images into a WeChat Official Account image-post (newspic) draft via the official WeChat Open Platform server API. Chinese typography is rendered locally over text-free AI-generated backgrounds, so the text is always correct. Uses AppID + AppSecret + IP whitelist; no browser and no QR login required. This is the default route locally; the browser CDP route is a separate skill (wechat-tietu-publish). Use when the user asks for 微信贴图 / 小红书配图 / 公众号贴图 / WeChat image post draft / the official API route.
description_zh: 微信贴图一键生成发布草稿：一句话生成小红书笔记和配图（AI 出无文字底图 + 本地精确排版中文），再通过微信开放平台官方服务端接口（material/add_material + draft/add，article_type=newspic）把配图做成微信公众号「图片消息」草稿并回读核验。需要 AppID + AppSecret 与 IP 白名单，不需要浏览器、不需要扫码登录。**本地默认路线**；浏览器 CDP 路线是另一套技能 `wechat-tietu-publish`。当用户说"微信贴图""小红书配图""公众号贴图""一键生成贴图草稿"，或明确要"官方 API""配服务器"时使用。
argument-hint: 附上主题或底图，并给出标题与输出路径
argument-hint-en: Attach a topic or background image, and give a title and output path
argument-hint-zh: 附上主题或底图，并给出标题与输出路径
user-invocable: true
---

# 微信贴图一键生成发布草稿（官方 API 路线 · **默认路线**）

2026-12-10 实测全链路跑通；本技能独立成包（开源仓库 `wechat-tietu-oneclick`），
与浏览器 CDP 路线（另一套技能 `wechat-tietu-publish`，开源仓库 `xhs-poster-to-wechat`）互不依赖。

**功能上和 CDP 路线完全一样**——一句话出笔记、出配图、存进公众号草稿箱。
**唯一区别是最后「存草稿」这一步怎么走**：本技能走微信**官方服务端接口**，不用开浏览器、不用扫码登录。

## 这是哪条路

做「微信公众号贴图草稿」有**两条互不依赖**的路，各有各的前提：

| | **本技能（官方 API · 默认）** | `wechat-tietu-publish`（浏览器 CDP） |
|---|---|---|
| 存草稿怎么走 | **官方服务端接口** | 驱动已登录的 Chrome |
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

## 核心原则（先读这一节，能省掉 80% 的返工）

1. **生图模型只出无文字底图。** 图像模型直接写中文几乎必出乱码（实测：image-01 把「写给今天的自己」画成错字）。中文一律由本地排版器渲染。
2. **排版与出图分离。** 底图可以换，文案可以改；文案写错了只重排一次（秒级），不必重新生图。
3. **每一张图都要目视验收。** 模型不知道自己在画错字，必须 `read_image` 看一眼：中文是否正确、是否截断、是否压脸。
4. **贴图文章只存草稿，不群发。** 群发必须由用户在对话中明确要求。

## 铁律

1. **只存草稿，绝不发表。** 本技能**没有**发表功能，也不调用 `freepublish/submit`。
2. **密钥只从环境变量读**，不接受命令行明文，日志里永不打印 secret 与完整 access_token。
3. **每次都回读核验**：以 `draft/get` 的返回为准，不以「请求返回成功」当完成。
4. **不覆盖用户已有草稿**：先 `batchget` 看现状再决定。
5. **IP 白名单是硬门槛**：没加白名单直接 `errcode 40164`，别去猜别的原因。

## 依赖

| 用途 | 依赖 | 说明 |
|---|---|---|
| 出底图 | MiniMax `image-01` API key | 从环境变量或 Windows 注册表 `HKCU\Environment` 读取，脚本永不打印 key |
| 排版 | Chrome（headless） | 用 `CHROME_BIN` 指定，或自动探测常见安装位置 |
| 存草稿 | 公众号 AppID + AppSecret + API IP 白名单 | 不用浏览器、不用扫码登录 |

## 前置条件（4 步，缺一不可）

### ① 拿 AppID / AppSecret

| 入口 | 路径 |
|---|---|
| 微信开放平台 | [developers.weixin.qq.com/platform/](https://developers.weixin.qq.com/platform/) → 管理员扫码登录 →「我的业务」→「公众号 / 服务号」→「基础信息」；AppSecret 在「开发密钥」启用 / 重置 |
| 公众号后台 | [mp.weixin.qq.com](https://mp.weixin.qq.com) →「设置与开发」→「基本配置」→「公众号开发信息」 |

AppSecret 只在生成时可见一次，忘了只能重置。

### ② 把本机公网 IP 加进白名单（**最容易漏，漏了必报 40164**）

- **入口**：[mp.weixin.qq.com](https://mp.weixin.qq.com) →「设置与开发」→「基本配置」
  → 页面下方「IP 白名单」→ 点「配置」→ 填 IP →**管理员扫码确认保存**
- **填什么**：**这台机器的公网出口 IPv4**（不是 192.168.x.x 内网地址）。查法：

  ```bash
  curl ifconfig.me                        # macOS / Linux
  (Invoke-WebRequest ipinfo.io/ip).Content # Windows PowerShell
  ```

  纯 IPv4，一行一个，多个用回车分隔（不要用逗号连写）。
- **注意**：家宽 / 移动网络 IP 是**动态的**，换网络要回来改。固定 IP 的服务器没这问题。
- **注意**：白名单保存后**要等几分钟才生效**，别保存完立刻重试就下结论。

### ③ 放进环境变量

```bash
export WECHAT_APPID=wx...
export WECHAT_APPSECRET=...
```

Windows 也可写进注册表 `HKCU\Environment`（脚本会自动读）。脚本**永不打印密钥与完整 access_token**。

### ④ 确认接口权限

公众平台 →「开发者中心」→「接口权限」。
官方文档标注 `draft/add` 的适用范围是**公众号 ✔ / 服务号 ✔**（2026-12-10 查官方文档）。
若报 `errcode 48001`，是账号类型/认证状态不支持，不是脚本问题。

## 工作流

### 第 1 步 · 写笔记文案

结构化写，**300–800 字**，别写成长文章：

- **标题**：给 5 个候选（标注钩子类型：数字 / 反差 / 提问 / 痛点直击），让用户挑
- **正文**：开头 2 行抓人 → 中间给干货或情绪价值 → 结尾给互动引导
- **标签**：3–5 个精准词 + 3–5 个泛流量词 + 1–2 个话题标签，**不要 20 个**

### 第 2 步 · 出无文字底图

```bash
python scripts/minimax_image.py \
  --prompt "一位女性站在落地窗前，清晨侧逆光，无任何文字，构图留出顶部空白" \
  --aspect 3:4 --model image-01 --out bg.jpg
```

多张图要保持同一个人物时，用第一张的成图作为 `--ref-image` 传进去，并指定 `--ref-type character`：

```bash
python scripts/minimax_image.py --prompt "..." --aspect 3:4 \
  --ref-image ref.png --ref-type character --out bg2.jpg
```

参数细节与已知坑见 [references/image01-notes.md](references/image01-notes.md)。

### 第 3 步 · 本地排版中文

```bash
python scripts/render_poster.py bg.jpg "写给今天的自己" "示例落款" out.png
```

默认输出 **1120×1504**（微信贴图建议尺寸，首图自动作封面）。可调参数：

| 参数 | 默认 | 含义 |
|---|---|---|
| `title_px` | 92 | 主标题字号 |
| `title_top` | 90 | 标题块顶部留白（px） |
| `veil` | 0.20 | 顶部白色渐变遮罩高度比例 |
| `width` | 900 | 标题块最大宽度（px） |
| `title_color` | `#2c2c2c` | 主标题颜色 |
| `foot_color` | `#4a4a4a` | 落款颜色 |
| `bar` | 26 | 标题下方短线间距（px） |
| `foot_top` | 1391 | 落款块顶部位置（px） |

排版口径（字号/留白/描边参数表）见 [references/poster-layout.md](references/poster-layout.md)。

### 第 4 步 · 目视验收（不可跳过）

对每张成图调用 `read_image`，逐项确认：

- [ ] 中文字形正确，没有错字/异体字/缺笔画
- [ ] 文字没有超出画布被截断
- [ ] 标题没有压住人脸或主体
- [ ] 深色底图上的文字仍然清晰（排版器自带浅色多重描边 + 投影兜底）

不通过 → 调参数重排（**不要重新生图**）。

### 第 5 步 · 验密钥与白名单（永远先跑这步）

```bash
python scripts/mp_draft_api.py --mode token
```

通了会打印 `access_token` 的掩码和有效期。**这步不通就别往下走**，错误码表见文末。

### 第 6 步 · 看草稿箱现状（可选但建议）

```bash
python scripts/mp_draft_api.py --mode batchget
```

列出最近草稿的 `article_type` / 标题 / `media_id`。
**这一步也用来回答一个关键问题**：后台「贴图文章」在官方 API 眼里是什么 `article_type`
（若看到 `newspic`，说明两条路产出的是同一类文章）。

### 第 7 步 · 建草稿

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

### 第 8 步 · 交付

报告：笔记标题 / 正文 / 标签、成图路径、草稿 `media_id`、回读核验的 `article_type` / 标题 / 图片数，
并明确说「**已存草稿，未发表**」。核验不过就不要报成功。

## 脚本清单

| 脚本 | 作用 |
|---|---|
| `scripts/minimax_image.py` | MiniMax image-01 直连生图（支持 subject_reference 锁人物一致） |
| `scripts/render_poster.py` | 底图 + 中文 → 1120×1504 贴图配图（Chrome headless 渲染） |
| `scripts/mp_draft_api.py` | **官方 API 路线**：三模式 —— `token` 验密钥与 IP 白名单 / `batchget` 列草稿 / `draft` 建 newspic 草稿 + 回读核验（只存草稿） |

零第三方依赖，Python 3.10+ 标准库就够（`render_poster.py` 用系统里的 Chrome，不装 pip 包）。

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
| `43002` | 请求方法不对 | `draft/get` 必须用 **POST** |

## 合规红线

- 图文里不得出现微信号、QQ、加群、"私我"外链等站外导流；改成「评论区扣 1」。
- 不得使用「最」「第一」「国家级」「绝对有效」等绝对化用语。
- **只存草稿**；发表需要用户在对话中明确要求，且本技能不提供该功能。
- 不把 AppID / AppSecret / access_token 写进仓库、日志或交付报告。

## 参考资料

- [references/wechat-official-api.md](references/wechat-official-api.md) — 官方接口权威口径、字段、限额、错误码与出处链接
- [references/image01-notes.md](references/image01-notes.md) — image-01 参数、坑与验收口径
- [references/poster-layout.md](references/poster-layout.md) — 排版规范参数表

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

### 验证状态

- 官方 API 路线在**服务器 / 容器**环境**已实测可用**（2026-12-10 使用者反馈，稳定性无问题）。
  该结论转述自使用者实测，本仓库维护方在本机环境验证通过，**服务器侧未独立复现**。
- 官方文档说「接口应在服务器端调用，不可在前端直接调用」——
  本地 Python 脚本不属「网页前端」，且该路线已在服务器环境实测可用。
- 贴图文章**发表**（`freepublish/submit`）本技能**不提供**，也未测。
