# 项目 AI 使用记录

## 工具与 BMAD 版本

| 工具或配置 | 可确认的使用范围 |
| --- | --- |
| BMAD Method `6.12.4` | 当前工作区安装清单中，安装版本及内置 `core`、`bmm` 模块版本均为 `6.12.4`。| 
| Trae IDE | 项目 SPEC 将 Trae 记为 Windows **开发环境**，BMAD 安装清单包含 Trae 集成配置。 | 
| OpenAI Codex | 用于**整理需求**与验收追溯、编写项目规则和课程文档、核对编号与引用。 |

## 项目开发环节AI交互过程

| 环节 |  AI 参与内容与产物 | 人工审核情况 |
| --- | --- | --- |
| <div style = "width:13cm">数据库初始化![](../Pictures/Coding/1.png)</div> |排查 `gpus.notes` 字段缺失的问题，指出 ORM 模型与手写建表 SQL 不一致，建议由 SQLAlchemy 根据模型自动建表。 | **采纳。** 决定重写 `init_db.py`，删除手写建表 SQL。 |
| GPU 并发分配![](../Pictures/Coding/2.png) |  建议对队首任务和目标 GPU 加行锁，在同一事务内更新状态并写入分配日志，防止同一张卡被重复分配。 | **采纳。** 组员确认先锁任务、再锁 GPU，最后统一提交，并提出增加 50 路 MySQL 并发测试。 |
| 后端异常响应与跨域处理![](../Pictures/Coding/3.png) |  分析 HTTP 500 与 CORS 错误同时出现的原因，建议调整 `main.py` 的中间件注册顺序，让异常响应也带上 CORS 响应头。 | **采纳。** 继续当前方案，以较小代价修改代码。 |
| 同型号 GPU 多卡分配![](../Pictures/Coding/4.png) |  建议按目标型号筛选空闲 GPU，凑齐所需卡数后一次分配。卡数不足时，队首任务继续等待。 | **采纳。** 组员确认按目标型号选卡，凑齐后再分配。 |
| 前端任务状态自动刷新![](../Pictures/Coding/5.png) |  比较定时轮询和 WebSocket 推送，建议在 `App.vue` 中每 3 秒请求一次现有接口，刷新任务和 GPU 状态。 | **部分采纳。** 组员确认当前版本采用 3 秒轮询，WebSocket 推送暂未实现。 |
| 任务取消与终止的状态限制![](../Pictures/Coding/6.png) |  建议由取消接口处理 `QUEUED` 任务，由终止接口处理 `PENDING` 和 `RUNNING` 任务。 | **采纳。** 组员同意按任务状态区分取消和终止操作。 |
| 任务终止与 GPU 回收![](../Pictures/Coding/7.png) |  建议停止运行中的进程，将任务标为 `TERMINATED`，并释放该任务占用的所有 GPU。 | **部分采纳。** 组员确认已有任务终止和 GPU 回收代码。 |

## 需求相关文件AI交互过程

| 环节 | 实际调用SKILL | AI 参与内容与产物 | 
| --- | --- | --- |
|<div style = "width :10cm"> 需求整理 ![](../Pictures/Request/1.png) </div>| `bmad-prd` | 根据 SPEC、架构、源码和历史材料编写 13 项 FR、7 项 NFR、业务约束及验收条件，保留已实现、计划和待验证的边界。 [PRD](../_bmad-output/planning-artifacts/prds/prd-compute-queue-allocation-2026-11-25/prd.md) · [BMAD 决策日志](../_bmad-output/planning-artifacts/prds/prd-compute-queue-allocation-2026-11-25/.memlog.md) | 
| Epic 与验收追溯 ![](../Pictures/Request/2.png)| `bmad-create-epics-and-stories` | 在既有 `epics.md` 内沿用 29 个 Story 编号，新增 2 个 Story，建立 49 条 Given–When–Then 验收标准及需求、Story 与用例的追溯。校验编号、覆盖和链接。 [Epic 与用户故事](../_bmad-output/planning-artifacts/epics.md) | 
| 项目规则 ![](../Pictures/Request/3.1.png)![](../Pictures/Request/3.2.png)| `bmad-project-context` | 基于源码、架构和测试提出 13 条规则，展示原生规则块供确认。经允许写入后，将同一规则正文映射至课程交付文档，并补上依据和验证方法。 [AGENTS.md](../AGENTS.md) · [课程版项目规则](project-context.md) | 
| AI 建议否决证据整理 ![](../Pictures/Request/4.png)| Codex，未调用专项 BMAD Skill | 检查可见 Git 分支、架构取舍和实验材料，整理 6 条待核实线索，并记录 AI 原文、团队否决与确认信息的缺口。 [否决决策日志](decision-log.md) | 
| AI 使用归档 ![](../Pictures/Request/5.png)| Codex，未调用专项 BMAD Skill | 整理版本、实际调用、产物、审核过程和局限性，汇总为本文件。 | 

## 项目记录整理

- Git 提交 `3310d38` 归档了 BMAD 规划材料，包括 SPEC、架构、Story 清单和 Sprint 状态。各文件对应的原始对话、具体 Skill、模型及参与者待补充。保留旧版材料作为历史来源。 [SPEC](../_bmad-output/specs/spec-gpu-queue-allocation/SPEC.md) · [架构文档](../_bmad-output/planning-artifacts/architecture/ARCHITECTURE-SPINE.md) · [历史 Story 清单](../_bmad-output/specs/spec-gpu-queue-allocation/stories.yaml)
- 实验 A 的计划与数据将 Story 3-6「任务取消与终止」记为走 BMAD 完整规划的实验组，将 Story 3-9「多卡同型号分配」记为口述需求对照组。两条开发投入为回忆估算，测试条目有记录但随附材料中没有原始运行日志。原始记录可用 `git show 1b47e53:experiments/experiment-a-plan.md` 和 `git show 4aaa42b:experiments/experiment-a-raw.csv` 查看。
- SPEC 设有「组内确认」章节，架构评审记录标注测试与架构验证负责人 B，并记录可靠性问题和验收限制。相关材料可回查方案及评审结论。 [SPEC 决策记录](../_bmad-output/specs/spec-gpu-queue-allocation/SPEC.md#L84) · [架构评审](architecture_review.md#L124)
- 2026 年 12 月 2 日，在 Windows 环境下使用 Python 3.12.10 和 pytest 8.4.2 运行后端回归测试。共执行 87 项用例，**82 项通过、5 项失败**，耗时 17.98 秒。先来先服务调度、同型号 GPU 分配、多卡任务退出后释放全部 GPU、排队任务取消等用例均通过。5 项失败均出现在 `test_process_manager.py`，分别涉及任务启动后的状态切换、正常退出后的完成状态、非零退出码、停止活动进程和日志文件生成。失败原因待结合完整日志定位。![](../Pictures/Testing/1.png)![](../Pictures/Testing/2.png)

## 其他成员待补充

| 待补内容 | 可用于复核的材料 |
| --- | --- |
| 成员及日期、实际工具、客户端或模型版本、各自使用的 BMAD 版本与 Skills | 会话导出、调用记录或当时的安装清单 |
| AI 参与的 Story 或工作环节、生成内容、人工修改与最终产物 | 会话摘录和文件版本、提交或 PR |
| 审核人、确认日期、决定及理由 | 有出处的评审记录、会议纪要或对话 |
| 实际运行的验证及其限制 | 测试命令、平台、时间、结果和原始日志 |