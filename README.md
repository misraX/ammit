<p align="center">
  <img src="assets/ammit.jpg" alt="ammit: a crocodile-headed guardian beside a scale that weighs a feather against a heart" width="100%">
</p>

# ammit

**Weighed. Found wanting. Devoured.**

In the Egyptian hall of judgment a heart is weighed against a feather. A heart that fails the scale is fed to Ammit, and that soul goes no further.

This does the same to traffic. It sits in front of anything served through nginx and weighs each source by what it asks for and how often it is refused. A source that fails the scale is banned by fail2ban, and every ban becomes a permanent drop on every port. Then it tells you what happened.

- **Small.** Six ban rules, two scripts, plain regex. You can read all of it in fifteen minutes.
- **Nothing to trust.** Stock nginx, fail2ban, iptables and python3. No agent, no cloud service, no telemetry.
- **Keeps your network out of your repository.** Rules hold no addresses. Everything that identifies your hosts lives in files that are never committed.
- **Fits any site.** An API, a web app or a static site: enable the rules that apply.

| If you are | Start here |
| --- | --- |
| Running a service and want it protected today | [Install](#install) |
| Asking whether it works | [Field data](#field-data) |
| Curious what it shows you | [The digest](#the-digest) |
| A security researcher | [For security researchers](#for-security-researchers) |
| An AI agent, or someone operating a host through one | [AGENTS.md](AGENTS.md) |

## Field data

These numbers come from one real deployment: two production hosts behind nginx, one serving an API and one serving web applications, both open to the internet. The window is six days, 14 to 20 December 2026. Addresses and host names are withheld. Every figure was read from the access logs, the ban ledger and the firewall counters with `ammit-digest`.

### What it handled

| | API host | Web host |
| --- | --- | --- |
| Requests served | 1,117,850 | 48,213 |
| Distinct source addresses | 1,249 | 2,600 |
| Sources banned automatically | 22 | 25 |
| Sources dropped on every port at the end of the window | 29 | 29 |
| Packets dropped at the firewall in the last five days | 12,831 | 12,551 |

Those 25,382 dropped packets never reached nginx and appear in no access log. Banned sources do not go away: one kept sending for four days after its block and reached 8,164 dropped packets. Another reached 9,131 in under six hours.

### Before and after

| Measure | Before | After |
| --- | --- | --- |
| Scanner probes in the worst single hour, API host | 385 | 47 |
| Scanner probes in the worst single hour, web host | 315 | 55 |
| Refused login attempts per hour during a password-guessing run | 86 to 118 | 0 to 4 |

The password-guessing run was real: one actor, two addresses, 177 refused login requests, none successful. After the login rate limit and the block went in, refused logins on that host fell to a handful a day, all from the operator's own addresses.

### False positives

None observed.

- No source that made a successful API request ever matched the scanner rule.
- In three weeks of logs, the only sources that reached the login threshold (15 refusals in 2 minutes) were the attacker's two addresses and the address used to test the rule.
- No customer and no internal service was banned.

### What it missed, and what changed because of it

The first version had three ban rules. Reading the digest at full detail showed what was getting past them:

| Got past | What it did | Rule added |
| --- | --- | --- |
| A slow scanner | 63 requests for one admin path, about one an hour, for six days | `nginx-scanner-slow` |
| A backup-file hunter | 1,799 requests for archive names that were not in the scanner pattern, 617 of them in ten minutes | `nginx-refusal-flood` |
| Tools that announce themselves | A few requests each from scanners that state their name in the user agent | `nginx-bad-agent` |

`nginx-scanner-slow` was switched on while the slow scanner was still active. It banned that source within seconds of starting, along with two others that had been pacing themselves the same way.

One thing still gets past every rule: a crawler spread over about twenty addresses that fetched public pages, around 3,500 requests in a day and a half, each address staying under every threshold. Per-address counting cannot see that. It is listed under known limits for this reason.

### How far to trust this

It is one deployment over six days, not a benchmark. Traffic of a few hundred thousand requests a day, mostly from known clients. Thresholds that are quiet here may be noisy on a site with a large anonymous audience. Run `fail2ban-regex` on your own logs before enabling a rule.

## How it works

| Order | Layer | Decides by | The sender sees | How long |
| --- | --- | --- | --- | --- |
| 1 | Packet filter, permanent blocklist (chain `AMMIT`) | Source address | Nothing, packets are dropped on every port | Until lifted by hand |
| 2 | Packet filter, fail2ban rule | Source address | Connection refused on 80 and 443 | 1 to 24 hours, longer on repeat |
| 3 | nginx denylist | Source address | 403 | Until removed |
| 4 | nginx rate limit | Source address and path | 429 | Until the sender slows down |

A ban does three things at once: the usual temporary fail2ban rule, one line in a ledger that is never rotated, and one entry in the permanent blocklist. The `AMMIT` chain is hooked first in `INPUT` and in `DOCKER-USER`, so it also covers ports published by containers.

## Rules and addresses are kept apart

The rules in this repository contain no addresses. Everything that identifies your network lives in files on the host that are never committed:

| File on the host | Holds | Written by |
| --- | --- | --- |
| `/etc/ammit/exempt.list` | Sources that are never slowed, banned or blocked | You |
| `/etc/ammit/blocklist.conf` | Permanent blocks entered by hand | You |
| `/etc/ammit/blocklist-auto.conf` | Permanent blocks added on a ban | fail2ban |
| `/etc/nginx/ammit-denylist.map` | Sources nginx refuses with 403 | You |
| `/etc/ammit/report.env` | Slack webhook for the digest, root only | You |

The exempt list is the single source of truth. `ammit sync` turns it into the fail2ban `ignoreip` line and the nginx map, and the firewall chain returns for exempt sources before any drop rule. An exempt address cannot be blocked, even by hand.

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
fail2ban/jail.d/ammit.conf   ban rules
fail2ban/filter.d/           what each rule counts
fail2ban/action.d/           ledger and permanent-block actions
fail2ban/fail2ban.local      keep the ban database for 90 days
nginx/ammit.conf             rate limits and denylist
sbin/ammit                   firewall chain: start, stop, add, remove, sync
sbin/ammit-digest            log digest
systemd/                     blocklist at boot, daily digest
examples/                    the private files, with documentation addresses
```

## Install

```
cp sbin/* /usr/local/sbin/ && chmod 755 /usr/local/sbin/ammit*
cp fail2ban/fail2ban.local /etc/fail2ban/
cp fail2ban/jail.d/* /etc/fail2ban/jail.d/
cp fail2ban/filter.d/* /etc/fail2ban/filter.d/
cp fail2ban/action.d/* /etc/fail2ban/action.d/
cp nginx/ammit.conf /etc/nginx/conf.d/
cp systemd/* /etc/systemd/system/

mkdir -p /etc/ammit
cp examples/exempt.list /etc/ammit/exempt.list    # then put your own addresses in it
touch /etc/ammit/blocklist.conf /etc/nginx/ammit-denylist.map
ammit sync

fail2ban-client -t && nginx -t
systemctl daemon-reload
systemctl enable --now ammit
systemctl reload nginx && systemctl restart fail2ban
```

Fill in the exempt list before the first start, and include the network you administer the host from. Then test each filter against your own log before relying on it:

```
fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-refusal-flood.conf
```

The filters expect the nginx combined log format at the start of each line. Extra fields after the user agent are fine.

In each nginx server block add `if ($blocked_ip) { return 403; }`, and add the `limit_req` lines from `nginx/ammit.conf` where they apply.

## The digest

One command answers the question you actually have: what happened to this host, and what did the scale do about it?

```
$ ammit-digest --dry-run --since 24h
```

```
*Security digest: web-01*
Last 24h, to 20 Dec 10:12:07 UTC  (detail level 0)

requests          239665   unique addresses 341
responses       2xx 232462  3xx 184  4xx 6454  5xx 565
logins ok            185   refused 5   rate limited (429) 42
server errors        565
fail2ban        running, 3 new ban(s), 3 currently banned
firewall block  13 address(es), 478 packets dropped since last restart

*New bans*
  12-19 22:44  203.0.113.173  [nginx-scanner]
  12-20 06:13  198.51.100.234  [nginx-bad-agent]
  12-20 06:55  192.0.2.147  [nginx-refusal-flood]

*Dropped at the firewall (not in the nginx log)*
        14 packets  203.0.113.173  nginx-scanner, 2026-12-19T22:44:50Z
       395 packets  198.51.100.234  nginx-bad-agent, 2026-12-20T06:13:17Z
        69 packets  192.0.2.147  nginx-refusal-flood, 2026-12-20T06:55:28Z

*Scanner probes, top addresses*
        13  198.51.100.5
            most requested: GET /admin/config.php
        11  203.0.113.39
            most requested: GET /.env
```

Sample output. The addresses are documentation examples.

The line to read first is the last one in the summary. Packets dropped at the firewall never reach nginx, so they appear in no access log. This is the only place you see how hard a blocked source is still knocking.

### Turn up the detail

| Flag | Adds |
| --- | --- |
| (none) | Totals, new bans, the top 5 sources in each category, the top 5 server errors |
| `-v` | Top 15 in each category, each with its most requested path and user agent |
| `-vv` | Exact status codes, a timeline, the login paths refused most often |
| `-vvv` | A page per offending source: first and last seen, status mix, paths, user agents |
| `-vvvv` | The last raw log lines per offender, the rule settings, the raw ban log |

### Pick the window

```
ammit-digest --dry-run --since 30m                 # the last half hour, minute by minute
ammit-digest --dry-run --since 7d -vv              # a week, hour by hour
ammit-digest --dry-run --since all                 # everything still on disk, rotated logs included
ammit-digest --dry-run --from "2026-01-01 22:00" --to "2026-01-02 03:00"   # one incident, UTC
```

### Three questions, three commands

**Who has ever been caught?** The ledger is never rotated, so the answer survives log rotation and restarts.

```
$ ammit-digest --bans
time (UTC)            jail                  address          ban  failures
2026-12-19T22:44:50Z  nginx-scanner         203.0.113.173    24h  10
2026-12-20T06:13:17Z  nginx-bad-agent       198.51.100.234   24h  1
```

**Who is locked out right now, and are they still trying?**

```
$ ammit-digest --blocked
address               packets dropped      bytes  note
203.0.113.173                      14        728  nginx-scanner, 2026-12-19T22:44:50Z
198.51.100.234                    395      58380  nginx-bad-agent, 2026-12-20T06:13:17Z
```

**What is this one address doing?** `-vvv` gives each offender its own page.

```
*Address 198.51.100.5*
  requests 63   first 15 Dec 04:47:35   last 20 Dec 09:20:40 UTC
  refused logins 0   rate limited 0   scanner probes 63
  status: 404 x32  444 x31
  top requests:
       63  GET /admin/config.php
```

Sixty-three requests in five days, one an hour. That is a scanner pacing itself to stay under a fast rule, which is why `nginx-scanner-slow` exists.

### Send it to Slack

Put `SLACK_WEBHOOK_URL=...` in `/etc/ammit/report.env` (mode 600), then:

```
ammit-digest --hours 24                     # post now
systemctl enable --now ammit-digest.timer   # post every day
```

Without `--dry-run` the digest is sent. With it, nothing leaves the host.

### Acting on what you see

```
ammit add <address> "<reason>"   # block now, on every port
ammit remove <address>           # lift a block
fail2ban-client status <rule>                 # who is under a temporary ban
```

## For backend engineers

You do not need to be a security specialist to run this.

- **Two things to set:** your login path in `nginx-auth-bruteforce.conf` and `nginx/ammit.conf`, and your own addresses in `/etc/ammit/exempt.list`. Everything else works as shipped.
- **Check before you trust.** `fail2ban-regex <your access log> <filter>` shows exactly which past requests a rule would have counted. Run it for every rule you enable.
- **Watch it for a day.** `ammit-digest --dry-run --since 24h -vv` prints who was refused, who was banned and why, without sending anything.
- **Undo is one command.** `ammit remove <address>` lifts a block. `systemctl disable --now ammit` removes the firewall chain entirely.

## For security researchers

The detection logic is deliberately simple and fully visible. Each rule is one regular expression over the access log plus a count and a window, all in `fail2ban/`.

What it is built to stop: commodity scanning, credential and secret file hunting, content discovery, online password guessing, and abuse of anonymous write endpoints.

What gets past it, stated plainly:

- **Address rotation.** Every counter is per source address. A sender with a pool starts from zero on each address.
- **Patience.** Fewer than 5 scanner requests a day from one address is never counted.
- **Staying off the signature.** Enumeration of ordinary paths is caught only by the flood rule, at 30 refusals in 10 minutes. Slower than that passes.
- **Lying about the user agent.** The tool-name rule only catches clients that announce themselves.
- **Successful requests.** Nothing that returns 2xx ever counts. Reconnaissance of public pages is invisible to every rule.
- **The application layer.** There is no per-account or per-identifier throttling here. That belongs in the application.

Contributions that are most useful: new scanner path and user agent signatures with a sample log line, evasions with a reproduction, and false positives with the request that caused them. Please replace real addresses with documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) in anything you post.

## For agents

[AGENTS.md](AGENTS.md) lists which commands only read, which change the host, and which need a person to approve them first.

## Known limits

- Every rule counts per source address. A sender that rotates addresses starts from zero each time.
- Many users can share one address. A ban blocks all of them, and blocks are permanent until lifted.
- Bans are not shared between hosts.
- IPv4 only in the permanent blocklist.
