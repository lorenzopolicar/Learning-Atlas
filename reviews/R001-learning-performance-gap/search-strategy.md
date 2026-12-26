# R001 search strategy

Last searched: 2026-12-14
Coverage status: targeted current intervention-policy update; not yet database-complete.

## Concept blocks

### Generative AI

`"generative AI" OR "large language model*" OR LLM OR ChatGPT OR "reasoning model*" OR "multimodal model*" OR "AI agent*" OR "AI tutor*" OR "AI companion*"`

### Learning intervention

`learn* OR teach* OR tutor* OR instruction OR feedback OR scaffold* OR practice OR education OR student*`

### Outcomes distinguishing learning from performance

`retention OR transfer OR "independent performance" OR "unaided performance" OR posttest OR "post-test" OR delayed OR achievement OR "learning outcome*" OR dependency OR overreliance`

### Comparative design filter for the causal subset

`random* OR trial OR experiment* OR control* OR compar* OR "difference-in-differences" OR regression`

## Seed combined query

```text
("generative AI" OR "large language model*" OR ChatGPT OR GPT-4 OR "AI tutor*")
AND (learn* OR tutor* OR instruction OR feedback OR scaffold* OR practice)
AND (retention OR transfer OR unaided OR independent OR posttest OR delayed OR "learning outcome*")
```

Do not apply the comparative filter to the broad scoping search; use it for a narrower causal map.

## Technology-current stratum

Run the broad query with a rolling 18-month publication filter first, then inspect model/system version and data-collection date manually. Add current model-family names only after verifying them from authoritative release records; hard-coded brand names age quickly. Classify each included empirical source using `research/technology-recency-policy.md`.

Older GenAI records remain eligible for the historical map, mechanism contrasts, stronger designs and citation chaining. They cannot be the sole basis of a current product recommendation.

## Sources to search

- ERIC
- PsycINFO
- Scopus or Web of Science
- Education Source
- ACM Digital Library
- IEEE Xplore
- PubMed where relevant
- arXiv for clearly labelled emerging preprints
- backward and forward citation chains around [S001], [S002], and [S003]
- trial registries and institutional working-paper series for publication-bias signals

Google Scholar and web search are discovery aids, not the reproducible database search.

## 2026-08-31 targeted update

- Native web query: `2025 2026 randomized controlled trial generative AI learning later unaided assessment retention students`
- arXiv/publisher resolution: *Experimental Evidence on the Learning Impact of Generative AI*, arXiv:2607.08849v1
- Decision: include as [S015] after full-text methods/results inspection because it randomizes AI access and measures both immediate and approximately one-week unaided outcomes.
- Boundary: this targeted update does not complete the reproducible database search or publication-bias assessment. The queue item remains active.

## 2026-09-01 targeted controlled-outcomes update

Question: which post-2025 controlled studies report an AI-supported activity and an outcome after substantive AI support is removed?

### Providers and exact queries

- Native current web, 2026-09-01: `2025 2026 randomized controlled trial generative AI learning later unassisted delayed test students study`
- Native current web, 2026-09-01: `2026 controlled GenAI assisted programming later unassisted retest learning study`
- Native current web, 2026-09-01: `2026 generative AI learning "unassisted" post-test controlled study`
- Native current web, 2026-09-01: `"Less stress, better scores, same learning" PDF`
- OpenAlex through the Atlas gateway, 2026-09-01: `generative AI learning retention delayed posttest randomized`, filters 2025–2026, limit 10. Result payload was inspected in the run transcript; selected identities were staged in `.harness/inbox/candidates/2026-09-01/`.
- Direct arXiv identity/full-text resolution for arXiv:2604.18538v1 and arXiv:2605.15850v3.
- Crossref/OpenAlex DOI resolution for `10.1016/j.caeai.2025.100537`, `10.1016/j.ssaho.2025.102287`, and `10.1080/0142159X.2026.2652061`.

### Admission decisions

- Include [S023] after full-text inspection: a counterbalanced 22-person programming study reports both a large Copilot-assisted advantage and individual one-week retest; the absolute retest difference is null/inconclusive.
- Include [S024] after full-text inspection: a controlled access-timing study reports learning-phase behaviour and an immediate unassisted test. Treat as high risk of bias because assignment was by workshop, zero scorers were excluded, gender was imbalanced and clustering was not modelled.
- Include [S025] after full-text inspection: a registered four-hospital South African RCT reports performance after a ChatGPT-permitted patient encounter and a later compulsory summative measure. Its strongest result is an authentic immediate null; the later randomized group contrast is underreported.
- Hold Bassner et al., DOI `10.1016/j.caeai.2025.100537`: the CC BY identity, abstract and public analysis dataset were verified, but publisher full text returned a robot challenge and the metadata API exposed no article body. Do not admit until the full methods are inspected.
- Hold Barcauí, DOI `10.1016/j.ssaho.2025.102287`: the 45-day randomized retention result is highly relevant, but lawful publisher and SSRN full text could not be inspected in this pass.

### Coverage boundary

This was a deliberately bounded live update, not an exhaustive database search. It sampled null, adverse/inconclusive, positive-policy and authentic-performance results, admitted the three-source maximum, and preserved access failures. No meta-analysis, RoB 2 adjudication, trial-registry sweep or publication-bias assessment was completed.

## 2026-12-14 targeted progressive-assistance update

Question: which progressive-hint, post-error retry and attempt-before-answer policies have causal evidence in LLM tutoring, and which counterexamples bound a default policy?

### Providers and exact queries

- Native current web, 2026-12-14: `2025 2026 randomized trial LLM tutoring progressive hints attempt before answer delayed learning`
- Native current web, 2026-12-14: `2025 2026 generative AI tutor Socratic hints versus direct answers randomized experiment learning outcomes`
- Native current web, 2026-12-14: `site:arxiv.org 2026 LLM tutor hint progressive feedback randomized learning study`
- Native current web, 2026-12-14: `2026 AI tutoring productive struggle podcast Socratic answers education`
- Atlas `discover_sources`, OpenAlex, 2026-12-14: `progressive hints attempt before answer generative AI tutor randomized learning`, 2025–2026.
- Atlas `discover_sources`, OpenAlex, 2026-12-14: `Socratic direct answer generative AI tutoring randomized transfer learning`, 2025–2026.
- Atlas `explore_citations` backward and forward from Asher et al., OpenAlex `W7235007731`.
- Exact scholarly resolution for DOI `10.2139/ssrn.5992341` and Research Square DOI `10.21203/rs.3.rs-10545020/v1`.
- Public LinkedIn sampling used stable activities `7476623419606867970` and `7500195368580595712-Y5LN`; podcast sampling used the stable Atlantic episode page *Why Learn Something That a Machine Can Do for You?* and Teaching@Tufts S1E4. These were contextual leads only.

`research_capabilities` reported OpenAlex, Crossref and Docling available; Unpaywall, Podcast Index, YouTube API and OpenAI transcription unavailable; Exa was configured as a separate MCP but not exposed in this runtime. Native web replaced Exa. Apple/RSS, publisher pages and public transcript pages replaced missing media providers. The Atlas document extractor returned no bounded output for the 52-page Asher PDF, so the verified CC-BY arXiv file was inspected with `pdftotext`; SHA-256 `acf9f19eb0cdd6e06847c13c2a2c1a6511b13f6bfdb3a74501e644ee267c709b` remains in the gitignored inbox receipt.

### Screening and admission decisions

- **Hold Asher, Cao and Carvalho, arXiv `2611.20061`.** The complete 52-page preprint, OSF preregistration identity and open analysis links were inspected. In 400 low-prior-knowledge adults, a post-error Gemini 3.5 Flash scaffold-and-retry bundle improved immediate practice-aligned transfer by 0.24 SD over explanation-only arms (`p=.048`) but not broader challenge performance. It doubled practice time and bundled retry, subquestions, personalization and tone. This is the strongest new positive component lead, but the pending draft-stack publication gate blocks autonomous admission.
- **Hold Fischer, Rau and Rilke, DOI `10.2139/ssrn.5992341`.** This preregistered randomized study challenges a mandatory fixed delay: unrestricted access outperformed no AI, whereas a forced ten-minute reading period did not; the unrestricted-versus-restricted contrast was marginal (`p=.066`). It supports learner control as a live alternative, not answer-first use as a universal policy. Admission remains behind the same publication gate.
- **Hold Wang et al., DOI `10.2139/ssrn.6077186`, awaiting source.** The public author deck and revised abstract describe a direct null for interactive no-answer tutoring, but SSRN blocked the full revised manuscript. Do not promote from the deck or abstract.
- **Reject Lu, Zhang and Li, DOI `10.21203/rs.3.rs-10545020/v1`, as empirical participant evidence.** The complete manuscript says the dataset "represented" 70 learners and calls the workflow a simulation, then requests a future empirical trial with genuine consent, while elsewhere presenting participant-flow and ethics declarations. The unresolved internal provenance contradiction is disqualifying.
- **Hold Ahtisham et al., arXiv `2609.38346`, as contextual mechanism evidence.** Authentic GPT-4o tutor logs associate repeated scripted questioning with lower recovery and early dropout, but the analysis is observational and cannot establish learning effects.
- **Do not duplicate** Oreopoulos et al., LearnLM/Eedi or Deffarges et al.; they are already proposed as S042–S044 in draft PR #2.

### Coverage and publication boundary

No new source was admitted. Draft PR #14 proposes a human publication gate because `main` remains on the September baseline while fourteen drafts carry competing evidence, IDs and state. The gate is not canonical policy, but adding another autonomous source would worsen the diagnosed provenance and review debt. This run therefore deepens the existing S024/C011 appraisal, stages candidates locally, records one rejection and preserves the direct null as awaiting full text. The decisive experiment remains a preregistered, time-equated comparison of answer feedback, a fixed hint ladder and adaptive Socratic support with an escalation ceiling, delayed novel independent outcomes, dropout and accessibility burden.

## 2026-12-27 targeted accessible-withdrawal update

See the [weekly briefing](../../briefings/weekly/2026-12-27-access-preserving-ai-withdrawal.md) for exact discovery queries, citation chains, source locators, provider fallbacks and the access-equated trial proposal. This pass screened immediate withdrawal, delayed L2 transfer and access-mode mechanisms. It was a bounded update under the pending human publication decision.

- R001-0110 traces the published Liu et al. COLM paper to the existing draft S057 in PR #7. Compare solved and skipped test items separately. The pretested arithmetic replication has a lower immediate solve rate and an inconclusive aggregate skip contrast.
- R001-0111 and R001-0112 preserve the novel Wu et al. and Huang writing comparisons as candidates. Both measure later AI-free near transfer. Their interventions, assignment and access arrangements differ. Empty source IDs in their extraction rows indicate pending intake.
- The Košak Babuder read-aloud comparison is a non-GenAI mechanism record. Rappa et al. and Le Cunff et al. inform access and participation design outside the comparative review. None of these estimates the effect of withdrawal on delayed capability.

## Required search log

For every database: platform, full query, filters, date searched, result count, export filename, and deduplication count. Store citation metadata in Zotero and screening decisions in `screening.csv`.
