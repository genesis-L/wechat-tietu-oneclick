# wechat-tietu-oneclick

> **微信贴图一键生成发布草稿。**
> 一句话生成小红书笔记和配图，配图由 MiniMax `image-01` 生成，每张约 **2.5 分钱**；
> 顺手还能把配图存进微信公众号「贴图文章」草稿箱 —— 走**官方接口**，不用浏览器、不用扫码登录。

`MIT` · `Python 3.10+` · `Windows / macOS / Linux` · **零第三方依赖**

[English](#english) · [中文](#中文)

---

## 中文

### 这是什么

一个 Agent 技能包。你对 AI 说一句话，它就给你一套能直接发的小红书图文，**并顺手存进公众号草稿箱**：

- **笔记** —— 标题、正文、分层标签、互动引导
- **配图** —— 风格统一的多张图，尺寸适配小红书
- **公众号草稿** —— 把配图存成「贴图文章」，**不群发**

最后一步走的是**微信开放平台官方服务端接口**，所以**不用开浏览器、不用扫码登录**。

### 你说一句话，它给什么

| 你说 | 它给你 |
|---|---|
| 「写一篇关于{主题}的小红书笔记，配 3 张图」 | 标题 5 选 + 正文 + 标签 + 3 张配图 |
| 「风格换成{某风格}」 | 保持人物一致、只换画面氛围的新图 |
| 「图上的字改成{新文案}」 | 秒级重排，**不重新出图、不额外花钱** |
| 「做成公众号贴图草稿」 | 草稿进箱，你确认后自己发 |

### 为什么图里的中文不会错

图像模型直接画中文，几乎必出乱码（实测会把「写给今天的自己」画成错字）。
这个技能把两件事拆开：**模型只负责画画面，中文由本地精确排版**。

所以：

- 中文逐字正确，不会出现错字、缺笔画
- 文字大小、位置、留白完全可控，不会糊成一团
- 改一句文案只要几秒，**不用重新出图**（省钱）

### 怎么用

**第 1 步 · 装好**

把整个目录复制到你的 skills 目录：

| 环境 | 路径 |
|---|---|
| DSH / QwenWork（Windows） | `%USERPROFILE%\.dsh\skills\wechat-tietu-oneclick\` |
| Claude Code | `.claude\skills\wechat-tietu-oneclick\` |

**零第三方依赖**，不用 pip install 任何东西（排版用系统里已有的 Chrome）。

**第 2 步 · 配出图 key**

出图走 MiniMax 官方接口，需要一个 API key：

```bash
export MINIMAX_API_KEY=sk-...
```

Windows 上也可以写进注册表 `HKCU\Environment`。脚本从环境变量读取，**永不打印 key**。
**只写文案不出图的话，这一步可以跳过。**

**第 3 步 · 配公众号密钥 + IP 白名单**（要存草稿才需要）

需要一个**微信公众号账号**（订阅号或服务号都行，能发图片消息即可）。
官方接口要两样东西，**IP 白名单最容易漏**：

**① 拿 AppID / AppSecret**

| 入口 | 路径 |
|---|---|
| 微信开放平台 | [developers.weixin.qq.com/platform/](https://developers.weixin.qq.com/platform/) → 管理员扫码登录 →「我的业务」→「公众号 / 服务号」→「基础信息」→ AppID；AppSecret 在「开发密钥」里启用 / 重置 |
| 公众号后台 | [mp.weixin.qq.com](https://mp.weixin.qq.com) →「设置与开发」→「基本配置」→「公众号开发信息」 |

> AppSecret **只在生成时可见一次**，忘了只能重置。

**② 把本机公网 IP 加进 API IP 白名单**（**漏了就必报 40164**）

微信只允许白名单里的 IP 调用接口。没配就直接报
`errcode 40164 invalid ip xxx, not in whitelist`。

- **在哪里配**：[mp.weixin.qq.com](https://mp.weixin.qq.com) →「设置与开发」→「基本配置」
  → 页面下方「IP 白名单」→ 点「配置」→ 填 IP → **管理员扫码确认保存**
- **填什么**：**你这台电脑的公网出口 IP**（不是 192.168.x.x 这种内网地址）。
  在电脑上查（任选一条）：

  ```bash
  curl ifconfig.me      # macOS / Linux
  curl ipinfo.io/ip     # 或 Windows PowerShell: (Invoke-WebRequest ipinfo.io/ip).Content
  ```

  填的是**纯 IPv4**，一行一个，多个之间用回车分隔（不要用逗号连写）。

> ⚠️ 家宽 / 移动网络的 IP 是**动态的**，换网络后会变，变了就再回来改一次。
> 用固定 IP 的服务器就没这问题。
>
> ⚠️ 白名单**保存后要等几分钟才生效**，别保存完立刻重试就下结论。

**③ 放进环境变量**

```bash
export WECHAT_APPID=wx...
export WECHAT_APPSECRET=...
```

Windows 也可写进注册表 `HKCU\Environment`。脚本从环境变量读取，**永不打印密钥**。

**第 4 步 · 说一句话**

> 「写一篇关于{主题}的小红书笔记，配 3 张图，风格{要求}，存进公众号草稿箱。」

剩下的它自己走完：出底图 → 排版中文 → 逐张验收 → 建草稿 → 回读核验。
产物给你路径和 `media_id`，不满意就说「图 2 换成暖色调」「标题改短一点」，它照改。

**自己跑的话**

```bash
# 1. 出无文字底图
python scripts/minimax_image.py \
  --prompt "一位女性站在落地窗前，清晨侧逆光，无任何文字，构图留出顶部空白" \
  --aspect 3:4 --model image-01 --out bg.jpg

# 2. 本地精确排版中文（默认输出 1120×1504）
python scripts/render_poster.py bg.jpg "写给今天的自己" "示例落款" out.png

# 3. 先验密钥 + 白名单（不通就别往下走）
python scripts/mp_draft_api.py --mode token

# 4. 看草稿箱现状
python scripts/mp_draft_api.py --mode batchget

# 5. 建草稿（只存草稿，不发表）
python scripts/mp_draft_api.py --mode draft \
  --images out1.png out2.png out3.png \
  --title "标题（≤32字）" --desc "简短描述"
```

跑完会回读核验并报出 `media_id`、`article_type`、图片数。

### 成本

| 项目 | 花费 |
|---|---|
| 出 1 张配图（MiniMax `image-01`） | ≈ **¥0.025**（2.5 分） |
| 一次 3 张图的笔记 | ≈ **¥0.075**（7.5 分） |
| 只写文案，不出图 | **¥0** |
| 排版、存草稿 | **¥0**（本地跑，不调接口） |

图越少越便宜；改文案重排不重复计费。

### 前提与边界

| 需要 | 干什么用 | 没有会怎样 |
|---|---|---|
| Python 3.10+ | 跑起来 | — |
| MiniMax API key | 出图 | 只写文案也行 |
| Chrome | 排版 | 脚本自动找；也可 `CHROME_BIN` 指定 |
| 微信公众号账号 | 存草稿 | 跳过发稿那步即可 |
| AppID + AppSecret | 官方接口鉴权 | `40013` / `40125` |
| IP 白名单 | 微信放行本机 | `40164` |

- **只存草稿**：本仓库**没有**发表功能，也不调用 `freepublish/submit`。
- 微信官方文档写「接口应在**服务端**调用，不可在网页前端直接调」——
  本地 Python 脚本不属「网页前端」，且该路线**已在服务器环境实测可用**
  （2026-12-10 使用者反馈，稳定性无问题；维护方未独立复现）。
- 新建草稿日限额 1000 篇；单篇最多 20 张图，**第一张即封面**。
- 贴图文章与普通图文是两种类型（`newspic` vs `news`），别混用。

### 和浏览器路线怎么选

功能一样，**只差「存草稿」这一步怎么走**：

| | **本仓库（官方 API）** | 浏览器 CDP 路线<br>（[xhs-poster-to-wechat](https://github.com/genesis-L/xhs-poster-to-wechat)） |
|---|---|---|
| 要浏览器 | **不需要** | 需要，且要带调试端口启动 |
| 要扫码登录 | **不需要** | 要，登录态会过期 |
| 要密钥 | 要 AppID + AppSecret | 不要 |
| 要 IP 白名单 | **要** | 不要 |
| 换网络后 | IP 变了要回来改一次 | 不受影响 |
| 上手门槛 | 4 步前置 | 扫码即可 |
| 产出的草稿 | `article_type=newspic` 图片消息 | 后台「贴图文章」 |

两者产出的**是同一类文章**（实测确认，见 [SKILL.md](SKILL.md)）。

### 合规提示

- 图文里不要出现微信号、QQ、加群等**站外导流**信息（改成「评论区扣 1」）。
- 避免「最」「第一」「绝对有效」等**绝对化用语**（《广告法》）。
- 公众号草稿默认**只存草稿**，群发请自行确认后再操作。
- 本项目不代运营、不碰你的账号密码、不自动群发。

### License

MIT，见 [LICENSE](LICENSE)。

---

## English

### What it does

**One-click WeChat image-post drafts: a Xiaohongshu (RedNote) post — caption and images — filed straight
into your WeChat Official Account draft box.**

- **Caption**: title options, body, layered hashtags, engagement prompt
- **Images**: consistent style, sized for Xiaohongshu, generated with MiniMax `image-01`
- **Draft**: the images are filed as an image-post draft via the **official WeChat Open Platform API** —
  **no browser, no QR login** — and **never mass-sent**

Images cost about **¥0.025 each** (a 3-image post ≈ ¥0.075). Rewording costs nothing extra.

### Why the Chinese text is always correct

Image models render Chinese wrong in practice. This skill splits the job: the model only paints the picture,
all Chinese is typeset locally and precisely. So no wrong characters, full control of size and whitespace,
and rewording takes seconds without regenerating anything.

### Install

Copy this directory into your skills folder (DSH/QwenWork: `%USERPROFILE%\.dsh\skills\wechat-tietu-oneclick\`;
Claude Code: `.claude\skills\wechat-tietu-oneclick\`). Zero third-party dependencies.

```bash
export MINIMAX_API_KEY=sk-...          # only for AI-generated images
export WECHAT_APPID=wx...              # only for filing drafts
export WECHAT_APPSECRET=...
```

IP whitelist: [mp.weixin.qq.com](https://mp.weixin.qq.com) → 设置与开发 → 基本配置 → IP 白名单 →
add your machine's public IPv4 (`curl ifconfig.me`). Without it the API returns
`errcode 40164 invalid ip`. The whitelist takes a few minutes to take effect after saving.

### Use it

> "Write a Xiaohongshu post about {topic} with 3 images in {style}, then file it as a WeChat image-post draft."

There is also a **browser CDP variant** (same features, but it drives a logged-in Chrome instead of calling
the API — so it needs no AppID/AppSecret and no IP whitelist). See
[xhs-poster-to-wechat](https://github.com/genesis-L/xhs-poster-to-wechat).

### License

MIT — see [LICENSE](LICENSE).
