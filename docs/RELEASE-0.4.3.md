> **注意：0.4.3 旧包已下架，且存在 API 26.0.1 安装门槛与文档预览兼容问题。请使用 [`RELEASE-0.4.3.2.md`](RELEASE-0.4.3.2.md) 的 0.4.3.2 安装包。**

# DSH HarmonyOS 0.4.3 更新说明（0.4.2 → 0.4.3）

## 版本与下载信息

- 发布版本：`0.4.3` / versionCode `153`
- 应用包名：`dev.dackll.forge`（应用名 `DSH HarmonyOS`，图标/名称沿用 0.4.2 资源）
- 发布文件：`DSH-HarmonyOS-0.4.3-unsigned.hap`
- 文件大小：`213,933,671` 字节（约 204 MiB）
- SHA-256：`0dc02f731b4ef5174bd8bd577c2e567eebb3fed25a600289c906aef1cce8374d`
- 构建类型：HarmonyOS release 未签名 HAP（`debug=false`、`buildMode=release`、phone）
- 目标系统：**HarmonyOS 7.0+（API 26）**；`minAPIVersion` / `targetAPIVersion` = `26`（`260001026`）
- 编译工具链：`compileSdkVersion 26.0.1.130`，ArkVM `ark24.0.0.0`
- 权限：20 项声明，与 0.4.2 保持一致（未新增/删减）

## 升级与兼容说明

- 0.4.2（`0.4.2` / versionCode `151`）与 0.4.3 包名同为 `dev.dackll.forge`，0.4.3 versionCode 更高。
- **0.4.3 最低系统要求由 API 18 提升为 API 26（HarmonyOS 7.0+）**；运行 API 18/较旧 HarmonyOS 的设备无法直接安装 0.4.3，请停留在 0.4.2。API 26 设备升级前建议先备份应用数据。
- 在 API 26 设备上，使用与 0.4.2 相同的签名证书/Profile 覆盖安装，或在轻启·安装器中直接更新，可保留应用私有数据（会话、设置、storages、凭据）与外部工作区文件。
- 使用不同证书/Profile 签名会因系统签名校验无法覆盖安装，需要先备份并卸载旧应用。
- 覆盖安装为完整 HAP 替换（非增量差分包）；升级后首次启动需要部署新版本运行时，耗时可能比普通冷启动长。

## 0.4.2 → 0.4.3 主要变更

### 一、DSH 核心升级至 0.4.1-alpha.1

- 核心由 `0.4.0-alpha.1` 升级到 `0.4.1-alpha.1`，401 个 `@deepseek-ai` 包版本与上游对齐。
- 随上游新增/启用：本地 Shell 提供方重构、会话搜索（含 SQLite 后端）、`dsh-shell-local`、`dsh-tool-cua`、Claude Code / Codex 子代理、DeepSeek 账号通知、侧栏代码/文本预览、Auto 模式按回复审查、CUA 预设与 pi-ai 1.12 模型目录更新。
- 会话语义对齐上游：Web/桌面端默认使用智能体（PTC）模式；聊天模式/传统模式按上游规则显示与启用。
- 平台适配：恢复官方 `dsh-api-remotes` 即时挂载，修复升级到 alpha1 后必需客户端条目等待远程服务导致的启动握手失败；恢复被旧清理规则误删的 `dsh-workspace/lib/types/spec.js` 与 MCP SDK `spec.types.js`；修正 `dsh-fs-local` 历史遗留的工作区路径；`pack.info` 与 `module.json` 版本信息同步。

### 二、会话模式与设置界面修复

- **修复“设置 → 会话模式”切换**：
  - 智能体 / 聊天 / 传统模式点击后立即选中，不再出现旧列表响应覆盖乐观状态导致跳回。
  - 修复切换请求乱序与重复加载覆盖：引入代次校验和 `pendingDefault` / `pendingChatEnabled` / `pendingLegacyEnabled` 进行中状态覆盖，加载结果按最新操作合成。
  - 高级设置开关与“创建自定义模式”按钮不再因保存状态被禁用而闪烁；快速连续操作通过串行写入队列按顺序提交，写入失败时回滚。
- **修复模型设置**：恢复官方 `pi-ai` 同步加载实现，解决“添加模型提供商 / 自定义模型 API”灰色不可点、协议列表缺失的问题。
- **界面细节**：
  - 修复欢迎页暂态输入卡片的虚线边框闪烁。
  - 修复英文界面“添加自定义 API”两个选项卡溢出。
  - 修复底部统计栏中英文单行排版与字号：中文使用紧凑字号（约 12px），英文进一步缩小并保持单行不换行。
  - 修复深色主题冷启动白屏/闪黑：启动阶段按已保存主题设置系统 ColorMode 与窗口背景，并在启动 HTML 上同步 `dsh-boot-dark` 类。
- 清理设置页遗留的调试浮层（`dsh-settings-debug`）。

### 三、工具、终端与运行稳定性

- **终端大输出洪峰**：
  - 终端控制器增加 follower drain / `waitForCapacity` 背压，关闭时正确唤醒等待者。
  - Host 与浏览器传输改为**字节窗口流控**（Host 1 MiB 窗口 + 每项 4 KiB 开销 + 单超大帧债务；浏览器按实际字节归还，队列上限 16 MiB），替代容易在多个 1 MiB 终端块下失效的按条数 credit。
  - 已在设备回归中通过 3 MB 与两次 8 MB `yes` 输出洪峰；洪峰不报 `Native stream consumer stalled`，结束后终端仍可执行命令。
- **工作线程与子进程**：
  - 限制运行中的 `worker_threads.Worker` 数量（硬上限 32，`DSH_WORKER_LIMIT` 可调），超限返回 `ERR_DSH_WORKER_LIMIT`，避免线程过多导致崩溃。
  - 原生子进程 provider 的并发任务上限由 64 降为 16 并排队，避免并发 spawn 阻塞宿主事件循环。
  - PTC / 并行工具调用默认值对齐为 10。
- **企业微信 CLI**：修补 `wecom-cli` 在 HarmonyOS 上因 `openat2` 触发 SIGSYS 的问题（静态补丁改为回退 `openat`）；wrapper 不再删除用户缓存/配置目录，也不劫持 `--help`，仅设置日志目录环境。
- **apk update 加速**：当 Alpine 源仍为旧默认阿里云源时自动切换为腾讯云镜像（用户自定义源不受影响）；设备实测 `apk update` 由超过 1 分钟缩短至约 2.6 秒，可列出约 28,526 个包。
- **pnpm 全局安装**：启动 pnpm 时自动创建 `$PNPM_HOME/global/5`，并允许在 `PNPM_HOME` 根目录写入 bin wrapper。
- **Profile 配置一致性**：
  - 默认依赖声明补齐 6 个 bundle：`client-ui-connectors`、`voice-input`、`read-aloud`、`session-search`、`subagent-claude-code`、`subagent-codex`；fresh profile 保持 bundles=3 / deps=23。
  - fresh profile 在缺少 manifest 时先清理孤儿 `cordis.patch.yml`；正常用户设置写入不受影响。
- **安全默认值**：
  - 默认审批策略为 `ask`，默认沙箱为 `workspace-write`；`danger-full-access` 预设的审批也改为 `ask`。
  - 本地凭据落盘改为 AES-256-GCM 加密（`dsh-credentials-encrypted:v1`，密钥文件权限 0600；旧明文凭据可读取并在下次写入时自动加密）。

### 四、平台与运行时架构更新

- 应用构建基线切换到 API 26 工具链（API 18 → API 26，ArkVM `ark24.0.0.0`）。
- 核心运行时由单个 `dsh-opt-core.tar.zst`（约 81.6 MB）+ `dsh-compile-cache.tar.zst` 改为 3 个分片 `dsh-opt-core-0/1/2.tar.zst`（约 14.2 / 15.4 / 16.1 MB），移除独立编译缓存归档；客户端预加载改为 `client-preload.json` + 核心内预加载组。
- 前端资源升级到上游 0.4.1-alpha.1（`index-v44a7eEM.js` / `index-am_p8ytg.css`），平台 `index.html` 精简为原生启动、安全区、主题桥与 3.5 秒思考行摘要 ticker。
- 原生运行时部署重构：
  - 新增/更新 `libdsh_deploy.so`、`libdsh_wire.so`、`libdsh_state.so`、`libdsh_tty.so`、`libdsh_exec.so`、`libdsh_linux_exec.so`、`libdsh_require_builtin.so`、沙箱 shim、命令与 git 封装库、`libnode.so.147`、`libonnxruntime.so` 等；HAP 原生库由 68 个增加到 103 个。
  - ArkTS 侧新增官方核心/运行时资源/carrier/基础环境/原生库别名部署模块，更新 `DshWeb`、`EntryAbility`、`prepareTools`、`registerWorkspace`、`startupMetrics` 等启动与部署流程。
  - 原生执行层加强 memELF 装载/清理、执行池与 prepared 缓存、wire v2、状态存储、终端行处理/TTY EOF、flock、CPU 亲和性与生命周期管理。
  - carrier 新增 `cleanup.mjs`、`df-compat.cjs`、`profile-index.cjs`、`session-index.cjs`、`session-list-cache.cjs`、`storage-index.cjs`，并更新 `host.mjs`、`ohos-compat.cjs`、`alpine.cjs`、`governor.mjs`、`r07-webserver.mjs` 与 `libdual_tty_linux.so`。
- 新增 `PATCH-MANIFEST.json`（401 packages / 8382 files，1105 modified / 420 added）并同时打包到 `rawfile/dsh-patch-manifest.json` 与 `carrier/patch-manifest.json`，作为发布门禁校验清单。

## 发布包卫生与实机验证

- 公开未签名 HAP 共 177 个唯一条目，无重复条目、无探针/诊断脚本、无运行日志、无 `.pyc`/`__pycache__` 残留。
- 包内不含个人证书、私钥、Profile、设备 UDID、华为账号或用户数据；未签名 HAP 无签名块，`hap-sign-tool verify-app` 返回 `signature not found`（未签名包预期结果）。
- 应用名称/图标/资源索引沿用 r249，未变更；20 项权限与 0.4.2 完全一致。
- 同源代码（r249 / 核心 `0.4.1-alpha.1`）已在设备 80（HUAWEI SGT-AL10 / HarmonyOS 7.0.0.130 / API 26）完成安装与启动回归；0.4.3 在此基础上仅更新版本号 `0.4.3/153` 并清理调试遗留。
- 已知限制：当前仅适配 phone；首次启动仍需部署运行时，冷启动性能与 0.4.2 同源优化保持同一水平，尚未完全达到 2 秒目标。

## 旧版说明

- 0.4.0 → 0.4.2 更新说明见公开仓库 `docs/RELEASE-0.4.2.md`。
