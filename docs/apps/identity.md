---
title: Identity
parent: Core
grand_parent: Apps
nav_order: 2
---

# Identity

Identity provides sign-in across an Atlas instance. Use Account to manage your own settings. Instance administrators use the administration area to manage users and grant access to apps.

{: .note }
[Operating Atlas → Configuration]({{ site.baseurl }}{% link docs/operating/configuration/index.md %}) describes every account and administration setting in detail: the workflow, each field's meaning, effect and validation.

## How to use Identity

1. Sign in using a provider configured for your instance. If your identity is verified and needs approval, request an Atlas account and sign in again after approval.
2. Use **My account** to manage your displayed name and personal settings. If an app shows **Request access**, use that route to request the app entitlement.
3. Administrators use Identity’s administration area to manage users, app roles, requests and registered clients or modules within their authority.

App entitlements determine which actions you can take. Document apps also check Workspace access and the project grant. A reviewer may comment or participate in learning when the app supports it. Writers can create and edit content.

## OAuth clients

Under **Administration → Integrations → OAuth clients**, **Last used** shows when a self-registered client last obtained or refreshed a token and when the registration expires, where expiry is enabled. If a registration expires, its MCP host or app registers again the next time it connects. Clients registered by an administrator or a deployment have no automatic expiry. [Enable expiry for an existing deployment]({{ site.baseurl }}{% link docs/developers/deployment.md %}#upgrade-core)

## Assistants

Under **Administration → Apps → Assistant → Connections**, tenant administrators add the assistants that people can choose in the [Assistant]({{ site.baseurl }}{% link docs/apps/assistant.md %}) panel.

1. Choose a protocol: ELITEA, Claude (Anthropic’s Messages API), OpenAI (the Responses API, or an Azure OpenAI endpoint) or n8n agent ([see below](#n8n-agent-assistants)), then **Add assistant**.
2. Name the assistant and choose its model, or for ELITEA the project, agent and version. Under **More settings**, add instructions, an icon and the roles that may use it.
3. Choose **Who supplies the key**: each person, who enters their own key in the panel, or one shared key saved here. A shared key is masked after saving and cannot be read back. Leave **Tell the agent who is asking** on to send Claude and OpenAI a stable identifier derived from the person, never their email address.
4. Choose the Atlas tools the assistant always has and those a person may add. Claude and OpenAI assistants can also carry **Prices (optional)**: what a million tokens of input, cached input, cache write and output cost, in a currency you choose. Prices let people show a cost for each reply.
5. **Test** checks the form and makes one inexpensive call, with the shared key or with your own key from the panel. Then save.

The first time a person uses an assistant that has Atlas tools, the panel asks them once to allow its agent to use their Atlas apps. A person’s page under **Users** lists **Agents allowed to use their Atlas apps** with **Disconnect**. In **Settings → Assistant**, set the default assistant, the order in the panel and the number of unused days after which a permission is forgotten (0 keeps it until it is disconnected).

### Levels

Claude, OpenAI and n8n assistants can carry **Profiles**: up to three levels, `low`, `medium` and `high`, each with a `model` and an optional `effort`, for example `{"low": {"model": "..."}, "high": {"model": "...", "effort": "high"}}`. People choose a level for each chat in the panel (new chats start on low), and apps that start a run for you, such as DM’s designer, ask for one. A level you do not declare resolves to the nearest one you do (the lower on a tie). An assistant with no profiles runs on its own model and effort.

### Assistants per app

Under **Settings → Assistant**, **Assistants per app** has one row per installed app. For each app choose **All assistants**, **All allowed** (the assistants whose Atlas tools name that app), **None**, or **Only these, in order**. With the last, tick the assistants and use Up and Down: the first is the app’s default, and a person can pick another of the list, which is remembered for that app. An app that starts runs for you, such as DM, uses the first assistant of its list.

### n8n agent assistants

An **n8n agent** assistant sends each request to an n8n workflow that runs the agent: Claude Code or Codex on each person’s own subscription, or any agent you build in n8n. Atlas composes the request, mints the person’s short-lived Atlas tokens and keeps the conversation in the panel. It calls only the workflow’s webhook, so it needs no n8n API key and no access to n8n’s executions.

1. **The workflow**: the n8n address and the webhook path of the workflow, and the engine: Claude Code, Codex or your own. A Claude Code or Codex assistant may leave the model empty to let the engine pick one.
2. **Credentials**: the webhook key and the subscription login each have a **who supplies it** setting. *Shared* is one value you save here for everyone, *person* means each person adds their own in the panel’s **Settings**, and *none* sends nothing. Under **More settings**, name the header the webhook key travels in. Nothing is assumed: with no header, the key is not sent. A shared subscription login is refused for Claude Code and Codex.
3. **Atlas tokens**: name the header and prefix that carry the person’s Atlas tokens to the workflow, typically `Authorization` and `Bearer`.
4. **Roles**: Claude Code and Codex subscriptions are personal and each person is bound by their plan’s terms, so those assistants are limited to administrators until you choose the roles.
5. **Test** checks the form and makes one inexpensive call, then **Add assistant**.

To run the Atlas skills natively in the agent, set `ASSISTANT_BUNDLE_KEY` on the deployment to a long random string. The Core deploy passes it on. In the workflow, keep the setting that saves no execution data, because n8n would otherwise keep every request together with its tokens.

Atlas’s part is the assistant record and the webhook contract. The workflow and the agent runner are deployed separately, and the workflow must follow the contract in the [operator guide](https://github.com/delzubu/atlas-core/blob/core-v1.6.0/docs/assistant-integration.md). People then [create their own logins]({{ site.baseurl }}{% link docs/apps/assistant/subscription-agents.md %}).

### Workflow hooks

A [workspace action]({{ site.baseurl }}{% link docs/apps/workspace/actions.md %}) can call an n8n workflow instead of an assistant. The action’s file names the hook by its id, and only you say where it is. A file in a workspace never contains an address, because any writer of the workspace can edit it.

Under **Workflow hooks** on the Assistants page, choose **Add hook**:

1. **The hook**: its name. The id is made from it and shown once saved, because actions write `hook: <id>`. Under **More settings**, choose the roles that may run it and how long to wait, up to 540 seconds.
2. **n8n webhook**: the `https://` address and the workflow’s webhook path. Under **More settings**, set the header and prefix that carry the Atlas tokens to the workflow.
3. **Webhook key**: **shared**, a key you type once and Atlas sends in the header you name, or **none**. A hook has no per-person key.
4. **Atlas apps**: the apps the workflow may act in. For each run the workflow receives the access of the person who started it to these apps, as short-lived tokens that Atlas never stores or logs. The workflow can therefore do there what that person can. An action can narrow the list and never widen it, and people are asked once to allow it. Register only workflows you trust with that access.
5. **Test** pings the workflow, which should answer `{"pong": true}`. The full contract, including what the workflow returns, is in the [workspace actions specification](https://github.com/delzubu/atlas-core/blob/core-v1.6.0/docs/specs/workspace-actions.md).

Removing a hook stops the actions that name it from running it, and people can still run those actions with an assistant. Run `atlas-assistant bootstrap` again after upgrading to Core 1.6.0, which registers the agent client that hooks use. [Set up assistants]({{ site.baseurl }}{% link docs/developers/deployment.md %}#set-up-assistants)

## Administration settings

Instance administrators open an app's **App settings** tab (**Administration → Apps → *app***) to manage options that apply across the app. A value entered here overrides the deployment’s value. Credentials are masked. Leave a masked value in place to keep it, or enter a replacement and select **Save**. To clear an override, choose **Reset to the deployment’s value** or **Remove**, as shown. If another administrator saved while you were editing, reload and review their changes before saving again.

### Search settings

| Setting | What it controls |
| --- | --- |
| **Inference web address**, **Inference key header** and **Inference key** | The shared service that embeds queries and reranks results. The indexing CLI can also use it for document embeddings. |
| **The inference service tells passages from questions** | Enable this when the service supports separate passage and question encoding. E5 indexing needs this distinction. |
| **Embedding models a database may choose** and **Reranker models a database may choose** | Enter one model per line. A single listed model serves as the default. With several listed, a Search administrator can choose a model for each database in Search. |
| **Hugging Face token** and **OpenAI key** | Enable the optional Hugging Face embedder and the **Smart** search option, respectively. |

Database addresses, credentials, datasets and model selections are managed in Search by a user with the Search **admin** role. Instance administrators can grant that role in Identity. [Configure a shared database]({{ site.baseurl }}{% link docs/apps/search.md %}#configure-a-shared-database)
