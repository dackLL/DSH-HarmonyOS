# DSH HarmonyOS 0.4.3.2 — unsigned release package (sideload)

> 非官方社区移植，与 DeepSeek 无关联；仅用于技术交流与个人测试，请使用自己的华为开发者账号和设备签名。
>
> **免责声明：本应用仅供技术交流与学习；使用期间设备发生任何问题，或侧载/安装过程中出现任何问题，均与本项目及作者无关，风险由使用者自行承担。你可以自行选择从第三方渠道下载/使用其他软件或第三方签名/侧载工具。**

- Asset: `DSH-HarmonyOS-0.4.3.2-unsigned.hap`
- Package: `dev.dackll.forge` / vendor `dackll` / app label `DSH HarmonyOS` / versionName `0.4.3.2` / versionCode `154`
- Build: Release (`debug=false`, `buildMode=release`, phone)
- SHA-256: `ee52edc13ab07d92d111dc1ab229fc2110c2f917d075573daf61abd0e4c1de8b`
- Target: HarmonyOS 7.0+（API 26），minAPIVersion / targetAPIVersion `26`

> 已安装 0.4.0（versionCode 149）、0.4.2（versionCode 151）或 0.4.3（versionCode 153）的用户可直接在轻启·安装器更新，或使用同一签名证书/Profile 覆盖安装 0.4.3.2，保留应用私有数据。旧 0.4.3 附件已下架。
>
> 覆盖安装为完整 HAP 替换（非增量差分包）；应用私有数据（会话/设置/storages/凭据）和外部工作区/用户文档均保留。

## 侧载方式（HarmonyOS 需要设备侧/账号侧签名）

本包为**无签名 release HAP**，无个人证书/设备 UDID/账号信息，适合导入支持“本地签名安装”的第三方安装器：

1. **轻启·安装器（QSStore，推荐）**
   - 先按官方说明安装轻启·安装器（首次需用你自己的华为开发者身份签装安装器）。
   - 在轻启·安装器中登录你的华为开发者账号、授权设备，导入本 HAP。
   - 轻启会为本机创建/复用 `dev.dackll.forge` 的 AGC 调试 Profile，并根据安装包声明的 20 项权限（含 8 项 ACL）自动申请 debug 签名材料后签名安装。
2. **HoKit**
   - 用 HoKit 的“应用重签名/安装”导入本 HAP，选择你的华为开发者账号与目标设备，自动拉取/生成 debug 证书与 Profile 后安装。
3. **HDC / 开发者签名**
   - 用你自己的调试证书 + Profile 签名后 `hdc install`；不要使用他人的私钥/Profile。

未签名 HAP 不能直接点击安装；HarmonyOS 要求有效签名，debug Profile 绑定账号与设备 UDID，因此不存在对任意设备通用的已签名包。

## 权限（完整保留 20 项）

`FILE_ACCESS_PERSIST`、`GET_IP_MAC_INFO`、`GET_NETWORK_INFO`、`INTERNET`、`KEEP_BACKGROUND_RUNNING`、`KEEP_BACKGROUND_RUNNING_SYSTEM`、`READ_MEDIA`、`READ_WRITE_DOWNLOAD_DIRECTORY`、`READ_WRITE_DOCUMENTS_DIRECTORY`、`READ_WRITE_USER_FILE`、`RUNNING_LOCK`、`STORE_PERSISTENT_DATA`、`VIBRATE`、`WRITE_MEDIA`、`kernel.ALLOW_EXECUTABLE_FORT_MEMORY`、`kernel.ALLOW_WRITABLE_CODE_MEMORY`、`kernel.DISABLE_CODE_MEMORY_PROTECTION`、`kernel.DISABLE_GOTPLT_RO_PROTECTION`、`kernel.LOAD_INDEPENDENT_LIBRARY`、`MICROPHONE`。
