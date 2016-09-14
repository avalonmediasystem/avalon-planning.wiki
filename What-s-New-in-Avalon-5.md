---
title: "What's New in Avalon 5"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/What-s-New-in-Avalon-5.html
summary:
---

Release 5.0 of Avalon brings several new features. Learn about these and how to use or configure them below.

**Organization and Sharing Features**

Create private or shareable Playlists

Add whole audio tracks or clips to playlists

**Content Ingest API**

A lightweight API for importing metadata and links to existing derivatives into Avalon.

See the [API documentation](/doc/en/lb2/Avalon-Ingest-API.html) for more information.

**Access control and metadata enhancements**

IP based access control

Grant access to items for specific periods of time

“Date digitized” field for master files and provided as an admin facet.

See the [Collections Guide](https://wiki.dlib.indiana.edu/display/VarVideo/Avalon+Collections+Guide#AvalonCollectionsGuide-AccessControl) for more information.

**More granular searching**

Searching now includes section and structure labels

**Accessibility phase 2 **

Support for ingesting/delivering captions in VTT and/or SRT files

Player shows captions when available

End user can toggle captioning on/off via player control - mouse and keyboard.

See the [Collections Guide](https://wiki.dlib.indiana.edu/display/VarVideo/Avalon+Collections+Guide#AvalonCollectionsGuide-Structure) for more information.

# 5.0.1

Release 5.0.1 is a bugfix release. The following issues were resolved:

*   Avalon's media player failed to appear on mobile device browsers
*   Captions intermittently failed to appear on the media player when enabled
*   Users would occasionally encounter error screens when searching

# 5.1.0

Release 5.1.0 is a minor feature release. Changes include:

*   Markers (labeled time offsets) available in Playlist items for annotation and navigation

*   Tools for institutions moving from [Variations](http://variations.sourceforge.net/) to Avalon  

    *   Self-service import of Variations playlist files into Avalon playlists
    *   Migration tools for system administrators to import user bookmarks in Variations to Avalon
*   Minor bug fixes

    *   Apostrophes in media object titles causing load failures

    *   Various smart phone page display tweaks and bugs

    *   Improved error handling for uploading

# 5.1.1

Release 5.1.1 is a minor bugfix release.

*   Database migration ensures tables are UTF-8
*   Public playlists now available to unauthenticated users
*   Newly created Markers show Time value in tooltip

# 5.1.2

Release 5.1.2 is a minor bugfix release.

*   When a section's file location is nil, a dash is displayed rather than an empty value
    *   This resolves an issue where the media player does not appear on media object pages containing sections with no file location values

# 5.1.3

Release 5.1.3 is a minor bugfix release.

*   The Physical Description value for an item (displayed in the Format facet) is now taken from the displayMetadata datastream rather than MODS metadata. This resolves behavior where importing a catalog record might overwrite the real physical type of the item—for example, if a catalog record includes both audio and video materials derived from the same performance.  

* * *

Users of Avalon 4 can take advantage of these new features by [Upgrading to Avalon 5.1.](/doc/en/lb2/Upgrading-Avalon-4.x-to-Avalon-5.x.html)