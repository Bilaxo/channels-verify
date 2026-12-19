# Stream health

_Last checked 2026-12-19 10:05 UTC_

- Channels in playlist: **1183**
- Failed this run: **38**
- Healed this run: **3**
- Removed this run: **7**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 16 |
| http 502 | 10 |
| connectionerror | 4 |
| http 500 | 2 |
| http 421 | 2 |
| http 403 (blocked) | 2 |
| ssl error | 1 |
| connect timeout | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| &TV International (1080p) | iptv-org | https://3f56f997.wurl.com/master/f36d25e7e52f1ba8d7e56eb859c636563214f541/U2Ftc3VuZy1nYl9BbmRUVl9ITFM/playlist.m3u8 |
| Kanal D (480p) | iptv-org | https://demiroren.daioncdn.net/kanald/kanald.m3u8?app=kanald_web&ce=3 |
| Shams TV | iptv-org | https://stream.shams.tv/hls/stream.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| Cloudflare TV (720p) | http 403 (blocked) |
| Kanal D2 (1080i) | http 404 |
| Lemar TV (720p) | http 404 |
| Newsy (1080p) | http 403 (blocked) |
| RasoulallahTv (1080p) | http 404 |
| Tastemade en Espanol [Geo-blocked] | connectionerror |
| Tolo TV | http 404 |
