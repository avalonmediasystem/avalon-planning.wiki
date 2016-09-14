---
title: "Accessibility"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Accessibility.html
summary:
---

A goal of the 3.3 release was to get an accessibility assessment conducted of Avalon, in preparation for improving accessibility to an acceptable level. The initial evaluation, conducted by expert accessibility teams at IU on IU's production Avalon instance, was received on February 26, 2015–documents attached to this page.

[Web Accessibility Evaluation Report](attachments/520422790/520585338.docx)  conducted by  UITS Assistive Technology and Accessibility Centers. 

## Issues reported by IU ATAC

*   All pages are missing a declaration of the default human language. 
*   All pages have illogical heading structures. 
*   All pages have interactive content missing clear visual indication of keyboard focus.
*   All pages have interactive graphics with alternative text that is not indicative of their purposes.
*   All pages are missing methods to skip groups of content.
*   All pages are missing the “main” ARIA landmark role  
*   All pages have unlabeled form controls.
*   Most of the pages have content with low color contrast ratios.
*   Some of the pages have interactive content that are inaccessible without a mouse.
*   Some of the pages have multimedia missing alternative formats.
*   Some of the pages have identical page titles.
*   Some of the pages automatically update significant portions of their content without user interaction.
*   Some of the pages have unique interactive content with duplicate labels.

## Issue Importance (from IU ATAC)

<table>
  <tbody>
    <tr>
      <th colspan="3">
        <p>critical</p>
      </th>
      <th>
        <p>major</p>
      </th>
      <th>minor</th>
    </tr>
    <tr>
      <td colspan="3">
        <p>lack of ability to navigate media player by keyboard focus</p>
        <p>low contrast when using tabs in Firefox and IE</p>
        <p>need for alternative formats&nbsp;(like captions/transcripts)</p>
        <p>"Search" box needs to be labeled for form control</p>
        <p><span>default human language declaration is missing (DONE)</span></p>
        <p>identical page titles on application home page and search results&nbsp;</p>
        <p><span style="line-height: 1.4285715;">unique interactive content with duplicate labels - thumbnails just say thumbnail (needs alt text). Need to know helpful label.</span></p>
      </td>
      <td>
        <p>lack of clarity for alt text used on graphical links <span>(Address at IU only - footer will be institution dependent)</span></p>
        <p><span style="line-height: 1.4285715;">lack of ARIA Landmarks</span></p>
        <p>lack of skip navigation</p>
        <p>sign in appears first in tab order - (Address at IU only - should always be the first visual item)</p>
        <p>&nbsp;</p>
      </td>
      <td>
        <p>links with differing texts go to same page from the MCO homepage. (Address at IU only)</p>
        <p><span>lack of logical headings&nbsp;</span></p>
      </td>
    </tr>
  </tbody>
</table>

## Ease of Addressing

### Easily addressed

*   default language declaration (fixed already). Some campus assistive technology users have a language default that is not English. When this is not set the page is not understandable. (DONE verify in R4)
*   more >> in the facets is not easily understandable without context. This is actually fixed in Blacklight 5.10 which adds a class for screen readers that includes the facet name. This will be fixed when we release. (DONE verify in R4)
*   improve alt text on "interactive" graphics. IU ATAC has worked with IU to update the header and footer and this will be fixed if we update. We will still need to update the Avalon Media System graphic link to have a clearer description, however, the "Block IU" will have a clearer description. 
*   label form controls (Search). Assistive technology devices are modal. When in form mode the user will need to exit and go back to screen reader mode and then navigate back to the form when labels are lacking. 
*   page titles are the same on search and Avalon Media System application homepage. This can be fixed in Blacklight where search results are entitled, "Blacklight: Search Results" It would be ideal if there was a way to include the search term in the page title. For example, "Avalon Media System, Search Results: Library"
*   IU header appears first visually, however, sign in link is higher in tab order. This does not meet specification of "document source and tab order align with visual display order." Most IU wide applications (i.e., Canvas, Oncourse) incorporate "skip navigation". Assistive technology users on campus expect the header to come first and may miss the sign in link if the current tab order is not consistent with other applications.
*   add or improve keyboard navigation for the Media Player
*   Add clear visual indication of keyboard focus. This is not an issue in Chrome, however, in Firefox and IE the outline is not visible.

### More difficult or time consuming to address

*   Illogical heading structures (may be addressed in a future Blacklight release. (See [https://github.com/projectblacklight/blacklight/pull/1124](https://github.com/projectblacklight/blacklight/pull/1124) for further information)
*   Add ability to skip content: often the first link on the page. In IU Canvas the access key is set to 1\. In Avalon adding a skip navigation link would reduce from 16 to 2 the number of times a user would need to "enter" to get to the main content of the page.
*   ARIA Landmarks: report suggests adding "main" and "banner" ARIA landmarks to the application. ARIA Landmarks allow users a way to jump directly to various "pieces" of a page. IU ATAC has developed a tool that we can have that will show the ARIA roles/landmarks. (Note: [more information on ARIA landmark and how to implement](http://accessibility.oit.ncsu.edu/training/aria/landmarks-xhtml.html) them)  

*   all Thumbnails have the same link text–"thumbnail" (this is the duplicate labeling issue)
*   change focus on embed/share when clicked. This causes the page to update for assistive technology devices, however, the focus remains on the link, such as "embed" that was selected. Thus, users don't have an easy way to understand what has changed on the page. Recommendation is that when a new piece of content is showing up that the focus goes to it. 
*   page titles are the same on search and Avalon Media System application homepage. This can be fixed in Blacklight where search results are entitled, "Blacklight: Search Results" It would be ideal if there was a way to include the search term in the page title. For example, "query facets Avalon Search Results" would provide more meaningful information, but take more time to implement.

### Video Player Issues - currently unprioritized

*   Controls "hidden" from keyboard users. suggestions include using the arrow or page up keys for keyboard navigation
    *   If tab access is available, the following should actually work - need to check
        *   video cannot be started or stopped using the keyboard
        *   media scrub bar cannot be accessed using assistive technology
    *   overlay play button is a <div> and not a "native HTML interactive element" - this is not a problem if keyboard access to the player is provided via tab index. 
    *   stream quality of the player cannot be adjusted using the keyboard. (is this important for bandwidth/smooth playback)
    *   radio button list will only appear as a result of click or touch and cannot be controlled without a mouse
    *   media player controls disappear after 3 seconds of no "mouseover" activity; this effectively makes it impossible for assistive technology
        *   Can these remain if assistive technology is being used (like JAWS, Windows Eyes)?
    *   may need to make changes and then retest. Currently if the player does have focus (can't be tabbed to) the space bar can be used to play and pause, the arrow keys control moving ahead in the timeline. We need to investigate what best practices may be. 

## Bugs - to investigate

*   default human language declaration
*   improve alt text on graphical links–"Block IU" and "Avalon Media System" need clearer indications of what occurs when selected by a user - bug submitted
*   add label to form control for  "Search box"
*   Link title "Media Collections Online" goes to wiki. Link text needs clarification. 
*   iframe on the "embed" tab is missing a title attribute (video player page)

## Phased Plan

### Phase 1: Release 4

*   I want to tab/land on the player to test the controls
*   I want to use player controls with my keyboard (stop, play, scrub)
*   I want to be able to see what I'm landing on when I tab through (like on Chrome)
*   I want the search results page to have meaningful "Page titles (like in a bookmark or tab)" at a minimum it should say "Search Results: Avalon" as it did in 3.1 (media.northwestern.edu). Ideally it would say something like "Search Results: Avalon + query".
*   I want to "skip" the header to get to the main content of the page easily. (Should confirm where to land, if skip)

### Phase 2: Future release

*   I want ARIA landmarks
*   I want logical headings (Dependent on blacklight fix)

### Phase 3:

*   I want alternative formats for understanding the materials like captioning and transcripts.