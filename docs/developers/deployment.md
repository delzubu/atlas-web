---
title: Deployment
parent: Developers
nav_order: 3
---

# Deployment

Deploy Core first to create the Atlas instance. It provides Identity, the launcher, and shared services. Hobby and Work deploy their own Azure Function Apps and static sites into that instance. Run each deployment from its project checkout. An edition deployment needs an existing instance and released Core packages. You can deploy it without checking out or synchronising Core source code.

## Install the deployment tools

Use Git, PowerShell, Python, Node.js and npm as described in [Development environment]({{ site.baseurl }}{% link docs/developers/setup.md %}). Install Azure CLI and Azure Functions Core Tools v4, then sign in to Azure with `az login`. For first-time Core setup, the deployer needs permission to provision resources and create role assignments, such as Owner or Contributor plus User Access Administrator. An edition deployer needs the relevant permissions on the instance and edition resource groups.

## Prepare deployment settings

Every deployment needs the selected instance’s settings. **`atlas-secrets` is required when you deploy an instance managed by the Atlas encrypted store.** A self-managed instance can use another provider or untracked `.env.<instance>` files maintained from the project’s example templates. The deploy scripts call a provider only when `ATLAS_ENV_PROVIDER` is set.

### Managed settings with atlas-secrets

1. Get authorised access to the private `atlas-secrets` repository and clone it. Install PowerShell 7.2 or later, SOPS 3.11 or later, and age. On Windows the Winget package IDs are `Microsoft.PowerShell`, `Mozilla.SOPS`, and `FiloSottile.age`.
2. Follow that repository’s README to provision the authorised age identity for this machine. Keep the private key outside the checkout. SOPS can read it from its standard key location or the file named by `SOPS_AGE_KEY_FILE`.
3. Ensure the store contains settings for the selected instance and project. For an existing hand-managed instance, follow the store’s import guide once and review the result before switching to generated files.
4. From the secrets checkout, set the two user environment variables below. Replace `<instance>` with the instance you intend to use. Open a fresh PowerShell session afterwards so the variables are available to Atlas.

```powershell
[Environment]::SetEnvironmentVariable('ATLAS_ENV_PROVIDER', (Resolve-Path './scripts/atlas-env.ps1').Path, 'User')
[Environment]::SetEnvironmentVariable('ATLAS_INSTANCE', '<instance>', 'User')
```

Use `ATLAS_INSTANCE` for new setups. `ATLAS_PROFILE` is a legacy alias supported by the backend settings loader. Pass `-Instance` explicitly to validate or deploy a different instance.

The provider writes the root and app-level `.env.<instance>` files before validation or deployment. To refresh settings independently, run the provider from the project checkout with `materialize -Instance <instance> -Project .`. Change a generated setting in the encrypted store, then materialise it again. After a deploy, the provider records newly discovered values back into the store. Review and commit the encrypted changes there.

To use your own web guide, set an HTTPS address for **Atlas guide (web address)** in Identity’s administration settings or supply `ATLAS_HELP_SITE` as the deployment default. The link appears in the in-app Help window.

## Validate the selected project

From the Core or edition checkout, replace `<instance>` with your instance name.

```powershell
./devops/deploy.ps1 -Instance <instance> -ValidateOnly
```

Validation checks the configuration without Azure calls. With a provider configured, it may refresh local settings files. Resolve missing settings or provider errors before proceeding.

## Deploy Core for the first time

Follow `INSTALL.md` and `devops/DEPLOY.md` in the Core repository for the full sequence. Prepare the Azure subscription and the Google or Microsoft Entra ID registration for your instance. Deploy infrastructure and the backend, configure the sign-in redirect URIs and bootstrap the required stores. Deploy the website, register OAuth clients and create the initial authorised user. Seed the Core library and verify sign-in and app access.

## Upgrade Core

Follow the Core deployment guide for the upgrade. Run `atlas-admin bootstrap` again when a release adds Identity storage containers, as Core 1.1.2 does for temporary Search connections. Bootstrap is safe to rerun. Identity can also create a missing known container on first use. Seed the updated Core library to make the release’s playbooks available.

Core 1.2.1 enables automatic expiry for self-registered OAuth clients in new client stores. For an existing Cosmos DB `oauth_clients` container, set **Time to Live** to **On (no default)**. Run `atlas-admin client expire-dcr` to review the backfill, then add `--apply` to give older self-registered clients their lifetime. [Identity operator reference](https://github.com/delzubu/atlas-core/blob/core-v1.5.0/apps/identity/api/README.md)

For Search in Core 1.2.0, configure the shared inference service and available models in Identity under **Administration → Settings**. Move inference settings from existing database connections before saving those connections in the new UI. If your deployment uses doc-indexer for reranking, import its updated `ui_rerank` workflow to support per-database model selection. Run `search-intake worker` on an authorised computer to process queued indexing jobs. [Core upgrade and inference details](https://github.com/delzubu/atlas-core/pull/36)

Core 1.3.3 lets people drag an Outlook message into Workspace. Atlas reads the message as the person, so declare the Microsoft Graph delegated **Mail.Read** permission on the Entra app registration and list it in `ATLAS_ENTRA_GRAPH_SCOPES`. Without it the dropped item asks the person to connect their Microsoft account.

## Set up assistants

Core 1.5.0 replaces the single assistant configuration with assistants that administrators manage in Identity. After upgrading:

1. Run `atlas-assistant bootstrap` with the instance’s settings. It creates the Assistant’s storage containers, including the run queue storage for Claude and OpenAI, and registers the agent OAuth clients for ELITEA, Claude, OpenAI, n8n (Core 1.5.1) and workflow hooks (Core 1.6.0). Run it again after each upgrade that adds a client. It exits with an error if it cannot register them. Keep the redirect addresses of every app that shows the panel on the ELITEA client.
2. If the instance used an `assistant.<instance>.json` file, run `atlas-assistant config import` once to copy its assistants into Identity. Keys stay per person. Until an assistant exists in Identity, the file remains in use.
3. Seed the Core library so the condensed Atlas skills are available to Claude and OpenAI.
4. In Identity under **Administration → Assistants**, add the assistants and use **Test** on each. Claude and OpenAI need the Atlas MCP endpoints reachable from the vendor and a key allowed to use the model and the vendor’s remote MCP feature.
5. For n8n assistants (Claude Code, Codex or your own workflow), deploy the n8n agents workflow and runner described in the operator guide, then set `ASSISTANT_BUNDLE_KEY` on the deployment so the agents can use the native Atlas skills. Add the assistant in Identity.
6. For workspace actions, Claude and OpenAI runs already use the storage queue that tool and workflow actions need. Without it, starting such an action answers that background runs are not set up. To let actions call n8n, add the workflow under **Workflow hooks** in Identity.

The chat-completions provider added in Core 1.3.5 is removed. [Assistants in Identity]({{ site.baseurl }}{% link docs/apps/identity.md %}#assistants) · [Operator guide](https://github.com/delzubu/atlas-core/blob/core-v1.6.0/docs/assistant-integration.md)

## Add Hobby or Work

1. Have an instance administrator create or retrieve the instance deploy key in Identity under **Administration → Modules → Deploy key**.
2. In your edition checkout, complete [edition setup]({{ site.baseurl }}{% link docs/developers/setup.md %}#hobby-or-work). Supply the existing instance resource group, the edition resource group and deploy key using the project’s settings contract.
3. Validate, then follow the edition’s `devops/DEPLOY.md` to run `./devops/deploy.ps1 -Instance <instance>` as the deployment owner. The edition discovers the instance’s addresses and registers its services and clients with Identity.
4. Grant the users access to the new apps. Follow the edition’s library-seeding instructions to make its playbooks and templates available, then verify the apps through the launcher.

Work 1.2.0 adds `-SyncCiSecrets` to its deploy command. After a deploy it sets the repository’s CI secret from the project’s settings, never prints the value and is skipped by `-ValidateOnly`.

Updates to one edition deploy from that edition. A Core release does not trigger an edition rebuild or deploy. Refresh the edition’s Core packages deliberately when you need a newer release.

Set `ATLAS_DEPLOY_APPS` in the edition’s instance settings to deploy a subset of its apps. For example, `mapper,npc` selects those two Hobby apps. Leave it empty to deploy all apps in the edition. If you drop a previously registered app, deactivate it in **Administration → Modules** and remove its old static files. [Edition deployment options](https://github.com/delzubu/atlas-hobby/blob/v1.1.1/devops/DEPLOY.md)

Build or install the ChatGPT and Claude Code plugins separately using the marketplace profile for your deployment. After changing which apps are deployed, check the profile’s app inventory before building the packages. [Atlas Suite marketplace](https://github.com/delzubu/atlas-plugin)
