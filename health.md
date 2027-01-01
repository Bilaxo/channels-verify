# Stream health

_Last checked 2027-01-01 12:53 UTC_

- Channels in playlist: **1161**
- Failed this run: **20**
- Healed this run: **5**
- Removed this run: **6**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 15 |
| connect timeout | 3 |
| http 502 | 1 |
| read timeout | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| Asharq Discovery (1080p) | iptv-org | https://live-discovery.asharq.com/asharq.m3u8 |
| Asharq Documentary (1080p) | iptv-org | https://live-documentary.asharq.com/asharq.m3u8 |
| Asharq Radio (1080p) | iptv-org | https://live-radio.asharq.com/asharq.m3u8 |
| Qatar Television (1080p) | iptv-org | https://qatartv.akamaized.net/hls/live/20000609/qtv1/master.m3u8 |
| R Plus (768p) | iptv-org | https://vglivessai.akamaized.net/sg/v1/master/611d79b11b77e2f571934fd80ca1413453772ac7/e5dcc9dc-3a33-4b19-a361-5a5b3aa022f7/index.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| ATN Bangla UK (576p) | http 404 |
| Channel S | http 404 |
| Channel S (576p) | http 404 |
| Madani TV (720p) | connect timeout |
| NowMedia Television Spanish (1080p) | http 404 |
| RTV Herceg-Bosne (576p) [Not 24/7] | connect timeout |
