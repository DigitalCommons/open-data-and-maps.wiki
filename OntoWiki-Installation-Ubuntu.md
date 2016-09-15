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
Use https://repogen.simplylinux.ch/ to generate a new `sources.list` file, and replace the old one (saving a copy first!). Then, in order to retrieve the new list of packages:

    # apt-get update

## Sorting out locales

If you try installing packages without doing this, you will get some warnings from perl about unset environment variables.

Following the instructions at [perlgeek.de](https://perlgeek.de/en/article/set-up-a-clean-utf8-environment) to generate locales (I used `en_GB.UTF-8 UTF-8`):

TODO- try running `locale` before and after the reconfigure to spot the difference.

    # dpkg-reconfigure locales

Then use the up/down arrow keys to select the locales to generate, and press return to generate them.
The next screen allows you to select a default locale (I used `en_GB.UTF-8 UTF-8`).

## Create a non-root user

TODO - should this section be moved further up, and none of the previous commands be done as root?

It's bad to do everything as root! Create a new user `admin` with sudo access (sudo access based on documentation at https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart):

    # adduser admin
    # adduser admin sudo

Log in as user `admin`. Everything else will be done from the `admin` account.

    # su - admin
 
## Install system utilities

Later, we'll use git and make to install OntoWiki.

    sudo apt-get install git make

## Set up firewall

TODO.

| port | what? |
| ----:| ----- |
| 80 | HTTP |
| 8890 | Virtuoso conductor |
| 22 | SSH |

## Install Apache and PHP

Using documentation:

  - https://www.howtoforge.com/tutorial/install-apache-with-php-and-mysql-on-ubuntu-16-04-lamp/
  - https://github.com/AKSW/OntoWiki/wiki/Ubuntu-Quick-Install-Guide

Install these packages:

    sudo apt-get install apache2 php7.0 libapache2-mod-php7.0 php7.0-odbc

Apache runs as user `www-data`, group `www-data` (you can verify this with `grep APACHE_RUN /etc/apache2/envvars`). We will set up files in the web home (`/var/www/html`) to be owned by the same user/group, and add our `admin` user to that group:

    sudo adduser admin www-data

Change the ownership of the web home files to `www-data` and allow any user in the `www-data` group to write to them:

    sudo chown -R www-data: /var/www/html
    sudo find /var/www/html -type f -exec chmod 664 {} + -o -type d -exec chmod 775 {} +

### Test Apache

    sudo apache2ctl restart

Assuming the installation went successfully, you should now see Apache's default start page when you visit http://192.168.1.100 (substitute the ip address of your server here).


## Install OntoWiki

OntoWiki depends on some PHP extensions:

    sudo apt-get install php7.0-xml php7.0-mbstring

Install OntoWiki from GitHub:

    cd /var/www/html
    git clone https://github.com/AKSW/OntoWiki.git
    cd OntoWiki
    make deploy
    
PROBABLY NEED THIS AGAIN?
Change the ownership of the web home files to `www-data` and allow any user in the `www-data` group to write to them:

    sudo chown -R www-data: /var/www/html
    sudo find /var/www/html -type f -exec chmod 664 {} + -o -type d -exec chmod 775 {} +

Configure Apache to cope properly with the OntoWiki directory under web root:

    sudo cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf.orig

Then add the following to `/etc/apache2/apache2.conf`:
(ACTUALLY I THINK THIS BUGGERS THINGS UP!!) Needs testing again.

    <Directory /var/www/html//OntoWiki>
        Options Indexes FollowSymLinks
        AllowOverride All
        Order allow,deny
        Allow from all
    </Directory>

TODO - work out if we need to set up ServerName in `apache2.conf` (at bottom of file, according to https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04). This certainly stops the erro messages you get when starting/stopping apache, but is it necessary for a disc image?

    ServerName  5.152.176.169

Check that you have made no errors:

    sudo apache2ctl configtest

TODO - mention changing config.ini to hold the virtuoso password:

    matt@ubuntu:/var/www/html/OntoWiki$ diff config.ini.dist config.ini
    39c39
    < store.virtuoso.password    = "dba"
    ---
    > store.virtuoso.password    = "admin"

Perhaps it makes more sense to install OntoWiki after Virtuoso so that the virtuoso users have been set up already. In any case we need to mention that "admin" is the password for the virtuoso dba account.

## Install Virtuoso

    sudo apt-get install virtuoso-opensource

This leads to the following message:

	Following installation, users and passwords in Virtuoso can be managed using the command line tools (see the full documentation) or via the Conductor web application which is installed by default at http://localhost:8890/conductor.
	Two users ("dba" and "dav") are created by default, with administrative access to Virtuoso. Secure passwords must be chosen for these users in order to complete the installation.
	If you leave this blank, the daemon will be disabled unless a non-default password already exists.
	Password for DBA and DAV users: 

NB pwd = admin

### Configure Virtuoso

According to https://github.com/AKSW/OntoWiki/wiki/Install-Ontowiki, there should be a file `/var/lib/virtuoso-opensource-6.1/db/virtuoso.ini`, but it does not exist. We'll pass on this for now, and return if we have problems.

In fact, the file exists at `/etc/virtuoso-opensource-6.1/virtuoso.ini`. So, perhaps we need to edit this in order to [copied fron Install OntoWiki]: 

Find the option "DirsAllowed", it is a comma-separated list of dirs from which Virtuoso is allowed to open files. Add your PHP's temp directory (usually /tmp) and your OntoWiki directory under your webroot.

I have tried doing this, but it has not fixed my current problem (Can't log in as SuperAdmin, can log in as Admin, but then can't add password property.) 

TODO -see what happens if we don't set DirsAllowed like this.

The docs (https://github.com/AKSW/OntoWiki/wiki/Install-Ontowiki) also say the we need to create a dir `sudo mkdir /var/lib/virtuoso-opensource-6.1/ontowiki`, but since there's no virtuoso.ini to put into it, I'm not sure that's correct. having made this dir, it remains empty after running OntoWiki, although perhaps it is needed for when we start adding real linked data - needs testing.

### Test Virtuoso

    sudo service virtuoso-opensource-6.1 restart
    sudo apache2ctl restart

See if the conductor, the web-based management tool for Virtuoso, is running. 
Visit http://5.152.176.169:8890/conductor/.

When I tried this, the virtuoso restart failed to start it, so I had to follow up with 

    sudo service virtuoso-opensource-6.1 start

## Configure ODBC

Save copies of the config files:

    sudo cp /etc/odbc.ini /etc/odbc.ini.orig
    sudo cp /etc/odbcinst.ini /etc/odbcinst.ini.orig

Edit the config files:

    sudo vi /etc/odbc.ini
	sudo vi /etc/odbcinst.ini

They should now look like this:

	$ cat /etc/odbcinst.ini
	[virtuoso-odbc]
	Driver = /usr/lib/odbc/virtodbc.so
	$ cat /etc/odbc.ini
	[ODBC Data Sources]
	VOS = Virtuoso

	[VOS]
	Driver = virtuoso-odbc
	Description=Virtuoso OpenSource Edition
	Address=localhost:1111

### Test ODBC

    cd /var/www/html/OntoWiki/
    make odbctest

## First run of OntoWiki

Visit http://192.168.1.100/OntoWiki with your browser. You should see a place to log in to OntoWiki.

Contrary to the documentation at https://github.com/AKSW/OntoWiki/wiki/Getting-Started-Users, t does not seem possible to log in to the SuperAdmin account. Instead, login as Admin, but leave the password field empty. You can then set a password and email address by using the top-level menu `User/Preferences`
