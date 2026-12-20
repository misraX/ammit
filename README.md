<p align="center">
  <img src="assets/ammit.jpg" alt="ammit: a crocodile-headed guardian beside a scale that weighs a feather against a heart" width="640">
</p>

# ammit

**Weighed. Found wanting. Devoured.**

In the Egyptian hall of judgment a heart is weighed against a feather. A heart that fails the scale is fed to Ammit, and that soul goes no further.

ammit does the same to traffic. It sits in front of anything served through nginx and weighs each source by what it asks for and how often it is refused. A source that fails is banned by fail2ban, and every ban becomes a permanent drop on every port. Then it tells you what happened.

- **Small.** Six ban rules, two scripts, plain regex. You can read all of it in fifteen minutes.
- **Nothing to trust.** Stock nginx, fail2ban, iptables and python3. No agent, no cloud service, no telemetry.
- **Your network stays out of your repository.** Rules hold no addresses. Those live in files on the host that are never committed.

**Contents:** [How it works](#how-it-works) · [System diagram](#system-diagram) · [Does it work?](#does-it-work) · [Install](#install) · [The digest](#the-digest) · [Ban rules](#ban-rules) · [Your addresses](#your-addresses) · [What gets past it](#what-gets-past-it)

## How it works

A request is weighed four times before it reaches your app. Whatever nginx refuses is written to the access log, the ban rules count it, and a source that reaches a threshold is banned for a while and blocked for good.

```mermaid
---
config:
  look: handDrawn
---
flowchart LR
    IN(["Traffic"]):::pass
    subgraph FW["Firewall"]
        A{{"1 · Permanent<br/>blocklist"}}:::gold
        B{{"2 · Temporary<br/>ban"}}:::gold
    end
    subgraph NG["nginx"]
        C{{"3 · Denylist"}}:::gold
        D{{"4 · Rate limit"}}:::gold
    end
    APP(["Your app"]):::pass
    A1["Dropped<br/>every port"]:::drop
    B1["Refused<br/>80 and 443"]:::drop
    C1["403"]:::drop
    D1["429"]:::drop
    LOG[("Access log")]:::store
    RULES["Ban rules<br/>regex · count · window"]:::gold

    IN --> A --> B --> C --> D --> APP
    A -.-> A1
    B -.-> B1
    C -.-> C1
    D -.-> D1
    NG --> LOG --> RULES
    RULES ==>|"ban, 1 to 24 hours"| B
    RULES ==>|"block, for good"| A
    style FW fill:transparent,stroke:#d4a017,stroke-dasharray:6 4
    style NG fill:transparent,stroke:#d4a017,stroke-dasharray:6 4
    classDef gold fill:#1f1a12,stroke:#d4a017,stroke-width:2px,color:#f5d76e
    classDef drop fill:#3b0d0d,stroke:#ef4444,stroke-width:2px,color:#fecaca
    classDef pass fill:#0f2e1d,stroke:#22c55e,stroke-width:2px,color:#bbf7d0
    classDef store fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#e2e8f0
    linkStyle default stroke:#d4a017,stroke-width:2px
```

Exempt sources skip every check. The permanent blocklist is the firewall chain `AMMIT`, hooked first in `INPUT` and in `DOCKER-USER`, so it also covers ports published by containers.

## System diagram

Three systemd units, two commands and a handful of files. Nothing else runs.

```mermaid
---
config:
  look: handDrawn
---
flowchart TB
    subgraph SD["systemd"]
        U1["ammit.service<br/>once at boot"]:::gold
        U2["ammit-digest.timer<br/>daily"]:::gold
        U3["fail2ban.service"]:::store
        U4["nginx.service"]:::store
    end
    subgraph CMD["Commands"]
        C1["ammit<br/>start · stop · add · remove · sync"]:::gold
        C2["ammit-digest"]:::gold
    end
    subgraph F2B["fail2ban"]
        J["Ban rules<br/>jail.d · filter.d"]:::gold
        A1["Action<br/>ammit-block"]:::gold
        A2["Action<br/>ammit-ledger"]:::gold
    end
    subgraph ETC["Files"]
        F1[("exempt.list")]:::store
        F2[("blocklist.conf<br/>blocklist-auto.conf")]:::store
        LOG[("nginx access log")]:::store
        LED[("Ban ledger")]:::store
    end
    subgraph K["Kernel packet filter"]
        CH["Chain AMMIT<br/>every port"]:::drop
        FB["Chains f2b-*<br/>80 and 443"]:::drop
    end
    SYNC["fail2ban ignore list<br/>nginx exempt map"]:::store
    OUT(["Terminal or Slack"]):::pass

    U1 --> C1
    U2 --> C2
    U3 --> J
    U4 --> LOG
    LOG --> J
    J -->|"temporary ban"| FB
    J --> A1 -->|"ammit add"| C1
    J --> A2 --> LED
    F1 --> C1
    C1 <--> F2
    C1 ==>|"builds"| CH
    C1 -->|"sync"| SYNC
    LOG --> C2
    LED --> C2
    CH -.->|"packet counters"| C2
    C2 --> OUT
    style SD fill:transparent,stroke:#94a3b8,stroke-dasharray:6 4
    style CMD fill:transparent,stroke:#d4a017,stroke-dasharray:6 4
    style F2B fill:transparent,stroke:#d4a017,stroke-dasharray:6 4
    style ETC fill:transparent,stroke:#94a3b8,stroke-dasharray:6 4
    style K fill:transparent,stroke:#ef4444,stroke-dasharray:6 4
    classDef gold fill:#1f1a12,stroke:#d4a017,stroke-width:2px,color:#f5d76e
    classDef drop fill:#3b0d0d,stroke:#ef4444,stroke-width:2px,color:#fecaca
    classDef pass fill:#0f2e1d,stroke:#22c55e,stroke-width:2px,color:#bbf7d0
    classDef store fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#e2e8f0
    linkStyle default stroke:#d4a017,stroke-width:2px
```

| Unit | Type | Does |
| --- | --- | --- |
| `ammit.service` | oneshot, enabled at boot | Runs `ammit start`, which rebuilds the `AMMIT` chain from the files in `/etc/ammit`. Stopping it removes the chain |
| `ammit-digest.timer` | timer | Starts `ammit-digest.service` once a day |
| `ammit-digest.service` | oneshot | Runs `ammit-digest --hours 24` and posts the result |
| `fail2ban.service` | yours, already installed | Reads the access log, applies the ban rules, calls the two ammit actions on a ban |
| `nginx.service` | yours, already installed | Applies the denylist and rate limits, writes the access log |

The firewall chain holds no state of its own. It is rebuilt from the files at boot, so the files are what you back up.

## Does it work?

Six days on two production hosts behind nginx, one serving an API and one serving web applications.

| | API host | Web host |
| --- | --- | --- |
| Requests served | 1,117,850 | 48,213 |
| Sources banned automatically | 22 | 25 |
| Packets dropped at the firewall | 12,831 | 12,551 |
| Scanner probes in the worst hour, before | 385 | 315 |
| Scanner probes in the worst hour, after | 47 | 55 |
| Real users or internal services banned | 0 | 0 |

A password-guessing run of 86 to 118 refused logins an hour fell to between 0 and 4. No login succeeded.

It is one deployment, not a benchmark. The full numbers, what the first rules missed and which rules were added because of it are in [docs/field-data.md](docs/field-data.md).

## Install

Needs nginx, fail2ban, iptables and python3. Run as root.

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

Three things to do before you rely on it:

1. **Fill in the exempt list first.** Include the network you administer the host from. An exempt address can never be blocked.
2. **Test each rule on your own log.** This shows which past requests the rule would have counted:
   ```
   fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-refusal-flood.conf
   ```
3. **Wire nginx.** In each server block add `if ($blocked_ip) { return 403; }`, and add the `limit_req` lines from `nginx/ammit.conf` where they apply.

The filters expect the nginx combined log format at the start of each line. Extra fields after the user agent are fine.

To undo: `ammit remove <address>` lifts one block. `systemctl disable --now ammit` removes the firewall chain entirely.

## The digest

One command tells you what happened to the host and what ammit did about it.

```
$ ammit-digest --dry-run --since 24h

*Security digest: web-01*
Last 24h, to 20 Dec 10:12:07 UTC

requests          239665   unique addresses 341
responses       2xx 232462  3xx 184  4xx 6454  5xx 565
logins ok            185   refused 5   rate limited (429) 42
fail2ban        running, 3 new ban(s), 3 currently banned
firewall block  13 address(es), 478 packets dropped since last restart

*New bans*
  12-19 22:44  203.0.113.173  [nginx-scanner]
  12-20 06:13  198.51.100.234  [nginx-bad-agent]
  12-20 06:55  192.0.2.147  [nginx-refusal-flood]
```

Sample output with documentation addresses.

| Command | Answers |
| --- | --- |
| `ammit-digest --dry-run --since 24h` | What happened in the last day? |
| `ammit-digest --dry-run --since 7d -vv` | The same for a week, with a timeline. `-v` to `-vvvv` add detail |
| `ammit-digest --bans` | Who has ever been caught? |
| `ammit-digest --blocked` | Who is locked out now, and are they still trying? |
| `ammit-digest --hours 24` | Post the digest to Slack |
| `ammit add <address> "<reason>"` | Block a source now, on every port |

With `--dry-run` nothing leaves the host. Detail levels, time windows and more sample output are in [docs/digest.md](docs/digest.md).

## Ban rules

| Rule | Counts | Threshold | On by default |
| --- | --- | --- | --- |
| `nginx-scanner` | Refused requests for files the site never serves (`.php`, `.env`, `.git`, `wp-*`) | 10 in 10 minutes | Yes |
| `nginx-scanner-slow` | The same, for scanners that pace themselves | 5 in 24 hours | Yes |
| `nginx-bad-agent` | A user agent that names a scanning tool | 1 | Yes |
| `nginx-refusal-flood` | Any refused request, static files ignored | 30 in 10 minutes | Yes |
| `nginx-auth-bruteforce` | Refused or rate-limited POSTs to login routes | 15 in 2 minutes | No, set your path first |
| `nginx-endpoint-abuse` | Refused or rate-limited POSTs to one write endpoint | 20 in 2 minutes | No, set your path first |

Each rule is one regular expression in `fail2ban/filter.d/` plus a count and a window in `fail2ban/jail.d/ammit.conf`.

Thresholds are starting points. A rule that bans can also lock out a real user, and the block is permanent, so measure your own traffic first.

## Your addresses

The repository contains no addresses. Everything that identifies your network lives in files on the host:

| File on the host | Holds | Written by |
| --- | --- | --- |
| `/etc/ammit/exempt.list` | Sources that are never slowed, banned or blocked | You |
| `/etc/ammit/blocklist.conf` | Permanent blocks entered by hand | You |
| `/etc/ammit/blocklist-auto.conf` | Permanent blocks added on a ban | fail2ban |
| `/etc/nginx/ammit-denylist.map` | Sources nginx refuses with 403 | You |
| `/etc/ammit/report.env` | Slack webhook for the digest, root only | You |

The exempt list is the single source of truth. `ammit sync` turns it into the fail2ban ignore list and the nginx map. `examples/` shows the format of each file.

## What gets past it

ammit stops commodity scanning, secret-file hunting, content discovery, online password guessing and abuse of anonymous write endpoints. It does not stop:

- **Address rotation.** Every counter is per source address. A sender with a pool starts from zero on each one.
- **Patience.** Fewer than 5 scanner requests a day from one address is never counted.
- **Ordinary-looking paths.** Enumeration off the scanner signature is caught only by the flood rule, at 30 refusals in 10 minutes.
- **A false user agent.** The tool-name rule only catches clients that announce themselves.
- **Successful requests.** Nothing that returns 2xx ever counts.
- **Application-level abuse.** Per-account throttling belongs in the application.

Other limits to know:

- Many users can share one address. A ban blocks all of them until it is lifted.
- Bans are not shared between hosts.
- The permanent blocklist is IPv4 only.

## Agents and contributing

**Agents:** [AGENTS.md](AGENTS.md) lists which commands only read, which change the host, and which need a person to approve them first.

**Contributing:** the most useful additions are new scanner signatures with a sample log line, evasions with a reproduction, and false positives with the request that caused them. Replace real addresses with documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) in anything you post.

**Licence:** [MIT](LICENSE).
