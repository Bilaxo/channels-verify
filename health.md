# Stream health

_Last checked 2026-12-13 19:09 UTC_

- Channels in playlist: **1190**
- Failed this run: **28**
- Healed this run: **4**
- Removed this run: **10**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 14 |
| connectionerror | 6 |
| ssl error | 2 |
| http 403 (blocked) | 2 |
| http 504 | 1 |
| http 503 | 1 |
| http 500 | 1 |
| http 502 | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| BritBox Mysteries (1080p) | iptv-org | https://pb-ippotemhtglhp.akamaized.net/playlist.m3u8 |
| Cold Case Files (1080p) | iptv-org | https://pb-ab2qxzv3xf291.akamaized.net/Cold_Case_Files.m3u8 |
| TV4 (720p) | iptv-org | https://tv4-live.lg.mncdn.com/tv4_turkmedya/live.m3u8 |
| Velayat TV | iptv-org | https://nl.livekadeh.com/hls2/velayattv.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| 360 TV (720p) [Not 24/7] | http 404 |
| Cafe Trade TV (720p) | connectionerror |
| Mix Hollywood (1080p) | http 404 |
| Overtime (1080p) | http 502 |
| REFLET TV (1080p) | http 503 |
| Rinjani TV | ssl error |
| Sampit TV (720p) [Not 24/7] | http 404 |
| XITE Just Chill (1080p) | connectionerror |
| XITE Reggae Vibes (1080p) | connectionerror |
| XITE Rock x Metal (1080p) | connectionerror |
