---
title: "Interface configuration"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Interface-configuration.html
summary:
---

# Labeling conventions

This documentation explains how to override the default settings so that you can customize Avalon for your own needs.

## Application title

To set the default look for the **:title **yield block in the file _app/views/layout/hydrant.html.erb_

<div class="confluence-information-macro confluence-information-macro-note">

<div class="confluence-information-macro-body">

Avalon Media System

</div>

</div>

To add additional context add a **content_for** block in the current template. The free text will be prepended to the application's default label. For example one screen (views/media_objects/_basic_metadata.erb) may be tailored to read

<div class="confluence-information-macro confluence-information-macro-note">

<div class="confluence-information-macro-body">

Ingest workflow – Avalon Media System

</div>

</div>

**Yield block for titles**

`<p><%= content_for :title do %>Search results for params[:q].sanitize<% end %></p>`

## Custom stylesheets

Avalon uses [Twitter Bootstrap](http://twitter.github.com/bootstrap/) and the [SASS precompiler](http://sass-lang.com/) to build dynamic stylesheets. Along with default [Hydra](http://projecthydra.org/)and [Blacklight](http://projectblacklight.org/) styles there are customized overrides. Local stylesheets can be found in app/assets/stylesheets.

Edit the [branding.css.scss](https://github.com/avalonmediasystem/avalon/blob/master/app/assets/stylesheets/branding.css.scss) to customize the presentation or override default styles per your needs. Styles in branding.css.scc set variables that are used in other stylesheets to override default Bootstrap and Blacklight styles. All stylesheets are imported into application.scss, which prefers branding.css.scss over the others.