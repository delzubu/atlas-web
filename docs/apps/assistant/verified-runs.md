---
title: Verified agent runs
parent: Assistant
grand_parent: Core
nav_order: 3
permalink: /docs/apps/assistant/verified-runs/
---

# Verified agent runs

Most requests get a single pass: the assistant answers, and that is the answer. An n8n assistant on agent contract version 2 can also work in a loop for a request that needs more care. It writes down what it will do and how the result will be judged, does the work, and has the result checked in a separate step before you see it. This page explains when that happens, what you see, the limits that bound it, and how administrators set up such an assistant.

## When an assistant loops

A single pass is the default. The assistant starts a loop only in two cases:

- **Plan, act, verify**, for durable or shared output: writing to a knowledge base, a plan or a model. The agent plans the work, carries it out in your apps, and a separate step checks the result.
- **Search, consolidate, verify, report**, for a question that spans more than one source or index. Each source is searched, in parallel where your administrator allows [helpers]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}#when-an-agent-searches-several-sources-at-once). The findings are merged into one report, which is checked and then written up for you. The agent looks at what the workspace's [agent memory]({{ site.baseurl }}{% link docs/apps/knowledge-base.md %}#agent-memory) and this conversation already know before searching anything outside.

The agent decides before it writes anything, and it never switches to a loop halfway through an answer. Your words win over its choice: "no loop" or "just answer" gets a single pass, and "verify this" or "check this" gets a loop. You need no special syntax.

Only version 2 agents loop. Version 1 agents, ELITEA, Claude and OpenAI assistants always answer in a single pass (see [Version 2 agents and the older version 1]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %}#version-2-agents-and-the-older-version-1)).

An assistant's label is free text. A name such as "Verified research" means only that its workflow checks its result. Atlas shows no badge for it and gives it no approval.

## What you see

While it works, the run card shows one **status line** with what the agent is doing now: planning, working, checking, writing the report. A retry after a failed check changes that line and nothing else. Nothing but the final answer is added to the conversation.

The answer is the report. It starts with the verdict and the decisions the agent took, then the findings. Every claim names at least one source as an `atlas://` link, with the revision it read. Contradicting sources are shown side by side, not settled. The report also lists what could not be verified and what the budget cut.

**Run details**, collapsed on the run card, shows:

- the brief: the goal, the scope, the acceptance criteria, the budget and the open points the agent assumed;
- why the agent chose to loop;
- each verification pass and what failed in it;
- the hand-offs between steps, and whether each step ran in its own context;
- anything the budget cut.

A single pass has no run details.

## When the agent asks first

Usually a loop starts without a question. The agent asks you first only in two cases:

- the request leaves something open that the agent cannot settle by reading;
- the plan is bigger than the budget: it would take more than half the run's time, or more helpers than allowed.

The question lists the criteria the result will be judged by and, for a plan over budget, what will be cut. You choose:

- **Start as briefed**, the default;
- **Single pass instead**;
- **Cancel**, which ends the run with nothing done.

An unanswered question expires and nothing is done. See [When the agent asks a question]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}#when-the-agent-asks-a-question).

## How the result is checked

The check runs in a fresh context. It sees only the brief, the criteria and the result, never the agent's reasoning or the working notes behind it. It uses read-only tools and changes nothing.

A criterion is decided in one of two ways:

- **by code:** a deterministic check, such as whether a cited link still resolves and still contains its quote;
- **by judgement:** the checking step reads the result.

A failing code check cannot be overruled by the judgement. The reference workflow writes criteria for judgement only. A code check it cannot run is recorded as skipped: it counts neither for nor against the result, and the report says that some checks were skipped.

If the check fails, the work goes back for another pass with the failed criteria named.

## The budget and the limits

Three settings of the assistant are the whole budget of a run. Administrators set them in Identity, under **More settings** (see the Assistants page of the administration help):

| Setting | Default | What it bounds |
|---|---|---|
| Maximum verify iterations | 3 (1 to 10) | how many times a failed check may send the work back |
| Subagents at once | 3 | how many helpers search at the same time |
| Maximum run duration | 4 hours (up to 8) | the active time of the run; time spent waiting for your answer is not counted |

The budget is a hard cap. A run that reaches it ends as **Failed** in one of two ways, and both keep what was produced:

- **Verification still failed** after the last allowed pass. The card says how many passes ran and the last verdict.
- **The run reached its maximum duration.**

In both cases the reply is a **Partial result**: what was produced, what was not done, and what the budget cut. Anything the agent already wrote to your apps stays, with its history.

## Setting up a looping assistant

An administrator connects an n8n workflow that implements the loop as an assistant on agent contract version 2 (see [Settings for administrators]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %}#settings-for-administrators)). The reference workflows, **Verified agent** for the loop and **Atlas agent** for a single pass, are described in the [workflows README](https://github.com/delzubu/atlas-infra/tree/main/services/n8n/backup/workflows) of atlas-infra. Their Claude Code steps run on [your own login]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %}#create-your-claude-code-login).
