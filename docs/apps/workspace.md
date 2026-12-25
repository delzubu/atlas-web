---
title: Workspace
parent: Core
grand_parent: Apps
nav_order: 6
has_children: true
has_toc: false
---

# Workspace

Workspace gives people and agents a shared place to work on project files. Browse folders, edit Markdown, and review changes with comments and file history. You can also bring in source material from documents and web links. Planner plans, Mapper maps, and other Atlas documents can live alongside the files they draw on.

## How to use Workspace

1. Open an existing project from the welcome screen, create an empty one or choose **New project from template**. The project home shows its description, action buttons, references and recent activity.
2. Use the file tree to open a document. Edit Markdown in the visual or source editor, or open a plan, map or model in its own app.
3. Use comments to review work and examine file history or change sets to see what changed. Use **Look up** for the project’s configured knowledge sources.

Use [Workspace intake]({{ site.baseurl }}{% link docs/apps/workspace/intake.md %}) to bring in Office documents, PDFs, saved email and web links. The guide covers browser uploads, CLI intake, rendering previews, editable copies and links to individual pages or sections.

## Start from Project home

Open a workspace from the welcome screen or with **Open workspace…** in the Atlas menu. The picker lists pinned and personal projects first and lets you filter by project or ref. Use **New project…** in the same menu to start another project. From an open file, use **Project overview** in the navigator or command palette to return to Project home.

| Where | What you can do |
| --- | --- |
| **Project header** | Read the description and see who last changed the project. Pin it with the star or use **⋯ → Set as personal project** to designate where your personal TODOs live. |
| **TODO** | Review active items from the project’s saved plans, ordered by deadline. Expand an item for its notes and available completion, progress and ETA actions. Select the plan label to open the source in Planner. |
| **Maps, plans and models** | Browse document cards and previews. **Details** opens a document’s Workspace view. **Open in** opens its own app. Use **New plan** or another available **New** button to create a document in this workspace. |
| **Actions** | A row of buttons under the description that start the project’s saved work in the background. See [Workspace actions]({{ site.baseurl }}{% link docs/apps/workspace/actions.md %}). |
| **Configuration** | Expand this section to see the project’s **References** and **Look up** sources. |
| **Recent activity** | See the last eight changes. For the complete record and undo, open **Changes**. |

Available document types depend on the apps in your deployment and your access. The cards also open documents stored in system folders such as `.plans/` or `.maps/`.

## Work with an assistant

Use Assistant when you want an agent to read, draft or change the project’s files while you keep working. Select the tab at the edge of the page or press **Ctrl+.** (**⌘+.** on macOS), then ask in your own words.

1. Open the project first. The conversation belongs to this workspace, and every message tells the assistant where you are: the open document, your selection and whether you have unsaved changes. You do not need to say “in this file”. Save your edits before you send.
2. Ask for the result as files in the project, such as a note or a plan, so it has a history. The assistant works with your own access, never more, and its changes appear in **Changes** as made by “you via Atlas agent”.
3. Close the window and keep working if the request takes a while. Atlas tells you when it ends. When it finishes, the answer lists **what changed**. **Show** opens a change, and **Undo these changes** reverses them where the app can.

The project’s `AGENTS.md` holds its standing instructions. The assistant is told which version is current, and when you edit the file during a conversation it reads it again on your next message. Each workspace keeps its own conversations, so moving to another project leaves the first one’s windows to wait for you. [Conversations and background runs]({{ site.baseurl }}{% link docs/apps/assistant/conversations.md %})

### Start saved work with a button

Work you ask for again and again can become an **action**: a file in the project’s hidden `.prompts/` folder that shows as a button on the project home. One click starts an assistant, one Atlas tool or an n8n workflow in the background, and the run is listed with its result and a Stop button. Choose which assistant runs it with the caret beside the button. See [Workspace actions]({{ site.baseurl }}{% link docs/apps/workspace/actions.md %}) to run and to write them.

## Group related files into a bundle

Use a bundle for a set of files that readers should enter through a main page. For example, put a research brief, source notes and drafts in one folder. The navigator can show the folder as one item, with the main page and a contents panel when you open it.

1. Open the folder’s **⋯** menu or right-click it and choose **Make into a bundle…**.
2. Pick a **Main page**. Workspace suggests a Markdown file, starting with one named after the folder or `README.md`. Choose **None** to open on the contents list.
3. Choose whether to **Show as a single item in the file tree** and whether to **Show the contents panel**, then select **Make bundle**.
4. Use the contents panel to open files or add one with **+**. Select the item marked **Main** to return to the entry page.

Use **Copy link** on the bundle’s row to share the main page and contents panel. A link to an individual file opens that file alongside the panel. Use **Bundle settings…** to change the layout, or **Make a plain folder again** to remove the bundle settings while keeping the files.

## Work from a local checkout

### Why

A checkout is a folder on your machine that mirrors a workspace. You can use any editor, run scripts over the files, work offline, and then send your changes
back as one commit. It follows the model of a git repository (but is not git): a hidden `.ws/` folder in the checkout keeps the local state.

### The commands

```
ws-tool git clone quarterly-review/main     # make the folder
cd quarterly-review
ws-tool git status                          # what changed here, and upstream
ws-tool git add -A
ws-tool git commit -m "Update the summary"  # a local commit
ws-tool git push                            # send it to the workspace
ws-tool git pull                            # bring in what others changed
ws-tool git diff HEAD~1 -- notes.md
ws-tool git log --upstream
```

In Workspace your pushed work appears as ordinary changes, with your name, in the Changes tab.

### What is and is not synced

| Synced | Not synced |
| --- | --- |
| Every file in the workspace, including system folders (`.plans/` and the other apps' document folders) | The checkout's own `.ws/` folder |
| Office files with their extraction folders (`.brief.pptx.derived/`) | Anything matched by `sync.ignore` in `workspace.yml` (patterns such as `*.tmp`, `scratch/`, `.DS_Store`) |

Do not edit the files inside a system folder by hand in a checkout: they belong to the documents' apps, and a hand edit can leave a document unreadable.

### Office files in a checkout

`ws-tool git commit` ingests staged Office files and includes their extracted text and available previews in the commit. See [Intake from the command line]({{ site.baseurl }}{% link docs/apps/workspace/intake.md %}#intake-from-the-command-line) for local and direct-to-workspace workflows.

### Conflicts

Changes that clash with what someone else did are reported by `ws-tool git status` and `ws-tool git pull`. Resolve them in your editor, add the file and commit again; `ws-tool git -h` lists the options.

## Move older workspace documents into system folders

### What changes

| Before | After |
| --- | --- |
| `plans/<name>/`, any other folder holding a plan | `.plans/<name>/` |
| any folder holding another app's document (its `about.json` says which) | that app's system folder, such as `.maps/<name>/` |
| `brief.pptx.derived/` | `.brief.pptx.derived/` |

Documents are found by their description file wherever they are, and both layouts of extraction folders are read, so old workspaces work as they are.
Moving them just makes every project look the same and tidies the file tree.

### The command

From a command prompt on a computer with `ws-tool` set up:

```
ws-tool --project quarterly-review --ref main migrate-layout --dry-run
ws-tool --project quarterly-review --ref main migrate-layout
```

`--dry-run` prints what would move and which links would be rewritten, and changes nothing. Look at it first.

### What it does

- Moves each document folder (a plan, or another app's document) into its app's system folder (adding `-2` to a name that is already taken there).
- Moves each Office extraction folder to its dot-named twin, unless one already exists there (then it is left alone and reported).
- Rewrites `atlas://workspace/<project>/<ref>/<old path>` links to the moved folders in **every text file of the project**: `workspace.yml` References, each document's own links, notes. A longer name (`plans/townsend`) is never confused with `plans/town`.
- Does all of it as **one change**, so Changes → Undo puts everything back.

### What it cannot do

- It cannot rewrite links to the moved folders **from other projects**. The report lists the old and new addresses; update those projects' References by hand.
- Relative Markdown links (`../plans/town/…`) are not rewritten. Links to documents are normally `atlas://` links, which are.
- It does not move files that are not documents. A folder you made yourself stays where it is.

### After

The maps, plans and models appear in the project home as before; their folders are in the system folders, hidden unless **Show system files** is on. Anyone with a local checkout should `ws-tool git pull`.

## Agent memory and who can read it

A workspace keeps its agents' findings in **agent memory**, the system folder `.kb/agents` (see [Knowledge base]({{ site.baseurl }}{% link docs/apps/knowledge-base.md %}#agent-memory)). It is part of the workspace:

- An **export**, a **clone** of the workspace and a **snapshot** include agent memory like any other folder.
- **Publishing never includes it**, whatever the publishing rules say, and the archive target's zip leaves it out.

**Who can read what an agent saves.** Whatever an agent writes into a workspace, in agent memory or in any other file, can be read by every member of the workspace. That includes what the agent learned from sources a member could not open themselves, such as a document only its user may read. Atlas accepts this risk by design: memory is shared so that the next agent does not have to repeat the work. Before you let an agent work from confidential sources, check who the workspace's members are, and remove anything that should not stay there; its history is kept as for any other file.

## Try it with an agent

Start with a small shared document, ask an agent to draft it and review the result through comments. Then ask the agent to address the comments and inspect the revisions. [Your first shared project]({{ site.baseurl }}{% link docs/getting-started/first-project.md %}) provides a reproducible exercise with sample files.

A compatible external agent can work on the same saved artifacts as a configured Atlas Assistant. Use project instructions and handoffs when switching clients. See [Continuing work across conversations and agents]({{ site.baseurl }}{% link docs/articles/co-creating/continuing-work.md %}).

## Playbooks supporting work

[Browse the playbooks]({{ site.baseurl }}{% link docs/playbooks/index.md %}) for a workflow, or start the workspace from a [project template]({{ site.baseurl }}{% link docs/playbooks/templates.md %}). A template can include starter files and a setup playbook.
