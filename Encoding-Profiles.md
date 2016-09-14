---
title: "Encoding Profiles"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Encoding-Profiles.html
summary:
---

This page outlines a history of ffmpeg encoding profiles in Avalon core, created through testing audiovisual quality, streaming quality in various bandwidths, and ffmpeg options. Version refers to the version of the ffmpeg commands, no Avalon version.

## **Version 1**

First experimentation with adding encoding profiles to Matterhorn workflow. These settings were chosen for test purposes and do not reflect final recommendations. As ffmpeg options are explored more deeply, the command will be refined. Issues arise when the Matterhorn build of ffmpeg in Avalon does not accept commands based on out of date version, syntax errors, etc. Trial and error will produce happy results.

<table>
  <tbody>
    <tr>
      <th>Avalon Profile</th>
      <th>Codec</th>
      <th>h.264 Profile</th>
      <th>Resolution</th>
      <th>Frame Rate</th>
      <th>Video Bitrate</th>
      <th>Audio Bitrate</th>
      <th>Audio Sampling Frequence</th>
      <th>Profile Notes</th>
      <th>ffmpeg</th>
      <th>ffmpeg Notes</th>
      <th>Matterhorn Output</th>
    </tr>
    <tr>
      <td>LOW</td>
      <td>h.264/aac</td>
      <td>baseline</td>
      <td>360</td>
      <td>15fps</td>
      <td>250kbps</td>
      <td>128kbps</td>
      <td>44.1kHz</td>
      <td>slow connection, mobile</td>
      <td>ffmpeg -i #{in.video.path} -r 15 -vcodec libx264 -profile baseline -preset slow -b 250k -maxrate 250k -bufsize 500k -vf scale=-1:360 -acodec libfaac -ab 128k -ar 44100 #{out.dir}/#{out.name}#{out.suffix}</td>
      <td>some trouble with aac codec so the -acodec option may change based on what library is used for it; not sure if the video and audio bitrate option should be written as is or "b:v", "a:b" alternatively; no deinterlace option yet</td>
      <td><a href="https://wiki.dlib.indiana.edu/spaces/listattachmentsforspace.action?key=VarVideo" rel="nofollow">https://wiki.dlib.indiana.edu/spaces/listattachmentsforspace.action?key=VarVideo</a></td>
    </tr>
    <tr>
      <td>MEDIUM</td>
      <td>h.264/aac</td>
      <td>high</td>
      <td>480</td>
      <td>same as source</td>
      <td>500kbps</td>
      <td>128kbps</td>
      <td>44.1kHz</td>
      <td>standard web video</td>
      <td>ffmpeg -i #{in.video.path} -vcodec libx264 -profile high -preset slow -b 500k -maxrate 500k -bufsize 1000k -vf scale=-1:480 -acodec libfaac -ab 128k -ar 44100 #{out.dir}/#{out.name}#{out.suffix}</td>
      <td>some trouble with aac codec so the -acodec option may change based on what library is used for it; not sure if the video and audio bitrate option should be written as is or "b:v", "a:b" alternatively; no deinterlace option yet</td>
      <td><a href="https://wiki.dlib.indiana.edu/spaces/listattachmentsforspace.action?key=VarVideo" rel="nofollow">https://wiki.dlib.indiana.edu/spaces/listattachmentsforspace.action?key=VarVideo</a></td>
    </tr>
    <tr>
      <td>HIGH</td>
      <td>h.264/aac</td>
      <td>high</td>
      <td>720</td>
      <td>same as source</td>
      <td>1000kbps</td>
      <td>128kbps</td>
      <td>44.1kHz</td>
      <td>high quality web video</td>
      <td>ffmpeg -i #{in.video.path} -vcodec libx264 -profile high -preset slow -b 1000k -maxrate 1000k -bufsize 2000k -vf scale=-1:720 -acodec libfaac -ab 128k -ar 44100 #{out.dir}/#{out.name}#{out.suffix}</td>
      <td>some trouble with aac codec so the -acodec option may change based on what library is used for it; not sure if the video and audio bitrate option should be written as is or "b:v", "a:b" alternatively; no deinterlace option yet</td>
      <td><a href="https://wiki.dlib.indiana.edu/spaces/listattachmentsforspace.action?key=VarVideo" rel="nofollow">https://wiki.dlib.indiana.edu/spaces/listattachmentsforspace.action?key=VarVideo</a></td>
    </tr>
  </tbody>
</table>

## **Version 2**

Minor changes in order of command, added deinterlacing filter called "yadif" to deinterlace only the frames marked as interlaced (tested both interlaced and progressive input with no razoring in results). Did not restrict fps in STANDARD QUALITY profile, adjusted audio bit rate and sampling rate for each, bumped up video bit rate in HD QUALITY profile.

<u>STANDARD QUALITY (to replace Low)</u>  

ffmpeg -i #{in.video.path} -vf "yadif=0:-1:1, scale=-1:360" -vcodec libx264 -profile baseline -preset slow -b 500k -maxrate 500k -bufsize 1000k -threads 0 -acodec libfaac -ab 96k -ar 32000 #{out.dir}/#{out.name}#{out.suffix}  

<u>HIGH QUALITY (to replace Medium)</u>  

ffmpeg -i #{in.video.path} -vf "yadif=0:-1:1, scale=-1:480" -vcodec libx264 -profile high -preset slow -b 2M -maxrate 2M -bufsize 4M -threads 0 -acodec libfaac -ab 128k -ar 44100 #{out.dir}/#{out.name}#{out.suffix}  

<u>HD QUALITY (to replace High)</u>  

ffmpeg -i #{in.video.path} -vf "yadif=0:-1:1, scale=-1:720" -vcodec libx264 -profile high -preset slow -b 4M -maxrate 4M -bufsize 8M -threads 0 -acodec libfaac -ab 192k -ar 48000 #{out.dir}/#{out.name}#{out.suffix}

_NOTES_ _- Issues with syntax of scale option. Tested on ffmpeg version 0.8.2 installed on Mallorn, works at command line. In Matterhorn, does not work with scale option. On local machine this has shown to improve clip quality drastically, but further refinement can be achieved._

## **Version 3 (03/05/2013)**

Through documenting the existing ffmpeg commands at the time of writing, known issues with playback of certain files, and testing variations on the ffmpeg command with different file types, we have generated these ffmpeg commands for matterhorn workflow. Some testing documentation can be found [here](https://docs.google.com/spreadsheet/ccc?key=0AlOV_A94ykWgdEkxNWlZcFlpU0s2dTVraTl3T0g1VWc&usp=sharing).

Low Quality

```
-i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*a/2)*2:360 -vcodec libx264 -profile baseline -preset fast -b 1M -maxrate 1M -bufsize 2M -threads 0 -r 30 -pix_fmt yuv420p -acodec libfaac -ab 96k -ar 32000 #{out.dir}/#{out.name}#{out.suffix}
```

Medium Quality

`-i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*a/2)*2:480 -vcodec libx264 -profile high -preset fast -b 2M -maxrate 2M -bufsize 4M -threads 0 -r 30 -pix_fmt yuv420p -acodec libfaac -ab 192k -ar 44100 #{out.dir}/#{out.name}#{out.suffix}`

High Quality

`-i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*a/2)*2:720 -vcodec libx264 -profile high -preset fast -b 4M -maxrate 4M -bufsize 8M -threads 0 -r 30 -pix_fmt yuv420p -acodec libfaac -ab 256k -ar 48000 #{out.dir}/#{out.name}#{out.suffix}`

**Notes on Changes:**

*   -r 30: A standard (Youtube & Vimeo) practice is to normalize framerate to 30fps for all quality. If the max bit-rate is 2000Kbps then 60fps will look really bad on 1080p videos.
*   -preset fast: is faster and less CPU-intensive, with no discernable quality degradation, although this too needs to be tested on different input files.
*   -b 500k: this bit-rate for 360p might be too little. [Youtube](http://support.google.com/youtube/bin/answer.py?hl=en&answer=1722171) recommends 1000Kbps, and [Vimeo](http://vimeo.com/help/compression) recommends 2000Kbps.
*   New scaling syntax introduced such that aspect ratio and height is preserved. Width dimension will change into compatible dimension.
*   h264 profile baseline for low quality to be most compatible with older devices, high profile for medium and high quality
*   pix_fmt added to make color space conform to h264 requirement
*   Slight adjustments to audio and video bitrates: low profile video bitrate bumped to 1Mbps, high profile audio bitrate now 256Kbps

## **Version 4 **(11/13/13)****

The profiles below are taken from avalon.properties and is formatted specifically for Matterhorn.  

Audio:

Low = 128kbps/44.1khz AAC file

Medium = 320kbps/44.1khz AAC file

Video:

Low = 1mbps h.264/mp4 file, 96kkbps/32khz AAC audio

Medium = 2mbps h.264/mp4 file, 192kkbps/48khz AAC audio

High = 4mbps h.264/mp4 file, 256kkbps/48khz AAC audio

Matterhorn:

profile.mp4-low.http.name = low quality video

profile.mp4-low.http.input = visual

profile.mp4-low.http.output = visual

profile.mp4-low.http.suffix = -low.mp4

profile.mp4-low.http.mimetype = video/mp4

profile.mp4-low.http.ffmpeg.command = -i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*dar/2)*2:360 -vcodec libx264 -preset fast -b 1M -maxrate 1M -bufsize 2M -refs 5 -me_method umh -bf 0 -subq 8 -threads 0 -r 30 -force_key_frames [expr:gte(t,n_forced/2)](http://exprgte(t,n_forced/) -pix_fmt yuv420p -acodec libfaac -ab 96k -ar 32000 #{out.dir}/#{out.name}#{out.suffix}

profile.mp4-medium.http.name = Medium Quality Video

profile.mp4-medium.http.input = visual

profile.mp4-medium.http.output = visual

profile.mp4-medium.http.suffix = -medium.mp4

profile.mp4-medium.http.mimetype = video/mp4

profile.mp4-medium.http.ffmpeg.command = -i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*dar/2)*2:480 -vcodec libx264 -preset fast -b 2M -maxrate 2M -bufsize 4M -refs 5 -me_method umh -bf 0 -subq 8 -threads 0 -r 30 -force_key_frames [expr:gte(t,n_forced/2)](http://exprgte(t,n_forced/) -pix_fmt yuv420p -acodec libfaac -ab 192k -ar 48000 #{out.dir}/#{out.name}#{out.suffix}

profile.mp4-high.http.name = High Quality Video

profile.mp4-high.http.input = visual

profile.mp4-high.http.output = visual

profile.mp4-high.http.suffix = -high.mp4

profile.mp4-high.http.mimetype = video/mp4

profile.mp4-high.http.ffmpeg.command = -i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*dar/2)*2:720 -vcodec libx264 -preset fast -b 4M -maxrate 4M -bufsize 8M -refs 5 -me_method umh -bf 0 -subq 8 -threads 0 -r 30 -force_key_frames [expr:gte(t,n_forced/2)](http://exprgte(t,n_forced/) -pix_fmt yuv420p -acodec libfaac -ab 256k -ar 48000 #{out.dir}/#{out.name}#{out.suffix}

profile.mp3-medium.http.name = mp3

profile.mp3-medium.http.input = audio

profile.mp3-medium.http.output = audio

profile.mp3-medium.http.suffix = -audio.mp3

profile.mp3-medium.http.mimetype = audio/mp3

profile.mp3-medium.http.ffmpeg.command = -i #{in.video.path} -ar 44100 -ab 128k -vn -f mp3 #{out.dir}/#{out.name}#{out.suffix}

profile.aac-medium.http.name = aac

profile.aac-medium.http.input = audio

profile.aac-medium.http.output = audio

profile.aac-medium.http.suffix = -audio-medium.mp4

profile.aac-medium.http.mimetype = audio/mp4

profile.aac-medium.http.ffmpeg.command = -i #{in.video.path} -ar 44100 -ab 128k -vn -acodec libfaac #{out.dir}/#{out.name}#{out.suffix}

profile.aac-high.http.name = aac

profile.aac-high.http.input = audio

profile.aac-high.http.output = audio

profile.aac-high.http.suffix = -audio-high.mp4

profile.aac-high.http.mimetype = audio/mp4

profile.aac-high.http.ffmpeg.command = -i #{in.video.path} -ac 2 -ar 44100 -ab 320k -vn -acodec libfaac #{out.dir}/#{out.name}#{out.suffix}

## **Version 5 (10/17/2014)**

Video encoding profiles changed to accommodate lower bandwidth scenarios. _Changes: video bitrates reduced, medium/low audio_ _bitrates reduced, low audio quality increased, me_method and subq changed to default x264 setting, movflags added for metadata to move to head of file, profiles/levels added for device compatibility, no b-frames for low quality to increase compatibility_

profile.mp4-low.http.name = low quality video  
profile.mp4-low.http.input = visual  
profile.mp4-low.http.output = visual  
profile.mp4-low.http.suffix = -low.mp4  
profile.mp4-low.http.mimetype = video/mp4  
profile.mp4-low.http.ffmpeg.command = -i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*dar/2)*2:360 -vcodec libx264 -preset fast -profile baseline -level 3.0 -b 500k -maxrate 500k -bufsize 1M -bf 0 -threads 0 -r 30 -force_key_frames [expr:gte(t,n_forced*2)](http://exprgte(t,n_forced*2)/) -pix_fmt yuv420p -acodec libfaac -ab 128k -ar 44100 -movflags faststart #{out.dir}/#{out.name}#{out.suffix}  

profile.mp4-medium.http.name = Medium Quality Video  
profile.mp4-medium.http.input = visual  
profile.mp4-medium.http.output = visual  
profile.mp4-medium.http.suffix = -medium.mp4  
profile.mp4-medium.http.mimetype = video/mp4  
profile.mp4-medium.http.ffmpeg.command = -i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*dar/2)*2:480 -vcodec libx264 -preset fast -profile main -level 3.1 -b 1M -maxrate 1M -bufsize 2M -threads 0 -r 30 -force_key_frames [expr:gte(t,n_forced*2)](http://exprgte(t,n_forced*2)/) -pix_fmt yuv420p -acodec libfaac -ab 128k -ar 44100 -movflags faststart #{out.dir}/#{out.name}#{out.suffix}  

profile.mp4-high.http.name = High Quality Video  
profile.mp4-high.http.input = visual  
profile.mp4-high.http.output = visual  
profile.mp4-high.http.suffix = -high.mp4  
profile.mp4-high.http.mimetype = video/mp4  
profile.mp4-high.http.ffmpeg.command = -i #{in.video.path} -vf yadif=0:-1:1,scale=trunc(oh*dar/2)*2:720 -vcodec libx264 -preset fast -profile main -level 3.1 -b 2M -maxrate 2M -bufsize 4M -threads 0 -r 30 -force_key_frames [expr:gte(t,n_forced*2)](http://exprgte(t,n_forced*2)/) -pix_fmt yuv420p -acodec libfaac -ab 192k -ar 44100 -movflags faststart #{out.dir}/#{out.name}#{out.suffix}

## **FFMPEG Command Guide**

-i = input file

-vf yadif = "yet another deinterlacing filter" makes it such that frames marked as interlaced are deinterlaced

-vf scale = preserve aspect ratio and scale to set resolution

-vcodec libx264 - Encode video to H.264 using libx264 library

-profile - Sets H.264 profile to to accommodate target devices. Higher profiles require more CPU power to decode. Logic here considers baseline for slow machines/mobile, high for all else.

-preset - Compression ratio, which supposedly renders more quality at same bitrate but is slower to encode. Tests have shown that while this affects encoding speed and shows faster presets render slightly larger file sizes, the quality difference is not noticeable.

-b - Sets video bit rate

-maxrate and bufsize - Options suggested to be used for web video where video can be streamed over a certain bps line considering a device buffer of selected bps. Recommended setting the bitrate and 2x bitrate for good web results.

-threads - All processor cores are used for encoding

-acodec libfaac - Encode audio to AAC using libfaac library

-ab - Sets audio bitrate

-ar - Sets audio sampling rate

-scale=trunc(oh*a/2)*2:# - Scales video to set resolution height and preserves aspect ratio

-pix_fmt - Designates colorspace

-bf - sets b-frames

OUTPUT desired file