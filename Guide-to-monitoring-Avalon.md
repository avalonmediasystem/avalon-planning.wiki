---
title: "Guide to monitoring Avalon"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Guide-to-monitoring-Avalon.html
summary:
---

<div class="confluence-information-macro confluence-information-macro-note">

<div class="confluence-information-macro-body">

This documentation is for Release 5.x, 4.x and 3.x. For the Release 2 version of this page, see [v.7](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=517669580).

</div>

</div>

The Avalon web application provides a status monitoring page at `/about/health`. It reports on the current status of each of Avalon's major components:

*   Fedora
*   Solr
*   the database connection (MySQL, Oracle, etc.)
*   Opencast Matterhorn
*   Mediainfo
*   the RTMP streaming server (Adobe Media Server or Red5)

The HTML view of the page simply provides a list of services and a badge reading **OK** or **Error** (along with any service-provided error messages), and a link to click through for a detailed view of each service. By appending `.xml`, `.json,` or `.yaml` to the URL (e.g., `/about/health.json`), you can retrieve a machine-readable status report that can be parsed and acted on by any number of enterprise monitoring tools.

The main `/about` page (also retrievable as `.xml`, `.json,` or `.yaml`) provides much more information about the system, including Fedora/Solr/Database configuration info, a full list of Matterhorn services and status, and a complete list of installed Ruby gems (and versions) required by Avalon.

To retrieve the same report from the command line instead of via HTTP:

```
$ cd /var/www/avalon/current

# Concise service health/status report:
$ bundle exec rake about:health[format]
# Full configuration report:
$ bundle exec rake about:report[format]
# (where format is xml, json, or yaml)
```