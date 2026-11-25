# Stream health

_Last checked 2026-11-25 14:28 UTC_

- Channels in playlist: **1209**
- Failed this run: **20**
- Healed this run: **2**
- Removed this run: **6**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 12 |
| connectionerror | 3 |
| connect timeout | 3 |
| http 530 | 1 |
| http 403 (blocked) | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| ATV (1080p) | iptv-org | https://live.zendzend.com/mpegts/29375_107244/media_mpegts_0.m3u8 |
| Scripps News (1080p) | iptv-org | https://aka-live1050.delivery.roku.com/a48b72c9-5755-4ede-9dac-9e51e4ca5cc8/t2-origin/out/v1/live.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| Al Masirah (720p) [Not 24/7] | http 404 |
| Hala London (1080p) | http 404 |
| Starnet (480p) | http 404 |
| The Johnny Carson Show (720p) | http 404 |
| Wanted: Dead or Alive (720p) | http 404 |
| ausbiz TV (720p) [Not 24/7] | connectionerror |
