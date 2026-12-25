# DSH HarmonyOS 0.4.2 — 未签名安装包更新说明

- Release: `v0.4.2`
- Asset: `DSH-HarmonyOS-0.4.2-unsigned.hap`
- 大小: `181,420,656` 字节
- SHA-256: `f93803c94917aab2754d92110c6a23526a8362d3fca5340777cc3f00d227585d`
- 包身份: `dev.dackll.forge` / vendor `dackll` / `DSH HarmonyOS` / versionName `0.4.2` / versionCode `151`
- 构建: release 未签名 HAP（`debug=false`、`buildMode=release`、phone）
- 权限: 完整 20 项声明（原有 19 项 + `MICROPHONE`；8 项受限 ACL 不变）

## 从 0.4.0 升级

- 0.4.0 与 0.4.2 的包名均为 `dev.dackll.forge`，0.4.2 使用更高的 versionCode `151`。
- 在轻启·安装器中直接更新，或使用与 0.4.0 相同的签名证书/Profile 覆盖安装，可保留应用私有数据；外部工作区/用户文档不受影响。
- 若使用不同证书/Profile 签名，系统会拒绝覆盖安装，需要先备份并卸载旧应用；这是 HarmonyOS 签名校验行为，与包内容无关。

## 0.4.2 变更

- 修复 pnpm 11 在共享文件系统上 `store/v11/projects` 符号链接降级为目录后，二次 add/remove 触发 `EISDIR` 的根因（内置 pnpm 的 `replaceProjectLink` 处理），并移除硬编码 store 的 pnpm wrapper。
- 企业微信 CLI wrapper 只清理 `~/.config/wecom/{cache,logs}` 与 `~/.cache/wecom`，保留 `config.json`/凭证等用户配置；日志目录迁移到临时目录。
- 启动遥测在写入新 `dsh-startup.json` 前把上一份保存为 `dsh-startup.json.prev`。
- host 日志每行增加 ISO 时间戳。
- 移除 `__DSH_TRIM_SESSIONS__` 占位分支。
- 私有目录与 Node 编译缓存权限加固改为一次性 marker，避免每次启动重复遍历。
- 权限在 0.4.0 的 19 项基础上补充 `MICROPHONE`（语音输入/朗读等本地功能），不删减现有权限。
- 覆盖升级时清理旧 0.4.0 的 `/runtimes/l`、旧解析缓存与旧 profile 核心包副本，固定解析新版 `/runtimes/n`，确保 0.4.0 用户升级后插件页为 0.4.2 新界面，同时保留会话与配置数据。

## 实机核对（设备 80）

- 用测试签名的 0.4.0 安装 `dev.dackll.forge`，再以相同签名证书/Profile 使用 `bm install -p` 覆盖安装 0.4.2（无卸载）。
- 升级前后 `installTime` 不变，versionCode 由 149 变为 151；上一份 0.4.0 启动遥测保留为 `dsh-startup.json.prev`。
- 新包启动正常，页面检测到 `发送消息`、`选择工作区`、`请选择模型`、`探索未至之境`，无后端启动失败；升级后首次可交互约 4911 ms，随后冷启动约 2277 ms。
- 测试包未包含任何个人证书、Profile、设备 UDID、账号或用户数据；公开未签名 HAP 已去除签名材料。
