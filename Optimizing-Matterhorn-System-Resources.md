---
title: "Optimizing Matterhorn System Resources"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Optimizing-Matterhorn-System-Resources.html
summary:
---

Avalon provides functionality for ingesting and transcoding large batches of digital materials. This ingest process requires significant system resources.

Matterhorn, the software managing ingest workflow processing, can sometimes require more resources than than the typical server configuration provides. In particular, with large batches the number of concurrent processes required by Matterhorn can sometimes exceed the typical default of 1024\. This results in an unacceptably high batch ingest failure rate.

This limitation can be addressed in two different ways: decreasing the number of concurrently running batch jobs, or increasing the number of allowable concurrent processes for the matterhorn user.

Decreasing the number of concurrently running batch jobs has a negligible effect on the overall throughput of batch processing. That is, the time required to process all of the batches will not be greatly affected. However, because the batches will be run in series instead of in parallel, the later batches will not appear to have been started until much later. This latency can be unsettling for the user. For this reason, it is recommended to take the second approach.

To increase the number of allowable concurrent processes for the matterhorn user, a new configuration file can be added to the system configuration:

```
su - root
touch /etc/security/limits.d/99-matterhorn.conf
echo "matterhorn      hard    nproc   4096" >> /etc/security/limits.d/99-matterhorn.conf
echo "matterhorn      soft    nproc   4096" >> /etc/security/limits.d/99-matterhorn.conf
chmod 644 /etc/security/limits.d/99-matterhorn.conf
```