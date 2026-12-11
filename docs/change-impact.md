# 变更影响分析：多卡分配与任务回收

- 负责人：陈心瑶。
- 业务基线：`7299331`；实验材料合并版本：`b01a4f3`。
- 文档同步基线：主分支 `95005da`；本轮更新日期：2026-12-09。
- 相关材料：[变更分析](change_impact.md)、[实验 B 记录](../experiments/experiment-b-record.md)。

## 1. 变更范围

主变更为 CHG-02 / story 3-9：将原规划中的单卡约束扩展为同型号多卡一次性分配。CHG-01 / story 3-6 的任务终止共用进程管理和 GPU 回收路径；CHG-03 保留严格 FCFS 的队首等待策略。

## 2. 核心文件影响矩阵

下表为 12 个核心文件的静态核查清单。

| 文件 | 实现或文档变化 | 检查重点 |
| --- | --- | --- |
| [Task 模型](../backend/app/models/task.py) | 保存首卡字段和多卡 ID 串 | 字段兼容与字符串容量 |
| [Task Schema](../backend/app/schemas/task.py) | 卡数范围 1–64，响应包含多卡字段 | 合法值、越界值与响应一致性 |
| [Task API](../backend/app/api/routes/tasks.py) | 接收卡数与型号，区分取消和终止 | 请求传递与状态转换 |
| [Dispatcher](../backend/app/core/dispatcher.py) | 锁定队首任务与同型号 GPU，统一提交 | FCFS、一次分配与 MySQL 行锁 |
| [ProcessManager](../backend/app/core/process_manager.py) | 传递设备列表，按任务绑定批量回收 | 正常、失败、终止和重启路径 |
| [App.vue](../frontend/src/App.vue) | 多卡输入与显示、取消和终止按钮、轮询 | 页面状态与接口一致性 |
| [多卡测试](../backend/tests/test_multigpu.py) | 覆盖型号、卡数、排队和释放 | 手册列出的 15 项多卡场景 |
| [任务测试](../backend/tests/test_tasks.py) | 覆盖创建、查询、队列位置和取消 | API 行为与任务状态 |
| [进程测试](../backend/tests/test_process_manager.py) | 覆盖完成、失败、启动错误与关闭 | GPU 反向绑定和测试前置条件 |
| [SPEC](../_bmad-output/specs/spec-gpu-queue-allocation/SPEC.md) | Q6 记录多卡增量及同型号约束 | 设备映射与功能范围 |
| [故事文件](../_bmad-output/specs/spec-gpu-queue-allocation/stories.yaml) | 包含多卡故事 3-9 | 同步旧故事中的单卡描述 |
| [Epic](../_bmad-output/planning-artifacts/epics.md) | 关联多卡功能及整体规划 | 对齐权限、实时更新与当前实现 |

## 3. 架构与数据兼容

1. **事务边界。** 任务状态、全部 GPU 绑定及逐卡 ALLOCATE 日志在同一事务中提交。
2. **单卡兼容。** `allocated_gpu_id` 保留第一张卡；资源占用按 `GPU.current_task_id` 判断，并与多卡显示保持一致。
3. **数据库演化。** 既有数据库升级需采用迁移方案；当前 `create_all()` 用于建表，`--reset` 用于重建。
4. **字段容量。** ID 为 1–64 的逗号串需要 182 字符，现有多卡字段为 64 字符，应检查 MySQL 存储边界并调整字段或参数约束。
5. **设备映射。** 数据库主键与 CUDA 索引的映射需在真实 GPU 环境验证。
6. **生命周期。** 正常完成、启动失败、非零退出、终止及服务重启分别检查资源释放和状态恢复。

## 4. 测试与运行问题

| 核查点 | 观察结果 | 后续处理 |
| --- | --- | --- |
| MySQL 连接保护 | 根目录新测试使用独立 URL 和 `_test` 库名保护；旧后端测试保留固定连接和删表操作 | 统一测试库配置和连接保护 |
| 异常处理 | 旧并发测试将异常转换为 False，新测试保留异常 | 核对异常传播及失败输出 |
| 根目录 fixtures | 需显式注册 `backend/tests/conftest.py` 中的 fixtures | 统一测试入口 |
| GPU 绑定和外键准备 | 补充核查出现 GPU 反向绑定及数据插入顺序相关失败 | 刘宇欣、余欣宇复核测试前置条件 |
| 日志目录 | 直接调用内部 tick 的用例触发目录初始化问题 | 补齐目录前置条件 |
| 进程关闭断言 | 旧用例包含宽松的 returncode 断言，并期待 GPU 保持 RUNNING | 增强进程清理和状态恢复断言 |

## 5. 测试结果

根据[历史测试说明](../evidence/test-logs/historical-results.md)记录如下：

| 批次 | 结果 |
| --- | --- |
| `backend/all_test3.txt` | 67 项通过，52.93 秒，3 条警告 |
| `backend/testresult.log` | 收集 56 项，至少一项失败，另有日志占用错误 |
| `backend/test_output.txt` | 模块路径等原因导致收集失败 |
| [实验原表](../experiments/experiment-a-raw.csv)中的故事测试 | 3-6、3-9 均记录为 pass |
| [2026-12-02 测试记录](../evidence/screenshots/test-logs/2026-12-02-pytest-run.md) | 收集 87 项，82 项通过、5 项失败，耗时 17.98 秒；失败集中在进程管理测试 |

各批次分别列示。12 月 2 日截图显示启动、退出、关闭及日志创建相关失败，需核对完整堆栈和测试前置条件；结果汇总见[实验汇总](../experiments/results-summary.md)。MySQL 并发、真实 GPU 映射、进程树清理和重启恢复列为专项验证事项。

## 6. 成本与预测记录

“—”表示未记录。

| 指标 | 事前预测 | 当前记录 |
| --- | --- | --- |
| 实验 B 独立实施工时 | — | — |
| 影响文件清单 | — | 静态核查 12 个核心文件 |
| 测试工时 | — | — |
| 预测命中率、遗漏率与工时偏差 | — | 待补齐预测清单、独立基线及计时记录后统计 |

story 3-9 的 90 分钟为实验 A 的开发投入估算。后续测试材料扩充新增 9 文件、883 行，详见[Git 差异](../evidence/diffs/d-experiment-b-evidence.md)。

## 7. 结论

本次已整理多卡需求对数据、接口、调度、执行、回收、前端和测试的影响。
