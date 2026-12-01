---
title: "Orchestrating Coding Agents Across Providers, Devices, and Machines with T3 Code"
source: "https://www.youtube.com/watch?v=366n1_4WQ9s"
date: "2026-12-01"
tags: [coding-agents, multi-agent-systems, developer-tools, remote-development, workflow-orchestration]
source_type: "youtube"
source_fingerprint: "767317e487"
source_characters: 27311
channel: "lustoykov"
published: "2026-11-27"
duration_seconds: 1351
topics: [ai-agents, coding-agents, automation-workflows]
kind: "tutorial"
depth: 2
actionability: 2
---

## TL;DR

> T3 Code centralizes multiple coding-agent providers, projects, browsers, mobile access, and remote machines in one workspace. Its main value is coordinated delegation across environments, although the demonstrated workflow still has confusing setup paths, stale state, and rough edges.

## Key Takeaways

1. Use a fast model as an orchestrator to delegate independent tasks to stronger worker models without blocking the main conversation.
2. Choose the activity view for processing a stream of threads across projects; enable the “boring sidebar” when stable project grouping matters more.
3. Link environments before asking an agent on one computer to start threads on another; reverse-direction delegation may require the separate “Link back” action.
4. Prefer a Tailscale connection when direct device access is desired; the presenter says T3 Connect routes traffic through a third-party relay.
5. Treat threads as an operational queue: settle completed work, snooze deferred work, and configure pull-request merges to settle related threads automatically.
6. Verify environment and model selections when delegating—the demonstration launched an unexpected default model because the requested agent type was not specified.
7. The presenter reports using 23 billion tokens over 30 days, illustrating why a unified provider, token, limit, and cost view can matter for heavy multi-agent use.

## Key Moments

- [0:36](https://www.youtube.com/watch?v=366n1_4WQ9s&t=36s) — See how providers, projects, usage, and linked computers fit into one workspace.
- [4:45](https://www.youtube.com/watch?v=366n1_4WQ9s&t=285s) — Watch one orchestrator create and link worker threads using Claude and Gemini models.
- [5:51](https://www.youtube.com/watch?v=366n1_4WQ9s&t=351s) — Learn when to settle, snooze, or restore threads and how the activity view differs from project grouping.
- [10:34](https://www.youtube.com/watch?v=366n1_4WQ9s&t=634s) — Pair an iPhone directly through Tailscale and a QR-code authorization flow.
- [13:04](https://www.youtube.com/watch?v=366n1_4WQ9s&t=784s) — Observe a merged pull request automatically settling its worker and parent threads.
- [16:07](https://www.youtube.com/watch?v=366n1_4WQ9s&t=967s) — Delegate architecture and bug investigations from a MacBook Pro to agents running on a Mac mini.
- [18:47](https://www.youtube.com/watch?v=366n1_4WQ9s&t=1127s) — Enable reverse delegation and discover load balancing based on available CPU and memory.
- [20:04](https://www.youtube.com/watch?v=366n1_4WQ9s&t=1204s) — Share control of a browser running on a remote machine between the user and an agent.

## Overview

T3 Code is presented as a control plane for running coding agents from multiple providers inside shared projects and threads. The demonstrated workspace combines local repositories, GitHub items, terminals, browsers, device simulators, a mobile client, and multiple Macs.

The approach is most relevant to developers running several agents concurrently or distributing work across machines. The review finds the integration unusually capable while also documenting confusing settings, stale environments and servers, unexpected defaults, project reordering, and telemetry concerns.

## Key Concepts

- **Orchestrator and worker agents**: A responsive model can remain in the main thread while creating specialized worker threads on other providers. In the demonstration, the orchestrator asks Claude- and Gemini-based workers to produce separate website redesigns and links their threads for navigation.
- **Thread lifecycle**: Threads act as units of work rather than permanent chat records. Settling removes completed threads from the active view, snoozing postpones them, and either state can be reversed; pull-request merges can also trigger settlement automatically.
- **Activity view versus project view**: The activity view sorts recent work across projects and suits queue-like task processing. The optional “boring sidebar” groups threads by project, trading immediacy for a clearer structural overview.
- **Environments and directional links**: An environment represents a machine on which projects and agents can run. Adding a machine and linking it are distinct operations, and the demonstrated link initially permits delegation in only one direction until “Link back” is used.
- **Mobile and network access**: The mobile app can display threads and take control of an integrated browser. The presenter demonstrates direct access through Tailscale and contrasts it with T3 Connect, which he says uses a third-party relay.
- **Shared browser control**: An agent can operate a browser attached to a local or remote environment while the user observes it. The user can take control for manual interaction and release control when the agent needs to resume testing.
- **Integrated development surfaces**: Threads can expose linked GitHub issues and pull requests, files, terminals, local servers, browser panels, and iOS or Android simulators. Visual artifacts can also render inline or open in the integrated browser.
- **Operational visibility**: The usage interface aggregates limits, tokens, and estimated costs across supported providers and models. The presenter notes that Anti-Gravity usage was not fully displayed during the review, so aggregation may be incomplete.

## How It Works

1. Add each provider and choose favorite model-and-effort combinations for quicker selection.
2. Import a local repository as a project, or start a thread without a project for general questions.
3. Assign a fast model as the coordinating thread and ask it to create clearly specified worker threads.
4. Name the provider, model, effort, target machine, task, and expected deliverable in each delegation request.
5. Review linked worker threads through either the activity queue or project-grouped sidebar; settle or snooze them as appropriate.
6. Add remote computers as environments, enable linked environments, pair them, and use “Link back” if delegation must work both ways.
7. Connect mobile access through T3 Connect or direct network access such as the demonstrated Tailscale setup.
8. Inspect code, GitHub items, terminals, simulators, and browsers in the workspace, explicitly transferring browser control between human and agent when necessary.
9. Monitor provider limits, token consumption, and costs, while checking for missing provider data or stale environment state.

## Training Exercise

1. Import a small Git repository into T3 Code and enable the project-grouped sidebar.
2. Create one orchestrator thread and ask it to launch two workers: one to inspect architecture and one to identify likely bugs.
3. Explicitly state the provider, model, effort level, machine, permission expectations, and required output for each worker.
4. Follow the linked threads, snooze one, restore it, and settle the other to practice lifecycle management.
5. Open the project in the integrated browser and alternate control between yourself and an agent during a simple UI check.
6. If a second machine is available, clone the project there, link the environments in both directions, and repeat one worker task remotely.
7. Finish by checking the usage view and recording any unexpected model choice, stale server, missing metric, approval interruption, or confusing setting encountered.

## Test Yourself

<details><summary>When should you use the activity view instead of the project-grouped sidebar?</summary>

Use the activity view when rapidly processing incoming work across many projects, with settle and snooze acting like queue controls. Use the project-grouped sidebar when you need a stable overview of each project and its threads.

</details>

<details><summary>Why is adding a remote machine not sufficient for cross-machine delegation?</summary>

The demonstration first adds the Mac mini over SSH, but delegation remains blocked until “linked environments” is enabled and the machines are paired. Delegating in the reverse direction also requires linking back.

</details>

<details><summary>What safeguards should you apply before delegating several remote agent threads?</summary>

Confirm the target machine, provider, model, effort level, repository availability, and permission mode. The presenter’s unspecified worker type produced an unwanted default model, and remote workers paused for approval until their access was changed.

</details>

## Further Reading

- [T3 Code Review: Best Multi-Agent Workspace?](https://www.youtube.com/watch?v=366n1_4WQ9s)
