# 思路、构建方法与第三方资源获取/编译说明

> 本仓库是 **release-only 仓库**，**不包含第一方源码**，也不是一键可重建的完整工程；内部测试脚本、私有构建输入和签名材料不在仓库中。下面说明整体思路、如何取得/编译第三方资源、未签名 HAP 的组成与自行签名验证方法。第一方源码不公开，无法仅凭本仓库重建第一方 ArkTS/原生引擎代码。

## 1. 总体思路（HarmonyOS 原生移植 DSH）

- **应用层（ArkTS/ArkWeb）**：`app/` 中 ArkTS 壳负责启动、部署、工作区授权、生命周期；ArkWeb 加载打包在 `resources/rawfile/dsh-ui/` 的官方 DSH Web UI，通过应用自有 IPC/pipe 与后端通信（无本地 HTTP 服务）。
- **统一后端**：应用 fork 独立后端进程树，使用共享 OHOS `libnode.so.147`（Node/V8）运行 Host/Core/插件；MCP、连接器、终端、工具通过同进程/子进程适配。
- **执行引擎**：`engine/` 是 memELF 装载器 + 双 ABI 执行器（OHOS 直接装载 musl/linux ABI），配合用户态 TTY v2、文件视图、沙箱 shim 与进程池；`native/` 是 OHOS 入口、运行时部署/IPC、Python 入口、require-builtin 插件和沙箱 runner。
- **运行时资源布局**：`dsh-opt-core.tar.zst`（DSH 核心/Host/插件/Office WASM/内置工具库）、`dsh-ui`、`dsh-native-tools.tar.gz`、`dsh-ohos-tools.tar.gz`、`rootfs.tar.gz`、`compat-cli/*.zst` 组成完整离线运行环境。
- **打包**：DevEco/hvigor 以 `buildMode=release` 构建 `app/`，再用 `app_packing_tool.jar --mode hap` 合并 `resources/resfile`；输出**未签名 HAP**。签名由使用者在自己的设备上通过轻启·安装器/HoKit/HDC 完成。

## 2. 第一方构建流程（概要；第一方源码不在本仓库）

完整构建（第一方源码不公开，以下仅作架构与第三方获取说明）需要：
- DevEco Studio / HarmonyOS SDK（API 18+ 目标，HarmonyOS NDK/LLVM/clang、hvigor、`app_packing_tool.jar`、`hap-sign-tool.jar`）；
- Node 24+（构建脚本/前端资源处理），Python 3.12+；
- 官方 DSH 运行时包（`@deepseek-ai/dsh-*` 等，从 npm/上游仓库获取）、预编译共享 Node/V8 库（`libnode.so.147`）及配套系统/工具链输入。

第一方目录：
- `app/`：ArkTS/ArkWeb 源码与清单；在 `app/` 下用 hvigor `assembleHap`（`buildMode=release`）构建，产物 `entry-default-unsigned.hap`。
- `engine/`：memELF/dual-ABI/TTY 源码和 `linux-loader/alpine/*.patch`（musl 源补丁）；按 `engine/build.py` / `engine/build_linux_loader.py` 的思路用 OHOS NDK clang 编译，输出 `.so`。
- `native/`：用 `native/build_*.py` 编译入口/沙箱/require-builtin 等。
- `runtime/carrier/`：后端 carrier 适配文件，随 `resources/resfile/runtimes/carrier/` 放入 HAP。
- `packaging/`：`stage_core.py`/`stage_libs.py`/`stage_tools.py`/`stage_rootfs.py`/`stage_preflight.py` 等为 staging 脚本参考；其依赖的外部输入路径与版本清单未随快照提供（涉及本机/外部固定输入）。

> 说明：第一方源码、内部构建补丁脚本和外部固定输入不随本仓库公开；本说明提供架构和获取/编译第三方资源的路径，供技术交流参考。未签名成品包已随 Release 提供。

## 3. 第三方资源的下载与编译/安装

### 3.1 DSH 核心、UI 与内置 MCP（MIT）
- 来源：npm 包 `@deepseek-ai/dsh-*`、`@deepseek-ai/cordis*`、`@deepseek-ai/cosmokit*`、`@deepseek-ai/dsh-web-frontend`、`@deepseek-ai/dsh-mcp-*`、`@deepseek-ai/dsh-cua-mcp` 等；上游仓库 `https://github.com/deepseek-ai/deepseek-harness`（以各 `package.json` 的 repository 为准）。
- MCP 依赖：npm `@modelcontextprotocol/core|client|server@2.2.0`（MIT）；源码 `https://github.com/modelcontextprotocol`。
- 获取：`npm pack` 对应版本或上游源码构建；安装包内对应 `dsh-opt-core.tar.zst` 与 `dsh-ui/`。
- 使用要求：保留 MIT 版权与许可文本（`licenses/DeepSeek-Harness-MIT.txt` 及包内 LICENSE）。

### 3.2 LibreOffice Kit / Office WASM（MPL-2.0）
- 包：`@deepseek-ai/libreoffice-kit@0.2.5`、`@deepseek-ai/libreoffice-kit-wasm@0.2.4`。
- 上游：`https://github.com/deepseek-ai/dsh-libreoffice-kit`；LibreOffice 引擎源码/许可证见 `licenses/office-wasm/LICENSE` 与 LibreOffice Core commit `bce0998afefdbc355585ca324285661a2170ba77`（以及该文件列出的其他 commit）。
- 我们的修改：OHOS 懒加载/资产访问适配（`lib/index.js`、`cli.js`、`editor.js`、`worker.js` 等），修改后的源文件在 `third-party-sources/libreoffice-kit/lib/`；许可证在 `third-party-sources/libreoffice-kit/LICENSE` 和 `licenses/office-wasm/`。
- 编译/使用：从上游仓库或 npm 包取得 `libreoffice-kit` 与 wasm 预构建资产；若复现本移植，应用 `third-party-sources/libreoffice-kit/lib/` 中对应修改文件。MPL 要求公开分发时提供对应源码/修改源码（仓库已附）+ LICENSE/NOTICE；LibreOffice 本体部分按 `licenses/office-wasm/` 中第三方许可与源码链接提供/获取。

### 3.3 sharp WASM（LGPL-3.0-or-later 等）
- 包：`sharp@0.35.5`、`@img/sharp-wasm32@0.35.5`（`Apache-2.0 AND LGPL-3.0-or-later AND MIT`）。
- 获取：npm 包 `@img/sharp-wasm32@0.35.5` 或上游 `https://github.com/lovell/sharp`；构建方法见 upstream README（sharp 的 wasm32 target）。
- 我们的修改：构建期 JS 压缩/打包适配，修改后的 JS 在 `third-party-sources/sharp-wasm32/lib/`，许可文件在 `licenses/sharp-wasm32-LICENSE.txt`。
- LGPL 使用要求：保留声明、独立可替换模块、提供源码/修改源码或书面 source offer；如自行编译，可使用上游源码并选择兼容 LGPL 的构建方式。若不需要 sharp 功能，可从运行时移除 `sharp`/`@img/sharp-wasm32`。

### 3.4 Termony 工具链（GPL/LGPL/MIT）
- 来源：`https://github.com/TermonyHQ/Termony`，commit `eec5d93d35b4909fa7d1c5c8e56bb04621a4071e`；release 构建方式见上游 `.github/workflows/hnp.yml` 及 `licenses/native-tools/licenses/DSH-NATIVE-TOOLS-SOURCE.json`。
- 工具：bash/git/curl/make/tar/xz/zstd/libidn2/libunistring/expat/openssl/zlib/rsync/apk-tools 等；各自许可/来源文件在 `licenses/native-tools/`。
- 复现：按 Termony 仓库说明准备 Alpine/musl 交叉工具链/源码并构建对应静态工具；HAP 中使用其产物 `dsh-ohos-tools.tar.gz` 和 `libdsh_cmd_*`/`libdsh_git_*` 等（由打包脚本按原产物放入）。
- GPL 合规：再分发二进制时提供本清单/许可文本，并附对应源码或有效 written source offer（Termony commit + Alpine/OpenSSL 等上游版本）；修改 GPL 代码时发布修改源码。

### 3.5 Alpine 3.25 minirootfs（GPL/Apache/MIT/BSD/MPL/Zlib/Info-ZIP）
- 获取：Alpine 官方 3.25 minirootfs / `apk` 包（包名+版本见 `licenses/rootfs-packages.json`，共 22 个包）；源码在 `https://gitlab.alpinelinux.org/alpine/aports`（3.25-stable 分支）。
- 复现：在 Alpine 3.25 环境用 `apk` 安装该清单包到 rootfs 目录，保留 `/lib/apk/db/installed`，或按 `packaging/stage_rootfs.py` 的布局打包；不要修改 GPL 包（如修改需按 GPL 提供修改源码）。
- 合规：GPL-2.0 文本可见 `licenses/native-tools/licenses/native-tools/git-COPYING`；再分发时保留 notices/清单，并提供 Alpine aports 该版本源码或 source offer。

### 3.6 Python / npm / pnpm / ripgrep
- Python 3.12：`https://www.python.org/downloads/source/`（PSF License；pip 及 vendor 许可 `licenses/native-tools-embedded/`）。
- npm：`https://github.com/npm/cli` 或 `https://registry.npmjs.org/npm/`（Artistic-2.0）；本包内 npm 位于 `dsh-native-tools.tar.gz`。
- pnpm 11.29.1：`https://github.com/pnpm/pnpm` 或 npm registry（MIT；依赖见 `licenses/runtime-packages.json`）。
- ripgrep：`https://github.com/BurntSushi/ripgrep` / `@vscode/ripgrep`（MIT/Unlicense；`dsh-native-rg.tar.gz`）。
- 复现：下载对应版本源码按各自 README 以 musl/aarch64 静态构建，放入 staging 工具目录；许可文件已保留在归档内和 `licenses/`。

### 3.7 连接器 CLI
- `@wecom/cli-linux-arm64@1.3.4`、`@larksuite/cli@1.0.100`、`@tencentcloud/tmeet@v1.1.3`、`@deepseek-ai/dsh-dingtalk@0.3.0-rc.3` 中的 `dws`、GitHub CLI 2.106.0（`https://github.com/cli/cli`）。
- 获取：npm registry 或各发布页下载对应版本；本包内压缩在 `resources/resfile/runtimes/compat-cli/*.zst`，运行时会解压到私有目录。
- 许可证均为 MIT（各自版权方）；保留各自 LICENSE 文本。对外分发时勿用其 logo 做商业宣传。

### 3.8 字体与 UI 资源
- Montserrat：SIL Open Font License 1.1（`licenses/Montserrat-OFL.txt`），来源 `https://fonts.google.com/specimen/Montserrat` / github `JulietaUla/Montserrat`；文件在 `dsh-ui/assets/fonts/`。
- KaTeX 字体：随 `katex`（MIT）分发，源文件/许可见上游 `https://github.com/KaTeX/KaTeX`；位于 `dsh-client-ui-primitives/lib/assets/vendor/katex/`。
- 官方 DSH/DeepSeek/连接器图标与插画：来自对应上游开源包/官方仓库；代码随 MIT/其包许可证，但**商标/logo 权不随代码许可证授予**，仅用于识别项目与兼容性，不得商业使用或暗示官方授权。

## 4. 生成未签名 HAP（复现步骤概要）

1. 准备官方 DSH 运行时（或使用你已有的合法副本）与上述第三方组件；确认版本/许可证清单与本仓库 `THIRD_PARTY_NOTICES.md` 一致。
2. 构建 `engine/`、`native/` 产物（OHOS aarch64 `.so`），按 `runtime/carrier` 与 `resources/resfile/runtimes/` 布局放入。
3. 用 hvigor 在 `app/` 下执行 `assembleHap -p product=default -p buildMode=release`（`app.json5`/`module.json5` 中 `debug=false`）。
4. 将 `resources/rawfile`、`resources/resfile`（含 `dsh-opt-core.tar.zst`、`dsh-ui`、工具归档、`rootfs`、`compat-cli`）与 `libs/arm64-v8a` 放入 SDK 打包树；用 `app_packing_tool.jar --mode hap` 生成 `entry-default-unsigned.hap`。
5. 验证未签名包：无 `META-INF` 签名条目、无签名块、包含全部 20 项权限声明；**不要**把个人证书/私钥/Profile/设备 UDID 写入包或仓库。
6. 使用者安装：`轻启·安装器（QSStore）` 导入未签名 HAP → 用户自己的华为开发者账号和已授权设备自动生成 debug 证书/Profile → 本地签名安装；或用 HoKit/HDC。详见 `docs/SIDELOAD.md`。

## 5. 第三方源码获取 / Source Offer

公开分发时请保留本文件、`THIRD_PARTY_NOTICES.md`、`licenses/` 与 `third-party-sources/`，并可按需附以下 source offer：
- DSH：`https://github.com/deepseek-ai/deepseek-harness`（各包版本见 `licenses/runtime-packages.json`）；
- LibreOffice Kit：`https://github.com/deepseek-ai/dsh-libreoffice-kit` + 我们的修改文件 `third-party-sources/libreoffice-kit/` + LibreOffice 源码链接；
- sharp：`https://github.com/lovell/sharp` / `@img/sharp-wasm32@0.35.5` + `third-party-sources/sharp-wasm32/`；
- Termony：`https://github.com/TermonyHQ/Termony` commit `eec5d93d35b4909fa7d1c5c8e56bb04621a4071e`；
- Alpine：`https://gitlab.alpinelinux.org/alpine/aports` 3.25-stable（包清单 `licenses/rootfs-packages.json`）；
- Python/npm/pnpm/ripgrep/连接器 CLI：各自上游链接（见上）。

> 说明：本仓库不是法律意见；不同法域对 GPL/LGPL/MPL/商标/分发认定可能不同，公开上架前建议咨询专业人士并保留完整许可证/来源文件。
