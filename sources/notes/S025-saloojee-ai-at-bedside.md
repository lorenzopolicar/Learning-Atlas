---
{
  "id": "S025",
  "type": "source",
  "title": "AI at the bedside: Randomised controlled trial of ChatGPT's impact on student performance in real-patient clinical exams",
  "citation_key": "saloojee2026bedside",
  "source_kind": "randomized-controlled-trial",
  "epistemic_roles": ["empirical-study"],
  "year": 2026,
  "url": "https://doi.org/10.1080/0142159X.2026.2652061",
  "status": "reviewed",
  "topics": ["human-ai-collaboration", "assessment-validity", "clinical-education", "learning-vs-performance"],
  "added": "2026-09-01",
  "last_reviewed": "2026-09-01",
  "technology_dependence": "model-dependent",
  "technology_context": {
    "system": "OpenAI ChatGPT",
    "version": "GPT-4o",
    "study_period": "not reported in the inspected note",
    "assessed_as_of": "2026-12-07",
    "temporal_relevance": "historical-system",
    "review_due": "2027-06-07",
    "recency_note": "Freshness re-assessed in the November synthesis. The authentic GPT-4o workflow null remains informative, but newer multimodal and agentic systems may alter point-of-care integration and require direct replication."
  },
  "access": "open"
}
---

# S025 — AI at the bedside

## Why it matters

This multicentre trial moves beyond text vignettes into real patient encounters in a middle-income setting. It shows that access to a capable general tool plus a briefing is not equivalent to usable human–AI capability, and that high perceived helpfulness can coexist with no measured performance advantage.

## Identity and provenance

- Canonical identifier: DOI 10.1080/0142159X.2026.2652061; PMID 42010936
- Version inspected: Medical Teacher version published online 20 April 2026
- Content inspected: full open-access PDF, methods, results, tables, discussion, limitations and data-availability statement
- Access and rights: CC BY 4.0 publisher PDF
- Retrieval: gateway candidate `cand_adcab10d7541ad23`; PDF SHA-256 `bfacfa48dbb5a612028f95e30e3b9a7b69497bf3e85e489aa8d8f78ad19bd9ff`
- Locator convention: numbered section, table and page in the publisher PDF

## Study

- Population and setting: 73 final-year medical students across four University of the Witwatersrand academic hospitals in Johannesburg; 49 ChatGPT and 24 control; Internal Medicine or Paediatrics; real consenting patients.
- Intervention and comparator: GPT-4o permitted on the learner's device during a 30-minute patient encounter after a one-hour webinar and written guidance, versus no digital aids. ChatGPT was prohibited during the following 20-minute blinded assessor evaluation.
- Outcomes and timing: 0–100 clinical-performance rubric across seven domains; observation and student/patient experience; compulsory end-of-rotation summative clinical assessment.
- Design: registered, individually randomized 2:1 parallel trial stratified by site, with assessor blinding and intention-to-treat analysis.

## Findings

- Overall performance did not differ: 66.7 (SD 9.9) with ChatGPT versus 68.2 (SD 7.8) in control; unadjusted p=.50 and site/prior-performance-adjusted p=.21. Domain effects were small or negligible and none was significant.
- Frequency, duration, timing and perceived helpfulness of use had weak, non-significant associations with performance. Forty-five percent felt ChatGPT slowed the encounter and 37% reported distraction.
- Learner perception diverged from measured effect: 85% called ChatGPT helpful, 92% valued differential-diagnosis support and 81% management support.
- The abstract reports similar group performance on the subsequent summative clinical test. The main paper reports that the study assessment did not predict subsequent scores (p=.11), but does not provide a clear numerical randomized group contrast for that outcome; do not infer a durable null beyond the stated summary.
- Observers described an emergent pattern in which stronger use began with an independent assessment and then used AI to check omissions or stress-test a plan. This is qualitative and not a randomized component comparison.

## Limitations and boundary conditions

- Nine students withdrew after allocation and the slightly under-target 2:1 sample provides limited power for small effects.
- Twenty-eight assessors received no study-specific calibration; examiner identity was the strongest exploratory predictor.
- Only 47% completed a pre-training questionnaire. No prompt/system logs were available, prior AI experience was incompletely measured, and use was self-directed.
- The study tests brief training and tool availability under time pressure, not a practiced, integrated collaboration workflow or an AI tutor.
- Patient, device and ward variation increase authenticity but also measurement noise.
- The later summative group result is underreported in the main text. The trial's strongest inference concerns immediate authentic performance, not durable learning.

## Evidence profile

| Dimension | Rating | Reason |
|---|---|---|
| Internal validity | moderate-high | Registered individual randomization, blinded assessment and adjusted ITT analysis; attrition and assessor variance remain |
| Directness | high | Real patient-facing use and authentic assessment of the intended clinical capability |
| Consistency | moderate | Aligns with other null point-of-care/tool-access trials; structured training contrasts remain sparse |
| Replication | low | First trial in this exact bedside context |
| Magnitude | low | Small, non-significant overall and domain differences |
| Duration | low-unclear | Primary assessment immediate; later summative contrast underreported |
| Transfer | high for performance | Real patients and broad clinical rubric; not a learning-transfer design |
| Ecological validity | high | Four ordinary academic hospitals in South Africa |

## Candidate claims

Supports [C012](../../claims/C012-minimal-ai-access-did-not-improve-bedside-performance.md). It also motivates measuring workflow quality separately from access and frequency, but the observer-described workflow requires a direct component trial.

## Notes

The public anonymized dataset is registered at Zenodo DOI 10.5281/zenodo.17459336. Funding came in whole or part from the Gates Foundation; the authors reported no potential conflict.
