---
title: "Maintaining Matterhorn Disk Space"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Maintaining-Matterhorn-Disk-Space.html
summary:
---

Users running Avalon Media System for some length of time might notice an increase in the disk space that Matterhorn consumes. Matterhorn is the transcoding workflow engine used by Avalon. The loss of disk space is a result of Matterhorn holding onto temporary workflow artifacts indefinitely even when they are no longer needed. This is especially true for Avalon versions through 3.2\. In release 3.3, changes were made to reduce this problem.

Although the workflow changes in release 3.3 will greatly reduce the need, there still may be times when it is desirable to clean up Matterhorn's work directories. The script below can be run to accomplish this task. It performs three main tasks:

1.  It removes temporary artifacts related to any workflow that was successfully completed by the previous day.
2.  It removes temporary artifacts related to any workflow that Matterhorn no longer knows about.
3.  It removes temporary artifacts that were saved for failed workflows.

This script should be edited as necessary for individual installations.

```js
#!/bin/bash

USERNAME = 'matterhorn_system_account'
PASSWD = 'CHANGE_ME'
MATTERHORN_HOME = '/usr/local/matterhorn/work/content'
YESTERDAY = `date --date="yesterday" -u +"%Y-%m-%dT00:00:00Z"`

cleanupDir() {
  mpdir = $1
  for mp in `ls ${mpdir}`;
  do# Delete Mediapackages that are done processing
  curl--digest - u "${USERNAME}:${PASSWD}" - H "X-Requested-Auth: Digest" - H "X-Opencast-Matterhorn-Authorization: true"
  "http://localhost:18080/workflow/instances.json?state=SUCCEEDED%2C%20STOPPED%2C%20SKIPPED%2C%20FAILED&mp=${mp}&todate=${YESTERDAY}"
  2 > /dev/null | grep - qci - e '"totalCount":"1"' && echo "Deleting ${mpdir}/${mp}" && rm - r $ {
    mpdir
  }
  /${mp}#
  Delete Mediapackages that Matterhorn doesn 't know about anymore
  curl--digest - u "${USERNAME}:${PASSWD}" - H "X-Requested-Auth: Digest" - H "X-Opencast-Matterhorn-Authorization: true"
  "http://localhost:18080/workflow/instances.json?mp=${mp}"
  2 > /dev/null | grep - qci - e '"totalCount":"0"' && echo "Deleting ${mpdir}/${mp}" && rm - r $ {
    mpdir
  }
  /${mp}
  done
}

#
Delete Mediapackages in three possible locations
cleanupDir "${MATTERHORN_HOME}/files/mediapackage"
cleanupDir "${MATTERHORN_HOME}/workspace/mediapackage"
cleanupDir "${MATTERHORN_HOME}/archive-temp"

#
Remove zips from failed workflows
rm $ {
  MATTERHORN_HOME
}
/files/collection / failed.zips
  /*
  rm ${MATTERHORN_HOME}/workspace/collection/failed.zips/*
```