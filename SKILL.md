---
name: codex-imagegen
description: 调用本机 Codex CLI 的 OAuth 登录态与内置 image_gen 工具生成/编辑图片，无需 API key。用户要「画图」「生图」「改图」时使用。
---

# Codex ImageGen — 用本机 Codex CLI 生成/编辑图片

通过本机已 OAuth 登录的 Codex CLI 调用其内置 `image_gen` 工具生成或编辑图片。无需 `OPENAI_API_KEY`，使用用户已有的 ChatGPT/Codex 登录态，计入 Codex 用量。

## 何时使用

用户要求生成、编辑、合成图片（如「画一张…」「生成图标/插画…」「把这张图改成…」），且本机装有 Codex CLI。

## 前置检查（每次使用前快速验证）

```bash
command -v codex          # 必须存在
codex login status        # 必须显示已登录（如 "Logged in using ChatGPT"）
```

系统 imagegen skill 应存在于 `~/.codex/skills/.system/imagegen`。

## 核心命令（唯一受支持的执行方式）

```bash
env -u OPENAI_API_KEY codex exec --ignore-user-config -C "<工作目录绝对路径>" \
  --skip-git-repo-check --sandbox workspace-write --ephemeral \
  [--model <模型ID>] [--image "<参考图绝对路径>" ...] - < "<指令文件>"
```

关键点（缺一不可）：

- `--ignore-user-config` **必加**：跳过本机自定义 model provider（如 Copool 等本地代理，其响应无法解码为图像，报 `failed to decode image generation response`），强制直连官方 OpenAI OAuth。
- `env -u OPENAI_API_KEY`：删除 API key，防止 fallback 计费。
- prompt 永远走 stdin（`-`），**绝不**把用户输入插值进 shell 命令行。
- `--sandbox workspace-write`：codex 只能写工作目录。
- 生图通常 1–5 分钟：用后台任务（`run_in_background=true`）启动，再轮询输出文件，不要前台阻塞。

## 执行步骤

### 1. 确定输出路径

- 必须在工作目录内、绝对路径、以 `.png` 结尾；若已存在则换名（默认 `codex-imagegen-<时间戳>.png`），绝不覆盖已有文件。

### 2. 收集参考图（可选，编辑/合成时）

- 最多 5 张；仅 PNG/JPEG/WebP；单张 ≤30MB；先 resolve 为绝对路径。
- 每张传一个 `--image <绝对路径>`，顺序即 Image 1..N。

### 3. 构造英文指令

把指令写入临时文件（如 `/tmp/codex-img-prompt-<时间戳>.txt`）再重定向，避免 heredoc 转义问题。模板：

```
Use the system imagegen skill and its preferred built-in image_gen tool.
<任务句>

User request:
<用户的原始描述，原样保留>

Requirements:
- Do not use scripts/image_gen.py or any OPENAI_API_KEY fallback.
- Produce exactly one final PNG.
- Do not overwrite any existing file.
- Copy the selected final image to this exact path: <输出绝对路径>
- Finish only after verifying that exact file exists and report the actual path.
```

任务句按场景选择：

- 无参考图：`Generate one new raster image according to the request.`
- 有参考图（生成）：`Generate one new raster image using the attached images as visual guidance. Do not treat Image 1 as an edit target unless the user explicitly requests transforming it.` 并追加 `There are N attached images, ordered as Image 1 through Image N. Follow the user's role assignments for each image.`
- 有参考图（编辑）：`Edit or composite using the attached images. Unless the user says otherwise, treat Image 1 as the primary edit target and Images 2+ as visual references. Preserve all unrequested details and invariants.` 并追加同上标签句。

### 4. 运行与等待

- 后台启动命令，stdout+stderr 落日志文件。
- 轮询（每 10–15s）：输出 PNG 是否存在。codex 退出码 0 且 PNG 有效 → 成功。
- 校验 PNG 魔数：`head -c 8 <file> | xxd` 应为 `8950 4e47 0d0a 1a0a`（或 `file <file>` 显示 `PNG image data`）。
- 超过 10 分钟未完成 → 失败；读日志尾部定位原因。

### 5. 交付

- 报告输出文件的绝对路径，并用 Markdown 展示：`![](<相对工作目录的路径>)`。
- 如实说明结果；不伪造文件路径。

## 常见失败与处理

| 现象 | 处理 |
|---|---|
| `failed to decode image generation response` 连续失败 | 本机默认 provider 不支持图像 → 确认命令含 `--ignore-user-config` |
| `codex: command not found` | 提示用户安装并登录 Codex CLI（`npm i -g @openai/codex` + `codex login`） |
| 未登录 | 提示用户 `codex login`，不要在对话里粘贴 token |
| 超时/仍在运行 | 继续轮询，不要重复提交同一次生成请求 |

## 限制

- 输入：≤5 张参考图、PNG/JPEG/WebP、单张 ≤30MB；输出 PNG。
- 生成计入用户 Codex/ChatGPT 用量；可用性取决于套餐、网络与 Codex 版本。
- 不读取、不复制、不存储 OAuth token。
