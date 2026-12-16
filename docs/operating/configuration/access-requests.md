---
title: Access requests
parent: Configuration
grand_parent: Operating Atlas
nav_order: 4
---

# Access requests

People ask for an Atlas account, and for each tool they want, from
[My account]({{ site.baseurl }}{% link docs/operating/configuration/my-account.md %}). Each request lands in an
**approval inbox**, where an administrator approves it with a role or declines it. An
[approval rule]({{ site.baseurl }}{% link docs/operating/configuration/approval-rules.md %}) can decide some requests
before anyone looks at them.

![Access requests: one inbox with two requests]({{ site.baseurl }}/assets/images/configuration/requests.webp)
*Sample data.*

## Who decides what

| Inbox | Who sees it and decides |
|---|---|
| **Atlas accounts** | Tenant administrators |
| A tool (Workspace, Planner, Search, …) | Tenant administrators, and the people with the **admin** role on that tool |

An app administrator who is not a tenant administrator sees only the inboxes of the tools they administer, both on the
Admin home and here. They get no other administration: no accounts, credentials or rules. Deciding a request needs the
[administration lock]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#the-administration-lock)
open.

## Deciding a request

1. Choose the **Approval inbox**. The header says how many requests are open (*N to review*). **Refresh** loads the
   current list; **Load more** shows older requests.
2. Each row shows who asked, the requested role and when the request expires, with its state. Select **Review
   request** on an open one.
3. For a tool, choose the **Approved role**. It starts at the role asked for (*writer* for requests from My account).
   An account request has no role: an approved account starts with the Atlas suite as *reviewer*.
4. Select **Approve request** or **Decline request**.

![Reviewing a request]({{ site.baseurl }}/assets/images/configuration/requests-decision.webp)
*Sample data.*

| Decision | Effect |
|---|---|
| Approve an account | The person signs in again and has an Atlas account with the suite as *reviewer*. It never makes them a tenant administrator. |
| Approve a tool | The person gets the tool with the approved role, and the tool's [defaults]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}): the settings and shared credentials they lack. Project and workflow permissions inside the tool still apply. |
| Decline | The request is closed as *Declined*; the person can ask again later. |

## Prerequisites

Some tools require Workspace (Planner, for example). A request for such a tool from someone without Workspace comes
with its own Workspace request, and the review shows *Separate prerequisite approval: workspace*.

- Approving the tool first leaves it *Waiting for prerequisite approval*; it is enabled as soon as Workspace is.
- Each request needs a decision from someone allowed to decide **that** inbox. An administrator of the tool cannot
  approve Workspace for the person unless they also administer Workspace.

## States

| State | Meaning | Open for review |
|---|---|---|
| *Awaiting approval* | Nobody has decided yet | Yes |
| *Waiting for prerequisite approval* | Approved, waiting for a tool it needs | Yes |
| *Finishing approval* | The approval is being applied | No |
| *Approved*, *Declined*, *Withdrawn*, *Expired* | Closed | No |
| *Needs review* | The approval could not be applied because the account changed meanwhile (for example it was disabled); decide again | Yes |

## Rules the server applies

- A request expires after 30 days without a decision.
- One open request per person and tool: asking again while one is open does not add another.
- The decision is checked again when it is applied: an account that was disabled or changed meanwhile ends in *Needs
  review* instead of receiving access it should not get.
- Submitting the same decision twice (for example after a network error) applies it once.
- If the request changed while you reviewed it, the decision is refused; refresh and review its current state.

Every decision is recorded in [Activity]({{ site.baseurl }}{% link docs/operating/configuration/activity.md %}).
