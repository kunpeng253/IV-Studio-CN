# IV Studio CN（中文版）

基于 [hollisorg/iv-studio](https://github.com/hollisorg/iv-studio) v1.2.1 的**非官方中文分支**。

IV Studio 是一个在本地运行 MiniMax H3 的 AI 影视工作室：写镜头、生成带声音的视频、做角色、配音、音乐、剪辑和成片，全部通过本机 ComfyUI 完成。

- 上游项目：https://github.com/hollisorg/iv-studio
- 本项目：https://github.com/kunpeng253/iv-studio-cn
- 许可证：MIT（见 [LICENSE](LICENSE)）
- 修改说明：见 [NOTICE.md](NOTICE.md)
- 原版英文 README 保留在 [README.upstream.md](README.upstream.md)

> 本项目与 Infinite Variance 官方无隶属关系，也未获得官方背书。IV Studio、Infinite Variance 等名称和标识归其各自权利人所有。

## 这个版本做了什么

- **中文界面**：按钮、菜单、标签、页面标题、常见提示和首次引导向导已中文化；长段说明、帮助正文和许可证原文保留英文。
- **独立应用**：产品名为 `IV Studio CN`，使用独立数据目录 `%APPDATA%\IV Studio CN`，可与官方英文版并存。
- **关闭官方自动更新**：避免官方新版本覆盖汉化和模型设置。升级方式见下文。
- **默认连接本机 ComfyUI**：`http://127.0.0.1:8188`，默认 ComfyUI 文件夹 `D:\ComfyUI\ComfyUI`。
- **图片模型**：默认 Qwen Image 2.1，也可选 Moss、MiniMax H3 Image。
- **音乐模型**：默认 MiniMax Music 3。
- **语音**：保留 IV Studio 自带的 VoxCPM2，不接入 Qwen TTS。
- **视频**：使用 ComfyUI 原生 MiniMax H3 权重；FreeVideo 的 VDN 权重格式不同，不能直接复用。

## 界面截图（原版 vs 中文版）

以下截图使用全新数据目录，未包含任何个人项目或角色。按本分支的汉化范围，按钮、菜单、标签、页面标题和首次引导已中文化；长段说明、帮助正文和许可证原文保留英文。

| 页面 | 原版（英文） | 中文版 |
| --- | --- | --- |
| 首次引导 | ![原版首次引导](docs/screenshots/original/06-welcome.png) | ![中文版首次引导](docs/screenshots/zh/06-welcome.png) |
| 仪表盘 | ![原版仪表盘](docs/screenshots/original/01-dashboard.png) | ![中文版仪表盘](docs/screenshots/zh/01-dashboard.png) |
| 创建（图片） | ![原版创建页](docs/screenshots/original/02-create-image.png) | ![中文版创建页](docs/screenshots/zh/02-create-image.png) |
| 工作流 | ![原版工作流](docs/screenshots/original/03-workflows.png) | ![中文版工作流](docs/screenshots/zh/03-workflows.png) |
| 音乐 | ![原版音乐页](docs/screenshots/original/04-music.png) | ![中文版音乐页](docs/screenshots/zh/04-music.png) |
| 设置 | ![原版设置页](docs/screenshots/original/05-settings.png) | ![中文版设置页](docs/screenshots/zh/05-settings.png) |

## 安装

1. 在 [Releases](https://github.com/kunpeng253/iv-studio-cn/releases) 下载 `IV-Studio-CN-Setup.exe`。
2. 安装到任意目录，例如 `D:\Program Files\IV Studio1`（安装到 Program Files 需要管理员权限）。
3. 启动前确认本机 ComfyUI 已在 `127.0.0.1:8188` 运行。
4. 首次打开后，在 **设置 → ComfyUI** 中确认 ComfyUI 地址和文件夹。

官方原版与中文版可以同时安装；中文版不会自动更新，也不会覆盖原版。

## 从源码构建

环境：Windows 10/11 x64，Node.js 22 或更新版本，npm 10+。

```powershell
npm ci
npm run dist
```

生成的安装包在 `dist\IV-Studio-CN-Setup.exe`。

国内网络建议先设置镜像，再安装依赖和构建：

```powershell
$env:ELECTRON_MIRROR = "https://npmmirror.com/mirrors/electron/"
$env:ELECTRON_BUILDER_BINARIES_MIRROR = "https://npmmirror.com/mirrors/electron-builder-binaries/"
npm ci
npm run dist
```

开发模式：

```powershell
npm run dev
```

## 模型

图片、音乐和视频模型都放在 ComfyUI 的 `models` 目录下（本项目默认 `D:\ComfyUI\ComfyUI\models`）。

### 图片与音乐（可复用 FreeVideo 已下载的权重）

以下模型与 FreeVideo 共用，无需重复下载：

- Qwen Image 2.1：`diffusion_models\qwen_image_2.1_turbo_int8_convrot.safetensors`
- Moss：`diffusion_models\moss_image_sft_int8_convrot.safetensors`
- MiniMax H3 Image：`diffusion_models\minimax_h3_image_pruned_int8_convrot.safetensors` + `vae\minimax_h3_image_vae_fp16.safetensors`
- MiniMax Music 3：`diffusion_models\minimax_music3_dit_int8_convrot.safetensors`、`text_encoders\minimax_music3_text_encoder_pruned_int8_convrot.safetensors`、`vae\minimax_music3_dav.safetensors`

### 视频（ComfyUI 原生 MiniMax H3）

视频需要 ComfyUI 版 MiniMax H3 权重，与 FreeVideo 引擎内的 VDN 权重不通用。完整集约 57GB：

- `diffusion_models\Minimax H3\minimax_h3_fl2va_pruned_int8_convrot.safetensors`
- `diffusion_models\Minimax H3\minimax_h3_ref2va_pruned_int8_convrot.safetensors`
- `text_encoders\qwen3vl_32b_minimax_h3_int4_convrot.safetensors`
- `vae\minimax_h3_video_vae_int8_convrot.safetensors`
- `vae\minimax_h3_audio_vae_fp32.safetensors`
- `loras\MiniMax H3\Turbo\minimax_h3_DMAD_4step_full_lora_avg_rank_39_bf16.safetensors`
- `latent_upscale_models\minimax_h3_latent_upscaler_3d_conv_v1_fp16.safetensors`

也可以打开应用内的 **设置 → 配置向导 / 模型**，让 IV Studio 自动下载缺失模型。Hugging Face 在国内可能无法直连，可使用 `hf-mirror.com` 或设置代理。

### 语音（VoxCPM2）

首次使用 **音频 → 声音** 时，应用会提示安装 VoxCPM2（约 12GB）。安装完成后即可设计、克隆和朗读中文台词。

## 升级中文版

本分支关闭了官方自动更新。升级步骤：

1. 同步上游源码（例如把 `hollisorg/iv-studio` 的新版本合并进来）。
2. 重新应用本项目的汉化层 `src/renderer/src/zh.js` 和 `NOTICE.md` 中列出的修改。
3. 重新执行 `npm run dist` 并安装。

## 与 FreeVideo 的关系

[FreeVideo](https://github.com/FlashML-org/FreeVideo) 是独立的 MiniMax H3 本地推理引擎。本项目不修改 FreeVideo 的文件；图片和音乐模型通过 ComfyUI 的 `models` 目录共用，视频模型使用 ComfyUI 原生 H3 权重。

## 许可与第三方组件

- 上游代码：MIT License，Copyright (c) 2026 Infinite Variance。
- 本分支的修改同样以 MIT License 发布，详见 [LICENSE](LICENSE) 和 [NOTICE.md](NOTICE.md)。
- 第三方组件和模型许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 及各模型页面。
- MiniMax H3、MiniMax Music 3、MiniMax H3 Image 使用 MiniMax 社区许可，包含地区和用途限制，请在使用前阅读官方许可。
- 请勿用本项目制作侵犯他人版权、肖像权或违反当地法律的内容。

## 致谢

感谢 Infinite Variance 与 IV Studio 上游作者、ComfyUI、MiniMax、OpenVDN / FreeVideo、Qwen、Moss、VoxCPM2、ACE-Step，以及所有开源模型和工具的作者。
