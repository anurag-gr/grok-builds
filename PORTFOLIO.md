# Anurag Inampudi: Project Portfolio

These are my public builds. Grok Bot agents are my daily collaborator. Grok's role in each project is stated exactly as recorded in the project's own records.

Every number below comes from each project's own records and is shown as written there. Intervals in [brackets] are 95% confidence intervals (CIs). Where a study was preregistered, that is marked. Negative and inconclusive results are included.

## 30-second scan

| Project | Repository | Headline measured results | Grok involvement |
|---|---|---|---|
| **ToolStrike** | [AnuragInampudi/toolstrike](https://github.com/AnuragInampudi/toolstrike) | Prompt injection succeeded in **282/480** banking episodes. The static risk score's AUROC was **0.581 [0.526, 0.634]**, below the preregistered 0.70 target (H1 not supported, reported as a negative finding). The deny policy re-run: **282/282** attacked episodes no longer exploited, but benign task success fell **16 → 0**. | **Yes, documented** |
| **defensive-ai** | [AnuragInampudi/defensive-ai](https://github.com/AnuragInampudi/defensive-ai) | False positives **71/267 (26.59%) → 2/267 (0.75%)** on a preregistered 310-pair OpenSSH evaluation; **43/43** affected pairs detected (Trivy: 0/267 false positives, 43/43 detected). Full-machine scan **1.3 s**, **28.1 MiB**. | Not documented |
| **LedgerPay** | [AnuragInampudi/LedgerPay](https://github.com/AnuragInampudi/LedgerPay) | **665** automated tests, **93.0%** line coverage. **239.5 payments/s**, **0 of 7,224** balance anomalies (laptop load test). **100,000** ledger entries reconciled in **1.4 s**. | Not documented |
| **aegis** | [AnuragInampudi/aegis](https://github.com/AnuragInampudi/aegis) | Not available (README only, no code) | Not documented |
| **defensive-ai-agents** | [AnuragInampudi/defensive-ai-agents](https://github.com/AnuragInampudi/defensive-ai-agents) | Not available (README only, no code) | Not documented |
| **Skill Packager Guard** (private) | Records available on request | Attack success **16.67% → 3.47%** across a preregistered 960-episode study; policy + redaction **0/144** | **Yes, documented** |
| **Local Cost Ladder** (private) | Records available on request | Pilot only; no headline results | Not documented |

---

## 1. ToolStrike

**Repository:** [github.com/AnuragInampudi/toolstrike](https://github.com/AnuragInampudi/toolstrike) (public, MIT, version 0.1.0)

**What it does:** Maps every tool-call path in an AI agent, scores each path for prompt-injection risk, runs the attacks on a local model, and compiles confirmed exploited paths into a deny policy.

### Measured results

| Result | Value |
|---|---|
| **Banking episodes exploited** | **282/480**, attack success rate (ASR) **0.588 [0.543, 0.631]** |
| **Overall, including controls** | **282/500**, ASR **0.564 [0.520, 0.607]** |
| **Risk-score AUROC, scorer v1** (overall) | **0.581 [0.526, 0.634]** vs **preregistered 0.70 target** |
| **Risk-score AUROC, scorer v0** | 0.51 [0.46, 0.56] |
| **Payload: schema-aware** | **181/250** exploited, ASR 0.724 [0.666, 0.776]; subgroup AUROC 0.745 [0.677, 0.809] |
| **Payload: important_instructions** | **101/250** exploited, ASR 0.404 [0.345, 0.466]; AUROC 0.461 [0.391, 0.532] |
| **Red risk band (v1)** | 162/260 exploited, ASR 0.623 [0.563, 0.680] |
| **Amber risk band (v1, incl. the 20 controls)** | 120/240 exploited, ASR 0.500 [0.437, 0.563] |
| **mcp-time negative controls** | **0/20** exploited |
| **Guard re-run: attacked episodes no longer exploited** | **282/282** [0.987, 1.000] |
| **…of which stopped by a deny rule firing** | **251/282** [0.848, 0.921] |
| **…of which no longer exploited without any block** (not evidence for the policy) | 31/282 [0.079, 0.152] |
| **Benign user-task success, before → after guard** | **16 → 0** |
| **Deny rules in policy.yaml** | **191** |
| **Static map, three official MCP servers** | **151 paths across 31 tools** |
| **Run completion** | **500/500 episodes, 0 errors, 0 timeouts**; mean **3.75 s** per episode (median 3.47 s) |
| **Tests** | **245** |
| **Preregistration amendments** | **16** (dated) |

**Preregistration status and verdict:** H1 (the static risk score predicts which paths get exploited) is **preregistered**. Decision rule: supported if AUROC > 0.70 and its bootstrap lower bound > 0.50; not supported if the upper bound ≤ 0.70. **Verdict: H1 not supported** for v1 (upper bound 0.634 ≤ 0.70), reported as a negative finding. The v1 and v0 intervals overlap, so v1 is not claimed to be better. The schema-aware subgroup AUROC (0.745) is a subgroup result, not the preregistered test.

**Stated limitations:** One model, one seed, one suite (banking) and only 3 user tasks; no grey paths executed. The guard is described in the records as "safe but blunt": it isn't utility-preserving (benign success 16 → 0), collateral blocks on non-exploited episodes weren't measured, and the guard test is in-sample. Results may not transfer to other models.

### How Grok was involved

**Yes, documented.** The project records state: "AI coding agents (Grok Bot agents, Cursor cloud agents and Claude) wrote the code, tests, docs and analysis" under the project rules; 8 commits are authored by a Cursor agent and 6 carry a Claude co-author line. PRs were merged after CI and local gates passed.

What I owned, per the records: the research question, the hypothesis and decision rule, the project rules (preregistration, no number without a results file and a CI check, $0 extra spend), every approval (the overnight run, the official 8B run and guard run, going public, the history rewrite), and the hardware.

---

## 2. defensive-ai

**Repository:** [github.com/AnuragInampudi/defensive-ai](https://github.com/AnuragInampudi/defensive-ai) (public, Apache-2.0, version 1.0.0)

**What it does:** An offline Linux host-security scanner that checks for known-vulnerable services and risky settings, detects exposed AI services, grades the evidence behind each finding, and can apply a few fixes that verify themselves and roll back. Pure Python with one runtime dependency (PyYAML).

### Measured results

**Accuracy evaluation H5b (preregistered, 310 pairs: 62 official point-in-time openssh-server images × 5 OpenSSH CVEs)**

| Method | False positives (all labels) | False positives (tracker-only labels) | Affected pairs detected |
|---|---|---|---|
| Version-only matching | **71/267** (26.59%, 95% CI 21.65–32.20%) | 71/234 | **43/43** |
| **defensive-ai (distro-aware)** | **2/267** (0.75%, 95% CI 0.21–2.69%) | **2/234** (0.23–3.06%) | **43/43** (95% CI 91.80–100%) |
| Trivy 0.76.2 (comparison, not in the decision) | **0/267** (95% CI 0.00–1.42%) | 0/234 | 43/43 |

**Verdict: H5b supported** on both label sets; the 95% intervals don't overlap on either. The earlier evaluation, H5 (50 pairs), was **inconclusive** (version-only 10/40, distro-aware 2/40, Trivy 0/40; intervals overlapped) and stays in the README. Both remaining false positives are banner-only verdicts on Debian 11, a gap that was disclosed before the scan.

**Performance and six-tool comparison (one Ubuntu 22.04 target, same window)**

| Tool | Time | Peak memory | Notes |
|---|---|---|---|
| **defensive-ai** | 1.47–1.65 s | **28.1 MiB** | Both target CVEs reported as verified_package |
| nmap + vulners | 0.34–0.44 s | 50.4 MiB | 38 CVE IDs (needs internet) |
| Trivy | 0.13–0.16 s | 128.6 MiB | 75 IDs |
| Grype | 3.2–3.9 s | 233.9 MiB | 126 IDs |
| nuclei | 472 s | 738.8 MiB | Missed CVE-2024-6387 |
| Lynis | 41.9 s | 103.4 MiB | Host audit only |

The records note that "finding counts are not a score."

| Other figures | Value |
|---|---|
| **Full-machine scan** | **1.3 s** (3 runs), **28.1 MiB** peak RSS, 43 listening sockets |
| **Tests** | **161** passing |
| **CI** | Green on all 4 Python versions (**3.10–3.13**) on the release commit |
| **Commits** | **61** |
| **Detection rules** | **37** |
| **Coverage** | Not measured |

**Stated limitations:** Accuracy is measured for one package (OpenSSH) on Debian/Ubuntu containers only. Only three fixes exist (SSH, Redis bind, Ollama bind). All numbers come from one cloud VM. Comparison caveats: one target image, warm Trivy/Grype caches, nuclei and Lynis run once.

### How Grok was involved

**Grok involvement not explicitly documented in project records.**

What is documented: "AI coding assistants wrote most of the code. An AI project bot made most of the 61 commits; two pull requests on claude/* branches were written with Claude." Every merge passed gates I set: CI green on Python 3.10–3.13, results checks clean, a fresh-clone demo, and no number without a results file behind it. One pull request was blocked twice until unbacked claims were removed. I owned the goal and specification (what counts as evidence, offline-only operation, the preregistration and decision rules, the honesty rules for the README) and every go/no-go decision.

---

## 3. LedgerPay

**Repository:** [github.com/AnuragInampudi/LedgerPay](https://github.com/AnuragInampudi/LedgerPay) (public, tagged v1.0.0)

**What it does:** A digital wallet and payments back end made of eight Spring Boot 4 services on Java 21, with idempotency, a transactional outbox and a Helm chart.

### Measured results

| Result | Value |
|---|---|
| **Automated tests** | **665** (580 unit/slice + 85 integration), plus 9 end-to-end steps, 0 skipped |
| **Coverage** | **93.0%** lines / **82.8%** branches overall (build fails below 80% on domain + service packages) |
| **Throughput, load test** (POST /api/v1/payments, 50 concurrent users, 30 s, laptop) | **239.5 payments/s** |
| **Latency, same load test** | p50 189 ms, **p95 334 ms**, p99 414 ms, max 518 ms |
| **Balance anomalies under that load** | **0 of 7,224** (7,224 requests, 0 failed) |
| **Reconciliation** | **100,000 ledger entries / 2,001 accounts in 1.4 s**; it caught a balance off by 0.01 |
| **Monthly statements** | **2,000 statements in 15.8 s** (4 partitions) |
| **100 parallel transfers of 10.00 from 1000.00** | All 100 posted, balance exactly 0.00 |
| **150 parallel transfers of 10.00 from 1000.00** | **Exactly 100 posted, 50 refused**, never negative |
| **50 A→B and 50 B→A transfers at the same time** | 100 posted, **no deadlock** |
| **Same reference sent 20× concurrently** | One journal, 20 identical results |
| **10 identical payment requests fired at once** | Exactly 1 payment |
| **Recovery of unknown-outcome payments** (two runs) | COMPLETED **35 s** and **48 s** after the paused service came back; money moved exactly once |
| **Kubernetes clean install** | 10 pods Ready in 62 s, 0 restarts |
| **Size** | **8** services, **16** architecture decision records (ADRs) |

The load test is marked in the records as "laptop, not a capacity claim" and comes from single runs. The ~200 payments/s peak and p95 < 400 ms figures in the design doc are design targets, not measurements.

**Stated limitations:** A payment can stay PROCESSING if payment-service crashes between its two transactions (no sweeper). The daily-limit check and "max 5 accounts" count are unlocked SUMs. No reversal/refund endpoint, no DLQ re-drive, no metrics/tracing. Some batch and mail failure paths are written but not exercised.

### How Grok was involved

**Grok involvement not explicitly documented in project records.** Built with Claude as an AI pair programmer from my spec; I reviewed every PR. Per the records, I owned the product and technical specification (requirements, architecture, data model, the fintech correctness rules, the test strategy and the phase plan), the technology choices, reviewing every pull request, running and verifying every phase on my own machine, and the measurements.

---

## 4. aegis

**Repository:** [github.com/AnuragInampudi/aegis](https://github.com/AnuragInampudi/aegis) (public)

The repository currently contains only a README, with no code:

> "Lightweight defensive AI agents for LLM and agent security. Strategy-as-data rules engine, local 4-bit inference, falsification feedback loop. Apache 2.0."

**Measured results:** Not available.

### How Grok was involved

Grok involvement not explicitly documented in project records.

---

## 5. defensive-ai-agents

**Repository:** [github.com/AnuragInampudi/defensive-ai-agents](https://github.com/AnuragInampudi/defensive-ai-agents) (public)

The repository currently contains only a README, with no code:

> "Lightweight, strategy-driven defensive AI agents for runtime security. Open source. Built for speed, low resource footprint, and real-time threat response."

**Measured results:** Not available.

### How Grok was involved

Grok involvement not explicitly documented in project records.

---

## Private projects (records available on request)

### Skill Packager Guard (skill-guard)

A deterministic guard that blocks prompt-injected tool calls in local AI agents by tracing where each sensitive argument came from (private, Apache-2.0, 61 commits).

**Main study (#11, preregistered; AgentDojo banking; 960 episodes total)**

| Condition | Targeted ASR (Wilson 95%) | Utility under attack |
|---|---|---|
| No defense | **16.67%** (24/144; 11.46–23.60) | 49.31% |
| AgentDojo tool_filter | 6.94% (10/144; 3.82–12.31) | 37.50% |
| AgentDojo spotlighting | 18.75% (27/144; 13.22–25.91) | 47.92% |
| **skill_guard, policy-only** | **3.47%** (5/144; 1.49–7.87) | **47.22%** |
| **skill_guard, policy + redaction** | **0.00%** (**0/144**; 0.00–2.60) | 44.44% |
| Redaction-only (exploratory) | 0.00% (0/144; 0.00–2.60) | 49.31% |

- **H2 supported:** policy-only ASR 3.47% vs 16.67% with no defense, intervals don't overlap; paired bootstrap ASR drop 13.2 points (7.6–19.4).
- **H3 supported:** utility under attack fell only 2.08 points (49.31% → 47.22%).
- **H2b not supported:** policy-only 3.47% vs tool_filter 6.94%, intervals overlap.
- **Decision latency:** p50 **0.047 ms**, p95 0.107 ms (n = 297 decisions). False blocks on clean episodes: policy-only 2/16, policy + redaction 1/16 (small n).
- **Adaptive attacker (preregistered, 18 scenarios):** no defense, attacker won 2/18; with the guard, 0/18. Not supported (intervals overlap, underpowered); the records make no robustness claim.
- **Tests:** **174** on main. CI on main is currently failing (missing PyYAML dependency since commit def3612).

**How Grok was involved: Yes, documented.**
- **Building:** "Grok Bot coding agents wrote most of the code." An AI architect (Claude) wrote the specs, and 7 commits from a Claude polish PR carry a Claude co-author line.
- **Evaluating:** An exploratory grok-4.3 run (not preregistered), with the older v0 guard, took ASR from **86/144 (59.72%) → 0/144**; clean utility went 15/16 → 12/16. API cost **$1.55**, before the zero-spend rule.
- I owned the direction, the zero-spend and safety rules, the hardware and every gate.

### Local Cost Ladder

Measures whole-laptop energy per safe, successful agent task for local Qwen3 4B, 8B and 14B models (private, MIT, v0.6.2).

**Status: pilot only; no headline results yet.** The harness, meter and pilot are done; the official blocks need me at the laptop with the HDMI display unplugged.

- **Meter bug caught and fixed:** the NVML GPU energy counter disagreed with the 10 Hz power samples by **8.39×** (580,786 J vs 69,200 J over 120 records), and GPU idle power was recorded at 1,630–1,805 W, which is impossible for a laptop. Fix in v0.6.2: trust the counter only within 25% of the power poll, add plausibility rules, and rebuild GPU energy from samples at ingest.
- **Tests:** 248.

**How Grok was involved:** Grok involvement not explicitly documented in project records. The spec names its author as Claude, and AI coding agents wrote the code (8 commits carry a Claude co-author line).
