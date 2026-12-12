# Dockerize Mail

Move the running mail box (Dovecot, Postfix, Roundcube, SSH) into four separate containers on the same host. Configs, keytab, host keys and mail are lifted from the live box, so nothing has to be rebuilt from scratch.

Run everything as root on the mail host.

## Architecture

```text
                     host ports
     :143            :25             :80              :22
       |              |               |                |
 +-----------+  +-----------+  +-------------+  +-------------+
 |  dovecot  |  |  postfix  |  |  roundcube  |  |     ssh     |
 | imap,lmtp |  |   smtpd   |  |  apache2+php|  | ssh_scoring |
 | sssd, pam |  |           |  |             |  |    only     |
 +-----------+  +-----------+  +-------------+  +-------------+
  10.250.0.10    10.250.0.20     10.250.0.30      (own network)
       |              |               |
       +------ backend (internal, 10.250.0.0/24) ------+
       |                              |
   AD / DNS                         MSSQL
 172.20.240.100                 172.20.240.120
```

| Flow | Bare-metal (now) | Docker |
| --- | --- | --- |
| Postfix SASL to Dovecot | unix `private/auth` | `inet:10.250.0.10:12345` |
| Postfix delivery to Dovecot | unix `private/dovecot-lmtp` | `lmtp:inet:10.250.0.10:24` |
| Roundcube IMAP | `localhost:143` | `10.250.0.10:143` |
| Roundcube SMTP | `localhost:25` | `10.250.0.20:25` |
| Roundcube DB | `mssql` via /etc/hosts | `mssql` via `extra_hosts` |
| AD auth | host sssd | sssd inside dovecot container, host keytab mounted |
| SSH | host sshd, `AllowUsers ssh_scoring` | container sshd, only `ssh_scoring` exists |

Notes on the design:

- Unix sockets are swapped for TCP so the containers don't need a shared socket volume with matching `postfix` UIDs across images.
- Dovecot's auth and LMTP listeners bind only to the `backend` IP. `backend` is `internal: true` (no outbound), so only postfix and roundcube can reach them.
- The ssh container sits on its own network and cannot reach the mail containers at all.
- Images are pinned to Debian 12 (bookworm). Debian 13 ships Dovecot 2.4, which rejects the 2.3 syntax in our `dovecot.conf`.
- `ldap_id_mapping = True` derives UIDs from AD SIDs, so the UIDs in the container match the host and copied Maildir ownership stays valid.

## 1. Install Docker

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh ./get-docker.sh
rm get-docker.sh
systemctl enable --now docker
docker compose version
```

## 2. Scaffold and pull configs off the host

```bash
mkdir -p /opt/mail-docker/{dovecot,postfix,roundcube,ssh/hostkeys,ssh/home,secrets,data/home}
cd /opt/mail-docker
chmod 700 secrets

# dovecot + AD
cp    /etc/dovecot/dovecot.conf dovecot/dovecot.conf
cp    /etc/pam.d/dovecot      dovecot/pam.d-dovecot
cp    /etc/sssd/sssd.conf     dovecot/sssd.conf
cp    /etc/krb5.conf          dovecot/krb5.conf
cp -a /etc/krb5.keytab        secrets/krb5.keytab

# postfix
cp /etc/postfix/main.cf /etc/postfix/master.cf postfix/

# roundcube (Debian package path; tarball installs keep it in <webroot>/config/)
cp /etc/roundcube/config.inc.php roundcube/config.inc.php

# ssh: config, host keys (so the scorer doesn't get a host key mismatch), scoring user
cp    /etc/ssh/sshd_config ssh/sshd_config
cp -a /etc/ssh/ssh_host_*_key /etc/ssh/ssh_host_*_key.pub ssh/hostkeys/
cp -a /home/ssh_scoring/. ssh/home/
getent shadow ssh_scoring | cut -d: -f2 > secrets/ssh_scoring_hash
chmod 600 secrets/ssh_scoring_hash
id ssh_scoring   # note uid and gid for the compose file
```

If `getent shadow ssh_scoring` comes back empty, the scoring user is an AD account, not local. In that case the ssh container also needs sssd (copy the dovecot container's sssd bits) and this section doesn't apply as written.

Find the Roundcube version the host is running. The container must run the same version, since the schema in MSSQL belongs to it:

```bash
dpkg -s roundcube-core 2>/dev/null | grep Version \
  || grep -r "RCMAIL_VERSION'" /var/www /usr/share/roundcube 2>/dev/null
```

Grab the SHA256 for `roundcubemail-<version>-complete.tar.gz` from the [Roundcube releases page](https://github.com/roundcube/roundcubemail/releases). The build refuses to continue without it.

## 3. Dovecot container

### dovecot/dovecot.conf

Use the copy pulled from `/etc/dovecot/dovecot.conf` in step 2, with two changes:

1. Add `log_path = /dev/stderr` so logs reach `docker logs`.
2. In `service auth` and `service lmtp`, replace each `unix_listener /var/spool/postfix/private/...` block with a TCP listener bound to the backend IP:

```text
service auth {
  inet_listener {
    address = 10.250.0.10
    port = 12345
  }
}

service lmtp {
  inet_listener lmtp {
    address = 10.250.0.10
    port = 24
  }
}
```

### dovecot/sssd.conf

Append two lines to the `[domain/UNDERPRESSURE.LOCAL]` section (it's the last section in the file, so appending lands in the right place). `ad_hostname` pins the machine identity to the keytab's principal regardless of container hostname. Disabling password rotation stops the container from changing the machine password out from under the host's copy of the keytab.

```bash
cat >> dovecot/sssd.conf <<'EOF'
ad_hostname = webmail.underpressure.local
ad_maximum_machine_account_password_age = 0
EOF
```

### dovecot/supervisord.conf

sssd and dovecot both need to run, so supervisord keeps them up and sends their logs to `docker logs`.

```ini
[supervisord]
nodaemon=true
user=root
logfile=/dev/null
logfile_maxbytes=0
pidfile=/run/supervisord.pid

[program:sssd]
command=/usr/sbin/sssd -i --logger=stderr
priority=10
autorestart=true
redirect_stderr=true
stdout_logfile=/dev/stdout
stdout_logfile_maxbytes=0

[program:dovecot]
command=/usr/sbin/dovecot -F
priority=20
autorestart=true
redirect_stderr=true
stdout_logfile=/dev/stdout
stdout_logfile_maxbytes=0
```

### dovecot/Dockerfile

`libpam-sss` and `libnss-sss` wire sss into `common-auth`, `common-account` and `nsswitch.conf` on install, which is what our `pam.d/dovecot` includes. `pam-auth-update` is rerun to be sure.

```Dockerfile
FROM debian:bookworm-slim

RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      dovecot-core dovecot-imapd dovecot-lmtpd \
      sssd-ad sssd-tools libnss-sss libpam-sss krb5-user \
      supervisor ca-certificates \
 && pam-auth-update --enable sss \
 && rm -rf /var/lib/apt/lists/*

COPY dovecot.conf                /etc/dovecot/dovecot.conf
COPY pam.d-dovecot               /etc/pam.d/dovecot
COPY krb5.conf                   /etc/krb5.conf
COPY --chmod=600 sssd.conf       /etc/sssd/sssd.conf
COPY supervisord.conf            /etc/supervisord.conf

EXPOSE 143
CMD ["/usr/bin/supervisord", "-c", "/etc/supervisord.conf"]
```

The keytab is not baked into the image. It's mounted at runtime from `secrets/`.

## 4. Postfix container

The copied `main.cf` and `master.cf` go in unchanged. The Dockerfile overrides only what has to change with `postconf`, so the diff from the host is visible in one place:

- transports and SASL point at Dovecot over TCP
- logs go to stdout (`maillog_file` needs the `postlog` service)
- chroot is turned off for every service; the container is the isolation boundary, and chrooted smtpd would need resolver files copied into the spool

### postfix/Dockerfile

```Dockerfile
FROM debian:bookworm-slim

RUN echo "postfix postfix/main_mailer_type select No configuration" | debconf-set-selections \
 && apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends postfix ca-certificates \
 && rm -rf /var/lib/apt/lists/*

COPY main.cf master.cf /etc/postfix/

RUN postconf -e \
      'local_transport = lmtp:inet:10.250.0.10:24' \
      'virtual_transport = lmtp:inet:10.250.0.10:24' \
      'smtpd_sasl_path = inet:10.250.0.10:12345' \
      'maillog_file = /dev/stdout' \
 && postconf -M 'postlog/unix-dgram=postlog unix-dgram n - n - 1 postlogd' \
 && postconf -F '*/*/chroot = n' \
 && echo webmail.underpressure.local > /etc/mailname \
 && printf 'postmaster: root\n' > /etc/aliases \
 && newaliases

EXPOSE 25
CMD ["postfix", "start-fg"]
```

## 5. Roundcube container

Built from the official PHP + Apache image with Microsoft's ODBC driver and `pdo_sqlsrv`, because the official Roundcube image doesn't support MSSQL. The doc root points at `public_html`, so `config/`, `logs/` and `temp/` are never web-reachable, and the installer is deleted.

### roundcube/config.inc.php

Use the copy pulled from the host in step 2. Point IMAP and SMTP at the containers and log to stdout:

```bash
sed -i \
  -e "s|^\$config\['default_host'\].*|\$config['imap_host'] = '10.250.0.10:143';|" \
  -e "s|^\$config\['imap_host'\].*|\$config['imap_host'] = '10.250.0.10:143';|" \
  -e "s|^\$config\['smtp_host'\].*|\$config['smtp_host'] = '10.250.0.20:25';|" \
  roundcube/config.inc.php
echo "\$config['log_driver'] = 'stdout';" >> roundcube/config.inc.php
grep -E "imap_host|smtp_host|log_driver" roundcube/config.inc.php
```

Leave `db_dsnw` and `des_key` alone (`mssql` resolves through `extra_hosts`). On Roundcube older than 1.6, change `imap_host` to `default_host` in the result.

### roundcube/Dockerfile

```Dockerfile
FROM php:8.2-apache-bookworm

ARG RC_VERSION
ARG RC_SHA256
ENV APACHE_DOCUMENT_ROOT=/var/www/roundcube/public_html

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl gnupg libicu-dev libzip-dev unixodbc-dev \
 && curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg \
 && curl -fsSL https://packages.microsoft.com/config/debian/12/prod.list -o /etc/apt/sources.list.d/mssql-release.list \
 && apt-get update \
 && ACCEPT_EULA=Y apt-get install -y --no-install-recommends msodbcsql18 \
 && docker-php-ext-install intl zip \
 && pecl install pdo_sqlsrv-5.12.0 \
 && docker-php-ext-enable pdo_sqlsrv \
 && rm -rf /var/lib/apt/lists/* /tmp/pear

RUN curl -fsSL -o /tmp/rc.tar.gz \
      "https://github.com/roundcube/roundcubemail/releases/download/${RC_VERSION}/roundcubemail-${RC_VERSION}-complete.tar.gz" \
 && echo "${RC_SHA256}  /tmp/rc.tar.gz" | sha256sum -c - \
 && mkdir -p /var/www/roundcube \
 && tar -xzf /tmp/rc.tar.gz -C /var/www/roundcube --strip-components=1 \
 && rm -rf /tmp/rc.tar.gz /var/www/roundcube/installer \
 && chown -R www-data:www-data /var/www/roundcube/temp /var/www/roundcube/logs \
 && sed -ri 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf \
 && sed -ri 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf \
 && cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" \
 && echo 'expose_php = Off' > "$PHP_INI_DIR/conf.d/zz-hardening.ini"

COPY --chown=root:www-data --chmod=640 config.inc.php /var/www/roundcube/config/config.inc.php

EXPOSE 80
```

The `${APACHE_DOCUMENT_ROOT}` inside the single-quoted `sed` is intentional. Apache expands it from the environment at runtime.

ODBC Driver 18 encrypts by default. If Roundcube logs TLS or certificate errors against MSSQL, check which driver the host uses (`odbcinst -q -d`) and install the same one (`msodbcsql17` doesn't force encryption).

## 6. SSH container

Only `ssh_scoring` exists in this image. Its password hash is passed in at runtime as a compose secret so it never lands in an image layer.

### ssh/sshd_config

Use the copied host file as-is (`AllowUsers ssh_scoring` is already there). The Dockerfile appends `HostKey` lines for the mounted keys.

### ssh/entrypoint.sh

```sh
#!/bin/sh
set -eu
mkdir -p /run/sshd
printf 'ssh_scoring:%s\n' "$(cat /run/secrets/ssh_scoring_hash)" | chpasswd -e
exec /usr/sbin/sshd -D -e
```

### ssh/Dockerfile

`pam_loginuid` fails in unprivileged containers and kills every session right after auth, so it's made optional. The image's own generated host keys are deleted.

```Dockerfile
FROM debian:bookworm-slim

ARG SCORING_UID
ARG SCORING_GID

RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends openssh-server \
 && rm -rf /var/lib/apt/lists/* /etc/ssh/ssh_host_* \
 && sed -i 's/^session\s\+required\s\+pam_loginuid.so/session optional pam_loginuid.so/' /etc/pam.d/sshd \
 && groupadd -g "${SCORING_GID}" ssh_scoring \
 && useradd -M -u "${SCORING_UID}" -g "${SCORING_GID}" -d /home/ssh_scoring -s /bin/bash ssh_scoring

COPY sshd_config /etc/ssh/sshd_config
RUN printf 'HostKey /etc/ssh/keys/ssh_host_%s_key\n' ed25519 ecdsa rsa >> /etc/ssh/sshd_config
COPY --chmod=755 entrypoint.sh /entrypoint.sh

EXPOSE 22
ENTRYPOINT ["/entrypoint.sh"]
```

## 7. compose.yaml

Fill in `RC_VERSION`, `RC_SHA256`, `SCORING_UID` and `SCORING_GID` from step 2.

```yaml
name: mail

services:
  dovecot:
    build: ./dovecot
    hostname: webmail.underpressure.local
    restart: unless-stopped
    dns: [172.20.240.100]
    dns_search: [underpressure.local]
    extra_hosts:
      - "ad-dns.underpressure.local:172.20.240.100"
      - "underpressure.local:172.20.240.100"
    ports:
      - "143:143"
    volumes:
      - ./data/home:/home
      - ./secrets/krb5.keytab:/etc/krb5.keytab:ro
    tmpfs:
      - /run
    networks:
      edge:
      backend:
        ipv4_address: 10.250.0.10

  postfix:
    build: ./postfix
    hostname: webmail.underpressure.local
    restart: unless-stopped
    depends_on: [dovecot]
    ports:
      - "25:25"
    volumes:
      - postfix-spool:/var/spool/postfix
    networks:
      edge:
      backend:
        ipv4_address: 10.250.0.20

  roundcube:
    build:
      context: ./roundcube
      args:
        RC_VERSION: "1.6.x"
        RC_SHA256: "<sha256 of the complete tarball>"
    restart: unless-stopped
    depends_on: [dovecot, postfix]
    extra_hosts:
      - "mssql:172.20.240.120"
      - "mssql.underpressure.local:172.20.240.120"
    ports:
      - "80:80"
    security_opt: ["no-new-privileges:true"]
    networks:
      edge:
      backend:
        ipv4_address: 10.250.0.30

  ssh:
    build:
      context: ./ssh
      args:
        SCORING_UID: "<uid>"
        SCORING_GID: "<gid>"
    restart: unless-stopped
    ports:
      - "22:22"
    volumes:
      - ./ssh/hostkeys:/etc/ssh/keys:ro
      - ./ssh/home:/home/ssh_scoring
    secrets: [ssh_scoring_hash]
    security_opt: ["no-new-privileges:true"]
    networks: [sshnet]

networks:
  edge: {}
  backend:
    internal: true
    ipam:
      config:
        - subnet: 10.250.0.0/24
  sshnet: {}

volumes:
  postfix-spool: {}

secrets:
  ssh_scoring_hash:
    file: ./secrets/ssh_scoring_hash
```

Final layout:

```text
/opt/mail-docker/
├── compose.yaml
├── data/home/                 # Maildirs, mounted as /home in dovecot
├── secrets/                   # krb5.keytab, ssh_scoring_hash (root 0600)
├── dovecot/   Dockerfile dovecot.conf pam.d-dovecot sssd.conf krb5.conf supervisord.conf
├── postfix/   Dockerfile main.cf master.cf
├── roundcube/ Dockerfile config.inc.php
└── ssh/       Dockerfile sshd_config entrypoint.sh hostkeys/ home/
```

## 8. Build

Do this while the host services are still running. Nothing binds ports yet.

```bash
cd /opt/mail-docker
docker compose build
```

## 9. Cutover

Do this from the console, not over SSH, since host sshd goes down.

```bash
# drain the host queue, wait until mailq says empty
postqueue -f
mailq

# stop and disable host services that own the ports
systemctl disable --now postfix dovecot apache2 ssh

# copy Maildirs now that nothing is writing to them (cp -a keeps numeric owners/modes)
cd /opt/mail-docker
for d in /home/*/Maildir; do
  u=$(basename "$(dirname "$d")")
  mkdir -p "data/home/$u"
  chown --reference="/home/$u" "data/home/$u"
  chmod --reference="/home/$u" "data/home/$u"
  cp -a "$d" "data/home/$u/"
done

docker compose up -d
docker compose ps
```

If you still want admin SSH to the host itself, move host sshd to another port with an admin user in `AllowUsers` before re-enabling it. Otherwise leave it off and use the console.

Pre-create AD homes inside the container (LMTP delivery fails with Permission denied until `/home/<user>` exists, same as bare metal):

```bash
docker compose exec dovecot sh -c 'for u in $(getent group "domain users" | cut -d: -f4 | tr , " "); do [ -d "/home/$u" ] || { mkdir -m 700 "/home/$u" && chown "$u:domain users" "/home/$u"; }; done'
```

## 10. Verify

```bash
# AD lookup through sssd in the container
docker compose exec dovecot getent passwd <user>
docker compose exec dovecot grep sss /etc/nsswitch.conf

# Dovecot auth against AD (prompts for password)
docker compose exec dovecot doveadm auth test <user>

# Postfix -> LMTP -> Maildir
docker compose exec postfix sh -c 'printf "Subject: s\n\nb\n" | sendmail <user>@underpressure.local'
docker compose logs postfix | grep status=
ls data/home/<user>/Maildir/new

# IMAP from the host side (password ends up in shell history, clear it after)
curl -s --user '<user>:<pass>' imap://127.0.0.1/

# Roundcube up and talking to MSSQL
curl -sI http://127.0.0.1/
docker compose logs roundcube
```

Then log into Roundcube in a browser and send a message to another user. That exercises IMAP login, SMTP AUTH through Dovecot SASL, and LMTP delivery in one go.

SSH:

```bash
ssh ssh_scoring@<mail-host-ip>   # works, no host key warning
ssh sysadmin@<mail-host-ip>      # refused
```

Logs for anything: `docker compose logs -f <service>`.

## Gotchas

- Docker publishes ports through its own iptables chains, so host INPUT rules (ufw, iptables) do not filter them. Put filtering in the `DOCKER-USER` chain, e.g. `iptables -I DOCKER-USER -p tcp --dport 22 ! -s <scoring-subnet> -j DROP`.
- If iptables gets flushed (by you or a hardening script), published ports stop working. `systemctl restart docker` puts the rules back.
- Kerberos needs the host clock in sync with the DC. Containers use the host clock, so fix time on the host.
- sssd won't start if `sssd.conf` isn't root 0600. The Dockerfile handles it; don't bind mount over it with a looser file.
- If the image is rebuilt with a newer Roundcube than the DB schema, run `docker compose exec roundcube bin/updatedb.sh --package=roundcube --dir=/var/www/roundcube/SQL`.
- `docker compose down -v` deletes the postfix queue volume. Plain `down` is safe.

## Rollback

```bash
cd /opt/mail-docker
docker compose down

# bring back mail delivered while in docker
for d in data/home/*/Maildir; do
  u=$(basename "$(dirname "$d")")
  cp -a "$d/." "/home/$u/Maildir/"
done

systemctl enable --now postfix dovecot apache2 ssh
```
