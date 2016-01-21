# openSUSE Leap / SLE

## Platform

This installation instructions are known to work in openSUSE Leap 42.1 and SUSE
Linux Enterprise Server 12 (including SP1).

## Introduction

When deploying Jangouts, you'll have to set up three components:

* A web server (in this guide we'll use Apache).
* Janus WebRTC Gateway.
* Jangouts itself.

Fortunately, packages are available for openSUSE and SLE.

In the configuration described in this guide, Apache will serve the Jangouts code
(just HTML, CSS and JavaScript) and will act as a proxy for Janus WebRTC Gateway.

On the other hand, it's highly recommended to use HTTPS. For example, Chrome
and Chromium 47 (and probably more recent version) will refuse to send WebRTC
content (neither audio or video) over plain HTTP. So this guide will assume
that you have a certificate for your webserver (you can generate an auto-signed
one with `gensslcert`).

### Install packages

Add the Jangouts repository for the distribution you're using. You should
check the [list of
repositories](http://download.opensuse.org/repositories/home:/mlin7442:/hackweek11/).
For example, for openSUSE Leap 42.1:

    zypper ar -f -r \
      http://download.opensuse.org/repositories/home:/mlin7442:/hackweek11/openSUSE_42.1/home:mlin7442:hackweek11.repo

Use `zypper` to install packages:

    zypper install jangouts janus-gateway apache2

### Configure Apache2

Jangouts package include some example files that you can take as inspiration. To configure
the SSL virtual host, just copy `/etc/apache2/vhosts.d/jangouts-ssl.conf.template` and tweak it
to fit your needs:

    cp /etc/apache2/vhosts.d/jangouts-ssl.conf{.template,}

Don't forget to adjust the paths to your SSL certificate and key!

In this scenario, the non-SSL virtual host will redirect users to the SSL one.
Create a file `/etc/apache2/vhosts.d/jangouts.conf` with the following content:

```ApacheConf
<VirtualHost *:80>
  RewriteEngine On
  # This checks to make sure the connection is not already HTTPS
  RewriteCond %{HTTPS} !=on
  RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L]
</VirtualHost>
```

For this configuration to work, you need to enable also some Apache features and modules:

    a2enflag SSL
    a2enmod proxy
    a2enmod proxy_wstunnel
    a2enmod rewrite

Finally, restart Apache:

    systemctl restart apache2

### Configure Janus WebRTC Gateway

To make things simpler, we're assuming that Apache and Janus are running in the
same server, so the communication between them won't be encrypted. In this
scenario, although Janus certificates won't be used at all, they must exist. You can
generate them with:

    openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 \
      -keyout /etc/janus/cert.key -out /etc/janus/cert.pem \
      -subj "/C=DE/ST=/L=/O=/CN=jangouts.local"

Make sure that those files are only readable by the `janus` user:

    chown janus:janus /etc/janus/cert.*
    chmod 0400 /etc/janus/cert.*

Now Janus must be able to run:

    systemctl restart janus

### Configure Jangouts

Jangouts configuration is a piece of cake. For this scenario, you only need to
set the Janus WebRTC Gateway URL. Adjust `/etc/jangouts/config.json` accordingly:

```json
{
  "janusServer": "ws://myserver.mydomain/janus/",
  "janusServerSSL": "wss://myserver.mydomain/janus/",
  "janusDebug": false,
  "httpsAvailable": true,
  "httpsUrl": null,
  "videoThumbnails": true
}
```

Of course, use your server name instead of `myserver.mydomain`. The first
setting won't be used at all, but it's won't hurt.

## Enjoy

You're done. Point your browser to https://myserver.domain/ and enjoy!