# 阿里云 Agent 攻防 · **P2 四 Agent 分析流水线（Mock 模型闭环）** 实施任务书 · 给 WorkBuddy · 2026-12-26

> **状态：草案 —— P2 未授权，本稿不得直接开工。** 生效需：① 用户明示「P2 启动」；② 建议先经 GPT 审本稿（尤其 §九 的裁定点）。GPT建议18（2026-12-26）原话：「P2 未授权，仍须另立任务书。」
> **v3（2026-12-26）**：依 GPT建议22（可行性调查复核 + Q1–Q13 裁定 + 统计更正 + Scout 工具语义验收项 + P2 侧接口核对）修订，见 §十一；与正文 / §十 冲突时以 §十一 为准。**P2-2 仍未授权。**
> **v2（2026-12-26）**：已依 GPT建议19（T1 修改后通过）修订——§十 为修订条款，与正文冲突时以 §十 为准；B 类条目待可行性调查结果。P2 仍未授权。
> **前置**：P0 ACCEPTED（v0.3.0-R3.1）｜P1 ACCEPTED（GPT建议17）｜**P1-RISK-001 CLOSED（GPT建议18，2026-12-26）= 启动 P2 的前置安全门槛已过**。
> **依据**：`Overflow/agent-arena/docs/架构-v0.3.0-总体架构设计-修订稿R3-20261225.md`（下称 R3）+ `…-补充修订R3.1-20261225.md`（下称 R3.1；只替换 R3 的错误枚举 / 停止原因映射 / 不变量三处，其余 R3 原样有效）+ `…-修订稿R2-20261225.md` 的 §7.3–7.4、§10（R3 写「同 R2」处）；GPT建议13（P0 ACCEPTED；R-1～R-4 为 P2 验收点）、GPT建议17（F-1～F-8、`make_bound_tool` 快照语义）、GPT建议18。
> **一句话**：在 `Overflow/agent-arena/` 里把主项目的四 Agent 分析流水线搬进来，接上 P1 的确定性工具和 arena 的限流/预算/账本/证据，用 **Mock 模型**跑通「完整闭环 + 降级 + 出错 + 证据交接」。**零真实模型、零外网、零第三方依赖。**

---

## 〇、基线（开工前必读）

- 工作区现状（2026-12-26 15:30 实测）：agent-arena HEAD `ce9e4dd`，**未 commit**（porcelain 245 = 3 tracked-modified〔12-22/23 历史〕+ 242 untracked）。全量 **498 OK**（= v0 既有 392 + P1 106〔行为回归 58 + 边界 15 + quarantine 边界逃逸 33〕；skipped=1 = R4-4；expected failures=6）；`bash verify-arena.sh` PASS；旧 88 断言集 OK。
- 关键交付件 sha16：`agent/analysis/quarantine.py` `1fb2fd18c736f411`（RISK-001 修复后）｜`tests/test_quarantine_boundary_escape.py` `0168b7808b513bfb`｜`agent/analysis/tools/manifest.py`（5 工具 × 16 字段）。
- **建议开工前先 commit 当前终态**（P1 + RISK-001），使 P2 改动可单独审阅——是否 commit 由用户定。
- `arcanum-spark` master `a96626a` **只读**（搬运来源）；冻结 `docs/架构-v0.2.3e-20261223.md`（sha16 `fda791967c080dc9`）**不改**。
- 先读：R3 §0（五条硬边界）、§2（分层与依赖方向）、§3（完成状态/停止映射）、§4（接口契约）、§5（证据协议）、§7（目录与清单）、§8（降级）、§10（P2 验收）；R3.1 全文（A 错误枚举与处置 / B 停止原因跨层映射 / C 不变量 INV-1～INV-8）；R2 §7.3–7.4、§10 的 P2 行。
- 已知待办（不在本任务书范围、不要顺手改）：测试哨兵 `reports/.qa_verify_running` 残留（v0 测试框架，另立项）；`docs/迁移依赖闭包与来源清单-v0.3.0.md` 第 12 行 29→33 的文档同步（另行处理）。

## 一、目标与范围（仅此）

**做**（R2 §10 + R3 §10 的 P2 行）：

1. **契约** `contracts.py`：`AnalysisRequest` / `TaskInput` / `ConfigSnapshot`、`AnalysisResult` / `StageDetail`、`AnalysisError`（kind 唯一枚举 `input_limit|contract|internal|port_unavailable`，R3.1 A.1）、`ModelCallRequest` / `ModelResponse`、`SubmissionPayload`（信封 only）。
2. **端口** `ports.py`：`AnalysisEngine`、`ModelGatewayPort`、`ToolPort`、`RunContextPort`、`RunJournalPort`（只放 Protocol 定义；实现在适配层）。
3. **Mock 模型网关** `adapters/model_gateway.py`：确定性 `MockModel` + 三身份（`request_id` / `attempt` / `operation_id`）+ 每 attempt 一条账本 + 可注入故障（结构化输出非法、超时、429、响应丢失、额度耗尽、端口不可用）。
4. **阶段日志**（`AnalysisRunJournal`：`{data_dir}/analysis_runs/<run_id>/journal.jsonl`，append-only，write-ahead + fsync，`run_persisted` 是唯一完成标记）。
5. **证据桥** `evidence_bridge.py`：分析结果与阶段产物 → arena `EvidenceStore` 索引行（`operation_id = run_id:kind:local_key` 幂等；稳定 ID 规则照 R3 §5.5）。
6. **引擎与四 Agent**：`agents/{agent0,scout,verify,deepen,arbiter,report}.py`、`graph/pipeline.py`、`engine.py`（`CodeRiskGraphEngine`）、`redact.py`；流水线 Agent0 PITAX → quarantine → Scout → Verify（逐条拆分不可改）→ Deepen → Arbiter → Report。
7. **TaskRunner 接入**：`ARENA_ANALYSIS_MODE`（默认 `mock`，现有路径与断言不变）；新增 `engine` 分支，含 R3.1 A.2 的 T-11 / T-32 处置与 R3.1 B 的 `task.stop_reason` 映射。

**不做**（属 P3/P4 或永不）：真实模型、真实网关、真实赛事接入；K1 评测；官方协议适配；`SubmissionPayload` 的 body；R2 §7.4 不搬迁清单（`factory.py` 整体、laya gate、azure、memory、office、dashboard、cli、eval/scripts/data、skills、vuln-auto-scanner）；类别 2/3 工具与目录扫描；改主项目；改冻结文档。

## 二、允许新增 / 修改的文件（严格清单）

**新增**（R2 §7.1 + R3 §7.1；带 ★ 的是 ZCode 建议补充，GPT 可删）：

- `agent/analysis/`：`contracts.py`、`ports.py`、`engine.py`、`evidence_bridge.py`、`redact.py`、`graph/__init__.py`、`graph/pipeline.py`、`agents/__init__.py`、`agents/{agent0,scout,verify,deepen,arbiter,report}.py`
- `adapters/`：`model_gateway.py`、`analysis_journal.py`★（`RunJournalPort` 的 arena 侧实现——R3 §4.7 规定「外层实现/持有，经端口注入」）
- `tests/`：`test_analysis_contracts.py`、`test_analysis_engine_mock.py`、`test_evidence_bridge.py`、`test_architecture_imports.py`、`test_journal_resume.py`、`test_model_gateway_ledger.py`、`test_evidence_store_conflict.py`、`test_analysis_input_boundary.py`★、`test_task_runner_engine_mode.py`★
- `docs/P2-实施说明与依赖闭包-v0.3.0.md`（每个新增/搬运文件：来源 @ a96626a、源 sha16、改动原因、许可/署名、测试覆盖；格式沿用 P1 的闭包清单）
- `reports/p2-实施回执-<日期>.md`、`reports/p2-测试输出-<日期>.txt`

**允许修改（仅此两处；只能加，不能改既有行为）**：

- `agent/task_runner.py`：只加 `engine` 分支（入口在 T-07 进入 RUNNING 处，`ARENA_ANALYSIS_MODE=engine` 时调用 `AnalysisEngine.analyze`）及其所需的 T-11 / T-32、`task.stop_reason` 写入；`mock` 路径逐行不变。
- `agent/evidence_store.py`：只加内容冲突检测。现状是 `append(item)` 在 `(operation_id, kind)` 命中时直接返回既有行、不比对内容（F-1）。P2 要求：命中且内容哈希不同 → 抛 `EvidenceConflictError` 拒绝；完全相同 → 保持现有的幂等返回；既有调用方行为不变。

其余既有文件（含 `agent/budget.py`、`limiter.py`、`checkpoint.py`、`gates.py`、`retry_protocol.py`、`tool_registry.py`、`agent/analysis/tools/**`、`quarantine.py`、全部既有测试、`verify-arena.sh`）**不得改**；确需改 → 停手上报。

## 三、实现规则（照已批准设计，不自行发明）

### 3.1 分层与依赖方向（R3 §2.2，硬规则）

- `agent/analysis/**` 不得 import `agent.task_runner` / `gate` / `checkpoint` / `budget` / `limiter` / `clock` / `evidence_store`；只依赖 `contracts.py` 与注入端口。不得 import `codeark`，不得 import 模型/网络 SDK（`openai` / `strands` / `httpx` / `requests` 等）。
- `task_runner.py` 只依赖 `agent.analysis.contracts` + `AnalysisEngine` 协议；`adapters/*` 可依赖两边公开接口（单向）。
- `agent/analysis/**` 内不得有文件读写、网络、子进程（P1 边界测试的审计口径同样适用于 P2 新文件）。
- 引擎不碰 TaskRunner / Checkpoint / SubmitGate / ledger；不直接网络或模型 API；不决定提交；不写 EvidenceStore（只经 EvidenceBridge 与注入端口）。VerifyStage ≠ `RunState.VERIFYING`；FinalReport ≠ `SubmissionPayload`。

### 3.2 模型调用：只经 `ModelGatewayPort`（R3 §4.4）

- 三身份照 R3 的定义表：`request_id` = 逻辑调用身份（**不含 attempt**，重试不变）；`attempt` ≥ 1，重试 +1；`operation_id` = 每个 attempt 一条账本记录的身份。
- 账本每个 attempt：`REQUESTED` → `SUCCEEDED` / `FAILED` / `UNKNOWN` / `RATE_LIMITED` / `QUOTA_EXCEEDED`。`UNKNOWN` 标 `billing_state="possibly_billed"`，**不记零费用**；响应丢失抛 `ModelCallUnknownError`，**默认禁止自动重发**。
- 发出前查 `remaining_budget()`，不足则不发出；重试与退避由端口统一管理，引擎只看最终结果。模型调用经 arena 的 `ConcurrencyLimiter`（初始并发 1）与预算；用量以 arena 账本为准，`AnalysisResult.usage` 只是汇总。
- `MockModel` 必须**确定性**（同输入同输出），并能按阶段或 `request_id` 注入 §一.3 所列故障。

### 3.3 阶段日志与恢复（R3 §4.7）

- 事件集与字段照 R3 的事件表。`model_call_requested` 必须在请求离开进程**之前**、`tool_call_started` 必须在工具执行**之前**持久化并 fsync。
- 崩溃后：requested 无 settled = UNKNOWN，不重发；`tool_call_started` 无 completed = `interrupted_unknown`，默认不重放（仅 `side_effects="none"` 且 `idempotent=true` 的类别 1 工具允许同 `tool_call_id` 重放）。
- 阶段级 resume 支持但**默认关闭**（fail-closed）；新 `run_id` = 新的一次运行，可能产生新费用。

### 3.4 错误、停止与不变量（R3.1 A / B / C）

- `AnalysisError.kind` 只有 4 个合法值。处置照 A.2：`input_limit`、`contract` → T-32，**不重试**；`internal` → 默认允许 1 次新 run_id 重试，耗尽 → T-32；`port_unavailable` → 先走 T-11（释放 permit → 退避 → 重入闸重试，题状态保持 RUNNING），耗尽 → T-32。任何重试都不得重发 UNKNOWN 模型调用。
- 两套 stop 字段不得混用：`AnalysisResult.stop_reason` / `stop_detail` 只属于分析结果对象；`task.stop_reason` 只由 TaskRunner 在执行转移时按 B 表写入（10 个场景逐条实现；`platform_expired` → `task.stop_reason=platform_settled`，ledger 记 `expired`，两者分别保留）。
- INV-1～INV-8 是契约不变量：引擎产出的每个 `AnalysisResult` 都必须满足，含 INV-5（任何 degraded 必有 `reason`，且 `node_errors` 或 `degradation_notes` 有对应条目）。
- 提交资格：只有 `completion_state == "complete"` 才 eligible（R3 §3.3.3，无开关）；该判定在 VERIFYING 由 TaskRunner 做，引擎不参与；判定结果要作为 gate 决策写入 audit / checkpoint（F-4）。

### 3.5 工具与输入（R3 §4.5、§4.1.1）

- 只用 P1 已验收的类别 1 工具（进程内直调，输入仅 `TaskInput.files`）；每次调用记录 `tool_call_id`、`status`、`result_sha256`、`output_bytes`、`elapsed_ms`。
- **`make_bound_tool` 快照语义（本稿的默认做法，见 §九）**：P1 的四个 `make_bound_tool(files)` 绑定的是字典引用，不是快照。P2 由引擎在入口把 `TaskInput.files` 固化为不可变快照（复制后用 `types.MappingProxyType` 包裹，或等价手段），此后任何一方都不得再改；P1 的 `make_bound_tool` 代码不改。必须有测试：绑定后再改调用方的原始字典，不影响工具结果；对快照赋值会失败。
- 输入边界照 §4.1.1 实现（max_files、单文件大小、`prompt_text` 上限、路径合法性与重复、值必须为 str 等）；超限归 `input_limit`，形态非法归 `contract`。
- **quarantine 消费边界（RISK-001 关闭范围的约束）**：送入模型的 prompt 副本只能由 `agent/analysis/quarantine.py` 的渲染函数产生；**不得在数据块之外拼接任何文件内容、路径或标签文本**；prompt 总量受输入上限约束（残余风险「超长内容无硬性上限」在此落地）。不得使用主项目的 `codeark/graph/quarantine.py`——上游同类缺陷**未修**，主项目只读。

### 3.6 搬运保真（R2 §7.3）

- 来源：`arcanum-spark/codeark` @ `a96626a`（只读）。`models/schemas.py` → `contracts.py`；`agents/{agent0_pitax,scout_agent,verify_agent,deepen_agent,arbiter_agent,report_agent}.py` → `agents/{agent0,scout,verify,deepen,arbiter,report}.py`；`graph/pipeline.py` → `graph/pipeline.py`；`models/routing.py` 的 `redact_error` → `redact.py`；`CodeRiskGraphEngine`（`engine.py`）包装 pipeline，把 `GraphResult` 转为 `AnalysisResult`。
- 节点职责、提示词、降级语义（R3 §8：Scout → 规则基线假设；Verify → 规则证实 + `verify_degraded`；Deepen → 占位链 + `deepen_failures`；Arbiter → 确定性兜底；`severity_floor`、`node_errors`、`refuted_on_intended` 保留）不得改变；Verify 逐条拆分不可改。
- **已知的改写点（只读盘点所得；盘点文件为《主项目搬运来源-只读盘点》，随审核包一并提交）**：四个 LLM Agent（scout / verify / deepen / arbiter）现为 `async` 写法，直接使用 `strands` 的模型接口与 `codeark.models.factory`；R3 §4.3 要求引擎「同步单次、LLM 只经 `ModelGatewayPort`」，所以这些调用点**无论如何都要改写**成经端口的同步调用。`models/schemas.py` 是 pydantic（9 个 `BaseModel` 加 `field_validator`）。`graph/pipeline.py` 另依赖 `codeark.azure.preflight`（R2 §7.4 不搬迁）与 `codeark.provenance`（两份清单都没列）。
- 模型调用点统一改走 `ModelGatewayPort`。pydantic 的去留见 §九.2：本稿默认 P2 用等价的手写校验、不引入 pydantic / strands / openai；另一选项是保留 pydantic 以贴近主项目。无论取哪种，校验失败的分类须与主项目一致。
- R3 新增字段（`attack_chains.chain_id` / `source_hypothesis_id`、`tool_calls`、`agent0.finding_id` 等）只在 P2 的移植层生成，主项目原字段不变（F-5）；契约测试须覆盖「主项目对象与新增字段并存、原字段不变」。
- 主项目代码若依赖不搬迁模块（R2 §7.4）或 strands 运行时，无法在纯 stdlib 下保真 → **停手上报**，附最小差异清单，不得静默改写语义。

### 3.7 分四步交付（ZCode 建议，见 §九）

| 步 | 内容 | 步末必须全绿 |
|---|---|---|
| P2-1 | 契约 + 端口 + import 方向测试 | `test_analysis_contracts.py`、`test_architecture_imports.py` |
| P2-2 | 阶段日志 + Mock 网关与调用账本 + 证据桥 + EvidenceStore 冲突检测 | `test_journal_resume.py`、`test_model_gateway_ledger.py`、`test_evidence_bridge.py`、`test_evidence_store_conflict.py` |
| P2-3 | 引擎 + 四 Agent + 输入边界 + quarantine 消费边界 | `test_analysis_engine_mock.py`、`test_analysis_input_boundary.py` |
| P2-4 | TaskRunner `engine` 分支 + 全量回归 | `test_task_runner_engine_mode.py` + 既有 498 全过 + `verify-arena.sh` |

每步交一份步回执 → ZCode 复核通过后再做下一步；四步全过 → 整包交 GPT 终审（P2 ACCEPTED）。

## 四、测试要求

**R2 六项 + R3 新增四项 + R-1～R-4 + 本稿补充。逐项都要有对应测试，回执里给「验收项 → 测试名」对照表。**

| # | 验收项 | 至少覆盖 |
|---|---|---|
| A | import 方向（整包自动化） | 遍历 `agent.analysis` 全部模块，违反即失败；不 import 模型/网络 SDK 与 `codeark` |
| B | `AnalysisResult` 契约等价 | 字段齐全；枚举合法；INV-1～INV-8 每条 1 个正例 + ≥1 个反例；`stages_*` 严格派生；7 阶段各出现一次；主项目对象与新增字段并存、原字段不变（F-5） |
| C | EvidenceBridge 完整性 / 幂等 / 恢复 | 同 `operation_id` 重放不产生重复行；父引用完整；崩溃重启后索引与产物哈希一致 |
| D | 模型调用超时 / 429 / 响应丢失 | 三类各一；每次 attempt 都有账本；响应丢失 → UNKNOWN、`possibly_billed`、不自动重发、不记 0 |
| E | 四 Agent 完整降级路径 | Scout / Verify / Deepen / Arbiter 各自的降级分支及组合；`node_errors` / `degradation_notes` 可追溯（INV-5，R-4） |
| F | 契约 / 状态字段 | R3.1 B 表 10 个场景逐一断言四层字段（`AnalysisResult` / `task.stop_reason` / checkpoint / ledger·audit） |
| G | 既有回归 | 既有 498 项不改、全过；`verify-arena.sh` PASS；旧 88 OK |
| H | tool_call 中断 UNKNOWN | `tool_call_started` 无 completed → `interrupted_unknown`；类别 1 幂等工具可重放，其余不重放 |
| I | 三身份与重试账本 | 重试时 `request_id` 不变、`attempt` 递增、`operation_id` 每 attempt 唯一 |
| J | `run_persisted` 崩溃窗口 | R3 §5.4 的 W1–W5 每个窗口一测；只有 `run_persisted` 算完成 |
| K | EvidenceStore 冲突检测 | 同 id 不同内容被拒；同内容幂等；既有行为不变 |
| L | AnalysisError 处置 | 四个 kind 各一；`input_limit` / `contract` 不重试（R-2）；`port_unavailable` 的 T-11 耗尽判据（R-1） |
| M | 停止原因映射（mock 平台） | R-3：用 `LocalMockScheduler` 驱动 10 场景 |
| N | 输入边界与 quarantine 消费边界 | 超限 / 非法输入的分类；prompt 中攻击者可控文本不出现在数据块之外（复用 RISK-001 的恶意载荷） |
| O | `make_bound_tool` 快照语义 | 见 §3.5 |

- ZCode 复核时会做**负控**（例如去掉 write-ahead、放开 kind 枚举、去掉冲突检测），对应测试必须失败——请先自己做一遍。
- 默认数值（超时、退避、上限）不得凭空写：能实测的给实测依据，不能的标「待实测」并集中列出（F-8）。
- Linux/amd64：本机无可用环境则标 **NOT TESTED**，Windows 结果不得冒充。

## 五、交付文档

1. `docs/P2-实施说明与依赖闭包-v0.3.0.md`：逐文件来源 / 哈希 / 改动原因 / 许可署名 / 测试覆盖；`THIRD_PARTY_NOTICES.md` 如需补署名则同步。
2. `reports/p2-实施回执-<日期>.md`：四步各自的改动摘要、验收项 → 测试名对照表、偏差、NOT TESTED、残余风险（沿用 RISK-001 的五项，加本阶段新增）。
3. `reports/p2-测试输出-<日期>.txt`：全量**带 `-v`** 的原始输出 + `verify-arena.sh` 原始输出（RISK-001 那轮的教训：只有末 4 行无法区分跳过项）。

## 六、验收（ZCode 独立复核 → GPT 终审）

- **ZCode**：读码 + 实跑全量 / verify / 旧 88；自写探针（整包 import 方向、INV 不变量 property 测试、三身份与账本、崩溃窗口注入、prompt 边界复跑）；负控；核对未改既有文件 / 冻结 / 主项目；核对闭包文档逐文件覆盖。
- 通过后交 GPT 终审 → **P2 ACCEPTED**。
- **P2 通过 ≠ 四 Agent 真实能力**（全程 Mock），也 ≠ 与主项目行为等价已验证（需 P3 真实模型）；P3 须另行授权。

## 七、停止条件 / 红线（任一触发 → 停手并在回执说明）

- 需要改 `arcanum-spark`、冻结 `v0.2.3e`、本稿未列的既有文件或既有测试 → 停。
- 需要引入第三方依赖（pydantic / strands / openai 等）、真实模型、外网、子进程、赛事 → 停。
- R3 与 R3.1 条款冲突，或与主项目代码无法在纯 stdlib 下对齐 → 记录差异与依据，交 ZCode / GPT 裁定，不得静默改弱。
- 发现主项目 agent / pipeline 在 quarantine 块外拼接不可信文本，或依赖未修的上游 quarantine → 不照搬，上报。
- 任何无法实测项 → NOT TESTED，不得伪造 PASS。
- 不 commit / 不 push。

## 八、交付格式

每步回一盘：① 文件清单 + sha16；② 该步测试与全量的真实输出摘要（`tests_ran`）；③ 验收项 → 测试名对照表的更新；④ 偏差 / NOT TESTED / 待实测的默认值；⑤ 声明（未 commit/push、未改主项目与冻结）。

## 九、请 GPT 裁定的点（本稿新做的决定，均非 R3/R3.1 原文；**GPT建议19 已裁定**：采纳 D1、D3、D4、D6、D7、D8，修改 D2、D5、D9，无退回——落实见 §十）

1. **分四步交付（§3.7）**：R3 未规定拆分。拆分的目的是每步有可复核的落点，避免一次性大交付。是否采纳，或改为两步 / 不拆？
2. **第三方依赖的去留（§3.6）**：R3 §6 写「pydantic 先契约语义、运行时后定；strands P2 按 5 项标准决策」。只读盘点的事实（盘点文件为《主项目搬运来源-只读盘点》）：四个 LLM Agent 依赖 `strands` 与 `codeark.models.factory`；`models/schemas.py` 依赖 pydantic。本稿默认 **P2 不引入 strands / openai**（R3 已规定模型只经端口，调用点本来就要改；Mock 阶段用不到 SDK），**pydantic 也先不引入**、用等价的手写校验——代价是要为 9 个模型手写校验，存在与主项目语义走偏的风险。另一选项：P2 保留 pydantic（MIT）做 contracts，换取与主项目 schema 一致。请裁定取哪一个。
3. **`make_bound_tool` 快照语义（§3.5）**：在引擎入口固化不可变快照，不改 P1 代码（GPT建议17 非阻断事项 4）。
4. **`graph/pipeline.py` 与 `engine.py` 的分工（§3.6）**：R2 §7.3 写「pipeline → engine.py」，R3 §7.1 同时列了 `graph/pipeline.py`。本稿的解释：前者是移植的流水线编排，后者是实现 `AnalysisEngine` 协议的包装。请确认。
5. **允许修改的范围（§二）**：R2 §7.1 只点名 `task_runner.py`「只加入口分支」；本稿另开 `evidence_store.py` 加冲突检测（依据 F-1）。其余既有文件一律不动。
6. **★ 号新增文件**：`adapters/analysis_journal.py`、`test_analysis_input_boundary.py`、`test_task_runner_engine_mode.py`。
7. **P2 的题目输入来源**：真实题目 → `TaskInput.files` 的输入适配要等官方协议（P4）。P2 默认用测试夹具 / mock 提供者构造 `TaskInput`。请确认这样不越界，也不掩盖缺口。
8. **是否先做只读可行性调查**：本稿写时只对主项目 9 个相关文件做了 import 层面的盘点，没有读它们的逻辑。「改写后能否保真」没有核实，目前只靠 §七 的「停手上报」兜底。是否应在开工前由 ZCode 先读这些源码、列出改写点与不可保真项，再定稿本任务书？
9. **pipeline 的两处清单外依赖**：`codeark.azure.preflight`（R2 §7.4 列为不搬迁）与 `codeark.provenance`（两份清单都没列）。剥离、用占位替代，还是另议？

---
## 十、依 GPT建议19 的修订条款（v2 · 2026-12-26）

> GPT建议19（P2 任务书审核）：**T1 修改后通过、T2 暂不建议授权 P2**。本节落实其裁定，**与正文冲突时以本节为准**。分两类：**A 类**不依赖可行性调查，已落定；**B 类**须等只读可行性调查的结果（进行中）再补。

### A. 已落定（不依赖调查）

- **M1（改 §一.1）** 契约补两项承载接口：`InputManifest`（所有枚举到的文件，含被跳过的；每项含路径、字节数、**按原始字节算的** sha256、是否跳过及原因）与 `decode_replacements`（解码替换计数）。两者由**输入适配层**计算，经 `AnalysisRequest` 交给引擎；`input_hash` 由 canonical manifest 计算。引擎不自行重算原始字节哈希。
- **M2（改 §3.4）** `port_unavailable` 在 T-11 耗尽、进入 T-32 之后的那次「可选新 run_id 重试」：**P2 默认不启用**，不留开关；测试覆盖「耗尽 → T-32 → SETTLED 无提交」。
- **M3（改 §3.5 第 1 条）** 每次工具调用按 R3 §4.2 记全量字段：`tool_call_id`、`stage`、`tool`、`hypothesis_id`、`args_digest`、`result_sha256`、`output_bytes`、`truncated`、`elapsed_ms`、`status`。不另立简化版。
- **M4（补 §3.5）** 新增独立配置 **`max_rendered_prompt_bytes`**：每个阶段的 prompt **最终组装后、调用端口前**检查；超限**直接拒绝**（不截断可信边界、不删证据），归 `input_limit`；每阶段各一个正例 + 一个超限反例。默认值须有依据，否则标 NOT TESTED。
- **M5（补 §3.3）** `test_journal_resume.py` 单独断言：`model_call_requested` 的 fsync 完成于端口调用之前；`tool_call_started` 的 fsync 完成于工具执行之前。
- **M6（补 §3.4）** 提交资格（F-4）：VERIFYING 的 eligibility 判定结果必须写入 audit 与 checkpoint，并有测试直接验证。
- **M7（补 §四）** 新增 **T-31** 场景（F-2）：RUNNING 中到 deadline / budget_hard 且没有 eligible 候选 → 按既定收尾转移处理，不进 SubmitGate、不提交；测试覆盖。
- **M8（补 §四）** F-6：P2 新增的 `agent/analysis/**` 文件全部纳入既有静态审计（AST 禁止项）与运行审计（`sys.addaudithook`）；`adapters/**` 的文件写入只允许 journal / artifact 目录（测试断言）。
- **M9（补 §四 D、I、L）** 模型故障六类全覆盖：结构化输出非法、超时、429、响应丢失、额度耗尽、端口不可用；并区分四种情形——请求未离开进程即失败、已发出但响应丢失（→ `UNKNOWN`、`possibly_billed`，**不得标 FAILED**）、网关明确返回 429、模型输出未通过契约校验。T-11 / T-32 完整路径一条测到底：permit 释放 → 退避 → 重入限流器 → 耗尽 → task 保持 RUNNING → T-32；预算或 deadline 不允许重试时直接收尾；全程不重发旧的 UNKNOWN 请求。
- **M10（补 §四 N）** prompt 边界测试升级：`MockModel` 捕获**每个 Agent 实际收到的完整 prompt**，逐项检查文件内容、路径、标签、`prompt_text`、Agent0 findings、工具结果、假设集、VerificationResult、AttackChain、上游模型输出——攻击者可控内容不得出现在 quarantine 数据块之外，不得被拼进可信指令文本；用 RISK-001 的恶意载荷做用例，并覆盖「模型生成的中间结果再流入下游阶段」的情形。
- **M11（改 §二 `evidence_store.py` 条）** 冲突判定规则（GPT D5 意见 + ZCode 拟定，请二审确认）：比较依据是 `content_sha256`。命中 `(operation_id, kind)` 时——双方都有该字段且相同 → 保持现有的幂等返回；都有但不同 → 抛 `EvidenceConflictError`（字段：`operation_id`、`kind`、`existing_sha256`、`incoming_sha256`）；**新写入的 P2 证据缺少 `content_sha256` → 拒绝**（契约错误）；只有历史行缺该字段 → 保持现状返回既有行，并在 audit 记 `evidence_legacy_no_hash`（不算冲突，也不算已验证）。`summary`、`parent_evidence_ids` 不参与内容哈希。以上每一支都要有测试。
- **M12（补 §3.5 快照条）** 时序硬规定：**先**复制并冻结 `TaskInput.files`，**再**用快照调用全部 `make_bound_tool(snapshot)`；五个 P1 工具共用同一份快照；Agent0、工具、证据桥看到的文件集合与快照一致（测试断言）。
- **M13（补 §3.2、§3.6）** **Mock 不等于 dry-run**：上游 `dry=True` 走 `_dry_scout` / `_dry_verify` 等确定性替代函数，跳过正常 quarantine 与 Agent 路径——P2 **不得**用它冒充 Mock 闭环。P2 必须走正常流水线 + 正常 quarantine + 正常阶段 prompt 组装 + 注入确定性 `MockModel`，所有模型调用经 `ModelGatewayPort`。
- **M14（D9，补 §3.6）** `codeark.azure.preflight`：P2 **不迁移、不调用**；检测到启用它的配置 → 明确拒绝，fail-closed（开关的具体名字待调查 05）；回执记录 `azure.enabled=false` 与不支持的原因；不得悄悄跳过该 gate 却宣称与主项目一致。`codeark.provenance`：**不迁移**；`agent/analysis/**` 内不得调 git；版本号与配置指纹由外层 adapter 采集、经 `ConfigSnapshot` 注入；只保留 P2 需要的字段；不读取 API Key，不把凭据写进 journal 或报告。
- **M15（D2，补 §3.6、§四 B）** 不引入 strands / openai；pydantic 暂不引入，但必须做 **schema 等价验证**：① 逐个模型列出字段、类型、必填、默认值与 default_factory、枚举、数值范围、别名、校验器；② 为每个模型准备有效与无效输入的黄金样例；③ 在主项目自己的环境里用原 pydantic 模型生成期望结果（只读运行，不改主项目），在 agent-arena 里用手写校验跑同一批样例，离线比对，覆盖 `model_dump` / `model_validate` / 序列化 / round-trip；④ 差异不为零则不得开进 P2-3，并重新提交 pydantic 方案。不得静默简化校验。
- **M16（D4，列为 P2-3 交付物）** async → 同步改写清单：逐个列出原 async 调用点、改写后的同步调用点、对应的 `attempt` 与账本映射、原有的超时 / 重试 / 解析失败 / 降级语义如何保留、并发语义有无变化。Verify 的逐条拆分不得为了同步化而合并成一次调用。
- **M17（D1，改 §3.7）** 每步步末门槛：交该步完整文件清单与「验收项 → 测试名」对照表；ZCode 复核未过不得进下一步；NOT TESTED 不得靠文字说明变成 PASS；P2-4 必须验证 **mock 默认路径行为未变**，而不只是 engine 分支能跑。
- **M18（C3，补 §3.5）** 编码后的标签只用于 prompt 展示：内部路径身份用规范化后的原始路径；不得从编码标签反推路径；不得把标签编码结果用作 EvidenceStore 的稳定身份。
- **M19（D7，补 §五）** 回执必须写明：P2 验证的是 `TaskInput` 契约与引擎输入边界；不验证官方题目输入适配、解码与字段映射；不宣称比赛接入已完成。
- **M20（C4，补 §七）** 新增六条红线：① 不得静默削弱主项目语义——因纯 stdlib、同步化、端口化导致的 Agent 职责 / 降级路径 / 工具调用方式 / prompt 组装 / schema 校验变化，全部列入差异表，不得自行判断「影响不大」后直接改；② 不得把 dry-run 冒充 Mock 闭环；③ 不得绕过 prompt 边界，出现块外拼接立即停，不得调测试预期放行；④ 不得静默绕过未迁移依赖（Azure、provenance、report_lang 等必须有明确处置，不得靠捕获异常或删 import 让测试通过）；⑤ 不得把未验证的输入适配当成官方兼容；⑥ 不得扩大授权（不改主项目 master、不改冻结 v0.2.3e、不接真实模型、不接真实赛事、不做 P3、不 commit / push，除非用户另行授权）。

### B. 待可行性调查结果后补（依赖调查）

- **模型工具调用的迁移方式**：默认取 GPT 倾向的**方案 A**（工具全部由 `ToolPort` 确定性预跑，结果作为 quarantine 处理的数据块交给模型）。是否成立取决于调查 01（Scout 的工具绑定）与 02（Verify 的预跑工具与证据包）确认它不破坏原 Agent 职责与降级语义；不成立 → 改方案 B（受控的工具调用响应契约）并上报。
- **报告国际化**：`report_agent.py` 与 pipeline 依赖 `t()`，而 P1 的 `report_lang.py` 只有 `is_en()`。三选一（新增独立报告语言模块 / 把所需翻译子集迁入新模块 / 固定单一语言模板），待调查 04 给出 `t()` 的使用规模后定。定之前，新代码不得依赖没有 `t()` 的 P1 模块。
- **Azure 开关的具体名字、provenance 实际采集的字段**：待调查 05。
- **schemas 改写清单与黄金样例**（M15 ① ②）：待调查 06。
- **async 改写清单**（M16）与**路由 / 工厂行为的承接方式**：待调查 01、02、03、07。

### 可以不等调查就开工的部分（由用户决定）

P2-1 里**不依赖调查**的内容：`ports.py`（五个 Protocol）；R3 已定义的契约（`AnalysisRequest` / `TaskInput` / `InputManifest` / `ConfigSnapshot` / `AnalysisResult` / `StageDetail` / `AnalysisError` / `ModelCallRequest` / `ModelResponse` / `SubmissionPayload`）；`test_architecture_imports.py`；`test_analysis_contracts.py` 里对应 INV-1～INV-8 与枚举的部分。**依赖调查的部分**（主项目 schemas 的移植与等价验证）等调查 06 回来再放行。

**注意**：GPT建议19 的 T2 是「调查完成前不启动 P2 实施」。**2026-12-26 用户拍板「今天要能做题」并授权 P2-1 的上述部分先行；GPT 同日回复：同意调整——P2-1 不依赖部分可与调查并行（限 ports 与 R3 已定义契约；T1 不变：任务书 B 类增量仍须二审；不含 P2-2/3/4）。**

---
## 十一、v3 · 依 GPT建议22（可行性调查复核 + Q1–Q13 裁定）的修订

> 2026-12-26：GPT 复核可行性调查（R1–R5），**接受三份交付物**、**裁定 Q1–Q13**；R3 要求 ZCode 做受限 P2 侧只读接口核对（已完成：`假期计划/阿里云Agent攻防挑战赛/P2-侧接口只读核对-20261226.md`）后再交二审。**本节与正文 / §十 冲突时以本节为准**。**P2-2、P2-3、P2-4 仍未授权**（P2-1 第一批已签收）。

### A. 统计更正（GPT 建议22 R1）

- `models/schemas.py` 是 **9 个** pydantic 模型（不是 10 个）；§三 3.6 与 §九.2 已同步改。
- 调查交付物：源码卡片总数 **612**（67 + 109 + 75 + 76 + 116 + 49 + 120），`01 §1.1` 已由 607/44 更正为 612/49。

### B. Q1–Q13 裁定（可直接执行的硬规定）

- **Q1 结构化输出与 schema 校验**：不引入 pydantic / strands / openai；stdlib dataclass + 手写校验，覆盖 9 个模型的字段、默认值、必填、Literal、范围、校验器、None→[]、`extra=ignore`、**lax 转换语义**（不得自行改严或改松）；按 v2 M15 以主项目 pydantic 实际结果为黄金期望逐项比对（`model_validate` / `model_dump` / 序列化 / round-trip），**差异不为零不得进 P2-3**；`Field(description)` / docstring 中的约束性描述进入可信 schema 提示文本；**JSON Schema 放可信系统指令层**，不与不可信数据混放；网关若支持 `response_format` 可用，不支持走 prompt-only + 手写校验，**不得假定支持、不得因此引入 SDK**；`model_dump_json` 的键序 / 浮点格式 / 非 ASCII 须有确定的 P2 序列化规则（若进入哈希或稳定身份须字节对齐）；`AgentHandoff` 不搬；上游 `engine/` 不搬（目标仓自己的 `AnalysisEngine` 包装层仍按 R3 实现）。
- **Q2 重试 / fallback / 修复**：总原则 = UNKNOWN 不重发，明确收到的失败与未知执行状态分开。
  | 失败类型 | 裁定 |
  |---|---|
  | 请求尚未离开进程（明确未发送） | 允许有限重试 |
  | 网关明确返回 429 | 仅当网关契约明确保证请求未被模型执行时，才允许按 Retry-After 有限重试 |
  | 普通 4xx / 配置错误 | 不重试 |
  | 已收到响应但 JSON / Schema 不合格 | 允许**一次**有界修复调用 |
  | 响应丢失 / 发送后超时 / 无法确认是否执行 | **UNKNOWN，不自动重发** |
  | UNKNOWN 后人工显式重试 | 必须通过新的 run 或明确的人工恢复流程，不得伪装为旧请求安全重放 |
  修复调用约束：最多一次；**原始模型输出先 quarantine 再进修复 prompt**；同一逻辑请求重试同 `request_id`、`attempt` 递增、`operation_id` 每 attempt 唯一；不同逻辑请求不同 `request_id`；每次实际调用均记账。阶段裁定：**Scout** 取消跨模型自动 fallback 候选链（初始化失败走端口失败处置 + 规则基线降级）；**Verify** 保留逐条拆分，取消「任何异常重试一次 + 5 秒退避」的宽泛规则，结构化输出不合格可一次修复、UNKNOWN 不重试，**peg-native 无工具兜底不再保留**（因 Q3 采用确定性预跑）；**Deepen** 保留一次格式修复（原始输出必须入 quarantine 数据块），首轮 UNKNOWN 不回炉；**Arbiter** 保留确定性兜底、删除调用异常后自动重发，不合格响应可一次修复；`degraded_reason` **必须能区分 UNKNOWN**（不得塞进 other / tool-fail，不得把 UNKNOWN 记普通 FAILED）。
- **Q3 Scout 工具循环 → 采用方案 A（承认行为变化）**：PITAX 与 Verify 所需确定性工具全部由 `ToolPort` 在模型调用前**预跑**；工具结果进入 quarantine 数据块；**Scout 不再拥有模型发起工具调用的能力**；即使 PITAX 无 findings 也明确传空结果数据块，不得因空列表再邀请模型调用工具；工具调用账本按 R3 全字段记录。**语义变化必须写进差异表**：原行为「模型决定调用工具」→ P2 行为「系统固定预跑」；模型失去动态索取额外 PITAX 证据的能力；扫描覆盖更确定但模型自主工具决策能力减少。不采用方案 B，不在同步端口里重新引入隐式模型工具循环。
- **Q4 模型路由与凭据**：保留 Scout / Verify / Deepen / Arbiter 四个逻辑阶段的独立路由能力；**阶段→逻辑模型映射由 `ConfigSnapshot` 明确承载**；不搬 `factory`、不保留默认模型自动选择与初始化 fallback 候选链；不默认统一单模型（可由适配层把多阶段映射到同一模型）；API Key / 密钥文件 / 凭据路径全部由外层 adapter 管理；`agent/analysis/**` 不读环境变量、不读密钥文件、不记录凭据；初始化失败须有明确错误分类 + 脱敏摘要，不得把密钥或完整敏感配置写入 journal / audit / 报告。
- **Q5 超时与并发**：同步串行调用；**不保留原 Semaphore 并发与错峰 sleep 配置**；每次调用必须有明确 timeout/deadline；调用方按 task deadline 计算剩余预算、网关 adapter 落实传输层超时；**Arbiter 必须有有限超时**；发送后超时且无法确认 → UNKNOWN；超时配置按阶段显式注入，核心代码不读环境变量；180s / 360s 等原项目数字不得直接当已验证默认值（无依据标 NOT TESTED）。
- **Q6 Prompt 隔离（硬约束，不折中）**：Verify 的 `contract_error`、模型自报 ID 等不可信文本**必须放入 quarantine 数据块**；`expected` 等代码定义的固定契约信息可留在可信指令层；Deepen 的 `raw[:6000]` **必须先 quarantine** 再作为独立数据块进入修复 prompt；Memory 不搬迁、原 memory_prompt 分支删除；quarantine 必须对 path 安全转义（P2 迁移版已修，见接口核对 #5）；标签编码只用于展示，内部路径身份用规范化原始路径；Scout 不保留模型工具循环分支；baseline、工具结果、模型中间输出统一执行 prompt 字节上限检查；**最终 prompt 超过 `max_rendered_prompt_bytes` 时拒绝调用**，不得为了过测试删证据或截断可信边界。
- **Q7 语言与配置开关**：保留中 / 英两套报告语言与英文金标；核心代码**不读 `ARCA_REPORT_LANG`**；`lang` 作为显式参数或 `ConfigSnapshot` 字段（至少 zh / en）；英文报告不承诺零 CJK；Scout profile 若影响提示词行为 → 显式配置字段；Verify 的 7 个开关、StageTuning 的 6 个参数逐项核对（影响语义的保留为显式配置，纯并发 / 错峰按 Q5 删）；**不得删除翻译键**（现有表整体先迁，死键另清）。
- **Q8 报告契约**：保留 Markdown / HTML / SARIF / JSON 四格式；保留 HTML escaping；**Markdown 动态内容必须做上下文安全转义**（防伪造标题 / 列表 / 代码块 / 指令性内容）；JSON / SARIF 标准序列化，不手拼；不无依据增严格校验；`render_report` 不得修改调用方输入对象 / meta / findings（要改先复制）；原 HTML / MD 在 severity fallback 与 path 归一的既有差异先保留；`refuted_on_intended` 保留在结构化结果；**Azure 展示区不迁移**，不得伪造 Azure 检查已执行。
- **Q9 降级与整体状态**：Mock 必须走正常 pipeline + 正常 quarantine + 正常 prompt 组装 + MockModel，**不能用 dry-run 替代**（`_dry_scout` / `_dry_verify` 不作 P2 Mock 闭环）；Scout 模型不可用可走确定性规则基线，但必须标 `hypothesis_source=rule_baseline` 或等价来源 + degraded；**不保留 `_dry_verify` 的「规则证实 = CONFIRMED 0.9 且不计 degraded」**；Verify 模型失败 → UNCERTAIN + 低置信度 + degraded=True；Deepen 保留占位链与 `deepen_failures`；Arbiter 保留确定性 fallback 与 REFUTED 透传；**P2 新增整体状态 ok / degraded / stopped 及判定**（有停止原因 → stopped；无停止但存在阶段降级或错误 → degraded；所有阶段正常完成 → ok）；`verify_degraded` 保留原口径，`verify_degraded_by_reason` 可新增但须真实事件 + 测试；`severity_floor_upgraded`、`quarantine_stats` 必须记真实执行结果（不得照搬 dry 的恒零 / 空字典）；E2 严格引文校验默认关闭，若启用以模型实际看到的消毒证据为校验对象并记录适用边界。
- **Q10 Azure 与 provenance**：Azure 不迁移、不调用、不保留隐式扩展调用；检测到 Azure 开关开启 → 明确拒绝任务（fail-closed）；`meta.azure` 保留可解释的关闭 / 不支持形状；provenance 不迁移、核心不调 `git` 子进程；外层 adapter 收集允许的版本 / 配置指纹经 `ConfigSnapshot` 注入；`meta.provenance` 稳定结构；缺可选 provenance 信息标 unavailable / 缺失，不得伪造；`ARCA_*_MODEL` 等自由文本经白名单 + 脱敏；不读 API Key、不记密钥路径 / 内容。
- **Q11 脱敏与错误文案**：`redact_error` 保留 `[REDACTED]`、1000 字截断、三条正则；**不把 Deepen `_redact_creds` 合并进 `redact_error`**（要统一须另立黄金样例，本轮不做）；`node_errors` 进报告前须脱敏 + 安全渲染；进下游 prompt 时还须 quarantine（脱敏 ≠ 可信）；凭据初始化错误保持可诊断不泄露。
- **Q12 边缘语义**：Deepen 每条 CONFIRMED 携带全部已消毒文件（保留，不得缩上下文）；旧批量 `run_verify` 不搬；`merge_agent0_baseline` 保留并测与风险分同基线来源；`report_agent` 输入统一 dict 由 adapter 转换；`_dry_scout` 无用参数可删；`render_sections` 无用导入可删；`report_lang` 死键本轮不清。
- **Q13 范围与验收前提**：主项目源版本统一 `a96626a`（任务书中的 `a93226a` 为笔误，v3 已更正）；先完成受限 P2 侧只读接口核对再进 P2-2（见 §C）；英文金标 + 中文默认锚保留；上游 `engine/` 不搬；旧批量 `run_verify` 不搬；外部脚本 / 外部调用者不迁（若赛事接入依赖另立项）；**P2 只验证 `TaskInput` 与引擎输入边界，不宣称官方题目输入适配完成**。

### C. P2 侧只读接口核对结果 → v3 补的接口（GPT R3 ③ 收口）

报告：`假期计划/阿里云Agent攻防挑战赛/P2-侧接口只读核对-20261226.md`（VERIFIED 4 / NOT SUPPORTED 5 / NOT TESTED 3）。

**v3 补 / 明确（进入 P2-2 / P2-3 契约）**：

1. `ConfigSnapshot` 增 **`lang`**（`zh` / `en`，Q7）、**`stage_timeouts`**（阶段→`timeout_s` 秒，Q5）、**`stage_models`**（阶段→逻辑模型名，Q4；现在该映射在 `AnalysisRequest.stage_models`——v3 规定权威位置为 `ConfigSnapshot.stage_models`，`AnalysisRequest` 侧同名键删除或标注 deprecated 由实现批处理）。
2. **调用账本**：状态枚举 `REQUESTED / SUCCEEDED / FAILED / UNKNOWN / RATE_LIMITED / QUOTA_EXCEEDED`；UNKNOWN 必带 `billing_state="possibly_billed"`（不得记零费用）；**账本条目上限 + 达上限行为（fail-closed）**；每 attempt 一条；`operation_id` 与 `request_id`/`attempt` 的关系照 R3 §4.4。
3. **`degraded_reason` 枚举加入 UNKNOWN 类**（Q2）。
4. `ToolPort` 结果记录形状与 `AnalysisResult.tool_calls` 全字段结构（R3 §4.2；B-3）。
5. journal 事件字段表与 write-ahead / fsync 时序（R3 §4.7，P2-2 实施 + 验收测试；B-4）。

> **注**：上述 1–5 需要修改已签收的 `contracts.py` / `ports.py`（增字段 / 枚举）→ 属对 P2-1 已签收契约的**增量变更**，须在 P2-2 另行授权后实施；**v3 仅提出要求，本轮不改代码**。

### D. 新增验收项（GPT R4.2 · Scout 工具语义变化）

并入 §四 验收表（编号 P，A–O 之后的附加项）：

| # | 验收项 | 断言 |
|---|---|---|
| P1 | PITAX 预跑只执行一次 | 一次 analyze 内 PITAX 扫描恰好一次 |
| P2 | 空 findings 也作为数据块传给 Scout | 空结果明确传递，不触发「再邀请模型调工具」分支 |
| P3 | Scout prompt 不再邀请模型调用工具 | 提示词/契约中无工具调用邀请 |
| P4 | 工具结果必须被 quarantine | 工具结果出现在数据块内、块外无泄漏 |
| P5 | 测试能证明模型没有工具调用循环 | 无 tool-call 协议、端口只被调用固定次数 |
| P6 | 报告中能区分规则基线与模型生成假设 | `hypothesis_source=rule_baseline` 等来源标记可见 |

### E. 证据边界（不得升级）

源码调查支持源码级判断，**不能证明**：Strands 内部工具回灌语义、Pydantic 全部边界行为、网关 `response_format` 实际能力、P2 quarantine 实际运行安全性、真实模型调用的成功率与输出质量。**不得因 P2 Mock 全绿宣称四 Agent 真实能力与主项目等价。**

---
*ZCode 主会话，2026-12-26；P2 任务书草案 v3（依 GPT建议19/22 修订；P2-1 第一批已签收，P2-2 及以后未授权）。*
