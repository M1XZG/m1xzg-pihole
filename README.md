# m1xzg-pihole

Domain lists for [Pi-hole](https://pi-hole.net/).

## Lists

| File | What it covers |
| :--- | :--- |
| [`bbc-iplayer.txt`](bbc-iplayer.txt) | BBC iPlayer playback, video CDNs, UI assets, APIs, sign-in and telemetry |

Each file has one domain per line, with `#` comments. Pi-hole reads that format as either an allowlist or a blocklist.

## Using the BBC iPlayer list

The usual reason to use it is that a blocklist has caught part of iPlayer and the app or website won't play. Subscribing to the list as an allowlist (Pi-hole v6 and later) fixes that. In the web interface, open **Lists**, paste the raw URL below, choose **Add allowlist**, then run **Tools → Update Gravity**.

```
https://raw.githubusercontent.com/M1XZG/m1xzg-pihole/main/bbc-iplayer.txt
```

From the command line:

```bash
pihole allowlist --help   # check your version's syntax first
pihole -g
```

To block iPlayer instead, add the same URL with **Add blocklist**. Smart TV apps tend to throw errors rather than fail quietly when the telemetry domains are blocked.

## Notes

These are exact hostnames, not wildcards. The BBC moves things between CDNs now and then, so if iPlayer breaks again, check Pi-hole's query log for blocked `bbc`, `bbci` or `akamaized` lookups and open an issue or PR with the missing hostname.
