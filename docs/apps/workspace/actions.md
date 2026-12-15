---
title: Workspace actions
parent: Workspace
grand_parent: Core
nav_order: 2
permalink: /docs/apps/workspace/actions/
---

# Workspace actions

An action is saved work that you start with one click: “Generate weekly report”, “Reindex the knowledge base”, “Sync the CRM”. It appears as a button under the project’s description. A click starts the run in the background, so you can carry on, start another or leave. Atlas tells you when the run ends.

An action is carried out by an assistant, by one Atlas tool, or by an n8n workflow your administrators registered.

## Run an action

1. Open the project home. The row of buttons under the description lists the actions you may run. The row is hidden when there are none.
2. Select a button. If the action needs inputs, a short form asks for them first. **Run** stays off until the required ones are filled in.
3. The button is free again at once, with a small dot while a run is going. When it ends, a message says so in whatever Atlas window you have open. **View** opens what it made, and **Show log** opens the list of runs.

| Part | What it does |
| --- | --- |
| **Button** | Starts the action. |
| **▾** (the caret) | **Run with** chooses another assistant, which becomes your default for this action. **Reset to action default** forgets your choice. **Copy prompt** copies the instructions. **Edit action** opens the file, for writers. |
| **More ▾** | Holds the actions beyond the fifth. |

Every run is listed under **Runs** in [Conversations and background runs]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %}), where you can stop it, open the assistant’s conversation or the result, and run a failed one again with the same values. If a run cannot start, a message and an entry in the list say why and offer one button to fix it.

## Kinds of action

| Kind | What runs | What it needs |
| --- | --- | --- |
| **Assistant** | The action’s instructions, as the first message of a new conversation with an assistant. The button has a caret to choose the assistant. | You have allowed that assistant to use your Atlas apps. |
| **Tool** | One Atlas tool, such as reindexing a knowledge base, called as you. It is a plain button with no assistant. | You have allowed the Atlas agent, and the app is on this instance. |
| **Workflow** | An n8n workflow that an administrator registered as a [workflow hook]({{ site.baseurl }}{% link docs/apps/identity.md %}#workflow-hooks). During the run it holds your access to the Atlas apps the hook lists. | The hook exists, and you have allowed it the first time. |

When a tool or workflow cannot run on this instance because it is not installed, the hook is not set up or the app is missing, the message offers **Run with assistant**. An assistant then follows the action’s written instructions instead. It is never automatic. A button ending in **(with assistant)** always runs that way here.

Stopping a tool or workflow run stops Atlas waiting for it. A call already on its way is not called back, and what it already changed stays.

## Create an action

An action is a Markdown file directly in the project’s `.prompts/` folder. It is hidden, so turn on **Show system files** in the navigator to see it. A file in `.prompts/` is an action only when its front matter sets a kind. Other files there are ordinary Claude Code commands and get no button. A `prompts/` folder at the top of a project is ordinary content, not actions.

```markdown
---
description: Write the weekly status report into reports/
arguments: [from, to]
metadata:
  atlas-action:
    label: Generate weekly report
    kind: agent
    inputs:
      from: {label: From, default: "last Monday"}
      to:   {label: To, required: true}
---
Write the status report for $from to $to into reports/. Use the plan and the changes since $from.
```

The file is a Claude Code command file. Copy it into `.claude/commands/` and it runs in Claude Code as `/<name>`, and Atlas keeps its own settings under `metadata.atlas-action`, which Claude Code ignores. The file name, without `.md`, is the action’s id. It may use lowercase letters, digits and hyphens.

| Setting | What it does |
| --- | --- |
| `description` | The button’s tooltip. |
| `arguments` | The names of the inputs, in order. `$name` in the text is replaced by the value, and `$ARGUMENTS` by all of them. |
| `atlas-action.label` | The button’s text. Without it, Atlas uses the file’s `title:`, then the file name. |
| `atlas-action.kind` | `agent` for an assistant, `tool` for one Atlas tool or `hook` for a workflow. Its presence makes the file an action. |
| `atlas-action.assistant` | The assistant that runs it by default. Without it, your own default assistant runs. |
| `atlas-action.result` | `background` (the default) opens no window. `window` opens the conversation when the run starts. |
| `atlas-action.inputs` | A label, a default and `required` for each input. Inputs are text of up to 2,000 characters. |
| `atlas-action.roles` | The lowest role that sees the button: `reader`, `reviewer`, `writer` or `admin`. The default is `writer`. |
| `atlas-action.tool` | For a tool action: the app, the tool’s name and its arguments. |
| `atlas-action.hook` | For a workflow action: the id of the hook your administrator registered. Never an address. |
| `atlas-action.toolkits` | For a workflow action: the Atlas apps the workflow may use in this run, narrowing the hook’s list. |

The body of the file is always a prompt an agent can carry out, whatever the kind. An assistant action sends it, and it is the fallback for a tool or workflow that cannot run here. A tool or workflow action with an empty body is invalid. A greyed-out button is an action whose file has a mistake, and its tooltip says what. Only people who can edit the project see those.

A project made from a [template]({{ site.baseurl }}{% link docs/playbooks/templates.md %}) gets the template’s `prompts/` folder as `.prompts/`.

### Writing a good action

- Say what the project is and where its facts live, so the assistant need not guess.
- Name the folders to read first and the ones to leave alone.
- Ask for results as files in the project, such as a note or a plan, not only as chat text, so they have a history.

## Agents and actions

A connected agent can read a project’s actions with the Workspace tools `list_actions` and `get_action`, which returns an action’s instructions with the values filled in. Starting a run stays something a person does with the button. An agent that wants the work done follows the instructions itself.

For the administrator’s side, see [workflow hooks]({{ site.baseurl }}{% link docs/apps/identity.md %}#workflow-hooks). The design is in the [workspace actions specification](https://github.com/delzubu/atlas-core/blob/core-v1.6.0/docs/specs/workspace-actions.md).
