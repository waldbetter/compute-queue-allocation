# AI 建议否决决策日志

更新日期 2026-12-08

收录成员 `waldbetter` 提供的 3 条有截图支持的人工不采纳记录。

## DEC-007 拒绝跨型号混合分配 GPU

- **关联需求**。CAP-2、FR-03、BC-02、Story 3-9。 [PRD FR-03](../_bmad-output/planning-artifacts/prds/prd-compute-queue-allocation-2026-11-25/prd.md#L48)
- **AI 建议**。截图中的 Builder Seed-Code 建议取消多卡筛选中的型号限制。从空闲卡中凑齐任务所需数量即可启动，目的是缩短等待同型号卡的时间。
- **人工决定与理由**。截图底部可见回复开头「不采纳」。可见理由是多卡任务要求同型号一次性分配，以避免把性能不同的卡编入同一训练任务。回复后文被截图截断。
- **保留方案与核对依据**。多卡任务只整组分配同型号空闲卡，数量不足时继续排队。调度代码保留型号筛选，仓库有同型号分配和指定型号不足的测试用例。 [调度器](../backend/app/core/dispatcher.py#L77) · [多卡用例](../backend/tests/test_multigpu.py#L52)

![图 1。Builder Seed-Code 建议跨型号组卡，人工回复可见不采纳的开头和部分理由。](../Pictures/Coding/DenyAI/1.png)

## DEC-004 拒绝在 MVP 启用任务优先级

- **关联需求**。CAP-2、FR-02、BC-02、Story 3-3。 [PRD FR-02](../_bmad-output/planning-artifacts/prds/prd-compute-queue-allocation-2026-11-25/prd.md#L47)
- **AI 建议**。先实现非抢占式优先级。等待中的任务按 `priority DESC, submitted_at ASC, id ASC` 排序，并在提交表单中增加优先级选项。已经运行的任务继续执行。
- **人工决定与理由**。回复明确表示不采纳，因为启用优先级会改变当前按提交时间和任务 ID 排序的 FCFS 规则。优先级调度可作为后续需求单独评审。
- **保留方案与核对依据**。任务模型保留 `priority` 字段，调度器仍只按提交时间、任务 ID 升序取队首。仓库有 FCFS 顺序用例。 [任务模型](../backend/app/models/task.py#L29) · [队首查询](../backend/app/core/dispatcher.py#L66) · [FCFS 用例](../backend/tests/test_dispatcher.py#L124)

![图 2。Builder Seed-Code 建议非抢占式优先级，人工明确决定 MVP 保留 FCFS。](../Pictures/Coding/DenyAI/2.png)

## DEC-008 拒绝跳过资源不足的队首任务

- **关联需求**。CAP-2、FR-02、FR-03、BC-02、Story 3-3、Story 3-9。 [PRD FR-02 与 FR-03](../_bmad-output/planning-artifacts/prds/prd-compute-queue-allocation-2026-11-25/prd.md#L47)
- **AI 建议**。当队首凑不齐所需同型号卡时，扫描其余 `QUEUED` 任务，让当前能获得足量同型号卡的任务先执行，以提高 GPU 利用率。
- **人工决定与理由**。回复明确表示不采纳。跳过队首会改变用户看到的排队顺序，因此继续采用严格 FCFS 和队首阻塞，并记录可能的吞吐量代价。
- **保留方案与核对依据**。队首需要的卡数不足时结束本轮分配，后续任务继续排队。仓库有后续单卡任务在队首阻塞时继续等待的测试用例。截图未提供吞吐量实测结果。 [分配分支](../backend/app/core/dispatcher.py#L101) · [队首阻塞用例](../backend/tests/test_multigpu.py#L140)

![图 3。Builder Seed-Code 建议跳过阻塞队首，人工明确选择保留队首阻塞。](../Pictures/Coding/DenyAI/3.png)
