---
title: "Avalon Ingest API"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Avalon-Ingest-API.html
summary:
---

###### A lightweight API for indexing metadata and links to existing derivatives into Avalon.  

<table style="margin-left: 30.0px;">
  <tbody style="margin-left: 30.0px;">
    <tr>
      <th>
        <h6 id="AvalonIngestAPI-Version">Version</h6>
      </th>
      <th>
        <h6 style="text-align: center;" id="AvalonIngestAPI-Date">Date</h6>
      </th>
      <th>
        <h6 style="text-align: center;" id="AvalonIngestAPI-Description">Description</h6>
      </th>
    </tr>
    <tr>
      <td>
        <h6 style="text-align: center;" id="AvalonIngestAPI-0.1">0.1</h6>
      </td>
      <td>
        <h6 style="text-align: left;" id="AvalonIngestAPI-13October2015">13 October 2015</h6>
      </td>
      <td>
        <h6 style="text-align: left;" id="AvalonIngestAPI-InitialDraft">Initial Draft</h6>
      </td>
    </tr>
    <tr>
      <td>
        <h6 id="AvalonIngestAPI-0.2">0.2</h6>
      </td>
      <td>
        <h6 style="text-align: left;" id="AvalonIngestAPI-16December2015">16 December 2015</h6>
      </td>
      <td>
        <h6 style="text-align: left;" id="AvalonIngestAPI-APIasimplemented">API as implemented</h6>
      </td>
    </tr>
  </tbody>
</table>

## Table of Contents 

*   [access control](about:blank#AvalonIngestAPI-accesscontrol)
*   [mediaobjects](about:blank#AvalonIngestAPI-mediaobjects)
*   [collections](about:blank#AvalonIngestAPI-collections)
*   [units](about:blank#AvalonIngestAPI-units)
*   [response codes](about:blank#AvalonIngestAPI-codes)  

<u>access control</u>

All API methods are protected by token authentication. A specified token is passed through http header 'Avalon-Api-Key'. A matching token must be configured in in avalon's authentication.yml.

<u>mediaobjects</u>

GET media_objects/:pid.json Retrieves a subset of the mods for the specified media object

GET media_objects.json Retrieves a paged list of media_objects (parameters :page and :per_page specify page number and number per page for pagination)

POST media_objects.json Creates an media object

PUTS media_objects/:pid.json Updates an media object

parameters for POST and PUTS:

:fields – mods converted to JSON hash. required fields: title, date_issued

      :title (required),  
      :creator (multiple),  
      :date_issued (required),  
      :alternative_title (multiple),  
      :translated_title (multiple),  
      :uniform_title (multiple),  
      :statement_of_responsibility,  
      :date_created,  
      :copyright_date,  
      :abstract,  
      :note (multiple, requires :note_type from controlled vocabulary to be present also)  
      :format,  
      :resource_type (multiple),  
      :contributor (multiple),  
      :publisher (multiple),  
      :genre (multiple),  
      :subject (multiple),  
      :related_item_url (multiple, requires :related_item_label to be present also),  
      :geographic_subject (multiple),  
      :temporal_subject (multiple),  
      :topical_subject (multiple),  
      :bibliographic_id,  
      :language (multiple),  
      :terms_of_use,  
      :table_of_contents (multiple),  
      :physical_description,  
      :other_identifier (multiple, requires :other_identifier_type from controlled vocabulary to be present also. In the MDPI case use "mdpi barcode")

:collection_id

:files – an array masterfile hashes, example below. label, structure, and captions are optional. The last five fields must have the specified values (for now).

**:files example**

```
[{file_location: absolute_location,
        label: "Part 1",
        files: [{label: 'quality-high',
                  id: 'track-1',
                  url: absolute_location,
                  duration: "6315",
                  mime_type:  "video/mp4",
                  audio_bitrate: "127716.0",
                  audio_codec: "AAC",
                  video_bitrate: "1000000.0",
                  video_codec: "AVC",
                  width: "640",
                  height: "480" },
                {label: 'quality-medium',
                  id: 'track-2',
                  url: absolute_location,
                  duration: "6315",
                  mime_type: "video/mp4",
                  audio_bitrate: "127716.0",
                  audio_codec: "AAC",
                  video_bitrate: "1000000.0",
                  video_codec: "AVC",
                  width: "640",
                  height: "480" }
               ],
        file_location: absolute_location,
        file_checksum: "7ae24368ccb7a6c6422a14ff73f33c9a",
        file_size: "199160",
        duration: "6315",
        display_aspect_ratio: "1.7777777777777777",
        original_frame_size: "640x480",
        file_format: "Moving image",
        poster_offset: "0:02",
        thumbnail_offset: "0:02",
        date_digitized: "2015-12-31",
        structure: structure xml,
        captions: captions text from vtt or srt file,
        captions_type: 'text/vtt' (or 'text/srt')
        workflow_name: "avalon",
        percent_complete: "100.0",
        percent_succeeded: "100.0",
        percent_failed: "0",
        status_code: "COMPLETED"}]
```

:import_bib_record – boolean. If true, fields must include value for :bibliographic_id and may include value from controlled vocabulary for :bibliographic_id_label)

Bib import failure will result in a JSON response: {errors: ['Bib import failed', e.message]}, status: 422

:replace_masterfiles - boolean. Relevant only if the media object already exists and it has masterfiles. If true, existing masterfiles will be replaced by those sent. If false, sent masterfiles will be appended to existing list.

:publish – boolean. If true, mediaobject will automatically enter a published state with avalon_publisher='REST API'

<u>admin/collections</u>

GET admin/collections.json Retrieves a paginated list of all collections

GET admin/collections/:pid.json Retrieves information on the collection

GET admin/collections/:pid/items.json Retrieves a paginated list of all items in collection :pid

POST admin/collections.json Creates a collection

parameters for POST and PUT:

admin_collection: 

      name: collection name,   
      description: collection description (optional),   
      unit: collection unit from controlled vocabulary,   
      managers: array of Avalon user ids or emails

PUTS admin/collections/:pid.json Updates a collection

<u>units</u>

In avalon, units are part of a controlled vocabulary. To add a new unit, a call to the vocabulary is required.

GET vocabulary.json Retrieves a hash of avalon controlled vocabularies, { units: [ 'Default Unit' , ...], ... }

GET vocabulary/:vocab.json Retrieves values contained in specified controlled vocabulary

POST vocabulary/:vocab.json Updates specified vocab by adding the value contained in the :entry parameter 

<u>response codes:</u>

<table style="margin-left: 60.0px;">
  <tbody>
    <tr>
      <th>Code</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>200</td>
      <td>
        <p>Okay. For GET, the relevant JSON will be contained in response body. For PUTS and POST response body will contain pid of created/updated item.</p>
      </td>
    </tr>
    <tr>
      <td>201</td>
      <td>
        <p>&lt;Not used&gt; Created</p>
      </td>
    </tr>
    <tr>
      <td>202</td>
      <td>
        <p><span style="line-height: 1.42857;">&lt;Not used&gt; </span>Accepted, Queued</p>
      </td>
    </tr>
    <tr>
      <td>400</td>
      <td>
        <p><span style="line-height: 1.42857;">&lt;Not used&gt; </span>Bad request</p>
      </td>
    </tr>
    <tr>
      <td>401</td>
      <td>
        <p>Auth Failure. No token present <span>in request header 'Avalon-Api-Key'</span></p>
      </td>
    </tr>
    <tr>
      <td>403</td>
      <td>
        <p>Forbidden. Invalid token in request header 'Avalon-Api-Key'</p>
      </td>
    </tr>
    <tr>
      <td>404</td>
      <td>
        <p>Resource Not Found. If object is not found for requested pid.</p>
      </td>
    </tr>
    <tr>
      <td>405</td>
      <td>
        <p><span style="line-height: 1.42857;">&lt;Not used&gt; </span>Method Prohibited</p>
      </td>
    </tr>
    <tr>
      <td>409</td>
      <td>
        <p><span style="line-height: 1.42857;">&lt;Not used&gt; </span>Conflict/Other Error. Conflict ex: pid in use</p>
      </td>
    </tr>
    <tr>
      <td>422</td>
      <td>Processing failed. Response body will contain JSON hash with :errors key pointing to a list of error message strings.</td>
    </tr>
  </tbody>
</table>