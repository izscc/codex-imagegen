# 🎨 Codex ImageGen

> 让你的 AI 助手（Reasonix / Codex / Claude Code 等）学会「画图」——不用 API Key，不用额外付费，用的是你电脑上已经登录好的 Codex。

Codex ImageGen 是一个 **Skill（技能包）**，装上它之后，你只要用大白话对你的 AI 助手说：

> 「帮我画一张翡翠色小鸟的 App 图标，深色背景，不要文字」

它就会调用你本机 Codex CLI 内置的 `image_gen` 工具，真的生成一张图片给你。

---

## ✨ 它有什么特点

- ✅ **不需要 API Key**：用的是你 Codex CLI 已有的 ChatGPT 登录态（OAuth），不读、不存你的登录凭证
- ✅ **不额外花钱**：计入你已有的 Codex/ChatGPT 用量
- ✅ **能生成也能改图**：可以传最多 5 张参考图（PNG / JPG / WebP），支持编辑、合成、风格迁移
- ✅ **安全**：图片只写在你指定的工作目录里，绝不覆盖已有文件
- ✅ **通用**：Reasonix、Codex CLI、Claude Code……凡是支持 Skills 目录的 AI 助手都能用

---

## 📦 准备工作（只需做一次）

> 如果你已经能用 `codex` 命令，直接跳到 [安装 Skill](#安装-skill)。

### 1. 安装 Codex CLI

打开终端（Mac 上叫「终端」App），输入：

```bash
npm install -g @openai/codex
```

> 没装 Node.js 的话，先到 <https://nodejs.org> 下载安装 LTS 版本，再来执行上面这行。

### 2. 登录 Codex

```bash
codex login
```

浏览器会弹出登录页面，用你的 ChatGPT 账号登录即可。然后确认一下：

```bash
codex login status
```

看到 `Logged in using ChatGPT` 之类的字样就说明成功了。

> 登录状态是 Codex 自己管理的，这个 Skill 不会读取或复制你的登录凭证。

---

## 安装 Skill

根据你用的 AI 助手，把 `SKILL.md` 放进对应的 skills 目录（没有就自己建一个）：

| 助手 | 目录 |
|---|---|
| **Reasonix** | `~/.reasonix/skills/codex-imagegen/` |
| **Codex CLI** | `~/.codex/skills/codex-imagegen/` |
| **Claude Code** | `~/.claude/skills/codex-imagegen/` |

以 Codex CLI 为例，一条命令搞定：

```bash
mkdir -p ~/.codex/skills/codex-imagegen && \
curl -fsSL https://raw.githubusercontent.com/izscc/codex-imagegen/main/SKILL.md \
  -o ~/.codex/skills/codex-imagegen/SKILL.md
```

装好后重启（或新开一个）对话，就可以用了。

---

## 🚀 怎么用

直接对你的 AI 助手说人话就行，例如：

| 你想做什么 | 这么说 |
|---|---|
| 生成新图 | 「生成一张翡翠色小鸟的 App 图标，深色背景，不要文字」 |
| 参考某张图生成 | 「参考这张图（图1）的风格，画一张同系列的壁纸」 |
| 编辑图片 | 「把这张图（图1）里的背景换成星空，保持小鸟不变」 |
| 合成多图 | 「图1 是产品，图2 是风格参考，用图2 的线条和配色重新画图1」 |

### 常见说明

- 生成一张图通常需要 **1～5 分钟**，请耐心等待，不要重复催它
- 图片会保存为 `.png` 文件，AI 会告诉你保存位置，并直接在对话里展示
- 参考图支持最多 **5 张**，每张不超过 **30MB**

---

## 🔧 常见问题

### Q：报错 `codex: command not found`
没有安装 Codex CLI，或安装后没重开终端。回去看[准备工作](#准备工作只需做一次)。

### Q：报错 `failed to decode image generation response`
你的 Codex 配置里用了自定义模型供应商（比如本地代理），它不支持图片。解决办法：确保调用命令里带上了 `--ignore-user-config`（本 Skill 默认就是这么做的），或者临时用官方默认配置运行。

### Q：提示未登录 / 登录失效
重新执行 `codex login`。**不要把登录凭证粘贴到对话里**。

### Q：生成到一半超时了
生图是后台任务，最长等 10 分钟。让 AI 继续查询任务状态即可，**不要重新提交一次生成请求**（会重复计费）。

### Q：图片生成不了 / 一直失败
确认网络正常、Codex 是最新版本（`codex --version`），并检查你的套餐是否包含图像生成。

---

## 🧠 工作原理（简单版）

1. 你在对话里说「画一张……」
2. AI 助手读了这个 Skill 的说明书（`SKILL.md`）
3. 它在本机执行 `codex exec` 命令，把你的需求通过标准输入传给 Codex
4. Codex 使用系统内置的 `imagegen` 技能和 `image_gen` 工具生成图片
5. 图片保存到你的工作目录，AI 把结果展示给你

整个过程不需要 API Key，不需要你的登录凭证，图片也不会上传到第三方服务。

---

## 🔒 安全说明

- 不读取、不复制、不存储你的 OAuth 登录凭证
- 运行时会删除 `OPENAI_API_KEY` 环境变量，防止误用 API Key 计费
- 你的描述只通过标准输入传给 Codex，不会被拼进 shell 命令（防注入）
- 输出路径被限制在工作目录内，且绝不覆盖已有文件

---

## 📜 License

[MIT](LICENSE)

---

*本项目灵感来自 [finch-codex-imagegen](https://github.com/EMUIO/finch-codex-imagegen)（一个 Finch 平台的同思路插件），改为通用的 Agent Skill 形式。*
