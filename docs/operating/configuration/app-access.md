---
title: Apps and app access
parent: Configuration
grand_parent: Operating Atlas
nav_order: 6
---

# Apps and app access

**Administration → Apps** has one entry per app of the deployment, in the order Atlas home lists them. Apps of an
edition project that registered with this deployment appear here too, marked *edition module*, as soon as they are
[active]({{ site.baseurl }}{% link docs/operating/configuration/modules.md %}). Everything about one app is on its page;
this page covers its **Overview** and **Access** tabs. Only tenant administrators see the Apps area.

## An app's tabs

An app shows only the tabs it has:

| Tab | Shown when | What it holds |
|---|---|---|
| **Overview** | Always | Tiles that summarise the other tabs and open them |
| **Access** | People can be given the app | Who has it and with which role |
| **Defaults for new users** | People can be given the app and it keeps per-person settings or credentials | What a person gets with the app: see [Defaults for new users]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}) |
| **App settings** | The app has settings of its own | See [App settings]({{ site.baseurl }}{% link docs/operating/configuration/app-settings.md %}) |
| **Connections** | The app has shared connections (the Assistant) | See [Assistants]({{ site.baseurl }}{% link docs/operating/configuration/assistants.md %}) and [Workflow hooks]({{ site.baseurl }}{% link docs/operating/configuration/workflow-hooks.md %}) |
| **Activity** | Always | Recent changes to who has the app |

The Atlas suite's own settings (the address of this guide) are on the **Atlas** entry. An entry that people are not
given on its own, but that has settings or connections, shows only those tabs.

## Overview

![An app's Overview tab]({{ site.baseurl }}/assets/images/configuration/app-overview.webp)
*Sample data.*

The header says how many people have the app and how many of them administer it. The tiles show:

- **Access**: how many people have the app.
- **Defaults for new users**: how many defaults are set (*No defaults yet: new people start empty* when none), and how
  many people differ from them.
- **App settings**, **Connections** and **Activity**, each opening its tab.

## Access

![An app's Access tab]({{ site.baseurl }}/assets/images/configuration/app-access.webp)
*Sample data.*

**Who has *app*** lists everyone with the app: name, email (*Disabled* when the account is), role, and, for an app
with defaults, whether their configuration matches them.

| Configuration state | Meaning |
|---|---|
| *Matches the defaults* | They have every default with the default value |
| *lacks N* | N defaults are missing for them (they never got them, or they removed them) |
| *N different* | N of their values differ from the defaults; this is normal when people adjust their setup |

Actions:

- **Change a role**: choose another role in the person's row. It is saved at once.
- **Details** opens the person's Configuration tab, with their values beside the defaults.
- **Give to people…** grants the app to several people at once (below).
- **Apply defaults to people…** gives the current defaults to everyone with the app who lacks some of them; see
  [Filling and resetting]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}#filling-and-resetting).

To take the app away from someone, use their [Access tab]({{ site.baseurl }}{% link docs/operating/configuration/people.md %}#access).

### Give to people

![Giving an app to people]({{ site.baseurl }}/assets/images/configuration/app-give.webp)
*Sample data.*

1. Choose the **Role** they get.
2. Filter and tick the people. Only people who lack the app are listed (*Everyone matching already has …* when none).
3. Select **Give *app***. Progress shows as *Giving n of N*.

Each person also gets the app's defaults: the settings and shared credentials they lack. If one grant fails (for example
because that account changed meanwhile), the others still happen and the failures are listed in the dialog.

## Roles

| Role | Can |
|---|---|
| **Reader** | Read what they are allowed to see |
| **Reviewer** | Also take part where the app allows it: comments, personal learning attempts |
| **Writer** | Also create and edit ordinary content. The role new requests ask for. |
| **Admin** | Also decide the app's [access requests]({{ site.baseurl }}{% link docs/operating/configuration/access-requests.md %}) and manage what the app itself lets its administrators manage (for example Search databases) |

- A role applies to one app only. The admin role of one app gives nothing in another and never makes anyone a tenant
  administrator.
- Some apps require Workspace (Planner, for example): a request for one comes with a Workspace request, and the app
  works only once both are approved. Apps that store documents in Workspace also need the person to be a member of the
  project; an app role does not open a project.
- The Atlas suite entry itself (*Atlas*) lets a person open Atlas home and the apps they are entitled to, and change
  their own configuration. Approved accounts start with it as *reviewer*; it adds nothing inside other apps.

Every grant, removal and role change is recorded in
[Activity]({{ site.baseurl }}{% link docs/operating/configuration/activity.md %}) and on the app's Activity tab.
