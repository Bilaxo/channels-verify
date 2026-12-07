# Stream health

_Last checked 2026-12-07 15:30 UTC_

- Channels in playlist: **1200**
- Failed this run: **25**
- Healed this run: **1**
- Removed this run: **5**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 15 |
| connectionerror | 6 |
| connect timeout | 2 |
| http 503 | 1 |
| http 502 | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| Love Nature (1080p) | iptv-org | https://pb-ehs1glsha1juy.akamaized.net/Love_Nature_4K.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| Alanya Posta TV (1080p) | connectionerror |
| Erzurum Web TV (720p) | http 404 |
| FX TV 1 | connect timeout |
| Kanal 3 (1080p) [Not 24/7] | http 404 |
| Total Crime (1080p) | http 404 |
