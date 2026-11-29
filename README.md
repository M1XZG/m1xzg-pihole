# m1xzg-pihole

Domain lists for [Pi-hole](https://pi-hole.net/).

## Lists

| File | What it covers |
| :--- | :--- |
| [`bbc-iplayer.txt`](bbc-iplayer.txt) | BBC iPlayer playback, video CDNs, UI assets, APIs, sign-in and telemetry |

Each file has one exact domain per line, with `#` comments.

## Using the BBC iPlayer list

This list is an allowlist. It's for when a blocklist has caught part of iPlayer and the app or website won't play. Pi-hole decides what a list does when you add it, not from the file, so make sure you add it as an allowlist. Adding it with **Add blocklist** would block iPlayer outright.

### Pi-hole v6 (subscribe, stays up to date)

In the web interface, open **Lists**, paste the raw URL below into the address box and click **Add allowlist** (not Add blocklist). Then go to **Tools → Update Gravity** and click **Update**. Gravity re-downloads the list on its normal schedule, so new entries reach you automatically.

```
https://raw.githubusercontent.com/M1XZG/m1xzg-pihole/main/bbc-iplayer.txt
```

From the command line, the same subscription is:

```bash
sudo sqlite3 /etc/pihole/gravity.db "INSERT INTO adlist (address, type, enabled, comment) VALUES ('https://raw.githubusercontent.com/M1XZG/m1xzg-pihole/main/bbc-iplayer.txt', 1, 1, 'BBC iPlayer allowlist');"
pihole -g
```

`type` 1 marks the list as an allowlist; 0 would make it a blocklist.

### Pi-hole v5 (one-off import)

Pi-hole v5 can't subscribe to allowlists, so add the domains as exact allow entries instead. Re-run this whenever the list changes:

```bash
curl -fsSL https://raw.githubusercontent.com/M1XZG/m1xzg-pihole/main/bbc-iplayer.txt | grep -Ev '^\s*(#|$)' | xargs pihole -w
```

On v6 the equivalent one-off command is `pihole allow` in place of `pihole -w`, though the subscription above is the better option there.

### Checking it worked

```bash
dig +short a1.api.bbc.co.uk @127.0.0.1
```

A real IP address means it's allowed; `0.0.0.0` means something is still blocking it.

## Notes

These are exact hostnames, not wildcards. The BBC moves things between CDNs now and then, so if iPlayer breaks again, check Pi-hole's query log for blocked `bbc`, `bbci` or `akamaized` lookups and open an issue or PR with the missing hostname.
