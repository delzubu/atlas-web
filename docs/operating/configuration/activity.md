---
title: Activity
parent: Configuration
grand_parent: Operating Atlas
nav_order: 14
---

# Activity

**Administration → Activity** lists the changes made to accounts, newest first: who did what to whose account, and
when. It reads Identity's durable audit journal, which contains no credentials or values. Tenant administrators see it;
each person's and each app's **Activity** tab shows the same list for that person or app alone.

![Activity]({{ site.baseurl }}/assets/images/configuration/activity.webp)
*Sample data.*

## Using it

| Control | Effect |
|---|---|
| **Person** | Only changes to this account (type the email) |
| **App** | Only changes about this app, including grants that gave its defaults |
| **Show** | Applies the filters |
| **Load older changes** | The next 50 older entries |

Each row shows **When**, **By** (the administrator, a rule, a deploy or Atlas itself), **What** and **Person**.

## What is listed

| Entry | Recorded when |
|---|---|
| *Added the account* / *Approved the account request* | An administrator added the account, or approved an account request |
| *Gave app as role* | An app was given, or its role changed (including by a request, a rule or a copy) |
| *Turned off app*, *Removed app* | An app was taken away |
| *Disabled the account*, *Enabled the account*, *Renamed to …* | The account was changed |
| *Assigned tenant administrator*, *Removed tenant administrator* | The deployment-wide role changed |
| *Unbound the Google account* (or Microsoft), *Bound a provider account* | A sign-in binding changed |
| *Deleted the account* | The account was deleted |
| *Disabled after inactivity*, *Deleted after inactivity* | The deployment's account clean-up acted (when an operator turned it on) |
| `request_decision`, `rules_update`, `configuration` and other raw names | Other recorded changes, shown by their internal name |

Additions to a line:

- *· defaults given for …*: the grant also gave those apps' [defaults]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}).
- *· defaults could not be given for …*: the grant happened, but the defaults could not be written (for example while
  the secrets key was unavailable); fill them later from the app's Access tab.
- *(not applied: it changed meanwhile)*: the change was refused because the account changed after it was prepared.

## Not listed yet

Changes to app defaults, app settings, assistants and hooks, OAuth clients, modules and the deploy key are not shown here
yet. Search database changes are not part of Identity's audit.
