# OntoWiki

## Installation on Mac OS/X

One needs to look at both the [OntoWiki installation](https://github.com/AKSW/OntoWiki/wiki/Install-Ontowiki) guide and the [Installation Guide for Mac OS/X](https://github.com/AKSW/OntoWiki/wiki/Installation-Guide-Mac-OSX). The latter is based around the use of HomeBrew, whereas I use MacPorts. This section contains notes relating to the installation using MacPorts.

## Installing OntoWiki

I installed OntoWiki under the webroot at `/Library/Server/Web/Data/Sites/Default/`

    $ cd /Library/Server/Web/Data/Sites/Default/
    $ git clone https://github.com/AKSW/OntoWiki.git
    $ cd OntoWiki

The following extra steps are necessary before running 'make install' in the OntoWiki directory. See [composer bug report](https://github.com/composer/composer/issues/4929) for background to some of this.

    $ sudo port install php70-odbc
    $ sudo port install php70-iconv
    $ sudo port install php70-openssl

This will also cause the `php70` package to be installed, if not already there. One then needs to get `php70` to be used as the `php` command. Assuming you have MacPorts set to install in the standard place (`/opt/local`):

    $ ln -s /opt/local/bin/php70 /opt/local/bin/php

Open question: How to get the local web server to use the correct version of php.

## Installing Virtuoso


Note that there seems to be a conflict between the packages `php70-odbc` and `virtuoso-7`. This was resolved by deactivating and forceably reactivating the packages:

    $ sudo port deactivate php-odbc
    $ sudo port install virtuoso-7
    $ sudo port activate -f virtuoso-7

That's not very nice, but (so far) seems not to have caused a problem.


## Setting up ODBC


To use the virtuoso lib from macports (assuming has installed to the standard place `/opt/local`), we set the contents of `/opt/local/etc/odbcinst.ini` to:

    [virtuoso-odbc]
    Driver = /opt/local/lib/virtodbc.so

and `/opt/local/etc/odbc.ini` to:

    [ODBC Data Sources]
    VOS = Virtuoso
    
    [VOS]
    Driver = virtuoso-odbc
    Description = Virtuoso Open-Source Edition
    Address = localhost:1111

## Running Virtuoso

This assumes Virtuoso has been configured according to the [OntoWiki installation](https://github.com/AKSW/OntoWiki/wiki/Install-Ontowiki) guide.

    $ /opt/local/var/lib/virtuoso/ontowiki
    $ sudo virtuoso-t -f

## Web Server

With the above set-up, visiting `http://localhost/OntoWiki/index.php` produces an error (Perhaps I see this only because if have `debug = true` in `OntoWiki/config.ini`):

    Virtuoso adapter requires the ODBC extension to be loaded.

Is this because the standard Mac OS/X Web Server is using the system PHP, and not `php70` from MacPorts? Maybe. So, now I'm going to use `apache2` from MacPorts, and follow the [Macports/howto/PHP](https://trac.macports.org/wiki/howto/PHP) guide which refers also to the [MacPorts/howto/MAMP]{https://trac.macports.org/wiki/howto/MAMP) guide. 

    $ cd /opt/local/etc/php70/
    $ sudo cp php.ini-development php.ini
    $ sudo port install apache2
    $ sudo port install phpmyadmin
    $ sudo port install php70-apache2handler
    $ cd /opt/local/apache2/modules
    $ sudo /opt/local/apache2/bin/apxs -a -e -n php7 mod_php70.so

Following the [MacPorts/howto/MAMP]{https://trac.macports.org/wiki/howto/MAMP) guide, update `/opt/local/apache2/conf/httpd.conf` to contain:

    DirectoryIndex index.php index.html

and

    # Include PHP configurations
    Include conf/extra/mod_php70.conf

TODO: include httpd.conf diff here?
TODO: complete documentation when we get OntoWiki working!