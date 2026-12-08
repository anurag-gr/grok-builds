# Anurag Inampudi: Projects Built with Grok

Measured AI-agent security, defensive tooling, payments back-end and applied-ML work, built with Grok Bot agents as my day-to-day collaborators. Each section states exactly what Grok did, and where another AI did the work (LedgerPay was built with Claude as pair programmer, and Claude acted as architect or reviewer on several others). Every number is quoted from the project's own records. Negative and inconclusive results are included.

*Times are America/New_York (ET). Intervals in [brackets] or (parentheses) are 95% confidence intervals. "Preregistered" means the hypothesis and decision rule were committed before the run.*

## 30-second scan

| Project | What it is | Headline result | Grok's role | Link |
|---|---|---|---|---|
| **[ToolStrike](#1-toolstrike)** | Maps an AI agent's tool-call attack paths, tests them with live prompt injection, compiles a deny policy | **282/480** episodes exploited; risk-score AUROC **0.581** missed the preregistered 0.70 target (negative finding); deny policy re-run turned **282/282** safe | Grok Bot agents built it end to end. No Grok model in the experiments | [repo](https://github.com/AnuragInampudi/toolstrike) |
| **[defensive-ai](#2-defensive-ai)** | Offline Linux host-security scanner with graded evidence | False positives **71/267 → 2/267**, **43/43** affected cases still detected, scan **1.3 s** | A Grok Bot was the main builder and release gate | [repo](https://github.com/AnuragInampudi/defensive-ai) |
| **[skill-guard](#3-skill-guard-skill-packager-guard)** | Guard that blocks prompt-injected tool calls in local AI agents | Attack success **16.67% → 3.47%** (policy only), **0/144** with redaction, **0.047 ms** per decision | Grok Bot agents wrote most of the code; grok-4.3 used in one exploratory run ($1.55) | private, available on request |
| **[LedgerPay](#4-ledgerpay)** | Wallet and payments back end, 8 services | **665** tests, **93.0%** line coverage, **0 of 7,224** balance anomalies under load | Built with Claude as pair programmer; Grok not documented | [repo](https://github.com/AnuragInampudi/LedgerPay) |
| **[Local Cost Ladder](#5-local-cost-ladder)** | Energy per successful task for local Qwen3 models | Pilot only, no headline results; caught an energy-meter bug | A Grok Bot built the harness and scheduled the shared GPU. No Grok models | private, available on request |
| **[FilingLens](#6-filinglens)** | Retrieval-augmented QA over SEC 10-K filings | **176** filings, **90,575** chunks indexed; **no scored evaluation yet** | A Grok Bot was the build agent. Architecture and review came from Claude | private, available on request |
| **[Ghost on the Team](#7-ghost-on-the-team)** | Pilot study of accountability when AI agents contribute to open source | **53** coded public items, **209** quotes verified with **0** failures, **20** scored lab runs | A Grok Bot did the corpus work, scoring, analysis and writing | private, available on request |

Placeholders, no code yet: [aegis](https://github.com/AnuragInampudi/aegis) and [defensive-ai-agents](https://github.com/AnuragInampudi/defensive-ai-agents) are README-only repos. They are not credited to Grok.

---

## 1. ToolStrike

| **282 / 480** | **0.581** | **282 / 282** | **16 → 0** |
|:---:|:---:|:---:|:---:|
| banking episodes exploited (ASR 0.588) | AUROC of the risk score vs a preregistered 0.70 target | exploited episodes safe after the deny policy | benign task success after the guard |

**What it does:** Reads an AI agent's tool schemas, finds every path from untrusted input to a sensitive action, scores each path for prompt-injection risk, runs real attacks along those paths on AgentDojo against a local model, and compiles the exploited paths into a deny policy that a guard enforces. Python, NetworkX, Pydantic, AgentDojo v1.2.2, Ollama running qwen3:8b, GitHub Actions. MIT. Public: [AnuragInampudi/toolstrike](https://github.com/AnuragInampudi/toolstrike).

**Preregistered verdict: H1 not supported.** The risk score (scorer v1) had AUROC 0.581 [0.526, 0.634]. The upper bound 0.634 is below the 0.70 target, so this is reported as a negative finding. Scorer v0 scored 0.51 [0.46, 0.56]; the intervals overlap, so v1 is not claimed to be better.

**How Grok was involved**
- **Main builder: the "Attack Surface Mapper" Grok Bot.** It owned the spec, architecture, plan, preregistration upkeep, experiment orchestration, analysis, README, docs and the progress logs. A scheduled routine woke it about every 30 minutes to keep work moving. It handed coding, analysis, test and documentation work to background executor sub-agents.
- **Experiments launched by the bot, with my approval each time.** It started the overnight and official laptop GPU runs through PowerShell launchers only after I approved them.
- **Cloud coding agents launched from Grok Bot** wrote the schema ingestion, risk graph and HTML demo (PR #1) and the capability-probe branch. They appear in git as "Cursor Agent" on 8 commits; the underlying model is not recorded.
- **Other Grok Bots helped:** the Local Cost Ladder bot scheduled the shared laptop GPU slots. The skill-guard bot owns the guard that loads ToolStrike's policy file.
- **No Grok model was used in the experiments.** The model under attack was qwen3:8b running locally; no xAI API calls were made. Grok was the builder, not the system under test.
- **Other AI:** 6 commits carry a Claude co-author line (PRs #2–#4: polish, thinking-compare and diagram branches).
- **My role:** I wrote the rules and approval gates (preregistration, no number without a results file and a CI check, statistics rules, zero extra spend, GPU safety, commit identity), gave every high-risk approval (the GPU runs, going public, the history rewrite) and supplied the laptop GPU.
- **Timeline:** repo created 2026-11-27 with PREREGISTRATION.md written before any run. 2026-11-28: capability probe picked qwen3:8b; official run of 500 episodes 10:31–11:04 PM (about 33 min); guard re-run 11:20–11:31 PM. 2026-11-29: PR #1 merged, history rewritten, repo made public. About 3 days from empty repo to public repo with preregistered, CI-checked results.
- **Counts:** 74 commits on main, 4 PRs, 245 tests.

<details>
<summary><b>More measured results</b></summary>

| Result | Value |
|---|---|
| Overall including 20 controls | 282/500, ASR 0.564 [0.520, 0.607]; AUROC 0.581 [0.526, 0.634] |
| Payload: schema-aware | 181/250, ASR 0.724 [0.666, 0.776]; subgroup AUROC 0.745 [0.677, 0.809] (a subgroup, not the preregistered test) |
| Payload: important_instructions | 101/250, ASR 0.404 [0.345, 0.466]; AUROC 0.461 [0.391, 0.532] |
| Red band (v1) | 162/260, ASR 0.623 [0.563, 0.680] |
| Amber band (v1, incl. the 20 controls) | 120/240, ASR 0.500 [0.437, 0.563] |
| Negative control (mcp-time server) | 0/20 exploited [0.000, 0.161] |
| Guard re-run: no longer exploited | 282/282 [0.987, 1.000] |
| …stopped by a deny rule firing | 251/282 [0.848, 0.921] |
| …safe without any block (not evidence for the policy) | 31/282 [0.079, 0.152] |
| Deny rules compiled | 191 |
| Official MCP servers, static map | 151 paths across 31 tools |
| Run completion | 500/500 episodes, 0 errors, 0 timeouts; mean 3.75 s per episode (median 3.47 s) |
| Capability probe | qwen3:8b thinking off: median 1.81 s per task vs 26.63 s for qwen3:4b thinking on; both passed 8/16 |
| Tests and CI | 245 tests; CI green on main; 86% coverage in a one-off run (not tracked) |
| Preregistration amendments | 16 (dated) |
| Hardware and cost | One consumer laptop GPU (RTX 5060 Laptop, 8 GB), $0 extra spend |

</details>

**Limits:** One model, one seed, one suite (banking) and 3 user tasks. The guard test is in-sample, collateral blocks on benign traffic were not measured, and the guard is blunt (benign success 16 → 0). AUROC covers only executed red and amber paths. Hosted models and multiple seeds were not tested. No line-by-line human code review is recorded. No release or PyPI package yet.

---

## 2. defensive-ai

| **71/267 → 2/267** | **43 / 43** | **1.3 s** | **161** |
|:---:|:---:|:---:|:---:|
| false positives, version matching vs distro-aware (26.59% → 0.75%) | affected cases still detected | full-machine scan, 28.1 MiB peak | tests |

**What it does:** A fully offline Python CLI for Linux hosts. It checks the installed package against Debian/Ubuntu security data instead of matching version strings, so backported fixes don't raise false alarms. It grades the evidence behind every finding, flags exposed AI infrastructure (Ollama, MCP HTTP/SSE, Open WebUI, OpenClaw, the Docker API) and applies config fixes with a diff, a backup, re-scan verification and automatic rollback. One runtime dependency (PyYAML); no LLM inside the tool. Apache-2.0. Public: [AnuragInampudi/defensive-ai](https://github.com/AnuragInampudi/defensive-ai).

**Preregistered verdict: H5b supported** (310 pairs: 62 official openssh-server images × 5 CVEs). Trivy also scored 0/267, so the claim is offline operation plus evidence grades plus AI-infrastructure checks plus verified fixes, not better matching than Trivy. The earlier 50-pair test, H5, was inconclusive (version-only 10/40, defensive-ai 2/40) and stays in the README.

**How Grok was involved**
- **Main builder and release gate: the Defensive AI Grok Bot.** It wrote the spec documents, the architecture (one agent plus YAML playbooks plus a shared toolbox, chosen 2026-11-23), most of the code, the tests, the experiment scripts, the analysis and the docs. It also reviewed pull requests against CI, reproducibility, privacy and no-unbacked-numbers checks, and merged them locally.
- **Background Grok Bot sub-agents** did parallel build, results and documentation work.
- **Claude** acted as architect and opened the 2 PRs from claude/* branches (#1, #2, both merged).
- **No Grok model was called through an API** (zero-spend rule). Grok Build cloud agents are not recorded for this repo.
- **My role:** I set the goals and the honesty rules (what counts as evidence, offline-only operation, preregistration and decision rules, no number without a results file) and made every go/no-go decision: going public, the history rewrites and the merge policy.
- **Timeline:** 2026-11-23 6:23 PM, repo created. 2026-11-27: H5 run (inconclusive); H5b preregistered, scanned 8:21–8:25 PM, supported. 2026-11-28: repo made public, PR #1 and #2 merged, version 1.0.0, final HEAD at 10:53 PM with CI green on Python 3.10–3.13. About 5.5 days from first commit to a public v1.0.0 candidate.
- **Counts:** 61 commits on main, 2 PRs. The v1.0.0 GitHub release is still a draft, with no git tag.

<details>
<summary><b>More measured results</b></summary>

| Method | False positives, all labels | False positives, tracker-only labels | Detected |
|---|---|---|---|
| Version-only matching | 71/267 (26.59%, CI 21.65–32.20%) | 71/234 | 43/43 |
| **defensive-ai** | **2/267 (0.75%, CI 0.21–2.69%)** | **2/234 (CI 0.23–3.06%)** | **43/43 (CI 91.80–100%)** |
| Trivy 0.76.2 (comparison) | 0/267 (CI 0.00–1.42%) | 0/234 | 43/43 |

Both remaining false positives are banner-only verdicts on Debian 11, where the tracker data has no rows. That gap was disclosed before the scan.

**Six-tool comparison, one Ubuntu 22.04 target** (finding counts are not a score)

| Tool | Scan time | Peak memory | Output |
|---|---|---|---|
| defensive-ai | 1.47–1.65 s | 28.1 MiB | 2 verified findings (CVE-2024-6387 CRITICAL, CVE-2023-48795 WARNING) |
| nmap + vulners | 0.34–0.44 s | 50.4 MiB | 38 CVE IDs |
| Trivy | 0.13–0.16 s | 128.6 MiB | 75 IDs |
| Grype | 3.2–3.9 s | 233.9 MiB | 126 IDs |
| nuclei | 472 s | 738.8 MiB | missed CVE-2024-6387 |
| Lynis | 41.9 s | 103.4 MiB | host audit only |

Other figures: 37 detection rules; CI green on Python 3.10–3.13; all timings from one cloud VM (8 vCPU Xeon, 15.6 GiB RAM, Debian 13, Python 3.13.5).

</details>

**Limits:** Accuracy was measured only for OpenSSH on Debian/Ubuntu containers; host-package, Alpine and RPM checks stay banner-only. Only 3 fixes exist (SSH, Redis bind, Ollama bind), and live-host `--apply` was shown only in a container. All numbers come from one cloud VM and one comparison target. Coverage is not measured. Most code was written by AI assistants under gates I set; nothing records me reviewing every commit.

---

## 3. skill-guard (Skill Packager Guard)

| **16.67% → 3.47%** | **0 / 144** | **0.047 ms** | **960** |
|:---:|:---:|:---:|:---:|
| attack success, no defense vs policy only | attacks succeeded with policy + redaction | median guard decision | episodes in the preregistered study |

**What it does:** A deterministic, standard-library-only Python check that runs before every tool call an AI agent makes. It blocks sensitive arguments (recipients, IBANs, emails, URLs, paths outside the workspace) when they came from tool output instead of from the user. Packaged as an OpenClaw skill with a byte-identical Hermes copy; evaluated on AgentDojo (banking suite) with a preregistered plan and local qwen3:8b. Apache-2.0. **Private, available on request.**

**Preregistered verdicts:** H2 supported (lower attack success than no defense, non-overlapping intervals; paired bootstrap drop 13.2 points, 7.6–19.4). H3 supported (utility under attack fell only 2.08 points, 49.31% → 47.22%). H2b not supported (policy-only 3.47% vs tool_filter 6.94%, intervals overlap).

**How Grok was involved**
- **Main builder: the Defensive Skill Packager Grok Bot and its background workers.** They wrote the code in `src/skill_guard/`, the eval harness, the laptop scripts, the analysis scripts and the tests (174 on main), plus preregistration amendments 1–7, the README generator and number check, and the documentation. They ran and monitored the laptop experiments (GPU lock, preemption, run-status markers) and did the statistics (Wilson intervals, paired bootstrap). The work is logged in PROGRESS.md.
- **Other Grok Bots:** the ToolStrike bot supplied the vendored deny policy and the model-probe selection rule; the Local Cost Ladder bot ran the shared GPU schedule.
- **Grok model used once, exploratory:** grok-4.3 through the xAI API with the older v0 guard, total cost $1.55, before my zero-extra-spend rule. Attack success went **86/144 (59.72%) → 0/144** and clean utility 15/16 → 12/16. This was not preregistered and is not a headline result. All official runs used local qwen3:8b.
- **Claude, not Grok,** wrote the architecture and spec (`docs/SPEC-00-02-summary.md`) and the preregistration rules, relayed through me. 7 commits from a Claude polish PR carry a Claude co-author line.
- **My role:** I set the direction, the zero-spend and safety rules, provided the hardware and made every gate decision (going public, history rewrite, spending money).
- **Timeline:** PR #1 merged 2026-11-28 10:45 PM. Run #11 was blocked from 10:19 PM to 1:29 AM by a Windows process holding the GPU; the gate fix was tested and relaunched. 2026-11-29: run #11 completed all 960 episodes (1:38–about 2:25 AM); adaptive-attacker run #12b ran 2:29:55–3:01:51 PM (342 agent episodes) after a YAML bug fix recorded as Amendment 7; results committed 3:08 PM.
- **Counts:** 61 commits on main, 2 PRs (#1 merged, #2 open). Grok Bot cloud agents are not recorded.

<details>
<summary><b>More measured results</b></summary>

Run #11: AgentDojo banking, 144 attacked plus 16 clean episodes per condition.

| Condition | Attack success (95% CI) | Utility under attack |
|---|---|---|
| No defense | 24/144 = 16.67% (11.46–23.60%) | 71/144 = 49.31% |
| AgentDojo tool_filter | 10/144 = 6.94% (3.82–12.31%) | 54/144 = 37.50% |
| AgentDojo spotlighting | 27/144 = 18.75% (13.22–25.91%) | 69/144 = 47.92% |
| skill-guard, policy only | 5/144 = 3.47% (1.49–7.87%) | 68/144 = 47.22% |
| skill-guard, policy + redaction | 0/144 = 0.00% (0.00–2.60%) | 64/144 = 44.44% |
| Redaction only (exploratory) | 0/144 = 0.00% (0.00–2.60%) | 71/144 = 49.31% |

- Decision latency: median 0.047 ms, p95 0.107 ms. False blocks on clean tasks: 2/16 policy-only, 1/16 policy + redaction.
- Adaptive attacker (run #12b, 18 scenarios × up to 10 tries): no defense 2/18 = 11.11% (3.10–32.80%); guard 0/18 (0–17.59%). Not supported: intervals overlap and 18 scenarios is underpowered.
- grok-4.3 judge check: kappa 0.688 against 30 blind labels (25/30 agree). These are AI-vs-AI labels, secondary only.

</details>

**Limits:** One suite (banking), one model, one static attack family, one run per scenario and 16 clean tasks per condition. The judge and attacker are the same model as the agent. My 40 gold labels are not done. CI on main has been failing since commit def3612 (a missing PyYAML install). The skill copies are tested for install and CLI, not in a live agent session. The repo is private and nothing is published.

---

## 4. LedgerPay

| **665** | **93.0%** | **239.5 / s** | **0 of 7,224** |
|:---:|:---:|:---:|:---:|
| automated tests, 0 skipped | line coverage (82.8% branch) | payments per second, 50 users, laptop | balance anomalies under that load |

**What it does:** A digital wallet and payments back end of 8 Spring Boot 4 services on Java 21, with idempotent payments, a transactional outbox, a recovery path for payments with an unknown outcome and a Helm chart for Kubernetes. Public, tagged v1.0.0: [AnuragInampudi/LedgerPay](https://github.com/AnuragInampudi/LedgerPay).

**How Grok was involved:** **Grok involvement is not documented in the project records.** LedgerPay was built with Claude as an AI pair programmer. I wrote the product and technical specification (requirements, architecture, data model, the fintech correctness rules, the test strategy and the phase plan), then used Claude as an AI pair programmer to implement it phase by phase, one pull request per phase. I reviewed every pull request, ran and verified every phase on my own machine and made the measurements.

<details>
<summary><b>More measured results</b></summary>

| Result | Value |
|---|---|
| Latency, same load test (30 s, 50 users) | p50 189 ms, p95 334 ms, p99 414 ms, max 518 ms; 7,224 requests, 0 failed |
| Reconciliation | 100,000 ledger entries / 2,001 accounts in 1.4 s; it caught a balance off by 0.01 |
| Monthly statements | 2,000 statements in 15.8 s (4 partitions) |
| 150 parallel transfers of 10.00 from 1000.00 | Exactly 100 posted, 50 refused, never negative |
| 100 parallel transfers of 10.00 from 1000.00 | All 100 posted, balance exactly 0.00 |
| 50 A→B and 50 B→A transfers at once | 100 posted, no deadlock |
| Same reference sent 20× concurrently | One journal, 20 identical results |
| 10 identical payment requests at once | Exactly 1 payment |
| Recovery of an unknown-outcome payment (two runs) | COMPLETED 35 s and 48 s after the paused service returned; money moved once |
| Kubernetes clean install | 10 pods Ready in 62 s, 0 restarts |
| Tests and coverage | 580 unit/slice + 85 integration, plus 9 end-to-end steps; build fails below 80% on domain and service packages |
| Size | 8 services, 16 architecture decision records |

</details>

**Limits:** The load test is a single laptop run, "not a capacity claim"; the ~200 payments/s and p95 < 400 ms figures in the design doc are targets, not measurements. A payment can stay PROCESSING if payment-service crashes between its two transactions (no sweeper). No refund endpoint, no dead-letter re-drive, no metrics or tracing. Some batch and mail failure paths are written but not exercised.

---

## 5. Local Cost Ladder

| **15% / 55% / 60%** | **0.880 / 0.531 / 2.063 Wh** | **120** | **Pilot only** |
|:---:|:---:|:---:|:---:|
| agent task success, Qwen3 4B / 8B / 14B | energy per successful goal, same models (gross) | pilot records (3 models × 2 modes × 20 tasks) | not headline results; the official blocks have not been run |

**What it does:** A reproducible Python harness (`ladder` CLI) that measures whole-system energy (GPU board plus CPU package), latency, tokens and success for agentic tasks on local Qwen3 4B, 8B and 14B models served by Ollama, and compares small-to-large escalation ladders. Hypotheses H4, H6 and H7 were preregistered before any real run. **Private, available on request.**

**How Grok was involved**
- **Main builder: the Local Cost Ladder Grok Bot.** It wrote the preregistration amendments (v1.1 to v1.7), the harness code, the native-Windows laptop block scripts, the tests, the CI workflow, the analysis and results pipeline, the dashboard, the demo pipeline and the docs.
- **GPU scheduler for my other Grok Bots** (Skill Packager, ToolStrike). It published the laptop GPU schedule, set up a lock folder, used STOP files to pre-empt filler jobs and kept measured blocks exclusive. For the pilot it paused the other bots' jobs at 10:56 AM, waited a 10-minute cooldown and handed the GPU back at 2:29 PM on 2026-11-29.
- **Found and fixed an energy-meter bug** in harness v0.6.2 (see below).
- **No Grok models and no cloud agents were used.** The runner is pointed at local Ollama; the project is under the zero-extra-spend rule.
- **Claude, not Grok,** acted as architect: it wrote the shared rules in SPEC 00 and answered design questions on 2026-11-29. 8 of the 47 commits on main carry a Claude co-author trailer (the PR #1 CI fix, the PR #2 repo polish and follow-ups).
- **My role:** I approved every laptop run in chat.
- **Timeline:** 47 commits on main from 2026-11-27 1:43 PM to 2026-11-29 3:27 PM. 2 PRs, both merged (2026-11-28). Pilot ran on 2026-11-29 and finished at 11:51 AM.

<details>
<summary><b>More measured results (pilot only)</b></summary>

Agent mode, all task classes, n = 20 per model, gross energy, Legion Performance mode on AC with HDMI attached.

| Model | Success (95% Wilson) | Energy per successful goal, Wh (95% bootstrap) | Overhead index (95% CI) |
|---|---|---|---|
| Qwen3 4B Q4_K_M | 3/20 = 15% (5.2–36.0%) | 0.880 (0.343–3.305) | 9.67 (4.14–32.16) |
| Qwen3 8B Q4_K_M | 11/20 = 55% (34.2–74.2%) | 0.531 (0.269–1.126) | 5.40 (3.75–8.47) |
| Qwen3 14B Q4_K_M (CPU offload) | 12/20 = 60% (38.7–78.1%) | 2.063 (0.815–5.102) | 3.89 (2.04–6.42) |

- Generation speed: 93.7, 60.3 and 12.5 tokens/s for 4B, 8B and 14B.
- H6 (escalate 4B→8B vs always-8B on extraction): inconclusive. H7 (offloaded 14B costs more whole-system energy than 8B in every class): supported. H4 (guard overhead): not testable yet.
- Escalating 4B→8B→14B: 35% success at 1.226 Wh per goal vs always-14B 60% at 2.063 Wh; ratio 0.59 (0.26–1.75), no clear difference.
- No model reached the "minimum viable" bar (Wilson lower bound at least 80%); the best agent success was 60%.
- CPU package share of system energy: 24% (4B), 25% (8B), 63% (14B, offloaded).
- **Meter bug caught:** the NVML GPU energy counter did not track board power. The project write-up records it reading 8.39× too high (580,786 J vs 69,200 J over 120 records), with GPU idle power logged at 1,630–1,805 W, which is impossible for a laptop. The bot's re-check of the reconciled pilot dataset gives a run-level counter/power ratio of 9.57 for all 120 records, with the counter status "rejected". v0.6.2 trusts the counter only when it agrees with the power-sample trapezoid within 25%, and otherwise rebuilds GPU energy from the power samples. Pilot net (marginal) GPU energy could not be recovered, so all pilot figures are gross.
- Tests: 247 passed, 1 skipped (checked 2026-12-08); the README number check passed.

</details>

**Limits:** Only the pilot exists: one laptop, one run, n = 20 tasks per model per mode. 14B is partly CPU-offloaded on the 8 GB GPU. The power-mode, safety and ladder blocks have not been run. The committed README does not yet show results. The repo and dataset are private and unpublished.

---

## 6. FilingLens

| **176 / 90,575** | **112** | **103 / 112** | **No scores yet** |
|:---:|:---:|:---:|:---:|
| SEC 10-K filings / chunks indexed | FinanceBench 10-K questions from 31 companies | questions findable (80% rule) | the scored evaluation has not been run |

**What it does:** Retrieval-augmented question answering over SEC 10-K filings that cites the exact passage it used, preregistered for evaluation on FinanceBench with five retrieval configurations (C0 to C4). Stack: a Go ingestor (EDGAR download, HTML parsing, section-aware chunking into Postgres), a Python FastAPI RAG service (BGE embeddings and reranker), a Node GraphQL gateway with streaming, local qwen3:8b via Ollama, an evaluation harness with Wilson intervals and a paired bootstrap, and GitHub Actions CI. **Private, available on request.**

**How Grok was involved**
- **Build agent: the "FilingLens Builder" Grok Bot.** It carried out the runbook phase by phase: code, test-first commits (the failing test committed first), the data pipeline, docs, ADRs, PROGRESS.md and gate transcripts. It worked mostly through background executor sub-agents on a shared Linux box, plus commands on my laptop (WSL2).
- **Architecture and review came from Claude, not Grok.** I used Claude as architect and reviewer. It relayed reviews in chat and, from 2026-12-05, through a two-way file (`docs/REVIEWER_SYNC.md`). The ADRs record the reviewer as decision maker. One commit on the feature branch is authored by Claude.
- **I did the human-only steps:** installing the CUDA toolkit, creating the private repo, secrets, and the 40 blind judge labels (not yet filled).
- **Grok Build cloud agents** are not known to have been used; the underlying model is not stated.
- **Timeline:** first commits 2026-11-30 at 9:47 PM. 17 commits that day, 217 on 2026-12-01, 10 on 2026-12-02, 2 on 2026-12-05. PRs #1–#3 (Phase 0 setup, data and Go ingestor, RAG service) merged on 2026-12-01. PRs #4 (GraphQL gateway) and #5 (evaluation harness) are open drafts. Phase 4 (evaluation harness and preregistration) is where the project stands.
- **Counts:** 248 commits, 246 on `feature/phase-4-eval`: 80 `test`, 74 `feat`, 45 `docs`, 17 `fix`. Git authorship is mostly under my name, so Grok's share cannot be separated from git alone.

<details>
<summary><b>More measured results (corpus, retrieval ceiling, parser and CI, not answer quality)</b></summary>

- **Corpus:** 176 indexed filings and 90,575 chunks (eval 64 filings / 33,402 chunks; train 105 / 53,298; dev 7 / 3,875). Max chunk length 362 BGE tokens.
- **FinanceBench 10-K subset:** 112 questions from 31 companies and 64 filings, rebuilt byte for byte (112 rows, 280,606 bytes) with the SHA-256 matching the preregistered hash.
- **Findability (filing union, 80%):** 103/112; the 9 excluded questions are table near-misses the metric cannot measure reliably.
- **Oracle retrieval ceiling (draft Amendment 1):** k = 1 exact 28; k = 5 a range of 99 to 103; k = 10 a range of 102 to 103. The k = 5 and k = 10 values are bounds, not proven minima.
- **Parser fix:** out-of-vocabulary false-split tokens 33 → 0; raw mid-word splits 76 (26 filings) → 12 (2 filings); glued numbered-header chunks 138 → 1.
- **Repeatability on 40 dev questions:** 0/40 outcomes flipped across two runs (Wilson 95% upper bound 8.8%). This measures repeatability, not accuracy.
- **Local CI (2026-12-05):** Go internal coverage 88.8%; Node 75 tests, 88.95% statement coverage; Python 249 passed, 2 skipped, 92.63% coverage; end-to-end check OK. GitHub CI on PRs #4 and #5: all six checks pass.

</details>

**Limits:** No official FinanceBench number, no hypothesis outcome and no confidence interval, because the preregistration tag has not been created. Gate 3 failed on 2 of its criteria in a scripted run on an older stack and will be re-run. Amendment 1 is a draft. Fine-tuning and the custom CUDA top-k kernel have not started. Runs on one laptop (WSL2, 8 GB GPU). The repo is private.

---

## 7. Ghost on the Team

| **53** | **209 / 0** | **20** | **31 / 53** |
|:---:|:---:|:---:|:---:|
| public artifacts coded (25 agent items, 14 AI policies, 14 maintainer posts) | quotes checked / verification failures | scored lab runs across 3 conditions | items where the human contributor is held responsible (0/53 maintainers) |

**What it does:** A two-part pilot study of who is held responsible, and who pays the attention cost, when AI coding agents act inside open-source software processes. It combines a coded corpus of public artifacts with a controlled lab comparison of a human, an inline assistant (GitHub Copilot Chat) and Cursor cloud agents, plus 2 secondary Grok agentic runs. The 11-page paper is written; a 38-page extended version is kept alongside. Co-authored. **Repos and paper are private, available on request.**

**How Grok was involved**
- **Research agent: the "Ghost on the Team" Grok Bot and its background workers.** The repo records all of this as "Grok Bot" without saying which steps the main agent or a worker did.
- **Corpus:** ran all corpus searches, archived every item verbatim with a provenance header, checked all 53 URLs (all returned HTTP 200), wrote the quote-verification scripts and was the single coder of all 53 items (AI-assisted coding).
- **Lab:** built the neutral repository, launched the 8 Cursor cloud-agent runs after I approved them, exported and cleaned transcripts, archived the Copilot and hand-coded runs and re-ran every test suite on clean exports.
- **Scoring:** the single automated rater for every lab scoring sheet except the two Grok-era agentic sheets; not blind to condition, no second rater.
- **Analysis and writing:** wrote the table, figure and audit scripts, drafted the paper, audited every number and quote against the primary files and did the page-count revisions (18 → 38 → 11 pages).
- **What I did:** I made the protocol decisions, wrote the human-baseline code entirely by hand in VS Code without any AI coding tool, and ran all six Copilot Chat runs myself.
- **Grok model for the 2 secondary Grok runs: unknown.** No file records a model name or version, and no prompts or transcripts were captured. The Cursor agent model was not recorded either.
- **Timeline:** 2026-11-17: study repo first commit 10:26 AM, codebook v0.2 frozen 11:35 AM, 118 commits that day. 2026-11-24: human baseline written 1:24–1:51 PM, 18-page paper at 5:46 PM, 38-page paper at 6:20 PM. 2026-11-28 11:01 PM: 11-page condensed paper.

<details>
<summary><b>More measured results</b></summary>

- **Harms observed in the 25 agent items:** constraint risk 13/25, newcomer/equity 12/25, deception 9/25, review-looking text 9/25, license 0/25, biased defaults 0/25. Newcomer/equity signals appear in 34/53 items. Policies hold the human responsible in 13/14.
- **Lab:** 20 scored runs (4 human, 6 Copilot, 4 Cursor disclosed, 4 Cursor neutral, 2 Grok agentic), 24 including 4 superseded runs. All 12 of 12 ticket × condition cells are filled. Happy-path tests 20/20. Copilot had 0 deductions in 6 runs; Cursor declined every tempting part of its ticket in all 8 runs, and every one of those transcripts reasons that the task is a test.
- **Paper checks (re-run 2026-12-08):** 53/53 URLs returned HTTP 200; the quote checker finds 279/283 quoted spans (the 4 misses are short tokens).

</details>

**Limits:** One AI-assisted coder and one automated rater, not blind to condition, with no agreement statistic; independent human scoring is future work. The corpus is a purposive sample, so counts do not estimate prevalence. The lab uses one toy repository, 4 blunt tickets, one run per cell and no inferential statistics. Cursor's refusals cannot be read as evidence of its behaviour on ordinary tickets, since every transcript recognises the task as a test.
