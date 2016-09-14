# Installing OntoWiki on Ubuntu

This page contains notes about installing OntoWiki on a new Ubuntu server.
The server was from [Elastic Hosts](https://www.elastichosts.co.uk), running Ubuntu 16.04.

## Documentation

There are several pages documenting processes for installing OntoWiki on Ubuntu. Main page:

  - https://github.com/AKSW/OntoWiki/wiki/Install-Ontowiki

Other pages:

  - https://github.com/AKSW/OntoWiki/wiki/Setup
  - https://github.com/AKSW/OntoWiki/wiki/GetOntoWikiUsers
  - https://github.com/AKSW/OntoWiki/wiki/Ubuntu-Quick-Install-Guide
  - https://github.com/AKSW/OntoWiki/wiki/SetupDevelopers

## Create a server on ElasticHosts

You need to choose between a Virtual Machine and a Linux Container (I chose Ubuntu 16.04, as it was the latest LTS release available). I had problems installing PHP on the Linux Container, so opted for a Virtual Server instead. If you don't want the IP address to change, ten you need to buy a static IP address from ElasticHosts.

TODO - suggest settings for processor speed, RAM and storage.

## Configuring package repositories

To ensure that `apt` is set up properly, do this before installing anything:

    # apt-get update

### Setting up other repositories

This should not be necessary, but just in case:

The server needs to know where to look for packages. This is configured in `/etc/apt/sources.list`. 
Use https://repogen.simplylinux.ch/ to generate a new `sources.list` file, and replace the old one (saving it first!). Then, in order to retrieve the new list of packages:

    # apt-get update

## Sorting out locales

If you try installing packages without doing this, you will get some warnings from perl about unset environment variables.

Follow the instructions at [perlgeek.de](https://perlgeek.de/en/article/set-up-a-clean-utf8-environment) to generate locales (I used `en_GB.UTF-8 UTF-8`):

    # dpkg-reconfigure locales

Then use the up/down arrow keys to select the locales to generate, and press return to generate them.
The next screen allows you to select a default locale (I used `en_GB.UTF-8 UTF-8`).

## Create a non-root user

It's bad to do everything as root! Create a bew user `admin` with sudo access:

    # adduser admin
    # adduser admin www-data
    # adduser admin sudo
 
## Install system utilities

Later, we'll use git and make to install OntoWiki.

    # apt-get install git make

## Install Apache

Install apache2:

    # apt-get install apache2

### Test Apache

Assuming the installation went successfully, you should now see Apache's default start page when you visit http://<your server's ip addr>.

## Installing PHP

Using documentation:

  - https://www.howtoforge.com/tutorial/install-apache-with-php-and-mysql-on-ubuntu-16-04-lamp/
  - https://github.com/AKSW/OntoWiki/wiki/Ubuntu-Quick-Install-Guide

    # apt-get install php7.0 libapache2-mod-php7.0 php7.0-odbc

Error! See http://askubuntu.com/questions/822436/errors-installing-php7-0-fpm-on-ubuntu-16-04

## Install OntoWiki

I installed it from GitHub:

    # cd /var/www/html
    # git clone https://github.com/AKSW/OntoWiki.git
    # apt-get install make
    
