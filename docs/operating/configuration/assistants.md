---
title: Assistants
parent: Configuration
grand_parent: Operating Atlas
nav_order: 9
---

# Assistants

The **assistants** are what people choose in the agent panel, the handle at the edge of every Atlas page. Each assistant
uses one **protocol** installed with Atlas, and you decide where it connects, whose key it uses, which Atlas tools it
has and who may use it. Tenant administrators manage them on **Administration → Apps → Assistant → Connections**.

![The Assistant's Connections tab]({{ site.baseurl }}/assets/images/configuration/assistants.webp)
*Sample data.*

## Workflow

1. Choose a **Protocol** and select **Add assistant**. To start from an existing assistant, use its **Duplicate**: the
   copy keeps every setting except keys (*A copy: enter its key again*).
2. Fill in the three sections: **The assistant**, **Connection and key**, **Atlas tools**. Less common fields are under
   **More settings**.
3. Select **Test** (below). It checks the form and makes one small call to the vendor.
4. Select **Add assistant** (or **Save** for an existing one). **Discard changes** leaves the form.
5. Set the default assistant and the order in the panel on the Assistant's
   [App settings]({{ site.baseurl }}{% link docs/operating/configuration/app-settings.md %}#assistant).

**Edit** opens an assistant, **Remove** deletes it. Saving and removing need the
[administration lock]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#the-administration-lock)
open. Until the first assistant is added, the deployment's assistant configuration file (if it has one) is used; an
operator copies it here once with `atlas-assistant config import`.

### How a saved assistant is used

The Assistant reads the records when it starts a conversation. It checks each record by the same rules as **Test**, and
also checks that every Atlas app the record names exists on the deployment. A record it cannot load is **left out of the
panel**; the others keep working. A change applies to the next conversation; conversations already running keep the
settings they started with.

## Protocols

| Protocol | What runs the agent |
|---|---|
| **ELITEA** | An agent of your ELITEA project |
| **Claude (Anthropic Messages API)** | A Claude model, through the vendor's API |
| **OpenAI (Responses API)** | An OpenAI model, through the vendor's API or an Azure OpenAI endpoint |
| **n8n agent** | An n8n workflow: Claude Code or Codex on each person's own subscription, or any agent you build in n8n |

The **n8n workflow hook** protocol is for workspace actions, not the panel: see
[Workflow hooks]({{ site.baseurl }}{% link docs/operating/configuration/workflow-hooks.md %}).

## Fields every assistant has

![A Claude assistant's form]({{ site.baseurl }}/assets/images/configuration/assistant-claude.webp)
*Sample data.*

### Identity of the record

| Rule | |
|---|---|
| Id | Made from the name when the assistant is first saved: lower-case letters, digits and hyphens, starting with a letter, at most 40 characters (an n8n agent's at most 60). It never changes afterwards; settings and people's own keys refer to it. |
| Protocol | Cannot be changed after saving. Duplicate the assistant to move it to another protocol. |
| Size | All fields together at most 16 KiB |

### The assistant

| Field | Meaning | Validation |
|---|---|---|
| **Name in the panel** | What people see in the assistant picker | Required, at most 80 characters |
| **Instructions** (more) | Added after the Atlas operating guidance, for this assistant only: tone, focus, house rules | At most 8000 characters. For ELITEA they are fixed when a conversation is created |
| **Icon (SVG path, 16×16)** (more) | The picker's icon. Empty: the protocol's own icon | At most 2000 characters; only the letters of SVG path commands, numbers (with exponents), spaces, commas, dots, plus and minus signs |
| **Only these roles** (more) | Assistant roles (reader, reviewer, writer, admin) that may use it. People without one of them do not see it. Empty: everyone with the Assistant | Known role names. Claude Code and Codex n8n agents default to *admin* until you choose |

### Connection and key

| Field | Meaning | Validation |
|---|---|---|
| **Who supplies the key** | **person**: each person enters their own key in the panel's settings the first time they use the assistant. **shared**: the key below, used for everyone | `person` or `shared` |
| **Shared key** | The vendor key everyone uses when the key is shared | Required when shared, at most 8192 characters. Masked after saving; a masked value saved back keeps the stored key |
| **Tell the agent who is asking** | Whether the vendor learns which person a request is for | On by default (see below) |
| **API address** | The vendor's address. Claude and OpenAI default to the vendor's public API address (under More settings); ELITEA and n8n need one | `https://` only, without credentials, query or fragment |

What **Tell the agent who is asking** sends:

| Protocol | When on |
|---|---|
| ELITEA | The person's email |
| Claude, OpenAI | A stable id derived from the email, never the address itself, so the vendor's usage reports tell people apart |
| n8n agent | The workflow always receives an opaque id of the person |

Atlas's own tools always know who the person is, whatever this setting says.

### Atlas tools

| Field | Meaning | Validation |
|---|---|---|
| **Tools always on** | Atlas apps the assistant always uses: `workspace`, `planner`, `kb`, `search`, and edition apps by their id. Default `workspace` | Each must exist on the deployment, or the record is left out |
| **Tools a person may add** | Apps a person can switch on in the panel | Apps the deployment does not have are dropped |
| **Optional tools on by default** (more) | Which of the optional tools start switched on | Only names that are also optional are kept |

The assistant uses each tool with the person's own access, never more (see [Agent access](#agent-access)).

## Protocol fields

### Claude (Anthropic Messages API)

![More settings of a Claude assistant]({{ site.baseurl }}/assets/images/configuration/assistant-claude-more.webp)
*Sample data.*

| Field | Meaning | Validation |
|---|---|---|
| **Model** | The vendor's model id. A current model is filled in by default | Required, at most 200 characters |
| **Effort** (more) | How much the model thinks before answering: low, medium, high, xhigh, max; empty: the model's own default | One of the list |
| **Longest answer (tokens)** (more) | The most tokens one answer may use. Empty: 64000 | 1024 to 128000 |
| **Skills** (more) | **inline**: the condensed Atlas skills go in the prompt. **native**: upload them to the vendor | `native` needs a shared key. Today the Claude protocol uses the inline skills either way |
| **Prices per million tokens** (more) | See [Prices](#prices) | |

### OpenAI (Responses API)

| Field | Meaning | Validation |
|---|---|---|
| **Model** | The model (or Azure deployment) name | Required, at most 200 characters |
| **Organization**, **Project** (more) | Sent with each request, for the vendor's own billing and access | Optional |
| **API address** (more) | An Azure OpenAI endpoint works too: its `/openai/v1` address | `https://` only |
| **Effort** (more) | low, medium, high; empty: the model's default | One of the list |
| **Longest answer (tokens)** (more) | The most tokens one answer may use | 1024 to 128000 |
| **Skills**, **Prices** (more) | As for Claude; native skills currently have no effect | |

### ELITEA

![An ELITEA assistant's form]({{ site.baseurl }}/assets/images/configuration/assistant-elitea.webp)
*Sample data.*

| Field | Meaning | Validation |
|---|---|---|
| **ELITEA API address** | Your ELITEA server's API address | Required, `https://` |
| **ELITEA project**, **ELITEA agent**, **Agent version** | Which agent of which project answers | Required, whole numbers of at least 1 |
| **ELITEA toolkits** | The project's own toolkits (Jira and similar) by their ELITEA id: `{"<id>": {"label": "…", "provider_id": 12, "app": "…"}}`. `app` marks a toolkit that is an Atlas app. Atlas apps need no entry here | A JSON object; each entry needs a `provider_id` |

The tool lists may name ELITEA toolkit ids as well as Atlas apps. An ELITEA agent reaches an Atlas app through its own
MCP connection to it, and Atlas hands it the person's token for that app. ELITEA assistants have no prices.

### n8n agent

![An n8n agent's form]({{ site.baseurl }}/assets/images/configuration/assistant-n8n.webp)
*Sample data.*

Atlas calls only the workflow's webhook and needs no n8n API key.

| Field | Meaning | Validation |
|---|---|---|
| **n8n address** | Your n8n server | Required, `https://` |
| **Webhook path** | The workflow's path after `/webhook/` | Required. Starts with a letter or digit; letters, digits, `/`, `_`, `.`, `-` |
| **Engine** | **claude_code** or **codex** (the workflow runs it on each person's own subscription), or **custom** (your own agent) | Required |
| **Model** | Passed to the runner. Empty: the runner's default | At most 200 characters |
| **Header for the Atlas tokens**, **Prefix for the Atlas tokens** | How the runner sends each Atlas MCP token, for example the `Authorization` header with `Bearer` | Header: letters, digits and hyphens. Needed when the assistant has Atlas tools |
| **Effort**, **Skills**, **Prices** (more) | As for Claude. **native** skills give the runner the full skills as a bundle to download, which needs `ASSISTANT_BUNDLE_KEY` on the deployment | |

**Credentials: who supplies each and how it is sent**

| Credential | Who supplies it | Notes |
|---|---|---|
| **Webhook key** | **shared** (the value you save), **person** (each person's own) or **none** (the webhook is open) | Name the header it travels in; Atlas assumes none, and a key without a header is refused. Optional prefix before the value |
| **Subscription login** | **person** (each person saves their Claude Code setup token or Codex sign-in file in the panel) or **none** (the workflow holds its own model key) | Claude Code and Codex need **person**: a subscription is personal and is never shared |

Server messages you may see: *Say which header carries the webhook key*, *A subscription login is personal: choose person
for the subscription*, *Claude Code and Codex need each person's subscription login*, *A shared webhook key is chosen but
none is saved*.

Each person using Claude Code or Codex is bound by their own plan's terms. In n8n, keep the workflow's setting that saves
no execution data; otherwise n8n keeps each request with its tokens.

## Prices

Claude, OpenAI and n8n assistants can carry prices, so people who turn on **Usage** in the panel see a cost per reply and
per thread.

| Field | Meaning | Validation |
|---|---|---|
| Currency | Three capital letters, such as `USD` | Default `USD` |
| **Input**, **Cached input**, **Cache write**, **Output** | What a million tokens of each costs | Numbers from 0 to 100000. A cost needs an input or an output price. An empty cached input or cache write price counts as the input price |

A line under the boxes shows what a sample reply would cost, so you can check the figures. Changing prices does not
change the cost of replies already made.

## Test

**Test** checks the form by the same rules the Assistant loads it with, then calls the vendor once:

| Result | Meaning |
|---|---|
| *Test passed: … answered: the address, the key and the model work.* | Claude, OpenAI, ELITEA |
| *Test passed: n8n answered: the address, the webhook and the keys work.* | n8n |
| *No key to test with: save the shared key, or your own key in the panel's settings.* | The key is per person and you have not saved yours |
| *Test failed: …* | The rule that failed, or why the call failed |

With **person** keys, Test uses your own key from the panel. Test does not check that the named Atlas apps exist; the
Assistant checks that when it loads the record.

## People's own keys

When the key is per person, each person enters it in the panel's **Settings** the first time they use the assistant. It
is stored in their own encrypted credentials (at most 8192 characters) and is never shown to administrators, on their
Configuration tab or anywhere else.

## Agent access

The first time a person uses an assistant that has Atlas tools, the panel asks them once to let that agent use their
Atlas apps.

- The agent acts with the person's own access, never more. For each call it gets a token for one app, valid for at most
  one hour.
- The permission ends when the account is disabled, when the person disconnects it in the panel's settings, or when an
  administrator selects **Disconnect** on the person's
  [Agents tab]({{ site.baseurl }}{% link docs/operating/configuration/people.md %}#agents).
- **Forget an agent's access after this many days unused**, on the Assistant's
  [App settings]({{ site.baseurl }}{% link docs/operating/configuration/app-settings.md %}#assistant), ends permissions
  that have not been used for that long. Use is recorded at most hourly. `0` keeps them until someone disconnects them.
