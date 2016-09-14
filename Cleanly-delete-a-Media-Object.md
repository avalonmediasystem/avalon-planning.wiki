---
title: "Cleanly delete a Media Object"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Cleanly-delete-a-Media-Object.html
summary:
---

If you've had a batch that's gone wrong, this is how you would delete a list of pids via text file.

Log on as avalon user

`sudo su - avalon`

Go to the avalon directory and enter the production environment's rails console  

 **Warning only do this if you absolutely have - to it could be dangerous.**  

```
cd /var/www/avlon/
RAILS_ENV="production" script/rails c
```

In the rails console, enter this method:

```
def destroy_mo (pid)
      media = MediaObject.find(pid)

      # attempt to stop the matterhorn processing job
      media.parts.each(&:destroy)
      media.parts.clear
      media.delete
end
```

If you have only one item that's gone bad, destroy it using: 

`destroy_mo("avalon:<pid>")`

If you have many items and you have a list of those items in a text file, use this:

```
File.open('/tmp/ids.txt').each do |line|
  begin
    pid = "avalon:#{line.strip}"
    destroy_mo(pid)
  rescue
    p "rescuing #{pid}"
  end
end
```

Using the rake task would take a long time. This method is much faster.