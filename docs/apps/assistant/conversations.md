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

## What Atlas keeps for a conversation

When an agent that supports it finishes a run, Atlas keeps the run’s findings for the conversation: short summaries, with links to their sources and the revision of each source. In later turns of the same conversation the assistant can read them, so it does not repeat a search it has already done.

You never see this memory on screen. It belongs to one conversation and one person: it is not shared with your other conversations or with anyone else, and it is stored under your account in the Assistant’s own storage, never in your workspace files.

A finding is reused only while it is fresh. Its recorded source revisions must still match the sources, and it must be no older than the reuse age, 7 days by default (administrators can change it). Otherwise the assistant searches again.

### Saving, ignoring and forgetting findings

Every hosted assistant can use this memory: Claude, OpenAI and n8n assistants always, and an ELITEA assistant when your administrators turn on its **Conversation memory** option. ELITEA assistants use conversation memory only: they do not use the workspace's agent memory and do not offer to save to it. Agents connected to Atlas from outside, such as Claude Code with the Atlas plugin, do not get these tools; they keep their own session memory.

- **Save.** Ask the assistant to remember something ("keep this for later"), and it saves it as a finding with its sources. It also saves on its own a finding that took real work to establish. A finding needs at least one source.
- **Reuse.** In later turns it checks its memory before searching again, and reuses only fresh findings, as above.
- **Ignore.** Tell it to ignore a finding, and it stops using it in this conversation. The finding stays recorded, marked as ignored.
- **Override.** Tell it a finding is wrong and what is right, and it keeps your correction instead.
- **Forget.** Tell it to forget a finding, and it is deleted from this conversation's memory.

The assistant ignores, overrides or forgets only when you ask. These act on this conversation only: articles already saved to the workspace's agent memory are not changed. To save findings for every member's assistants, see [Saving findings to workspace memory]({{ site.baseurl }}{% link docs/apps/assistant/workspace-memory.md %}).

| What is kept | Who sees it | How long |
|---|---|---|
| The conversation and its messages | You | Until you delete it, or until it expires if your administrators set an inactivity period |
| Findings of its runs | The assistant, in this conversation only | As long as the conversation |
| An agent’s working data for a run | Nobody on screen | 7 days after the run ends by default |

## Deleting a conversation

Select the bin on a conversation in the list. It asks you to confirm: **Delete this conversation? Its messages and what the assistant kept for it are removed.** Deleting removes the conversation with its history, its findings and the data of its runs. A run that is still working or waiting is stopped first, and it says so in the confirmation. Deleting cannot be undone. Files an agent wrote into a workspace stay, because they are yours.

Atlas does not delete what a model provider may hold on its own side, for example an ELITEA conversation or the responses OpenAI stores. The n8n runner removes its own working files itself (see [what the runner keeps]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %})).

### Conversations that are not used

If your administrators set an inactivity period, a conversation nobody has used for that long is deleted the same way. This is off unless an administrator turns it on. A conversation with a run that is still working or waiting for an answer is not removed.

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

## When an agent searches several sources at once

A Claude Code assistant that your administrator has allowed to use helpers can work on several sources in parallel, for example one knowledge base each. The run card then shows:

- a line when a source starts (**Started: Research KB**) and when it ends (**Finished: Research KB**, or **Failed: …**), each linking to the source when it has an address;
- a status line that counts them: **3 sources running**, then **3 of 3 sources done**.

Stop works as always: it ends the whole run, and the helpers with it. Helpers read the sources they are given and nothing else; they cannot change your data or ask you anything, only the main agent can. The administrator sets how many run at once.

## When the agent asks a question

A Claude Code assistant can stop and ask you what you want when it cannot go on without knowing, for example whether a research question is about a state’s internal economy or its trade abroad. It asks rarely: usually it states an assumption, carries on and says so in the run.

- The question appears as a **card** in the conversation, with a choice for each suggested answer, **Something else** for your own words, and the agent’s suggestion marked. If several sources ask at once you get one card with a part for each, and **Send answer** answers them all.
- You can also just type in the message box. While a card is open, what you type is your answer.
- The agent waits for about three minutes for a quick answer. After that it stops, the run is marked **Waiting for your answer**, and nothing is running or costing anything. Answer whenever you like: the agent continues from where it was, and the work it had finished is not done again. If the work was split among several sources, only the one that asked waits.
- The question and your answer stay in the conversation history.
- If you leave it, the question **expires** after the time your administrator set (three days unless changed). The run then ends as **Expired**, and what the agent had found so far is kept in the conversation.
- **Stop** ends a waiting run at once, and nothing continues.

An answer is information about what you want. The agent does not take it as a new instruction to change how it works.
