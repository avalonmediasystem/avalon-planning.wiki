---
title: "Avalon LTI tool"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Avalon-LTI-tool.html
summary:
---

# Avalon as a LTI tool in a LMS

Avalon release 3 introduced Learning Tool Interoperability (LTI) capability. The purpose of setting Avalon up as an LTI tool in an LMS is to offer course-specific access and customized content verified by the LMS. All a user would need to do to access course items is to log into their LMS, click on an external tool link, and then they will be redirected to Avalon. As part of the redirect, avalon gathers [course and user information](about:blank#AvalonLTItool-lti.yml) verified by Oauth. Using the course id, avalon customizes the landing page for the user to only show items listed for that course.

# Set up Process

## Add the LMS as an [authentication provider](https://wiki.dlib.indiana.edu/display/VarVideo/Configuration+Files#ConfigurationFiles-config%2Fauthentication.yml)

The authentication settings for LTI are added to config/authentication.yml with the other authentication providers. A new parameter called "hidden" was added to keep the LTI provider from showing up at the log in screen. Here is an example LTI authentication config block: 

```
- :name: Avalon LTI Oauth
  :provider: :lti
  :hidden: true
  :params:
    :oauth_credentials:
      key: 'secret'
```

## Configure hash keys

There are more lti configuration options in config/lti.yml, which tells avalon where to look for user, class and lms information in the hash received from the LMS. These are the default values that are hard-coded into our version of the [gem omniauth-lti](https://github.com/avalonmediasystem/omniauth-lti/blob/master/lib/omniauth/strategies/lti.rb#L31). You'll only need to add the lti.yml if any of these values are different for your LMS.  You might want to follow [this recipe](/doc/en/lb2/Using-a-single-value-for-LTI-course-context-id-name-and-label-VOV-2993-.html) for choosing values to avoid confusion in the interface.

```
---
<tool_consumer_instance_guid>:
  :uid: :user_id
  :email: :lis_person_contact_email_primary
  :context_id: :context_id
  :context_name: :context_label
```

## LMS/CMS Specific Setup Instructions

The next step is to go into your LMS or CMS and create a link to the avalon LTI.

### Sakai

To add an external tool to a course, go to site setup on the sidebar then check off the box for one of the external tools. We already named one "Avalon".

{% include image.html file="517243009.png" alt="Adding external tool to sidebar" %}

It will then show up in the side bar.

{% include image.html file="517243007.png" alt="Sidebar" %}

Click on it and select the edit button in the upper left hand corner. We used the following settings (replacing <avalon ip address> with your url):  

{% include image.html file="517243011.png" alt="External Tool Configuration" %}

Check the boxes to release the name and email address to the external tool. If these aren't checked, students logging in the first time through sakai will receive an error message.

{% include image.html file="518455417.png" alt="" %}

### Blackboard

### Canvas

Canvas allows for the specification of global as well as course-specific LTI providers. From either the Global or the Course Settings, click _Apps_, then _View App Center _to reveal the _Add New App_ button.

{% include image.html file="517799949.png" alt="" %}

Clicking that button reveals the LTI app configuration panel.

{% include image.html file="517799950.png" alt="" %}

The parameters are similar to those entered for Sakai or Blackboard.