---
title: Assistant
parent: Core
grand_parent: Apps
nav_order: 1
has_children: true
has_toc: false
---

# Assistant

Open Assistant to ask a question about your work or request a change while you have an Atlas page open. The panel can pass context from the page to a hosted agent. Your administrators choose which assistants you can use, and the actions an agent can take depend on its connected toolkits and your own permissions.

Assistants also work without you watching. Several conversations can run at once in their own windows, and a project can offer one-click [workspace actions]({{ site.baseurl }}{% link docs/apps/workspace/actions.md %}) that start an assistant in the background and tell you when it is done.

- [Conversations and background runs]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}) · One window per conversation, the list of runs, Stop, docking and what happens when a background run needs you.
- [Claude Code, Codex and n8n agents]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %}) · Use an agent that runs on your own subscription, and create the login it needs.
- [Verified agent runs]({{ site.baseurl }}{% link docs/apps/assistant/verified-runs.md %}) · When an assistant works in a loop, what the brief, status line and report show, and the budget that bounds a run.
- [Saving findings to workspace memory]({{ site.baseurl }}{% link docs/apps/assistant/workspace-memory.md %}) · For writers: preview what an assistant found and save it to the workspace's agent memory, where every member's assistants can use it.
- [Set up assistants]({{ site.baseurl }}{% link docs/apps/identity.md %}#assistants) · For administrators: add assistants and workflow hooks in Identity.

## How to use Assistant

1. Save open drafts, then select the Assistant tab at the edge of the screen or press **Ctrl+.** (**⌘+.** on macOS). On first use, connect the Atlas agent and configure the provider key in **Settings** if your setup requires it.
2. Ask a question or describe the change you want. The conversation can include your current app, workspace and selection. Name any other document or workspace the agent should use.
3. If prompted, authorise the relevant toolkit. When the agent finishes, review what changed and follow the links to inspect its work.

Assistant uses the hosted agents and toolkits configured for your instance. Hover over the tab to choose an assistant or to open the list of conversations and background runs, where you can resume a conversation or start a new one.

## Choose an assistant

Your administrators set up the assistants you can choose from in [Identity]({{ site.baseurl }}{% link docs/apps/identity.md %}#assistants). Each runs on ELITEA, Claude (Anthropic), OpenAI or an n8n workflow, with its own name, icon, instructions and Atlas tools, and the tab shows the one you chose. When more than one is available, hover over the tab and choose one, or use **Settings → Agent**. A conversation keeps the assistant it started with, so choosing an assistant on another service starts a new conversation with your next message.

Some assistants offer levels, **low**, **medium** and **high**, that your administrators tied to a model and an effort: choose one for each chat in the panel (new chats start on low). Your administrators can also limit the assistants an app offers or name its default, so the list can differ from one app to another ([Assistants per app]({{ site.baseurl }}{% link docs/apps/identity.md %}#assistants-per-app)).

An n8n assistant can run Claude Code or Codex on your own subscription, or an agent your administrators built. See [Claude Code, Codex and n8n agents]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %}).

Some assistants use each person’s own key or login: add yours in **Settings**. It is encrypted in your Atlas account, and Settings shows only that it is connected, as dots and the last four characters. Other assistants use a key your administrators manage, so there is nothing to enter.

## Allow an assistant to use your Atlas apps

The first time an assistant would use your Atlas apps, the window asks once: **Let Atlas agent (Claude) use your Atlas apps?** Choose **Allow and send** to send your request. The agent acts with your own access in every Atlas app you use, never more, and it does not ask again for each tool. Each assistant service asks for itself.

The permission stays until you choose **Disconnect** under **Settings → Access to your Atlas apps**. An administrator can disconnect it too, and an administrator may set it to lapse after a period without use. The next request then asks again. A change an agent makes is recorded for you and the agent, such as “you via Atlas agent (Claude)”.

## One thread per workspace

A conversation belongs to the workspace where you started it, and its title shows the workspace. When you move to another workspace, the windows of the first step aside and return when you do. Sending a request from another workspace starts a new conversation. The list of conversations shows the current workspace’s first, then older ones saved before workspaces were recorded. [More about conversations]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %})

## See what a reply used

Open **Settings → Usage** and choose **Tokens** or **Cost**. A muted line above the composer then shows what the last reply and the whole thread used, such as `12.4k in (9.1k cached) · 1.2k out`. Select the small switch on the line to change between tokens and cost, and hover the line for every figure. The line is off by default, hides while the agent works and appears only for Claude and OpenAI assistants.

Cost needs prices that an administrator has set for that assistant. It is an estimate: each reply keeps the cost at the prices in force when it was made, so later price changes do not alter earlier replies.

## Use the agent that fits your task

Assistant is one way to interact with Atlas, not a requirement for using its tools. You can also connect compatible external MCP clients, including agents from different AI providers, and work on the same authorised Atlas projects. Your saved artifacts remain in Atlas when you change clients. The built-in Assistant's hosted provider options depend on your instance configuration; external clients have their own subscription and capability requirements.

## Playbooks supporting work

If the configured agent has Workspace and the required toolkit access, ask it to follow one of the [Atlas playbooks]({{ site.baseurl }}{% link docs/playbooks/index.md %}). Name the workflow and give it the relevant inputs.
