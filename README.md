# homelab-adblock

Our own DNS rules for the home network's AdGuard Home, on top of the public block lists it subscribes to.

AdGuard Home subscribes to [`blocklist.txt`](blocklist.txt) by its raw URL:

```
https://raw.githubusercontent.com/billytran1806/homelab-adblock/main/blocklist.txt
```

It checks the list every 24 hours. To apply a change sooner, open AdGuard Home → Filters → DNS blocklists → Check for updates.

## Pi-hole

Pi-hole can't read AdGuard's syntax (`$important`, wildcards, allow rules in a block list), so `tools/build-pihole`
writes [`pihole/block.txt`](pihole/block.txt) and [`pihole/allow.txt`](pihole/allow.txt) from `blocklist.txt`. The
Pi-holes subscribe to both. Never edit them by hand: edit `blocklist.txt`, run `tools/build-pihole`, commit all three.

## Checks

CI (`.github/workflows/check.yml`) checks the syntax of `blocklist.txt` (`tools/check-blocklist`: rule format, lowercase, no duplicates, and a list of hosts that must never be blocked) and fails if the committed `pihole/` files aren't what `tools/build-pihole` generates from it. Run both before pushing.

## Adding a rule

1. Find the host in AdGuard Home's query log (filter by the device's IP), not by guessing.
2. Add the rule to `blocklist.txt` in the right section, with a `!` comment above it saying the date, the site or device, and why.
3. Use `$important` so that an allow rule in another list can't undo it.

Allow rules (`@@`) go in the Allow section. They are for things another list blocks but something at home needs.

## What DNS blocking can't do

It blocks whole hostnames only. Ads served from the site's own servers, such as VnExpress's sponsored articles, need a blocker in the browser (Safari with AdGuard for Safari, or Brave). Chrome on iPhone can't run one.

This repository is public: it should only ever contain domain rules and comments, never addresses, names or anything else about the home network.
