---
title: OAuth clients
parent: Configuration
grand_parent: Operating Atlas
nav_order: 12
---

# OAuth clients

An **OAuth client** is a program allowed to ask Atlas Identity for tokens: Atlas's own web apps, an edition's apps, an
MCP host such as a desktop agent, or a script. Registering a client lets it ask; each person who signs in through it
still needs their own access to the apps it uses. Tenant administrators manage clients on **Administration →
Integrations → OAuth clients**.

![OAuth clients]({{ site.baseurl }}/assets/images/configuration/clients.webp)
*Sample data.*

## Where clients come from

| Source | How | Expires |
|---|---|---|
| Added here, with `atlas-admin client add`, or by a deploy | An administrator or operator registers it | Never |
| **Self-registered** | An MCP host or app registered itself the first time it connected (dynamic client registration) | Yes, see below |
| An edition's registration | Added from the edition's registration file on [Modules]({{ site.baseurl }}{% link docs/operating/configuration/modules.md %}) | Never |

The list shows each client's name and id, its type (*Public* or *Confidential*, with *suite audience* when set), its
grants, its callbacks and, for self-registered clients, **Last used** and when it will be removed. **Load more clients**
shows the rest.

### Self-registered clients expire

- One that never obtained a token is removed after a day.
- One that has been used is removed about a month after its last use: thirty days, and never less than the refresh-token
  lifetime, plus a day. A connection that could still refresh a token therefore never loses its client.
- If it is removed, the host simply registers again the next time it connects.

## Workflow

1. **Add client**, or **Duplicate** an existing one (a new client that starts from its name, callbacks, grants and scope;
   the id and any secret are never copied).
2. Fill in the fields below and select **Save client**. Closing with unsaved changes asks first.
3. For a confidential client, the **Client secret** dialog shows the secret **once**. Store it, then confirm **I have
   stored it**. Atlas keeps only a hash: a lost secret cannot be shown again, so register a new client and remove the
   old one.

**Edit** changes a client in place: its id, type and secret stay, and fields you do not touch are kept. **Remove…**
deletes it after you type its id; programs using it can no longer sign in or refresh tokens.

![Adding an OAuth client]({{ site.baseurl }}/assets/images/configuration/clients-add.webp)
*Sample data.*

## Fields

| Field | Meaning | Validation |
|---|---|---|
| **Client id** | The identifier the program sends | Required. Starts with a letter or digit; letters, digits, `.`, `_`, `-`; at most 100 characters. Cannot be changed |
| **Name** | Shown on the sign-in page | Required, at most 200 characters |
| **Grants** | **Authorization code** (a person signs in), **Refresh token** (stay signed in without asking again), **Client credentials** (the program acts as itself, with no person) | At least one. Client credentials need a confidential client |
| **Redirect URIs** | The callbacks Atlas may send a person back to after sign-in, one per line | Absolute `http://` or `https://` addresses, without user information or a fragment |
| **Confidential** | The program can keep a secret (a server). Public clients (browser apps, desktop and command-line tools) have none and must use PKCE | Chosen when the client is created; cannot be changed |
| **Scope** | The scopes the client may ask for, space separated. Optional | At most 4096 characters; duplicates are removed |
| **Suite audience** | One token for every permitted service of this deployment, instead of one token per service | Needs a confidential client with the authorization code grant |

### Callback rules

- A callback must match a registered one exactly.
- **Loopback exception**: for `http://localhost`, `http://127.0.0.1` and `http://[::1]`, the port may differ from the
  registered one (command-line tools pick a free port each time); scheme, host, path and query must still match.
- **Any callback URL**: saving an **empty** list here means Atlas may send the sign-in result to any valid http(s)
  callback the client supplies. When you empty the list of an existing client, tick **I confirm accepting any valid
  callback URL for this client**. Only administrators can choose this: a self-registered client always has a list, and
  a malformed or unreviewed older registration never silently becomes *Any*.
- A sign-in code can only be exchanged by the client, callback and PKCE verifier it was issued for.

### Changing grants and scope

Removing a grant or narrowing the scope takes effect at the next refresh: tokens already issued run out, and refreshes
give only what the client may still have. Once you edit a client's scope, it is restricted to exactly that scope from
then on.
