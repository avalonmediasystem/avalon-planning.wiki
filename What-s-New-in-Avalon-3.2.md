---
title: "What's New in Avalon 3.2"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/What-s-New-in-Avalon-3.2.html
summary:
---

Release 3.2 of Avalon brings several new features. Learn about these and how to use or configure them below.

Users of Avalon 3.1 can take advantage of these new features by [Upgrading Avalon 3.1 to Avalon 3.2](/doc/en/lb2/Upgrading-Avalon-3.1-to-Avalon-3.2.html).

For a more comprehensive list of changes, see the [3.2 release notes](https://bugs.dlib.indiana.edu/secure/ReleaseNote.jspa?version=11185&styleName=Html&projectId=10291).

## New metadata fields

*   _Bibliographic Id._ With a configurable controlled vocabulary for ID type, you can now optionally specify an identifier for the Avalon item record. In the future this will be useful for importing metadata from other sources, such as library catalogs.
*   _Language_ describes the language of the content. Only terms or codes from the [http://www.loc.gov/marc/languages/](https://wiki.dlib.indiana.edu/download/attachments/513774407/Batch%2BIngest%2BPackage%2BFormat_R3_Draft.docx?version=1&modificationDate=1389722026000&api=v2) list may be used. Entering a language term not from the list will display an error when the page is saved. The language field is also used as a facet for browsing.
*   _Physical Description_ is an optional text field where, for example, the physical item digitized for Avalon can be described.
*   _Related Item._ This optional, repeatable field provide a way to put links in the item's viewable metadata such that users can click to get to related information or items. The field has two parts–the label to be displayed in the link, and the URL that will open when the label is clicked.
*   _Terms of Use_ provide a free-form text field to describe licensing, rights, or other information users need to know about the item.

## Bulk Actions

Staff users can select multiple items and then perform any of the following actions on those items (assuming sufficient permission to do so):

*   Publish/Unpublish
*   Move to a different collection
*   Delete
*   Change access control settings, such as adding or removing a class's LTI course ID

## Dropbox subdirectories

If a collection's dropbox has subdirectories, you can now navigate to those directories when you open the dropbox from within Avalon's ingest process.

## UI Improvements and Bug fixes

## Underlying components upgraded to latest versions