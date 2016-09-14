---
title: "Migration Scripts"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Migration-Scripts.html
summary:
---

General information on how the migration works and testing specific portions.

The [migration framework](http://guides.rubyonrails.org/migrations.html) we are using.

To test a specific migration script, for example: 20131218142013_add_display_aspect_ratio_to_master_file.rb, you can run:

`rake db:migrate:up VERSION=20131218142013`

or if the version number is behind the current version number and you need to rerun if it if you later discover it didn't run properly the first time, run:

`rake db:migrate:redo VERSION=20131218142013`