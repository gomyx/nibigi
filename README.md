# bisomuk

bisomuk: a Bash certificate expiry monitor that reads a config file of hosts.

## Overview

Nobody forgets a certificate on purpose. It was issued a year ago, the person who set up the reminder has changed teams, and one morning visitors see a warning page. bisomuk asks each host you list what it is presenting, reads the end date and tells you how many days are left, soonest first.

Run it by hand before a holiday, or from a scheduler every morning so the answer arrives without anyone remembering to ask.

## Installation

The program is a single script file named `bisomuk`. Copy it onto your path and give it execute permission. You can also build it from source, which leaves one file to place in the same way.

## Usage

Check one host:

```bash
bisomuk localhost:8443
```

Check the whole list and start warning a month ahead:

```bash
bisomuk --config ./bisomuk.json --warn-days 30
```

## Options

The host list and your preferred warning window belong in `bisomuk.json`. Flags take priority over it.

- `--warn-days N` marks anything ending within N days as a problem.
- `--batch-size N` is how many hosts are checked together, at most 1000 items.
- `--timeout N` is how long to wait for a host, in seconds. The default is 15.
- `--port N` is the local port bisomuk itself uses, 39258 by default.
- `--config PATH` points at a different list.

A list file can be as short as this:

```
{ "hosts": ["shop.internal.test", "api.internal.test:9443"] }
```

## Exit codes

| Code | Situation |
|---|---|
| 0 | ok, every certificate is outside the warning window |
| 1 | problems found: one is expiring, expired or unreachable |
| 3 | bad input, for example a list that will not parse |

Wire the `1` to whatever wakes your team, and treat `3` as a sign that the monitoring itself has broken.

## Example output

```
HOST                        ENDS         DAYS LEFT
api.internal.test:9443      2027-01-02          10   WARN
shop.internal.test          2027-03-19          86
mail.internal.test:465      2027-08-30         250
1 warning, 2 fine
```

The sorted order means the top line is always the one to deal with.

## Limitations

bisomuk tells you when a certificate ends. It does not renew it, install the replacement or restart the service that holds it. It also checks only what you list, so a forgotten subdomain stays forgotten until somebody adds it.

The answer reflects what a host presented to this machine at that moment. Behind a load balancer, different servers may hold different certificates, and a single visit can reach a healthy one while another is about to lapse. An internal name that does not resolve from where you run the script shows up as unreachable even if it is perfectly fine for its real users.

Keep the list in version control next to your deployment files. When a service is added or retired, the same change can update what gets watched, which is the cheapest insurance against gaps. Review it once a quarter even when nothing seems to have moved.

Organisational continuity benefits considerably from automated verification, particularly where administrative responsibilities periodically transfer between individuals. Documenting remediation procedures alongside monitoring configuration enables unfamiliar operators to respond appropriately. Establishing escalation arrangements additionally prevents notifications from accumulating unacknowledged, a surprisingly common deficiency whereby expiration occurs notwithstanding repeated automated warnings delivered to unattended destinations.

Pick the warning window to match how long your renewal really takes, including any approval step, and add a little slack on top.
