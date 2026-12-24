# 导入工作簿、openLCA 与过程 JSON 文档

## 转为过程 JSON 文档再编辑（推荐）

三选一，指定新的绝对输出路径：

```bash
tinker draft-upr-convert --file /work/upr.xlsx --datasource HiQLCD --out-file /work/process.json --json
tinker draft-export --draft-id ID --out-file /work/process.json --json
tinker process-export --process-id ID --out-file /work/process.json --json
```

- `draft-upr-convert` 为离线转换；`draft-export` / `process-export` 读取编辑器。注意 `draft-show --out-file` 保存的是快照，不是过程文档。
- 三者返回 `ok: true`（退出码 `0`）仅表示文件已写出（哪怕文档尚不完整）。先逐项检查并修复 `data.issues`，再执行 `data.next` 交给编辑器校验。
- 返回 `ok: false` 表示导出未完成，需检查输入并更换新的可写路径。
- 编辑前先审阅 `data.unmapped`：工作簿单元格按表名与 1-based 行列标注；导出按字段指针标注。多张 `P-` sheet 会合并为一张交换表，需补回缺失的建模字段。

### 背景数据引用写法

对每条背景交换项，可直接原样粘贴 `environmental-data search` 返回的 `datasetRef` —— Tinker 会调用 `PATH` 上的 `environmental-data lookup` 解析 `id`、`source.version` 与 `systemModel.code`。

也可显式同时提供三项：`background_id`、`data_version`、`system_model`（替代 `datasetRef`）。只给 ID 可能命中多版本：

- 遇 `background_data_ambiguous`：从 `data.issues[].allowed` 明确选择目标版本与模型。
- 遇 `background_data_not_found`：重新检索。
- 创建后务必核对 `data.readback.rows[].differences`。

```bash
tinker draft-create --file /work/process.json --validate-only --json
tinker draft-create --file /work/process.json --json
tinker draft-show --draft-id RETURNED_ID --json
```

## 原生 UPR `.xlsx` 直接上传

仅当请求方只提供了工作簿且明确要求走编辑器原生导入时使用：

```bash
tinker datasources-list --json
tinker draft-upr-check --file /abs/path/UPR.xlsx --datasource ID --json
tinker draft-upr-import --file /abs/path/UPR.xlsx --datasource ID --json
```

- `draft-upr-check` 仅校验 sheet 名、身份与数据源列表，**不校验单元格值、业务规则、引用或服务端细分权限**。
- `draft-upr-import` 会在个人草稿盒新建草稿并可能写入关联资源，但不会提交到工作空间。导入后用 `draft-show` 回读 `draft_id`。
- 失败或超时可能处于未知状态：先跑 `draft-upr-receipt` / 检查草稿列表，不要自动重试上传。

## 从零创建并提交数据集的完整步骤

1. 跑 `tinker doctor --offline --json`、`tinker whoami --json`、`tinker datasources-list --json`，以及 `product-categories-search` 查参考产品 CPC 编码。
2. 按 JSON Schema（`"$schema": "https://download.hiq.earth/cli/tinker/schemas/process-document.schema.json"`）编写过程 JSON 文档（也可直接传 openLCA JSON-LD Process，结果在 `data.document` 与 `data.unmapped`）：
   - 必填：`datasource`、`basic.product`、`basic.reference_product`、`basic.lci_method`、`exchanges`；仅当参考流尚不存在时需 `product_category_code`。
   - `lci_method` 必须依建模方法显式选择，不得套用默认值。
   - `exchanges` 每行含 `data_item`、`category`、`value`（单位参考产品产量）、`unit`；排放按分类（`大气排放`、`水体排放`、`土壤排放`）区分，且 `basic.reference_product` 须等于某一「产品」行的 `data_item`。
3. 反复运行 `draft-create --file ABS_PATH --validate-only --json` 直至清空 `data.issues`；查看 `data.data_items_missing`（写入时将新建的数据项）。
4. 运行 `draft-create --file ABS_PATH --json` 创建草稿并检查 `data.readback.rows`。写入支持幂等：通过 `data.request_id`（或显式 `--request-id`）重跑会返回同一草稿（`data.replayed: true`），不会重复创建。
5. 修复 `matches: false` 的行后，运行 `draft-submit --draft-id ID --validate-only --json` 查看提交校验问题；确认无误后执行 `draft-submit` 写入工作空间，记录 `process_id`。
6. 运行 `process-trial-calculate --process-id ID --json`；仅在获得点名该过程的明确授权后，再执行 `process-submit-review`。提交评审会通知评审人员，但不等于通过或发布。
