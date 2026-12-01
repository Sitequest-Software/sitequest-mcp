---
name: sitequest
description: Host websites, servers and domains on Sitequest (EU hosting, site.quest) through its MCP server. Picks between webspace and VPS, launches WordPress, TYPO3, Joomla, Drupal or a static site, points a domain with DNS and SSL, sets up services and game servers on a VPS, and deploys from GitHub.
when_to_use: The user mentions Sitequest or site.quest, or wants to host a website, CMS, app, game server or domain there, or asks which permissions (scopes) a Sitequest connection needs.
---

# Sitequest hosting

Sitequest is a European hosting provider: VPS, webspaces (managed web hosting with a
one-click CMS), domains with DNS. Data centers: NTT FRA1 in Frankfurt (DE) and Skylink in
Eygelshoven (NL). Everything is managed through the Sitequest MCP server
(`https://site.quest/mcp`), which this plugin connects.

The server sends its own rules when it connects (confirmation, backups before destructive
steps, costs, lockout, DNS, errors, secrets). Follow them; this skill does not repeat them.
It adds the product knowledge and the multi-step workflows.

## Pick the product

| The user wants | Product | Why |
|---|---|---|
| A website, blog, shop or company site with WordPress, TYPO3, Joomla or Drupal | Webspace | Installed and tuned for them, PHP 8.2–8.5, MariaDB, free SSL |
| A static site, SPA or the output of Astro, Hugo, Next export | Webspace (`STATIC`) | No server to maintain |
| To try it out without paying | Free webspace (`webspace_claim_free`) | 1 GB for files and databases, one domain registered with Sitequest, no external domains, no Drupal |
| Docker, a Node/Python/Go app, a database, a VPN, a bot, a game server, Windows | VPS | Own processes, ports and root |
| Only a domain, DNS or email records | Domain | `domain_check`, `domain_register`, DNS tools |

When in doubt for a website, start with a webspace: it is cheaper to run and needs no
server administration. Move to a VPS when the user needs their own processes or ports.

## Prices and sizes

Never quote prices from memory. Read them with `vps_get_pricing`, `domain_get_pricing` or
`domain_check`; they are gross or net depending on the customer's tax status, as the result
says. There is no pricing tool for webspaces: point to https://site.quest/en/webhosting/.
A VPS is configured by cores, RAM and NVMe; a webspace by disk (`diskGb`) and PHP memory
(`phpMemoryMb`). Both can be raised later without reinstalling (`vps_upgrade`,
`webspace_upgrade`), not lowered.

## Permissions decide what you can do

The user connects either by signing in (OAuth; they pick the permissions for this app) or
with an API key. Tools appear only when the connection has the scope for them. If a tool
you need is missing or a call fails for a missing scope, do not work around it: tell the
user which scope to add under API / MCP in the dashboard (https://site.quest/dashboard/api/,
connected apps or the key). `provision` includes everything except `exec`; running commands
or writing files always needs `exec` explicitly.

| Job | Scopes |
|---|---|
| Look around, answer questions, list backups and their schedule | `vps:read`, `webspace:read`, `domains:read` |
| Read logs and configs | `vps:files`, `webspace:files` |
| New website with CMS and own domain | `webspace:provision`, `domains:provision` (new domain) or `domains:read` (existing) |
| Change PHP, reinstall CMS, link domains, back up and restore a webspace | `webspace:manage` |
| Edit files or run commands on a webspace | `webspace:exec` |
| New VPS and set up a service | `vps:provision`, `vps:exec`, `vps:root` |
| Firewall, power, back up and restore a VPS, automatic backups | `vps:manage` |
| DNS records, nameservers, DNSSEC | `domains:manage` |
| Upgrade a size | `vps:scale` or `webspace:scale` |

**Root on a VPS.** Without `vps:root` the exec and file tools work as the connection's own
Linux user on the server (`sq-` plus 8 characters, no sudo; `vps_exec` names it in its first
line). Installing packages, systemd units and anything under `/etc` then fails: tell the user
it needs `vps:root`, which works only for an Owner or Administrator of the VPS. Webspace
tools always run as the site user, jailed to its home directory.

**Login keys.** Writes to `authorized_keys` through the file and exec tools are refused
(on a VPS without root, on a webspace always). Use `webspace_add_ssh_key`, or
`vps_upload_ssh_key` / `vps_generate_ssh_key` with `vps:root`.

## Working with the tools

- **Confirmation:** tools that delete, overwrite, charge or cut access take `confirm: true`.
  Without it they answer `ERROR CONFIRMATION_REQUIRED` and change nothing. Set it only after
  the user approved that exact action. Paid tools (`vps_create`, `webspace_create`,
  `domain_register`, `domain_transfer`, the upgrades) charge only with `confirm: true`.
- **Results are text:** lists come as a count line and a tab-separated table, single objects
  as `key: value` lines, actions as `OK: …` (for background jobs with the tool to poll),
  commands as `exit N · user` followed by the raw output, file reads as
  `path · size · encoding` followed by the content. Output above 45,000 characters is cut
  in the middle and the first line says so: narrow it with `grep`, `head` or `tail`.
- **Long commands:** `vps_exec` and `webspace_exec` stop after `timeoutSeconds` (max 300).
  Longer work runs with `nohup` into a log file that later calls read, as the tool
  description shows.
- **Secrets:** `vps_reset_password`, `webspace_reset_db_password` and `domain_get_authcode`
  answer with a one-time link for the user (sign-in required, valid 15 minutes) instead of
  the value. Pass the link on as it is. If you have to write the password into a config
  yourself, the user can turn on "Give secrets to the AI model" for this key or app; the
  tools then return the value.

## Workflows

Read the one that matches the task before you start:

- [Website on a webspace](workflows/website.md): CMS or static site, own domain, SSL.
- [Service on a VPS](workflows/vps-service.md): order, first login, set up, firewall, DNS.
- [Game server](workflows/game-server.md): pick the host, size, ports, domain for players.
- [Domains and DNS](workflows/domains-dns.md): register, transfer, records, mail.
- [Deploy from GitHub](workflows/deploy-github.md): Actions for webspaces and VPS.

## Where to send the user

- Dashboard: https://site.quest/dashboard/ (permissions of keys and connected apps: API / MCP)
- Docs: https://site.quest/en/docs/ (German: /de/docs/)
- Step-by-step tutorials for apps and game servers: https://site.quest/en/docs/tutorials/
- Moving an existing site: https://site.quest/en/migration/ (free migration plan)
