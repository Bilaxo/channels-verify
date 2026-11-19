# Stream health

_Last checked 2026-11-19 13:18 UTC_

- Channels in playlist: **1215**
- Failed this run: **28**
- Healed this run: **5**
- Removed this run: **3**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 18 |
| connectionerror | 5 |
| connect timeout | 1 |
| http 504 | 1 |
| read timeout | 1 |
| http 403 (blocked) | 1 |
| http 400 | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| Africanews English | iptv-org | https://cdn-euronews.akamaized.net/live/eds/africanews-en/25049/index.m3u8 |
| BSTV (576p) | iptv-org | https://samitaorigin.tangotv.in/BSTV/SAMITAORIGIN/index.m3u8 |
| Taaza TV (720p) | iptv-org | https://fta.ektv.in/live/591/master.m3u8 |
| Tom And Jerry (720p) | iptv-org | https://183.giatvcdn.com/giatvplayout7/giatv-208314/playlist.m3u8 |
| Turismo HD (720p) | iptv-org | https://183.giatvcdn.com/giatvplayout7/giatv-208343/playlist.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| Rupashi Bangla TV (720p) | connect timeout |
| Sky News Weather (720p) | http 404 |
| VTU (1080p) | connectionerror |
