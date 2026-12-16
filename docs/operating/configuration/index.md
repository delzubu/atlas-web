---
title: Configuration
parent: Operating Atlas
nav_order: 1
has_children: true
permalink: /docs/operating/configuration/
has_toc: false
---

# Configuration

This guide covers everything that can be configured in an Atlas instance from the browser. Each page describes one
configuration object: what it is for, the workflow to set it up or change it, and then each setting in detail: what the
value means, what it changes, how Atlas checks it, and what happens when it is wrong.

All screenshots show sample data: fictional people, `example.com`-style addresses and masked placeholder keys. Your
instance shows its own apps and labels, and only the parts your role may use.

## Who configures what

Atlas has three kinds of people for configuration. A person can be more than one.

| Role | Who | What they configure |
| --- | --- | --- |
| **Everyone** | Every person with an Atlas account | Their own profile: name, the tools they subscribe to, their requests, passkeys, and the keys and settings they give their own apps |
| **App administrator** | A person with the **admin** role on one app (for example Planner) | Requests for that app in their inbox. In some apps also the app's own shared resources (in Search, its databases) |
| **Tenant administrator** | A person assigned **Tenant administrator** for the instance | Everything in Administration: people and their access, approval rules, every app's defaults, settings and connections, OAuth clients, edition modules, and the activity log |

The tenant administrator assignment is separate from the app roles. Being **admin** of the Atlas app itself lets a person
approve Atlas account requests; it gives no tenant powers.

## The configuration objects

| Object | Configured by | Where |
| --- | --- | --- |
| [Sign-in and the administration lock]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}) | Everyone (passkeys), tenant administrators (the lock) | My account; the navigator |
| [My account]({{ site.baseurl }}{% link docs/operating/configuration/my-account.md %}) | Everyone | My account and access |
| [People]({{ site.baseurl }}{% link docs/operating/configuration/people.md %}) | Tenant administrators | Administration, Users |
| [Access requests]({{ site.baseurl }}{% link docs/operating/configuration/access-requests.md %}) | App and tenant administrators | Administration, Access requests |
| [Approval rules]({{ site.baseurl }}{% link docs/operating/configuration/approval-rules.md %}) | Tenant administrators | Administration, Approval rules |
| [App access and roles]({{ site.baseurl }}{% link docs/operating/configuration/app-access.md %}) | Tenant administrators | Administration, Apps, an app's Access tab |
| [Defaults for new users]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}) | Tenant administrators | An app's Defaults for new users tab; a person's Configuration tab |
| [App settings]({{ site.baseurl }}{% link docs/operating/configuration/app-settings.md %}) | Tenant administrators | An app's App settings tab |
| [Assistants]({{ site.baseurl }}{% link docs/operating/configuration/assistants.md %}) | Tenant administrators | The Assistant app's Connections tab |
| [Workflow hooks]({{ site.baseurl }}{% link docs/operating/configuration/workflow-hooks.md %}) | Tenant administrators | The Assistant app's Connections tab |
| [Search databases]({{ site.baseurl }}{% link docs/operating/configuration/search-databases.md %}) | Search administrators; writers for their own temporary databases | The Search app |
| [OAuth clients]({{ site.baseurl }}{% link docs/operating/configuration/oauth-clients.md %}) | Tenant administrators | Administration, OAuth clients |
| [Modules and the deploy key]({{ site.baseurl }}{% link docs/operating/configuration/modules.md %}) | Tenant administrators | Administration, Modules |
| [Activity]({{ site.baseurl }}{% link docs/operating/configuration/activity.md %}) | Tenant administrators (read only) | Administration, Activity |

## Finding your way

**My account and access** in the account menu of any Atlas app opens your profile. **Administration** appears in the same
menu when you administer something, and opens the **Admin home**: first what needs your attention, then one tile per area
you may use. Both open in the same window and reuse your Atlas sign-in.

![The Admin home of a tenant administrator: attention items above tiles for People and access, Apps, Integrations and Activity]({{ site.baseurl }}/assets/images/configuration/admin-home.webp)
*Sample data. The Admin home of a tenant administrator.*

The navigator on the left is grouped by job: **People and access** (Users, Access requests, Approval rules), **Apps** (one
entry per app of the instance, edition modules marked *edition*), **Integrations** (OAuth clients, Modules) and
**Oversight** (Activity). Every page and tab has its own address, so you can bookmark it or send it to a colleague who has
the same rights.

![The Admin home of an app administrator: request inboxes and their own account]({{ site.baseurl }}/assets/images/configuration/admin-home-scoped.webp)
*Sample data. An app administrator sees their request inboxes and their own account.*

## How saving works everywhere

These rules hold for every configuration object:

- **Drafts stay until you save.** A form you changed shows its changes as unsaved; leaving the page, going back, or signing
  out asks before discarding them.
- **Conflicts are never overwritten.** Each saved object carries a revision. If someone else saved the same object while
  you were editing, your save is refused, your draft is kept, and you reload to review their change before saving again.
- **Credentials are write-only.** A saved key, token or password is shown masked: `••••` and its last four characters.
  Leaving the masked value in place keeps the stored one; typing a new value replaces it; clearing the field removes it.
  Nobody can read a stored credential back, administrators included.
- **Sizes are bounded.** A connection, an app's settings, or one person's settings or credentials for one app is at most
  16 KiB of data.
- **Administration needs the lock open.** Reading or changing anything in Administration requires the
  [administration lock]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#the-administration-lock) to
  be open. My account never does.
