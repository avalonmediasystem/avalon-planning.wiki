---
title: "What's New in Avalon 3.3"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/What-s-New-in-Avalon-3.3.html
summary:
---

Release 3.3 of Avalon brings several new features. Learn about these and how to use or configure them below.

## MARC Metadata Import

MARC metadata can now be imported from other sources. This can be done manually through the web interface or automatically through the batch ingest process. [Learn how to configure this feature](/doc/en/lb2/Bibliographic-Import-Configuration.html).

## Ingestion of pre-transcoded derivatives with multiple quality levels

Previous versions of Avalon allowed pre-transcoded derivatives to be ingested using the skip-transcode feature of both web ingest and batch ingest. This was limited to a single quality level for each media object. In version 3.3, it is now possible to batch ingest derivatives with multiple quality levels for a single media object. Instructions are found in the [Batch Ingest](/doc/en/lb2/Batch-Ingest-Package-Format.html) guide.

## Script for recovering disk space taken up by temporary Matterhorn files

The Matterhorn transcoding and workflow engine can sometimes use up considerable disk space with temporary files that do not get deleted. A new [script](/doc/en/lb2/Maintaining-Matterhorn-Disk-Space.html) can recover that disk space.

## UI Improvements and Bug fixes

For a more comprehensive list of changes, see the [3.3 release notes](https://bugs.dlib.indiana.edu/secure/ReleaseNote.jspa?projectId=10291&version=11187).

Users of Avalon 3.2 can take advantage of these new features by [Upgrading Avalon 3.2 to Avalon 3.3](/doc/en/lb2/Upgrading-Avalon-3.2-to-Avalon-3.3.html).