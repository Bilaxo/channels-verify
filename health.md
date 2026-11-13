# Stream health

_Last checked 2026-11-13 12:16 UTC_

- Channels in playlist: **1218**
- Failed this run: **26**
- Healed this run: **8**
- Removed this run: **3**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 8 |
| http 403 (blocked) | 7 |
| connectionerror | 6 |
| connect timeout | 2 |
| http 502 | 2 |
| http 504 | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| 7S Music (576p) | iptv-org | https://cdn.pishow.tv/ott/live/1257/master.m3u8 |
| Asianet Middle East (576p) | iptv-org | https://fta.ektv.in/live/697/master.m3u8 |
| CGTN Global Biz (1080p) | iptv-org | https://fastlive.cctvplus.com/out/v1/2b3d8a0c805d437f9dc85b764c2ac599/index.m3u8 |
| China Travel (1080p) | iptv-org | https://fastlive.cctvplus.com/out/v1/ca6f9297b7314a63959435028af287fc/index.m3u8 |
| Discovering China (1080p) | iptv-org | https://fastlive.cctvplus.com/out/v1/8442c3bfd4c64a3984389328f6087879/index.m3u8 |
| Duck Dynasty (1080p) | iptv-org | https://amg00276-amg00276c2-samsung-gb-3485.playouts.now.amagi.tv/playlist.m3u8 |
| Hi Dost! (720p) | iptv-org | https://cdn.pishow.tv/ott/live/224/master.m3u8 |
| Swadesh News (720p) | iptv-org | https://cdn.pishow.tv/ott/live/465/master.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| Didgah TV (576p) | http 404 |
| Little Guyana TV (1080p) | http 404 |
| RRI Net (1080p) | http 404 |
