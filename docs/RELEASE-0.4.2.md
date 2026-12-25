# DSH HarmonyOS 0.4.2 — 未签名安装包更新说明

- Release: `v0.4.2`
- Asset: `DSH-HarmonyOS-0.4.2-unsigned.hap`
- 大小: `181,420,952` 字节
- SHA-256: `96a3c7b9a5998e3ac9e6de9c46e36890281c7ba0c74902d43bacd027afcd6f0b`
- 包身份: `dev.dackll.forge` / vendor `dackll` / `DSH HarmonyOS` / versionName `0.4.2` / versionCode `151`
- 构建: release 未签名 HAP（`debug=false`、`buildMode=release`、phone）
- 权限: 完整 20 项声明（原有 19 项 + `MICROPHONE`；8 项受限 ACL 不变）

## 从 0.4.0 升级

- 0.4.0 与 0.4.2 的包名均为 `dev.dackll.forge`，0.4.2 使用更高的 versionCode `151`。
- 在轻启·安装器中直接更新，或使用与 0.4.0 相同的签名证书/Profile 覆盖安装，可保留应用私有数据；外部工作区/用户文档不受影响。
- 若使用不同证书/Profile 签名，系统会拒绝覆盖安装，需要先备份并卸载旧应用；这是 HarmonyOS 签名校验行为，与包内容无关。

## 0.4.0 → 0.4.2 变更

### 核心与界面

- DSH 核心 `0.3.0-rc.3` → `0.4.0-alpha.1`。
- 新版插件管理界面：`我的 / 发现`、插件导航、搜索插件名称、插件详情与配置页、内置/连接器/实验性插件分组。
- 对齐上游 0.4.0-alpha.1 的默认关闭策略：可选插件与连接器默认关闭，按需启用。
- 权限：原有 19 项 + `MICROPHONE`（语音输入/朗读），共 20 项，不删减已有权限。

### 工具与兼容

- pnpm 升级到 11.29.1；根修共享文件系统上 `store/v11/projects` 降级为目录后二次 add/remove 的 `EISDIR` 错误（`replaceProjectLink` 清理降级目录后重建链接）。
- 移除硬编码 store 的 pnpm wrapper。
- 企业微信 CLI wrapper 只清 `~/.config/wecom/{cache,logs}` 与 `~/.cache/wecom`，保留用户配置/凭证；日志迁移到临时目录。

### 可观测性与稳定性

- 启动遥测保留上一份为 `dsh-startup.json.prev`。
- host 日志增加 ISO 时间戳。
- 移除 `__DSH_TRIM_SESSIONS__` 占位分支。
- 内存治理阈值/回收日志优化，显式 GC 使用异步 major GC（支持时）。
- 私有目录与编译缓存权限加固改为一次性 marker，避免每次启动全量遍历。

### 覆盖安装与自动清理

- 覆盖安装是完整 HAP 替换（非增量差分包）；轻启/系统安装完成后保留应用私有数据，再启动新版本。
- 0.4.2 首次启动清理旧 0.4.0 运行时：`/runtimes/l`、`/runtimes/commands-r081`、旧工具链 `ohos-tools-data-adc5e20f5f99e67d`、`tools-5fc5824096ae3373`，以及旧解析缓存 `esm-resolve-cache.bin` / `runtime-resolution-*`。
- 旧运行时目录先改名 `.legacy` 释放解析路径，5 秒后异步递归删除；固定使用新版 `/runtimes/n`。
- 用户数据不受影响：`dsh-home` 下的会话/设置/storages 与外部工作区文件均保留。

## 实机核对（设备 80）

- 用测试签名的 0.4.0 安装 `dev.dackll.forge`，再以相同签名证书/Profile 使用 `bm install -p` 覆盖安装 0.4.2（无卸载）。
- 升级前后 `installTime` 不变，versionCode 由 149 变为 151；上一份 0.4.0 启动遥测保留为 `dsh-startup.json.prev`。
- 新包启动正常，页面检测到 `发送消息`、`选择工作区`、`请选择模型`、`探索未至之境`，无后端启动失败；升级后首次可交互约 4865 ms，随后冷启动约 2277 ms。
- 测试包未包含任何个人证书、Profile、设备 UDID、账号或用户数据；公开未签名 HAP 已去除签名材料。
