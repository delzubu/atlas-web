---
title: Search databases
parent: Configuration
grand_parent: Operating Atlas
nav_order: 11
---

# Search databases

Search answers from Neo4j graph databases. Which databases it offers is configured **in Search itself**, not in
Administration: people with the Search **admin** role manage the shared databases everyone searches, and people with
the **writer** role can connect a database of their own for a while. The settings that apply to every database (the
inference service, model lists, keys) are on Search's
[App settings]({{ site.baseurl }}{% link docs/operating/configuration/app-settings.md %}#search).

Database settings are managed in the browser only; agents can neither see nor change shared databases. Credentials are
stored encrypted in Identity, shown masked, and never reach a browser in clear.

| Who | What |
|---|---|
| Search **admin** | Adds, changes, tests and removes shared databases; sees everyone's own databases and can disconnect them |
| Search **writer** | Connects up to five read-only databases of their own, visible only to them |
| Tenant administrator | Search's App settings; gives people the Search roles |

## Adding a shared database

**Add a database**, the tool at the top of Search's navigator, opens the **Database** tab in three steps.

1. **Connect**: the address, user and password. **Test** reaches the database with these settings before anything is
   saved, and reports what it found. You can continue without a test.
2. **Holds**: what the database contains. The test suggests the one it found most of; nothing is written to decide it.
3. **Name and save**: the id, the name people see, and whether Search may write to it.

One database can hold documents and code at once: add it twice, once as each.

## Changing a database

Right-click the database's folder:

- **Edit database…**: name, address, user, password, what it holds, changes allowed.
- **Test connection**: reaches the saved database.
- **All settings…**: every setting, one section at a time (General, Connection, Datasets, Search and models, Changes,
  Remove).

Changing what a saved database holds warns first, because its datasets will no longer be listed, and offers to add it
again as the other kind instead. If someone else changed the database meanwhile, Search says so and offers to reload.
**Remove** takes the folder out of Search; nothing in the database is deleted.

## Settings

### General and connection

| Setting | Meaning | Validation |
|---|---|---|
| Id | The database's permanent id, used by agents and the indexing tool | Set when saving; cannot be changed |
| Name | The folder its datasets appear in | Required |
| **Database address** | A Bolt address (`neo4j+s://host:7687`, also `neo4j://`, `bolt://`, `+ssc`) or the `https://` address of the database's Query API behind a proxy or tunnel | Required, one of those schemes |
| **User** | The database user. Default `neo4j` | |
| **Password** | The user's password | Required, masked |
| **Database name** | Leave `neo4j` unless the server holds several databases | Default `neo4j` |
| **Access client id**, **Access client secret** | A Cloudflare Access service token, for an https address behind Cloudflare Access | https addresses only; the secret is masked |

### What it holds

| Choice | Meaning |
|---|---|
| **Documents** | Search's knowledge graph of documents: search by meaning and words, metadata and time; add files, pages and Confluence; record and curate |
| **Code** | Python code indexed with `search-intake`; each dataset is a codebase |
| **Any graph** | A database Atlas did not build. It starts as one **default** entry (the whole database) for native queries; you can divide it into datasets |

### Datasets

For Documents and Code, the division into datasets is fixed by how they were indexed. For **Any graph** you define it:

| Part | Meaning | Limits |
|---|---|---|
| **Dataset items** | The kind of item that is a dataset, the field that identifies it, optionally its title field and a filter (only items whose field has a value) | Filter value at most 500 characters and needs a filter field |
| **What belongs to a dataset** | Items that **carry its id** in a field (one id or a list: the item belongs to each), items **reached from it** along chosen relations in a direction, or **only the dataset items themselves** | Reached: 1 to 10 relation types, 1 to 5 steps. Optionally at most 10 kinds of member |

Names are picked from the database's own labels, relations and properties. **Preview** runs the definition read only and
bounded, and shows how many datasets, items, and items in more than one dataset it finds. A new definition can be saved
only after a preview. The datasets of an any-graph database are for native queries and its own indexes, not for the
Search box.

Listing options, for every kind of database:

| Setting | Format | Effect |
|---|---|---|
| **Hidden datasets** | One dataset per line | Left out of the navigator; nothing in the database changes. Datasets whose names start with `test-` are hidden unless they have an id below |
| **Index ids** | `dataset=id`, one per line | The id agents and links use for that dataset |
| **Index titles** | `dataset=Title`, one per line | The title shown in the navigator |

Lines without `=` or with an empty side are ignored.

### Search and models

| Setting | Meaning | Validation |
|---|---|---|
| **Embedding model** | Used where the database names none: the first vectors of a new dataset, an any-graph database's own vector indexes. Vectors already made keep the model they were made with | One of the models offered in Search's App settings; a model no longer offered stays selectable on a database that holds it |
| **Reranker model** | Reorders this database's results. When one search spans databases with different rerankers, each orders its own results and the rankings are combined | One of the offered rerankers |
| **Query embedders, in order** | Which services turn a question into a vector, tried in order: `docindexer` (the inference service) and `hf-inference` (Hugging Face, paid by the deployment, needs its token) | Default `docindexer` |

With one model on offer, it is the default for every database. The inference service must support the reranker you
choose; an older service scores with its own default and the search warns.

### Changes

**Allow Search to write to this database** lets Search record, groom and add documents (Documents and Code only). The
database user then needs write rights. Off by default.

## People's own databases

Writers connect their own database from **Your databases → Connect a database…**, to ask it with native queries.

| Rule | |
|---|---|
| Address | `https://` only (Neo4j's Query API, Neo4j 5.19 or later): Search's server cannot reach a laptop or a private network directly, so a tunnel goes in front |
| Access | Read only; connect with a read-only user where the edition has one |
| Holds | **Documents** (read only) or **Any graph** |
| More settings | Database name, Cloudflare Access token, and for vector search the **Embedding model** of its indexes, an **Embedding endpoint** (OpenAI-compatible, `https://…/embeddings`, optional key) and the **Query embedders** (`endpoint`, `hf-inference`) |
| Tried before saved | If it cannot be reached, nothing is saved and Search names the kind of failure |
| Number | At most five per person |
| Lifetime | Removed a day after its last use (a search, a native query, its statistics); **Disconnect…** ends it at once |
| Visibility | Only its owner. Search admins see everyone's under **Your databases → Everyone's** and can disconnect any |

The step-by-step guide is [Connect a Neo4j on your computer]({{ site.baseurl }}{% link docs/apps/search/connect-local-neo4j.md %}).

## Native query limits

Native queries are read only. A statement is stopped after 30 seconds (from Neo4j 2026.04; older versions only stop
being waited for, so set `db.transaction.timeout` on the database). A result holds at most 1000 rows per database. Vector and keyword searches ask one database at a time, at most 100 hits each.
