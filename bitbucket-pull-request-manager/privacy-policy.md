---
layout: default
title: Privacy Policy - Bitbucket Pull Request Manager
---

# Privacy Policy

**Bitbucket Pull Request Manager**

Last updated: December 11, 2026

Binary Core ("we", "the Developer") provides the Bitbucket Pull Request Manager plugin (the "Plugin") for JetBrains IDEs. This Privacy Policy describes how the Plugin handles your data.

## Data the Plugin handles

The Plugin connects to your Bitbucket Cloud or Bitbucket Server/Data Center instance to display and manage pull requests. To do so, it processes:

- **Authentication credentials**: OAuth tokens (Bitbucket Cloud) or personal access tokens / credentials (Bitbucket Server) that you explicitly provide.
- **Repository and pull request data**: retrieved from your Bitbucket instance to display it inside the IDE.
- **Plugin settings**: server URLs, display preferences, draft comments, and review state per project.

## How your data is stored

- All credentials are stored **exclusively on your machine** using the JetBrains IDE's built-in password safe (PasswordSafe), encrypted by the IDE platform.
- Settings, drafts, and review state are stored locally in the IDE's configuration directories.
- No data is transmitted to the Developer or any third party other than the Bitbucket instance you configure.

## What the Plugin does NOT do

- **No telemetry**: the Plugin does not collect or transmit usage statistics, analytics, or telemetry of any kind.
- **No crash reporting**: no error reports are sent to the Developer or third-party services.
- **No tracking**: the Plugin does not track your behavior, keystrokes, or coding activity.
- **No third-party sharing**: your credentials and data are never shared with anyone other than the Bitbucket server you explicitly configured.

## Network communication

The Plugin only makes network requests to:

1. The Bitbucket Cloud API (`api.bitbucket.org`) or the Bitbucket Server/Data Center URL you configure, strictly to perform the pull request operations you initiate or the background notification polling you can disable in settings.
2. Bitbucket's OAuth endpoints, only during the authentication flow you initiate.

## Data retention and deletion

You can remove all stored data at any time by:

- Removing credentials in the Plugin's settings page or via the IDE's password safe settings.
- Uninstalling the Plugin and deleting the IDE's configuration directory entries for the Plugin.

## Changes to this policy

If this policy changes, the updated version will be published with the Plugin's release notes on JetBrains Marketplace.

## Contact

For privacy questions, contact the Developer at the email address listed on the Plugin's JetBrains Marketplace vendor page.
