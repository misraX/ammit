# Field data

These numbers come from one real deployment: two production hosts behind nginx, one serving an API and one serving web applications, both open to the internet. The window is six days, 14 to 20 December 2026. Addresses and host names are withheld. Every figure was read from the access logs, the ban ledger and the firewall counters with `ammit digest`.

## What it handled

| | API host | Web host |
| --- | --- | --- |
| Requests served | 1,117,850 | 48,213 |
| Distinct source addresses | 1,249 | 2,600 |
| Sources banned automatically | 22 | 25 |
| Sources dropped on every port at the end of the window | 29 | 29 |
| Packets dropped at the firewall in the last five days | 12,831 | 12,551 |

Those 25,382 dropped packets never reached nginx and appear in no access log. Banned sources do not go away: one kept sending for four days after its block and reached 8,164 dropped packets. Another reached 9,131 in under six hours.

## Before and after

| Measure | Before | After |
| --- | --- | --- |
| Scanner probes in the worst single hour, API host | 385 | 47 |
| Scanner probes in the worst single hour, web host | 315 | 55 |
| Refused login attempts per hour during a password-guessing run | 86 to 118 | 0 to 4 |

The password-guessing run was real: one actor, two addresses, 177 refused login requests, none successful. After the login rate limit and the block went in, refused logins on that host fell to a handful a day, all from the operator's own addresses.

## False positives

None observed.

- No source that made a successful API request ever matched the scanner rule.
- In three weeks of logs, the only sources that reached the login threshold (15 refusals in 2 minutes) were the attacker's two addresses and the address used to test the rule.
- No customer and no internal service was banned.

## What it missed, and what changed because of it

The first version had three ban rules. Reading the digest at full detail showed what was getting past them:

| Got past | What it did | Rule added |
| --- | --- | --- |
| A slow scanner | 63 requests for one admin path, about one an hour, for six days | `nginx-scanner-slow` |
| A backup-file hunter | 1,799 requests for archive names that were not in the scanner pattern, 617 of them in ten minutes | `nginx-refusal-flood` |
| Tools that announce themselves | A few requests each from scanners that state their name in the user agent | `nginx-bad-agent` |

`nginx-scanner-slow` was switched on while the slow scanner was still active. It banned that source within seconds of starting, along with two others that had been pacing themselves the same way.

One thing still gets past every rule: a crawler spread over about twenty addresses that fetched public pages, around 3,500 requests in a day and a half, each address staying under every threshold. Per-address counting cannot see that. It is listed under the limits in the README for this reason.

## How far to trust this

It is one deployment over six days, not a benchmark. Traffic of a few hundred thousand requests a day, mostly from known clients. Thresholds that are quiet here may be noisy on a site with a large anonymous audience. Run `fail2ban-regex` on your own logs before enabling a rule.
