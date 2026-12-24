# Ram Charan

ECE student at NIT Delhi. I build small, working tools for AI systems — the kind
a team could actually run, not a tutorial copy.

Currently building **TraceLite**: a zero-dependency Python library that tracks LLM
cost, latency and failures, and catches prompt regressions. No API keys, no cloud,
one SQLite file.

## Featured projects

| | Project | What it does | Stack |
| --- | --- | --- | --- |
| 1 | **[Tracelite](https://github.com/ramrock08-prog/Tracelite)** | Tracks the cost, latency and errors of LLM calls, and flags prompt regressions. Ships as a double-clickable `.exe` | Python, SQLite, stdlib HTTP |
| 2 | [opportunity-agent](https://github.com/ramrock08-prog/opportunity-agent) | Finds internships, hackathons and scholarships on the web, extracts them with Gemini, ranks them against a student profile | Python, React, PostgreSQL, Gemini |

## Start with TraceLite

```bash
tracelite report      # cost, latency p50/p95, error rate, cost per model
tracelite dashboard   # live local dashboard on :8765
tracelite diff        # rerun saved prompts, see which answers changed
```

**[Download the latest release](https://github.com/ramrock08-prog/Tracelite/releases/latest)** —
the `.exe` needs no Python, and the report and dashboard work with no model installed.

CI runs the test suite on Ubuntu, Windows and macOS with Python 3.10–3.12.

## Things I work with

Python · SQL · C++ · NumPy / SciPy · scikit-learn · SQLite · PostgreSQL · Git

## Reach me

ramcharankorukonda08@gmail.com