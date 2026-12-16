---
title: App settings
parent: Configuration
grand_parent: Operating Atlas
nav_order: 8
---

# App settings

App settings belong to an app as a whole, the same for everyone: the address of the Atlas guide, the assistant people
start with, the services Search uses to understand questions. Only tenant administrators see and change them. Settings
that differ per person are [defaults for new users]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %})
instead.

## Where the values come from

Most app settings can be **seeded by the deployment**: the operator puts a value in the instance's settings store, and
every deploy passes it to the apps as an environment variable. The table on each setting below names that variable. A
value you type in the browser **overrides** the deployment's value until you remove it.

Each field says where the value in use comes from:

| Shown under the field | Meaning |
| --- | --- |
| *Set here.* | Your override is in use. **Remove** (or **Reset to the deployment's value**, when the deployment has one) deletes it. |
| *In use: the deployment's value.* | No override; the deployment's value applies. Credentials are shown masked. Type a value to override it. |
| *The built-in list* / the default | No override and no deployment value: the product's default applies. |
| *Not set.* | Nothing applies; the feature that needs it is off. |
| *Fixed: not configurable yet.* | Shown for information only; the value cannot be changed. |

A field that comes back exactly as the form showed it (the deployment's value, masked or not, or the default) is not
stored as an override, so a later change on the deployment still applies.

## Workflow

1. Open **Administration**, then the app under **Apps**, then its **App settings** tab. Atlas's own settings are on the
   **Atlas** app.
2. Change the fields you need. Credentials show `••••` and their last four characters: leave them to keep the stored
   value, or type a new one.
3. Select **Save**. The form refuses values that do not fit (see each field); the reason is shown under the form.
4. To go back to the deployment's value, select **Reset to the deployment's value** under the field, or **Remove** where
   there is no deployment value.

Changes apply within seconds: Search re-reads its settings at most every 10 seconds and rebuilds its database
connections when they change; the Assistant re-reads within 30 seconds; the guide address applies on the next page load.

### How every setting is checked

- A text value is trimmed, at most 4096 characters, and, where the field has a format, must match it completely.
- A yes/no value is a checkbox. A whole number must be an integer. A list has one entry per line; empty lines are dropped.
- Unknown settings are refused; the settings of one app are at most 16 KiB in total.
- A credential sent back masked keeps the stored value; if nothing is stored, the save is refused.

## Atlas

![The App settings tab of the Atlas app, with the Atlas guide address]({{ site.baseurl }}/assets/images/configuration/settings-atlas.webp)
*Sample data.*

| Setting | Atlas guide (web address) |
| --- | --- |
| Deployment variable | `ATLAS_HELP_SITE` |
| Default | The public Atlas guide (this site) |
| Format | An `https://` address without spaces |

The guide every app's **Help** window links to, in its header and in the command palette. Point it at your own copy of
the guide if you publish one, for example on an internal site. The value is public: it is sent to every app with the
person's configuration, so never put anything secret in it.

## Assistant

![The App settings tab of the Assistant app]({{ site.baseurl }}/assets/images/configuration/settings-assistant.webp)
*Sample data.*

### Default assistant

| Type | Text: the id of an assistant |
| --- | --- |
| Default | None |

The assistant a person starts with in the agent panel. Use the assistant's **id**, shown on the
[Connections tab]({{ site.baseurl }}{% link docs/operating/configuration/assistants.md %}) once it is saved, not its name.
If the id is not one of the assistants the Assistant could load, the first assistant in the panel order is used instead.
If a person may not see the default (its roles exclude them, or it needs an app they lack), they start with the first
assistant they can see. A person's own last choice always wins over this setting.

### Order in the panel

| Type | List of assistant ids, one per line |
| --- | --- |
| Default | Empty |

The order assistants appear in the panel's picker. Listed ids come first, in the order given; assistants you do not list
follow, sorted by name. Unknown ids are ignored, so an assistant you remove later does no harm here.

### Forget an agent's access after this many days unused

| Type | Whole number of days |
| --- | --- |
| Default | `0`: never |

When a person first uses an assistant that works with Atlas apps, they allow that assistant's agent to use their apps
(see [agent access]({{ site.baseurl }}{% link docs/operating/configuration/assistants.md %}#agent-access)). With a value
above `0`, an allowance not used for that many days is deleted the next time the agent asks for access, and the person is
asked again. With `0`, an allowance lasts until the person or an administrator disconnects it. Use is recorded at most
once an hour. A value that is not a whole number counts as `0`.

## Search

![The App settings tab of the Search app, with values from the deployment and set here]({{ site.baseurl }}/assets/images/configuration/settings-search.webp)
*Sample data. The inference service comes from the deployment; the OpenAI key was set here.*

The Search settings connect Search to the services that understand questions. The databases themselves are
[Search databases]({{ site.baseurl }}{% link docs/operating/configuration/search-databases.md %}), managed in Search.

### Inference web address, Inference key header, Inference key

| Setting | Inference web address | Inference key header | Inference key |
| --- | --- | --- | --- |
| Deployment variable | `SEARCH_INDEXER_URL` | `SEARCH_INDEXER_HEADER` | `SEARCH_INDEXER_KEY` |
| Type | `https://` address | Text | Credential |
| Default | None | `X-Doc-Indexer-UI-Key` | None |

The shared inference service: the base address of the indexing workflow's webhooks, the header the key travels in, and
the key. Together they turn on:

- the `docindexer` **query embedder**, which turns a question into a vector for meaning-based search;
- **reranking** of results with each database's reranker model;
- the **encodings** service the indexing command-line tool uses to make document vectors.

Without the address and the key, those features are off: a database that relies on the `docindexer` embedder finds by
keywords only, and asking for reranking reports that no reranker is configured. The inference service must support
choosing a reranker model per request; an older service scores with its own default and the search shows a warning.

### The inference service tells passages from questions

| Deployment variable | `SEARCH_INDEXER_KIND` (`1`, `true`, `yes` or `on` turn it on) |
| --- | --- |
| Type | Yes / no |
| Default | No |

Turn it on when the inference service distinguishes text being indexed (passages) from questions. Embedding models that
need a prefix for each (E5-style models) can then be used to index documents; without it, such a model is refused for
encodings.

### Embedding models a database may choose; Reranker models a database may choose

| Setting | Embedding models | Reranker models |
| --- | --- | --- |
| Deployment variable | `SEARCH_EMBEDDING_MODELS` | `SEARCH_RERANKER_MODELS` |
| Type | List, one model per line (comma separated in the variable) | Same |
| Default | One built-in multilingual model | One built-in multilingual reranker |

The models a Search administrator may choose for each database. With one model it is everyone's default. With several,
each database chooses one in its settings; a database that never chose gets the first model of the list at the moment it
is saved, and keeps it, so reordering the list later changes no database. A database cannot be saved with a model that is
not on the list (except the one it already has). Duplicates and empty lines are dropped; an empty list falls back to the
built-in model. Vectors already made keep the model they were made with.

### Hugging Face token

| Deployment variable | `SEARCH_HF_TOKEN` |
| --- | --- |
| Type | Credential |
| Default | None |

Turns on the optional `hf-inference` query embedder, a paid hosted service. A database uses it only when its list of
query embedders names `hf-inference`; without the token, that embedder is skipped.

### OpenAI key

| Deployment variable | `SEARCH_OPENAI_KEY` |
| --- | --- |
| Type | Credential |
| Default | None |

Turns on the **Smart** search option: one call rewrites the question and one ranks the evidence, each bounded in time;
any failure keeps the ordinary ranking. Leave it empty to turn Smart search off. People choose Smart per search; it is
off by default and not available in keyword-only mode.
