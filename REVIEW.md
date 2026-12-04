# REVIEW — pid 3257｜【S4-UAT-026】缺陷严重程度与优先级判定标准

> 本文件供主会话复核用，不入仓库（已在 .gitignore）。

## 1. 交付正文

- 路径：E:\AI接单\Clawhunt-2\delivery\solutions\Ninefold\3257-v1.md
- 版本：v1
- 字符数：__CHARS__（实测，`(Get-Content -Raw).Length`）
- 占位符：__PLACEHOLDER_STATUS__

## 2. AC × 承诺 × 实际产物 × 证据路径

| AC | 工单承诺 | 实现产物 | 证据路径 |
| --- | --- | --- | --- |
| 1 四级严重程度，各级判定条件 + 2 个例子 | 阻断/严重/一般/轻微，条件可判定，每级 2 个本项目场景虚构例子 | catalog/severity-levels.json（S1–S4 条件 + 8 例 B1/B2、C1/C2、M1/M2、N1/N2）；docs/defect-severity-standard.md 第 3 节 | evidence/02-validate.log（PASS，重算 8 例）；tests/test_classify.py |
| 2 优先级与严重程度、影响用户数、绕行方案的关系 | P0–P3，写明与三级输入的关系 | catalog/priority-levels.json；正文 4.2–4.6；docs/generated/defect-matrix.md | evidence/02-validate.log（优先级矩阵 4×3）；tests/test_classify.py::test_priority_matrix_covers_all_levels_and_workarounds |
| 3 明确列出阻止上线的缺陷级别 | 哪些级别阻止上线、边界与豁免 | catalog/blocking-rules.json（B-01..B-05）；docs/release-blocking.md | evidence/02-validate.log；evidence/05/06/07 三种闸门结论；tests/test_gate.py |
| 只用虚构数据、不出现客户名称 | 例子全部虚构 | 每条例子 fictional:true，会员企业编号 M-0xx | evidence/02-validate.log（E_EXAMPLE_FICTIONAL / E_SECRET_SCAN）；git grep 结果见第 6 节 |

## 3. 变更文件与 commit

- 仓库：__REPO_URL__
- commit：__COMMIT__（main，38 个受控文件）
- 新增目录：catalog/（4 个 json）、docs/（2 篇 + generated/）、engine/（predicate/classify/catalog/gate/render/negative）、scripts/（validate_catalog、render_matrix、classify_defect、gate_check）、tests/（6 个文件、30 用例）、examples/（4 个 json）、evidence/（9 份日志）、README.md、.gitignore
- 已排除：REQUIREMENT.md、session-id.txt、REVIEW.md、__pycache__

## 4. 实跑命令与真实输出末行

| 命令 | 末行 | 退出码 |
| --- | --- | --- |
| `python scripts/render_matrix.py --check` | [check] 生成文件 docs/generated/defect-matrix.md 与 catalog 一致 | 0 |
| `python scripts/validate_catalog.py` | [result] PASS：级别、条件、例子、优先级、闸门与正文全部一致 | 0 |
| `python scripts/validate_catalog.py --self-test-negative` | [negative] PASS：15/15 全部按预期变红 | 0 |
| `python -m unittest discover -s tests -t . -v` | Ran 30 tests in 0.234s / OK | 0 |
| `python scripts/gate_check.py --defects examples/open-defects-blocked.json` | 上线结论：阻止上线（命中 B-01/B-02/B-03/B-04） | 1（预期） |
| `python scripts/gate_check.py --defects examples/open-defects-allowed.json` | 上线结论：允许上线 | 0 |
| `python scripts/gate_check.py --defects examples/open-defects-waived.json` | 上线结论：允许上线（豁免 B-03） | 0 |
| `python scripts/classify_defect.py --example B1` | 优先级：P0 | 0 |
| `python scripts/classify_defect.py --facts examples/facts-sample.json` | 优先级：P2 | 0 |

## 5. assets[] 与仓库 URL

__ASSETS__

## 6. 匿名访问与合规实测

__ANON__

## 7. solution / draft 自检

- 未调用 POST /api/v1/problems/3257/solution（遵守铁律：提交由主会话执行）。
- 未调用 POST /solution/draft：本单为平台提交类操作，交由主会话在复核后统一执行 draft 自检与 precheck。
- 正文为手写 Markdown，未使用链接跳转式交付；assets 仅列仓库文件 blob 路径。

## 8. 已知缺口

1. 本单为文档类交付，未连接 MySQL/Redis/PG 中间件（工单未要求）。
2. 30 家 / 50 家阈值基于 100 家会员企业规模设定；规模变化需改 catalog 后重跑渲染。
3. 正文判定表为生成块，手改会与 catalog 漂移并被校验判红（有意设计）。
4. gate_check 以未关闭缺陷清单 JSON 为输入，不负责缺陷状态流转本身。
5. 建仓经共享队列完成（请求 __RQID__），若队列限流失败需重排队列后替换正文 URL 与 sha。
