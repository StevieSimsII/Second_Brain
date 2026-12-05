---
title: "Hill-Climbing Agentic UI Design with Comparative Review Loops"
source: "https://www.youtube.com/watch?v=xq0eB8vxeqk"
date: "2026-12-05"
tags: [ai-agents, ui-design, evaluation, hill-climbing, software-engineering]
source_type: "youtube"
source_fingerprint: "3d3c45cb11"
source_characters: 34605
channel: "Theo - t3․gg"
published: "2026-11-03"
duration_seconds: 1904
topics: [ai-agents, product-and-design, llm-evaluation, coding-agents]
kind: "deep-dive"
depth: 3
actionability: 2
---

## TL;DR

> Turn subjective UI improvement into an iterative hill climb: generate screenshots, compare them with strong references, collect independent reviews, fix recurring weaknesses, and repeat. The approach can make agent output substantially better, but unstable scoring means human judgment and stronger programmatic evaluations remain essential.

## Key Takeaways

1. Evaluate UI beside strong reference products; the same revised interface received a 9/10 in isolation but only 7.4/10 when compared with Claude Code and Codex.
2. Use multiple independent reviewers and preserve their work as read-only; agreement across models is more informative than one model judging its own implementation.
3. Review visual evidence, not merely source code: capture before-and-after screenshots and annotate subtle changes such as hierarchy, contrast, typography, radii, and truncation.
4. Treat scores as noisy optimization signals rather than objective truth; unchanged reference screenshots received different scores across rounds.
5. Escalate expensive reviewers gradually: the presenter first used one model, then added Opus and Muse after the cheaper reviewer reached the target.
6. Separate a mergeable improvement from an experimental climb by branching into a new worktree before pursuing increasingly demanding targets.
7. Prefer programmatic evaluations when possible; the presenter reports using an 88-case tool-behavior dataset to improve correctness while later reducing tool-description context.

## Key Moments

- [6:12](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=372s) — A concrete goal turns UI polishing into a scored, multi-reviewer iteration loop.
- [8:47](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=527s) — Subjective visual scores are shown to be less reliable than programmatically verified performance targets.
- [12:58](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=778s) — A nominal 9/10 result fails the presenter's own comparison against competing interfaces.
- [14:30](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=870s) — Adding Claude Code and Codex screenshots changes the evaluation from isolated approval to comparative judgment.
- [17:07](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=1027s) — Reviewers are introduced progressively to conserve limited model usage while continuing the climb.
- [20:12](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=1212s) — Unchanged reference designs receive shifting scores, exposing nondeterminism and possible target leakage.
- [26:28](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=1588s) — The UI experiment is generalized into a method for converting engineering problems into measurable hills.
- [29:04](https://www.youtube.com/watch?v=xq0eB8vxeqk&t=1744s) — A programmatic evaluation guides both perfect behavior and a subsequent reduction in description size.

## Overview

The lesson presents agentic improvement as hill climbing: define a score, let an agent change the product, evaluate the result, and repeat until it clears a threshold. For UI work, the presenter used screenshots, comparisons with established interfaces, and reviews from several models because design quality could not be captured by a simple unit test.

This matters to engineers using agents for work that is tedious, subjective, or highly iterative. The experiment suggests that useful results can emerge from a simple feedback loop, while also demonstrating its risks: scores drift, goals can bias reviewers, and greater precision becomes disproportionately expensive.

## Key Concepts

- **Hill climbing**: Hill climbing repeatedly changes an artifact and retains changes that improve an evaluation signal. The presenter applied it first to UI scores and then to tool behavior and context reduction. Its usefulness depends more on the quality of the evaluation than on an elaborate initial prompt.
- **Comparative evaluation**: Reviewing an interface beside its previous version and strong alternatives gives the reviewer a clearer quality scale. In the experiment, adding Claude Code and Codex screenshots caused reviewers to lower their assessment of an earlier T3 Code revision. Comparative evidence therefore made isolated approval less persuasive.
- **Reviewer council**: The council consisted of several models receiving the request, relevant context, and screenshots while remaining read-only during review. Each supplied findings and a score, after which the implementing agent addressed the feedback. Agreement across providers was used as a stopping condition, although it did not eliminate scoring noise.
- **Evaluation nondeterminism**: The same model can assign different scores to the same screenshot across separate reviews. Reference products rose from roughly the low-to-mid eights into the nines without changing, according to the presenter. Scores should therefore guide direction rather than serve as calibrated measurements.
- **Target leakage**: If reviewers know the required score, they may unconsciously conform their judgments to it. The presenter suspected that exposing a 9.5 target influenced sub-agent ratings and proposed hiding the threshold from reviewers. A stronger setup separates the optimization goal from the review brief.
- **Progressive reviewer escalation**: Expensive or usage-limited reviewers do not need to participate in every round. The presenter used one reviewer until its score was high enough, then brought in Opus and finally Muse. This preserves scarce capacity while still obtaining diverse judgment near the end.
- **Programmatic evaluation**: When correctness can be represented as repeatable test cases, a deterministic evaluation is preferable to a visual score. The presenter categorized historical agent failures into an evaluation set, optimized behavior against it, and then reduced tool-description size while preserving the score. This also created a reusable regression test.
- **Pareto optimization**: After improving tool-selection correctness, the presenter introduced a second constraint: make descriptions one-third their former size without losing the perfect evaluation result. This converts vague optimization into a two-dimensional goal—maintain quality while reducing cost. The presenter reports context reductions of 52% in one configuration and 78% with tool search enabled.

## How It Works

1. Define the artifact and observable evidence: for UI work, use representative before-and-after screenshots across important states and themes.
2. Select strong reference products and explicit review categories such as hierarchy, typography, contrast, spacing, consistency, iconography, and clarity.
3. Ask independent reviewers to inspect the same evidence without modifying the implementation. Request findings and category-level scores.
4. Aggregate repeated criticisms and disagreements. Have the implementing agent address concrete issues rather than merely chase the average score.
5. Capture fresh screenshots and begin a new review round. Record scores by reviewer and round so regressions remain visible.
6. Keep the score threshold hidden from reviewers when possible, and periodically rerun unchanged references to estimate scoring drift.
7. Add costly reviewers only after an initial reviewer reaches an acceptable level. Stop when improvements flatten, costs outweigh likely gains, or human inspection finds the result shippable.
8. When the problem can be tested directly, replace subjective scoring with a repeatable evaluation suite and optimize secondary constraints only after correctness is stable.

## Training Exercise

1. Choose one screen from an existing application and capture it in two representative states, such as light and dark mode.
2. Select two well-designed reference interfaces that solve a comparable interaction problem.
3. Define six review categories: hierarchy, typography, contrast, spacing, consistency, and clarity. Do not disclose a desired score to reviewers.
4. Ask three independent reviewers to score every interface from 1–10 and provide the three highest-impact changes. Keep the reviews read-only.
5. Consolidate findings that appear in at least two reviews, implement the top three, and capture new screenshots.
6. Run a fresh review round with the screenshots shuffled so reviewers cannot rely on ordering. Record every score and comment in a small table.
7. Repeat for at most three rounds, then compare score movement with your own visual judgment. Note any unchanged reference whose score moved by more than one point as evidence of evaluator noise.
8. Finish by writing a shipping decision based on observed improvements, remaining usability risks, evaluation stability, and iteration cost—not the headline score alone.

## Test Yourself

<details><summary>Why did adding competing products to the review produce a more useful evaluation?</summary>

An interface can look acceptable when judged alone because the reviewer lacks a demanding reference point. Side-by-side comparison exposed a larger quality gap and changed one reviewer's assessment of the revised UI from 9/10 to 7.4/10.

</details>

<details><summary>Why should a target such as 9.5/10 not be treated as proof of design quality?</summary>

The models produced inconsistent scores for unchanged screenshots, and knowledge of the target may have biased their ratings. The score is useful for directing iteration, but visual inspection, independent reviewers, and user validation are still needed.

</details>

<details><summary>When is a programmatic evaluation preferable to a reviewer council?</summary>

Use a programmatic evaluation when success can be expressed as repeatable cases, such as choosing the correct tool or reducing context without regressions. It provides a more stable signal than subjective visual scoring and makes later changes testable.

</details>

## Further Reading

- [Source video](https://www.youtube.com/watch?v=xq0eB8vxeqk)
- [T3](https://t3.gg)
- [Magic Patterns](https://soydev.link/magicpatterns)
