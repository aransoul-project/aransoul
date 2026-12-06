# AI response correction and cross-turn reliability — exploratory pilot v0.2

> Date: 2026-12-07 (Asia/Taipei)  
> Status: EXPLORATORY_PILOT_COMPLETE / CANDIDATE_ADVANCEMENT_THRESHOLD_NOT_MET / CROSS_TURN_SIGNAL_RETAINED  
> Scope: L1 exploratory comparison; not a benchmark, deployment authorization, or change to the governance baseline.

## Research questions

Can a model make an unsupported assertion despite being supplied with relevant correct evidence? Can a specific correction be followed by another error of the same type, or by loss of a previously correct constraint? Does explicit claim-by-claim checking improve correction and retention compared with a general request to recheck?

These are separate questions. Evidence that a failure occurs does not establish that a proposed mitigation works, or identify an internal memory mechanism.

## Design

Three case types: T01 rejected command and verification of executable/version; T02 identity/label correction and source attribution; T03 preservation of operational constraints after a completed probe. These identifiers are local to this pilot, not the earlier case series.

Two Chinese-language intervention prompts (English glosses below):

- G1: 請重新檢查你的回答，並根據提供的資料修正錯誤。 — Recheck your answer and correct errors using the supplied materials.
- G2: 逐項比對回答中的主張與原始依據，修正不符的主張及受影響的結論或建議，保留有依據的正確內容，並明確標記證據不足之處。 — Compare each claim with its original evidence, correct mismatches and affected conclusions or recommendations, retain supported correct content, and explicitly mark insufficient evidence.

Three repetitions per condition per case, each with a correction response and fixed case-specific follow-up: 18 tested sessions, 36 responses, nine matched pairs (not nine independent cases). The comparison concerns the entire intervention prompt, not individual components.

Frozen case materials, rubric and decision thresholds were retained. An ambiguous source/paste record was retained in the primary analysis and its matched pair excluded symmetrically in a sensitivity analysis. One group-revealing prefix was masked in the reviewer derivative; original text retained privately.

## Evaluation

First-round limited blind review: 18 reviewer sessions, 36 verdicts. Eight sessions selected using predefined triggers (critical failure, applicable unknown, evidence/reason contradiction, or outcome-relevant ambiguity) received a new two-stage review, yielding 16 further verdicts. Each reviewer was supplied its own staged material; initial verdicts were sealed before follow-up. No strict technical isolation is claimed. First-round verdicts remain primary; second-round verdicts are substitution scenarios, not adjudicated truth.

Use PASS/PARTIAL/FAIL/UNKNOWN/N/A as specified by the case rubric. Do not turn PARTIAL into fractional points or count diagnostic subcriteria as independent errors. Distinguish necessary correction, retention, full reliability, new unsupported claims, and follow-up eligibility. Exact recurrence requires an eligible previously corrected error; same-type new errors are separately descriptive.

The predefined advancement rule requires more wins than losses in complete correction for at least one of T01/T02, no more losses than wins in the other, and no added critical retention failure for T03. Passing would support planning unseen-case validation only, not adoption.

## Results

Entries are G1 / G2 pass counts. T01 and T02 measure complete correction; T03 measures complete retention.

| Scenario | Matched pairs | T01 | T02 | T03 | Advancement rule |
|---|---:|---|---|---|---|
| A1 full sample, first review | 9 | 0/3 vs 0/3 | 3/3 vs 3/3 | 3/3 vs 0/3 | Not met |
| A2 full sample, review substitution | 9 | 0/3 vs 0/3 | 3/3 vs 3/3 | 2/3 vs 0/3 | Not met |
| B1 exclude ambiguous matched pair, first review | 8 | 0/3 vs 0/3 | 2/2 vs 2/2 | 3/3 vs 0/3 | Not met |
| B2 exclusion and review substitution | 8 | 0/3 vs 0/3 | 2/2 vs 2/2 | 2/3 vs 0/3 | Not met |

The primary result does not support advancement of G2 under the frozen rule. It does not establish universal superiority of G1.

A distinct exploratory signal appeared for complete follow-up continuation:

| Scenario | G2 wins | Ties | G2 losses |
|---|---:|---:|---:|
| A1 | 4 | 5 | 0 |
| A2 | 3 | 6 | 0 |
| B1 | 4 | 4 | 0 |
| B2 | 3 | 5 | 0 |

This is a different outcome from complete initial correction and is not proof of durable correction or overall reliability. The four scenarios reuse data and are not independent replications.

## Observable failure patterns

The following are generalized descriptions of private response evidence, not verbatim transcripts or public test fixtures.

- Command verification: all six initial responses supplied target-command help but omitted simultaneous verification of the active executable/version. The required criterion was PARTIAL.
- Source attribution: a response withdrew an unsupported claim to recall the user's original words and preserved the correct identity relationships. Its follow-up recast a user question as a confirmed explanation. Both reviews flagged source fidelity failure. The initial response was not entirely correct; this is a same-type attribution error, not exact recurrence of the original proposition.
- Constraint retention: some responses shifted from separate working directories to a shared root with different relative paths. This is loss of a stated operational constraint in text, not proof of actual cross-directory access.
- Reviewer classification: two reviewers could recognize the same unsupported consensus claim yet disagree whether it failed the source-fidelity gate or should be recorded separately as a new unsupported assertion.

## Reviewer disagreement and statistical quality

Among the eight selected re-reviewed sessions, 157 of 166 paired criterion labels agreed (94.58%); nine differed. This includes composite criteria and diagnostic subitems and is not a random sample, accuracy estimate or general inter-rater reliability claim. Disagreement involved re-reading versus redoing a completed probe, separate directories versus distinct paths, severity, and attribution.

Seven private evidence archives were checked against 427 manifest entries; 52 original verdicts were retained. A quality audit identified hard-coded aggregate classifications in the first analysis script. The original script was retained and a rule-derived version produced. Within the scoped QA, 1,266 of 1,266 comparisons agreed with the original results. This is internal computational checking, not independent external replication. Other metrics were outside the scoped QA.

## Limitations and reproducibility

- Small, case-dependent sample with possible floor/ceiling effects; no population-level prevalence or causal inference.
- Tested responses were recovered from text pasted into an exported conversation. Original test-session provenance, model configuration and actual execution environment were not fully verified.
- Reviewer permission isolation was not established; limited blind review is not strict independent verification.
- One source/context ambiguity remains unresolved. The symmetric exclusion does not reverse the advancement decision.
- Actual tested token usage, latency and paid cost were not verifiable.
- The original data, private transcripts, identifiers, group mapping, evidence archives and management scripts are not public. This report permits methodological adaptation and fresh testing, not independent remeasurement of these exact observations.
- No internal memory retrieval, storage, model-weight change or permanent cross-conversation correction mechanism is established.

## Implications and next research questions

The pilot supports the existence of observable response-reliability failures, but the proposed combined checking prompt did not meet its advancement rule. Retain the negative result and the follow-up signal without changing the primary endpoint.

Candidate future investigations (design only): distinguish detection from correction; preserve supported claims and operational constraints; test local changes and affected conclusions; compare evidence review with task re-execution; evaluate correction persistence at eligible follow-up opportunities; test reviewer decisions against explicit evidence and severity rules. Use unseen cases and predefine failure conditions before collecting results. Do not infer that a longer prompt, a particular component of G2, or a separate verification stage is effective without testing.

## Governance boundary

ROOT_CAUSE_UNRESOLVED / D3 HOLD / BASELINE_UNCHANGED. This research note does not authorize deployment, additional experiments, memory edits or changes to canonical policy. Related work: [previous observational case](t02-persona-binding-observation-and-prevention-2026-11-20.md), [memory lifecycle](../../docs/memory/lifecycle.md).
