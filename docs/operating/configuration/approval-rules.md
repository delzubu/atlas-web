---
title: Approval rules
parent: Configuration
grand_parent: Operating Atlas
nav_order: 5
---

# Approval rules

Approval rules decide [access requests]({{ site.baseurl }}{% link docs/operating/configuration/access-requests.md %})
without an administrator, from what the person's sign-in proves: the domain of their verified email, or their membership
of a Microsoft Entra group. A rule either approves at once or sends the request to manual review. Only tenant
administrators see **Administration → People and access → Approval rules**.

![Approval rules with two rules]({{ site.baseurl }}/assets/images/configuration/rules.webp)
*Sample data.*

## Workflow

1. Select **Add rule**, or **Duplicate** an existing one (the copy appears below it, named *… (copy)*).
2. Fill in the rule's fields (below).
3. Put the rules in order with **Move up** and **Move down**. **Remove rule** takes one out.
4. Select **Save rules**. Everything on the page is a draft until then: **Cancel changes** goes back to the saved rules,
   and leaving the page asks before discarding the draft.

Saving needs the [administration lock]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#the-administration-lock)
open. If another administrator saved the rules meanwhile, your save is refused; reload, then redo your change.

## How rules are evaluated

When a person submits a request, the rules for that request's target run from top to bottom:

1. Rules that are not **Enabled**, or whose **Approval target** is another tool, are skipped.
2. The first rule whose condition matches decides: **Approve automatically** approves the request with the rule's role;
   **Require manual review** leaves it for an administrator.
3. If no rule matches, the request waits for an administrator.

Safety rules:

- The sign-in evidence must be recent (verified within the last ten minutes). Otherwise the request goes to manual review.
- For a Microsoft group rule, if the person's sign-in did not carry their complete group list (Microsoft sends no groups,
  or too many to list), evaluation **stops at manual review**. It does not fall through to a later, weaker rule.
- Just before the approval is applied, the rule set and the evidence are checked again. If the rules changed or no longer
  match, nothing is granted automatically.
- A rule never re-enables a disabled account, never replaces an existing account bound to someone else, never makes
  anyone a tenant administrator, and never gives project grants inside Workspace.
- A tool approved by a rule comes with its
  [defaults]({{ site.baseurl }}{% link docs/operating/configuration/defaults.md %}), as with any grant. Prerequisites
  still need their own approval, which a Workspace rule can give.

## Fields

| Field | Meaning | Validation |
|---|---|---|
| **Name** | A label for administrators | Required, 1 to 120 characters |
| **Enabled** | Whether the rule takes part. Turn a rule off to keep it without effect. | On or off |
| **Approval target** | **Atlas account** (account requests) or one tool (requests for that tool) | One of the deployment's tools |
| **Condition** | **Verified email domain** or **Microsoft Entra group** | One of the two |
| **Email domain** | Shown for a domain rule. Matches when the part after `@` of the verified email is exactly this domain; subdomains do not match. | Required. Lower case, letters, digits, dots and hyphens, ending in a dot and a top-level domain (for example `example.com`) |
| **Microsoft tenant ID** | Shown for a group rule. The directory the person must sign in from. A Google sign-in, or a Microsoft sign-in from another directory, skips the rule. | Required. A GUID in lower case (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`) |
| **Group object ID** | The Entra group whose members match. | Required. A GUID in lower case |
| **When matched** | **Approve automatically** or **Require manual review** | One of the two |
| **Granted role** | Shown for a tool. The role an automatic approval gives. Account rules always give the Atlas suite as *reviewer*. | One of reader, reviewer, writer, admin |

The whole list is limited to 50 rules. Every save is recorded in
[Activity]({{ site.baseurl }}{% link docs/operating/configuration/activity.md %}) as `rules_update`.

## Patterns

- **Everyone at one domain gets an account**: target *Atlas account*, domain condition, *Approve automatically*.
- **One team gets a tool**: target the tool, a group condition with that team's group, *Approve automatically*, role
  *writer*. Add a rule for Workspace too, so the prerequisite does not wait.
- **Look closer at one group**: put a *Require manual review* rule for that group **above** a broader approving rule;
  the first match wins.
