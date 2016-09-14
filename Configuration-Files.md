---
title: "Configuration Files"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Configuration-Files.html
summary:
---

<div class="confluence-information-macro confluence-information-macro-information">

<div class="confluence-information-macro-body">This documentation is for Release 5.x. For Release 4.0, see [v.40](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=523862675). For Release 3.3, see [v.36](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=521180303). For the Release 1 version of this page, see [v.9](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=515281135). For the Release 2 version of this page, see [v.21](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=517669578). For the Release 3.0 and 3.1 version of this page, see [v.31](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=513777120). For Release 3.2, see [v.32](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=520422590).</div>

</div>

<div class="confluence-information-macro confluence-information-macro-information">

Note

<div class="confluence-information-macro-body">

Changes to configuration files often require restarting avalon to take affect. They also require that Delayed Job to be restarted ([Restart Delayed Job](/doc/en/lb2/Restart-Delayed-Job.html)).

</div>

</div>

# Avalon Web Application

<table>
  <tbody>
    <tr>
      <th colspan="2">
        <h3 id="ConfigurationFiles-config/authentication.yml">config/authentication.yml</h3>
      </th>
    </tr>
    <tr>
      <td>Purpose</td>
      <td>List of available Authentication Providers and associated configurations.</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>YAML</td>
    </tr>
    <tr>
      <td>Example</td>
      <td><pre>---<br>- :name: My LDAP Server<br>  :logo: auth_provider_logo.png<br>  :provider: :ldap<br>  :params:<br>    :method: :ssl<br>    :host: ldap.example.edu<br>    :port: 636<br>    :bind_dn: cn=avalon,ou=service,dc=example,dc=edu<br>    :password: avalon_bind_password</pre></td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>The <code>name</code> and <code>logo</code> settings are used when displaying multiple auth providers to choose from at login time. <code>provider</code> and <code>params</code> are passed directly to <code>config.omniauth</code> as described in
        the <a class="external-link" href="https://github.com/plataformatec/devise/wiki/OmniAuth:-Overview" rel="nofollow">Devise OmniAuth Overview</a>.</td>
    </tr>
    <tr>
      <td colspan="2">
        <p>&nbsp;</p>
      </td>
    </tr>
    <tr>
      <td data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-config/avalon.yml">config/avalon.yml</h3>
      </td>
      <td data-highlight-colour="grey">&nbsp;</td>
    </tr>
    <tr>
      <td><span>Contents</span></td>
      <td>Environment-specific Avalon configuration options</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>YAML</td>
    </tr>
    <tr>
      <td>Example</td>
      <td><pre>production:</pre><pre> name: 'Avalon' # used in page titles<br><br> domain:
   host: localhost
   port: 3000
   protocol: http<br><br> bib_retriever:<br>   protocol: sru<br>   url: <a class="external-link" href="http://zgate.library.example.edu:9000/catdb" rel="nofollow">http://zgate.library.example.edu:9000/catdb</a><br>   query: rec.id=%{bib_id}</pre><pre>&nbsp;controlled_vocabulary:</pre><pre>   path: 'config/controlled_vocabulary.yml'</pre><pre> dropbox:<br>   path: '/usr/local/masterfiles/dropbox/'<br>   upload_uri: '<a rel="nofollow">sftp://localhost/srv/avalon/dropbox</a>'</pre><pre> email:<br>   comments: <a href="https://wiki.dlib.indiana.edu/mailto:" rel="nofollow">'digitalcollections@northwestern.edu</a>'<br>   notification: <a href="https://wiki.dlib.indiana.edu/mailto:" rel="nofollow">'digitalcollections@northwestern.edu</a>'<br>   support:<a href="https://wiki.dlib.indiana.edu/mailto:" rel="nofollow">'digitalcollections@northwestern.edu</a>'<br>   mailer:<br>     smtp:<br>       address: 'mail-relay.iu.edu'<br>       port: 587<br>       enable_starttls_auto: false</pre><pre> ffmpeg:<br>   path: '/usr/bin/ffmpeg'</pre><pre> fedora:<br>   namespace: 'numedia'</pre><pre> groups:<br>   system_groups: ['administrator', 'group_manager', 'manager']</pre><pre> matterhorn:<br>   root: '<a class="external-link" href="http://avalon-mhorn-dev.library.northwestern.edu:8080/" rel="nofollow">http://avalon-mhorn-dev.library.northwestern.edu:8080/</a>'<br>   media_path: '/usr/local/masterfiles'<br> mediainfo:<br>   path: '/usr/bin/mediainfo'<br> streaming:<br>   server: :generic # or :adobe<br>   <span style="color: rgb(0,0,0);">content_path: /var/avalon/rtmp_streams</span><br>   rtmp_base: <a rel="nofollow">rtmp://localhost/avalon/</a><br>   http_base: <a class="external-link" href="http://localhost:3000/streams/" rel="nofollow">http://localhost:3000/streams/</a><br>   stream_token_ttl: 20 #minutes</pre><pre> master_file_management:<br>   strategy: 'move'<br>   path: '/mnt/diskarray/avalon-archive'</pre></td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>
        <p><a href="/doc/en/lb2/Master-File-Management.html">Master File Management</a> explains available strategies for how avalon can handle master files after they have been processed.<span style="font-size: 14.0px;line-height: 1.4285715;">&nbsp;</span></p>
        <p><span style="font-size: 14.0px;line-height: 1.4285715;"><a href="/doc/en/lb2/Bibliographic-Import-Configuration.html">Bibliographic Import Configuration</a> explains how to configure Avalon to import metadata from an external source such as an OPAC.</span></p>
      </td>
    </tr>
    <tr>
      <td colspan="2">&nbsp;</td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-config/database.yml">config/database.yml</h3>
      </td>
    </tr>
    <tr>
      <td>Purpose</td>
      <td>Environment-specific database connection information for Rails.</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>YAML</td>
    </tr>
    <tr>
      <td>Example</td>
      <td><pre>production:<br>  adapter: mysql2<br>  host: localhost<br>  database: rails<br>  username: rails<br>  password: rails<br>  pool: 5<br>  timeout: 5000&nbsp;</pre></td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>See <a class="external-link" href="http://guides.rubyonrails.org/getting_started.html#configuring-a-database" rel="nofollow">Configuring a Database</a> in the Ruby on Rails Getting Started Guide for more options. Changing the database adapter will
        require updating Gemfile to require the correct adapter. <a href="/doc/en/lb2/Manual-Installation-Instructions.html#ManualInstallationInstructions-mysql2">Here</a> are the instructions for installing the mysql adapter called mysql2.</td>
    </tr>
    <tr>
      <td colspan="2">&nbsp;</td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-config/fedora.yml">config/fedora.yml</h3>
      </td>
    </tr>
    <tr>
      <td>Contents</td>
      <td>Environment-specific Fedora repository connection information for Hydra</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>YAML</td>
    </tr>
    <tr>
      <td>Example</td>
      <td><pre>production:<br>  user: fedoraAdmin<br>  password: fedoraAdmin<br>  url: <span class="nolink">http://127.0.0.1:8983/fedora</span></pre></td>
    </tr>
    <tr>
      <td colspan="2">&nbsp;</td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-config/matterhorn.yml">config/matterhorn.yml</h3>
      </td>
    </tr>
    <tr>
      <td><span>Contents</span></td>
      <td>Environment-specific Matterhorn connection information for Avalon's Matterhorn adapter</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>YAML</td>
    </tr>
    <tr>
      <td>Example</td>
      <td><pre>production:<br>  url: http://matterhorn_system_account:CHANGE_ME@127.0.0.1:8080/</pre></td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>This file specifies the system account used to send media to and fetch updates from Matterhorn, as opposed to the public Matterhorn root URL provided in avalon.yml, which is used solely for client-side interactions.</td>
    </tr>
    <tr>
      <td colspan="2">&nbsp;</td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-config/solr.yml">config/solr.yml</h3>
      </td>
    </tr>
    <tr>
      <td>Purpose</td>
      <td><span>Environment-specific Solr connection information for Hydra</span></td>
    </tr>
    <tr>
      <td>Format</td>
      <td>YAML</td>
    </tr>
    <tr>
      <td>Example</td>
      <td><pre>production:<br>  url: http://localhost:8983/solr/production</pre></td>
    </tr>
    <tr>
      <td colspan="2">&nbsp;</td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-config/role_map_<environment>.yml">config/role_map_&lt;environment&gt;.yml</h3>
      </td>
    </tr>
    <tr>
      <td><span>Contents</span></td>
      <td>Role groups and associated members to initialize the Hydra access controls database with</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>YAML</td>
    </tr>
    <tr>
      <td>Example</td>
      <td><pre>collection_manager:<br>  - archivist1@example.edu<br>  - archivist2@example.edu<br>group_manager:<br>  - donor1@example.com<br>manager:<br>  - researcher1@example.edu<br>administrator:<br>  - user1@example.edu<br>  - user2@otherinstitution.edu</pre></td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>Example environments: development, production, test. So the filename would look like role_map_production.yml for the production environment.</td>
    </tr>
  </tbody>
</table>

### config/controlled_vocabulary.yml

See [Managing Controlled Vocabularies](/doc/en/lb2/Managing-Controlled-Vocabularies.html).

### config/secrets.yml

Rails 4+ uses a secrets.yml file to store a secret key used for signed cookies as well as other things.  See [http://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#config-secrets-yml](http://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#config-secrets-yml) for more information.

# Opencast Matterhorn

<table>
  <tbody>
    <tr>
      <th colspan="2">
        <h3 id="ConfigurationFiles-etc/config.properties">etc/config.properties</h3>
      </th>
    </tr>
    <tr>
      <td><span>Contents</span></td>
      <td>Configuration info for Matterhorn</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>key=value</td>
    </tr>
    <tr>
      <td>Relevant Keys</td>
      <td>
        <p><code>org.opencastproject.server.url</code>: Public URL of the Matterhorn server<br><code>org.opencastproject.streaming.url</code>: Base URL of the streaming application<br><code>org.opencastproject.streaming.directory</code>: Directory where
          streaming derivatives will be written<br><code>org.opencastproject.composer.ffmpegpath</code>: Location of the ffmpeg binary<br><code>org.opencastproject.inspection.mediainfo.path</code>: Location of the mediainfo binary<br><code>org.avalonmediasystem.avalon.url</code>:
          Base URL of the Avalon server<span style="font-size: 10.0pt;line-height: 13.0pt;">&nbsp;</span></p>
      </td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>Other keys and their values are documented in comments within the file</td>
    </tr>
    <tr>
      <td colspan="2">&nbsp;</td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 style="text-align: left;" id="ConfigurationFiles-etc/encoding/avalon.properties(ADVANCED)">etc/encoding/avalon.properties <span style="font-size: 10.0pt;line-height: 13.0pt;color: rgb(255,0,0);">(ADVANCED)</span></h3>
      </td>
    </tr>
    <tr>
      <td>Contents</td>
      <td>Specifics of Avalon transcoding operations</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>key=value</td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>Allows specific tweaking of ffmpeg parameters for different content types and quality levels</td>
    </tr>
    <tr>
      <td colspan="2">&nbsp;</td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-etc/workflows/avalon-video.xml(ADVANCED)">etc/workflows/avalon-video.xml <span style="font-size: 10.0pt;line-height: 13.0pt;color: rgb(255,0,0);">(ADVANCED)</span></h3>
      </td>
    </tr>
    <tr>
      <td colspan="2" data-highlight-colour="grey">
        <h3 id="ConfigurationFiles-etc/workflows/avalon-audio.xml(ADVANCED)">etc/workflows/avalon-audio.xml <span style="font-size: 10.0pt;line-height: 13.0pt;color: rgb(255,0,0);">(ADVANCED)</span></h3>
      </td>
    </tr>
    <tr>
      <td>Contents</td>
      <td>Avalon-related transcoding and processing workflows</td>
    </tr>
    <tr>
      <td>Format</td>
      <td>XML</td>
    </tr>
    <tr>
      <td>Notes</td>
      <td>
        <p>See the <a class="external-link" href="http://opencast.jira.com/wiki/display/MHTRUNK/Create+a+Custom+Workflow" rel="nofollow">Matterhorn Workflow Documentation</a> (registration required). If using Adobe Media Server be sure to disable the distribute-hls
          step in both files.<span style="font-size: 10.0pt;line-height: 13.0pt;">&nbsp;</span></p>
      </td>
    </tr>
  </tbody>
</table>