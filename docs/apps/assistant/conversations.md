---
title: Conversations and background runs
parent: Assistant
grand_parent: Core
nav_order: 1
permalink: /docs/apps/assistant/conversations/
---

# Conversations and background runs

Ask an assistant for something that takes a while, close its window and carry on. Each conversation has its own window and keeps running in the background. Atlas tells you when it finishes, and asks you in a message if it needs a decision.

## Windows

Select the tab at the edge of the page or press **Ctrl+.** (**⌘+.** on macOS) to open your latest conversation in the current workspace. Press the same keys or **Esc** to close the window in front. Drag a window by its title bar and resize it by its corner.

Each conversation has its own window, and several can run at once. Start one, close its window and start another while the first works. When a closed conversation finishes, Atlas shows a message with **View** to open it again, or **Undo** where the app can reverse its changes.

**Dock to the right edge** puts a window in a column that the page makes room for. Drag its left edge to widen it. Several docked windows become tabs of that column, and **Float this window** takes one out again. On a small screen one window is shown at a time.

Hover over the tab to see one button per assistant you can use and, last, **Conversations and background runs** with the number that are running. Drag the tab along the edge, or to the other edge, to move it. **Hide agent button** in the command palette hides it, and **Ctrl+.** still works.

## Conversations belong to workspaces

Each workspace has its own conversations. When you move to another workspace its windows step aside and come back when you return, while the runs go on. The conversation you start outside a workspace, for example on Atlas home, stays open everywhere. Another workspace’s conversations are listed, but you open them from that workspace.

In ELITEA the conversation is named after the workspace, such as **Atlas conversation: acme**, so you can find it there.

## The list

Open **Conversations and background runs** from the tab, or from the command palette. The list shows:

- **Runs**: every conversation that is still working, in any workspace, with how long it has run or **Needs you**, and **Stop**. Below them are the runs of [workspace actions]({{ site.baseurl }}{% link docs/apps/workspace/actions.md %}), newest first. Each shows how it is going or how it ended, who or what ran it (an assistant, an Atlas tool or an n8n workflow), a short result, its conversation and result to open, **Stop** while it runs and **Run again** after a failure. The menu by the heading shows this workspace’s runs or all of them.
- **In this workspace** (or **General** outside one): its conversations, newest first. Select one to open it.
- **Earlier**: conversations from before workspaces were kept apart.

**New conversation** is at the top. Runs are kept for 30 days, up to your newest 200.

A run that could not start is listed as not started, with the reason and one button: **Allow and run** when the assistant has not yet been allowed to use your Atlas apps, **Connect** when your agent session is not connected, **Run with assistant** when a tool or workflow is not available here, or **Try again**. **×** removes the entry.

## The run card

When an agent that reports back (an n8n assistant on agent contract version 2) works on your request, its turn shows a card:

- the run’s state as a mark and a word (**Waiting**, **Running**, **Needs you**, **Done**, **Failed**, **Stopped** or **Expired**) and how long it has run;
- a **status line** with what the agent is doing now, which the agent replaces as it goes;
- **Run log**, which you open to read what the agent reported along the way, oldest first, as plain text. It loads when you open it and follows the run while it works;
- **Stop**, which reads **Stopping…** until Atlas has answered.

After the run ends the card stays under your message with one sentence: how long it took, that you stopped it, or why it failed. The agent’s answer is the reply in the thread, shown once, and the log stays on the card. In **Runs**, such a run shows its status line, and a tool or workflow run opens as a card when you select its name.

## Stop

**Stop** is always there, in the window and in the list. It ends the wait at once, whatever the agent is doing, and you can ask again straight away. Anything the agent already saved stays in the document’s history. For a tool or workflow run, Stop ends Atlas’s wait. A call already on its way is not called back, and what it changed stays.

For a version 2 agent the run ends as **Stopped** at once and the card says **Stopped by you**. The agent itself learns of it at its next report, within about two minutes, and then stops. The conversation’s session is kept, so your next request continues the conversation.

## When a run needs you

An agent may need permission to use a tool that is not an Atlas app, such as Jira, or it may ask a question.

- With the window open, it lists each tool with **Authorize** and **Skip**, and the question has its answer field in the window. **Authorize** opens a sign-in window, so allow popups for Atlas.
- With no window on screen, because you closed it or a workspace action started it, the same request appears as a message at the bottom of the page. It offers **Authorize** and **Skip** for a tool, and **Approve**, **Reject** and **Answer…** for a question. **Answer…** opens the conversation so you can type. The message goes once you decide, here or in the window.

Atlas apps need no such step once you have [allowed the assistant]({{ site.baseurl }}{% link docs/apps/assistant.md %}#allow-an-assistant-to-use-your-atlas-apps): it carries on by itself.

## If something fails

If a request could not be sent, or failed, use **Edit and retry** to put the text back. The message says what failed without repeating the vendor’s own text. A failed ELITEA run can also be opened there.
