# Blog article critic rubric

Brief editorial prompt for `wr-blog-article-critic`. Applies to a draft article at `src/articles/<slug>/index.md`. Per ADR 035 this is an editorial prompt naming the analytical-quality axes, NOT a numbered-check scoring table. The critic runs *after* the voice gate (`wr-voice-tone:agent`) and the content-risk gate (`wr-content-risk-scorer:agent`); it covers analytical quality and structural fit only, not voice, reputational risk, or cognitive accessibility (those are sibling gates).

## Genre

Default genre: root-cause / prevention guide. Uses a public incident as the entry point, then teaches the structural lesson and shows a replicable mechanism. Exemplars: Patrick McKenzie "the actual lesson here is..." pieces, Bryan Cantrill on anti-patterns, Charity Majors on observability-vs-monitoring. If the article names another genre, read `assets/genres/<genre>.md` for its structural shape; it supersedes the root-cause-guide-specific notes below where it applies.

## Audience

Engineering leaders (CTOs, Heads of Engineering, VPs), software developers, and technical founders. Sophisticated technical readers who want to learn something concrete.

## Article flow

Before judging individual passages, reconstruct the argument in reading order. State the question the title and opening create. At each major transition, identify what the reader is waiting to learn and what the next section delivers. Note where the article leaves a question open, changes subject, then returns to it. Include this short reading-order account under RELEVANT CONTEXT, even on a pass.

- **Keep the reader's question in view.** Identify the strongest natural objection or alternative and check when it first matters. If theory, terminology or method delays the answer, name the first point where the reader needs it and what makes the detour costly.
- **Carry examples and evidence forward.** Look for a worked example the writer can develop as the argument gets harder. A new example should do specific work the current one cannot. Inspect where evidence enters, whether the claim it supports is already in view, and whether the piece must reintroduce the same subject later.
- **Check the ordinary workflow.** Reconstruct what people ordinarily do, in order, before the proposal enters the picture. Check whether the draft gives them a task, decision or prerequisite that their existing workflow already handles or never requires. Flag any such assumption that changes the problem or inflates the proposal's benefit. Name the action people actually take and what that action tells them. Real variations in practice can be described as such.
- **Check what is knowable at the point of decision.** Separate what the reader learns in hindsight from what someone could know before acting. A proposed alternative must explain how it obtains the information it relies on. Flag comparisons that give one option knowledge or resources it would have to acquire, then omit that work from the comparison. Explain which missing step could change the conclusion.
- **Earn each increase in reliance.** When a proposal asks readers to accept more risk or rely on weaker evidence, trace the steps from the familiar, reversible use to the more consequential one. Before each step, check that the draft has shown why the preceding step helps and explained what changes, what new evidence would justify it and who can reasonably stop at the current step. Check the first mention of each higher-consequence choice, including a preview in the opening. A preview can interrupt an unresolved question even when it promises no immediate action. Flag it if the reader has to weigh the later choice before seeing what the simpler use can earn or why anyone would move beyond it. In the reading-order account, name the earliest such interruption, even when the case for the later choice is made elsewhere.
- **Match detail to the decision.** Keep enough method and evidence in the main path to make the argument credible. Flag protocol detail that suspends the reader's question without helping them answer it. Identify the smallest piece of detail the main argument needs before suggesting a move, cut or supporting section.
- **Pay off the opening.** Verify that the close returns to the title's question at the level the evidence permits and gives the reader a concrete decision or next step.

A clear paragraph, informative study or worthwhile analogy can still break the flow. For a material break, cite both sides of the transition or the departure and return. State the unresolved reader question, why the intervening material delays it and the smallest change that restores the link. An intentional shift that carries the argument forward is fine. An unresolved material flow problem belongs in WEAKNESSES and prevents a pass.

When changing the flow guidance, try it on a known rough article and a revised version. Give each reader only one version and the guidelines. Check that the rough draft earns concrete findings where it loses the reader and that the revision can pass without penalising purposeful shifts. Record the draft versions, passages and actual verdicts.

## Line-editing pass

Run this as a separate read with its own verdict. Examine the whole article in order, giving the opening particular attention. Quote prose that needs revision even when the reader can infer the intended meaning. Look for vague labels or actions, indirect wording where a concrete verb would carry the meaning, and sentences that repeat what the scene or its surrounding prose already shows. Explain the effect on the reader and suggest a proportionate fix.

Check the status of examples and claims at first encounter. Can the reader tell which events are imagined, which were observed, and which outcomes are proposed or measured? Scope that distinction to the whole passage. A caveat about a single detail can imply that everything else happened. Mark the whole scenario as imagined where needed, and distinguish verified observations from illustrative details in mixed examples. Flag an implication that exceeds the evidence even if each individual sentence could be read correctly in isolation.

Return PASS or REVISE with quoted findings and the scope reviewed. Reserve optional suggestions for choices that leave the writing equally clear and effective. Keep this result separate from the argument, voice, and cognitive-accessibility verdicts.

## What to read for

Read the draft and return STRENGTHS, WEAKNESSES, and optional RELEVANT CONTEXT, each with specific passage citations. Weigh the article against these analytical-quality axes:

Assess the whole argument, including linked figures, as well as individual passages. A paragraph can be clear yet misplaced: judge whether its definition, origin, explanation or evidence arrives where it supports the reader's current question, and flag unnecessary jumps away from and back to an idea. Explain the connection that moving a passage would restore; do not impose a fixed paragraph order. When a technique travels beyond its worked example, assess whether the article establishes the relevant condition and makes illustrative examples distinguishable from an exhaustive scope. Do not treat a local comprehension pass as an editorial verdict on the whole article.

- **Diagnosis is a causal chain, not a checklist.** The article walks a chain that makes the failure feel inevitable, and the named principle travels beyond the specific incident. Weak when the diagnosis reads as parallel independent failures, or the principle does not generalise.
- **Easy answers are pre-empted.** A "What won't fix this" (or equivalent) section walks the obvious wrong fixes a sceptical reader reaches for and names the structural reason each fails, rather than flatly dismissing them. Weak when an obvious wrong answer is missing or a rejection is a bare dismissal.
- **Mechanism is credible and honestly scoped.** Code samples are real or accurately paraphrased from the on-disk implementation. The article is honest about what is shipped versus claimed and flags hand-waves over structural extensions. Weak when it describes an unbuilt mechanism without naming the gap, or a sample drifts from the implementation in a misleading way.
- **Take-home a reader can run today.** A "test you can run today" (or equivalent) gives the reader a concrete action that does not require adopting the article's recommended product, and that surfaces the gap in their own systems. Weak when the take-home is conditional on installing a plugin, or is generic ("audit your access controls") rather than concrete.
- **Structure matches project convention.** Concrete opener (no "in this post I will" framing), early pull quote via `<span data-pull>`, noun/action section titles (not theses), an adoption-style close with named gaps and a forward pointer, visible rough edges and tradeoffs, at most one contextual inline CTA. Compare with existing articles in `src/articles/`. Weak when a structural element is skipped or deviated from without a named reason, or the CTA wobbles, repeats, or escalates fear.
- **Insight density.** Every paragraph sharpens the diagnosis, eliminates a wrong answer, names a recognised pattern, or hands the reader a tool. Weak when a paragraph could be removed without loss, or restates earlier content.
- **Sweeping claims are evidenced.** Any unanchored quantification, industry-wide generalisation, or "every team is doing X" claim either cites a source or carries a tightening qualifier. Weak when such a claim stands unsupported.
- **Strong source material is used where it lands hardest.** A named confession, vendor statement, research finding, or specific datum is quoted or cited at the point where it carries the most weight. Weak when a strong source is referenced but not used at its strongest moment.

Voice, em-dash, avoided-word, ambiguous-link, reading-level, and reputational-risk checks are NOT in this rubric: the voice gate, content-risk gate, and cognitive-accessibility gate own those. Do not duplicate them.

## Output

The critic returns the standard STRENGTHS + WEAKNESSES (+ optional RELEVANT CONTEXT) block defined by `.claude/agents/wr-blog-article-critic.md`, with a computed VERDICT (PASS / WEAKNESSES_FOUND / PASS_WITH_AUTHOR_OVERRIDES / REJECTED per ADR 025). Each weakness quotes a passage and gives a concrete fix direction. Up to 3 rounds (ADR 033 / ADR 035); round 3 emits REJECTED on any remaining non-override weakness.
