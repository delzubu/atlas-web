---
title: My account
parent: Configuration
grand_parent: Operating Atlas
nav_order: 2
---

# My account

**My account** is everyone's own page: the name others see, the tools you use, your access requests and your passkeys.
Open it from **My account and access** in the account menu of any Atlas app. Nothing here needs an administrator or the
administration lock, except adding and removing passkeys.

![My account: profile, tool access, requests]({{ site.baseurl }}/assets/images/configuration/my-account.webp)
*Sample data.*

## Profile

| Field | Meaning |
| --- | --- |
| **Name** | The name shown for you everywhere in Atlas. **Edit name** changes it. |
| **Email** | Your account's email address, from your sign-in provider. It cannot be changed here. |
| **Signs in with** | The provider your current session used. |
| **Account** | *Active*, *Awaiting approval* or *Disabled*; *Tenant administrator* when you are one. |

### Name

1. Select **Edit name**, type the new name, and press **Enter** or **Save name**. **Escape** or **Cancel** keeps the old
   one.
2. The change applies at once. No approval and no administrator are involved.

| Rule | |
| --- | --- |
| Length | 1 to 120 characters after trimming spaces; printable characters only |
| Conflicts | If your account changed meanwhile, the rename is refused; reload and try again |

The name you choose is kept separately from the name your provider gave when the account was created, and it wins
everywhere. Signing in again never brings back the provider's name. An administrator who renames you replaces your chosen
name.

## Tool access

The tools this instance offers, each with your state: *Enabled · role*, *Pending approval* or *No subscription*.

1. Tick the tools you want and untick the ones you no longer need. Ticks are a draft: nothing happens until you submit.
2. Select **Submit changes**. **Cancel changes** goes back to what is stored.
3. The result appears under **Submitted changes**, one line per tool.

| What you do | What happens |
| --- | --- |
| Turn a tool **off** | Applied at once. Your access ends; your role is remembered, and your settings and keys for that tool are kept. |
| Turn a tool **on** | Sends an access request to the tool's administrators, with the role **writer**. An [approval rule]({{ site.baseurl }}{% link docs/operating/configuration/approval-rules.md %}) may approve it at once. |
| Turn a tool on as a **tenant administrator** | Applied at once, without a request, after you [confirm it is you]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#confirming-it-is-you). |
| Turn on a tool that **requires another** (Planner requires Workspace, for example) | A separate request is sent for each missing prerequisite; the tool stays *Waiting for prerequisite approval* until they are approved. |

Turning a tool on again later needs a new approval. When a tool is enabled for you, you get its
[defaults]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}): the settings and shared keys you lack,
so it works straight away. Removing Workspace also limits the tools that use its files; your content stays.

## Requests

Every access request you made, with its state:

| State | Meaning |
| --- | --- |
| *Awaiting approval* | Waiting for an administrator of that tool (or a rule) |
| *Waiting for prerequisite approval* | Approved, but a tool it needs is not yet enabled for you |
| *Finishing approval* | Being applied |
| *Approved* | You have the tool |
| *Declined* | An administrator declined it |
| *Withdrawn* | You withdrew it |
| *Expired* | Nobody decided within 30 days; submit a new request |
| *Needs review* | The approval could not be applied because your account changed; an administrator approves again |

**Withdraw request** is available while a request is *Awaiting approval* or *Waiting for prerequisite approval*. Asking
again for a tool that already has an open request does not create a second one.

## Passkeys

![The Passkeys section with one passkey]({{ site.baseurl }}/assets/images/configuration/my-account-passkeys.webp)
*Sample data.*

Shown when the instance has passkeys turned on.

1. Select **Add a passkey**. A small window opens on the Atlas sign-in site; follow your device's prompt within three
   minutes.
2. The passkey appears as *Passkey N · date*, with when it was added and last used.
3. To remove one, select **Remove**, then **Remove this passkey**. Removing your only passkey brings back Google or
   Microsoft as the way to confirm administration.

Adding and removing a passkey need the administration lock open, because a passkey changes how your account is
confirmed. See [Passkeys]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#passkeys) for what a
passkey does. Add one on each device you use.

## Keys and settings you give your own apps

Some apps need your own credentials or preferences, for example your own key for an assistant. You enter those in the app
itself (the Assistant's **Settings** in the agent panel), not here. What your administrators set up for everyone arrives
as your apps' [defaults]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}); your own values always
win over them.

## When you have no account yet

If you signed in but have no Atlas account, My account says your identity is verified and offers **Request an Atlas
account**. A tenant administrator (or an approval rule) decides. Once approved, **Sign in again** activates your
account; it starts with the Atlas suite as a reviewer, and you can then request tools.

A disabled account shows only its state; ask a tenant administrator. Your shared content is kept.
