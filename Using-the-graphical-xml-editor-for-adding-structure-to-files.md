---
title: "Using the graphical xml editor for adding structure to files"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Using-the-graphical-xml-editor-for-adding-structure-to-files.html
summary:
---

In Avalon 4.0 you have the ability to add navigational structure to any file. This can be done by writing raw XML or by using the graphical XML editor. Examples are provided below and you can also refer to [avalon_structure.xsd](attachments/520425226/520585813.xsd) schema for detailed specifications.

To add structure using the graphical editor:

1\. Navigate to the "Structure" tab of any item and click the + sign to the right of the section. 

2\. Click edit and then select "Graphical" tab in the editor. 

3\. You will be presented with a blank item in which you can use the menu to the right to add Divs and Spans. 

{% include image.html file="521179818.png" alt="" %}

An _Item_ is the main container for the XML document.  A _Div _is used to create contained hierarchical structure that contains one or more _Spans_. You can not add time codes to _Divs_. A _Span _is used to add beginning and end times to specific parts of the file. A _label_ attribute is required on both _Divs_ and _Spans_.

Avalon items can contain many files, or sections as we call them. Each file can have only one XML document or "XML _Item".  _Each "XML item" for which structure should be added should contain at least 1 _Span_ with time codes in place. 

A simple example would be tracks on a CD. 

**Example audio work: **

Sallie Bakes a Pie with a length of 10 mins

1.  The Crust 3 mins 30 sec
2.  The Filling 5 mins 30 sec
3.  Baking 58 sec 

To create this: 

1.  In the Item box, enter the label "Sallie Bakes a Pie". The total duration of the file/section will happen automatically. 
2.  Click on the "Item" box. It will become outlined in orange and the top bar will become blue as in the image above.  
3.  Now you will see options on the right to add Span and Divs. In Sub Elements and Top Elements. 
4.  Add 3 Spans as Top Elements to "Sallie Bakes a Pie" by clicking the Span label in the Top Element section 3 times.
5.  Click on each Span box and add 3 attributes to each by clicking the labels "label, begin, end".
6.  Enter labels and times for each span
7.  Times should be entered in this format hh:mm:ss.msec 

It would look like this in the editor:

{% include image.html file="521179820.png" alt="" %}

Switching over to the Raw XML view of this structure looks like this:

{% include image.html file="521179821.png" alt="" %}

A more complex structure is shown in Raw XML below reflecting the following:

1.  Sallie Bakes a Pie
    1.  Part 1: Make and Back
        1.  The Crust 3 mins 30 sec
        2.  The Filling 5 mins 30 sec
        3.  Baking 58 sec 
    2.  Part 2: Cool and Serve
        1.  Cooling
            1.  Remove from Oven 30 sec
            2.  Cooled Enough Yet? 1 min
            3.  What About Now? 1 min
            4.  Yay, We Can Eat Pie! 1 min
        2.  Eating All the Pie 1 min 30 sec
    3.  That Ended Too Soon 10 sec
    4.  Sad Trombone 4 min 50 sec

{% include image.html file="521179822.png" alt="" %}

In the Graphical editor, Part 2 is a _Div_ with another _Div_ and _Span_ inside. The inside _Div_ also contains _Spans_.

{% include image.html file="521179823.png" alt="" %}