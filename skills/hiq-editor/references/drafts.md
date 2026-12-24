# 草稿盒工作流（Drafts）

草稿盒存放尚未进入工作空间的未完成数据集。草稿保存不做完整性校验，可分多次补充保存，最后一次提交到工作空间。

## 联系人与文献来源附件

- **联系人查询**：用 `persons-search --name NAME --json` 或 `persons-search --email EMAIL --json`，翻看全部页并核对区分字段；有歧义交由用户决定。编辑器的 `dataSetGeneratorId`/`dataSetGenerator`、`dataSetDocumentorId`/`dataSetDocumentor` 对应类型设为 `"0"`；所有者 `ownerContactId` 与 `ownerContactName` 为顺序一致的 JSON 数组字符串。
- **新建联系人**：仅在本人决定并指定字段时，用本人身份先跑 `person-create --validate-only` 再加 `--confirm`。创建不自动关联账号或改动草稿，且回执不含联系人 ID，创建后须再查候选核实。结果未知时不要重试，先检索核对。
- **文献来源与附件**：将原始凭证下载到本地后，先跑 `source-search --title TITLE --json`（或 `sources-search --title TITLE --json`，可加 `--classification`，如 `DATA_SET_FORMATS` 用于 `managementInformation.dataSetFormatSourceId`）。缺失时依次 `source-create --title ... --classification ... --first-author ... --publication-type ...` 和 `source-attach --source-id ID --file ABS_PATH --confirm`，再跑 `source-show --source-id ID --json` 核对 `data.source.attachment`。每条数据项须填 `source_id`（多个 UUID 以逗号分隔），仅填 `description` 不够。

## 审批状态与未知导入回执

- 遇 `draft_import_outcome_unknown` 时，按返回提示跑 `draft-upr-receipt`（带原 request ID）查结果，**不要重新上传**。
- `review-history --process-id ID --json` 查审批状态与首次提交时间（传工作空间过程 ID，不是草稿 ID）。
- `review-status --application-id ID --json` 用 `review-history` 返回的 `application_id` 查详情；决策看 `approval_status`，不要仅靠已完成/必需责任人数推断。`submitted_by_me` 指本轮正式提交而非本地草稿，`null` 表示未指派。
- `drafts-list` 与 `draft-show` 返回 `workspace_process_status` 与 `active_approval_status`（`PENDING`/`REVIEWING`）；`last_submit_time` 指提交到工作空间的时间，不是提交评审时间。

## 草稿分节与补丁规则

`draft-show` 返回编辑器原生的四个分节：`basicInformation`、`modelingAndValidation`、`managementInformation`、`uprProcessData`（含 `processDataList` 数组）。

- `draft-save --patch @FILE` 只传变更分节：**对象递归合并，数组（含整个 `uprProcessData`）整组替换**。
- 必须传读取时的 `--snapshot-version N`；遇 `snapshot_conflict` 说明期间有人保存过，须重新读取后重放修改。多子 Agent 协作收集数据时，由单一协调者统一保存。
- `process-update --process-id ID --patch @FILE` 与 `draft-save` 使用相同分节名（每次更新一页），可用 `tinker describe process-update --full` 查看可写键。记录 ID、归属、时间戳、版本和评审字段只读。
- 特殊编码字段：`industryIds`（逗号分隔）、`industrySelections`（按体系作键）、`nameExtend`（JSON 字符串对象）、`completenessElementaryFlows` 与 `complianceDeclarations`（JSON 字符串数组）。联系人须成对传 ID 与姓名。
- `draft-submit` 首次提交会在工作空间创建过程，后续提交会更新该过程。`draft-delete` 仅删草稿，保留工作空间过程。

## 分享草稿链接（仅 CLI）

```bash
tinker drafts share DRAFT_ID --ttl-hours 72 --json
tinker drafts unshare SHARE_TOKEN --json
```

- 默认有效期 72 小时，允许整数 `1`–`720`。返回 `data.url`、`data.expiresAt`（UTC）与用于撤销的 `data.token`。
- 默认域名为 `https://editor.hiqlcd.com`；自定义/UAT 环境取 `HIQ_EDITOR_API_URL` 的 origin。
- 撤销时传 `drafts share` 返回的 `share token`，不要传草稿 ID 或登录凭据。分享不会提交草稿。

## 补全草稿中的流（Flow）

在 `draft-show` 快照的 `uprProcessData[].processDataList[]` 中，已独立核实某行流 ID 后，**必须将同一个流 ID 同时写入 `flow` 与 `lciElementId`**（保存不会自动同步二者）：

- 仅两者均为空时提交校验才报 `/flow` 缺失；存在 `lciElementId` 时必校验 `unitGroupId`。
- 实际提交以 `lciElementId` 解析流并核对其单位组，须同时核对 `unitId` 与 `unitGroupId`。产品与副产品必须是有效的产品流或废物流。
- 保存仅改草稿快照；对已有工作空间过程执行 `draft-submit` 会按完整快照对账，**漏掉的分节或行会被删除**。更换流还可能移除既有流属性关联。

标准流程：

1. `tinker draft-show --draft-id "$DRAFT_ID" --out-file "$SNAPSHOT" --json` 导出快照并记录 `snapshot_version`。
2. 保留完整 `uprProcessData` 与所有未改动行，仅修改目标行的 `flow`、`lciElementId`（及必要时的 `unitId`/`unitGroupId`）。
3. `tinker draft-save --draft-id "$DRAFT_ID" --snapshot-version "$VERSION" --patch "@$PATCH" --validate-only --json` 做本地合并预览。
4. 确认后去掉 `--validate-only` 执行保存。
5. 再次 `draft-show` 导出并对比快照版本、目标字段和未改动行。
6. 执行 `tinker draft-submit --draft-id "$DRAFT_ID" --validate-only --json` 跑服务端提交预检（保存预览不能替代提交预检）。
