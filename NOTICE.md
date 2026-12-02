# NOTICE — IV Studio CN

This project is a modified, unofficial Chinese-language fork of **IV Studio**:

- Upstream: https://github.com/hollisorg/iv-studio
- Upstream version: 1.2.1
- Upstream copyright: Copyright (c) 2026 Infinite Variance
- Upstream license: MIT (see [LICENSE](LICENSE))

The upstream MIT license and copyright notice apply to the original code. The modifications below are released under the same MIT license. This fork is not affiliated with or endorsed by Infinite Variance.

## Modifications (2026-12-02)

1. **Chinese interface layer**
   - Added `src/renderer/src/zh.js`.
   - Imported it in `src/renderer/src/main.jsx`.
   - It translates buttons, menus, labels, headings, common tooltips and the first-run Welcome wizard at runtime. Long help text, user content and code are not translated.
   - The Welcome wizard footer and Back/Next buttons were also translated in `src/renderer/src/components/Welcome.jsx` to avoid React re-rendering the dynamic counters.

2. **Independent application identity**
   - `package.json`: product name changed to `IV Studio CN`, package name to `iv-studio-cn`, appId to `ai.infinitevariance.studio.cn`.
   - NSIS shortcut, uninstall entry and installer artifact renamed accordingly.
   - The app uses its own data directory (`%APPDATA%\IV Studio CN`).

3. **Official auto-update disabled**
   - `src/main/updater.js`: packaged builds of this fork do not check the official GitHub release feed.
   - Upgrades are made by syncing upstream, reapplying the changes listed here, and rebuilding.

4. **Local defaults**
   - `src/service/paths.js`: default ComfyUI folder is `D:\ComfyUI\ComfyUI`.
   - `src/renderer/src/components/Images.jsx`: default image family prefers Qwen Image 2.1, then Moss, then MiniMax H3 Image.

5. **Documentation**
   - Added this file and a Chinese `README.md`.
   - Preserved the upstream English README as `README.upstream.md`.
   - Added side-by-side original/Chinese screenshots under `docs/screenshots/` (captured with clean data directories, no personal projects or characters).

## Third-party models and components

This repository does not include model weights. Model licenses are separate from the MIT license of the code, including but not limited to:

- MiniMax H3 / MiniMax H3 Image: MiniMax H3 Community License (territorial and acceptable-use restrictions).
- MiniMax Music 3: MiniMax-Music3 Community License.
- Qwen Image 2.1: Apache-2.0.
- Moss Image: Apache-2.0.
- VoxCPM2: Apache-2.0.
- Whisper large-v3 turbo: MIT.
- ACE-Step 1.5: Apache-2.0.
- FLUX models: their respective FLUX licenses.

See `THIRD_PARTY_NOTICES.md` and each model's upstream page for the full terms. Users are responsible for complying with those terms and with applicable law.

## No warranty

The software is provided "as is", without warranty of any kind, as stated in the MIT license.
