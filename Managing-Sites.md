Add, publish, and remove sites from the Falcon Static Site Manager (Falcon SSM) dashboard.

Not installed yet? See the [Server Admins Guide](Server-Admins-Guide). Examples use the same values: service user `falcon`, web root `/var/www`, and Caddyfile `/etc/caddy/Caddyfile`.

> **Changes are not live until you select Reload.** Adding or removing a site only edits the Caddyfile.

## Before You Add a Site

- Point the domain's DNS at this server.
- Open ports 80 and 443, so Caddy can get an HTTPS certificate.

## Site Types

| Type | Use it for |
|---|---|
| **Static site** | HTML, CSS, JavaScript, and image files on this server |
| **Reverse proxy** | An app already running on a port, such as `127.0.0.1:8080` |

## Add a Static Site

1. Under **Add domain**, enter the domain, such as `blog.example.net`.
2. Set **Type** to **Static site**.
3. For a root domain such as `example.net`, optionally select **Redirect to www**.
4. Select **Add domain**.
5. Upload your files (see below).
6. Select **Reload**.

### Where files go

Falcon SSM creates a folder named after the domain, with dots changed to dashes:

| Domain | Folder |
|---|---|
| `blog.example.net` | `/var/www/blog-example-net` |
| `example.net` | `/var/www/example-net` |
| `example.net` with **Redirect to www** | `/var/www/www-example-net` |

**Redirect to www** creates two entries: the `www.example.net` site, and a redirect from `example.net`. Both domains need DNS.

### Upload files

Run this on your computer. The folder needs an `index.html`:

```shell
rsync -av ./site/ falcon@your-server:/var/www/blog-example-net/
```

File updates are live right away, with no reload. Browsers may keep old copies:

- **HTML:** up to 5 minutes.
- **CSS, JavaScript, images, and fonts:** up to 1 year. Rename the file when it changes, such as `style.v2.css`.

Page addresses work without `.html`, so `/about` serves `about.html`.

## Add a Reverse Proxy

1. Under **Add domain**, enter the domain, such as `app.example.net`.
2. Set **Type** to **Reverse proxy**.
3. Enter the **Upstream** as `host:port`, such as `127.0.0.1:8080`. Leave out `http://`.
4. Select **Add domain**.
5. Select **Reload**.

Built-in limits:

- Requests over 64 MB are rejected.
- Paths starting with `/.git` or `/.env` return 403.
- Each proxy logs to its own file, such as `/var/log/caddy/app-example-net.log`.

## Change a Site

There is no edit button. Remove the site, add it again with the new settings, then select **Reload**.

## Remove a Site

1. Under **Managed sites**, select **Remove** next to the site.
2. Select **Remove site** to confirm.
3. Select **Reload**.

- A site added with **Redirect to www** has two entries. Remove both.
- Static files stay on disk. To delete them too, check the path, then run:

```shell
rm -r /var/www/blog-example-net   # permanent
```

## Editing the Caddyfile by Hand

Falcon SSM only manages blocks between these markers:

```text
# BEGIN falcon-ssm id=blog-example-net type=static domains=blog.example.net
...
# END falcon-ssm id=blog-example-net
```

- Do not change or delete the marker lines. The site would no longer appear in the dashboard.
- Edits between the markers are lost when the site is removed.
- Everything outside the markers is left alone. Those sites do not appear under **Managed sites**.

## Backups

Every add or remove first saves a copy of the Caddyfile. The newest 20 are kept by default. If a change makes the Caddyfile invalid, Falcon SSM restores the previous version automatically.

To restore one yourself, run these as the service user. This replaces the whole Caddyfile, including edits made by hand since that backup:

```shell
cd /var/lib/static-site-manager/backups
ls                                                  # names are UTC times, newest last
diff Caddyfile.<timestamp> /etc/caddy/Caddyfile     # see what will change
cp Caddyfile.<timestamp> /etc/caddy/Caddyfile
```

Then select **Reload** in the dashboard.

## Troubleshooting

For login, permission, and reload errors, see the [Server Admins Guide](Server-Admins-Guide#troubleshooting).

#### Changes waiting. Reload Caddy to apply.

**Cause:** A site was added or removed, but Caddy has not been reloaded.

```shell
# Select Reload in the dashboard, or run:
sudo systemctl reload caddy
```

#### Error: Invalid domain: https://example.net

**Cause:** The domain includes `https://`, a path, a port, or a character that is not allowed.

```shell
example.net   # enter only the domain
```

#### Error: Upstream must look like host:port, e.g. 127.0.0.1:8080.

**Cause:** The upstream includes `http://` or a path, or has no port.

```shell
127.0.0.1:8080   # enter only host:port
```

#### Error: Already configured: blog.example.net

**Cause:** The domain is already in the Caddyfile, or another site has the same ID. For example, `my-site.com` and `my.site.com` both become `my-site-com`.

```shell
grep -nE 'blog.example.net|id=blog-example-net' /etc/caddy/Caddyfile
```

#### HTTP ERROR 404

**Cause:** The site's folder has no `index.html`, or the files are in the wrong folder.

```shell
ls -l /var/www/blog-example-net
```

#### HTTP ERROR 403

**Cause:** Caddy cannot read the files, or the path is blocked on a reverse proxy.

```shell
chmod -R u=rwX,go=rX /var/www/blog-example-net
```

#### HTTP ERROR 502

**Cause:** The app behind the reverse proxy is stopped or uses a different port.

```shell
curl -I http://127.0.0.1:8080
sudo ss -ltnp 'sport = :8080'
```

#### Certificate or secure connection error

**Cause:** DNS does not point to this server, ports 80 and 443 are closed, or Caddy has not been reloaded.

```shell
dig +short blog.example.net
sudo journalctl -u caddy -n 50 --no-pager
```
