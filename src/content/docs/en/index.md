---
title: Dibao Docs
description: Dibao v0.4.5 desktop and Docker installation, offline reading, plugins, backups, and developer documentation.
---

Dibao is a source-available / fair-code personal RSS recommendation reader. You choose RSS / Atom feeds; Dibao ranks, searches, and explains recommendations within those feeds. Reading data is stored on your computer or self-hosted instance.

The recommended release is `v0.4.5`. Choose the standalone Windows or macOS app, or run Docker for Web and PWA access. The 0.4 series introduced offline reading, related articles, suggestions after likes and stable pagination. In v0.4.5, articles open faster during background work, reading progress is saved more reliably, and you can resume syncing after a PWA session expires.

## Start Here

- [Quick Installation](/en/quick-install/): choose Desktop or run v0.4.5 with Docker Compose.
- [Desktop](/en/desktop-install/): three installers, tray operation, updates, data folders, and recovery.
- [Offline Reading](/en/offline-reading/): prepare Web / PWA caches, switch modes, and sync actions.
- [Reading And Related Articles](/en/reading/): related search, next-read suggestions, and article states.
- [Providers](/en/providers/): optionally connect local Ollama or an external embedding service.
- [Backup And Upgrades](/en/backup-upgrade/): preserve complete data and verify upgrade completion.
- [Plugin Installation](/en/plugins/installation/): enable official plugins or install trusted third-party ones.
- [Daily Brief](/en/plugins/daily-brief/), [Webhook](/en/plugins/webhook/), and [Full Content Selectors](/en/plugins/full-content/): bundled with official Desktop and Docker distributions, without package uploads.
- [Release Notes](/en/release-notes/): v0.4.5, v0.4.2, v0.4.1, and older releases.
- [License FAQ](/en/license/): BUSL-1.1, Change Date, and commercial licensing.

## Choose A Deployment

Desktop runs directly on Windows or Mac without deploying a server. Docker suits a NAS, home server, or VPS accessed through Web / PWA. A LAN or private VPN is sufficient; offline PWA startup requires a secure context.

Desktop databases and Docker instances are independent. Cross-deployment imports, remote-instance connections, and multi-device sync are not supported. Dibao does not provide team collaboration, official hosting, social following, or recommendations outside your feeds.

## Your Data

Feeds, articles, behavior, interest profiles, vectors, plugin data, and keys are stored in your persistent data directory. Docker defaults to `./data:/data`; Desktop stores data separately from its installation. Browser offline copies are client caches, not complete backups.

If you choose an external embedding service, Dibao sends it the text needed to generate embeddings. The provider may charge for this. Official releases send error and performance diagnostics to Sentry by default. You can turn this off during setup or in Settings.
