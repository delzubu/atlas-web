---
title: Modules and the deploy key
parent: Configuration
grand_parent: Operating Atlas
nav_order: 13
---

# Modules and the deploy key

A **module** is an app of an edition project that runs on its own Function App and joins this deployment: it signs
people in through this Identity, appears on Atlas home and in Administration, and reads what its apps declare. Tenant
administrators manage modules on **Administration → Integrations → Modules**. Every action on this page needs the
[administration lock]({{ site.baseurl }}{% link docs/operating/configuration/sign-in.md %}#the-administration-lock)
open.

![Modules with the deploy key]({{ site.baseurl }}/assets/images/configuration/modules.webp)
*Sample data.*

There are two ways a module joins:

| Way | Who does it | Result |
|---|---|---|
| **Deploy-time registration** | The edition's deploy, with this deployment's deploy key | Registered **and active** at once, with its web clients and service client |
| **Register from file** | A tenant administrator, with the registration file the edition's deploy wrote | Registered, **inactive** until you activate it |

## The deploy key

The deploy key lets an edition's deploy register its modules here by itself.

1. Select **Create deploy key** once. It is shown with **Copy**.
2. Put it in each edition's settings as `ATLAS_DEPLOY_KEY`.
3. It stays the same across deploys. **Show** displays it again; **Hide** covers it.
4. **Recreate…** replaces it after you type `recreate`. Editions holding the old key can no longer register until their
   settings have the new one; modules already registered keep working.

The key is stored sealed with the deployment's secrets key, and only its hash is used to check a deploy. An operator can
do the same with `atlas-admin deploy-key status|create|show|recreate`.

When a deploy registers a module **for the first time**, every tenant administrator without a grant for it gets it with
the role *admin*. That happens once; everyone else gets it on
[People]({{ site.baseurl }}{% link docs/operating/configuration/people.md %}) or through requests.

A deploy is refused when it tries to take a core app or client id, to give its service client scopes that do not start
with `internal:`, to register a web client that is not one of its modules', or to take over an existing client of
another kind.

## Registering from a file

![Registering an edition from its file]({{ site.baseurl }}/assets/images/configuration/modules-register.webp)
*Sample data.*

1. Select **Register from file…**, then upload the file the edition's deploy wrote (`.build/registration.json`) or
   paste it under **Or paste it**.
2. Check the **Review**: each module with its API and web app address, the **Web clients** it signs in with, and its
   **Service client**.
3. Select **Register**. Missing web clients are added; existing ones are kept as they are.
4. If the service client is new, its secret is shown **once**: copy it into the edition Function App's
   `ATLAS_SERVICE_CLIENT_SECRET` setting (with `ATLAS_SERVICE_CLIENT_ID`), then confirm **I have copied it**. If the
   client exists but lacks a scope the file asks for, add it on
   [OAuth clients]({{ site.baseurl }}{% link docs/operating/configuration/oauth-clients.md %}).
5. Select **Activate** on the module once you have checked it.

The **service client** is the confidential client the edition's Function App uses to check sign-ins and to read, for the
person it serves, only what its apps declare (settings, stored credentials, a Microsoft Graph token).

### What the file must contain

| Part | Rule |
|---|---|
| Format | JSON, `"format": "atlas-registration"`, version 1 (*This is not an Atlas registration file* otherwise) |
| Module id | Lower-case letters, digits and hyphens; must not clash with what the installed catalog already has |
| Label | Not empty |
| Order | A whole number |
| Lists of app ids (what it uses or requires) | Lists of app ids |
| Service id and scopes | The service id is an id; every scope starts with `<service id>:` |
| Web client | A non-empty client id |
| Documents | A list of `{type, folder, …}` |
| API and web app addresses | Plain `https://` addresses (no credentials, query or fragment), or for the web app a path on the suite's website |
| Service client | May ask only for `internal:` scopes (*The service client in this file is malformed* otherwise) |
| Unknown fields | Refused |

## Module states

| State | Meaning |
|---|---|
| **Active** | Its apps, scopes and token audience are part of the deployment. People who have access see it |
| **Inactive** | Registered but adds nothing: no app, scope or token audience. The Admin home shows *… is registered but inactive* |

| Action | Effect |
|---|---|
| **Activate** | Checks that its web client is registered and that the apps it requires are served by this deployment, then turns it on |
| **Deactivate** | Its apps disappear from the deployment for everyone. Its registration and people's access records stay; the edition's resources are not touched |
| **Remove…** | Deletes the registration after you type its id |
| Registering a changed module again by hand | Makes it inactive again (another address, a new catalog entry), so what you reviewed is what runs. The edition's next deploy activates it again |

People still need access to a module's app, given like any other app, before they see it. Its defaults, settings and
access are then managed on its entry under [Apps]({{ site.baseurl }}{% link docs/operating/configuration/app-access.md %}).
