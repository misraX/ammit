# AGENTS.md

Instructions for an AI agent operating a host that runs oubliette, or changing this repository.

## What this is

A set of fail2ban rules, nginx rate limits and two scripts. A ban becomes a permanent firewall drop on every port. Mistakes here lock real users out, or lock the operator out of the host. Act accordingly.

## Commands that only read

Safe to run at any time. Run these first, before proposing anything.

```
security-digest --dry-run --since 24h -vv      # summary: requests, refusals, bans, top sources
security-digest --dry-run --since 1h -vvvv     # per-source detail and raw log lines
security-digest --dry-run --from "YYYY-MM-DD HH:MM" --to "YYYY-MM-DD HH:MM"   # exact window, UTC
security-digest --bans                         # every ban ever made
security-digest --blocked                      # addresses dropped now, with packet counts
fail2ban-client status
fail2ban-client status <rule>
fail2ban-regex <access log> /etc/fail2ban/filter.d/<filter>.conf   # what a rule would count
fail2ban-client -t                             # configuration test
nginx -t                                       # configuration test
```

Always pass `--dry-run` to `security-digest` unless the person asked for a Slack post. Without it, the digest is sent.

## Commands that change the host

Ask the person first, say which address or file is affected, and report the result.

| Command | Effect |
| --- | --- |
| `security-blocklist add <address> "<reason>"` | Drops that address on every port, permanently |
| `security-blocklist remove <address>` | Lifts a permanent block |
| `fail2ban-client set <rule> unbanip <address>` | Lifts a temporary ban |
| `security-blocklist sync` | Regenerates the fail2ban and nginx exempt files |
| `systemctl restart security-blocklist` | Rebuilds the firewall chain, resets packet counters |
| `systemctl reload nginx`, `fail2ban-client reload` | Applies configuration changes |

## Rules for agents

1. **Never remove or narrow an entry in `/etc/security-exempt.list` without explicit approval.** That list is what keeps the operator's own access and services from being blocked.
2. **Before changing the exempt list or the blocklist script, confirm the session you are using is covered by the exempt list.** Otherwise you may cut your own connection.
3. **Test, then apply.** Run `fail2ban-client -t` and `nginx -t` before any reload. Reload nginx, never restart it.
4. **Measure before tightening a rule.** Use `fail2ban-regex` against real logs and report how many distinct sources a new threshold would have banned, and whether any of them also made successful requests.
5. **Never read, print or copy `/etc/security-report.env`.** It holds a webhook secret.
6. **Never commit host data.** Exempt lists, blocklists, denylists, ban ledgers and log excerpts with real addresses stay on the host. In issues, examples and tests use documentation ranges only: `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`.
7. **Use `203.0.113.1` for test bans**, then lift the ban and remove the block.
8. **A blocked address is not proof of an attacker.** Many users can share one address. Say what the evidence shows and let the person decide.

## Reading the output

- `security-digest` prints fixed sections with headings between asterisks, for example `*New bans*` and `*Scanner probes, top addresses*`. Counts come first on each line.
- `security-digest --bans` prints one ban per line: time (UTC), rule, address, ban length, number of refusals. The underlying file is CSV at `/var/log/fail2ban-bans.csv`.
- `security-digest --blocked` prints one address per line: address, packets dropped, bytes, note. A count of zero means the address has not tried again since the chain was last rebuilt.
- Exit code 0 means success. Bad arguments exit 1.

## Changing this repository

- Each filter is one `failregex` and an optional `ignoreregex`. fail2ban removes the timestamp before matching, so patterns start at `<HOST>` and continue at the request.
- Add a sample log line that must match and one that must not for every pattern you change.
- Keep rules free of addresses. Paths and thresholds are fine, addresses are not.
- No em-dash or en-dash in prose.
