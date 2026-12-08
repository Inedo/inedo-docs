---
title: "Upgrading to BuildMaster 6.1"
nav-title: "BuildMaster 6.1 (2018)"
order: 89
---

:::(warning) (Applies to BuildMaster v5 to v6.0 Only)
This document is intended to help you upgrade to BuildMaster 6.1. If you're using v3 or v4, please follow [Upgrading from BuildMaster v3 and v4](/docs/buildmaster/installation-maintenance/buildmaster-upgrading/upgrading-from-buildmaster-v3-and-v4) for upgrade options.
:::

BuildMaster 6.1 is the last stop for [BuildMaster's Legacy Features](/docs/buildmaster/installation-maintenance/buildmaster-legacy/buildmaster-legacy-features), as they were all removed in BuildMaster 6.2. While we plan to support BuildMaster 6.1 for the foreseeable future, we will retire support for older versions.

## Change Summary

The following table summarizes all of the changes introduced in v6.0 and v6.1.

:::(info)
If you're upgrading from v5, please note that all custom extensions must be recompiled and you will need to take care in upgrading extensions
:::

| Version | Changes |
| --- | --- |
| BuildMaster 6.0 | • .NET 4.5.2+ is required (previous installations required v4.5.0+) (major configuration change)<br>• SQL Server 2008 or higher is required for new installations (major configuration change)<br>• Free Edition now offers unlimited users, but all users are full administrators (major configuration change)<br>• Support for multiple license keys has been removed in favor of a single license key (major configuration change)<br>• Environment assignments to Resource Credentials are enforced during plan execution (major configuration change)<br>• Legacy plan action-operation converters in extensions are removed<br>• Existing custom extensions must be recompiled with the latest SDK after upgrading to Inedo.BuildMaster.SDK v6; see Upgrading extensions (major configuration change)<br>• Legacy features are now hidden by configuration (major configuration change)<br>• Deployment plan templates are renamed to Modules<br>• New UI styling that should still be familiar to v5 users<br>• Application import & export (new feature)<br>• Support for Inedo SDK (new feature)<br>• Native API endpoints that were deprecated in v5 have been removed |
| BuildMaster 6.1 | • Add Git repository monitors and hooks (new feature)<br>• Add variable value renderers (new feature)<br>• Add CI Badge API (new feature)<br>• Add opt-in Loupe integration (new feature)<br>• Rename "release packages" to "builds" (major UI change)<br>• Change to Legacy BuildMaster SDK |

## Upgrade Process { #upgrade-process }

You can only upgrade from BuildMaster v5 or BuildMaster v6.1. To upgrade from one of these versions:

1. Download and run the Inedo Hub from [my.inedo.com/downloads](https://my.inedo.com/downloads) or use the latest [traditional installer](https://my.inedo.com/buildmaster/versions#v6.1)
2. Remove old (5.x) extensions as appropriate
    - Reasons why you need to remove extensions:
        - If the extension shows an error message, stating it failed to load for any reason. Remove it and reinstall `{ExtensionName}`Legacy or `{ExtensionName}`.
        - If the extension shows a higher installed version than the available version. Remove it and reinstall `{ExtensionName}`Legacy or `{ExtensionName}`.
    - See [upgrading extensions](#upgrading-extensions) for more information.
3. Install the 6.1 extensions

### Risk Mitigation { #risk-mitigation }

Although the risks vary depending on the version you're upgrading from, you should take the following precautions to avoid downtime:

- Make sure your BuildMaster database has been backed up before upgrading
- Make sure your Encryption Key is backed up before upgrading
- Ensure that the installation's \Extensions directory is backed up before upgrading

### Rollback { #rollback }

Because there are database changes, a roll back will require uninstalling BuildMaster, and then [restoring your BuildMaster instance](/docs/installation/backing-up-restoring).

## Upgrading Extensions { #upgrading-extensions }

Extensions in BuildMaster v6 can now be compiled against the [Inedo.SDK](/docs/inedosdk). This also means that existing extensions need to be recompiled against the Inedo.BuildMaster.SDK 6.0, or if no legacy features are used, the latest Inedo.SDK package from NuGet. If the intent is to upgrade to v6.2, the Inedo.SDK must be referenced as the Inedo.BuildMaster.SDK will be removed.

:::(warn)
Because of this, **customers that still use any legacy plans, build importers, source control providers, or issue tracking providers must download the `{ExtensionName}`Legacy extension in addition to the {ExtensionName} extension counterpart**. The complete list of available legacy extensions is here:
:::

- TFSLegacy
- JiraLegacy
- TeamCityLegacy
- MercurialLegacy
- JenkinsLegacy
- FTPLegacy
- AzureLegacy
- AmazonLegacy
- YouTrackLegacy
- NuGetLegacy
- WindowsLegacy
- InedoCoreLegacy

Any `{ExtensionName}`Legacy extensions will be removed in v6.2.

### Which NuGet Package Should I Choose?

Extensions that implement legacy features (e.g. legacy plan actions, source control providers, issue tracker connections, database connections) must use v6 of the Inedo.BuildMaster.SDK. Database calls (i.e. `DB.`) or references to strongly-typed tables names (i.e. `Tables.`) are also not available in the Inedo.SDK since it is shared between multiple products. Support for shared/common objects (e.g. servers, roles) is supported via the [`SDK` class](https://sdkdocs.inedo.com/sdk/inedosdk/inedo/sdk).

If no legacy features are used and no specific database calls are required, the extension should use the latest Inedo.SDK NuGet package. The complete list of Inedo.SDK supported classes can be found in the [Inedo SDK Reference](/docs/inedosdk).

### Upgrading Extensions

Upgrading a pre-v6 extension (whether using the Inedo.BuildMaster.SDK or Inedo.SDK) requires the following:

- The target framework must be set to .NET 4.5.2 at a minimum
- For Inedo.BuildMaster.SDK: Upgrade the SDK NuGet package to v6.0.0 (this will also install Inedo.SDK as a dependency)
- For Inedo.BuildMaster.SDK or Inedo.SDK: Upgrade the Inedo.SDK to the latest version
- NuGet will automatically reference the following packages, ensure they are set to **CopyLocal=false** and **SpecificVersion=false** in the project properties:
    - `BuildMaster.Web.Controls` *(Inedo.BuildMaster.SDK only)*
    - `BuildMasterCore` *(Inedo.BuildMaster.SDK only)*
    - `Inedo.Agents.Client`
    - `Inedo.ExecutionEngine`
    - `Inedo.SDK`
    - `InedoLib`
- To resolve most compiler errors that you will receive on NuGet package upgrade, the <kbd>ALT</kbd>+<kbd>SHIFT</kbd>+<kbd>F10</kbd> keyboard shortcut that brings up the Light Bulb will quickly apply the appropriate `using` statements

### Class & Namespace Changes

- `PromotionContext` no longer implements `IGenericBuildMasterContext`. While never documented as doing so, explicit casts to this interface must be removed
- All helper classes marked with `System.ObsoleteAttribute` in the pre-v6 SDK have been removed in v6. Most replacements to `InedoLib.Util.` are found in `InedoLib.AH`
- `ILogger.Log()` extensions (e.g. `LogDebug`, `LogError`) accepted a format string in v4.X which was deprecated in v5.0, and now removed in v6.0; use `string.Format()` inside the `Log()` call instead

| Pre-v6 Type Name | v6 Replacement |
| --- | --- |
| `PromotionRequirementBase` | `Inedo.Extensibility.PromotionRequirements.PromotionRequirement` |
| `PromotionRequirementEditorBase` | `Inedo.Extensibility.PromotionRequirements.PromotionRequirementEditor` |
| `DeprecatedInBuildMasterVersionAttribute` | `System.ObsoleteAttribute` |
| `Util.Agents` | Use `context.GetAgent()` instead |
| `Util.Artifacts` | Use `Artifact` class |
| `SourceControlFileFolderPicker` | `Inedo.Web.ScmBrowserTextBox` or `Inedo.Web.FileBrowserTextBox` |
| `Inedo.BuildMaster.OtterScriptSymbolComparer` | `Inedo.ExecutionEngine.OtterScriptSymbolComparer` |
| `Inedo.BuildMaster.Mapping.ICustomArgumentMapper` | `Inedo.ExecutionEngine.Mapping.ICustomArgumentMapper` |
| `Inedo.BuildMaster.IssueTrackerConnections.IssueSources` | `Inedo.Extensibility.IssueSources` |
| `Inedo.BuildMaster.IssueTrackerConnections.IIssueTrackerIssue` | `Inedo.Extensibility.IIssueTrackerIssue` |
| `SuggestibleValue` | `Inedo.Web.SuggestableValue` (note the spelling change) |
| `InedoLib.Util.WriteJson(TextWriter, object)` | `Newtonsoft.Json.JsonSerializer.CreateDefault().Serialize(TextWriter, object)` |

#### Legacy SDK Change in BuildMaster 6.1 { #sdk }

There is one possible breaking change between v6.0 and v6.1 of the BuildMaster SDK: `ExecutionsFailedEvent` was renamed to `ExecutionFailedEvent`. In the unlikely event that this event code was consumed by an extension, it must be updated to drop the "`s`", and reference the newly added `ExecutionId` event detail.

:::(info)
The Inedo SDK (available since v6.0) is not affected, and extensions built against it do not require updates. However, the Inedo.SDK v1.1 version is [available from NuGet](https://www.nuget.org/packages/Inedo.SDK/) going forward.
:::

## BuildMaster 6.1 Change Details

### BuildMaster 6.1 Behavior Change: Resource Credentials' Environment Usage { #credentials }

In this version, when a Resource Credential is assigned to an environment, all deployment targets that reference the credential must be associated with that environment, otherwise a runtime error occurs.

### BuildMaster 6.1 Behavior Change: Hiding Legacy Features { #legacy }

In this version, legacy features are hidden from the UI unless configured to be shown on the Advanced Settings page via the **Legacy.{FeatureName}** settings. In this version, legacy features are hidden from UI unless configured to be shown on the Advanced Settings page via the Legacy.{FeatureName} settings. Also, the configuration values are automatically set when you access the Administration dashboard > Legacy Features and run the detection mechanism.

### BuildMaster 6.1 Free Edition Licensing Changes { #licensing }

Prior to version 6.0, BuildMaster Free included 5 users, 10 applications, and 5 servers. As of v6.0, BuildMaster Free is now unlimited in terms of users, applications, and servers, but all anonymous users are granted "view-only" privileges, and all authenticated users act as full administrators (i.e. all users have all privileges granted to them, and restrictions are ignored).

:::(warn)
**Important**:

Free Edition users who make their instance available to the Internet should be aware that this change will turn their BuildMaster instance into a public instance where applications, releases, and execution data can be viewed by any user with access to the web application.
:::

Existing free users who are negatively affected by this change can use the contact form to have a new key sent to them, which will effectively be a 5-user key with no server or application restrictions.

### BuildMaster 6.1 Multiple License Key Support Removed { #license-keys }

:::(warn)
**Important:**

Make a note of your current license key before upgrading in case the last license key you added does not match the one you are currently using.
:::

Multiple license key support is removed in this version. When upgrading, BuildMaster will use the most recently added and activated license key as the single license key, and references to all others will be removed. If the wrong key is selected as the only key, you will need to log into [MyInedo](https://my.inedo.com) if you have not made a note of the current key.

### BuildMaster 6.1 Feature: Rename "Release Packages" to "Builds" { #builds }

This is effectively a UI-only change. While API arguments or properties that reference packages should be considered deprecated, any non-native endpoint that references them (e.g. `/packages/deploy`, `packageId` or `packageNumber`) will still accept and return those properties. In the future, `buildId` and `buildNumber` should be used.

Compatibility with the Native API may break in this case, however, most endpoints referenced builds originally.

For a word from Inedo's founder on the reasoning behind this change, check out his latest [blog article](https://blog.inedo.com/blog/getting-back-to-builds).

### BuildMaster 6.1 Feature: Repository Monitors & Hooks { #ci }

Support for monitoring Git repository changes at custom intervals and custom plans to be executed as soon as they are detected, providing far more than was possible in the existing legacy build triggers. In addition, support for accepting incoming webhook events from GitHub and GitLab has been added. See the [documentation](/docs/buildmaster/builds-continuous-integration/buildmaster-builds#continuous-integration) for more information, examples, and the [Git extension wiki](https://github.com/inedo/inedox-git/wiki) for hook configuration of a specific host.

### BuildMaster 6.1 Feature: Custom Variable Value Rendering { #variable-value-renders }

Support for rendering a release or build configuration variable with custom HTML. See the [documentation](/docs/buildmaster/otterscript-execution-engine/buildmaster-variables#value-renderers) for more information and examples.

### BuildMaster 6.1 Feature: CI Badges { #badges }

Support for generating CI badges and links using the CI Badge API. See the [API documentation](/docs/buildmaster/reference/api/buildmaster-ci-cd-continuous-integration-server-badges) for more information and examples.

### BuildMaster 6.1 Feature: Customer Experience & Improvement Program { #ceip }

Inedo has partnered with Gibraltar Software to integrate Loupe into our products as part of our customer success initiative. This program is known as the Customer Experience Improvement Program (CEIP) and provides several benefits to both Inedo and our customers.

This feature is disabled by default in all existing and new installations. Visit the [documentation](/docs/installation/logging/diagnostic-center#ceip) to learn how to opt-in and more about what kind of data is collected and how Inedo uses it.