# Let's Encrypt

[Lets's Encrypt](https://letsencrypt.org/) for free SSL/TLS certificates.

There's plenty of documentation at the above link. 


However, there's a problem:
```
$ sudo certbot -d data1.solidarityeconomy.coop
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator apache, Installer apache
Starting new HTTPS connection (1): acme-v01.api.letsencrypt.org
Obtaining a new certificate
Performing the following challenges:
Client with the currently selected authenticator does not support any combination of challenges that will satisfy the CA.
```

A temporary fix to this was proposed at https://github.com/certbot/certbot/issues/5405, but certificates installed this way would fail to renew :-(.
There's a very useful discussion at https://github.com/certbot/certbot/issues/5447, which points out that you need to ensure you have `certbot` cersion at least `0.21`.
I needed a `dist-upgrade` to get this:
```
$ sudo apt-get dist-upgrade
...
$ certbot --version
certbot 0.22.2 
```
$ sudo certbot -d data1.solidarityeconomy.coop
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator apache, Installer apache
Cert not yet due for renewal

You have an existing certificate that has exactly the same domains or certificate name you requested and isn't close to expiry.
(ref: /etc/letsencrypt/renewal/data1.solidarityeconomy.coop.conf)

What would you like to do?
-------------------------------------------------------------------------------
1: Attempt to reinstall this existing certificate
2: Renew & replace the cert (limit ~5 per 7 days)
-------------------------------------------------------------------------------
Select the appropriate number [1-2] then [enter] (press 'c' to cancel): 1
Keeping the existing certificate
Created an SSL vhost at /etc/apache2/sites-available/data1.solidarityeconomy.coop-le-ssl.conf
Deploying Certificate to VirtualHost /etc/apache2/sites-available/data1.solidarityeconomy.coop-le-ssl.conf
Enabling available site: /etc/apache2/sites-available/data1.solidarityeconomy.coop-le-ssl.conf

Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.
-------------------------------------------------------------------------------
1: No redirect - Make no further changes to the webserver configuration.
2: Redirect - Make all requests redirect to secure HTTPS access. Choose this for
new sites, or if you're confident your site works on HTTPS. You can undo this
change by editing your web server's configuration.
-------------------------------------------------------------------------------
Select the appropriate number [1-2] then [enter] (press 'c' to cancel): 2
Redirecting vhost in /etc/apache2/sites-enabled/data1.solidarityeconomy.coop.conf to ssl vhost in /etc/apache2/sites-available/data1.solidarityeconomy.coop-le-ssl.conf

-------------------------------------------------------------------------------
Congratulations! You have successfully enabled
https://data1.solidarityeconomy.coop

You should test your configuration at:
https://www.ssllabs.com/ssltest/analyze.html?d=data1.solidarityeconomy.coop
-------------------------------------------------------------------------------
```
