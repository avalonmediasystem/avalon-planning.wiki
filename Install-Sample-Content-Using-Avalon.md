---
title: "Install Sample Content Using Avalon"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Install-Sample-Content-Using-Avalon.html
summary:
---

To help with testing the system, a batch of example content is available. Depending on the speed of your Avalon installation it will take between four and six hours to process completely. Download the [current package](http://www.avalonmediasystem.org/downloads/DemoFixturesBatch.tar.gz) to begin.

Preparation

The example fixtures require the creation of a specific collection (_Default Collection__) _and user (_archivist1@example.com_). Begin by starting up your Avalon installation. Within a browser navigate to the orange "Sign in" link in the upper right corner. Creating a new identity is done here.

{% include image.html file="516358380.png" alt="" %}

The email address should be set to **archivist1@example.com**. Remember the password so that you can log into the system to create both a collection for holding the examples as well as verifying that they loaded properly. When done, return to the home page and authenticate as [archivist1@example.com.](mailto:archivist1@example.com.)

From the global navigation enter the content manager by following the _**Manage Content**_ link

{% include image.html file="516358381.png" alt="" %}

If this is the first collection that you have created you will be prompted to _**Create New Collection**_. If you already have test content in the system, find the _**Create New Collection**_ link at the bottom of the page. This will bring up the New Collection form.

{% include image.html file="516358382.png" alt="" %}

For the name enter **Default Collection**. This is case sensitive, so be sure to capitalize both words. For the description enter a brief summary such as "Example content provided by the Avalon Media System team".

## Ingest

With the system ready to ingest the content unpack the example content into a new directory. Using the account information for the dropbox user, upload the DemoFixture directory to your Avalon server's dropbox (usually located at _/var/avalon/dropbox_). After a minute or two, the system will detect the new batch and begin ingesting the content. The next step depends greatly on the number of available processors and RAM. Avalon will convert each master into a series of streaming derivatives. Progress can be tracked in Avalon by visiting the **Default Collection**. In Avalon it should look something like the picture below when finished.

{% include image.html file="516358383.png" alt="" %}

Choosing an item will show you the current conversion process. When the green bar reaches 100% the item is ready to be played back. If problems occur during the batch ingest process follow the troubleshooting steps listed at the end.

## Troubleshooting failed batches

#### Batch is unreadable by the background process

When transferring the example content into the dropbox it is possible that permissions may get changed. The background process that processes derivatives requires write access to be able to leave an error log and / or a processing flag. If you discover a problem with the permissions the following command will repair the issue. Execute this from the dropbox directory.

`chmod -R DemoFixture/ 0755`