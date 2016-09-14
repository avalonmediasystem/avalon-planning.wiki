---
title: "Avalon and Fedora 4"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Avalon-and-Fedora-4.html
summary:
---

**Fedora/Hydra Stack**

_From Bottom Up_

1.  Fedora 
2.  Active Fedora
3.  Hydra PCDM
4.  Hydra Works
5.  Curation Concerns
6.  Sufia (or other custom heads)

**Current Avalon Stack**

_From Bottom Up_

1.  Fedora
2.  Active Fedora
3.  Avalon

**The Ulimate (Probable) Future**

_From Bottom Up_

1.  Fedora
2.  Active Fedora
3.  Hydra PCDM
4.  Hydra Works
5.  Curation Concerns
6.  Avalon

Achieving this ultimate future will have the technical burden of not just upgrading to a new Active Fedora, but also changing to a PCDM compliant model.  This may involve partial adoption of PCDM (since our current admincollections and media objects map to PCDM items) without going further down into file sets.  Or for the initial upgrade we may continue to build directly on top of Active Fedora and not ingest Hydra PCDM and Hydra Works until such a time 

Sufia is currently not an option to build on due to its issues with configurability (namely turning features off) and its focus on user deposit (and a corresponding weakness with batch ingest).

Levels of the stack below CurationConcerns are technically feasible to build upon, but perhaps not ideal from engagement with the rest of the Hydra community.  The current trend seems to be based on building on top of CurationConcerns.  Following this model will let Avalon (hopefully) interoperate with other Hydra heads built to work on the same level of the stack.  This will remove dependency issues and also hopefully allow Hydra appls build at this level to share common gems.  For the initial Fedora 4 conversion, if PCDM proves problematic, Avalon may opt to keep with its current stack (see above) and just upgrade to Fedora 4 and Hydra 9\.  Then future Avalon releases would implement Hydra PCDM, Hydra Works, and CurationConcerns.  

Avalon currently has a pilot project to determine feasibility of converting to Fedora 4 using high level PCDM (only on media objects and collections only) [here](https://github.com/avalonmediasystem/avalon-hydraworks).