# 项目记录与阶段总结（2026-12-21）

> 本文为 **0.4.0 阶段**的历史项目记录；最新 0.4.3.2 交付与升级说明见 [`RELEASE-0.4.3.2.md`](RELEASE-0.4.3.2.md) 与根目录 README。

本文整理 DSH HarmonyOS 0.4.0 的发布、设备验证、签名/侧载研究结论与后续边界，作为本阶段结束时的公开项目记录；不含个人证书、私钥、Profile、设备 UDID、账号或用户数据。

## 1. 当前交付状态

- **公开仓库**：`https://github.com/dackLL/DSH-HarmonyOS`（release-only，public，第一方源码不公开）
- **Release**：`https://github.com/dackLL/DSH-HarmonyOS/releases/tag/v0.4.0`
- **安装包**：`DSH-HarmonyOS-0.4.0-unsigned.hap`
  - 大小：`179,468,921` 字节
  - SHA-256：`2c059cc164b4cbce3bb2999a956e01f24ea51b9ebfad5af2bccc8cfcfa141219`
- **包身份**：应用名 `DSH HarmonyOS`、bundleName `dev.dackll.forge`、vendor `dackll`、versionName `0.4.0`、versionCode `149`、release 未签名、phone
- **权限**：完整保留 19 项权限（8 项受限 ACL + 11 项普通/用户权限）
- **内容**：保留官方 DSH Web UI/图标/字体/连接器资源和内部功能，内部功能内容不改；个人证书/UDID/账号/用户数据不在包内
- **状态**：已由用户上架轻启·安装器目录；项目仅保留这一个公开 GitHub 仓库；第一方源码不公开，第三方许可/源码提供说明完整提供

## 2. 设备验证结果（已结束，测试包已卸载）

- 测试设备：HUAWEI SGT-AL10，HarmonyOS 7.0.0.130，API 26。
- 使用同开发者证书/私钥复用申请的 `dev.dackll.forge` 调试 Profile 对 0.4.0 未签名包进行本地测试签名（测试签名材料和 Profile 不上传 GitHub）。
- 在设备 80 上与旧 `com.deepseek.harness` **并存安装**，未卸载旧应用；旧应用及其数据保留。
- 验证结果：
  - 安装成功、启动成功；首次进入可交互约 `7339 ms`；
  - 页面检测到 `发送消息`、`选择工作区`、`请选择模型`、`探索未至之境`，无失败标记；
  - 后端 `node-MainThread` 与 `dsh-process-own` 子进程运行正常；
  - 19 项权限声明存在，运行时 16 项已授予、3 项媒体/目录权限待用户授权；无个人数据写入包/仓库；
  - 测试完成后已按用户要求**仅卸载 `dev.dackll.forge` 测试包**，清理设备临时 HAP；旧 `com.deepseek.harness`（`0.3.0-rc.4-r10.12` / vc148）保持原安装时间与数据目录不变。

## 3. 签名与侧载研究结论

1. **HarmonyOS 两条签名路径**
   - **自动/调试签名**：轻启/QSStore、HoKit、DevEco Studio 主路径直接调用华为 `ide/test/provision/add` 接口，用**用户自己的华为账号**签发绑定 `bundleName + 设备 UDID + 用户证书 + 声明 ACL` 的 debug Profile；`appIdentifier` 由自动签名随机生成，不依赖作者证书/Profile，也不要求先在 AGC 创建正式应用。
   - **手动/正式签名**：需要在 AGC 创建正式应用/APP ID，包名全网唯一；`appIdentifier` 固定为 APP ID；用于 AppGallery 发布或手动 Profile 流程。
2. **未签名包可供他人侧载的原因**
   - HiSH、dsh-Go 等项目和本项目都是发布未签名 HAP，由用户在自己的华为账号/设备上走自动签名或自签；不需要作者公开私钥、Profile 或账号信息。
3. **包名唯一性**
   - 包名全网唯一只约束 AGC 创建应用/APP ID（手动签名/上架）；普通轻启自动签名主路径不依赖 AGC 应用记录。
   - 本项目测试期间曾在作者 AGC 账号创建过 `dev.dackll.forge` 应用记录用于手动测试/Profile；如需彻底避免手动签名回退路径的包名占用，可在 AGC 控制台删除该测试应用记录（不影响公开未签名包与正常自动签名主路径）。
4. **本次“新申请”的实际含义**
   - 未新建/撤销开发者证书；复用了原 `dshnative` 开发者证书与私钥，只为 `dev.dackll.forge` 申请了一份新的 debug Profile（同 8 项 ACL、同设备、有效期至 2027-11-15）。
   - 该 Profile 只能签 `bundleName=dev.dackll.forge` 且设备 UDID 匹配的包，**不能直接签其他包名**；底层开发者证书/keystore 可用于给其他 bundleName 重新申请对应 Profile（或按手动路径申请）。
   - 旧 `com.deepseek.harness` 的证书/Profile/签名材料未改动，仍可继续用于旧应用。

## 4. 第三方许可与文档研究结论

- 已按 HiSH/dsh-Go 的社区写法整理并公开：
  - `DISCLAIMER.md`、`LICENSE.md`、`THIRD_PARTY_NOTICES.md`、`SOURCE-OFFER.md`、`ASSETS.md`、`docs/BUILDING.md`、`docs/SIDELOAD.md`；
  - `licenses/` 含 753 个运行时 package 清单、22 个 Alpine rootfs 包清单、许可证全文与第三方许可文件；
  - `third-party-sources/` 含 MPL-2.0（LibreOffice Kit）和 LGPL（sharp-wasm32）修改文件；
  - `SOURCE-OFFER.md` 提供 MPL/LGPL/GPL 对应源码获取与 3 年书面源码提供承诺。
- 对外声明重点：非 DeepSeek 官方、无关联/授权/背书、纯技术交流、非商业、未签名包不含个人信息、第一方源码不公开、设备/侧载/权限/第三方工具风险自担。
- 核心功能与限制已写入公开 README：原生本地 Node/V8 + Python/终端/rootfs/MCP/Office/图片/连接器；首启约 7.3 s、冷启均值约 2.06 s、仅 API26 手机验证、钉钉 `dws` glibc 暂不支持、模型 API/账号需用户自备、部分插件/连接器依赖第三方授权等。
- 轻启已上架；用户观察到同类目录项目多为远程/电脑桥接/语音入口，本项目定位为鸿蒙手机本地完整运行 DSH 的非官方移植。

## 5. 清理与归档

- GitHub 公开交付仅保留 `dackLL/DSH-HarmonyOS`；此前创建的私有旧仓库（`dsh-harmony-clean`、`dsh-harmony`、`dshm-native`）已从 GitHub 删除。
- 本地保留：`~dsh-harmony/out/dsh-harmony-release-0.4.0/`（未签名 HAP、SHA256SUMS、文档副本、本阶段总结）与 `~/dsh-harmony/out/release-0.4.0-signing/`（验证摘要与日志；测试签名 HAP 已清理；个人 Profile/证书材料只保留在本机私有签名目录，不上传）。
- 已清理本次过程中产生的临时克隆、检查仓库、临时签名 HAP 和临时 release 说明文件；设备临时 HAP 已清理，设备 80 已卸载 `dev.dackll.forge` 测试包。

## 6. 使用边界（再次声明）

- 本项目仅供技术交流、学习与个人测试，按“现状（AS IS）”提供，不作任何保证。
- 使用期间设备出现任何问题、侧载或安装过程中出现任何问题，均与本项目及作者无关；风险由使用者自行承担。
- 19 项权限按功能完整声明；是否安装、是否授予权限由使用者自行决定。用户可自行选择第三方渠道/工具（轻启、HoKit、HDC、DevEco Studio 等）签名与安装，这些第三方与本项目无合作、授权或担保关系。
- 本项目不是 DeepSeek 官方项目，与 DeepSeek、华为及连接器/服务厂商无任何关联。
