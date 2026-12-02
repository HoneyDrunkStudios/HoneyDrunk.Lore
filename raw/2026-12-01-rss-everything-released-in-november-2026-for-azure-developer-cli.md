---
source: "https://devblogs.microsoft.com/azure-sdk/azure-developer-cli-azd-november-2026/"
title: "Everything released in November 2026 for Azure Developer CLI"
author: "Kristen Womack"
date_published: "2026-12-01"
date_clipped: "2026-12-01"
category: "Azure & Cloud"
source_type: "rss"
---

# Everything released in November 2026 for Azure Developer CLI

> Capture note: Readable written article extracted from direct HTTPS; navigation, comments, images and embedded media omitted. Figure-only details remain at the original URL.

Welcome to the November 2026 edition of the Azure Developer CLI (`azd`) release blog. This post covers releases [1.37.3](https://github.com/Azure/azure-dev/releases/tag/azure-dev-cli_1.37.3), [1.38.0](https://github.com/Azure/azure-dev/releases/tag/azure-dev-cli_1.38.0), [1.39.1](https://github.com/Azure/azure-dev/releases/tag/azure-dev-cli_1.39.1), and [1.40.0](https://github.com/Azure/azure-dev/releases/tag/azure-dev-cli_1.40.0). Have a question or feedback? Post it in the [Azure Developer CLI discussions on GitHub](https://github.com/Azure/azure-dev/discussions/).

**Highlights:**

* The Microsoft Foundry extension is generally available. Set up, test, and deploy hosted agents with `azd`.
* Package Logic Apps Standard projects, including custom code projects, with the new Azure Logic Apps Standard extension (preview).
* Build extensions that provide infrastructure layers for resource generation and provisioning.
* Use stable extension APIs for informational and warning messages from deployment hooks.
* `azd update` now supports machine-wide Windows x64 MSI installations from an elevated terminal.
* Get more consistent extension errors, workflow directories, and subprocess cancellation.

## New features

### 🤖 Microsoft Foundry extension is generally available

The Microsoft Foundry extension bundle (`microsoft.foundry`) reached version 1.0 and is generally available. It brings hosted agent setup, local testing with Agent Inspector, and deployment to `azd`, keeping agent and deployment configuration alongside your code in `azure.yaml`. It requires `azd` 1.37.0 or later. To get started, run `azd ext install microsoft.foundry`, or read the [Microsoft Foundry extension general availability announcement](https://devblogs.microsoft.com/azure-sdk/microsoft-foundry-azure-developer-cli-ga/) for a full walkthrough.

### ⚡ Azure Logic Apps Standard extension (preview)

The new [Azure Logic Apps Standard extension](https://github.com/Azure/azure-dev/tree/main/cli/azd/extensions/azure.logicappsstandard) (`azure.logicappsstandard`) packages [Logic Apps Standard](https://learn.microsoft.com/azure/logic-apps/single-tenant-overview-compare) projects for deployment with `azd`. Install it with `azd ext install azure.logicappsstandard`, then set `language: logicappsstandard` and `host: function` on your service in `azure.yaml`. If your logic app includes a .NET custom code project, point the `customCodeProject` property at its `.csproj` file. Special thanks to [Ronald Bosma (@ronaldbosma)](https://github.com/ronaldbosma) for proposing, building, and partnering with the team over several months to bring this extension to its [0.1.0 release](https://github.com/Azure/azure-dev/releases/tag/azd-ext-azure-logicappsstandard_0.1.0). [[#8005]](https://github.com/Azure/azure-dev/pull/8005)

### 🔌 Extension infrastructure and deployment messages

Extensions add commands and integrate with `azd` project and deployment workflows. These updates give extension authors additional infrastructure support and a stable contract for deployment messages.

* Use extension-provided [infrastructure layers](https://learn.microsoft.com/azure/developer/azure-developer-cli/layered-provisioning) to let extensions generate resources and handle provisioning. The upcoming Azure Resources extension builds on this support. [[#10823]](https://github.com/Azure/azure-dev/pull/10823)
* Return structured informational and warning messages from service `predeploy` and `postdeploy` handlers using stable v1 extension APIs. The existing beta APIs remain available for compatibility. [[#10936]](https://github.com/Azure/azure-dev/pull/10936)

### ⚙️ Updates on Windows

* `azd update` now supports machine-wide Windows x64 MSI installations from an elevated terminal when both the installed and target versions are stable. Custom installation directories are preserved, and channel changes still require the MSI installer. [[#10696]](https://github.com/Azure/azure-dev/pull/10696)

## 🪲 Bugs fixed

### Extension output and workflows

* Write extension command errors as structured JSON to stderr when JSON output is selected, keeping stdout clear for command results. [[#10861]](https://github.com/Azure/azure-dev/pull/10861)
* Honor a workflow step’s explicit `--cwd` instead of a parent working directory, preventing agent initialization from splitting project configuration across directories. [[#10763]](https://github.com/Azure/azure-dev/pull/10763)
* Stop subprocesses consistently when a command is cancelled and show clearer cancellation errors for `azd exec`. [[#10699]](https://github.com/Azure/azure-dev/pull/10699)

### Provisioning output

* Distinguish Azure AI Hubs and AI Projects from other Machine Learning workspaces in provisioning output. Contributed by [@huong8373tt-beep](https://github.com/huong8373tt-beep). [[#10803]](https://github.com/Azure/azure-dev/pull/10803)

## Other changes

* Show Awesome azd as the single template gallery in `azd` template selection. [[#10956]](https://github.com/Azure/azure-dev/pull/10956)
* Update Azure management libraries, including Container Apps v5.0.0 and App Service v6.0.0. [[#10895]](https://github.com/Azure/azure-dev/pull/10895)
* Update the bundled Bicep CLI to v0.49.2. [[#10930]](https://github.com/Azure/azure-dev/pull/10930)
* Reduce telemetry collection by omitting unsupported or unmatched hook names and removing builder image and tag collection. [[#10720]](https://github.com/Azure/azure-dev/pull/10720)
* Record bounded diagnostic information about dropped extension telemetry reports without recording rejected payload content. [[#9783]](https://github.com/Azure/azure-dev/pull/9783)

## New docs

New and updated `azd` documentation on Microsoft Learn:

* **[Microsoft Foundry evaluations extension overview](https://learn.microsoft.com/azure/developer/azure-developer-cli/extensions/foundry-evaluations-extension)** (November 3)—Define and run evaluations, manage datasets and evaluators, and inspect results from the terminal.
* **[Microsoft Foundry datasets extension overview](https://learn.microsoft.com/azure/developer/azure-developer-cli/extensions/foundry-datasets-extension)** (November 3)—Register, inspect, and manage versioned datasets in a Foundry project.
* **[Deploy to Azure Functions with Azure Developer CLI](https://learn.microsoft.com/azure/developer/azure-developer-cli/function-app-deployments)** (November 3)—Configure code or container deployments, including remote builds for Flex Consumption.
* **[Quickstart: Deploy an Azure Developer CLI template](https://learn.microsoft.com/azure/developer/azure-developer-cli/get-started)** (November 17)—Initialize, deploy, and clean up Python or .NET sample applications.
* **[Start from an existing Azure Developer CLI template](https://learn.microsoft.com/azure/developer/azure-developer-cli/start-with-existing-template)** (November 17)—Initialize a Python or .NET sample template in a new directory or the current empty directory.
* **[Deploy to an Azure Storage static website with Azure Developer CLI](https://learn.microsoft.com/azure/developer/azure-developer-cli/storage-static-website-deployments)** (November 23)—Configure the beta `storage` host to deploy static content to an Azure Storage account.
* **[Remote builds support with Azure Container Registry](https://learn.microsoft.com/azure/developer/azure-developer-cli/remote-builds)** (November 24)—Clarifies supported hosts, local fallback behavior, and the difference between container and Functions remote builds.

## New templates

Community-authored templates help you get started faster, solve real-world scenarios, and showcase best practices for deploying solutions with Azure Developer CLI.

* **[SAHAYA: Multi-Agent Relief Claim Adjudication with Microsoft Foundry](https://github.com/mohitmohan-innovator/sahaya)** by [Mohit Mohan Menon](https://github.com/mohitmohan-innovator): Five specialist agents on Microsoft Foundry, orchestrated with Microsoft Agent Framework, turn a bilingual disaster relief claim into an evidence-checked, norm-cited recommendation. A human approval gate and deterministic code backstop keep every decision with an officer.

The Azure Developer CLI template gallery continues to grow with contributions from the community. Thank you!

## 🙋‍♀️ New to azd?

If you’re new to the Azure Developer CLI, `azd` is an open-source command-line tool that helps you get your application from your local development environment to Azure faster. It provides developer-friendly commands that map to key stages in your workflow, whether you’re working in the terminal, your editor, or continuous integration and delivery.

* [Install azd](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
* **Explore templates:** Browse the [Awesome azd template gallery](https://azure.github.io/awesome-azd/templates/)
* **Learn more:** Visit the [official documentation](https://learn.microsoft.com/azure/developer/azure-developer-cli/) and [troubleshooting guide](https://learn.microsoft.com/azure/developer/azure-developer-cli/troubleshoot)
* **Get help:** Visit the [GitHub repository](https://github.com/Azure/azure-dev) to file issues or start discussions
