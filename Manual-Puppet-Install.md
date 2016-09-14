---
title: "Manual Puppet Install"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Manual-Puppet-Install.html
summary:
---

<div class="confluence-information-macro confluence-information-macro-note">

<div class="confluence-information-macro-body">

This documentation is for Release 5.x. For documentation on previous releases, please select from the options below.

*   Release 1.x version of this page: [v.18](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=516164196). 
*   Release 2.x version of this page: [v.35](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=517669571).
*   Release 3.0-3.2 version of this page: [v.57](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=519112280). 
*   Release 3.3 version of this page: [v.61](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=521179785).
*   Release 4.0 version of this page: [v.72](https://wiki.dlib.indiana.edu/pages/viewpage.action?pageId=523241375).

</div>

</div>

## Instructions

1.  Create and log into a CentOS 6.x or Red Hat Enterprise Linux 6.x system as a user with sudo rights

    <div class="confluence-information-macro confluence-information-macro-warning">

    <div class="confluence-information-macro-body">

    The current Puppet script has issues if executed on a clean, "minimal" CentOS. A "minimal desktop" CentOS is recommended.

    </div>

    </div>

2.  Become root

    `sudo -s`

3.  Disable SELinux (which we're not currently set up to support)

    ```
    echo 0 > /selinux/enforce 
    sed -ie "s/SELINUX=enforcing/SELINUX=permissive/" /etc/selinux/config
    ```

4.  Install puppet from the Puppet Labs repository

    ```
    rpm -ivh http://yum.puppetlabs.com/el/6/products/i386/puppetlabs-release-6-10.noarch.rpm
    yum install puppet
    ```

    <div class="confluence-information-macro confluence-information-macro-information">

    On CentOS 7

    <div class="confluence-information-macro-body">`rpm -ivh [http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm](http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm)`</div>

    </div>

5.  Install git

    `yum install git `

6.  Install Ruby 2.2.5 if ruby current version is lower

    ```
    ruby -v
    #The following command won't work the first time. 
    # It will request you download the signatures first 
    # and provide the command to download it.
    curl -sSL https://get.rvm.io | bash -s
    source /usr/local/rvm/scripts/rvm
    rvm install 2.2.5
    rvm use 2.2.5
    gem install bundler
    ```

7.  Install json extensions for the system ruby

    `gem install ruby-json`

8.  Download and extract the Avalon [install script](http://www.avalonmediasystem.org/downloads/avalon-installer-flat.tar.gz)

    ```
    wget http://www.avalonmediasystem.org/downloads/avalon-installer-flat.tar.gz -O flat.tar.gz 
    tar xzf flat.tar.gz
    cd avalon-installer-flat
    ```

9.  Set up the installation variables

    ```
    export INSTALL_DIR=`pwd`
    ln -s $INSTALL_DIR/files /etc/puppet/avalon_files
    ```

10.  Collect facts to feed to puppet about your installation, the following will create _hiera/data/custom.yaml_

    `ruby -r './fact_gatherer.rb' -e 'FactGatherer.gather_facts'`

    <div class="confluence-information-macro confluence-information-macro-information">

    Facter can't detect some early CentOS 7 versions, if so run

    <div class="confluence-information-macro-body">`yum update`</div>

    </div>

11.  Execute the puppet script

    ```
    rvm system do puppet apply --fileserverconfig=$INSTALL_DIR/fileserver.conf \
    --modulepath=$INSTALL_DIR/modules --hiera_config=$INSTALL_DIR/hiera/hiera.yaml \
    --templatedir=$INSTALL_DIR/templates manifests/init.pp --detailed-exitcodes
    ```

    <div class="confluence-information-macro confluence-information-macro-information">

    <div class="confluence-information-macro-body">

    If you see errors like "Could not prefetch firewall provider 'iptables'", then running `iptables --flush` will help.

    </div>

    </div>

    Be patient. The manifest needs to download, install and configure a whole lot of dependencies and servers. This could take 30 minutes or more even with a fast connection.

12.  When the script finishes, open a web browser and connect to the public address for your server (e.g.,[`http://avalon.example.edu/`](http://avalon.example.edu/)) Create a new user with email [archivist1@example.com](mailto:archivist1@example.com), this is the default collection_manager and group_manager.

**NOTE:** Puppet needs to download dozens of system packages, software distributions, source files, and other information, largely from trusted third party repositories. Sometimes, one or more repositories might be offline, unresponsive, or otherwise unavailable, causing Puppet to display a series of errors about failed dependencies. Fortunately, Puppet can usually figure out how to make things right. Simply repeat the `puppet apply ...` command in step 11 to try to repair the install.

## Ports

The Avalon Media System requires several ports to be open to client browsers. The [Vagrant Install](/doc/en/lb2/Vagrant-Virtual-Machine-Image-Installation-Instructions-VirtualBox-only-.html) handles all the port forwarding for local access automatically, but the manual install will require attention to make sure the required ports are open and accessible. [Here](/doc/en/lb2/Manual-Installation-Instructions.html#ManualInstallationInstructions-iptables) are the manual instructions.

<table>
  <tbody>
    <tr>
      <th>Port</th>
      <th>Purpose</th>
      <th>External?</th>
    </tr>
    <tr>
      <td>80</td>
      <td>HTTP (Avalon)</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td>1935</td>
      <td>RTMP (red5)</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td>5080</td>
      <td>HTTP (red5)</td>
      <td>No</td>
    </tr>
    <tr>
      <td>8983</td>
      <td>HTTP (Fedora/Solr)</td>
      <td>No</td>
    </tr>
    <tr>
      <td>18080</td>
      <td>HTTP (Matterhorn)</td>
      <td>Yes</td>
    </tr>
  </tbody>
</table>

## Using the System

*   You can find specific information about using the system in the [Collection Manager's Guide](https://wiki.dlib.indiana.edu/display/VarVideo/Collection+Manager%27s+Guide#CollectionManagersGuide). 
*   [Configure additional features](/doc/en/lb2/Technical-Documentation.html#TechnicalDocumentation-ConfiguringAvalon)
*   [Install sample content](/doc/en/lb2/Install-Sample-Content-Via-Command-Line.html)
*   [Known Issues](https://wiki.dlib.indiana.edu/display/VarVideo/Known+Issues) - a list of bugs, workarounds, and cautions