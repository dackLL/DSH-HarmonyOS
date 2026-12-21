# Source Offer / 第三方源码提供说明

本文件是随未签名发行包提供的**书面源码提供声明**，仅针对发行包中包含的第三方 MPL/LGPL/GPL 等组件；不改变任何原许可证，也不构成本项目第一方源码已公开的承诺。

## 1. 适用发行物

- `DSH-HarmonyOS-0.4.0-unsigned.hap`
- 大小：`179,468,921 B`
- SHA-256：`2c059cc164b4cbce3bb2999a956e01f24ea51b9ebfad5af2bccc8cfcfa141219`

发行包内的第三方组件清单、包内路径、许可证全文与来源见 `THIRD_PARTY_NOTICES.md`、`licenses/` 和 `third-party-sources/`。

## 2. 对应源码位置（按组件）

| 组件 | 版本/固定点 | 许可证 | 对应源码/获取方式 | 本项目修改源码 |
|---|---|---|---|---|
| DeepSeek Harness（DSH）核心、UI、内置 MCP、依赖 npm 包 | 包版本见 `licenses/runtime-packages.json`（当前归档实测 753 个 package 条目） | MIT 为主；完整分布见清单 | 上游 `https://github.com/deepseek-ai/deepseek-harness`；各 npm 包按 `package.json` repository / registry 版本取得；MCP `https://github.com/modelcontextprotocol` | 无单独发布；构建期文件见下 |
| `@deepseek-ai/libreoffice-kit` / `libreoffice-kit-wasm` | 0.2.5 / 0.2.4 | MPL-2.0 + LibreOffice 第三方通知 | 上游 `https://github.com/deepseek-ai/dsh-libreoffice-kit`；LibreOffice Core 固定点与第三方许可见 `licenses/office-wasm/LICENSE` | `third-party-sources/libreoffice-kit/lib/`（5 个 JS 文件，OHOS 懒加载/资产访问与构建适配） |
| `@img/sharp-wasm32` / `sharp` | 0.35.5 | Apache-2.0 AND LGPL-3.0-or-later AND MIT | npm `@img/sharp-wasm32@0.35.5`；上游 `https://github.com/lovell/sharp` | `third-party-sources/sharp-wasm32/lib/sharp-wasm32-0.35.5.node.js`（构建适配版本） |
| Termony 工具链及静态工具/库 | commit `eec5d93d35b4909fa7d1c5c8e56bb04621a4071e` | GPL/LGPL/MIT/BSD/Apache/Zlib 等 | `https://github.com/TermonyHQ/Termony`（该 commit）；各上游与许可见 `licenses/native-tools/` | 未修改 GPL 源文件；如后续修改将在此列明 |
| Alpine 3.25 minirootfs | 3.25-stable，22 个包见 `licenses/rootfs-packages.json` | GPL-2.0-only / MIT / Apache-2.0 / BSD / MPL / Zlib / Info-ZIP | `https://gitlab.alpinelinux.org/alpine/aports`（3.25-stable 对应包 `origin`/版本），按清单中 `name`+`version` 获取 | 未修改 GPL 包；如后续修改将按 GPL 提供 |
| Python 3.12 / pip | 3.12 + 内置许可 | PSF + 第三方 | `https://www.python.org/downloads/source/`；内置许可 `licenses/native-tools-embedded/` | 无 |
| npm / pnpm / ripgrep | pnpm 10.34.5 等 | Artistic-2.0 / MIT / ISC / BlueOak 等 | `https://github.com/npm/cli`、`https://github.com/pnpm/pnpm`、`https://github.com/BurntSushi/ripgrep` | 无 |
| 连接器 CLI（wecom/lark/tmeet/dws/gh） | 1.3.4 / 1.0.100 / v1.1.3 / 0.3.0-rc.3 / 2.106.0 | MIT（各自版权方） | npm registry 对应版本；GitHub CLI `https://github.com/cli/cli` | 无 |
| Montserrat 字体 | 随 DSH UI | SIL OFL 1.1 | `https://github.com/JulietaUla/Montserrat` / Google Fonts；`licenses/Montserrat-OFL.txt` | 无 |
| KaTeX 字体 | 随 KaTeX / DSH UI | MIT | `https://github.com/KaTeX/KaTeX` | 无 |

## 3. 3 年源码提供承诺

自本发行物发布之日起 **3 年内**，任何收到本发行物的自然人/组织均可通过本项目仓库的 Issue 或维护者公开联系方式，索取上表中 MPL/LGPL/GPL 二进制对应的**完整对应源码**（含本项目的修改文件/构建脚本，若有）。我们将以与发行渠道相当的电子方式免费提供，或提供可长期访问的等价源码下载链接。

- MPL-2.0：`@deepseek-ai/libreoffice-kit*` 的 MPL 覆盖文件及本项目修改版已随 `third-party-sources/libreoffice-kit/` 提供；LibreOffice 第三方组件按其 `licenses/office-wasm/` 所列来源获取。
- LGPL-3.0-or-later：`@img/sharp-wasm32` 以独立模块分发，上游源码及本项目适配版见上表；接收者可替换/修改该模块并按其许可证调试。
- GPL/LGPL（Termony、Alpine）：随包提供许可文本与来源清单；未修改部分的对应源码按上表固定版本获取；如需要，我们按本承诺提供同版本源码归档。
- 本项目第一方代码不在此 `SOURCE-OFFER.md` 的第三方源码承诺范围内；本仓库不公开第一方源码。

## 4. 说明

- 本文件不是法律意见；若对具体许可证义务有疑问，请以各组件随附许可证原文为准并咨询专业人士。
- 如权利人认为本项目使用其资源不当，请通过仓库 Issue 联系，我们会按权利人要求更正或移除相关内容。
