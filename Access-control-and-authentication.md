---
title: "Access control and authentication"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Access-control-and-authentication.html
summary:
---

# Access control and authentication

## Sketches and brainstorms

<table>
  <tbody>
    <tr>
      <th><a href="attachments/511780300/511969336.pdf" data-linked-resource-id="511969336" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (end user).pdf" data-nice-type="PDF Document"
          data-linked-resource-content-type="application/pdf" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31"><span class="confluence-embedded-file-wrapper"><img class="confluence-embedded-image" src="511969341.png" data-image-src="attachments/511780300/511969341.png" data-unresolved-comment-count="0" data-linked-resource-id="511969341" data-linked-resource-version="2" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (end user).png" data-base-url="https://wiki.dlib.indiana.edu" data-linked-resource-content-type="image/png" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31" title="Access control (end user).png"></span></a></th>
      <th>
        <h3 id="Accesscontrolandauthentication-Enduserperspective">End user perspective</h3><strong><em>From the viewpoint of a person simply trying to access content they won't directly interact with the Access / Authentication piece at all.</em></strong>
        <div><span><br></span></div>
        <p>&nbsp;</p>
      </th>
    </tr>
    <tr>
      <td><a href="attachments/511780300/511969334.pdf" data-linked-resource-id="511969334" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (instructor).pdf" data-nice-type="PDF Document"
          data-linked-resource-content-type="application/pdf" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31"><span class="confluence-embedded-file-wrapper"><img class="confluence-embedded-image" src="511969343.png" data-image-src="attachments/511780300/511969343.png" data-unresolved-comment-count="0" data-linked-resource-id="511969343" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (instructor).png" data-base-url="https://wiki.dlib.indiana.edu" data-linked-resource-content-type="image/png" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31" title="Access control (instructor).png"></span></a></td>
      <td>
        <h3 id="Accesscontrolandauthentication-Faculty,instructor,orsimilar">Faculty, instructor, or similar</h3>
        <p><em>This scenario examines a case where a person in charge of a group wants to attach some resources.</em></p>
      </td>
    </tr>
    <tr>
      <td><a href="attachments/511780300/511969337.pdf" data-linked-resource-id="511969337" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (library reserves).pdf" data-nice-type="PDF Document"
          data-linked-resource-content-type="application/pdf" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31"><span class="confluence-embedded-file-wrapper"><img class="confluence-embedded-image" src="511969344.png" data-image-src="attachments/511780300/511969344.png" data-unresolved-comment-count="0" data-linked-resource-id="511969344" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (library reserves).png" data-base-url="https://wiki.dlib.indiana.edu" data-linked-resource-content-type="image/png" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31" title="Access control (library reserves).png"></span></a></td>
      <td>
        <h3 id="Accesscontrolandauthentication-Librarian,reservesmanager,oranotherthirdparty">Librarian, reserves manager, or another third party</h3>
        <p><span style="color: rgb(0,51,0);"><em>In this case the perspective is that of a librarian looking to add some materials for a professor to preview.</em></span></p>
      </td>
    </tr>
    <tr>
      <td><a href="attachments/511780300/511969348.pdf" data-linked-resource-id="511969348" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (researcher).pdf" data-nice-type="PDF Document"
          data-linked-resource-content-type="application/pdf" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31"><span class="confluence-embedded-file-wrapper"><img class="confluence-embedded-image" src="511969347.png" data-image-src="attachments/511780300/511969347.png" data-unresolved-comment-count="0" data-linked-resource-id="511969347" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Access control (researcher).png" data-base-url="https://wiki.dlib.indiana.edu" data-linked-resource-content-type="image/png" data-linked-resource-container-id="511780300" data-linked-resource-container-version="31" title="Access control (researcher).png"></span></a></td>
      <td>
        <h3 id="Accesscontrolandauthentication-Outsideresearcher">Outside researcher</h3>
        <p><em>An outside researcher finds something in the system that he or she wants to look into more closely. They request access which sends off a message to an adminstrator / curator who takes a look then approves access. This creates a special token and passphrase which can be shared with the researcher for short term access.<br></em></p>
      </td>
    </tr>
  </tbody>
</table>

## Wireframes

### Access Control Management ([live demo](https://www.lucidchart.com/documents/view/4be9-ad2c-4f5614f6-8e07-07ef0a60d556) / [PDF](attachments/511780300/515408034.pdf))

<table style="margin-left: 30.0px;">
  <tbody>
    <tr>
      <th><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f57c611-4a50-46e9-a1a7-220d0a443d8b/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f57c611-4a50-46e9-a1a7-220d0a443d8b/image.png"></span></th>
      <th><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f5910f8-8ad8-445c-9ea7-21920a7c6148/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f5910f8-8ad8-445c-9ea7-21920a7c6148/image.png"></span></th>
      <th><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f5a128f-d7f4-4382-a6b5-4ab70ace77f4/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f5a128f-d7f4-4382-a6b5-4ab70ace77f4/image.png"></span></th>
    </tr>
    <tr>
      <td><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f5a474c-6a4c-4cdc-b931-3b120a7c9325/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f5a474c-6a4c-4cdc-b931-3b120a7c9325/image.png"></span></td>
      <td><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f5a4ad5-a604-4183-a8f5-5e850a7c9325/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f5a4ad5-a604-4183-a8f5-5e850a7c9325/image.png"></span></td>
      <td><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f5a5ff7-0bc8-4b67-a038-7dcc0a7c6148/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f5a5ff7-0bc8-4b67-a038-7dcc0a7c6148/image.png"></span></td>
    </tr>
  </tbody>
</table>

### Access to resources ([PDF](http://www.lucidchart.com/publicSegments/view/4f60aecc-4a14-4b18-a338-48290adcbddc))

End user perspectives on accessing materials within the system - ranges from ideas for unauthenticated access to students and instructors or faculty members   
building a collection for instructional or research purposes.

<table>
  <tbody>
    <tr>
      <th><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f60abd3-feb4-42c7-b0e2-45780adcbddc/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f60abd3-feb4-42c7-b0e2-45780adcbddc/image.png"></span></th>
      <th><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f60ae9f-0978-42c0-b256-4dfd0a78cb4f/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f60ae9f-0978-42c0-b256-4dfd0a78cb4f/image.png"></span></th>
      <th><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f60b4e4-bc18-470d-8c7b-42050adcbddc/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f60b4e4-bc18-470d-8c7b-42050adcbddc/image.png"></span></th>
    </tr>
    <tr>
      <td><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f60d89e-f470-424e-ac00-56370a486bf3/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f60d89e-f470-424e-ac00-56370a486bf3/image.png"></span></td>
      <td><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f60e86e-f3a4-47cd-a127-567c0a486bf3/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f60e86e-f3a4-47cd-a127-567c0a486bf3/image.png"></span></td>
      <td><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img class="confluence-embedded-image confluence-external-resource" width="300" src="http://www.lucidchart.com/publicSegments/view/4f60e877-8ef0-447a-9666-56310a486bf3/image.png" data-image-src="http://www.lucidchart.com/publicSegments/view/4f60e877-8ef0-447a-9666-56310a486bf3/image.png"></span></td>
    </tr>
  </tbody>
</table>

### Embedded Player ([live demo](https://www.lucidchart.com/documents/view/408e-24f0-4f57d0ae-995d-2b930ace77f4))

Technical discussion about [authentication/authorization in embedded player](https://wiki.dlib.indiana.edu/display/VarVideo/Authentication+-+Authorization#Authentication-Authorization-Embeddedplayerauth).

{% include image.html file="http://www.lucidchart.com/publicSegments/view/4f59264c-7ecc-4cab-afb4-41b70a443d8b/image.png" alt="" %}