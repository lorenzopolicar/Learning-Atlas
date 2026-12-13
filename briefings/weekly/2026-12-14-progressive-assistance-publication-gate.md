# Progressive assistance needs bounded resolution, not answer withholding — 2026-12-14

## Question and existing gap

**Queue item 4:** Which progressive-hint and attempt-before-answer policies have causal evidence in LLM tutoring?

Bounded Atlas retrieval returned [P001], [C011], [S024] and the learning-versus-performance review [R001]. The existing source tests a bundled delayed-access policy, not a progressive hint ladder. Its non-random assignment across nine workshops, four outcome-related exclusions, post hoc test-item removal and unmodelled clustering make even the same-session association fragile. Draft PR #2 already proposes three later sources and a friction ceiling, but it remains unmerged. The open question is therefore not whether "Socratic" tutoring works; it is which resolvable component, if any, improves delayed independent transfer after time, exposure and access burden are controlled.

## Answer

This run admits **zero new sources**. One new preregistered experiment supports a bounded post-error scaffold-and-retry loop for immediate practice-aligned transfer, and another randomized study challenges mandatory fixed delays. A direct no-answer-tutor null remains inaccessible at full text. A superficially strong delayed-transfer manuscript was rejected because its participant provenance is internally contradictory.

The responsible update is a narrower causal boundary for [C011]: [S024] reports an association from a controlled but non-randomized workshop comparison, not a clean causal estimate. [P001] should not be strengthened into universal answer withholding. The most credible live design hypothesis is one low-burden, construct-relevant attempt followed by targeted error feedback, a bounded hint ladder and rapid learner-controlled reveal. It remains a hypothesis until a time-equated trial measures delayed novel independent outcomes and two-sided burden.

## Search, source lanes and citation chain

Lanes were selected because each could change the policy:

- **Current causal components:** native web plus OpenAlex/Crossref found randomized Socratic-versus-answer, post-error retry and access-timing experiments in the rolling 18-month window.
- **Nulls and reversals:** direct searches and independent red-teaming looked for no-answer nulls, mandatory-delay reversals, recursive-hint dropout and worked-example alternatives.
- **Citation chain:** Atlas `explore_citations` traversed backward and forward from Asher et al., OpenAlex `W7235007731`. The references supplied mastery, cognitive-load and guided-instruction mechanisms; the only forward citation was a simulation paper and did not add human learning evidence.
- **Public discourse:** stable LinkedIn activities `7476623419606867970` and `7500195368580595712-Y5LN` and publisher-identified podcast pages sampled strong positions on productive friction, learner control and the limits of engineered Socratic dialogue. They changed the falsification framing but were not treated as effect evidence.

The auditable exact queries and screening decisions are recorded in [R001's search strategy](../../reviews/R001-learning-performance-gap/search-strategy.md).

The evidence chain is:

```text
P001 + C011 + S024
  -> draft PR #2: S042 large field bundle + S043 post-error support + S044 rigid-withholding reversal
  -> Asher: bounded scaffold-and-retry positive, immediate and practice-aligned only
  -> Fischer: mandatory fixed-delay reversal, learner-controlled delay remains plausible
  -> Wang: direct interactive no-answer null, held until complete revised full text
  -> Ahtisham: observational recursive-impasse dropout mechanism
  -> time-equated fixed-ladder vs adaptive-tutor vs answer-feedback experiment
```

## Candidates staged, held and rejected

No candidate entered the canonical source graph.

- **Held — Asher, Cao and Carvalho, arXiv `2611.20061`.** The complete 52-page CC-BY preprint, preregistration identity and analysis links were inspected. Four hundred US Prolific adults who failed a constraint-equation screen were randomized to correct-answer feedback, generic explanation, personalized explanation or Gemini 3.5 Flash Socratic tutoring after an error. The tutor resolved 64% of errors and improved immediate practice-aligned performance by 0.24 SD over explanation-only arms (`p=.048`), but not the pretest-aligned or challenge items. Practice took 13.3 rather than 6.8–7.3 minutes. Retry, subquestions, personalization, encouragement and time were bundled; no delayed outcome or fixed non-LLM scaffold comparator establishes LLM necessity. Staged as `cand_86ea431ea3bc5b66`.
- **Held — Fischer, Rau and Rilke, DOI `10.2139/ssrn.5992341`.** In a preregistered randomized laboratory study, unrestricted GPT-4 RAG access improved immediate unaided performance over no AI; a mandatory ten-minute reading delay did not. The unrestricted-versus-restricted contrast was marginal (`p=.066`), while unrestricted learners voluntarily waited about 5.7 minutes before their first prompt. This challenges fixed timers, not learner-controlled attempt-first support. Staged as `cand_d9d3d2715344da9e`.
- **Awaiting source — Wang et al., DOI `10.2139/ssrn.6077186`.** A public author deck and revised abstract report better supported practice but null immediate unaided and overall later-exam effects for interactive GPT-4o tutoring. SSRN blocked the complete revised manuscript, so the candidate remains a lead rather than evidence.
- **Rejected as empirical participant evidence — Lu, Zhang and Li, DOI `10.21203/rs.3.rs-10545020/v1`.** The full manuscript describes a dataset that "represented" participants and calls the workflow a simulation, then asks for a future empirical trial with genuine consent, while elsewhere asserting participant flow and ethics approval. The unresolved provenance contradiction prevents admission. Staged as `cand_2ea6d1efb8734b4a` to preserve the rejection trail.
- **Held as context — Ahtisham et al., arXiv `2609.38346`.** Authentic GPT-4o chemistry-tutor logs associate repeated scripted questioning with lower recovery and early dropout, but the learner analysis is observational and the prompt comparison tests tutor behaviour rather than learning.
- **Duplicates — Oreopoulos, LearnLM/Eedi and Deffarges.** These are already proposed as S042–S044 in draft PR #2 and were not re-admitted.

No social post or podcast was admitted. Stable identity and reach were sampling signals only; empirical statements were followed to original works.

## Independent lanes and disagreements

The project-scoped `research_scout`, `evidence_analyst` and `contrarian` agents worked read-only; the integrating lane owned all writes and judgments.

- The scout preferred admitting Asher alone because it is the strongest non-duplicate direct component study.
- The analyst preferred Asher plus Fischer: one bounded positive and one access-policy reversal.
- The contrarian ranked the inaccessible Wang null as the most decisive potential falsifier, used Ahtisham to explain a recursive-friction failure mode, and opposed any generic "withhold answers" conclusion.

All lanes agreed that [S024]/[C011] should remain low confidence, that Asher does not establish delayed or broad transfer, and that time and exposure are unresolved. The integrator admitted none because draft PR #14 proposes a human publication gate after fourteen unresolved drafts created conflicting IDs, evidence and state. That gate is not merged policy, but adding another autonomous source would worsen the exact provenance debt it diagnoses.

## Claim-level change and Orqestra relevance

[C011] now says that the bundled delayed-access policy **was associated with** better immediate independent performance than always-on access. It no longer implies a clean individual-level causal estimate. [S024] now records the exact `Mistral 3 14B 2512` version, the nine-to-eight item change and the full exclusion boundary.

For Orqestra, do not implement a universal timer, a refusal loop or an opaque adaptive gate. The next research-flag experiment should compare:

1. correct-answer feedback after an error;
2. one attempt plus a transparent fixed hint ladder and learner-controlled reveal;
3. one attempt plus adaptive Socratic support with the same reveal ceiling.

Use the same current production model, content, interface and accuracy controls. Equalize time and practice exposure or decompose them prospectively. Primary outcomes should be one-week unassisted novel near transfer and a later retention check; secondary outcomes should include strategic and procedural performance, error resolution, external-tool switching, abandonment, frustration, prior-knowledge interactions and differential accessibility/language/time-pressure burden. Preserve access-restoring support during independent assessment.

## Capability limitations and fallbacks

- The repository intent-level MCP tools ran locally: `research_capabilities`, `discover_sources`, `resolve_source`, `explore_citations`, `fetch_lawful_document`, `extract_source` and `candidate_inbox`.
- OpenAlex, Crossref and Docling were available. Unpaywall, Podcast Index, YouTube API and OpenAI transcription were unavailable. Exa was configured separately but not callable in this runtime; native web supplied broad discovery.
- `extract_source` produced no bounded result for the 52-page Asher PDF after about 30 seconds. The verified CC-BY arXiv file was inspected with `pdftotext`; its SHA-256 is `acf9f19eb0cdd6e06847c13c2a2c1a6511b13f6bfdb3a74501e644ee267c709b`. The document and extraction remain gitignored.
- SSRN blocked the complete Wang revision. The candidate was held instead of promoting from slides or an abstract.
- Public social and podcast access was uneven. Stable activity or episode identity was retained where inspectable; no transcript- or popularity-derived effect claim entered the Atlas.

## Uncertainty and next falsification step

The evidence does not establish which component caused Asher's narrow benefit, whether the benefit persists, whether a fixed scaffold performs equally well, or whether the extra time is the active ingredient. The direct Wang null may materially change the balance once the full revision is inspectable. The present claim remains low confidence.

Falsify the bounded progressive-assistance hypothesis if a preregistered, time-equated trial finds no practically meaningful advantage on delayed novel independent transfer, or if any advantage is offset by abandonment, strategic-knowledge loss or unequal access burden. Claim adaptivity only if it beats the fixed ladder.

## Process lesson and publication gate

Checking open draft heads before intake prevented duplicate admission of the strongest field and counterexample studies. It also exposed that every ready queue item has already been addressed in an unresolved draft even though canonical `main` still marks it ready. A source cap does not control cumulative review debt. Until the curator consolidates, merges, supersedes or closes the stack, staging and reappraisal are safer than another evidence-bearing source note.

This is the third verified actual scheduler observation. The two supervised proving cycles remain excluded. The comparable process record is `research/process-lab/2026-12-14-scheduled-research-observation-3.md`; `actual_scheduled_runs_observed` advances to 3 of 3.

## Checks

- Indexes and graph regenerated.
- NotebookLM research pack regenerated.
- Strict validation: 57 artifacts, 0 errors and 0 warnings.
- Retrieval evaluation: 6 of 6 contracts passed.
- Unit tests: 31 of 31 passed.
- Freshness: 7 model-dependent sources; 0 current-system, 2 recent-system, 5 historical-system and 0 unknown. Five overdue main-base records received only the already-inspected freshness corrections from draft PR #14.
- `git diff --check`: passed.
- Draft pull request: [#15](https://github.com/lorenzopolicar/Learning-Atlas/pull/15). It is intentionally unmerged.

These checks establish repository consistency only; they do not constitute human publication review, source admission, Orqestra implementation or live acceptance.
