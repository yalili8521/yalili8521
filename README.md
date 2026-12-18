# Yali Li

Engineer who builds, operates and measures LLM systems: a pre-registered benchmark study of
cross-model code review, a live futures execution service with broker reconciliation and a
regression suite, and a scheduled agent fleet graded by a critic agent. Seattle area, WA.
Full write-ups with diagrams at [dearyali.com](https://dearyali.com).

## Selected work

| Repository | What it is | Why it matters |
|---|---|---|
| [berkshire-record](https://github.com/yalili8521/berkshire-record) | Ask questions about Buffett's shareholder letters and get answers with a footnote on every cited passage. Keyword search (BM25) over 3,475 passages, in the browser with no backend ([live site](https://yalili8521.github.io/berkshire-record/)) | A Model Context Protocol server with three tools lets any AI app use it. The letters themselves are not shipped: the repository holds word counts and the opening of each passage, enough to rank it by its full wording. |
| [subscription-tracker](https://github.com/yalili8521/subscription-tracker) | An LLM reads billing emails and proposes subscriptions; a person approves each one before anything is written. React, TypeScript, Vercel functions, PostgreSQL | Nine guardrail rules rerun inside the approval transaction, an append-only audit log, and a 50-case evaluation set (15 adversarial) that gates CI. |
| [cross-model-review](https://github.com/yalili8521/cross-model-review) | Does a second AI model from another provider catch the bugs the first reviewer missed? Measured on GitHub's ReviewBench (25 real PRs, 13 languages, 342 human-labeled golden issues): Claude Code and Codex CLI each reviewed alone and as the other's second opinion, scored by ReviewBench's own judge and by a second judge from a third provider | The number nobody publishes: a second pass pays only when the stronger model goes second (Claude after Codex: golden recall 18.7% to 41.8%; Codex after Claude: +1.5 points, inside judge noise). Pre-registered design, one pass per arm, every verdict readable on the [results page](https://yalili8521.github.io/cross-model-review/). |
| [auto-trader](https://github.com/yalili8521/auto-trader) | TradingView alerts to live futures orders: FastAPI webhook behind a Cloudflare tunnel, Tradovate REST executor, broker-vs-paper reconciler, NSSM Windows services, 76 mocked unit tests | Live on a real account since April 2026. The README lists four production incidents and the fix and test each one left behind. |
| [databento-lite](https://github.com/yalili8521/databento-lite) | Zero-dependency TypeScript client for the Databento Historical HTTP API: metadata, cost estimates, streamed time-series records as an async iterator; ESM and CommonJS with types, CI and a release workflow, [published on npm](https://www.npmjs.com/package/databento-lite) | Endpoint paths, fields, auth and error shapes mirror the official Python client's wire protocol; nothing invented. Auth and error paths verified against the live gateway. |
| [pain-finder-agent](https://github.com/yalili8521/pain-finder-agent) | Nightly agent that mines Reddit, Hacker News and GitHub for real user pain, drafts a ranked report, and has a separate critic agent score it against a rubric before anything is published | The spec, the rubric and a 17-run feedback log are in the repository. Evaluation before publication, as a habit. |
| [foundry-repo-explainer](https://github.com/yalili8521/foundry-repo-explainer) | Microsoft Foundry Agent Service demo: an agent with one function tool over the GitHub API and a graded ten-question cloud evaluation (tool-call accuracy and relevance) | Pass bar written before the run; 9 of 10 on both evaluators, and the one miss is documented rather than tuned away. |
| [quantitivestocks](https://github.com/yalili8521/quantitivestocks) | ML trading research for ETFs: an LSTM that regresses expected return instead of predicting direction, XGBoost and LightGBM models, walk-forward backtests, Alpaca paper trading, public dashboard | The backtests said the edge was not there. The dashboard still shows the paper accounts, losses included. |

Also public: [agent-bus](https://github.com/yalili8521/agent-bus), the stdlib MCP bridge and
SQLite message bus that let Codex and Claude Code work one task with a human in the loop,
the tooling cross-model-review grew out of; [crypto-alpha-bench](https://github.com/yalili8521/crypto-alpha-bench),
three pre-registered crypto alpha tests with negative results kept; [wechat-ai-webhook](https://github.com/yalili8521/wechat-ai-webhook),
a WeChat auto-reply webhook that answers inside the five-second deadline; and two bootcamp React
stores, [funzmart](https://github.com/yalili8521/funzmart) and [salinaka](https://github.com/yalili8521/salinaka).

## How I work

- Write the evaluation before the feature. Pre-registered pass criteria, no in-sample
  winner selection, and negative results kept in the repository with their specs.
- Every outage becomes a fix and a regression test; the incident table in auto-trader
  is the record.
- Second-model review, measured rather than assumed: cross-model-review is the number behind the habit,
  and it says the second model has to be the stronger reviewer, adding rather than vetoing.
- Python, TypeScript, FastAPI, SQLite, Windows services, Cloudflare tunnels, React,
  Pine Script; Claude API, Model Context Protocol servers, Microsoft Foundry Agent Service,
  multi-agent orchestration, evaluation loops.
