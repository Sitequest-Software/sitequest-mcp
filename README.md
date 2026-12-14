# Sitequest MCP Server

A remote [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server for managing VPS servers, webspaces and domains on [Sitequest](https://site.quest), European hosting in Frankfurt (DE) and Eygelshoven (NL). AI assistants provision, monitor and configure infrastructure through natural language.

This repository holds the server listing, a **Claude Code plugin**, a **Google Antigravity plugin**, a **Cursor plugin** and the `sitequest` skill the plugins share.

## Features

- **VPS management**: list, create, monitor, power control, OS reinstall, upgrades
- **Webspace hosting**: managed web hosting with a one-click CMS (WordPress, Joomla, Drupal, TYPO3 or static), linked domains with free SSL, PHP versions, databases
- **SSH and files**: run commands, read and write files, manage SSH security on VPS and webspaces (jailed)
- **Firewall and backups**: firewall rules, backups of VPS and webspaces, automatic backups on a schedule
- **Domains and DNS**: register, transfer, DNS records, WHOIS privacy, DNSSEC
- **Billing**: connected apps put orders and upgrades in a cart and you pay in the browser; API keys charge the saved payment method, with an optional spending limit
- **Sign-in or API key**: clients that support MCP authorization sign in with OAuth 2.1; scripts and CI use an API key
- **Scoped access**: fine-grained permissions per tool category and per resource, for connected apps and API keys alike

## Connect

| | |
|---|---|
| **URL** | `https://site.quest/mcp` |
| **Transport** | Streamable HTTP (stateless) |
| **Auth** | OAuth 2.1 sign-in (recommended) or `Authorization: Bearer <api-key>` |

**Sign in first.** Clients that support MCP authorization need no API key: you sign in with your Sitequest account and choose what the app may do. Running commands, root and paid actions are never preselected, paid permissions start with a spending limit of €0, and new passwords reach you through a one-time link instead of the chat. You manage connected apps under **Dashboard → API / MCP → Connected apps**.

**API keys for automation.** For CI, scripts and clients without OAuth, create a key at [site.quest/dashboard/api](https://site.quest/dashboard/api/) with only the scopes it needs, and send it as a Bearer header.

### Claude (claude.ai, Desktop, mobile)

Open **Settings → Connectors**, choose **Add custom connector**, name it `Sitequest`, URL `https://site.quest/mcp`, then **Connect** and sign in. The connector is then available in Claude on the web, in Claude Desktop and in the mobile apps.

### Claude Code: plugin (recommended)

One install sets up the MCP server and the `sitequest` skill:

```bash
claude plugin marketplace add Sitequest-Software/sitequest-mcp
claude plugin install sitequest@sitequest
```

Or inside Claude Code: `/plugin marketplace add Sitequest-Software/sitequest-mcp`, then `/plugin install sitequest@sitequest`.

Then run `/mcp`, select the `sitequest` server of the plugin and choose **Authenticate**. Claude Code opens the Sitequest sign-in in your browser; the token is stored and refreshed by Claude Code. No API key is needed.

The skill teaches Claude which product fits a task (webspace or VPS), which permissions a job needs, and the workflows for websites with a CMS and your domain, services and game servers on a VPS, domains and DNS, and deploys from GitHub. See [`skills/sitequest/`](skills/sitequest/).

**Claude Code with an API key** (CI, `claude -p`, headless machines without a browser): add the server yourself instead of the plugin's sign-in, and keep the key in an environment variable:

```bash
claude mcp add --transport http sitequest https://site.quest/mcp \
  --header "Authorization: Bearer $SITEQUEST_API_KEY"
```

If the plugin is installed as well, disable its server in `/mcp` so the tools are not listed twice; the skill keeps working with your server.

### Google Antigravity: plugin

The plugin brings the MCP server (sign-in with OAuth) and the `sitequest` skill.

- **Marketplace** (once listed): open `antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/sitequest`, or run `agy plugin install sitequest@antigravity-plugins-partners`.
- **From this repository:** install it as a local plugin, as described in Antigravity's plugin documentation.

On first use, sign in: open `/plugin` (CLI) or the Customizations panel (app), expand **sitequest** under Installed and choose **Sign in**.

**Antigravity with an API key:** add the server to `~/.gemini/config/mcp_config.json` (or `<workspace>/.agents/mcp_config.json`) instead of installing the plugin's server:

```json
{
  "mcpServers": {
    "sitequest": {
      "serverUrl": "https://site.quest/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Cursor: plugin

The plugin brings the MCP server (sign-in with OAuth) and the `sitequest` skill. Its manifest is [`.cursor-plugin/plugin.json`](.cursor-plugin/plugin.json).

- **Marketplace** (once listed): install **Sitequest Hosting** from the marketplace in Cursor.
- **From this repository:** copy or clone it to `~/.cursor/plugins/local/sitequest` and reload the window.

On first use Cursor opens the Sitequest sign-in in your browser. No API key is needed.

**Cursor with an API key:** see the `mcpServers` example under [Other clients](#other-clients).

### ChatGPT

1. Turn on **Developer mode** under **Settings → Apps & Connectors → Advanced settings**.
2. Under **Apps & Connectors**, choose **Create**. Name `Sitequest`, MCP server URL `https://site.quest/mcp`, authentication **OAuth**.
3. Confirm and click **Create**, then sign in. Turn Sitequest on in a chat under **+ → Developer mode**.

### Other clients

Any client with Streamable HTTP works. With MCP authorization (OAuth), the URL alone is enough and the client signs you in:

```json
{
  "mcpServers": {
    "sitequest": {
      "url": "https://site.quest/mcp"
    }
  }
}
```

Without it, add the API key as a header. **VS Code / GitHub Copilot** (`.vscode/mcp.json`), prompting for the key instead of storing it:

```json
{
  "servers": {
    "sitequest": {
      "type": "http",
      "url": "https://site.quest/mcp",
      "headers": {
        "Authorization": "Bearer ${input:sitequest-api-key}"
      }
    }
  },
  "inputs": [
    {
      "id": "sitequest-api-key",
      "type": "promptString",
      "description": "Sitequest API key",
      "password": true
    }
  ]
}
```

**Cursor, Windsurf, JetBrains and others** (`mcpServers` format):

```json
{
  "mcpServers": {
    "sitequest": {
      "url": "https://site.quest/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

**Test with curl:**

```bash
curl -s https://site.quest/mcp \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"vps_list","arguments":{}}}'
```

Use `"method":"tools/list"` (without `params`) to see the tools your key can call.

## Example workflows

The `sitequest` skill of the plugins carries a step-by-step workflow for each of these. Ask in your own words, for example:

| Ask | What happens | Workflow |
|-----|--------------|----------|
| "Set up WordPress on a Sitequest webspace with my domain and SSL" | Claims or picks a webspace, installs the CMS, links the domain and waits for the certificate | [`website.md`](skills/sitequest/workflows/website.md) |
| "Run my Node app on a VPS behind HTTPS" | Checks the OS, sets up the service with its own user and a systemd unit, opens only the ports it needs | [`vps-service.md`](skills/sitequest/workflows/vps-service.md) |
| "Set up a Minecraft server for five friends" | Picks a fitting VPS size, installs the game server and opens its port | [`game-server.md`](skills/sitequest/workflows/game-server.md) |
| "Point my domain at my VPS" | Reads the zone, sets the records and tells you how long they take to spread | [`domains-dns.md`](skills/sitequest/workflows/domains-dns.md) |
| "Deploy this GitHub repository to my webspace on every push" | Writes a GitHub Actions workflow with Sitequest's deploy action; you store an API key as a repository secret | [`deploy-github.md`](skills/sitequest/workflows/deploy-github.md) |

Anything that costs money or deletes data is asked first.

## Endpoint

| | |
|---|---|
| **URL** | `POST https://site.quest/mcp` |
| **Transport** | Streamable HTTP (stateless; SSE or JSON responses, as the client accepts) |
| **Protocol** | JSON-RPC 2.0 / MCP `2025-03-26` |
| **OAuth** | Discovery at `/.well-known/oauth-protected-resource/mcp`; Client ID Metadata Documents, Dynamic Client Registration, PKCE (`S256`), resource indicators |
| **API key** | `Authorization: Bearer <api-key>` |

## Available Tools

The tools a client sees depend on the scopes of its connection. This list is checked against the server on every change.

**Orders in connected apps.** Where a tool below says it charges the saved payment method, that holds for API keys. In an app you signed in to (Claude, Antigravity and others), `vps_create`, `vps_upgrade`, `webspace_create`, `webspace_upgrade`, `domain_register` and `domain_transfer` charge nothing: they put the item in a cart and answer with its price and a link where you sign in and pay.

### Pricing and availability (every connection)

| Tool | Description |
|------|-------------|
| `domain_get_pricing` | Price list of all TLDs: registration and renewal (availability: domain_check) |
| `domain_check` | Check if a domain is available for registration, with its price |
| `vps_get_pricing` | VPS hostsystems with their limits, component prices and configuration totals |

### VPS

| Tool | Scope | Description |
|------|-------|-------------|
| `vps_list` | `vps:read` | List all VPS the connection may see |
| `vps_get` | `vps:read` | Detailed VPS info: live status, configuration and subscription |
| `vps_get_monitoring` | `vps:read` | CPU, memory and ping history plus downtime statistics |
| `vps_get_traffic` | `vps:read` | Network traffic this month: usage, limit, throttling and a daily log |
| `vps_list_backups` | `vps:read` | List all backups of a VPS |
| `vps_get_backup_schedule` | `vps:read` | Automatic backups: on or off, frequency, time, how many are kept, next and last run |
| `vps_list_files` | `vps:files` | List directory contents via SFTP |
| `vps_read_file` | `vps:files` | Read a file via SFTP |
| `vps_power` | `vps:manage` | Start, stop or restart a VPS (stop and restart require `confirm`) |
| `vps_mount_iso` | `vps:manage` | Mount or unmount an ISO image |
| `vps_set_label` | `vps:manage` | Rename a VPS (display name only) |
| `vps_rescue_password_auth` | `vps:manage` | Rescue: re-enable password login through the hypervisor when SSH is unreachable |
| `vps_list_ssh_keys` | `vps:manage` | List the SSH keys Sitequest manages for logging in to a VPS |
| `vps_delete_ssh_key` | `vps:manage` | Delete an SSH key from a VPS (requires `confirm`) |
| `vps_mkdir` | `vps:manage` | Create a directory |
| `vps_delete_path` | `vps:manage` | Delete a file or directory (requires `confirm`) |
| `vps_create_backup` | `vps:manage` | Create a backup (requires `confirm`) |
| `vps_restore_backup` | `vps:manage` | Restore a backup (requires `confirm`) |
| `vps_delete_backup` | `vps:manage` | Delete a backup for good and free its slot (requires `confirm`) |
| `vps_set_backup_schedule` | `vps:manage` | Turn automatic backups on or off: daily or weekly, at which hour, how many are kept (requires `confirm`) |
| `vps_get_firewall` | `vps:manage` | Read the firewall the data center runs in front of a VPS: inbound and outbound policy and the rules in order (works without SSH, on Windows too) |
| `vps_manage_firewall` | `vps:manage` | Add, change, move or remove rules and set the inbound policy (ACCEPT or DROP) |
| `vps_set_mail_ports` | `vps:manage` | Set whether a VPS may send mail: off, through a mail service, or directly on port 25 (requires `confirm`) |
| `vps_exec` | `vps:exec` | Run a one-shot SSH command; answers `exit N · user` and the output |
| `vps_write_file` | `vps:exec` | Write a whole file via SFTP (max 32 MB) |
| `vps_rename` | `vps:exec` | Rename or move a file or directory |
| `vps_chmod` | `vps:exec` | Change permissions |
| `vps_reset_password` | `vps:exec` | New root password, handed to the user through a one-time link (also needs `vps:root`, requires `confirm`) |
| `vps_generate_ssh_key` | `vps:exec` | Generate a key pair and add its public key to the managed keys (also needs `vps:root`) |
| `vps_upload_ssh_key` | `vps:exec` | Upload an existing public key for root login (also needs `vps:root`) |
| `vps_upgrade` | `vps:scale` | Upgrade CPU, RAM, disk, HDD storage or backup slots (requires `confirm`) |
| `vps_cancel` | `vps:cancel` | Cancel a VPS subscription at the end of the billing period (requires `confirm`) |
| `vps_uncancel` | `vps:cancel` | Withdraw a cancellation before the VPS expires |
| `vps_reinstall_os` | `vps:provision` | Reinstall the operating system (wipes the disk, requires `confirm`) |
| `vps_create` | `vps:provision` | Order a new VPS (charges the saved payment method, requires `confirm`) |

**Root or your own user.** `vps_exec`, `vps_write_file`, `vps_rename`, `vps_chmod`, `vps_mkdir` and `vps_delete_path` run as `root` only when the connection also has `vps:root` and you are Owner or Administrator of the VPS. Otherwise they run as your own Linux user on the server (`sq-` and 8 characters, created on first use, no `sudo`, Linux only), and writes to `authorized_keys` are refused.

### Webspaces

Managed web hosting with isolated PHP/MariaDB sites. File and exec tools run as the unprivileged site user, jailed to the site's home directory: they cannot affect other sites on the same node.

| Tool | Scope | Description |
|------|-------|-------------|
| `webspace_list` | `webspace:read` | List all webspaces with status, plan, CMS and usage |
| `webspace_get` | `webspace:read` | Detailed webspace info: CMS, linked domains, SSL and live disk usage |
| `webspace_get_ssh_info` | `webspace:read` | SSH connection details: host, port, username, host key fingerprint |
| `webspace_list_backups` | `webspace:read` | List the backups with the backup slots and the schedule of the automatic backups |
| `webspace_list_files` | `webspace:files` | List a directory (jailed) |
| `webspace_read_file` | `webspace:files` | Read a file (jailed) |
| `webspace_set_php` | `webspace:manage` | Change the PHP version: 8.2, 8.3, 8.4 or 8.5 (requires `confirm`) |
| `webspace_set_label` | `webspace:manage` | Rename a webspace (display name only) |
| `webspace_install_cms` | `webspace:manage` | Install WordPress, Joomla, Drupal, TYPO3 or a static site (wipes the web root, requires `confirm`) |
| `webspace_link_domain` | `webspace:manage` | Link a Sitequest domain right away, or an external one through a TXT and an A record the tool returns |
| `webspace_unlink_domain` | `webspace:manage` | Unlink a domain (requires `confirm`) |
| `webspace_reset_db_password` | `webspace:manage` | Reset the MariaDB password; the new one reaches the user through a one-time link (requires `confirm`) |
| `webspace_mkdir` | `webspace:manage` | Create a directory (jailed) |
| `webspace_delete_path` | `webspace:manage` | Delete a file or directory (jailed, requires `confirm`) |
| `webspace_list_ssh_keys` | `webspace:manage` | List the SSH keys that log in as the site user, including the web terminal's key |
| `webspace_delete_ssh_key` | `webspace:manage` | Remove an SSH key by its keyId or OpenSSH fingerprint (requires `confirm`) |
| `webspace_create_backup` | `webspace:manage` | Back up files and databases to a separate backup server (requires `confirm`) |
| `webspace_restore_backup` | `webspace:manage` | Restore everything, files only or database only (requires `confirm`) |
| `webspace_delete_backup` | `webspace:manage` | Delete a backup for good and free its slot (requires `confirm`) |
| `webspace_set_backup_schedule` | `webspace:manage` | Turn automatic backups on or off: daily or weekly, at which hour, how many are kept (requires `confirm`) |
| `webspace_exec` | `webspace:exec` | Run a shell command as the site user (jailed) |
| `webspace_write_file` | `webspace:exec` | Write a whole file as the site user (jailed, max 32 MB) |
| `webspace_rename` | `webspace:exec` | Rename or move a file or directory (jailed) |
| `webspace_chmod` | `webspace:exec` | Change the permission bits of one file or directory (jailed, not recursive) |
| `webspace_add_ssh_key` | `webspace:exec` | Add an SSH public key for SSH and SFTP logins as the site user |
| `webspace_upgrade` | `webspace:scale` | Raise disk and/or PHP memory on a paid webspace (requires `confirm`) |
| `webspace_cancel` | `webspace:cancel` | Cancel a webspace subscription at the end of the billing period (requires `confirm`) |
| `webspace_uncancel` | `webspace:cancel` | Withdraw a cancellation before the webspace expires |
| `webspace_create` | `webspace:provision` | Order a paid webspace (charges the saved payment method, requires `confirm`) |
| `webspace_claim_free` | `webspace:provision` | Claim the free webspace every account gets once: 1 GB for files and databases, 10 GB traffic, one Sitequest domain |
| `webspace_delete` | `webspace:provision` | Delete the free webspace permanently (requires `confirm`) |

### Domains

| Tool | Scope | Description |
|------|-------|-------------|
| `domain_list` | `domains:read` | List all domains with status, expiry and renewal |
| `domain_get` | `domains:read` | Detailed domain info: DNS records, nameservers, registrar data, subscription |
| `dns_list_records` | `domains:read` | List the DNS records of a domain's zone |
| `dns_add_record` | `domains:manage` | Add a DNS record |
| `dns_edit_record` | `domains:manage` | Replace the value of a DNS record |
| `dns_delete_record` | `domains:manage` | Delete a DNS record (requires `confirm`) |
| `domain_set_nameservers` | `domains:manage` | Replace all nameservers of a domain at the registry |
| `domain_set_transfer_lock` | `domains:manage` | Lock or unlock a domain against transfers |
| `domain_set_whois_privacy` | `domains:manage` | Hide or show the owner's data in public WHOIS and RDAP |
| `domain_set_dnssec` | `domains:manage` | Turn DNSSEC on or off |
| `domain_get_authcode` | `domains:manage` | Get the auth code (transfer key); it reaches the user through a one-time link |
| `domain_cancel` | `domains:cancel` | Cancel a domain at the end of the billing period (requires `confirm`) |
| `domain_uncancel` | `domains:cancel` | Withdraw a cancellation before the domain expires |
| `domain_register` | `domains:provision` | Register a new domain (charges the saved payment method, requires `confirm`) |
| `domain_transfer` | `domains:provision` | Transfer a domain to Sitequest (auth code and `confirm` required) |

### Orders

| Tool | Scope | Description |
|------|-------|-------------|
| `order_get` | `vps:scale` or `webspace:scale` or `domains:provision` | Status of an order by its ID or token |
| `order_list` | `vps:scale` or `webspace:scale` or `domains:provision` | This account's orders, newest first |

## Scopes

Scopes follow `resource:action`. Resources: `vps`, `webspace`, `domains`. When you sign in, you choose them on the consent page; for API keys you set them in the dashboard.

| Action | Allows | Includes |
|--------|--------|----------|
| `read` | List and view resources, status and metrics, backups and their schedule | |
| `files` | List and read files (including any secrets in them) | `read` |
| `manage` | Change settings: power, firewall, PHP, CMS, DNS, linked domains; create, restore and delete backups and set their schedule | `read`, `files` |
| `exec` | Run commands, write files, add SSH keys | `read`, `files` |
| `root` | VPS only: exec and file tools run as root; root SSH keys and root password. Needs Owner or Administrator access | `read` |
| `scale` | Upgrade resources (charges the payment method) | `read` |
| `cancel` | Cancel and reactivate subscriptions | `read` |
| `provision` | Create, reinstall, delete, register, transfer (charges the payment method) | everything except `exec` and `root` |

Domains support `read`, `manage`, `cancel` and `provision`. `exec` and `root` are never implied: only the wildcard `*` includes them. Access can also be restricted to specific VPS, webspaces or domains, and a connection never exceeds its owner's own access.

## Tool results

Tools answer in compact plain text, not JSON:

- **Lists:** a count line, then a tab-separated table with a header row
- **Objects:** one `key: value` line per field
- **Actions:** `OK: …` with the IDs; for background jobs a second line names the tool to poll
- **Commands:** `exit N · user`, then the raw output (`--- stderr` when there is some); a non-zero exit is an error result
- **Files:** `path · size · encoding`, then the content
- **Errors:** `ERROR <CODE>: …`, then one line that says what to do: check first (outcome unknown), ask the user, retry after a wait, or give up

Command output and file text are cut at 45,000 characters, keeping the start and the end. Prices are gross, or net for customers under reverse charge or outside the EU; the result says which.

## Safety

- **Confirmation:** destructive and paid tools require `confirm: true`. It guards against accidents; the model sets it, so your AI client's own approval prompts stay the real control.
- **Tool annotations:** every tool sets `readOnlyHint`, `destructiveHint` and `openWorldHint` explicitly, and every tool that changes something also `idempotentHint`.
- **Secrets:** `vps_reset_password`, `webspace_reset_db_password` and `domain_get_authcode` answer with a one-time link (sign-in required, valid 15 minutes) instead of the value. Only if you turn on "Give secrets to the AI model" for a key or app do they return the value to the model.
- **Audit:** every action appears in the activity log with the channel `mcp` and the key or app that made it.

## Rate Limits

60 requests per minute per API key or connected app. Every response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`.

## Links

- Documentation: [site.quest/en/docs/api/mcp](https://site.quest/en/docs/api/mcp/)
- Authorization and scopes: [site.quest/en/docs/api/authorization](https://site.quest/en/docs/api/authorization/)
- Privacy policy: [site.quest/en/legal/privacy](https://site.quest/en/legal/privacy/)
- Terms of service: [site.quest/en/legal/terms](https://site.quest/en/legal/terms/)
- Support: [site.quest/en/support](https://site.quest/en/support/)

## License

MIT
