# The digest

One command answers the question you actually have: what happened to this host, and what did the scale do about it?

```
$ ammit digest --dry-run --since 24h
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

## Turn up the detail

| Flag | Adds |
| --- | --- |
| (none) | Totals, new bans, the top 5 sources in each category, the top 5 server errors |
| `-v` | Top 15 in each category, each with its most requested path and user agent |
| `-vv` | Exact status codes, a timeline, the login paths refused most often |
| `-vvv` | A page per offending source: first and last seen, status mix, paths, user agents |
| `-vvvv` | The last raw log lines per offender, the rule settings, the raw ban log |

## Pick the window

```
ammit digest --dry-run --since 30m                 # the last half hour, minute by minute
ammit digest --dry-run --since 7d -vv              # a week, hour by hour
ammit digest --dry-run --since all                 # everything still on disk, rotated logs included
ammit digest --dry-run --from "2026-01-01 22:00" --to "2026-01-02 03:00"   # one incident, UTC
```

## Three questions, three commands

**Who has ever been caught?** The ledger is never rotated, so the answer survives log rotation and restarts.

```
$ ammit digest --bans
time (UTC)            jail                  address          ban  failures
2026-12-19T22:44:50Z  nginx-scanner         203.0.113.173    24h  10
2026-12-20T06:13:17Z  nginx-bad-agent       198.51.100.234   24h  1
```

**Who is locked out right now, and are they still trying?**

```
$ ammit digest --blocked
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

## Send it to Slack

Put `SLACK_WEBHOOK_URL=...` in `/etc/ammit/report.env` (mode 600), then:

```
ammit digest --hours 24                     # post now
systemctl enable --now ammit-digest.timer   # post every day
```

Without `--dry-run` the digest is sent. With it, nothing leaves the host.

## Acting on what you see

```
ammit add <address> "<reason>"    # block now, on every port
ammit remove <address>            # lift a block
fail2ban-client status <rule>     # who is under a temporary ban
```
