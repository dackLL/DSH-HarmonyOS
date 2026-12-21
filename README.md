# DSH HarmonyOS（非官方 · 技术交流 · 未签名侧载包）

> **重要声明：本项目不是 DeepSeek 官方项目，与 DeepSeek、华为及任何连接器/服务厂商没有任何隶属、合作、授权或背书关系，也未获得其商标、品牌或商业授权。**
>
> 本项目仅用于个人技术研究、学习与交流，**不用于任何商业用途**。本仓库只发布未签名安装包与第三方声明，**不公开第一方源码**。所有第三方组件、字体、商标、图标与资源仍归各自权利人所有，并按各自许可证使用。

## 项目简介

- **应用名称**：DSH HarmonyOS
- **包名（bundleName）**：`dev.dackll.forge`
- **版本**：`0.4.0` / versionCode `149`
- **包类型**：HarmonyOS release 未签名 HAP（`debug=false`，`buildMode=release`，phone）
- **应用内容**：保留 DSH 原版界面、图标/分层图、字体、连接器资源和全部 19 项声明权限；仅调整为独立包名与非 DeepSeek 包身份，内部功能内容不改。
- **发布文件**：`DSH-HarmonyOS-0.4.0-unsigned.hap`
  - 大小：`179,468,921` 字节
  - SHA-256：`2c059cc164b4cbce3bb2999a956e01f24ea51b9ebfad5af2bccc8cfcfa141219`
- **不含个人信息**：未签名包内没有个人证书、私钥、Profile、设备 UDID、华为账号、手机号或用户数据。

## 权限声明（完整保留 19 项）

本应用完整声明以下 19 项权限，一个都没有删除；轻启·安装器、HoKit 或开发者签名时，设备侧会依据以下声明申请对应的调试 Profile/ACL 权限后签名安装。

| # | 权限 | 用途说明 |
|---|---|---|
| 1 | `ohos.permission.FILE_ACCESS_PERSIST` | 持久保留用户授权的工作区目录，跨会话继续读写项目文件 |
| 2 | `ohos.permission.GET_IP_MAC_INFO` | 获取本机网络信息，用于本地服务/连接器与网络环境识别 |
| 3 | `ohos.permission.GET_NETWORK_INFO` | 读取网络状态，用于连接模型服务与连接器 |
| 4 | `ohos.permission.INTERNET` | 访问网络，与用户自行配置的模型服务/连接器通信 |
| 5 | `ohos.permission.KEEP_BACKGROUND_RUNNING` | 允许用户主动运行的开发任务在后台继续执行 |
| 6 | `ohos.permission.KEEP_BACKGROUND_RUNNING_SYSTEM` | 系统级后台保活能力，保障长任务不被过早挂起 |
| 7 | `ohos.permission.READ_MEDIA` | 读取用户选择的图片/媒体文件（如附件、工作区素材） |
| 8 | `ohos.permission.READ_WRITE_DOWNLOAD_DIRECTORY` | 读写下载目录中的项目文件和工作区 |
| 9 | `ohos.permission.READ_WRITE_DOCUMENTS_DIRECTORY` | 读写文档目录中的文档和工作区 |
| 10 | `ohos.permission.READ_WRITE_USER_FILE` | 读写用户授权的工作区文件，支持文件工具与代码编辑 |
| 11 | `ohos.permission.RUNNING_LOCK` | 让你主动运行的开发任务在息屏后继续执行 |
| 12 | `ohos.permission.STORE_PERSISTENT_DATA` | 在应用沙箱的持久存储区保存运行时，避免重复解包 |
| 13 | `ohos.permission.VIBRATE` | 用于交互触觉反馈 |
| 14 | `ohos.permission.WRITE_MEDIA` | 保存/写入用户选择的图片或媒体文件 |
| 15 | `ohos.permission.kernel.ALLOW_EXECUTABLE_FORT_MEMORY` | 运行内置前端/工具所需的 JIT 或可执行内存能力 |
| 16 | `ohos.permission.kernel.ALLOW_WRITABLE_CODE_MEMORY` | 内置 Node/V8 与双 ABI 执行引擎需要可写可执行内存 |
| 17 | `ohos.permission.kernel.DISABLE_CODE_MEMORY_PROTECTION` | 运行内置 Node/V8 JIT 与执行引擎需要调整代码内存保护 |
| 18 | `ohos.permission.kernel.DISABLE_GOTPLT_RO_PROTECTION` | 运行内置 Linux/OHOS 双 ABI 工具与动态加载需要 |
| 19 | `ohos.permission.kernel.LOAD_INDEPENDENT_LIBRARY` | 加载随应用分发的独立共享库（Node/V8、工具运行时等） |

> 其中 8 项受限 ACL 权限在设备侧由调试 Profile 授权；其余为普通/用户授权权限。安装后部分媒体/目录权限可能仍需在系统中按需授予。

## 下载与侧载安装

本仓库 **Release** 提供未签名 HAP；由于 HarmonyOS 要求有效签名，未签名包不能直接点击安装，请用你自己的华为开发者账号和设备自行签名安装：

1. **轻启·安装器（QSStore）**
   - 将 Release 中的 `DSH-HarmonyOS-0.4.0-unsigned.hap` 导入轻启。
   - 登录你自己的华为开发者账号、授权目标设备，由安装器在设备侧申请/生成该包名对应的 debug 证书与 Profile 后签名安装。
2. **HoKit**
   - 使用 HoKit 的“应用重签名/安装”导入本 HAP，并选择你自己的华为账号与设备。
3. **HDC / 开发者自签**
   - 使用你自己的调试证书、私钥与包含本包 `dev.dackll.forge` 的 Profile 签名后安装。
   - 不要把任何人的私钥、Profile 或账号信息提交到本仓库。

**风险提示**：第三方安装器使用你的华为开发者账号并在 AGC 创建签名应用/Profile，可能涉及账号授权、调试证书槽位及私钥备份；请自行评估并只使用可信来源的安装器。调试 Profile 绑定账号和设备 UDID，有有效期，不能通用；不同签名的包不能互相覆盖更新。

## 第三方声明与来源

本包包含 DSH 运行时及其第三方组件（DSH/MCP 等 MIT、LibreOffice Kit MPL-2.0、sharp-wasm32 LGPL-3.0-or-later 等、Termony/Alpine 的 GPL/LGPL 等、连接器 CLI、字体等）。完整说明：

- [`DISCLAIMER.md`](DISCLAIMER.md) — 非官方、非商业、纯技术交流、无授权与免责声明，以及第一方/第三方边界
- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — 第三方组件、包内位置、许可证与来源
- [`SOURCE-OFFER.md`](SOURCE-OFFER.md) — MPL/LGPL/GPL 对应源码获取与 3 年书面源码提供说明
- [`ASSETS.md`](ASSETS.md) — 官方图标/UI/连接器 logo/吉祥物/字体的品牌与素材边界
- [`licenses/`](licenses/) — 许可证全文、运行时包清单、rootfs 包清单、第三方源码/许可文件
- [`third-party-sources/`](third-party-sources/) — 本项目修改过的 MPL/LGPL 第三方源文件
- [`docs/SIDELOAD.md`](docs/SIDELOAD.md) — 侧载签名与安装说明
- [`docs/BUILDING.md`](docs/BUILDING.md) — 架构思路、第三方资源下载/编译与未签名 HAP 构建说明

**第一方源码不公开**：本仓库为 release-only 仓库，不包含第一方 ArkTS/原生引擎源码；第三方组件仍按其原许可证提供相应源码/声明/源码 offer。若权利人认为本项目使用的名称、图标或资源不当，请通过 Issue 联系，我们将及时更正或移除。

## 致谢

- DeepSeek Harness 及其开源组件作者
- 所有第三方库、工具链与开源社区作者（详见 `THIRD_PARTY_NOTICES.md` 与 `licenses/`）
