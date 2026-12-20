# prod-edge-security

Host-level defence for anything served through nginx. It slows abusive clients, bans repeat offenders with fail2ban, turns every ban into a permanent drop on every port, and tells you what happened.

It runs on a stock Linux host with nginx, fail2ban, iptables and python3. No agent and no external service. The same rules apply to an API, a web app or a static site: enable the ones that fit.

## How it works

| Order | Layer | Decides by | The sender sees | How long |
| --- | --- | --- | --- | --- |
| 1 | Packet filter, permanent blocklist (chain `SECBLOCK`) | Source address | Nothing, packets are dropped on every port | Until lifted by hand |
| 2 | Packet filter, fail2ban rule | Source address | Connection refused on 80 and 443 | 1 to 24 hours, longer on repeat |
| 3 | nginx denylist | Source address | 403 | Until removed |
| 4 | nginx rate limit | Source address and path | 429 | Until the sender slows down |

A ban does three things at once: the usual temporary fail2ban rule, one line in a ledger that is never rotated, and one entry in the permanent blocklist. The `SECBLOCK` chain is hooked first in `INPUT` and in `DOCKER-USER`, so it also covers ports published by containers.

## Rules and addresses are kept apart

The rules in this repository contain no addresses. Everything that identifies your network lives in files on the host that are never committed:

| File on the host | Holds | Written by |
| --- | --- | --- |
| `/etc/security-exempt.list` | Sources that are never slowed, banned or blocked | You |
| `/etc/security-blocklist.conf` | Permanent blocks entered by hand | You |
| `/etc/security-blocklist-auto.conf` | Permanent blocks added on a ban | fail2ban |
| `/etc/nginx/security-denylist.map` | Sources nginx refuses with 403 | You |
| `/etc/security-report.env` | Slack webhook for the digest, root only | You |

The exempt list is the single source of truth. `security-blocklist sync` turns it into the fail2ban `ignoreip` line and the nginx map, and the firewall chain returns for exempt sources before any drop rule. An exempt address cannot be blocked, even by hand.

## Ban rules

| Rule | Counts | Threshold | On by default |
| --- | --- | --- | --- |
| `nginx-scanner` | Refused requests for files the site never serves (`.php`, `.env`, `.git`, `wp-*`) | 10 in 10 minutes | Yes |
| `nginx-scanner-slow` | The same, for scanners that pace themselves | 5 in 24 hours | Yes |
| `nginx-bad-agent` | A user agent that names a scanning tool | 1 | Yes |
| `nginx-refusal-flood` | Any refused request, static files ignored | 30 in 10 minutes | Yes |
| `nginx-auth-bruteforce` | Refused or rate-limited POSTs to login routes | 15 in 2 minutes | No, set your path first |
| `nginx-endpoint-abuse` | Refused or rate-limited POSTs to one write endpoint | 20 in 2 minutes | No, set your path first |

Thresholds are starting points. Measure your own traffic before trusting them: a rule that bans is also a rule that can lock out a real user, and the block is permanent.

## Layout

```
fail2ban/jail.d/security.conf     ban rules
fail2ban/filter.d/                what each rule counts
fail2ban/action.d/                ledger and permanent-block actions
fail2ban/fail2ban.local           keep the ban database for 90 days
nginx/security.conf               rate limits and denylist
sbin/security-blocklist           firewall chain: start, stop, add, remove, sync
sbin/security-digest              log digest
systemd/                          blocklist at boot, daily digest
examples/                         the private files, with documentation addresses
```

## Install

```
cp sbin/* /usr/local/sbin/ && chmod 755 /usr/local/sbin/security-*
cp fail2ban/fail2ban.local /etc/fail2ban/
cp fail2ban/jail.d/* /etc/fail2ban/jail.d/
cp fail2ban/filter.d/* /etc/fail2ban/filter.d/
cp fail2ban/action.d/* /etc/fail2ban/action.d/
cp nginx/security.conf /etc/nginx/conf.d/
cp systemd/* /etc/systemd/system/

cp examples/security-exempt.list /etc/security-exempt.list    # then put your own addresses in it
touch /etc/security-blocklist.conf /etc/nginx/security-denylist.map
security-blocklist sync

fail2ban-client -t && nginx -t
systemctl daemon-reload
systemctl enable --now security-blocklist
systemctl reload nginx && systemctl restart fail2ban
```

Fill in the exempt list before the first start, and include the network you administer the host from. Then test each filter against your own log before relying on it:

```
fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-refusal-flood.conf
```

The filters expect the nginx combined log format at the start of each line. Extra fields after the user agent are fine.

In each nginx server block add `if ($blocked_ip) { return 403; }`, and add the `limit_req` lines from `nginx/security.conf` where they apply.

## Daily use

```
security-digest --dry-run --since 24h -vv     # what happened, printed, nothing sent
security-digest --dry-run --from "2026-01-01 00:00" --to "2026-01-02 00:00"
security-digest --blocked                     # addresses dropped, with packet counts
security-digest --bans                        # every ban ever made
security-blocklist add <address> "<reason>"   # block now, on every port
security-blocklist remove <address>           # lift a block
fail2ban-client status <rule>
```

To post the digest to Slack every day, put `SLACK_WEBHOOK_URL=...` in `/etc/security-report.env` (mode 600) and enable `security-digest.timer`.

## Known limits

- Every rule counts per source address. A sender that rotates addresses starts from zero each time.
- Many users can share one address. A ban blocks all of them, and blocks are permanent until lifted.
- Bans are not shared between hosts.
- IPv4 only in the permanent blocklist.
