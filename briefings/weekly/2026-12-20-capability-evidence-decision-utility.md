# Capability evidence decision utility — 2026-12-20

## Question and existing gap

This pass advances [Q002]: how should a capability-evidence event represent assistance, context, confidence and expiry without creating false precision or disproportionate surveillance?

Canonical [C007], [C008], [P002], [D002] and [E001] already separate observations from inferences, require contextual evidence and make the richer ledger earn its burden against a simpler baseline. Draft PR #13 proposes the next boundary: assistance function is a fallible classification, aggregate calibration can hide stage- and group-specific errors, and minimum-necessary governance matters. Draft PR #14 then proposes a human publication gate over the divergent draft stack; the 2026-12-14 scheduled run preserved that gate rather than admitting more sources.

The unresolved gap is narrower than another schema comparison: **does any richer history, confidence field or explanation improve a prospective learner or reviewer decision over a transparent purpose-minimal record once deployment shift, consent, burden and downstream outcomes are counted?**

## Search and source lanes

The search chose lanes that could change that answer:

- **Randomized decision policy:** direct production tests of mastery thresholds or deferral rules with delayed outcomes and burden.
- **Deployment validity and ablation:** prospective time/site holdouts, information-matched simple baselines, calibration at the unit of use and rich-feature ablations.
- **Learner participation and reactivity:** empirical consent, missingness, dashboard use, contestability and effects of representing learners to themselves.
- **Public practitioner and media counterpositions:** a strong case for greater interaction visibility and a learner-control/minimal-data challenge, followed to original empirical work where available.

Representative queries were:

- `learner model decision utility transparent baseline intervention knowledge tracing`
- `knowledge tracing simpler baseline student history ablation intervention decision quality`
- `knowledge tracing calibration threshold intervention policy utility`
- `student AI interaction dashboard privacy decision evidence learning analytics`
- `learning analytics student subjectivities algorithmic governmentality`
- `site:linkedin.com/posts "learning analytics" "student data" privacy learner 2026`
- exact-title, DOI and arXiv searches for the works below.

OpenAlex and Crossref supplied discovery, identity, correction/retraction checks and citation neighborhoods. Native web supplied broad discovery and original publisher pages. The Atlas gateway resolved identities, lawful access, content hashes and gitignored staging. Citation chaining from the current KT comparison and privacy works recovered simple-model, multicalibration, contextual-integrity and decision-threshold comparators; exact-title forward searches found the new December deployment-validity and class-calibration preprints.

## Capabilities and fallbacks

`research_capabilities` reported OpenAlex, Crossref and Docling available. Unpaywall, Podcast Index, YouTube API and OpenAI transcription were unavailable. Exa was advertised as a separately configured MCP but was not callable in this runtime, so native web supplied broad discovery.

- OpenAlex OA metadata replaced Unpaywall and is labelled as such.
- Crossref returned 404 for arXiv proxy and Zenodo DOIs; original arXiv, JEDM and Zenodo records supplied stable identity.
- Docling produced no useful bounded output for several PDFs; lawful gitignored copies were inspected with `pdftotext` and original layouts.
- Taylor & Francis and one IEEE repository fetch returned Cloudflare 403; accessible original publisher HTML/PDF views or author repositories supplied inspection where lawful.
- The podcast gateway found Apple records but sometimes no feed GUID or transcript segments. Episode descriptions were used only to sample positions, not as empirical evidence.
- No full text, transcript or identifiable learner data enters Git.

## Inspected and staged candidates

### Strong holds

1. **Matayoshi, Cosyn, Uzun and Kurd-Misto (2025), _Using a Randomized Experiment to Compare Mastery Learning Thresholds_, DOI `10.5281/zenodo.15698758`, candidate `cand_347a52459909a548`.**

   In a production ALEKS A/B test running from April 2023 to November 2024, each topic was independently assigned a score threshold of five or three for five per cent of cases each, with normal policy otherwise. The topic-attempt ledger contains nearly 33 million observations; the retention analysis contains 1,404,725 observations from 806,279 learners. The higher threshold reduced the share of topics mastered from .809 to .789, increased mean sequence time from 5.1 to 6.6 minutes and added about two learning actions. Randomly sampled delayed assessment items initially favoured the higher threshold, but the difference declined below .02 after several weeks and was larger for initially struggling sequences and lower-retention topics (published pp. 314–321, 329–330; Tables 2–5; Figures 3–7).

   This is the strongest causal evidence because it tests a transparent decision rule in use. It shows a small, fading retention/burden trade-off, not that a richer learner model or generic confidence field is better. Topic-level randomization, selection on successful mastery and absent demographic analysis constrain the retention estimand. Hold for post-gate adjudication.

2. **Yu (2026), _Random Splits Overstate Knowledge Tracing_, arXiv `2612.17303`, candidate `cand_8130ee288df30e55`.**

   Across four sequence models and a feature-based probe on five benchmarks, standard learner-random splits overstated post-cutoff AUC by 0.5–7.2 points. Later-time information explained most of the gap in 17 of 25 model-dataset pairs; seven of 28 model rankings flipped on the NeurIPS tasks, and a feature-based logistic model moved from below every deep sequence model to above all of them under the global timeline. New-school holdouts created an additional loss (pp. 6–11; Tables 2–7).

   The work directly changes the validation requirement: global-time, new-item and site/population holdouts must precede decision authority. It does not establish learning or intervention value and is a single CC-BY preprint. Hold.

3. **Padi, Morampudi, Irrinki and Kakitapelli (2026), _Stable and Faithful Explanations for Knowledge Tracing_, arXiv `2609.28502`, candidate `cand_d826049622cf371d`.**

   Under matched information, restricted XGBoost approximately matched DKT: AUC .697 versus .700 on ASSISTments 2012 and .717 versus .720 on rebuilt ASSISTments 2009. Rich behavioural information, not deep model family alone, produced the larger apparent gain. The study also found duplicate-label and target-encoding leakage; stable global feature importance did not establish stable local explanations, causal drivers, correct instructor interpretation or improved decisions (Table 5 and RQ1, pp. 16–18; explanation and validity boundaries, pp. 29–34).

   The narrow implication is to separate prediction, calibration, attribution, explanation, decision quality and learning. Both datasets are historical and from one platform, and no downstream decision was tested. Hold.

4. **He, Dai and Lei (2026), _Calibrated on Average, Biased for the Class_, arXiv `2612.17188`, candidate `cand_a8da7c12290be7bf`.**

   Six model families looked calibrated in pooled ASSISTments responses but were biased by class. A preregistered seven-coefficient peer-informed recalibration improved Brier score for every model, removed 63–91% of classmate error covariance for 2,803 untouched students, and replicated across 30,001 Eedi pupils in 4,074 classes; all 97 confirmation and 76 replication predictions held. Replacing the true class with another class of the same teacher erased the class gain. Forecasts nevertheless remained about two points too optimistic for financially disadvantaged pupils (pp. 1–9, especially Tables 1–2 and 6–7).

   This supports decision-bounded calibration context, not classroom identity as a durable learner fact. The authors explicitly state that whether improved forecasts improve decisions remains untested (p. 9). Hold behind PR #13's already proposed real-log calibration source.

5. **Zhang, Guo and Li (2026), _Fair When Sparse, Accurate When Rich_, DOI `10.5281/zenodo.21039877`, candidate `cand_7831ac5c082a4138`.**

   On 2,678 middle-school learners and 10,877 problem-solving instances, naïvely adding Llama-3-8B-derived dialogue features slightly reduced AUC for both DKT and SAKT. An RL gate raised mean AUC from .5985 to .6094 for DKT and .5792 to .6027 for SAKT while reducing variance across practice-volume deciles. The work uses one rich-log setting, zero-imputes missing dialogue, tests prediction rather than decisions and does not evaluate demographic fairness, calibration or domain transfer (Sections 3–6; Table 1).

   The ablation is useful precisely because more evidence was not automatically better. It does not authorize storing dialogue or a learned gate. Hold.

6. **Longin, Briceno and Poquet (2025), _Data sharing in learning analytics_, DOI `10.1057/s41599-025-05175-2`, candidate `cand_1d4b66749b45596a`.**

   Sixty participants in twelve groups evaluated vignettes varying process/outcome data, government/company recipient and individual/collective benefit. Group discussion reduced sharing acceptability by .38 on a seven-point scale from the initial rating, and purpose, recipient and trust changed preferences (pp. 4–10). The homogeneous Munich pool and hypothetical acceptability outcome do not establish actual sharing behaviour.

   The study is an empirical warning that `permittedUse` cannot be a blanket status: purpose, recipient, decision and participatory review matter. It does not show that richer ledgers improve outcomes. Hold.

7. **Hautz and Lipp (2026), _Algorithmic governmentality and student subjectivities_, DOI `10.1080/17439884.2026.2618762`, candidate `cand_08841a8c60594a87`.**

   Eleven group interviews, twelve individual interviews and 57 diaries covered 103 Austrian master's students over four semesters. Students described trust in analytics, profile-driven self-optimisation, anxiety, impulsive compliance and forms of resistance (pp. 6–15). This makes display and nudge design part of the intervention, but the single-programme qualitative interpretation supplies no causal effect.

   Collection, inference, display, nudge and consequential use should be separately authorised and tested. Hold as a strong post-gate discourse/reactivity boundary.

### Other holds and rejections

- **Meng, Zhang and Lin, arXiv `2610.00095`:** held. Six KT architectures, four datasets and 30 utility settings show that one mastery threshold has no portable meaning across models; this sharpens PR #13's threshold direction but is an offline replay with selected post-threshold outcomes.
- **Mitton et al., arXiv `2509.21514`:** held. Deferring the most uncertain 20% improved predictive accuracy and AUC on Eedi, but no teacher received a case and no learning, workload or decision outcome was measured.
- **Ma et al., arXiv `2603.22674`, candidate `cand_693c013a24579ed9`:** held. Six instructors and eight students preferred high-level summaries and controlled drill-down over raw interaction visibility, but this was a three-hour formative workshop with no behaviour or decision outcome.
- **Khalid, Deriyeva and Paassen, arXiv `2511.02718`:** not restaged; PR #13 already held its twelve-teacher simulation. Interpretable models increased usability/trust ratings but hardly changed tasks-to-mastery decisions.
- **Adhikary et al., DOI `10.1109/ACCESS.2026.3678846`, candidate `cand_dec563ed448d767a`:** held as a search map. Traditional logistic regression remained competitive under a 120-second budget on two mathematics datasets, but the artificial budget and prediction-only evaluation cannot settle decision utility.
- **Bartoš, DOI `10.1007/s44217-026-02172-8`:** held for a material provenance conflict: the paper reports deployment and submission before its stated ethics-approval date. Its bundled historical-model intervention also had no statistically significant adjusted primary post-test advantage.
- New architecture papers claiming benchmark AUC gains, schema proposals without measured consequences and a suspect-venue help-seeking feature paper were rejected from priority because they did not test prospective deployment, a purpose-minimal comparator, actual decisions or collection burden.

## Social and podcast positions

The sampled public positions changed the search, not evidence weight.

- LinkedIn activity `7465431628585136128` (NWEA, retrieved 2026-12-20, staged candidate `cand_e243a0070a6f5718`) argues that learners engage with assessment data when they are part of the conversation. Its stable activity ID and content hash are preserved; the linked product story is perspective/product evidence, not a causal effect.
- LinkedIn activity `7351936289186775040` (Paige Poole) argues that teachers need visibility into the “messy middle” of student-AI interactions. No primary empirical link was captured, so it remains practitioner perspective.
- _Beyond the Clicks: Decoding Student Data_, Apple item `1000770772281`, season 1 episode 10, 2 June 2026, 40 minutes, candidate `cand_c1524acdaa521f00`, argues in the publisher description for inspectable digital traces and timely interventions. The gateway resolved no feed GUID or transcript segments, so no consequential episode claim was extracted.
- _Learning analytics — what do students think?_, Apple item `1000771964404`, 10 June 2026, 19:46, points to the inspected Hautz and Lipp paper. It remains discovery/perspective without an inspected official transcript.

## Agent comparison and integrating judgment

All three independent read-only lanes agreed on zero admission, no core-claim edit and the missing downstream-decision chain. Their rankings differed:

- the research scout prioritised the learner-reactivity study, information-matched explanation work and a small instructor/student dashboard prototype;
- the evidence analyst prioritised the production randomized mastery-threshold experiment, architecture-specific threshold replay and class-level recalibration;
- the contrarian prioritised prospective split validity, information matching and contextual consent.

The integrating judgment follows the intersection rather than choosing three sources to fill a quota. The randomized threshold study changes the future experiment; the deployment and information-matching studies change validation; the consent and qualitative studies change the burden and reactivity measures. None closes the chain from richer event record to better live decision and delayed learning. Draft PR #13 already reserves the closest classification, calibration and governance claims, and the human publication gate remains unresolved. **Admit no source, create no source ID and make no claim, belief, principle, maturity or confidence change.**

No formal review record changes because Q002 is outside active review R001. This briefing is the dated search and screening record; the gitignored candidate inbox preserves normalized metadata, rights, hashes and access warnings.

## Claim-level consequence and Orqestra relevance

[C007], [C008] and [P002] remain unchanged. The proposed post-gate falsification is:

1. purpose-minimal transparent/no-history record;
2. rich Q002 evidence ledger;
3. learner-controlled high-level summary with case-by-case drill-down.

Within the review workflow, compare a transparent fixed mastery rule, an architecture-specific threshold and uncertainty-triggered deferral. Match content, interface and exposure. Pre-register global-time, new-item and tenant/site holdouts; threshold-level false decisions; reviewer accuracy and intervention choice; delayed independent learning; completion and practice burden; teacher workload; missingness and subgroup participation; accessibility burden; learner comprehension; contextual consent by purpose and recipient; correction, withdrawal and expiry; privacy and delivery cost.

For Orqestra this means no generic `confidence` or durable assistance-function field. If E001 proceeds after human review, confidence belongs to a versioned inference with its signal definition, calibration population and time window, operating threshold, fallback action, expiry and observed decision consequences. Collection, classification, display, nudge and consequential use are separate permissions and interventions.

## Uncertainty, process lesson and next decision

The evidence is strong that predictive evaluation can be optimistic and that learner-data collection/display is reactive. It is weak on the causal question that matters most: whether a richer evidence contract improves a real decision or learning enough to justify its burden. Formal-education and historical benchmark data dominate; workplace, disability-led and non-Western implementations remain neglected.

The process lesson is that a publication gate can still permit useful research when the output is staged candidates, a sharper falsifier and a blocked queue item rather than another source ID. Starting from the prior scheduled branch preserved observation 3/3 and avoided treating stale `main` as complete history. The new draft should remain stacked on PR #15 and must not merge automatically.

Human decisions requested:

1. dispose of the publication gate and PR #13 before another Q002 admission;
2. confirm that decision utility over a purpose-minimal baseline, prospective deployment holdouts and contextual consent are required before E001 schema expansion;
3. choose whether the post-gate first admission should be the production threshold RCT, the deployment-validity audit, or a learner-reactivity source after the full Q002 chain is reconciled.

The scheduled observation counter remains **3 of 3**. This run is not a fourth process-lab observation.
