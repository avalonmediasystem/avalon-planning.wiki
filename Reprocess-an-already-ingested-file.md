---
title: "Reprocess an already ingested file"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Reprocess-an-already-ingested-file.html
summary:
---

<div class="confluence-information-macro confluence-information-macro-information">

<div class="confluence-information-macro-body">

This recipe applies to Avalon 3.2 and higher.

</div>

</div>

In order to reprocess an already ingested file, you need to have the original master file at the place specified by it's file_location which can be different than it's absolute location.  See [Master and Derivative File Locations](/doc/en/lb2/Master-and-Derivative-File-Locations.html) and [Master File Management](/doc/en/lb2/Master-File-Management.html) for more details on this.

```
mediaobject = MediaObject.find('avalon:1')
mediaobject.parts #Will return an array of master files associated with this item
masterfile = mediaobjects.parts[0]
masterfile.file_location #Verify that the file exists and is accessible at this location
masterfile.process #This will kick off the reprocessing
```