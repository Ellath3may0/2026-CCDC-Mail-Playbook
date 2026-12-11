# General Notes

Update bootloader before even thinking about restarting

## Tools

- Defender:
  `wget https://raw.githubusercontent.com/UWStout-CCDC/CCDC-scripts/refs/heads/master/linux/defender/linux-defender-1.0.46 && chmod +x linux-defender-1.0.46 && sudo ./linux-defender-1.0.46`

## Test Functionality

- Dovecot auth test
  `sudo doveadm auth test <user>@<domain>`
- AD auth test
  `getent passwd <user>@<domain>`
- Test mail
  `echo "b" | mail -s "s" <receiving user>@<domain>`

## Important Links

- [Paranoia](https://github.com/UWStout-CCDC/CCDC-scripts/raw/refs/heads/master/linux/mail/paranoia.deb)
- [Paranoia short](https://tinyurl.com/paranoiadeb)
- [Defender Binary](https://raw.githubusercontent.com/UWStout-CCDC/CCDC-scripts/refs/heads/master/linux/defender/linux-defender-1.0.46)
- [Defender Github](https://github.com/Slavetomints/linux-defender)

## Passwords

- sysadmin:  
- root:  

## Useful Commands

- Nuke Interfaces:
  `ip link show`
  `sudo ip link set <interface> down`
- Force-Reinstall with configs:
  `apt install --reinstall -o Dpkg::Options::="--force-confask,confnew,confmiss" <package-name>`
- SMTP Advertised check
  `nc 127.0.0.1 25`
  `EHLO test`
- Join domain
  `realm join -U Administrator underpressure.local`
- SSSD config must be root-owned 0600 or sssd won't start
  `chown root:root /etc/sssd/sssd.conf && chmod 600 /etc/sssd/sssd.conf`
- Pre-create AD homes (LMTP delivery fails with Permission denied until /home/<user> exists)
  `for u in $(getent group "domain users" | cut -d: -f4 | tr , " "); do [ -d "/home/$u" ] || { mkdir -m 700 "/home/$u" && chown "$u:domain users" "/home/$u"; }; done`
- Reconfigure dpkg
  `dpkg --configure -a`
- Find C2 binaries
  `find / \( -path /proc -o -path /sys -o -path /dev -o -path /run -o -path /boot -o -path /bin -o -path /sbin -o -path /usr/bin -o -path /usr/sbin -o -path /lib -o -path /lib64 -o -path /usr/lib -o -path /usr/lib64 -o -path /usr/libexec -o -path '/opt/splunk*' -o -path /var/spool/postfix \) -prune -o -type f -exec sh -c 'for file; do head -c 4 "$file" 2>/dev/null | grep -q "^.ELF" && echo "$file"; done' sh {} + 2>/dev/null`
- Disable Ping
  `echo "net.ipv4.icmp_echo_ignore_all = 1" | tee /etc/sysctl.d/99-disable-ping.conf && sysctl --system`
- Enable Ping
  `rm -f /etc/sysctl.d/99-disable-ping.conf && sysctl -w net.ipv4.icmp_echo_ignore_all=0`
