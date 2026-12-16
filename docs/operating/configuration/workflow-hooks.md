---
title: Workflow hooks
parent: Configuration
grand_parent: Operating Atlas
nav_order: 10
---

# Workflow hooks

A **workflow hook** registers an n8n workflow that
[workspace actions]({{ site.baseurl }}{% link docs/apps/workspace/actions.md %}) can run. An action file names the hook
only by its **id** (`hook: <id>`); where the workflow lives, its key and what it may do in Atlas are set here, by a
tenant administrator. Hooks are on **Administration → Apps → Assistant → Connections**, under **Workflow hooks**.

![A workflow hook's form]({{ site.baseurl }}/assets/images/configuration/hook.webp)
*Sample data.*

## Workflow

1. Under **Workflow hooks**, select **Add hook** (or **Duplicate** an existing one; keys are not copied).
2. Fill in the hook's name, the n8n webhook, the webhook key and the Atlas apps (below).
3. Select **Test**: Atlas sends the workflow a ping, which it answers without running anything.
4. Select **Add hook**. The id is shown once saved; give it to the people who write the actions.

**Edit** and **Remove** work as for assistants. Removing a hook stops the actions that name it from running it; people
can still run those actions with an assistant, which follows the action's written instructions instead.

## What happens when an action runs a hook

1. The person runs the action from Workspace. The first time, they are asked to allow the hook to use their Atlas apps.
2. Atlas calls the workflow's webhook with the action's input, and with the person's access to each Atlas app the hook
   lists (narrowed by the action, if it names fewer). These tokens last at most 30 minutes and are never stored.
3. The workflow can do in those apps what the person can, nothing more, and answers within the hook's time limit.

The workflow's side of the exchange is section 5 of the
[workspace actions specification](https://github.com/delzubu/atlas-core/blob/main/docs/specs/workspace-actions.md).

## Fields

### The hook

| Field | Meaning | Validation |
|---|---|---|
| **Name** | What people see when an action runs it. The id is made from it on the first save | Required, at most 80 characters. The id is 1 to 60 lower-case letters, digits and hyphens |
| **Only these roles** (more) | Assistant roles that may run the hook. Empty: everyone with the Assistant | reader, reviewer, writer, admin |
| **Longest run (seconds, at most 540)** (more) | How long Atlas waits for the workflow. Default 540 | A whole number from 1 to 540 |

### n8n webhook

| Field | Meaning | Validation |
|---|---|---|
| **n8n address** | Your n8n server | Required, starts with `https://` |
| **Webhook path** | The workflow's path after `/webhook/` | Required. Starts with a letter or digit; letters, digits, `/`, `_`, `.`, `-` |
| **Header for the Atlas tokens** (more) | The header each Atlas token travels in. Default `Authorization` | Letters, digits and hyphens, at most 80 |
| **Prefix for the Atlas tokens** (more) | The word before the token. Default `Bearer` | |

### Webhook key

| Field | Meaning | Validation |
|---|---|---|
| **Webhook key** | **shared**: the value below, sent with every call. **none**: the webhook is open | `shared` or `none`; a hook has no per-person key |
| **Webhook key: value** | The key your workflow checks | Required when shared, at most 8192 characters, masked after saving |
| **Webhook key: header it travels in** | The header your workflow reads the key from. Atlas assumes none | Required when shared. Letters, digits and hyphens, at most 80 |
| **Webhook key: prefix before the value** (more) | For example `Bearer` | Optional |

### Atlas apps

**Atlas apps the workflow may use, as the person who runs the action**: the apps (`workspace`, `planner`, …) for which
the workflow receives the person's access during a run. An action may narrow this list, never widen it. Empty: the
workflow gets no Atlas access.

## Test results

| Result | Meaning |
|---|---|
| *n8n answered: the address and the webhook key work.* | The workflow answered `{"pong": true}` |
| *n8n could not be reached (…).* | The address is wrong, or n8n is down or not reachable from Atlas |
| *n8n refused the webhook key.* | The key, its header or prefix does not match what the workflow expects |
| *The webhook did not answer like an Atlas hook (expected {pong: true}).* | The path points at a workflow that does not follow the hook contract |
| A rule's message | For example *Say which header carries the webhook key* or *The timeout is 1 to 540 seconds* |

No Atlas token is sent with the test.

In n8n, keep the workflow's setting that saves no execution data; otherwise n8n keeps each run's input with its tokens.
