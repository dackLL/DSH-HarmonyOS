# 第三方修改源码（MPL / LGPL 等）

本目录仅包含因本移植构建需要而**修改过的第三方源文件**，它们不适用本项目第一方代码的 MIT 许可证，仍适用各自原许可证：

- `libreoffice-kit/` — `@deepseek-ai/libreoffice-kit@0.2.5` 的 OHOS 懒加载适配文件（`lib/index.js`、`cli.js`、`editor.js`、`worker.js`、`font-snapshot-worker.js`），**MPL-2.0**；许可证见 `libreoffice-kit/LICENSE` 与 `licenses/office-wasm/`。原始上游源码：https://github.com/deepseek-ai/dsh-libreoffice-kit （LibreOffice Core commit 见 `licenses/office-wasm/LICENSE`）。
- `sharp-wasm32/` — `@img/sharp-wasm32@0.35.5` 经构建期压缩/适配的 JS 文件 `lib/sharp-wasm32-0.35.5.node.js`，**Apache-2.0 AND LGPL-3.0-or-later AND MIT**；许可证见 `sharp-wasm32/LICENSE` / `licenses/sharp-wasm32-LICENSE.txt`。上游：https://github.com/lovell/sharp 。

未在此列出的 DSH/第三方包由官方 npm 包/上游源码构建，详见 `docs/BUILDING.md` 和 `THIRD_PARTY_NOTICES.md`。如果权利人要求调整或移除，请联系维护者。
