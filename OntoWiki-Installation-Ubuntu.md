# Installing OntoWiki on Ubuntu

This page contains notes about installing OntoWiki on a new Ubuntu server.
The server was from [Elastic Hosts](https://www.elastichosts.co.uk), running Ubuntu 16.04.

## Documentation

There are several pages documenting processes for installing OntoWiki on Ubuntu:

  - https://github.com/AKSW/OntoWiki/wiki/Install-Ontowiki
  - https://github.com/AKSW/OntoWiki/wiki/Setup
  - https://github.com/AKSW/OntoWiki/wiki/GetOntoWikiUsers
  - https://github.com/AKSW/OntoWiki/wiki/Ubuntu-Quick-Install-Guide
  - https://github.com/AKSW/OntoWiki/wiki/SetupDevelopers

## Apache

The server comes with apache2 installed. For verification of this, you should see the Apache2 Ubuntu Default Page at: http://5.152.176.135/. Note: The IP address for our ElasticHosts server is currently dynamic - login to https://lon-b.elastichosts.com/accounts/login/ to see its current value. TODO - pay them for a static IP address. 

## Configuring package repositories

The server needs to know where to look for packages. This is configured in `/etc/apt/sources.list`. 
Use https://repogen.simplylinux.ch/ to generate a new `sources.list` file, and replace the old one (saving it first!). Then, in order to retrieve the new list of packages:

    # apt-get update

TODO: add an example of a working sources.list file here, once we have one.

## Installing PHP

Using https://www.howtoforge.com/tutorial/install-apache-with-php-and-mysql-on-ubuntu-16-04-lamp/ as a guide,

    apt-get install php7.0 libapache2-mod-php7.0

Error! See http://askubuntu.com/questions/822436/errors-installing-php7-0-fpm-on-ubuntu-16-04

