# Website on a webspace

For WordPress, TYPO3, Joomla, Drupal or a static site. Ask once at the start: which CMS
(or static), which domain, and whether the user already has a webspace.

## 1. Webspace

- Existing: `webspace_list`, then `webspace_get` for the one the user names.
- Free trial: `webspace_claim_free`, once per account. 1 GB for files and databases; it
  takes one domain registered with Sitequest, **no external domains and no Drupal**. Say so
  before you start if the user needs either.
- New paid webspace: agree on disk (`diskGb`) and PHP memory (`phpMemoryMb`; 256 MB is
  enough for a blog or company site, more for a shop or a busy site) and monthly or yearly
  billing. Prices are on https://site.quest/en/webhosting/. `webspace_create` charges with
  `confirm: true`, so get the user's approval first, then poll `order_get` until the order is done.

## 2. CMS

`webspace_install_cms` with `WORDPRESS`, `TYPO3`, `JOOMLA`, `DRUPAL` or `STATIC`.
It **wipes the web root and resets the database**: on a webspace that already has content,
take a backup first (see [Backups](#5-backups)) and wait until it is OK. Then confirm with
the user and install. Poll `webspace_get` (at least 10 s apart): its `cms.install` line shows
the progress, then done or FAILED, and `cms` shows the new CMS with its version.

What the user gets: the current CMS version, its own MariaDB database, LiteSpeed Cache
active (not for static), an admin account with the email of their Sitequest account, and
sign-in to the CMS backend from the dashboard without a second password.

## 3. Domain

`webspace_link_domain` with the hostname, on the apex (`example.com`) or a subdomain
(`www`, `blog`):

- **Domain at Sitequest:** pass its ID from `domain_list`. Sitequest sets the A record,
  configures the web server and issues a free Let's Encrypt certificate right away.
- **Domain elsewhere** (paid webspaces only): leave the domain ID out. The answer lists a
  TXT and an A record to set at the domain's DNS provider; give them to the user exactly.
  The domain goes live by itself once both are visible in public DNS. Calling the tool
  again with the same arguments checks at once and names what is still missing.
- Alternatively move the domain to Sitequest first (see [Domains and DNS](domains-dns.md)).

The certificate can lag until DNS has propagated. Check `webspace_get`; do not retry in a
loop, tell the user it can take a few minutes.

## 4. PHP, files and database

- PHP version per webspace: `webspace_set_php` (8.2, 8.3, 8.4, 8.5). It restarts the web
  server; check the CMS supports the version first, and take a backup on a live site.
- Files and commands: `webspace_list_files`, `webspace_read_file`, `webspace_write_file`,
  `webspace_exec` (runs as the site user inside its home directory; Git and WP-CLI are on
  board, Composer for TYPO3, Drush and Composer for Drupal). Writes replace whole files:
  read, change, write back.
- SSH for the user's own client: `webspace_get_ssh_info`, keys with `webspace_add_ssh_key`.
- Database password: `webspace_reset_db_password` cuts off every app that uses the old one
  until its config has the new one. The new password reaches the user through a one-time
  link; the CMS config is then theirs to update, unless they allowed secrets for the model.
- More disk or PHP memory: `webspace_upgrade` (paid webspaces, charges the difference).

## 5. Backups

A backup holds the files and the databases of the webspace and is stored on a separate
backup server. Each one fills a backup slot: 1 on the free webspace, 2 on a paid one. More
slots are added in the dashboard (Resources area of the webspace), not through a tool.

- `webspace_list_backups` shows the backups, how many slots are used, and the schedule.
- `webspace_create_backup` starts one in the background. Poll `webspace_list_backups` (at
  least 10 s apart) until its status is OK before you go on with a risky change. With all
  slots taken it fails: ask the user which backup to delete (`webspace_delete_backup`).
- `webspace_restore_backup` brings back everything, the files only or the database only
  (`scope`). The state before the restore is saved by itself and can be restored in turn.
- For a site that is live, offer automatic backups: `webspace_set_backup_schedule`, daily
  or weekly at an hour the user picks. `keep` is how many automatic backups stay; leave one
  slot free for backups taken by hand.

## 6. Done

Open the domain over HTTPS and confirm the site answers. Summarise: webspace, CMS, domain,
certificate status, and where the admin account details are (dashboard, Admin Account).
