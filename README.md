<div align="center">

# Praising Harris Ratnam

### Python · AI Security · Applied AI
**Python-native** · B.Tech CSE (Cybersecurity), IIIT Kottayam, batch of 2028

[![Portfolio](https://img.shields.io/badge/Portfolio-pyhroff.github.io-00ADB5?style=for-the-badge&logo=google-chrome&logoColor=white)](https://pyhroff.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Praising_Harris-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/praising-harris/)
[![Email](https://img.shields.io/badge/Email-praisingharris%40gmail.com-D14836?style=for-the-badge&logo=gmail)](mailto:praisingharris@gmail.com)
[![PyPI](https://img.shields.io/pypi/v/aisec-suite?style=for-the-badge&logo=pypi)](https://pypi.org/project/aisec-suite/)

</div>

---

## What I do

I build AI systems and security tooling in Python, and publish benchmarks that show where they work and where they fail.

My security background (detection engineering, application security, threat modelling) shapes how I build AI systems:
treat model output and tool metadata as untrusted input, enforce controls in code rather than in the prompt,
and publish what a detector misses next to what it catches.

---

## Upstream open source

Eight public upstream pull requests merged (Dec 2026). [Merged PRs](https://github.com/pulls?q=is%3Apr+author%3APyhroff+is%3Apublic+-user%3APyhroff+is%3Amerged) · [Current open PRs](https://github.com/pulls?q=is%3Apr+author%3APyhroff+is%3Apublic+-user%3APyhroff+is%3Aopen)

| Merged | What it fixed |
|---|---|
| [FastMCP #6063](https://github.com/PrefectHQ/fastmcp/pull/6063) | Added a configurable wall-clock timeout for CodeMode runs, including tool-callback waits, and regression tests for cancellation. |
| [LiteLLM #47091](https://github.com/BerriAI/litellm/pull/47091) | Normalized a string stop value to a list for Cohere's `stop_sequences`. |
| [SQLGlot #8780](https://github.com/tobymao/sqlglot/pull/8780) | Copied the `DataType` node for each cast in lambda rewrites. |
| [SQLFluff #8899](https://github.com/sqlfluff/sqlfluff/pull/8899), [#8900](https://github.com/sqlfluff/sqlfluff/pull/8900), [#8901](https://github.com/sqlfluff/sqlfluff/pull/8901), [#8902](https://github.com/sqlfluff/sqlfluff/pull/8902), [#9059](https://github.com/sqlfluff/sqlfluff/pull/9059) | Updated SQL grammar for ANSI, StarRocks, Doris, and MySQL. |

---

## Featured projects

| Project | What it shows | Evaluation |
|---|---|---|
| [**aisec-suite**](https://github.com/Pyhroff/aisec-suite) | CI security gate for MCP tool metadata, agent memory, and RAG documents. | The structural detector reported 53.7% (29/54) recall on my repeatedly evaluated holdout and 14.0% on each of two external sets (68/485 and 12/86). [CLI walkthrough](https://pyhroff.github.io/aisec-walkthrough/). [Detector evaluation](https://github.com/Pyhroff/aisec-suite/blob/master/docs/STUDY.md) · [MCP scan study](https://github.com/Pyhroff/mcp-scan-study/blob/master/REPORT.md) |
| [**MCP Configuration Study**](https://github.com/Pyhroff/mcp-scan-study/tree/master/config-study) | Empirical static audit of 2,847 unique public configuration files. | 8,272 configured servers; 59/63 stratified sampled findings correct. [Method and limitations](https://github.com/Pyhroff/mcp-scan-study/blob/master/config-study/METHOD.md). |
| [**OSIRIS**](https://github.com/Pyhroff/osiris) | Assistant runtime with eight provider adapters, failover, scoped tools, and embedding memory. | On one CPU-only machine, Ollama's native adapter took `qwen3` from about 100 s to 10 s on a plain-generation task. [Benchmark](https://github.com/Pyhroff/osiris/blob/main/benchmarks/FINDINGS.md) |
| [**RAGTruth Review Queue**](https://pyhroff.github.io/ragtruth/) | Interactive comparison of two grounding checks. [30-second walkthrough](https://pyhroff.github.io/ragtruth/#walkthrough) · [Reproduction code](https://github.com/Pyhroff/pyhroff.github.io/tree/main/ragtruth/reproduce) | On 3,954 RAGTruth answers, cleanup reduced false alarms from 531 to 111 and lowered recall from 48.1% to 20.0%. |
| [**Lucid**](https://github.com/Pyhroff/lucid-housing-ai) | Housing-assistance team project with structured intake, human confirmation, and deterministic eligibility rules. I fixed missing-data handling and counterfactual hints. | A live model extracted all required fields correctly in 91% of 23 synthetic scenarios. The grounding guard caught one drift. [Evaluation](https://github.com/Pyhroff/lucid-housing-ai/blob/main/eval/EVAL_RESULTS.md) |
| [**Cloud Agent Radar**](https://github.com/Pyhroff/cloud-agent-radar) | Read-only AWS workload discovery with request-ID correlation between audit events and OpenTelemetry spans. | A Moto lab run with live Groq recorded nine CloudTrail-format events locally and matched eight by request ID. [Evidence walkthrough](https://github.com/Pyhroff/cloud-agent-radar#reproduce-and-inspect-the-evidence) |

[SOC Parallax](https://github.com/Pyhroff/soc-parallax/blob/master/docs/EVALUATION.md) reached medium severity or higher on 35 of 128 held-out attack files. Across the full 278-file corpus, 46 files yielded no parsed events. [mcpaudit](https://github.com/Pyhroff/mcpaudit), [memsentry](https://github.com/Pyhroff/memsentry), and [ragsentry](https://github.com/Pyhroff/ragsentry) provide the scanners behind aisec-suite, and [ModelHawk](https://github.com/Pyhroff/ModelHawk) checks model artifacts.

More projects on [my portfolio](https://pyhroff.github.io) and GitHub include [PhantomGrid](https://github.com/Pyhroff/PhantomGrid), [promptstrike](https://github.com/Pyhroff/promptstrike), [loopcheck](https://github.com/Pyhroff/loopcheck), and [darkdecoder](https://github.com/Pyhroff/darkdecoder).

For ML engineering, see the [churn model benchmark](https://pyhroff.github.io/churn-intelligence-mlops/model_dashboard.html) and [PhantomGrid's synthetic-cohort results](https://github.com/Pyhroff/PhantomGrid/blob/master/benchmark_results.md).

---

## Stack

- **Language:** Python (asyncio, FastAPI, Pydantic, pytest, AST analysis, scikit-learn)
- **AI engineering:** LLM tool-calling and agent loops, provider routing and failover, embeddings and retrieval, evaluation harnesses, local models with Ollama
- **AI security:** MCP security, prompt injection and tool poisoning, RAG and memory poisoning, LLM red-teaming (PAIR, TAP, Crescendo), OWASP Top 10 for LLMs, runtime guards, SARIF
- **Security foundations:** MITRE ATT&CK and ATLAS, Sigma, threat modelling (STRIDE), detection engineering, Z3 model checking
- **Data and infra:** PostgreSQL, Neo4j, SQLite, Docker, GitHub Actions
- **Practice:** [TryHackMe](https://tryhackme.com/p/Pyhroff)

---

## Writing

- [What 2,847 public MCP configs get wrong](https://pyhroff.github.io/blog/what-public-mcp-configs-get-wrong.html) (Dec 2026): unpinned packages, plain-text credentials and look-alike packages in public client configs, and how my checker's false positives were found and fixed.
- [Five ways an MCP server can hide from a scanner](https://pyhroff.github.io/blog/how-an-mcp-server-hides-from-a-scanner.html) (Dec 2026): pagination, SSE notifications, schema text, markup in tool names and oversized responses, found in a review of my own scanner.
- [Static scanners miss most MCP tool poisoning](https://pyhroff.github.io/blog/static-scanners-miss-mcp-tool-poisoning.html) (Nov 2026): what my detector catches, what it misses, and why a learned classifier did not close the gap.

---

## How I work

Every number links back to a script, a labelled dataset or a study document. Where a result is weak, the README says so:
single labeller, synthetic data, held-out sets evaluated more than once.
