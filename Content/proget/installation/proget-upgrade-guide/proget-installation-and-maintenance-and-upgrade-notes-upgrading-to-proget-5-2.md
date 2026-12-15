---
title: "Upgrading to ProGet 5.2 (2019)"
order: 8
---

:::(warn)
If you're using v2 or v3, see [Upgrading from ProGet v2 and v3](/docs/proget/installation/proget-upgrade-guide/proget-installation-and-maintenance-and-upgrade-notes-upgrading-from-proget-v2-and-v3) for special upgrade considerations
:::

Although ProGet 5.2 is not the latest version of ProGet, you may need to upgrade to it first if you have any [Legacy (Quirks) NuGet Feeds](/docs/proget/feeds/nuget#legacy). All NuGet feeds created prior to ProGet 5.0 are considered Legacy (Quirks) NuGet feeds, and can be migrated to normal ordinary NuGet feeds from within ProGet 5.2.

Once you've migrated your Legacy (Quirks) NuGet feeds, you will be able to [upgrade to ProGet 5.3](/docs/proget-5-3-upgrade-notes) or later.

## Change Summary

The following table summarizes all of the changes introduced in v5.0, 5.1, and v5.2. You can see what changed in v4 in [Upgrade Notes for ProGet v4](/docs/proget/installation/proget-upgrade-guide/proget-installation-and-maintenance-and-upgrade-notes-upgrade-notes-for-proget-v4).

| Version | Changes |
|---|---|
| **ProGet 5.0** | <ul><li>New UI</li><li>Webhooks</li><li>NuGet feeds support SemVer 2.0</li><li>Targets .NET Framework 4.5.2</li><li>New SDK</li></ul> |
| ProGet 5.1 | <ul><li>Support for Docker connectors</li><li>Virtual packages</li><li>Inedo Hub installer</li><li>Shared configuration</li></ul> |
| ProGet 5.2 | <ul><li>add PyPI, Debian, and Helm feed types</li><li>add APIs for Feed Management and Connector Health</li><li>add one-way replication and replication dashboard</li><li>support for Azure SQL databases</li><li>support for SQL Server on Linux</li><li>add opt-in Loupe integration</li><li>license non-compliance notifications</li><li>Bower feeds are now deprecated</li><li>Postgres database support is deprecated</li><li>Legacy NuGet/MyGet feed sync removed</li><li>Various bug fixes and enhancements</li></ul> |

## Upgrade Impact & Deprecated Features

#### PostgreSQL Deprecated (5.2)

As of ProGet v5.2, Postgres support for ProGet Docker installations is deprecated, and will no longer be supported in 5.3. You can follow [Migrating a ProGet Feed](/docs/proget/feeds/feed-overview/proget-administration-migrating-a-proget-feed) documentation.

#### Bower feeds Deprecated (5.2)

Additionally, Bower feeds are now deprecated in favor of npm, as Bower itself has been deprecated. They will likely be removed in a future version.

#### MyGet Feed Sync Removed(5.2)

While MyGet feed sync was deprecated long ago (and removed from the UI in v5.0), it has fully been removed from v5.2. It is replaced by feed replication.

### Inedo Hub Installer (5.1)

ProGet now supports installation using the Inedo Hub installer. This installer offers a simplified experience with improved logging and can manage other Inedo products as well.

The traditional and manual installers continue to remain available as alternatives, but once the Inedo Hub is used to upgrade or install a ProGet instance, the traditional installer will no longer be able to upgrade it.

### Shared Configuration (5.1)

As of ProGet 5.1.3, instances managed by either installer use a single config file for a small number of essential values instead of a duplicated app.config and web.config appSettings sections. This new config file is located in `%ProgramData%\Inedo\SharedConfig\ProGet.config`. The installers will automatically migrate settings to this file on the upgrade.

### Deprecated NuGet (Quirks) Feeds (5.0)

Creating NuGet (Quirks) feeds is no longer supported. Visit the [Legacy (Quirks) documentation](/docs/proget/feeds/nuget#legacy) to learn about migration for existing feeds.

### Inedo.SDK (5.0)

ProGet now serves extensions built against the Inedo SDK, so all custom extensions must be rebuilt before they can be used in ProGet v5.0. Learn more about [the Inedo SDK](/docs/inedosdk) by visiting the documentation. The Inedo.SDK does not have Package & Feed Adapters and uses `PackageStore` instead of `FileSystem`.

You may also need to reinstall extensions by first deleting the files in your extensions path, and reinstalling them.

## How Do I Upgrade?

On Windows, ProGet may be upgraded by running the latest Inedo Hub installer, so make sure the database gets backed up. Note that during an upgrade, some schema changes will be applied.

Linux (i.e., Docker) installations may be upgraded by pulling the latest `inedo/proget` image and restarting the container, as per the [Linux Installation Guide](/docs/installation/linux/docker-guide).

## Rollback

See [restoring your ProGet instance](/docs/installation/backing-up-restoring) for how to roll back.