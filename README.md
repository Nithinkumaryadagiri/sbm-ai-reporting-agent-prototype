# AI Enabled Reporting Agent Prototype

Synthetic learning project built Dec 2026 for internship preparation. Architecture: ingest -> validate -> analyse -> report -> monitor.

- Built an agent that answers portfolio questions from governed tables, citing source metrics and dates in every response.
- Added approval gates and refusal rules for confidential or unsupported questions, logging prompts for audit review.
- Evaluated answer accuracy, citation quality and user correction rate against a fixed set of management questions.

Run: `python3 main.py`  Tests: `python3 -m pytest -q` or unittest.
