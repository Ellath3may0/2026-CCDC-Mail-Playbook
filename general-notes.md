# General Notes

Update bootloader before even thinking about restarting

## Tools

- Paranoia:
  `sudo python3 -c "import urllib.request as u,subprocess as s;u.urlretrieve('https://tinyurl.com/paranoiadeb','/tmp/a.deb');s.run(['dpkg','-i','/tmp/a.deb'])"`
  `sudo wget -O /tmp/a.deb https://tinyurl.com/paranoiadeb && sudo dpkg -i /tmp/a.deb`
  `sudo curl -o /tmp/a.deb https://tinyurl.com/paranoiadeb && sudo dpkg -i /tmp/a.deb`
- Defender:
  `wget https://raw.githubusercontent.com/UWStout-CCDC/CCDC-scripts/refs/heads/master/linux/defender/linux-defender-1.0.0 && chmod +x linux-defender-1.0.0 && sudo ./linux-defender-1.0.0`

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
- Reconfigure dpkg
  `dpkg --configure -a`
- Find C2 binaries
  `find / ( -path /proc -o -path /sys -o -path /dev -o -path /run -o -path /boot -o -path /bin -o -path /sbin -o -path /usr/bin -o -path /usr/sbin -o -path /lib -o -path /lib64 -o -path /usr/lib -o -path /usr/lib64 -o -path /usr/libexec -o -path '/opt/splunk*' -o -path /var/spool/postfix ) -prune -o -type f -exec sh -c 'for file; do head -c 4 "$file" 2>/dev/null | grep -q "^.ELF" && echo "$file"; done' sh {} + 2>/dev/null`
- Enable Ping
  `echo "net.ipv4.icmp_echo_ignore_all = 1" | tee /etc/sysctl.d/99-disable-ping.conf && sysctl --system`
