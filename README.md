# OpenClaw Astr 助手插件（QQ / V1.1）

## 仓库边界
- 本仓库仅包含 Astr 插件代码：`main.py` / `_conf_schema.json` / `metadata.yaml`。
- 后端部署与 sidecar 模板在独立仓库：
- `https://github.com/wangyingxuan383-ai/openclaw-astr-assistant`

## 命令
- `/助手 <任务>` 或 `助手 <任务>`（裸命令必须“前缀+空格”）
- `/助手 诊断`
- `/助手 会话重置`
- `/助手 模型导出JSON`
- `/助手 帮助`
- `/助手 确认 <token>`

## V1.1 新增能力
- `/助手 模型导出JSON` 导出后可自动推送到后端模型同步接口。
- 新增本地工具 `backend_exec_job`（L3+），可桥接后端 Codex 异步执行器。
- `/助手 诊断` 增加后端探测、后端执行器状态、最后模型推送状态。
- 后端 `/web/models` 新增按钮式“一键拉取 Astr 配置”（主路径失败自动回退导出文件）。

## 触发与鉴权
- 默认仅 Astr 管理员或 `whitelist_user_ids` 可触发。
- 群聊默认不触发；仅 `whitelist_group_ids` 且触发者为管理员/白名单时触发。
- 未授权默认静默（`silent_unauthorized=true`）。

## 权限分级
- `L0`: 普通对话
- `L1`: 只读 Astr 状态/配置摘要/能力目录
- `L2`: 可执行 Astr 命令与 Astr 工具
- `L3`: 主机操作（非 root 预期）+ 后端执行器桥接
- `L4`: root 级动作

## 安全策略
- 执行链固定：权限校验 -> 黑名单校验 -> 高危确认 -> 执行 -> 审计。
- 黑名单维度：`blacklist_plugins` / `blacklist_commands` / `blacklist_tools` / `blacklist_shell_patterns`。
- 高危确认默认开启：命中高危动作后返回 token，需 `/助手 确认 <token>` 才可执行。
- 默认确认模式：`confirm_mode=strict_bound_once`（动作+参数+会话强绑定，单次消费）。
- 审计日志：`data/plugin_data/astrbot_plugin_openclaw_assistant/audit.jsonl`（追加写入）。

## 资源保护
- 运行并发固定为 `1`（`max_parallel_turns` 仅兼容保留，诊断中会显示是否被钳制）。
- 可用内存 `<512MB`：拒绝图片/大文件/重任务。
- 可用内存 `<350MB`：强制降级为只读（L1）。

## Root 运行说明
- 若插件进程本身是 root：
- `host_exec` 在 L3 会尝试自动降权到非 root 用户执行。
- `host_file_op` 在 L3 会被安全门禁直接拒绝，避免“名义 L3、实际 root 写盘”。
- 需要 root 写盘能力时，请将权限提升至 `L4`。

## 网关配置（插件侧）
至少配置：
- `gateway_primary_url`（建议 `http://127.0.0.1:18789`）
- `gateway_bearer_token`
- `gateway_agent_id`

可选：
- `gateway_backup_url`（不配则主网关故障时直接失败）
- `tool_call_timeout_seconds`（`astr_exec_tool` 超时控制，默认 45s）
- `confirm_mode`（`strict_bound_once` / `legacy_scope_ttl`）
- `command_conflict_policy`（`reject` / `first_match_legacy`）

## 后端服务配置（插件侧）
- `backend_api_url`（默认 `http://127.0.0.1:18889`）
- `backend_api_token`（对应 backend-service 的 `BACKEND_API_TOKEN`）
- `backend_request_timeout_seconds`（默认 15）
- `model_sync_auto_push`（默认 true）
- `executor_backend_enabled`（默认 true）
- `executor_wait_timeout_seconds`（默认 45）
- `executor_poll_interval_seconds`（默认 2）
- `executor_allow_global_workdir`（默认 true）

说明：
- 模型同步只上传 provider 元数据，不上传密钥。
- 当前版本仅启用 Codex 执行器，Gemini 保留占位。

## 运行目录（独立后端路径）
建议统一根目录：`/root/openclaw-assistant-backend`

需要的关键文件/目录：
- Sidecar：
- `/root/openclaw-assistant-backend/openclaw_sidecar.compose.yml`
- `/root/openclaw-assistant-backend/openclaw_sidecar.config.json5`
- `/root/openclaw-assistant-backend/data/openclaw_home`
- `/root/openclaw-assistant-backend/data/openclaw_workspace`
- 后端服务：
- `/root/openclaw-assistant-backend/backend-service`
- `/root/openclaw-assistant-backend/data/backend_state.db`
- `/root/openclaw-assistant-backend/logs/backend/`

## 诊断排障要点
`/助手 诊断` 会显示：
- 并发钳制状态（配置值 vs 实际值）
- Responses 端点状态（`auth_failed` / `responses_endpoint_not_enabled_or_not_found` / `network_or_unreachable`）
- 后端探测状态（`auth_failed` / `backend_unreachable` / `backend_timeout` / `backend_not_found`）
- Node 版本告警、执行器探测、熔断状态与拦截计数
- 最后模型推送结果（时间、trace_id、provider_count、错误码）

常见错误码：
- `auth_failed`: token 不一致或缺失
- `command_ambiguous`: 命中多个同名命令，需补 `plugin_name`
- `responses_endpoint_not_enabled_or_not_found`: sidecar 未开启 responses 端点
- `backend_unreachable`: 后端地址未配置或无法连接
- `executor_not_available`: 后端执行器不可用（如 Codex 未安装）
