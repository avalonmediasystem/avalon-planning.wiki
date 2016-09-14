---
title: "Configure Avalon with SSL"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Configure-Avalon-with-SSL.html
summary:
---

These instructions provide an example configuration for running the Avalon rails application over SSL.

1.  Become root

    `sudo su - root`

2.  Install mod_ssl if necessary

    `yum install mod_ssl`

3.  Obtain an SSL Certificate, key, and if necessary certificate chain file from your favorite certificate provider, or create a self-signed certificate for testing. In these instructions, these files will be referred to as certificate.cer, certificate_key.key, and certificate_chain.crt. Copy these files to /etc/pki/tls

    ```
    cp certificate.cer /etc/pki/tls/certs/.
    cp certificate_key.key /etc/pki/tls/certs/.
    cp certificate_chain.crt /etc/pki/tls/certs/.
    ```

4.  Once those three required files are in the certs directory (or wherever you decide to put them), setup the default SSL virtual host by editing the ssl config file.  Match the following lines to point to the three files  

    ```
    cd /etc/httpd/conf.d
    vim ssl.conf
    ```

    ```
    SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:RC4+RSA:+HIGH:+MEDIUM:+LOW
    SSLCertificateFile /etc/pki/tls/certs/certificate.cer
    SSLCertificateKeyFile /etc/pki/tls/certs/certificate_key.key
    SSLCertificateChainFile /etc/pki/tls/certs/certificate_chain.crt
    ```

5.  Backup the avalon configuration file

    `mv 10-avalon.conf 10-avalon.conf.bak`

6.  Create a new avalon configuration file to redirect port 80 requests to SSL virtual host

    **/etc/httpd/conf.d/10-avalon.conf**

    ```
    NameVirtualHost *:80
    <VirtualHost *:80>
      ServerName avalon.example.edu
      RewriteEngine On
      RewriteCond %{REQUEST_URI} !=/authorize
      RewriteCond %{REQUEST_URI} !=/authorize.txt
      RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [NE,L,R=permanent]

      RailsEnv development
      DocumentRoot /var/www/avalon/current/public/
      <Directory /var/www/avalon/current/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Order allow,deny
        allow from all
      </Directory>
      ErrorLog /var/log/httpd/avalon_error.log
      LogLevel warn
      CustomLog /var/log/httpd/avalon_access.log combined
      ServerSignature Off
    </VirtualHost>
    ```

7.  Create a new avalon ssl configuration file to setup SSL virtual host, configure it to use your certificate, and check that the RailsEnv is set properly.

    **/etc/httpd/conf.d/15-avalon-ssl.conf**

    ```
    NameVirtualHost *:443
    <VirtualHost *:443>
      ServerName avalon.example.edu
      RailsEnv production
      DocumentRoot /var/www/avalon/current/public/
      <Directory /var/www/avalon/current/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Order allow,deny
        allow from all
      </Directory>
      SSLEngine on 
      SSLOptions +StrictRequire 
      SSLCertificateFile /etc/pki/tls/certs/certificate.cer
      SSLCertificateKeyFile /etc/pki/tls/certs/certificate_key.key
      SSLCertificateChainFile /etc/pki/tls/certs/certificate_chain.crt
      ErrorLog /var/log/httpd/avalon.example.edu.log
      LogLevel warn
      CustomLog /var/log/httpd/avalon.example.edu_access.log combined
      ServerSignature Off
    </VirtualHost>
    ```

8.  Restart httpd

    ```
    service httpd stop
    service httpd start
    ```

9.  Update Matterhorn's Avalon configuration to use https.

    **/usr/local/matterhorn/etc/config.properties**

    `org.avalonmediasystem.avalon.url=https://localhost/`

<div class="confluence-information-macro confluence-information-macro-information">

<div class="confluence-information-macro-body">

To avoid mixed content warnings, streaming will need to be encrypted (RTMPE or RTMPS, and HTTPS for HLS). Make necessary changes to your streaming server configurations, then update streaming server base URLs in config/avalon.yml.

</div>

</div>