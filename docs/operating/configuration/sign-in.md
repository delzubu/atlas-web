---
title: Sign-in and the administration lock
parent: Configuration
grand_parent: Operating Atlas
nav_order: 1
---

# Sign-in and the administration lock

Everyone signs in to Atlas once, with a sign-in provider the instance offers. **My account and access** and
**Administration** reuse that sign-in. Administration adds one safeguard on top: the **administration lock**, which
closes after five minutes without activity and asks you to confirm it is you before you continue.

## Signing in

The instance's operator decides which sign-in providers are offered: Google, Microsoft (Entra ID), and, when passkeys are
turned on for the instance, a passkey.

When you open My account or Administration from an Atlas app, the page reuses your Atlas sign-in in the same window,
without asking the provider again. If you have no Atlas sign-in yet (for example, you opened a link directly), the page
offers the providers.

![The signed-out account page with the sign-in choices]({{ site.baseurl }}/assets/images/configuration/signin.webp)
*Sample data. The choices depend on the providers your instance offers.*

- A verified identity without an Atlas account can request one; see
  [My account]({{ site.baseurl }}{% link docs/operating/configuration/my-account.md %}#when-you-have-no-account-yet).
- A passkey only signs in to an existing, enabled account. It never creates one.
- Reloading the page signs you in again the same way; nothing about your session is kept in the browser's storage.

### Session lifetimes

| What | Lifetime |
| --- | --- |
| Your Atlas sign-in in the browser | 12 hours by default (the operator sets it) |
| The account page's own session | 15 minutes, extended while you use the page, at most 12 hours |
| The administration lock | Closes after 5 minutes without activity on an administration page |

## The administration lock

Everything under Administration (reading as well as changing) needs the lock open. My account never does.

- **When it opens:** arriving from your Atlas sign-in opens it. So does a confirmation (below).
- **What keeps it open:** any request the page makes, and on an administration page also your own input (clicks and
  keys), which the page reports to the server at most once a minute. Reading a long page or filling in a long form does
  not lock you out.
- **When it closes:** after 5 minutes without activity. The request that finds it idle does not count as activity.
- **Where you see it:** at the foot of the navigator, **Administration open** with when it locks, or **Administration
  locked** with **Unlock**.

![The confirmation dialog shown when administration is locked; the navigator shows Administration locked]({{ site.baseurl }}/assets/images/configuration/lock.webp)
*Sample data. A locked session asks you to confirm it is you.*

### Confirming it is you

When the lock is closed, the next administrative step opens **Confirm it is you**. The confirmation opens in a separate
small window, so anything you were editing stays where it is; after confirming, review your draft and save again.

What confirms depends on your account:

| Your account | What confirms |
| --- | --- |
| Has a passkey | Only the passkey (your device's fingerprint, face or PIN). A Google or Microsoft sign-in does not. |
| No passkey, signs in with Microsoft | A Microsoft sign-in that happened within the last 5 minutes (Microsoft asks you to sign in again) |
| No passkey, signs in with Google | Choosing your account again in Google's account chooser |

The confirmation must be by the same account; another account is refused. Unlock is also in the command palette
(**Unlock administration**).

## Passkeys

A passkey is a sign-in credential kept on your device and confirmed with its fingerprint, face or PIN. Passkeys are
available when the operator has turned them on for the instance (`ATLAS_PASSKEYS=1`). See
[My account]({{ site.baseurl }}{% link docs/operating/configuration/my-account.md %}#passkeys) to add or remove one.

| Effect | |
| --- | --- |
| Confirming administration | One touch; once you have a passkey, it is the only way to confirm |
| Signing in to Atlas | **Continue with a passkey** appears next to the other providers |
| Account changes | A passkey is bound to your account. If the account is disabled, deleted or recreated, its passkeys stop working |

If you lose the only device with your passkey, ask the instance operator to remove it with the `atlas-admin user
passkeys` command. Until then you can still sign in with your provider, and arriving from Atlas still opens
administration, but once it locks you cannot confirm it.
