---
title: "Assistants that keep working while you do"
parent: Articles
nav_order: 12
description: "Atlas Core 1.6.0 lets assistants run in the background, turns repeated prompts into project buttons and adds Claude Code, Codex and n8n workflows to the choice of agents."
---

# Assistants that keep working while you do

*15 December 2026 · Atlas Core 1.6.0*

The first version of the Assistant panel worked like a chat window: you asked, you watched and you replied. That is a good way to explore a problem. It is a poor way to get through a pile of work you already understand.

Most projects contain tasks like that. The weekly status note, the check that every article has a date, the reindex that has to happen after sources change. You know what you want, and you would rather not sit and supervise it. Core 1.5 and 1.6 change the Assistant to suit that kind of work, and widen the choice of who does it.

## Conversations that run on their own

Each conversation now has its own window, and you can have several at once. Start a long request, close the window and start another, or move to a different project. The first run carries on. When it ends, Atlas tells you, and **View** takes you back to what it did. Conversations belong to the workspace where they began, so a project’s threads wait for you when you return.

A run that needs you does not stall silently. If it needs permission to use a tool outside Atlas or has a question, a message appears at the bottom of the page with **Authorize**, **Approve**, **Reject** or **Answer…**. You answer and it continues. A new **Conversations and background runs** list shows everything that is working, across workspaces, with **Stop** beside each run.

## Saved work becomes a button

The change I find most interesting is smaller to look at. A project can now carry **actions**: Markdown files in its hidden `.prompts/` folder that appear as buttons on the project home.

In the local-history exhibition we used for the co-creating articles, you could save a file called `weekly-note.md`. It says to write a progress note into `notes/`, using the plan, the changes since a given date and the open comments. Its front matter gives the button a label and asks for two inputs, a start date and an end date. Next Friday there is a **Generate weekly note** button. You click it, fill in the dates and go back to the catalogue text. A message tells you when the note is in the project.

The file is an ordinary Claude Code command file, so the prompt you refine in Atlas can be copied into `.claude/commands/` and used in Claude Code as well. There is no new format to learn, and the prompt lives with the project, where it can be edited, reviewed and shared like any other file. A project created from a template can start with a set of them.

Because a button is just a saved request, it inherits the properties of the assistant you choose. A caret beside it lets you run the same action with a different assistant, which is a quick way to compare how two of them handle the same instructions. Every run is recorded with who or what started it, how it ended and a short result. A failed run can be run again with the same values.

## Three ways to do the work

An action does not have to be a prompt for an assistant:

- An **assistant** action sends its instructions to a conversation, which suits judgement work such as drafting, reviewing and summarising.
- A **tool** action calls one Atlas tool as you. Reindexing a knowledge base needs no reasoning, so it should not cost a model call.
- A **workflow** action calls an n8n workflow your administrators registered. This is the route to anything outside Atlas that you want to start from a project, as long as the workflow is trusted with your access to the Atlas apps it lists.

If a tool or workflow is not available on your instance, the button offers **Run with assistant**, and an assistant follows the same written instructions instead. You choose that explicitly. Atlas does not quietly substitute one kind of work for another.

## More choice of agent

The assistants themselves are easier to extend. Administrators already chose between ELITEA, Claude and OpenAI. Core 1.5.1 adds a fourth kind, an n8n agent. Atlas sends the request to an n8n workflow, and the workflow runs the agent. That agent can be Claude Code or Codex on your own subscription, or something your team built.

Along with the conversation, the workflow receives short-lived tokens for the Atlas apps the assistant may use. Atlas calls only its webhook and needs no n8n API key. That keeps a clear line between the product and the automation that you operate yourself.

Subscription-based agents are personal. You create the login on your own computer, and your plan’s terms apply to what the agent does with it. Administrators can limit these assistants to the roles they trust. They are new, so I would try one on a modest task before giving it important work.

## What stays the same

Handing work to an assistant does not widen what it can reach. An assistant acts with your own access and never more, and a change it makes appears in the history as made by you through that agent. An action can narrow the apps a workflow may use, never widen them, and Stop is always available.

Assistants are also not deterministic automation. A saved prompt gives you a repeatable request, not a guaranteed result. Review what a run produced, particularly the first few times, and refine the file when the output is not what you meant. That refinement is the point of keeping the prompt in the project.

## Where to go next

- Try a first action: [Workspace actions]({{ site.baseurl }}{% link docs/apps/workspace/actions.md %}) shows the file format and the buttons.
- See how windows, runs and requests for your attention behave in [Conversations and background runs]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}).
- Administrators can add the new assistants and workflow hooks in [Identity]({{ site.baseurl }}{% link docs/apps/identity.md %}#assistants). People can create their own logins in [Claude Code, Codex and n8n agents]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %}).
- If you keep refining prompts, [Make Atlas your own]({{ site.baseurl }}{% link docs/articles/make-atlas-your-own.md %}) covers templates and playbooks for the rest of your working method.
