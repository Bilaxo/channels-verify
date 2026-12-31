# Stream health

_Last checked 2026-12-31 12:23 UTC_

- Channels in playlist: **1167**
- Failed this run: **31**
- Healed this run: **11**
- Removed this run: **2**

When a channel fails twice in a row we first try to heal it with a fresh URL from upstream sources (iptv-org, Free-TV). Only channels with no working replacement are moved to `removed.m3u`.

## Why streams failed

| Reason | Channels |
| --- | ---: |
| http 404 | 15 |
| http 403 (blocked) | 9 |
| http 502 | 3 |
| connect timeout | 2 |
| ssl error | 1 |
| connectionerror | 1 |

## Healed this run

| Channel | New source | New URL |
| --- | --- | --- |
| Dateline 24/7 | iptv-org | https://d1si3n1st4nkgb.cloudfront.net/10502/88896029/hls/master.m3u8?ads.xumo_channelId=88896029 |
| KTV 1 (1080p) | iptv-org | https://kwtktv1ta.cdn.mangomolo.com/ktv1/smil:ktv1.stream.smil/chunklist_b8000000_t64MTA4MHA=.m3u8 |
| KTV 2 (1080p) | iptv-org | https://kwtktv2ta.cdn.mangomolo.com/ktv2/smil:ktv2.stream.smil/chunklist_b3500000_t64MTA4MHA=.m3u8 |
| KTV Al Qurain (1080p) | iptv-org | https://kwtktvaqta.cdn.mangomolo.com/ktvaq/smil:tktvaq.stream.smil/chunklist_b4000000_t64MTA4MHA=.m3u8 |
| KTV Arabe (1080p) | iptv-org | https://kwtktvata.cdn.mangomolo.com/ktva/smil:tktva.stream.smil/chunklist_b3500000_t64MTA4MHA=.m3u8 |
| KTV Ethraa (1080p) | iptv-org | https://kwtethta.cdn.mangomolo.com/eth/smil:eth.stream.smil/chunklist_b3500000_t64MTA4MHA=.m3u8 |
| KTV News (1080p) | iptv-org | https://kwtkbta.cdn.mangomolo.com/kb/smil:kb.stream.smil/chunklist_b8000000_t64MTA4MHA=.m3u8 |
| KTV Sport (1080p) | iptv-org | https://kwtspta.cdn.mangomolo.com/sp/smil:sp.stream.smil/chunklist_b3500000_t64MTA4MHA=.m3u8 |
| KTV Sport Plus (1080p) | iptv-org | https://kwtsplta.cdn.mangomolo.com/spl/smil:spl.stream.smil/chunklist_b3500000_t64NzIwcA==.m3u8 |
| Outdoor Channel (1080p) | iptv-org | http://23.237.104.106:8080/USA_OUTDOOR/index.m3u8 |
| TODAY All Day (1080p) | iptv-org | https://jmp2.uk/plu-5d695f7db53adf96b78e7ce3.m3u8 |

## Removed this run

| Channel | Last error |
| --- | --- |
| TVS Film Noir Network (720p) | http 404 |
| XITE Hits UK (1080p) | http 403 (blocked) |
