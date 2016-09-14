---
title: "Sample Annotation Graph"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Sample-Annotation-Graph.html
summary:
---

[See Fig 5.1.2](http://www.openannotation.org/spec/core/publishing.html#Graphs)

```js
{
  "@context": "http://www.w3.org/ns/oa-context-20130208.json",
  "@id": uuid,
  "@type": "oa:Annotation",
  "label": DISPLAY_TITLE

    "annotatedAt": DateTime iso8601,
  "annotatedBy": {
    "@id": USER_URI,
    (from user model)
    "@type": "foaf:Person"
  },

  "hasBody": {
    "@id": uuid,
    "@type": ["cnt:ContentAsText", "dctypes:Text"],
    "chars": USER_NOTE
  },
  "hasTarget": {
    "@id": uuid "@type": "oa:SpecificResource",
    "hasSelector": {
      "@id": uuid "@type": "oa:FragmentSelector",
       "selector": {
        "type": "FragmentSelector",
        "conformsTo": "http://www.w3.org/TR/media-frags/",
        "value": "t=START_TIME,END_TIME"
      }
    },
    "hasSource": {
      "@id": SOLR_DOC_URI "@type": "dctypes:Sound" | "dctypes:MovingImage"
    }
  }
}
```

Reference links:

[http://www.openannotation.org/spec/core/publishing.html#Graphs](http://www.openannotation.org/spec/core/publishing.html#Graphs)

[https://www.w3.org/TR/annotation-model/#fragment-selector](https://www.w3.org/TR/annotation-model/#fragment-selector)