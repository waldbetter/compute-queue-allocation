# 测试执行记录 · 2026-12-02

- **执行日期与时间**。2026-12-02，11:42:16
- **执行人**。`YuXinyu327`
- **操作系统**。Windows11
- **Python 与 pytest**。Python 3.12.10，pytest 8.4.2，配置文件为 `pytest.ini`，asyncio 模式为 `AUTO`。
- **数据库类型与版本**。日志可见 `aiosqlite` 和 SQLite 连接清理。

## 结果汇总

| 指标 | 截图所示结果 |
| --- | --- |
| collected | 87 |
| passed | 82 |
| failed | 5 |
| 耗时 | 17.98 秒 |

环境截图和汇总截图显示相同的 5 个失败用例，收集数与通过数、失败数之和一致，因此按同一批次归档。

## 失败用例

5 项均出现在 `tests/test_process_manager.py`。表中记录截图可见的断言差异。

| 用例 | 截图可见的断言差异 |
| --- | --- |
| `test_pm_launches_pending_to_running` | 实际为 `FAILED`，预期为 `RUNNING`。 |
| `test_pm_process_exit_zero_becomes_completed` | 实际为 `FAILED`，预期为 `COMPLETED`。 |
| `test_pm_process_exit_nonzero_becomes_failed` | 实际退出码为 `-1`，预期为 `5`。 |
| `test_pm_stop_kills_active_processes` | 实际为 `FAILED`，预期为 `RUNNING`。 |
| `test_pm_log_file_created` | 截图摘要显示 `assert False`。完整堆栈待补充。 |

## 日志文件与截图

- ![测试环境和用例明细](../2026-12-02-pytest-environment.png)
- ![失败摘要和最终结果](../2026-12-02-pytest-summary.png)