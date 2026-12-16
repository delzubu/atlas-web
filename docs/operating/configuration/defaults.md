---
title: Defaults for new users
parent: Configuration
grand_parent: Operating Atlas
nav_order: 7
---

# Defaults for new users

An app's **defaults** are the settings and shared credentials a person receives when they get the app. They let people
start working at once: nobody has to type endpoints or keys before their first use, and no administrator has to set
each person up. Tenant administrators edit them on **Administration → Apps → *app* → Defaults for new users**.

![The Defaults for new users tab]({{ site.baseurl }}/assets/images/configuration/app-defaults.webp)
*Sample data.*

## When defaults are given

Whenever a person gains an app, in any of these ways:

- an administrator approves their [access request]({{ site.baseurl }}{% link docs/operating/configuration/access-requests.md %});
- an [approval rule]({{ site.baseurl }}{% link docs/operating/configuration/approval-rules.md %}) approves it;
- an administrator turns the app on for them, gives it to several people, or adds them with the app;
- a [copy from another person]({{ site.baseurl }}{% link docs/operating/configuration/people.md %}#copy-from-a-person)
  gives it;
- a tenant administrator turns it on for themselves on My account.

The person gets every default **they lack**. A value they already have (for example from an earlier time they had the
app) is never overwritten. Giving defaults never makes the grant itself fail: if the defaults cannot be written, the
person still gets the app, and [Activity]({{ site.baseurl }}{% link docs/operating/configuration/activity.md %}) shows
what was given.

People who already have the app are not changed when you edit the defaults. Use
[Filling and resetting](#filling-and-resetting) to bring them in line.

## Settings

Settings are named values the app reads for each person, such as a preferred location or an option. The app decides
which names it reads; the editor lets you see and reuse what is already in use.

### The settings editor

| Part | Meaning |
|---|---|
| Name | The setting's name, as the app reads it |
| Kind | **Text**, **Number**, **Yes / no**, **List** (one item per line) or **Structured** (a JSON value) |
| Value | Edited according to its kind |
| Usage | How many of the app's people use this value now (*N of M*), and the other values in use, each with **Use** to adopt it |
| **+ name** | Shortcuts for names people already use but the defaults lack; one click adds the setting with its most common value |
| **+ Add a setting** | Adds an empty row |
| **Remove** | Removes the row |
| **Form** / **JSON** | Switches between the rows and one JSON object for the whole set |

The same editor shows a person's own settings on their Configuration tab; there each row says *Same as the default*,
*Differs* (with **Use default**) or *Not in the defaults*.

Select **Save the defaults** to store them, **Cancel changes** to go back, or **Clear** to remove every default setting.
**Fill people who lack them…** is described under [Filling and resetting](#filling-and-resetting).

### Validation

| Rule | Message or effect |
|---|---|
| Every row needs a name | *Every setting needs a name* |
| Names must not start with `_` | Refused: such names are reserved for Atlas |
| Names ending in `key`, `secret`, `token`, `password` or `credential` (any case) | Refused: credentials belong in **Shared credentials**, which are encrypted |
| A **Number** must be a number; **Structured** must be valid JSON | The row is marked and nothing is saved |
| The **JSON** view must be one object of named values | *Settings must be an object of named values* |
| The whole set is at most 16 KiB | Refused |
| Someone saved the defaults meanwhile | *These settings changed meanwhile. Your draft is kept; cancel to load the current values.* |

The kind of an existing value is read from the value itself: `true`/`false` is yes/no, a number is a number, a list of
texts is a list, an object is structured, anything else is text.

## Shared credentials

![Shared credentials on the Defaults tab]({{ site.baseurl }}/assets/images/configuration/app-defaults-credentials.webp)
*Sample data. Values are masked.*

Keys that every new person gets in their own encrypted credentials for the app, for example a token for the team's
repositories. Shared credentials are the usual way to let people start without collecting their own keys.

- A credential that must not be shared does not belong here. Leave it out, and each person enters their own.
- Values are stored encrypted with the deployment's secrets key and are never shown again: a stored value appears as
  `••••` followed by its last four characters. **Keep stored** leaves it, **Replace** lets you paste a new value.
- Above the editor, each credential says how many people have the same one as the default, a different one, or none.
- Select **Save secrets** to store, **Clear** to remove every shared credential.
- While the deployment's secrets key is unavailable, credentials cannot be read or saved; the Admin home says so.

### Generic credentials

For most apps, credentials are name and value pairs (**+ Add secret**).

| Rule | Message |
|---|---|
| Each name is unique, not empty, and does not start with `_` | *Give each secret a unique name that does not start with _.* |
| Each value is text and not empty | *Enter a value for each secret.* |
| All credentials together are at most 16 KiB | Refused |

### Knowledge base credentials

The Knowledge base keeps one structured credential: where its knowledge bases live and the tokens to reach them.

**Locations (every kb-… repository under the owner)**: one row per GitHub or GitLab owner.

| Column | Meaning | Validation |
|---|---|---|
| **Active** | The location the Knowledge base uses now | Must be one of the rows; the first row when none is chosen |
| **Kind** | `github` or `gitlab` | One of the two |
| **Host** | The server, such as your Git host | Required. A bare host name, optionally with `:port`; no `https://`, no path. Stored in lower case |
| **Owner** | The user, organisation or group whose `kb-…` repositories are knowledge bases | Required. Slashes at either end are removed |
| **Token** | An access token that can read (and, for editing, write) those repositories | Required, masked |
| **Label** | A name for the location | Optional |

The same host and owner cannot appear twice.

**Single repositories (legacy; used only while there are no locations)**: one row per repository.

| Column | Validation |
|---|---|
| **Repository** | Required, `owner/name` |
| **Token** | Required, masked |

## Filling and resetting

| Action | Where | Effect |
|---|---|---|
| **Fill people who lack them…** | Settings, and **Apply defaults to people…** on Access | Gives every person with the app the defaults they lack. Nothing they have changes. |
| **Reset people to the defaults…** | Settings | Replaces their settings and credentials with the defaults. Their own changes may be lost. |
| **Fill from defaults…**, **Reset to defaults…** | A person's Configuration tab | The same, for that one person |
| **Make these the defaults…** | A person's Configuration tab | Turns that person's settings and/or credentials into the defaults |

Filling and resetting always start with a review:

1. The dialog lists up to 100 people, each with the settings and credentials that would change (names only; values are
   never shown).
2. For a reset, type the app's id (for example `kb`) to confirm.
3. Select **Apply to these users**. Each person and each part (settings, credentials) gets its own outcome.
4. **Review next batch** continues with the next 100 people.

A review is valid for ten minutes. If the defaults or a person's configuration changed after the review, that person's
part shows a *conflict* instead of overwriting the newer values; prepare a fresh preview to try again.
