---
title: "Model-Agnostic Agent Workflows Across Multiple Devices with T3 Code"
source: "https://www.youtube.com/watch?v=zTQ3ChkfFI8"
date: "2026-12-01"
tags: [ai-agents, developer-tools, model-agnostic, mcp, remote-execution]
source_type: "youtube"
source_fingerprint: "41e20754d8"
source_characters: 8490
channel: "Your Average Tech Bro"
published: "2026-11-30"
duration_seconds: 361
topics: [ai-agents, automation-workflows, mcp]
kind: "opinion"
depth: 2
actionability: 2
---

## TL;DR

> T3 Code’s environment MCP can let an agent launch work across linked devices while choosing different model providers. This creates a more portable workflow, although the presenter’s proposed T3-only “chief of staff” setup remains untested.

## Key Takeaways

1. Connect T3 Code’s environment MCP URL to a compatible agent app to launch tasks across linked, user-managed devices.
2. Separate the agent interface, execution environment, and model provider so one provider change does not require rebuilding the entire workflow.
3. Use one persistent agent thread as a coordinator that delegates work to connected environments; the presenter describes this as theoretically possible but says he has not tested it.
4. Claude Design does not necessarily require the Claude desktop app: the presenter reports that Claude Code inside T3 Code can create and iterate on the same kind of interactive artifact.
5. Keep specialized applications available when their capabilities have not been validated in T3 Code; the presenter still opens the ChatGPT Codex desktop app for computer use.
6. Treat model agnosticism as a spectrum: connecting T3 Code to Rockbot reduces model-provider dependence while retaining dependence on Rockbot as the orchestration interface.

## Key Moments

- [0:32](https://www.youtube.com/watch?v=zTQ3ChkfFI8&t=32s) — Learn how the environment MCP URL exposes linked T3 Code devices to another application.
- [1:02](https://www.youtube.com/watch?v=zTQ3ChkfFI8&t=62s) — See a Rockbot workflow that launches T3 Code tasks on multiple Macs and selects different models.
- [1:33](https://www.youtube.com/watch?v=zTQ3ChkfFI8&t=93s) — Understand why the presenter wants to avoid building an entire workflow around one model provider.
- [2:36](https://www.youtube.com/watch?v=zTQ3ChkfFI8&t=156s) — Explore the untested proposal to replace Rockbot with a persistent T3 Code coordinator thread.
- [3:38](https://www.youtube.com/watch?v=zTQ3ChkfFI8&t=218s) — See how owned machines and interchangeable providers could form a portable agent environment.
- [4:39](https://www.youtube.com/watch?v=zTQ3ChkfFI8&t=279s) — Learn why Claude Design can reportedly be used through Claude Code inside T3 Code.
- [5:10](https://www.youtube.com/watch?v=zTQ3ChkfFI8&t=310s) — Identify the remaining computer-use workflow that the presenter has not validated inside T3 Code.

## Overview

T3 Code is presented as a coordination layer for running AI-assisted work across multiple connected computers. Its environment MCP URL can be supplied to another compatible application, allowing that application to start T3 Code work streams on the user’s linked devices and select among available models.

The approach matters to developers and heavy agent users who want to avoid organizing their entire setup around one model vendor. The source is a personal workflow report rather than a benchmark or architectural audit, and some of its most ambitious ideas are explicitly theoretical.

## Key Concepts

- **Environment MCP**: The presenter describes each connected T3 Code environment as exposing an MCP URL. After authentication, a compatible application can use that connection to initiate tasks on devices linked through the environment.
- **Remote environments**: These are machines the user owns and manages, such as the presenter’s MacBook Pro and Mac minis. T3 Code reportedly allows tasks to be started locally or delegated to another linked environment.
- **Model agnosticism**: A model-agnostic workflow can change model providers without replacing its entire operating structure. The presenter values this because he expects the relative capabilities of Anthropic, OpenAI, Google, xAI, and other providers to change over time.
- **Orchestration lock-in**: Provider flexibility does not eliminate dependence on the coordinating application. The presenter acknowledges that his Rockbot-centered setup remains tied to Rockbot even though T3 Code lets him choose among models.
- **Persistent coordinator thread**: The presenter proposes keeping one T3 Code conversation as a chief-of-staff thread that delegates tasks to other environments. He clearly labels this as an untested theory rather than a working configuration.
- **Claude Design through artifacts**: The presenter corrects his earlier belief that Claude Design requires the Claude desktop app. He reports that Claude Code within T3 Code can create and iterate on the relevant artifact, producing a similar workflow.
- **Capability-specific fallback**: A consolidated tool may not yet cover every workflow with proven quality. The presenter continues using the ChatGPT Codex desktop app for computer use because he prefers its implementation and has not tested that capability inside T3 Code.

## How It Works

1. Connect the computers you own and manage as T3 Code environments.
2. Select the relevant environment and copy its MCP URL.
3. Add that MCP endpoint to a compatible agent application and complete authentication.
4. Ask the coordinating agent to launch a T3 Code task on a selected linked device.
5. Choose the model provider suited to that task rather than binding the whole workflow to one provider.
6. Optionally maintain a persistent coordinator thread that delegates work across environments; this replacement for a dedicated personal-agent app is proposed but not demonstrated in the source.
7. Retain specialized fallback applications for capabilities—such as computer use—that you have not verified inside the consolidated setup.

## Training Exercise

1. Inventory two user-managed machines or environments and write down which tasks should run on each.
2. Connect them to T3 Code and locate the environment MCP URL without publishing or sharing the credential.
3. Configure the MCP endpoint in a compatible agent client and authenticate it.
4. Launch one small, reversible task on the first environment, such as inspecting a test repository.
5. Launch a second task on the other environment and confirm that the intended machine performed it.
6. Repeat one task with a different supported model provider and note what changed versus what remained portable.
7. Test one specialized capability you care about, such as artifact iteration or computer use. Record whether it works before retiring the dedicated application you currently trust.
8. Document remaining dependencies under three headings: orchestration client, execution environment, and model provider.

## Test Yourself

<details><summary>How does the environment MCP make an agent workflow more model-agnostic?</summary>

It separates orchestration and remote execution from a single model provider. A compatible client can initiate T3 Code tasks across linked environments while the user selects whichever supported model is appropriate.

</details>

<details><summary>Why is the presenter’s Rockbot integration not fully model-agnostic?</summary>

It offers flexibility among model providers through T3 Code, but Rockbot remains the central interface and coordinator. The workflow therefore reduces one form of lock-in while preserving another.

</details>

<details><summary>Which parts of the proposed consolidated workflow are demonstrated, and which remain speculative?</summary>

The presenter reports using Rockbot with T3 Code’s MCP to run tasks across linked Macs. Using a persistent T3 Code thread as a complete Rockbot replacement—and running computer use through Codex CLI inside T3 Code—are presented as possibilities that he has not tested.

</details>
