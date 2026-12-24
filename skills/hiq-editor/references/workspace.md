# 编辑工作空间过程与数据质量评分

## 数据质量评分（`dataQuality` / `backgroundDataQuality`）

- 活动数据质量评分用 `dataQuality`，背景数据质量评分用 `backgroundDataQuality`（个人草稿内放在 `item_background` 中）。二者都是将当前方法分组内每个指标编码映射到分值的对象。
- 评分前必须先查可选编码与分值：

```bash
tinker draft-show --draft-id DRAFT --quality-options --json
tinker process-show --process-id PROCESS --quality-options --json
```

- 每个指标编码选一个允许的分值；空分组表示不可用。省略分组保留原值，传 `null` 清空。**严禁把缺失评分补成 `1`。** 服务端在保存时校验级别并计算总分。

## 优先编辑草稿，必要时直接改工作空间过程

对尚无草稿的草稿态工作空间过程，使用 `process-update`（单分节）或 `process-item-update`（单项数值/描述/上游），**先加 `--validate-only` 预览，确认后再写入**。

- 修改数量须同时显式传入 `val` 与 `unitId`（不做自动换算）；保留原数量则两者同时省略。
- 保留原上游则省略 `background`；更换上游须传入作者选定的精确 `background_id`、`data_version`、`system_model`，不得按名称猜测。关联流必须与参考流一致。预览仅展示请求坐标，服务端保存时才校验兼容性。

```bash
# 改工作空间过程单项
tinker process-item-update --process-id PROCESS --item-id ITEM \
  --patch '{"val":1,"unitId":"UNIT_ID","background":{"background_id":"ID","data_version":"VERSION","system_model":"MODEL"}}' --json
tinker process-show --process-id PROCESS --full --json

# 改个人草稿单项（使用精确 snapshot_version 与 0-based 下标）
tinker draft-save --draft-id DRAFT --snapshot-version 3 \
  --patch '{"item_background":{"group_index":0,"item_index":1,"val":1,"unitId":"UNIT_ID","background":{"background_id":"ID","data_version":"VERSION","system_model":"MODEL"}}}' --json
tinker draft-show --draft-id DRAFT --json
```

保存后回读确认 `val`、`unitId`、`upElementId`、`dataVersion`、`upElementSystemModel` 均符合预期。改草稿 `item_background` 后无需立即提交。
