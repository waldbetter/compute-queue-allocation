# GPU 队列分配系统：课程项目最终报告

- 整理负责人：陈心瑶（实验与报告）。
- 项目成员：刘宇欣、余欣宇、李之尹、陈心瑶。
- 远端仓库：<https://github.com/waldbetter/compute-queue-allocation>。
- 业务基线：主分支 `7299331`；实验材料合并版本：`b01a4f3`。

## 1. 项目目标和范围

项目面向实验室或课题组的共享 GPU 使用场景，提供资源登记、任务提交、FCFS 排队、单卡及同型号多卡分配、子进程执行、取消或终止、资源回收和审计记录。

后端使用 FastAPI、SQLAlchemy Async、aiomysql 与 MySQL；前端使用 Vue 3、Vite 和 Element Plus。Dispatcher 负责分配资源，ProcessManager 负责执行任务及处理退出，两者随应用生命周期启动。页面通过 3 秒 HTTP 轮询更新状态。

本次 MVP 聚焦单机调度。集群调度、跨型号组队、优先级调度、容器隔离和完整角色权限作为后续扩展方向。

| 目标能力 | 实现方式 | 验证关注点 |
| --- | --- | --- |
| 任务提交与排队 | 请求校验、QUEUED 状态、按时间和 ID 排序 | API 行为与 FCFS 顺序 |
| 同型号多卡分配 | 卡数参数范围 1–64，一次取得所需同型号卡 | 型号选择、卡数不足和批量回收 |
| 成功或失败后释放 | 按 `GPU.current_task_id` 批量释放并写日志 | 正常退出与异常回收 |
| 任务取消与终止 | 分离 cancel 与 terminate，Windows 使用 taskkill | 状态转换与进程树清理 |
| 状态可视化 | 轮询刷新任务和 GPU 页面 | 页面状态与后端一致性 |
| 并发分配 | MySQL `FOR UPDATE` 与事务更新 | 专用数据库中的锁竞争及回滚 |

## 2. BMAD 产物与需求追溯

仓库安装清单记录 BMAD 6.12.4，项目材料覆盖规格、架构、用户故事、接口、数据和状态机。Git `3310d38` 归档规划材料，`2a04f45` 等提交归档实现，`a447e1d` 归档后端测试。

| 产物 | 文件 | 用途 |
| --- | --- | --- |
| 项目能力与约束 | [SPEC.md](../_bmad-output/specs/spec-gpu-queue-allocation/SPEC.md) | 定义 FCFS、多卡、事务和运行范围 |
| 接口、数据与状态 | [api-contracts.md](../_bmad-output/specs/spec-gpu-queue-allocation/api-contracts.md)、[database-schema.md](../_bmad-output/specs/spec-gpu-queue-allocation/database-schema.md)、[state-machines.md](../_bmad-output/specs/spec-gpu-queue-allocation/state-machines.md) | 统一接口字段、数据关系和状态转换 |
| 架构约束 | [ARCHITECTURE-SPINE.md](../_bmad-output/planning-artifacts/architecture/ARCHITECTURE-SPINE.md) | 明确事务、队列真值和单实例调度 |
| 用户故事 | [stories.yaml](../_bmad-output/specs/spec-gpu-queue-allocation/stories.yaml)、[epics.md](../_bmad-output/planning-artifacts/epics.md) | 将功能拆分为开发与测试任务 |
| 架构和测试审查 | [architecture_review.md](architecture_review.md)、[test_plan.md](test_plan.md) | 整理风险、测试范围和验收方案 |
| 实验与结果 | [results-summary.md](../experiments/results-summary.md) | 汇总实验记录和验证结果 |

多卡功能的追溯示例为：CAP-2 同型号一次分配约束 → story 3-9 → `Dispatcher.try_allocate_gpu()` → `test_multigpu_allocates_two_same_model`、`test_multigpu_insufficient_blocks_fcfs_head`。

需求分支 `feat/bmad-req-docs` 包括以下材料。相关成果已纳入本报告的需求追溯和成员贡献说明：

- [PRD](https://github.com/waldbetter/compute-queue-allocation/blob/9af786a/_bmad-output/planning-artifacts/prds/prd-compute-queue-allocation-2026-11-25/prd.md)。
- [项目规则](https://github.com/waldbetter/compute-queue-allocation/blob/9af786a/docs/project-context.md)：13 条，待团队评审。
- [决策日志](https://github.com/waldbetter/compute-queue-allocation/blob/9af786a/docs/decision-log.md)。
- [AI 使用说明](https://github.com/waldbetter/compute-queue-allocation/blob/9af786a/docs/ai-usage.md)。

规格维护的重点包括：旧单卡描述与多卡实现的同步、WebSocket 规划与当前轮询实现的对齐，以及角色权限范围的确认。

## 3. 架构决策与人工复核

| 架构取舍 | 对应实现或材料 | 收益与代价 |
| --- | --- | --- |
| 悲观行锁及同事务更新 | 架构 AD-1、Dispatcher | 统一提交任务、GPU 和逐卡日志；需核验锁竞争 |
| 本地 subprocess 执行 | SPEC、ProcessManager | 启动链路较短；需管理进程树和异常恢复 |
| 严格 FCFS | 排序代码、队首阻塞用例 | 保持提交顺序；队首资源不足时后续任务等待 |
| 同型号组队 | story 3-9、型号筛选代码 | 降低混合设备性能差异；限制可用设备组合 |
| 逗号串记录多卡 | SPEC Q6、Task 模型 | 简化关联结构；需约束长度、设备映射和一致性 |

架构评审关注 MySQL 行锁、服务退出状态恢复与设备索引。在报告中将队首阻塞归为调度策略，将跨型号 DDP 问题归为性能风险，并分别整理运行失败与环境问题。

## 4. 实验 A：开发投入与测试结果

实验对象为 story 3-6 任务取消与终止、story 3-9 多卡同型号分配。方案分别设置 BMAD 规划组与口述需求组。刘宇欣提供开发投入，余欣宇提供测试记录，陈心瑶完成分析。

| 故事 | 开发投入（估算） | 实验数据表中的测试结果 |
| --- | ---: | --- |
| 3-6 任务取消与终止 | 120 分钟 | pass |
| 3-9 多卡同型号分配 | 90 分钟 | pass |

两项投入合计 210 分钟，差 30 分钟，以 story 3-9 为基准，相对差值为 33.3%。该值描述两项任务的投入差异。任务终止涉及平台相关的进程管理，多卡分配涉及型号、数量及事务协调，分析结合两者的功能复杂度展开。

实现问题主要包括 Windows reload 兼容性、进程树清理、队首阻塞及跨型号 DDP 性能风险。规划材料帮助明确状态转换、同型号一次分配和逐卡回收等验收点。

详见[实验 A 分析](../experiments/experiment-a-analysis.md)及[原始数据](../experiments/experiment-a-raw.csv)。

## 5. 实验 B：多卡需求变更与影响

实验 B 以 CHG-02 多卡需求增量为主要对象，并检查共用回收路径的任务终止和 FCFS 策略。变更涉及模型、Schema、API、Dispatcher、ProcessManager、前端和测试，已整理 12 个核心文件的静态影响清单。

单卡约束扩展后，请求支持卡数与型号，调度器在同一事务中选择所需设备，进程接收设备列表，退出时按任务绑定批量回收 GPU。单卡显示字段保留为第一张卡。

工作量记录中，story 3-9 的开发投入估算为 90 分钟，归入实验 A；实验 B 的独立计时及事前预测列为待补记录。后续提交 `092db91..7299331` 新增 9 个文件、883 行，其中 6 个为测试文件，该统计对应测试材料扩充。

静态核查发现，多卡 ID 字段长度为 64 字符，而 ID 1–64 的逗号串需要 182 字符。后续应结合 MySQL 验证字段容量，并检查设备主键与 CUDA 索引映射、数据库迁移及重启恢复。

详见[实验 B 记录](../experiments/experiment-b-record.md)、[变更影响汇总](change-impact.md)及[Git 差异](../evidence/diffs/d-experiment-b-evidence.md)。

## 6. 测试结果、规划收益与改进事项

测试结果采用[历史测试汇总](../evidence/test-logs/historical-results.md)及实验原表，按批次列示。

| 历史批次 | 记录结果 | 问题或关注点 |
| --- | --- | --- |
| `backend/all_test3.txt` | 67 项通过，52.93 秒，3 条 mysql 标记警告 | 历史整体通过批次 |
| `backend/testresult.log` | 收集 56 项，至少一个 Dispatcher 测试失败 | 模型调用及 Windows 日志占用 |
| `backend/test_output.txt` | 收集阶段失败 | `app` 模块路径配置 |

规划的主要收益在于统一检查对象：FCFS 顺序、同型号一次分配、逐卡审计及全部释放。维护工作需要同步规格、旧故事、实现与测试前置条件。

| 后续事项 | 当前状态 |
| --- | --- |
| 完整回归与异常路径 | 待复核失败用例、测试前置条件及版本对应关系 |
| MySQL 锁竞争与回滚 | 待专用 `_test` 数据库验证 |
| 真实 GPU 映射、进程树与重启恢复 | 待相应环境验证 |
| 数据字段与升级 | 待处理多卡字符串容量和迁移方案 |
| 需求文档维护与 AI 决策记录 | 在已提交材料基础上开展规则评审与记录补充 |

两项实验与历史测试结果已整理在[结果汇总](../experiments/results-summary.md)，各测试批次分别记录。

## 7. 成员贡献与 AI 使用

| 成员 | 负责内容 | 相关提交或产物 |
| --- | --- | --- |
| 刘宇欣 | 开发实现 | 模型、API、调度、进程管理、前端、手册和截图；`ad964a4`、`e8913ca`、`2a04f45`、`6847e8c`、`23fdaa9` 等 |
| 余欣宇 | 测试与架构 | 架构评审、风险、测试计划、变更分析、缺陷模板和回归测试；`67c8cda`、`092db91`、`7299331` |
| 李之尹 | 需求与流程 |  PRD、Epic、项目规则、决策日志及 AI 使用说明，提交号 `9af786a` |
| 陈心瑶 | 实验与报告 | 实验计划、原始数据、实验分析、变更记录、结果汇总与最终报告；`1b47e53`、`4aaa42b`、`18dc454`  |


## 8. 交付结论

项目已形成具备任务排队、同型号多卡分配、子进程执行与资源回收逻辑的单机 MVP。实验分析归纳了开发投入、测试结果、跨模块变更及规划维护的经验，并配套整理了影响清单和 Git 差异。
