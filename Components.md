---
title: "Components"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Components.html
summary:
---

# Avalon

* * *

## Hydra-head

## Blacklight

## Avalon groups manager

<s>Avalon groups manager lives under /admin. Only users in the group admin_policy_object_editor can access this page. Groups are stored in config/role_mapper_[environment].xml </s>

<s>One can use RoleControls (lib/role_controls.rb) to add/remove groups or add/remove/mass assign users to a group. RoleControls uses RoleMapper from the hydra-access-controls gem.</s>

**[This needs be updated for R2 to reflect the new groups]**

## Authentication

### CAS

CAS (Central Authentication Service) is a single-sign on service that is run at IU and other institutions.  Indiana's implementation of Avalon currently uses CAS for login.  Notes on can be found at [CAS implementation notes](/doc/en/lb2/CAS-implementation-notes.html)

# Matterhorn modules

* * *

## Processing pipeline

Matterhorn is used to process media files sent from Avalon. Processed files can then be distributed to streaming server, download service or back to Avalon.

Files are sent to different workflows depending on their types. For example, video is sent to the workflow defined in` felix/etc/workflows/Avalon.xml`. This file contains operations that will be applied to a video file, including encoding, generating thumbnails, extracting audio and distributing.

[More information](/doc/en/lb2/Matterhorn-processing-pipeline.html)

## Avalon distributing module

This module sends media information from Matterhorn back to Avalon, including stream link, mediainfo (eventually), etc..

# Rubyhorn

* * *

Rubyhorn is a ruby gem that wraps Matterhorn's web services.  Rubyhorn is used to send files to Matterhorn and get information out of it.

# MediaElement

* * *

[MediaElement.js](/doc/en/lb2/MediaElement.js-player.html) replaces the Engage player in R2 of the Avalon platform. 

# Streaming servers

* * *

Red5 is a default reference implementation for testing Avalon functionality. Additional support is provided for Adobe Media Server, which will be the production service at Indiana University and Northwestern University.