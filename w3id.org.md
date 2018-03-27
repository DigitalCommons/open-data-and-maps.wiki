# w3id.org

Similar to Purl.org, [w3id.org](https://w3id.org/) provided permanent identifiers for the web. We can use identifiers like this:
```
https://w3id.org/coops-uk/2017/R001234
```
and configure w3id.org to redirect this URI to a web server under our control. 
This is done by modifying the [w3id.org git repo](https://github.com/perma-id/w3id.org).

## Testing our changes to w3id.org

The first step is to clone our fork of the repository to an Apache web server under our control.
We need to ensure that this Apache instance is configured correctly:

### Apache must have `mod-rewrite` enabled:
```
# See what's enabled:
$ ls /etc/apache2/mods-enabled/

# Enable mod-rewrite if necessary:
$ sudo a2enmod rewrite
$ sudo service apache2 restart
```

### Apache must allow override of main config
... by `.htaccess` files, because that is how `w3id.org` is configured.
See [Apache docs on AllowOverride](https://httpd.apache.org/docs/2.4/mod/core.html#allowoverride).

### SSL must be enabled

We have a LetsEncrypt certificate. Its status can be reviewed here: https://www.ssllabs.com/ssltest/analyze.html?d=w3id.solidarityeconomy.coop&latest

w3id.org uses https.
Details to follow...
[how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04).

  