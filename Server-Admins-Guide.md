Install, secure, and fix Falcon Static Site Manager (Falcon SSM).

Examples use these values. Replace them with your own:

| Item | Example |
|---|---|
| Service user (not root) | `falcon` |
| App directory | `/opt/falcon-ssm` |
| Manager domain | `manage.example.net` |

## Setup

**Requirements:** Linux with systemd, Python 3.9+, Git, Caddy, and `sudo`.

Log in as the service user. It needs `sudo` rights during setup.

### 1. Install

```shell
sudo install -d -o "$USER" -g "$(id -gn)" /opt/falcon-ssm
git clone https://github.com/faulkner-re/Falcon-SSM.git /opt/falcon-ssm
cd /opt/falcon-ssm
./first_time_install.sh
```

The installer creates the virtualenv, `.env`, missing directories, and the systemd unit. It may prompt for your `sudo` password. The service is enabled but not started.

### 2. Configure

```shell
nano /opt/falcon-ssm/config.ini
```

| Section | Key | Set to |
|---|---|---|
| `[server]` | `manager_domain` | Your manager domain |
| `[auth]` | `method` | `pam` or `env` (see [Authentication Methods](#authentication-methods)) |
| `[caddy]` | `caddyfile`, `web_root`, `site_log_dir` | Your server's paths |
| `[dashboard]` | `log_file` | The log shown on the dashboard |

Keep `host = 127.0.0.1` and `secure_cookies = true` in production.

### 3. Allow Caddy control

```shell
sudo visudo -f /etc/sudoers.d/falcon-ssm
```

Add this line. The paths must match `systemctl_binary` and `service_name` in `config.ini`:

```text
falcon ALL=(root) NOPASSWD: /usr/bin/systemctl start caddy, /usr/bin/systemctl stop caddy, /usr/bin/systemctl reload caddy
```

### 4. Proxy the manager through Caddy

Add this to your Caddyfile, then reload Caddy:

```text
manage.example.net {
	reverse_proxy 127.0.0.1:8743
}
```

```shell
sudo systemctl reload caddy
```

### 5. Start

```shell
sudo systemctl start falcon-ssm
systemctl status falcon-ssm
```

Open `https://manage.example.net` and sign in.

Restart after any change to `config.ini` or `.env`:

```shell
sudo systemctl restart falcon-ssm
```

## Authentication Methods

Choose one with `method` under `[auth]` in `config.ini`.

| Method | Signs in with | Best for |
|---|---|---|
| `pam` (default) | Linux accounts | Servers with existing admin accounts |
| `env` | One account stored in `.env` | A single shared admin |

### PAM

```ini
[auth]
method = pam
admin_groups = sudo, wheel
```

- The user must belong to a group in `admin_groups`.
- Root can never sign in.
- The app runs unprivileged. Standard Linux PAM then usually verifies only the service user's own password. For other accounts, see [Invalid username or password](#error-invalid-username-or-password).

### Env

Generate a password hash:

```shell
cd /opt/falcon-ssm
venv/bin/python -c "from getpass import getpass; from werkzeug.security import generate_password_hash as g; print(g(getpass()))"
```

Add the account to `.env`. Keep the single quotes:

```shell
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH='paste-the-hash-here'
```

Then set the method in `config.ini`:

```ini
[auth]
method = env
```

### Login lockout

After `max_attempts` failures (default 5), that username and IP address are locked out for `lockout_seconds` (default 300). This applies to both methods.

### Cloudflare Turnstile (optional)

Adds a bot check to the login page. It works with both methods and is off by default.

1. In Cloudflare, add your manager domain to the widget's hostnames.
2. Set the site key and hostname in `config.ini`:

   ```ini
   [turnstile]
   site_key = your-site-key
   hostnames = manage.example.net
   ```

3. Set the secret key in `.env`:

   ```shell
   TURNSTILE_SECRET=your-secret-key
   ```

4. Restart the app. Keep SSH access open until you have signed in successfully.

## Troubleshooting

Check the log first:

```shell
sudo journalctl -u falcon-ssm -n 50 --no-pager
```

### Startup errors

These appear in the log.

#### SSM_SECRET_KEY must be set to at least 32 characters

**Cause:** The key in `.env` is missing or too short.

```shell
cd /opt/falcon-ssm
sed -i '/^SSM_SECRET_KEY=/d' .env
echo "SSM_SECRET_KEY=$(python3 -c 'import secrets; print(secrets.token_hex(32))')" >> .env
sudo systemctl restart falcon-ssm
```

#### ADMIN_USERNAME and ADMIN_PASSWORD_HASH are required for env auth

**Cause:** `method = env` is set, but the account is missing from `.env`.

```shell
nano /opt/falcon-ssm/.env   # set both values
sudo systemctl restart falcon-ssm
```

#### [turnstile] hostnames must be set when site_key is configured

**Cause:** Turnstile has a site key but no hostnames.

```shell
nano /opt/falcon-ssm/config.ini   # hostnames = manage.example.net
sudo systemctl restart falcon-ssm
```

#### TURNSTILE_SECRET must be set when [turnstile] site_key is configured

**Cause:** Turnstile has a site key but no secret key.

```shell
nano /opt/falcon-ssm/.env   # TURNSTILE_SECRET=your-secret-key
sudo systemctl restart falcon-ssm
```

#### Address already in use

**Cause:** Another process is using the port.

```shell
sudo ss -ltnp 'sport = :8743'     # find the process
nano /opt/falcon-ssm/config.ini   # or change port, then update the Caddy proxy
sudo systemctl restart falcon-ssm
```

### Login errors

#### Error: Invalid username or password.

**Cause:** Wrong credentials, the user is not in an admin group, or PAM cannot verify another user's password.

```shell
id alice                         # must list a group from admin_groups
sudo usermod -aG sudo alice      # grants full sudo; use wheel on RHEL-based systems

# Debian/Ubuntu, PAM for accounts other than the service user.
# This lets the service user read all password hashes. Use method = env to avoid it.
sudo usermod -aG shadow falcon
sudo systemctl restart falcon-ssm
```

#### Error: Too many attempts. Try again later.

**Cause:** The login is locked after repeated failures.

```shell
# Wait 5 minutes (default), or clear all lockouts:
sudo systemctl restart falcon-ssm
```

#### Error: Bot check failed. Try again.

**Cause:** Turnstile was not completed, the hostname or secret is wrong, or Cloudflare is unreachable.

```shell
sudo journalctl -u falcon-ssm | grep turnstile_ | tail
curl -sI https://challenges.cloudflare.com | head -1

# Locked out? Turn Turnstile off:
sed -i 's/^site_key *=.*/site_key =/' /opt/falcon-ssm/config.ini
sudo systemctl restart falcon-ssm
```

#### Bad Request

**Cause:** The login page expired, or the site was opened over HTTP so the secure cookie was not sent.

```shell
# Reload the login page over HTTPS, then check:
curl -sI https://manage.example.net/login | head -1
```

### Dashboard errors

#### Error: Could not reach the server. Check your connection.

**Cause:** The app is stopped, or your network connection dropped.

```shell
systemctl status falcon-ssm caddy
sudo systemctl restart falcon-ssm
```

#### Error: Caddy reload failed: sudo: a password is required

**Cause:** The sudoers rule is missing or does not match.

```shell
sudo -l -U falcon                          # check the current rule
sudo visudo -f /etc/sudoers.d/falcon-ssm   # see Setup, step 3
```

#### Error: Caddyfile validation failed

**Cause:** The Caddyfile has an error, or the service user cannot open a file it uses. Failed site changes are rolled back automatically.

```shell
sudo -u falcon caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

#### Error: Could not run the requested system command.

**Cause:** A program path in `config.ini` is wrong, or the command timed out.

```shell
command -v caddy systemctl sudo
nano /opt/falcon-ssm/config.ini   # fix the *_binary paths
sudo systemctl restart falcon-ssm
```

#### Error: Could not read the Caddyfile.

**Cause:** The path is wrong, or the service user lacks read access.

```shell
grep '^caddyfile' /opt/falcon-ssm/config.ini
sudo chown falcon /etc/caddy/Caddyfile
```

#### Error: Could not write the Caddyfile.

**Cause:** The service user does not own the Caddyfile.

```shell
sudo chown falcon /etc/caddy/Caddyfile
```

#### Error: Could not back up the Caddyfile; no changes were made.

**Cause:** The backup directory is missing or not writable.

```shell
sudo install -d -o falcon -m 700 /var/lib/static-site-manager/backups
```

#### Error: Could not create /var/www/example-net.

**Cause:** The service user cannot write to `web_root`.

```shell
ls -ld /var/www
sudo chown falcon /var/www
```

#### Error: Already configured: example.net

**Cause:** The domain is already in the Caddyfile.

```shell
grep -n 'example.net' /etc/caddy/Caddyfile
# Remove it from the dashboard, or by hand if Falcon SSM did not add it.
```
