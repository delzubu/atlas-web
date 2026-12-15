---
title: Workspace commands
parent: Developers
nav_order: 7
---

# Write your own workspace commands
{: .no_toc }

A workspace command, also called a workspace *action*, is a button on a project's home page that starts a piece of work you
set up in advance. Examples are "Generate the weekly report", "Reindex the knowledge base" and "Sync the CRM". This page
explains how to write one from scratch: the file, every field it can contain, how inputs work, and what happens when someone
clicks the button. You need no earlier experience with Atlas.

{: .note }
> Workspace commands come after Atlas Core 1.5.2: an instance needs a newer Core to show them.

1. TOC
{:toc}

## The idea in one minute

- A command is **one Markdown file** in the workspace's hidden `.prompts/` folder.
- The file is an ordinary Claude Code command file (a custom slash command). Copied into
  `.claude/commands/`, it runs in Claude Code unchanged. Atlas reads a few extra settings from the file's frontmatter (the
  YAML block at the top) and ignores everything else.
- **The body is always a prompt an agent can follow.** That makes the command portable. Even a command that calls a tool or a
  workflow can be done by an assistant when that tool or workflow is not available.
- A click is **fire and forget**. The run starts, the page stays usable, and a notification says when the run has finished.
  Every run is listed under **Runs** in the assistant's conversation list.

## Your first command

1. Open the workspace in the Workspace app and turn on **Show system files** in the navigator, so the `.prompts/` folder is
   visible. If the folder does not exist yet, create it.
2. Create the file `.prompts/weekly-summary.md` with this text:

   ```markdown
   ---
   description: Summarise this week's changes into reports/weekly.md
   metadata:
     atlas-action:
       kind: agent
   ---
   Read the changes made in this workspace since last Monday and write a short summary of them into reports/weekly.md.
   ```

3. Open the project's home page. A **Weekly summary** button appears under the project description. Click it: your default
   assistant runs the prompt in the background, and you are told when it has finished.

The line that makes this file a command is `kind: agent` under `metadata.atlas-action`. **A file without a `kind` is not a
command:** it stays an ordinary Claude Code command file, and Atlas shows no button for it. This means you can keep your own
Claude Code commands in `.prompts/` without them all becoming buttons.

## Where commands live

| Place | Folder | Notes |
|---|---|---|
| A workspace | `.prompts/*.md` | Hidden from the file navigator by default; turn on **Show system files** to see it |
| A project template | `prompts/*.md` | Visible in the template. Making a workspace from the template copies it to `.prompts/` |

- Only Markdown files **directly** in `.prompts/` are read. Sub-folders are not.
- A folder called `prompts/` (without the dot) inside a workspace is ordinary content, never commands.
- The **file name is the command's id**: `weekly-summary.md` has the id `weekly-summary`. Use lower-case letters, digits and
  hyphens, starting with a letter or digit. Any other name shows as a broken command.
- Buttons are shown in file name order. After five, the rest are under **More ▾**.

## The file

```markdown
---
description: Write the weekly status report into reports/
argument-hint: "[from] [to]"
arguments: [from, to]
metadata:
  atlas-action:
    label: Generate weekly report
    kind: agent
    assistant: claude-main
    result: background
    roles: writer
    inputs:
      from: {label: From, default: "last Monday"}
      to:   {label: To, required: true}
---
Write the status report for $from to $to into reports/. Use the plan and the changes since $from.
```

The frontmatter has two parts:

- **Claude Code's own keys** at the top level (`description`, `argument-hint`, `arguments`). Atlas uses them too.
- **Atlas's keys** under `metadata.atlas-action`. Claude Code ignores this block.

**Unknown keys are always allowed.** Atlas ignores any key it does not know, at the top level, inside `metadata` and inside
`atlas-action`, and never reports it as an error. Atlas never rewrites your file.

### Top-level keys (shared with Claude Code)

| Key | What it does | Default |
|---|---|---|
| `description` | One line. The button's tooltip | none |
| `arguments` | The names of the command's inputs, in order: a YAML list (`[from, to]`) or one space-separated string (`from to`). Names use letters, digits and `_`, and do not start with a digit | none (no inputs) |
| `argument-hint` | Claude Code's hint for its own command line. Atlas does not use it | – |
| `title` | Used as the button text when `atlas-action.label` is not set | – |

### Atlas keys (`metadata.atlas-action`)

| Key | Kinds | What it does | Default |
|---|---|---|---|
| `kind` | all | **Required.** What the button does: `agent`, `tool` or `hook` (see [Kinds](#kinds)). Without it the file is not a command | – |
| `label` | all | The button text | `title`, else the file name with `-` and `_` as spaces and a capital first letter |
| `roles` | all | The lowest workspace role that sees the button: `reader`, `reviewer`, `writer` or `admin` | `writer` |
| `inputs` | all | Labels, defaults and required flags for the `arguments` (see [Inputs](#inputs)) | each argument is labelled with its name and is optional |
| `assistant` | `agent` | The id of the assistant that runs it by default. Your administrator gives assistants their ids | the person's default assistant |
| `result` | `agent` | `background`: nothing opens, and the conversation can be opened later from Runs. `window`: a conversation window opens when the run starts | `background` |
| `tool` | `tool` | The tool to call: `{app, name, arguments}` | – |
| `hook` | `hook` | The id of an n8n workflow hook your administrator registered. Never an address | – |
| `toolkits` | `hook` | Atlas app ids that narrow the apps the hook may act in | the hook's own list |

### The body

Everything after the frontmatter is the prompt. For an `agent` command it is what the assistant receives. For `tool` and `hook`
commands it is what an assistant does instead when the tool or hook cannot run (see [Run with assistant](#run-with-assistant)).
That is why a `tool` or `hook` command with an empty body counts as broken. Write the body as clear instructions to a capable
colleague: what to read, what to produce, and where to put it.

## Inputs

A command with `arguments` asks for them in a small dialog before it runs. A command without arguments runs on one click. Its
button text ends in `…` when it asks for inputs.

```yaml
arguments: [customer, period]
metadata:
  atlas-action:
    kind: agent
    inputs:
      customer: {label: Customer, required: true}
      period:   {label: Period, default: "this quarter"}
```

| Input setting | Meaning |
|---|---|
| `label` | The field's label in the dialog | 
| `default` | Fills the field in advance, and is used when the person leaves it as it is |
| `required` | `true`: the field cannot be left blank |

- Inputs are **text**. Each value can be up to 2,000 characters long.
- Every key under `inputs` must also appear in `arguments`. Otherwise the command is broken.
- Values are data: they are pasted in, never interpreted.

### Placeholders

Atlas fills placeholders the way Claude Code does, on the server, before the run starts. It fills the body and every text value
inside `tool.arguments`.

| Placeholder | Becomes |
|---|---|
| `$name` | The value of the argument `name`. Empty when it was not given |
| `$ARGUMENTS` | All values, separated by spaces, in `arguments` order |
| `$ARGUMENTS[0]`, `$0` | The first value (counting from 0). Left as written when there is no such value |
| `\$` | A literal `$` |

A `$word` that is not one of the arguments stays as written. A filled prompt longer than 16,000 characters is refused.

## Kinds

| Kind | What a click does | What it needs |
|---|---|---|
| `agent` | Starts a new conversation with an assistant and sends it the filled body | An assistant the person may use, and their permission for that assistant to use their Atlas apps |
| `tool` | Calls one Atlas tool (an MCP tool of an Atlas app) as the person, with the filled arguments | The app is deployed on this Atlas, and the person has allowed the Atlas agent |
| `hook` | Calls an n8n workflow that an administrator registered | The hook exists, the person's role may use it, and the person has allowed the hook |

The first time a person runs a command that needs their permission, Atlas asks once ("Let … use your Atlas apps?"). The answer
is remembered.

### `agent`: an assistant does the work

```markdown
---
description: Draft the customer update slides from this week's notes
arguments: [customer]
metadata:
  atlas-action:
    label: Customer update slides
    kind: agent
    result: window
    inputs:
      customer: {label: Customer, required: true}
---
Using the notes in notes/ from the last seven days, draft five slides for $customer in slides/$customer.md: progress, risks,
decisions needed, next steps, and a one-line summary.
```

- The button is a **split button**. The main part runs the command with the person's assistant for it. The caret (▾) opens a
  menu:
  - **Run with**: the assistants the person may use. Picking one makes it *their* default for this command, then runs it.
  - **Reset to action default**: appears once a person has picked their own assistant.
  - **Copy prompt**.
  - **Edit action**: opens the file, for people who can edit the workspace.
- The assistant is chosen in this order: the person's own choice for this command, then `assistant` in the file, then the
  person's default assistant.
- `result: window` opens the conversation in a window as soon as the run starts. Use it when the person is likely to want to
  follow or steer the work. With `background`, the conversation can still be opened later from the run in **Runs**.

### `tool`: call one Atlas tool

```markdown
---
description: Take a labelled snapshot of the workspace before a big change
arguments: [label]
metadata:
  atlas-action:
    label: Snapshot
    kind: tool
    tool:
      app: workspace
      name: snapshot
      arguments: {project: acme, ref: main, label: $label}
    inputs:
      label: {label: Label, default: "before restructuring"}
---
Take a snapshot of this workspace labelled "$label".
```

- `tool.app` is the Atlas app's id (`workspace`, `planner`, `kb`, `search`, …). `tool.name` is the name of one of its MCP
  tools. `tool.arguments` holds the tool's arguments, with placeholders filled in. The tools and their arguments are listed in
  each app's skill reference (for example the Workspace operations reference in the `atlas-workspace` skill).
- The tool runs as the person who clicked, with their access, and with nothing more.
- Arguments are passed exactly as written: Atlas adds nothing. When a tool needs the workspace (`project` and `ref`), write them
  in the file. In a project template, write `project: "{{ "{{" }}project}}"` (quoted): making a workspace from the template replaces
  `{{ "{{" }}project}}` with the new workspace's name.
- The run's summary is the first text the tool returns (up to 500 characters). When the result names an `atlas://` link, the
  run links to it.
- The call times out after 120 seconds. A tool that reports an error ends the run as failed, with a fixed sentence. The tool's
  own error text is not shown.

### `hook`: call an n8n workflow

```markdown
---
description: Copy the open opportunities from the CRM into data/opportunities.csv
metadata:
  atlas-action:
    label: Sync CRM
    kind: hook
    hook: sync-crm
    toolkits: [workspace]
---
Export the open opportunities from the CRM and write them to data/opportunities.csv, one row per opportunity.
```

- `hook` is the **id of a hook record** that an administrator created in Identity, on the **Assistants** page under
  **Workflow hooks**. A command file never contains a web address. Anyone who can edit the workspace can edit the file, so an
  address there could send a person's access anywhere. Addresses therefore live only in administrator records.
- The record sets the workflow's address, its webhook key, which Atlas apps it may act in, which roles may run it, and its
  timeout (at most 540 seconds).
- `toolkits` in the file can only **narrow** the record's apps, never add to them.
- While the hook runs, the workflow receives the person's access to those apps, for at most 30 minutes. It can do there what
  the person can. This is why the person is asked for permission once.

**What the workflow receives** (`POST <n8n address>/webhook/<path>`, with the webhook key in the header the administrator set):

```json
{
  "version": 1,
  "request_id": "…",
  "action": "sync-crm",
  "workspace": "atlas://workspace/acme",
  "person": "<an opaque id, not an email address>",
  "values": {},
  "prompt": "<the filled body>",
  "timeout": 540,
  "mcp_servers": [
    {"name": "atlas-workspace", "url": "https://…/workspace/mcp", "headers": {"Authorization": "Bearer …"}}
  ]
}
```

**What the workflow answers**, in the same HTTP response:

```json
{"state": "done", "summary": "Wrote 42 opportunities.", "result_uri": "atlas://workspace/acme/main/data/opportunities.csv"}
```

| Field | Meaning |
|---|---|
| `state` | `done` or `failed` |
| `summary` | Up to 500 characters, shown to the person as plain text |
| `result_uri` | Optional. Kept only when it is an `atlas://` link |
| `error.code` | Optional, for `failed`: a short code such as `crm_unavailable`. The person sees Atlas's own sentence, not the workflow's text |

- The administrator's **Test** button sends `{"version": 1, "ping": true}`, and the workflow should answer `{"pong": true}`.
- A 401 or 403 answer means a refused key. No answer within the timeout means the run timed out. Any other shape of answer is
  a protocol error.
- Atlas never logs the tokens, the values or the prompt.

### Run with assistant

When a `tool` or `hook` command cannot run on this Atlas, an assistant can follow its body instead. If the kind is not installed,
the button itself reads "… (with assistant)" and runs that way. If Atlas refuses the run when it starts (the app is not deployed,
the hook does not exist), the popup message and the run's entry in **Runs** offer **Run with assistant**. The person always
chooses this; it never happens automatically.

## Who sees a command

- `roles` sets the lowest workspace role that sees the button. A person below it sees no button, and the command does not
  exist for them over the API either.
- A **broken** command shows as a greyed-out button whose tooltip says what is wrong. Only people who can edit the workspace
  see it, because they are the ones who can fix it.

### What makes a command broken

- the file name is not a valid id;
- `kind` is empty or is not text;
- `arguments` is not a list of names, or an `inputs` key is not one of the `arguments`;
- `result` is not `background` or `window`, or `roles` is not one of the four roles;
- a `tool` command without `tool.app` and `tool.name`;
- a `hook` command without a hook id, or with something that looks like an address;
- a `tool` or `hook` command with an empty body, or an `agent` command with no prompt.

A `kind` that this Atlas does not know is **not** broken. The button offers **Run with assistant** instead.

## After the click: runs

Every click starts a **run**. Open the assistant panel and its conversation list: **Runs** lists them, newest first, for this
workspace or for all workspaces.

| A run shows | |
|---|---|
| State | queued, running, needs you (waiting for an authorization), done, failed or stopped |
| What | the command's label, when it started and how long it took, and the assistant or kind |
| Result | the summary, the result link, and for agent runs a link to the conversation |
| Actions | **Stop** while it runs; **Run again** with the same values after a failure |

- Nothing appears under the buttons. Outcomes are in **Runs** and in popup messages (toasts) at the bottom of the window.
- While a command is running, its button carries a small blue dot.
- A run that needs a decision (a tool to authorize, a question from the agent) while its conversation has no window open
  asks in a popup message with the buttons: **Authorize** and **Skip**, or **Approve**, **Reject** and **Answer…**.
- A run that **could not start** is a popup message, "<label> could not start: <reason>", and an entry in **Runs** marked as not
  started. Both carry one button: **Allow and run** when the assistant, the Atlas agent (tool commands) or the n8n hook (hook
  commands) is not yet allowed to use the person's Atlas apps; **Connect** when the agent session is not connected; **Run with
  assistant** when the kind cannot run here; otherwise **Try again**. Such entries are kept in the browser tab only, because
  nothing ran; **×** removes one.
- **Stop** ends an agent run's turn. For a tool or hook run it ends the run in Atlas, but a call that has already been sent is
  not recalled: whatever the tool or workflow already did stays done.
- Atlas never retries a run on its own, because the tool or workflow may already have acted.
- Each person keeps their newest 200 runs, for 30 days.

## Commands and AI agents

Agents connected to Atlas over MCP can see the same commands. The Workspace tools `list_actions` and `get_action` list them and
return a command's body with values filled in. An agent never starts a run; when asked to do what a command does, it follows the
body itself. People start runs, from the button.

## Checklist

- [ ] The file is directly in `.prompts/` (or `prompts/` in a template) and its name uses lower-case letters, digits and hyphens.
- [ ] `metadata.atlas-action.kind` is set.
- [ ] The body is a complete instruction an assistant could follow on its own.
- [ ] Every input listed under `inputs` is also in `arguments`.
- [ ] `roles` is right for who should see the button.
- [ ] A `tool` command names a real app and tool, and gives every argument the tool requires.
- [ ] A `hook` command names a hook id your administrator has registered, never an address.
