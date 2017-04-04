If <https://docs.vanillaframework.io> is down, you'll probably be seeing a "Server unavailable" error. In this case it will probably be fixed with:

``` bash
ssh {your-username}@demo.haus     # SSH to demo.haus
cd /srv/docs.vanillaframework.io  # Enter the main directory
nohup caddy &                     # Run the server
```

If this doesn't help, you may need to understand the setup.

## Details

The first frontend for serving docs.vanillaframework.io is Apache2. The config file is at `/etc/apache2/sites-enabled/060-docs.vanillaframework.io-le-ssl.conf`:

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

    RewriteEngine on
#    RewriteRule ^/en/patterns/lists/$ en/patterns/lists [R]
    RewriteRule ^/([a-zA-Z]{2})/(.*)(/|.html)$ $1/$2 [R]

    <Proxy *>
        Order deny,allow
        Allow from all
    </Proxy>

    ProxyPreserveHost on
    ProxyPass / http://127.0.0.1:8543/ nocanon
  </VirtualHost>
</IfModule>
```

If you need to edit this and restart Apache with `sudo service apache2 reload`.

This then proxies everything through to <http://127.0.0.1:8543/>, which should be run by `caddy`, as mentioned above. The config for caddy is at `/srv/docs.vanillaframework.io/Caddyfile`:

``` apache
http://127.0.0.1:8543/en/, http://docs.vanillaframework.io:8543/en/ {
    ext .html
    root en/
}

http://127.0.0.1:8543, http://docs.vanillaframework.io:8543 {
    redir / /en/ 302
}
```
