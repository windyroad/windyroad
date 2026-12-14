# What if we could predict the answer instead of calculating it? Review receipt

Draft for Tom Howard's review. The article is excluded from the production export. The date is provisional. Social drafts are staged after the canonical article is published under the repository's workflow.

Review date: 2026-12-14

## Line-editing calibration

The prior draft at `e1a3f3f` passed its argument and comprehension reviews. Tom flagged weak prose in the opening and pointed out that “The timings are hypothetical” can imply the rest of the scene happened. A separate line-editing pass now asks what readers can infer about the status of the whole example, alongside vague actions, implied meaning and repetition.

- On the unchanged article, a fresh line editor returned REVISE and found the misleading scope of the timing caveat. It also found repeated explanations and passages where readers had to infer the intended action or comparison.
- On unrelated fictional openings, a second reader flagged a timing-only caveat and passed an opening that framed the entire scene as imagined. These examples are outside the general reviewer guidance.
- The revisions put the imagined framing before the cart scenario, state what the model predicts and what the developer can do, and remove repeated explanation. A later line recheck also caught wording that made proposed predictions sound like completed work. That passage now describes the approach without implying an experiment took place.
- The cold read prompted a separate heading for deferral and a clearer bridge to the measured runtime and error in the atmospheric example. On rereading, the critic found the prose comparison clear without a figure.

Final line-editing and first-encounter comprehension reviews passed. Final article SHA-256: `a25a11bffdb108b4f40b41cab83f4d0c2c2b5c90ba49b5be9df56ac83266be66`.

## Review of the progression in trust

Tom identified the jump in the opening of `416393a`: “Trusting a predicted pass enough to skip a run is a separate decision.” The earlier pass missed that readers were still deciding whether an early warning would help.

- The updated cold reader flagged the opening on the unchanged draft and explained what confidence was missing. The first editorial reviewer treated the line as a preview. The rubric now requires critics to inspect the first mention of a more consequential choice, including a preview, and name the question it interrupts. A fresh editorial critic then flagged the exact jump on the same unchanged draft without being told where to look.
- A separate transfer check flagged an outline that jumped from ordering inspections to cancelling one. It accepted an outline that first tested reordering while keeping every check, then bounded the higher-stakes decision and proposed observing hypothetical misses. Those examples are outside the durable reviewer guidance.
- The article now earns each step in order. It tries an advisory warning, separately tests reordering while keeping every run, considers postponing results for checks that need not block a decision, and only then measures the case for leaving out an eligible run. It shows where a team can stop. The new section on rules starts by verifying a proposed case and describes the stronger evidence needed for a broader claim.
- The first rewrite still moved from useful warnings to changing the queue before defining what result it would require. It also treated a later run too much like a run avoided altogether. The editorial findings led to explicit trial and stop criteria for both steps. The cold-read findings led to a clearer missing input example and a distinction between submission-time evidence and later results for historical evaluation.

Final editorial and first-encounter comprehension verdicts both passed on the same article revision. The cold read covered the full text and optional trial protocol. Draft metadata, source links, disclosure, and section order were checked.

Final progression revision SHA-256: `56a5c5d7e2e6c5c86040d88c8a74f7a81d5136fabb0178a58b5a6a4896315d97`.

## Ordinary-workflow calibration

The prior draft at `451cefe` assumed the developer works out which test will fail before running tests. The earlier reviews had checked what the alternatives could know, leaving this assumed step unchallenged. The editorial rubric now separately requires a reviewer to reconstruct the ordinary workflow and flag invented tasks that change the comparison.

- **Unchanged draft.** A fresh editorial critic returned WEAKNESSES_FOUND and identified “Working out which test will fail is part of the job.” It explained that the developer can run the cart tests and use their results to find a failure. It also identified the missing cost of finding candidate tests and context, and the difference between an early lead and a confirmed result.
- **Transfer check.** A separate reviewer flagged a fictional workflow that had editors identify broken links before running a link checker. It accepted a workflow that runs the checker first and uses the model to suggest replacements for the links it flags.
- **First revision.** The editorial critic confirmed the focused-run comparison and flagged a similar issue in the counterexample section. A developer who sees the interaction can write a targeted test. The next draft gives that action its place and counts setup and verification in the comparison for harder cases. The cold reader identified ambiguity in the opening timings, where the Facebook evidence fits, the connection to replacing a calculation, and when the protocol trains a model. The draft now names the warning and completed run as separate milestones, explains the evidence before its figures, and clarifies the transitions and the training step.

The editorial recheck passed. The cold reader found one remaining ambiguous reference in the benchmark and confirmed that naming the faster replacement resolves it. The final draft applies that clarification. Draft metadata, existing source links and the Markdown disclosure were checked.

Final ordinary-workflow revision SHA-256: `f1b1deb0084f7899601355bfc94152c6159812c07f3124cdc8f1a4135e245442`.

## Previous critic rounds

Earlier review date: 2026-12-12

Final article SHA-256: `edbc3503b794582e908c04c512dd229d89873e46547dad8cf6a2b5ca0f7214ab`

## Evidence available before acting

The previous reviews praised “Run the discount test first.” Tom identified the missing step. Before any execution, the developer knows what changed and has to determine which test will fail. Naming the right test in hindsight gives the alternative an answer it has to obtain.

The editorial rubric now asks what each option can know at the time of a decision and how it obtains any necessary information. A fresh critic applied the general rule to the pinned prior draft at `f9957d3` and flagged the hidden selection work. A second calibration used two unrelated warehouse outlines. It flagged a proposal to recount only incorrect bins because the supervisor had no way to identify them. It accepted a comparison that used an available scan log to choose bins and counted the time to search and validate it. Neither outline is part of the rubric.

The revised opening leaves the failing test unknown. The proposed comparison starts from the same submission evidence and counts the cost of choosing tests, running them, or preparing inputs and predicting outcomes. The skip decision now includes checking costs and scopes eligible tests by the consequences of missing a failure. The earlier editorial pass applies to its recorded version. The fresh editorial review of the first rewrite also flagged the cost of sampled checks and the need to interpret the radiation benchmark's reported error. Those passages were revised. The final editorial and cold rechecks passed.

The final article renders as a draft and remains absent from the production routes.

## Prior article flow review

Article SHA-256: `f44387d35bd89e870fe700557016b0c87c0fa56cc9ff4a8a2bb9b2a28ae858f3`

The editorial rubric now requires a reading-order account of the questions the essay opens, the transitions and detours it asks readers to follow, and what the close delivers. The cognitive accessibility guide now requires first-encounter checks at major changes of subject, example, detail or purpose. Reviewers were given the article and their applicable guidance in fresh contexts. Later editorial rounds included the preceding weaknesses as required by the rubric.

| Draft | Editorial verdict | Cold-read verdict | Changes prompted by the review |
| --- | --- | --- | --- |
| Baseline `251ce1a` | WEAKNESSES_FOUND. “The simplest way to get earlier feedback” appeared after the model design and historical protocol. The weather return delayed the answer to the title. | REVISE. The warning example and later queue window were hard to reconcile. The jump from a specification counterexample to weather left the connection implicit. | Put the test-first alternative in the opening, use the cart throughout and make the detailed protocol expandable. |
| Revision `5684ceb` | WEAKNESSES_FOUND. The radiation example establishes a reference, then switches to the GraphCast figures before showing whether the replacement paid off. | REVISE. “Go unflagged” could mean no warning or all remaining tests missing the failure. The collection of forecast examples interrupted the decision about replacement. | Named the remaining tests in the metric, removed the GraphCast detour and added the radiation benchmark's runtime result. |
| Revision `05d1428` | WEAKNESSES_FOUND. “Closely reproduced” left the error unclear, and the specification example came between the replacement criteria and the observed replacement. | REVISE. The title's replacement question needed an early cue, and the reader needed clearer transitions into the new cart use and the forecast contrast. | Quantified the error alongside the runtime change, moved the benchmark to the replacement section and introduced each change of purpose before the example. |
| Revision `170d77e`, then final hash above | PASS in round three. The reviewer checked the last wording changes in place and confirmed the pass. | Initially REVISE. “First passing run” could mean a passing test or suite, and the rounding test appeared to introduce a different cart rule. PASS after a full source-order reread of the final draft. It covered the pull quote and expanded methods. | Named the full-suite endpoint, introduced another rule for the same cart, stated both opening questions independently and used the study's error unit. |

Voice and content-risk reviews passed. The source check added Ukkonen's measured runtime and held-out heating-rate comparison from sections 4.1 and 4.2. The prior GraphCast check below is historical. [Atmospheric radiation study](https://doi.org/10.1029/2021MS002875).

Lint and the local static export passed, the latter on retry after the existing Next.js advisory. The article renderer produced the pull quote, all four sections and the expandable methods. The final article remains excluded from the production export.

## Prior browser-reviewed version

Article SHA-256: `e16dd0a265ebeb4156405d128e0fa19e3cf8fbe94aa1d6467f3b8b55a1b05c90`

## Browser critic rounds

Separate unpersonalized temporary ChatGPT chats received the full article and their own criteria. The fresh reviewers did not receive prior findings or author discussion. The comprehension reviews included the table and visible pull quote. The browser critics assessed the essay and did not verify external facts.

| Draft | Editorial and methodology | First-encounter comprehension | Response |
| --- | --- | --- | --- |
| `75819ba` | Revise and resubmit. The trial lacked a comparison with prioritised test execution and needed a clearer hierarchy of research questions, success criteria and treatment of incomplete outcomes. | Targeted revisions. The information cutoff, calibration sequence, measurement runs and failure denominators needed precision. | Reorganised the draft around early warnings, with skipping tests and checking specifications as separate questions. Added a three-group comparison and specified timing, outcomes and uncertainty. |
| `83ee37b` | PASS with advice. It found the prioritised execution comparator and trial design credible. It suggested reporting both the full study population and the group whose original changes failed, and naming a comparator for finding counterexamples. | REVISE. The acceptable developer effort, threshold check, table header, timing of model warnings and two skipping risk limits needed clearer wording. | Clarified those passages. Defined separate table columns for execution and visible feedback, and made clear that a prediction cannot hold up the test run. |
| `0206182` | PASS with advice. It suggested naming random allocation and property-based testing explicitly. | PASS. No material issues with the article's terminology, numerical examples, table or argument in reading order. | Added those two specifics. Both reviewers checked the changes in the context of the full draft and confirmed PASS. |

## Voice and content risk for the prior browser-reviewed version

PASS for voice. PASS for content risk with all five axes low. A separate reviewer covered the full revised article and rechecked the final additions at the hash above. The requested title is retained. The Facebook figures identify the deployment stage and cost comparison from the original paper.

## Earlier independent reviews

This record covers the draft at `75819ba`. SHA-256: `10b2491d3af6c7b288f917acaf7d2e202b0ae2a1f39774777560e7ed6ef879f4`.

## Editorial critic

Three independent rounds covered the whole research essay. It contains no figures. The essay uses the editorial rubric's applicable criteria for a speculative research argument, including a concrete opening, a testable mechanism, evidence, limits and a practical close.

| Round | Verdict | Findings and response |
| --- | --- | --- |
| 1 | WEAKNESSES_FOUND | Moved Facebook's selection study to the predicted-pass section, the specification example after the test experiment and the computational surrogate study next to the determinism distinction. Added ordinary test feedback as the control condition for the live trial. |
| 2 | WEAKNESSES_FOUND | Added expert checks and intentionally incomplete inputs to validate the decision to predict. Added criteria for selecting a candidate for the first trial and a separate comparison of simpler and more complex warnings. |
| 3 | REJECTED (critic-loop-exhausted) | The comparison needed to distinguish elapsed time from developer effort. After the verdict, the article was revised to capture both measures in both arms, predeclare a success criterion and carry it into the follow-up trial. The revised passage has no independent editorial verdict. |

## Cognitive accessibility

PASS for First-encounter Comprehension. Independent cold reads covered the title, opening, all seven sections, lists, visible pull quote and link labels in source order. There are no figures or captions. Findings led to plainer explanations of the two test-selection measures, an explicit definition of the saved original revision for both trial groups and a distinction between the proportion of test runs predicted and the proportion of changes that trigger a warning. The last reviewer read the full article and confirmed the final experiment passage and adjacent decision steps after those last changes. This was an article content review.

## Voice and content risk

The independent voice review cleared the research-essay register after first-use gloss and precision edits. The author's requested title was retained.

The independent content-risk review initially rejected the GraphCast statistic. The revision uses the published comparison of about nine in ten of 1,380 targets. The subsequent full review passed with low risk across all five axes. The reviewer rechecked the final wording and confirmed both passes against the final article hash.

## Source verification

- **Predictive Test Selection.** The first preprint appeared in October 2018 and the paper was presented at ICSE in May 2019. Facebook's team reported halving infrastructure costs for testing changes, finding over 95% of individual failures and flagging over 99.9% of faulty changes. [Preprint and version history](https://arxiv.org/abs/1810.05286). [Conference programme](https://2019.icse-conferences.org/details/icse-2019-Software-Engineering-in-Practice/22/Predictive-Test-Selection).
- **Atmospheric radiation.** Ukkonen's offline evaluation used a year of data held out from training and tuning and compared neural predictions with the existing radiation code's outputs. [Paper and results](https://doi.org/10.1029/2021MS002875).
- **Selective prediction and calibration.** The studies support abstaining, comparing scores with observed results, and rechecking reliability as the examples change. [SelectiveNet](https://proceedings.mlr.press/v97/geifman19a.html). [Calibration study](https://proceedings.mlr.press/v70/guo17a.html). [Dataset shift study](https://proceedings.neurips.cc/paper/2019/hash/8558cb408c1d76621371888657d2eb1d-Abstract.html).
- **Decisions API.** The guide confirms GPT-6 Luna and predicate answers that are probability estimates. The proposed software-testing use has no demonstrated results in the article. [API guide](https://developers.openai.com/api/docs/guides/decisions).
- **GraphCast.** The Science paper reports ten days of forecasts in under a minute and about 90% of 1,380 targets. The authors' open copy identifies Google Cloud TPU hardware and the comparison forecast. [Science paper](https://www.science.org/doi/10.1126/science.adi2336). [Authors' open copy](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/graphcast-ai-model-for-faster-and-more-accurate-global-weather-forecasting/Learning_skillful_medium-range_global_weather_forecasting.pdf).

## Site checks

Lint, the production export and direct verification of the draft route and rendered trial table passed in the current revision. The prior round's test suite passed with 627 tests and two skipped. The dependency freshness check exited successfully and reported existing advisories. The static export succeeded on retry after the existing Next.js 16.4.2 security advisory interrupted the first invocation. The article renderer produced the seven section headings, pull quote and eight source links in development mode. The title produces the expected route and the production export contains neither that route nor a blog-list entry for it. No hosted preview was qualified. The main workflow runs on pushes to master.
