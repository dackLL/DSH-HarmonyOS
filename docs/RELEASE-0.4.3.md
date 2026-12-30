# DSH HarmonyOS 0.4.3 — 未签名安装包更新说明

- Release: `v0.4.3`
- Asset: `DSH-HarmonyOS-0.4.3-unsigned.hap`
- 大小: `213,933,671` 字节（约 204 MiB）
- SHA-256: `0dc02f731b4ef5174bd8bd577c2e567eebb3fed25a600289c906aef1cce8374d`
- 包身份: `dev.dackll.forge` / vendor `dackll` / `DSH HarmonyOS` / versionName `0.4.3` / versionCode `153`
- 构建: release 未签名 HAP（`debug=false`、`buildMode=release`、phone）
- 目标系统: HarmonyOS 7.0+（API 26），minAPIVersion / targetAPIVersion `26`
- 权限: 完整 20 项声明（含 `MICROPHONE` 与 8 项受限 ACL）

## 从 0.4.0 / 0.4.2 升级

- 0.4.0（versionCode 149）、0.4.2（versionCode 151）与 0.4.3（versionCode 153）包名均为 `dev.dackll.forge`。
- 在轻启·安装器中直接更新，或使用与旧版相同的签名证书/Profile 覆盖安装，可保留应用私有数据；外部工作区/用户文档不受影响。
- 若使用不同证书/Profile 签名，系统会拒绝覆盖安装，需要先备份并卸载旧应用；这是 HarmonyOS 签名校验行为，与包内容无关。
- 覆盖安装为完整 HAP 替换（非增量差分包）；首次启动会部署新运行时，可能比普通更新慢。

## 0.4.2 → 0.4.3 主要变更

### 核心与界面

- DSH 核心升级到 `0.4.1-alpha.1`（401 个 `@deepseek-ai` 包版本与上游对齐）。
- 修复欢迎页暂态输入卡片虚线边框闪烁。
- 修复“设置 → 会话模式”切换：智能体/聊天/传统模式点击后立即选中，不再被旧列表响应覆盖回退；高级设置开关与“自定义”创建按钮不再因保存状态置灰闪烁；快速连续操作按队列串行写入。
- 清理设置页遗留调试浮层。

### 工具与配置

- 修复 pnpm 全局安装：自动创建自定义 `PNPM_HOME/global/5`，并允许 `PNPM_HOME` 根目录 bin wrapper。
- profile 默认依赖声明补齐 6 个 bundle，fresh profile 保持 bundles=3 / deps=23。
- fresh profile 清理无对应 manifest 的孤儿 `cordis.patch.yml`。
- 新增 `PATCH-MANIFEST.json`（401 packages / 8382 files）并打包进 HAP，发布门禁校验通过。

### 包卫生与验证

- 公开未签名 HAP 不含个人证书、私钥、Profile、设备 UDID、账号或用户数据。
- 最终 HAP 共 177 个唯一条目，无重复条目、无探针/诊断脚本、无运行日志、无 `.pyc`/`__pycache__` 残留。
- 未签名 HAP 无 HAP 签名块，`hap-sign-tool verify-app` 返回 `signature not found`（符合未签名包预期）。
- 同源代码 0.4.1-alpha.1 已在设备 80（HarmonyOS 7.0.0.130 / API 26）完成安装与启动回归；0.4.3 仅更新版本号 0.4.3/153 并清理调试遗留。

## 旧版说明

- 0.4.0 → 0.4.2 更新说明见 [`RELEASE-0.4.2.md`](RELEASE-0.4.2.md)。
