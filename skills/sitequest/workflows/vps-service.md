# Service on a VPS

For Docker, an app, a database, a VPN, a bot or anything that needs its own processes.

## 1. Host and size

`vps_get_pricing` lists the hostsystems with their limits and, with a configuration,
calculates its price. The hostsystems (as of November 2026; the current list and
processors are on https://site.quest/en/vps/):

| Hostsystem | Processor | Location |
|---|---|---|
| `de_epyc5` | AMD EPYC 9355P (Zen 5) | Frankfurt |
| `de_epyc` | AMD EPYC 7443P (Zen 3) | Frankfurt |
| `de_ryzen` | AMD Ryzen 9 7950X3D (up to 5.7 GHz) | Frankfurt |
| `nl_ryzen` | AMD Ryzen 7 5800X | Eygelshoven |
| `nl_xeon` | Intel Xeon E5-2697 v4 | Eygelshoven |

Choose with the user:

- **Location:** Frankfurt (NTT FRA1, traffic included per month, more bookable) or
  Eygelshoven (Skylink, unlimited traffic).
- **Processor:** high single-thread clock (AMD Ryzen) for game servers and anything that
  answers single requests on one core; many cores (AMD EPYC) for containers, CI and several
  services side by side; the Intel Xeon host for background jobs and staging where memory
  matters more than speed.
- **Size:** S (2 cores, 4 GB) for a small app, bot or VPN; M (4 cores, 8 GB) for several
  services or Docker; L and XL for databases next to the app and busy sites. Cores, RAM
  and NVMe can be raised later without reinstalling (`vps_upgrade`).

Show the price, get confirmation, `vps_create`, then poll `order_get`.

## 2. First look

`vps_get` for the OS, IPs and state. Debian is the default; Ubuntu, AlmaLinux and Windows
Server are available (`vps_reinstall_os` wipes the disk: backup first).

## 3. Set up

Run the setup with `vps_exec`. Follow the server's own defaults (own user per service,
systemd units, automatic security updates, secrets mode 600). For common apps there are
tested guides to follow step by step: https://site.quest/en/docs/tutorials/
(Docker, nginx, Let's Encrypt, WordPress, Nextcloud, n8n, WireGuard, CyberPanel).

- The first line of every `vps_exec` answer names the user. Without `vps:root` it is the
  connection's own `sq-` user: packages, systemd units and `/etc` are out of reach. Ask the
  user to grant `vps:root` instead of working around it.
- Installs and upgrades that take longer than 300 s run with `nohup` into a log file; poll
  the log with later calls.

## 4. Firewall

The firewall runs in the data center, in front of the server, and works without SSH.
`vps_get_firewall` first. With `vps_manage_firewall`, add a rule for SSH (or RDP on Windows)
and for every port the service uses **before** setting the inbound policy to DROP
(action "set_policy"); until then every port no rule blocks is open. A firewall inside the server
(ufw, firewalld, Windows Firewall) filters in addition and is managed there, e.g. with
`vps_exec`. DDoS protection for layer 4 and 7 is included per IPv4 address.

## 5. Domain

Point the domain at the server: `dns_add_record` with an A record to the IPv4 (and AAAA to
the IPv6). For mail sent from the server, set the PTR record in the dashboard (reverse DNS) and open
the mail ports with `vps_set_mail_ports`: `service` to send through a mail service, `direct`
for a server that delivers on port 25 itself (`vps_get` shows the current level).

## 6. Backups

Every VPS has two backup slots included: `vps_create_backup` once the service runs, and
before every risky change. `vps_list_backups` shows what is there and whether a slot is free.

For a server that runs in production, offer automatic backups: `vps_set_backup_schedule`,
daily or weekly at an hour the user picks (`vps_get_backup_schedule` shows the current
setting and how the last run went). `keep` is how many automatic backups stay; each fills
a slot, so leave one free for backups taken by hand or add slots with `vps_upgrade`.

## 7. Done

Verify: the service runs (`systemctl status`), the port answers from outside, the domain
resolves. Summarise what you set up and which ports are open.
