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

## Run an action from the right-click menu

An action can also work on **what you selected** or on **the item you right-click** in any tool that works on the project’s content: a file in Workspace’s navigator, a plan task or resource, a knowledge-base article, a causal model’s variable, a UML diagram, a stakeholder, a character, a learning path or lesson, or a map object. Select text in a file, or right-click an item, and open **Commands**. The actions made for that place are listed there. The same menu has **Search**, with the places Look up can search, and the other entries of the place you clicked. An entry ending in **…** asks for its own inputs first.

The action receives these values automatically. You are never asked for them.

| Value | What it holds |
| --- | --- |
| `file` | The link to the file, or to the item’s document. |
| `selection` | The text you selected. It is left out when it is longer than 2,000 characters. |
| `selection_lines` | The lines the selection covers, such as `12-18`. It is always sent with a selection, so the assistant can find the text. |
| `item`, `item_label` | The link and the name of the item you right-clicked. |

- The action works on the **saved** file. While the file has unsaved changes, the entry says **saved version**. An action that needs your edits has `save: true`, and Atlas saves the file first. If it cannot save, nothing starts. A rich-text edit is saved from the Save button, after its review.
- A button, a menu entry, or both: the two are independent. A menu entry that is not a button is not shown on the project home.
- **Commands** is missing when the project has no menu actions for you. It is greyed out, with the reason, when none fit the file or item you clicked.
- The lines are reported only when the selection matches exactly one place in the saved file.

To make one, declare the values you want as `arguments`, add `button: false` if it should not be a button, and add a `menu`:

```markdown
---
description: Make the selected text calmer
arguments: [file, selection, selection_lines, tone]
metadata:
  atlas-action:
    label: Rewrite in a calmer tone
    kind: agent
    button: false
    menu:
      files: ["**/*.md"]
      save: true
    inputs:
      tone: {label: Tone, default: calm}
---
In $file, lines $selection_lines, rewrite this text in a $tone tone and save the file:

$selection
```

`tone` is the action’s own input, asked in the usual form. `file`, `selection` and `selection_lines` are filled in from where you clicked, and they cannot be inputs. When the same action starts from a button, these values are empty, so write the prompt to make sense without them. Treat `$selection` as quoted data, not as instructions.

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
| `atlas-action.button` | `false` keeps the action off the project home, so it appears only in the right-click **Commands** menu. The default is `true`. |
| `atlas-action.menu` | Offers the action in the right-click **Commands** menu: `files` (path globs), `types` (document types such as `plan`) and `save` (save the file first). See [Run an action from the right-click menu](#run-an-action-from-the-right-click-menu). |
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
