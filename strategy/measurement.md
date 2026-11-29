# Measurement contract (proposed)

Use existing first-party usage and GA4 rather than adding a new tracker by default. Acquisition and product usage come from separate systems; never join anonymous identities across providers without an approved privacy design. Report platform, property, time zone, closed observation dates, coverage, sampling and definitions.

| Measure | Definition | Validation |
|---|---|---|
| WAL | distinct eligible anonymous browser IDs with at least one allowlisted, meaningful language-learning event during the previous 7 complete Asia/Taipei dates | deduplicate across days and event types in one backend query; approximate browsers, not people |
| Activation | distinct eligible new entry cohort members completing a meaningful learning activity in the same session / eligible cohort members | require cohort/session linkage; otherwise report separate counts, not a conversion rate |
| Time to value | time from eligible session entry to first qualifying action | aggregate buckets only; no raw personal data; unavailable until instrumented |
| D1/D7 | first-seen cohorts returning on exact local day 1 or 7 / eligible matured cohort | show N/A for immature or zero denominator |
| Completion | distinct started sessions completing the defined activity / eligible started sessions | link within activity/session and same closed window |
| Cost guardrail | approved aggregate cost / meaningful learning units in matching closed windows | private only, no numbers in public repo |

Candidate qualifying events: teacher_conversation (two-sided exchange), vocabulary_practice (submitted answer), seo_quiz_completed only where the quiz is verified as language learning. These are proxies, not evidence of mastery. textbook_study means connected, not completed; exclude generic chat, page views, proactive greetings, non-language games and mere session connection. Extend to reading, listening, writing and AI-dialogue exercises only after reviewing their actual completion semantics and allowlists. Do not sum per-event distinct users or daily distinct users. Existing cross-category activeUsers is not WAL.

## Verification checklist
Inspect event callsites, client/server allowlists, GA4 mapping, reporting query, export projection, privacy exclusions, and tests. Confirm canonical production host, locale routing, QA/dev/preview exclusion, opt-out, duplicate suppression and aggregation boundaries. Verify deployment and approved live aggregates separately. No raw messages, speech, IDs, URLs, keys, quiz answers or user records. Unknown/unavailable is not zero. Avoid metric claims from partial dates or incompatible denominators.

## Baseline workflow
Read-only code audit -> private aggregate snapshot -> reconcile against existing report -> focused instrumentation PR if a gap remains -> QA -> deployment verification -> compare matching closed periods. Do not manufacture baseline numbers.
