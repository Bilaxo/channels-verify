# Stream health

_Last checked 2026-12-01 22:42 UTC_

- Channels in playlist: **1205**
- Failed this run: **19**
- Healed this run: **2**
- Removed this run: **4**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 13 |
| connect timeout | 3 |
| connectionerror | 3 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| Outdoor Channel (1080p) | iptv-org | https://freem3u.xyz/api/live/play.m3u8?vid=216 |
| Zee One (1080p) | iptv-org | https://4bc5d2b3.wurl.com/v1/asia_tv_limited_zeeworld_1/ohlscdn_us/V00000001/7200/HLS/playlist.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| Al Masirah Mubacher (642p) [Not 24/7] | http 404 |
| Dhamma TV (720p) [Not 24/7] | connect timeout |
| Kaloopy TV (1080p) | connect timeout |
| Talkin Live Classics TV (480p) | http 404 |
