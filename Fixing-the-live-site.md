If <https://docs.vanillaframework.io> is down, fix it with:

``` bash
ssh {your-username}@demo.haus     # SSH to demo.haus
cd /srv/docs.vanillaframework.io  # Enter the main directory
nohup caddy &                     # Run the server
```

Or do it in one line:

``` bash
ssh {your-username}@demo.haus bash -c "cd /srv/docs.vanilla-framework.io; nohup caddy &"
```
