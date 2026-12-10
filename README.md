# xhs-poster-to-wechat-api

> **一句话把配图存进微信公众号「图片消息」草稿箱。**
> 走微信官方接口，**不用开浏览器、不用扫码登录**；只存草稿，不群发。

`MIT` · `Python 3.10+` · `Windows / macOS / Linux` · **零第三方依赖**

[English](#english) · [中文](#中文)

---

## 中文

### 这是什么

一个 Agent 技能包。你把本地图片交给它，它用**微信开放平台官方接口**把图片存成公众号
「图片消息（newspic）」草稿，并**回读核验**（标题、图片数、文章类型逐项核对）。

- **不用浏览器** —— 不开 Chrome、不带调试端口
- **不用扫码** —— 登录态过期这件事跟你无关
- **只存草稿** —— 全程不调用发表接口，发不发由你决定
- **零第三方依赖** —— Python 标准库就够

> 想「一句话生成小红书笔记和配图」（含出图、排版、存稿一整条）的话，那是另一个仓库
> [xhs-poster-to-wechat](https://github.com/genesis-L/xhs-poster-to-wechat)。
> **本仓库只负责最后一步：把已经做好的图片存进公众号草稿箱。**

### 两条路线怎么选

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

### 怎么用

**第 1 步 · 装好**

把整个目录复制到你的 skills 目录：

| 环境 | 路径 |
|---|---|
| DSH / QwenWork（Windows） | `%USERPROFILE%\.dsh\skills\xhs-poster-to-wechat-api\` |
| Claude Code | `.claude\skills\xhs-poster-to-wechat-api\` |

零第三方依赖，不用 pip install 任何东西。

**第 2 步 · 拿 AppID / AppSecret**

两个入口都行：

| 入口 | 路径 |
|---|---|
| 微信开放平台 | [developers.weixin.qq.com/platform/](https://developers.weixin.qq.com/platform/) → 管理员扫码登录 → 「我的业务」→「公众号 / 服务号」→「基础信息」→ AppID；AppSecret 在「开发密钥」里启用 / 重置 |
| 公众号后台 | [mp.weixin.qq.com](https://mp.weixin.qq.com) → 「设置与开发」→「基本配置」→「公众号开发信息」 |

> AppSecret **只在生成时可见一次**，忘了只能重置。

**第 3 步 · 把本机公网 IP 加进 API IP 白名单**（⚠️ **最容易漏的一步，先配完再跑**）

微信只允许白名单里的 IP 调用接口。没配就直接报
`errcode 40164 invalid ip xxx, not in whitelist`。

- **在哪里配**：[mp.weixin.qq.com](https://mp.weixin.qq.com) → 「设置与开发」→「基本配置」
  → 页面下方「IP 白名单」→ 点「配置」→ 填 IP → **管理员扫码确认保存**
- **填什么**：**你这台电脑的公网出口 IP**（不是 192.168.x.x 这种内网地址）。
  在电脑上查（任选一条）：

  ```bash
  curl ifconfig.me      # macOS / Linux
  curl ipinfo.io/ip     # 或 Windows PowerShell: (Invoke-WebRequest ipinfo.io/ip).Content
  ```

- **格式**：纯 IPv4，一行一个，多个之间用回车分隔（不要用逗号连写）
- **坑 1**：家宽 / 移动网络的 IP 是**动态的**，换网络后会变，变了就再回来改一次；
  用固定 IP 的服务器就没这问题。
- **坑 2**：白名单**保存后要等几分钟才生效**，别保存完立刻重试就下结论。

**第 4 步 · 放进环境变量**

```bash
export WECHAT_APPID=wx...
export WECHAT_APPSECRET=...
```

Windows 也可写进注册表 `HKCU\Environment`。脚本从环境变量读取，**永不打印密钥**。

**第 5 步 · 说一句话，或自己跑**

> 「把这 3 张图做成公众号贴图草稿，标题 xxx，描述 xxx。」

```bash
# 1. 先验密钥 + 白名单（不通就别往下走）
python scripts/mp_draft_api.py --mode token

# 2. 看草稿箱现状
python scripts/mp_draft_api.py --mode batchget

# 3. 建草稿（只存草稿，不发表）
python scripts/mp_draft_api.py --mode draft \
  --images "配图目录/1.png" "配图目录/2.png" "配图目录/3.png" \
  --title "标题（≤32字）" \
  --desc "描述"
```

跑完会回读核验并报出 `media_id`、`article_type`、图片数。

### 成本

| 项目 | 花费 |
|---|---|
| 存进公众号草稿箱 | **¥0**（微信接口不收费） |
| 排版 / 出图 | 不含在本仓库内，另算 |

### 前提与边界

| 需要 | 干什么用 | 没有会怎样 |
|---|---|---|
| Python 3.10+ | 跑起来 | — |
| 微信公众号账号（订阅号或服务号） | 建草稿 | 没法用 |
| AppID + AppSecret | 鉴权 | `40013` / `40125` |
| IP 白名单 | 微信放行本机 | `40164` |

- **只存草稿**：本仓库**没有**发表功能，也不调用 `freepublish/submit`。
- 微信官方文档写「接口应在**服务端**调用，不可在网页前端直接调」——
  本地 Python 脚本属哪一类，**未在生产环境验证**（本机跑通，服务器/容器环境未测）。
- 新建草稿日限额 1000 篇；单篇最多 20 张图，**第一张即封面**。
- 贴图文章与普通图文是两种类型（`newspic` vs `news`），别混用。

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

**Save local images into a WeChat Official Account image-message draft.** It calls the official
WeChat Open Platform API (`material/add_material` + `draft/add`, `article_type=newspic`) and then
reads the draft back to verify it.

- **No browser, no QR login** — nothing to keep alive
- **Draft only** — it never calls the publish endpoint
- **Zero third-party dependencies** — Python standard library only

If you want the *full* pipeline (generate a Xiaohongshu post **and** its images **and** file the
draft), use [xhs-poster-to-wechat](https://github.com/genesis-L/xhs-poster-to-wechat).
This repo only covers the last step.

### Install

Copy this directory into your skills folder (DSH/QwenWork: `%USERPROFILE%\.dsh\skills\xhs-poster-to-wechat-api\`;
Claude Code: `.claude\skills\xhs-poster-to-wechat-api\`).

Then set the credentials **and whitelist your IP** — both are required:

```bash
export WECHAT_APPID=wx...
export WECHAT_APPSECRET=...
```

IP whitelist: [mp.weixin.qq.com](https://mp.weixin.qq.com) → 设置与开发 → 基本配置 → IP 白名单 →
add your machine's public IPv4 (`curl ifconfig.me`). Without it the API returns
`errcode 40164 invalid ip`. The whitelist takes a few minutes to take effect after saving.

### Use it

```bash
python scripts/mp_draft_api.py --mode token     # verify credentials + whitelist first
python scripts/mp_draft_api.py --mode batchget  # inspect existing drafts
python scripts/mp_draft_api.py --mode draft --images a.png b.png --title "Title" --desc "Desc"
```

### License

MIT — see [LICENSE](LICENSE).
