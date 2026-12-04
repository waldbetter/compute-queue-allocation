# 陈心瑶的分阶段提交说明

整理日期：2026-12-04。

计划、原始数据和实验 A 分析已分别提交为 `1b47e53`、`4aaa42b`、`18dc454`；实验 B 与变更影响分析已提交为 `c9bb661`，结果汇总已提交为 `1ba87d5`。主分支 `7299331` 已通过 `b01a4f3` 合并到 `d/experiment-report`。本轮补充李之尹已提交的需求成果说明，并提交最终报告。

## 交付索引

| 文件 | 内容 |
| --- | --- |
| [experiment-a-plan.md](experiment-a-plan.md) | 已提交的实验方案 |
| [experiment-a-raw.csv](experiment-a-raw.csv) | 已提交的实验数据 |
| [experiment-a-analysis.md](experiment-a-analysis.md) | 开发投入、测试结果和规划分析 |
| [experiment-b-record.md](experiment-b-record.md) | 多卡需求演化、影响和回归结果 |
| [results-summary.md](results-summary.md) | 两项实验、历史测试和已提交需求成果汇总 |
| [change-impact.md](../docs/change-impact.md) | 陈心瑶整理的跨模块影响清单 |
| [final-report.md](../docs/final-report.md) | 项目成果、BMAD、实验 A/B、测试和成员贡献 |
| [差异说明](../evidence/diffs/d-experiment-b-evidence.md) | Git 归档版本、测试增量和差异附件 |

测试部分主要引用余欣宇的测试摘要与评审材料。刘宇欣、余欣宇、李之尹、陈心瑶分别负责开发、测试与架构、需求与流程、实验与报告。

## 1. 提交需求成果说明与最终报告

在仓库根目录执行：

```powershell
git status --short --branch
git add experiments/results-summary.md docs/final-report.md experiments/submission-guide.md
git diff --cached --stat
git commit -m "docs: 补充需求成果说明并完成最终报告"
```

本次提交包含结果汇总的补充修改、最终报告和本提交说明，共 3 个文件。

## 2. 可选：提交补充核查附件

陈心瑶的本地 SQLite 核查输出保存在 `evidence/test-logs/d-2026-12-04/`。如需归档附件，可单独提交：

```powershell
git add evidence/test-logs/d-2026-12-04
git diff --cached --stat
git commit -m "docs: 归档本地补充核查记录"
```

## 3. 检查并推送

每次提交前查看暂存内容；完成本地提交后检查历史并推送自己的分支：

```powershell
git status --short --branch
git log -8 --oneline
git push origin d/experiment-report
```

本地未跟踪文件保持在本机。分支推送后，按团队流程发起合并请求，将报告合入主分支。

## 后续跟踪

| 事项 | 跟踪方式 |
| --- | --- |
| 实验 B 预测与独立计时 | 按实验 B 工作量表补充记录 |
| 回归失败与测试前置条件 | 刘宇欣、余欣宇复核并保留后续输出 |
| MySQL、真实 GPU 和进程树 | 按测试计划开展专项验证 |
| 需求与 AI 决策材料 | 李之尹已提交相关文档，后续维护项目规则和决策记录 |
