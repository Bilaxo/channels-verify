# Stream health

_Last checked 2026-12-25 11:35 UTC_

- Channels in playlist: **1169**
- Failed this run: **37**
- Healed this run: **6**
- Removed this run: **14**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 502 | 12 |
| http 403 (blocked) | 9 |
| http 404 | 8 |
| connectionerror | 4 |
| http 421 | 2 |
| connect timeout | 1 |
| http 500 | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| 2M Monde (1080p) | iptv-org | https://d2qh3gh0k5vp3v.cloudfront.net/v1/master/3722c60a815c199d9c0ef36c5b73da68a62b09d1/cc-n6pess5lwbghr/2M_ES.m3u8 |
| Arryadia (720p) | iptv-org | http://149.100.11.252:8000/play/a065/index.m3u8 |
| HUM TV | iptv-org | https://cdn4.mjunoon.tv:8087/streamtest/82M/chunks.m3u8 |
| India Today (720p) | iptv-org | https://d2lk5u59tns74c.cloudfront.net/out/v1/d4435039c7d1433d9b9d0b6cdc9dd4ff/index.m3u8 |
| Motorvision (1080p) | iptv-org | https://r.eu.cdn-redge.media/livehls/oeu/mt/live/motorvision_en/live.livx/playlist.m3u8 |
| ToonGoggles (720p) | iptv-org | https://stream-us-east-1.getpublica.com/playlist.m3u8?network_id=37 |

## Removed this run

| Channel | Last error |
| --- | --- |
| Al Aoula (1080p) | http 502 |
| Al Aoula Inter (1080p) | http 502 |
| Al-Jawadain TV (1080p) [Not 24/7] | connect timeout |
| Arryadia HD 1 (1080p) | http 502 |
| Arryadia HD 2 (1080p) | http 502 |
| Arryadia HD 3 (1080p) | http 502 |
| Arryadia HD TNT (1080p) | http 502 |
| BEK TV News (720p) | http 421 |
| BEK TV Sports West (720p) | http 421 |
| Garuda TV (1080p) | http 404 |
| NACTV | connectionerror |
| NASA TV Public (720p) | http 404 |
| RTV Zenica (720p) | http 404 |
| Shemaroo Bollywood (1080p) | http 500 |
