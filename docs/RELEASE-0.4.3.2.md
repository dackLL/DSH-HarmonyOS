# DSH HarmonyOS 0.4.3.2 更新说明（0.4.3 修复版）

## 版本与下载信息

- 发布版本：`0.4.3.2` / versionCode `154`
- 应用包名：`dev.dackll.forge`（应用名 `DSH HarmonyOS`）
- 发布文件：`DSH-HarmonyOS-0.4.3.2-unsigned.hap`
- 文件大小：`213,943,978` 字节（约 204 MiB）
- SHA-256：`ee52edc13ab07d92d111dc1ab229fc2110c2f917d075573daf61abd0e4c1de8b`
- 构建类型：HarmonyOS release 未签名 HAP（`debug=false`、`buildMode=release`、phone）
- 目标系统：**HarmonyOS 7.0+（API 26）**；`minAPIVersion` / `targetAPIVersion` = **26.0.0**（`260000026`），`minPatchAPIVersion` / `targetPatchAPIVersion` = `0`
- 编译工具链：`compileSdkVersion 26.0.1.130`，ArkVM `ark24.0.0.0`
- 权限：20 项声明，与 0.4.2 / 0.4.3 保持一致（未新增/删减）

## 本次修复（相对 0.4.3）

### 1. 安装 API 门槛修复

- 0.4.3 基线以 `compatibleSdkVersion=26.0.1` 构建，因此 HAP 的 `minAPIVersion` / `targetAPIVersion` 是 `260001026`（26.0.1）。
- HarmonyOS 7.0 设备中有不少仍处于 API **26.0.0**（`260000026`）。这些设备在从 0.4.2 升级到 0.4.3，或在轻启·安装器/轻启商店安装时，会被系统因最低 API 版本高于设备而拒绝，安装任务界面可能显示“安装暂停 / 遇到临时问题 / 安装进度已保留 / 未能完成安装 / 到管理页查看任务”等通用提示；卸载重装和更新到 HarmonyOS 7.0.0.136 SP8 也无法解决。
- 0.4.3.2 将 `minAPIVersion` / `targetAPIVersion` 降为 `260000026`（API 26.0.0），`minPatchAPIVersion` / `targetPatchAPIVersion` 置 `0`，覆盖 HarmonyOS 7.0 的 API 26.0.0 与 26.0.1 设备；`compileSdkVersion 26.0.1.130` 仅保留作为编译记录。
- **版本号提升**：`0.4.3.2` / versionCode `154`（高于 0.4.3 的 `153`）；已安装 0.4.0 / 0.4.2 / 0.4.3 的用户可使用相同签名证书/Profile 覆盖安装，或在轻启·安装器中更新，保留应用私有数据。
- **旧 0.4.3 附件已下架**，不再提供下载；请统一使用 0.4.3.2。

### 2. 工作区文档预览兼容修复

- 修复原生 carrier 的 RPC 二进制结果兼容：
  - `Uint8Array` 与 Node `Buffer` JSON（`{"type":"Buffer","data":[...]}`）按标准 HTTP multipart 语义转换为 `Blob`；
  - Host carrier 将 attachment bytes 与 `Buffer.toJSON()` 结果规范化为 `Uint8Array` / `$dshBytes`。
- 修复 ArkWeb 7.0 上 PDF.js 6.3.289 的 Worker realm 兼容问题：
  - 补齐 `Map/WeakMap.prototype.getOrInsert{,Computed}` 与 `Math.sumPrecise`；
  - 在文档起点包装同源 blob/dsh Worker，在 PDF.js 模块 Worker 执行前注入兼容垫片。
- 效果：工作区文档预览的 HTML / PDF / PNG / XLSX / DOCX 恢复正常；LibreOffice 生成的含内嵌字体 PDF 不再显示“PDF 第 1 页无法显示”，Word 转换后的 PDF 可正常渲染。

### 3. 保留 0.4.3 原有内容

- 0.4.2 → 0.4.3 的全部变更保留：DSH 核心 `0.4.1-alpha.1`、会话模式与模型设置修复、终端大输出流控、运行时部署重构、PATCH-MANIFEST 等；完整历史说明见 `docs/RELEASE-0.4.3.md`。

## 升级与数据保留

- 0.4.3.2 与 0.4.3 / 0.4.2 / 0.4.0 使用相同包名 `dev.dackll.forge`，versionCode `154` 高于 0.4.3 的 `153`。
- 使用与已安装版本相同的签名证书/Profile（轻启·安装器同一华为开发者身份）覆盖安装 0.4.3.2，可保留应用私有数据（会话、设置、storages、凭据）与外部工作区文件。
- 使用不同证书/Profile 签名会因系统签名校验无法覆盖安装，需要先备份并卸载旧应用。

## 验证信息

- 新未签名 HAP 177 个唯一条目，无证书/私钥/Profile/设备 UDID/账号/用户数据；未签名无签名块。
- 修复内容已在 **HUAWEI SGT-AL10 / HarmonyOS 7.0.0.130（API 26.0.1）** 设备 80 的签名验证包上完成 clean install 与工作区预览回归（`preview-rich.pdf`、`preview-test.docx`、`preview-test.html`、`preview-test.xlsx`、`preview-test.png` 均正常）；0.4.3.2 签包 `verify-app` 通过。
- 已知限制：当前仅适配 phone；首次启动仍需部署运行时，冷启动性能与 0.4.3 同源优化保持同一水平，尚未完全达到 2 秒目标。

## 旧版说明

- 0.4.2 → 0.4.3 更新说明见 `docs/RELEASE-0.4.3.md`（旧 0.4.3 包已下架，仅供历史参考）。
- 0.4.0 → 0.4.2 更新说明见 `docs/RELEASE-0.4.2.md`。
