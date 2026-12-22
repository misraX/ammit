<p align="center">
  <img src="assets/ammit.jpg" alt="ammit: a crocodile-headed guardian beside a scale that weighs a feather against a heart" width="640">
</p>

# ammit

**Weighed. Found wanting. Devoured.**

In the Egyptian hall of judgment a heart is weighed against a feather. A heart that fails the scale is fed to Ammit, and that soul goes no further.

ammit does the same to traffic. It sits in front of anything served through nginx and weighs each source by what it asks for and how often it is refused. A source that fails is banned by fail2ban, and every ban becomes a permanent drop on every port. Then it tells you what happened.

- **One command.** `ammit` blocks, unblocks and reports. Run `ammit help`.
- **Small.** Six ban rules, two scripts, plain regex. You can read all of it in fifteen minutes.
- **Nothing to trust.** Stock nginx, fail2ban, iptables and python3. No agent, no cloud service, no telemetry.
- **Your network stays out of your repository.** Rules hold no addresses. Those live in files on the host that are never committed.

**Contents:** [How it works](#how-it-works) · [System diagram](#system-diagram) · [Does it work?](#does-it-work) · [What it replaces](#what-it-replaces) · [Install](#install) · [The CLI](#the-cli) · [The digest](#the-digest) · [Ban rules](#ban-rules) · [Your addresses](#your-addresses) · [What gets past it](#what-gets-past-it)

## How it works

A request is weighed four times before it reaches your app. Whatever nginx refuses is written to the access log, the ban rules count it, and a source that reaches a threshold is banned for a while and blocked for good.

<p align="center">
  <img src="assets/how-it-works.svg" alt="Traffic passes four checks: permanent blocklist, temporary ban, nginx denylist and rate limit. Refusals go to the access log, the ban rules count them, and a ban feeds the first two checks." width="100%">
</p>

Exempt sources skip every check. The permanent blocklist is the firewall chain `AMMIT`, hooked first in `INPUT` and in `DOCKER-USER`, so it also covers ports published by containers.

## System diagram

The blocking is done by the Linux kernel. Everything else only tells the kernel what to block.

<p align="center">
  <img src="assets/system.svg" alt="The Linux kernel drops and refuses packets before any process sees them. In user space, ammit and fail2ban write the kernel rules, nginx answers 403 and 429, and systemd starts things. The lists, the ban ledger and the access log live on disk." width="100%">
</p>

| Layer | What does the work | Why it matters |
| --- | --- | --- |
| Kernel | netfilter, driven by iptables. Chain `AMMIT` drops on every port, fail2ban's chains refuse 80 and 443 | A blocked source costs almost nothing. Its packets are discarded before a socket opens, before TLS, before nginx or your app run |
| User space | `ammit`, fail2ban, nginx | They decide. `ammit` and fail2ban write rules into the kernel, nginx answers 403 and 429 and writes the log |
| systemd | Three units | Rebuilds the chain at boot and runs the digest once a day |
| Disk | Plain files | The chain holds no state of its own. It is rebuilt from the files, so the files are what you back up |

| Unit | Type | Does |
| --- | --- | --- |
| `ammit.service` | oneshot, enabled at boot | Runs `ammit start`, which rebuilds the `AMMIT` chain from the files in `/etc/ammit`. Stopping it removes the chain |
| `ammit-digest.timer` | timer | Starts `ammit-digest.service` once a day |
| `ammit-digest.service` | oneshot | Runs `ammit digest --hours 24` and posts the result |
| `fail2ban.service` | yours, already installed | Reads the access log, applies the ban rules, calls the two ammit actions on a ban |
| `nginx.service` | yours, already installed | Applies the denylist and rate limits, writes the access log |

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

<p align="center">
  <img src="assets/ammit-3d.gif" alt="A 3D replay of five days on the two hosts. Each pillar is one source: yellow while it probes, red once ammit blocks it, growing with the packets dropped at the firewall." width="100%">
</p>

The same five days, replayed. Each pillar is one source. It is yellow while it probes, turns red the moment ammit blocks it, and then grows with the packets the firewall drops from it. Open [docs/3d/index.html](docs/3d/index.html) in a browser to orbit, scrub the timeline and hover a pillar for its numbers. Addresses are replaced by numbers.

A password-guessing run of 86 to 118 refused logins an hour fell to between 0 and 4. No login succeeded.

It is one deployment, not a benchmark. The full numbers, what the first rules missed and which rules were added because of it are in [docs/field-data.md](docs/field-data.md).

## What it replaces

ammit costs nothing to license and runs on software the host already has. It takes over the cheap, high-volume part of what paid edge security does. It is not a web application firewall.

| Job | ammit | You still need |
| --- | --- | --- |
| Blocking scanners and secret-file hunters | Yes, and for good | Nothing |
| Blocking tools that announce themselves | Yes | Nothing |
| Locking out password guessing by address | Yes | Per-account limits in your application |
| Rate limiting login and write endpoints | Yes, per address | Nothing for a single host |
| A daily report of who was refused and blocked | Yes | Nothing |
| A permanent blocklist across every port | Yes | Nothing |
| Inspecting request bodies for injection or exploit payloads | No | A web application firewall |
| Absorbing a volumetric flood | No | A CDN or your provider's DDoS protection |
| Catching an attacker spread over many addresses | No | Bot management or reputation feeds |
| Signatures that update themselves | No | A managed rule set |
| Satisfying an audit that asks for a WAF | No | A WAF |

**On its own** it suits a small team with a few hosts that are open to the internet and currently have nothing in front of them.

**Beside a WAF or CDN** it removes the background noise at the host, so the paid layer sees less traffic and the access log shows what matters.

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

Then check that the rules are reading the log and that the chain is in place. A rule can start cleanly and still read nothing:

```
fail2ban-client get nginx-scanner logpath    # must list your access log, not "No file is currently monitored"
iptables -S INPUT 1                          # must print: -A INPUT -j AMMIT
```

The filters expect the nginx combined log format at the start of each line. Extra fields after the user agent are fine.

To undo: `ammit remove <address>` lifts one block. `systemctl disable --now ammit` removes the firewall chain entirely.

## The CLI

Everything is one command, `ammit`. Run it with no arguments, or as `ammit help`, to see this list on the host.

| Command | Does | Changes the host |
| --- | --- | --- |
| `ammit digest` | Reports what happened: requests, refusals, bans and drops | No, with `--dry-run` |
| `ammit digest --bans` | Lists every ban ever made | No |
| `ammit digest --blocked` | Lists the addresses dropped now, with packet counts | No |
| `ammit add <address> "<reason>"` | Drops an address on every port, now and after restarts | Yes |
| `ammit remove <address>` | Lifts a block | Yes |
| `ammit start` | Rebuilds the firewall chain from the lists | Yes |
| `ammit stop` | Removes the firewall chain | Yes |
| `ammit sync` | Regenerates the fail2ban and nginx exempt files from the exempt list | Yes |

fail2ban calls `ammit add` on every ban, and systemd calls `ammit start` at boot and `ammit digest` once a day. You use the same commands they do.

## The digest

`ammit digest` tells you what happened to the host and what ammit did about it.

```
$ ammit digest --dry-run --since 24h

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
| `ammit digest --dry-run --since 24h` | What happened in the last day? |
| `ammit digest --dry-run --since 7d -vv` | The same for a week, with a timeline. `-v` to `-vvvv` add detail |
| `ammit digest --bans` | Who has ever been caught? |
| `ammit digest --blocked` | Who is locked out now, and are they still trying? |
| `ammit digest --hours 24` | Post the digest to Slack |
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
