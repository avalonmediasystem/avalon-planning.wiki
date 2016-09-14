---
title: "What's New in Avalon 3.1"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/What-s-New-in-Avalon-3.1.html
summary:
---

Release 3.1 of Avalon brings several new features. Learn about these and how to use or configure them below.

Users of Avalon 3.0 can take advantage of these new features by [Upgrading Avalon 3.0 to Avalon 3.1](/doc/en/lb2/Upgrading-Avalon-3.0-to-Avalon-3.1.html)

A full list of changes are in the [3.1 release notes](https://bugs.dlib.indiana.edu/secure/ReleaseNote.jspa?projectId=10291&version=11169).

A video demonstration of Avalon 3.1 is available: [http://purl.dlib.indiana.edu/iudl/media/653702vw0f](http://purl.dlib.indiana.edu/iudl/media/653702vw0f)

## Use LDAP to restrict item accessibility

Avalon can now be configured to use LDAP groups for controlling access to media objects. More information can be found here: [LDAP Access Control](/doc/en/lb2/LDAP-Access-Control.html)

## Change a thumbnail after the master file is gone

Changes have been made to the way Avalon generates thumbnail images from video files. In previous versions of Avalon, thumbnails were selected from the master files used to create Avalon video objects. Starting in version 3.1, thumbnails are selected from the transcoded derivative files contained within the Avalon system. The benefit is that original video master files can be deleted to save storage space, but the ability to select new thumbnails as needed is maintained. As before this change, thumbnails can be selected during item playback, or by entering offset timestamps in the Item Edit/Manage File(s) page.

## Add a previously existing PURL or Handle to an Avalon object

In addition to automatically generating Permalinks for an Avalon object ([if configured to do so](/doc/en/lb2/Permalinks.html)), Avalon now also allows preexisting PURLs or Handles to be entered for any object and its sub parts. This is done on the Resource Description (for the item as a whole) and Manage File(s) (for an item's sub parts) Item Edit pages. Tooltips have been added to these pages to assist with this feature.

## Use Skip Transcoding for files attached from the dropbox.

In Avalon version 3.0, items with previously transcoded derivatives could be imported one by one. Avalon version 3.1 adds this same ability to the dropbox import feature. When selecting files to import from the dropbox, check the "Skip transcoding" box if all selected files have preexisting transcoded derivatives. Import any remaining items that require transcoding by performing a second import and leaving the "Skip transcoding" box unchecked.

{% include image.html file="518455333.png" alt="Skip Transcoding dialog" %}

## Public Avalon items produce more meaningful results in search engines such as Google

So the public can discover Avalon content and won't be misled by confusing page titles and descriptions in Internet search results, Avalon version 3.1 pages have been redesigned to have the right meta/microdata for SEO and now provide meaningful search results that are easy to interpret.

## Improvements to error messaging when batch ingest fails due to manifest file problems

In previous Avalon versions, batch ingest processes that failed would not generate meaningful error messages and would be difficult to recover. Version 3.1 adds meaningful error messaging to help resolve ingest problems that result from poorly formed manifest files.