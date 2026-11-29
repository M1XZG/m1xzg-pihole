# m1xzg-pihole

Domain lists for [Pi-hole](https://pi-hole.net/).

## Lists

| File | Type | What it covers |
| :--- | :--- | :--- |
| [`bbc-iplayer.txt`](bbc-iplayer.txt) | Blocklist | BBC iPlayer web app, catalogue API, and on-demand and live video streams |

Each file has one exact domain per line, with `#` comments.

## Blocking BBC iPlayer

The list blocks iPlayer on browsers, smart TVs, phones and streaming sticks while leaving BBC News, Sport, Weather, Sounds and the BBC sign-in working. Live video on BBC News pages may stop as well, because it comes from the same servers as the iPlayer live channels.

Pi-hole works on hostnames and never sees the path in a web address, so it can't block `https://www.bbc.co.uk/iplayer` by itself without blocking the whole of `www.bbc.co.uk`. The page may still open, but the programme list and the player won't load.

### Pi-hole v6

In the web interface, open **Lists**, paste the raw URL below and click **Add blocklist**. Then go to **Tools → Update Gravity** and click **Update**. Pi-hole downloads the list again on its normal gravity schedule, so you get changes automatically.

```
https://raw.githubusercontent.com/M1XZG/m1xzg-pihole/main/bbc-iplayer.txt
```

From the command line:

```bash
sudo sqlite3 /etc/pihole/gravity.db "INSERT INTO adlist (address, enabled, comment) VALUES ('https://raw.githubusercontent.com/M1XZG/m1xzg-pihole/main/bbc-iplayer.txt', 1, 'BBC iPlayer blocklist');"
pihole -g
```

### Pi-hole v5

Adlists in v5 are always blocklists, so either add the URL under **Group Management → Adlists** and run **Tools → Update Gravity**, or use the same `sqlite3` command as above followed by `pihole -g`.

### Checking it worked

```bash
dig +short ibl.api.bbc.co.uk @<your-pihole-ip>
```

`0.0.0.0` means it's blocked. A real IP address means the list isn't active yet, or the device is using a different DNS server. Many smart TVs and streaming sticks ignore DHCP and use their own DNS, so check the device's network settings if iPlayer still plays there.

## Notes

These are exact hostnames, not wildcards. The BBC moves things between CDNs now and then, so if iPlayer starts working again, look in Pi-hole's query log for `bbc`, `bbci` or `akamaized` lookups made when you press play, and open an issue or PR with the new hostname.
