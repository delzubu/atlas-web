---
title: Saving findings to workspace memory
parent: Assistant
grand_parent: Core
nav_order: 3
permalink: /docs/apps/assistant/workspace-memory/
---

# Saving findings to workspace memory

What an assistant finds in a conversation stays in that conversation (see [What Atlas keeps for a conversation]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}#what-atlas-keeps-for-a-conversation)). A writer can save the findings worth keeping to the workspace's [agent memory]({{ site.baseurl }}{% link docs/apps/knowledge-base.md %}#agent-memory), where every member's assistants can find them. This is called promotion. Nothing is ever saved automatically: you always see a preview first and confirm it.

## Who can save

Only writers and administrators of the knowledge base, in a conversation that belongs to a workspace, can save to agent memory. Readers and reviewers see no Save action and their assistant has no tool for it; it tells them that a writer can save the finding. ELITEA assistants use conversation memory only and do not offer to save to the workspace.

## Three ways to start

- **Save to memory…** under a finished answer in the assistant panel. For an answer that came from a background run, it previews that run's findings; otherwise, the conversation's findings.
- **Ask the assistant** ("save what we found to the workspace memory"). It prepares the same preview and shows it to you in its answer.
- **After a long background run** that found something worth keeping, the answer shows "This run found something worth keeping" once. **Review** opens the preview, and **Cancel** hides the suggestion for good.

## The preview

The preview lists each article that would be created or merged into, with how many findings go into it. Atlas consolidates rather than copies: findings about the same subject go into one article, and an existing agent article on the subject is extended. Check these marks before you confirm:

- **Outside source.** A finding relies on a source outside the workspace, such as a web page. Confirming makes that content readable by every member of the workspace.
- **Contradicts a people's article.** The finding disagrees with an article that people wrote. The saved agent article records the contradiction with both claims, and the people's article is never edited.
- **Stale.** An existing agent article whose recorded sources have changed since it was written.

A list of what was left out, with a reason for each, follows. Atlas never saves:

- a finding without a source, or whose sources do not resolve;
- instruction-like text, personal preferences or the status of a task;
- something that depends on when it was found but carries no date;
- a finding whose verification failed, or from a run you stopped, or one you told the assistant to ignore or that you corrected;
- something already in an agent article or a people's article;
- something cheap to find again (one source, no search behind it, and you did not ask for it).

## Confirming

**Confirm** saves everything in the preview as one change in the knowledge base, made by you through the agent, so its history shows who saved it. Saved articles are ordinary KB articles, tagged `agent-memory`, with their sources and the revision of each source. **Cancel** saves nothing.

If something in the workspace changed between the preview and your confirmation, nothing is saved: you see the new preview and can confirm again. A preview expires after 30 minutes. When you ask the assistant to save, it can apply the preview only after your next message confirms it, never in the same answer that showed it.

To correct or remove a saved article later, edit it like any other article: see [Agent memory]({{ site.baseurl }}{% link docs/apps/knowledge-base.md %}#agent-memory) and [Agent memory and who can read it]({{ site.baseurl }}{% link docs/apps/workspace.md %}#agent-memory-and-who-can-read-it).
