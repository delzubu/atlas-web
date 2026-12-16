---
title: People
parent: Configuration
grand_parent: Operating Atlas
nav_order: 3
---

# People

**Administration → People and access → Users** is where tenant administrators manage accounts: who exists, how they
sign in, which apps they have with which role, their app configuration, the agents allowed to act for them, and the
deployment-wide tenant administrator role. Only tenant administrators see it, and it needs the
[administration lock]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#the-administration-lock) open.

![Users: the list beside the selected person]({{ site.baseurl }}/assets/images/configuration/users.webp)
*Sample data. The list on the left, the selected person on the right.*

## The list

| Control | What it does |
|---|---|
| **Filter by name or email** | Narrows the loaded list as you type |
| **All apps** | Shows only the people who have the chosen app |
| **Hide disabled** | Leaves disabled accounts out |
| **Load more users** | Loads the next page of accounts |
| Tick boxes | Select several people for a bulk action |

Each row shows the person's initials, name, email and apps (*(admin)* marks an app they administer), with a
*Tenant admin* or *Disabled* chip. Choosing a row opens the person; the address
(`#/users/<email>/<tab>`) can be bookmarked or shared with another administrator.

### Doing the same for several people

![Bulk actions for two selected people]({{ site.baseurl }}/assets/images/configuration/users-bulk.webp)
*Sample data.*

Tick people, then:

- **Give an app…**: choose the app and the role. Everyone ticked who lacks the app gets it, with its
  [defaults]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}). People who already have it keep
  their role. Progress shows as *Giving n of N*.
- **Copy from a person…**: see [Copy from a person](#copy-from-a-person).
- **Disable…**: disables every ticked account that is not already disabled. A failure for one person does not stop the
  others; the failures are listed afterwards.
- **Clear** empties the selection.

## Adding a person

![The Add user dialog]({{ site.baseurl }}/assets/images/configuration/users-add.webp)
*Sample data.*

Most people arrive on their own: they sign in, request an account and are approved (by you or an
[approval rule]({{ site.baseurl }}{% link docs/operating/configuration/approval-rules.md %})). **Add user** creates the
account in advance, for example for a new colleague.

| Field | Meaning and validation |
|---|---|
| **Account email** | Required. The address their Google or Microsoft account signs in with. It must look like an address (`name@domain.tld`: one `@`, no spaces, a dot after the `@`) and is stored in lower case. An existing account cannot be added twice. |
| **Display name** | Optional. Shown until the person chooses their own name on My account. |
| **Apps** | The apps they start with, each with a role. The Atlas suite is ticked as *reviewer* by default; other apps default to *writer* when ticked. |

The account is created without a provider binding: the first verified Google or Microsoft account that signs in with
that email is bound to it. Each app given here comes with its defaults; the confirmation message says per app what was
given. Closing the dialog with something typed asks before discarding it.

## A person's page

The header shows the name (**Rename** changes it), the email, the providers they sign in with, the last sign-in, and
their state: *Can sign in* or *Disabled*, plus *Tenant administrator*. **Disable** or **Enable** sits beside it, and the
**⋯** menu holds **Refresh user**, **Copy from another person…** and **Delete…**.

A rename by an administrator replaces the name the person chose for themselves. Names are 1 to 120 characters.

### Overview

![A person's Overview tab]({{ site.baseurl }}/assets/images/configuration/users-overview.webp)
*Sample data.*

| Item | Meaning |
|---|---|
| **Signs in with** | The Google and/or Microsoft account bound to this person, each with **Unbind** |
| **Also known as** | Other email addresses that sign in to this account (shown only when there are some) |
| **Last sign-in**, **Added** | When they last signed in and when the account was created |
| **Apps** | Their apps and roles; **Change** opens the Access tab |
| **Tenant administrator** | Whether they hold the deployment-wide role, with **Assign…** or **Remove…** |
| **Remove the account** | **Delete…** |

#### Unbinding a sign-in

An account remembers which Google or Microsoft account signed in to it, and refuses a different one with the same
email. **Unbind Google account** (or Microsoft) forgets that binding, so the next verified account at that provider
signing in with the person's email is bound instead. Use it only when their provider account really changed, for example
after it was recreated. The last tenant administrator cannot lose their last binding.

#### Other email addresses

Aliases (another address that should reach the same account, such as after a domain change) are managed by an operator
with `atlas-admin user alias`; the page only shows them.

#### Tenant administrator

The tenant administrator role manages the whole deployment: accounts, approval rules, roles, defaults, credentials,
clients and modules. It is separate from the *admin* role of an app, and no app role grants it.

1. Select **Assign tenant administrator…** (or **Remove tenant administrator…**).
2. Type the person's email to confirm, then **Assign administrator** (or **Remove assignment**).

| Rule | |
|---|---|
| Who can assign | A tenant administrator, with the administration lock open |
| Who can receive it | An active (not disabled) account that has a verified Google or Microsoft binding |
| Last administrator | The last usable tenant administrator cannot be removed, disabled, deleted or unbound |
| Rules and copies | Approval rules and **Copy from a person** never give it |

An operator can also assign it with `atlas-admin user set-system-role`, for the first administrator and for recovery.

#### Disabling and enabling

**Disable** stops the person signing in and makes every Atlas service refuse their tokens. Access is checked on each
request, so the refusal follows within seconds (a server may rely on a check it made up to 30 seconds earlier). Nothing
is removed: their apps, roles, settings, credentials and content stay, and **Enable** restores everything.

{: .note }
The Disable dialog currently says tokens are refused within one access-token lifetime (15 minutes). The check described
above is what happens.

#### Deleting

**Delete…** removes the person for good: their Atlas record, every app's settings and credentials, their sign-in
sessions and passkeys. Type their email to confirm, then **Delete permanently**.

- Content they created in shared places (Workspace files, comments, plans) stays.
- If the same person signs in again, they get a new account that inherits nothing from the deleted one: no old tokens,
  project grants or private history.
- Disable instead when you might need the account again.

### Access

Every app of the deployment, with a switch and a role.

- **Turn an app on**: the switch gives it at once with the role shown (*writer* unless you change it first), and with the
  app's defaults: the settings and shared credentials the person lacks.
- **Change the role**: pick another role, then **Save role** (or **Cancel**).
- **Turn an app off**: confirm **Turn off**. The person loses access; their role is remembered (*turned off (writer)*).
  Tick **Also delete their … settings and secrets** to remove their configuration for that app too; otherwise it is
  kept for when the app is turned on again.
- **Configure** opens the Configuration tab. The summary beside it says how many settings they have and whether
  credentials are set.
- **Copy access from a person…** starts from a colleague's apps and roles.

| Role | Can |
|---|---|
| **Reader** | Read what they are allowed to see |
| **Reviewer** | Also take part where the app allows it, such as comments or personal learning attempts |
| **Writer** | Also create and edit ordinary content |
| **Admin** | Also manage the app's access and configuration (for example decide its access requests) |

Roles are per app: the admin role of one app gives nothing in another. Tools that keep files in Workspace also need
Workspace, and a grant on the project. Older role names (*viewer*, *editor*) are read as *reader* and *writer*.

### Configuration

![A person's Configuration tab]({{ site.baseurl }}/assets/images/configuration/users-configuration.webp)
*Sample data.*

One card per app the person has that keeps per-person settings or credentials. The settings are shown next to the app's
defaults, in the same editor as the
[defaults]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}#the-settings-editor); credentials are
masked. Save or clear each part on its own.

| Action | Effect |
|---|---|
| **Fill from defaults…** | Gives them what the defaults have and they lack. Nothing of theirs changes. |
| **Reset to defaults…** | Replaces their settings and credentials with the defaults, after a review. |
| **Make these the defaults…** | Turns this person's setup into the app's defaults: tick **Settings**, **Credentials** or both. New people who get the app receive it from then on; people who have it already keep theirs until you fill or reset them. |

What is validated when you save is on the
[Defaults page]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}#validation). If the person's
configuration changed while you edited, the save is refused; **Refresh user** loads the current values and keeps your
unsaved draft with its original version, so you can compare and save again.

### Agents

![A person's Agents tab]({{ site.baseurl }}/assets/images/configuration/users-agents.webp)
*Sample data.*

The agents (such as the Assistant) the person has allowed to use their Atlas apps, with when they allowed it and when it
was last used. **Disconnect** withdraws the permission: the agent asks the person again before its next use. See
[Agent access]({{ site.baseurl }}{% link docs/operating/configuration/assistants.md %}#agent-access).

### Activity

The changes made to this person's account, the same list as
[Activity]({{ site.baseurl }}{% link docs/operating/configuration/activity.md %}) filtered to them.

## Copy from a person

![Copy from another person, with the per-person preview]({{ site.baseurl }}/assets/images/configuration/users-copy.webp)
*Sample data.*

Use it to set up a new colleague like an existing one, or to bring several people in line.

1. Open it from the bulk bar (several people), from a person's **⋯** menu, or from **Copy access from a person…** on
   their Access tab.
2. Choose **Copy from** (the source person) and **What to copy**: **App access and roles**, **Settings**, **Credentials**.
3. Select **Review changes**. The table lists, per person and app, every change that would happen. People already the
   same say *Already the same: nothing to change*.
4. Select **Apply N changes**.

| Rule | |
|---|---|
| Targets | 1 to 100 people; the source person is skipped if ticked |
| Access | Apps the source has and the person lacks are given with the source's role; a different role on an app both have is changed to the source's |
| Nothing removed | Apps, roles and settings the person has and the source does not are kept |
| Settings | Per name: the source's value wins, the person's other settings stay |
| Credentials | Copied without being shown. For an app with one structured credential (the Knowledge base), the whole credential is replaced |
| Apps the person does not get | Settings and credentials of an app are copied only if the person has the app or is given it in the same copy |
| Tenant administration | Never copied |
| Changed meanwhile | If the source, a person or their configuration changed after the review, nothing is applied and you review again |
| Secrets key | Credentials cannot be copied while the deployment's secrets key is unavailable |

Giving an app through a copy also gives the app's defaults for anything the copy does not set.
