<https://docs.vanillaframework.io> is served by Apache2 on `demo.haus`. The config file is at `/etc/apache2/sites-enabled/060-docs.vanillaframework.io-le-ssl.conf`:

``` apache
<IfModule mod_ssl.c>
  <VirtualHost *:443>
    ServerName docs.vanillaframework.io

    ErrorLog ${APACHE_LOG_DIR}/docs.vanillaframework.io.error.log
    CustomLog ${APACHE_LOG_DIR}/docs.vanillaframework.io.access.log combined

    # Letsencrypt certificate setup
    SSLCertificateFile /etc/letsencrypt/live/jenkins.demo.haus-0001/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/jenkins.demo.haus-0001/privkey.pem
    SSLCertificateChainFile /etc/letsencrypt/live/jenkins.demo.haus-0001/chain.pem
    Include /etc/letsencrypt/options-ssl-apache.conf

    DocumentRoot "/srv/docs.vanillaframework.io"

    RewriteEngine on
    RewriteRule ^/([a-zA-Z]{2})/(.*)(/|.html)$ $1/$2 [R]

    RewriteCond %{DOCUMENT_ROOT}%{REQUEST_FILENAME}.html -f
    RewriteRule ^(.*)$ $1.html [L]

    RedirectMatch ^/$ /en/

  </VirtualHost>
</IfModule>
```

If the site is down, check Apache is running (`sudo service apache2 status`), and try restarting it with `sudo service apache2 status`.

It may also help to inspect the site error log at `/var/log/apache2/docs.vanillaframework.io.error.log`, or the general Apache error log at `/var/log/apache2/error.log`.
