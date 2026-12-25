# Reproducing a release

Each row links to the tested commit. Use Python 3.12 or Node.js 26 for the closest match to the release checks. Individual READMEs specify minimum versions and optional dependencies. Run only the repository you need. The examples work in separate directories. No live account is required.

For a first run, download a revision or clone the corresponding project. Change to its root and run the commands in order. The document handoff demo uses a new, empty local directory named `runs`. Some tests create temporary SQLite databases. The optional speech, translation and PDF integrations were outside this check.

| Tested source | Tests | Check command |
| --- | ---: | --- |
| [channel-onboarding · 70c05772](https://github.com/ethanShen1017/channel-onboarding/tree/70c05772d428ab9b13acba990ade031bd3c3ed20) | 6 | `python -m unittest discover` |
| [chat-attachments · 276bf5ae](https://github.com/ethanShen1017/chat-attachments/tree/276bf5aecf491b4b11cbb0f6d4eb684f3ddee51f) | 8 | `python -m unittest discover` |
| [chat-recall · e05ce456](https://github.com/ethanShen1017/chat-recall/tree/e05ce4560e871ac6f5f0c6aa18036a5296bbca29) | 19 | `node --test` |
| [chat-reminders · 4d1bff08](https://github.com/ethanShen1017/chat-reminders/tree/4d1bff087d329fe4b6864e3fabc0bcc26efb3500) | 5 | `node --test` |
| [response-escalation · 683a5b8c](https://github.com/ethanShen1017/response-escalation/tree/683a5b8cf5630bf1614fc10a797a1ea5a76c4c68) | 10 | `python -m unittest discover` |
| [article-reader · 7ba172db](https://github.com/ethanShen1017/article-reader/tree/7ba172db6fe356b002f020cb1165dc631d1acc3f) | 5 | `python -m unittest discover` |
| [transcript-pipeline · 40f273e2](https://github.com/ethanShen1017/transcript-pipeline/tree/40f273e21b0cd34409355950e5aced2528d898d6) | 11 | `python -m unittest discover -s tests` |
| [document-handoff · b7a457a8](https://github.com/ethanShen1017/document-handoff/tree/b7a457a8c5cf90badbcce62dfc01397e4d31bbf1) | 8 | `python -m unittest discover` |
| [research-curation · fce0d4f3](https://github.com/ethanShen1017/research-curation/tree/fce0d4f3a88a47dd0c03eae687ff8700da4f3254) | 14 | `python -m unittest discover -s tests` |
| [highlight-replay · 3fe61e10](https://github.com/ethanShen1017/highlight-replay/tree/3fe61e1048b12b1cbb0b7ffc1979bf00c4fcc155) | 19 | `python -m unittest discover -s tests` |
| [feedback-gates · a279c2f7](https://github.com/ethanShen1017/feedback-gates/tree/a279c2f7e4bc85c3a25743ba90038ffa460f560c) | 13 | `python -m unittest discover -s tests` |
| [digest-ingest · aca03b7a](https://github.com/ethanShen1017/digest-ingest/tree/aca03b7a5e8d276c617b19ee805fba75bd8e073c) | 10 | `python -m unittest discover -s tests` |
| [digest-ranker · 7f327e52](https://github.com/ethanShen1017/digest-ranker/tree/7f327e52e26a42524fbfaac51804b1860dcd4468) | 8 | `python -m unittest discover` |
| [shopping-workflows · ba504ffe](https://github.com/ethanShen1017/shopping-workflows/tree/ba504ffecb67fc8c5a915bf36b0fe7644958d560) | 32 | `node --test` |
| [session-policy · ea6ccedc](https://github.com/ethanShen1017/session-policy/tree/ea6ccedcdb5e185f1c5102d1ab9235d308044525) | 12 | `python -m unittest discover` |
| [session-alerts · 94164c6c](https://github.com/ethanShen1017/session-alerts/tree/94164c6ca35c76e3aa0484e071b1223e257d3b54) | 16 | `python -m unittest discover` |
| [model-ops · bde034b2](https://github.com/ethanShen1017/model-ops/tree/bde034b2f15df124013fea5cbc836e79b6849a12) | 16 | `python -m unittest discover -s tests` |
| [operations-dashboard · ae6c136a](https://github.com/ethanShen1017/operations-dashboard/tree/ae6c136a124aa9452424c79a9a4791cf860a3d0e) | 8 | `python -m unittest discover` |
| [instance-control · 197c1f15](https://github.com/ethanShen1017/instance-control/tree/197c1f158f830d1921bd2f781749c5b6aa73f730) | 7 | `python -m unittest discover` |
| [migration-audit · 2a5ed052](https://github.com/ethanShen1017/migration-audit/tree/2a5ed052956029262c0350a6017d14a77c3d856e) | 7 | `python -m unittest discover` |
| [deal-evidence · 42bf9f79](https://github.com/ethanShen1017/deal-evidence/tree/42bf9f79397c4fb360f175bc05614c770f5c921c) | 7 | `python -m unittest discover` |
| [hiring-signals · 1d8a9588](https://github.com/ethanShen1017/hiring-signals/tree/1d8a95886093686ac96fd04f158d1fb99ed27c49) | 12 | `python -m unittest discover` |
| [usage-benchmark · e286bc62](https://github.com/ethanShen1017/usage-benchmark/tree/e286bc6255a6406ac57bc10d85a9a2b4d7fe74a2) | 7 | `python -m unittest discover` |
| [trajectory-prediction · c4612d3b](https://github.com/ethanShen1017/trajectory-prediction/tree/c4612d3b0969529d50a9409876c3e81ddbf5cbcb) | 7 | `python -m unittest discover` |

## Example runs

### [channel-onboarding](https://github.com/ethanShen1017/channel-onboarding)

```sh
python onboarding.py rehearsal.json
```

### [chat-attachments](https://github.com/ethanShen1017/chat-attachments)

```sh
python demo.py
```

### [chat-recall](https://github.com/ethanShen1017/chat-recall)

```sh
node demo.mjs
```

### [chat-reminders](https://github.com/ethanShen1017/chat-reminders)

```sh
node demo.mjs
```

### [response-escalation](https://github.com/ethanShen1017/response-escalation)

```sh
python demo.py
```

### [article-reader](https://github.com/ethanShen1017/article-reader)

```sh
python reader.py examples/article.html --json
```

### [transcript-pipeline](https://github.com/ethanShen1017/transcript-pipeline)

```sh
python examples/make_demo.py
python pipeline.py examples/jobs.json --out runs/demo
python pipeline.py examples/jobs.json --out runs/demo
```

### [document-handoff](https://github.com/ethanShen1017/document-handoff)

```sh
mkdir runs
python handoff.py publish examples runs sample
python handoff.py verify examples runs sample
```

### [research-curation](https://github.com/ethanShen1017/research-curation)

```sh
python curate.py examples/events.jsonl
```

### [highlight-replay](https://github.com/ethanShen1017/highlight-replay)

```sh
python -m highlight_replay predict examples/trial.json --case s01 --editor e01
python -m highlight_replay status examples/trial.json --as-of 2030-01-08T12:00:00Z
python -m highlight_replay compare examples/trial.json
```

### [feedback-gates](https://github.com/ethanShen1017/feedback-gates)

```sh
python feedback_gates.py examples/round.json
```

### [digest-ingest](https://github.com/ethanShen1017/digest-ingest)

```sh
python digest_ingest.py examples/feed.json
```

### [digest-ranker](https://github.com/ethanShen1017/digest-ranker)

```sh
python demo.py
```

### [shopping-workflows](https://github.com/ethanShen1017/shopping-workflows)

```sh
node examples/compare.mjs
node examples/demo.mjs
```

### [session-policy](https://github.com/ethanShen1017/session-policy)

```sh
python demo.py --json
```

### [session-alerts](https://github.com/ethanShen1017/session-alerts)

```sh
python demo.py
```

### [model-ops](https://github.com/ethanShen1017/model-ops)

```sh
python -m model_ops status examples/snapshot.json
python -m model_ops status examples/outage.json
```

### [operations-dashboard](https://github.com/ethanShen1017/operations-dashboard)

```sh
python dashboard.py
python dashboard.py --html preview.html
```

### [instance-control](https://github.com/ethanShen1017/instance-control)

```sh
python control.py
```

### [migration-audit](https://github.com/ethanShen1017/migration-audit)

```sh
python demo.py
```

### [deal-evidence](https://github.com/ethanShen1017/deal-evidence)

```sh
python deals.py
python deals.py --mode expanded
```

### [hiring-signals](https://github.com/ethanShen1017/hiring-signals)

```sh
python review.py
```

### [usage-benchmark](https://github.com/ethanShen1017/usage-benchmark)

```sh
python benchmark.py
```

### [trajectory-prediction](https://github.com/ethanShen1017/trajectory-prediction)

```sh
python motion.py
```
