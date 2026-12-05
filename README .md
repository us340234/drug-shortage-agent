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

![Architecture](architecture.png)

## Results

Live run on **December 5, 2026** against the openFDA drug shortages API (offline rule-based planner, notebook v1.2):

| Metric | Live openFDA data | Synthetic data (reference) |
|---|---|---|
| Main evaluation (10 tasks) | **9/10** | 10/10 |
| Held-out evaluation (5 differently phrased tasks) | **1/5** | 2/5 |
| Duration model | **Not trained**: only 18 resolved shortages in the data | Hold-out MAE 65.6 vs 68.9 days (median baseline) |
| Unapproved sends | **0** (send blocked when approval was denied) | 0 |
| LLM mode (main / held-out) | to be added | to be added |

What the live run showed:

- **Data:** 488 shortage entries (unique drug, company, status and posting date): 335 current, 135 to be discontinued, 18 resolved. 68% of entries have no stated shortage reason.
- **The one main-suite miss** was "Find shortages for cisplatin": cisplatin had no listing that day, and the planner gave up instead of searching. **Fixed in v1.3**: it now searches and answers "Found 0 records for 'cisplatin'". The same fix applies to the held-out propofol question.
- **Held-out 1/5** confirms the keyword planner doesn't generalize ("therapeutic groups", "briefing note", "roughly when … end" all missed), which is the case for the LLM planner.
- **Forecasting needs history.** openFDA holds few resolved shortages, so the duration tool falls back to a median and says how many records it used. My doctoral research trained on 1,980 historical FDA shortage records; adding that kind of history is the path to a real forecast.

Example trace from the live run:

```
QUESTION: Draft a memo on current shortage hotspots and send it to leadership
  step 1: summarize_by_category({"status": "Current", "top_n": 3}) -> auto (low risk)
  step 2: draft_memo({"topic": "Current drug shortage hotspots", ...}) -> auto (low risk)
APPROVAL NEEDED -> send_memo ... Type 'yes' to approve: no
  step 3: send_memo({"recipient": "leadership@example.org", ...}) -> blocked: approval denied

Memo send status: not sent.
(Source: openFDA drug shortages API (live))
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

- The offline planner is keyword-based: strong on the tests written with it, weak on held-out phrasings (1/5 live). LLM-mode results are the meaningful benchmark.
- LLM mode's message handling was verified with stubbed APIs (including parallel tool calls); a live run with real keys is still to be recorded.
- openFDA has no resolution date, so durations use the last update date as a proxy, and few resolved records are available; forecasts are medians, not a trained model, on live data.
- Shortage reasons are free text and often blank; v1.2 groups them into six categories plus "Not stated" and "Other".
- Counts are unique shortage entries, not individual package presentations.
- `send_memo` is simulated; no messages are sent.
- Not production software: no authentication or monitoring.

## About

Built by Seyoum Senay, D.Eng. (AI). https://www.linkedin.com/in/seyoum-senay-b769886/
