# Dockerize Mail

Move the running mail box (Dovecot, Postfix, Roundcube, SSH) into four containers on the same host. Everything here is typed by hand, so it's built for the fewest keystrokes: two short files, no config edits, nothing copied.

Run everything as root on the mail host, from the console.

## How it works

```text
              host network (same IPs, ports, hostname, /etc/hosts as before)
     :143,:24          :25            :80,:443            :22
 +-------------+  +-------------+  +-------------+  +-------------+
 |   dovecot   |  |   postfix   |  |  roundcube  |  |     ssh     |
 +-------------+  +-------------+  +-------------+  +-------------+
   |    |    \______ spool ______/        |            |      |
   |    |    (shared volume, unix         |            |      |
   |    |     sockets as on bare metal)   |            |      |
 /home  host sssd pipes            /opt/roundcube   /etc/ssh  /home/ssh_scoring
 (3 homes masked)
```

- **Host networking.** Every container uses `network_mode: host`, so `localhost:143`, `localhost:25`, `mssql` from `/etc/hosts`, DNS and the hostname all work exactly as they did. That's why no Dovecot, Postfix or Roundcube config needs changing.
- **Live configs.** `/etc/dovecot`, `/etc/postfix`, `/etc/ssh` and `/opt/roundcube` are mounted from the host, so every plugin, edit and cert comes along. To change a config, edit the host file as usual and `docker compose restart <service>`.
- **One image** (`debian:bookworm`) runs dovecot, postfix and ssh, so the `postfix` UID is the same everywhere. The Postfix/Dovecot unix sockets in the shared spool volume keep working, same as bare metal.
- **AD auth and lookups** go through the **host's** sssd: its socket directory (`/var/lib/sss/pipes`) is mounted into dovecot (logins) and postfix (recipient checks against `local_recipient_maps`). No sssd, krb5 or keytab in any container. **Leave host sssd running.**
- **Roundcube** runs on `php:8.2-apache` plus the MSSQL driver, serving `/opt/roundcube/public_html`.
- **ssh** sees the host's `passwd`/`group` but a shadow file holding only `ssh_scoring`, so no other account has a usable password inside it.
- **Masked homes.** dovecot has empty read-only mounts over the administrator, ssh_scoring and sysadmin homes, so it can't read or plant anything there.
- Bookworm, not trixie: Debian 13 ships Dovecot 2.4, which rejects 2.3 config.

Trade-off: with host networking, the containers aren't network-isolated from each other or the host, just like the bare-metal services before. The isolation is the filesystem: each container only sees what's mounted into it.

## 1. Install Docker

The ondrej/php PPA renamed itself, and apt refuses to update until that's accepted:

```bash
apt-get update --allow-releaseinfo-change-label
curl -fsSL https://get.docker.com | bash
```

## 2. Prep (4 commands)

```bash
mkdir /opt/md && cd /opt/md
getent shadow ssh_scoring > shadow && chmod 600 shadow
ln -s public_html /opt/roundcube/html
ls /home
grep -rh SSLCertificate /etc/apache2/sites-enabled/
```

- `shadow`: just the scoring user's line. If it's empty, ssh_scoring is an AD account and the ssh service won't work as written.
- The `html` symlink makes the PHP image's default doc root (`/var/www/html`) land on `public_html`, so `config/`, `logs/` and `temp/` stay off the web.
- `ls /home`: check what the AD admin's home is called. If it isn't `administrator`, use the real name in `compose.yaml`.
- `grep SSLCertificate`: if it shows anything other than `ssl-cert-snakeoil`, see the HTTPS cert gotcha before building.

## 3. Dockerfile

`/opt/md/Dockerfile`:

```Dockerfile
FROM php:8.2-apache-bookworm AS web
RUN apt-get update && apt-get install -y gnupg libicu-dev libzip-dev unixodbc-dev
RUN curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > /usr/share/keyrings/microsoft-prod.gpg
RUN curl https://packages.microsoft.com/config/debian/12/prod.list > /etc/apt/sources.list.d/ms.list
RUN apt-get update && ACCEPT_EULA=Y apt-get install -y msodbcsql18
RUN docker-php-ext-install intl zip && pecl install pdo_sqlsrv-5.12.0 && docker-php-ext-enable pdo_sqlsrv
RUN mv $PHP_INI_DIR/php.ini-production $PHP_INI_DIR/php.ini
RUN a2enmod ssl && a2ensite default-ssl

FROM debian:bookworm-slim
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y dovecot-imapd dovecot-lmtpd libnss-sss libpam-sss postfix openssh-server
RUN mkdir /run/sshd && sed -i '/loginuid/s/^/#/' /etc/pam.d/sshd
```

The `a2enmod ssl` line turns on HTTPS (the scorer logs in over 443), using the stock `default-ssl` site and the host's snakeoil cert from the mounted `/etc/ssl`. The `loginuid` line disables `pam_loginuid`, which fails in containers and kills every SSH session right after login.

## 4. compose.yaml

`/opt/md/compose.yaml`. Indent with spaces, never tabs.

```yaml
x-m: &m
  build: .
  network_mode: host
  restart: always
services:
  dovecot:
    <<: *m
    command: dovecot -F
    tmpfs: [/home/administrator:ro, /home/sysadmin:ro, /home/ssh_scoring:ro]
    volumes:
      - /etc/dovecot:/etc/dovecot:ro
      - /etc/ssl:/etc/ssl:ro
      - /home:/home
      - /var/lib/sss/pipes:/var/lib/sss/pipes
      - spool:/var/spool/postfix
  postfix:
    <<: *m
    command: sh -c "cp -r /h/* /etc/postfix && postconf -F '*/*/chroot=n' && postconf maillog_file=/dev/stdout && exec postfix start-fg"
    volumes:
      - /etc/postfix:/h:ro
      - /etc/ssl:/etc/ssl:ro
      - /etc/mailname:/etc/mailname:ro
      - /var/lib/sss/pipes:/var/lib/sss/pipes
      - spool:/var/spool/postfix
  ssh:
    <<: *m
    command: /usr/sbin/sshd -D -e
    security_opt: [no-new-privileges]
    volumes:
      - /etc/ssh:/etc/ssh:ro
      - /etc/passwd:/etc/passwd:ro
      - /etc/group:/etc/group:ro
      - ./shadow:/etc/shadow:ro
      - /home/ssh_scoring:/home/ssh_scoring
  web:
    <<: *m
    build: {context: ., target: web}
    security_opt: [no-new-privileges]
    volumes: [/opt/roundcube:/var/www, /etc/ssl:/etc/ssl:ro]
volumes:
  spool:
```

Check for typos, then build while the host services are still up:

```bash
docker compose config -q && docker compose build
```

`config -q` prints nothing if the file is valid. Otherwise it names the bad line.

Postfix mounts the host config read-only at `/h` and copies it in at every start. It then turns off chroot (the container is the isolation boundary) and sends logs to `docker compose logs postfix`. The host's files are never touched.

## 5. Cutover

```bash
postqueue -f; mailq
systemctl disable --now postfix dovecot apache2 ssh
docker compose up -d && docker compose ps
```

Run `mailq` until it's empty before the `systemctl` line. Don't add `sssd` to that line: dovecot authenticates through it.

## 6. Verify

```bash
docker compose exec dovecot getent passwd <aduser>
docker compose exec dovecot doveadm auth test <aduser>
docker compose exec postfix getent passwd <aduser>
docker compose exec postfix sh -c 'echo hi | sendmail <aduser>'
docker compose logs postfix | grep status=
curl -sI localhost
curl -skI https://localhost
ssh ssh_scoring@localhost
```

Then log into Roundcube in a browser and send a message to another user.

Logs: `docker compose logs -f <service>`. Dovecot logs to syslog, which doesn't exist in its container, so use `docker compose exec dovecot doveadm log errors` instead.

## Gotchas

- Config changes: edit the host file, then `docker compose restart <service>`. Only a Dockerfile change needs `docker compose up -d --build`.
- `ssh_scoring` password: `passwd ssh_scoring` on the host, then `getent shadow ssh_scoring > shadow` and `docker compose restart ssh`.
- If postfix exits complaining about `postlog`, the host `master.cf` has no postlog service. Delete `&& postconf maillog_file=/dev/stdout` from its command.
- `User unknown in local recipient table` from postfix means it can't see AD users. Check the postfix service has the `/var/lib/sss/pipes` volume, then run the next item's check against postfix.
- If `getent passwd <aduser>` fails in dovecot or postfix, host sssd is down: `systemctl start sssd`, then `docker compose restart dovecot postfix`.
- If sshd exits on an unknown option, that option in `/etc/ssh/sshd_config` is too new for bookworm's OpenSSH 9.2. Comment it out and restart.
- Mail to administrator, ssh_scoring and sysadmin can't be delivered while their homes are masked. It waits in the postfix queue. If one is a scored mailbox, delete it from the `tmpfs` line and `docker compose up -d dovecot`.
- HTTPS serves the host's snakeoil cert. If the host's Apache used a different one (the `grep` in step 2), add `RUN sed -i 's!/etc/ssl/certs/ssl-cert-snakeoil.pem!<cert>!;s!/etc/ssl/private/ssl-cert-snakeoil.key!<key>!' /etc/apache2/sites-available/default-ssl.conf` to the web stage. The cert must live under `/etc/ssl`.
- ODBC Driver 18 encrypts by default. If Roundcube logs TLS errors against MSSQL, install `msodbcsql17` instead (check the host with `odbcinst -q -d`).
- `docker compose down -v` deletes the postfix queue. Plain `down` is safe.

## Rollback

Mail never left `/home`. Flush the container queue first so nothing is stranded in the volume:

```bash
docker compose exec postfix postqueue -f
docker compose down
systemctl enable --now postfix dovecot apache2 ssh
```
