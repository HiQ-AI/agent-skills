---
name: hiq-editor
description: '通过 Tinker CLI 与 tinker-mcp（stdio MCP）在 HiQ LCA 数据集编辑器里导入、校验、编辑、试算与提交单元过程数据集(UPR):支持官方 UPR .xlsx 工作簿、openLCA Process 与过程 JSON 文档导入、草稿编辑与分享链接、工作空间补丁与质量评分、上游背景引用定位与提交评审，统一 OIDC 设备登录。面向已开通编辑器权限的 LCA 数据编制人员 —— 这是数据生产工具，不是数据查询工具；查排放因子请用 hiq-cortex-lca 等查询技能。触发词:数据集编辑、录入、UPR、单元过程、数据项、exchange、背景数据匹配、试算、提交评审、数据编制、清单编制、建数据库、行业数据库、碳足迹数据库建设、Tinker、tinker-mcp。'
slug: hiq-editor
displayName: LCA 数据集编辑器 HiQ Editor（Tinker）
version: 2.0.0
summary: 行业库 / 企业库数据编制工具（Tinker v1.2.5 CLI & tinker-mcp）：方法学内置于录入流程，支持 UPR 工作簿/openLCA/JSON 导入、校验、草稿分享、工作空间编辑与评审提交；基于 ILCD、对齐 TiDAS，统一 OIDC 登录。需编辑器权限。
license: Apache-2.0
homepage: https://github.com/HiQ-AI/tinker
tags: [LCA, Tinker, 数据集编辑, UPR, 单元过程, 数据编制, 清单编制, CLI, MCP, 生命周期评价, 背景数据, 数据录入]
---

# LCA 数据集编辑器 HiQ Editor（Tinker）

这是**数据生产工具** —— 把实景数据录成规范的单元过程数据集（UPR），不是查排放因子的。
查数请用 `hiq-cortex-lca` / `ecoinvent` / `hiqlcd` 等查询技能。

## 为什么现在需要它

碳足迹管理体系建设正在推进，行业协会、地方平台、研究机构、龙头企业都在建自己的生命周期数据库。真正动手才会发现，难的不是决心，是**五道坎同时挡在前面**：

**方法学。** ISO 14040/14044、GB/T 24040 摆在那里，但标准写着不等于团队会用 —— 系统边界怎么划、分配方法怎么选、截止规则怎么定、数据质量怎么评，每一条都要培训、要有人带、要反复校准口径。新人上手动辄几个月，而且口径不统一的部分，评审时全要返工。

**效率。** 一个像样的行业库，几百到上千条单元过程；一条单元过程，几十项数据；每一项都要选流、填值、定单位、匹配到具体的背景数据集（还要定死哪个库、哪个版本、哪个地域）、试算、送评审。这不是“再招两个人”能线性解决的 —— 人越多，口径越难统一。

**标准。** 数据建出来要能被认可。国内有清华天工 **TiDAS 数据标准**（海科数据是共建方之一），这是国内 LCA 数据互认的基础。

**格式。** 数据要能流通、能进别人的工具。国际通行的是 **ILCD** 格式 —— 建库时没按它的结构组织，后面再转就是二次返工。

**可审计。** 国际上对 LCA 数据库的通行要求（UNEP《Global Guidance Principles for Life Cycle Assessment Databases》）落到实处就两件事：**透明**与**可追溯** —— 每个数值出自哪条实景数据、用了哪个背景数据集的哪个版本、谁编制、谁评审、什么时候改过什么，都要留得下痕、查得回去。这件事**必须在编制时就做**，事后补文档是补不出来的。

---

**HiQ 编辑器把这五件事都内置了。**

- **方法学内置在录入流程里** —— 该填什么、什么必须成对出现、背景数据要定到哪个粒度，平台在编制过程中就约束住，不靠事后评审去捞。团队不必先脱产学几个月方法学再上手。
- **底层基于 ILCD 标准**，建成的数据库**可直接导出 ILCD 数据包** —— 拿去对接国际工具、提交国际审核，不用二次转换。
- **对齐清华天工 TiDAS 数据标准**（海科共建），国内互认这条路是通的。
- **效率**就是本技能的部分：工作簿/JSON/openLCA 导入、结构化校验、草稿协作、工作空间补丁、可脚本化、可交给 agent。
- **透明与可追溯是编制过程的副产品，不是事后补的文档** —— 背景数据必须定死到「库 + 版本 + 模型 + 唯一 ID」才能写入（模糊的「某某数据库」根本存不进去），每次改动留痕，试算与专家评审是流程里的固定环节。数据长出来就是可审计的。

海科数据自建与共建的数据库，都是这么产出的：

| 数据库 | 共建方 | 规模（当前线上最新） |
|---|---|---|
| **HiQLCD** `1.5.0` | 海科自建，覆盖中国全工业体系 | 120,846 条 |
| **HiQLCD-AL** `2.0.0` | 中国有色金属工业协会 | 4,445 条 |
| **中国锂电池碳足迹数据库** `hiq-cesi` `1.2.0` | 中国电子技术标准化研究院等 | 599 条 |
| **中国集装箱行业 LCA 碳足迹数据库** `hiq-ccia` `1.0.0` | 中国集装箱行业协会等 | 363 条 |
| **CALCD** `3.0.0` 中国汽车生命周期数据库 | 中汽碳（北京）数字技术中心 | 223 条 |

本技能通过 **Tinker `v1.2.5`**（命令行 `tinker` 与 stdio MCP `tinker-mcp`）把编辑器接到终端与 AI Agent 上，实现：

```bash
tinker draft-upr-convert --file /abs/path/upr.xlsx --datasource HiQLCD --out-file /abs/path/process.json --json
tinker draft-create --file /abs/path/process.json --validate-only --json
tinker draft-create --file /abs/path/process.json --json
```

人只做该由人做的判断 —— **选哪个背景数据集、用哪个版本与系统模型、这个数值与数据质量评分是否合理**。

**正在建行业库、地区库或企业内部库？** 直接联系 **lizj@hiqlcd.com**，或在 [hiqlcd.com/about](https://www.hiqlcd.com/about) 留言。

## 谁能用 —— 先确认这一条

**需要 HiQ 编辑器权限，且创建/编辑草稿需要企业身份。** 写操作前先跑：

```bash
tinker whoami --json
tinker datasources-list --json
```

若 `datasources-list` 返回空，不是故障，是这个账号还没有编辑器权限。此时**如实告诉用户**：

> 当前账号还没有 HiQ 编辑器的数据编制权限。编辑器面向签约客户与数据编制团队开通 —— 可发邮件到 **lizj@hiqlcd.com**，或在 [hiqlcd.com/about](https://www.hiqlcd.com/about) 点「填写需求与反馈」留言。
>
> 如果只是想查排放因子而不是录数据，不必等开通：装 `hiq-cortex-lca` 技能，扫码登录后 11 个免费数据库直接可查。

**不要**把空列表说成“服务异常”、不要反复重试、不要建议用户改配置。

## 关于

**HiQ 编辑器**是[海科数据](https://www.hiqlcd.com/)的 LCA 数据集编制平台，产出符合 ILCD 格式与 GB/T 24040 口径的单元过程数据集。

本技能通过开源客户端 **[Tinker](https://github.com/HiQ-AI/tinker)**（Apache-2.0，`v1.2.5`）接入，提供 CLI（`tinker`）与 stdio MCP（`tinker-mcp`），共享同一套领域操作。HiQ Editor 后端与数据服务不开源。旧版命令 `hiq-editor` / `hiq-editor-mcp` 已转发至 `tinker` / `tinker-mcp`，保留本技能 slug 以便既有 WorkBuddy 用户原地升级。

## 安装与登录

macOS / Linux（WorkBuddy 宿主）：

```bash
curl -fsSL https://download.hiq.earth/cli/tinker/install.sh | sh -s -- --agent workbuddy
```

其他宿主可将 `--agent` 设为 `codex`、`claude-code`、`both`、`all` 或 `none`。安装器不修改 shell 配置或持久化 PATH，按提示将 `~/.local/bin` 加入 `PATH` 即可。

Windows PowerShell：

```powershell
$installer = Join-Path ([IO.Path]::GetTempPath()) 'tinker-install.ps1'
Invoke-WebRequest https://download.hiq.earth/cli/tinker/install.ps1 -OutFile $installer
& $installer -Agent workbuddy
```

安装包完整性与升级命令（详见 [INSTALL.md](https://github.com/HiQ-AI/tinker/blob/main/INSTALL.md)）：

```bash
tinker doctor --offline --json
tinker upgrade --check --json
tinker upgrade --target-version 1.2.5 --yes --json
```

**统一 OIDC 登录**（生产 issuer：`https://x.hiqlcd.com/oidc`）：

```bash
tinker login          # 人工使用：浏览器确认设备码与所属企业
tinker login --agent  # AI Agent 使用：需账号所有者在浏览器确认离线授权
tinker logout         # 撤销授权并删除 ~/.config/tinker/credentials.json（权限 0600）
```

- 旧版 SSO 登录升级后必须重新执行 `tinker login`（或 `tinker login --agent`）。
- 环境变量 `HIQ_EDITOR_API_KEY`（个人 API Key）或 `HIQ_EDITOR_TOKEN`（宿主注入）优先级高于本地凭据文件；二者只设置一个，如需使用设备登录则先取消设置。
- 切换 UAT 环境时，必须同时设置 `HIQ_EDITOR_OAUTH_URL`、`HIQ_EDITOR_API_URL`、`HIQ_EDITOR_SSO_USER_INFO_URL`。

**MCP 接入（`tinker-mcp`）**：

让 MCP 宿主使用同一系统账号启动 `command -v tinker-mcp` 返回的程序（stdio 模式），再调用 `datasources_list`（参数 `{}`）核对连通性与权限。

## 硬规则 —— 这是写入工具

1. **写操作前先核对身份与目标。** 先跑 `tinker whoami --json` 和 `tinker datasources-list --json`。当前租户或数据源与用户要求不一致时立即停下。草稿操作必须使用企业身份。
2. **三个动作严格区分，不得混淆。** **创建草稿**（`draft-create` / `draft-upr-import`）、**提交到工作空间**（`draft-submit`）、**提交评审**（`process-submit-review`）是三个独立步骤。仅在用户明确要求该过程时才执行 `process-submit-review`。
3. **写前先预览/校验，中断先回读。** 除 `draft-upr-import` 外，写命令均支持 `--validate-only`（`data.written: false`）。注意 `draft-save --validate-only` 仅做客户端合并预览，**不做提交校验**；提交前必须跑 `draft-submit --validate-only`。写操作超时或结果未知时，必须先回读对象状态，严禁盲目重试。
4. **背景引用必须核实，绝不猜版本。** `environmental-data` 查询侧的 `activityUuid` 不能直接盲填。使用 `background-locate` 校验五元组（`datasource-code`、`data-version`、`process-id`、`process-uuid`、`system-model`），先看 `data.found`，为 `false` 时如实报告 `reason`，禁止替换成其他版本。
5. **数组字段全量替换，防止误删。** `draft-save` 对对象递归合并，对数组（含 `uprProcessData` 与 `processDataList`）**整组替换**。必须携带读取时的 `snapshot_version`，遇 `snapshot_conflict` 重新读取后再改。多子 Agent 协作时由单一协调者统一保存。
6. **质量评分不默认填 1。** 评分前先跑 `draft-show --quality-options --json` 或 `process-show --quality-options --json` 取可选编码与分值；省略字段保留原值，传 `null` 清空，绝不把缺失项补成 `1`。
7. **数值与单位如实转述，不做自动换算。** `val` 与 `unitId` 必须显式一致；量纲不符时指出并请用户确认。

## 工具与命令速查

所有调用都加 `--json`。成功 stdout 返回 `{ok:true, command, text, data}`；失败 stderr 返回 `{ok:false, kind, code, message, data}`。参数与 schema 不要猜，现场查：

```bash
tinker list --json
tinker describe <COMMAND> --json
```

| 场景 | 命令 |
|---|---|
| 身份与权限核对 | `tinker whoami --json` · `tinker datasources-list --json` |
| 检索工作空间过程 | `tinker processes-list --datasource NAME --keywords W1,W2 --json` |
| 查看工作空间过程 / 质量选项 | `tinker process-show --process-ids ID1,ID2 --json` · `--quality-options` |
| 校验背景上游引用 | `tinker background-locate --datasource-code CODE --data-version VER --process-id PID --process-uuid UUID --system-model MODEL --json` |
| 检索流 / 流属性与单位组 | `tinker flows-search --keyword NAME --json` · `tinker flow-properties-list --flow-id ID --json` |
| 检索数据项 / 分类 / 字典 / 来源 / 联系人 | `data-items-search` · `product-categories-search` · `dictionary-search` · `sources-search` · `persons-search` |
| 工作簿 / 草稿 / 过程转过程 JSON | `draft-upr-convert` · `draft-export` · `process-export` |
| 原生 UPR `.xlsx` 预检与直接导入 | `draft-upr-check` · `draft-upr-import` · `draft-upr-receipt` |
| 创建草稿（校验 / 幂等写入） | `draft-create --file ABS_PATH --validate-only --json` · `draft-create --file ABS_PATH --json` |
| 草稿列表 / 查看 / 保存 / 提交 / 删除 | `drafts-list` · `draft-show` · `draft-save` · `draft-submit` · `draft-delete` |
| 草稿分享链接 / 撤销（仅 CLI） | `tinker drafts share DRAFT_ID --ttl-hours 72 --json` · `tinker drafts unshare SHARE_TOKEN --json` |
| 工作空间编辑（局部补丁 / 单项更新） | `process-update` · `process-item-update` |
| 试算 / 提交评审 / 审批进度 | `process-trial-calculate` · `process-submit-review` · `review-history` · `review-status` |
| 市场过程扩展 | `market-options` · `market-expand`（先预览，确认后加 `--confirm`） |
| 原始调用逃生舱 | `tinker call COMMAND --stdin --json` |

退出码：`0` 成功 · `2` 配置/凭据问题 · `3` 参数或校验问题 · `4` 服务端拒绝 · `5` 网络/传输故障。按码分流，失败详情看 `data.issues`，建议下一步看 `data.next`。

## 参考资料

执行具体工作流前，先读对应参考文档：

| 文件 | 内容 |
|---|---|
| [references/commands.md](references/commands.md) | 领域命令发现、返回信封、列表分页筛选、流单位组、背景引用定位与市场扩展 |
| [references/drafts.md](references/drafts.md) | 草稿盒工作流：联系人与文献来源附件、审批状态、分节补丁、`drafts share/unshare` 分享链接、补全草稿流完整流程 |
| [references/import.md](references/import.md) | 工作簿/openLCA/过程 JSON 转换导出、`datasetRef` 自动解析、原生 UPR 直传、从零创建到提交评审完整步骤 |
| [references/workspace.md](references/workspace.md) | 工作空间过程补丁、交换项与上游背景修改、数据质量评分（`dataQuality` / `backgroundDataQuality`）规则 |

## 语气与术语

面向 LCA 数据编制人员写，用 ISO 14040/14044、GB/T 24040 与平台自身的术语：单元过程 UPR · 数据项（exchange）· 参考产品 · 基本流 / 产品流 / 废物流 · 背景数据 · 试算 · 评审。不写客套话，不堆形容词，不做总结式收尾，不自造中文术语。

## 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `datasources-list` 为空 | 该账号没有编辑器权限 | 按开头提示引导联系 `lizj@hiqlcd.com` 或 `hiqlcd.com/about`，**不要重试** |
| 退出码 `2` / 旧 SSO 登录失效 | 缺凭据、token 过期或升级后未重登 | 跑 `tinker login`（人工）或 `tinker login --agent`（Agent） |
| `snapshot_conflict` | 草稿版本已被他人保存更新 | `draft-show` 重读最新 `snapshot_version` 后重放补丁 |
| `draft_import_outcome_unknown` | 原生工作簿导入结果未知 | 跑返回提示的 `draft-upr-receipt` 查回执，**不要重复上传** |
| `background_data_ambiguous` / `not_found` | 同一 ID 匹配多版本或查无此坐标 | 从 `data.issues[].allowed` 明确选定版本与模型，或重新检索 |
| 退出码 `4` | 服务端拒绝（权限/状态/业务校验） | 读 `data.issues` 与 `message` 原样转述，**不要改参数盲重试** |
| 退出码 `5` | 无法连接服务端 | 查网络；运行 `tinker doctor --offline --json` 与 `tinker whoami --json` |
