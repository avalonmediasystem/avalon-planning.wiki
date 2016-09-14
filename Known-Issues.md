---
title: "Known Issues"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Known-Issues.html
summary:
---

<div class="confluence-information-macro confluence-information-macro-information">

<div class="confluence-information-macro-body">

This documentation is for Release 5.x. For the Release 4.x version of this page, see [v.88](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=523862783). For the Release 3.x version of this page, see [v.68](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=520426919). For the Release 1 version of this page, see [v.23](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=516163775). For the Release 2 version of this page, see [v.47](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=517669338).

</div>

</div>

### Content Creation

*   An Avalon item is created every time you choose the Create menu even if you do not associate any media or metadata with the item. Once the _Create Item_ button is clicked, there is no way to cancel the item from being created.

*   Items can be published without adding any media to them.  To keep them hidden, edit the item and then, on the Preview page, click Unpublish at the top of the item.

### Delayed Job

*   In some versions of Delayed Job, a process can go out of control and hog resources. Here are [instructions for restarting delayed job](/doc/en/lb2/Restart-Delayed-Job.html).

### Skip Transcoding

*   When using Adobe Media Server with Avalon, MP3s are unable to be played back in the application if they are uploaded using the _skip transcoding_ option.

### **File Management**

*   When using skip transcoding for single or multiple derivatives, Avalon's [master file management](https://wiki.dlib.indiana.edu/display/VarVideo/Master+File+Management) setting is applied to the highest quality derivative (or single) only. This means that if your application is set to move files to another location (removing them also from the dropbox) then only the highest quality derivative is affected - leaving other two in place.

### Group Management

*   The Manage Groups interface will allow the creation of a group name with embedded (blank) spaces, but sometimes members of that group will not have access to items in the collection. Solution: For now, don't create groups with spaces in the name–use hyphens or underscores.  

*   In the Manage Groups interface it is possible for members of group_managers to delete any Ad Hoc groups even if they are not the group creator. If you do try to delete these groups, you will receive a delete confirmation message.  

*   [{% include image.html file="http://bugs.dlib.indiana.edu/secure/viewavatar?size=xsmall&avatarId=10853&avatarType=issuetype" alt="" %}VOV-2043](http://bugs.dlib.indiana.edu/browse/VOV-2043?src=confmacro) - Changing the name of the group removes that newly named group from Collection and Item Level Access Defaults  In Progress  Renaming a group may remove permissions from collections and items. To fix this problem be sure to reapply any exceptions after the group has been renamed.

### Playback 

*   For video navigation and playback of structured segments, links jump to the closest previous keyframe boundary (keyframes are every two seconds for any Avalon transcoded materials) which can result in the previous structure link being played and highlighted until the player catches up to the correct time offset.  

*   If you are using the AMS streaming server on any desktop platform - from a paused player state, clicking the first segment link (only after a later time offset is selected) does not register. You must click it twice for it to register the correct time offset. This is an issue with RTMP playback on AMS and will be addressed in Release 5.   

*   If you are using the Red5 streaming server on any desktop platform, the player will not update to a current still image in pause mode. It will display the poster image instead.   

*   If you are using an Android or iPhone device, seeking prior to playback displays the poster image rather than a still of the current point in the video. Once playback is started, the video plays normally.

### Player Embedding

*   If you are using Internet Explorer 10, the embedded player will not go full screen.  

*   Avalon uses the HTML element **iframe** for video embedding. Embedding will not work with sites that do not support iframes.

### Markers

*   Newly created markers do not display their Time value in the tooltip that displays when the mouse cursor is over the marker icon in the media player.

[Back to Avalon Collections Guide](/doc/en/lb2/Avalon-Collections-Guide.html)