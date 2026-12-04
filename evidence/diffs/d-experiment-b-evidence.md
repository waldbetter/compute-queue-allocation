# 实验 B 的 Git 差异说明

- 整理人：陈心瑶。
- 主分支基线：`7299331`；实验材料合并版本：`b01a4f3`。

## 1. 多卡代码归档

`ad964a4` 归档 Task 模型，包含 `gpu_count` 与多卡结果字段；`e8913ca` 归档 API；`2a04f45` 归档 Dispatcher、ProcessManager、任务终止和多卡功能。这些早期归档共同覆盖模型、接口与核心实现。

复核命令：

```powershell
git show --stat ad964a4
git show --stat e8913ca
git show --stat 2a04f45
git show ad964a4:backend/app/models/task.py
```

## 2. 后续测试增量

`git diff --stat 092db91 7299331` 统计新增 9 个文件、883 行、删除 0 行，属于 2026-11-28 的测试材料扩充。

| 新增文件 | 增加行数 | 用途 |
| --- | ---: | --- |
| `evidence/defects/缺陷记录模板.md` | 29 | 缺陷归档模板 |
| `evidence/test-logs/historical-results.md` | 30 | 历史测试汇总 |
| `evidence/test-logs/run-log-template.md` | 35 | 执行记录模板 |
| `tests/test_dispatcher_concurrency.py` | 171 | 专用 MySQL 库、连接保护和异常处理 |
| `tests/test_fcfs.py` | 71 | 时间及 ID 排序 |
| `tests/test_gpu_allocation.py` | 75 | 同型号一次分配与资源不足场景 |
| `tests/test_gpu_consistency.py` | 71 | Task、GPU、AllocationLog 一致性 |
| `tests/test_multigpu.py` | 322 | 多卡测试，与后端同名文件内容相同 |
| `tests/test_task_lifecycle.py` | 79 | 取消和成功、失败后的回收 |
| 合计 | 883 | 6 个测试文件及 3 个记录文件 |

[7299331-concurrency-test.diff](7299331-concurrency-test.diff) 为以下命令的原始输出：

```powershell
git show --format= 7299331 -- tests/test_dispatcher_concurrency.py
```

该差异新增根目录并发测试。旧后端测试与新文件同时保留：旧版使用固定连接并执行删表操作；新版使用 `GPU_QUEUE_TEST_MYSQL_URL` 和 `_test` 库名保护，保留数据库异常。本地补充核查中，两套 MySQL 测试均跳过。

## 3. 业务源码基线

以下命令的输出为空，两个版本之间后端与前端业务目录的文件差异为零：

```powershell
git diff --name-only 23fdaa9 7299331 -- backend frontend
```

本轮整理涉及实验、报告、差异材料与补充核查输出，业务源码保持原有版本。

## 4. 影响清单与差异统计

[change-impact.md](../../docs/change-impact.md) 列出的 12 个核心文件用于静态核查需求、模型、接口、调度、执行、前端和测试的关联。第 2 节的 9 文件、883 行对应具体版本间的测试增量。两项统计分别反映影响范围和后续提交规模。
