# Tinker 领域命令与 Schema 约定

## 调用规则

- `tinker list --json` 列出全部可用命令；`tinker describe COMMAND --json` 返回 `inputSchema`、`outputSchema`、`errorSchema` 与最小 `example`。不要猜测字段名，先查再用。
- 每次调用均加 `--json`：
  - 成功 stdout 返回单条 JSON 信封：`{ok: true, command, text, data}`
  - 失败 stderr 返回：`{ok: false, kind, code, message, data}`
  - 退出码：`2` 配置/凭据 · `3` 参数或校验 · `4` 服务端拒绝 · `5` 传输/网络故障
- 标量参数用 flag（如 `--draft-id`、`--page-size`）；对象参数支持 JSON 字符串、`@/abs/path.json` 或 `--stdin`。`tinker call COMMAND --stdin --json` 可直接传入完整 JSON 请求体。
- 失败响应在 `data.issues` 列出所有输入问题（JSON Pointer、`code`、`message`，以及编辑器已知的 `allowed` 或名称候选）；`data.next` 指向建议的下一步命令。
- 数据源、地域、单位、数据项、分类和字典值均按名称传入；未知名称会返回候选项。

## 常用命令族

| 任务 | 命令 | 关键返回字段 |
|---|---|---|
| 检查多个过程的数据项 | `process-show --process-ids ID1,ID2` | `results[].process`、`exchanges`、逐 ID 错误 |
| 校验背景上游引用 | `background-locate --datasource-code CODE --data-version VERSION --process-id RECORD_ID --process-uuid ACTIVITY_UUID --system-model MODEL --json` | 先查 `data.found` 再取 `reference_flow_id` 与 `reference_unit`；为 `false` 时报告 `reason`，禁换版本 |
| 按名称或参考产品搜过程 | `processes-list --datasource NAME --keywords WORD1,WORD2` | `items[].id`、`name`、`status`、`location` |
| 查看草稿指定字段 | `draft-show --draft-ids ID1,ID2 --fields basicInformation.descriptionGeneral` | `results[].draft`、`data`、`missing_fields` |
| 保存简单字段变更 | `draft-save --draft-id ID --set 'basicInformation.descriptionGeneral=TEXT'` | `snapshot_version`、`changes`、`preflight` |
| 检索字典值 | `dictionary-search --menu technical_level` | `items[].id`、`code`、`name` |
| 校验草稿是否可提交 | `draft-submit --draft-id ID --validate-only` | `preflight.status`、`preflight.issues` |

即使 `--validate-only` 退出码为 `0`，也必须检查 `preflight.status`。需要完整原始分节时使用 `process-show --full`。数据项摘要不会回查商业背景库详情。

## 流单位组

用 `flows-search` 返回的流 `id` 执行（需 `BASIC_FLOW` 查看权限）：

```bash
tinker flow-properties-list --flow-id "$FLOW_ID" --json
```

在 `is_reference: true` 的条目上，使用 `associated_unit_group_id` 传入 `flows-search --unit-group-id`；若为 `null` 则单位组未知（注意 `unit_group_id` 属于属性本身，不是关联单位组）。

## 列表、分页与筛选

`datasources-list`、`processes-list`、`flows-search`、`data-items-search`、`product-categories-search`、`sources-search`、`persons-search`、`drafts-list` 均返回 `data.items`、`data.total` 与 `data.next_cursor`。

- 翻页：`--cursor <token>` 或 `--all` 拉全量。
- 筛选：`--fields id,name` 仅保留指定字段；`--where '{"calculated":false}'` 做字段等值过滤。
- 查数据项 ID 时使用 `data-items-search --keyword NAME --json` 并检查所有候选；返回的 `id` 是字符串数据项 ID，不是流 ID 或过程 ID。

## 背景引用定位要点

调用 `background-locate` 时，`dataSource`、`dataVersion`、`upElementId`、`upElementUuid` 和 `upElementSystemModel` 必须来自同一条引用。若缺版本号，用 `environmental-data lookup` 查询原 `datasetRef` 取 `source.version`。严禁传 `null` 或替旧 ID 自动选最新版本。

## 读与写命令

- **读**：`process-show`、`draft-show`、`draft-upr-check`。`draft-show --out-file ABS_PATH` 会写入 `{draft_id, snapshot_version, data}` 快照文件。
- **写**：`draft-upr-import`、`draft-create`、`draft-save`、`draft-submit`、`draft-delete`、`process-update`、`process-item-update`、`process-trial-calculate`、`process-submit-review`。
- 除 `draft-upr-import` 外，写命令均支持 `--validate-only`（不写入，`data.written: false`）。注意 `draft-save` 的预览仅做客户端合并，`draft-submit` 的预览会执行服务端提交校验。
- 写入结果返回 `data.written: true`；回读草稿快照用 `draft-show`。写入结果未知时先回读，再决定是否重试。

## 市场过程扩展

```bash
tinker market-options --json
tinker market-options --plan-id PLAN --json
tinker market-expand --plan-id PLAN --process-ids P1,P2 --location-ids L1,L2 --system-model CUT_OFF --json
```

先按请求的系统模型预览并逐项检查 `data.results`。获批后才加 `--confirm`；更新既有市场过程时附带 `--update-ids M1,M2`。必须逐项看状态而非只看顶层 `ok`。结果处于 `pending` 或状态未知时，先查 `process-show --process-id MARKET_ID --json` 与编辑器日志。确认计算失败后，仅对目标 `market_id` 执行 `process-trial-calculate --process-id MARKET_ID --json`，不要重跑扩展来重试计算。
