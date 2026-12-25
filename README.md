# Engineering projects

A collection of 24 independent projects from November and December 2026. Each repository has its own MIT license, runnable example, tests and Chinese usage notes.

[中文项目记录](PROJECTS.zh-CN.md) · [Development history](HISTORY.md) · [Tested revisions](REPRODUCE.md) · [Machine-readable catalog](projects.json)

## Where to start

- **Which lines would an editor keep?** Try [Highlight Replay](https://github.com/ethanShen1017/highlight-replay) and inspect one decision before comparing a whole week.
- **How can a checkout handle a lost response?** Try [Shopping Workflows](https://github.com/ethanShen1017/shopping-workflows) to see a quote change and reconcile a simulated receipt.
- **What if a translation fails after the recording goes offline?** Run [Transcript Pipeline](https://github.com/ethanShen1017/transcript-pipeline) twice to inspect recovery.
- **What did a migration miss?** Use the local demonstration in [Migration Audit](https://github.com/ethanShen1017/migration-audit) to compare two frozen copies.

## Release scope

The examples use synthetic records. Some repositories extract reusable logic from earlier applications. Others reconstruct the decision process described in a study, operational checklist or integration pilot. Live accounts, private datasets, trained personal profiles, deployment settings and third-party distributions stay outside this collection.

The release check ran **267 tests** and **33 example commands** in clean exports of the individual commits. The commands include repeat runs to check resume behavior. They exercise local code only. They cannot establish current service availability, real-world prediction accuracy, message delivery or payment completion.

## Messaging and reminders · 消息与提醒

| Repository | Working example | Tests |
| --- | --- | ---: |
| [channel-onboarding](https://github.com/ethanShen1017/channel-onboarding) | Rehearse identity checks, account isolation and sync recovery before a live channel is attached. | 6 |
| [chat-attachments](https://github.com/ethanShen1017/chat-attachments) | Exercise a scoped attachment inbox, simple workbook edits and the callback that returns a result to its source. | 8 |
| [chat-recall](https://github.com/ethanShen1017/chat-recall) | Retrieve bilingual history while enforcing room, identity and live membership boundaries. | 19 |
| [chat-reminders](https://github.com/ethanShen1017/chat-reminders) | Exercise reminder CRUD, revision checks and calendar exceptions within a single authorized conversation. | 5 |
| [response-escalation](https://github.com/ethanShen1017/response-escalation) | Replay unanswered mentions and emergencies with cancellation, quiet hours and a bounded retry budget. | 10 |

## Documents and media · 文档与音视频

| Repository | Working example | Tests |
| --- | --- | ---: |
| [article-reader](https://github.com/ethanShen1017/article-reader) | Extract readable content from local documents and report link categories without making network requests. | 5 |
| [transcript-pipeline](https://github.com/ethanShen1017/transcript-pipeline) | Resume source transcription and translation independently, including a retry with the original media offline. | 11 |
| [document-handoff](https://github.com/ethanShen1017/document-handoff) | Verify a local folder handoff with a reader index, duplicate-reference counts and a portable archive. | 8 |

## Research and ranking · 研究与预测

| Repository | Working example | Tests |
| --- | --- | ---: |
| [research-curation](https://github.com/ethanShen1017/research-curation) | Create a review queue for quotes, inferred excerpts and gaps in archived source material. | 14 |
| [highlight-replay](https://github.com/ethanShen1017/highlight-replay) | Compare recency and relevance with agreement voting, topic guidance and a time-bounded shadow replay. | 19 |
| [feedback-gates](https://github.com/ethanShen1017/feedback-gates) | Check verified feedback and evaluate a bounded candidate before making a promotion decision. | 13 |
| [digest-ingest](https://github.com/ethanShen1017/digest-ingest) | Track a feed cursor, distinguish repeated exposures and require evidence before packaging excerpts. | 10 |
| [digest-ranker](https://github.com/ethanShen1017/digest-ranker) | Fit delayed pairwise rankings and compare the result with displayed order and an attainable top-k ceiling. | 8 |

## Shopping and sessions · 购物与会话

| Repository | Working example | Tests |
| --- | --- | ---: |
| [shopping-workflows](https://github.com/ethanShen1017/shopping-workflows) | Check product variants and delivery quotes, reserve a simulated approval once and reconcile lost receipts. | 32 |
| [session-policy](https://github.com/ethanShen1017/session-policy) | Model worker restarts, account checks and owner handoff without retrieving credentials. | 12 |
| [session-alerts](https://github.com/ethanShen1017/session-alerts) | Classify verification, guest and outage incidents with timeout reminders and delivery retry state. | 16 |

## Operations · 系统运维

| Repository | Working example | Tests |
| --- | --- | ---: |
| [model-ops](https://github.com/ethanShen1017/model-ops) | Rehearse capability-aware fallback, summary budgets, privacy-safe status checks and missing balance data. | 16 |
| [operations-dashboard](https://github.com/ethanShen1017/operations-dashboard) | Render time-aware channel health and distinguish a stale check from a confirmed outage. | 8 |
| [instance-control](https://github.com/ethanShen1017/instance-control) | Check scoped lifecycle requests and reconcile ambiguous responses against a simulated instance. | 7 |
| [migration-audit](https://github.com/ethanShen1017/migration-audit) | Compare frozen copies and rehearse two separate cutovers with explicit missing-file and rollback criteria. | 7 |

## Independent studies · 专题研究

| Repository | Working example | Tests |
| --- | --- | ---: |
| [deal-evidence](https://github.com/ethanShen1017/deal-evidence) | Compare a strict financing-event ledger with an expanded review set and retain uncertainty about reported claims. | 7 |
| [hiring-signals](https://github.com/ethanShen1017/hiring-signals) | Track posting changes while distinguishing a genuine closure from a gap in source coverage. | 12 |
| [usage-benchmark](https://github.com/ethanShen1017/usage-benchmark) | Compare development workloads only after task acceptance and metering completeness have been checked. | 7 |
| [trajectory-prediction](https://github.com/ethanShen1017/trajectory-prediction) | Illustrate displacement priors and residuals in two and three dimensions on a synthetic animation curve. | 7 |

## Reuse

The original code and documentation in this collection use the [MIT license](LICENSE). Retain the copyright and permission notice when distributing copies or substantial portions. Third-party tools, models and services have their own terms.
