---
title: "Upgrading Avalon 2.0 to Avalon 3.0"
lang: en
layout: page
keywords: LoopBack
tags:
sidebar: lb2_sidebar
permalink: /doc/en/lb2/Upgrading-Avalon-2.0-to-Avalon-3.0.html
summary:
---

## Preparing for the Upgrade

There are some steps you can take to make the upgrade and transition to Avalon 3.0 smoother. Before doing anything to prepare for the upgrade, backup your Avalon 2.0 installation.

Dropboxes are now in sub-folders with the name of the related collection instead of there being just one system-wide dropbox.  When a collection is created or its name changes an email is sent to all members of the administrator group so that any additional system configuration can be performed if these directories are exposed via sftp, samba, etc.

Avalon can now perform some basic management of master files after they have been successfully processed.  More information on [Master File Management](/doc/en/lb2/Master-File-Management.html) and [Master and Derivative File Locations](/doc/en/lb2/Master-and-Derivative-File-Locations.html).

[Permalinks](/doc/en/lb2/Permalinks.html) can be minted and assigned to media objects and master files upon publishing if configured.

Instructions

The following instructions will work for any Avalon 2.0 installation that used Puppet as its source. This includes the [portable VM Image Installation](/doc/en/lb2/VM-Image-Installation-Instructions-portable-.html), the [Vagrant Virtual Machine Installation](/doc/en/lb2/Vagrant-Virtual-Machine-Image-Installation-Instructions-VirtualBox-only-.html), and the [Manual Puppet Install](/doc/en/lb2/Manual-Puppet-Install.html).

The one important piece of information you will need from the previous install is the name of the avalon dropbox user. The default is "avalondrop" (and the portable VM image uses this value), but it may have been changed during Step 6 of the Vagrant installation or Step 8 of the Puppet installation.

Upgrading is fairly simple, and must be run as the root user from a bash prompt on the Avalon system. The process for this depends on which kind of installation you have.

*   Portable VM image:  
    Open a terminal window from within the VM console, and type `su root` to become the root user. This will require the root password you provided the first time the system was booted.
*   Vagrant virtual machine:  
    From within the original installer directory (from step 4 of the [Vagrant Virtual Machine Image Installation Instructions](/doc/en/lb2/Vagrant-Virtual-Machine-Image-Installation-Instructions-VirtualBox-only-.html)), type `vagrant ssh` to log in as the vagrant user, then type `sudo -i` to become the root user.
*   Manual Puppet installed machine:  
    Log in and become root as you did in steps 1 and 2 of the [Manual Puppet Install](/doc/en/lb2/Manual-Puppet-Install.html) instructions.

Once you have a root prompt, proceed with the upgrade as follows:

**Download the new installer**

```
# 1\. download and extract the installer with all dependencies included
$ wget http://www.avalonmediasystem.org/downloads/avalon-installer-flat.zip
$ unzip avalon-installer-flat.zip
$ cd avalon-installer-flat

# 2\. upgrade RVM
$ rvm get stable

# 3\. set the installation directory to the R3 avalon installer
$ ln -sf $(pwd)/files /etc/puppet/avalon_files

# 4\. fix the dropbox chroot in the ssh configuration
$ perl -pi.bak -e 's/Group dropbox/User avalondrop/' /etc/ssh/sshd_config
$ service sshd restart

# 5\. remove the Avalon deploy tag
$ rm -f /var/www/avalon/bare-deploy

# 6\. explicitly add the domain name for Avalon with the hostname and port that is exposed to the world
$ nano /var/www/avalon/shared/avalon.yml
  domain:
    host: localhost
    port: 3000

# 7\. collect facts to feed to puppet about your installation
$ ruby -r './fact_gatherer.rb' -e 'FactGatherer.gather_facts'

# 8\. apply the puppet manifest
$ puppet apply --fileserverconfig=fileserver.conf --modulepath=modules \
	--hiera_config=hiera/hiera.yaml --templatedir=templates manifests/init.pp
```

If you didn't load the sample content before, [try it out](/doc/en/lb2/Install-Sample-Content-Via-Command-Line.html) to test your R3 avalon upgrade.