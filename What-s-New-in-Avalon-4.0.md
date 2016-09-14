---
title: "What's New in Avalon 4.0"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/What-s-New-in-Avalon-4.0.html
summary:
---

Release 4.0 of Avalon brings several new features. Learn about these and how to use or configure them below.

## Structural Metadata

*   Navigation by structure: jump to point on the timeline

*   Create structure: via resource description form and batch; structure can be added at the file level (what is now called a section)

*   includes segment label

*   hierarchy

*   time offset

*   Edit structure via resource description form

## Avalon Transcoding API - Active Encode

*   Dependency Simplification - Create a transcoding API to support use of alternative transcoding engines
*   [More details about Avalon's use of ActiveEncode](/doc/en/lb2/ActiveEncode.html)

## Wowza Support

*   Wowza integration with Avalon's authorization
*   Instructions for using Wowza as the streaming server for Avalon: [https://github.com/avalonmediasystem/wowza-avalon](https://github.com/avalonmediasystem/wowza-avalon)

## New Metadata Fields

*   Notes: Various types of notes, configurable through a controlled vocabulary, can be entered manually or imported from MARC records either through batch ingest or through the resource description editing page. Examples include: Awards, Bibliographical/Historical Notes, Creation/Production Credits, Language Notes, Performers, Statement of Responsibility, Venue/Event Date
*   Other Identifiers: Various types of identifiers, configurable through a controlled vocabulary, can be entered manually or imported from MARC records either through batch ingest or through the resource description editing page. Examples include:Catalog Key, OCLC, LCCN, Issue Number, Matrix Number, Music Publisher/Label, Videorecording Identifier, Other
*   Table of Contents

## Hydra 8

*   Latest versions of Fedora 3 backed Hydra dependencies 
*   Starts to prepare Avalon for transition to Fedora 4

## Accessibility Phase One

*   Navigation of web page elements with screen reader and tab key

*   Using player controls with keyboard

## oEmbed Support

*   Avalon provides an oEmbed service with autodiscovery headers on item pages

## Canvas LTI integration improvements

*   Avalon provides LTI urls for direct access to item or sections when used with a Course Management System

## Offset URLS

*   Avalon users can now use special URLs to jump to specified points within video or audio files. The convention used is that recommended by the W3C for [MediaFragments](http://www.w3.org/TR/media-frags/). The syntax is ?t=hh:mm:ss.ss where hours and minutes are optional. Here are some examples:

[https://pawpaw.dlib.indiana.edu/media_objects/avalon:sample-beginning-responsibility-lunchroom?t=90](https://pawpaw.dlib.indiana.edu/media_objects/avalon:sample-beginning-responsibility-lunchroom?t=90)

[https://pawpaw.dlib.indiana.edu/media_objects/avalon:sample-beginning-responsibility-lunchroom?t=1:30](https://pawpaw.dlib.indiana.edu/media_objects/avalon:sample-beginning-responsibility-lunchroom?t=90)

[https://pawpaw.dlib.indiana.edu/media_objects/avalon:sample-beginning-responsibility-lunchroom?t=00:01:30.00](https://pawpaw.dlib.indiana.edu/media_objects/avalon:sample-beginning-responsibility-lunchroom?t=90)

## Streaming file locations

*   Avalon now provides more flexibility regarding the file locations of streaming derivatives
*   [More details about the changes to streaming derivative file locations](/doc/en/lb2/Streaming-derivatives-file-locations.html)

Users of Avalon 3 can take advantage of these new features by [Upgrading to Avalon 4.0](/doc/en/lb2/Upgrading-Avalon-3.3-to-Avalon-4.0.html).