# Daniel Buchanan

**Proposal management · AI evaluation · Content governance**

Founder of Stackli. I build and test AI tools for qualifying opportunities, developing proposals, and checking whether a response actually answers what was asked. The tools come out of 26 years of proposal and capture management, including more than $2B in new business facilitated at IBM and single awards as large as $801M.

## What I build

| Project | What it does |
|---|---|
| [**BidStack**](https://github.com/stackli-blip/bidstack) | Screens an opportunity through a seven-phase pass/fail gate with remediation paths, scores weighted win-probability factors, checks bid economics and wired-RFP odds, recommends support tiers, flags SaaS red-flag clauses, routes contract/NDA deviations against a local playbook, logs win/loss debriefs (including unlogged loss reasons), and reports dual-view plus blocker-only critical-path pipeline health. |
| **ProposalBrain** | Parses solicitations, drafts evidence-linked content, runs compliance checks, and logs every decision so the output can be audited later. |
| **evalStack** | Measures whether the output is right: requirement-level checks, planted-defect controls, independent review, and regression gates. |

ProposalBrain and the evalStack core stay private. The public work below uses fictional documents and de-identified templates only.

## Featured

**[rfp-compliance-audit](https://github.com/stackli-blip/rfp-compliance-audit)**: requirement-level audits of three LLM-generated proposal corpora against the solicitations they answer: two federal SF330 responses, a statewide WIC-EBT response, and a state child-support disbursement response. Each corpus's zero-inference audit was run against planted defects before its results were reported, and caught **15 of 15**, **20 of 20** and **22 of 22**. The local LLM judge failed its own mismatch control at **2 of 6** on the first pass; the repository documents why, how it was fixed, and the case where the fix still leaks.

**[bidstack](https://github.com/stackli-blip/bidstack)**: the bid/no-bid engine (updated Dec 2026 through v1.4). Pairs a seven-phase pass/fail screen and weighted win-probability score with break-even bid economics, a 14-indicator wired-opportunity check, solicitation reuse-safety profiling, support-tier and Gen-AI clause routing, a 25-clause multi-tenant SaaS red-flag taxonomy, binary logged-evidence pre-RFx checks, a 27-question post-award debrief and calibration loop (tracking unlogged loss reasons plus an optional accepted-deliverable rework baseline, `archive_reason`, and `stage_gate_mode`), a dual-view pipeline report (count and dollar value) with optional View 3 blocker-only critical-path advance-gap analysis, a local-playbook contract and NDA deviation router (`GREEN` / `YELLOW` / `RED` with cross-clause alerts, not legal advice), and an extended compliance-matrix extractor. Shipped with the de-identified qualification framework it grew out of.

**evalStack highlights (Dec 2026, private core)**: adds zero-inference **PQV/Maslow tiered severity gating** (scoring validation completeness separately from weighted scores, enforcing Compliance first as a fatal hard gate and Voice/Style last), a **zero-egress `d1-2B` local second-tier judge** calibrated on Intel Arc XPU (`~0.36s` warm, **AUROC=1.000 on 12 balanced synthetic seeds** using `choice` and explicit positive `noul` framing after finding that negated, defect-seeking `noul` prompts compressed separation margin), and **calibration-hygiene harnesses** covering dual-human Cohen's kappa pre-checks (`labeler_count` guard), `answer_key_error` triage separate from model/config errors, a stratified `train/dev/held_out` split lock with a 5-question skip-eval gate, a 2-number A/B `SKILL.md` lift evaluator (quality delta and token-cost delta), eval-variance decomposition and share-readiness QA gating (`Ready to share | Share with caveats | Needs revision`), **counterfactual out-of-distribution grounding probes** (measuring `grounding_rate` vs `parametric_leak_rate` on overridden solicitation terms and refusals), a **history-to-eval regression builder** (turning triaged `model_error` and `answer_key_error` edit diffs into regression cases while excluding `intentional_edit` style rewrites), and a human-eval v2 protocol (anti-self-bias author/judge separation and dual-human calibration checklist). The 12-seed run is an initial synthetic calibration; held-out real-label evaluation comes next before replacing deterministic guards.

**ProposalBrain QA suite (Dec 2026, private core)**: deterministic, zero-inference checks added alongside the drafting gate, covering a vendor **egress stage+basis rule** (requiring storage/processing/training/retention/logging stage plus local, contractual, or policy-page evidence basis), **selective real-vs-synthetic coverage auditing** (blocking pooled headline accuracy), a **fail-closed memory scope guard** (cross-client isolation and rule supersession, `10/10` prompt templates validated), **section-level AI provenance specs** (5-field record, 4-label taxonomy, 4 provisional drafting tags), a **two-step citation and claim-support checker** (source-manifest existence plus numeric and lexical excerpt verification), a **fail-closed dataset diff and checksum gate** (pre/post ID-set and SHA-256 checks blocking silent row drops or mutations, paired with instruction token-budget auditing that cut `AGENTS.md` from `~6,038` to `~1,689` approx tokens), **machine-readability** and locked-values crosswalk checks plus a 4-plane solicitation AI-clause and `FAR 52.2` catch-all scan, **draft-to-final edit diff logging**, **cold-session machine-read checklists**, a **credibility and leftover-placeholder scan**, **surgical FOIA/confidentiality marking** checks, an **8-domain scope-change ripple** checklist with eval-weight page budgeting, a **mutable workflow state-card spec** with bounded compaction, a **2-pass adversarial slop-audit and subagent brief-isolation spec**, and a **claim-inventory & content-originated action scanner** blocking unverified claims, audience leaks, and untrusted-text action prompts.

## What I measure, and why

The number a tool reports is only as good as the check behind it, so I test the check first.

- **Planted defects over pass rates.** Against deliberately seeded errors, my proposal judge caught **12 of 14** on a local screening model. Its pass rate had never shown that it caught anything.
- **Baselines before claims.** When a judge ranked responses in the right order, I tested the ranking against plain response length. Length did as well. So I built an adversarial fixture: a long response with none of the required compliance content, and a short one with all of it. The judge graded the long one **Excellent** against an answer key of **Poor**, and its agreement with the key fell from 0.89 to 0.55 once the fixture could expose it.
- **What the judge was shown.** In one audit a score rose 12 points without the documents changing, because the harness had been feeding the judge the wrong passage. I check the input before trusting the verdict.

## How I work

- Turn procurement requirements into explicit, reviewable checks.
- Keep a human in the loop for factual claims, contractual commitments, and final approval.
- Distinguish my own development from tools I have adopted or evaluated.
- Report results with their sample size and their limits, including when the limit is that the result does not mean what it first appeared to.
