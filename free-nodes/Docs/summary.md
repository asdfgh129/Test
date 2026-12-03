# 节点可用性验证汇总（时间倒序）

> 按日期倒序累积；同一天重跑会替换当天小节

## 2026-12-03 22:51

- 预筛：TCP 连通 22935/23264 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 10/2511 = 0.4%（2026-12-02）→ 目标 30 个约需 7533，取 2500；xray 上次 24/1016 = 2.4%（2026-12-02）→ 目标 30 个约需 1270，取 1270；clash 上次 41/2513 = 1.6%（2026-12-02）→ 目标 30 个约需 1839，取 1839；singbox 上次 30/1159 = 2.6%（2026-12-02）→ 目标 30 个约需 1159，取 1159
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：42.0 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2509 | 13 | 0.5% | 28 | 24 | 2444 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1279 | 76 | 6.0% | 1 | 7 | 1195 | 截断（上限 1270） | `nodes/available_xray.txt` |
| clash | 1855 | 58 | 3.3% | 0 | 101 | 1696 | 截断（上限 1839） | `nodes/available_clash.yaml` |
| singbox | 1162 | 57 | 5.2% | 0 | 59 | 1046 | 截断（上限 1159） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 13 | 2457 | 1% |
| v2ray | github | 7 | 13 | 54% |
| v2ray | x | 7 | 13 | 54% |
| v2ray | cloudflare | 7 | 13 | 54% |
| v2ray | youtube | 8 | 13 | 62% |
| xray | primary | 76 | 1221 | 6% |
| xray | github | 57 | 76 | 75% |
| xray | x | 59 | 76 | 78% |
| xray | cloudflare | 69 | 76 | 91% |
| xray | youtube | 61 | 76 | 80% |
| clash | primary | 58 | 1748 | 3% |
| clash | github | 38 | 58 | 66% |
| clash | x | 46 | 58 | 79% |
| clash | cloudflare | 51 | 58 | 88% |
| clash | youtube | 46 | 58 | 79% |
| singbox | primary | 57 | 1103 | 5% |
| singbox | github | 35 | 57 | 61% |
| singbox | x | 40 | 57 | 70% |
| singbox | cloudflare | 50 | 57 | 88% |
| singbox | youtube | 44 | 57 | 77% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 13 | 9 | 2.14 | 5.88 |
| xray | 20 | 17 | 3.94 | 5.95 |
| clash | 20 | 15 | 4.2 | 6.49 |
| singbox | 20 | 19 | 4.54 | 12.65 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1511 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 933 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 28 |
| v2ray | 配置被内核拒绝（参数不符） | 24 |
| xray | 连接超时 | 621 |
| xray | TLS 握手失败（证书/协议不匹配） | 397 |
| xray | 网络层失败 | 121 |
| xray | 内核启动失败或超时 | 50 |
| xray | 配置被内核拒绝（参数不符） | 7 |
| xray | 连接被重置 | 6 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 983 |
| clash | TLS 握手失败（证书/协议不匹配） | 384 |
| clash | 网络层失败 | 323 |
| clash | 配置被内核拒绝（参数不符） | 101 |
| clash | 内核启动失败或超时 | 6 |
| singbox | 连接被重置 | 682 |
| singbox | TLS 握手失败（证书/协议不匹配） | 351 |
| singbox | 配置被内核拒绝（参数不符） | 59 |
| singbox | 认证失败（口令/UUID 不符） | 13 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 170 | 7 | 6 | `pool/pool_v2ray.txt` |
| xray | 562 | 63 | 13 | `pool/pool_xray.txt` |
| clash | 353 | 40 | 18 | `pool/pool_clash.yaml` |
| singbox | 350 | 44 | 13 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| BIN-Network/Free-VPN-Configs | 9 | 4 | 44% | 2340ms | 47.1 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | 104 | 45 | 43% | 2292ms | 46.5 |
| Komeiji6/Clash-config | 18 | 7 | 39% | 1712ms | 47.0 |
| LeilaoMi/AutoMergePublicNodes-Optimized | 44 | 14 | 32% | 1682ms | 42.2 |
| JHC000abc/ProxyParseForSing-box | 48 | 11 | 23% | 2133ms | 33.2 |
| rekt0ro/ProxyRift | 487 | 77 | 16% | 2088ms | 28.5 |
| ZendanTeam/SS44-sub | 25 | 3 | 12% | 2128ms | 25.6 |
| Maskkost93/kizyak-vpn-4.0 | 138 | 13 | 9% | 2359ms | 22.4 |
| lucas8864/freesub | 17 | 1 | 6% | 1372ms | 25.9 |
| FLAT447/v2ray-lists | 19 | 1 | 5% | 4477ms | 6.8 |
| Leechuihui/FreeHarbor | 54 | 2 | 4% | 3133ms | 13.8 |
| Mehinator/Derafsh | 36 | 1 | 3% | 2555ms | 16.6 |
| whoahaow/rjsxrd | 179 | 4 | 2% | 2173ms | 18.5 |
| Barabama/FreeNodes | 536 | 10 | 2% | 2360ms | 17.1 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 792 | 7 | 1% | 2209ms | 17.4 |
| sakha1370/OpenRay | 524 | 3 | 1% | 2605ms | 14.8 |
| SoliSpirit/v2ray-configs | 1014 | 1 | 0% | 3323ms | 10.1 |
| DukeMehdi/FreeList-V2ray-Configs | 152 | 0 | 0% | -ms | 0.0 |
| zhuhaiuk/free-nodes | 18 | 0 | 0% | -ms | 0.0 |
| HotDrify/drifyconfigs | 15 | 0 | 0% | -ms | 0.0 |
| MaxFreudDrethe/VCC | 1013 | 0 | 0% | -ms | 0.0 |
| Andrejewild/bypass-whitelist-vpn | 29 | 0 | 0% | -ms | 0.0 |
| asgharkapk/Sub-Config-Extractor | 319 | 0 | 0% | -ms | 0.0 |
| free-proxy-nodes/free-nodes | 27 | 0 | 0% | -ms | 0.0 |
| jichangx/free-nodes | 31 | 0 | 0% | -ms | 0.0 |
| … | 共 35 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（13 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `jl2z1vh-g03.jp07-sh-vm0.entry.fr0528.art:28785` | vmess | 1075ms | rekt0ro/ProxyRift |
| `de-tg.fastlanehosting.ru:443` | hysteria2 | 1122ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `173.234.15.84:48994` | trojan | 1183ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `209.33.171.73:443` | hysteria2 | 1234ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `159.195.207.238:49313` | vless | 1351ms | rekt0ro/ProxyRift |
| `194.26.229.207:4100` | vless | 1421ms | rekt0ro/ProxyRift |
| `ru-1.krugvpn.me:2053` | trojan | 1940ms | rekt0ro/ProxyRift |
| `194.26.229.207:2200` | vless | 1963ms | sakha1370/OpenRay |
| `178.17.58.55:443` | hysteria2 | 2291ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `ru-1.krugvpn.me:2097` | trojan | 3112ms | rekt0ro/ProxyRift |
| `trtn.fusetea.ir:4050` | ss | 3323ms | SoliSpirit/v2ray-configs |
| `matrix.phonicsindia.mobi:48994` | trojan | 3556ms | JHC000abc/ProxyParseForSing-box |
| `77.221.132.206:24759` | ss | 3744ms | JHC000abc/ProxyParseForSing-box |

#### xray（76 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `8.220.90.125:443` | ss | 900ms | rekt0ro/ProxyRift |
| `154.36.152.216:443` | vless | 1035ms | rekt0ro/ProxyRift |
| `222.167.248.96:443` | vless | 1101ms | rekt0ro/ProxyRift |
| `dp9ft7wne.hk-node.552213.xyz:20000` | vless | 1252ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `85.10.147.85:443` | vless | 1265ms | rekt0ro/ProxyRift |
| `78.108.56.87:443` | vless | 1385ms | rekt0ro/ProxyRift |
| `bvh28moae.de-node.552213.xyz:20000` | vless | 1450ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `85.93.2.235:443` | vless | 1460ms | rekt0ro/ProxyRift |
| `177.3.250.36:443` | vless | 1481ms | rekt0ro/ProxyRift |
| `8.211.50.195:443` | ss | 1486ms | JHC000abc/ProxyParseForSing-box |
| `nl42.x8lab.org:9443` | trojan | 1496ms | whoahaow/rjsxrd |
| `77.239.124.122:8443` | vless | 1519ms | rekt0ro/ProxyRift |
| `176.114.83.136:443` | vless | 1564ms | rekt0ro/ProxyRift |
| `185.62.58.37:8443` | vless | 1577ms | rekt0ro/ProxyRift |
| `germ17.umarketvpn.pro:443` | vless | 1593ms | rekt0ro/ProxyRift |
| `edge.bookmai.com:443` | vless | 1599ms | Maskkost93/kizyak-vpn-4.0 |
| `212.17.225.3:443` | vless | 1668ms | rekt0ro/ProxyRift |
| `95.169.9.188:42127` | vless | 1669ms | Komeiji6/Clash-config |
| `45.15.186.177:23545` | vless | 1722ms | rekt0ro/ProxyRift |
| `ktdeyy34e.rowy-node.552213.xyz:20000` | vless | 1725ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `31.59.190.52:443` | vless | 1740ms | rekt0ro/ProxyRift |
| `31.76.81.180:6443` | vless | 1759ms | rekt0ro/ProxyRift |
| `13.143.67.245:443` | vless | 1808ms | Maskkost93/kizyak-vpn-4.0 |
| `45.8.99.5:443` | vless | 1850ms | rekt0ro/ProxyRift |
| `t8y291ble.usc-node.552213.xyz:20000` | vless | 1856ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `10caa00ye.uk-node.552213.xyz:20000` | vless | 1866ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `185.192.247.74:2096` | vless | 1872ms | Komeiji6/Clash-config |
| `47.254.149.216:443` | ss | 1879ms | ZendanTeam/SS44-sub |
| `130.78.30.61:443` | vless | 1901ms | rekt0ro/ProxyRift |
| `j51ppd9je.nlwy-node.552213.xyz:20000` | vless | 1922ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `209.33.171.73:443` | hysteria2 | 1923ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `ayzjl1noe.jpwy-node.552213.xyz:20000` | vless | 1960ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `ru-1.krugvpn.me:2097` | trojan | 1987ms | rekt0ro/ProxyRift |
| `77.221.132.206:24759` | ss | 1998ms | JHC000abc/ProxyParseForSing-box |
| `8.209.96.89:443` | ss | 2001ms | rekt0ro/ProxyRift |
| `176.114.83.137:443` | vless | 2040ms | rekt0ro/ProxyRift |
| `ru-1.krugvpn.me:2053` | trojan | 2047ms | rekt0ro/ProxyRift |
| `196.240.5.21:443` | vless | 2055ms | rekt0ro/ProxyRift |
| `212.233.90.78:443` | vless | 2059ms | rekt0ro/ProxyRift |
| `de-tg.fastlanehosting.ru:443` | hysteria2 | 2113ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| … | 共 76 个 | | |

#### clash（58 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `matrix.phonicsindia.mobi:48994` | trojan | 820ms | JHC000abc/ProxyParseForSing-box |
| `vrqf1vh-g03.jp02-e3-vm0.entry.fr0528.art:11775` | vmess | 834ms | rekt0ro/ProxyRift |
| `sd61lqhke.jp-node.552213.xyz:20000` | vless | 889ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `free.fugui.lol:51283` | vless | 954ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `159.195.207.238:49313` | vless | 1141ms | rekt0ro/ProxyRift |
| `153.52.84.241:443` | vless | 1277ms | rekt0ro/ProxyRift |
| `assets.mediahubcorp.uk:443` | vless | 1288ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `94.159.98.82:2053` | vless | 1358ms | JHC000abc/ProxyParseForSing-box |
| `8.209.96.89:443` | ss | 1368ms | rekt0ro/ProxyRift |
| `168.113.143.31:443` | vless | 1455ms | Maskkost93/kizyak-vpn-4.0 |
| `k3ctqfdse.de-node.552213.xyz:20000` | vless | 1526ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `194.26.229.207:2200` | vless | 1553ms | ZendanTeam/SS44-sub |
| `a6225ag.nl22.h1clayd.shop:443` | vless | 1567ms | Barabama/FreeNodes |
| `3vt57jd2e.sg-node.552213.xyz:20000` | vless | 1575ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `71b840t.de7.h1clayd.click:443` | vless | 1699ms | Barabama/FreeNodes |
| `45.15.186.165:443` | vless | 1747ms | BIN-Network/Free-VPN-Configs |
| `edge.bookmai.com:443` | vless | 1778ms | Maskkost93/kizyak-vpn-4.0 |
| `mxdjz7hae.il-node.552213.xyz:20000` | vless | 1786ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `201.34.142.108:443` | vless | 1787ms | Komeiji6/Clash-config |
| `8d3887t.nl25.h1clayd.shop:443` | vless | 1805ms | whoahaow/rjsxrd |
| `10caa00ye.uk-node.552213.xyz:20000` | vless | 1879ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `45.15.186.177:23545` | vless | 1909ms | rekt0ro/ProxyRift |
| `piracy-android.video-streams.org:443` | vless | 1910ms | rekt0ro/ProxyRift |
| `ixe7z4qqe.nlwy-node.552213.xyz:20000` | vless | 1992ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `176.114.83.135:443` | vless | 2001ms | rekt0ro/ProxyRift |
| `31.59.190.52:443` | vless | 2018ms | rekt0ro/ProxyRift |
| `196.242.3.9:443` | vless | 2119ms | Leechuihui/FreeHarbor |
| `kwjl0glie.uawy-node.552213.xyz:20000` | vless | 2154ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `dp9ft7wne.hk-node.552213.xyz:20000` | vless | 2202ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `ru-1.krugvpn.me:2097` | trojan | 2240ms | rekt0ro/ProxyRift |
| `194.26.229.207:4100` | vless | 2243ms | rekt0ro/ProxyRift |
| `212.233.90.78:443` | vless | 2300ms | rekt0ro/ProxyRift |
| `72.57.78.170:443` | vless | 2315ms | rekt0ro/ProxyRift |
| `ru-1.krugvpn.me:2053` | trojan | 2319ms | rekt0ro/ProxyRift |
| `176.114.83.144:443` | vless | 2476ms | Komeiji6/Clash-config |
| `77.221.132.206:24759` | ss | 2478ms | JHC000abc/ProxyParseForSing-box |
| `bdc5a0t.lt4.h1clayd.click:443` | vless | 2500ms | Maskkost93/kizyak-vpn-4.0 |
| `13.141.36.136:443` | vless | 2533ms | sakha1370/OpenRay |
| `r4p5sfzfe.ngwy-node.552213.xyz:20000` | vless | 2549ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `90.156.210.113:443` | vless | 2555ms | Mehinator/Derafsh |
| … | 共 58 个 | | |

#### singbox（57 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `172.105.197.24:443` | vless | 708ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `139.162.91.137:443` | vless | 735ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `159.195.207.238:49313` | vless | 779ms | rekt0ro/ProxyRift |
| `139.162.91.182:443` | vless | 845ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `139.162.91.247:443` | vless | 864ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `95.169.9.188:42127` | vless | 887ms | Komeiji6/Clash-config |
| `94.159.98.82:2053` | vless | 1043ms | JHC000abc/ProxyParseForSing-box |
| `edge.bookmai.com:443` | vless | 1147ms | Maskkost93/kizyak-vpn-4.0 |
| `172.235.50.209:443` | vless | 1270ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `153.52.84.241:443` | vless | 1351ms | rekt0ro/ProxyRift |
| `nl.alpheratzz.org:8443` | vless | 1357ms | JHC000abc/ProxyParseForSing-box |
| `172.236.241.130:443` | vless | 1372ms | lucas8864/freesub |
| `nl42.x8lab.org:9443` | trojan | 1432ms | whoahaow/rjsxrd |
| `45.15.186.177:23545` | vless | 1469ms | rekt0ro/ProxyRift |
| `mxdjz7hae.il-node.552213.xyz:20000` | vless | 1519ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `a6225ag.nl22.h1clayd.shop:443` | vless | 1528ms | Barabama/FreeNodes |
| `185.192.247.74:2096` | vless | 1533ms | Komeiji6/Clash-config |
| `194.26.229.207:4100` | vless | 1585ms | rekt0ro/ProxyRift |
| `45.15.186.165:443` | vless | 1612ms | BIN-Network/Free-VPN-Configs |
| `47.254.171.1:443` | ss | 1614ms | rekt0ro/ProxyRift |
| `168.113.143.31:443` | vless | 1646ms | Maskkost93/kizyak-vpn-4.0 |
| `37.46.199.138:443` | vless | 1679ms | rekt0ro/ProxyRift |
| `172.235.32.253:443` | vless | 1704ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `172.233.129.172:443` | vless | 1731ms | Barabama/FreeNodes |
| `176.114.83.144:443` | vless | 1759ms | Komeiji6/Clash-config |
| `176.114.83.135:443` | vless | 1761ms | rekt0ro/ProxyRift |
| `j51ppd9je.nlwy-node.552213.xyz:20000` | vless | 1776ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `oj2jbdbce.frwy-node.552213.xyz:20000` | vless | 1822ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `176.114.83.137:443` | vless | 1835ms | rekt0ro/ProxyRift |
| `dp9ft7wne.hk-node.552213.xyz:20000` | vless | 1900ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `10caa00ye.uk-node.552213.xyz:20000` | vless | 1942ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `ru-1.krugvpn.me:2053` | trojan | 1942ms | rekt0ro/ProxyRift |
| `assets.mediahubcorp.uk:443` | vless | 1968ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `47.254.149.88:443` | ss | 2046ms | rekt0ro/ProxyRift |
| `8.220.90.125:443` | ss | 2109ms | rekt0ro/ProxyRift |
| `kwjl0glie.uawy-node.552213.xyz:20000` | vless | 2122ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `153.56.230.6:443` | vless | 2190ms | Barabama/FreeNodes |
| `83.141.73.90:443` | vless | 2192ms | Barabama/FreeNodes |
| `ru-1.krugvpn.me:2097` | trojan | 2260ms | rekt0ro/ProxyRift |
| `3vt57jd2e.sg-node.552213.xyz:20000` | vless | 2332ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| … | 共 57 个 | | |

## 2026-12-02 23:01

- 预筛：TCP 连通 23340/23575 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 14/2513 = 0.6%（2026-12-01）→ 目标 30 个约需 5385，取 2500；xray 上次 36/1020 = 3.5%（2026-12-01）→ 目标 30 个约需 850，取 1000；clash 上次 11/1016 = 1.1%（2026-12-01）→ 目标 30 个约需 2771，取 2500；singbox 上次 27/1015 = 2.7%（2026-12-01）→ 目标 30 个约需 1128，取 1128
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：40.0 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2511 | 10 | 0.4% | 49 | 15 | 2437 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1016 | 24 | 2.4% | 1 | 2 | 989 | 截断（上限 1000） | `nodes/available_xray.txt` |
| clash | 2513 | 41 | 1.7% | 0 | 109 | 2363 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 1159 | 30 | 2.8% | 0 | 75 | 1054 | 截断（上限 1128） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 10 | 2445 | 0% |
| v2ray | github | 3 | 10 | 30% |
| v2ray | x | 5 | 10 | 50% |
| v2ray | cloudflare | 7 | 10 | 70% |
| v2ray | youtube | 4 | 10 | 40% |
| xray | primary | 24 | 1006 | 2% |
| xray | github | 15 | 24 | 62% |
| xray | x | 16 | 24 | 67% |
| xray | cloudflare | 22 | 24 | 92% |
| xray | youtube | 17 | 24 | 71% |
| clash | primary | 41 | 2404 | 2% |
| clash | github | 25 | 41 | 61% |
| clash | x | 29 | 41 | 71% |
| clash | cloudflare | 35 | 41 | 85% |
| clash | youtube | 30 | 41 | 73% |
| singbox | primary | 30 | 1084 | 3% |
| singbox | github | 25 | 30 | 83% |
| singbox | x | 27 | 30 | 90% |
| singbox | cloudflare | 29 | 30 | 97% |
| singbox | youtube | 27 | 30 | 90% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 10 | 7 | 3.12 | 14.09 |
| xray | 20 | 15 | 1.85 | 5.29 |
| clash | 20 | 7 | 2.4 | 3.24 |
| singbox | 20 | 20 | 11.69 | 12.58 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1396 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 1032 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 49 |
| v2ray | 配置被内核拒绝（参数不符） | 15 |
| v2ray | 网络层失败 | 7 |
| v2ray | 内核启动失败或超时 | 2 |
| xray | 连接超时 | 461 |
| xray | TLS 握手失败（证书/协议不匹配） | 368 |
| xray | 网络层失败 | 148 |
| xray | 内核启动失败或超时 | 8 |
| xray | 连接被重置 | 4 |
| xray | 配置被内核拒绝（参数不符） | 2 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1737 |
| clash | TLS 握手失败（证书/协议不匹配） | 573 |
| clash | 配置被内核拒绝（参数不符） | 109 |
| clash | 网络层失败 | 53 |
| singbox | 连接被重置 | 771 |
| singbox | TLS 握手失败（证书/协议不匹配） | 282 |
| singbox | 配置被内核拒绝（参数不符） | 75 |
| singbox | 连接被拒绝 | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 173 | 7 | 3 | `pool/pool_v2ray.txt` |
| xray | 526 | 13 | 11 | `pool/pool_xray.txt` |
| clash | 337 | 30 | 11 | `pool/pool_clash.yaml` |
| singbox | 339 | 1 | 29 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| jichangx/free-nodes | 3 | 3 | 100% | 1818ms | 89.1 |
| ZendanTeam/SS44-sub | 2 | 2 | 100% | 1210ms | 92.7 |
| DukeMehdi/FreeList-V2ray-Configs | 8 | 4 | 50% | 2478ms | 50.1 |
| Mehinator/Derafsh | 2 | 1 | 50% | 1844ms | 53.9 |
| zhuhaiuk/free-nodes | 17 | 7 | 41% | 1705ms | 48.6 |
| st0rer/proxy-sub | 5 | 2 | 40% | 1246ms | 50.5 |
| sakha1370/OpenRay | 46 | 18 | 39% | 1263ms | 49.8 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | 36 | 13 | 36% | 2550ms | 40.0 |
| lucas8864/freesub | 6 | 2 | 33% | 1698ms | 43.1 |
| rekt0ro/ProxyRift | 96 | 22 | 23% | 1658ms | 36.1 |
| hello-world-1989/cn-news | 6 | 1 | 17% | 1715ms | 31.4 |
| JHC000abc/ProxyParseForSing-box | 10 | 1 | 10% | 1189ms | 29.9 |
| NiREvil/vless | 694 | 16 | 2% | 1951ms | 19.9 |
| asgharkapk/Sub-Config-Extractor | 1069 | 8 | 1% | 1751ms | 20.0 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 158 | 1 | 1% | 1583ms | 20.9 |
| KillerKingSolo/RealityHop | 1069 | 4 | 0% | 764ms | 25.7 |
| MatinGhanbari/v2ray-configs | 203 | 0 | 0% | -ms | 0.0 |
| MustafaBaqer/VestraNet-Nodes | 692 | 0 | 0% | -ms | 0.0 |
| MahanKenway/Pusheen-V2Ray | 4 | 0 | 0% | -ms | 0.0 |
| TG-NAV/clashnode | 19 | 0 | 0% | -ms | 0.0 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 73 | 0 | 0% | -ms | 0.0 |
| ShatakVPN/ConfigForge-V2Ray | 126 | 0 | 0% | -ms | 0.0 |
| rtwo2/FastNodes | 812 | 0 | 0% | -ms | 0.0 |
| whoahaow/rjsxrd | 19 | 0 | 0% | -ms | 0.0 |
| MaxFreudDrethe/VCC | 1074 | 0 | 0% | -ms | 0.0 |
| … | 共 41 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（10 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `173.234.15.84:48994` | trojan | 687ms | KillerKingSolo/RealityHop |
| `angel.wowwow851.ir:20873` | vless | 989ms | st0rer/proxy-sub |
| `176.114.83.135:443` | vless | 1249ms | NiREvil/vless |
| `176.114.83.137:443` | vless | 1528ms | NiREvil/vless |
| `194.26.229.207:4100` | vless | 1583ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `194.26.229.207:2200` | vless | 1795ms | sakha1370/OpenRay |
| `176.114.83.136:443` | vless | 1888ms | NiREvil/vless |
| `176.114.83.144:443` | vless | 2726ms | NiREvil/vless |
| `fr.vip-get.ru:8443` | vless | 2985ms | rekt0ro/ProxyRift |
| `trtn.fusetea.ir:4050` | ss | 3453ms | rekt0ro/ProxyRift |

#### xray（24 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `103.115.17.193:8388` | ss | 752ms | rekt0ro/ProxyRift |
| `187.54.52.254:30115` | ss | 788ms | rekt0ro/ProxyRift |
| `18.171.57.116:443` | ss | 859ms | asgharkapk/Sub-Config-Extractor |
| `18.170.213.90:443` | ss | 887ms | rekt0ro/ProxyRift |
| `8.211.50.195:443` | ss | 909ms | rekt0ro/ProxyRift |
| `13.40.69.237:443` | ss | 967ms | rekt0ro/ProxyRift |
| `3.67.13.158:443` | ss | 1012ms | rekt0ro/ProxyRift |
| `3.68.231.169:443` | ss | 1040ms | rekt0ro/ProxyRift |
| `85.10.147.85:443` | vless | 1200ms | rekt0ro/ProxyRift |
| `edge.bookmai.com:443` | vless | 1504ms | st0rer/proxy-sub |
| `176.114.83.144:443` | vless | 1505ms | NiREvil/vless |
| `201.34.142.108:443` | vless | 1627ms | NiREvil/vless |
| `13.209.18.187:443` | vless | 1715ms | hello-world-1989/cn-news |
| `176.114.83.137:443` | vless | 1836ms | NiREvil/vless |
| `109.176.202.177:443` | vless | 1844ms | Mehinator/Derafsh |
| `47.254.149.88:443` | ss | 1930ms | asgharkapk/Sub-Config-Extractor |
| `103.238.227.211:21003` | vless | 1996ms | DukeMehdi/FreeList-V2ray-Configs |
| `n4.fernstatic.com:443` | vless | 2282ms | rekt0ro/ProxyRift |
| `217.60.55.103:443` | vless | 2336ms | rekt0ro/ProxyRift |
| `18.130.195.106:443` | ss | 2525ms | rekt0ro/ProxyRift |
| `176.114.83.136:443` | vless | 2831ms | NiREvil/vless |
| `153.56.230.6:443` | vless | 3060ms | jichangx/free-nodes |
| `31.97.199.38:8443` | vless | 3115ms | DukeMehdi/FreeList-V2ray-Configs |
| `185.134.203.106:443` | vless | 3672ms | zhuhaiuk/free-nodes |

#### clash（41 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `173.234.15.84:48994` | trojan | 607ms | KillerKingSolo/RealityHop |
| `sd61lqhke.jp-node.552213.xyz:20000` | vless | 846ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `3.68.231.169:443` | ss | 938ms | rekt0ro/ProxyRift |
| `18.170.213.90:443` | ss | 950ms | rekt0ro/ProxyRift |
| `13.40.69.237:443` | ss | 975ms | rekt0ro/ProxyRift |
| `47.254.143.169:443` | ss | 1053ms | asgharkapk/Sub-Config-Extractor |
| `18.130.195.106:443` | ss | 1251ms | rekt0ro/ProxyRift |
| `18.171.57.116:443` | ss | 1278ms | asgharkapk/Sub-Config-Extractor |
| `free.fugui.lol:47396` | vless | 1337ms | asgharkapk/Sub-Config-Extractor |
| `176.114.83.137:443` | vless | 1337ms | NiREvil/vless |
| `185.134.203.106:443` | vless | 1452ms | zhuhaiuk/free-nodes |
| `k3ctqfdse.de-node.552213.xyz:20000` | vless | 1597ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `vbfuo90ye.uawy-node.552213.xyz:20000` | vless | 1633ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `178.17.58.55:443` | hysteria2 | 1656ms | NiREvil/vless |
| `194.26.229.207:2200` | vless | 1764ms | ZendanTeam/SS44-sub |
| `free.fugui.lol:54075` | vless | 1822ms | asgharkapk/Sub-Config-Extractor |
| `83.141.73.90:443` | vless | 1823ms | zhuhaiuk/free-nodes |
| `188.225.44.208:443` | vless | 1868ms | rekt0ro/ProxyRift |
| `103.238.227.211:21003` | vless | 1890ms | DukeMehdi/FreeList-V2ray-Configs |
| `176.114.83.136:443` | vless | 1938ms | NiREvil/vless |
| `q7crs4afe.plwy-node.552213.xyz:20000` | vless | 1970ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `176.114.83.144:443` | vless | 2039ms | NiREvil/vless |
| `lhjr3snje.thwy-node.552213.xyz:20000` | vless | 2059ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `103.115.17.193:8388` | ss | 2064ms | rekt0ro/ProxyRift |
| `de-tg.fastlanehosting.ru:443` | hysteria2 | 2144ms | NiREvil/vless |
| `201.34.142.108:443` | vless | 2239ms | NiREvil/vless |
| `47.254.149.216:443` | ss | 2321ms | NiREvil/vless |
| `6kgslkwye.uk-node.552213.xyz:20000` | vless | 2329ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `176.114.83.135:443` | vless | 2350ms | NiREvil/vless |
| `13.141.36.136:443` | vless | 2372ms | rekt0ro/ProxyRift |
| `47.254.149.88:443` | ss | 2476ms | asgharkapk/Sub-Config-Extractor |
| `jsj6x0y1e.frwy-node.552213.xyz:20000` | vless | 2740ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `r4p5sfzfe.ngwy-node.552213.xyz:20000` | vless | 2798ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `us6cy7j0e.idwy-node.552213.xyz:20000` | vless | 2955ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `217.60.57.76:8443` | vless | 3025ms | zhuhaiuk/free-nodes |
| `yf8mhy8ee.usp-node.552213.xyz:20000` | vless | 3154ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `31.77.142.22:443` | hysteria2 | 3250ms | asgharkapk/Sub-Config-Extractor |
| `dlc.deltapc.digital:12947` | ss | 3405ms | rekt0ro/ProxyRift |
| `ixe7z4qqe.nlwy-node.552213.xyz:20000` | vless | 3546ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| `8iv30mzre.iqwy-node.552213.xyz:20000` | vless | 3648ms | Jump-Internet/FreeSSClashV2rayTrojanSSRShare |
| … | 共 41 个 | | |

#### singbox（30 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `139.162.101.74:443` | vless | 511ms | sakha1370/OpenRay |
| `139.162.91.200:443` | vless | 519ms | sakha1370/OpenRay |
| `139.162.91.224:443` | vless | 588ms | zhuhaiuk/free-nodes |
| `139.162.91.182:443` | vless | 655ms | sakha1370/OpenRay |
| `172.105.197.24:443` | vless | 656ms | ZendanTeam/SS44-sub |
| `139.162.91.247:443` | vless | 667ms | zhuhaiuk/free-nodes |
| `139.162.91.232:443` | vless | 671ms | sakha1370/OpenRay |
| `172.104.186.205:443` | vless | 696ms | KillerKingSolo/RealityHop |
| `139.162.20.241:443` | vless | 706ms | zhuhaiuk/free-nodes |
| `172.105.203.15:443` | vless | 714ms | sakha1370/OpenRay |
| `172.105.212.91:443` | vless | 743ms | sakha1370/OpenRay |
| `172.237.27.143:443` | vless | 994ms | jichangx/free-nodes |
| `139.162.91.137:443` | vless | 997ms | sakha1370/OpenRay |
| `172.238.18.103:443` | vless | 1003ms | sakha1370/OpenRay |
| `173.234.15.84:48994` | trojan | 1066ms | KillerKingSolo/RealityHop |
| `172.104.105.212:443` | vless | 1086ms | sakha1370/OpenRay |
| `172.105.216.21:443` | vless | 1149ms | sakha1370/OpenRay |
| `192.220.47.85:44441` | vmess | 1189ms | JHC000abc/ProxyParseForSing-box |
| `172.237.14.205:443` | vless | 1230ms | sakha1370/OpenRay |
| `172.236.239.126:443` | vless | 1252ms | sakha1370/OpenRay |
| `172.233.142.149:443` | vless | 1399ms | jichangx/free-nodes |
| `194.26.229.207:4100` | vless | 1507ms | rekt0ro/ProxyRift |
| `172.235.50.209:443` | vless | 1536ms | sakha1370/OpenRay |
| `172.236.241.130:443` | vless | 1545ms | lucas8864/freesub |
| `172.235.32.253:443` | vless | 1604ms | sakha1370/OpenRay |
| `172.235.51.71:443` | vless | 1823ms | sakha1370/OpenRay |
| `172.235.53.103:443` | vless | 1851ms | lucas8864/freesub |
| `172.235.36.11:443` | vless | 2340ms | sakha1370/OpenRay |
| `103.238.227.211:21003` | vless | 2911ms | DukeMehdi/FreeList-V2ray-Configs |
| `172.233.139.98:443` | vless | 3107ms | sakha1370/OpenRay |

## 2026-12-01 22:55

- 预筛：TCP 连通 22754/23272 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 28/2375 = 1.2%（2026-11-30）→ 目标 30 个约需 2545，取 2500；xray 上次 64/1028 = 6.2%（2026-11-30）→ 目标 30 个约需 482，取 1000；clash 上次 59/1024 = 5.8%（2026-11-30）→ 目标 30 个约需 521，取 1000；singbox 上次 77/1030 = 7.5%（2026-11-30）→ 目标 30 个约需 401，取 1000
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：35.2 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2513 | 14 | 0.6% | 61 | 19 | 2419 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1020 | 36 | 3.5% | 0 | 2 | 982 | 截断（上限 1000） | `nodes/available_xray.txt` |
| clash | 1016 | 11 | 1.1% | 0 | 0 | 1005 | 截断（上限 1000） | `nodes/available_clash.yaml` |
| singbox | 1015 | 27 | 2.7% | 0 | 0 | 988 | 截断（上限 1000） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 14 | 2433 | 1% |
| v2ray | github | 7 | 14 | 50% |
| v2ray | x | 7 | 14 | 50% |
| v2ray | cloudflare | 9 | 14 | 64% |
| v2ray | youtube | 10 | 14 | 71% |
| xray | primary | 36 | 1018 | 4% |
| xray | github | 22 | 36 | 61% |
| xray | x | 28 | 36 | 78% |
| xray | cloudflare | 30 | 36 | 83% |
| xray | youtube | 28 | 36 | 78% |
| clash | primary | 11 | 845 | 1% |
| clash | github | 5 | 11 | 45% |
| clash | x | 6 | 11 | 55% |
| clash | cloudflare | 9 | 11 | 82% |
| clash | youtube | 9 | 11 | 82% |
| singbox | primary | 27 | 956 | 3% |
| singbox | github | 18 | 27 | 67% |
| singbox | x | 20 | 27 | 74% |
| singbox | cloudflare | 23 | 27 | 85% |
| singbox | youtube | 24 | 27 | 89% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 14 | 6 | 0.42 | 12.35 |
| xray | 20 | 16 | 1.21 | 19.2 |
| clash | 11 | 5 | 0.75 | 6.48 |
| singbox | 20 | 18 | 11.5 | 13.02 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1661 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 755 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 61 |
| v2ray | 配置被内核拒绝（参数不符） | 19 |
| v2ray | 网络层失败 | 2 |
| v2ray | 连接被重置 | 1 |
| xray | 连接超时 | 464 |
| xray | TLS 握手失败（证书/协议不匹配） | 322 |
| xray | 网络层失败 | 186 |
| xray | 连接被重置 | 9 |
| xray | 配置被内核拒绝（参数不符） | 2 |
| xray | 内核启动失败或超时 | 1 |
| clash | 连接超时 | 444 |
| clash | 网络层失败 | 230 |
| clash | 内核启动失败或超时 | 171 |
| clash | TLS 握手失败（证书/协议不匹配） | 160 |
| singbox | 连接被重置 | 617 |
| singbox | TLS 握手失败（证书/协议不匹配） | 296 |
| singbox | 内核启动失败或超时 | 59 |
| singbox | 认证失败（口令/UUID 不符） | 16 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 249 | 9 | 5 | `pool/pool_v2ray.txt` |
| xray | 602 | 21 | 15 | `pool/pool_xray.txt` |
| clash | 345 | 5 | 6 | `pool/pool_clash.yaml` |
| singbox | 373 | 10 | 17 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| ZendanTeam/SS44-sub | 2 | 2 | 100% | 1200ms | 92.8 |
| sakha1370/OpenRay | 14 | 10 | 71% | 864ms | 74.8 |
| hello-world-1989/cn-news | 14 | 6 | 43% | 1739ms | 49.6 |
| Mehinator/Derafsh | 3 | 1 | 33% | 2082ms | 40.8 |
| 0xRadikal/Free-v2ray-Configs | 3 | 1 | 33% | 2937ms | 35.7 |
| rekt0ro/ProxyRift | 38 | 9 | 24% | 2021ms | 34.5 |
| zhuhaiuk/free-nodes | 14 | 3 | 21% | 825ms | 40.0 |
| st0rer/proxy-sub | 47 | 6 | 13% | 2410ms | 24.5 |
| jichangx/free-nodes | 10 | 1 | 10% | 2845ms | 19.9 |
| igareck/vpn-configs-for-russia | 36 | 3 | 8% | 897ms | 30.5 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 186 | 9 | 5% | 1841ms | 22.3 |
| SoliSpirit/v2ray-configs | 65 | 3 | 5% | 1242ms | 25.8 |
| MaxFreudDrethe/VCC | 825 | 22 | 3% | 1611ms | 22.2 |
| DukeMehdi/FreeList-V2ray-Configs | 340 | 9 | 3% | 2357ms | 17.7 |
| Mai-kun/vless-sub-hub | 59 | 1 | 2% | 1353ms | 23.1 |
| AmazingCoderA/PypsCFG | 169 | 1 | 1% | 2495ms | 15.4 |
| 10Dream/sub-mod | 765 | 1 | 0% | 734ms | 25.7 |
| Edsel-Rahimi/Ariston | 825 | 0 | 0% | -ms | 0.0 |
| DarkRoyalty/shnajder-vpn-configs | 825 | 0 | 0% | -ms | 0.0 |
| Andy181-github/Autoscrapefreenodes | 184 | 0 | 0% | -ms | 0.0 |
| V2HUBIR/V2HUBIR-Free-V2Ray-Configs-free-Sub | 50 | 0 | 0% | -ms | 0.0 |
| Alirewa/V2ray-Configs | 160 | 0 | 0% | -ms | 0.0 |
| rtwo2/FastNodes | 784 | 0 | 0% | -ms | 0.0 |
| Agumuzi/crhopper | 52 | 0 | 0% | -ms | 0.0 |
| Andrejewild/vless-free-keys-russia | 5 | 0 | 0% | -ms | 0.0 |
| … | 共 31 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（14 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `173.234.15.84:48994` | trojan | 554ms | igareck/vpn-configs-for-russia |
| `m.cnmjin.net:16622` | vmess | 569ms | MaxFreudDrethe/VCC |
| `vt50k-g01.jp05-6786-vm0.entry.fr0307a.art:46482` | vmess | 769ms | MaxFreudDrethe/VCC |
| `hhz4qxs-g04.jp03-j7-vm0.entry.fr0528.art:21584` | vmess | 1040ms | SoliSpirit/v2ray-configs |
| `69.8.129.43:443` | vless | 1353ms | Mai-kun/vless-sub-hub |
| `54.169.214.77:8443` | ss | 1364ms | hello-world-1989/cn-news |
| `194.26.229.207:4100` | vless | 1484ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `178.17.58.55:443` | hysteria2 | 1508ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `43.202.37.145:8443` | ss | 1668ms | hello-world-1989/cn-news |
| `194.26.229.207:2200` | vless | 2059ms | sakha1370/OpenRay |
| `201.24.124.136:443` | vless | 2110ms | rekt0ro/ProxyRift |
| `141.133.207.67:443` | hysteria2 | 2436ms | st0rer/proxy-sub |
| `wryly-messiest.video-streams.org:443` | vless | 2564ms | MaxFreudDrethe/VCC |
| `de-tg.fastlanehosting.ru:443` | hysteria2 | 3126ms | Adan03ac/ADAN-V2Ray-Free-Pack |

#### xray（36 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `m.cnmjin.net:16622` | vmess | 640ms | MaxFreudDrethe/VCC |
| `103.106.229.177:21001` | vless | 910ms | MaxFreudDrethe/VCC |
| `85.189.89.191:20087` | vless | 932ms | MaxFreudDrethe/VCC |
| `45.136.14.186:20087` | vless | 942ms | MaxFreudDrethe/VCC |
| `38.147.173.119:20087` | vless | 1244ms | MaxFreudDrethe/VCC |
| `edge.bookmai.com:443` | vless | 1262ms | st0rer/proxy-sub |
| `38.207.177.206:20087` | vless | 1291ms | MaxFreudDrethe/VCC |
| `103.106.229.177:21004` | vless | 1373ms | MaxFreudDrethe/VCC |
| `112.119.146.104:443` | vless | 1433ms | DukeMehdi/FreeList-V2ray-Configs |
| `free.fugui.lol:19482` | vless | 1472ms | SoliSpirit/v2ray-configs |
| `free.fugui.lol:51283` | vless | 1503ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `54.169.214.77:8443` | ss | 1511ms | hello-world-1989/cn-news |
| `13.143.167.51:443` | vless | 1620ms | rekt0ro/ProxyRift |
| `85.10.147.85:443` | vless | 1679ms | rekt0ro/ProxyRift |
| `103.238.227.211:21003` | vless | 1718ms | DukeMehdi/FreeList-V2ray-Configs |
| `153.52.87.7:8443` | vless | 1727ms | rekt0ro/ProxyRift |
| `85.189.89.161:20087` | vless | 1750ms | MaxFreudDrethe/VCC |
| `45.152.64.77:20087` | vless | 1752ms | MaxFreudDrethe/VCC |
| `141.133.207.67:443` | hysteria2 | 1753ms | st0rer/proxy-sub |
| `43.202.37.145:8443` | ss | 1777ms | hello-world-1989/cn-news |
| `45.152.64.55:20087` | vless | 1803ms | MaxFreudDrethe/VCC |
| `178.17.58.55:443` | hysteria2 | 1806ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `122.9.123.248:44306` | vless | 1843ms | MaxFreudDrethe/VCC |
| `de-tg.fastlanehosting.ru:443` | hysteria2 | 1945ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `194.48.250.194:2053` | vless | 2056ms | DukeMehdi/FreeList-V2ray-Configs |
| `109.176.202.177:443` | vless | 2082ms | Mehinator/Derafsh |
| `185.134.203.106:443` | vless | 2112ms | st0rer/proxy-sub |
| `85.192.48.20:443` | vless | 2316ms | DukeMehdi/FreeList-V2ray-Configs |
| `95.163.153.141:8443` | vless | 2644ms | rekt0ro/ProxyRift |
| `fdd919g.de40.h1clayd.shop:443` | vless | 2676ms | DukeMehdi/FreeList-V2ray-Configs |
| `153.56.230.6:443` | vless | 2845ms | jichangx/free-nodes |
| `31.97.199.38:8443` | vless | 2921ms | DukeMehdi/FreeList-V2ray-Configs |
| `186.246.8.13:443` | vless | 2937ms | 0xRadikal/Free-v2ray-Configs |
| `85.189.89.168:20087` | vless | 3055ms | MaxFreudDrethe/VCC |
| `47.254.149.216:443` | ss | 3345ms | st0rer/proxy-sub |
| `n4.fernstatic.com:443` | vless | 3493ms | rekt0ro/ProxyRift |

#### clash（11 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `173.234.15.84:48994` | trojan | 894ms | igareck/vpn-configs-for-russia |
| `hhz4qxs-g04.jp03-j7-vm0.entry.fr0528.art:21584` | vmess | 1215ms | SoliSpirit/v2ray-configs |
| `free.fugui.lol:51283` | vless | 1265ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `103.106.229.177:21001` | vless | 1392ms | MaxFreudDrethe/VCC |
| `194.26.229.207:2200` | vless | 1570ms | ZendanTeam/SS44-sub |
| `13.143.167.51:443` | vless | 1594ms | rekt0ro/ProxyRift |
| `159.194.197.39:8443` | vless | 1876ms | rekt0ro/ProxyRift |
| `vl-x2.qz10086.top:37998` | vless | 2495ms | AmazingCoderA/PypsCFG |
| `54.169.214.77:8443` | ss | 3128ms | hello-world-1989/cn-news |
| `103.238.227.211:21003` | vless | 3274ms | DukeMehdi/FreeList-V2ray-Configs |
| `185.134.203.106:443` | vless | 3552ms | st0rer/proxy-sub |

#### singbox（27 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `139.162.91.137:443` | vless | 583ms | sakha1370/OpenRay |
| `172.105.203.15:443` | vless | 654ms | sakha1370/OpenRay |
| `139.162.91.224:443` | vless | 669ms | zhuhaiuk/free-nodes |
| `139.162.91.200:443` | vless | 670ms | sakha1370/OpenRay |
| `172.105.216.21:443` | vless | 725ms | sakha1370/OpenRay |
| `172.105.212.91:443` | vless | 733ms | sakha1370/OpenRay |
| `139.162.20.241:443` | vless | 734ms | zhuhaiuk/free-nodes |
| `172.104.186.205:443` | vless | 734ms | sakha1370/OpenRay |
| `172.104.86.181:443` | vless | 734ms | 10Dream/sub-mod |
| `139.162.101.74:443` | vless | 775ms | sakha1370/OpenRay |
| `139.162.91.232:443` | vless | 781ms | sakha1370/OpenRay |
| `172.105.197.24:443` | vless | 830ms | ZendanTeam/SS44-sub |
| `139.162.91.182:443` | vless | 924ms | sakha1370/OpenRay |
| `54.169.214.77:8443` | ss | 987ms | hello-world-1989/cn-news |
| `139.162.91.247:443` | vless | 1073ms | zhuhaiuk/free-nodes |
| `172.104.48.194:443` | vless | 1173ms | MaxFreudDrethe/VCC |
| `173.234.15.84:48994` | trojan | 1243ms | igareck/vpn-configs-for-russia |
| `194.26.229.207:4100` | vless | 1449ms | rekt0ro/ProxyRift |
| `103.106.229.177:21004` | vless | 1522ms | MaxFreudDrethe/VCC |
| `178.17.58.55:443` | hysteria2 | 1611ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `103.238.227.211:21003` | vless | 1810ms | DukeMehdi/FreeList-V2ray-Configs |
| `m.cnmjin.net:16622` | vmess | 1889ms | MaxFreudDrethe/VCC |
| `103.106.229.177:21001` | vless | 1897ms | MaxFreudDrethe/VCC |
| `de-tg.fastlanehosting.ru:443` | hysteria2 | 2319ms | Adan03ac/ADAN-V2Ray-Free-Pack |
| `select-sg.ddnskunlun.com:9039` | vmess | 2797ms | MaxFreudDrethe/VCC |
| `112.119.146.104:443` | vless | 3013ms | DukeMehdi/FreeList-V2ray-Configs |
| `122.9.123.248:44306` | vless | 3344ms | MaxFreudDrethe/VCC |

## 2026-11-30 22:42

- 预筛：TCP 连通 14103/14368 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 32/2509 = 1.3%（2026-11-29）→ 目标 30 个约需 2352，取 2352；xray 上次 85/1013 = 8.4%（2026-11-29）→ 目标 30 个约需 358，取 1000；clash 上次 36/1014 = 3.6%（2026-11-29）→ 目标 30 个约需 845，取 1000；singbox 上次 72/1021 = 7.1%（2026-11-29）→ 目标 30 个约需 425，取 1000
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：32.4 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2375 | 28 | 1.2% | 9 | 15 | 2323 | 截断（上限 2352） | `nodes/available_v2ray.txt` |
| xray | 1028 | 64 | 6.4% | 1 | 24 | 939 | 截断（上限 1000） | `nodes/available_xray.txt` |
| clash | 1024 | 59 | 5.8% | 0 | 4 | 961 | 截断（上限 1000） | `nodes/available_clash.yaml` |
| singbox | 1030 | 77 | 7.5% | 0 | 4 | 949 | 截断（上限 1000） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 28 | 2351 | 1% |
| v2ray | github | 15 | 28 | 54% |
| v2ray | x | 22 | 28 | 79% |
| v2ray | cloudflare | 23 | 28 | 82% |
| v2ray | youtube | 17 | 28 | 61% |
| xray | primary | 64 | 1003 | 6% |
| xray | github | 42 | 64 | 66% |
| xray | x | 53 | 64 | 83% |
| xray | cloudflare | 52 | 64 | 81% |
| xray | youtube | 46 | 64 | 72% |
| clash | primary | 59 | 1020 | 6% |
| clash | github | 33 | 59 | 56% |
| clash | x | 47 | 59 | 80% |
| clash | cloudflare | 47 | 59 | 80% |
| clash | youtube | 44 | 59 | 75% |
| singbox | primary | 77 | 1010 | 8% |
| singbox | github | 60 | 77 | 78% |
| singbox | x | 67 | 77 | 87% |
| singbox | cloudflare | 71 | 77 | 92% |
| singbox | youtube | 61 | 77 | 79% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 20 | 13 | 2.24 | 3.1 |
| xray | 20 | 16 | 4.29 | 5.13 |
| clash | 20 | 17 | 3.46 | 5.75 |
| singbox | 20 | 20 | 11.89 | 13.92 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1652 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 671 |
| v2ray | 配置被内核拒绝（参数不符） | 15 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 9 |
| xray | 连接超时 | 463 |
| xray | TLS 握手失败（证书/协议不匹配） | 363 |
| xray | 网络层失败 | 108 |
| xray | 配置被内核拒绝（参数不符） | 24 |
| xray | 连接被重置 | 5 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 670 |
| clash | TLS 握手失败（证书/协议不匹配） | 225 |
| clash | 网络层失败 | 66 |
| clash | 配置被内核拒绝（参数不符） | 4 |
| singbox | 连接被重置 | 671 |
| singbox | TLS 握手失败（证书/协议不匹配） | 255 |
| singbox | 内核启动失败或超时 | 16 |
| singbox | 认证失败（口令/UUID 不符） | 7 |
| singbox | 配置被内核拒绝（参数不符） | 4 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 246 | 13 | 15 | `pool/pool_v2ray.txt` |
| xray | 628 | 45 | 19 | `pool/pool_xray.txt` |
| clash | 389 | 39 | 20 | `pool/pool_clash.yaml` |
| singbox | 414 | 25 | 52 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| ZendanTeam/SS44-sub | 2 | 2 | 100% | 933ms | 94.4 |
| lucas8864/freesub | 5 | 4 | 80% | 1593ms | 76.4 |
| hello-world-1989/cn-news | 14 | 11 | 79% | 1023ms | 78.9 |
| HotDrify/drifyconfigs | 4 | 3 | 75% | 2085ms | 70.0 |
| zhuhaiuk/free-nodes | 29 | 20 | 69% | 1629ms | 68.5 |
| 0xRadikal/Free-v2ray-Configs | 38 | 12 | 32% | 2205ms | 38.9 |
| whoahaow/rjsxrd | 69 | 19 | 28% | 2126ms | 36.5 |
| rekt0ro/ProxyRift | 297 | 79 | 27% | 1855ms | 37.5 |
| jichangx/free-nodes | 32 | 8 | 25% | 2008ms | 35.5 |
| st0rer/proxy-sub | 38 | 8 | 21% | 1502ms | 35.7 |
| Mehinator/Derafsh | 30 | 6 | 20% | 1899ms | 32.6 |
| JHC000abc/ProxyParseForSing-box | 43 | 8 | 19% | 2304ms | 29.2 |
| sakha1370/OpenRay | 611 | 26 | 4% | 1192ms | 25.8 |
| FLAT447/v2ray-lists | 26 | 1 | 4% | 3360ms | 12.5 |
| 10Dream/sub-mod | 1164 | 11 | 1% | 1069ms | 24.2 |
| kasesm/Free-Config | 348 | 2 | 1% | 2303ms | 16.6 |
| rtwo2/FastNodes | 1165 | 5 | 0% | 1679ms | 20.2 |
| aviamastersgh/vpn-free-russia | 236 | 1 | 0% | 1507ms | 21.3 |
| AmazingCoderA/PypsCFG | 899 | 2 | 0% | 1162ms | 23.2 |
| crashgfw/free-airport-nodes | 27 | 0 | 0% | -ms | 0.0 |
| HamoonSoleimani/Pr0xySh4rk | 4 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 344 | 0 | 0% | -ms | 0.0 |
| yy1588133/proxy-pool | 28 | 0 | 0% | -ms | 0.0 |
| YawStar/Proxy-Hunter | 4 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（28 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `156.245.236.104:59317` | vless | 406ms | 10Dream/sub-mod |
| `23.106.155.178:802` | vless | 876ms | rekt0ro/ProxyRift |
| `178.17.58.55:443` | hysteria2 | 898ms | rtwo2/FastNodes |
| `221.133.21.135:8444` | vless | 933ms | 10Dream/sub-mod |
| `56.10.84.169:8443` | ss | 969ms | hello-world-1989/cn-news |
| `194.26.229.207:2200` | vless | 1301ms | sakha1370/OpenRay |
| `3.38.152.104:8443` | ss | 1340ms | hello-world-1989/cn-news |
| `136.148.83.71:443` | vless | 1499ms | JHC000abc/ProxyParseForSing-box |
| `194.26.229.207:4100` | vless | 1507ms | aviamastersgh/vpn-free-russia |
| `m.cnmjin.net:16622` | vmess | 1572ms | rtwo2/FastNodes |
| `201.24.116.192:443` | vless | 1656ms | zhuhaiuk/free-nodes |
| `leviko-ru0640.shopingggg.ir:443` | vless | 1659ms | zhuhaiuk/free-nodes |
| `187.55.160.241:443` | vless | 1789ms | whoahaow/rjsxrd |
| `vps3.nemnogogo.com:443` | vless | 1821ms | zhuhaiuk/free-nodes |
| `pebble.gerqix.online:443` | vless | 1874ms | rekt0ro/ProxyRift |
| `187.55.160.241:8443` | vless | 1913ms | rekt0ro/ProxyRift |
| `34.24.25.1:443` | hysteria2 | 2000ms | rekt0ro/ProxyRift |
| `187.55.160.23:8443` | vless | 2017ms | rekt0ro/ProxyRift |
| `194.156.117.6:443` | vless | 2092ms | rekt0ro/ProxyRift |
| `saas.sin.fan:443` | vless | 2105ms | 10Dream/sub-mod |
| `45.15.186.205:1080` | ss | 2220ms | HotDrify/drifyconfigs |
| `sandstone.gerqix.online:443` | vless | 2311ms | rekt0ro/ProxyRift |
| `201.34.129.176:443` | vless | 2369ms | rekt0ro/ProxyRift |
| `78.17.171.140:2053` | trojan | 2587ms | 0xRadikal/Free-v2ray-Configs |
| `91.219.23.76:443` | vless | 2632ms | whoahaow/rjsxrd |
| `201.51.12.98:443` | vless | 2723ms | zhuhaiuk/free-nodes |
| `201.34.129.176:8443` | vless | 2982ms | whoahaow/rjsxrd |
| `187.55.160.23:443` | vless | 3065ms | whoahaow/rjsxrd |

#### xray（64 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.38.152.104:8443` | ss | 699ms | hello-world-1989/cn-news |
| `saas.sin.fan:443` | vless | 803ms | 10Dream/sub-mod |
| `185.134.203.106:443` | vless | 910ms | st0rer/proxy-sub |
| `23.106.155.178:802` | vless | 940ms | rekt0ro/ProxyRift |
| `31.77.159.197:62340` | vless | 1091ms | rekt0ro/ProxyRift |
| `85.10.147.85:443` | vless | 1137ms | rekt0ro/ProxyRift |
| `153.52.87.7:8443` | vless | 1152ms | rekt0ro/ProxyRift |
| `167.233.186.205:443` | vless | 1179ms | rekt0ro/ProxyRift |
| `168.113.142.223:443` | vless | 1254ms | Mehinator/Derafsh |
| `56.10.84.169:8443` | ss | 1289ms | hello-world-1989/cn-news |
| `144.31.109.227:443` | vless | 1302ms | whoahaow/rjsxrd |
| `212.115.103.143:443` | vless | 1304ms | Mehinator/Derafsh |
| `31.58.212.76:8443` | vless | 1312ms | zhuhaiuk/free-nodes |
| `88.216.130.144:8450` | vless | 1336ms | rekt0ro/ProxyRift |
| `13.143.167.51:443` | vless | 1339ms | rekt0ro/ProxyRift |
| `217.60.55.103:443` | vless | 1379ms | rekt0ro/ProxyRift |
| `31.77.9.90:443` | vless | 1401ms | rekt0ro/ProxyRift |
| `107.189.16.132:443` | vless | 1410ms | rekt0ro/ProxyRift |
| `151.241.128.146:4430` | vless | 1415ms | rekt0ro/ProxyRift |
| `31.59.153.134:443` | vless | 1508ms | whoahaow/rjsxrd |
| `95.163.153.141:8443` | vless | 1518ms | rekt0ro/ProxyRift |
| `194.31.159.90:443` | vless | 1572ms | rekt0ro/ProxyRift |
| `196.240.125.254:8443` | vless | 1575ms | 0xRadikal/Free-v2ray-Configs |
| `leviko-ru0640.shopingggg.ir:443` | vless | 1624ms | zhuhaiuk/free-nodes |
| `56.10.84.169:443` | vless | 1625ms | hello-world-1989/cn-news |
| `176.57.215.54:37508` | vless | 1641ms | rekt0ro/ProxyRift |
| `201.24.116.192:443` | vless | 1643ms | zhuhaiuk/free-nodes |
| `179.253.154.154:443` | vless | 1646ms | 0xRadikal/Free-v2ray-Configs |
| `201.51.12.98:443` | vless | 1684ms | zhuhaiuk/free-nodes |
| `187.55.160.241:443` | vless | 1712ms | whoahaow/rjsxrd |
| `138.16.200.248:443` | vless | 1726ms | rekt0ro/ProxyRift |
| `187.55.160.35:443` | vless | 1746ms | rekt0ro/ProxyRift |
| `187.55.160.23:443` | vless | 1767ms | whoahaow/rjsxrd |
| `2.26.251.236:443` | vless | 1829ms | 0xRadikal/Free-v2ray-Configs |
| `13.141.36.136:443` | vless | 1838ms | rekt0ro/ProxyRift |
| `38.60.241.206:8443` | vless | 1841ms | rekt0ro/ProxyRift |
| `85.117.240.253:443` | vless | 1891ms | rekt0ro/ProxyRift |
| `159.194.197.39:8443` | vless | 1919ms | rekt0ro/ProxyRift |
| `196.240.125.14:8443` | vless | 1999ms | rekt0ro/ProxyRift |
| `187.55.160.241:8443` | vless | 2042ms | rekt0ro/ProxyRift |
| … | 共 64 个 | | |

#### clash（59 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `56.10.84.169:8443` | ss | 388ms | hello-world-1989/cn-news |
| `156.245.236.104:59317` | vless | 429ms | 10Dream/sub-mod |
| `3.38.152.104:8443` | ss | 572ms | hello-world-1989/cn-news |
| `vl-x2.qz10086.top:37998` | vless | 660ms | AmazingCoderA/PypsCFG |
| `56.10.84.169:443` | vless | 773ms | hello-world-1989/cn-news |
| `47.254.167.157:443` | ss | 804ms | 10Dream/sub-mod |
| `23.106.155.178:802` | vless | 907ms | rekt0ro/ProxyRift |
| `31.58.212.76:8443` | vless | 994ms | zhuhaiuk/free-nodes |
| `62.106.75.2:443` | vless | 1108ms | sakha1370/OpenRay |
| `144.124.233.38:443` | vless | 1126ms | whoahaow/rjsxrd |
| `vps3.nemnogogo.com:443` | vless | 1148ms | zhuhaiuk/free-nodes |
| `179.253.154.154:443` | vless | 1167ms | 0xRadikal/Free-v2ray-Configs |
| `88.216.130.144:8450` | vless | 1174ms | rekt0ro/ProxyRift |
| `31b300t.nl18.h1clayd.click:443` | vless | 1191ms | rekt0ro/ProxyRift |
| `136.148.83.71:443` | vless | 1193ms | st0rer/proxy-sub |
| `185.134.203.106:443` | vless | 1250ms | st0rer/proxy-sub |
| `188.225.44.208:443` | vless | 1311ms | rekt0ro/ProxyRift |
| `159.194.197.39:8443` | vless | 1331ms | rekt0ro/ProxyRift |
| `201.24.116.192:443` | vless | 1332ms | rekt0ro/ProxyRift |
| `130.94.95.126:443` | vless | 1337ms | JHC000abc/ProxyParseForSing-box |
| `201.51.12.98:443` | vless | 1348ms | lucas8864/freesub |
| `186.246.8.13:443` | vless | 1373ms | 0xRadikal/Free-v2ray-Configs |
| `187.55.160.23:8443` | vless | 1376ms | rekt0ro/ProxyRift |
| `194.26.229.207:2200` | vless | 1405ms | ZendanTeam/SS44-sub |
| `107.189.16.132:443` | vless | 1412ms | rekt0ro/ProxyRift |
| `85.117.240.253:443` | vless | 1427ms | rekt0ro/ProxyRift |
| `187.55.160.101:443` | vless | 1446ms | rekt0ro/ProxyRift |
| `187.55.160.241:443` | vless | 1462ms | whoahaow/rjsxrd |
| `13.143.167.51:443` | vless | 1475ms | rekt0ro/ProxyRift |
| `138.16.200.248:443` | vless | 1540ms | rekt0ro/ProxyRift |
| `187.55.160.23:443` | vless | 1544ms | whoahaow/rjsxrd |
| `187.55.160.241:8443` | vless | 1556ms | rekt0ro/ProxyRift |
| `168.113.187.116:443` | vless | 1689ms | rekt0ro/ProxyRift |
| `n.polar-tram.online:41222` | vless | 1715ms | st0rer/proxy-sub |
| `45.15.186.205:1080` | ss | 1768ms | HotDrify/drifyconfigs |
| `82.47.1.240:443` | vless | 1798ms | rekt0ro/ProxyRift |
| `187.55.160.35:443` | vless | 1805ms | rekt0ro/ProxyRift |
| `194.156.117.6:443` | vless | 1862ms | rekt0ro/ProxyRift |
| `178.17.58.55:443` | hysteria2 | 1875ms | rtwo2/FastNodes |
| `47.254.149.88:443` | ss | 1980ms | kasesm/Free-Config |
| … | 共 59 个 | | |

#### singbox（77 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `172.104.186.205:443` | vless | 406ms | sakha1370/OpenRay |
| `172.104.48.194:443` | vless | 411ms | jichangx/free-nodes |
| `139.162.91.224:443` | vless | 435ms | zhuhaiuk/free-nodes |
| `172.104.86.181:443` | vless | 440ms | 10Dream/sub-mod |
| `139.162.91.182:443` | vless | 453ms | sakha1370/OpenRay |
| `172.105.203.15:443` | vless | 460ms | sakha1370/OpenRay |
| `172.105.197.24:443` | vless | 461ms | ZendanTeam/SS44-sub |
| `172.237.27.143:443` | vless | 476ms | jichangx/free-nodes |
| `172.237.14.142:443` | vless | 583ms | lucas8864/freesub |
| `139.162.101.74:443` | vless | 601ms | sakha1370/OpenRay |
| `3.38.152.104:8443` | ss | 606ms | hello-world-1989/cn-news |
| `172.104.105.212:443` | vless | 621ms | sakha1370/OpenRay |
| `172.104.186.185:443` | vless | 623ms | 10Dream/sub-mod |
| `172.105.212.91:443` | vless | 627ms | sakha1370/OpenRay |
| `139.162.91.200:443` | vless | 631ms | sakha1370/OpenRay |
| `172.238.18.103:443` | vless | 638ms | sakha1370/OpenRay |
| `139.162.91.137:443` | vless | 643ms | sakha1370/OpenRay |
| `139.162.91.232:443` | vless | 651ms | sakha1370/OpenRay |
| `172.105.216.21:443` | vless | 660ms | sakha1370/OpenRay |
| `172.237.14.205:443` | vless | 747ms | sakha1370/OpenRay |
| `139.162.20.241:443` | vless | 775ms | zhuhaiuk/free-nodes |
| `139.162.91.228:443` | vless | 780ms | jichangx/free-nodes |
| `saas.sin.fan:443` | vless | 921ms | 10Dream/sub-mod |
| `185.134.203.106:443` | vless | 1035ms | st0rer/proxy-sub |
| `212.115.103.143:443` | vless | 1078ms | Mehinator/Derafsh |
| `88.216.130.144:8450` | vless | 1098ms | rekt0ro/ProxyRift |
| `172.233.139.98:443` | vless | 1123ms | sakha1370/OpenRay |
| `172.235.50.209:443` | vless | 1130ms | sakha1370/OpenRay |
| `56.10.84.169:443` | vless | 1163ms | hello-world-1989/cn-news |
| `172.235.40.143:443` | vless | 1174ms | sakha1370/OpenRay |
| `176.57.215.54:37508` | vless | 1278ms | rekt0ro/ProxyRift |
| `187.55.160.241:443` | vless | 1293ms | whoahaow/rjsxrd |
| `187.55.160.23:443` | vless | 1307ms | whoahaow/rjsxrd |
| `31.58.212.76:8443` | vless | 1320ms | zhuhaiuk/free-nodes |
| `221.133.21.135:8444` | vless | 1321ms | JHC000abc/ProxyParseForSing-box |
| `172.235.51.71:443` | vless | 1330ms | sakha1370/OpenRay |
| `31b300t.nl18.h1clayd.click:443` | vless | 1342ms | rekt0ro/ProxyRift |
| `188.225.44.208:443` | vless | 1361ms | rekt0ro/ProxyRift |
| `187.55.160.23:8443` | vless | 1366ms | rekt0ro/ProxyRift |
| `vps3.nemnogogo.com:443` | vless | 1389ms | zhuhaiuk/free-nodes |
| … | 共 77 个 | | |

## 2026-11-29 22:46

- 预筛：TCP 连通 15332/15633 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 27/2512 = 1.1%（2026-11-28）→ 目标 30 个约需 2791，取 2500；xray 上次 50/1017 = 4.9%（2026-11-28）→ 目标 30 个约需 610，取 1000；clash 上次 33/1017 = 3.2%（2026-11-28）→ 目标 30 个约需 925，取 1000；singbox 上次 84/1015 = 8.3%（2026-11-28）→ 目标 30 个约需 362，取 1000
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：36.2 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2509 | 32 | 1.3% | 32 | 25 | 2420 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1013 | 85 | 8.7% | 2 | 30 | 896 | 截断（上限 1000） | `nodes/available_xray.txt` |
| clash | 1014 | 36 | 3.6% | 0 | 11 | 967 | 截断（上限 1000） | `nodes/available_clash.yaml` |
| singbox | 1021 | 72 | 7.3% | 0 | 30 | 919 | 截断（上限 1000） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 32 | 2452 | 1% |
| v2ray | github | 15 | 32 | 47% |
| v2ray | x | 19 | 32 | 59% |
| v2ray | cloudflare | 22 | 32 | 69% |
| v2ray | youtube | 17 | 32 | 53% |
| xray | primary | 85 | 981 | 9% |
| xray | github | 64 | 85 | 75% |
| xray | x | 66 | 85 | 78% |
| xray | cloudflare | 75 | 85 | 88% |
| xray | youtube | 65 | 85 | 76% |
| clash | primary | 36 | 1003 | 4% |
| clash | github | 25 | 36 | 69% |
| clash | x | 26 | 36 | 72% |
| clash | cloudflare | 27 | 36 | 75% |
| clash | youtube | 27 | 36 | 75% |
| singbox | primary | 72 | 991 | 7% |
| singbox | github | 54 | 72 | 75% |
| singbox | x | 58 | 72 | 81% |
| singbox | cloudflare | 66 | 72 | 92% |
| singbox | youtube | 56 | 72 | 78% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 20 | 11 | 2.41 | 3.5 |
| xray | 20 | 18 | 3.55 | 13.15 |
| clash | 20 | 14 | 0.65 | 8.34 |
| singbox | 20 | 20 | 12.1 | 14.06 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1710 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 709 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 32 |
| v2ray | 配置被内核拒绝（参数不符） | 25 |
| v2ray | 连接被重置 | 1 |
| xray | 连接超时 | 540 |
| xray | TLS 握手失败（证书/协议不匹配） | 259 |
| xray | 网络层失败 | 90 |
| xray | 配置被内核拒绝（参数不符） | 30 |
| xray | 连接被重置 | 7 |
| xray | 该内核不支持（协议/传输/加密/插件） | 2 |
| clash | 连接超时 | 620 |
| clash | 网络层失败 | 178 |
| clash | TLS 握手失败（证书/协议不匹配） | 169 |
| clash | 配置被内核拒绝（参数不符） | 11 |
| singbox | 连接被重置 | 660 |
| singbox | TLS 握手失败（证书/协议不匹配） | 253 |
| singbox | 配置被内核拒绝（参数不符） | 30 |
| singbox | 认证失败（口令/UUID 不符） | 6 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 238 | 22 | 10 | `pool/pool_v2ray.txt` |
| xray | 617 | 60 | 25 | `pool/pool_xray.txt` |
| clash | 378 | 25 | 11 | `pool/pool_clash.yaml` |
| singbox | 399 | 20 | 52 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| hello-world-1989/cn-news | 14 | 11 | 79% | 1185ms | 77.9 |
| zhuhaiuk/free-nodes | 20 | 15 | 75% | 1872ms | 71.3 |
| st0rer/proxy-sub | 32 | 7 | 22% | 2345ms | 31.2 |
| JHC000abc/ProxyParseForSing-box | 120 | 24 | 20% | 2030ms | 31.8 |
| HamoonSoleimani/Pr0xySh4rk | 18 | 3 | 17% | 1902ms | 30.3 |
| rekt0ro/ProxyRift | 400 | 66 | 16% | 1945ms | 29.9 |
| ZendanTeam/SS44-sub | 20 | 3 | 15% | 802ms | 35.7 |
| lucas8864/freesub | 44 | 6 | 14% | 1932ms | 28.0 |
| FLAT447/v2ray-lists | 61 | 7 | 11% | 2281ms | 24.3 |
| Mehinator/Derafsh | 88 | 10 | 11% | 1919ms | 26.4 |
| 0xRadikal/Free-v2ray-Configs | 189 | 21 | 11% | 1967ms | 26.0 |
| jichangx/free-nodes | 216 | 18 | 8% | 1953ms | 24.1 |
| whoahaow/rjsxrd | 24 | 2 | 8% | 2712ms | 19.6 |
| sakha1370/OpenRay | 569 | 26 | 5% | 1412ms | 24.7 |
| rtwo2/FastNodes | 934 | 5 | 1% | 1658ms | 20.4 |
| aviamastersgh/vpn-free-russia | 861 | 1 | 0% | 1439ms | 21.4 |
| VoroninaYanina/free-nodes | 27 | 0 | 0% | -ms | 0.0 |
| yy1588133/proxy-pool | 153 | 0 | 0% | -ms | 0.0 |
| asgharkapk/Sub-Config-Extractor | 932 | 0 | 0% | -ms | 0.0 |
| igareck/vpn-configs-for-russia | 150 | 0 | 0% | -ms | 0.0 |
| MohammadBahemmat/V2ray-Collector | 47 | 0 | 0% | -ms | 0.0 |
| kasesm/Free-Config | 119 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 335 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 169 | 0 | 0% | -ms | 0.0 |
| YawStar/Proxy-Hunter | 7 | 0 | 0% | -ms | 0.0 |
| … | 共 29 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（32 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `178.17.58.55:443` | hysteria2 | 1146ms | rtwo2/FastNodes |
| `176.114.83.130:443` | vless | 1323ms | rekt0ro/ProxyRift |
| `54.255.202.56:8443` | ss | 1431ms | hello-world-1989/cn-news |
| `194.26.229.207:4100` | vless | 1439ms | aviamastersgh/vpn-free-russia |
| `3.35.19.113:8443` | ss | 1555ms | hello-world-1989/cn-news |
| `201.34.129.176:443` | vless | 1625ms | rekt0ro/ProxyRift |
| `109.71.247.196:8443` | vless | 1665ms | rekt0ro/ProxyRift |
| `m.cnmjin.net:16622` | vmess | 1672ms | rtwo2/FastNodes |
| `194.26.229.207:2200` | vless | 1692ms | sakha1370/OpenRay |
| `176.114.83.142:443` | vless | 1744ms | st0rer/proxy-sub |
| `204.174.100.19:1052` | ss | 1811ms | rekt0ro/ProxyRift |
| `136.234.179.41:443` | vless | 1896ms | rekt0ro/ProxyRift |
| `leviko-ru0640.shopingggg.ir:443` | vless | 1945ms | zhuhaiuk/free-nodes |
| `136.148.83.71:443` | vless | 1970ms | JHC000abc/ProxyParseForSing-box |
| `201.51.12.98:443` | vless | 1986ms | zhuhaiuk/free-nodes |
| `201.34.129.176:8443` | vless | 2025ms | whoahaow/rjsxrd |
| `204.174.100.19:1032` | ss | 2140ms | 0xRadikal/Free-v2ray-Configs |
| `201.24.116.192:443` | vless | 2208ms | zhuhaiuk/free-nodes |
| `129.101.107.158:443` | hysteria2 | 2256ms | HamoonSoleimani/Pr0xySh4rk |
| `88.216.66.7:8443` | vless | 2288ms | sakha1370/OpenRay |
| `194.156.117.6:443` | vless | 2292ms | rekt0ro/ProxyRift |
| `timewhite655.thebestqas.am:443` | hysteria2 | 2306ms | st0rer/proxy-sub |
| `154.194.0.7:8443` | vless | 2344ms | sakha1370/OpenRay |
| `136.234.179.41:8443` | vless | 2415ms | rekt0ro/ProxyRift |
| `85.117.240.253:25043` | hysteria2 | 2474ms | FLAT447/v2ray-lists |
| `104.21.33.176:8443` | vless | 2809ms | rekt0ro/ProxyRift |
| `188.42.89.7:8443` | vless | 3302ms | sakha1370/OpenRay |
| `vps3.nemnogogo.com:443` | vless | 3350ms | zhuhaiuk/free-nodes |
| `62.72.166.7:8443` | vless | 3399ms | whoahaow/rjsxrd |
| `190.93.245.7:8443` | vless | 3411ms | sakha1370/OpenRay |
| `188.42.145.7:8443` | vless | 3897ms | 0xRadikal/Free-v2ray-Configs |
| `136.148.83.70:443` | vless | 3909ms | JHC000abc/ProxyParseForSing-box |

#### xray（85 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `103.204.174.80:443` | vless | 594ms | Mehinator/Derafsh |
| `151.241.128.146:4430` | vless | 799ms | rekt0ro/ProxyRift |
| `200.96.108.89:443` | vless | 886ms | 0xRadikal/Free-v2ray-Configs |
| `3.35.19.113:8443` | ss | 995ms | hello-world-1989/cn-news |
| `54.255.202.56:8443` | ss | 1054ms | hello-world-1989/cn-news |
| `45.67.215.204:443` | vless | 1121ms | rekt0ro/ProxyRift |
| `200.96.108.108:443` | vless | 1122ms | rekt0ro/ProxyRift |
| `103.24.207.130:9443` | vless | 1155ms | FLAT447/v2ray-lists |
| `185.141.34.94:443` | vless | 1158ms | rekt0ro/ProxyRift |
| `153.52.87.7:8443` | vless | 1197ms | rekt0ro/ProxyRift |
| `176.114.83.130:443` | vless | 1219ms | rekt0ro/ProxyRift |
| `5.175.138.181:6789` | vless | 1222ms | 0xRadikal/Free-v2ray-Configs |
| `31.58.212.76:8443` | vless | 1222ms | rekt0ro/ProxyRift |
| `217.60.14.70:6789` | vless | 1248ms | rekt0ro/ProxyRift |
| `85.10.147.85:443` | vless | 1251ms | rekt0ro/ProxyRift |
| `186.246.8.13:443` | vless | 1347ms | 0xRadikal/Free-v2ray-Configs |
| `v2ray.x0netbot.net:443` | vless | 1359ms | Mehinator/Derafsh |
| `54.255.202.56:443` | vless | 1370ms | hello-world-1989/cn-news |
| `67.159.18.8:8443` | vless | 1389ms | 0xRadikal/Free-v2ray-Configs |
| `193.124.66.208:443` | vless | 1418ms | JHC000abc/ProxyParseForSing-box |
| `31.77.9.90:443` | vless | 1432ms | rekt0ro/ProxyRift |
| `2.26.251.236:443` | vless | 1460ms | 0xRadikal/Free-v2ray-Configs |
| `201.51.12.98:443` | vless | 1485ms | zhuhaiuk/free-nodes |
| `45.15.184.222:8443` | vless | 1490ms | FLAT447/v2ray-lists |
| `185.141.34.116:443` | vless | 1512ms | rekt0ro/ProxyRift |
| `136.148.83.71:443` | vless | 1529ms | JHC000abc/ProxyParseForSing-box |
| `136.234.44.18:443` | vless | 1553ms | rekt0ro/ProxyRift |
| `201.24.116.192:443` | vless | 1572ms | zhuhaiuk/free-nodes |
| `138.16.180.250:443` | vless | 1626ms | 0xRadikal/Free-v2ray-Configs |
| `static.lormit.digital:443` | vless | 1685ms | 0xRadikal/Free-v2ray-Configs |
| `wryly-messiest.video-streams.org:443` | vless | 1691ms | Mehinator/Derafsh |
| `72.56.238.135:443` | vless | 1695ms | lucas8864/freesub |
| `136.148.83.70:443` | vless | 1702ms | JHC000abc/ProxyParseForSing-box |
| `136.148.85.91:8443` | vless | 1726ms | rekt0ro/ProxyRift |
| `static.lantri.buzz:443` | vless | 1726ms | rekt0ro/ProxyRift |
| `109.71.247.196:8443` | vless | 1733ms | rekt0ro/ProxyRift |
| `201.34.129.176:443` | vless | 1757ms | rekt0ro/ProxyRift |
| `83.141.92.168:443` | vless | 1766ms | 0xRadikal/Free-v2ray-Configs |
| `178.236.254.81:8443` | vless | 1770ms | rekt0ro/ProxyRift |
| `38.60.241.206:8443` | vless | 1775ms | rekt0ro/ProxyRift |
| … | 共 85 个 | | |

#### clash（36 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `54.255.202.56:8443` | ss | 553ms | hello-world-1989/cn-news |
| `103.204.174.80:443` | vless | 640ms | Mehinator/Derafsh |
| `178.17.58.55:443` | hysteria2 | 917ms | rtwo2/FastNodes |
| `3.35.19.113:8443` | ss | 1190ms | hello-world-1989/cn-news |
| `54.255.202.56:443` | vless | 1278ms | hello-world-1989/cn-news |
| `free.fugui.lol:54075` | vless | 1291ms | 0xRadikal/Free-v2ray-Configs |
| `47.254.170.95:443` | ss | 1304ms | jichangx/free-nodes |
| `194.26.229.207:4100` | vless | 1387ms | rekt0ro/ProxyRift |
| `elsa.netvia.ir:2053` | vless | 1398ms | rekt0ro/ProxyRift |
| `129.101.107.158:443` | hysteria2 | 1424ms | HamoonSoleimani/Pr0xySh4rk |
| `194.26.229.207:2200` | vless | 1453ms | ZendanTeam/SS44-sub |
| `186.246.8.13:443` | vless | 1480ms | 0xRadikal/Free-v2ray-Configs |
| `194.156.117.6:443` | vless | 1570ms | rekt0ro/ProxyRift |
| `b005aet.us13.h1clayd.click:443` | vless | 1619ms | rekt0ro/ProxyRift |
| `72.56.38.83:443` | vless | 1634ms | rekt0ro/ProxyRift |
| `woodgrain.filnex.baby:443` | vless | 1638ms | JHC000abc/ProxyParseForSing-box |
| `free.fugui.lol:47396` | vless | 1717ms | jichangx/free-nodes |
| `81.200.158.26:443` | vless | 1765ms | JHC000abc/ProxyParseForSing-box |
| `196.240.125.245:8443` | vless | 1771ms | rekt0ro/ProxyRift |
| `foliose.merlano.monster:443` | vless | 1797ms | 0xRadikal/Free-v2ray-Configs |
| `leviko-ru0640.shopingggg.ir:443` | vless | 1867ms | zhuhaiuk/free-nodes |
| `72.56.1.44:443` | vless | 1869ms | JHC000abc/ProxyParseForSing-box |
| `176.114.83.130:443` | vless | 1892ms | rekt0ro/ProxyRift |
| `bookend.filnex.baby:443` | vless | 1911ms | JHC000abc/ProxyParseForSing-box |
| `free.fugui.lol:19482` | vless | 1987ms | jichangx/free-nodes |
| `31.58.212.76:8443` | vless | 1993ms | rekt0ro/ProxyRift |
| `harbor.gerqix.online:443` | vless | 2031ms | 0xRadikal/Free-v2ray-Configs |
| `196.198.111.189:8443` | vless | 2059ms | rekt0ro/ProxyRift |
| `136.148.83.70:443` | vless | 2235ms | JHC000abc/ProxyParseForSing-box |
| `83.141.73.90:443` | vless | 2272ms | jichangx/free-nodes |
| `timewhite655.thebestqas.am:443` | hysteria2 | 2525ms | st0rer/proxy-sub |
| `v2ray.x0netbot.net:20302` | vless | 2558ms | Mehinator/Derafsh |
| `one.alpheratzz.org:8443` | vless | 2789ms | rekt0ro/ProxyRift |
| `79.182.39.135:443` | vless | 2951ms | rekt0ro/ProxyRift |
| `165.231.157.162:8443` | vless | 3002ms | rekt0ro/ProxyRift |
| `196.199.122.2:443` | vless | 4918ms | jichangx/free-nodes |

#### singbox（72 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `172.105.197.24:443` | vless | 469ms | ZendanTeam/SS44-sub |
| `139.162.20.241:443` | vless | 484ms | sakha1370/OpenRay |
| `172.104.186.185:443` | vless | 485ms | ZendanTeam/SS44-sub |
| `139.162.91.228:443` | vless | 514ms | jichangx/free-nodes |
| `139.162.91.247:443` | vless | 541ms | sakha1370/OpenRay |
| `172.105.216.21:443` | vless | 546ms | sakha1370/OpenRay |
| `172.105.203.15:443` | vless | 563ms | sakha1370/OpenRay |
| `172.104.105.212:443` | vless | 564ms | sakha1370/OpenRay |
| `172.237.14.142:443` | vless | 581ms | lucas8864/freesub |
| `139.162.91.232:443` | vless | 587ms | sakha1370/OpenRay |
| `221.133.21.135:8444` | vless | 617ms | JHC000abc/ProxyParseForSing-box |
| `139.162.91.200:443` | vless | 628ms | sakha1370/OpenRay |
| `172.238.18.103:443` | vless | 634ms | sakha1370/OpenRay |
| `139.162.91.182:443` | vless | 648ms | sakha1370/OpenRay |
| `172.104.48.162:443` | vless | 657ms | jichangx/free-nodes |
| `139.162.101.74:443` | vless | 657ms | sakha1370/OpenRay |
| `172.105.212.91:443` | vless | 671ms | sakha1370/OpenRay |
| `172.104.186.205:443` | vless | 686ms | sakha1370/OpenRay |
| `172.237.14.205:443` | vless | 694ms | jichangx/free-nodes |
| `172.237.27.143:443` | vless | 694ms | jichangx/free-nodes |
| `139.162.91.224:443` | vless | 724ms | zhuhaiuk/free-nodes |
| `172.104.86.181:443` | vless | 733ms | zhuhaiuk/free-nodes |
| `139.162.91.137:443` | vless | 756ms | sakha1370/OpenRay |
| `54.255.202.56:8443` | ss | 866ms | hello-world-1989/cn-news |
| `172.104.48.194:443` | vless | 998ms | jichangx/free-nodes |
| `178.17.58.55:443` | hysteria2 | 1026ms | rtwo2/FastNodes |
| `172.233.139.98:443` | vless | 1095ms | sakha1370/OpenRay |
| `172.235.32.253:443` | vless | 1201ms | jichangx/free-nodes |
| `176.114.83.142:443` | vless | 1283ms | st0rer/proxy-sub |
| `201.34.129.176:443` | vless | 1288ms | rekt0ro/ProxyRift |
| `130.94.95.126:443` | vless | 1292ms | JHC000abc/ProxyParseForSing-box |
| `54.255.202.56:443` | vless | 1316ms | hello-world-1989/cn-news |
| `201.24.116.192:443` | vless | 1368ms | zhuhaiuk/free-nodes |
| `free.fugui.lol:19482` | vless | 1416ms | jichangx/free-nodes |
| `3.35.19.113:8443` | ss | 1426ms | hello-world-1989/cn-news |
| `176.114.83.130:443` | vless | 1426ms | rekt0ro/ProxyRift |
| `172.233.129.172:443` | vless | 1457ms | sakha1370/OpenRay |
| `leviko-ru0640.shopingggg.ir:443` | vless | 1489ms | zhuhaiuk/free-nodes |
| `172.233.139.212:443` | vless | 1506ms | sakha1370/OpenRay |
| `109.71.247.196:8443` | vless | 1517ms | rekt0ro/ProxyRift |
| … | 共 72 个 | | |

## 2026-11-28 22:48

- 预筛：TCP 连通 10971/11294 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 16/2226 = 0.7%（2026-11-28）→ 目标 30 个约需 4174，取 2500；xray 上次 95/1016 = 9.4%（2026-11-28）→ 目标 30 个约需 321，取 1000；clash 上次 57/1406 = 4.1%（2026-11-28）→ 目标 30 个约需 740，取 1000；singbox 上次 85/1007 = 8.4%（2026-11-28）→ 目标 30 个约需 355，取 1000
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：41.2 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2512 | 27 | 1.1% | 37 | 27 | 2421 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1017 | 50 | 5.1% | 1 | 33 | 933 | 截断（上限 1000） | `nodes/available_xray.txt` |
| clash | 1017 | 33 | 3.3% | 0 | 21 | 963 | 截断（上限 1000） | `nodes/available_clash.yaml` |
| singbox | 1015 | 84 | 8.8% | 0 | 56 | 875 | 截断（上限 1000） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 27 | 2447 | 1% |
| v2ray | github | 11 | 27 | 41% |
| v2ray | x | 18 | 27 | 67% |
| v2ray | cloudflare | 20 | 27 | 74% |
| v2ray | youtube | 20 | 27 | 74% |
| xray | primary | 50 | 951 | 5% |
| xray | github | 30 | 50 | 60% |
| xray | x | 38 | 50 | 76% |
| xray | cloudflare | 40 | 50 | 80% |
| xray | youtube | 35 | 50 | 70% |
| clash | primary | 33 | 991 | 3% |
| clash | github | 22 | 33 | 67% |
| clash | x | 26 | 33 | 79% |
| clash | cloudflare | 25 | 33 | 76% |
| clash | youtube | 25 | 33 | 76% |
| singbox | primary | 84 | 957 | 9% |
| singbox | github | 67 | 84 | 80% |
| singbox | x | 74 | 84 | 88% |
| singbox | cloudflare | 75 | 84 | 89% |
| singbox | youtube | 72 | 84 | 86% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 18 | 15 | 1.12 | 4.59 |
| xray | 20 | 19 | 1.77 | 11.53 |
| clash | 20 | 19 | 3.36 | 6.0 |
| singbox | 20 | 20 | 11.88 | 12.86 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1732 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 687 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 37 |
| v2ray | 配置被内核拒绝（参数不符） | 27 |
| v2ray | 连接被重置 | 1 |
| v2ray | 内核启动失败或超时 | 1 |
| xray | 连接超时 | 551 |
| xray | TLS 握手失败（证书/协议不匹配） | 218 |
| xray | 网络层失败 | 125 |
| xray | 配置被内核拒绝（参数不符） | 33 |
| xray | 内核启动失败或超时 | 32 |
| xray | 连接被重置 | 7 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 474 |
| clash | 网络层失败 | 312 |
| clash | TLS 握手失败（证书/协议不匹配） | 171 |
| clash | 配置被内核拒绝（参数不符） | 21 |
| clash | 内核启动失败或超时 | 5 |
| clash | 连接被重置 | 1 |
| singbox | 连接被重置 | 632 |
| singbox | TLS 握手失败（证书/协议不匹配） | 237 |
| singbox | 配置被内核拒绝（参数不符） | 56 |
| singbox | 认证失败（口令/UUID 不符） | 4 |
| singbox | 内核启动失败或超时 | 2 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 222 | 14 | 13 | `pool/pool_v2ray.txt` |
| xray | 562 | 30 | 20 | `pool/pool_xray.txt` |
| clash | 363 | 26 | 7 | `pool/pool_clash.yaml` |
| singbox | 383 | 26 | 58 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| hello-world-1989/cn-news | 14 | 12 | 86% | 914ms | 84.5 |
| st0rer/proxy-sub | 23 | 12 | 52% | 2385ms | 52.2 |
| zhuhaiuk/free-nodes | 32 | 10 | 31% | 2272ms | 38.2 |
| ZendanTeam/SS44-sub | 4 | 1 | 25% | 555ms | 44.2 |
| JHC000abc/ProxyParseForSing-box | 30 | 6 | 20% | 2098ms | 31.4 |
| HamoonSoleimani/Pr0xySh4rk | 11 | 2 | 18% | 1882ms | 31.4 |
| rekt0ro/ProxyRift | 389 | 55 | 14% | 2076ms | 27.4 |
| Mehinator/Derafsh | 36 | 5 | 14% | 1393ms | 31.4 |
| lucas8864/freesub | 223 | 29 | 13% | 1591ms | 29.6 |
| 0xRadikal/Free-v2ray-Configs | 84 | 10 | 12% | 2720ms | 22.0 |
| FLAT447/v2ray-lists | 40 | 4 | 10% | 1545ms | 27.7 |
| jichangx/free-nodes | 172 | 15 | 9% | 2253ms | 22.6 |
| whoahaow/rjsxrd | 36 | 2 | 6% | 2068ms | 21.5 |
| sakha1370/OpenRay | 483 | 11 | 2% | 915ms | 26.1 |
| Barabama/FreeNodes | 624 | 13 | 2% | 2293ms | 17.7 |
| igareck/vpn-configs-for-russia | 80 | 1 | 1% | 2509ms | 15.8 |
| kasesm/Free-Config | 263 | 2 | 1% | 1077ms | 24.1 |
| rtwo2/FastNodes | 827 | 3 | 0% | 1632ms | 20.5 |
| aviamastersgh/vpn-free-russia | 566 | 1 | 0% | 1930ms | 18.5 |
| WhiteDNS/WhiteVPN | 20 | 0 | 0% | -ms | 0.0 |
| yy1588133/proxy-pool | 93 | 0 | 0% | -ms | 0.0 |
| asgharkapk/Sub-Config-Extractor | 754 | 0 | 0% | -ms | 0.0 |
| crashgfw/free-airport-nodes | 27 | 0 | 0% | -ms | 0.0 |
| MohammadBahemmat/V2ray-Collector | 39 | 0 | 0% | -ms | 0.0 |
| Andrejewild/vless-free-keys-russia | 25 | 0 | 0% | -ms | 0.0 |
| … | 共 30 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（27 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.176.174:8443` | ss | 837ms | hello-world-1989/cn-news |
| `178.17.58.55:443` | hysteria2 | 1020ms | rtwo2/FastNodes |
| `47.131.229.91:8443` | ss | 1055ms | hello-world-1989/cn-news |
| `109.94.164.74:2070` | vmess | 1164ms | rekt0ro/ProxyRift |
| `176.114.83.133:443` | vless | 1476ms | rekt0ro/ProxyRift |
| `194.26.229.207:2200` | vless | 1482ms | sakha1370/OpenRay |
| `136.148.83.71:443` | vless | 1598ms | st0rer/proxy-sub |
| `143.20.71.68:28014` | ss | 1650ms | 0xRadikal/Free-v2ray-Configs |
| `129.101.107.158:443` | hysteria2 | 1670ms | FLAT447/v2ray-lists |
| `89.37.192.54:443` | hysteria2 | 1776ms | rekt0ro/ProxyRift |
| `146.75.59.186:443` | trojan | 1786ms | HamoonSoleimani/Pr0xySh4rk |
| `waic.pro.main.sys-metric-report.com:28014` | ss | 1811ms | Barabama/FreeNodes |
| `201.51.12.98:443` | vless | 1814ms | lucas8864/freesub |
| `194.26.229.207:4100` | vless | 1930ms | aviamastersgh/vpn-free-russia |
| `wryly-messiest.video-streams.org:443` | vless | 2111ms | Mehinator/Derafsh |
| `94.249.225.65:443` | hysteria2 | 2177ms | rekt0ro/ProxyRift |
| `178.177.17.206:8446` | vless | 2255ms | rekt0ro/ProxyRift |
| `m.cnmjin.net:16622` | vmess | 2326ms | rtwo2/FastNodes |
| `vps3.nemnogogo.com:443` | vless | 2396ms | st0rer/proxy-sub |
| `ipfast.kingmna.com:443` | trojan | 2427ms | zhuhaiuk/free-nodes |
| `201.24.116.192:443` | vless | 2643ms | zhuhaiuk/free-nodes |
| `timeweb-5hmq5ehr3ievlnabv8l2.concept7.ru:443` | hysteria2 | 2738ms | rekt0ro/ProxyRift |
| `sandstone.gerqix.online:443` | vless | 2836ms | rekt0ro/ProxyRift |
| `136.148.83.70:443` | vless | 2941ms | st0rer/proxy-sub |
| `pebble.gerqix.online:443` | vless | 2971ms | rekt0ro/ProxyRift |
| `ns2.irts.lol:443` | vless | 3019ms | jichangx/free-nodes |
| `ir.wbzo.ir:2080` | vmess | 3206ms | jichangx/free-nodes |

#### xray（50 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.176.174:8443` | ss | 364ms | hello-world-1989/cn-news |
| `47.131.229.91:8443` | ss | 640ms | hello-world-1989/cn-news |
| `47.131.229.91:443` | vless | 914ms | hello-world-1989/cn-news |
| `free.fugui.lol:54075` | vless | 921ms | kasesm/Free-Config |
| `18.193.102.118:443` | ss | 937ms | Mehinator/Derafsh |
| `48.102.202.183:443` | vless | 1066ms | rekt0ro/ProxyRift |
| `13.125.176.174:443` | vless | 1118ms | hello-world-1989/cn-news |
| `82.202.182.32:5269` | vless | 1353ms | rekt0ro/ProxyRift |
| `201.34.142.108:443` | vless | 1466ms | Barabama/FreeNodes |
| `143.20.71.68:28014` | ss | 1471ms | 0xRadikal/Free-v2ray-Configs |
| `135.126.12.14:8443` | vless | 1471ms | rekt0ro/ProxyRift |
| `5.181.156.92:8443` | vless | 1534ms | rekt0ro/ProxyRift |
| `m.cnmjin.net:16622` | vmess | 1551ms | rtwo2/FastNodes |
| `201.51.12.98:443` | vless | 1662ms | lucas8864/freesub |
| `196.198.111.166:8443` | vless | 1671ms | JHC000abc/ProxyParseForSing-box |
| `72.56.245.146:8881` | vless | 1679ms | rekt0ro/ProxyRift |
| `static.amberlo.pro:443` | vless | 1698ms | FLAT447/v2ray-lists |
| `196.240.4.12:443` | vless | 1730ms | rekt0ro/ProxyRift |
| `72.56.238.135:443` | vless | 1765ms | lucas8864/freesub |
| `r.dhafhdtjdti.site:443` | vless | 1834ms | 0xRadikal/Free-v2ray-Configs |
| `api.ferrin.uk:443` | vless | 1866ms | Barabama/FreeNodes |
| `89.169.0.142:2082` | vless | 1897ms | rekt0ro/ProxyRift |
| `13.51.167.89:443` | vless | 1972ms | rekt0ro/ProxyRift |
| `83.141.92.168:443` | vless | 2010ms | Barabama/FreeNodes |
| `free.fugui.lol:47396` | vless | 2014ms | Barabama/FreeNodes |
| `static.lantri.buzz:443` | vless | 2064ms | rekt0ro/ProxyRift |
| `38.60.241.206:8443` | vless | 2078ms | rekt0ro/ProxyRift |
| `89.37.192.54:443` | hysteria2 | 2251ms | rekt0ro/ProxyRift |
| `free.fugui.lol:19482` | vless | 2476ms | Barabama/FreeNodes |
| `81.90.17.116:777` | vless | 2479ms | rekt0ro/ProxyRift |
| `193.124.66.172:443` | hysteria2 | 2499ms | rekt0ro/ProxyRift |
| `188.114.96.3:8443` | vmess | 2509ms | igareck/vpn-configs-for-russia |
| `timewhite655.thebestqas.am:443` | hysteria2 | 2535ms | st0rer/proxy-sub |
| `176.57.215.54:37508` | vless | 2553ms | rekt0ro/ProxyRift |
| `178.177.17.206:8446` | vless | 2570ms | rekt0ro/ProxyRift |
| `94.228.167.207:8443` | vless | 2571ms | rekt0ro/ProxyRift |
| `77.83.246.186:8443` | vless | 2590ms | rekt0ro/ProxyRift |
| `196.240.125.12:8443` | vless | 2599ms | 0xRadikal/Free-v2ray-Configs |
| `151.241.128.146:4430` | vless | 2964ms | rekt0ro/ProxyRift |
| `xinnusvpn.duckdns.org:8443` | vless | 3008ms | jichangx/free-nodes |
| … | 共 50 个 | | |

#### clash（33 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `47.131.229.91:8443` | ss | 451ms | hello-world-1989/cn-news |
| `waic.pro.main.sys-metric-report.com:28014` | ss | 693ms | Barabama/FreeNodes |
| `47.131.229.91:443` | vless | 1054ms | hello-world-1989/cn-news |
| `221.133.21.135:8444` | vless | 1060ms | jichangx/free-nodes |
| `132.243.65.148:443` | vless | 1086ms | rekt0ro/ProxyRift |
| `89.37.192.54:443` | hysteria2 | 1236ms | rekt0ro/ProxyRift |
| `130.94.95.126:443` | vless | 1360ms | JHC000abc/ProxyParseForSing-box |
| `48.102.202.183:443` | vless | 1385ms | rekt0ro/ProxyRift |
| `129.101.107.158:443` | hysteria2 | 1467ms | FLAT447/v2ray-lists |
| `72.56.245.146:8881` | vless | 1547ms | rekt0ro/ProxyRift |
| `5.23.53.44:443` | vless | 1563ms | rekt0ro/ProxyRift |
| `82.202.182.32:5269` | vless | 1610ms | rekt0ro/ProxyRift |
| `136.148.83.71:443` | vless | 1682ms | st0rer/proxy-sub |
| `ipfast.kingmna.com:443` | trojan | 1772ms | zhuhaiuk/free-nodes |
| `186.246.8.13:443` | vless | 1800ms | rekt0ro/ProxyRift |
| `woodgrain.filnex.baby:443` | vless | 1876ms | JHC000abc/ProxyParseForSing-box |
| `pebble.gerqix.online:443` | vless | 1978ms | rekt0ro/ProxyRift |
| `201.51.12.98:443` | vless | 2003ms | lucas8864/freesub |
| `foliose.merlano.monster:443` | vless | 2021ms | rekt0ro/ProxyRift |
| `193.124.66.172:443` | hysteria2 | 2039ms | rekt0ro/ProxyRift |
| `201.51.2.188:443` | vless | 2059ms | rekt0ro/ProxyRift |
| `72.56.238.135:443` | vless | 2101ms | lucas8864/freesub |
| `136.148.83.70:443` | vless | 2291ms | st0rer/proxy-sub |
| `ns2.irts.lol:443` | vless | 2297ms | jichangx/free-nodes |
| `harbor.gerqix.online:443` | vless | 2380ms | rekt0ro/ProxyRift |
| `109.172.87.68:443` | vless | 2438ms | rekt0ro/ProxyRift |
| `176.114.83.133:443` | vless | 2531ms | rekt0ro/ProxyRift |
| `sienna.merlano.monster:443` | vless | 2570ms | JHC000abc/ProxyParseForSing-box |
| `196.245.52.187:443` | vless | 3194ms | jichangx/free-nodes |
| `13.141.36.63:443` | vless | 3453ms | Barabama/FreeNodes |
| `196.240.125.12:8443` | vless | 4062ms | 0xRadikal/Free-v2ray-Configs |
| `162.35.101.177:443` | vless | 4179ms | zhuhaiuk/free-nodes |
| `178.177.17.206:8446` | vless | 4617ms | rekt0ro/ProxyRift |

#### singbox（84 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `139.162.91.232:443` | vless | 462ms | sakha1370/OpenRay |
| `139.162.91.228:443` | vless | 533ms | jichangx/free-nodes |
| `172.237.27.143:443` | vless | 541ms | lucas8864/freesub |
| `172.104.186.185:443` | vless | 555ms | ZendanTeam/SS44-sub |
| `172.237.14.205:443` | vless | 556ms | lucas8864/freesub |
| `139.162.101.74:443` | vless | 563ms | zhuhaiuk/free-nodes |
| `172.105.197.24:443` | vless | 580ms | jichangx/free-nodes |
| `172.105.203.15:443` | vless | 620ms | lucas8864/freesub |
| `172.105.212.91:443` | vless | 634ms | sakha1370/OpenRay |
| `172.104.105.212:443` | vless | 667ms | sakha1370/OpenRay |
| `139.162.91.247:443` | vless | 675ms | zhuhaiuk/free-nodes |
| `139.162.91.224:443` | vless | 676ms | zhuhaiuk/free-nodes |
| `47.131.229.91:8443` | ss | 680ms | hello-world-1989/cn-news |
| `139.162.91.182:443` | vless | 683ms | lucas8864/freesub |
| `172.104.86.181:443` | vless | 685ms | lucas8864/freesub |
| `172.237.14.142:443` | vless | 689ms | lucas8864/freesub |
| `139.162.91.137:443` | vless | 693ms | sakha1370/OpenRay |
| `172.105.216.21:443` | vless | 697ms | sakha1370/OpenRay |
| `139.162.91.200:443` | vless | 770ms | sakha1370/OpenRay |
| `172.104.48.194:443` | vless | 772ms | sakha1370/OpenRay |
| `139.162.20.241:443` | vless | 807ms | lucas8864/freesub |
| `143.20.71.68:28014` | ss | 944ms | 0xRadikal/Free-v2ray-Configs |
| `172.104.48.162:443` | vless | 981ms | jichangx/free-nodes |
| `172.104.186.205:443` | vless | 987ms | sakha1370/OpenRay |
| `18.193.102.118:443` | ss | 991ms | Mehinator/Derafsh |
| `47.131.229.91:443` | vless | 996ms | hello-world-1989/cn-news |
| `fdn8.gmax12.ir:8080` | vless | 1021ms | Mehinator/Derafsh |
| `221.133.21.135:8444` | vless | 1077ms | jichangx/free-nodes |
| `13.125.176.174:8443` | ss | 1154ms | hello-world-1989/cn-news |
| `172.238.18.103:443` | vless | 1175ms | lucas8864/freesub |
| `149.28.152.20:443` | vless | 1183ms | lucas8864/freesub |
| `free.fugui.lol:54075` | vless | 1233ms | kasesm/Free-Config |
| `139.180.221.53:443` | vless | 1245ms | lucas8864/freesub |
| `82.202.182.32:5269` | vless | 1250ms | rekt0ro/ProxyRift |
| `72.56.245.146:8881` | vless | 1325ms | rekt0ro/ProxyRift |
| `139.180.215.25:443` | vless | 1327ms | lucas8864/freesub |
| `172.236.231.45:443` | vless | 1335ms | lucas8864/freesub |
| `129.101.107.158:443` | hysteria2 | 1345ms | FLAT447/v2ray-lists |
| `132.243.65.148:443` | vless | 1387ms | rekt0ro/ProxyRift |
| `201.51.12.98:443` | vless | 1407ms | lucas8864/freesub |
| … | 共 84 个 | | |

## 2026-11-26 23:03

- 预筛：TCP 连通 7970/8136 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 16/2513 = 0.6%（2026-11-25）→ 目标 30 个约需 4712，取 2500；xray 上次 26/2156 = 1.2%（2026-11-25）→ 目标 30 个约需 2488，取 2488；clash 上次 12/2503 = 0.5%（2026-11-25）→ 目标 30 个约需 6258，取 2500；singbox 上次 59/2503 = 2.4%（2026-11-25）→ 目标 30 个约需 1273，取 1273
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：52.7 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2510 | 34 | 1.4% | 17 | 23 | 2436 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2496 | 90 | 3.7% | 3 | 46 | 2357 | 截断（上限 2488） | `nodes/available_xray.txt` |
| clash | 2511 | 54 | 2.2% | 0 | 3 | 2454 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 1294 | 97 | 7.6% | 0 | 16 | 1181 | 截断（上限 1273） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 34 | 2470 | 1% |
| v2ray | github | 18 | 34 | 53% |
| v2ray | x | 19 | 34 | 56% |
| v2ray | cloudflare | 29 | 34 | 85% |
| v2ray | youtube | 26 | 34 | 76% |
| xray | primary | 90 | 2402 | 4% |
| xray | github | 58 | 90 | 64% |
| xray | x | 68 | 90 | 76% |
| xray | cloudflare | 79 | 90 | 88% |
| xray | youtube | 70 | 90 | 78% |
| clash | primary | 54 | 2508 | 2% |
| clash | github | 24 | 54 | 44% |
| clash | x | 40 | 54 | 74% |
| clash | cloudflare | 44 | 54 | 81% |
| clash | youtube | 40 | 54 | 74% |
| singbox | primary | 97 | 1278 | 8% |
| singbox | github | 67 | 97 | 69% |
| singbox | x | 76 | 97 | 78% |
| singbox | cloudflare | 81 | 97 | 84% |
| singbox | youtube | 80 | 97 | 82% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 14 | 13 | 0.38 | 1.98 |
| xray | 18 | 16 | 0.73 | 6.43 |
| clash | 20 | 17 | 2.65 | 5.24 |
| singbox | 20 | 20 | 11.41 | 13.67 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1755 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 679 |
| v2ray | 配置被内核拒绝（参数不符） | 23 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 17 |
| v2ray | 连接被重置 | 2 |
| xray | 连接超时 | 1310 |
| xray | TLS 握手失败（证书/协议不匹配） | 773 |
| xray | 网络层失败 | 215 |
| xray | 内核启动失败或超时 | 47 |
| xray | 配置被内核拒绝（参数不符） | 46 |
| xray | 连接被重置 | 12 |
| xray | 该内核不支持（协议/传输/加密/插件） | 3 |
| clash | 连接超时 | 1869 |
| clash | TLS 握手失败（证书/协议不匹配） | 460 |
| clash | 网络层失败 | 125 |
| clash | 配置被内核拒绝（参数不符） | 3 |
| singbox | 连接被重置 | 882 |
| singbox | TLS 握手失败（证书/协议不匹配） | 294 |
| singbox | 配置被内核拒绝（参数不符） | 16 |
| singbox | 认证失败（口令/UUID 不符） | 5 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 209 | 16 | 18 | `pool/pool_v2ray.txt` |
| xray | 519 | 64 | 26 | `pool/pool_xray.txt` |
| clash | 325 | 38 | 16 | `pool/pool_clash.yaml` |
| singbox | 348 | 37 | 60 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| WhiteDNS/WhiteVPN | 2 | 2 | 100% | 1196ms | 92.8 |
| rtwo2/FastNodes | 5 | 3 | 60% | 1575ms | 62.5 |
| hello-world-1989/cn-news | 7 | 4 | 57% | 901ms | 64.6 |
| zhuhaiuk/free-nodes | 37 | 20 | 54% | 1650ms | 57.9 |
| ermaozi01/free_clash_vpn | 3 | 1 | 33% | 1684ms | 43.2 |
| st0rer/proxy-sub | 27 | 8 | 30% | 2209ms | 37.5 |
| JHC000abc/ProxyParseForSing-box | 40 | 10 | 25% | 1571ms | 38.1 |
| jichangx/free-nodes | 290 | 68 | 23% | 1757ms | 35.9 |
| 0xRadikal/Free-v2ray-Configs | 122 | 28 | 23% | 1970ms | 34.2 |
| HamoonSoleimani/Pr0xySh4rk | 23 | 4 | 17% | 1953ms | 30.5 |
| YawStar/Proxy-Hunter | 13 | 2 | 15% | 2212ms | 27.5 |
| grisha-seleznev/free-vless-keys-russia | 13 | 2 | 15% | 2484ms | 25.9 |
| FLAT447/v2ray-lists | 56 | 7 | 12% | 2041ms | 26.5 |
| rekt0ro/ProxyRift | 751 | 62 | 8% | 2273ms | 22.1 |
| igareck/vpn-configs-for-russia | 14 | 1 | 7% | 2329ms | 21.0 |
| Mehinator/Derafsh | 66 | 4 | 6% | 2596ms | 18.7 |
| sakha1370/OpenRay | 1094 | 38 | 3% | 1518ms | 23.3 |
| yy1588133/proxy-pool | 178 | 3 | 2% | 3097ms | 12.6 |
| whoahaow/rjsxrd | 509 | 6 | 1% | 2262ms | 17.3 |
| aviamastersgh/vpn-free-russia | 157 | 1 | 1% | 1235ms | 23.0 |
| kasesm/Free-Config | 972 | 1 | 0% | 2687ms | 14.0 |
| VoroninaYanina/free-nodes | 23 | 0 | 0% | -ms | 0.0 |
| 3000S-HTTP/sNSub | 4 | 0 | 0% | -ms | 0.0 |
| asgharkapk/Sub-Config-Extractor | 1793 | 0 | 0% | -ms | 0.0 |
| 10Dream/sub-mod | 1791 | 0 | 0% | -ms | 0.0 |
| … | 共 28 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（34 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `52.221.224.32:8443` | ss | 907ms | hello-world-1989/cn-news |
| `8.211.129.80:5555` | ss | 950ms | jichangx/free-nodes |
| `202.50.253.45:19999` | ss | 965ms | jichangx/free-nodes |
| `202.50.253.63:19999` | ss | 988ms | jichangx/free-nodes |
| `202.50.253.54:19999` | ss | 1084ms | jichangx/free-nodes |
| `202.50.253.90:19999` | ss | 1090ms | 0xRadikal/Free-v2ray-Configs |
| `194.26.229.207:4100` | vless | 1304ms | JHC000abc/ProxyParseForSing-box |
| `47.74.24.29:5555` | ss | 1324ms | jichangx/free-nodes |
| `206.1.103.69:17253` | vless | 1345ms | rekt0ro/ProxyRift |
| `194.26.229.207:2200` | vless | 1346ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.99:19999` | ss | 1383ms | WhiteDNS/WhiteVPN |
| `202.50.253.18:19999` | ss | 1474ms | jichangx/free-nodes |
| `136.148.83.70:443` | vless | 1480ms | st0rer/proxy-sub |
| `66.163.114.106:443` | trojan | 1532ms | 0xRadikal/Free-v2ray-Configs |
| `66.163.114.114:443` | trojan | 1542ms | 0xRadikal/Free-v2ray-Configs |
| `47.245.42.226:5555` | ss | 1547ms | jichangx/free-nodes |
| `201.51.12.98:443` | vless | 1644ms | zhuhaiuk/free-nodes |
| `freev2.cloudflare.182682.xyz:443` | vless | 1689ms | JHC000abc/ProxyParseForSing-box |
| `201.24.116.192:443` | vless | 1725ms | zhuhaiuk/free-nodes |
| `m.cnmjin.net:16622` | vmess | 1853ms | rtwo2/FastNodes |
| `47.74.41.139:5555` | ss | 1880ms | jichangx/free-nodes |
| `202.50.253.72:19999` | ss | 1965ms | jichangx/free-nodes |
| `jp032011.ssgreen.org:443` | vmess | 2025ms | 0xRadikal/Free-v2ray-Configs |
| `136.148.83.71:443` | vless | 2092ms | st0rer/proxy-sub |
| `202.50.253.36:19999` | ss | 2144ms | jichangx/free-nodes |
| `213.171.25.82:443` | vless | 2202ms | rekt0ro/ProxyRift |
| `66.163.114.166:443` | trojan | 2273ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.81:19999` | ss | 2288ms | jichangx/free-nodes |
| `leviko-ru4448.shopingggg.ir:443` | vless | 2433ms | zhuhaiuk/free-nodes |
| `vps3.nemnogogo.com:443` | vless | 2597ms | zhuhaiuk/free-nodes |
| `211.233.33.228:8388` | ss | 2603ms | 0xRadikal/Free-v2ray-Configs |
| `104.21.62.113:8443` | vless | 2779ms | rekt0ro/ProxyRift |
| `202.50.253.27:19999` | ss | 3043ms | jichangx/free-nodes |
| `x.m-90.xyz:443` | vless | 3326ms | sakha1370/OpenRay |

#### xray（90 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `47.74.27.11:5555` | ss | 319ms | jichangx/free-nodes |
| `52.221.224.32:8443` | ss | 653ms | hello-world-1989/cn-news |
| `52.221.224.32:443` | vless | 757ms | hello-world-1989/cn-news |
| `202.50.253.99:19999` | ss | 986ms | zhuhaiuk/free-nodes |
| `202.50.253.81:19999` | ss | 986ms | jichangx/free-nodes |
| `8.211.129.80:5555` | ss | 1013ms | jichangx/free-nodes |
| `202.50.253.36:19999` | ss | 1041ms | jichangx/free-nodes |
| `202.50.253.63:19999` | ss | 1074ms | jichangx/free-nodes |
| `88.119.176.64:443` | vless | 1144ms | rekt0ro/ProxyRift |
| `45.67.215.178:443` | vless | 1148ms | rekt0ro/ProxyRift |
| `nl3ww.sublinkplas.ir:12190` | vless | 1181ms | YawStar/Proxy-Hunter |
| `153.79.171.103:2443` | vless | 1217ms | rekt0ro/ProxyRift |
| `213.171.25.82:443` | vless | 1226ms | rekt0ro/ProxyRift |
| `r1.sklserv.com:443` | vless | 1235ms | aviamastersgh/vpn-free-russia |
| `209.50.50.174:443` | vless | 1261ms | HamoonSoleimani/Pr0xySh4rk |
| `202.50.253.45:19999` | ss | 1284ms | jichangx/free-nodes |
| `66.163.114.166:443` | trojan | 1286ms | 0xRadikal/Free-v2ray-Configs |
| `186.241.113.196:24605` | vless | 1342ms | HamoonSoleimani/Pr0xySh4rk |
| `159.195.233.11:8443` | vless | 1396ms | whoahaow/rjsxrd |
| `31.59.157.25:443` | vless | 1408ms | rekt0ro/ProxyRift |
| `185.79.139.163:7443` | vless | 1421ms | rekt0ro/ProxyRift |
| `157.228.130.145:8443` | vless | 1448ms | whoahaow/rjsxrd |
| `31.59.157.24:443` | vless | 1452ms | rekt0ro/ProxyRift |
| `201.34.142.108:443` | vless | 1471ms | rekt0ro/ProxyRift |
| `leviko-ru4448.shopingggg.ir:443` | vless | 1512ms | zhuhaiuk/free-nodes |
| `m.cnmjin.net:16622` | vmess | 1525ms | rtwo2/FastNodes |
| `6bf329t.nl18.h1clayd.click:443` | vless | 1544ms | rekt0ro/ProxyRift |
| `sw6.yndx-game.com:443` | vless | 1600ms | rekt0ro/ProxyRift |
| `37.139.42.227:7443` | vless | 1617ms | rekt0ro/ProxyRift |
| `201.51.12.98:443` | vless | 1641ms | zhuhaiuk/free-nodes |
| `31.76.240.52:443` | vless | 1652ms | sakha1370/OpenRay |
| `211.233.33.228:8388` | ss | 1666ms | 0xRadikal/Free-v2ray-Configs |
| `188.130.138.200:2096` | vless | 1682ms | rekt0ro/ProxyRift |
| `rnl2.vesnagate.site:443` | vless | 1709ms | FLAT447/v2ray-lists |
| `136.148.83.70:443` | vless | 1719ms | st0rer/proxy-sub |
| `13.141.36.127:443` | vless | 1724ms | sakha1370/OpenRay |
| `vps3.nemnogogo.com:443` | vless | 1727ms | zhuhaiuk/free-nodes |
| `136.234.178.96:8881` | vless | 1727ms | FLAT447/v2ray-lists |
| `78.159.240.62:2053` | vless | 1735ms | 0xRadikal/Free-v2ray-Configs |
| `n4.fernstatic.com:443` | vless | 1746ms | grisha-seleznev/free-vless-keys-russia |
| … | 共 90 个 | | |

#### clash（54 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `47.74.18.249:5555` | ss | 312ms | jichangx/free-nodes |
| `47.245.54.15:5555` | ss | 328ms | jichangx/free-nodes |
| `47.74.49.154:5555` | ss | 336ms | jichangx/free-nodes |
| `211.233.33.228:8388` | ss | 515ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1009ms | WhiteDNS/WhiteVPN |
| `202.50.253.36:19999` | ss | 1033ms | jichangx/free-nodes |
| `144.31.203.145:443` | vless | 1047ms | rekt0ro/ProxyRift |
| `43.163.112.174:443` | vless | 1058ms | jichangx/free-nodes |
| `free.fugui.lol:19482` | vless | 1125ms | jichangx/free-nodes |
| `202.50.253.45:19999` | ss | 1131ms | jichangx/free-nodes |
| `185.134.203.106:443` | vless | 1156ms | 0xRadikal/Free-v2ray-Configs |
| `156.229.167.109:8443` | vless | 1185ms | JHC000abc/ProxyParseForSing-box |
| `leviko-ru4448.shopingggg.ir:443` | vless | 1235ms | zhuhaiuk/free-nodes |
| `185.79.139.163:7443` | vless | 1331ms | rekt0ro/ProxyRift |
| `vps3.nemnogogo.com:443` | vless | 1332ms | zhuhaiuk/free-nodes |
| `201.51.12.98:443` | vless | 1332ms | zhuhaiuk/free-nodes |
| `109.104.153.43:33336` | ssr | 1346ms | rtwo2/FastNodes |
| `201.24.116.192:443` | vless | 1357ms | zhuhaiuk/free-nodes |
| `136.234.178.96:8881` | vless | 1381ms | FLAT447/v2ray-lists |
| `194.26.229.207:4100` | vless | 1460ms | JHC000abc/ProxyParseForSing-box |
| `5.42.104.42:443` | vless | 1487ms | 0xRadikal/Free-v2ray-Configs |
| `193.160.208.240:443` | vless | 1491ms | 0xRadikal/Free-v2ray-Configs |
| `66.163.114.106:443` | trojan | 1530ms | 0xRadikal/Free-v2ray-Configs |
| `66.163.114.166:443` | trojan | 1547ms | 0xRadikal/Free-v2ray-Configs |
| `194.26.229.207:2200` | vless | 1553ms | JHC000abc/ProxyParseForSing-box |
| `71b840t.de7.h1clayd.click:443` | vless | 1598ms | rekt0ro/ProxyRift |
| `196.196.149.81:443` | vless | 1793ms | jichangx/free-nodes |
| `84.32.108.50:443` | vless | 1860ms | rekt0ro/ProxyRift |
| `13.141.36.63:443` | vless | 1889ms | jichangx/free-nodes |
| `nl-ams1.connect.accessboy.com:443` | vless | 1900ms | rekt0ro/ProxyRift |
| `179.253.81.242:443` | vless | 1942ms | rekt0ro/ProxyRift |
| `196.240.125.250:8443` | vless | 1952ms | rekt0ro/ProxyRift |
| `8.211.56.98:443` | ss | 1963ms | rekt0ro/ProxyRift |
| `153.56.231.73:443` | vless | 2019ms | jichangx/free-nodes |
| `157.228.130.145:8443` | vless | 2089ms | whoahaow/rjsxrd |
| `x.m-90.xyz:443` | vless | 2153ms | sakha1370/OpenRay |
| `202.50.253.54:19999` | ss | 2165ms | jichangx/free-nodes |
| `free.fugui.lol:51283` | vless | 2314ms | jichangx/free-nodes |
| `152.232.82.194:443` | vless | 2362ms | rekt0ro/ProxyRift |
| `206.1.103.69:17253` | vless | 2391ms | rekt0ro/ProxyRift |
| … | 共 54 个 | | |

#### singbox（97 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `172.104.48.162:443` | vless | 475ms | jichangx/free-nodes |
| `172.238.18.103:443` | vless | 478ms | sakha1370/OpenRay |
| `172.237.14.205:443` | vless | 496ms | zhuhaiuk/free-nodes |
| `139.162.91.137:443` | vless | 504ms | sakha1370/OpenRay |
| `172.105.197.24:443` | vless | 533ms | sakha1370/OpenRay |
| `139.162.101.74:443` | vless | 537ms | sakha1370/OpenRay |
| `172.104.105.212:443` | vless | 547ms | sakha1370/OpenRay |
| `139.162.91.232:443` | vless | 547ms | sakha1370/OpenRay |
| `172.104.48.194:443` | vless | 548ms | sakha1370/OpenRay |
| `172.105.203.15:443` | vless | 558ms | sakha1370/OpenRay |
| `139.162.91.200:443` | vless | 560ms | sakha1370/OpenRay |
| `172.104.186.205:443` | vless | 564ms | sakha1370/OpenRay |
| `172.105.216.21:443` | vless | 592ms | sakha1370/OpenRay |
| `139.162.91.224:443` | vless | 597ms | sakha1370/OpenRay |
| `47.245.42.226:5555` | ss | 598ms | jichangx/free-nodes |
| `172.104.86.181:443` | vless | 607ms | sakha1370/OpenRay |
| `172.105.212.91:443` | vless | 614ms | sakha1370/OpenRay |
| `139.162.91.182:443` | vless | 636ms | sakha1370/OpenRay |
| `172.237.27.143:443` | vless | 655ms | jichangx/free-nodes |
| `172.104.186.185:443` | vless | 702ms | jichangx/free-nodes |
| `139.162.91.247:443` | vless | 751ms | sakha1370/OpenRay |
| `139.162.20.241:443` | vless | 753ms | sakha1370/OpenRay |
| `8.211.56.98:443` | ss | 808ms | rekt0ro/ProxyRift |
| `202.50.253.36:19999` | ss | 964ms | jichangx/free-nodes |
| `202.50.253.54:19999` | ss | 973ms | jichangx/free-nodes |
| `202.50.253.99:19999` | ss | 976ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.81:19999` | ss | 989ms | jichangx/free-nodes |
| `202.50.253.63:19999` | ss | 997ms | jichangx/free-nodes |
| `202.50.253.45:19999` | ss | 1022ms | jichangx/free-nodes |
| `144.31.203.145:443` | vless | 1060ms | rekt0ro/ProxyRift |
| `185.134.203.106:443` | vless | 1082ms | 0xRadikal/Free-v2ray-Configs |
| `free.fugui.lol:47396` | vless | 1112ms | jichangx/free-nodes |
| `free.fugui.lol:51283` | vless | 1114ms | jichangx/free-nodes |
| `172.235.36.11:443` | vless | 1135ms | sakha1370/OpenRay |
| `201.24.116.192:443` | vless | 1140ms | zhuhaiuk/free-nodes |
| `172.233.142.149:443` | vless | 1189ms | jichangx/free-nodes |
| `172.235.50.209:443` | vless | 1194ms | sakha1370/OpenRay |
| `213.171.25.82:443` | vless | 1197ms | rekt0ro/ProxyRift |
| `201.51.12.98:443` | vless | 1220ms | zhuhaiuk/free-nodes |
| `45.76.172.197:443` | vless | 1236ms | zhuhaiuk/free-nodes |
| … | 共 97 个 | | |

## 2026-11-25 00:38

- 预筛：TCP 连通 9963/33419 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 7/2511 = 0.3%（2026-11-24）→ 目标 30 个约需 10761，取 2500；xray 上次 14/1004 = 1.4%（2026-11-24）→ 目标 30 个约需 2151，取 2151；clash 上次 14/2505 = 0.6%（2026-11-24）→ 目标 30 个约需 5368，取 2500；singbox 上次 25/2503 = 1.0%（2026-11-24）→ 目标 30 个约需 3004，取 2500
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：51.5 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2513 | 16 | 0.6% | 14 | 29 | 2454 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2156 | 26 | 1.2% | 3 | 49 | 2078 | 截断（上限 2151） | `nodes/available_xray.txt` |
| clash | 2503 | 12 | 0.5% | 0 | 31 | 2460 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2503 | 59 | 2.4% | 0 | 40 | 2404 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 16 | 2470 | 1% |
| v2ray | github | 6 | 16 | 38% |
| v2ray | x | 14 | 16 | 88% |
| v2ray | cloudflare | 11 | 16 | 69% |
| v2ray | youtube | 12 | 16 | 75% |
| xray | primary | 26 | 2106 | 1% |
| xray | github | 12 | 26 | 46% |
| xray | x | 18 | 26 | 69% |
| xray | cloudflare | 21 | 26 | 81% |
| xray | youtube | 18 | 26 | 69% |
| clash | primary | 12 | 2472 | 0% |
| clash | github | 1 | 12 | 8% |
| clash | x | 7 | 12 | 58% |
| clash | cloudflare | 8 | 12 | 67% |
| clash | youtube | 9 | 12 | 75% |
| singbox | primary | 59 | 2347 | 3% |
| singbox | github | 47 | 59 | 80% |
| singbox | x | 52 | 59 | 88% |
| singbox | cloudflare | 55 | 59 | 93% |
| singbox | youtube | 53 | 59 | 90% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 16 | 12 | 0.91 | 4.37 |
| xray | 18 | 17 | 0.93 | 3.64 |
| clash | 12 | 12 | 1.34 | 3.73 |
| singbox | 20 | 20 | 11.5 | 12.98 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1570 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 884 |
| v2ray | 配置被内核拒绝（参数不符） | 29 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 14 |
| xray | 连接超时 | 1003 |
| xray | TLS 握手失败（证书/协议不匹配） | 832 |
| xray | 网络层失败 | 228 |
| xray | 配置被内核拒绝（参数不符） | 49 |
| xray | 连接被重置 | 15 |
| xray | 该内核不支持（协议/传输/加密/插件） | 3 |
| clash | 连接超时 | 1698 |
| clash | TLS 握手失败（证书/协议不匹配） | 431 |
| clash | 网络层失败 | 331 |
| clash | 配置被内核拒绝（参数不符） | 31 |
| singbox | 连接被重置 | 1574 |
| singbox | TLS 握手失败（证书/协议不匹配） | 706 |
| singbox | 内核启动失败或超时 | 116 |
| singbox | 配置被内核拒绝（参数不符） | 40 |
| singbox | 认证失败（口令/UUID 不符） | 6 |
| singbox | 网络层失败 | 2 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 193 | 3 | 13 | `pool/pool_v2ray.txt` |
| xray | 455 | 11 | 15 | `pool/pool_xray.txt` |
| clash | 287 | 0 | 12 | `pool/pool_clash.yaml` |
| singbox | 311 | 11 | 48 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| zhuhaiuk/free-nodes | 1 | 1 | 100% | 1776ms | 89.3 |
| WhiteDNS/WhiteVPN | 12 | 9 | 75% | 1861ms | 71.3 |
| st0rer/proxy-sub | 22 | 10 | 45% | 1553ms | 52.5 |
| shabane/kamaji | 8 | 2 | 25% | 1872ms | 36.3 |
| JHC000abc/ProxyParseForSing-box | 16 | 3 | 19% | 2223ms | 29.8 |
| jichangx/free-nodes | 225 | 40 | 18% | 1756ms | 31.9 |
| HamoonSoleimani/Pr0xySh4rk | 16 | 2 | 12% | 1853ms | 27.6 |
| 0xRadikal/Free-v2ray-Configs | 52 | 5 | 10% | 1930ms | 25.2 |
| grisha-seleznev/free-vless-keys-russia | 11 | 1 | 9% | 2200ms | 23.2 |
| sakha1370/OpenRay | 854 | 20 | 2% | 1430ms | 23.1 |
| rekt0ro/ProxyRift | 185 | 3 | 2% | 2874ms | 13.9 |
| whoahaow/rjsxrd | 115 | 1 | 1% | 2153ms | 17.7 |
| asgharkapk/Sub-Config-Extractor | 2291 | 10 | 0% | 1827ms | 19.3 |
| rtwo2/FastNodes | 2292 | 5 | 0% | 1380ms | 21.9 |
| SoliSpirit/v2ray-configs | 952 | 1 | 0% | 3148ms | 11.2 |
| 10Dream/sub-mod | 1975 | 0 | 0% | -ms | 0.0 |
| kasesm/Free-Config | 253 | 0 | 0% | -ms | 0.0 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 148 | 0 | 0% | -ms | 0.0 |
| crashgfw/free-airport-nodes | 27 | 0 | 0% | -ms | 0.0 |
| igareck/vpn-configs-for-russia | 20 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 117 | 0 | 0% | -ms | 0.0 |
| Andrejewild/megavpn-russia-official | 4 | 0 | 0% | -ms | 0.0 |
| FLAT447/v2ray-lists | 18 | 0 | 0% | -ms | 0.0 |
| yy1588133/proxy-pool | 5 | 0 | 0% | -ms | 0.0 |
| MohammadBahemmat/V2ray-Collector | 43 | 0 | 0% | -ms | 0.0 |
| … | 共 29 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（16 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `109.248.148.140:11470` | ss | 848ms | rtwo2/FastNodes |
| `202.50.253.27:19999` | ss | 1025ms | jichangx/free-nodes |
| `178.17.58.55:443` | hysteria2 | 1215ms | rtwo2/FastNodes |
| `202.50.253.90:19999` | ss | 1314ms | WhiteDNS/WhiteVPN |
| `202.50.253.45:19999` | ss | 1469ms | jichangx/free-nodes |
| `m.cnmjin.net:16622` | vmess | 1545ms | rtwo2/FastNodes |
| `leviko-ru4448.shopingggg.ir:443` | vless | 1736ms | asgharkapk/Sub-Config-Extractor |
| `201.24.116.192:443` | vless | 1797ms | asgharkapk/Sub-Config-Extractor |
| `vps3.nemnogogo.com:443` | vless | 1900ms | asgharkapk/Sub-Config-Extractor |
| `202.50.253.81:19999` | ss | 2122ms | jichangx/free-nodes |
| `202.50.253.99:19999` | ss | 2153ms | WhiteDNS/WhiteVPN |
| `202.50.253.18:19999` | ss | 2251ms | WhiteDNS/WhiteVPN |
| `202.50.253.72:19999` | ss | 2593ms | jichangx/free-nodes |
| `201.51.12.98:443` | vless | 2832ms | asgharkapk/Sub-Config-Extractor |
| `202.50.253.54:19999` | ss | 3148ms | SoliSpirit/v2ray-configs |
| `202.50.253.63:19999` | ss | 3269ms | jichangx/free-nodes |

#### xray（26 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `151.241.128.146:4430` | vless | 1034ms | shabane/kamaji |
| `202.50.253.72:19999` | ss | 1053ms | jichangx/free-nodes |
| `136.148.83.71:443` | vless | 1276ms | st0rer/proxy-sub |
| `136.148.83.70:443` | vless | 1312ms | st0rer/proxy-sub |
| `209.50.50.174:443` | vless | 1443ms | HamoonSoleimani/Pr0xySh4rk |
| `202.50.253.18:19999` | ss | 1540ms | WhiteDNS/WhiteVPN |
| `47.85.227.36:443` | ss | 1572ms | asgharkapk/Sub-Config-Extractor |
| `84.54.44.117:443` | vless | 1603ms | 0xRadikal/Free-v2ray-Configs |
| `riverside.elvano.website:443` | vless | 1687ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1776ms | zhuhaiuk/free-nodes |
| `202.50.253.36:19999` | ss | 1822ms | jichangx/free-nodes |
| `202.50.253.90:19999` | ss | 1853ms | WhiteDNS/WhiteVPN |
| `193.233.89.130:8443` | vless | 2007ms | st0rer/proxy-sub |
| `202.50.253.81:19999` | ss | 2019ms | jichangx/free-nodes |
| `202.50.253.45:19999` | ss | 2134ms | jichangx/free-nodes |
| `n4.fernstatic.com:443` | vless | 2200ms | grisha-seleznev/free-vless-keys-russia |
| `186.241.113.196:24605` | vless | 2263ms | HamoonSoleimani/Pr0xySh4rk |
| `13.141.36.163:443` | vless | 2413ms | rekt0ro/ProxyRift |
| `m.cnmjin.net:16622` | vmess | 2418ms | rtwo2/FastNodes |
| `birchbark.gerqix.online:443` | vless | 2422ms | jichangx/free-nodes |
| `193.160.208.240:443` | vless | 2673ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 2710ms | shabane/kamaji |
| `31.58.191.93:443` | vless | 2842ms | 0xRadikal/Free-v2ray-Configs |
| `196.199.122.2:443` | vless | 2929ms | jichangx/free-nodes |
| `202.50.253.27:19999` | ss | 3153ms | jichangx/free-nodes |
| `103.88.241.220:443` | vless | 3623ms | rekt0ro/ProxyRift |

#### clash（12 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `43.163.112.174:443` | vless | 843ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.81:19999` | ss | 1038ms | jichangx/free-nodes |
| `202.50.253.63:19999` | ss | 1038ms | jichangx/free-nodes |
| `202.50.253.36:19999` | ss | 1328ms | jichangx/free-nodes |
| `136.148.83.71:443` | vless | 1357ms | st0rer/proxy-sub |
| `136.148.83.70:443` | vless | 1454ms | st0rer/proxy-sub |
| `202.50.253.90:19999` | ss | 1478ms | WhiteDNS/WhiteVPN |
| `193.233.89.130:8443` | vless | 1567ms | st0rer/proxy-sub |
| `202.50.253.72:19999` | ss | 1854ms | jichangx/free-nodes |
| `202.50.253.18:19999` | ss | 1942ms | WhiteDNS/WhiteVPN |
| `202.50.253.54:19999` | ss | 2397ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.45:19999` | ss | 2819ms | jichangx/free-nodes |

#### singbox（59 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `139.162.101.74:443` | vless | 582ms | jichangx/free-nodes |
| `172.104.86.181:443` | vless | 585ms | jichangx/free-nodes |
| `172.104.48.162:443` | vless | 587ms | jichangx/free-nodes |
| `139.162.91.137:443` | vless | 608ms | sakha1370/OpenRay |
| `172.104.48.194:443` | vless | 628ms | jichangx/free-nodes |
| `172.104.186.185:443` | vless | 631ms | jichangx/free-nodes |
| `172.237.14.205:443` | vless | 661ms | sakha1370/OpenRay |
| `172.105.203.15:443` | vless | 693ms | jichangx/free-nodes |
| `139.162.91.182:443` | vless | 704ms | jichangx/free-nodes |
| `172.237.27.143:443` | vless | 705ms | jichangx/free-nodes |
| `172.105.212.91:443` | vless | 723ms | sakha1370/OpenRay |
| `139.162.91.224:443` | vless | 742ms | jichangx/free-nodes |
| `172.105.197.24:443` | vless | 768ms | sakha1370/OpenRay |
| `172.104.105.212:443` | vless | 794ms | sakha1370/OpenRay |
| `139.162.91.200:443` | vless | 795ms | sakha1370/OpenRay |
| `172.104.186.205:443` | vless | 807ms | sakha1370/OpenRay |
| `139.162.91.247:443` | vless | 818ms | jichangx/free-nodes |
| `139.162.91.232:443` | vless | 846ms | sakha1370/OpenRay |
| `109.248.148.140:11470` | ss | 875ms | rtwo2/FastNodes |
| `139.180.221.53:443` | vless | 1069ms | jichangx/free-nodes |
| `149.28.152.20:443` | vless | 1073ms | sakha1370/OpenRay |
| `172.238.18.103:443` | vless | 1109ms | sakha1370/OpenRay |
| `202.50.253.36:19999` | ss | 1127ms | jichangx/free-nodes |
| `172.235.51.71:443` | vless | 1246ms | sakha1370/OpenRay |
| `202.50.253.72:19999` | ss | 1315ms | jichangx/free-nodes |
| `free.server.darknetlk.com:443` | vless | 1347ms | st0rer/proxy-sub |
| `202.50.253.90:19999` | ss | 1430ms | WhiteDNS/WhiteVPN |
| `172.233.139.98:443` | vless | 1513ms | sakha1370/OpenRay |
| `136.148.83.70:443` | vless | 1546ms | st0rer/proxy-sub |
| `172.236.239.126:443` | vless | 1551ms | asgharkapk/Sub-Config-Extractor |
| `47.85.227.36:443` | ss | 1559ms | asgharkapk/Sub-Config-Extractor |
| `172.235.49.52:443` | vless | 1635ms | asgharkapk/Sub-Config-Extractor |
| `172.233.129.179:443` | vless | 1638ms | sakha1370/OpenRay |
| `45.76.191.30:443` | vless | 1673ms | sakha1370/OpenRay |
| `202.50.253.27:19999` | ss | 1729ms | jichangx/free-nodes |
| `172.235.53.103:443` | vless | 1773ms | asgharkapk/Sub-Config-Extractor |
| `136.148.83.71:443` | vless | 1781ms | st0rer/proxy-sub |
| `172.235.50.209:443` | vless | 1825ms | sakha1370/OpenRay |
| `193.233.89.130:8443` | vless | 1879ms | st0rer/proxy-sub |
| `172.236.233.130:443` | vless | 1881ms | jichangx/free-nodes |
| … | 共 59 个 | | |

## 2026-11-24 22:50

- 预筛：TCP 连通 7314/7517 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 24/2510 = 1.0%（2026-11-23）→ 目标 30 个约需 3138，取 2500；xray 上次 63/1005 = 6.3%（2026-11-23）→ 目标 30 个约需 479，取 1000；clash 上次 25/2502 = 1.0%（2026-11-23）→ 目标 30 个约需 3002，取 2500；singbox 上次 28/2501 = 1.1%（2026-11-23）→ 目标 30 个约需 2680，取 2500
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：43.9 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2511 | 7 | 0.3% | 8 | 33 | 2463 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1004 | 14 | 1.4% | 1 | 25 | 964 | 截断（上限 1000） | `nodes/available_xray.txt` |
| clash | 2505 | 14 | 0.6% | 0 | 40 | 2451 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2503 | 25 | 1.0% | 0 | 38 | 2440 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 7 | 2470 | 0% |
| v2ray | github | 1 | 7 | 14% |
| v2ray | x | 3 | 7 | 43% |
| v2ray | cloudflare | 4 | 7 | 57% |
| v2ray | youtube | 3 | 7 | 43% |
| xray | primary | 14 | 978 | 1% |
| xray | github | 8 | 14 | 57% |
| xray | x | 5 | 14 | 36% |
| xray | cloudflare | 8 | 14 | 57% |
| xray | youtube | 7 | 14 | 50% |
| clash | primary | 14 | 2437 | 1% |
| clash | github | 5 | 14 | 36% |
| clash | x | 6 | 14 | 43% |
| clash | cloudflare | 10 | 14 | 71% |
| clash | youtube | 7 | 14 | 50% |
| singbox | primary | 25 | 2465 | 1% |
| singbox | github | 13 | 25 | 52% |
| singbox | x | 11 | 25 | 44% |
| singbox | cloudflare | 17 | 25 | 68% |
| singbox | youtube | 13 | 25 | 52% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 7 | 5 | 4.76 | 9.1 |
| xray | 14 | 7 | 1.23 | 2.84 |
| clash | 14 | 12 | 1.1 | 4.37 |
| singbox | 17 | 14 | 0.2 | 11.91 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1720 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 742 |
| v2ray | 配置被内核拒绝（参数不符） | 33 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 8 |
| v2ray | 网络层失败 | 1 |
| xray | 连接超时 | 736 |
| xray | TLS 握手失败（证书/协议不匹配） | 133 |
| xray | 网络层失败 | 89 |
| xray | 配置被内核拒绝（参数不符） | 25 |
| xray | 连接被重置 | 6 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1578 |
| clash | 网络层失败 | 561 |
| clash | TLS 握手失败（证书/协议不匹配） | 284 |
| clash | 配置被内核拒绝（参数不符） | 40 |
| clash | 内核启动失败或超时 | 28 |
| singbox | 连接被重置 | 1985 |
| singbox | TLS 握手失败（证书/协议不匹配） | 443 |
| singbox | 配置被内核拒绝（参数不符） | 38 |
| singbox | 认证失败（口令/UUID 不符） | 12 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 202 | 4 | 3 | `pool/pool_v2ray.txt` |
| xray | 487 | 9 | 5 | `pool/pool_xray.txt` |
| clash | 311 | 8 | 6 | `pool/pool_clash.yaml` |
| singbox | 328 | 10 | 15 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| WhiteDNS/WhiteVPN | 2 | 2 | 100% | 2803ms | 83.2 |
| JHC000abc/ProxyParseForSing-box | 2 | 2 | 100% | 1364ms | 91.8 |
| hello-world-1989/cn-news | 7 | 2 | 29% | 1092ms | 43.4 |
| st0rer/proxy-sub | 4 | 1 | 25% | 1184ms | 40.4 |
| FLAT447/v2ray-lists | 62 | 5 | 8% | 2093ms | 23.1 |
| rekt0ro/ProxyRift | 339 | 18 | 5% | 2339ms | 19.7 |
| grisha-seleznev/free-vless-keys-russia | 28 | 1 | 4% | 1811ms | 21.6 |
| yy1588133/proxy-pool | 482 | 15 | 3% | 2044ms | 19.9 |
| shabane/kamaji | 45 | 1 | 2% | 3569ms | 10.1 |
| sakha1370/OpenRay | 786 | 9 | 1% | 2456ms | 16.1 |
| AzadNetCH/Clash | 494 | 1 | 0% | 2559ms | 14.8 |
| kasesm/Free-Config | 604 | 1 | 0% | 2755ms | 13.6 |
| SoliSpirit/v2ray-configs | 1326 | 1 | 0% | 2159ms | 17.1 |
| rtwo2/FastNodes | 1327 | 1 | 0% | 1089ms | 23.5 |
| HamoonSoleimani/Pr0xySh4rk | 5 | 0 | 0% | -ms | 0.0 |
| zhuhaiuk/free-nodes | 19 | 0 | 0% | -ms | 0.0 |
| whoahaow/rjsxrd | 183 | 0 | 0% | -ms | 0.0 |
| rzashakeri/v2ray-configs | 48 | 0 | 0% | -ms | 0.0 |
| MohammadBahemmat/V2ray-Collector | 252 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 1274 | 0 | 0% | -ms | 0.0 |
| 10Dream/sub-mod | 983 | 0 | 0% | -ms | 0.0 |
| wa3duck/freenodes | 31 | 0 | 0% | -ms | 0.0 |
| snakem982/proxypool | 49 | 0 | 0% | -ms | 0.0 |
| zueston/proxy-hub | 10 | 0 | 0% | -ms | 0.0 |
| VoroninaYanina/free-nodes | 27 | 0 | 0% | -ms | 0.0 |
| … | 共 33 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（7 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `178.17.58.55:443` | hysteria2 | 1089ms | rtwo2/FastNodes |
| `free.server.darknetlk.com:443` | vless | 1184ms | st0rer/proxy-sub |
| `213.182.201.136:3090` | vless | 1577ms | rekt0ro/ProxyRift |
| `202.50.253.54:19999` | ss | 2159ms | SoliSpirit/v2ray-configs |
| `13.196.170.25:27896` | trojan | 3269ms | rekt0ro/ProxyRift |
| `13.196.170.25:12722` | trojan | 3282ms | rekt0ro/ProxyRift |
| `202.50.253.99:19999` | ss | 3484ms | WhiteDNS/WhiteVPN |

#### xray（14 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `47.129.253.166:8443` | ss | 715ms | hello-world-1989/cn-news |
| `129.146.200.42:50356` | ss | 951ms | yy1588133/proxy-pool |
| `185.188.146.107:6443` | vless | 1213ms | rekt0ro/ProxyRift |
| `153.56.231.202:25191` | vless | 1239ms | FLAT447/v2ray-lists |
| `202.50.253.27:19999` | ss | 1404ms | yy1588133/proxy-pool |
| `136.148.83.71:443` | vless | 1540ms | yy1588133/proxy-pool |
| `turkey-ip1.mmdaqaorg.xyz:50738` | vless | 1688ms | rekt0ro/ProxyRift |
| `blackshdow.com:443` | vless | 1811ms | grisha-seleznev/free-vless-keys-russia |
| `free.fugui.lol:47396` | vless | 1813ms | FLAT447/v2ray-lists |
| `a80b5386.fi2.h1clayd.click:443` | vless | 2243ms | yy1588133/proxy-pool |
| `202.50.253.36:19999` | ss | 2343ms | yy1588133/proxy-pool |
| `13.141.36.15:443` | vless | 2559ms | AzadNetCH/Clash |
| `13.141.36.76:443` | vless | 3661ms | FLAT447/v2ray-lists |
| `079b6et.ee5.h1clayd.shop:443` | vless | 3835ms | rekt0ro/ProxyRift |

#### clash（14 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.54:19999` | ss | 1550ms | JHC000abc/ProxyParseForSing-box |
| `314fbcg.ee5.h1clayd.shop:443` | vless | 1558ms | rekt0ro/ProxyRift |
| `079b6et.ee5.h1clayd.shop:443` | vless | 1595ms | rekt0ro/ProxyRift |
| `147.45.213.56:443` | vless | 1661ms | rekt0ro/ProxyRift |
| `e54b10x.ee5.h1clayd.shop:443` | vless | 1668ms | rekt0ro/ProxyRift |
| `13.141.36.76:443` | vless | 1864ms | FLAT447/v2ray-lists |
| `153.56.231.73:443` | vless | 1887ms | FLAT447/v2ray-lists |
| `202.50.253.99:19999` | ss | 2122ms | WhiteDNS/WhiteVPN |
| `13.141.36.63:443` | vless | 2355ms | rekt0ro/ProxyRift |
| `tg.skvoz-dpi.com:443` | vless | 2391ms | sakha1370/OpenRay |
| `8ba6c3t.nl24.h1clayd.shop:443` | vless | 2687ms | rekt0ro/ProxyRift |
| `136.234.20.140:443` | vless | 3065ms | sakha1370/OpenRay |
| `13.141.36.127:443` | vless | 3508ms | rekt0ro/ProxyRift |
| `104.171.133.209:443` | vless | 3569ms | shabane/kamaji |

#### singbox（25 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `172.104.186.185:443` | vless | 366ms | yy1588133/proxy-pool |
| `129.146.200.42:50356` | ss | 1175ms | yy1588133/proxy-pool |
| `202.50.253.99:19999` | ss | 1177ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.27:19999` | ss | 1322ms | yy1588133/proxy-pool |
| `172.104.48.162:443` | vless | 1408ms | yy1588133/proxy-pool |
| `47.129.253.166:8443` | ss | 1470ms | hello-world-1989/cn-news |
| `314fbcg.ee5.h1clayd.shop:443` | vless | 1745ms | rekt0ro/ProxyRift |
| `13.141.36.57:443` | vless | 1884ms | rekt0ro/ProxyRift |
| `172.235.51.71:443` | vless | 2075ms | sakha1370/OpenRay |
| `172.236.239.126:443` | vless | 2260ms | sakha1370/OpenRay |
| `172.239.67.142:443` | vless | 2283ms | sakha1370/OpenRay |
| `172.236.238.71:443` | vless | 2286ms | sakha1370/OpenRay |
| `136.234.20.140:443` | vless | 2393ms | sakha1370/OpenRay |
| `153.56.230.6:443` | vless | 2404ms | yy1588133/proxy-pool |
| `176.97.210.247:443` | vless | 2421ms | rekt0ro/ProxyRift |
| `172.233.129.179:443` | vless | 2427ms | sakha1370/OpenRay |
| `202.50.253.90:19999` | ss | 2755ms | kasesm/Free-Config |
| `172.235.49.52:443` | vless | 2927ms | sakha1370/OpenRay |
| `172.237.27.143:443` | vless | 2942ms | yy1588133/proxy-pool |
| `13.141.36.136:443` | vless | 2956ms | rekt0ro/ProxyRift |
| `139.162.91.224:443` | vless | 3120ms | yy1588133/proxy-pool |
| `202.50.253.36:19999` | ss | 3124ms | yy1588133/proxy-pool |
| `172.104.48.194:443` | vless | 3156ms | yy1588133/proxy-pool |
| `139.162.91.247:443` | vless | 3164ms | yy1588133/proxy-pool |
| `13.196.170.25:12722` | trojan | 3206ms | rekt0ro/ProxyRift |

## 2026-11-23 22:53

- 预筛：TCP 连通 8452/8583 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 23/2510 = 0.9%（2026-11-22）→ 目标 30 个约需 3274，取 2500；xray 上次 33/1011 = 3.3%（2026-11-22）→ 目标 30 个约需 919，取 1000；clash 上次 21/2504 = 0.8%（2026-11-22）→ 目标 30 个约需 3577，取 2500；singbox 上次 14/1393 = 1.0%（2026-11-22）→ 目标 30 个约需 2985，取 2500
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：47.2 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2510 | 24 | 1.0% | 14 | 25 | 2447 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1005 | 63 | 6.4% | 0 | 17 | 925 | 截断（上限 1000） | `nodes/available_xray.txt` |
| clash | 2502 | 25 | 1.0% | 0 | 59 | 2418 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2501 | 28 | 1.1% | 0 | 36 | 2437 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 24 | 2471 | 1% |
| v2ray | github | 9 | 24 | 38% |
| v2ray | x | 16 | 24 | 67% |
| v2ray | cloudflare | 18 | 24 | 75% |
| v2ray | youtube | 15 | 24 | 62% |
| xray | primary | 63 | 978 | 6% |
| xray | github | 41 | 63 | 65% |
| xray | x | 46 | 63 | 73% |
| xray | cloudflare | 56 | 63 | 89% |
| xray | youtube | 52 | 63 | 83% |
| clash | primary | 25 | 2443 | 1% |
| clash | github | 17 | 25 | 68% |
| clash | x | 18 | 25 | 72% |
| clash | cloudflare | 21 | 25 | 84% |
| clash | youtube | 15 | 25 | 60% |
| singbox | primary | 28 | 2452 | 1% |
| singbox | github | 20 | 28 | 71% |
| singbox | x | 24 | 28 | 86% |
| singbox | cloudflare | 23 | 28 | 82% |
| singbox | youtube | 22 | 28 | 79% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 20 | 16 | 0.92 | 6.17 |
| xray | 20 | 18 | 2.15 | 5.54 |
| clash | 20 | 17 | 1.95 | 5.33 |
| singbox | 20 | 20 | 4.1 | 12.16 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1444 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 1002 |
| v2ray | 配置被内核拒绝（参数不符） | 25 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 14 |
| v2ray | 连接被重置 | 1 |
| xray | 连接超时 | 464 |
| xray | TLS 握手失败（证书/协议不匹配） | 334 |
| xray | 网络层失败 | 114 |
| xray | 配置被内核拒绝（参数不符） | 17 |
| xray | 内核启动失败或超时 | 10 |
| xray | 连接被重置 | 3 |
| clash | 连接超时 | 1833 |
| clash | TLS 握手失败（证书/协议不匹配） | 334 |
| clash | 网络层失败 | 251 |
| clash | 配置被内核拒绝（参数不符） | 59 |
| singbox | 连接被重置 | 1786 |
| singbox | TLS 握手失败（证书/协议不匹配） | 609 |
| singbox | 配置被内核拒绝（参数不符） | 36 |
| singbox | 认证失败（口令/UUID 不符） | 29 |
| singbox | 内核启动失败或超时 | 13 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 210 | 13 | 11 | `pool/pool_v2ray.txt` |
| xray | 550 | 57 | 6 | `pool/pool_xray.txt` |
| clash | 339 | 24 | 1 | `pool/pool_clash.yaml` |
| singbox | 346 | 17 | 11 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| hello-world-1989/cn-news | 14 | 8 | 57% | 906ms | 64.6 |
| Mehinator/Derafsh | 2 | 1 | 50% | 3474ms | 44.2 |
| WhiteDNS/WhiteVPN | 14 | 6 | 43% | 1394ms | 51.6 |
| grisha-seleznev/free-vless-keys-russia | 5 | 2 | 40% | 2026ms | 45.8 |
| shabane/kamaji | 5 | 2 | 40% | 2126ms | 45.2 |
| 0xRadikal/Free-v2ray-Configs | 55 | 20 | 36% | 1599ms | 45.9 |
| zhuhaiuk/free-nodes | 3 | 1 | 33% | 3198ms | 34.1 |
| HamoonSoleimani/Pr0xySh4rk | 17 | 5 | 29% | 1833ms | 39.6 |
| rekt0ro/ProxyRift | 207 | 38 | 18% | 2133ms | 30.1 |
| whoahaow/rjsxrd | 50 | 9 | 18% | 2619ms | 26.9 |
| FLAT447/v2ray-lists | 91 | 7 | 8% | 1928ms | 23.8 |
| igareck/vpn-configs-for-russia | 29 | 2 | 7% | 3420ms | 14.3 |
| MohammadBahemmat/V2ray-Collector | 52 | 1 | 2% | 2457ms | 16.6 |
| sakha1370/OpenRay | 645 | 8 | 1% | 683ms | 26.8 |
| kasesm/Free-Config | 676 | 5 | 1% | 1735ms | 20.1 |
| aviamastersgh/vpn-free-russia | 1330 | 9 | 1% | 2421ms | 15.9 |
| SoliSpirit/v2ray-configs | 1699 | 10 | 1% | 1798ms | 19.6 |
| 10Dream/sub-mod | 1698 | 4 | 0% | 1568ms | 20.8 |
| rtwo2/FastNodes | 1697 | 2 | 0% | 1108ms | 23.4 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 123 | 0 | 0% | -ms | 0.0 |
| VoroninaYanina/free-nodes | 27 | 0 | 0% | -ms | 0.0 |
| 15605875200-spec/abaaba | 39 | 0 | 0% | -ms | 0.0 |
| clash-s/clash-s.github.io | 31 | 0 | 0% | -ms | 0.0 |
| JHC000abc/ProxyParseForSing-box | 2 | 0 | 0% | -ms | 0.0 |
| HotDrify/drifyconfigs | 3 | 0 | 0% | -ms | 0.0 |
| … | 共 27 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（24 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.229.234.50:8443` | ss | 511ms | hello-world-1989/cn-news |
| `3.36.94.245:8443` | ss | 844ms | hello-world-1989/cn-news |
| `178.17.58.55:443` | hysteria2 | 973ms | rtwo2/FastNodes |
| `pdmv4.xiaoyan.io:16648` | vmess | 1064ms | SoliSpirit/v2ray-configs |
| `202.50.253.90:19999` | ss | 1083ms | SoliSpirit/v2ray-configs |
| `p6-olduser.linuxlh.xin:16641` | vmess | 1113ms | SoliSpirit/v2ray-configs |
| `202.50.253.27:19999` | ss | 1154ms | SoliSpirit/v2ray-configs |
| `136.148.83.70:443` | vless | 1301ms | 0xRadikal/Free-v2ray-Configs |
| `136.148.83.69:443` | hysteria2 | 1341ms | HamoonSoleimani/Pr0xySh4rk |
| `194.26.229.207:4100` | vless | 1485ms | rekt0ro/ProxyRift |
| `31.59.117.50:443` | hysteria2 | 1506ms | FLAT447/v2ray-lists |
| `byr3a.xiaoyan.io:16622` | vmess | 1641ms | SoliSpirit/v2ray-configs |
| `pdmv4.xiaoyan.io:16618` | vmess | 1642ms | rekt0ro/ProxyRift |
| `146.75.59.186:443` | trojan | 1792ms | SoliSpirit/v2ray-configs |
| `93.152.217.175:443` | vless | 2493ms | 10Dream/sub-mod |
| `202.50.253.36:19999` | ss | 2619ms | SoliSpirit/v2ray-configs |
| `202.50.253.54:19999` | ss | 2628ms | SoliSpirit/v2ray-configs |
| `202.50.253.81:19999` | ss | 2647ms | SoliSpirit/v2ray-configs |
| `kraw-pl-1.fantoff.online:443` | hysteria2 | 2916ms | rekt0ro/ProxyRift |
| `starlink-ft.251313.xyz:443` | hysteria2 | 3106ms | aviamastersgh/vpn-free-russia |
| `5.53.124.50:2087` | trojan | 3178ms | rekt0ro/ProxyRift |
| `5.53.124.50:2053` | trojan | 3353ms | whoahaow/rjsxrd |
| `168.113.253.164:443` | vless | 3356ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 3715ms | WhiteDNS/WhiteVPN |

#### xray（63 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.36.94.245:443` | vless | 499ms | hello-world-1989/cn-news |
| `3.36.94.245:8443` | ss | 540ms | hello-world-1989/cn-news |
| `13.229.234.50:8443` | ss | 633ms | hello-world-1989/cn-news |
| `85.189.89.182:20086` | vless | 710ms | 0xRadikal/Free-v2ray-Configs |
| `68.64.181.197:20086` | vless | 713ms | 0xRadikal/Free-v2ray-Configs |
| `18.175.121.118:443` | ss | 809ms | rekt0ro/ProxyRift |
| `85.189.67.107:20086` | vless | 878ms | 10Dream/sub-mod |
| `47.85.227.36:443` | ss | 882ms | 0xRadikal/Free-v2ray-Configs |
| `93.152.215.186:443` | vless | 1002ms | rekt0ro/ProxyRift |
| `nl7.maxleshax.icu:443` | vless | 1021ms | kasesm/Free-Config |
| `187.52.44.253:443` | vless | 1025ms | rekt0ro/ProxyRift |
| `31.57.185.32:80` | vless | 1087ms | rekt0ro/ProxyRift |
| `217.60.66.9:443` | vless | 1126ms | HamoonSoleimani/Pr0xySh4rk |
| `40.233.1.77:61503` | vless | 1162ms | 0xRadikal/Free-v2ray-Configs |
| `85.189.89.169:20086` | vless | 1165ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.18:19999` | ss | 1206ms | kasesm/Free-Config |
| `144.22.168.108:59319` | ss | 1242ms | rtwo2/FastNodes |
| `43.163.112.174:443` | vless | 1258ms | 0xRadikal/Free-v2ray-Configs |
| `136.148.83.70:443` | vless | 1278ms | 0xRadikal/Free-v2ray-Configs |
| `217.60.55.103:443` | vless | 1308ms | rekt0ro/ProxyRift |
| `31.59.117.50:443` | hysteria2 | 1409ms | FLAT447/v2ray-lists |
| `136.148.83.71:443` | vless | 1424ms | 0xRadikal/Free-v2ray-Configs |
| `158.220.95.242:443` | vless | 1447ms | HamoonSoleimani/Pr0xySh4rk |
| `48.102.138.190:443` | hysteria2 | 1464ms | rekt0ro/ProxyRift |
| `187.55.160.2:443` | vless | 1590ms | kasesm/Free-Config |
| `85.189.89.172:20086` | vless | 1619ms | 0xRadikal/Free-v2ray-Configs |
| `185.244.182.162:443` | vless | 1634ms | aviamastersgh/vpn-free-russia |
| `103.232.93.17:8443` | ss | 1677ms | 0xRadikal/Free-v2ray-Configs |
| `cvetidamam.growmart.site:443` | vless | 1708ms | grisha-seleznev/free-vless-keys-russia |
| `78.24.92.222:443` | vless | 1855ms | rekt0ro/ProxyRift |
| `pdmv4.xiaoyan.io:16618` | vmess | 1856ms | rekt0ro/ProxyRift |
| `85.193.90.187:443` | vless | 1944ms | kasesm/Free-Config |
| `kraw-pl-1.fantoff.online:443` | hysteria2 | 1992ms | rekt0ro/ProxyRift |
| `91.186.200.112:25813` | vless | 2048ms | FLAT447/v2ray-lists |
| `194.26.229.163:8443` | vless | 2077ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 2088ms | shabane/kamaji |
| `103.143.81.24:20086` | vless | 2129ms | 10Dream/sub-mod |
| `85.120.252.40:443` | vless | 2135ms | rekt0ro/ProxyRift |
| `151.241.128.146:4430` | vless | 2163ms | shabane/kamaji |
| `5.53.124.50:2053` | trojan | 2182ms | whoahaow/rjsxrd |
| … | 共 63 个 | | |

#### clash（25 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `43.163.112.174:443` | vless | 450ms | 0xRadikal/Free-v2ray-Configs |
| `13.229.234.50:8443` | ss | 554ms | hello-world-1989/cn-news |
| `3.36.94.245:8443` | ss | 658ms | hello-world-1989/cn-news |
| `129.151.82.249:61312` | ss | 770ms | 10Dream/sub-mod |
| `167.99.203.0:443` | vless | 847ms | WhiteDNS/WhiteVPN |
| `64.227.41.219:443` | vless | 1021ms | WhiteDNS/WhiteVPN |
| `13.141.36.127:443` | vless | 1101ms | sakha1370/OpenRay |
| `202.50.253.99:19999` | ss | 1117ms | WhiteDNS/WhiteVPN |
| `48.102.139.88:443` | hysteria2 | 1167ms | rekt0ro/ProxyRift |
| `136.148.83.70:443` | vless | 1222ms | 0xRadikal/Free-v2ray-Configs |
| `45.132.176.150:443` | vless | 1284ms | 0xRadikal/Free-v2ray-Configs |
| `31.59.117.50:443` | hysteria2 | 1309ms | FLAT447/v2ray-lists |
| `136.148.83.71:443` | vless | 1447ms | 0xRadikal/Free-v2ray-Configs |
| `48.102.139.122:443` | hysteria2 | 1452ms | rekt0ro/ProxyRift |
| `314fbcg.ee5.h1clayd.shop:443` | vless | 1544ms | rekt0ro/ProxyRift |
| `079b6et.ee5.h1clayd.shop:443` | vless | 1738ms | rekt0ro/ProxyRift |
| `starlink-ft.251313.xyz:443` | hysteria2 | 1775ms | aviamastersgh/vpn-free-russia |
| `kraw-pl-1.fantoff.online:443` | hysteria2 | 1805ms | rekt0ro/ProxyRift |
| `13.141.36.51:443` | vless | 1991ms | whoahaow/rjsxrd |
| `af48d6t.pl10.h1clayd.shop:443` | vless | 2245ms | whoahaow/rjsxrd |
| `85.120.252.40:443` | vless | 2415ms | rekt0ro/ProxyRift |
| `2.26.11.234:9543` | vless | 2603ms | rekt0ro/ProxyRift |
| `13.141.36.63:443` | vless | 3052ms | rekt0ro/ProxyRift |
| `hssvideo.fantoff.online:443` | hysteria2 | 3053ms | rekt0ro/ProxyRift |
| `mold.nxxzxaw.beer:443` | vless | 3476ms | rekt0ro/ProxyRift |

#### singbox（28 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `139.162.91.247:443` | vless | 449ms | sakha1370/OpenRay |
| `139.162.91.224:443` | vless | 451ms | sakha1370/OpenRay |
| `172.105.203.15:443` | vless | 467ms | sakha1370/OpenRay |
| `139.162.101.74:443` | vless | 528ms | sakha1370/OpenRay |
| `172.238.18.103:443` | vless | 533ms | sakha1370/OpenRay |
| `172.104.48.194:443` | vless | 564ms | sakha1370/OpenRay |
| `172.104.86.181:443` | vless | 571ms | aviamastersgh/vpn-free-russia |
| `167.99.203.0:443` | vless | 721ms | WhiteDNS/WhiteVPN |
| `64.227.41.219:443` | vless | 944ms | WhiteDNS/WhiteVPN |
| `48.102.136.233:443` | hysteria2 | 963ms | rekt0ro/ProxyRift |
| `48.102.139.88:443` | hysteria2 | 1271ms | rekt0ro/ProxyRift |
| `13.141.36.127:443` | vless | 1369ms | sakha1370/OpenRay |
| `31.59.117.50:443` | hysteria2 | 1572ms | FLAT447/v2ray-lists |
| `48.102.139.122:443` | hysteria2 | 1651ms | rekt0ro/ProxyRift |
| `079b6et.ee5.h1clayd.shop:443` | vless | 1992ms | rekt0ro/ProxyRift |
| `172.236.241.130:443` | vless | 2005ms | aviamastersgh/vpn-free-russia |
| `43.163.112.174:443` | vless | 2072ms | 0xRadikal/Free-v2ray-Configs |
| `mold.nxxzxaw.beer:443` | vless | 2123ms | rekt0ro/ProxyRift |
| `13.141.36.51:443` | vless | 2250ms | whoahaow/rjsxrd |
| `314fbcg.ee5.h1clayd.shop:443` | vless | 2355ms | rekt0ro/ProxyRift |
| `starlink-ft.251313.xyz:443` | hysteria2 | 2465ms | aviamastersgh/vpn-free-russia |
| `136.148.83.69:443` | hysteria2 | 2672ms | HamoonSoleimani/Pr0xySh4rk |
| `48.102.138.190:443` | hysteria2 | 2877ms | rekt0ro/ProxyRift |
| `f0d7aft.nl13.h1clayd.click:443` | vless | 2902ms | aviamastersgh/vpn-free-russia |
| `9030b9g.pl10.h1clayd.shop:443` | vless | 2978ms | rekt0ro/ProxyRift |
| `3.36.94.245:8443` | ss | 3007ms | hello-world-1989/cn-news |
| `af48d6t.pl10.h1clayd.shop:443` | vless | 3178ms | whoahaow/rjsxrd |
| `198.13.53.39:443` | vless | 3198ms | zhuhaiuk/free-nodes |

## 2026-11-22 22:51

- 预筛：TCP 连通 5561/5633 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 29/2511 = 1.2%（2026-11-21）→ 目标 30 个约需 2598，取 2500；xray 上次 56/1882 = 3.0%（2026-11-21）→ 目标 30 个约需 1008，取 1008；clash 上次 12/2402 = 0.5%（2026-11-21）→ 目标 30 个约需 6005，取 2500；singbox 上次 36/1671 = 2.2%（2026-11-21）→ 目标 30 个约需 1392，取 1392
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：44.5 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2510 | 23 | 0.9% | 7 | 13 | 2467 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1011 | 33 | 3.4% | 1 | 26 | 951 | 截断（上限 1008） | `nodes/available_xray.txt` |
| clash | 2504 | 21 | 0.8% | 0 | 33 | 2450 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 1393 | 14 | 1.0% | 0 | 28 | 1351 | 截断（上限 1392） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 23 | 2490 | 1% |
| v2ray | github | 5 | 23 | 22% |
| v2ray | x | 15 | 23 | 65% |
| v2ray | cloudflare | 17 | 23 | 74% |
| v2ray | youtube | 15 | 23 | 65% |
| xray | primary | 33 | 985 | 3% |
| xray | github | 15 | 33 | 45% |
| xray | x | 15 | 33 | 45% |
| xray | cloudflare | 18 | 33 | 55% |
| xray | youtube | 15 | 33 | 45% |
| clash | primary | 21 | 2458 | 1% |
| clash | github | 13 | 21 | 62% |
| clash | x | 12 | 21 | 57% |
| clash | cloudflare | 16 | 21 | 76% |
| clash | youtube | 8 | 21 | 38% |
| singbox | primary | 14 | 1353 | 1% |
| singbox | github | 8 | 14 | 57% |
| singbox | x | 4 | 14 | 29% |
| singbox | cloudflare | 7 | 14 | 50% |
| singbox | youtube | 8 | 14 | 57% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 20 | 14 | 0.99 | 6.97 |
| xray | 20 | 12 | 1.87 | 5.66 |
| clash | 20 | 13 | 3.21 | 9.57 |
| singbox | 14 | 11 | 0.62 | 7.45 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1818 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 648 |
| v2ray | 配置被内核拒绝（参数不符） | 13 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 7 |
| v2ray | 连接被重置 | 1 |
| xray | 连接超时 | 756 |
| xray | TLS 握手失败（证书/协议不匹配） | 125 |
| xray | 网络层失败 | 67 |
| xray | 配置被内核拒绝（参数不符） | 26 |
| xray | 连接被重置 | 3 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1742 |
| clash | TLS 握手失败（证书/协议不匹配） | 348 |
| clash | 网络层失败 | 347 |
| clash | 配置被内核拒绝（参数不符） | 33 |
| clash | 内核启动失败或超时 | 13 |
| singbox | 连接被重置 | 987 |
| singbox | TLS 握手失败（证书/协议不匹配） | 351 |
| singbox | 配置被内核拒绝（参数不符） | 28 |
| singbox | 内核启动失败或超时 | 12 |
| singbox | 认证失败（口令/UUID 不符） | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 208 | 9 | 14 | `pool/pool_v2ray.txt` |
| xray | 548 | 19 | 14 | `pool/pool_xray.txt` |
| clash | 335 | 19 | 2 | `pool/pool_clash.yaml` |
| singbox | 355 | 9 | 5 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| HamoonSoleimani/Pr0xySh4rk | 4 | 3 | 75% | 2715ms | 66.2 |
| WhiteDNS/WhiteVPN | 3 | 2 | 67% | 1424ms | 68.1 |
| HotDrify/drifyconfigs | 16 | 3 | 19% | 1698ms | 32.9 |
| hello-world-1989/cn-news | 11 | 2 | 18% | 2260ms | 29.2 |
| shabane/kamaji | 138 | 21 | 15% | 1930ms | 29.1 |
| zhuhaiuk/free-nodes | 20 | 3 | 15% | 2610ms | 24.8 |
| ZendanTeam/SS44-sub | 33 | 3 | 9% | 2829ms | 19.4 |
| rekt0ro/ProxyRift | 310 | 22 | 7% | 2057ms | 22.6 |
| Areral/ScarletDevil | 190 | 12 | 6% | 2052ms | 22.1 |
| JHC000abc/ProxyParseForSing-box | 48 | 3 | 6% | 1178ms | 27.3 |
| FLAT447/v2ray-lists | 66 | 1 | 2% | 2390ms | 16.7 |
| MohammadBahemmat/V2ray-Collector | 444 | 6 | 1% | 2015ms | 18.9 |
| sakha1370/OpenRay | 1039 | 4 | 0% | 2076ms | 17.8 |
| whoahaow/rjsxrd | 374 | 1 | 0% | 3093ms | 11.6 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 388 | 1 | 0% | 2157ms | 17.2 |
| kasesm/Free-Config | 987 | 1 | 0% | 3359ms | 9.9 |
| rtwo2/FastNodes | 3032 | 3 | 0% | 1349ms | 22.0 |
| adiwzx/freenode | 76 | 0 | 0% | -ms | 0.0 |
| hysteria350/free-jichang | 27 | 0 | 0% | -ms | 0.0 |
| ermaozi01/free_clash_vpn | 19 | 0 | 0% | -ms | 0.0 |
| 0xRadikal/Free-v2ray-Configs | 19 | 0 | 0% | -ms | 0.0 |
| Mehinator/Derafsh | 33 | 0 | 0% | -ms | 0.0 |
| igareck/vpn-configs-for-russia | 113 | 0 | 0% | -ms | 0.0 |
| YawStar/Proxy-Hunter | 8 | 0 | 0% | -ms | 0.0 |
| cbusifabcap/daily_free_vpn | 12 | 0 | 0% | -ms | 0.0 |
| … | 共 27 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（23 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.99:19999` | ss | 1280ms | zhuhaiuk/free-nodes |
| `194.26.229.207:4100` | vless | 1344ms | Areral/ScarletDevil |
| `103.83.86.191:995` | ss | 1378ms | MohammadBahemmat/V2ray-Collector |
| `178.17.58.55:443` | hysteria2 | 1447ms | rtwo2/FastNodes |
| `194.26.229.207:2200` | vless | 1467ms | Areral/ScarletDevil |
| `146.70.82.42:995` | ss | 1475ms | MohammadBahemmat/V2ray-Collector |
| `202.50.253.54:19999` | ss | 1513ms | shabane/kamaji |
| `202.50.253.63:19999` | ss | 1691ms | shabane/kamaji |
| `202.50.253.81:19999` | ss | 1774ms | shabane/kamaji |
| `136.148.83.69:443` | vless | 2008ms | MohammadBahemmat/V2ray-Collector |
| `202.50.253.36:19999` | ss | 2012ms | ZendanTeam/SS44-sub |
| `104.37.215.74:30004` | vmess | 2043ms | rtwo2/FastNodes |
| `202.50.253.45:19999` | ss | 2100ms | MohammadBahemmat/V2ray-Collector |
| `48.102.173.24:444` | vless | 2226ms | shabane/kamaji |
| `accessfooter.cleanfoodshop.org:443` | vless | 2457ms | rekt0ro/ProxyRift |
| `161.114.15.215:30502` | trojan | 2574ms | rekt0ro/ProxyRift |
| `31.76.3.51:443` | vless | 2980ms | rekt0ro/ProxyRift |
| `202.50.253.90:19999` | ss | 3038ms | shabane/kamaji |
| `48.102.173.125:444` | vless | 3105ms | shabane/kamaji |
| `201.51.12.98:443` | vless | 3122ms | ZendanTeam/SS44-sub |
| `vps3.nemnogogo.com:443` | vless | 3300ms | shabane/kamaji |
| `202.50.253.72:19999` | ss | 3585ms | zhuhaiuk/free-nodes |
| `54.179.142.35:8443` | ss | 3758ms | hello-world-1989/cn-news |

#### xray（33 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `18.156.128.31:443` | ss | 695ms | rekt0ro/ProxyRift |
| `54.179.142.35:8443` | ss | 762ms | hello-world-1989/cn-news |
| `217.60.66.9:443` | vless | 907ms | rekt0ro/ProxyRift |
| `163.245.42.56:443` | vless | 1011ms | shabane/kamaji |
| `202.50.253.81:19999` | ss | 1015ms | shabane/kamaji |
| `48.102.206.180:9443` | vless | 1048ms | shabane/kamaji |
| `176.109.108.17:443` | vless | 1297ms | rekt0ro/ProxyRift |
| `31.56.18.208:443` | vless | 1389ms | sakha1370/OpenRay |
| `153.80.22.106:443` | vless | 1406ms | shabane/kamaji |
| `116.213.43.43:11102` | vless | 1421ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.27:19999` | ss | 1495ms | shabane/kamaji |
| `146.70.82.42:995` | ss | 1498ms | MohammadBahemmat/V2ray-Collector |
| `45.88.177.79:8443` | vless | 1529ms | HotDrify/drifyconfigs |
| `48.102.205.89:22444` | vless | 1560ms | shabane/kamaji |
| `48.102.173.24:444` | vless | 1561ms | shabane/kamaji |
| `hermani.loknietotop.digital:443` | vless | 1645ms | rekt0ro/ProxyRift |
| `168.113.253.178:443` | vless | 1860ms | HotDrify/drifyconfigs |
| `92.5.156.71:59924` | ss | 1896ms | WhiteDNS/WhiteVPN |
| `us12.h1cloud.net:25155` | vless | 2157ms | R3ZARAHIMI/tg-v2ray-configs-every2h |
| `sclass-00.catcat321.com:20123` | trojan | 2348ms | Areral/ScarletDevil |
| `83.171.241.182:25155` | vless | 2440ms | sakha1370/OpenRay |
| `168.113.252.11:443` | hysteria2 | 2556ms | HamoonSoleimani/Pr0xySh4rk |
| `202.50.253.63:19999` | ss | 2782ms | shabane/kamaji |
| `6b878dx.nl24.h1clayd.shop:443` | vless | 2866ms | sakha1370/OpenRay |
| `202.50.253.99:19999` | ss | 2966ms | zhuhaiuk/free-nodes |
| `accessfooter.cleanfoodshop.org:443` | vless | 3019ms | rekt0ro/ProxyRift |
| `31.76.3.51:443` | vless | 3148ms | rekt0ro/ProxyRift |
| `202.50.253.54:19999` | ss | 3155ms | shabane/kamaji |
| `sclass-c1.catcat321.com:20051` | trojan | 3353ms | ZendanTeam/SS44-sub |
| `2.26.251.236:443` | vless | 3353ms | shabane/kamaji |
| `153.56.230.77:25155` | vless | 3359ms | kasesm/Free-Config |
| `202.50.253.45:19999` | ss | 3633ms | MohammadBahemmat/V2ray-Collector |
| `sw100.marshonet.store:8228` | trojan | 4481ms | rekt0ro/ProxyRift |

#### clash（21 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `138.2.86.205:443` | vless | 557ms | rtwo2/FastNodes |
| `win2loxfde0203.gggrelay.org:64006` | vless | 675ms | rekt0ro/ProxyRift |
| `92.5.156.71:59924` | ss | 953ms | WhiteDNS/WhiteVPN |
| `163.245.42.56:443` | vless | 960ms | shabane/kamaji |
| `34.243.204.20:443` | ss | 972ms | rekt0ro/ProxyRift |
| `163.245.42.87:443` | vless | 1066ms | shabane/kamaji |
| `191.217.253.12:443` | vless | 1140ms | rekt0ro/ProxyRift |
| `176.109.108.17:443` | vless | 1215ms | rekt0ro/ProxyRift |
| `168.113.252.11:443` | hysteria2 | 1227ms | HamoonSoleimani/Pr0xySh4rk |
| `83.217.201.82:443` | vless | 1278ms | shabane/kamaji |
| `116.213.43.43:11102` | vless | 1283ms | JHC000abc/ProxyParseForSing-box |
| `178.214.125.2:443` | vless | 1356ms | rekt0ro/ProxyRift |
| `191.217.215.228:2096` | vless | 1607ms | sakha1370/OpenRay |
| `168.113.253.178:443` | vless | 1706ms | HotDrify/drifyconfigs |
| `43.103.2.53:443` | hysteria2 | 2000ms | Areral/ScarletDevil |
| `31.76.3.51:443` | vless | 2519ms | rekt0ro/ProxyRift |
| `m1.config7x.kz.ci:26206` | hysteria2 | 2836ms | Areral/ScarletDevil |
| `accessfooter.cleanfoodshop.org:443` | vless | 2897ms | rekt0ro/ProxyRift |
| `177.3.252.240:8443` | vless | 2941ms | rekt0ro/ProxyRift |
| `191.217.244.190:443` | vless | 3093ms | whoahaow/rjsxrd |
| `136.234.9.19:443` | vless | 3120ms | Areral/ScarletDevil |

#### singbox（14 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `172.104.48.194:443` | vless | 648ms | Areral/ScarletDevil |
| `116.213.43.43:11102` | vless | 829ms | JHC000abc/ProxyParseForSing-box |
| `172.233.129.172:443` | vless | 1408ms | Areral/ScarletDevil |
| `accessfooter.cleanfoodshop.org:443` | vless | 1736ms | rekt0ro/ProxyRift |
| `31.76.3.51:443` | vless | 1856ms | rekt0ro/ProxyRift |
| `172.233.142.149:443` | vless | 1915ms | Areral/ScarletDevil |
| `172.236.233.130:443` | vless | 2077ms | Areral/ScarletDevil |
| `191.217.215.186:2053` | vless | 2199ms | shabane/kamaji |
| `161.114.15.215:30502` | trojan | 2270ms | rekt0ro/ProxyRift |
| `136.234.9.19:443` | vless | 2324ms | Areral/ScarletDevil |
| `136.234.36.146:443` | vless | 2390ms | FLAT447/v2ray-lists |
| `193.23.202.17:443` | vless | 2467ms | rekt0ro/ProxyRift |
| `139.162.20.241:443` | vless | 3140ms | Areral/ScarletDevil |
| `168.113.252.11:443` | hysteria2 | 4362ms | HamoonSoleimani/Pr0xySh4rk |

## 2026-11-21 23:10

- 预筛：TCP 连通 8443/8558 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 5/1781 = 0.3%（2026-11-20）→ 目标 30 个约需 10686，取 2500；xray 上次 16/1003 = 1.6%（2026-11-20）→ 目标 30 个约需 1881，取 1881；clash 上次 16/1279 = 1.3%（2026-11-20）→ 目标 30 个约需 2398，取 2398；singbox 上次 18/1002 = 1.8%（2026-11-20）→ 目标 30 个约需 1670，取 1670
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：56.0 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2511 | 29 | 1.2% | 10 | 14 | 2458 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1882 | 56 | 3.0% | 5 | 5 | 1816 | 截断（上限 1881） | `nodes/available_xray.txt` |
| clash | 2402 | 12 | 0.5% | 0 | 29 | 2361 | 截断（上限 2398） | `nodes/available_clash.yaml` |
| singbox | 1671 | 36 | 2.2% | 0 | 28 | 1607 | 截断（上限 1670） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 29 | 2478 | 1% |
| v2ray | github | 16 | 29 | 55% |
| v2ray | x | 18 | 29 | 62% |
| v2ray | cloudflare | 19 | 29 | 66% |
| v2ray | youtube | 25 | 29 | 86% |
| xray | primary | 56 | 1669 | 3% |
| xray | github | 33 | 56 | 59% |
| xray | x | 39 | 56 | 70% |
| xray | cloudflare | 39 | 56 | 70% |
| xray | youtube | 42 | 56 | 75% |
| clash | primary | 12 | 1575 | 1% |
| clash | github | 9 | 12 | 75% |
| clash | x | 10 | 12 | 83% |
| clash | cloudflare | 8 | 12 | 67% |
| clash | youtube | 9 | 12 | 75% |
| singbox | primary | 36 | 1468 | 2% |
| singbox | github | 19 | 36 | 53% |
| singbox | x | 26 | 36 | 72% |
| singbox | cloudflare | 27 | 36 | 75% |
| singbox | youtube | 26 | 36 | 72% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 17 | 12 | 0.68 | 11.83 |
| xray | 20 | 15 | 4.29 | 13.24 |
| clash | 12 | 10 | 0.56 | 5.07 |
| singbox | 20 | 14 | 4.67 | 12.5 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1852 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 595 |
| v2ray | 配置被内核拒绝（参数不符） | 14 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 10 |
| v2ray | 内核启动失败或超时 | 9 |
| v2ray | 连接被重置 | 2 |
| xray | 连接超时 | 916 |
| xray | TLS 握手失败（证书/协议不匹配） | 541 |
| xray | 内核启动失败或超时 | 204 |
| xray | 网络层失败 | 144 |
| xray | 连接被重置 | 11 |
| xray | 该内核不支持（协议/传输/加密/插件） | 5 |
| xray | 配置被内核拒绝（参数不符） | 5 |
| clash | 网络层失败 | 914 |
| clash | 内核启动失败或超时 | 798 |
| clash | 连接超时 | 487 |
| clash | TLS 握手失败（证书/协议不匹配） | 162 |
| clash | 配置被内核拒绝（参数不符） | 29 |
| singbox | 连接被重置 | 998 |
| singbox | TLS 握手失败（证书/协议不匹配） | 428 |
| singbox | 内核启动失败或超时 | 175 |
| singbox | 配置被内核拒绝（参数不符） | 28 |
| singbox | 网络层失败 | 6 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 215 | 15 | 14 | `pool/pool_v2ray.txt` |
| xray | 573 | 44 | 12 | `pool/pool_xray.txt` |
| clash | 327 | 7 | 5 | `pool/pool_clash.yaml` |
| singbox | 355 | 19 | 17 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| zhuhaiuk/free-nodes | 19 | 7 | 37% | 2945ms | 38.1 |
| hello-world-1989/cn-news | 14 | 4 | 29% | 1823ms | 39.1 |
| Areral/ScarletDevil | 118 | 24 | 20% | 1956ms | 32.5 |
| rekt0ro/ProxyRift | 190 | 38 | 20% | 1991ms | 32.1 |
| JHC000abc/ProxyParseForSing-box | 16 | 3 | 19% | 2190ms | 30.0 |
| VoroninaYanina/free-nodes | 36 | 6 | 17% | 2660ms | 25.7 |
| FLAT447/v2ray-lists | 64 | 3 | 5% | 1574ms | 23.8 |
| kasesm/Free-Config | 1306 | 44 | 3% | 2421ms | 17.8 |
| Mehinator/Derafsh | 38 | 1 | 3% | 2743ms | 15.4 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 251 | 1 | 0% | 3441ms | 9.6 |
| rtwo2/FastNodes | 1307 | 2 | 0% | 1698ms | 19.9 |
| Andy181-github/Autoscrapefreenodes | 1306 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 1306 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 658 | 0 | 0% | -ms | 0.0 |
| 10Dream/sub-mod | 1305 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 425 | 0 | 0% | -ms | 0.0 |
| ermaozi01/free_clash_vpn | 2 | 0 | 0% | -ms | 0.0 |
| igareck/vpn-configs-for-russia | 29 | 0 | 0% | -ms | 0.0 |
| 0xRadikal/Free-v2ray-Configs | 22 | 0 | 0% | -ms | 0.0 |
| cbusifabcap/daily_free_vpn | 7 | 0 | 0% | -ms | 0.0 |
| Maskkost93/kizyak-vpn-4.0 | 42 | 0 | 0% | -ms | 0.0 |
| whoahaow/rjsxrd | 1 | 0 | 0% | -ms | 0.0 |
| NiREvil/vless | 1 | 0 | 0% | -ms | 0.0 |
| HamoonSoleimani/Pr0xySh4rk | 3 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（29 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `54.255.214.149:8443` | ss | 839ms | hello-world-1989/cn-news |
| `62.144.51.95:443` | vless | 843ms | kasesm/Free-Config |
| `152.53.120.90:50955` | vless | 914ms | rekt0ro/ProxyRift |
| `54.36.102.152:2083` | vless | 1213ms | Areral/ScarletDevil |
| `ikr200.zxom.eu.org:20045` | trojan | 1337ms | rekt0ro/ProxyRift |
| `194.26.229.207:2200` | vless | 1456ms | Areral/ScarletDevil |
| `202.50.253.63:19999` | ss | 1510ms | kasesm/Free-Config |
| `194.26.229.207:4100` | vless | 1552ms | Areral/ScarletDevil |
| `185.175.45.4:443` | hysteria2 | 1747ms | FLAT447/v2ray-lists |
| `192.74.236.148:30004` | vmess | 1754ms | kasesm/Free-Config |
| `202.50.253.18:19999` | ss | 1784ms | kasesm/Free-Config |
| `202.50.253.90:19999` | ss | 1970ms | kasesm/Free-Config |
| `178.17.58.55:443` | hysteria2 | 2037ms | rtwo2/FastNodes |
| `48.102.173.24:444` | vless | 2164ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.54:19999` | ss | 2326ms | kasesm/Free-Config |
| `202.50.253.99:19999` | ss | 2451ms | kasesm/Free-Config |
| `202.50.253.27:19999` | ss | 2496ms | kasesm/Free-Config |
| `v1us9.stablenode.cloud:24413` | trojan | 2497ms | VoroninaYanina/free-nodes |
| `202.50.253.45:19999` | ss | 2498ms | kasesm/Free-Config |
| `168.113.252.11:443` | hysteria2 | 2584ms | Areral/ScarletDevil |
| `v1us9.stablenode.cloud:24421` | trojan | 2663ms | VoroninaYanina/free-nodes |
| `nl-next.mediastvor.cc:443` | vless | 2669ms | rekt0ro/ProxyRift |
| `31.177.111.107:443` | vless | 2925ms | rekt0ro/ProxyRift |
| `v1us9.stablenode.cloud:24422` | trojan | 3314ms | VoroninaYanina/free-nodes |
| `162.159.160.117:2083` | vless | 3423ms | kasesm/Free-Config |
| `43.201.17.144:8443` | ss | 3500ms | hello-world-1989/cn-news |
| `202.50.253.72:19999` | ss | 3951ms | kasesm/Free-Config |
| `202.50.253.36:19999` | ss | 5285ms | zhuhaiuk/free-nodes |
| `202.50.253.81:19999` | ss | 5295ms | zhuhaiuk/free-nodes |

#### xray（56 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `18.156.128.31:443` | ss | 939ms | rekt0ro/ProxyRift |
| `202.50.253.36:19999` | ss | 1156ms | zhuhaiuk/free-nodes |
| `31.59.150.180:443` | vless | 1191ms | rekt0ro/ProxyRift |
| `13.141.51.100:25700` | vless | 1199ms | kasesm/Free-Config |
| `161.33.20.255:8880` | vmess | 1227ms | rekt0ro/ProxyRift |
| `54.255.214.149:8443` | ss | 1250ms | hello-world-1989/cn-news |
| `89.125.175.204:8443` | vless | 1251ms | rekt0ro/ProxyRift |
| `31.77.28.8:443` | vless | 1253ms | rekt0ro/ProxyRift |
| `84.54.58.149:443` | vless | 1331ms | rekt0ro/ProxyRift |
| `70.34.211.236:40118` | vless | 1332ms | rekt0ro/ProxyRift |
| `153.80.22.106:443` | vless | 1389ms | rekt0ro/ProxyRift |
| `208.76.223.30:40118` | vless | 1402ms | rekt0ro/ProxyRift |
| `45.63.115.136:46122` | vless | 1431ms | rekt0ro/ProxyRift |
| `83.217.201.82:443` | vless | 1543ms | kasesm/Free-Config |
| `nl-next.mediastvor.cc:443` | vless | 1555ms | rekt0ro/ProxyRift |
| `servhostdead2.5gvpn.pw:2053` | vless | 1596ms | rekt0ro/ProxyRift |
| `168.113.254.217:443` | vless | 1599ms | rekt0ro/ProxyRift |
| `13.143.187.220:443` | vless | 1620ms | kasesm/Free-Config |
| `109.107.189.69:8443` | vless | 1631ms | kasesm/Free-Config |
| `43.201.17.144:8443` | ss | 1703ms | hello-world-1989/cn-news |
| `202.50.253.81:19999` | ss | 1754ms | zhuhaiuk/free-nodes |
| `151.241.128.46:443` | vless | 1769ms | Areral/ScarletDevil |
| `45.132.179.90:443` | vless | 1814ms | rekt0ro/ProxyRift |
| `136.148.83.69:443` | vless | 1880ms | kasesm/Free-Config |
| `193.233.89.130:8443` | vless | 1904ms | kasesm/Free-Config |
| `31.177.111.107:443` | vless | 1916ms | rekt0ro/ProxyRift |
| `158.220.95.242:443` | vless | 1949ms | rekt0ro/ProxyRift |
| `202.50.253.90:19999` | ss | 1998ms | kasesm/Free-Config |
| `212.109.193.194:2096` | vless | 2072ms | kasesm/Free-Config |
| `vps3.nemnogogo.com:443` | vless | 2122ms | zhuhaiuk/free-nodes |
| `132.243.67.124:25389` | vless | 2240ms | rekt0ro/ProxyRift |
| `fi-hel-hostvds-01.cccpbot.fuck-rkn.xyz:443` | vless | 2272ms | rekt0ro/ProxyRift |
| `202.50.253.45:19999` | ss | 2347ms | kasesm/Free-Config |
| `202.50.253.18:19999` | ss | 2435ms | kasesm/Free-Config |
| `202.50.253.54:19999` | ss | 2446ms | kasesm/Free-Config |
| `8.209.117.187:443` | ss | 2487ms | rekt0ro/ProxyRift |
| `free.fugui.lol:19482` | vless | 2538ms | kasesm/Free-Config |
| `201.51.12.98:443` | vless | 2594ms | zhuhaiuk/free-nodes |
| `202.50.253.99:19999` | ss | 2672ms | kasesm/Free-Config |
| `178.17.53.154:48982` | vless | 2757ms | kasesm/Free-Config |
| … | 共 56 个 | | |

#### clash（12 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `ikr200.zxom.eu.org:20045` | trojan | 956ms | rekt0ro/ProxyRift |
| `202.50.253.27:19999` | ss | 1251ms | kasesm/Free-Config |
| `109.104.153.43:33336` | ssr | 1360ms | rtwo2/FastNodes |
| `185.175.45.4:443` | hysteria2 | 1576ms | FLAT447/v2ray-lists |
| `109.107.189.69:8443` | vless | 1688ms | kasesm/Free-Config |
| `193.233.89.130:8443` | vless | 1841ms | kasesm/Free-Config |
| `v1us9.stablenode.cloud:24421` | trojan | 1928ms | VoroninaYanina/free-nodes |
| `202.50.253.81:19999` | ss | 2411ms | zhuhaiuk/free-nodes |
| `135.106.208.37:443` | vless | 2664ms | Areral/ScarletDevil |
| `95.182.89.242:8443` | trojan | 2743ms | Mehinator/Derafsh |
| `v1us9.stablenode.cloud:24413` | trojan | 2997ms | VoroninaYanina/free-nodes |
| `136.234.9.19:443` | vless | 4165ms | kasesm/Free-Config |

#### singbox（36 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `172.104.48.194:443` | vless | 547ms | Areral/ScarletDevil |
| `139.162.101.74:443` | vless | 628ms | Areral/ScarletDevil |
| `161.33.20.255:8880` | vmess | 689ms | rekt0ro/ProxyRift |
| `139.162.91.224:443` | vless | 777ms | Areral/ScarletDevil |
| `172.238.18.103:443` | vless | 829ms | Areral/ScarletDevil |
| `139.162.91.247:443` | vless | 853ms | Areral/ScarletDevil |
| `ikr200.zxom.eu.org:20045` | trojan | 923ms | rekt0ro/ProxyRift |
| `54.36.102.152:2083` | vless | 1116ms | Areral/ScarletDevil |
| `202.50.253.63:19999` | ss | 1328ms | kasesm/Free-Config |
| `191.217.253.12:443` | vless | 1398ms | FLAT447/v2ray-lists |
| `194.26.229.207:4100` | vless | 1408ms | Areral/ScarletDevil |
| `109.107.189.69:8443` | vless | 1455ms | kasesm/Free-Config |
| `194.26.229.207:2200` | vless | 1483ms | Areral/ScarletDevil |
| `192.204.58.87:2053` | vmess | 1541ms | JHC000abc/ProxyParseForSing-box |
| `48.102.205.89:22444` | vless | 1634ms | Areral/ScarletDevil |
| `83.217.201.82:443` | vless | 1660ms | kasesm/Free-Config |
| `172.236.231.45:443` | vless | 1844ms | Areral/ScarletDevil |
| `104.171.133.209:443` | vless | 1906ms | kasesm/Free-Config |
| `152.53.120.90:50955` | vless | 2109ms | rekt0ro/ProxyRift |
| `192.74.236.148:30004` | vmess | 2118ms | kasesm/Free-Config |
| `servhostdead2.5gvpn.pw:2053` | vless | 2442ms | rekt0ro/ProxyRift |
| `48.103.230.81:443` | vless | 2540ms | Areral/ScarletDevil |
| `v1us9.stablenode.cloud:24421` | trojan | 2558ms | VoroninaYanina/free-nodes |
| `151.241.128.46:443` | vless | 2669ms | Areral/ScarletDevil |
| `48.102.173.24:444` | vless | 2865ms | JHC000abc/ProxyParseForSing-box |
| `47.254.128.109:443` | ss | 3060ms | kasesm/Free-Config |
| `202.50.253.90:19999` | ss | 3076ms | kasesm/Free-Config |
| `api.floweroom.vip:443` | vless | 3107ms | rekt0ro/ProxyRift |
| `89.124.122.19:443` | vless | 3145ms | Areral/ScarletDevil |
| `13.141.51.2:443` | vless | 3209ms | Areral/ScarletDevil |
| `136.148.83.69:443` | vless | 3263ms | kasesm/Free-Config |
| `153.56.230.6:443` | vless | 3270ms | Areral/ScarletDevil |
| `202.50.253.45:19999` | ss | 3326ms | kasesm/Free-Config |
| `detun.primesell.ir:3535` | vless | 3441ms | R3ZARAHIMI/tg-v2ray-configs-every2h |
| `13.143.187.220:443` | vless | 3682ms | kasesm/Free-Config |
| `202.50.253.27:19999` | ss | 4152ms | kasesm/Free-Config |

## 2026-11-20 22:34

- 预筛：TCP 连通 7211/7548 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 22/1298 = 1.7%（2026-11-19）→ 目标 30 个约需 1770，取 1770；xray 上次 24/802 = 3.0%（2026-11-19）→ 目标 30 个约需 1002，取 1002；clash 上次 19/807 = 2.4%（2026-11-19）→ 目标 30 个约需 1274，取 1274；singbox 上次 29/803 = 3.6%（2026-11-19）→ 目标 30 个约需 831，取 1000
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：27.6 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 1781 | 5 | 0.3% | 11 | 7 | 1758 | 截断（上限 1770） | `nodes/available_v2ray.txt` |
| xray | 1003 | 16 | 1.6% | 1 | 28 | 958 | 截断（上限 1002） | `nodes/available_xray.txt` |
| clash | 1279 | 16 | 1.3% | 0 | 38 | 1225 | 截断（上限 1274） | `nodes/available_clash.yaml` |
| singbox | 1002 | 18 | 1.8% | 0 | 23 | 961 | 截断（上限 1000） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 5 | 1763 | 0% |
| v2ray | github | 4 | 5 | 80% |
| v2ray | x | 3 | 5 | 60% |
| v2ray | cloudflare | 3 | 5 | 60% |
| v2ray | youtube | 3 | 5 | 60% |
| xray | primary | 16 | 975 | 2% |
| xray | github | 11 | 16 | 69% |
| xray | x | 12 | 16 | 75% |
| xray | cloudflare | 13 | 16 | 81% |
| xray | youtube | 10 | 16 | 62% |
| clash | primary | 16 | 1241 | 1% |
| clash | github | 14 | 16 | 88% |
| clash | x | 13 | 16 | 81% |
| clash | cloudflare | 12 | 16 | 75% |
| clash | youtube | 11 | 16 | 69% |
| singbox | primary | 18 | 979 | 2% |
| singbox | github | 11 | 18 | 61% |
| singbox | x | 13 | 18 | 72% |
| singbox | cloudflare | 13 | 18 | 72% |
| singbox | youtube | 12 | 18 | 67% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 5 | 4 | 4.41 | 5.65 |
| xray | 16 | 13 | 0.94 | 5.68 |
| clash | 16 | 10 | 1.68 | 4.1 |
| singbox | 18 | 13 | 3.75 | 4.24 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1265 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 493 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 11 |
| v2ray | 配置被内核拒绝（参数不符） | 7 |
| xray | 连接超时 | 721 |
| xray | TLS 握手失败（证书/协议不匹配） | 145 |
| xray | 网络层失败 | 83 |
| xray | 配置被内核拒绝（参数不符） | 28 |
| xray | 连接被重置 | 9 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 915 |
| clash | TLS 握手失败（证书/协议不匹配） | 262 |
| clash | 网络层失败 | 48 |
| clash | 配置被内核拒绝（参数不符） | 38 |
| singbox | 连接被重置 | 626 |
| singbox | TLS 握手失败（证书/协议不匹配） | 334 |
| singbox | 配置被内核拒绝（参数不符） | 23 |
| singbox | 认证失败（口令/UUID 不符） | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 205 | 4 | 1 | `pool/pool_v2ray.txt` |
| xray | 566 | 10 | 6 | `pool/pool_xray.txt` |
| clash | 338 | 14 | 2 | `pool/pool_clash.yaml` |
| singbox | 346 | 10 | 8 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| WhiteDNS/WhiteVPN | 6 | 1 | 17% | 804ms | 36.8 |
| JHC000abc/ProxyParseForSing-box | 117 | 14 | 12% | 2568ms | 23.0 |
| zhuhaiuk/free-nodes | 11 | 1 | 9% | 1451ms | 27.7 |
| Areral/ScarletDevil | 161 | 11 | 7% | 2648ms | 18.9 |
| ermaozi01/free_clash_vpn | 86 | 4 | 5% | 2885ms | 15.9 |
| 0xRadikal/Free-v2ray-Configs | 64 | 2 | 3% | 1524ms | 23.0 |
| rekt0ro/ProxyRift | 607 | 17 | 3% | 1887ms | 20.6 |
| igareck/vpn-configs-for-russia | 137 | 3 | 2% | 2296ms | 17.8 |
| clash-s/clash-s.github.io | 118 | 1 | 1% | 2011ms | 18.5 |
| rtwo2/FastNodes | 759 | 1 | 0% | 1153ms | 23.2 |
| ishalumi/proxy-node-collector | 759 | 0 | 0% | -ms | 0.0 |
| hello-world-1989/cn-news | 10 | 0 | 0% | -ms | 0.0 |
| shabane/kamaji | 30 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 759 | 0 | 0% | -ms | 0.0 |
| whoahaow/rjsxrd | 411 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 213 | 0 | 0% | -ms | 0.0 |
| 10Dream/sub-mod | 630 | 0 | 0% | -ms | 0.0 |
| Mehinator/Derafsh | 39 | 0 | 0% | -ms | 0.0 |
| MohammadBahemmat/V2ray-Collector | 69 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 56 | 0 | 0% | -ms | 0.0 |
| F0rc3Run/F0rc3Run | 4 | 0 | 0% | -ms | 0.0 |
| cbusifabcap/daily_free_vpn | 4 | 0 | 0% | -ms | 0.0 |
| FLAT447/v2ray-lists | 13 | 0 | 0% | -ms | 0.0 |
| YawStar/Proxy-Hunter | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（5 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `45.83.85.31:1080` | ss | 778ms | rekt0ro/ProxyRift |
| `178.17.58.55:443` | hysteria2 | 1153ms | rtwo2/FastNodes |
| `31.59.169.225:443` | hysteria2 | 3050ms | JHC000abc/ProxyParseForSing-box |
| `yngrfnubcecn.hostc.app:443` | vless | 3250ms | rekt0ro/ProxyRift |
| `168.113.254.247:443` | hysteria2 | 4015ms | JHC000abc/ProxyParseForSing-box |

#### xray（16 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `168.138.177.98:56927` | ss | 358ms | rekt0ro/ProxyRift |
| `18.156.128.31:443` | ss | 801ms | rekt0ro/ProxyRift |
| `31.59.179.215:443` | vless | 1119ms | rekt0ro/ProxyRift |
| `tg.skvoz-dpi.com:443` | vless | 1286ms | 0xRadikal/Free-v2ray-Configs |
| `45.83.85.31:1080` | ss | 1421ms | rekt0ro/ProxyRift |
| `31.59.169.225:443` | hysteria2 | 1802ms | JHC000abc/ProxyParseForSing-box |
| `31.59.116.20:443` | hysteria2 | 1902ms | igareck/vpn-configs-for-russia |
| `202.50.253.27:19999` | ss | 2011ms | clash-s/clash-s.github.io |
| `168.113.254.247:443` | hysteria2 | 2038ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.81:19999` | ss | 2419ms | JHC000abc/ProxyParseForSing-box |
| `177.1.193.28:443` | vless | 2445ms | rekt0ro/ProxyRift |
| `202.50.253.45:19999` | ss | 2588ms | JHC000abc/ProxyParseForSing-box |
| `89.117.172.45:443` | hysteria2 | 2758ms | rekt0ro/ProxyRift |
| `31.58.117.133:443` | hysteria2 | 2795ms | Areral/ScarletDevil |
| `pl9.h1cloud.net:25700` | vless | 2896ms | rekt0ro/ProxyRift |
| `202.50.253.54:19999` | ss | 4353ms | JHC000abc/ProxyParseForSing-box |

#### clash（16 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `18.156.128.31:443` | ss | 935ms | rekt0ro/ProxyRift |
| `104.171.135.229:443` | vless | 1259ms | JHC000abc/ProxyParseForSing-box |
| `31.59.169.225:443` | hysteria2 | 1383ms | JHC000abc/ProxyParseForSing-box |
| `176.98.176.60:443` | vless | 1451ms | zhuhaiuk/free-nodes |
| `89.169.2.136:443` | vless | 1763ms | 0xRadikal/Free-v2ray-Configs |
| `31.58.117.133:443` | hysteria2 | 1837ms | Areral/ScarletDevil |
| `89.117.172.45:443` | hysteria2 | 2209ms | rekt0ro/ProxyRift |
| `192.220.47.85:44441` | vmess | 2308ms | JHC000abc/ProxyParseForSing-box |
| `104.18.139.67:443` | vless | 2490ms | igareck/vpn-configs-for-russia |
| `31.59.116.20:443` | hysteria2 | 2497ms | igareck/vpn-configs-for-russia |
| `151.241.128.46:443` | vless | 2658ms | rekt0ro/ProxyRift |
| `168.113.254.183:443` | hysteria2 | 2750ms | Areral/ScarletDevil |
| `168.138.177.98:56927` | ss | 2796ms | rekt0ro/ProxyRift |
| `136.148.83.69:443` | hysteria2 | 2984ms | Areral/ScarletDevil |
| `168.113.254.247:443` | hysteria2 | 3045ms | JHC000abc/ProxyParseForSing-box |
| `13.143.187.220:443` | vless | 3985ms | JHC000abc/ProxyParseForSing-box |

#### singbox（18 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `146.190.21.145:443` | vless | 804ms | WhiteDNS/WhiteVPN |
| `18.156.128.31:443` | ss | 922ms | rekt0ro/ProxyRift |
| `31.59.169.225:443` | hysteria2 | 1650ms | JHC000abc/ProxyParseForSing-box |
| `31.58.117.133:443` | hysteria2 | 1768ms | Areral/ScarletDevil |
| `136.148.83.69:443` | hysteria2 | 1822ms | Areral/ScarletDevil |
| `151.241.128.46:443` | vless | 2036ms | rekt0ro/ProxyRift |
| `168.113.254.247:443` | hysteria2 | 2062ms | JHC000abc/ProxyParseForSing-box |
| `89.117.172.45:443` | hysteria2 | 2095ms | rekt0ro/ProxyRift |
| `139.180.221.53:443` | vless | 2517ms | ermaozi01/free_clash_vpn |
| `47.254.128.109:443` | ss | 2597ms | rekt0ro/ProxyRift |
| `172.236.241.130:443` | vless | 2680ms | ermaozi01/free_clash_vpn |
| `139.162.91.247:443` | vless | 2899ms | Areral/ScarletDevil |
| `103.29.68.232:443` | vless | 2974ms | Areral/ScarletDevil |
| `139.162.91.224:443` | vless | 2994ms | Areral/ScarletDevil |
| `172.105.203.15:443` | vless | 3001ms | ermaozi01/free_clash_vpn |
| `172.238.18.103:443` | vless | 3085ms | Areral/ScarletDevil |
| `172.66.0.1:8443` | vmess | 3219ms | Areral/ScarletDevil |
| `139.162.91.239:443` | vless | 3341ms | ermaozi01/free_clash_vpn |

## 2026-11-19 22:38

- 预筛：TCP 连通 8837/9084 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 19/813 = 2.3%（2026-11-18）→ 目标 30 个约需 1284，取 1284；xray 上次 38/803 = 4.7%（2026-11-18）→ 目标 30 个约需 634，取 800；clash 上次 35/808 = 4.3%（2026-11-18）→ 目标 30 个约需 693，取 800；singbox 上次 65/805 = 8.1%（2026-11-18）→ 目标 30 个约需 372，取 800
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：29.5 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 1298 | 22 | 1.7% | 7 | 2 | 1267 | 截断（上限 1284） | `nodes/available_v2ray.txt` |
| xray | 802 | 24 | 3.1% | 0 | 25 | 753 | 截断（上限 800） | `nodes/available_xray.txt` |
| clash | 807 | 19 | 2.5% | 0 | 37 | 751 | 截断（上限 800） | `nodes/available_clash.yaml` |
| singbox | 803 | 29 | 3.7% | 0 | 23 | 751 | 截断（上限 800） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 22 | 1289 | 2% |
| v2ray | github | 13 | 22 | 59% |
| v2ray | x | 15 | 22 | 68% |
| v2ray | cloudflare | 14 | 22 | 64% |
| v2ray | youtube | 14 | 22 | 64% |
| xray | primary | 24 | 777 | 3% |
| xray | github | 12 | 24 | 50% |
| xray | x | 20 | 24 | 83% |
| xray | cloudflare | 19 | 24 | 79% |
| xray | youtube | 16 | 24 | 67% |
| clash | primary | 19 | 770 | 2% |
| clash | github | 11 | 19 | 58% |
| clash | x | 12 | 19 | 63% |
| clash | cloudflare | 13 | 19 | 68% |
| clash | youtube | 12 | 19 | 63% |
| singbox | primary | 29 | 780 | 4% |
| singbox | github | 23 | 29 | 79% |
| singbox | x | 23 | 29 | 79% |
| singbox | cloudflare | 23 | 29 | 79% |
| singbox | youtube | 21 | 29 | 72% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 18 | 14 | 0.6 | 4.32 |
| xray | 20 | 14 | 0.86 | 3.51 |
| clash | 19 | 11 | 1.43 | 4.62 |
| singbox | 20 | 13 | 1.48 | 13.41 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 900 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 367 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 7 |
| v2ray | 配置被内核拒绝（参数不符） | 2 |
| xray | 连接超时 | 570 |
| xray | TLS 握手失败（证书/协议不匹配） | 111 |
| xray | 网络层失败 | 63 |
| xray | 配置被内核拒绝（参数不符） | 25 |
| xray | 连接被重置 | 9 |
| clash | 连接超时 | 573 |
| clash | TLS 握手失败（证书/协议不匹配） | 165 |
| clash | 配置被内核拒绝（参数不符） | 37 |
| clash | 网络层失败 | 13 |
| singbox | 连接被重置 | 525 |
| singbox | TLS 握手失败（证书/协议不匹配） | 226 |
| singbox | 配置被内核拒绝（参数不符） | 23 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 208 | 4 | 18 | `pool/pool_v2ray.txt` |
| xray | 577 | 13 | 11 | `pool/pool_xray.txt` |
| clash | 335 | 5 | 14 | `pool/pool_clash.yaml` |
| singbox | 350 | 5 | 24 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| zhuhaiuk/free-nodes | 21 | 15 | 71% | 1687ms | 69.9 |
| hello-world-1989/cn-news | 14 | 9 | 64% | 815ms | 70.1 |
| VoroninaYanina/free-nodes | 36 | 8 | 22% | 2712ms | 29.3 |
| JHC000abc/ProxyParseForSing-box | 97 | 20 | 21% | 2189ms | 31.3 |
| ermaozi01/free_clash_vpn | 79 | 10 | 13% | 1089ms | 32.3 |
| Areral/ScarletDevil | 85 | 10 | 12% | 2621ms | 22.5 |
| 0xRadikal/Free-v2ray-Configs | 223 | 10 | 4% | 1676ms | 23.1 |
| FLAT447/v2ray-lists | 23 | 1 | 4% | 976ms | 27.2 |
| igareck/vpn-configs-for-russia | 94 | 3 | 3% | 3134ms | 13.4 |
| rekt0ro/ProxyRift | 299 | 6 | 2% | 2226ms | 18.0 |
| sakha1370/OpenRay | 208 | 1 | 0% | 3525ms | 9.2 |
| rtwo2/FastNodes | 576 | 1 | 0% | 1041ms | 23.9 |
| 10Dream/sub-mod | 575 | 0 | 0% | -ms | 0.0 |
| shabane/kamaji | 44 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 576 | 0 | 0% | -ms | 0.0 |
| whoahaow/rjsxrd | 420 | 0 | 0% | -ms | 0.0 |
| Mehinator/Derafsh | 15 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 237 | 0 | 0% | -ms | 0.0 |
| MohammadBahemmat/V2ray-Collector | 46 | 0 | 0% | -ms | 0.0 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | 24 | 0 | 0% | -ms | 0.0 |
| Maskkost93/kizyak-vpn-4.0 | 1 | 0 | 0% | -ms | 0.0 |
| ProblemTheCode/SylphNet-public | 3 | 0 | 0% | -ms | 0.0 |
| F0rc3Run/F0rc3Run | 2 | 0 | 0% | -ms | 0.0 |
| HotDrify/drifyconfigs | 2 | 0 | 0% | -ms | 0.0 |
| HamoonSoleimani/Pr0xySh4rk | 3 | 0 | 0% | -ms | 0.0 |
| … | 共 27 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（22 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `43.203.123.202:8443` | ss | 742ms | hello-world-1989/cn-news |
| `13.229.87.193:8443` | ss | 864ms | hello-world-1989/cn-news |
| `202.50.253.90:19999` | ss | 976ms | FLAT447/v2ray-lists |
| `178.17.58.55:443` | hysteria2 | 1041ms | rtwo2/FastNodes |
| `202.50.253.36:19999` | ss | 1049ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.54:19999` | ss | 1434ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.45:19999` | ss | 1645ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.81:19999` | ss | 1721ms | JHC000abc/ProxyParseForSing-box |
| `vps3.nemnogogo.com:443` | vless | 1762ms | zhuhaiuk/free-nodes |
| `147.45.175.81:443` | vless | 1844ms | Areral/ScarletDevil |
| `202.50.253.18:19999` | ss | 2086ms | JHC000abc/ProxyParseForSing-box |
| `xsru1.ddnsfree.com:443` | vless | 2087ms | Areral/ScarletDevil |
| `202.50.253.63:19999` | ss | 2137ms | ermaozi01/free_clash_vpn |
| `201.51.12.98:443` | vless | 2222ms | zhuhaiuk/free-nodes |
| `v1us9.stablenode.cloud:24413` | trojan | 2423ms | VoroninaYanina/free-nodes |
| `201.24.116.192:443` | vless | 2673ms | zhuhaiuk/free-nodes |
| `202.50.253.72:19999` | ss | 2739ms | JHC000abc/ProxyParseForSing-box |
| `ipfast.kingmna.com:443` | trojan | 2767ms | igareck/vpn-configs-for-russia |
| `xray-ckc68nno-swift-harbor-8.cloady.io:443` | vless | 2786ms | 0xRadikal/Free-v2ray-Configs |
| `v1us9.stablenode.cloud:24421` | trojan | 3303ms | VoroninaYanina/free-nodes |
| `167.17.179.207:443` | hysteria2 | 3782ms | rekt0ro/ProxyRift |
| `202.50.253.27:19999` | ss | 3907ms | JHC000abc/ProxyParseForSing-box |

#### xray（24 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.229.87.193:8443` | ss | 604ms | hello-world-1989/cn-news |
| `43.106.81.90:443` | ss | 636ms | 0xRadikal/Free-v2ray-Configs |
| `43.203.123.202:8443` | ss | 785ms | hello-world-1989/cn-news |
| `43.203.123.202:443` | vless | 849ms | hello-world-1989/cn-news |
| `static2.denmexa.ir:2789` | vless | 987ms | Areral/ScarletDevil |
| `202.50.253.18:19999` | ss | 1031ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.36:19999` | ss | 1113ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.81:19999` | ss | 1171ms | JHC000abc/ProxyParseForSing-box |
| `31.59.179.215:443` | vless | 1231ms | rekt0ro/ProxyRift |
| `s1-check.pixo-space.com:2112` | vless | 1296ms | rekt0ro/ProxyRift |
| `tg.skvoz-dpi.com:443` | vless | 1512ms | 0xRadikal/Free-v2ray-Configs |
| `167.17.179.207:443` | hysteria2 | 1667ms | rekt0ro/ProxyRift |
| `201.51.12.98:443` | vless | 1681ms | zhuhaiuk/free-nodes |
| `201.24.116.192:443` | vless | 1798ms | zhuhaiuk/free-nodes |
| `vps3.nemnogogo.com:443` | vless | 1898ms | zhuhaiuk/free-nodes |
| `88.216.60.73:443` | vless | 2367ms | zhuhaiuk/free-nodes |
| `202.50.253.27:19999` | ss | 2453ms | JHC000abc/ProxyParseForSing-box |
| `sync.2ml.bid:443` | vless | 2573ms | 0xRadikal/Free-v2ray-Configs |
| `136.148.208.221:443` | vless | 3153ms | Areral/ScarletDevil |
| `202.50.253.45:19999` | ss | 3203ms | JHC000abc/ProxyParseForSing-box |
| `leviko-se8900.shopingggg.ir:443` | vless | 3217ms | Areral/ScarletDevil |
| `104.17.145.145:2083` | vless | 3304ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 3949ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.99:19999` | ss | 4239ms | JHC000abc/ProxyParseForSing-box |

#### clash（19 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `43.106.81.90:443` | ss | 357ms | 0xRadikal/Free-v2ray-Configs |
| `13.229.87.193:8443` | ss | 646ms | hello-world-1989/cn-news |
| `47.85.162.44:443` | ss | 921ms | zhuhaiuk/free-nodes |
| `edge.bookmai.com:443` | vless | 1064ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.85:443` | vless | 1066ms | 0xRadikal/Free-v2ray-Configs |
| `201.24.116.192:443` | vless | 1270ms | zhuhaiuk/free-nodes |
| `201.51.12.98:443` | vless | 1431ms | zhuhaiuk/free-nodes |
| `88.216.60.73:443` | vless | 1438ms | zhuhaiuk/free-nodes |
| `v1us9.stablenode.cloud:24421` | trojan | 1458ms | VoroninaYanina/free-nodes |
| `43.203.123.202:8443` | ss | 1461ms | hello-world-1989/cn-news |
| `vps3.nemnogogo.com:443` | vless | 1470ms | zhuhaiuk/free-nodes |
| `202.50.253.27:19999` | ss | 2478ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.81:19999` | ss | 2544ms | JHC000abc/ProxyParseForSing-box |
| `167.17.179.207:443` | hysteria2 | 2740ms | rekt0ro/ProxyRift |
| `v1us9.stablenode.cloud:24422` | trojan | 2867ms | VoroninaYanina/free-nodes |
| `80.47.10.106:443` | vless | 2879ms | 0xRadikal/Free-v2ray-Configs |
| `v1us9.stablenode.cloud:24413` | trojan | 3231ms | VoroninaYanina/free-nodes |
| `185.164.72.192:26206` | hysteria2 | 3525ms | sakha1370/OpenRay |
| `ipfast.kingmna.com:443` | trojan | 4044ms | igareck/vpn-configs-for-russia |

#### singbox（29 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `139.162.20.241:443` | vless | 342ms | ermaozi01/free_clash_vpn |
| `172.104.48.194:443` | vless | 406ms | ermaozi01/free_clash_vpn |
| `139.162.125.126:443` | vless | 533ms | ermaozi01/free_clash_vpn |
| `172.105.203.15:443` | vless | 541ms | ermaozi01/free_clash_vpn |
| `172.104.86.181:443` | vless | 569ms | ermaozi01/free_clash_vpn |
| `43.106.81.90:443` | ss | 578ms | 0xRadikal/Free-v2ray-Configs |
| `43.203.123.202:8443` | ss | 631ms | hello-world-1989/cn-news |
| `139.162.91.239:443` | vless | 661ms | ermaozi01/free_clash_vpn |
| `13.229.87.193:8443` | ss | 757ms | hello-world-1989/cn-news |
| `172.233.129.65:443` | vless | 1113ms | ermaozi01/free_clash_vpn |
| `vps3.nemnogogo.com:443` | vless | 1353ms | zhuhaiuk/free-nodes |
| `201.24.116.192:443` | vless | 1355ms | zhuhaiuk/free-nodes |
| `202.50.253.36:19999` | ss | 1409ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.54:19999` | ss | 1436ms | JHC000abc/ProxyParseForSing-box |
| `v1us9.stablenode.cloud:24413` | trojan | 1590ms | VoroninaYanina/free-nodes |
| `202.50.253.81:19999` | ss | 1616ms | JHC000abc/ProxyParseForSing-box |
| `201.51.12.98:443` | vless | 1661ms | zhuhaiuk/free-nodes |
| `172.235.63.167:443` | vless | 2270ms | ermaozi01/free_clash_vpn |
| `172.235.37.168:443` | vless | 2315ms | ermaozi01/free_clash_vpn |
| `202.50.253.27:19999` | ss | 2564ms | JHC000abc/ProxyParseForSing-box |
| `ipfast.kingmna.com:443` | trojan | 2590ms | igareck/vpn-configs-for-russia |
| `167.17.179.207:443` | hysteria2 | 2639ms | rekt0ro/ProxyRift |
| `139.162.91.247:443` | vless | 2885ms | Areral/ScarletDevil |
| `139.162.91.224:443` | vless | 2976ms | Areral/ScarletDevil |
| `103.29.68.232:443` | vless | 2980ms | Areral/ScarletDevil |
| `172.238.18.103:443` | vless | 3014ms | Areral/ScarletDevil |
| `139.162.101.74:443` | vless | 3066ms | Areral/ScarletDevil |
| `v1us9.stablenode.cloud:24421` | trojan | 3160ms | VoroninaYanina/free-nodes |
| `v1us9.stablenode.cloud:24422` | trojan | 3663ms | VoroninaYanina/free-nodes |

## 2026-11-18 22:36

- 预筛：TCP 连通 9637/9928 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 96/2507 = 3.8%（2026-11-17）→ 目标 30 个约需 783，取 800；xray 上次 105/802 = 13.1%（2026-11-17）→ 目标 30 个约需 229，取 800；clash 上次 55/878 = 6.3%（2026-11-17）→ 目标 30 个约需 479，取 800；singbox 上次 70/803 = 8.7%（2026-11-17）→ 目标 30 个约需 344，取 800
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：28.4 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 813 | 19 | 2.4% | 8 | 4 | 782 | 截断（上限 800） | `nodes/available_v2ray.txt` |
| xray | 803 | 38 | 4.9% | 2 | 24 | 739 | 截断（上限 800） | `nodes/available_xray.txt` |
| clash | 808 | 35 | 4.4% | 0 | 19 | 754 | 截断（上限 800） | `nodes/available_clash.yaml` |
| singbox | 805 | 65 | 8.3% | 0 | 19 | 721 | 截断（上限 800） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 19 | 801 | 2% |
| v2ray | github | 9 | 19 | 47% |
| v2ray | x | 14 | 19 | 74% |
| v2ray | cloudflare | 12 | 19 | 63% |
| v2ray | youtube | 15 | 19 | 79% |
| xray | primary | 38 | 777 | 5% |
| xray | github | 19 | 38 | 50% |
| xray | x | 29 | 38 | 76% |
| xray | cloudflare | 31 | 38 | 82% |
| xray | youtube | 30 | 38 | 79% |
| clash | primary | 35 | 789 | 4% |
| clash | github | 20 | 35 | 57% |
| clash | x | 26 | 35 | 74% |
| clash | cloudflare | 28 | 35 | 80% |
| clash | youtube | 23 | 35 | 66% |
| singbox | primary | 65 | 786 | 8% |
| singbox | github | 42 | 65 | 65% |
| singbox | x | 55 | 65 | 85% |
| singbox | cloudflare | 53 | 65 | 82% |
| singbox | youtube | 55 | 65 | 85% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 19 | 16 | 0.93 | 5.56 |
| xray | 20 | 16 | 1.5 | 6.05 |
| clash | 20 | 17 | 3.41 | 12.03 |
| singbox | 20 | 19 | 11.45 | 16.04 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | TLS 握手失败（证书/协议不匹配） | 419 |
| v2ray | 连接超时 | 363 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 8 |
| v2ray | 配置被内核拒绝（参数不符） | 4 |
| xray | 连接超时 | 433 |
| xray | TLS 握手失败（证书/协议不匹配） | 219 |
| xray | 网络层失败 | 83 |
| xray | 配置被内核拒绝（参数不符） | 24 |
| xray | 连接被重置 | 4 |
| xray | 该内核不支持（协议/传输/加密/插件） | 2 |
| clash | 连接超时 | 422 |
| clash | TLS 握手失败（证书/协议不匹配） | 309 |
| clash | 网络层失败 | 23 |
| clash | 配置被内核拒绝（参数不符） | 19 |
| singbox | TLS 握手失败（证书/协议不匹配） | 361 |
| singbox | 连接被重置 | 359 |
| singbox | 配置被内核拒绝（参数不符） | 19 |
| singbox | 认证失败（口令/UUID 不符） | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 216 | 10 | 9 | `pool/pool_v2ray.txt` |
| xray | 605 | 24 | 14 | `pool/pool_xray.txt` |
| clash | 358 | 22 | 13 | `pool/pool_clash.yaml` |
| singbox | 375 | 29 | 36 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| zhuhaiuk/free-nodes | 13 | 9 | 69% | 1529ms | 69.3 |
| hello-world-1989/cn-news | 14 | 8 | 57% | 846ms | 64.9 |
| ermaozi01/free_clash_vpn | 18 | 5 | 28% | 2448ms | 34.8 |
| JHC000abc/ProxyParseForSing-box | 122 | 30 | 25% | 1924ms | 35.7 |
| 0xRadikal/Free-v2ray-Configs | 57 | 14 | 25% | 1983ms | 35.3 |
| Areral/ScarletDevil | 162 | 27 | 17% | 1446ms | 33.0 |
| FLAT447/v2ray-lists | 173 | 21 | 12% | 1829ms | 27.5 |
| free-proxy-nodes/free-nodes | 29 | 3 | 10% | 2384ms | 22.9 |
| rekt0ro/ProxyRift | 399 | 20 | 5% | 1846ms | 22.4 |
| SoliSpirit/v2ray-configs | 480 | 14 | 3% | 1613ms | 22.4 |
| 10Dream/sub-mod | 480 | 4 | 1% | 1486ms | 21.7 |
| rtwo2/FastNodes | 481 | 2 | 0% | 2118ms | 17.6 |
| HamoonSoleimani/Pr0xySh4rk | 8 | 0 | 0% | -ms | 0.0 |
| HotDrify/drifyconfigs | 6 | 0 | 0% | -ms | 0.0 |
| ishalumi/proxy-node-collector | 242 | 0 | 0% | -ms | 0.0 |
| AmazingCoderA/PypsCFG | 12 | 0 | 0% | -ms | 0.0 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 43 | 0 | 0% | -ms | 0.0 |
| whoahaow/rjsxrd | 232 | 0 | 0% | -ms | 0.0 |
| bzfq21/proxy-singbox | 117 | 0 | 0% | -ms | 0.0 |
| Mehinator/Derafsh | 25 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 11 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 37 | 0 | 0% | -ms | 0.0 |
| igareck/vpn-configs-for-russia | 10 | 0 | 0% | -ms | 0.0 |
| MohammadBahemmat/V2ray-Collector | 32 | 0 | 0% | -ms | 0.0 |
| shabane/kamaji | 24 | 0 | 0% | -ms | 0.0 |
| … | 共 26 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（19 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.212.48.8:8443` | ss | 578ms | hello-world-1989/cn-news |
| `107.161.160.28:8388` | ss | 1005ms | SoliSpirit/v2ray-configs |
| `178.17.58.55:443` | hysteria2 | 1024ms | rtwo2/FastNodes |
| `3.38.150.98:8443` | ss | 1030ms | hello-world-1989/cn-news |
| `202.50.253.36:19999` | ss | 1081ms | JHC000abc/ProxyParseForSing-box |
| `45.147.200.232:18443` | ss | 1423ms | 10Dream/sub-mod |
| `198.202.24.214:2083` | vless | 1462ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.90:19999` | ss | 1477ms | FLAT447/v2ray-lists |
| `91.108.152.89:3051` | vmess | 1534ms | rekt0ro/ProxyRift |
| `ipfast.kingmna.com:443` | trojan | 1608ms | SoliSpirit/v2ray-configs |
| `209.206.51.236:2083` | vless | 1640ms | 0xRadikal/Free-v2ray-Configs |
| `206.238.239.20:2083` | vless | 1696ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1915ms | JHC000abc/ProxyParseForSing-box |
| `v1us9.stablenode.cloud:24413` | trojan | 2162ms | free-proxy-nodes/free-nodes |
| `104.17.128.1:2096` | trojan | 3081ms | rekt0ro/ProxyRift |
| `202.50.253.72:19999` | ss | 3185ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.18:19999` | ss | 3403ms | JHC000abc/ProxyParseForSing-box |
| `support.zoom.us:443` | vmess | 3569ms | rekt0ro/ProxyRift |
| `202.50.253.45:19999` | ss | 4179ms | JHC000abc/ProxyParseForSing-box |

#### xray（38 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.38.150.98:8443` | ss | 509ms | hello-world-1989/cn-news |
| `18.134.253.71:443` | ss | 791ms | rekt0ro/ProxyRift |
| `free.fugui.lol:47396` | vless | 853ms | FLAT447/v2ray-lists |
| `zfapi.zalolink.com:43149` | vless | 888ms | zhuhaiuk/free-nodes |
| `88.216.189.192:443` | vless | 963ms | JHC000abc/ProxyParseForSing-box |
| `13.212.48.8:8443` | ss | 1013ms | hello-world-1989/cn-news |
| `47.85.162.44:443` | ss | 1084ms | SoliSpirit/v2ray-configs |
| `48.103.218.241:18443` | ss | 1124ms | SoliSpirit/v2ray-configs |
| `202.50.253.90:19999` | ss | 1125ms | FLAT447/v2ray-lists |
| `202.50.253.36:19999` | ss | 1132ms | JHC000abc/ProxyParseForSing-box |
| `88.216.60.73:443` | vless | 1146ms | zhuhaiuk/free-nodes |
| `3.38.150.98:443` | vless | 1171ms | hello-world-1989/cn-news |
| `95.133.247.20:8443` | vless | 1275ms | rekt0ro/ProxyRift |
| `81.200.152.153:443` | vless | 1313ms | JHC000abc/ProxyParseForSing-box |
| `185.248.141.233:443` | vless | 1364ms | FLAT447/v2ray-lists |
| `150.241.92.19:2096` | vless | 1408ms | rekt0ro/ProxyRift |
| `191.217.206.147:8443` | vless | 1431ms | FLAT447/v2ray-lists |
| `202.50.253.45:19999` | ss | 1459ms | JHC000abc/ProxyParseForSing-box |
| `198.202.24.214:2083` | vless | 1512ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 1531ms | zhuhaiuk/free-nodes |
| `alireza.karamoz1.ir:443` | trojan | 1614ms | SoliSpirit/v2ray-configs |
| `91.108.152.89:3051` | vmess | 1621ms | rekt0ro/ProxyRift |
| `206.238.239.20:2083` | vless | 1937ms | 0xRadikal/Free-v2ray-Configs |
| `177.202.76.31:9443` | vless | 1959ms | rekt0ro/ProxyRift |
| `202.50.253.72:19999` | ss | 2032ms | JHC000abc/ProxyParseForSing-box |
| `zfapi.zalolink.com:30322` | vless | 2072ms | FLAT447/v2ray-lists |
| `202.50.253.18:19999` | ss | 2155ms | JHC000abc/ProxyParseForSing-box |
| `45.147.200.232:18443` | ss | 2228ms | 10Dream/sub-mod |
| `free.fugui.lol:62015` | vless | 2299ms | Areral/ScarletDevil |
| `zfapi.zalolink.com:54528` | vless | 2353ms | FLAT447/v2ray-lists |
| `sclass-00.catcat321.com:20103` | trojan | 2439ms | 0xRadikal/Free-v2ray-Configs |
| `zfapi.zalolink.com:42120` | vless | 2449ms | 0xRadikal/Free-v2ray-Configs |
| `po2.hys.braidx.tech:9443` | vless | 2511ms | rekt0ro/ProxyRift |
| `free.fugui.lol:51283` | vless | 2689ms | FLAT447/v2ray-lists |
| `202.50.253.54:19999` | ss | 2896ms | JHC000abc/ProxyParseForSing-box |
| `178.160.228.139:443` | vless | 2921ms | rekt0ro/ProxyRift |
| `13.141.51.2:443` | vless | 3084ms | FLAT447/v2ray-lists |
| `109.71.245.99:8443` | vless | 3287ms | FLAT447/v2ray-lists |

#### clash（35 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `18.176.55.211:2377` | ss | 651ms | Areral/ScarletDevil |
| `3.38.150.98:8443` | ss | 664ms | hello-world-1989/cn-news |
| `zfapi.zalolink.com:43149` | vless | 867ms | zhuhaiuk/free-nodes |
| `47.85.162.44:443` | ss | 917ms | SoliSpirit/v2ray-configs |
| `88.216.189.192:443` | vless | 948ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.72:19999` | ss | 998ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.36:19999` | ss | 1038ms | JHC000abc/ProxyParseForSing-box |
| `zfapi.zalolink.com:42120` | vless | 1050ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 1135ms | JHC000abc/ProxyParseForSing-box |
| `45.147.200.232:18443` | ss | 1214ms | 10Dream/sub-mod |
| `48.103.218.241:18443` | ss | 1363ms | SoliSpirit/v2ray-configs |
| `191.217.252.92:2053` | vless | 1391ms | JHC000abc/ProxyParseForSing-box |
| `81.200.152.153:443` | vless | 1420ms | JHC000abc/ProxyParseForSing-box |
| `37.114.37.192:443` | vless | 1478ms | FLAT447/v2ray-lists |
| `18.132.198.49:443` | ss | 1504ms | rekt0ro/ProxyRift |
| `84.32.108.7:443` | vless | 1531ms | rekt0ro/ProxyRift |
| `91.108.152.89:3051` | vmess | 1537ms | rekt0ro/ProxyRift |
| `zfapi.zalolink.com:54528` | vless | 1670ms | FLAT447/v2ray-lists |
| `46.247.109.32:443` | vless | 1795ms | FLAT447/v2ray-lists |
| `free.fugui.lol:47396` | vless | 1860ms | FLAT447/v2ray-lists |
| `v1us9.stablenode.cloud:24413` | trojan | 1883ms | free-proxy-nodes/free-nodes |
| `zfapi.zalolink.com:30322` | vless | 1924ms | FLAT447/v2ray-lists |
| `3.144.14.254:443` | ss | 2014ms | rekt0ro/ProxyRift |
| `18.134.253.71:443` | ss | 2016ms | rekt0ro/ProxyRift |
| `202.50.253.63:19999` | ss | 2425ms | JHC000abc/ProxyParseForSing-box |
| `sclass-00.catcat321.com:20123` | trojan | 2447ms | SoliSpirit/v2ray-configs |
| `alireza.karamoz1.ir:443` | trojan | 2459ms | SoliSpirit/v2ray-configs |
| `5.129.202.80:443` | vless | 2479ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.81:19999` | ss | 2486ms | ermaozi01/free_clash_vpn |
| `support.zoom.us:443` | vmess | 2615ms | rekt0ro/ProxyRift |
| `88.216.60.73:443` | vless | 2945ms | zhuhaiuk/free-nodes |
| `206.238.239.20:2083` | vless | 2979ms | 0xRadikal/Free-v2ray-Configs |
| `45.134.111.131:443` | vless | 3109ms | Areral/ScarletDevil |
| `109.104.153.43:33336` | ssr | 3213ms | rtwo2/FastNodes |
| `153.56.230.6:443` | vless | 3380ms | Areral/ScarletDevil |

#### singbox（65 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `18.176.55.211:2377` | ss | 453ms | Areral/ScarletDevil |
| `139.162.20.241:443` | vless | 465ms | Areral/ScarletDevil |
| `172.105.203.15:443` | vless | 478ms | zhuhaiuk/free-nodes |
| `172.104.48.194:443` | vless | 478ms | Areral/ScarletDevil |
| `139.162.91.247:443` | vless | 492ms | Areral/ScarletDevil |
| `139.162.125.126:443` | vless | 497ms | Areral/ScarletDevil |
| `139.162.91.239:443` | vless | 497ms | Areral/ScarletDevil |
| `172.104.86.181:443` | vless | 540ms | Areral/ScarletDevil |
| `103.29.68.232:443` | vless | 557ms | Areral/ScarletDevil |
| `139.162.101.74:443` | vless | 614ms | Areral/ScarletDevil |
| `139.162.91.224:443` | vless | 619ms | Areral/ScarletDevil |
| `18.134.253.71:443` | ss | 700ms | rekt0ro/ProxyRift |
| `172.238.18.103:443` | vless | 726ms | Areral/ScarletDevil |
| `3.38.150.98:8443` | ss | 837ms | hello-world-1989/cn-news |
| `18.132.198.49:443` | ss | 901ms | rekt0ro/ProxyRift |
| `13.212.48.8:8443` | ss | 970ms | hello-world-1989/cn-news |
| `202.50.253.36:19999` | ss | 975ms | JHC000abc/ProxyParseForSing-box |
| `107.161.160.28:8388` | ss | 989ms | SoliSpirit/v2ray-configs |
| `202.50.253.90:19999` | ss | 1039ms | FLAT447/v2ray-lists |
| `88.216.189.192:443` | vless | 1040ms | JHC000abc/ProxyParseForSing-box |
| `202.50.253.54:19999` | ss | 1059ms | JHC000abc/ProxyParseForSing-box |
| `alireza.karamoz1.ir:443` | trojan | 1080ms | SoliSpirit/v2ray-configs |
| `45.147.200.232:18443` | ss | 1081ms | 10Dream/sub-mod |
| `163.245.42.85:443` | vless | 1106ms | 0xRadikal/Free-v2ray-Configs |
| `45.134.111.131:443` | vless | 1115ms | Areral/ScarletDevil |
| `149.28.29.156:443` | vless | 1134ms | Areral/ScarletDevil |
| `91.108.152.89:3051` | vmess | 1271ms | rekt0ro/ProxyRift |
| `81.200.152.153:443` | vless | 1362ms | JHC000abc/ProxyParseForSing-box |
| `37.114.37.192:443` | vless | 1366ms | FLAT447/v2ray-lists |
| `172.236.227.60:443` | vless | 1392ms | ermaozi01/free_clash_vpn |
| `172.233.142.149:443` | vless | 1400ms | Areral/ScarletDevil |
| `ipfast.kingmna.com:443` | trojan | 1521ms | SoliSpirit/v2ray-configs |
| `46.247.109.32:443` | vless | 1561ms | FLAT447/v2ray-lists |
| `206.238.239.20:2083` | vless | 1705ms | 0xRadikal/Free-v2ray-Configs |
| `45.76.222.108:443` | vless | 1720ms | Areral/ScarletDevil |
| `202.50.253.18:19999` | ss | 1777ms | JHC000abc/ProxyParseForSing-box |
| `free.fugui.lol:62015` | vless | 1780ms | Areral/ScarletDevil |
| `80.47.10.106:443` | vless | 1788ms | JHC000abc/ProxyParseForSing-box |
| `139.180.221.53:443` | vless | 1807ms | Areral/ScarletDevil |
| `202.50.253.27:19999` | ss | 1816ms | zhuhaiuk/free-nodes |
| … | 共 65 个 | | |

## 2026-11-17 22:39

- 预筛：TCP 连通 6824/6971 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 20/2507 = 0.8%（2026-11-16）→ 目标 30 个约需 3760，取 2500；xray 上次 74/1447 = 5.1%（2026-11-16）→ 目标 30 个约需 587，取 800；clash 上次 72/2094 = 3.4%（2026-11-16）→ 目标 30 个约需 872，取 872；singbox 上次 120/2505 = 4.8%（2026-11-16）→ 目标 30 个约需 626，取 800
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：32.6 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2507 | 96 | 3.9% | 8 | 20 | 2383 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 802 | 105 | 13.5% | 1 | 21 | 675 | 截断（上限 800） | `nodes/available_xray.txt` |
| clash | 878 | 55 | 6.4% | 0 | 18 | 805 | 截断（上限 872） | `nodes/available_clash.yaml` |
| singbox | 803 | 70 | 8.9% | 0 | 15 | 718 | 截断（上限 800） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 96 | 2479 | 4% |
| v2ray | github | 61 | 96 | 64% |
| v2ray | x | 78 | 96 | 81% |
| v2ray | cloudflare | 78 | 96 | 81% |
| v2ray | youtube | 80 | 96 | 83% |
| xray | primary | 105 | 780 | 13% |
| xray | github | 71 | 105 | 68% |
| xray | x | 80 | 105 | 76% |
| xray | cloudflare | 95 | 105 | 90% |
| xray | youtube | 85 | 105 | 81% |
| clash | primary | 55 | 860 | 6% |
| clash | github | 34 | 55 | 62% |
| clash | x | 49 | 55 | 89% |
| clash | cloudflare | 48 | 55 | 87% |
| clash | youtube | 40 | 55 | 73% |
| singbox | primary | 70 | 788 | 9% |
| singbox | github | 46 | 70 | 66% |
| singbox | x | 54 | 70 | 77% |
| singbox | cloudflare | 57 | 70 | 81% |
| singbox | youtube | 54 | 70 | 77% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 20 | 8 | 0.54 | 4.96 |
| xray | 20 | 17 | 1.53 | 4.96 |
| clash | 20 | 19 | 3.41 | 5.82 |
| singbox | 20 | 19 | 4.96 | 13.72 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1588 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 795 |
| v2ray | 配置被内核拒绝（参数不符） | 20 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 8 |
| xray | 连接超时 | 433 |
| xray | TLS 握手失败（证书/协议不匹配） | 169 |
| xray | 网络层失败 | 73 |
| xray | 配置被内核拒绝（参数不符） | 21 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 551 |
| clash | TLS 握手失败（证书/协议不匹配） | 219 |
| clash | 网络层失败 | 35 |
| clash | 配置被内核拒绝（参数不符） | 18 |
| singbox | 连接被重置 | 492 |
| singbox | TLS 握手失败（证书/协议不匹配） | 226 |
| singbox | 配置被内核拒绝（参数不符） | 15 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 221 | 82 | 14 | `pool/pool_v2ray.txt` |
| xray | 625 | 75 | 30 | `pool/pool_xray.txt` |
| clash | 367 | 36 | 19 | `pool/pool_clash.yaml` |
| singbox | 378 | 30 | 40 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| hello-world-1989/cn-news | 14 | 14 | 100% | 677ms | 95.9 |
| HamoonSoleimani/Pr0xySh4rk | 6 | 3 | 50% | 1415ms | 56.5 |
| zhuhaiuk/free-nodes | 31 | 15 | 48% | 1993ms | 51.9 |
| JHC000abc/ProxyParseForSing-box | 98 | 35 | 36% | 2015ms | 42.9 |
| ermaozi01/free_clash_vpn | 33 | 10 | 30% | 977ms | 45.4 |
| Areral/ScarletDevil | 123 | 34 | 28% | 1857ms | 38.2 |
| rekt0ro/ProxyRift | 616 | 163 | 26% | 1687ms | 38.4 |
| hysteria350/free-jichang | 32 | 7 | 22% | 2745ms | 28.8 |
| 0xRadikal/Free-v2ray-Configs | 184 | 31 | 17% | 1996ms | 29.8 |
| shabane/kamaji | 126 | 6 | 5% | 2522ms | 18.2 |
| YawStar/Proxy-Hunter | 25 | 1 | 4% | 2528ms | 17.6 |
| whoahaow/rjsxrd | 281 | 3 | 1% | 2422ms | 16.2 |
| MohammadBahemmat/V2ray-Collector | 145 | 1 | 1% | 1829ms | 19.5 |
| Mehinator/Derafsh | 362 | 1 | 0% | 3402ms | 9.8 |
| sakha1370/OpenRay | 491 | 1 | 0% | 1187ms | 23.0 |
| rtwo2/FastNodes | 911 | 1 | 0% | 936ms | 24.5 |
| bzfq21/proxy-singbox | 17 | 0 | 0% | -ms | 0.0 |
| F0rc3Run/F0rc3Run | 4 | 0 | 0% | -ms | 0.0 |
| ishalumi/proxy-node-collector | 570 | 0 | 0% | -ms | 0.0 |
| AmazingCoderA/PypsCFG | 290 | 0 | 0% | -ms | 0.0 |
| jichangx/free-nodes | 41 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 573 | 0 | 0% | -ms | 0.0 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | 5 | 0 | 0% | -ms | 0.0 |
| Maskkost93/kizyak-vpn-4.0 | 1 | 0 | 0% | -ms | 0.0 |
| cheshi888/freesub-v2 | 6 | 0 | 0% | -ms | 0.0 |
| … | 共 29 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（96 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.38.149.130:8443` | ss | 661ms | hello-world-1989/cn-news |
| `54.151.179.216:8443` | ss | 742ms | hello-world-1989/cn-news |
| `178.17.58.55:443` | hysteria2 | 936ms | rtwo2/FastNodes |
| `193.163.19.232:443` | vless | 971ms | rekt0ro/ProxyRift |
| `202.50.253.18:19999` | ss | 1035ms | JHC000abc/ProxyParseForSing-box |
| `8.35.211.31:8443` | vless | 1066ms | rekt0ro/ProxyRift |
| `202.50.253.45:19999` | ss | 1070ms | JHC000abc/ProxyParseForSing-box |
| `104.16.146.243:2083` | vless | 1071ms | rekt0ro/ProxyRift |
| `202.50.253.36:19999` | ss | 1083ms | JHC000abc/ProxyParseForSing-box |
| `104.18.38.159:2083` | vless | 1083ms | rekt0ro/ProxyRift |
| `104.19.17.63:2053` | vless | 1083ms | rekt0ro/ProxyRift |
| `104.17.132.154:2087` | vless | 1101ms | rekt0ro/ProxyRift |
| `104.17.138.140:8443` | vless | 1119ms | rekt0ro/ProxyRift |
| `104.19.33.42:2083` | vless | 1127ms | rekt0ro/ProxyRift |
| `104.17.216.251:443` | vless | 1130ms | rekt0ro/ProxyRift |
| `104.18.33.116:2053` | vless | 1139ms | rekt0ro/ProxyRift |
| `172.64.156.209:443` | vless | 1144ms | rekt0ro/ProxyRift |
| `162.159.236.146:2053` | vless | 1174ms | rekt0ro/ProxyRift |
| `213.171.31.83:443` | vless | 1187ms | sakha1370/OpenRay |
| `79.132.141.219:443` | vless | 1190ms | rekt0ro/ProxyRift |
| `104.19.32.167:8443` | vless | 1223ms | rekt0ro/ProxyRift |
| `172.67.163.208:2053` | vless | 1240ms | rekt0ro/ProxyRift |
| `172.64.153.131:8443` | vless | 1251ms | rekt0ro/ProxyRift |
| `109.238.95.229:443` | vless | 1325ms | rekt0ro/ProxyRift |
| `202.50.253.99:19999` | ss | 1344ms | JHC000abc/ProxyParseForSing-box |
| `89.127.192.104:443` | vless | 1358ms | rekt0ro/ProxyRift |
| `172.64.153.205:2087` | vless | 1359ms | rekt0ro/ProxyRift |
| `104.16.243.122:2053` | vless | 1365ms | rekt0ro/ProxyRift |
| `85.136.112.166:443` | vless | 1370ms | rekt0ro/ProxyRift |
| `172.64.153.109:2096` | vless | 1373ms | rekt0ro/ProxyRift |
| `172.67.72.110:2083` | vless | 1375ms | rekt0ro/ProxyRift |
| `37.128.204.210:443` | vless | 1397ms | rekt0ro/ProxyRift |
| `104.19.35.11:2053` | vless | 1412ms | rekt0ro/ProxyRift |
| `104.19.59.53:2087` | vless | 1416ms | rekt0ro/ProxyRift |
| `138.2.66.236:443` | vless | 1417ms | rekt0ro/ProxyRift |
| `37.252.189.207:443` | vless | 1434ms | rekt0ro/ProxyRift |
| `104.18.33.235:2087` | vless | 1435ms | rekt0ro/ProxyRift |
| `161.118.211.215:443` | vless | 1439ms | rekt0ro/ProxyRift |
| `172.67.163.209:2087` | vless | 1464ms | rekt0ro/ProxyRift |
| `172.67.163.151:2096` | vless | 1467ms | rekt0ro/ProxyRift |
| … | 共 96 个 | | |

#### xray（105 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.38.149.130:8443` | ss | 391ms | hello-world-1989/cn-news |
| `3.38.149.130:443` | vless | 563ms | hello-world-1989/cn-news |
| `54.151.179.216:8443` | ss | 633ms | hello-world-1989/cn-news |
| `54.151.179.216:443` | vless | 843ms | hello-world-1989/cn-news |
| `88.216.214.159:443` | vless | 892ms | zhuhaiuk/free-nodes |
| `93.183.127.54:2087` | vless | 928ms | rekt0ro/ProxyRift |
| `193.163.19.232:443` | vless | 958ms | rekt0ro/ProxyRift |
| `163.245.42.85:443` | vless | 1021ms | Areral/ScarletDevil |
| `202.50.253.99:19999` | ss | 1029ms | JHC000abc/ProxyParseForSing-box |
| `93.183.127.54:24446` | vless | 1031ms | rekt0ro/ProxyRift |
| `93.183.127.54:24445` | vless | 1038ms | rekt0ro/ProxyRift |
| `79.132.141.219:443` | vless | 1044ms | rekt0ro/ProxyRift |
| `104.18.38.159:2083` | vless | 1050ms | rekt0ro/ProxyRift |
| `se2.h1cloud.net:25191` | vless | 1063ms | rekt0ro/ProxyRift |
| `84.32.54.237:443` | vless | 1071ms | HamoonSoleimani/Pr0xySh4rk |
| `13.143.239.249:443` | vless | 1083ms | rekt0ro/ProxyRift |
| `84.32.108.7:443` | vless | 1108ms | rekt0ro/ProxyRift |
| `202.50.253.45:19999` | ss | 1116ms | JHC000abc/ProxyParseForSing-box |
| `37.252.189.207:443` | vless | 1125ms | rekt0ro/ProxyRift |
| `8.39.125.64:443` | vless | 1140ms | rekt0ro/ProxyRift |
| `109.238.95.229:443` | vless | 1202ms | rekt0ro/ProxyRift |
| `194.124.211.127:443` | vless | 1225ms | rekt0ro/ProxyRift |
| `172.67.163.209:2087` | vless | 1231ms | rekt0ro/ProxyRift |
| `93.183.127.54:24447` | vless | 1233ms | rekt0ro/ProxyRift |
| `89.125.175.54:8443` | vless | 1242ms | 0xRadikal/Free-v2ray-Configs |
| `48.102.160.14:443` | vless | 1250ms | rekt0ro/ProxyRift |
| `345739t.de15.h1clayd.click:443` | vless | 1256ms | 0xRadikal/Free-v2ray-Configs |
| `194.88.150.221:443` | vless | 1263ms | rekt0ro/ProxyRift |
| `91.99.18.148:8080` | vless | 1264ms | rekt0ro/ProxyRift |
| `83.228.199.3:443` | vless | 1291ms | rekt0ro/ProxyRift |
| `136.148.215.248:25191` | vless | 1293ms | rekt0ro/ProxyRift |
| `202.50.253.90:19999` | ss | 1301ms | JHC000abc/ProxyParseForSing-box |
| `88.216.60.73:443` | vless | 1316ms | zhuhaiuk/free-nodes |
| `edge.bookmai.com:443` | vless | 1317ms | 0xRadikal/Free-v2ray-Configs |
| `212.64.199.223:8443` | vless | 1329ms | rekt0ro/ProxyRift |
| `37.128.204.210:443` | vless | 1333ms | rekt0ro/ProxyRift |
| `85.136.112.166:443` | vless | 1362ms | rekt0ro/ProxyRift |
| `163.245.42.87:443` | vless | 1364ms | 0xRadikal/Free-v2ray-Configs |
| `83.136.210.129:443` | vless | 1410ms | rekt0ro/ProxyRift |
| `win2loxfde0202.gggrelay.org:42120` | vless | 1433ms | rekt0ro/ProxyRift |
| … | 共 105 个 | | |

#### clash（55 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `54.151.179.216:8443` | ss | 544ms | hello-world-1989/cn-news |
| `3.38.149.130:8443` | ss | 732ms | hello-world-1989/cn-news |
| `3.38.149.130:443` | vless | 769ms | hello-world-1989/cn-news |
| `35.181.169.46:443` | ss | 841ms | rekt0ro/ProxyRift |
| `179.43.140.24:42831` | vmess | 861ms | JHC000abc/ProxyParseForSing-box |
| `193.163.19.232:443` | vless | 867ms | rekt0ro/ProxyRift |
| `161.118.211.215:443` | vless | 883ms | rekt0ro/ProxyRift |
| `88.216.214.159:443` | vless | 902ms | zhuhaiuk/free-nodes |
| `ench-snet-app.w-ctrip.cn:34926` | trojan | 967ms | Areral/ScarletDevil |
| `54.151.179.216:443` | vless | 1007ms | hello-world-1989/cn-news |
| `89.127.192.104:443` | vless | 1016ms | rekt0ro/ProxyRift |
| `zfapi.zalolink.com:42120` | vless | 1059ms | rekt0ro/ProxyRift |
| `37.252.189.207:443` | vless | 1063ms | rekt0ro/ProxyRift |
| `57.131.137.241:443` | vless | 1070ms | rekt0ro/ProxyRift |
| `18.133.182.37:443` | ss | 1097ms | rekt0ro/ProxyRift |
| `194.88.150.221:443` | vless | 1109ms | rekt0ro/ProxyRift |
| `163.245.42.85:443` | vless | 1120ms | Areral/ScarletDevil |
| `109.238.95.229:443` | vless | 1146ms | rekt0ro/ProxyRift |
| `84.32.108.7:443` | vless | 1162ms | rekt0ro/ProxyRift |
| `79.132.141.219:443` | vless | 1169ms | rekt0ro/ProxyRift |
| `163.245.42.87:443` | vless | 1178ms | 0xRadikal/Free-v2ray-Configs |
| `edge.bookmai.com:443` | vless | 1222ms | 0xRadikal/Free-v2ray-Configs |
| `zfapi.zalolink.com:43149` | vless | 1345ms | JHC000abc/ProxyParseForSing-box |
| `84.32.54.237:443` | vless | 1349ms | HamoonSoleimani/Pr0xySh4rk |
| `80.47.10.106:443` | vless | 1427ms | Areral/ScarletDevil |
| `179.253.162.19:443` | hysteria2 | 1447ms | rekt0ro/ProxyRift |
| `48.103.231.8:443` | vless | 1457ms | Areral/ScarletDevil |
| `8.35.211.31:8443` | vless | 1479ms | rekt0ro/ProxyRift |
| `202.50.253.18:19999` | ss | 1533ms | JHC000abc/ProxyParseForSing-box |
| `199.232.78.120:443` | vless | 1663ms | zhuhaiuk/free-nodes |
| `imgs.my-cdn.me:443` | hysteria2 | 1684ms | Areral/ScarletDevil |
| `167.82.64.7:443` | trojan | 1813ms | rekt0ro/ProxyRift |
| `vegatu3-production.up.railway.app:443` | vmess | 1829ms | MohammadBahemmat/V2ray-Collector |
| `pationgfdder-production.up.railway.app:443` | trojan | 1909ms | rekt0ro/ProxyRift |
| `3.148.250.19:443` | ss | 1936ms | rekt0ro/ProxyRift |
| `8.39.125.64:443` | vless | 2012ms | rekt0ro/ProxyRift |
| `v1us9.stablenode.cloud:24413` | trojan | 2084ms | hysteria350/free-jichang |
| `199.232.249.131:443` | trojan | 2236ms | rekt0ro/ProxyRift |
| `345739t.de15.h1clayd.click:443` | vless | 2242ms | 0xRadikal/Free-v2ray-Configs |
| `85.136.112.166:443` | vless | 2260ms | rekt0ro/ProxyRift |
| … | 共 55 个 | | |

#### singbox（70 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.38.149.130:8443` | ss | 384ms | hello-world-1989/cn-news |
| `172.104.48.194:443` | vless | 411ms | ermaozi01/free_clash_vpn |
| `139.162.20.241:443` | vless | 451ms | Areral/ScarletDevil |
| `139.162.125.126:443` | vless | 467ms | Areral/ScarletDevil |
| `172.105.203.15:443` | vless | 474ms | ermaozi01/free_clash_vpn |
| `172.104.86.181:443` | vless | 491ms | ermaozi01/free_clash_vpn |
| `139.162.91.239:443` | vless | 515ms | Areral/ScarletDevil |
| `139.162.101.74:443` | vless | 527ms | ermaozi01/free_clash_vpn |
| `139.162.91.224:443` | vless | 543ms | ermaozi01/free_clash_vpn |
| `ench-snet-app.w-ctrip.cn:34926` | trojan | 596ms | Areral/ScarletDevil |
| `54.151.179.216:8443` | ss | 650ms | hello-world-1989/cn-news |
| `zfapi.zalolink.com:43149` | vless | 730ms | JHC000abc/ProxyParseForSing-box |
| `3.38.149.130:443` | vless | 760ms | hello-world-1989/cn-news |
| `172.238.18.103:443` | vless | 783ms | Areral/ScarletDevil |
| `54.151.179.216:443` | vless | 796ms | hello-world-1989/cn-news |
| `35.181.169.46:443` | ss | 801ms | rekt0ro/ProxyRift |
| `18.133.182.37:443` | ss | 821ms | rekt0ro/ProxyRift |
| `3.148.250.19:443` | ss | 871ms | rekt0ro/ProxyRift |
| `15.188.27.50:443` | ss | 919ms | rekt0ro/ProxyRift |
| `88.216.214.159:443` | vless | 953ms | zhuhaiuk/free-nodes |
| `18.132.198.49:443` | ss | 968ms | rekt0ro/ProxyRift |
| `163.245.42.87:443` | vless | 1028ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.63:19999` | ss | 1059ms | JHC000abc/ProxyParseForSing-box |
| `345739t.de15.h1clayd.click:443` | vless | 1120ms | 0xRadikal/Free-v2ray-Configs |
| `zfapi.zalolink.com:55688` | vless | 1165ms | JHC000abc/ProxyParseForSing-box |
| `163.245.42.85:443` | vless | 1181ms | Areral/ScarletDevil |
| `172.236.227.60:443` | vless | 1199ms | ermaozi01/free_clash_vpn |
| `172.235.37.168:443` | vless | 1216ms | ermaozi01/free_clash_vpn |
| `edge.bookmai.com:443` | vless | 1234ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 1259ms | zhuhaiuk/free-nodes |
| `45.32.70.42:443` | vless | 1260ms | ermaozi01/free_clash_vpn |
| `179.43.140.24:42831` | vmess | 1277ms | JHC000abc/ProxyParseForSing-box |
| `172.235.48.245:443` | vless | 1290ms | Areral/ScarletDevil |
| `48.103.231.8:443` | vless | 1418ms | Areral/ScarletDevil |
| `179.253.162.19:443` | hysteria2 | 1476ms | rekt0ro/ProxyRift |
| `107.191.58.86:443` | vless | 1492ms | ermaozi01/free_clash_vpn |
| `zfapi.zalolink.com:42120` | vless | 1493ms | rekt0ro/ProxyRift |
| `202.50.253.72:19999` | ss | 1614ms | JHC000abc/ProxyParseForSing-box |
| `172.233.129.172:443` | vless | 1730ms | Areral/ScarletDevil |
| `202.50.253.90:19999` | ss | 1735ms | JHC000abc/ProxyParseForSing-box |
| … | 共 70 个 | | |

## 2026-11-16 22:54

- 预筛：TCP 连通 9709/9916 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 21/2510 = 0.8%（2026-11-15）→ 目标 30 个约需 3586，取 2500；xray 上次 52/2505 = 2.1%（2026-11-15）→ 目标 30 个约需 1445，取 1445；clash 上次 36/2505 = 1.4%（2026-11-15）→ 目标 30 个约需 2088，取 2088；singbox 上次 17/2507 = 0.7%（2026-11-15）→ 目标 30 个约需 4424，取 2500
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：46.8 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2507 | 20 | 0.8% | 6 | 27 | 2454 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1447 | 74 | 5.3% | 1 | 62 | 1310 | 截断（上限 1445） | `nodes/available_xray.txt` |
| clash | 2094 | 72 | 3.5% | 0 | 25 | 1997 | 截断（上限 2088） | `nodes/available_clash.yaml` |
| singbox | 2505 | 120 | 4.8% | 0 | 25 | 2360 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 20 | 2474 | 1% |
| v2ray | github | 5 | 20 | 25% |
| v2ray | x | 15 | 20 | 75% |
| v2ray | cloudflare | 14 | 20 | 70% |
| v2ray | youtube | 11 | 20 | 55% |
| xray | primary | 74 | 1369 | 5% |
| xray | github | 51 | 74 | 69% |
| xray | x | 69 | 74 | 93% |
| xray | cloudflare | 69 | 74 | 93% |
| xray | youtube | 66 | 74 | 89% |
| clash | primary | 72 | 2069 | 3% |
| clash | github | 39 | 72 | 54% |
| clash | x | 57 | 72 | 79% |
| clash | cloudflare | 62 | 72 | 86% |
| clash | youtube | 60 | 72 | 83% |
| singbox | primary | 120 | 2418 | 5% |
| singbox | github | 87 | 120 | 72% |
| singbox | x | 102 | 120 | 85% |
| singbox | cloudflare | 104 | 120 | 87% |
| singbox | youtube | 94 | 120 | 78% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 20 | 18 | 0.96 | 7.0 |
| xray | 20 | 18 | 4.1 | 5.28 |
| clash | 20 | 14 | 4.91 | 7.69 |
| singbox | 20 | 20 | 12.06 | 13.13 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1657 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 796 |
| v2ray | 配置被内核拒绝（参数不符） | 27 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 6 |
| v2ray | 网络层失败 | 1 |
| xray | 连接超时 | 778 |
| xray | TLS 握手失败（证书/协议不匹配） | 353 |
| xray | 网络层失败 | 155 |
| xray | 配置被内核拒绝（参数不符） | 62 |
| xray | 内核启动失败或超时 | 15 |
| xray | 连接被重置 | 9 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1356 |
| clash | TLS 握手失败（证书/协议不匹配） | 440 |
| clash | 网络层失败 | 201 |
| clash | 配置被内核拒绝（参数不符） | 25 |
| singbox | 连接被重置 | 1604 |
| singbox | TLS 握手失败（证书/协议不匹配） | 692 |
| singbox | 内核启动失败或超时 | 62 |
| singbox | 配置被内核拒绝（参数不符） | 25 |
| singbox | 认证失败（口令/UUID 不符） | 2 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 148 | 7 | 13 | `pool/pool_v2ray.txt` |
| xray | 578 | 60 | 14 | `pool/pool_xray.txt` |
| clash | 360 | 55 | 17 | `pool/pool_clash.yaml` |
| singbox | 376 | 103 | 17 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| zhuhaiuk/free-nodes | 12 | 8 | 67% | 2333ms | 62.7 |
| ermaozi01/free_clash_vpn | 69 | 28 | 41% | 2201ms | 45.2 |
| HotDrify/drifyconfigs | 15 | 6 | 40% | 1534ms | 48.8 |
| snakem982/proxypool | 92 | 19 | 21% | 1581ms | 35.0 |
| hello-world-1989/cn-news | 10 | 2 | 20% | 307ms | 42.2 |
| 0xRadikal/Free-v2ray-Configs | 248 | 49 | 20% | 1824ms | 32.9 |
| Areral/ScarletDevil | 385 | 73 | 19% | 1483ms | 34.4 |
| YawStar/Proxy-Hunter | 32 | 6 | 19% | 1900ms | 31.7 |
| F0rc3Run/F0rc3Run | 11 | 2 | 18% | 2387ms | 28.4 |
| rekt0ro/ProxyRift | 282 | 38 | 13% | 2444ms | 24.8 |
| Mehinator/Derafsh | 105 | 5 | 5% | 2701ms | 17.1 |
| whoahaow/rjsxrd | 850 | 36 | 4% | 1774ms | 22.3 |
| MohammadBahemmat/V2ray-Collector | 145 | 4 | 3% | 1761ms | 21.4 |
| shabane/kamaji | 87 | 2 | 2% | 2068ms | 19.2 |
| rtwo2/FastNodes | 1356 | 6 | 0% | 876ms | 25.1 |
| aviamastersgh/vpn-free-russia | 1131 | 1 | 0% | 1464ms | 21.3 |
| sakha1370/OpenRay | 1146 | 1 | 0% | 1442ms | 21.4 |
| bzfq21/proxy-singbox | 150 | 0 | 0% | -ms | 0.0 |
| ishalumi/proxy-node-collector | 778 | 0 | 0% | -ms | 0.0 |
| AmazingCoderA/PypsCFG | 152 | 0 | 0% | -ms | 0.0 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 122 | 0 | 0% | -ms | 0.0 |
| 10Dream/sub-mod | 1346 | 0 | 0% | -ms | 0.0 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | 20 | 0 | 0% | -ms | 0.0 |
| peasoft/NoMoreWalls | 3 | 0 | 0% | -ms | 0.0 |
| NiREvil/vless | 1 | 0 | 0% | -ms | 0.0 |
| … | 共 27 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（20 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.215.163:8443` | ss | 292ms | hello-world-1989/cn-news |
| `178.17.58.55:443` | hysteria2 | 992ms | rtwo2/FastNodes |
| `202.50.253.45:19999` | ss | 1065ms | ermaozi01/free_clash_vpn |
| `51.75.118.18:20113` | vless | 1115ms | shabane/kamaji |
| `213.171.31.83:443` | vless | 1170ms | Areral/ScarletDevil |
| `202.50.253.18:19999` | ss | 1340ms | ermaozi01/free_clash_vpn |
| `89.144.8.91:18888` | hysteria2 | 1642ms | MohammadBahemmat/V2ray-Collector |
| `202.50.253.99:19999` | ss | 1722ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 1922ms | ermaozi01/free_clash_vpn |
| `luminexorizon.ink:443` | vless | 2171ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 2316ms | ermaozi01/free_clash_vpn |
| `starlink-ft.251313.xyz:443` | hysteria2 | 2347ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 2352ms | ermaozi01/free_clash_vpn |
| `202.50.253.27:19999` | ss | 2488ms | ermaozi01/free_clash_vpn |
| `201.24.116.192:443` | vless | 2708ms | zhuhaiuk/free-nodes |
| `ipfast.kingmna.com:443` | trojan | 2944ms | Mehinator/Derafsh |
| `201.51.12.98:443` | vless | 3204ms | zhuhaiuk/free-nodes |
| `mi5678uyg-production.up.railway.app:443` | vless | 3234ms | rekt0ro/ProxyRift |
| `202.50.253.54:19999` | ss | 3290ms | 0xRadikal/Free-v2ray-Configs |
| `167.17.179.175:443` | hysteria2 | 3294ms | rekt0ro/ProxyRift |

#### xray（74 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.215.163:8443` | ss | 322ms | hello-world-1989/cn-news |
| `163.245.42.87:443` | vless | 922ms | 0xRadikal/Free-v2ray-Configs |
| `185.79.19.8:443` | vless | 959ms | snakem982/proxypool |
| `185.231.204.244:443` | vless | 970ms | 0xRadikal/Free-v2ray-Configs |
| `185.79.19.7:443` | vless | 988ms | 0xRadikal/Free-v2ray-Configs |
| `serv1.fishtohome.ru:443` | vless | 995ms | 0xRadikal/Free-v2ray-Configs |
| `88.216.60.73:443` | vless | 1037ms | whoahaow/rjsxrd |
| `79.182.39.138:443` | vless | 1039ms | Areral/ScarletDevil |
| `153.76.204.5:443` | vless | 1076ms | whoahaow/rjsxrd |
| `89.125.175.24:8443` | vless | 1091ms | 0xRadikal/Free-v2ray-Configs |
| `88.216.189.20:8443` | vless | 1112ms | snakem982/proxypool |
| `178.130.46.226:443` | vless | 1112ms | 0xRadikal/Free-v2ray-Configs |
| `93.183.127.54:2087` | vless | 1119ms | Mehinator/Derafsh |
| `136.148.208.218:443` | vless | 1126ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.18:19999` | ss | 1147ms | ermaozi01/free_clash_vpn |
| `47.85.201.22:443` | ss | 1159ms | snakem982/proxypool |
| `109.71.245.99:8443` | vless | 1231ms | 0xRadikal/Free-v2ray-Configs |
| `89.23.107.105:443` | vless | 1231ms | rekt0ro/ProxyRift |
| `84.32.248.124:443` | vless | 1240ms | whoahaow/rjsxrd |
| `217.60.27.93:443` | vless | 1296ms | rekt0ro/ProxyRift |
| `23.155.44.105:443` | vless | 1300ms | snakem982/proxypool |
| `31.77.236.131:443` | vless | 1302ms | rekt0ro/ProxyRift |
| `win2loxfde0202.gggrelay.org:54528` | vless | 1321ms | 0xRadikal/Free-v2ray-Configs |
| `195.72.62.7:443` | vless | 1347ms | snakem982/proxypool |
| `84.32.149.222:443` | vless | 1353ms | whoahaow/rjsxrd |
| `193.233.90.115:8443` | vless | 1370ms | whoahaow/rjsxrd |
| `89.106.88.126:443` | vless | 1380ms | 0xRadikal/Free-v2ray-Configs |
| `188.225.24.62:443` | vless | 1413ms | YawStar/Proxy-Hunter |
| `84.32.54.237:443` | vless | 1425ms | whoahaow/rjsxrd |
| `89.125.175.55:8443` | vless | 1440ms | 0xRadikal/Free-v2ray-Configs |
| `ee.point.cookie-line.cc:443` | vless | 1469ms | rekt0ro/ProxyRift |
| `77.83.245.22:443` | vless | 1539ms | whoahaow/rjsxrd |
| `138.16.206.147:443` | vless | 1569ms | whoahaow/rjsxrd |
| `84.23.52.104:9071` | vless | 1608ms | whoahaow/rjsxrd |
| `179.254.127.194:443` | vless | 1617ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.239.238:443` | vless | 1622ms | whoahaow/rjsxrd |
| `194.55.167.133:443` | vless | 1624ms | 0xRadikal/Free-v2ray-Configs |
| `83.141.70.167:443` | vless | 1660ms | HotDrify/drifyconfigs |
| `77.221.151.94:443` | vless | 1697ms | whoahaow/rjsxrd |
| `88.216.214.159:443` | vless | 1712ms | HotDrify/drifyconfigs |
| … | 共 74 个 | | |

#### clash（72 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `15.188.27.50:443` | ss | 726ms | rtwo2/FastNodes |
| `88.216.211.36:443` | vless | 884ms | whoahaow/rjsxrd |
| `15.236.134.147:443` | ss | 891ms | rtwo2/FastNodes |
| `89.23.107.105:443` | vless | 947ms | rekt0ro/ProxyRift |
| `84.32.248.124:443` | vless | 1009ms | whoahaow/rjsxrd |
| `163.245.42.87:443` | vless | 1019ms | 0xRadikal/Free-v2ray-Configs |
| `sweden.dance-tonic.rutube.info:8443` | vless | 1042ms | snakem982/proxypool |
| `89.144.8.91:18888` | hysteria2 | 1053ms | MohammadBahemmat/V2ray-Collector |
| `84.32.149.211:443` | vless | 1057ms | rekt0ro/ProxyRift |
| `88.216.189.20:8443` | vless | 1082ms | snakem982/proxypool |
| `23.129.180.171:443` | vless | 1113ms | 0xRadikal/Free-v2ray-Configs |
| `ee126.own-homelab.cloud:443` | vless | 1134ms | 0xRadikal/Free-v2ray-Configs |
| `84.32.149.222:443` | vless | 1157ms | whoahaow/rjsxrd |
| `202.50.253.18:19999` | ss | 1173ms | ermaozi01/free_clash_vpn |
| `201.51.12.98:443` | vless | 1177ms | zhuhaiuk/free-nodes |
| `37.49.225.93:443` | vless | 1183ms | whoahaow/rjsxrd |
| `136.148.208.218:443` | vless | 1193ms | 0xRadikal/Free-v2ray-Configs |
| `178.130.46.226:443` | vless | 1208ms | 0xRadikal/Free-v2ray-Configs |
| `zfapi.zalolink.com:55688` | vless | 1210ms | 0xRadikal/Free-v2ray-Configs |
| `win2loxfde0202.gggrelay.org:54528` | vless | 1214ms | 0xRadikal/Free-v2ray-Configs |
| `89.106.88.126:443` | vless | 1221ms | 0xRadikal/Free-v2ray-Configs |
| `176.98.176.60:443` | vless | 1221ms | Areral/ScarletDevil |
| `88.216.214.159:443` | vless | 1244ms | HotDrify/drifyconfigs |
| `84.32.108.7:443` | vless | 1249ms | rekt0ro/ProxyRift |
| `vpn.asdfghjuyt.ru:9443` | vless | 1260ms | 0xRadikal/Free-v2ray-Configs |
| `serv1.fishtohome.ru:443` | vless | 1263ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 1279ms | ermaozi01/free_clash_vpn |
| `195.72.62.7:443` | vless | 1281ms | snakem982/proxypool |
| `77.83.245.22:443` | vless | 1327ms | whoahaow/rjsxrd |
| `129.101.100.219:443` | vless | 1362ms | YawStar/Proxy-Hunter |
| `72.56.4.84:443` | vless | 1408ms | snakem982/proxypool |
| `zfapi.zalolink.com:43149` | vless | 1433ms | ermaozi01/free_clash_vpn |
| `83.141.70.167:443` | vless | 1448ms | HotDrify/drifyconfigs |
| `193.160.208.240:443` | vless | 1453ms | 0xRadikal/Free-v2ray-Configs |
| `48.103.120.3:443` | vless | 1516ms | 0xRadikal/Free-v2ray-Configs |
| `47.85.201.22:443` | ss | 1528ms | snakem982/proxypool |
| `138.124.181.197:443` | vless | 1560ms | rekt0ro/ProxyRift |
| `201.51.11.65:443` | vless | 1568ms | rekt0ro/ProxyRift |
| `130.78.30.147:443` | vless | 1681ms | whoahaow/rjsxrd |
| `ce5afbt.us14.h1clayd.click:443` | vless | 1790ms | rekt0ro/ProxyRift |
| … | 共 72 个 | | |

#### singbox（120 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `139.180.215.25:443` | vless | 544ms | Areral/ScarletDevil |
| `172.105.212.91:443` | vless | 572ms | Areral/ScarletDevil |
| `172.238.18.103:443` | vless | 575ms | Areral/ScarletDevil |
| `139.162.91.250:443` | vless | 579ms | Areral/ScarletDevil |
| `139.162.125.126:443` | vless | 593ms | Areral/ScarletDevil |
| `139.162.91.137:443` | vless | 602ms | Areral/ScarletDevil |
| `139.162.91.249:443` | vless | 606ms | Areral/ScarletDevil |
| `139.162.91.200:443` | vless | 612ms | Areral/ScarletDevil |
| `172.104.86.181:443` | vless | 626ms | Areral/ScarletDevil |
| `172.104.186.205:443` | vless | 638ms | Areral/ScarletDevil |
| `139.162.101.74:443` | vless | 647ms | Areral/ScarletDevil |
| `139.162.91.224:443` | vless | 649ms | Areral/ScarletDevil |
| `172.105.197.24:443` | vless | 665ms | Areral/ScarletDevil |
| `172.237.14.205:443` | vless | 683ms | Areral/ScarletDevil |
| `172.104.105.212:443` | vless | 695ms | Areral/ScarletDevil |
| `172.105.216.21:443` | vless | 696ms | Areral/ScarletDevil |
| `172.105.203.15:443` | vless | 708ms | Areral/ScarletDevil |
| `139.162.89.151:443` | vless | 731ms | Areral/ScarletDevil |
| `139.180.221.53:443` | vless | 776ms | Areral/ScarletDevil |
| `149.28.152.20:443` | vless | 783ms | Areral/ScarletDevil |
| `13.38.60.238:443` | ss | 839ms | rtwo2/FastNodes |
| `139.162.91.239:443` | vless | 862ms | Areral/ScarletDevil |
| `139.162.91.232:443` | vless | 879ms | Areral/ScarletDevil |
| `15.236.134.147:443` | ss | 888ms | rtwo2/FastNodes |
| `172.104.48.194:443` | vless | 912ms | Areral/ScarletDevil |
| `15.188.27.50:443` | ss | 923ms | rtwo2/FastNodes |
| `163.245.42.87:443` | vless | 988ms | 0xRadikal/Free-v2ray-Configs |
| `139.162.20.241:443` | vless | 989ms | Areral/ScarletDevil |
| `sweden.dance-tonic.rutube.info:8443` | vless | 1023ms | snakem982/proxypool |
| `89.106.88.126:443` | vless | 1083ms | 0xRadikal/Free-v2ray-Configs |
| `89.23.107.105:443` | vless | 1087ms | rekt0ro/ProxyRift |
| `88.216.60.73:443` | vless | 1092ms | whoahaow/rjsxrd |
| `88.216.189.20:8443` | vless | 1096ms | snakem982/proxypool |
| `202.50.253.27:19999` | ss | 1166ms | ermaozi01/free_clash_vpn |
| `84.32.248.124:443` | vless | 1182ms | whoahaow/rjsxrd |
| `172.233.139.212:443` | vless | 1183ms | Areral/ScarletDevil |
| `172.235.37.163:443` | vless | 1189ms | Areral/ScarletDevil |
| `202.50.253.63:19999` | ss | 1212ms | ermaozi01/free_clash_vpn |
| `172.235.50.209:443` | vless | 1230ms | Areral/ScarletDevil |
| `172.239.67.142:443` | vless | 1238ms | Areral/ScarletDevil |
| … | 共 120 个 | | |

## 2026-11-15 23:00

- 预筛：TCP 连通 8809/8983 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 15/2514 = 0.6%（2026-11-14）→ 目标 30 个约需 5028，取 2500；xray 上次 11/1398 = 0.8%（2026-11-14）→ 目标 30 个约需 3813，取 2500；clash 上次 12/2365 = 0.5%（2026-11-14）→ 目标 30 个约需 5912，取 2500；singbox 上次 12/1992 = 0.6%（2026-11-14）→ 目标 30 个约需 4980，取 2500
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：53.6 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2510 | 21 | 0.8% | 7 | 23 | 2459 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2505 | 52 | 2.1% | 1 | 16 | 2436 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2505 | 36 | 1.5% | 0 | 29 | 2440 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2507 | 17 | 0.7% | 0 | 28 | 2462 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 21 | 2480 | 1% |
| v2ray | github | 9 | 21 | 43% |
| v2ray | x | 19 | 21 | 90% |
| v2ray | cloudflare | 18 | 21 | 86% |
| v2ray | youtube | 14 | 21 | 67% |
| xray | primary | 52 | 2489 | 2% |
| xray | github | 21 | 52 | 40% |
| xray | x | 37 | 52 | 71% |
| xray | cloudflare | 36 | 52 | 69% |
| xray | youtube | 36 | 52 | 69% |
| clash | primary | 36 | 2476 | 1% |
| clash | github | 17 | 36 | 47% |
| clash | x | 17 | 36 | 47% |
| clash | cloudflare | 22 | 36 | 61% |
| clash | youtube | 20 | 36 | 56% |
| singbox | primary | 17 | 2479 | 1% |
| singbox | github | 5 | 17 | 29% |
| singbox | x | 11 | 17 | 65% |
| singbox | cloudflare | 10 | 17 | 59% |
| singbox | youtube | 10 | 17 | 59% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 17 | 14 | 0.42 | 21.99 |
| xray | 18 | 11 | 0.93 | 5.67 |
| clash | 20 | 16 | 2.49 | 8.11 |
| singbox | 17 | 16 | 0.91 | 23.7 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1775 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 679 |
| v2ray | 配置被内核拒绝（参数不符） | 23 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 7 |
| v2ray | 网络层失败 | 5 |
| xray | 连接超时 | 1906 |
| xray | TLS 握手失败（证书/协议不匹配） | 332 |
| xray | 网络层失败 | 189 |
| xray | 配置被内核拒绝（参数不符） | 16 |
| xray | 连接被重置 | 9 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1884 |
| clash | TLS 握手失败（证书/协议不匹配） | 396 |
| clash | 网络层失败 | 160 |
| clash | 配置被内核拒绝（参数不符） | 29 |
| singbox | 连接被重置 | 1853 |
| singbox | TLS 握手失败（证书/协议不匹配） | 605 |
| singbox | 配置被内核拒绝（参数不符） | 28 |
| singbox | 认证失败（口令/UUID 不符） | 4 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 177 | 5 | 16 | `pool/pool_v2ray.txt` |
| xray | 611 | 38 | 14 | `pool/pool_xray.txt` |
| clash | 342 | 29 | 7 | `pool/pool_clash.yaml` |
| singbox | 314 | 10 | 7 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| HamoonSoleimani/Pr0xySh4rk | 4 | 2 | 50% | 1660ms | 55.0 |
| hello-world-1989/cn-news | 10 | 3 | 30% | 623ms | 47.3 |
| zhuhaiuk/free-nodes | 22 | 6 | 27% | 2373ms | 34.9 |
| ermaozi01/free_clash_vpn | 72 | 18 | 25% | 1972ms | 35.7 |
| VoroninaYanina/free-nodes | 32 | 7 | 22% | 3023ms | 27.2 |
| YawStar/Proxy-Hunter | 31 | 6 | 19% | 2327ms | 29.6 |
| F0rc3Run/F0rc3Run | 20 | 2 | 10% | 2597ms | 21.4 |
| 0xRadikal/Free-v2ray-Configs | 86 | 6 | 7% | 1505ms | 25.9 |
| rekt0ro/ProxyRift | 708 | 48 | 7% | 2245ms | 21.3 |
| snakem982/proxypool | 52 | 3 | 6% | 3064ms | 15.7 |
| Mehinator/Derafsh | 96 | 3 | 3% | 1825ms | 21.2 |
| Areral/ScarletDevil | 231 | 6 | 3% | 2207ms | 18.6 |
| whoahaow/rjsxrd | 749 | 7 | 1% | 1839ms | 19.6 |
| sakha1370/OpenRay | 332 | 1 | 0% | 2115ms | 17.5 |
| rtwo2/FastNodes | 1501 | 4 | 0% | 778ms | 25.5 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 454 | 1 | 0% | 1784ms | 19.5 |
| ishalumi/proxy-node-collector | 1500 | 3 | 0% | 1548ms | 20.9 |
| MohammadBahemmat/V2ray-Collector | 387 | 0 | 0% | -ms | 0.0 |
| AmazingCoderA/PypsCFG | 16 | 0 | 0% | -ms | 0.0 |
| aviamastersgh/vpn-free-russia | 1214 | 0 | 0% | -ms | 0.0 |
| adiwzx/freenode | 80 | 0 | 0% | -ms | 0.0 |
| jafarm83/ConfigV2Ray | 44 | 0 | 0% | -ms | 0.0 |
| bzfq21/proxy-singbox | 88 | 0 | 0% | -ms | 0.0 |
| 10Dream/sub-mod | 736 | 0 | 0% | -ms | 0.0 |
| fmw86/free-proxy-pool | 1500 | 0 | 0% | -ms | 0.0 |
| … | 共 30 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（21 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `112.49.65.212:18000` | trojan | 223ms | rtwo2/FastNodes |
| `56.10.12.77:8443` | ss | 548ms | hello-world-1989/cn-news |
| `213.182.201.138:3090` | vless | 929ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.81:19999` | ss | 1011ms | ermaozi01/free_clash_vpn |
| `202.50.253.27:19999` | ss | 1119ms | ermaozi01/free_clash_vpn |
| `178.17.58.55:443` | hysteria2 | 1176ms | rtwo2/FastNodes |
| `202.50.253.36:19999` | ss | 1185ms | ermaozi01/free_clash_vpn |
| `202.50.253.18:19999` | ss | 1409ms | F0rc3Run/F0rc3Run |
| `202.50.253.72:19999` | ss | 1516ms | ermaozi01/free_clash_vpn |
| `fastly2.dunnexa.ir:443` | trojan | 1570ms | HamoonSoleimani/Pr0xySh4rk |
| `202.50.253.99:19999` | ss | 1651ms | ermaozi01/free_clash_vpn |
| `vps3.nemnogogo.com:443` | vless | 1938ms | zhuhaiuk/free-nodes |
| `202.50.253.63:19999` | ss | 1945ms | ermaozi01/free_clash_vpn |
| `202.50.253.45:19999` | ss | 1993ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 2006ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24413` | trojan | 2389ms | VoroninaYanina/free-nodes |
| `46.243.233.165:59715` | vless | 2448ms | whoahaow/rjsxrd |
| `v1us9.stablenode.cloud:24421` | trojan | 2693ms | VoroninaYanina/free-nodes |
| `167.17.179.175:443` | hysteria2 | 2710ms | rekt0ro/ProxyRift |
| `201.24.116.192:443` | vless | 3456ms | zhuhaiuk/free-nodes |
| `v1us9.stablenode.cloud:24422` | trojan | 4764ms | VoroninaYanina/free-nodes |

#### xray（52 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `56.10.12.77:8443` | ss | 443ms | hello-world-1989/cn-news |
| `3.71.179.221:443` | ss | 732ms | rekt0ro/ProxyRift |
| `92.5.55.38:59924` | ss | 746ms | rekt0ro/ProxyRift |
| `3.79.47.19:443` | ss | 809ms | rekt0ro/ProxyRift |
| `56.10.12.77:443` | vless | 879ms | hello-world-1989/cn-news |
| `179.254.127.194:443` | vless | 1054ms | rekt0ro/ProxyRift |
| `zfapi.zalolink.com:42120` | vless | 1070ms | ishalumi/proxy-node-collector |
| `202.50.253.36:19999` | ss | 1110ms | ermaozi01/free_clash_vpn |
| `151.101.36.128:443` | vless | 1125ms | rekt0ro/ProxyRift |
| `150.241.75.103:443` | vless | 1209ms | rekt0ro/ProxyRift |
| `202.50.253.81:19999` | ss | 1222ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 1223ms | ermaozi01/free_clash_vpn |
| `202.50.253.45:19999` | ss | 1343ms | ermaozi01/free_clash_vpn |
| `timete.hagrid-connected.com:443` | vless | 1350ms | 0xRadikal/Free-v2ray-Configs |
| `157.173.30.95:443` | vless | 1373ms | rekt0ro/ProxyRift |
| `179.254.127.219:443` | vless | 1381ms | whoahaow/rjsxrd |
| `31.76.31.240:4443` | vless | 1464ms | rekt0ro/ProxyRift |
| `201.51.12.98:443` | vless | 1475ms | zhuhaiuk/free-nodes |
| `176.109.101.18:443` | vless | 1520ms | whoahaow/rjsxrd |
| `136.148.213.149:443` | vless | 1530ms | Areral/ScarletDevil |
| `196.196.149.34:443` | vless | 1549ms | rekt0ro/ProxyRift |
| `finland.freegate.win:443` | vless | 1559ms | rekt0ro/ProxyRift |
| `zfapi.zalolink.com:11802` | vless | 1694ms | YawStar/Proxy-Hunter |
| `tgfree.rush-server.com:443` | vless | 1784ms | R3ZARAHIMI/tg-v2ray-configs-every2h |
| `151.101.36.2:443` | vless | 1858ms | Mehinator/Derafsh |
| `217.60.27.93:443` | vless | 1957ms | Mehinator/Derafsh |
| `201.24.116.192:443` | vless | 1976ms | zhuhaiuk/free-nodes |
| `riga.freegate.win:443` | vless | 1983ms | rekt0ro/ProxyRift |
| `84.54.57.122:443` | vless | 2008ms | rekt0ro/ProxyRift |
| `83.171.241.182:25155` | vless | 2045ms | rekt0ro/ProxyRift |
| `31.76.114.22:443` | vless | 2083ms | ishalumi/proxy-node-collector |
| `83.171.241.182:443` | vless | 2094ms | whoahaow/rjsxrd |
| `arranged-samuel-cradle-hayes.trycloudflare.com:443` | vmess | 2115ms | sakha1370/OpenRay |
| `202.50.253.72:19999` | ss | 2283ms | ermaozi01/free_clash_vpn |
| `13.143.232.205:443` | vless | 2356ms | rekt0ro/ProxyRift |
| `base.hosamobenl.co.uk:443` | vless | 2413ms | zhuhaiuk/free-nodes |
| `185.71.216.177:2194` | vless | 2537ms | rekt0ro/ProxyRift |
| `us032014.ssgreen.org:443` | vmess | 2568ms | rekt0ro/ProxyRift |
| `202.50.253.63:19999` | ss | 2576ms | ermaozi01/free_clash_vpn |
| `34.55.45.96:443` | vless | 2622ms | rekt0ro/ProxyRift |
| … | 共 52 个 | | |

#### clash（36 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.79.47.19:443` | ss | 718ms | rekt0ro/ProxyRift |
| `3.71.179.221:443` | ss | 810ms | rekt0ro/ProxyRift |
| `213.182.201.138:3090` | vless | 1087ms | 0xRadikal/Free-v2ray-Configs |
| `213.171.31.83:443` | vless | 1173ms | rekt0ro/ProxyRift |
| `176.109.101.18:443` | vless | 1262ms | whoahaow/rjsxrd |
| `34.55.45.96:443` | vless | 1325ms | rekt0ro/ProxyRift |
| `112.49.65.212:18000` | trojan | 1435ms | rtwo2/FastNodes |
| `176.98.176.60:443` | vless | 1451ms | 0xRadikal/Free-v2ray-Configs |
| `zfapi.zalolink.com:42120` | vless | 1491ms | ishalumi/proxy-node-collector |
| `72.56.4.84:443` | vless | 1573ms | YawStar/Proxy-Hunter |
| `zfapi.zalolink.com:46957` | vless | 1631ms | Areral/ScarletDevil |
| `151.101.36.2:443` | vless | 1659ms | Mehinator/Derafsh |
| `31.76.31.240:4443` | vless | 1667ms | rekt0ro/ProxyRift |
| `196.196.208.20:443` | vless | 1943ms | rekt0ro/ProxyRift |
| `104.171.133.213:443` | vless | 2012ms | 0xRadikal/Free-v2ray-Configs |
| `zfapi.zalolink.com:11802` | vless | 2126ms | YawStar/Proxy-Hunter |
| `zfapi.zalolink.com:30322` | vless | 2177ms | YawStar/Proxy-Hunter |
| `83.171.241.182:443` | vless | 2178ms | whoahaow/rjsxrd |
| `153.56.228.151:443` | vless | 2202ms | 0xRadikal/Free-v2ray-Configs |
| `185.71.216.95:2091` | vless | 2230ms | rekt0ro/ProxyRift |
| `196.245.52.188:443` | vless | 2231ms | snakem982/proxypool |
| `179.254.92.134:443` | vless | 2251ms | YawStar/Proxy-Hunter |
| `d4a338t.pl8.h1clayd.click:443` | vless | 2258ms | rekt0ro/ProxyRift |
| `185.71.216.177:2089` | vless | 2305ms | rekt0ro/ProxyRift |
| `147.224.233.249:63690` | vless | 2315ms | rekt0ro/ProxyRift |
| `13.143.232.205:443` | vless | 2697ms | rekt0ro/ProxyRift |
| `185.71.216.94:2090` | vless | 2807ms | rekt0ro/ProxyRift |
| `f3b21at.de18.h1clayd.click:443` | vless | 2943ms | Areral/ScarletDevil |
| `13.140.86.73:6079` | ss | 3318ms | snakem982/proxypool |
| `v1us9.stablenode.cloud:24422` | trojan | 3521ms | VoroninaYanina/free-nodes |
| `185.71.216.177:2093` | vless | 3742ms | rekt0ro/ProxyRift |
| `185.71.216.177:2194` | vless | 3860ms | rekt0ro/ProxyRift |
| `196.196.149.80:443` | vless | 4139ms | YawStar/Proxy-Hunter |
| `196.196.149.34:443` | vless | 4369ms | rekt0ro/ProxyRift |
| `185.71.216.94:2194` | vless | 4566ms | rekt0ro/ProxyRift |
| `185.71.216.95:2092` | vless | 4863ms | rekt0ro/ProxyRift |

#### singbox（17 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `112.49.65.212:18000` | trojan | 276ms | rtwo2/FastNodes |
| `3.79.47.19:443` | ss | 796ms | rekt0ro/ProxyRift |
| `3.71.179.221:443` | ss | 983ms | rekt0ro/ProxyRift |
| `ench-snet-app.w-ctrip.cn:34926` | trojan | 1173ms | rekt0ro/ProxyRift |
| `fastly2.dunnexa.ir:443` | trojan | 1749ms | HamoonSoleimani/Pr0xySh4rk |
| `v1us9.stablenode.cloud:24421` | trojan | 1757ms | VoroninaYanina/free-nodes |
| `167.17.179.175:443` | hysteria2 | 1772ms | rekt0ro/ProxyRift |
| `172.235.36.156:443` | vless | 1982ms | Areral/ScarletDevil |
| `83.171.241.182:443` | vless | 1992ms | whoahaow/rjsxrd |
| `172.236.241.130:443` | vless | 2086ms | Areral/ScarletDevil |
| `v1us9.stablenode.cloud:24413` | trojan | 2352ms | VoroninaYanina/free-nodes |
| `185.71.216.177:2089` | vless | 2970ms | rekt0ro/ProxyRift |
| `172.233.129.172:443` | vless | 3072ms | Areral/ScarletDevil |
| `185.71.216.95:2093` | vless | 3184ms | rekt0ro/ProxyRift |
| `185.71.216.95:2091` | vless | 3339ms | rekt0ro/ProxyRift |
| `v1us9.stablenode.cloud:24422` | trojan | 3686ms | VoroninaYanina/free-nodes |
| `185.71.216.177:2093` | vless | 3885ms | rekt0ro/ProxyRift |

## 2026-11-14 22:50

- 预筛：TCP 连通 12110/12380 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 17/2513 = 0.7%（2026-11-13）→ 目标 30 个约需 4435，取 2500；xray 上次 54/2504 = 2.2%（2026-11-13）→ 目标 30 个约需 1391，取 1391；clash 上次 32/2511 = 1.3%（2026-11-13）→ 目标 30 个约需 2354，取 2354；singbox 上次 38/2510 = 1.5%（2026-11-13）→ 目标 30 个约需 1982，取 1982
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：42.5 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2514 | 15 | 0.6% | 7 | 20 | 2472 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 1398 | 11 | 0.8% | 4 | 4 | 1379 | 截断（上限 1391） | `nodes/available_xray.txt` |
| clash | 2365 | 12 | 0.5% | 0 | 5 | 2348 | 截断（上限 2354） | `nodes/available_clash.yaml` |
| singbox | 1992 | 12 | 0.6% | 0 | 21 | 1959 | 截断（上限 1982） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 15 | 2487 | 1% |
| v2ray | github | 4 | 15 | 27% |
| v2ray | x | 12 | 15 | 80% |
| v2ray | cloudflare | 7 | 15 | 47% |
| v2ray | youtube | 10 | 15 | 67% |
| xray | primary | 11 | 1356 | 1% |
| xray | github | 4 | 11 | 36% |
| xray | x | 5 | 11 | 45% |
| xray | cloudflare | 9 | 11 | 82% |
| xray | youtube | 8 | 11 | 73% |
| clash | primary | 12 | 2360 | 1% |
| clash | github | 10 | 12 | 83% |
| clash | x | 8 | 12 | 67% |
| clash | cloudflare | 11 | 12 | 92% |
| clash | youtube | 9 | 12 | 75% |
| singbox | primary | 12 | 1932 | 1% |
| singbox | github | 4 | 12 | 33% |
| singbox | x | 10 | 12 | 83% |
| singbox | cloudflare | 9 | 12 | 75% |
| singbox | youtube | 10 | 12 | 83% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 15 | 13 | 0.37 | 29.24 |
| xray | 11 | 7 | 0.28 | 2.77 |
| clash | 12 | 10 | 1.86 | 25.9 |
| singbox | 12 | 10 | 0.51 | 26.48 |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1933 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 538 |
| v2ray | 配置被内核拒绝（参数不符） | 20 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 7 |
| v2ray | 网络层失败 | 1 |
| xray | 连接超时 | 969 |
| xray | TLS 握手失败（证书/协议不匹配） | 225 |
| xray | 网络层失败 | 137 |
| xray | 内核启动失败或超时 | 36 |
| xray | 连接被重置 | 12 |
| xray | 该内核不支持（协议/传输/加密/插件） | 4 |
| xray | 配置被内核拒绝（参数不符） | 4 |
| clash | 连接超时 | 1888 |
| clash | TLS 握手失败（证书/协议不匹配） | 320 |
| clash | 网络层失败 | 140 |
| clash | 配置被内核拒绝（参数不符） | 5 |
| singbox | 连接被重置 | 1556 |
| singbox | TLS 握手失败（证书/协议不匹配） | 361 |
| singbox | 内核启动失败或超时 | 39 |
| singbox | 配置被内核拒绝（参数不符） | 21 |
| singbox | 认证失败（口令/UUID 不符） | 3 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 208 | 7 | 8 | `pool/pool_v2ray.txt` |
| xray | 646 | 5 | 6 | `pool/pool_xray.txt` |
| clash | 356 | 10 | 2 | `pool/pool_clash.yaml` |
| singbox | 339 | 5 | 7 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| hello-world-1989/cn-news | 10 | 4 | 40% | 1678ms | 47.9 |
| ermaozi01/free_clash_vpn | 59 | 20 | 34% | 2011ms | 41.7 |
| Areral/ScarletDevil | 78 | 7 | 9% | 2322ms | 22.4 |
| rekt0ro/ProxyRift | 174 | 10 | 6% | 2226ms | 20.7 |
| MohammadBahemmat/V2ray-Collector | 98 | 1 | 1% | 1076ms | 24.3 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 164 | 1 | 1% | 2376ms | 16.2 |
| whoahaow/rjsxrd | 252 | 1 | 0% | 1326ms | 22.3 |
| aviamastersgh/vpn-free-russia | 472 | 1 | 0% | 922ms | 24.6 |
| rtwo2/FastNodes | 2687 | 5 | 0% | 563ms | 26.8 |
| asgharkapk/Sub-Config-Extractor | 1233 | 0 | 0% | -ms | 0.0 |
| LeilaoMi/AutoMergePublicNodes-Optimized | 61 | 0 | 0% | -ms | 0.0 |
| F0rc3Run/F0rc3Run | 21 | 0 | 0% | -ms | 0.0 |
| AmazingCoderA/PypsCFG | 638 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 652 | 0 | 0% | -ms | 0.0 |
| 10Dream/sub-mod | 1233 | 0 | 0% | -ms | 0.0 |
| Mokafela/Config-Finder | 110 | 0 | 0% | -ms | 0.0 |
| crashgfw/free-airport-nodes | 32 | 0 | 0% | -ms | 0.0 |
| SnapdragonLee/SystemProxy | 16 | 0 | 0% | -ms | 0.0 |
| FLAT447/v2ray-lists | 13 | 0 | 0% | -ms | 0.0 |
| ProblemTheCode/SylphNet-public | 8 | 0 | 0% | -ms | 0.0 |
| Idolvpn/Automate-V2ray-Config-Collector | 44 | 0 | 0% | -ms | 0.0 |
| bzfq21/proxy-singbox | 16 | 0 | 0% | -ms | 0.0 |
| Mehinator/Derafsh | 7 | 0 | 0% | -ms | 0.0 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | 156 | 0 | 0% | -ms | 0.0 |
| cheshi888/freesub-v2 | 4 | 0 | 0% | -ms | 0.0 |
| … | 共 32 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（15 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `112.49.65.212:18000` | trojan | 316ms | rtwo2/FastNodes |
| `47.129.144.40:8443` | ss | 1009ms | hello-world-1989/cn-news |
| `202.50.253.54:19999` | ss | 1013ms | ermaozi01/free_clash_vpn |
| `202.50.253.63:19999` | ss | 1016ms | ermaozi01/free_clash_vpn |
| `yyy.ahbpanel.ir:1081` | ss | 1076ms | MohammadBahemmat/V2ray-Collector |
| `178.17.58.55:443` | hysteria2 | 1215ms | rtwo2/FastNodes |
| `204.11.2.93:443` | vless | 1779ms | rekt0ro/ProxyRift |
| `202.50.253.99:19999` | ss | 1892ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 2043ms | ermaozi01/free_clash_vpn |
| `81.90.17.166:443` | hysteria2 | 2047ms | Areral/ScarletDevil |
| `177.1.187.155:443` | vless | 2208ms | rekt0ro/ProxyRift |
| `202.50.253.72:19999` | ss | 2266ms | ermaozi01/free_clash_vpn |
| `130.49.163.188:443` | hysteria2 | 2618ms | Areral/ScarletDevil |
| `202.50.253.81:19999` | ss | 3231ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 3303ms | ermaozi01/free_clash_vpn |

#### xray（11 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.90:19999` | ss | 1138ms | ermaozi01/free_clash_vpn |
| `47.129.144.40:8443` | ss | 1201ms | hello-world-1989/cn-news |
| `hkg1.angelsleep9.com:443` | vless | 1326ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 1334ms | ermaozi01/free_clash_vpn |
| `202.50.253.72:19999` | ss | 1557ms | ermaozi01/free_clash_vpn |
| `b6d267t.es10.h1clayd.shop:443` | vless | 2166ms | rekt0ro/ProxyRift |
| `202.50.253.99:19999` | ss | 2343ms | ermaozi01/free_clash_vpn |
| `rma7.rmaaccshop.ir:12146` | vmess | 2446ms | rekt0ro/ProxyRift |
| `202.50.253.81:19999` | ss | 2567ms | ermaozi01/free_clash_vpn |
| `fremont.freegate.win:443` | vless | 2587ms | rekt0ro/ProxyRift |
| `202.50.253.18:19999` | ss | 2938ms | ermaozi01/free_clash_vpn |

#### clash（12 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `112.49.65.212:18000` | trojan | 209ms | rtwo2/FastNodes |
| `163.61.182.194:34646` | vless | 695ms | rtwo2/FastNodes |
| `edge.bookmai.com:443` | vless | 922ms | aviamastersgh/vpn-free-russia |
| `fi4.h1cloud.net:25749` | vless | 1549ms | rekt0ro/ProxyRift |
| `ec7a81g.de15.h1clayd.click:443` | vless | 1682ms | Areral/ScarletDevil |
| `87.120.252.67:443` | vless | 2263ms | rekt0ro/ProxyRift |
| `g4.staticedge.cfd:443` | vless | 2346ms | Areral/ScarletDevil |
| `check-host.net:2053` | vless | 2376ms | R3ZARAHIMI/tg-v2ray-configs-every2h |
| `b6d267t.es10.h1clayd.shop:443` | vless | 2565ms | rekt0ro/ProxyRift |
| `a813d5t.ch5.h1clayd.click:443` | vless | 2670ms | rekt0ro/ProxyRift |
| `47.129.144.40:443` | vless | 2801ms | hello-world-1989/cn-news |
| `130.49.163.188:443` | hysteria2 | 3383ms | Areral/ScarletDevil |

#### singbox（12 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `112.49.65.212:18000` | trojan | 379ms | rtwo2/FastNodes |
| `202.50.253.54:19999` | ss | 1088ms | ermaozi01/free_clash_vpn |
| `202.50.253.63:19999` | ss | 1301ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 1387ms | ermaozi01/free_clash_vpn |
| `194.58.60.221:443` | vless | 1620ms | Areral/ScarletDevil |
| `47.129.144.40:8443` | ss | 1701ms | hello-world-1989/cn-news |
| `202.50.253.99:19999` | ss | 2003ms | ermaozi01/free_clash_vpn |
| `b6d267t.es10.h1clayd.shop:443` | vless | 2027ms | rekt0ro/ProxyRift |
| `202.50.253.36:19999` | ss | 2249ms | ermaozi01/free_clash_vpn |
| `f0f0bet.fi2.h1clayd.click:443` | vless | 2555ms | Areral/ScarletDevil |
| `202.50.253.18:19999` | ss | 2633ms | ermaozi01/free_clash_vpn |
| `202.50.253.72:19999` | ss | 2916ms | ermaozi01/free_clash_vpn |

## 2026-11-13 22:47

- 预筛：TCP 连通 5780/5901 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 弹性测试量（按目标可用数反推）：v2ray 上次 7/3896 = 0.2%（2026-11-13）→ 目标 30 个约需 16697，取 2500；xray 上次 22/2571 = 0.9%（2026-11-13）→ 目标 30 个约需 3506，取 2500；clash 上次 12/3531 = 0.3%（2026-11-13）→ 目标 30 个约需 8828，取 2500；singbox 上次 6/3114 = 0.2%（2026-11-13）→ 目标 30 个约需 15570，取 2500
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：41.1 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2513 | 17 | 0.7% | 6 | 37 | 2453 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2504 | 54 | 2.2% | 1 | 10 | 2439 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2511 | 32 | 1.3% | 0 | 54 | 2425 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2510 | 38 | 1.5% | 0 | 18 | 2454 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 多目标可达性

主目标（`primary`，默认 gstatic/generate_204）通过才算可用；其余目标只在主目标通过后于同一内核会话内补测，各自独立记录延迟。

| 内核 | 目标 | 通过 | 测试 | 通过率 |
|---|---|---|---|---|
| v2ray | primary | 17 | 2470 | 1% |
| v2ray | github | 6 | 17 | 35% |
| v2ray | x | 8 | 17 | 47% |
| v2ray | cloudflare | 13 | 17 | 76% |
| v2ray | youtube | 13 | 17 | 76% |
| xray | primary | 54 | 2498 | 2% |
| xray | github | 34 | 54 | 63% |
| xray | x | 47 | 54 | 87% |
| xray | cloudflare | 40 | 54 | 74% |
| xray | youtube | 46 | 54 | 85% |
| clash | primary | 32 | 2457 | 1% |
| clash | github | 19 | 32 | 59% |
| clash | x | 29 | 32 | 91% |
| clash | cloudflare | 27 | 32 | 84% |
| clash | youtube | 23 | 32 | 72% |
| singbox | primary | 38 | 2491 | 2% |
| singbox | github | 24 | 38 | 63% |
| singbox | x | 31 | 38 | 82% |
| singbox | cloudflare | 32 | 38 | 84% |
| singbox | youtube | 29 | 38 | 76% |


### 带宽测试（2MB 串行下载，每内核按延迟升序取样）

| 内核 | 测了 | 有数据 | 中位 Mbps | 最高 Mbps |
|---|---|---|---|---|
| v2ray | 17 | 0 | - | - |
| xray | 20 | 0 | - | - |
| clash | 20 | 0 | - | - |
| singbox | 20 | 0 | - | - |


### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1831 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 622 |
| v2ray | 配置被内核拒绝（参数不符） | 37 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 6 |
| xray | 连接超时 | 1426 |
| xray | TLS 握手失败（证书/协议不匹配） | 795 |
| xray | 网络层失败 | 209 |
| xray | 配置被内核拒绝（参数不符） | 10 |
| xray | 连接被重置 | 9 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1869 |
| clash | TLS 握手失败（证书/协议不匹配） | 444 |
| clash | 网络层失败 | 111 |
| clash | 配置被内核拒绝（参数不符） | 54 |
| clash | 连接被重置 | 1 |
| singbox | 连接被重置 | 1551 |
| singbox | TLS 握手失败（证书/协议不匹配） | 899 |
| singbox | 配置被内核拒绝（参数不符） | 18 |
| singbox | 认证失败（口令/UUID 不符） | 3 |
| singbox | 内核启动失败或超时 | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 215 | 4 | 13 | `pool/pool_v2ray.txt` |
| xray | 693 | 41 | 13 | `pool/pool_xray.txt` |
| clash | 376 | 19 | 13 | `pool/pool_clash.yaml` |
| singbox | 354 | 20 | 18 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| rtwo2/FastNodes | 1 | 1 | 100% | 1086ms | 93.5 |
| ermaozi01/free_clash_vpn | 55 | 33 | 60% | 2019ms | 59.9 |
| zhuhaiuk/free-nodes | 21 | 11 | 52% | 1742ms | 56.2 |
| hello-world-1989/cn-news | 6 | 3 | 50% | 1044ms | 58.7 |
| F0rc3Run/F0rc3Run | 8 | 3 | 38% | 2125ms | 43.5 |
| FLAT447/v2ray-lists | 47 | 16 | 34% | 1997ms | 41.8 |
| LeilaoMi/AutoMergePublicNodes-Optimized | 3 | 1 | 33% | 1756ms | 42.8 |
| Areral/ScarletDevil | 91 | 28 | 31% | 2075ms | 39.1 |
| rekt0ro/ProxyRift | 47 | 11 | 23% | 2077ms | 33.9 |
| Mehinator/Derafsh | 21 | 3 | 14% | 2097ms | 27.4 |
| 0xRadikal/Free-v2ray-Configs | 14 | 2 | 14% | 1786ms | 29.3 |
| crashgfw/free-airport-nodes | 32 | 4 | 12% | 3491ms | 17.8 |
| bzfq21/proxy-singbox | 32 | 3 | 9% | 1719ms | 26.2 |
| MohammadBahemmat/V2ray-Collector | 240 | 6 | 2% | 1158ms | 24.8 |
| whoahaow/rjsxrd | 249 | 3 | 1% | 1911ms | 19.4 |
| aviamastersgh/vpn-free-russia | 1500 | 8 | 1% | 1516ms | 21.3 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | 466 | 1 | 0% | 1589ms | 20.6 |
| 10Dream/sub-mod | 1629 | 3 | 0% | 706ms | 25.9 |
| AmazingCoderA/PypsCFG | 985 | 1 | 0% | 2743ms | 13.6 |
| cxddgtb/dljdsjq | 1280 | 0 | 0% | -ms | 0.0 |
| adop1344-bot/LetoVPN_free | 97 | 0 | 0% | -ms | 0.0 |
| fmw86/free-proxy-pool | 19 | 0 | 0% | -ms | 0.0 |
| MahanKenway/Freedom-V2Ray | 1608 | 0 | 0% | -ms | 0.0 |
| Alirewa/V2ray-Configs | 486 | 0 | 0% | -ms | 0.0 |
| Andy181-github/Autoscrapefreenodes | 242 | 0 | 0% | -ms | 0.0 |
| … | 共 40 个仓库 | | | | |


### 各内核可用节点详情

#### v2ray（17 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `178.17.58.55:443` | hysteria2 | 1086ms | rtwo2/FastNodes |
| `202.50.253.27:19999` | ss | 1112ms | ermaozi01/free_clash_vpn |
| `202.50.253.63:19999` | ss | 1134ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 1162ms | ermaozi01/free_clash_vpn |
| `202.50.253.99:19999` | ss | 1430ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 1506ms | ermaozi01/free_clash_vpn |
| `vps3.nemnogogo.com:443` | vless | 1745ms | zhuhaiuk/free-nodes |
| `202.50.253.18:19999` | ss | 1808ms | F0rc3Run/F0rc3Run |
| `202.50.253.45:19999` | ss | 1911ms | ermaozi01/free_clash_vpn |
| `199.68.156.221:2087` | trojan | 2049ms | Mehinator/Derafsh |
| `201.24.116.192:443` | vless | 2321ms | zhuhaiuk/free-nodes |
| `202.50.253.81:19999` | ss | 2452ms | ermaozi01/free_clash_vpn |
| `hk1t.wawojk.dpdns.org:443` | vless | 2579ms | bzfq21/proxy-singbox |
| `202.50.253.90:19999` | ss | 2909ms | ermaozi01/free_clash_vpn |
| `luminexorizon.ink:443` | vless | 3229ms | aviamastersgh/vpn-free-russia |
| `v1us9.stablenode.cloud:24422` | trojan | 3283ms | crashgfw/free-airport-nodes |
| `202.50.253.72:19999` | ss | 3620ms | ermaozi01/free_clash_vpn |

#### xray（54 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `3.39.252.190:443` | vless | 659ms | hello-world-1989/cn-news |
| `27septgerm.site:444` | vless | 951ms | Areral/ScarletDevil |
| `84.32.23.119:443` | vless | 985ms | 10Dream/sub-mod |
| `202.50.253.45:19999` | ss | 996ms | ermaozi01/free_clash_vpn |
| `18.175.123.65:443` | ss | 1008ms | MohammadBahemmat/V2ray-Collector |
| `202.50.253.90:19999` | ss | 1026ms | ermaozi01/free_clash_vpn |
| `94.183.164.96:8443` | vless | 1051ms | whoahaow/rjsxrd |
| `edge.bookmai.com:443` | vless | 1056ms | aviamastersgh/vpn-free-russia |
| `202.50.253.27:19999` | ss | 1060ms | ermaozi01/free_clash_vpn |
| `94.183.164.96:443` | vless | 1148ms | rekt0ro/ProxyRift |
| `143.246.204.21:443` | vless | 1188ms | aviamastersgh/vpn-free-russia |
| `104.171.133.209:443` | vless | 1192ms | aviamastersgh/vpn-free-russia |
| `217.199.253.177:443` | vless | 1321ms | Areral/ScarletDevil |
| `217.156.123.33:443` | vless | 1335ms | Areral/ScarletDevil |
| `18.199.171.99:443` | ss | 1355ms | MohammadBahemmat/V2ray-Collector |
| `us-05.avroraservice.online:8443` | vless | 1373ms | FLAT447/v2ray-lists |
| `us032023.ssgreen.org:443` | vmess | 1379ms | rekt0ro/ProxyRift |
| `202.50.253.72:19999` | ss | 1422ms | ermaozi01/free_clash_vpn |
| `5.149.250.41:443` | vless | 1449ms | FLAT447/v2ray-lists |
| `162.55.242.208:2096` | vless | 1467ms | 0xRadikal/Free-v2ray-Configs |
| `80.96.108.29:8443` | vless | 1492ms | aviamastersgh/vpn-free-russia |
| `104.233.9.100:443` | vless | 1556ms | rekt0ro/ProxyRift |
| `13.143.137.98:443` | vless | 1589ms | VOID-Anonymity/V.O.I.D-VPN_Bypass |
| `201.34.142.108:443` | vless | 1631ms | aviamastersgh/vpn-free-russia |
| `94.139.250.226:443` | vless | 1697ms | FLAT447/v2ray-lists |
| `201.24.116.192:443` | vless | 1707ms | zhuhaiuk/free-nodes |
| `89.150.45.246:443` | vless | 1762ms | Areral/ScarletDevil |
| `153.56.229.207:443` | vless | 1820ms | whoahaow/rjsxrd |
| `200.165.236.84:443` | vless | 1877ms | rekt0ro/ProxyRift |
| `206.53.48.69:443` | vless | 2008ms | FLAT447/v2ray-lists |
| `hedgerow.moltex.click:443` | vless | 2080ms | rekt0ro/ProxyRift |
| `87.121.89.160:8443` | vless | 2096ms | rekt0ro/ProxyRift |
| `forumdrun.xubi.org:443` | vless | 2106ms | 0xRadikal/Free-v2ray-Configs |
| `hk1t.wawojk.dpdns.org:443` | vless | 2243ms | bzfq21/proxy-singbox |
| `199.68.156.221:2087` | trojan | 2272ms | Mehinator/Derafsh |
| `birchwood.moltex.click:443` | vless | 2293ms | rekt0ro/ProxyRift |
| `9.247.174.134:8443` | vless | 2323ms | zhuhaiuk/free-nodes |
| `144.31.158.109:443` | vless | 2350ms | rekt0ro/ProxyRift |
| `vps3.nemnogogo.com:443` | vless | 2362ms | zhuhaiuk/free-nodes |
| `nexianetwork.anymor.org:8686` | vless | 2364ms | rekt0ro/ProxyRift |
| … | 共 54 个 | | |

#### clash（32 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.231.100.94:2377` | ss | 334ms | bzfq21/proxy-singbox |
| `84.32.23.119:443` | vless | 587ms | 10Dream/sub-mod |
| `edge.bookmai.com:443` | vless | 1007ms | aviamastersgh/vpn-free-russia |
| `202.50.253.99:19999` | ss | 1045ms | ermaozi01/free_clash_vpn |
| `3.39.252.190:443` | vless | 1065ms | hello-world-1989/cn-news |
| `18.175.123.65:443` | ss | 1094ms | MohammadBahemmat/V2ray-Collector |
| `202.50.253.54:19999` | ss | 1104ms | ermaozi01/free_clash_vpn |
| `202.50.253.72:19999` | ss | 1145ms | ermaozi01/free_clash_vpn |
| `84.32.217.164:443` | vless | 1164ms | FLAT447/v2ray-lists |
| `217.199.253.177:443` | vless | 1222ms | Areral/ScarletDevil |
| `9.247.174.134:8443` | vless | 1235ms | zhuhaiuk/free-nodes |
| `27septgerm.site:444` | vless | 1250ms | Areral/ScarletDevil |
| `202.50.253.63:19999` | ss | 1252ms | ermaozi01/free_clash_vpn |
| `89.150.45.246:443` | vless | 1317ms | Areral/ScarletDevil |
| `vps3.nemnogogo.com:443` | vless | 1404ms | zhuhaiuk/free-nodes |
| `5.149.250.41:443` | vless | 1542ms | FLAT447/v2ray-lists |
| `94.139.250.226:443` | vless | 1607ms | FLAT447/v2ray-lists |
| `201.24.116.192:443` | vless | 1632ms | zhuhaiuk/free-nodes |
| `217.156.123.33:443` | vless | 1711ms | Areral/ScarletDevil |
| `206.53.48.69:443` | vless | 1711ms | FLAT447/v2ray-lists |
| `206.245.153.57:8443` | hysteria2 | 1814ms | Areral/ScarletDevil |
| `199.68.156.221:2087` | trojan | 1969ms | Mehinator/Derafsh |
| `196.245.52.183:443` | vless | 2005ms | Areral/ScarletDevil |
| `202.50.253.81:19999` | ss | 2052ms | ermaozi01/free_clash_vpn |
| `202.50.253.18:19999` | ss | 2214ms | F0rc3Run/F0rc3Run |
| `202.50.253.36:19999` | ss | 2654ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24413` | trojan | 2889ms | crashgfw/free-airport-nodes |
| `ws3.falmero.store:443` | vless | 2892ms | Areral/ScarletDevil |
| `5b1b23x.pl5.h1clayd.click:443` | vless | 3009ms | FLAT447/v2ray-lists |
| `v1us9.stablenode.cloud:24421` | trojan | 3078ms | crashgfw/free-airport-nodes |
| `202.50.253.45:19999` | ss | 3149ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 3187ms | ermaozi01/free_clash_vpn |

#### singbox（38 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `84.32.23.119:443` | vless | 547ms | 10Dream/sub-mod |
| `18.175.123.65:443` | ss | 1058ms | MohammadBahemmat/V2ray-Collector |
| `5.149.250.41:443` | vless | 1085ms | FLAT447/v2ray-lists |
| `202.50.253.81:19999` | ss | 1089ms | ermaozi01/free_clash_vpn |
| `172.235.36.156:443` | vless | 1159ms | Areral/ScarletDevil |
| `185.42.214.39:23243` | vless | 1187ms | MohammadBahemmat/V2ray-Collector |
| `18.199.171.99:443` | ss | 1245ms | MohammadBahemmat/V2ray-Collector |
| `172.233.129.172:443` | vless | 1265ms | Areral/ScarletDevil |
| `89.150.45.246:443` | vless | 1294ms | Areral/ScarletDevil |
| `edge.bookmai.com:443` | vless | 1332ms | aviamastersgh/vpn-free-russia |
| `206.245.153.57:8443` | hysteria2 | 1338ms | Areral/ScarletDevil |
| `201.24.116.192:443` | vless | 1344ms | zhuhaiuk/free-nodes |
| `9.247.174.134:8443` | vless | 1357ms | zhuhaiuk/free-nodes |
| `217.156.123.33:443` | vless | 1402ms | Areral/ScarletDevil |
| `3.39.252.190:443` | vless | 1407ms | hello-world-1989/cn-news |
| `194.180.207.154:443` | vless | 1476ms | Areral/ScarletDevil |
| `84.32.217.164:443` | vless | 1532ms | FLAT447/v2ray-lists |
| `202.50.253.36:19999` | ss | 1606ms | ermaozi01/free_clash_vpn |
| `7fb7d2t.de31.h1clayd.shop:443` | vless | 1695ms | Areral/ScarletDevil |
| `vps3.nemnogogo.com:443` | vless | 1730ms | zhuhaiuk/free-nodes |
| `45.63.53.81:443` | vless | 1756ms | LeilaoMi/AutoMergePublicNodes-Optimized |
| `202.50.253.27:19999` | ss | 1796ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 1859ms | ermaozi01/free_clash_vpn |
| `94.139.250.226:443` | vless | 1970ms | FLAT447/v2ray-lists |
| `27septgerm.site:444` | vless | 2026ms | Areral/ScarletDevil |
| `202.50.253.72:19999` | ss | 2035ms | ermaozi01/free_clash_vpn |
| `206.53.48.69:443` | vless | 2090ms | FLAT447/v2ray-lists |
| `79.141.166.66:443` | vless | 2262ms | Areral/ScarletDevil |
| `202.50.253.18:19999` | ss | 2354ms | F0rc3Run/F0rc3Run |
| `217.199.253.177:443` | vless | 2427ms | Areral/ScarletDevil |
| `202.50.253.90:19999` | ss | 2509ms | ermaozi01/free_clash_vpn |
| `202.50.253.99:19999` | ss | 2514ms | ermaozi01/free_clash_vpn |
| `172.235.51.71:443` | vless | 2581ms | Areral/ScarletDevil |
| `172.236.241.130:443` | vless | 2949ms | Areral/ScarletDevil |
| `202.50.253.45:19999` | ss | 3063ms | ermaozi01/free_clash_vpn |
| `202.50.253.63:19999` | ss | 3111ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24421` | trojan | 4714ms | crashgfw/free-airport-nodes |
| `196.245.52.183:443` | vless | 5028ms | Areral/ScarletDevil |

## 2026-11-10 22:35

- 预筛：TCP 连通 3058/3090 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：32.1 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2261 | 24 | 1.1% | 3 | 30 | 2204 | 全量 | `nodes/available_v2ray.txt` |
| xray | 2504 | 55 | 2.2% | 2 | 5 | 2442 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2508 | 33 | 1.3% | 0 | 10 | 2465 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2504 | 45 | 1.8% | 0 | 13 | 2446 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1614 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 590 |
| v2ray | 配置被内核拒绝（参数不符） | 30 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 3 |
| xray | 连接超时 | 1401 |
| xray | TLS 握手失败（证书/协议不匹配） | 817 |
| xray | 网络层失败 | 208 |
| xray | 连接被重置 | 16 |
| xray | 配置被内核拒绝（参数不符） | 5 |
| xray | 该内核不支持（协议/传输/加密/插件） | 2 |
| clash | 连接超时 | 1774 |
| clash | TLS 握手失败（证书/协议不匹配） | 465 |
| clash | 网络层失败 | 226 |
| clash | 配置被内核拒绝（参数不符） | 10 |
| singbox | 连接被重置 | 1915 |
| singbox | TLS 握手失败（证书/协议不匹配） | 528 |
| singbox | 配置被内核拒绝（参数不符） | 13 |
| singbox | 认证失败（口令/UUID 不符） | 3 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 279 | 9 | 15 | `pool/pool_v2ray.txt` |
| xray | 831 | 34 | 21 | `pool/pool_xray.txt` |
| clash | 516 | 20 | 13 | `pool/pool_clash.yaml` |
| singbox | 458 | 22 | 23 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 52 | 35 | 67% | 1993ms | 65.2 |
| zhuhaiuk/free-nodes | 6 | 3 | 50% | 1908ms | 53.6 |
| 0xRadikal/Free-v2ray-Configs | 193 | 40 | 21% | 1723ms | 34.2 |
| snakem982/proxypool | 100 | 12 | 12% | 2290ms | 24.7 |
| cbusifabcap/daily_free_vpn | 63 | 5 | 8% | 1678ms | 25.5 |
| igareck/vpn-configs-for-russia | 127 | 8 | 6% | 2078ms | 21.9 |
| shabane/kamaji | 16 | 1 | 6% | 1359ms | 26.2 |
| danmaifu/mianfeijiedian | 31 | 1 | 3% | 3078ms | 13.8 |
| whoahaow/rjsxrd | 1924 | 29 | 2% | 2360ms | 16.9 |
| sakha1370/OpenRay | 419 | 4 | 1% | 2045ms | 18.4 |
| kooker/FreeSubsCheck | 431 | 4 | 1% | 2755ms | 14.1 |
| Danialsamadi/v2go | 125 | 1 | 1% | 3234ms | 11.2 |
| jichangx/free-nodes | 368 | 1 | 0% | 1439ms | 21.6 |
| NiREvil/vless | 5392 | 13 | 0% | 1876ms | 18.9 |
| free-nodes/clashfree | 5 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 506 | 0 | 0% | -ms | 0.0 |
| xyfqzy/free-nodes | 3 | 0 | 0% | -ms | 0.0 |
| sinavm/SVM | 4 | 0 | 0% | -ms | 0.0 |
| F0rc3Run/F0rc3Run | 2 | 0 | 0% | -ms | 0.0 |
| peasoft/NoMoreWalls | 4 | 0 | 0% | -ms | 0.0 |
| hello-world-1989/cn-news | 6 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（24 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.81:19999` | ss | 1071ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 1112ms | ermaozi01/free_clash_vpn |
| `202.50.253.45:19999` | ss | 1148ms | ermaozi01/free_clash_vpn |
| `104.143.223.236:2085` | vless | 1214ms | 0xRadikal/Free-v2ray-Configs |
| `130.94.95.198:57353` | vless | 1298ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 1421ms | ermaozi01/free_clash_vpn |
| `5.42.111.231:443` | vless | 1558ms | NiREvil/vless |
| `202.50.253.63:19999` | ss | 1560ms | ermaozi01/free_clash_vpn |
| `vps3.nemnogogo.com:443` | vless | 1561ms | cbusifabcap/daily_free_vpn |
| `p1tun2.greewebservices.ir:2050` | ss | 1811ms | NiREvil/vless |
| `wwww.qarvian.ir:443` | vless | 2064ms | snakem982/proxypool |
| `202.50.253.36:19999` | ss | 2082ms | ermaozi01/free_clash_vpn |
| `202.50.253.27:19999` | ss | 2127ms | ermaozi01/free_clash_vpn |
| `91.149.236.106:8388` | ss | 2147ms | kooker/FreeSubsCheck |
| `169.197.140.208:443` | trojan | 2293ms | sakha1370/OpenRay |
| `lt.krevetkabs111.net:14443` | vless | 2350ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.18:19999` | ss | 2597ms | ermaozi01/free_clash_vpn |
| `138.16.249.118:14443` | vless | 2625ms | igareck/vpn-configs-for-russia |
| `146.75.57.111:443` | vless | 2649ms | snakem982/proxypool |
| `202.50.253.99:19999` | ss | 2819ms | ermaozi01/free_clash_vpn |
| `202.50.253.72:19999` | ss | 3209ms | ermaozi01/free_clash_vpn |
| `146.75.59.186:443` | vless | 3346ms | snakem982/proxypool |
| `95.163.209.247:443` | vless | 3869ms | whoahaow/rjsxrd |
| `59.125.69.22:443` | vless | 3882ms | snakem982/proxypool |

#### xray（55 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `104.36.69.105:443` | vless | 934ms | 0xRadikal/Free-v2ray-Configs |
| `151.101.36.111:443` | vless | 962ms | igareck/vpn-configs-for-russia |
| `202.50.253.99:19999` | ss | 997ms | ermaozi01/free_clash_vpn |
| `45.152.167.19:443` | vless | 1002ms | whoahaow/rjsxrd |
| `202.50.253.63:19999` | ss | 1006ms | ermaozi01/free_clash_vpn |
| `94.183.164.96:443` | vless | 1094ms | whoahaow/rjsxrd |
| `p1tun2.greewebservices.ir:2050` | ss | 1217ms | NiREvil/vless |
| `212.69.86.159:8447` | vless | 1250ms | 0xRadikal/Free-v2ray-Configs |
| `94.183.164.96:8443` | vless | 1252ms | whoahaow/rjsxrd |
| `static-us.song69.fun:443` | vless | 1276ms | whoahaow/rjsxrd |
| `148.113.5.22:443` | vless | 1294ms | NiREvil/vless |
| `79.182.39.138:443` | vless | 1323ms | 0xRadikal/Free-v2ray-Configs |
| `201.58.189.105:2083` | vless | 1359ms | shabane/kamaji |
| `subscribe.goonars.com:443` | vless | 1388ms | 0xRadikal/Free-v2ray-Configs |
| `static-de1.song69.fun:443` | vless | 1393ms | whoahaow/rjsxrd |
| `104.171.135.229:443` | vless | 1402ms | 0xRadikal/Free-v2ray-Configs |
| `gemsubbgem.world:443` | vless | 1406ms | 0xRadikal/Free-v2ray-Configs |
| `72.56.38.83:443` | vless | 1439ms | jichangx/free-nodes |
| `3fb2b6t.se2.h1clayd.click:443` | vless | 1447ms | whoahaow/rjsxrd |
| `5.42.111.231:443` | vless | 1502ms | NiREvil/vless |
| `46.8.114.205:443` | vless | 1508ms | whoahaow/rjsxrd |
| `138.16.249.118:14443` | vless | 1510ms | igareck/vpn-configs-for-russia |
| `202.50.253.27:19999` | ss | 1614ms | ermaozi01/free_clash_vpn |
| `2.27.175.229:446` | vless | 1696ms | whoahaow/rjsxrd |
| `13.143.182.117:443` | vless | 1740ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 1750ms | ermaozi01/free_clash_vpn |
| `157.22.185.68:2058` | vless | 1761ms | snakem982/proxypool |
| `89.208.113.126:8552` | vless | 1901ms | whoahaow/rjsxrd |
| `lt.krevetkabs111.net:14443` | vless | 1930ms | 0xRadikal/Free-v2ray-Configs |
| `panel.apexkey.store:2053` | vless | 1960ms | zhuhaiuk/free-nodes |
| `91.215.40.106:443` | vless | 1994ms | whoahaow/rjsxrd |
| `104.225.239.235:443` | vless | 2026ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 2044ms | ermaozi01/free_clash_vpn |
| `202.50.253.18:19999` | ss | 2055ms | ermaozi01/free_clash_vpn |
| `guide.blog-forme.ru:2087` | vless | 2102ms | whoahaow/rjsxrd |
| `94.183.164.119:443` | vless | 2138ms | whoahaow/rjsxrd |
| `202.50.253.81:19999` | ss | 2178ms | ermaozi01/free_clash_vpn |
| `202.50.253.45:19999` | ss | 2188ms | ermaozi01/free_clash_vpn |
| `zfapi.zalolink.com:46105` | vless | 2277ms | NiREvil/vless |
| `78.159.245.40:8445` | vless | 2287ms | 0xRadikal/Free-v2ray-Configs |
| … | 共 55 个 | | |

#### clash（33 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `104.143.223.236:2085` | vless | 903ms | 0xRadikal/Free-v2ray-Configs |
| `193.168.200.67:443` | vless | 1020ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1024ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 1061ms | ermaozi01/free_clash_vpn |
| `130.94.95.198:57353` | vless | 1099ms | 0xRadikal/Free-v2ray-Configs |
| `79.182.39.138:443` | vless | 1137ms | 0xRadikal/Free-v2ray-Configs |
| `104.225.239.235:443` | vless | 1230ms | 0xRadikal/Free-v2ray-Configs |
| `zfapi.zalolink.com:46957` | vless | 1359ms | NiREvil/vless |
| `163.245.42.5:443` | vless | 1396ms | 0xRadikal/Free-v2ray-Configs |
| `72.56.4.84:443` | vless | 1456ms | 0xRadikal/Free-v2ray-Configs |
| `130.78.30.152:443` | vless | 1497ms | whoahaow/rjsxrd |
| `151.101.36.88:443` | vless | 1533ms | igareck/vpn-configs-for-russia |
| `202.50.253.27:19999` | ss | 1628ms | ermaozi01/free_clash_vpn |
| `138.16.249.118:14443` | vless | 1648ms | igareck/vpn-configs-for-russia |
| `jp004.421421.xyz:20230` | vless | 1674ms | cbusifabcap/daily_free_vpn |
| `wwww.qarvian.ir:443` | vless | 1746ms | snakem982/proxypool |
| `104.36.69.105:443` | vless | 1759ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.182.117:443` | vless | 1951ms | whoahaow/rjsxrd |
| `146.75.57.111:443` | vless | 1969ms | snakem982/proxypool |
| `13.36.165.6:443` | ss | 2065ms | snakem982/proxypool |
| `202.50.253.36:19999` | ss | 2255ms | ermaozi01/free_clash_vpn |
| `panel.apexkey.store:2053` | vless | 2272ms | zhuhaiuk/free-nodes |
| `151.101.36.111:443` | vless | 2308ms | igareck/vpn-configs-for-russia |
| `196.196.149.80:443` | vless | 2400ms | whoahaow/rjsxrd |
| `104.17.70.206:8443` | vless | 2448ms | 0xRadikal/Free-v2ray-Configs |
| `vps3.nemnogogo.com:443` | vless | 2517ms | cbusifabcap/daily_free_vpn |
| `5.42.111.231:443` | vless | 2535ms | NiREvil/vless |
| `202.50.253.63:19999` | ss | 2660ms | ermaozi01/free_clash_vpn |
| `p1tun2.greewebservices.ir:2050` | ss | 2770ms | NiREvil/vless |
| `3fb2b6t.se2.h1clayd.click:443` | vless | 3019ms | whoahaow/rjsxrd |
| `38917fx.es1.h1clayd.click:443` | vless | 3112ms | whoahaow/rjsxrd |
| `153.56.228.153:443` | vless | 3421ms | whoahaow/rjsxrd |
| `191.44.112.170.sslip.io:443` | trojan | 4612ms | ermaozi01/free_clash_vpn |

#### singbox（45 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `91.149.236.106:8388` | ss | 858ms | kooker/FreeSubsCheck |
| `104.143.223.236:2085` | vless | 988ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.36:19999` | ss | 991ms | ermaozi01/free_clash_vpn |
| `212.69.86.159:8447` | vless | 1006ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.90:19999` | ss | 1028ms | ermaozi01/free_clash_vpn |
| `193.168.200.67:443` | vless | 1038ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.5:443` | vless | 1091ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.18:19999` | ss | 1098ms | ermaozi01/free_clash_vpn |
| `jp004.421421.xyz:20230` | vless | 1127ms | cbusifabcap/daily_free_vpn |
| `13.36.165.6:443` | ss | 1171ms | snakem982/proxypool |
| `172.235.36.156:443` | vless | 1228ms | sakha1370/OpenRay |
| `5.42.111.231:443` | vless | 1286ms | NiREvil/vless |
| `130.94.95.198:57353` | vless | 1308ms | 0xRadikal/Free-v2ray-Configs |
| `72.56.4.84:443` | vless | 1379ms | 0xRadikal/Free-v2ray-Configs |
| `104.171.135.229:443` | vless | 1419ms | 0xRadikal/Free-v2ray-Configs |
| `panel.apexkey.store:2053` | vless | 1492ms | zhuhaiuk/free-nodes |
| `vps3.nemnogogo.com:443` | vless | 1511ms | cbusifabcap/daily_free_vpn |
| `104.36.69.105:443` | vless | 1681ms | 0xRadikal/Free-v2ray-Configs |
| `172.236.241.130:443` | vless | 1741ms | sakha1370/OpenRay |
| `362c1eg.se2.h1clayd.click:443` | vless | 1789ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 1811ms | ermaozi01/free_clash_vpn |
| `202.50.253.99:19999` | ss | 1842ms | ermaozi01/free_clash_vpn |
| `acm.org:80` | vless | 1866ms | 0xRadikal/Free-v2ray-Configs |
| `wwww.qarvian.ir:443` | vless | 1889ms | snakem982/proxypool |
| `202.50.253.63:19999` | ss | 1944ms | ermaozi01/free_clash_vpn |
| `362c1eg.se1.h1clayd.click:443` | vless | 2032ms | 0xRadikal/Free-v2ray-Configs |
| `146.75.57.111:443` | vless | 2074ms | snakem982/proxypool |
| `lt.krevetkabs111.net:14443` | vless | 2138ms | 0xRadikal/Free-v2ray-Configs |
| `p1tun2.greewebservices.ir:2050` | ss | 2163ms | NiREvil/vless |
| `79.182.39.138:443` | vless | 2164ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.81:19999` | ss | 2178ms | ermaozi01/free_clash_vpn |
| `45.76.172.197:443` | vless | 2183ms | NiREvil/vless |
| `89.187.7.4:2166` | vless | 2391ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.182.117:443` | vless | 2497ms | whoahaow/rjsxrd |
| `202.50.253.45:19999` | ss | 2580ms | ermaozi01/free_clash_vpn |
| `202.50.253.27:19999` | ss | 2582ms | ermaozi01/free_clash_vpn |
| `104.225.239.235:443` | vless | 2648ms | 0xRadikal/Free-v2ray-Configs |
| `138.16.249.118:14443` | vless | 2674ms | igareck/vpn-configs-for-russia |
| `172.235.51.71:443` | vless | 2919ms | sakha1370/OpenRay |
| `starlink-ft.251313.xyz:443` | hysteria2 | 3078ms | danmaifu/mianfeijiedian |
| … | 共 45 个 | | |

## 2026-11-09 22:37

- 预筛：TCP 连通 3055/3118 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：33.0 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2309 | 24 | 1.1% | 5 | 33 | 2247 | 全量 | `nodes/available_v2ray.txt` |
| xray | 2505 | 88 | 3.5% | 2 | 2 | 2413 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2509 | 50 | 2.0% | 0 | 11 | 2448 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2505 | 42 | 1.7% | 0 | 13 | 2450 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1776 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 471 |
| v2ray | 配置被内核拒绝（参数不符） | 33 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 5 |
| xray | 连接超时 | 1465 |
| xray | TLS 握手失败（证书/协议不匹配） | 745 |
| xray | 网络层失败 | 193 |
| xray | 连接被重置 | 10 |
| xray | 该内核不支持（协议/传输/加密/插件） | 2 |
| xray | 配置被内核拒绝（参数不符） | 2 |
| clash | 连接超时 | 1801 |
| clash | TLS 握手失败（证书/协议不匹配） | 352 |
| clash | 网络层失败 | 295 |
| clash | 配置被内核拒绝（参数不符） | 11 |
| singbox | 连接被重置 | 1937 |
| singbox | TLS 握手失败（证书/协议不匹配） | 512 |
| singbox | 配置被内核拒绝（参数不符） | 13 |
| singbox | 认证失败（口令/UUID 不符） | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 270 | 7 | 17 | `pool/pool_v2ray.txt` |
| xray | 797 | 72 | 16 | `pool/pool_xray.txt` |
| clash | 496 | 29 | 21 | `pool/pool_clash.yaml` |
| singbox | 436 | 19 | 23 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 54 | 26 | 48% | 1892ms | 52.4 |
| snakem982/proxypool | 72 | 32 | 44% | 1746ms | 50.6 |
| F0rc3Run/F0rc3Run | 5 | 2 | 40% | 3010ms | 39.9 |
| crashgfw/free-airport-nodes | 32 | 6 | 19% | 2818ms | 26.2 |
| cbusifabcap/daily_free_vpn | 71 | 12 | 17% | 1696ms | 31.7 |
| hello-world-1989/cn-news | 6 | 1 | 17% | 1029ms | 35.5 |
| 0xRadikal/Free-v2ray-Configs | 277 | 32 | 12% | 1818ms | 27.2 |
| igareck/vpn-configs-for-russia | 115 | 11 | 10% | 1896ms | 25.3 |
| whoahaow/rjsxrd | 1976 | 58 | 3% | 1941ms | 20.4 |
| danmaifu/mianfeijiedian | 309 | 5 | 2% | 1391ms | 22.8 |
| kooker/FreeSubsCheck | 394 | 4 | 1% | 780ms | 26.0 |
| sakha1370/OpenRay | 223 | 1 | 0% | 1903ms | 18.9 |
| NiREvil/vless | 5628 | 14 | 0% | 2140ms | 17.3 |
| sinavm/SVM | 4 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 634 | 0 | 0% | -ms | 0.0 |
| Pawdroid/Free-servers | 8 | 0 | 0% | -ms | 0.0 |
| peasoft/NoMoreWalls | 3 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 8 | 0 | 0% | -ms | 0.0 |
| zhuhaiuk/free-nodes | 6 | 0 | 0% | -ms | 0.0 |
| wenxig/dongtai-sub | 1 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（24 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `103.115.17.239:8388` | ss | 709ms | kooker/FreeSubsCheck |
| `38.60.224.173:32153` | vmess | 1022ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 1068ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 1489ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 1515ms | ermaozi01/free_clash_vpn |
| `147.45.175.81:443` | vless | 1561ms | NiREvil/vless |
| `vps3.nemnogogo.com:443` | vless | 1718ms | NiREvil/vless |
| `199.232.78.160:443` | vless | 1737ms | snakem982/proxypool |
| `vps2.nemnogogo.com:443` | vless | 1963ms | NiREvil/vless |
| `202.50.253.27:19999` | ss | 2202ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24413` | trojan | 2285ms | crashgfw/free-airport-nodes |
| `202.50.253.54:19999` | ss | 2410ms | ermaozi01/free_clash_vpn |
| `31.76.5.79:443` | vless | 2462ms | 0xRadikal/Free-v2ray-Configs |
| `v1us9.stablenode.cloud:24422` | trojan | 2580ms | crashgfw/free-airport-nodes |
| `170.114.46.6:2096` | vless | 2634ms | 0xRadikal/Free-v2ray-Configs |
| `191.44.112.170:443` | vless | 2883ms | 0xRadikal/Free-v2ray-Configs |
| `xsru1.ddnsfree.com:443` | vless | 3050ms | snakem982/proxypool |
| `156.67.120.205:51628` | ss | 3237ms | F0rc3Run/F0rc3Run |
| `202.50.253.99:19999` | ss | 3279ms | ermaozi01/free_clash_vpn |
| `146.75.57.7:443` | vless | 3309ms | snakem982/proxypool |
| `103.31.4.160:8443` | vless | 3362ms | whoahaow/rjsxrd |
| `104.17.70.206:8443` | vless | 3425ms | 0xRadikal/Free-v2ray-Configs |
| `59.125.69.22:443` | vless | 3908ms | NiREvil/vless |
| `172.66.203.67:443` | vmess | 4081ms | igareck/vpn-configs-for-russia |

#### xray（88 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `212.103.62.233:443` | vless | 768ms | whoahaow/rjsxrd |
| `103.115.17.239:8388` | ss | 872ms | kooker/FreeSubsCheck |
| `87.76.211.218:443` | vless | 902ms | whoahaow/rjsxrd |
| `87.76.211.222:443` | vless | 952ms | whoahaow/rjsxrd |
| `202.50.253.90:19999` | ss | 963ms | ermaozi01/free_clash_vpn |
| `5.104.74.124:8443` | vless | 980ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.36:19999` | ss | 984ms | ermaozi01/free_clash_vpn |
| `87.76.211.237:443` | vless | 989ms | whoahaow/rjsxrd |
| `217.60.30.39:443` | vless | 991ms | whoahaow/rjsxrd |
| `87.76.211.238:443` | vless | 1019ms | whoahaow/rjsxrd |
| `5.104.74.244:8443` | vless | 1024ms | 0xRadikal/Free-v2ray-Configs |
| `31.185.105.24:443` | vless | 1025ms | whoahaow/rjsxrd |
| `195.123.209.32:443` | vless | 1026ms | whoahaow/rjsxrd |
| `212.69.135.17:8443` | vless | 1062ms | whoahaow/rjsxrd |
| `sanv9w64y2s.apruxdomain.online:443` | vless | 1076ms | whoahaow/rjsxrd |
| `46.19.138.214:443` | vless | 1109ms | danmaifu/mianfeijiedian |
| `201.8.87.113:443` | vless | 1140ms | whoahaow/rjsxrd |
| `38.60.224.173:32153` | vmess | 1142ms | 0xRadikal/Free-v2ray-Configs |
| `151.101.36.128:443` | vless | 1150ms | snakem982/proxypool |
| `132.243.74.118:443` | vless | 1189ms | whoahaow/rjsxrd |
| `78.17.39.129:443` | vless | 1216ms | snakem982/proxypool |
| `ktmhkdl3vgjf.apruxdomain.online:443` | vless | 1224ms | whoahaow/rjsxrd |
| `2.27.210.198:57064` | vless | 1236ms | whoahaow/rjsxrd |
| `45.90.56.195:443` | vless | 1236ms | whoahaow/rjsxrd |
| `145.79.187.50:443` | vless | 1276ms | whoahaow/rjsxrd |
| `45.139.27.125:443` | vless | 1278ms | whoahaow/rjsxrd |
| `91.232.103.51:443` | vless | 1298ms | whoahaow/rjsxrd |
| `187.7.205.49:443` | vless | 1327ms | whoahaow/rjsxrd |
| `201.58.189.104:2083` | vless | 1328ms | cbusifabcap/daily_free_vpn |
| `83.217.201.82:443` | vless | 1349ms | whoahaow/rjsxrd |
| `201.58.189.105:2083` | vless | 1402ms | cbusifabcap/daily_free_vpn |
| `176.108.245.237:443` | vless | 1403ms | whoahaow/rjsxrd |
| `185.246.155.91:10103` | vless | 1447ms | 0xRadikal/Free-v2ray-Configs |
| `hw895h0hk.apruxdomain.online:443` | vless | 1451ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 1455ms | ermaozi01/free_clash_vpn |
| `217.60.30.53:443` | vless | 1502ms | whoahaow/rjsxrd |
| `83.141.75.138:2066` | vless | 1503ms | whoahaow/rjsxrd |
| `xsru2.freeddns.org:443` | vless | 1504ms | snakem982/proxypool |
| `147.45.175.81:443` | vless | 1510ms | NiREvil/vless |
| `151.101.36.201:443` | vless | 1512ms | igareck/vpn-configs-for-russia |
| … | 共 88 个 | | |

#### clash（50 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `103.115.17.239:8388` | ss | 719ms | kooker/FreeSubsCheck |
| `151.101.36.88:443` | vless | 791ms | igareck/vpn-configs-for-russia |
| `201.58.189.104:2083` | vless | 999ms | cbusifabcap/daily_free_vpn |
| `212.103.62.233:443` | vless | 1001ms | whoahaow/rjsxrd |
| `163.245.42.5:443` | vless | 1021ms | 0xRadikal/Free-v2ray-Configs |
| `46.33.8.253:443` | vless | 1032ms | snakem982/proxypool |
| `46.33.8.246:443` | vless | 1041ms | snakem982/proxypool |
| `assets.onecloudtraining.com:443` | vless | 1055ms | 0xRadikal/Free-v2ray-Configs |
| `94.241.172.107:443` | vless | 1077ms | snakem982/proxypool |
| `prvtch.titun.su:443` | vless | 1140ms | cbusifabcap/daily_free_vpn |
| `38.60.224.173:32153` | vmess | 1141ms | 0xRadikal/Free-v2ray-Configs |
| `edge.bookmai.com:443` | vless | 1195ms | 0xRadikal/Free-v2ray-Configs |
| `201.58.189.105:2083` | vless | 1216ms | cbusifabcap/daily_free_vpn |
| `202.50.253.54:19999` | ss | 1235ms | ermaozi01/free_clash_vpn |
| `78.17.39.129:443` | vless | 1238ms | snakem982/proxypool |
| `link.onecloudtraining.com:443` | vless | 1244ms | snakem982/proxypool |
| `104.171.135.229:443` | vless | 1322ms | 0xRadikal/Free-v2ray-Configs |
| `s1.berluno.ir:1155` | vless | 1334ms | danmaifu/mianfeijiedian |
| `xsru1.ddnsfree.com:443` | vless | 1335ms | snakem982/proxypool |
| `201.34.142.108:443` | vless | 1350ms | snakem982/proxypool |
| `msk9.gacvpn.site:443` | vless | 1367ms | 0xRadikal/Free-v2ray-Configs |
| `uuuss2.qiksme.com:443` | vless | 1479ms | whoahaow/rjsxrd |
| `151.101.36.7:443` | trojan | 1552ms | igareck/vpn-configs-for-russia |
| `129.101.103.211:443` | vless | 1569ms | 0xRadikal/Free-v2ray-Configs |
| `xsru2.freeddns.org:443` | vless | 1590ms | snakem982/proxypool |
| `193.160.208.240:443` | vless | 1599ms | 0xRadikal/Free-v2ray-Configs |
| `xssite.webredirect.org:443` | vless | 1638ms | snakem982/proxypool |
| `202.50.253.63:19999` | ss | 1644ms | ermaozi01/free_clash_vpn |
| `171.22.27.161:2083` | vless | 1698ms | igareck/vpn-configs-for-russia |
| `202.50.253.36:19999` | ss | 1744ms | ermaozi01/free_clash_vpn |
| `151.101.36.253:443` | vless | 1747ms | igareck/vpn-configs-for-russia |
| `199.232.78.160:443` | vless | 1767ms | snakem982/proxypool |
| `dddz-1-x.473221.xyz:34759` | vless | 1775ms | whoahaow/rjsxrd |
| `176.108.245.237:443` | vless | 1777ms | whoahaow/rjsxrd |
| `v1us9.stablenode.cloud:24421` | trojan | 1860ms | crashgfw/free-airport-nodes |
| `109.104.153.43:33336` | ssr | 1903ms | sakha1370/OpenRay |
| `151.101.36.128:443` | vless | 2020ms | snakem982/proxypool |
| `185.246.155.91:10403` | vless | 2043ms | snakem982/proxypool |
| `202.50.253.72:19999` | ss | 2119ms | ermaozi01/free_clash_vpn |
| `191.44.112.170:443` | vless | 2125ms | 0xRadikal/Free-v2ray-Configs |
| … | 共 50 个 | | |

#### singbox（42 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `212.103.62.233:443` | vless | 800ms | whoahaow/rjsxrd |
| `103.115.17.239:8388` | ss | 820ms | kooker/FreeSubsCheck |
| `38.60.224.173:32153` | vmess | 953ms | 0xRadikal/Free-v2ray-Configs |
| `43.203.246.67:443` | vless | 1029ms | hello-world-1989/cn-news |
| `202.50.253.36:19999` | ss | 1090ms | ermaozi01/free_clash_vpn |
| `163.245.42.5:443` | vless | 1095ms | 0xRadikal/Free-v2ray-Configs |
| `edge.bookmai.com:443` | vless | 1127ms | 0xRadikal/Free-v2ray-Configs |
| `201.58.189.105:2083` | vless | 1128ms | cbusifabcap/daily_free_vpn |
| `202.50.253.18:19999` | ss | 1131ms | ermaozi01/free_clash_vpn |
| `46.19.138.214:443` | vless | 1149ms | danmaifu/mianfeijiedian |
| `xsru1.ddnsfree.com:443` | vless | 1315ms | snakem982/proxypool |
| `201.58.189.104:2083` | vless | 1368ms | cbusifabcap/daily_free_vpn |
| `179.43.166.190:443` | vless | 1375ms | 0xRadikal/Free-v2ray-Configs |
| `xsru2.freeddns.org:443` | vless | 1431ms | snakem982/proxypool |
| `185.246.155.91:10103` | vless | 1444ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.175.81:443` | vless | 1544ms | NiREvil/vless |
| `176.108.245.237:443` | vless | 1598ms | whoahaow/rjsxrd |
| `s1.berluno.ir:1155` | vless | 1620ms | danmaifu/mianfeijiedian |
| `202.50.253.99:19999` | ss | 1647ms | ermaozi01/free_clash_vpn |
| `xssite.webredirect.org:443` | vless | 1671ms | snakem982/proxypool |
| `129.101.103.211:443` | vless | 1723ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.63:19999` | ss | 1742ms | ermaozi01/free_clash_vpn |
| `79.182.39.108:443` | vless | 1742ms | danmaifu/mianfeijiedian |
| `146.75.57.7:443` | vless | 1770ms | snakem982/proxypool |
| `59.125.69.22:443` | vless | 1788ms | NiREvil/vless |
| `199.232.78.160:443` | vless | 1816ms | snakem982/proxypool |
| `202.50.253.72:19999` | ss | 1826ms | ermaozi01/free_clash_vpn |
| `200.169.179.233:443` | vless | 1830ms | whoahaow/rjsxrd |
| `45.76.172.197:443` | vless | 1859ms | NiREvil/vless |
| `msk5.gacvpn.site:443` | vless | 1860ms | 0xRadikal/Free-v2ray-Configs |
| `185.246.155.91:10403` | vless | 2045ms | snakem982/proxypool |
| `music.3apes.online:443` | vless | 2395ms | 0xRadikal/Free-v2ray-Configs |
| `prvtch.titun.su:443` | vless | 2444ms | cbusifabcap/daily_free_vpn |
| `83.217.201.82:443` | vless | 2515ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 2834ms | ermaozi01/free_clash_vpn |
| `uuuss2.qiksme.com:443` | vless | 3063ms | whoahaow/rjsxrd |
| `5.42.99.64:8443` | vless | 3117ms | whoahaow/rjsxrd |
| `v1us9.stablenode.cloud:24413` | trojan | 3177ms | crashgfw/free-airport-nodes |
| `vps3.nemnogogo.com:443` | vless | 3382ms | NiREvil/vless |
| `202.50.253.90:19999` | ss | 3571ms | ermaozi01/free_clash_vpn |
| … | 共 42 个 | | |

## 2026-11-08 22:36

- 预筛：TCP 连通 2791/2830 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：31.9 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2142 | 29 | 1.4% | 3 | 31 | 2079 | 全量 | `nodes/available_v2ray.txt` |
| xray | 2499 | 80 | 3.2% | 1 | 3 | 2415 | 全量 | `nodes/available_xray.txt` |
| clash | 2511 | 42 | 1.7% | 0 | 10 | 2459 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2506 | 45 | 1.8% | 0 | 13 | 2448 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1419 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 658 |
| v2ray | 配置被内核拒绝（参数不符） | 31 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 3 |
| v2ray | 连接被重置 | 2 |
| xray | 连接超时 | 1496 |
| xray | TLS 握手失败（证书/协议不匹配） | 620 |
| xray | 网络层失败 | 293 |
| xray | 连接被重置 | 6 |
| xray | 配置被内核拒绝（参数不符） | 3 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1792 |
| clash | TLS 握手失败（证书/协议不匹配） | 376 |
| clash | 网络层失败 | 291 |
| clash | 配置被内核拒绝（参数不符） | 10 |
| singbox | 连接被重置 | 1936 |
| singbox | TLS 握手失败（证书/协议不匹配） | 512 |
| singbox | 配置被内核拒绝（参数不符） | 13 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 291 | 13 | 16 | `pool/pool_v2ray.txt` |
| xray | 779 | 43 | 37 | `pool/pool_xray.txt` |
| clash | 534 | 22 | 20 | `pool/pool_clash.yaml` |
| singbox | 482 | 28 | 17 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| hello-world-1989/cn-news | 10 | 7 | 70% | 647ms | 75.1 |
| ermaozi01/free_clash_vpn | 60 | 33 | 55% | 1551ms | 59.2 |
| zhuhaiuk/free-nodes | 16 | 7 | 44% | 1750ms | 50.1 |
| F0rc3Run/F0rc3Run | 12 | 5 | 42% | 1602ms | 49.6 |
| crashgfw/free-airport-nodes | 32 | 8 | 25% | 2373ms | 33.3 |
| 0xRadikal/Free-v2ray-Configs | 229 | 56 | 24% | 1559ms | 37.8 |
| Pawdroid/Free-servers | 7 | 1 | 14% | 844ms | 34.9 |
| snakem982/proxypool | 66 | 8 | 12% | 2207ms | 25.2 |
| kooker/FreeSubsCheck | 426 | 10 | 2% | 1742ms | 21.2 |
| NiREvil/vless | 3210 | 40 | 1% | 1780ms | 20.2 |
| igareck/vpn-configs-for-russia | 175 | 2 | 1% | 1466ms | 22.0 |
| whoahaow/rjsxrd | 1875 | 19 | 1% | 2434ms | 16.1 |
| sinavm/SVM | 4 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 430 | 0 | 0% | -ms | 0.0 |
| cbusifabcap/daily_free_vpn | 15 | 0 | 0% | -ms | 0.0 |
| nyeinkokoaung404/V2ray-Configs | 3068 | 0 | 0% | -ms | 0.0 |
| peasoft/NoMoreWalls | 10 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 9 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 2 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（29 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `52.78.103.20:8443` | ss | 296ms | hello-world-1989/cn-news |
| `202.50.253.90:19999` | ss | 899ms | ermaozi01/free_clash_vpn |
| `91.149.236.106:8388` | ss | 953ms | kooker/FreeSubsCheck |
| `t.cnmjcn.cyou:16632` | vmess | 997ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.81:19999` | ss | 1020ms | ermaozi01/free_clash_vpn |
| `202.50.253.18:19999` | ss | 1041ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 1045ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 1048ms | ermaozi01/free_clash_vpn |
| `46.17.47.58:18443` | ss | 1064ms | F0rc3Run/F0rc3Run |
| `202.50.253.45:19999` | ss | 1074ms | ermaozi01/free_clash_vpn |
| `185.22.153.117:18443` | ss | 1095ms | kooker/FreeSubsCheck |
| `planb.mojcn.com.linuxlh.xin:16632` | vmess | 1219ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.63:19999` | ss | 1220ms | ermaozi01/free_clash_vpn |
| `51.75.118.79:20140` | vmess | 1274ms | NiREvil/vless |
| `202.50.253.27:19999` | ss | 1472ms | ermaozi01/free_clash_vpn |
| `ir.panel.studebaker.ir:35142` | vless | 1498ms | 0xRadikal/Free-v2ray-Configs |
| `146.75.57.7:443` | vless | 1508ms | snakem982/proxypool |
| `v1us9.stablenode.cloud:24421` | trojan | 1631ms | crashgfw/free-airport-nodes |
| `156.67.120.205:51628` | ss | 1740ms | F0rc3Run/F0rc3Run |
| `173.212.201.85:443` | hysteria2 | 1935ms | snakem982/proxypool |
| `170.114.46.6:2096` | vless | 2100ms | whoahaow/rjsxrd |
| `202.50.253.72:19999` | ss | 2419ms | ermaozi01/free_clash_vpn |
| `170.114.52.22:443` | vless | 2486ms | whoahaow/rjsxrd |
| `v1us9.stablenode.cloud:24413` | trojan | 2619ms | crashgfw/free-airport-nodes |
| `59.125.69.22:443` | vless | 2694ms | snakem982/proxypool |
| `v1us9.stablenode.cloud:24422` | trojan | 3042ms | crashgfw/free-airport-nodes |
| `216.167.127.197:443` | vless | 3068ms | NiREvil/vless |
| `starlink-ft.251313.xyz:443` | hysteria2 | 3287ms | ermaozi01/free_clash_vpn |
| `jp.sofast.live:52683` | vless | 4767ms | kooker/FreeSubsCheck |

#### xray（80 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `52.78.103.20:8443` | ss | 344ms | hello-world-1989/cn-news |
| `52.78.103.20:443` | vless | 501ms | hello-world-1989/cn-news |
| `154.26.188.52:443` | vless | 674ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.27:8443` | vless | 844ms | Pawdroid/Free-servers |
| `202.50.253.27:19999` | ss | 894ms | ermaozi01/free_clash_vpn |
| `202.50.253.99:19999` | ss | 933ms | ermaozi01/free_clash_vpn |
| `5.104.74.128:8443` | vless | 937ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.45:19999` | ss | 952ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 959ms | ermaozi01/free_clash_vpn |
| `5.104.74.69:8443` | vless | 967ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.21:8443` | vless | 976ms | NiREvil/vless |
| `5.104.74.117:8443` | vless | 982ms | NiREvil/vless |
| `5.104.74.70:8443` | vless | 983ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.17:8443` | vless | 986ms | NiREvil/vless |
| `202.50.253.63:19999` | ss | 1000ms | ermaozi01/free_clash_vpn |
| `uk.song69.fun:443` | vless | 1005ms | 0xRadikal/Free-v2ray-Configs |
| `subscribe.goonars.com:443` | vless | 1009ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.29:8443` | vless | 1021ms | NiREvil/vless |
| `5.104.74.121:8443` | vless | 1023ms | NiREvil/vless |
| `t.cnmjcn.cyou:16632` | vmess | 1038ms | 0xRadikal/Free-v2ray-Configs |
| `planb.mojcn.com.linuxlh.xin:16632` | vmess | 1039ms | 0xRadikal/Free-v2ray-Configs |
| `185.22.153.117:18443` | ss | 1049ms | kooker/FreeSubsCheck |
| `5.104.74.124:8443` | vless | 1050ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.22:8443` | vless | 1088ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.5:443` | vless | 1102ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.28:8443` | vless | 1157ms | NiREvil/vless |
| `5.104.74.25:8443` | vless | 1183ms | 0xRadikal/Free-v2ray-Configs |
| `5.42.99.64:8443` | vless | 1205ms | 0xRadikal/Free-v2ray-Configs |
| `us.song69.fun:443` | vless | 1210ms | NiREvil/vless |
| `5.104.74.27:8443` | vless | 1236ms | 0xRadikal/Free-v2ray-Configs |
| `prvtch.titun.su:443` | vless | 1251ms | zhuhaiuk/free-nodes |
| `2.26.251.236:443` | vless | 1276ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.5:8443` | vless | 1308ms | NiREvil/vless |
| `51.75.118.79:20140` | vmess | 1317ms | NiREvil/vless |
| `147.45.153.29:443` | vless | 1329ms | zhuhaiuk/free-nodes |
| `193.160.208.240:443` | vless | 1351ms | 0xRadikal/Free-v2ray-Configs |
| `78.17.39.129:443` | vless | 1355ms | 0xRadikal/Free-v2ray-Configs |
| `91.149.236.106:8388` | ss | 1392ms | kooker/FreeSubsCheck |
| `yoni.dobryak.online:443` | vless | 1433ms | NiREvil/vless |
| `hollandlanzerotte.xyz:443` | vless | 1464ms | 0xRadikal/Free-v2ray-Configs |
| … | 共 80 个 | | |

#### clash（42 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `52.78.103.20:8443` | ss | 648ms | hello-world-1989/cn-news |
| `154.26.188.52:443` | vless | 855ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 900ms | ermaozi01/free_clash_vpn |
| `t.cnmjcn.cyou:16632` | vmess | 912ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.5:443` | vless | 915ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.90:19999` | ss | 936ms | ermaozi01/free_clash_vpn |
| `177.3.222.100:443` | vless | 985ms | whoahaow/rjsxrd |
| `202.50.253.81:19999` | ss | 1026ms | ermaozi01/free_clash_vpn |
| `78.17.39.129:443` | vless | 1098ms | 0xRadikal/Free-v2ray-Configs |
| `31.77.129.151:443` | vless | 1116ms | NiREvil/vless |
| `185.22.153.117:18443` | ss | 1170ms | kooker/FreeSubsCheck |
| `prvtch.titun.su:443` | vless | 1193ms | zhuhaiuk/free-nodes |
| `202.50.253.45:19999` | ss | 1317ms | ermaozi01/free_clash_vpn |
| `202.50.253.72:19999` | ss | 1362ms | ermaozi01/free_clash_vpn |
| `193.160.208.240:443` | vless | 1374ms | 0xRadikal/Free-v2ray-Configs |
| `167.82.64.7:443` | trojan | 1414ms | igareck/vpn-configs-for-russia |
| `du-rov.secureservice.top:8443` | vless | 1448ms | 0xRadikal/Free-v2ray-Configs |
| `v1us9.stablenode.cloud:24421` | trojan | 1480ms | crashgfw/free-airport-nodes |
| `199.232.78.160:443` | trojan | 1517ms | igareck/vpn-configs-for-russia |
| `91.149.236.106:8388` | ss | 1520ms | kooker/FreeSubsCheck |
| `5.42.99.64:8443` | vless | 1534ms | 0xRadikal/Free-v2ray-Configs |
| `52.78.103.20:443` | vless | 1577ms | hello-world-1989/cn-news |
| `planb.mojcn.com.linuxlh.xin:16632` | vmess | 1734ms | 0xRadikal/Free-v2ray-Configs |
| `j2.fllow.ir:25456` | vless | 1758ms | NiREvil/vless |
| `717252g.nl8.h1clayd.click:443` | vless | 1787ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 1796ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24413` | trojan | 1818ms | crashgfw/free-airport-nodes |
| `202.50.253.36:19999` | ss | 1823ms | ermaozi01/free_clash_vpn |
| `156.67.120.205:51628` | ss | 1879ms | F0rc3Run/F0rc3Run |
| `177.1.187.227:8443` | vless | 1883ms | whoahaow/rjsxrd |
| `59.125.69.22:443` | vless | 2119ms | snakem982/proxypool |
| `202.50.253.63:19999` | ss | 2209ms | ermaozi01/free_clash_vpn |
| `173.212.201.85:443` | hysteria2 | 2319ms | snakem982/proxypool |
| `196.245.153.79:443` | vless | 2607ms | whoahaow/rjsxrd |
| `de-bots4.h1cloud.net:25267` | trojan | 2653ms | kooker/FreeSubsCheck |
| `196.196.149.34:443` | vless | 2658ms | whoahaow/rjsxrd |
| `104.17.70.206:8443` | vless | 2725ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.153.29:443` | vless | 2807ms | zhuhaiuk/free-nodes |
| `202.50.253.18:19999` | ss | 3131ms | ermaozi01/free_clash_vpn |
| `31.56.187.175:443` | vless | 3163ms | 0xRadikal/Free-v2ray-Configs |
| … | 共 42 个 | | |

#### singbox（45 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `52.78.103.20:443` | vless | 497ms | hello-world-1989/cn-news |
| `52.78.103.20:8443` | ss | 666ms | hello-world-1989/cn-news |
| `154.26.188.52:443` | vless | 765ms | 0xRadikal/Free-v2ray-Configs |
| `t.cnmjcn.cyou:16632` | vmess | 911ms | 0xRadikal/Free-v2ray-Configs |
| `planb.mojcn.com.linuxlh.xin:16632` | vmess | 1008ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.36:19999` | ss | 1078ms | ermaozi01/free_clash_vpn |
| `185.22.153.117:18443` | ss | 1086ms | kooker/FreeSubsCheck |
| `45.76.172.197:443` | vless | 1139ms | NiREvil/vless |
| `edge.bookmai.com:443` | vless | 1160ms | 0xRadikal/Free-v2ray-Configs |
| `51.75.118.79:20140` | vmess | 1164ms | NiREvil/vless |
| `202.50.253.90:19999` | ss | 1179ms | ermaozi01/free_clash_vpn |
| `79.182.39.131:443` | vless | 1321ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.5:443` | vless | 1321ms | 0xRadikal/Free-v2ray-Configs |
| `renderer-bridge-2-133.mirra.now:443` | vless | 1478ms | NiREvil/vless |
| `59.125.69.22:443` | vless | 1526ms | snakem982/proxypool |
| `45.63.53.81:443` | vless | 1530ms | NiREvil/vless |
| `147.45.153.29:443` | vless | 1564ms | zhuhaiuk/free-nodes |
| `whitepanel-ui-production-84c0.up.railway.app:443` | vless | 1569ms | NiREvil/vless |
| `147.45.175.81:443` | vless | 1614ms | whoahaow/rjsxrd |
| `156.67.120.205:51628` | ss | 1626ms | F0rc3Run/F0rc3Run |
| `177.3.222.100:443` | vless | 1721ms | whoahaow/rjsxrd |
| `31.77.129.151:443` | vless | 1766ms | NiREvil/vless |
| `62.109.1.5:2058` | vless | 1812ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.45:19999` | ss | 1821ms | ermaozi01/free_clash_vpn |
| `xsru2.freeddns.org:443` | vless | 1825ms | whoahaow/rjsxrd |
| `v1us9.stablenode.cloud:24413` | trojan | 1864ms | crashgfw/free-airport-nodes |
| `46.19.138.214:443` | vless | 1943ms | 0xRadikal/Free-v2ray-Configs |
| `15b171g.nl7.h1clayd.click:443` | vless | 1997ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 2041ms | ermaozi01/free_clash_vpn |
| `191.44.112.170.sslip.io:443` | vless | 2167ms | NiREvil/vless |
| `202.50.253.72:19999` | ss | 2197ms | ermaozi01/free_clash_vpn |
| `170.114.46.6:2096` | vless | 2200ms | whoahaow/rjsxrd |
| `5.42.99.64:8443` | vless | 2250ms | 0xRadikal/Free-v2ray-Configs |
| `191.44.112.170:443` | vless | 2338ms | NiREvil/vless |
| `173.212.201.85:443` | hysteria2 | 2359ms | snakem982/proxypool |
| `xssite.webredirect.org:443` | vless | 2512ms | zhuhaiuk/free-nodes |
| `34.3.101.225:443` | vless | 2561ms | whoahaow/rjsxrd |
| `du-rov.secureservice.top:8443` | vless | 2572ms | 0xRadikal/Free-v2ray-Configs |
| `196.196.149.34:443` | vless | 2615ms | whoahaow/rjsxrd |
| `177.1.187.227:8443` | vless | 2974ms | whoahaow/rjsxrd |
| … | 共 45 个 | | |

## 2026-11-07 22:35

- 预筛：TCP 连通 3793/3817 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：31.8 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2511 | 31 | 1.2% | 3 | 28 | 2449 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2507 | 78 | 3.1% | 1 | 1 | 2427 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2511 | 24 | 1.0% | 0 | 26 | 2461 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2508 | 24 | 1.0% | 0 | 16 | 2468 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1733 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 716 |
| v2ray | 配置被内核拒绝（参数不符） | 28 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 3 |
| xray | 连接超时 | 1549 |
| xray | TLS 握手失败（证书/协议不匹配） | 633 |
| xray | 网络层失败 | 240 |
| xray | 连接被重置 | 5 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| xray | 配置被内核拒绝（参数不符） | 1 |
| clash | 连接超时 | 1706 |
| clash | 网络层失败 | 384 |
| clash | TLS 握手失败（证书/协议不匹配） | 371 |
| clash | 配置被内核拒绝（参数不符） | 26 |
| singbox | 连接被重置 | 1878 |
| singbox | TLS 握手失败（证书/协议不匹配） | 590 |
| singbox | 配置被内核拒绝（参数不符） | 16 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 278 | 16 | 15 | `pool/pool_v2ray.txt` |
| xray | 736 | 46 | 32 | `pool/pool_xray.txt` |
| clash | 512 | 12 | 12 | `pool/pool_clash.yaml` |
| singbox | 454 | 12 | 12 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| F0rc3Run/F0rc3Run | 10 | 8 | 80% | 1850ms | 74.9 |
| ermaozi01/free_clash_vpn | 44 | 31 | 70% | 1894ms | 68.0 |
| hello-world-1989/cn-news | 10 | 5 | 50% | 1042ms | 58.7 |
| Pawdroid/Free-servers | 15 | 5 | 33% | 1730ms | 43.0 |
| crashgfw/free-airport-nodes | 32 | 7 | 22% | 2599ms | 29.7 |
| 0xRadikal/Free-v2ray-Configs | 216 | 45 | 21% | 1685ms | 34.5 |
| snakem982/proxypool | 51 | 7 | 14% | 1755ms | 29.1 |
| igareck/vpn-configs-for-russia | 81 | 8 | 10% | 1698ms | 26.7 |
| NiREvil/vless | 121 | 5 | 4% | 1569ms | 23.5 |
| cbusifabcap/daily_free_vpn | 51 | 2 | 4% | 1460ms | 24.0 |
| whoahaow/rjsxrd | 2013 | 29 | 1% | 1959ms | 19.3 |
| danmaifu/mianfeijiedian | 120 | 1 | 1% | 1476ms | 21.7 |
| kooker/FreeSubsCheck | 342 | 1 | 0% | 1617ms | 20.5 |
| SoliSpirit/v2ray-configs | 1896 | 3 | 0% | 1200ms | 22.9 |
| shabane/kamaji | 99 | 0 | 0% | -ms | 0.0 |
| zhuhaiuk/free-nodes | 7 | 0 | 0% | -ms | 0.0 |
| PuddinCat/BestClash | 1779 | 0 | 0% | -ms | 0.0 |
| nyeinkokoaung404/V2ray-Configs | 3037 | 0 | 0% | -ms | 0.0 |
| barry-far/V2ray-Config | 55 | 0 | 0% | -ms | 0.0 |
| peasoft/NoMoreWalls | 43 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 10 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 2 | 0 | 0% | -ms | 0.0 |
| wenxig/dongtai-sub | 1 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（31 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `152.175.6.229:31884` | vless | 524ms | Pawdroid/Free-servers |
| `13.124.54.30:8443` | ss | 749ms | hello-world-1989/cn-news |
| `202.50.253.81:19999` | ss | 915ms | ermaozi01/free_clash_vpn |
| `88.216.254.18:1080` | ss | 1021ms | F0rc3Run/F0rc3Run |
| `us122202.ssgreen.org:443` | vmess | 1024ms | igareck/vpn-configs-for-russia |
| `202.50.253.27:19999` | ss | 1116ms | ermaozi01/free_clash_vpn |
| `jp032010.ssgreen.org:443` | vmess | 1169ms | whoahaow/rjsxrd |
| `46.17.47.58:18443` | ss | 1193ms | F0rc3Run/F0rc3Run |
| `194.156.26.200:443` | vless | 1214ms | NiREvil/vless |
| `us032014.ssgreen.org:443` | vmess | 1308ms | whoahaow/rjsxrd |
| `202.50.253.18:19999` | ss | 1316ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 1316ms | ermaozi01/free_clash_vpn |
| `xsru2.freeddns.org:443` | vless | 1581ms | snakem982/proxypool |
| `147.45.175.81:443` | vless | 1583ms | NiREvil/vless |
| `202.50.253.36:19999` | ss | 1602ms | ermaozi01/free_clash_vpn |
| `188.42.89.142:443` | vless | 1721ms | NiREvil/vless |
| `jp032002.ssgreen.org:443` | vmess | 1749ms | igareck/vpn-configs-for-russia |
| `jp032007.ssgreen.org:443` | vmess | 1828ms | whoahaow/rjsxrd |
| `202.50.253.45:19999` | ss | 1937ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24421` | trojan | 2035ms | crashgfw/free-airport-nodes |
| `us122205.ssgreen.org:443` | vmess | 2239ms | igareck/vpn-configs-for-russia |
| `static.66.192.105.178.clients.your-server.de.savfasf.ir:41432` | vless | 2258ms | NiREvil/vless |
| `us122208.ssgreen.org:443` | vmess | 2319ms | igareck/vpn-configs-for-russia |
| `202.50.253.63:19999` | ss | 2424ms | ermaozi01/free_clash_vpn |
| `us032023.ssgreen.org:443` | vmess | 2731ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 2734ms | ermaozi01/free_clash_vpn |
| `213.182.201.18:3090` | vless | 2771ms | 0xRadikal/Free-v2ray-Configs |
| `59.125.69.22:443` | vless | 2850ms | snakem982/proxypool |
| `202.50.253.99:19999` | ss | 2991ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24422` | trojan | 3144ms | crashgfw/free-airport-nodes |
| `v1us9.stablenode.cloud:24413` | trojan | 3432ms | crashgfw/free-airport-nodes |

#### xray（78 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.124.54.30:8443` | ss | 611ms | hello-world-1989/cn-news |
| `13.124.54.30:443` | vless | 835ms | hello-world-1989/cn-news |
| `88.216.254.18:1080` | ss | 873ms | F0rc3Run/F0rc3Run |
| `5.104.74.25:8443` | vless | 883ms | 0xRadikal/Free-v2ray-Configs |
| `88.216.57.210:443` | vless | 899ms | whoahaow/rjsxrd |
| `202.50.253.90:19999` | ss | 909ms | ermaozi01/free_clash_vpn |
| `5.104.74.156:8443` | vless | 910ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.45:19999` | ss | 935ms | ermaozi01/free_clash_vpn |
| `jp032002.ssgreen.org:443` | vmess | 941ms | igareck/vpn-configs-for-russia |
| `202.50.253.36:19999` | ss | 945ms | ermaozi01/free_clash_vpn |
| `5.104.74.26:8443` | vless | 945ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.172:8443` | vless | 953ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.21:8443` | vless | 956ms | SoliSpirit/v2ray-configs |
| `5.104.74.121:8443` | vless | 966ms | whoahaow/rjsxrd |
| `5.104.74.69:8443` | vless | 969ms | 0xRadikal/Free-v2ray-Configs |
| `gembeforeshoping.space:443` | vless | 985ms | whoahaow/rjsxrd |
| `us122202.ssgreen.org:443` | vmess | 999ms | igareck/vpn-configs-for-russia |
| `5.104.74.27:8443` | vless | 1001ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.22:8443` | vless | 1013ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.70:8443` | vless | 1019ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 1043ms | ermaozi01/free_clash_vpn |
| `edge.bookmai.com:443` | vless | 1043ms | 0xRadikal/Free-v2ray-Configs |
| `176.122.142.140:443` | vless | 1059ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.26:8443` | vless | 1071ms | NiREvil/vless |
| `5.199.174.25:443` | vless | 1087ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.140:8443` | vless | 1089ms | 0xRadikal/Free-v2ray-Configs |
| `179.43.166.190:443` | vless | 1130ms | 0xRadikal/Free-v2ray-Configs |
| `185.231.204.244:443` | vless | 1133ms | SoliSpirit/v2ray-configs |
| `202.50.253.18:19999` | ss | 1228ms | ermaozi01/free_clash_vpn |
| `176.122.188.184:443` | vless | 1249ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.124:8443` | vless | 1261ms | 0xRadikal/Free-v2ray-Configs |
| `179.253.82.16:443` | vless | 1288ms | cbusifabcap/daily_free_vpn |
| `46.8.114.205:443` | vless | 1310ms | whoahaow/rjsxrd |
| `dddz-1-x.473221.xyz:43113` | vless | 1332ms | whoahaow/rjsxrd |
| `dddz-3-z.473221.xyz:33169` | vless | 1355ms | whoahaow/rjsxrd |
| `5.104.74.128:8443` | vless | 1356ms | 0xRadikal/Free-v2ray-Configs |
| `46.19.138.214:443` | vless | 1365ms | 0xRadikal/Free-v2ray-Configs |
| `46.17.47.58:18443` | ss | 1368ms | F0rc3Run/F0rc3Run |
| `193.160.208.240:443` | vless | 1406ms | 0xRadikal/Free-v2ray-Configs |
| `213.165.39.134:443` | vless | 1406ms | 0xRadikal/Free-v2ray-Configs |
| … | 共 78 个 | | |

#### clash（24 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `213.182.201.18:3090` | vless | 911ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.81:19999` | ss | 1037ms | ermaozi01/free_clash_vpn |
| `edge.bookmai.com:443` | vless | 1085ms | 0xRadikal/Free-v2ray-Configs |
| `179.43.166.190:443` | vless | 1123ms | 0xRadikal/Free-v2ray-Configs |
| `35.212.255.147:443` | vless | 1135ms | whoahaow/rjsxrd |
| `46.19.138.214:443` | vless | 1147ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.153.29:443` | vless | 1162ms | 0xRadikal/Free-v2ray-Configs |
| `77.232.135.141:8445` | vless | 1226ms | whoahaow/rjsxrd |
| `46.17.47.58:18443` | ss | 1309ms | F0rc3Run/F0rc3Run |
| `43.163.112.174:443` | vless | 1361ms | Pawdroid/Free-servers |
| `13.124.54.30:443` | vless | 1472ms | hello-world-1989/cn-news |
| `202.50.253.18:19999` | ss | 1608ms | ermaozi01/free_clash_vpn |
| `179.253.82.16:443` | vless | 1632ms | cbusifabcap/daily_free_vpn |
| `xsru2.freeddns.org:443` | vless | 1665ms | snakem982/proxypool |
| `202.50.253.99:19999` | ss | 1740ms | ermaozi01/free_clash_vpn |
| `31.77.170.135:8443` | hysteria2 | 1793ms | whoahaow/rjsxrd |
| `v1us9.stablenode.cloud:24422` | trojan | 1910ms | crashgfw/free-airport-nodes |
| `202.50.253.90:19999` | ss | 1966ms | ermaozi01/free_clash_vpn |
| `202.50.253.63:19999` | ss | 1988ms | ermaozi01/free_clash_vpn |
| `v1us9.stablenode.cloud:24413` | trojan | 2017ms | crashgfw/free-airport-nodes |
| `88.216.254.18:1080` | ss | 2325ms | F0rc3Run/F0rc3Run |
| `193.160.208.240:443` | vless | 2790ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 2793ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 3286ms | ermaozi01/free_clash_vpn |

#### singbox（24 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.90:19999` | ss | 996ms | ermaozi01/free_clash_vpn |
| `179.43.166.190:443` | vless | 1099ms | 0xRadikal/Free-v2ray-Configs |
| `46.19.138.214:443` | vless | 1229ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.153.29:443` | vless | 1265ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.104.86:7443` | vless | 1355ms | snakem982/proxypool |
| `213.182.201.18:3090` | vless | 1369ms | 0xRadikal/Free-v2ray-Configs |
| `43.163.112.174:443` | vless | 1385ms | Pawdroid/Free-servers |
| `prvtch.titun.su:443` | vless | 1425ms | 0xRadikal/Free-v2ray-Configs |
| `xsru2.freeddns.org:443` | vless | 1509ms | snakem982/proxypool |
| `13.124.54.30:443` | vless | 1543ms | hello-world-1989/cn-news |
| `xssite.webredirect.org:443` | vless | 1617ms | kooker/FreeSubsCheck |
| `202.50.253.36:19999` | ss | 1783ms | ermaozi01/free_clash_vpn |
| `35.212.255.147:443` | vless | 1789ms | whoahaow/rjsxrd |
| `59.125.69.22:443` | vless | 1822ms | snakem982/proxypool |
| `202.50.253.45:19999` | ss | 2013ms | ermaozi01/free_clash_vpn |
| `202.50.253.99:19999` | ss | 2202ms | ermaozi01/free_clash_vpn |
| `88.216.254.18:1080` | ss | 2289ms | F0rc3Run/F0rc3Run |
| `v1us9.stablenode.cloud:24421` | trojan | 2381ms | crashgfw/free-airport-nodes |
| `202.50.253.63:19999` | ss | 2497ms | ermaozi01/free_clash_vpn |
| `202.50.253.27:19999` | ss | 2614ms | ermaozi01/free_clash_vpn |
| `31.77.170.135:8443` | hysteria2 | 3272ms | whoahaow/rjsxrd |
| `v1us9.stablenode.cloud:24413` | trojan | 3277ms | crashgfw/free-airport-nodes |
| `9.247.54.223:443` | vless | 3710ms | 0xRadikal/Free-v2ray-Configs |
| `46.17.47.58:18443` | ss | 4420ms | F0rc3Run/F0rc3Run |

## 2026-11-06 22:37

- 预筛：TCP 连通 3889/3916 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：33.8 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2509 | 14 | 0.6% | 2 | 30 | 2463 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2506 | 69 | 2.8% | 1 | 2 | 2434 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2508 | 26 | 1.0% | 0 | 10 | 2472 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2508 | 21 | 0.8% | 0 | 12 | 2475 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1820 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 642 |
| v2ray | 配置被内核拒绝（参数不符） | 30 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 2 |
| v2ray | 连接被重置 | 1 |
| xray | 连接超时 | 1659 |
| xray | TLS 握手失败（证书/协议不匹配） | 562 |
| xray | 网络层失败 | 208 |
| xray | 连接被重置 | 5 |
| xray | 配置被内核拒绝（参数不符） | 2 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1714 |
| clash | 网络层失败 | 428 |
| clash | TLS 握手失败（证书/协议不匹配） | 330 |
| clash | 配置被内核拒绝（参数不符） | 10 |
| singbox | 连接被重置 | 1967 |
| singbox | TLS 握手失败（证书/协议不匹配） | 484 |
| singbox | 内核启动失败或超时 | 23 |
| singbox | 配置被内核拒绝（参数不符） | 12 |
| singbox | 认证失败（口令/UUID 不符） | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 262 | 5 | 9 | `pool/pool_v2ray.txt` |
| xray | 690 | 46 | 23 | `pool/pool_xray.txt` |
| clash | 500 | 19 | 7 | `pool/pool_clash.yaml` |
| singbox | 442 | 12 | 9 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| zhuhaiuk/free-nodes | 3 | 2 | 67% | 1190ms | 69.5 |
| ermaozi01/free_clash_vpn | 40 | 25 | 62% | 1648ms | 63.9 |
| hello-world-1989/cn-news | 10 | 6 | 60% | 1477ms | 63.1 |
| snakem982/proxypool | 47 | 12 | 26% | 1708ms | 37.6 |
| F0rc3Run/F0rc3Run | 20 | 5 | 25% | 1835ms | 36.5 |
| kooker/FreeSubsCheck | 34 | 7 | 21% | 1121ms | 37.7 |
| 0xRadikal/Free-v2ray-Configs | 282 | 32 | 11% | 1379ms | 29.7 |
| whoahaow/rjsxrd | 2088 | 24 | 1% | 1855ms | 19.7 |
| peasoft/NoMoreWalls | 193 | 2 | 1% | 1404ms | 22.3 |
| NiREvil/vless | 4368 | 14 | 0% | 1151ms | 23.3 |
| SoliSpirit/v2ray-configs | 476 | 1 | 0% | 1533ms | 20.9 |
| igareck/vpn-configs-for-russia | 205 | 0 | 0% | -ms | 0.0 |
| danmaifu/mianfeijiedian | 208 | 0 | 0% | -ms | 0.0 |
| xyfqzy/free-nodes | 6 | 0 | 0% | -ms | 0.0 |
| Pawdroid/Free-servers | 6 | 0 | 0% | -ms | 0.0 |
| PuddinCat/BestClash | 1834 | 0 | 0% | -ms | 0.0 |
| nyeinkokoaung404/V2ray-Configs | 162 | 0 | 0% | -ms | 0.0 |
| barry-far/V2ray-Config | 5 | 0 | 0% | -ms | 0.0 |
| cbusifabcap/daily_free_vpn | 34 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 6 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 2 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（14 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `46.29.166.155:18443` | ss | 951ms | kooker/FreeSubsCheck |
| `202.50.253.45:19999` | ss | 960ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 1005ms | ermaozi01/free_clash_vpn |
| `46.17.47.58:18443` | ss | 1038ms | kooker/FreeSubsCheck |
| `202.50.253.27:19999` | ss | 1624ms | ermaozi01/free_clash_vpn |
| `13.125.82.209:8443` | ss | 1637ms | hello-world-1989/cn-news |
| `202.50.253.54:19999` | ss | 1909ms | ermaozi01/free_clash_vpn |
| `lte-v2-ws.gacvpn.site:8443` | vless | 2043ms | snakem982/proxypool |
| `167.88.61.175:443` | trojan | 2133ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.81:19999` | ss | 2234ms | ermaozi01/free_clash_vpn |
| `202.50.253.99:19999` | ss | 3221ms | F0rc3Run/F0rc3Run |
| `202.50.253.18:19999` | ss | 3243ms | ermaozi01/free_clash_vpn |
| `free.vkehi.store:443` | vless | 3419ms | snakem982/proxypool |
| `202.50.253.63:19999` | ss | 4239ms | ermaozi01/free_clash_vpn |

#### xray（69 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.82.209:8443` | ss | 510ms | hello-world-1989/cn-news |
| `106.75.143.18:4022` | vless | 700ms | zhuhaiuk/free-nodes |
| `5.104.74.125:8443` | vless | 876ms | NiREvil/vless |
| `200.96.106.2:9889` | vless | 906ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.45:19999` | ss | 911ms | ermaozi01/free_clash_vpn |
| `5.104.74.140:8443` | vless | 935ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.124:8443` | vless | 946ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.144:8443` | vless | 952ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.128:8443` | vless | 959ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.70:8443` | vless | 963ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.152:8443` | vless | 965ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.36:19999` | ss | 987ms | ermaozi01/free_clash_vpn |
| `5.104.74.121:8443` | vless | 987ms | NiREvil/vless |
| `76574ct.nl7.h1clayd.click:443` | vless | 988ms | snakem982/proxypool |
| `5.104.74.22:8443` | vless | 992ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.137:8443` | vless | 993ms | NiREvil/vless |
| `212.69.135.28:8443` | vless | 995ms | NiREvil/vless |
| `5d0319t.nl7.h1clayd.click:443` | vless | 997ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.129:8443` | vless | 999ms | NiREvil/vless |
| `212.69.135.29:8443` | vless | 1013ms | NiREvil/vless |
| `5.104.74.69:8443` | vless | 1023ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.136:8443` | vless | 1025ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.156:8443` | vless | 1026ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.27:8443` | vless | 1045ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 1049ms | ermaozi01/free_clash_vpn |
| `46.17.47.58:18443` | ss | 1054ms | kooker/FreeSubsCheck |
| `212.69.135.17:8443` | vless | 1064ms | NiREvil/vless |
| `84.32.129.184:443` | vless | 1071ms | whoahaow/rjsxrd |
| `5.104.74.133:8443` | vless | 1075ms | whoahaow/rjsxrd |
| `85.209.231.169:2087` | vless | 1075ms | NiREvil/vless |
| `212.69.135.27:8443` | vless | 1082ms | whoahaow/rjsxrd |
| `84.32.209.132:443` | vless | 1087ms | whoahaow/rjsxrd |
| `212.69.135.26:8443` | vless | 1089ms | NiREvil/vless |
| `79.182.39.109:443` | vless | 1094ms | 0xRadikal/Free-v2ray-Configs |
| `132.243.74.105:2087` | vless | 1108ms | whoahaow/rjsxrd |
| `46.29.166.155:18443` | ss | 1115ms | kooker/FreeSubsCheck |
| `132.243.74.115:2087` | vless | 1127ms | whoahaow/rjsxrd |
| `5.104.74.26:8443` | vless | 1135ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.25:8443` | vless | 1139ms | 0xRadikal/Free-v2ray-Configs |
| `132.243.74.104:2087` | vless | 1144ms | NiREvil/vless |
| … | 共 69 个 | | |

#### clash（26 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.82.209:8443` | ss | 847ms | hello-world-1989/cn-news |
| `76574ct.nl7.h1clayd.click:443` | vless | 891ms | snakem982/proxypool |
| `202.50.253.99:19999` | ss | 975ms | F0rc3Run/F0rc3Run |
| `202.50.253.54:19999` | ss | 1019ms | ermaozi01/free_clash_vpn |
| `88.216.129.234:443` | vless | 1082ms | whoahaow/rjsxrd |
| `202.50.253.27:19999` | ss | 1096ms | ermaozi01/free_clash_vpn |
| `46.17.47.58:18443` | ss | 1116ms | kooker/FreeSubsCheck |
| `f0d7aft.nl13.h1clayd.click:443` | vless | 1157ms | 0xRadikal/Free-v2ray-Configs |
| `79.182.39.109:443` | vless | 1177ms | 0xRadikal/Free-v2ray-Configs |
| `178.214.109.1:443` | vless | 1262ms | snakem982/proxypool |
| `202.50.253.45:19999` | ss | 1324ms | ermaozi01/free_clash_vpn |
| `92.42.201.160:14443` | vless | 1330ms | whoahaow/rjsxrd |
| `961ec0g.nl13.h1clayd.click:443` | vless | 1405ms | 0xRadikal/Free-v2ray-Configs |
| `152.175.6.229:31884` | vless | 1524ms | peasoft/NoMoreWalls |
| `167.82.64.120:443` | trojan | 1533ms | SoliSpirit/v2ray-configs |
| `201.34.142.108:443` | vless | 1539ms | 0xRadikal/Free-v2ray-Configs |
| `106.75.143.18:4022` | vless | 1679ms | zhuhaiuk/free-nodes |
| `74.113.233.192:443` | vless | 1818ms | whoahaow/rjsxrd |
| `13.125.82.209:443` | vless | 1862ms | hello-world-1989/cn-news |
| `167.88.61.175:443` | trojan | 2311ms | 0xRadikal/Free-v2ray-Configs |
| `15d7fft.nl11.h1clayd.click:443` | vless | 2331ms | 0xRadikal/Free-v2ray-Configs |
| `free.vkehi.store:443` | vless | 2529ms | snakem982/proxypool |
| `www.windowssearchtools.com:443` | vmess | 2779ms | F0rc3Run/F0rc3Run |
| `202.50.253.36:19999` | ss | 2922ms | ermaozi01/free_clash_vpn |
| `gernode2.barnikle1.me:1422` | vless | 3386ms | whoahaow/rjsxrd |
| `83.141.75.193:8444` | vless | 3735ms | whoahaow/rjsxrd |

#### singbox（21 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.99:19999` | ss | 966ms | F0rc3Run/F0rc3Run |
| `13.125.82.209:8443` | ss | 978ms | hello-world-1989/cn-news |
| `202.50.253.81:19999` | ss | 981ms | ermaozi01/free_clash_vpn |
| `202.50.253.45:19999` | ss | 986ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 992ms | ermaozi01/free_clash_vpn |
| `46.29.166.155:18443` | ss | 1039ms | kooker/FreeSubsCheck |
| `76574ct.nl7.h1clayd.click:443` | vless | 1197ms | snakem982/proxypool |
| `xssite.webredirect.org:443` | vless | 1240ms | NiREvil/vless |
| `xsru1.ddnsfree.com:443` | vless | 1284ms | peasoft/NoMoreWalls |
| `178.22.31.72:443` | vless | 1308ms | 0xRadikal/Free-v2ray-Configs |
| `5d0319t.nl7.h1clayd.click:443` | vless | 1338ms | 0xRadikal/Free-v2ray-Configs |
| `at1.japancase.site:443` | vless | 1370ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 1443ms | ermaozi01/free_clash_vpn |
| `199.232.249.131:443` | vless | 1470ms | NiREvil/vless |
| `46.17.47.58:18443` | ss | 1535ms | kooker/FreeSubsCheck |
| `202.50.253.27:19999` | ss | 1641ms | ermaozi01/free_clash_vpn |
| `lte-v2-ws.gacvpn.site:8443` | vless | 1702ms | snakem982/proxypool |
| `f0d7aft.nl13.h1clayd.click:443` | vless | 1733ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 1754ms | ermaozi01/free_clash_vpn |
| `129.101.100.126:8443` | vless | 1762ms | snakem982/proxypool |
| `961ec0g.nl13.h1clayd.click:443` | vless | 2989ms | 0xRadikal/Free-v2ray-Configs |

## 2026-11-05 22:36

- 预筛：TCP 连通 4408/4444 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：32.5 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2509 | 18 | 0.7% | 3 | 29 | 2459 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2510 | 44 | 1.8% | 2 | 1 | 2463 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2508 | 23 | 0.9% | 0 | 0 | 2485 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2507 | 26 | 1.0% | 0 | 1 | 2480 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1554 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 899 |
| v2ray | 配置被内核拒绝（参数不符） | 29 |
| v2ray | 内核启动失败或超时 | 5 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 3 |
| v2ray | 网络层失败 | 1 |
| xray | 连接超时 | 1572 |
| xray | TLS 握手失败（证书/协议不匹配） | 575 |
| xray | 网络层失败 | 313 |
| xray | 连接被重置 | 3 |
| xray | 该内核不支持（协议/传输/加密/插件） | 2 |
| xray | 配置被内核拒绝（参数不符） | 1 |
| clash | 连接超时 | 1651 |
| clash | TLS 握手失败（证书/协议不匹配） | 576 |
| clash | 网络层失败 | 258 |
| singbox | 连接被重置 | 1857 |
| singbox | TLS 握手失败（证书/协议不匹配） | 622 |
| singbox | 认证失败（口令/UUID 不符） | 1 |
| singbox | 配置被内核拒绝（参数不符） | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 257 | 6 | 12 | `pool/pool_v2ray.txt` |
| xray | 644 | 14 | 30 | `pool/pool_xray.txt` |
| clash | 481 | 9 | 14 | `pool/pool_clash.yaml` |
| singbox | 430 | 11 | 15 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 42 | 29 | 69% | 1787ms | 67.6 |
| hello-world-1989/cn-news | 7 | 2 | 29% | 3510ms | 28.9 |
| igareck/vpn-configs-for-russia | 7 | 2 | 29% | 1720ms | 39.7 |
| zhuhaiuk/free-nodes | 7 | 1 | 14% | 4641ms | 12.2 |
| F0rc3Run/F0rc3Run | 56 | 7 | 12% | 1567ms | 29.3 |
| 0xRadikal/Free-v2ray-Configs | 337 | 29 | 9% | 1404ms | 27.6 |
| snakem982/proxypool | 64 | 5 | 8% | 1667ms | 25.5 |
| whoahaow/rjsxrd | 1922 | 31 | 2% | 1732ms | 20.7 |
| peasoft/NoMoreWalls | 402 | 2 | 0% | 1492ms | 21.4 |
| NiREvil/vless | 422 | 2 | 0% | 753ms | 25.8 |
| danmaifu/mianfeijiedian | 261 | 1 | 0% | 1858ms | 19.1 |
| xyfqzy/free-nodes | 6 | 0 | 0% | -ms | 0.0 |
| Firmfox/Proxify | 12 | 0 | 0% | -ms | 0.0 |
| Danialsamadi/v2go | 47 | 0 | 0% | -ms | 0.0 |
| kooker/FreeSubsCheck | 253 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 432 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 1583 | 0 | 0% | -ms | 0.0 |
| PuddinCat/BestClash | 1192 | 0 | 0% | -ms | 0.0 |
| cbusifabcap/daily_free_vpn | 27 | 0 | 0% | -ms | 0.0 |
| barry-far/V2ray-Config | 17 | 0 | 0% | -ms | 0.0 |
| Pawdroid/Free-servers | 8 | 0 | 0% | -ms | 0.0 |
| nyeinkokoaung404/V2ray-Configs | 2918 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 10 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（18 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.81:19999` | ss | 985ms | F0rc3Run/F0rc3Run |
| `202.50.253.90:19999` | ss | 1010ms | F0rc3Run/F0rc3Run |
| `202.50.253.18:19999` | ss | 1044ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 1096ms | ermaozi01/free_clash_vpn |
| `202.50.253.27:19999` | ss | 1123ms | ermaozi01/free_clash_vpn |
| `179.252.210.173:8444` | vless | 1135ms | whoahaow/rjsxrd |
| `ru1.radiolumens.uk:8445` | vless | 1684ms | whoahaow/rjsxrd |
| `207.246.112.227:1080` | ss | 2010ms | 0xRadikal/Free-v2ray-Configs |
| `wwww.qarvian.ir:443` | vless | 2032ms | snakem982/proxypool |
| `199.232.78.160:443` | vless | 2124ms | snakem982/proxypool |
| `202.50.253.99:19999` | ss | 2203ms | ermaozi01/free_clash_vpn |
| `bot.vudfaro.ir:5051` | vless | 2264ms | igareck/vpn-configs-for-russia |
| `free.vkehi.store:443` | vless | 2292ms | peasoft/NoMoreWalls |
| `www.qarvian.ir:443` | vless | 2346ms | snakem982/proxypool |
| `138.124.86.230:48115` | vless | 2380ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.45:19999` | ss | 4898ms | ermaozi01/free_clash_vpn |
| `202.50.253.63:19999` | ss | 4946ms | ermaozi01/free_clash_vpn |
| `54.180.236.157:8443` | ss | 6225ms | hello-world-1989/cn-news |

#### xray（44 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `hk010.zestapp778.com:31884` | vless | 565ms | NiREvil/vless |
| `45.78.52.26:443` | vless | 788ms | whoahaow/rjsxrd |
| `43.163.112.174:443` | vless | 851ms | 0xRadikal/Free-v2ray-Configs |
| `154.12.47.231:8443` | vless | 855ms | snakem982/proxypool |
| `212.69.135.26:8443` | vless | 935ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.26:8443` | vless | 941ms | NiREvil/vless |
| `5.104.74.69:8443` | vless | 968ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 974ms | ermaozi01/free_clash_vpn |
| `5.104.74.27:8443` | vless | 981ms | 0xRadikal/Free-v2ray-Configs |
| `144.168.57.96:443` | vless | 981ms | whoahaow/rjsxrd |
| `207.246.112.227:1080` | ss | 992ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.63:19999` | ss | 994ms | ermaozi01/free_clash_vpn |
| `104.245.102.26:443` | vless | 1013ms | whoahaow/rjsxrd |
| `174.137.53.15:443` | vless | 1033ms | whoahaow/rjsxrd |
| `sundaylanzgem.site:443` | vless | 1044ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.45:19999` | ss | 1065ms | ermaozi01/free_clash_vpn |
| `5.104.74.21:8443` | vless | 1102ms | whoahaow/rjsxrd |
| `212.69.135.70:8443` | vless | 1119ms | 0xRadikal/Free-v2ray-Configs |
| `176.100.37.154:443` | vless | 1135ms | whoahaow/rjsxrd |
| `179.252.210.173:8444` | vless | 1182ms | whoahaow/rjsxrd |
| `177.202.71.55:2056` | vless | 1253ms | 0xRadikal/Free-v2ray-Configs |
| `app.betust.net:443` | vless | 1382ms | whoahaow/rjsxrd |
| `132.243.74.105:2087` | vless | 1426ms | whoahaow/rjsxrd |
| `5.42.99.64:8443` | vless | 1431ms | 0xRadikal/Free-v2ray-Configs |
| `80.96.108.29:8443` | vless | 1453ms | whoahaow/rjsxrd |
| `du-rov.secureservice.top:8443` | vless | 1470ms | 0xRadikal/Free-v2ray-Configs |
| `213.165.39.134:443` | vless | 1744ms | whoahaow/rjsxrd |
| `202.50.253.36:19999` | ss | 1753ms | ermaozi01/free_clash_vpn |
| `5.104.74.70:8443` | vless | 1814ms | whoahaow/rjsxrd |
| `202.50.253.72:19999` | ss | 1841ms | ermaozi01/free_clash_vpn |
| `qq.utiltools.site:443` | vless | 1867ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 1881ms | ermaozi01/free_clash_vpn |
| `85.155.246.16:2063` | vless | 1900ms | whoahaow/rjsxrd |
| `cz-prg.dontblockmepls.com:2063` | vless | 1935ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 1940ms | ermaozi01/free_clash_vpn |
| `104.160.44.254:443` | vless | 2002ms | 0xRadikal/Free-v2ray-Configs |
| `angelvpn.angelmh.cv:2056` | vless | 2100ms | 0xRadikal/Free-v2ray-Configs |
| `209.33.160.122:39098` | vless | 2106ms | whoahaow/rjsxrd |
| `202.50.253.81:19999` | ss | 2146ms | F0rc3Run/F0rc3Run |
| `202.50.253.90:19999` | ss | 2151ms | F0rc3Run/F0rc3Run |
| … | 共 44 个 | | |

#### clash（23 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `43.163.112.174:443` | vless | 357ms | 0xRadikal/Free-v2ray-Configs |
| `54.251.78.89:443` | vless | 795ms | hello-world-1989/cn-news |
| `45.78.52.26:443` | vless | 840ms | whoahaow/rjsxrd |
| `202.50.253.99:19999` | ss | 946ms | ermaozi01/free_clash_vpn |
| `202.50.253.18:19999` | ss | 951ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 960ms | ermaozi01/free_clash_vpn |
| `202.50.253.36:19999` | ss | 962ms | ermaozi01/free_clash_vpn |
| `104.160.44.254:443` | vless | 1026ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.63:19999` | ss | 1078ms | ermaozi01/free_clash_vpn |
| `bot.vudfaro.ir:5059` | vless | 1081ms | 0xRadikal/Free-v2ray-Configs |
| `138.124.86.230:48115` | vless | 1108ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 1112ms | ermaozi01/free_clash_vpn |
| `ca1.japancase.site:443` | vless | 1147ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.90:19999` | ss | 1323ms | F0rc3Run/F0rc3Run |
| `5.42.99.64:8443` | vless | 1358ms | 0xRadikal/Free-v2ray-Configs |
| `179.252.210.173:8444` | vless | 1365ms | whoahaow/rjsxrd |
| `202.50.253.45:19999` | ss | 1390ms | ermaozi01/free_clash_vpn |
| `du-rov.secureservice.top:8443` | vless | 1434ms | 0xRadikal/Free-v2ray-Configs |
| `174.137.53.15:443` | vless | 1605ms | whoahaow/rjsxrd |
| `146.75.59.186:443` | vless | 1858ms | danmaifu/mianfeijiedian |
| `202.50.253.27:19999` | ss | 1984ms | ermaozi01/free_clash_vpn |
| `85.155.246.16:2063` | vless | 2591ms | whoahaow/rjsxrd |
| `193.42.11.247:443` | vless | 3397ms | whoahaow/rjsxrd |

#### singbox（26 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `free.vkehi.store:443` | vless | 693ms | peasoft/NoMoreWalls |
| `45.78.52.26:443` | vless | 855ms | whoahaow/rjsxrd |
| `144.168.57.96:443` | vless | 915ms | whoahaow/rjsxrd |
| `207.246.112.227:1080` | ss | 936ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 950ms | ermaozi01/free_clash_vpn |
| `202.50.253.81:19999` | ss | 957ms | F0rc3Run/F0rc3Run |
| `154.12.47.231:8443` | vless | 977ms | snakem982/proxypool |
| `202.50.253.18:19999` | ss | 988ms | ermaozi01/free_clash_vpn |
| `bot.vudfaro.ir:5051` | vless | 1177ms | igareck/vpn-configs-for-russia |
| `138.124.86.230:48115` | vless | 1199ms | 0xRadikal/Free-v2ray-Configs |
| `179.252.210.173:8444` | vless | 1364ms | whoahaow/rjsxrd |
| `5.42.99.64:8443` | vless | 1461ms | 0xRadikal/Free-v2ray-Configs |
| `104.160.44.254:443` | vless | 1604ms | 0xRadikal/Free-v2ray-Configs |
| `cz-prg.dontblockmepls.com:2063` | vless | 1644ms | 0xRadikal/Free-v2ray-Configs |
| `du-rov.secureservice.top:8443` | vless | 1705ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1815ms | ermaozi01/free_clash_vpn |
| `202.50.253.45:19999` | ss | 2135ms | ermaozi01/free_clash_vpn |
| `202.50.253.72:19999` | ss | 2372ms | ermaozi01/free_clash_vpn |
| `193.42.11.247:443` | vless | 2377ms | whoahaow/rjsxrd |
| `202.50.253.90:19999` | ss | 2394ms | F0rc3Run/F0rc3Run |
| `202.50.253.63:19999` | ss | 2560ms | ermaozi01/free_clash_vpn |
| `174.137.53.15:443` | vless | 2569ms | whoahaow/rjsxrd |
| `67.216.204.136:39811` | vless | 2747ms | whoahaow/rjsxrd |
| `85.155.246.16:2063` | vless | 2846ms | whoahaow/rjsxrd |
| `202.50.253.36:19999` | ss | 2956ms | ermaozi01/free_clash_vpn |
| `jp.sofast.live:52683` | vless | 4641ms | zhuhaiuk/free-nodes |

## 2026-11-04 22:35

- 预筛：TCP 连通 4243/4286 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：31.8 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2509 | 29 | 1.2% | 3 | 32 | 2445 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2508 | 71 | 2.8% | 1 | 5 | 2431 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2509 | 48 | 1.9% | 0 | 10 | 2451 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2507 | 56 | 2.2% | 0 | 12 | 2439 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1700 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 745 |
| v2ray | 配置被内核拒绝（参数不符） | 32 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 3 |
| xray | 连接超时 | 1560 |
| xray | TLS 握手失败（证书/协议不匹配） | 596 |
| xray | 网络层失败 | 269 |
| xray | 连接被重置 | 6 |
| xray | 配置被内核拒绝（参数不符） | 5 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1779 |
| clash | TLS 握手失败（证书/协议不匹配） | 385 |
| clash | 网络层失败 | 287 |
| clash | 配置被内核拒绝（参数不符） | 10 |
| singbox | 连接被重置 | 1868 |
| singbox | TLS 握手失败（证书/协议不匹配） | 571 |
| singbox | 配置被内核拒绝（参数不符） | 12 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 251 | 10 | 19 | `pool/pool_v2ray.txt` |
| xray | 630 | 42 | 29 | `pool/pool_xray.txt` |
| clash | 472 | 27 | 21 | `pool/pool_clash.yaml` |
| singbox | 419 | 33 | 23 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| crashgfw/free-airport-nodes | 9 | 8 | 89% | 2544ms | 77.0 |
| zhuhaiuk/free-nodes | 9 | 6 | 67% | 1536ms | 67.5 |
| F0rc3Run/F0rc3Run | 128 | 37 | 29% | 1684ms | 40.1 |
| 0xRadikal/Free-v2ray-Configs | 262 | 60 | 23% | 1704ms | 35.8 |
| Pawdroid/Free-servers | 23 | 2 | 9% | 3351ms | 16.0 |
| whoahaow/rjsxrd | 2147 | 66 | 3% | 1662ms | 22.2 |
| snakem982/proxypool | 105 | 3 | 3% | 2176ms | 18.9 |
| cbusifabcap/daily_free_vpn | 234 | 5 | 2% | 2420ms | 17.0 |
| SoliSpirit/v2ray-configs | 468 | 4 | 1% | 2033ms | 18.4 |
| kooker/FreeSubsCheck | 309 | 2 | 1% | 1654ms | 20.5 |
| NiREvil/vless | 3977 | 11 | 0% | 1417ms | 21.7 |
| peasoft/NoMoreWalls | 306 | 0 | 0% | -ms | 0.0 |
| ermaozi01/free_clash_vpn | 44 | 0 | 0% | -ms | 0.0 |
| igareck/vpn-configs-for-russia | 20 | 0 | 0% | -ms | 0.0 |
| PuddinCat/BestClash | 1730 | 0 | 0% | -ms | 0.0 |
| barry-far/V2ray-Config | 7 | 0 | 0% | -ms | 0.0 |
| Hidashimora/free-vpn-anti-rkn | 235 | 0 | 0% | -ms | 0.0 |
| nyeinkokoaung404/V2ray-Configs | 5 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 11 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 2 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（29 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `202.50.253.72:19999` | ss | 968ms | F0rc3Run/F0rc3Run |
| `202.50.253.81:19999` | ss | 969ms | F0rc3Run/F0rc3Run |
| `202.50.253.27:19999` | ss | 975ms | F0rc3Run/F0rc3Run |
| `202.50.253.18:19999` | ss | 999ms | F0rc3Run/F0rc3Run |
| `179.43.187.67:443` | vless | 1165ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.36:19999` | ss | 1308ms | F0rc3Run/F0rc3Run |
| `138.124.86.230:48115` | vless | 1526ms | whoahaow/rjsxrd |
| `89.169.47.96:443` | vless | 1541ms | 0xRadikal/Free-v2ray-Configs |
| `188.137.244.128:8444` | vless | 1612ms | whoahaow/rjsxrd |
| `46.17.46.27:18443` | ss | 1644ms | F0rc3Run/F0rc3Run |
| `v1us9.stablenode.cloud:24421` | trojan | 1679ms | crashgfw/free-airport-nodes |
| `5.57.38.177:443` | ss | 1733ms | SoliSpirit/v2ray-configs |
| `wwww.qarvian.ir:443` | vless | 1794ms | zhuhaiuk/free-nodes |
| `167.88.61.20:443` | trojan | 1887ms | 0xRadikal/Free-v2ray-Configs |
| `84.23.52.120:28452` | vless | 1905ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.90:19999` | ss | 1980ms | F0rc3Run/F0rc3Run |
| `202.50.253.45:19999` | ss | 2007ms | F0rc3Run/F0rc3Run |
| `renderer-bridge-2-129.mirra.now:443` | vless | 2017ms | 0xRadikal/Free-v2ray-Configs |
| `84.23.52.120:28449` | vless | 2055ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 2066ms | F0rc3Run/F0rc3Run |
| `146.75.59.186:443` | vless | 2097ms | snakem982/proxypool |
| `202.50.253.54:19999` | ss | 2187ms | F0rc3Run/F0rc3Run |
| `84.23.52.120:28448` | vless | 2381ms | 0xRadikal/Free-v2ray-Configs |
| `v1us9.stablenode.cloud:24413` | trojan | 2933ms | crashgfw/free-airport-nodes |
| `5.57.38.179:5005` | ss | 2983ms | SoliSpirit/v2ray-configs |
| `v1us9.stablenode.cloud:24422` | trojan | 3008ms | crashgfw/free-airport-nodes |
| `104.17.70.206:8443` | vless | 3025ms | 0xRadikal/Free-v2ray-Configs |
| `starlink-ft.251313.xyz:443` | hysteria2 | 3598ms | Pawdroid/Free-servers |
| `84.23.52.120:28453` | vless | 4458ms | 0xRadikal/Free-v2ray-Configs |

#### xray（71 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `179.255.139.212:41392` | vless | 668ms | whoahaow/rjsxrd |
| `154.12.47.231:8443` | vless | 819ms | whoahaow/rjsxrd |
| `167.88.61.20:443` | trojan | 846ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.21:8443` | vless | 887ms | whoahaow/rjsxrd |
| `195.189.98.197:443` | vless | 890ms | 0xRadikal/Free-v2ray-Configs |
| `209.33.160.122:39098` | vless | 904ms | whoahaow/rjsxrd |
| `5.104.74.69:8443` | vless | 909ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.27:8443` | vless | 910ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.70:8443` | vless | 911ms | NiREvil/vless |
| `edge.bookmai.com:443` | vless | 918ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.22:8443` | vless | 927ms | NiREvil/vless |
| `202.50.253.72:19999` | ss | 931ms | F0rc3Run/F0rc3Run |
| `202.50.253.36:19999` | ss | 942ms | F0rc3Run/F0rc3Run |
| `212.69.135.70:8443` | vless | 957ms | 0xRadikal/Free-v2ray-Configs |
| `94.183.152.153:443` | vless | 960ms | NiREvil/vless |
| `212.69.135.27:8443` | vless | 967ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.5:8443` | vless | 973ms | NiREvil/vless |
| `202.50.253.54:19999` | ss | 989ms | F0rc3Run/F0rc3Run |
| `212.69.135.69:8443` | vless | 992ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.30:8443` | vless | 998ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.29:8443` | vless | 999ms | whoahaow/rjsxrd |
| `5.104.74.25:8443` | vless | 1000ms | whoahaow/rjsxrd |
| `104.36.69.105:443` | vless | 1002ms | whoahaow/rjsxrd |
| `104.225.239.235:443` | vless | 1013ms | whoahaow/rjsxrd |
| `proxymite.waldron.ir:48146` | vless | 1024ms | 0xRadikal/Free-v2ray-Configs |
| `195.133.39.202:8443` | vless | 1074ms | whoahaow/rjsxrd |
| `212.69.135.26:8443` | vless | 1114ms | 0xRadikal/Free-v2ray-Configs |
| `78.17.93.30:443` | vless | 1122ms | 0xRadikal/Free-v2ray-Configs |
| `9.247.23.209:443` | vless | 1165ms | 0xRadikal/Free-v2ray-Configs |
| `100.55.27.211:10413` | vless | 1177ms | whoahaow/rjsxrd |
| `ca1.fox-lisa.ru:443` | vless | 1197ms | 0xRadikal/Free-v2ray-Configs |
| `snow.betust.net:443` | vless | 1215ms | 0xRadikal/Free-v2ray-Configs |
| `43.163.112.174:443` | vless | 1234ms | zhuhaiuk/free-nodes |
| `179.43.187.67:443` | vless | 1235ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1259ms | F0rc3Run/F0rc3Run |
| `5.104.74.26:8443` | vless | 1268ms | NiREvil/vless |
| `212.69.135.71:8443` | vless | 1288ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.45:19999` | ss | 1369ms | F0rc3Run/F0rc3Run |
| `138.124.86.230:48115` | vless | 1417ms | whoahaow/rjsxrd |
| `147.45.161.4:443` | vless | 1485ms | kooker/FreeSubsCheck |
| … | 共 71 个 | | |

#### clash（48 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `103.204.174.80:443` | vless | 394ms | whoahaow/rjsxrd |
| `154.12.47.231:8443` | vless | 724ms | whoahaow/rjsxrd |
| `104.18.1.1:2087` | vless | 824ms | cbusifabcap/daily_free_vpn |
| `167.88.61.20:443` | trojan | 874ms | 0xRadikal/Free-v2ray-Configs |
| `104.225.239.235:443` | vless | 915ms | whoahaow/rjsxrd |
| `193.23.218.107:443` | vless | 927ms | whoahaow/rjsxrd |
| `104.36.69.105:443` | vless | 949ms | whoahaow/rjsxrd |
| `202.50.253.72:19999` | ss | 990ms | F0rc3Run/F0rc3Run |
| `202.50.253.18:19999` | ss | 1001ms | F0rc3Run/F0rc3Run |
| `195.133.39.202:8443` | vless | 1024ms | whoahaow/rjsxrd |
| `100.55.27.211:10413` | vless | 1050ms | whoahaow/rjsxrd |
| `209.33.160.122:39098` | vless | 1069ms | whoahaow/rjsxrd |
| `202.50.253.27:19999` | ss | 1081ms | F0rc3Run/F0rc3Run |
| `104.243.16.178:443` | vless | 1089ms | whoahaow/rjsxrd |
| `31.76.94.21:443` | vless | 1203ms | whoahaow/rjsxrd |
| `202.50.253.90:19999` | ss | 1298ms | F0rc3Run/F0rc3Run |
| `43.163.112.174:443` | vless | 1311ms | zhuhaiuk/free-nodes |
| `du-rov.secureservice.top:8443` | vless | 1398ms | 0xRadikal/Free-v2ray-Configs |
| `71b840t.de7.h1clayd.click:443` | vless | 1426ms | whoahaow/rjsxrd |
| `46.17.46.27:18443` | ss | 1483ms | F0rc3Run/F0rc3Run |
| `89.169.47.96:443` | vless | 1518ms | 0xRadikal/Free-v2ray-Configs |
| `edge.bookmai.com:443` | vless | 1562ms | 0xRadikal/Free-v2ray-Configs |
| `87.232.88.27:443` | vless | 1594ms | 0xRadikal/Free-v2ray-Configs |
| `84.23.52.120:28449` | vless | 1601ms | 0xRadikal/Free-v2ray-Configs |
| `138.124.86.230:48115` | vless | 1607ms | whoahaow/rjsxrd |
| `202.50.253.81:19999` | ss | 1627ms | F0rc3Run/F0rc3Run |
| `95.85.251.41:8444` | vless | 1630ms | whoahaow/rjsxrd |
| `wwww.qarvian.ir:443` | vless | 1731ms | zhuhaiuk/free-nodes |
| `147.45.161.4:443` | vless | 1823ms | kooker/FreeSubsCheck |
| `179.255.139.212:41392` | vless | 2008ms | whoahaow/rjsxrd |
| `202.50.253.45:19999` | ss | 2024ms | F0rc3Run/F0rc3Run |
| `146.75.59.186:443` | vless | 2075ms | snakem982/proxypool |
| `84.23.52.120:28452` | vless | 2094ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 2184ms | F0rc3Run/F0rc3Run |
| `v1us9.stablenode.cloud:24413` | trojan | 2211ms | crashgfw/free-airport-nodes |
| `104.17.70.206:8443` | vless | 2247ms | 0xRadikal/Free-v2ray-Configs |
| `201.51.4.89:443` | vless | 2298ms | whoahaow/rjsxrd |
| `84.23.52.120:28448` | vless | 2385ms | 0xRadikal/Free-v2ray-Configs |
| `v1us9.stablenode.cloud:24422` | trojan | 2577ms | crashgfw/free-airport-nodes |
| `188.137.244.128:8444` | vless | 2671ms | whoahaow/rjsxrd |
| … | 共 48 个 | | |

#### singbox（56 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `103.204.174.80:443` | vless | 558ms | whoahaow/rjsxrd |
| `179.255.139.212:41392` | vless | 767ms | whoahaow/rjsxrd |
| `167.88.61.20:443` | trojan | 810ms | 0xRadikal/Free-v2ray-Configs |
| `104.243.16.178:443` | vless | 928ms | whoahaow/rjsxrd |
| `104.36.69.105:443` | vless | 943ms | whoahaow/rjsxrd |
| `154.12.47.231:8443` | vless | 965ms | whoahaow/rjsxrd |
| `edge.bookmai.com:443` | vless | 1022ms | 0xRadikal/Free-v2ray-Configs |
| `100.55.27.211:10413` | vless | 1060ms | whoahaow/rjsxrd |
| `209.33.160.122:39098` | vless | 1088ms | whoahaow/rjsxrd |
| `193.23.218.107:443` | vless | 1153ms | whoahaow/rjsxrd |
| `104.225.239.235:443` | vless | 1191ms | whoahaow/rjsxrd |
| `9.247.23.209:443` | vless | 1194ms | 0xRadikal/Free-v2ray-Configs |
| `45.76.172.197:443` | vless | 1206ms | NiREvil/vless |
| `144.202.126.147:443` | vless | 1213ms | NiREvil/vless |
| `138.124.86.230:48115` | vless | 1241ms | whoahaow/rjsxrd |
| `179.43.187.67:443` | vless | 1251ms | 0xRadikal/Free-v2ray-Configs |
| `31.77.236.114:443` | vless | 1306ms | whoahaow/rjsxrd |
| `172.233.129.172:443` | vless | 1317ms | NiREvil/vless |
| `202.50.253.27:19999` | ss | 1324ms | F0rc3Run/F0rc3Run |
| `195.133.39.202:8443` | vless | 1335ms | whoahaow/rjsxrd |
| `202.50.253.45:19999` | ss | 1378ms | F0rc3Run/F0rc3Run |
| `87.232.88.27:443` | vless | 1395ms | 0xRadikal/Free-v2ray-Configs |
| `43.163.112.174:443` | vless | 1421ms | zhuhaiuk/free-nodes |
| `5.42.99.64:8443` | vless | 1462ms | 0xRadikal/Free-v2ray-Configs |
| `du-rov.secureservice.top:8443` | vless | 1499ms | 0xRadikal/Free-v2ray-Configs |
| `89.169.47.96:443` | vless | 1549ms | 0xRadikal/Free-v2ray-Configs |
| `35.212.211.133:443` | vless | 1566ms | whoahaow/rjsxrd |
| `202.50.253.36:19999` | ss | 1568ms | F0rc3Run/F0rc3Run |
| `v1us9.stablenode.cloud:24421` | trojan | 1635ms | crashgfw/free-airport-nodes |
| `wwww.qarvian.ir:443` | vless | 1724ms | zhuhaiuk/free-nodes |
| `202.50.253.54:19999` | ss | 1734ms | F0rc3Run/F0rc3Run |
| `202.50.253.63:19999` | ss | 1735ms | F0rc3Run/F0rc3Run |
| `v1us9.stablenode.cloud:24413` | trojan | 1762ms | crashgfw/free-airport-nodes |
| `renderer-bridge-2-129.mirra.now:443` | vless | 1769ms | 0xRadikal/Free-v2ray-Configs |
| `146.75.57.111:443` | vless | 1894ms | cbusifabcap/daily_free_vpn |
| `202.50.253.99:19999` | ss | 1982ms | F0rc3Run/F0rc3Run |
| `46.17.46.27:18443` | ss | 1993ms | F0rc3Run/F0rc3Run |
| `84.23.52.120:28449` | vless | 2067ms | 0xRadikal/Free-v2ray-Configs |
| `84.23.52.120:28448` | vless | 2112ms | 0xRadikal/Free-v2ray-Configs |
| `146.75.59.186:443` | vless | 2355ms | snakem982/proxypool |
| … | 共 56 个 | | |

## 2026-11-03 22:45

- 预筛：TCP 连通 4949/4991 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：31.9 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2507 | 30 | 1.2% | 3 | 26 | 2448 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2509 | 74 | 3.0% | 1 | 3 | 2431 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2507 | 51 | 2.0% | 0 | 12 | 2444 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2506 | 46 | 1.8% | 0 | 5 | 2455 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1425 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 1022 |
| v2ray | 配置被内核拒绝（参数不符） | 26 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 3 |
| v2ray | 连接被重置 | 1 |
| xray | 连接超时 | 1555 |
| xray | TLS 握手失败（证书/协议不匹配） | 558 |
| xray | 网络层失败 | 314 |
| xray | 连接被重置 | 4 |
| xray | 配置被内核拒绝（参数不符） | 3 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1702 |
| clash | TLS 握手失败（证书/协议不匹配） | 459 |
| clash | 网络层失败 | 283 |
| clash | 配置被内核拒绝（参数不符） | 12 |
| singbox | 连接被重置 | 1825 |
| singbox | TLS 握手失败（证书/协议不匹配） | 628 |
| singbox | 配置被内核拒绝（参数不符） | 5 |
| singbox | 认证失败（口令/UUID 不符） | 1 |
| singbox | 连接被拒绝 | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 241 | 16 | 14 | `pool/pool_v2ray.txt` |
| xray | 588 | 47 | 27 | `pool/pool_xray.txt` |
| clash | 445 | 34 | 17 | `pool/pool_clash.yaml` |
| singbox | 386 | 33 | 13 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 61 | 34 | 56% | 1732ms | 58.6 |
| sinavm/SVM | 4 | 2 | 50% | 2776ms | 48.3 |
| hello-world-1989/cn-news | 6 | 2 | 33% | 1068ms | 46.9 |
| xyfqzy/free-nodes | 4 | 1 | 25% | 1144ms | 40.6 |
| 0xRadikal/Free-v2ray-Configs | 275 | 67 | 24% | 1825ms | 36.1 |
| F0rc3Run/F0rc3Run | 72 | 6 | 8% | 2149ms | 22.9 |
| igareck/vpn-configs-for-russia | 92 | 6 | 7% | 2115ms | 21.9 |
| cbusifabcap/daily_free_vpn | 347 | 14 | 4% | 1684ms | 22.7 |
| whoahaow/rjsxrd | 2239 | 62 | 3% | 1863ms | 20.8 |
| NiREvil/vless | 3035 | 7 | 0% | 2453ms | 15.4 |
| peasoft/NoMoreWalls | 254 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 958 | 0 | 0% | -ms | 0.0 |
| Pawdroid/Free-servers | 18 | 0 | 0% | -ms | 0.0 |
| snakem982/proxypool | 143 | 0 | 0% | -ms | 0.0 |
| kooker/FreeSubsCheck | 253 | 0 | 0% | -ms | 0.0 |
| barry-far/V2ray-Config | 177 | 0 | 0% | -ms | 0.0 |
| PuddinCat/BestClash | 828 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 108 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 1145 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 10 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（30 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `193.163.19.232:443` | trojan | 864ms | cbusifabcap/daily_free_vpn |
| `xunlinknode.csdjhajkshdjkas.com:40006` | ss | 874ms | F0rc3Run/F0rc3Run |
| `179.253.225.34:443` | trojan | 954ms | cbusifabcap/daily_free_vpn |
| `202.50.253.45:19999` | ss | 1073ms | ermaozi01/free_clash_vpn |
| `202.50.253.18:19999` | ss | 1160ms | ermaozi01/free_clash_vpn |
| `202.50.253.90:19999` | ss | 1215ms | ermaozi01/free_clash_vpn |
| `179.43.187.67:443` | vless | 1248ms | 0xRadikal/Free-v2ray-Configs |
| `95.142.32.42:8444` | vless | 1315ms | whoahaow/rjsxrd |
| `www.visa.com.sg:8443` | vless | 1350ms | NiREvil/vless |
| `193.188.21.253:14430` | vless | 1354ms | 0xRadikal/Free-v2ray-Configs |
| `84.23.52.120:28453` | vless | 1647ms | 0xRadikal/Free-v2ray-Configs |
| `153.76.161.159:443` | trojan | 1675ms | whoahaow/rjsxrd |
| `146.103.118.189:443` | vless | 1775ms | whoahaow/rjsxrd |
| `146.75.57.238:443` | vless | 1873ms | cbusifabcap/daily_free_vpn |
| `202.50.253.99:19999` | ss | 1926ms | ermaozi01/free_clash_vpn |
| `141.193.213.21:8443` | vless | 2003ms | igareck/vpn-configs-for-russia |
| `202.50.253.72:19999` | ss | 2197ms | ermaozi01/free_clash_vpn |
| `202.50.253.81:19999` | ss | 2300ms | ermaozi01/free_clash_vpn |
| `172.66.0.1:443` | vmess | 2318ms | NiREvil/vless |
| `202.50.253.54:19999` | ss | 2533ms | ermaozi01/free_clash_vpn |
| `104.17.70.206:8443` | vless | 2533ms | 0xRadikal/Free-v2ray-Configs |
| `84.23.52.120:28449` | vless | 2712ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 2750ms | ermaozi01/free_clash_vpn |
| `176.108.243.235:9570` | vless | 2958ms | NiREvil/vless |
| `202.50.253.36:19999` | ss | 2980ms | ermaozi01/free_clash_vpn |
| `84.23.52.120:28448` | vless | 3032ms | 0xRadikal/Free-v2ray-Configs |
| `95.182.96.13:57788` | vmess | 3112ms | NiREvil/vless |
| `84.23.52.120:28447` | vless | 3151ms | sinavm/SVM |
| `45.132.176.239:9552` | vless | 3207ms | NiREvil/vless |
| `sgtht.wawojk.dpdns.org:443` | vless | 3249ms | cbusifabcap/daily_free_vpn |

#### xray（74 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `212.69.135.71:8443` | vless | 866ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.30:8443` | vless | 871ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.26:8443` | vless | 913ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.5:8443` | vless | 934ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 939ms | ermaozi01/free_clash_vpn |
| `195.189.98.197:443` | vless | 940ms | whoahaow/rjsxrd |
| `202.50.253.63:19999` | ss | 946ms | ermaozi01/free_clash_vpn |
| `3.35.166.197:443` | vless | 962ms | hello-world-1989/cn-news |
| `89.110.64.15:443` | vless | 985ms | whoahaow/rjsxrd |
| `94.183.152.153:443` | vless | 989ms | 0xRadikal/Free-v2ray-Configs |
| `9.247.23.209:443` | vless | 999ms | ermaozi01/free_clash_vpn |
| `212.69.135.70:8443` | vless | 1015ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1019ms | ermaozi01/free_clash_vpn |
| `212.69.135.27:8443` | vless | 1019ms | 0xRadikal/Free-v2ray-Configs |
| `212.69.135.30:8443` | vless | 1032ms | 0xRadikal/Free-v2ray-Configs |
| `5.104.74.71:8443` | vless | 1042ms | whoahaow/rjsxrd |
| `212.69.135.69:8443` | vless | 1067ms | 0xRadikal/Free-v2ray-Configs |
| `38.244.5.231:443` | vless | 1131ms | 0xRadikal/Free-v2ray-Configs |
| `5e094at.de27.h1clayd.click:443` | vless | 1145ms | whoahaow/rjsxrd |
| `176.108.243.235:25602` | vless | 1182ms | whoahaow/rjsxrd |
| `177.3.219.120:443` | vless | 1207ms | whoahaow/rjsxrd |
| `179.43.187.67:443` | vless | 1238ms | 0xRadikal/Free-v2ray-Configs |
| `edge.bookmai.com:443` | vless | 1300ms | ermaozi01/free_clash_vpn |
| `185.76.14.21:443` | vless | 1311ms | NiREvil/vless |
| `89.144.53.4:8445` | vless | 1333ms | 0xRadikal/Free-v2ray-Configs |
| `144.31.242.142:443` | vless | 1364ms | cbusifabcap/daily_free_vpn |
| `book.jarbook.net:443` | vless | 1418ms | 0xRadikal/Free-v2ray-Configs |
| `95.142.32.42:8444` | vless | 1430ms | whoahaow/rjsxrd |
| `185.76.241.52:9601` | vless | 1433ms | whoahaow/rjsxrd |
| `5.129.202.80:443` | vless | 1437ms | 0xRadikal/Free-v2ray-Configs |
| `finlandlanzarotte.live:443` | vless | 1449ms | 0xRadikal/Free-v2ray-Configs |
| `217.19.122.170:2096` | vless | 1453ms | 0xRadikal/Free-v2ray-Configs |
| `5.42.99.64:8443` | vless | 1458ms | 0xRadikal/Free-v2ray-Configs |
| `ie1.fox-lisa.ru:443` | vless | 1478ms | whoahaow/rjsxrd |
| `iproxyland.beshdash.ir:56261` | vless | 1482ms | 0xRadikal/Free-v2ray-Configs |
| `156.252.229.136:8443` | vless | 1486ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.18:19999` | ss | 1502ms | ermaozi01/free_clash_vpn |
| `bg1.fox-lisa.ru:443` | vless | 1533ms | whoahaow/rjsxrd |
| `176.108.243.235:25603` | vless | 1544ms | whoahaow/rjsxrd |
| `89.208.210.53:38963` | vless | 1619ms | whoahaow/rjsxrd |
| … | 共 74 个 | | |

#### clash（51 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.158.71.221:443` | trojan | 691ms | cbusifabcap/daily_free_vpn |
| `179.253.225.34:443` | trojan | 870ms | cbusifabcap/daily_free_vpn |
| `202.50.253.99:19999` | ss | 1000ms | ermaozi01/free_clash_vpn |
| `202.50.253.45:19999` | ss | 1001ms | ermaozi01/free_clash_vpn |
| `9.247.23.209:443` | vless | 1053ms | ermaozi01/free_clash_vpn |
| `202.50.253.63:19999` | ss | 1116ms | ermaozi01/free_clash_vpn |
| `103.102.229.235:443` | vless | 1125ms | whoahaow/rjsxrd |
| `202.50.253.72:19999` | ss | 1128ms | ermaozi01/free_clash_vpn |
| `104.18.1.1:2087` | vless | 1144ms | xyfqzy/free-nodes |
| `95.142.32.42:8444` | vless | 1161ms | whoahaow/rjsxrd |
| `3.35.166.197:443` | vless | 1174ms | hello-world-1989/cn-news |
| `146.103.118.189:443` | vless | 1228ms | whoahaow/rjsxrd |
| `78.17.39.129:443` | vless | 1278ms | whoahaow/rjsxrd |
| `edge.bookmai.com:443` | vless | 1306ms | ermaozi01/free_clash_vpn |
| `72.56.241.230:443` | vless | 1331ms | whoahaow/rjsxrd |
| `89.144.53.4:8445` | vless | 1382ms | 0xRadikal/Free-v2ray-Configs |
| `46.17.46.27:18443` | ss | 1409ms | F0rc3Run/F0rc3Run |
| `193.188.21.253:14430` | vless | 1412ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.54:19999` | ss | 1415ms | ermaozi01/free_clash_vpn |
| `91.195.254.172:443` | vless | 1454ms | whoahaow/rjsxrd |
| `199.189.251.65:443` | vless | 1487ms | whoahaow/rjsxrd |
| `5.129.202.80:443` | vless | 1490ms | 0xRadikal/Free-v2ray-Configs |
| `kz-3.movietop24.site:443` | vless | 1499ms | whoahaow/rjsxrd |
| `177.202.69.195:443` | vless | 1512ms | whoahaow/rjsxrd |
| `156.252.229.136:8443` | vless | 1516ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.245.17:443` | vless | 1546ms | 0xRadikal/Free-v2ray-Configs |
| `es3.h1cloud.net:25150` | vless | 1643ms | 0xRadikal/Free-v2ray-Configs |
| `iproxyland.beshdash.ir:56261` | vless | 1647ms | 0xRadikal/Free-v2ray-Configs |
| `5.42.99.64:8443` | vless | 1742ms | 0xRadikal/Free-v2ray-Configs |
| `cdn-rum-n9kardx-q74mle.keno.su:443` | vless | 1758ms | whoahaow/rjsxrd |
| `195.123.189.221:443` | vless | 1763ms | 0xRadikal/Free-v2ray-Configs |
| `191.217.217.71:443` | vless | 1860ms | whoahaow/rjsxrd |
| `du-rov.secureservice.top:8443` | vless | 1931ms | 0xRadikal/Free-v2ray-Configs |
| `104.17.70.206:8443` | vless | 2010ms | 0xRadikal/Free-v2ray-Configs |
| `vdsin.xvanta.online:443` | vless | 2124ms | whoahaow/rjsxrd |
| `213.176.19.216:443` | vless | 2232ms | whoahaow/rjsxrd |
| `84.23.52.120:28448` | vless | 2249ms | 0xRadikal/Free-v2ray-Configs |
| `141.193.213.21:8443` | vless | 2262ms | igareck/vpn-configs-for-russia |
| `ru-in-ind-4vp.fast-cdn24.com:443` | vless | 2370ms | whoahaow/rjsxrd |
| `alb-4vp.fast-cdn24.com:443` | vless | 2459ms | whoahaow/rjsxrd |
| … | 共 51 个 | | |

#### singbox（46 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `193.163.19.232:443` | trojan | 1055ms | cbusifabcap/daily_free_vpn |
| `185.255.115.58:443` | vless | 1075ms | whoahaow/rjsxrd |
| `195.123.189.214:443` | vless | 1214ms | cbusifabcap/daily_free_vpn |
| `202.50.253.54:19999` | ss | 1222ms | ermaozi01/free_clash_vpn |
| `103.102.229.235:443` | vless | 1231ms | whoahaow/rjsxrd |
| `95.142.32.42:8444` | vless | 1267ms | whoahaow/rjsxrd |
| `202.50.253.18:19999` | ss | 1269ms | ermaozi01/free_clash_vpn |
| `cdn-rum-n9kardx-q74mle.keno.su:443` | vless | 1305ms | whoahaow/rjsxrd |
| `72.56.241.230:443` | vless | 1341ms | whoahaow/rjsxrd |
| `146.75.57.238:443` | vless | 1355ms | cbusifabcap/daily_free_vpn |
| `156.252.229.136:8443` | vless | 1522ms | 0xRadikal/Free-v2ray-Configs |
| `5.42.99.64:8443` | vless | 1542ms | 0xRadikal/Free-v2ray-Configs |
| `191.217.217.71:443` | vless | 1592ms | whoahaow/rjsxrd |
| `177.202.69.195:443` | vless | 1596ms | whoahaow/rjsxrd |
| `199.189.251.65:443` | vless | 1600ms | whoahaow/rjsxrd |
| `83.147.15.84:8443` | trojan | 1609ms | cbusifabcap/daily_free_vpn |
| `202.50.253.90:19999` | ss | 1610ms | ermaozi01/free_clash_vpn |
| `193.188.21.253:14430` | vless | 1619ms | 0xRadikal/Free-v2ray-Configs |
| `qtir1.dnetsolutions.ru:443` | vless | 1630ms | 0xRadikal/Free-v2ray-Configs |
| `109.71.247.200:443` | vless | 1634ms | whoahaow/rjsxrd |
| `141.193.213.21:2083` | vless | 1814ms | igareck/vpn-configs-for-russia |
| `84.23.52.120:28449` | vless | 1816ms | 0xRadikal/Free-v2ray-Configs |
| `news.zoom.us:2083` | vless | 1858ms | igareck/vpn-configs-for-russia |
| `iproxyland.beshdash.ir:58545` | vless | 1863ms | 0xRadikal/Free-v2ray-Configs |
| `89.144.53.4:8445` | vless | 1969ms | 0xRadikal/Free-v2ray-Configs |
| `5.129.202.80:443` | vless | 2020ms | 0xRadikal/Free-v2ray-Configs |
| `201.51.4.89:443` | vless | 2045ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 2077ms | ermaozi01/free_clash_vpn |
| `104.17.70.206:8443` | vless | 2154ms | 0xRadikal/Free-v2ray-Configs |
| `141.193.213.21:8443` | vless | 2223ms | igareck/vpn-configs-for-russia |
| `213.176.19.216:443` | vless | 2271ms | whoahaow/rjsxrd |
| `84.23.52.120:28447` | vless | 2400ms | sinavm/SVM |
| `du-rov.secureservice.top:8443` | vless | 2442ms | 0xRadikal/Free-v2ray-Configs |
| `46.17.46.27:18443` | ss | 2511ms | F0rc3Run/F0rc3Run |
| `147.45.161.4:443` | vless | 2602ms | whoahaow/rjsxrd |
| `84.23.52.120:28448` | vless | 2620ms | 0xRadikal/Free-v2ray-Configs |
| `130.49.189.36:443` | vless | 2655ms | whoahaow/rjsxrd |
| `vdsin.xvanta.online:443` | vless | 2751ms | whoahaow/rjsxrd |
| `193.188.21.253:10444` | vless | 2792ms | 0xRadikal/Free-v2ray-Configs |
| `5e094at.de27.h1clayd.click:443` | vless | 2891ms | whoahaow/rjsxrd |
| … | 共 46 个 | | |

## 2026-11-02 22:47

- 预筛：TCP 连通 4995/5051 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：32.6 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2507 | 26 | 1.1% | 6 | 28 | 2447 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2509 | 53 | 2.1% | 1 | 0 | 2455 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2508 | 47 | 1.9% | 0 | 26 | 2435 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2507 | 50 | 2.0% | 0 | 17 | 2440 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1438 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 1003 |
| v2ray | 配置被内核拒绝（参数不符） | 28 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 6 |
| v2ray | 连接被重置 | 4 |
| v2ray | 网络层失败 | 2 |
| xray | 连接超时 | 1422 |
| xray | TLS 握手失败（证书/协议不匹配） | 523 |
| xray | 网络层失败 | 498 |
| xray | 连接被重置 | 12 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1579 |
| clash | 网络层失败 | 437 |
| clash | TLS 握手失败（证书/协议不匹配） | 417 |
| clash | 配置被内核拒绝（参数不符） | 26 |
| clash | 连接被重置 | 2 |
| singbox | 连接被重置 | 1791 |
| singbox | TLS 握手失败（证书/协议不匹配） | 640 |
| singbox | 配置被内核拒绝（参数不符） | 17 |
| singbox | 内核启动失败或超时 | 7 |
| singbox | 认证失败（口令/UUID 不符） | 2 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 225 | 11 | 15 | `pool/pool_v2ray.txt` |
| xray | 541 | 21 | 32 | `pool/pool_xray.txt` |
| clash | 411 | 22 | 25 | `pool/pool_clash.yaml` |
| singbox | 353 | 24 | 26 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 12 | 10 | 83% | 1509ms | 79.3 |
| hello-world-1989/cn-news | 10 | 6 | 60% | 1253ms | 64.5 |
| F0rc3Run/F0rc3Run | 80 | 33 | 41% | 1558ms | 49.5 |
| Pawdroid/Free-servers | 22 | 5 | 23% | 2296ms | 32.1 |
| 0xRadikal/Free-v2ray-Configs | 263 | 56 | 21% | 1380ms | 36.6 |
| snakem982/proxypool | 61 | 9 | 15% | 1933ms | 28.7 |
| sinavm/SVM | 16 | 1 | 6% | 3078ms | 15.9 |
| whoahaow/rjsxrd | 1963 | 42 | 2% | 1906ms | 20.1 |
| igareck/vpn-configs-for-russia | 79 | 1 | 1% | 2143ms | 18.0 |
| cbusifabcap/daily_free_vpn | 447 | 4 | 1% | 1960ms | 18.9 |
| peasoft/NoMoreWalls | 261 | 2 | 1% | 959ms | 24.8 |
| kooker/FreeSubsCheck | 397 | 3 | 1% | 2273ms | 16.9 |
| barry-far/V2ray-Config | 240 | 1 | 0% | 1174ms | 23.2 |
| NiREvil/vless | 3282 | 3 | 0% | 1128ms | 23.3 |
| sakha1370/OpenRay | 591 | 0 | 0% | -ms | 0.0 |
| dongchengjie/airport | 99 | 0 | 0% | -ms | 0.0 |
| MatinGhanbari/v2ray-configs | 617 | 0 | 0% | -ms | 0.0 |
| ShatakVPN/ConfigForge-V2Ray | 29 | 0 | 0% | -ms | 0.0 |
| SoliSpirit/v2ray-configs | 132 | 0 | 0% | -ms | 0.0 |
| Delta-Kronecker/V2ray-Config | 1416 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 14 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（26 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `152.175.6.229:31884` | vless | 425ms | peasoft/NoMoreWalls |
| `34.222.228.125:80` | vless | 668ms | 0xRadikal/Free-v2ray-Configs |
| `32.199.151.91:80` | vless | 722ms | 0xRadikal/Free-v2ray-Configs |
| `167.88.61.52:443` | trojan | 799ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 965ms | F0rc3Run/F0rc3Run |
| `202.50.253.36:19999` | ss | 971ms | F0rc3Run/F0rc3Run |
| `202.50.253.54:19999` | ss | 1001ms | ermaozi01/free_clash_vpn |
| `56.10.10.106:8443` | ss | 1137ms | hello-world-1989/cn-news |
| `179.43.187.67:443` | vless | 1174ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.18:19999` | ss | 1283ms | F0rc3Run/F0rc3Run |
| `46.17.46.27:18443` | ss | 1327ms | F0rc3Run/F0rc3Run |
| `195.137.226.133:2083` | vless | 1413ms | whoahaow/rjsxrd |
| `202.50.253.90:19999` | ss | 1489ms | F0rc3Run/F0rc3Run |
| `202.50.253.63:19999` | ss | 1489ms | F0rc3Run/F0rc3Run |
| `202.50.253.45:19999` | ss | 1752ms | F0rc3Run/F0rc3Run |
| `199.232.78.160:443` | vless | 1982ms | snakem982/proxypool |
| `200.165.231.209:443` | vless | 2047ms | whoahaow/rjsxrd |
| `fin1.ilysho1.ir:80` | vless | 2143ms | igareck/vpn-configs-for-russia |
| `104.17.70.206:8443` | vless | 2160ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 2263ms | ermaozi01/free_clash_vpn |
| `202.50.253.72:19999` | ss | 2359ms | F0rc3Run/F0rc3Run |
| `xunlinknode.csdjhajkshdjkas.com:40006` | ss | 2488ms | F0rc3Run/F0rc3Run |
| `202.50.253.81:19999` | ss | 2530ms | ermaozi01/free_clash_vpn |
| `172.66.0.162:443` | vless | 3257ms | cbusifabcap/daily_free_vpn |
| `renderer-bridge-2-129.mirra.now:443` | vless | 3575ms | whoahaow/rjsxrd |
| `217.60.73.56:443` | hysteria2 | 3988ms | Pawdroid/Free-servers |

#### xray（53 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `hk010.zestapp778.com:31884` | vless | 604ms | kooker/FreeSubsCheck |
| `212.69.135.70:8443` | vless | 879ms | whoahaow/rjsxrd |
| `5.104.74.71:8443` | vless | 928ms | whoahaow/rjsxrd |
| `202.50.253.27:19999` | ss | 932ms | F0rc3Run/F0rc3Run |
| `lectures.blog-forme.ru:443` | vless | 938ms | 0xRadikal/Free-v2ray-Configs |
| `157.90.165.181:11762` | vless | 949ms | 0xRadikal/Free-v2ray-Configs |
| `2.26.6.244:443` | vless | 966ms | NiREvil/vless |
| `202.50.253.81:19999` | ss | 970ms | ermaozi01/free_clash_vpn |
| `5.104.74.70:8443` | vless | 981ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 1016ms | ermaozi01/free_clash_vpn |
| `177.177.215.45:444` | vless | 1019ms | whoahaow/rjsxrd |
| `202.50.253.90:19999` | ss | 1049ms | F0rc3Run/F0rc3Run |
| `202.50.253.36:19999` | ss | 1059ms | F0rc3Run/F0rc3Run |
| `212.69.135.69:8443` | vless | 1072ms | whoahaow/rjsxrd |
| `212.34.128.120:443` | vless | 1113ms | NiREvil/vless |
| `875f9760-be1a-4dfe-8c2b-3f080b5ab158.node1.runet.network:20065` | vless | 1115ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.180.142:443` | vless | 1131ms | 0xRadikal/Free-v2ray-Configs |
| `direct-nl.bachidze.com:443` | vless | 1154ms | whoahaow/rjsxrd |
| `5.104.74.69:8443` | vless | 1156ms | whoahaow/rjsxrd |
| `56.10.10.106:8443` | ss | 1191ms | hello-world-1989/cn-news |
| `uso.zqpm.ir:8443` | vless | 1217ms | 0xRadikal/Free-v2ray-Configs |
| `de15.h1cloud.net:25362` | vless | 1248ms | Pawdroid/Free-servers |
| `202.50.253.45:19999` | ss | 1260ms | F0rc3Run/F0rc3Run |
| `185.76.14.21:443` | vless | 1305ms | NiREvil/vless |
| `13.143.182.104:443` | vless | 1349ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.182.103:443` | vless | 1378ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.108.45:443` | vless | 1400ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 1410ms | F0rc3Run/F0rc3Run |
| `79.182.39.236:25362` | vless | 1442ms | whoahaow/rjsxrd |
| `179.253.82.19:4443` | vless | 1443ms | cbusifabcap/daily_free_vpn |
| `195.137.226.133:2083` | vless | 1474ms | whoahaow/rjsxrd |
| `46.17.46.27:18443` | ss | 1479ms | F0rc3Run/F0rc3Run |
| `13.143.165.126:443` | vless | 1521ms | whoahaow/rjsxrd |
| `5.129.202.80:443` | vless | 1612ms | whoahaow/rjsxrd |
| `202.50.253.18:19999` | ss | 1636ms | F0rc3Run/F0rc3Run |
| `202.50.253.63:19999` | ss | 1703ms | F0rc3Run/F0rc3Run |
| `du-rov.secureservice.top:8443` | vless | 1705ms | whoahaow/rjsxrd |
| `163.245.41.49:2096` | vless | 1764ms | whoahaow/rjsxrd |
| `176.100.37.154:443` | vless | 1910ms | whoahaow/rjsxrd |
| `yoy-api.bachidze.com:443` | vless | 1929ms | whoahaow/rjsxrd |
| … | 共 53 个 | | |

#### clash（47 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `xunlinknode.csdjhajkshdjkas.com:40006` | ss | 583ms | F0rc3Run/F0rc3Run |
| `34.222.228.125:80` | vless | 716ms | 0xRadikal/Free-v2ray-Configs |
| `56.10.10.106:8443` | ss | 792ms | hello-world-1989/cn-news |
| `167.88.61.52:443` | trojan | 810ms | 0xRadikal/Free-v2ray-Configs |
| `32.199.151.91:80` | vless | 851ms | 0xRadikal/Free-v2ray-Configs |
| `177.177.215.45:444` | vless | 940ms | whoahaow/rjsxrd |
| `157.90.165.181:11762` | vless | 983ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.132:443` | vless | 989ms | 0xRadikal/Free-v2ray-Configs |
| `9.247.23.209:443` | vless | 999ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.90:19999` | ss | 1091ms | F0rc3Run/F0rc3Run |
| `202.50.253.45:19999` | ss | 1121ms | F0rc3Run/F0rc3Run |
| `edge.bookmai.com:443` | vless | 1139ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.120:443` | vless | 1155ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.99:19999` | ss | 1158ms | ermaozi01/free_clash_vpn |
| `202.50.253.54:19999` | ss | 1168ms | ermaozi01/free_clash_vpn |
| `132.243.207.154:443` | vless | 1169ms | 0xRadikal/Free-v2ray-Configs |
| `109.104.153.43:33336` | ssr | 1174ms | barry-far/V2ray-Config |
| `202.50.253.18:19999` | ss | 1175ms | F0rc3Run/F0rc3Run |
| `163.245.42.157:443` | vless | 1183ms | 0xRadikal/Free-v2ray-Configs |
| `de15.h1cloud.net:25362` | vless | 1189ms | Pawdroid/Free-servers |
| `179.43.187.67:443` | vless | 1195ms | 0xRadikal/Free-v2ray-Configs |
| `146.75.57.238:443` | vless | 1214ms | snakem982/proxypool |
| `179.254.92.134:443` | vless | 1250ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.72:19999` | ss | 1309ms | F0rc3Run/F0rc3Run |
| `5.42.99.64:8443` | vless | 1326ms | whoahaow/rjsxrd |
| `13.143.180.142:443` | vless | 1349ms | 0xRadikal/Free-v2ray-Configs |
| `72.56.52.248:443` | vless | 1352ms | snakem982/proxypool |
| `179.253.82.19:4443` | vless | 1376ms | cbusifabcap/daily_free_vpn |
| `46.17.46.27:18443` | ss | 1394ms | F0rc3Run/F0rc3Run |
| `13.143.182.104:443` | vless | 1396ms | 0xRadikal/Free-v2ray-Configs |
| `72.56.241.230:443` | vless | 1403ms | whoahaow/rjsxrd |
| `13.143.182.103:443` | vless | 1436ms | 0xRadikal/Free-v2ray-Configs |
| `179.254.92.190:443` | vless | 1439ms | 0xRadikal/Free-v2ray-Configs |
| `56.10.10.106:443` | vless | 1460ms | hello-world-1989/cn-news |
| `147.45.108.45:443` | vless | 1544ms | 0xRadikal/Free-v2ray-Configs |
| `199.232.78.160:443` | vless | 1607ms | snakem982/proxypool |
| `du-rov.secureservice.top:8443` | vless | 1666ms | whoahaow/rjsxrd |
| `875f9760-be1a-4dfe-8c2b-3f080b5ab158.node1.runet.network:20065` | vless | 1761ms | 0xRadikal/Free-v2ray-Configs |
| `5.253.28.240:2443` | vless | 1769ms | 0xRadikal/Free-v2ray-Configs |
| `hydra.yokkastars.com:2443` | vless | 1805ms | 0xRadikal/Free-v2ray-Configs |
| … | 共 47 个 | | |

#### singbox（50 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `hk010.zestapp778.com:31884` | vless | 607ms | kooker/FreeSubsCheck |
| `34.222.228.125:80` | vless | 753ms | 0xRadikal/Free-v2ray-Configs |
| `32.199.151.91:80` | vless | 815ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.27:19999` | ss | 995ms | F0rc3Run/F0rc3Run |
| `9.247.23.209:443` | vless | 1054ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.132:443` | vless | 1114ms | 0xRadikal/Free-v2ray-Configs |
| `56.10.10.106:8443` | ss | 1154ms | hello-world-1989/cn-news |
| `202.50.253.18:19999` | ss | 1165ms | F0rc3Run/F0rc3Run |
| `202.50.253.81:19999` | ss | 1181ms | ermaozi01/free_clash_vpn |
| `875f9760-be1a-4dfe-8c2b-3f080b5ab158.node1.runet.network:20065` | vless | 1195ms | 0xRadikal/Free-v2ray-Configs |
| `132.243.207.154:443` | vless | 1216ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.120:443` | vless | 1219ms | 0xRadikal/Free-v2ray-Configs |
| `179.43.187.67:443` | vless | 1263ms | 0xRadikal/Free-v2ray-Configs |
| `167.88.61.52:443` | trojan | 1271ms | 0xRadikal/Free-v2ray-Configs |
| `163.245.42.157:443` | vless | 1283ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.182.104:443` | vless | 1287ms | 0xRadikal/Free-v2ray-Configs |
| `edge.bookmai.com:443` | vless | 1311ms | 0xRadikal/Free-v2ray-Configs |
| `202.50.253.63:19999` | ss | 1341ms | F0rc3Run/F0rc3Run |
| `147.45.108.45:443` | vless | 1359ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.182.103:443` | vless | 1359ms | 0xRadikal/Free-v2ray-Configs |
| `46.17.46.27:18443` | ss | 1402ms | F0rc3Run/F0rc3Run |
| `200.169.184.168:443` | vless | 1478ms | 0xRadikal/Free-v2ray-Configs |
| `152.175.6.229:31884` | vless | 1493ms | peasoft/NoMoreWalls |
| `201.51.5.181:443` | vless | 1494ms | snakem982/proxypool |
| `202.50.253.54:19999` | ss | 1503ms | ermaozi01/free_clash_vpn |
| `5.42.99.64:8443` | vless | 1580ms | whoahaow/rjsxrd |
| `200.165.231.209:443` | vless | 1595ms | whoahaow/rjsxrd |
| `199.232.78.160:443` | vless | 1683ms | snakem982/proxypool |
| `202.50.253.36:19999` | ss | 1687ms | F0rc3Run/F0rc3Run |
| `202.50.253.72:19999` | ss | 1718ms | F0rc3Run/F0rc3Run |
| `146.75.59.186:443` | vless | 1764ms | cbusifabcap/daily_free_vpn |
| `du-rov.secureservice.top:8443` | vless | 1769ms | whoahaow/rjsxrd |
| `56.10.10.106:443` | vless | 1782ms | hello-world-1989/cn-news |
| `app-mi-26.spbstudentlife.com:443` | vless | 1801ms | 0xRadikal/Free-v2ray-Configs |
| `13.143.180.142:443` | vless | 1849ms | 0xRadikal/Free-v2ray-Configs |
| `147.45.245.17:443` | vless | 1893ms | whoahaow/rjsxrd |
| `72.56.241.230:443` | vless | 1936ms | whoahaow/rjsxrd |
| `79.182.70.56:25362` | vless | 2117ms | whoahaow/rjsxrd |
| `179.254.92.134:443` | vless | 2181ms | 0xRadikal/Free-v2ray-Configs |
| `177.177.215.45:444` | vless | 2225ms | whoahaow/rjsxrd |
| … | 共 50 个 | | |

## 2026-11-01 23:35

- 预筛：TCP 连通 3682/3698 个节点
- 测试地址：`https://gstatic.com/generate_204`，并发 24，超时 3.0s（超时即判失败，不再等）
- 测试策略：全量——候选 ≤ 2500 个全部测试；超过则只测排序前 2500 个
- 判定口径：可用 = 通过 HTTP CONNECT 真的取到 2xx；不复测（实测复测收益 1.7%）；「内核不支持」「配置被内核拒绝」不计入不可达（见 protocol.md 的失败分类）
- 总耗时：32.6 分钟

| 代理内核 | 测试数量 | 可用数量 | 可用率 | 不支持 | 配置错误 | 不可达 | 轮次 | 可用文件 |
|---|---|---|---|---|---|---|---|---|
| v2ray | 2509 | 48 | 1.9% | 3 | 32 | 2426 | 截断（上限 2500） | `nodes/available_v2ray.txt` |
| xray | 2506 | 120 | 4.8% | 1 | 0 | 2385 | 截断（上限 2500） | `nodes/available_xray.txt` |
| clash | 2509 | 56 | 2.2% | 0 | 0 | 2453 | 截断（上限 2500） | `nodes/available_clash.yaml` |
| singbox | 2506 | 63 | 2.5% | 0 | 0 | 2443 | 截断（上限 2500） | `nodes/available_singbox.json` |

### 失败原因分布

「不支持 / 配置被拒绝」属于本机内核能力或参数问题，不是节点问题；只有 tls / auth / refused / reset / timeout 才是节点侧的失败证据。

| 代理内核 | 原因 | 数量 |
|---|---|---|
| v2ray | 连接超时 | 1385 |
| v2ray | TLS 握手失败（证书/协议不匹配） | 1039 |
| v2ray | 配置被内核拒绝（参数不符） | 32 |
| v2ray | 该内核不支持（协议/传输/加密/插件） | 3 |
| v2ray | 连接被重置 | 2 |
| xray | 连接超时 | 1427 |
| xray | TLS 握手失败（证书/协议不匹配） | 600 |
| xray | 网络层失败 | 349 |
| xray | 连接被重置 | 9 |
| xray | 该内核不支持（协议/传输/加密/插件） | 1 |
| clash | 连接超时 | 1769 |
| clash | TLS 握手失败（证书/协议不匹配） | 427 |
| clash | 网络层失败 | 256 |
| clash | 连接被重置 | 1 |
| singbox | 连接被重置 | 1882 |
| singbox | TLS 握手失败（证书/协议不匹配） | 560 |
| singbox | 认证失败（口令/UUID 不符） | 1 |


### 可用节点池（跨天累积）

每个内核一份池文件：实测通过的节点自动入池，池内节点次日继续复测，连续多天未通过则淘汰。

| 内核 | 池内节点 | 今日新增 | 今日复测通过 | 池文件 |
|---|---|---|---|---|
| v2ray | 214 | 33 | 15 | `pool/pool_v2ray.txt` |
| xray | 520 | 68 | 52 | `pool/pool_xray.txt` |
| clash | 389 | 39 | 17 | `pool/pool_clash.yaml` |
| singbox | 329 | 44 | 19 | `pool/pool_singbox.json` |

池目录：`nodes/pool`（`pool_<core>.<ext>` 可直接导入客户端；`pool_state.json` 存首见/最近通过/通过次数/最佳延迟）


### 仓库节点可用率（本次实测）

可用率是仓库质量的硬指标：连续偏低会降低采集优先级，长期 0 可用会被跳过。

| 仓库 | 实测 | 可用 | 可用率 | 平均延迟 | 质量分 |
|---|---|---|---|---|---|
| hello-world-1989/cn-news | 10 | 6 | 60% | 462ms | 69.2 |
| F0rc3Run/F0rc3Run | 12 | 7 | 58% | 1504ms | 61.8 |
| snakem982/proxypool | 104 | 36 | 35% | 1772ms | 43.6 |
| peasoft/NoMoreWalls | 341 | 23 | 7% | 1881ms | 23.4 |
| shabane/kamaji | 255 | 17 | 7% | 1473ms | 25.8 |
| whoahaow/rjsxrd | 1875 | 101 | 5% | 1762ms | 23.2 |
| NiREvil/vless | 1406 | 53 | 4% | 1418ms | 24.1 |
| kooker/FreeSubsCheck | 197 | 4 | 2% | 1255ms | 23.9 |
| nyeinkokoaung404/V2ray-Configs | 3582 | 40 | 1% | 1973ms | 18.9 |
| Delta-Kronecker/V2ray-Config | 2003 | 0 | 0% | -ms | 0.0 |
| sinavm/SVM | 60 | 0 | 0% | -ms | 0.0 |
| DukeMehdi/FreeList-V2ray-Configs | 154 | 0 | 0% | -ms | 0.0 |
| igareck/vpn-configs-for-russia | 12 | 0 | 0% | -ms | 0.0 |
| crashgfw/free-airport-nodes | 6 | 0 | 0% | -ms | 0.0 |
| Barabama/FreeNodes | 11 | 0 | 0% | -ms | 0.0 |
| sakha1370/OpenRay | 2 | 0 | 0% | -ms | 0.0 |


### 各内核可用节点详情

#### v2ray（48 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.163.184:8443` | ss | 293ms | hello-world-1989/cn-news |
| `ench-snet-app.w-ctrip.cn:43638` | trojan | 514ms | snakem982/proxypool |
| `ench-snet-app.w-ctrip.cn:47786` | trojan | 735ms | snakem982/proxypool |
| `ench-snet-app.w-ctrip.cn:45502` | trojan | 833ms | peasoft/NoMoreWalls |
| `178.83.111.166:3090` | vless | 929ms | NiREvil/vless |
| `202.50.253.18:19999` | ss | 951ms | nyeinkokoaung404/V2ray-Configs |
| `85.155.179.206:443` | vless | 956ms | whoahaow/rjsxrd |
| `88.216.69.253:443` | vless | 991ms | nyeinkokoaung404/V2ray-Configs |
| `us3.shtil.io:443` | vless | 1050ms | whoahaow/rjsxrd |
| `178.83.111.151:3090` | vless | 1067ms | NiREvil/vless |
| `ench-snet-app.w-ctrip.cn:24133` | trojan | 1162ms | peasoft/NoMoreWalls |
| `77.216.2.178:30` | ss | 1172ms | F0rc3Run/F0rc3Run |
| `199.232.78.120:443` | trojan | 1201ms | NiREvil/vless |
| `ench-snet-app.w-ctrip.cn:45503` | trojan | 1223ms | snakem982/proxypool |
| `202.50.253.99:19999` | ss | 1274ms | nyeinkokoaung404/V2ray-Configs |
| `202.50.253.90:19999` | ss | 1280ms | nyeinkokoaung404/V2ray-Configs |
| `ench-snet-app.w-ctrip.cn:35929` | trojan | 1280ms | snakem982/proxypool |
| `mirajh.morteza1388m1122.ir:30299` | ss | 1311ms | NiREvil/vless |
| `46.17.46.27:18443` | ss | 1316ms | F0rc3Run/F0rc3Run |
| `ench-snet-app.w-ctrip.cn:42338` | trojan | 1337ms | snakem982/proxypool |
| `141.0.187.6:2083` | vless | 1374ms | whoahaow/rjsxrd |
| `b2friday.buzrel.ir:443` | ss | 1415ms | NiREvil/vless |
| `ench-snet-app.w-ctrip.cn:53004` | trojan | 1427ms | snakem982/proxypool |
| `176.114.95.242:443` | trojan | 1433ms | whoahaow/rjsxrd |
| `200.165.231.209:443` | vless | 1465ms | whoahaow/rjsxrd |
| `202.50.253.54:19999` | ss | 1474ms | nyeinkokoaung404/V2ray-Configs |
| `95.81.102.121:443` | vless | 1511ms | NiREvil/vless |
| `49.51.39.148:443` | ss | 1517ms | NiREvil/vless |
| `202.50.253.27:19999` | ss | 1535ms | nyeinkokoaung404/V2ray-Configs |
| `jp032008.ssgreen.org:443` | vmess | 1697ms | snakem982/proxypool |
| `ench-snet-app.w-ctrip.cn:38994` | trojan | 1858ms | snakem982/proxypool |
| `217.60.73.56:443` | hysteria2 | 1919ms | whoahaow/rjsxrd |
| `www.qarvian.ir:443` | vless | 1977ms | peasoft/NoMoreWalls |
| `45.88.12.120:443` | hysteria2 | 2037ms | whoahaow/rjsxrd |
| `151.101.201.242:443` | vless | 2235ms | snakem982/proxypool |
| `ench-snet-app.w-ctrip.cn:22003` | trojan | 2262ms | peasoft/NoMoreWalls |
| `146.75.37.242:443` | vless | 2274ms | whoahaow/rjsxrd |
| `wstg.datasynctrue.online:443` | vless | 2281ms | whoahaow/rjsxrd |
| `wwww.qarvian.ir:443` | vless | 2329ms | nyeinkokoaung404/V2ray-Configs |
| `202.50.253.63:19999` | ss | 2340ms | nyeinkokoaung404/V2ray-Configs |
| … | 共 48 个 | | |

#### xray（120 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.163.184:8443` | ss | 385ms | hello-world-1989/cn-news |
| `13.125.163.184:443` | vless | 464ms | hello-world-1989/cn-news |
| `49.51.39.148:443` | ss | 590ms | NiREvil/vless |
| `85.155.179.206:443` | vless | 859ms | whoahaow/rjsxrd |
| `62.233.33.127:8443` | vless | 880ms | whoahaow/rjsxrd |
| `91.132.48.199:443` | vless | 894ms | NiREvil/vless |
| `us3.shtil.io:443` | vless | 896ms | whoahaow/rjsxrd |
| `62.233.33.118:8443` | vless | 903ms | NiREvil/vless |
| `94.183.152.153:443` | vless | 905ms | shabane/kamaji |
| `62.233.33.126:8443` | vless | 934ms | NiREvil/vless |
| `edge.bookmai.com:443` | vless | 939ms | shabane/kamaji |
| `62.233.33.229:8443` | vless | 940ms | whoahaow/rjsxrd |
| `202.50.253.36:19999` | ss | 948ms | nyeinkokoaung404/V2ray-Configs |
| `79.182.39.75:25362` | vless | 961ms | NiREvil/vless |
| `62.233.33.178:8443` | vless | 962ms | NiREvil/vless |
| `162.35.191.50:25389` | vless | 964ms | whoahaow/rjsxrd |
| `195.189.98.197:443` | vless | 976ms | whoahaow/rjsxrd |
| `62.233.33.177:8443` | vless | 979ms | NiREvil/vless |
| `202.50.253.45:19999` | ss | 985ms | nyeinkokoaung404/V2ray-Configs |
| `62.233.33.181:8443` | vless | 994ms | NiREvil/vless |
| `2.26.6.244:443` | vless | 1001ms | NiREvil/vless |
| `38.244.5.231:443` | vless | 1008ms | NiREvil/vless |
| `62.233.33.117:8443` | vless | 1009ms | whoahaow/rjsxrd |
| `79.182.39.236:25362` | vless | 1012ms | NiREvil/vless |
| `72.56.52.248:443` | vless | 1013ms | whoahaow/rjsxrd |
| `9.247.23.209:443` | vless | 1035ms | shabane/kamaji |
| `177.177.215.45:444` | vless | 1036ms | whoahaow/rjsxrd |
| `84.32.177.63:443` | vless | 1046ms | whoahaow/rjsxrd |
| `89.125.11.155:443` | vless | 1059ms | NiREvil/vless |
| `89.125.11.238:8443` | vless | 1071ms | whoahaow/rjsxrd |
| `89.125.11.187:8443` | vless | 1088ms | NiREvil/vless |
| `89.125.11.149:8443` | vless | 1101ms | NiREvil/vless |
| `89.125.11.148:8443` | vless | 1101ms | NiREvil/vless |
| `89.125.11.188:8443` | vless | 1112ms | NiREvil/vless |
| `46.29.27.3:443` | vless | 1114ms | whoahaow/rjsxrd |
| `185.186.78.170:2083` | vless | 1124ms | shabane/kamaji |
| `89.125.11.147:443` | vless | 1133ms | NiREvil/vless |
| `132.243.207.154:443` | vless | 1145ms | whoahaow/rjsxrd |
| `72.56.52.229:443` | vless | 1146ms | whoahaow/rjsxrd |
| `163.245.42.157:443` | vless | 1172ms | shabane/kamaji |
| … | 共 120 个 | | |

#### clash（56 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.163.184:8443` | ss | 275ms | hello-world-1989/cn-news |
| `7gqt4-g01.jp04-3771-vm0.entry.fr0307a.art:444` | vmess | 399ms | nyeinkokoaung404/V2ray-Configs |
| `hik160.pacemakere.com:20014` | trojan | 587ms | snakem982/proxypool |
| `49.51.39.148:443` | ss | 641ms | NiREvil/vless |
| `ench-snet-app.w-ctrip.cn:15589` | trojan | 808ms | peasoft/NoMoreWalls |
| `ench-snet-app.w-ctrip.cn:22003` | trojan | 831ms | peasoft/NoMoreWalls |
| `ench-snet-app.w-ctrip.cn:47786` | trojan | 888ms | snakem982/proxypool |
| `85.155.179.206:443` | vless | 903ms | whoahaow/rjsxrd |
| `177.177.215.45:444` | vless | 909ms | whoahaow/rjsxrd |
| `77.216.2.178:30` | ss | 1032ms | F0rc3Run/F0rc3Run |
| `163.245.42.132:443` | vless | 1035ms | kooker/FreeSubsCheck |
| `202.50.253.36:19999` | ss | 1037ms | nyeinkokoaung404/V2ray-Configs |
| `47.129.229.144:443` | vless | 1038ms | hello-world-1989/cn-news |
| `202.50.253.45:19999` | ss | 1039ms | nyeinkokoaung404/V2ray-Configs |
| `72.56.52.229:443` | vless | 1074ms | whoahaow/rjsxrd |
| `9.247.23.209:443` | vless | 1081ms | shabane/kamaji |
| `92.243.74.224:8443` | vless | 1155ms | whoahaow/rjsxrd |
| `13.143.180.141:443` | vless | 1178ms | snakem982/proxypool |
| `72.56.52.248:443` | vless | 1190ms | whoahaow/rjsxrd |
| `202.50.253.18:19999` | ss | 1204ms | nyeinkokoaung404/V2ray-Configs |
| `mdk.mdmekjll.best:80` | vmess | 1204ms | nyeinkokoaung404/V2ray-Configs |
| `ench-snet-app.w-ctrip.cn:45503` | trojan | 1216ms | snakem982/proxypool |
| `edge.bookmai.com:443` | vless | 1237ms | shabane/kamaji |
| `ench-snet-app.w-ctrip.cn:45502` | trojan | 1261ms | peasoft/NoMoreWalls |
| `us.huahua.wiki:443` | vless | 1270ms | kooker/FreeSubsCheck |
| `191.217.245.227:443` | vless | 1294ms | whoahaow/rjsxrd |
| `202.50.253.72:19999` | ss | 1323ms | nyeinkokoaung404/V2ray-Configs |
| `13.143.180.142:443` | vless | 1431ms | whoahaow/rjsxrd |
| `141.0.187.6:2083` | vless | 1463ms | whoahaow/rjsxrd |
| `141.0.187.4:2083` | vless | 1525ms | whoahaow/rjsxrd |
| `ench-snet-app.w-ctrip.cn:26429` | trojan | 1542ms | peasoft/NoMoreWalls |
| `ench-snet-app.w-ctrip.cn:29628` | trojan | 1558ms | peasoft/NoMoreWalls |
| `46.17.46.27:18443` | ss | 1607ms | F0rc3Run/F0rc3Run |
| `191.217.245.10:443` | vless | 1644ms | whoahaow/rjsxrd |
| `45.198.0.101:443` | vless | 1723ms | whoahaow/rjsxrd |
| `ench-snet-app.w-ctrip.cn:24133` | trojan | 1733ms | peasoft/NoMoreWalls |
| `fl3.nexfile.net:4443` | vless | 1739ms | whoahaow/rjsxrd |
| `146.75.59.186:443` | vless | 1764ms | nyeinkokoaung404/V2ray-Configs |
| `45.88.12.120:443` | hysteria2 | 1812ms | whoahaow/rjsxrd |
| `202.50.253.63:19999` | ss | 1831ms | nyeinkokoaung404/V2ray-Configs |
| … | 共 56 个 | | |

#### singbox（63 个可用）

| 节点 | 协议 | 延迟 | 来源仓库 |
|---|---|---|---|
| `13.125.163.184:8443` | ss | 315ms | hello-world-1989/cn-news |
| `7gqt4-g01.jp04-3771-vm0.entry.fr0307a.art:444` | vmess | 475ms | nyeinkokoaung404/V2ray-Configs |
| `hik160.pacemakere.com:20014` | trojan | 738ms | snakem982/proxypool |
| `ench-snet-app.w-ctrip.cn:42338` | trojan | 900ms | snakem982/proxypool |
| `85.155.179.206:443` | vless | 903ms | whoahaow/rjsxrd |
| `ench-snet-app.w-ctrip.cn:15589` | trojan | 910ms | peasoft/NoMoreWalls |
| `ench-snet-app.w-ctrip.cn:29628` | trojan | 1033ms | peasoft/NoMoreWalls |
| `uae.purchasebot.net:443` | vless | 1038ms | whoahaow/rjsxrd |
| `9.247.23.209:443` | vless | 1076ms | shabane/kamaji |
| `72.56.52.229:443` | vless | 1081ms | whoahaow/rjsxrd |
| `ench-snet-app.w-ctrip.cn:24133` | trojan | 1091ms | peasoft/NoMoreWalls |
| `202.50.253.27:19999` | ss | 1130ms | nyeinkokoaung404/V2ray-Configs |
| `177.177.215.45:444` | vless | 1141ms | whoahaow/rjsxrd |
| `163.245.42.132:443` | vless | 1204ms | kooker/FreeSubsCheck |
| `163.245.42.157:443` | vless | 1260ms | shabane/kamaji |
| `13.143.180.142:443` | vless | 1268ms | whoahaow/rjsxrd |
| `72.56.52.248:443` | vless | 1294ms | whoahaow/rjsxrd |
| `43.153.90.117:443` | vless | 1358ms | snakem982/proxypool |
| `ench-snet-app.w-ctrip.cn:22100` | trojan | 1371ms | peasoft/NoMoreWalls |
| `edge.bookmai.com:443` | vless | 1380ms | shabane/kamaji |
| `46.17.46.27:18443` | ss | 1391ms | F0rc3Run/F0rc3Run |
| `191.217.245.227:443` | vless | 1399ms | whoahaow/rjsxrd |
| `mirajh.morteza1388m1122.ir:30299` | ss | 1411ms | NiREvil/vless |
| `ench-snet-app.w-ctrip.cn:41184` | trojan | 1413ms | snakem982/proxypool |
| `us.huahua.wiki:443` | vless | 1510ms | kooker/FreeSubsCheck |
| `ench-snet-app.w-ctrip.cn:45503` | trojan | 1517ms | snakem982/proxypool |
| `141.0.187.4:2083` | vless | 1538ms | whoahaow/rjsxrd |
| `191.217.245.10:443` | vless | 1550ms | whoahaow/rjsxrd |
| `13.143.180.141:443` | vless | 1574ms | snakem982/proxypool |
| `200.165.231.209:443` | vless | 1584ms | whoahaow/rjsxrd |
| `p2real1.greewebservices.ir:1310` | vless | 1617ms | NiREvil/vless |
| `b2friday.buzrel.ir:443` | ss | 1625ms | NiREvil/vless |
| `ench-snet-app.w-ctrip.cn:35929` | trojan | 1638ms | snakem982/proxypool |
| `ench-snet-app.w-ctrip.cn:53004` | trojan | 1638ms | snakem982/proxypool |
| `72.56.241.230:443` | vless | 1647ms | whoahaow/rjsxrd |
| `202.50.253.81:19999` | ss | 1677ms | nyeinkokoaung404/V2ray-Configs |
| `202.50.253.99:19999` | ss | 1746ms | nyeinkokoaung404/V2ray-Configs |
| `us3.shtil.io:443` | vless | 1938ms | whoahaow/rjsxrd |
| `151.101.201.242:443` | vless | 1999ms | snakem982/proxypool |
| `45.88.12.120:443` | hysteria2 | 2079ms | whoahaow/rjsxrd |
| … | 共 63 个 | | |
