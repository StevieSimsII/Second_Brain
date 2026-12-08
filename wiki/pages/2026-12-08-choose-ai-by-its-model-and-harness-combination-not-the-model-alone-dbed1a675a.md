---
title: "Choose AI by Its Model-and-Harness Combination, Not the Model Alone"
source: "https://www.youtube.com/watch?v=4U6uNznuO98"
date: "2026-12-08"
tags: [ai-workflows, gemini, ai-agents, knowledge-work, privacy]
source_type: "youtube"
source_fingerprint: "dbed1a675a"
source_characters: 18388
channel: "Jeff Su"
published: "2026-12-07"
duration_seconds: 917
topics: [ai-models, productivity]
kind: "tutorial"
depth: 2
actionability: 3
---

## TL;DR

> An AI model’s practical value depends heavily on its harness—the app, tools, permissions, and interface surrounding it. Evaluate the complete workflow, because a powerful model is less useful when it cannot access your everyday tools or introduces excessive friction.

## Key Takeaways

1. Judge an AI system by the model-plus-harness combination: the same Gemini model can behave differently across the Gemini web app, desktop app, and Google Antigravity.
2. The presenter recommends Antigravity for knowledge work because it supports multiple Google accounts, additional plugins, and an extra-high thinking level, while also warning that its plugin coverage and interface remain inconsistent.
3. Defaulting to Neon for most work is the presenter’s recommendation; he reports that it matched Carbon on cited benchmarks in less than half the time and at half the cost, wrote more naturally, and hallucinated less in his report-summary test.
4. Start large or ambiguous tasks with /grill-me so Gemini asks clarifying questions before making assumptions; combine it with planning when you want to approve an approach before execution.
5. Use /btw for contextual side questions that do not interrupt an active task or add clutter to its main conversation.
6. A master work folder with one AGENTS.md file can route tasks among project folders and preserve the same operating rules across compatible AI applications.
7. Disable Gemini activity-training options and Antigravity telemetry if you do not want conversations used to improve Google’s models, according to the presenter’s recommended setup.

## Key Moments

- [0:32](https://www.youtube.com/watch?v=4U6uNznuO98&t=32s) — Understand why the same model produces different experiences in different AI harnesses
- [2:03](https://www.youtube.com/watch?v=4U6uNznuO98&t=123s) — See the three reasons the presenter recommends Antigravity for everyday knowledge work
- [4:10](https://www.youtube.com/watch?v=4U6uNznuO98&t=250s) — Reuse AGENTS.md and organize projects beneath one portable master folder
- [5:45](https://www.youtube.com/watch?v=4U6uNznuO98&t=345s) — Compare the new Gemini models and learn why Neon is the presenter’s default
- [8:03](https://www.youtube.com/watch?v=4U6uNznuO98&t=483s) — Use /grill-me to clarify ambiguous work before Gemini begins executing
- [9:20](https://www.youtube.com/watch?v=4U6uNznuO98&t=560s) — Ask contextual side questions with /btw without disrupting the main task
- [10:17](https://www.youtube.com/watch?v=4U6uNznuO98&t=617s) — Change both Gemini activity controls and Antigravity telemetry settings
- [10:43](https://www.youtube.com/watch?v=4U6uNznuO98&t=643s) — Recognize app inconsistencies, permission friction, and missing plugins before adopting Antigravity

## Overview

An AI harness is the environment wrapped around a model: the interface, connected tools, permissions, reasoning controls, files, and workflow features. The central lesson is that model rankings alone do not predict usefulness; the same model may be productive in one application and constrained in another.

This matters to knowledge workers choosing among Gemini, ChatGPT, Claude, and their desktop or agent-oriented applications. The source presents Google Antigravity as a promising Gemini harness and Neon as a strong everyday model, while documenting enough missing integrations and usability problems to make a mixed-tool workflow more practical for the presenter.

## Key Concepts

- **AI harness**: A harness is the application layer through which a model operates. It determines available plugins, reasoning settings, file access, permissions, interface behavior, and other capabilities, so the model and harness should be evaluated together.
- **Google Antigravity**: Antigravity is the desktop harness emphasized in the source for Mac and Windows. The presenter favors its multiple-account support, broader plugin selection relative to other Gemini apps, extra-high thinking level, and knowledge-work layout, but reports significant usability and integration gaps.
- **Model selection**: Google’s stated positioning in the source is Hydrogen for fast everyday work, Neon for deeper reasoning, and Carbon for long-horizon tasks. The presenter instead defaults to Neon for 99% of his work based on his benchmark interpretation and personal tests; these are reported observations, not independently established comparisons.
- **Task delegation**: The presenter suggests telling Neon to delegate simple, low-stakes reading or summarization to a cheaper Hydrogen sub-agent. This preserves the stronger model for judgment-heavy work while reducing usage costs.
- **Clarification with /grill-me**: The /grill-me skill interviews the user before work begins, reducing the chance that Gemini silently fills open decisions with assumptions. For time-boxed work, specify a question limit; for controlled execution, combine it with a planning step.
- **Non-disruptive side questions**: The /btw skill creates a contextual side conversation while the main task continues. Its question and answer can use the primary conversation as context but are not inserted back into that conversation.
- **Portable workspace instructions**: The presenter reports that Antigravity can read an existing AGENTS.md file, allowing rules and preferences to carry across compatible applications. He recommends one master folder containing project folders and a central instruction file that routes each request to the appropriate location.
- **Privacy controls**: The source identifies two separate control surfaces: Gemini settings on Google’s My Activity page and an Enable Telemetry option inside Antigravity. The presenter recommends disabling both relevant data-sharing options because changing one does not automatically change the other.

## How It Works

1. Select the complete working environment, not merely the highest-ranked model. Confirm that its harness can access the files, accounts, and services required for the task.
2. In Antigravity, the presenter recommends enabling the knowledge-work layout and opening links in an external browser. He also highlights shortcuts for pinning chats, creating a chat, and toggling the sidebar.
3. Mount one master work folder containing separate project folders and a central AGENTS.md file. Define how prompts should be routed so the same workspace can be used across compatible AI applications.
4. Use Neon as the starting model if following the presenter’s workflow. Delegate simple, low-risk tasks to Hydrogen, and independently verify high-stakes outputs rather than relying on the presenter’s model comparison alone.
5. Begin ambiguous requests with /grill-me. Add a question limit when speed matters, and request a plan before execution when mistakes would be costly.
6. Use /btw when you need to check a detail during an active task without stopping it or contaminating its main context.
7. Review both Google My Activity and Antigravity telemetry controls before using private material.
8. Audit the harness periodically: missing plugins, permission friction, and inconsistent features can justify moving a task to another application even when you prefer Gemini’s model output.

## Training Exercise

1. Choose a realistic open-ended task, such as drafting a performance review or preparing a quarterly report.
2. List the files, accounts, and external tools the task requires. Check whether your chosen harness can actually reach each one.
3. Create a master workspace with two sample project folders and an AGENTS.md file that explains which folder should handle each kind of request.
4. Start the task with /grill-me and limit the interview to three questions. Answer them, then ask for a plan without execution.
5. Review the plan for assumptions, missing data, and incorrect file choices. Revise it before allowing execution.
6. While the task runs, use /btw to ask which source file it is using. Confirm that the main task continues without adding the side exchange to its primary thread.
7. Repeat one small portion in another harness using the same model, if available. Compare tool access, interruptions, context handling, and output quality—not just prose quality.
8. Record which model-and-harness combination you would use next time and the concrete reason for that choice.

## Test Yourself

<details><summary>Why can the same underlying Gemini model give different results across applications?</summary>

Each application supplies a different harness: its tools, plugins, thinking controls, permissions, interface, and context management. The presenter argues that these surrounding capabilities materially affect what the model can accomplish.

</details>

<details><summary>When should you invoke /grill-me instead of immediately assigning a task?</summary>

Use it for large, consequential, or open-ended tasks where unresolved decisions might otherwise be filled with AI assumptions. You can limit the interview to a fixed number of questions or pair it with planning so you can review the proposed approach first.

</details>

<details><summary>Why does the presenter stop short of making Antigravity his primary AI application?</summary>

He reports inconsistent features across Google’s apps, disruptive interface behavior, repeated permission prompts, and substantially fewer plugins than ChatGPT or Claude. These harness limitations outweigh the advantages of the Neon model for parts of his workflow.

</details>

## Further Reading

- [Presenter’s Google Gemini and Antigravity guide](https://www.jeffsu.org/google-gemini-antigravity-guide/?utm_source=youtube&utm_medium=video&utm_campaign=v216)
- [Google Antigravity download](https://antigravity.google/download)
- [Gemini privacy settings](https://myactivity.google.com/product/gemini)
- [The Cowork Academy](https://coworkacademy.ai/?utm_source=youtube&utm_medium=video&utm_campaign=v216)
