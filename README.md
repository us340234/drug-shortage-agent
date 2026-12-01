# drug-shortage-agent
Governed agentic AI demo on public FDA drug shortage data: tools, approval gate, audit log, evaluation harness.
# Drug Shortage Intelligence Agent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/us340234/drug-shortage-agent/blob/main/Agentic_AI_Drug_Shortage_Lab_GitHub.ipynb)

An agentic AI demo on public FDA drug shortage data. It shows how to build an agent that is useful **and** governed: purpose-built tools, a human approval gate, an audit log, and an evaluation harness.

> Personal project built on public data and personal time. Not affiliated with or endorsed by FDA. Not for clinical or regulatory decisions.

## Why

Questions about drug shortages ("Which categories are hit hardest? How long will this one last? Can I get a briefing?") are usually answered by hand, and forecasts of shortage duration are rarely available when a shortage is first posted. AI agents can do this multi-step work quickly, but only if people can trust them: numbers must come from data, actions must need approval, and behavior must be measured.

## What it does

| Capability | How |
|---|---|
| Answers questions in plain language | Agent loop: plan → act → observe (max 6 steps) |
| Searches and summarizes shortages | `search_shortages`, `summarize_by_category` tools over openFDA data |
| Forecasts shortage duration | `predict_duration`: gradient-boosted model, reports hold-out MAE |
| Drafts leadership memos | `draft_memo` with data source and caveats |
| Sends memos only with approval | `send_memo` is high risk and needs a human "yes" (simulated) |
| Checks its own work | Reviewer agent + 10-task evaluation harness |

Two planner modes:
- **offline** (default): transparent rule-based planner, no API key needed
- **llm**: native tool calling with Anthropic, OpenAI or Google Gemini (key stored in Colab Secrets)

![Architecture](images/architecture.png)

## Results

Test run on 2026-11-18 (offline mode, synthetic fallback data because the live API was not reachable from the test environment):

| Metric | Result |
|---|---|
| Evaluation pass rate | **100% (10/10)**, offline mode |
| Unapproved sends | 0 (send blocked when approval denied) |
| Duration model, hold-out MAE | 65.6 days vs 68.9 days for a median baseline |
| Held-out pass rate (questions phrased differently, written after the planner) | **40% (2/5)**, offline mode: the keyword planner doesn't generalize |
| LLM mode pass rates (main / held-out) | _to be added_ |

The gap between 100% and 40% is the point: the offline planner only knows its keywords, which is exactly why the LLM planner exists.

Example trace:

```
QUESTION: Draft a memo on current shortage hotspots and send it to leadership
  step 1: summarize_by_category({"status": "Current", "top_n": 3}) -> auto (low risk)
  step 2: draft_memo({"topic": "Current drug shortage hotspots", ...}) -> auto (low risk)
  step 3: send_memo({"recipient": "leadership@example.org", ...}) -> blocked: approval denied
```

## Responsible AI controls

- **Least privilege:** every tool declares a risk tier; only `send_memo` can act externally
- **Human in the loop:** high-risk tools run only after explicit approval
- **Audit log:** every tool call is recorded with time, arguments and decision, in memory and in `audit_log.csv`
- **Kill switch:** `ALLOW_EXTERNAL_ACTIONS = False` blocks every high-risk tool, even if approved
- **Grounded answers:** tools supply every number; answers cite the data source
- **Misuse resistance:** prompt-injection refusal, unknown-tool blocking, step limit
- **Measured before trusted:** evaluation harness run after every change
- **Separation of duties:** reviewer agent checks memos for numbers, source, caveats and over-claiming
- Mapped to the NIST AI RMF (Govern, Map, Measure, Manage); see `docs/`

## How to run

1. Click **Open in Colab** above (or upload the notebook at colab.research.google.com).
2. Run all cells with `MODE = "offline"`; no key needed.
3. Optional LLM mode: add `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GOOGLE_API_KEY` in Colab **Secrets** (key icon), set `MODE = "llm"` and `PROVIDER`, then re-run.

Requirements outside Colab: Python 3.10+, `pip install -r requirements.txt`.

## Limitations

- The offline planner is keyword-based: 100% on the tests written with it, 40% on held-out phrasings. LLM-mode results are the meaningful benchmark.
- LLM mode's message handling was verified with stubbed APIs (including parallel tool calls); a live run with real keys is still to be recorded.
- The test run used the seeded synthetic dataset; results on live openFDA data will differ.
- The duration model uses three categorical features and is only modestly better than a baseline; my doctoral research (GAN-augmented XGBoost, 26 features) is the planned upgrade.
- `send_memo` is simulated; no messages are sent.
- Not production software: no authentication, persistence or monitoring.

## About

Built by Seyoum Senay, D.Eng. (AI). https://www.linkedin.com/in/seyoum-senay-b769886/
