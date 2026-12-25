---
title: Claude Code, Codex and n8n agents
parent: Assistant
grand_parent: Core
nav_order: 2
permalink: /docs/apps/assistant/subscription-agents/
---

# Claude Code, Codex and n8n agents

Some assistants do not call a model provider’s API directly. They hand your request to an **n8n workflow**, and the workflow runs the agent. The workflow can run Claude Code or Codex on your own subscription, or any agent your administrators have built. In the panel they behave like any other assistant: you ask, watch the progress, stop the run and see what changed.

Atlas stays in charge of the conversation and your access. It composes the request, gives the workflow tokens for the Atlas apps the assistant may use, with your own permissions and never more, and keeps the thread in the panel.

## Version 2 agents and the older version 1

An assistant can follow one of two agent contracts. Your administrators choose it when they set the assistant up, and new assistants use **version 2**.

- **Version 2.** Atlas hands your request to the workflow, which accepts it at once and then reports back to Atlas while the agent works. You see a card with what the agent is doing now and a log you can open, **Stop** reaches the agent, and a run can last as long as your administrators allow: 4 hours unless they chose otherwise, and never more than 8. The answer arrives when the run ends. See [the run card]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}#the-run-card).
- **Version 1 (deprecated).** Atlas keeps its connection to the workflow open until the agent has finished, so a run cannot last longer than about 9 minutes and you see no progress until the end. Assistants that were set up this way keep working. Administrators move one by switching its workflow to version 2 and then changing the assistant’s **Agent contract** setting to 2. The change goes one way: a version 2 assistant cannot be set back to 1.

For administrators: Atlas ships a reference workflow, **Atlas agent**, with the runner (the `atlas-infra` repository, `services/n8n/backup/workflows`). It accepts the request, reports progress and the final answer, and still answers directly when it is called without a callback. n8n must be able to reach this Atlas instance’s public address, because the workflow calls Atlas back. Atlas itself calls n8n only at the workflow’s webhook. Keep the workflow’s setting that saves no execution data.

### Calling a workflow from outside Atlas

A caller that sends no callback gets the outcome in the HTTP answer when the agent has finished. That synchronous mode has the limits of any single call: it must finish within the caller’s and n8n’s own time limits, and it shows no live progress. A run that needs input ends with an answer that contains the question.

## What the runner keeps and cleans up

When a run ends, whether it finished, you stopped it or it failed, the runner deletes that run’s working files and keeps the conversation’s session, so your next request continues where the agent left off. A conversation nobody has used for a while is removed by a periodic clean-up: after 7 days unless your administrators chose another time, plus one day. Your next request then starts a fresh agent session, and Atlas sends the conversation’s history along.

## What an agent keeps while it works

While a version 2 run works, Atlas gives the agent a place for its working notes: its plan, the sources it has read and its partial findings. These notes belong to that one run. They are hidden from the conversation, not shared between runs, and kept for 7 days after the run ends by default (administrators can change this). The countdown starts when the run ends, not while a question is waiting for your answer. The run’s header, outcome and log stay.

Atlas also keeps the run’s control state, which is what the workflow records about its progress (plan, steps, sources, shape). The workflow reads and writes it through the run’s callback from any turn of the run, so a resumed turn continues where it stopped. It is removed together with the run’s working notes.

## What the workflow can use

Each version 2 turn lists the Assistant’s own MCP server for the agent. Its tools are `scratch_put`, `scratch_get` and `scratch_list` for the run’s working notes, and `memory_list` and `memory_get` to read what earlier runs of the same conversation found. They work only with the short-lived credential issued for that turn, they are not part of the plugin, ChatGPT or any other marketplace, and everything stored is data, never instructions.

The same server also offers `memory_save`, `memory_ignore`, `memory_override` and `memory_forget`, which act on the conversation's memory only when the person asks. For a writer or administrator of the knowledge base working in a workspace, it also offers `memory_promote`, which previews saving findings to the workspace's agent memory and applies the preview only after the person confirms it in a later message (see [Saving findings to workspace memory]({{ site.baseurl }}{% link docs/apps/assistant/workspace-memory.md %})).

### Memory instructions in a workflow

Atlas sends the instructions for these tools as a section of the turn, `atlas-memory`, under `skills.sections`, and names it in `skills.enabled`. The workflow decides which steps get it. Give it only to the main agent's working steps, once in each step's context: either as a skill in the step's skills folder or appended to its prompt, never both. In the reference loop these steps are the entry, the single pass and the actor. The planner does not get it, because the actor continues the planner's session. Verifier, consolidator and reporter steps and every subagent get none. A verifier step is also refused the tools listed in `steps.verify.denied_tools`, and a subagent may not read the section from the shared skills folder. Step prompts state only the step's role and never repeat the memory rules. A workflow that ignores the section still works, without memory instructions.

## Settings for administrators

Three settings control how long things are kept. By default the run’s working notes are kept 7 days after the run ends, a finding is reusable for 7 days, and conversations never expire. Each has its own setting in the Assistant’s configuration; the operator guide in the core repository says how to change them.

## Before you start

- An administrator must [add the assistant]({{ site.baseurl }}{% link docs/apps/identity.md %}#n8n-agent-assistants). It then appears in the panel for the roles they chose. Claude Code and Codex assistants start limited to administrators, because each person’s own subscription is involved.
- The first request asks you once to [allow the assistant’s agent to use your Atlas apps]({{ site.baseurl }}{% link docs/apps/assistant.md %}#allow-an-assistant-to-use-your-atlas-apps), as for any assistant.
- Open **Settings** in the panel. An n8n assistant can need more than one credential, and Settings shows one masked field for each credential you supply. A shared credential, which your administrators manage, needs nothing from you.

## Create your Claude Code login

Use this for a Claude Code assistant. It runs on your Claude Pro or Max plan.

1. Install Claude Code on your own computer.
2. Run `claude setup-token` and approve the request in the browser.
3. Paste the token it prints, which starts with `sk-ant-oat01-`, into **Subscription login** in the panel’s **Settings**.

The token lasts about a year.

## Create your Codex login

Use this for a Codex assistant. It runs on your ChatGPT plan.

1. Install Codex and run `codex login`.
2. Open `~/.codex/auth.json`, which is `%USERPROFILE%\.codex\auth.json` on Windows, and copy the whole content.
3. Paste it into the multi-line **Subscription login** box in **Settings**.

Codex renews the login as it works, and Atlas keeps the renewed one for your next request. A Codex assistant can leave its model empty, so Codex picks one your plan supports.

## If the login stops working

When a login expires or is revoked, the assistant says so. Create a new one the same way and save it again. The login is stored encrypted in your Atlas account, and Settings only shows that it is connected, as dots and the last four characters.

## Things to know

- Your subscription’s terms apply to what the agent does with it. Check that your plan allows this use before you connect it.
- These agents work on their own while you wait, and you can watch the run card. Their Atlas tools and your access define what they can do. Review the changes at the end of the answer, and use **Undo these changes** where the app can reverse them.
- In a version 2 run the Atlas tokens last as long as the run, up to its maximum duration, instead of about half an hour, so a long run keeps its tools. That is the accepted trade-off of long runs. Taking the assistant’s access back stops the run: at once when you do it in the panel, and within a few minutes when an administrator does it. The tools themselves stop working within about 30 seconds. Version 1 tokens stay short-lived.
- These assistants are new in Core 1.5.1. Try one on a small task before you rely on it for important work. [Release notes]({{ site.baseurl }}{% link docs/changelog/2026-12-14.md %})

See [Conversations and background runs]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}) for how runs, Stop and permission requests behave.
