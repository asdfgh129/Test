# 免费节点采集报告（时间倒序）

> 按日期倒序累积，最新一次运行在最上面

## 2026-12-06 05:17

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**41** 个
- 原始提取节点：**204816** 条
- 两级去重后（完整链接 + 服务器:端口）：**39597** 条（剔除重复 165219 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 31741、xray 35467、clash 39214、singbox 36997
- 耗时：225 秒

### TCP 延迟分布

- 可达服务器：**0/39585**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2666** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 39585 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **47** 个仓库在 README 里给出订阅链接，从中提取 **204816** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| KillerKingSolo/RealityHop | 2 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 25599 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 1 | 14561 |
| sakha1370/OpenRay | 6 | 12475 |
| aviamastersgh/vpn-free-russia | 4 | 12067 |
| DukeMehdi/FreeList-V2ray-Configs | 3 | 11528 |
| AmazingCoderA/PypsCFG | 6 | 9653 |
| NiREvil/vless | 3 | 9427 |
| looomix/Node-Configs | 6 | 6375 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5512 |
| rekt0ro/ProxyRift | 6 | 3190 |
| kasesm/Free-Config | 6 | 1952 |
| zueston/proxy-hub | 3 | 1788 |
| lucas8864/freesub | 6 | 1353 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 25981 |
| vmess | 5463 |
| ss | 4076 |
| trojan | 3195 |
| hysteria2 | 857 |
| hysteria | 19 |
| tuic | 5 |
| ssr | 1 |

### 输出文件

- `v2ray_sub.txt`（31741 条，base64 订阅）
- `xray_sub.txt`（35467 条，base64 订阅）
- `clash_sub.yaml`（39214 个代理）
- `singbox_sub.json`（36997 个 outbound）
- `nodes_uris.txt`（39597 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 44.5 | 44%（19/43） | 2745ms | 405 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | 40.8 | 37%（87/235） | 2522ms | 366 |
| ZendanTeam/SS44-sub | 35.9 | 29%（11/38） | 2380ms | 7792 |
| JHC000abc/ProxyParseForSing-box | 30.4 | 18%（50/274） | 2052ms | 2077 |
| Mehinator/Derafsh | 29.1 | 12%（17/139） | 1572ms | 20500 |
| 0xRadikal/Free-v2ray-Configs | 28.9 | 12%（18/144） | 1647ms | 482361 |
| LeilaoMi/AutoMergePublicNodes-Optimized | 28.2 | 14%（15/110） | 1881ms | 5580 |
| rekt0ro/ProxyRift | 27.0 | 16%（231/1441） | 2371ms | 143257 |
| Komeiji6/Clash-config | 24.5 | 35%（7/20） | -ms | 58 |
| Maskkost93/kizyak-vpn-4.0 | 23.7 | 9%（14/156） | 2105ms | 1111 |
| zhuhaiuk/free-nodes | 23.1 | 33%（30/91） | -ms | 832 |
| Barabama/FreeNodes | 21.5 | 2%（11/661） | 1617ms | 6664 |

- 本次采集优先级（质量从高到低）：rekt0ro/ProxyRift(分44.4/可用率16%/push1天前)、hello-world-1989/cn-news(分41.2/可用率44%/push1天前)、0xRadikal/Free-v2ray-Configs(分40.8/可用率12%/push1天前)、sakha1370/OpenRay(分40.8/可用率4%/push1天前)、Adan03ac/ADAN-V2Ray-Free-Pack(分40.7/可用率1%/push1天前)、Mehinator/Derafsh(分40.3/可用率12%/push1天前)、DukeMehdi/FreeList-V2ray-Configs(分38.7/可用率2%/push1天前)、ZendanTeam/SS44-sub(分37.9/可用率29%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rekt0ro/ProxyRift | ⭐7 | 2026-12-04 |
| hello-world-1989/cn-news | ⭐689 | 2026-12-04 |
| 0xRadikal/Free-v2ray-Configs | ⭐971 | 2026-12-04 |
| sakha1370/OpenRay | ⭐257 | 2026-12-04 |
| Adan03ac/ADAN-V2Ray-Free-Pack | ⭐0 | 2026-12-04 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-12-05 |
| Mehinator/Derafsh | ⭐7 | 2026-12-04 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐227 | 2026-12-04 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-12-04 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-12-04 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | ⭐6 | 2026-12-02 |
| Barabama/FreeNodes | ⭐3493 | 2026-12-04 |
| whoahaow/rjsxrd | ⭐904 | 2026-12-04 |
| LeilaoMi/AutoMergePublicNodes-Optimized | ⭐59 | 2026-12-04 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-12-04 |
| DarkRoyalty/shnajder-vpn-configs | ⭐13 | 2026-12-04 |
| AmazingCoderA/PypsCFG | ⭐6 | 2026-12-04 |
| aviamastersgh/vpn-free-russia | ⭐94 | 2026-12-04 |
| Edsel-Rahimi/Ariston | ⭐8 | 2026-12-03 |
| lucas8864/freesub | ⭐4 | 2026-12-05 |
| FLAT447/v2ray-lists | ⭐118 | 2026-12-05 |
| Maskkost93/kizyak-vpn-4.0 | ⭐65 | 2026-12-04 |
| kasesm/Free-Config | ⭐43 | 2026-12-04 |
| igareck/vpn-configs-for-russia | ⭐9945 | 2026-12-04 |
| Firmfox/Proxify | ⭐150 | 2026-12-04 |
| zhuhaiuk/free-nodes | ⭐482 | 2026-12-04 |
| MatinGhanbari/v2ray-configs | ⭐726 | 2026-12-04 |
| FanchangWang/clash_config | ⭐12 | 2026-12-04 |
| KillerKingSolo/RealityHop | ⭐3 | 2026-12-02 |
| MustafaBaqer/VestraNet-Nodes | ⭐95 | 2026-12-04 |
| BIN-Network/Free-VPN-Configs | ⭐6 | 2026-12-04 |
| NiREvil/vless | ⭐1398 | 2026-12-04 |
| Alirewa/V2ray-Configs | ⭐45 | 2026-12-04 |
| zueston/proxy-hub | ⭐3 | 2026-12-03 |
| F0rc3Run/F0rc3Run | ⭐343 | 2026-12-04 |
| OgdenThomas/freesub | ⭐34 | 2026-12-04 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-12-04 |
| MahanKenway/Freedom-V2Ray | ⭐125 | 2026-12-04 |
| hysteria350/free-jichang | ⭐75 | 2026-12-04 |
| jichangx/free-nodes | ⭐273 | 2026-12-04 |
| Ars1027/astrbot_plugin_twitter | ⭐50 | 2026-12-05 |
| PavelLizunov/VPNRouter | ⭐9 | 2026-12-05 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-12-05 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-12-05 |
| learnLi/free-nodes | ⭐6 | 2026-12-05 |
| looomix/Node-Configs | ⭐32 | 2026-12-05 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-12-04 |
| Andrejewild/vless-free-keys-russia | ⭐4 | 2026-12-04 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-12-04 |
| SoliSpirit/SolVPN | ⭐60 | 2026-12-04 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-12-04 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐47 | 2026-12-04 |
| snakem982/proxypool | ⭐2316 | 2026-12-04 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-12-04 |
| Mokafela/Config-Finder | ⭐17 | 2026-12-04 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐55 | 2026-12-04 |
| LoneKingCode/free-proxy-db | ⭐44 | 2026-12-04 |
| yy1588133/proxy-pool | ⭐67 | 2026-12-04 |
| HotDrify/drifyconfigs | ⭐11 | 2026-12-04 |
| clash-s/clash-s.github.io | ⭐36 | 2026-12-04 |
| 029danio/jichangfree | ⭐164 | 2026-12-04 |
| 2dust/v2rayN | ⭐122091 | 2026-12-04 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6904 | 2026-12-04 |
| AlexMyln/netcraze-xray-routerkit | ⭐3 | 2026-12-04 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-12-04 |
| CCSH/IPTV | ⭐587 | 2026-12-04 |
| CatEacc/vps-clash-runbook | ⭐3 | 2026-12-04 |
| CatEacc/vps-singbox-runbook | ⭐48 | 2026-12-04 |
| CatEacc/vps-xray-runbook | ⭐125 | 2026-12-04 |
| Egor051/vpnbot | ⭐7 | 2026-12-04 |
| Hoxiee/RainClash | ⭐28 | 2026-12-04 |
| Jacksunwei/agy-companion | ⭐6 | 2026-12-04 |
| KH-Danial/my.vtoray.con | ⭐4 | 2026-12-04 |
| LIghtJUNction/Mimic-Node | ⭐12 | 2026-12-04 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-12-04 |
| LancelotRar/best-cf-ips | ⭐1768 | 2026-12-04 |
| LancelotRar/free-subs | ⭐141 | 2026-12-04 |
| Link2theWorld/mintyx | ⭐38 | 2026-12-04 |
| MFSGA/Chimera | ⭐5 | 2026-12-04 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-12-04 |

### 节点来源分布（去重后，前 20）

- `KillerKingSolo/RealityHop/README→raw.githubusercontent.com`：20318 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：6643 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：2757 个节点
- `Adan03ac/ADAN-V2Ray-Free-Pack/subscription_base64.txt`：2426 个节点
- `looomix/Node-Configs/configs/protocols/AllProtocols.txt`：1487 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1257 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：1012 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：516 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：485 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：415 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：289 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：257 个节点
- `Barabama/FreeNodes/nodes/nodev2ray.txt`：239 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：218 个节点
- `kasesm/Free-Config/vless_raw.txt`：179 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：127 个节点
- `NiREvil/vless/README→raw.githubusercontent.com`：103 个节点
- `ZendanTeam/SS44-sub/SS44-gold.txt`：100 个节点
- `jichangx/free-nodes/README→raw.githubusercontent.com`：68 个节点
- `DukeMehdi/FreeList-V2ray-Configs/Configs/All-DukeMehdi-Configs.txt`：62 个节点

## 2026-12-05 05:29

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**37** 个
- 原始提取节点：**198207** 条
- 两级去重后（完整链接 + 服务器:端口）：**39798** 条（剔除重复 158409 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 31820、xray 35749、clash 39405、singbox 37195
- 耗时：197 秒

### TCP 延迟分布

- 可达服务器：**0/39788**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2471** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 39788 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **46** 个仓库在 README 里给出订阅链接，从中提取 **198207** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| KillerKingSolo/RealityHop | 2 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 25116 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 1 | 14113 |
| sakha1370/OpenRay | 6 | 12340 |
| aviamastersgh/vpn-free-russia | 4 | 12155 |
| NiREvil/vless | 6 | 10937 |
| DukeMehdi/FreeList-V2ray-Configs | 3 | 10932 |
| AmazingCoderA/PypsCFG | 6 | 9838 |
| 0xRadikal/Free-v2ray-Configs | 6 | 4782 |
| rekt0ro/ProxyRift | 6 | 3312 |
| zueston/proxy-hub | 5 | 2292 |
| Barabama/FreeNodes | 6 | 1814 |
| kasesm/Free-Config | 6 | 1684 |
| YawStar/Proxy-Hunter | 6 | 1559 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 26470 |
| vmess | 5250 |
| ss | 4005 |
| trojan | 3140 |
| hysteria2 | 909 |
| hysteria | 15 |
| tuic | 7 |
| ssr | 2 |

### 输出文件

- `v2ray_sub.txt`（31820 条，base64 订阅）
- `xray_sub.txt`（35749 条，base64 订阅）
- `clash_sub.yaml`（39405 个代理）
- `singbox_sub.json`（37195 个 outbound）
- `nodes_uris.txt`（39791 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 44.5 | 44%（19/43） | 2745ms | 399 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | 40.8 | 37%（87/235） | 2522ms | 305 |
| ZendanTeam/SS44-sub | 35.9 | 29%（11/38） | 2380ms | 7480 |
| JHC000abc/ProxyParseForSing-box | 30.4 | 18%（50/274） | 2052ms | 2015 |
| Mehinator/Derafsh | 29.1 | 12%（17/139） | 1572ms | 20000 |
| 0xRadikal/Free-v2ray-Configs | 28.9 | 12%（18/144） | 1647ms | 476849 |
| LeilaoMi/AutoMergePublicNodes-Optimized | 28.2 | 14%（15/110） | 1881ms | 4593 |
| rekt0ro/ProxyRift | 27.0 | 16%（231/1441） | 2371ms | 140067 |
| Komeiji6/Clash-config | 24.5 | 35%（7/20） | -ms | 58 |
| Maskkost93/kizyak-vpn-4.0 | 23.7 | 9%（14/156） | 2105ms | 1009 |
| zhuhaiuk/free-nodes | 23.1 | 33%（30/91） | -ms | 818 |
| Barabama/FreeNodes | 21.5 | 2%（11/661） | 1617ms | 5359 |

- 本次采集优先级（质量从高到低）：rekt0ro/ProxyRift(分48.2/可用率16%/push0天前)、hello-world-1989/cn-news(分45.2/可用率44%/push0天前)、sakha1370/OpenRay(分44.9/可用率4%/push0天前)、0xRadikal/Free-v2ray-Configs(分44.8/可用率12%/push0天前)、Mehinator/Derafsh(分44.1/可用率12%/push0天前)、DukeMehdi/FreeList-V2ray-Configs(分42.2/可用率2%/push0天前)、ZendanTeam/SS44-sub(分42.0/可用率29%/push0天前)、asgharkapk/Sub-Config-Extractor(分41.3/可用率0%/push0天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rekt0ro/ProxyRift | ⭐7 | 2026-12-04 |
| hello-world-1989/cn-news | ⭐689 | 2026-12-04 |
| sakha1370/OpenRay | ⭐257 | 2026-12-04 |
| 0xRadikal/Free-v2ray-Configs | ⭐971 | 2026-12-04 |
| Mehinator/Derafsh | ⭐7 | 2026-12-04 |
| Adan03ac/ADAN-V2Ray-Free-Pack | ⭐0 | 2026-12-04 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐227 | 2026-12-04 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-12-04 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-12-04 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | ⭐6 | 2026-12-02 |
| whoahaow/rjsxrd | ⭐904 | 2026-12-04 |
| Barabama/FreeNodes | ⭐3493 | 2026-12-04 |
| LeilaoMi/AutoMergePublicNodes-Optimized | ⭐59 | 2026-12-04 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-12-04 |
| DarkRoyalty/shnajder-vpn-configs | ⭐13 | 2026-12-04 |
| aviamastersgh/vpn-free-russia | ⭐94 | 2026-12-04 |
| Edsel-Rahimi/Ariston | ⭐8 | 2026-12-03 |
| AmazingCoderA/PypsCFG | ⭐6 | 2026-12-04 |
| kasesm/Free-Config | ⭐43 | 2026-12-04 |
| Maskkost93/kizyak-vpn-4.0 | ⭐65 | 2026-12-04 |
| igareck/vpn-configs-for-russia | ⭐9945 | 2026-12-04 |
| zhuhaiuk/free-nodes | ⭐482 | 2026-12-04 |
| MatinGhanbari/v2ray-configs | ⭐726 | 2026-12-04 |
| KillerKingSolo/RealityHop | ⭐3 | 2026-12-02 |
| MustafaBaqer/VestraNet-Nodes | ⭐95 | 2026-12-04 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-12-02 |
| FanchangWang/clash_config | ⭐12 | 2026-12-04 |
| Firmfox/Proxify | ⭐150 | 2026-12-04 |
| Alirewa/V2ray-Configs | ⭐45 | 2026-12-04 |
| zueston/proxy-hub | ⭐3 | 2026-12-03 |
| NiREvil/vless | ⭐1398 | 2026-12-04 |
| BIN-Network/Free-VPN-Configs | ⭐6 | 2026-12-04 |
| F0rc3Run/F0rc3Run | ⭐343 | 2026-12-04 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-12-04 |
| MahanKenway/Freedom-V2Ray | ⭐125 | 2026-12-04 |
| OgdenThomas/freesub | ⭐34 | 2026-12-04 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-12-04 |
| Andrejewild/vless-free-keys-russia | ⭐4 | 2026-12-04 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-12-04 |
| SoliSpirit/SolVPN | ⭐60 | 2026-12-04 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-12-04 |
| snakem982/proxypool | ⭐2316 | 2026-12-04 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐47 | 2026-12-04 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-12-04 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐55 | 2026-12-04 |
| LoneKingCode/free-proxy-db | ⭐44 | 2026-12-04 |
| yy1588133/proxy-pool | ⭐67 | 2026-12-04 |
| MohammadBahemmat/V2ray-Collector | ⭐100 | 2026-12-04 |
| HotDrify/drifyconfigs | ⭐11 | 2026-12-04 |
| hysteria350/free-jichang | ⭐75 | 2026-12-04 |
| 029danio/jichangfree | ⭐164 | 2026-12-04 |
| 2dust/v2rayN | ⭐122091 | 2026-12-04 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6904 | 2026-12-04 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-12-04 |
| CCSH/IPTV | ⭐587 | 2026-12-04 |
| CatEacc/vps-singbox-runbook | ⭐48 | 2026-12-04 |
| CatEacc/vps-xray-runbook | ⭐125 | 2026-12-04 |
| Egor051/vpnbot | ⭐7 | 2026-12-04 |
| Hoxiee/RainClash | ⭐28 | 2026-12-04 |
| Jacksunwei/agy-companion | ⭐6 | 2026-12-04 |
| KH-Danial/my.vtoray.con | ⭐4 | 2026-12-04 |
| LIghtJUNction/Mimic-Node | ⭐12 | 2026-12-04 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-12-04 |
| LancelotRar/best-cf-ips | ⭐1768 | 2026-12-04 |
| LancelotRar/free-subs | ⭐141 | 2026-12-04 |
| Leon406/SubCrawler | ⭐1581 | 2026-12-04 |
| Link2theWorld/mintyx | ⭐38 | 2026-12-04 |
| MFSGA/Chimera | ⭐5 | 2026-12-04 |
| Maoyangui/m-ui | ⭐53 | 2026-12-04 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-12-04 |
| Mistgate/mistgate | ⭐337 | 2026-12-04 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-12-04 |
| Mokafela/Config-Finder | ⭐17 | 2026-12-04 |
| Mr-Meshky/vify | ⭐61 | 2026-12-04 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-12-04 |
| OpenNetCN/clash | ⭐674 | 2026-12-04 |
| RichTiTAN/CrimsonX | ⭐6 | 2026-12-04 |
| Romaxa55/MegaV_Public | ⭐110 | 2026-12-04 |
| ShatakVPN/ConfigForge-V2Ray | ⭐398 | 2026-12-04 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-12-04 |

### 节点来源分布（去重后，前 20）

- `KillerKingSolo/RealityHop/README→raw.githubusercontent.com`：20845 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：6745 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：2948 个节点
- `Adan03ac/ADAN-V2Ray-Free-Pack/subscription_base64.txt`：2473 个节点
- `rekt0ro/ProxyRift/subscriptions/all-base64.txt`：1218 个节点
- `sakha1370/OpenRay/output/converted/all_valid_proxies_singbox_config.json`：844 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：802 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：707 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：431 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：302 个节点
- `kasesm/Free-Config/vless_raw.txt`：258 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：235 个节点
- `Barabama/FreeNodes/nodes/clashmeta.txt`：175 个节点
- `AmazingCoderA/PypsCFG/output/LiteWhiteList.txt`：159 个节点
- `NiREvil/vless/README→raw.githubusercontent.com`：157 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：124 个节点
- `DukeMehdi/FreeList-V2ray-Configs/Configs/All-DukeMehdi-Configs.txt`：105 个节点
- `rekt0ro/ProxyRift/subscriptions/light-base64.txt`：99 个节点
- `ZendanTeam/SS44-sub/SS44-base64.txt`：96 个节点
- `Mehinator/Derafsh/derafsh_sub.txt`：88 个节点

## 2026-12-04 21:12

### 概览

- 扫描仓库：**68** 个
- 抓取订阅文件：**41** 个
- 原始提取节点：**284994** 条
- 两级去重后（完整链接 + 服务器:端口）：**44842** 条（剔除重复 240152 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 38254、xray 38835、clash 44273、singbox 42689
- 耗时：384 秒

### TCP 延迟分布

- 可达服务器：**0/44832**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**9430** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 44832 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **48** 个仓库在 README 里给出订阅链接，从中提取 **284994** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| KillerKingSolo/RealityHop | 2 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24701 |
| MaxFreudDrethe/VCC | 6 | 24677 |
| AmazingCoderA/PypsCFG | 6 | 16720 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 1 | 15769 |
| aviamastersgh/vpn-free-russia | 4 | 15497 |
| NiREvil/vless | 6 | 14395 |
| DukeMehdi/FreeList-V2ray-Configs | 3 | 14214 |
| sakha1370/OpenRay | 6 | 12713 |
| 0xRadikal/Free-v2ray-Configs | 6 | 4709 |
| kasesm/Free-Config | 6 | 4298 |
| rekt0ro/ProxyRift | 6 | 3076 |
| zueston/proxy-hub | 5 | 2564 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 27787 |
| vmess | 6939 |
| ss | 4596 |
| trojan | 4502 |
| hysteria2 | 990 |
| hysteria | 20 |
| tuic | 6 |
| ssr | 2 |

### 输出文件

- `v2ray_sub.txt`（38254 条，base64 订阅）
- `xray_sub.txt`（38835 条，base64 订阅）
- `clash_sub.yaml`（44273 个代理）
- `singbox_sub.json`（42689 个 outbound）
- `nodes_uris.txt`（44842 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| BIN-Network/Free-VPN-Configs | 47.0 | 44%（4/9） | 2340ms | 560 |
| Komeiji6/Clash-config | 47.0 | 39%（7/18） | 1712ms | 58 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | 45.2 | 41%（58/140） | 2292ms | 244 |
| LeilaoMi/AutoMergePublicNodes-Optimized | 42.2 | 32%（14/44） | 1682ms | 3639 |
| hello-world-1989/cn-news | 37.6 | 54%（29/54） | -ms | 393 |
| ZendanTeam/SS44-sub | 33.7 | 24%（12/51） | 2128ms | 7190 |
| lucas8864/freesub | 33.6 | 17%（13/77） | 1372ms | 17834 |
| zhuhaiuk/free-nodes | 32.1 | 46%（45/98） | -ms | 803 |
| JHC000abc/ProxyParseForSing-box | 31.1 | 20%（50/251） | 2133ms | 1961 |
| rekt0ro/ProxyRift | 30.9 | 19%（253/1318） | 2088ms | 136755 |
| Mehinator/Derafsh | 23.0 | 12%（19/159） | 2555ms | 19500 |
| whoahaow/rjsxrd | 22.7 | 8%（25/304） | 2173ms | 43804 |

- 本次采集优先级（质量从高到低）：rekt0ro/ProxyRift(分50.2/可用率19%/push0天前)、sakha1370/OpenRay(分45.2/可用率5%/push0天前)、Jump-Internet/FreeSSClashV2rayTrojanSSRShare(分45.0/可用率41%/push1天前)、LeilaoMi/AutoMergePublicNodes-Optimized(分43.6/可用率32%/push0天前)、SoliSpirit/v2ray-configs(分42.5/可用率0%/push0天前)、lucas8864/freesub(分42.3/可用率17%/push1天前)、whoahaow/rjsxrd(分42.2/可用率8%/push0天前)、hello-world-1989/cn-news(分41.7/可用率54%/push0天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rekt0ro/ProxyRift | ⭐7 | 2026-12-04 |
| sakha1370/OpenRay | ⭐257 | 2026-12-04 |
| LeilaoMi/AutoMergePublicNodes-Optimized | ⭐59 | 2026-12-04 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-12-04 |
| whoahaow/rjsxrd | ⭐904 | 2026-12-04 |
| hello-world-1989/cn-news | ⭐689 | 2026-12-04 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-12-04 |
| Mehinator/Derafsh | ⭐7 | 2026-12-04 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | ⭐6 | 2026-12-02 |
| 10Dream/sub-mod | ⭐24 | 2026-12-04 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-12-04 |
| NiREvil/vless | ⭐1398 | 2026-12-04 |
| zhuhaiuk/free-nodes | ⭐482 | 2026-12-04 |
| BIN-Network/Free-VPN-Configs | ⭐6 | 2026-12-04 |
| lucas8864/freesub | ⭐4 | 2026-12-02 |
| DarkRoyalty/shnajder-vpn-configs | ⭐13 | 2026-12-04 |
| aviamastersgh/vpn-free-russia | ⭐94 | 2026-12-04 |
| Edsel-Rahimi/Ariston | ⭐8 | 2026-12-03 |
| AmazingCoderA/PypsCFG | ⭐6 | 2026-12-04 |
| Komeiji6/Clash-config | ⭐4 | 2026-12-03 |
| kasesm/Free-Config | ⭐43 | 2026-12-04 |
| Barabama/FreeNodes | ⭐3493 | 2026-12-04 |
| 0xRadikal/Free-v2ray-Configs | ⭐971 | 2026-12-04 |
| Maskkost93/kizyak-vpn-4.0 | ⭐65 | 2026-12-04 |
| MatinGhanbari/v2ray-configs | ⭐726 | 2026-12-04 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-12-02 |
| KillerKingSolo/RealityHop | ⭐3 | 2026-12-02 |
| MustafaBaqer/VestraNet-Nodes | ⭐95 | 2026-12-04 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐227 | 2026-12-04 |
| FanchangWang/clash_config | ⭐12 | 2026-12-04 |
| Alirewa/V2ray-Configs | ⭐45 | 2026-12-04 |
| zueston/proxy-hub | ⭐3 | 2026-12-03 |
| Adan03ac/ADAN-V2Ray-Free-Pack | ⭐0 | 2026-12-01 |
| F0rc3Run/F0rc3Run | ⭐343 | 2026-12-04 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-12-04 |
| MahanKenway/Freedom-V2Ray | ⭐125 | 2026-12-04 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-12-04 |
| OgdenThomas/freesub | ⭐34 | 2026-12-04 |
| igareck/vpn-configs-for-russia | ⭐9945 | 2026-12-04 |
| MaxFreudDrethe/VCC | ⭐0 | 2026-12-01 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-12-04 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-12-04 |
| SoliSpirit/SolVPN | ⭐60 | 2026-12-04 |
| snakem982/proxypool | ⭐2316 | 2026-12-04 |
| MohammadBahemmat/V2ray-Collector | ⭐100 | 2026-12-04 |
| Andrejewild/vless-free-keys-russia | ⭐4 | 2026-12-04 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐47 | 2026-12-04 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-12-04 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐55 | 2026-12-04 |
| LoneKingCode/free-proxy-db | ⭐44 | 2026-12-04 |
| yy1588133/proxy-pool | ⭐67 | 2026-12-04 |
| Idolvpn/Automate-V2ray-Config-Collector | ⭐17 | 2026-12-04 |
| HotDrify/drifyconfigs | ⭐11 | 2026-12-04 |
| WLget/V2ray_free | ⭐76 | 2026-12-04 |
| 029danio/jichangfree | ⭐164 | 2026-12-04 |
| 1000ttank/free-vpn-clash-aggregator | ⭐8 | 2026-12-04 |
| 2dust/v2rayN | ⭐122091 | 2026-12-04 |
| 4n0nymou3/multi-proxy-config-fetcher | ⭐115 | 2026-12-04 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6904 | 2026-12-04 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-12-04 |
| Banten-IT-Solutions/BITS-VPN-Cloudflare | ⭐31 | 2026-12-04 |
| CCSH/IPTV | ⭐587 | 2026-12-04 |
| CatEacc/vps-singbox-runbook | ⭐48 | 2026-12-04 |
| CatEacc/vps-xray-runbook | ⭐125 | 2026-12-04 |
| Egor051/vpnbot | ⭐7 | 2026-12-04 |
| Firmfox/Proxify | ⭐150 | 2026-12-04 |
| Hoxiee/RainClash | ⭐28 | 2026-12-04 |
| Jacksunwei/agy-companion | ⭐6 | 2026-12-04 |

### 节点来源分布（去重后，前 20）

- `KillerKingSolo/RealityHop/README→raw.githubusercontent.com`：12560 个节点
- `MaxFreudDrethe/VCC/README→raw.githubusercontent.com`：11786 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：4606 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：4365 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：2727 个节点
- `Adan03ac/ADAN-V2Ray-Free-Pack/subscription_base64.txt`：2244 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1198 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：842 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：713 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：556 个节点
- `DukeMehdi/FreeList-V2ray-Configs/Configs/Lite-DukeMehdi-Configs.txt`：368 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：352 个节点
- `LeilaoMi/AutoMergePublicNodes-Optimized/output/global.yaml`：247 个节点
- `kasesm/Free-Config/vless_raw.txt`：184 个节点
- `Barabama/FreeNodes/README→gh-proxy.com`：155 个节点
- `DukeMehdi/FreeList-V2ray-Configs/Configs/All-DukeMehdi-Configs.txt`：122 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：118 个节点
- `lucas8864/freesub/output/v2ray.txt`：95 个节点
- `Firmfox/Proxify/v2ray_configs/subscriptions/subscription-3.txt`：88 个节点
- `sakha1370/OpenRay/output/site_access/aistudio_iran_verified.txt`：87 个节点

## 2026-12-03 21:13

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**47** 个
- 原始提取节点：**322915** 条
- 两级去重后（完整链接 + 服务器:端口）：**57013** 条（剔除重复 265902 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 47572、xray 46836、clash 56218、singbox 54604
- 耗时：429 秒

### TCP 延迟分布

- 可达服务器：**0/57000**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**9445** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 57000 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **51** 个仓库在 README 里给出订阅链接，从中提取 **322915** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| KillerKingSolo/RealityHop | 2 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| MaxFreudDrethe/VCC | 6 | 25136 |
| SoliSpirit/v2ray-configs | 5 | 24637 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 1 | 18055 |
| AmazingCoderA/PypsCFG | 6 | 15361 |
| NiREvil/vless | 6 | 14395 |
| sakha1370/OpenRay | 6 | 12979 |
| aviamastersgh/vpn-free-russia | 4 | 12749 |
| DukeMehdi/FreeList-V2ray-Configs | 3 | 7843 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5430 |
| kasesm/Free-Config | 6 | 4316 |
| rekt0ro/ProxyRift | 6 | 3240 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 33428 |
| vmess | 7947 |
| trojan | 7384 |
| ss | 6748 |
| hysteria2 | 1342 |
| tuic | 98 |
| ssr | 39 |
| hysteria | 27 |

### 输出文件

- `v2ray_sub.txt`（47572 条，base64 订阅）
- `xray_sub.txt`（46836 条，base64 订阅）
- `clash_sub.yaml`（56218 个代理）
- `singbox_sub.json`（54604 个 outbound）
- `nodes_uris.txt`（57013 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 66.0 | 66%（41/62） | 1715ms | 387 |
| zhuhaiuk/free-nodes | 54.1 | 49%（55/112） | 1705ms | 796 |
| ZendanTeam/SS44-sub | 46.0 | 33%（10/30） | 1210ms | 6868 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | 40.0 | 36%（13/36） | 2550ms | 183 |
| st0rer/proxy-sub | 39.4 | 24%（35/145） | 1246ms | 1856 |
| JHC000abc/ProxyParseForSing-box | 37.0 | 20%（49/243） | 1189ms | 1913 |
| rekt0ro/ProxyRift | 33.3 | 19%（231/1220） | 1658ms | 133679 |
| lucas8864/freesub | 30.0 | 14%（41/283） | 1698ms | 16620 |
| Mehinator/Derafsh | 29.1 | 14%（23/159） | 1844ms | 19000 |
| jichangx/free-nodes | 26.4 | 10%（45/433） | 1818ms | 9895 |
| sakha1370/OpenRay | 26.1 | 5%（91/1723） | 1263ms | 803487 |
| KillerKingSolo/RealityHop | 25.7 | 0%（4/1069） | 764ms | 120000 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分55.6/可用率66%/push0天前)、KillerKingSolo/RealityHop(分52.3/可用率0%/push0天前)、rekt0ro/ProxyRift(分51.5/可用率19%/push0天前)、sakha1370/OpenRay(分49.9/可用率5%/push0天前)、zhuhaiuk/free-nodes(分49.5/可用率49%/push0天前)、asgharkapk/Sub-Config-Extractor(分47.7/可用率1%/push0天前)、JHC000abc/ProxyParseForSing-box(分44.5/可用率20%/push0天前)、Mehinator/Derafsh(分44.3/可用率14%/push0天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐688 | 2026-12-03 |
| rekt0ro/ProxyRift | ⭐7 | 2026-12-03 |
| sakha1370/OpenRay | ⭐257 | 2026-12-03 |
| zhuhaiuk/free-nodes | ⭐481 | 2026-12-03 |
| KillerKingSolo/RealityHop | ⭐3 | 2026-12-02 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-12-03 |
| Mehinator/Derafsh | ⭐7 | 2026-12-03 |
| Edsel-Rahimi/Ariston | ⭐8 | 2026-12-03 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-12-02 |
| 10Dream/sub-mod | ⭐24 | 2026-12-03 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐227 | 2026-12-03 |
| lucas8864/freesub | ⭐4 | 2026-12-02 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | ⭐6 | 2026-12-02 |
| NiREvil/vless | ⭐1397 | 2026-12-03 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-12-03 |
| whoahaow/rjsxrd | ⭐904 | 2026-12-03 |
| Adan03ac/ADAN-V2Ray-Free-Pack | ⭐0 | 2026-12-01 |
| jichangx/free-nodes | ⭐273 | 2026-12-02 |
| st0rer/proxy-sub | ⭐0 | 2026-12-01 |
| zueston/proxy-hub | ⭐3 | 2026-12-03 |
| kasesm/Free-Config | ⭐43 | 2026-12-03 |
| 0xRadikal/Free-v2ray-Configs | ⭐969 | 2026-12-03 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-30 |
| aviamastersgh/vpn-free-russia | ⭐91 | 2026-12-02 |
| MaxFreudDrethe/VCC | ⭐0 | 2026-12-01 |
| MustafaBaqer/VestraNet-Nodes | ⭐95 | 2026-12-03 |
| rtwo2/FastNodes | ⭐112 | 2026-12-01 |
| Alirewa/V2ray-Configs | ⭐44 | 2026-12-03 |
| AmazingCoderA/PypsCFG | ⭐6 | 2026-12-02 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-12-03 |
| Mai-kun/vless-sub-hub | ⭐3 | 2026-12-01 |
| LeilaoMi/AutoMergePublicNodes-Optimized | ⭐59 | 2026-12-03 |
| DarkRoyalty/shnajder-vpn-configs | ⭐13 | 2026-12-01 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-12-03 |
| MatinGhanbari/v2ray-configs | ⭐725 | 2026-12-02 |
| igareck/vpn-configs-for-russia | ⭐9932 | 2026-12-03 |
| Areral/ScarletDevil | ⭐16 | 2026-12-03 |
| OgdenThomas/freesub | ⭐34 | 2026-12-03 |
| snakem982/proxypool | ⭐2312 | 2026-12-03 |
| SoliSpirit/SolVPN | ⭐60 | 2026-12-03 |
| MohammadBahemmat/V2ray-Collector | ⭐100 | 2026-12-03 |
| FLAT447/v2ray-lists | ⭐118 | 2026-12-01 |
| BIN-Network/Free-VPN-Configs | ⭐4 | 2026-12-03 |
| HotDrify/drifyconfigs | ⭐11 | 2026-12-03 |
| Andrejewild/vless-free-keys-russia | ⭐4 | 2026-12-03 |
| F0rc3Run/F0rc3Run | ⭐342 | 2026-12-02 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-12-03 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-12-02 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-12-03 |
| Andrejewild/megavpn-russia-official | ⭐2 | 2026-12-03 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐55 | 2026-12-03 |
| LoneKingCode/free-proxy-db | ⭐44 | 2026-12-03 |
| yy1588133/proxy-pool | ⭐66 | 2026-12-03 |
| MahanKenway/Freedom-V2Ray | ⭐125 | 2026-12-02 |
| Komeiji6/Clash-config | ⭐4 | 2026-12-03 |
| MahanKenway/Pusheen-V2Ray | ⭐3 | 2026-12-03 |
| 2dust/v2rayN | ⭐122031 | 2026-12-03 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6903 | 2026-12-03 |
| Andrejewild/bypass-whitelist-vpn | ⭐2 | 2026-12-03 |
| Andrejewild/youtube-discord-vless-2026 | ⭐2 | 2026-12-03 |
| BROadmin/BROray | ⭐8 | 2026-12-03 |
| Barabama/FreeNodes | ⭐3489 | 2026-12-03 |
| BillBlueInnit/boxpilot-mobile | ⭐5 | 2026-12-03 |
| CNT-Cafe/Public-Configs | ⭐2 | 2026-12-03 |
| CatEacc/vps-xray-runbook | ⭐69 | 2026-12-03 |
| Chain813/deploying-vps-proxy | ⭐5 | 2026-12-03 |
| G1oow/SubBoost-Worker-Lite | ⭐27 | 2026-12-03 |
| GagaNojka228/Hivox | ⭐3 | 2026-12-03 |
| GitHuber-Aegon/Clash | ⭐2 | 2026-12-03 |
| Huibq/TrojanLinks | ⭐549 | 2026-12-03 |
| Jacksunwei/agy-companion | ⭐6 | 2026-12-03 |
| LancelotRar/best-cf-ips | ⭐1766 | 2026-12-03 |
| LancelotRar/free-subs | ⭐141 | 2026-12-03 |
| Leadaxe/LxBox | ⭐811 | 2026-12-03 |
| Leechuihui/FreeHarbor | ⭐2 | 2026-12-03 |
| Lemonochka/keqdroid | ⭐215 | 2026-12-03 |
| MFSGA/Chimera | ⭐5 | 2026-12-03 |
| Mahan-Imanian/tunray | ⭐15 | 2026-12-03 |
| Maskkost93/kizyak-vpn-4.0 | ⭐65 | 2026-12-03 |
| Mistgate/mistgate | ⭐336 | 2026-12-03 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/README→raw.githubusercontent.com`：12703 个节点
- `KillerKingSolo/RealityHop/README→raw.githubusercontent.com`：12339 个节点
- `MaxFreudDrethe/VCC/README→raw.githubusercontent.com`：10558 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：3760 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：3241 个节点
- `Adan03ac/ADAN-V2Ray-Free-Pack/subscription_base64.txt`：2932 个节点
- `SoliSpirit/v2ray-configs/all_configs.txt`：2394 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：2125 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：996 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：766 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：753 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：482 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：360 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：328 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：296 个节点
- `Barabama/FreeNodes/README→gh-proxy.com`：284 个节点
- `DukeMehdi/FreeList-V2ray-Configs/Configs/All-DukeMehdi-Configs.txt`：278 个节点
- `LeilaoMi/AutoMergePublicNodes-Optimized/output/global.yaml`：229 个节点
- `kasesm/Free-Config/all_raw.txt`：181 个节点
- `sakha1370/OpenRay/output/site_access/aistudio_iran_verified.txt`：155 个节点

## 2026-12-02 22:12

### 概览

- 扫描仓库：**108** 个
- 抓取订阅文件：**59** 个
- 原始提取节点：**383514** 条
- 两级去重后（完整链接 + 服务器:端口）：**58845** 条（剔除重复 324669 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 49282、xray 48399、clash 58045、singbox 56281
- 耗时：587 秒

### TCP 延迟分布

- 可达服务器：**0/58826**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**9154** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 58826 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **72** 个仓库在 README 里给出订阅链接，从中提取 **383514** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| KillerKingSolo/RealityHop | 2 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| MaxFreudDrethe/VCC | 6 | 29117 |
| SoliSpirit/v2ray-configs | 5 | 25047 |
| NiREvil/vless | 6 | 19676 |
| DukeMehdi/FreeList-V2ray-Configs | 3 | 19071 |
| MustafaBaqer/VestraNet-Nodes | 6 | 17889 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 1 | 17008 |
| AmazingCoderA/PypsCFG | 6 | 15361 |
| sakha1370/OpenRay | 6 | 12854 |
| aviamastersgh/vpn-free-russia | 4 | 12749 |
| kasesm/Free-Config | 6 | 10312 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5978 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 33833 |
| vmess | 8519 |
| trojan | 7624 |
| ss | 6968 |
| hysteria2 | 1599 |
| ssr | 173 |
| tuic | 103 |
| hysteria | 26 |

### 输出文件

- `v2ray_sub.txt`（49282 条，base64 订阅）
- `xray_sub.txt`（48399 条，base64 订阅）
- `clash_sub.yaml`（58045 个代理）
- `singbox_sub.json`（56281 个 outbound）
- `nodes_uris.txt`（58845 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 68.4 | 70%（44/63） | 1739ms | 381 |
| zhuhaiuk/free-nodes | 61.1 | 52%（68/132） | 825ms | 767 |
| ZendanTeam/SS44-sub | 40.3 | 25%（8/32） | 1200ms | 6480 |
| st0rer/proxy-sub | 32.8 | 25%（41/167） | 2410ms | 1722 |
| HotDrify/drifyconfigs | 31.1 | 19%（6/31） | 2085ms | 183 |
| JHC000abc/ProxyParseForSing-box | 30.5 | 20%（51/249） | 2304ms | 1861 |
| rekt0ro/ProxyRift | 28.0 | 14%（271/1875） | 2021ms | 130439 |
| sakha1370/OpenRay | 27.6 | 4%（111/2771） | 864ms | 790508 |
| 10Dream/sub-mod | 26.0 | 1%（12/1929） | 734ms | 200000 |
| SoliSpirit/v2ray-configs | 25.8 | 5%（3/65） | 1242ms | 100683 |
| igareck/vpn-configs-for-russia | 25.8 | 2%（5/300） | 897ms | 35218 |
| Mehinator/Derafsh | 25.7 | 12%（26/223） | 2082ms | 18500 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分61.2/可用率70%/push0天前)、zhuhaiuk/free-nodes(分57.5/可用率52%/push0天前)、10Dream/sub-mod(分56.8/可用率1%/push0天前)、sakha1370/OpenRay(分55.2/可用率4%/push0天前)、SoliSpirit/v2ray-configs(分55.1/可用率5%/push0天前)、rekt0ro/ProxyRift(分53.2/可用率14%/push0天前)、MaxFreudDrethe/VCC(分52.4/可用率3%/push1天前)、asgharkapk/Sub-Config-Extractor(分51.5/可用率0%/push0天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐686 | 2026-12-02 |
| zhuhaiuk/free-nodes | ⭐480 | 2026-12-02 |
| 10Dream/sub-mod | ⭐24 | 2026-12-02 |
| sakha1370/OpenRay | ⭐257 | 2026-12-02 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-12-02 |
| rekt0ro/ProxyRift | ⭐7 | 2026-12-02 |
| MaxFreudDrethe/VCC | ⭐0 | 2026-12-01 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-12-02 |
| KillerKingSolo/RealityHop | ⭐3 | 2026-12-02 |
| 0xRadikal/Free-v2ray-Configs | ⭐968 | 2026-12-02 |
| AmazingCoderA/PypsCFG | ⭐6 | 2026-12-02 |
| MustafaBaqer/VestraNet-Nodes | ⭐94 | 2026-12-02 |
| Mehinator/Derafsh | ⭐7 | 2026-12-02 |
| MatinGhanbari/v2ray-configs | ⭐725 | 2026-12-02 |
| igareck/vpn-configs-for-russia | ⭐9919 | 2026-12-02 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-12-02 |
| Adan03ac/ADAN-V2Ray-Free-Pack | ⭐0 | 2026-12-01 |
| Edsel-Rahimi/Ariston | ⭐8 | 2026-12-02 |
| jichangx/free-nodes | ⭐273 | 2026-12-02 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐227 | 2026-12-02 |
| aviamastersgh/vpn-free-russia | ⭐91 | 2026-12-02 |
| MahanKenway/Freedom-V2Ray | ⭐125 | 2026-12-02 |
| NiREvil/vless | ⭐1397 | 2026-12-02 |
| rtwo2/FastNodes | ⭐112 | 2026-12-01 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-30 |
| st0rer/proxy-sub | ⭐0 | 2026-12-01 |
| kasesm/Free-Config | ⭐43 | 2026-12-02 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐55 | 2026-12-02 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐47 | 2026-12-02 |
| SoliSpirit/SolVPN | ⭐60 | 2026-12-02 |
| Mai-kun/vless-sub-hub | ⭐3 | 2026-12-01 |
| ShatakVPN/ConfigForge-V2Ray | ⭐397 | 2026-12-02 |
| DarkRoyalty/shnajder-vpn-configs | ⭐13 | 2026-12-01 |
| yy1588133/proxy-pool | ⭐65 | 2026-12-02 |
| whoahaow/rjsxrd | ⭐903 | 2026-12-02 |
| lucas8864/freesub | ⭐4 | 2026-12-02 |
| FLAT447/v2ray-lists | ⭐118 | 2026-12-01 |
| Jump-Internet/FreeSSClashV2rayTrojanSSRShare | ⭐6 | 2026-12-02 |
| HotDrify/drifyconfigs | ⭐11 | 2026-12-01 |
| F0rc3Run/F0rc3Run | ⭐342 | 2026-12-02 |
| Alirewa/V2ray-Configs | ⭐44 | 2026-12-02 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-12-02 |
| zueston/proxy-hub | ⭐3 | 2026-12-01 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-12-02 |
| OgdenThomas/freesub | ⭐34 | 2026-12-02 |
| TG-NAV/clashnode | ⭐44 | 2026-12-02 |
| LeilaoMi/AutoMergePublicNodes-Optimized | ⭐59 | 2026-12-02 |
| FanchangWang/clash_config | ⭐12 | 2026-12-01 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-12-02 |
| K0033/clashfree | ⭐15 | 2026-12-02 |
| K0033/v2rayfree | ⭐24 | 2026-12-02 |
| snakem982/proxypool | ⭐2308 | 2026-12-02 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-12-02 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-12-02 |
| hysteria350/free-jichang | ⭐75 | 2026-12-02 |
| MohammadBahemmat/V2ray-Collector | ⭐99 | 2026-12-02 |
| Mahdi0024/ProxyCollector | ⭐332 | 2026-12-02 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-12-02 |
| MahanKenway/Pusheen-V2Ray | ⭐3 | 2026-12-02 |
| Andrejewild/vless-free-keys-russia | ⭐4 | 2026-12-02 |
| Komeiji6/Clash-config | ⭐3 | 2026-12-02 |
| WhiteDNS/WhiteVPN | ⭐420 | 2026-12-02 |
| Idolvpn/Automate-V2ray-Config-Collector | ⭐17 | 2026-12-02 |
| 029danio/jichangfree | ⭐164 | 2026-12-02 |
| 1000ttank/free-vpn-clash-aggregator | ⭐8 | 2026-12-02 |
| 12errh/freepi-proxy | ⭐3 | 2026-12-02 |
| 2dust/v2rayN | ⭐121956 | 2026-12-02 |
| 4n0nymou3/multi-proxy-config-fetcher | ⭐113 | 2026-12-02 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6899 | 2026-12-02 |
| AlexMyln/netcraze-xray-routerkit | ⭐3 | 2026-12-02 |
| Ars1027/astrbot_plugin_twitter | ⭐50 | 2026-12-02 |
| BillBlueInnit/boxpilot | ⭐7 | 2026-12-02 |
| CCSH/IPTV | ⭐587 | 2026-12-02 |
| CMMUU/serylane | ⭐45 | 2026-12-02 |
| CatEacc/vps-clash-runbook | ⭐3 | 2026-12-02 |
| CatEacc/vps-singbox-runbook | ⭐35 | 2026-12-02 |
| CatEacc/vps-xray-runbook | ⭐57 | 2026-12-02 |
| DarknessShade/Masque-Generator | ⭐60 | 2026-12-02 |
| Dushnilin/tachyon-proxy | ⭐43 | 2026-12-02 |
| Egor051/vpnbot | ⭐7 | 2026-12-02 |
| Huibq/TrojanLinks | ⭐549 | 2026-12-02 |
| KH-Danial/my.vtoray.con | ⭐4 | 2026-12-02 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-12-02 |
| LancelotRar/best-cf-ips | ⭐1766 | 2026-12-02 |
| LancelotRar/free-subs | ⭐141 | 2026-12-02 |
| Leadaxe/LxBox | ⭐809 | 2026-12-02 |
| Lemonochka/keqdroid | ⭐214 | 2026-12-02 |
| LoneKingCode/free-proxy-db | ⭐44 | 2026-12-02 |
| MFSGA/Chimera | ⭐5 | 2026-12-02 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-12-02 |
| Mistgate/mistgate | ⭐334 | 2026-12-02 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-12-02 |
| Mr-Meshky/vify | ⭐61 | 2026-12-02 |
| NanoCloud-Release/NanoCloud | ⭐118 | 2026-12-02 |
| OpenNetCN/clash | ⭐671 | 2026-12-02 |
| PavelLizunov/VPNRouter | ⭐9 | 2026-12-02 |
| Romaxa55/MegaV_Public | ⭐110 | 2026-12-02 |
| Rxflex/BedolagaBD | ⭐81 | 2026-12-02 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-12-02 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-12-02 |
| T3stAcc/V2Ray | ⭐19 | 2026-12-02 |
| TG-NAV/nodeshare | ⭐87 | 2026-12-02 |
| TelegaVPN/free-vpn-keys | ⭐16 | 2026-12-02 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-12-02 |
| V2RayRoot/V2RayConfig | ⭐178 | 2026-12-02 |
| WLget/V2ray_free | ⭐76 | 2026-12-02 |
| WUXM5/AuthBaton | ⭐6 | 2026-12-02 |
| XVSVTsama/XVSVT-Clash-Config | ⭐29 | 2026-12-02 |

### 节点来源分布（去重后，前 20）

- `KillerKingSolo/RealityHop/README→raw.githubusercontent.com`：14655 个节点
- `rtwo2/FastNodes/README→raw.githubusercontent.com`：12530 个节点
- `MaxFreudDrethe/VCC/README→raw.githubusercontent.com`：9059 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：7099 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：3608 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/Surfboardv2ray/TGParse/mixed.yaml`：2679 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：2096 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：1002 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：622 个节点
- `NiREvil/vless/README→raw.githubusercontent.com`：612 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/vless.txt`：583 个节点
- `Adan03ac/ADAN-V2Ray-Free-Pack/subscription_base64.txt`：458 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/vmess.txt`：421 个节点
- `MustafaBaqer/VestraNet-Nodes/subscriptions/mix-base64.txt`：416 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：394 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：324 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：296 个节点
- `MatinGhanbari/v2ray-configs/subscriptions/v2ray/subs/sub2.txt`：180 个节点
- `kasesm/Free-Config/vless_raw.txt`：176 个节点
- `LoneKingCode/free-proxy-db/proxies/all.txt`：175 个节点

## 2026-12-01 22:09

### 概览

- 扫描仓库：**68** 个
- 抓取订阅文件：**46** 个
- 原始提取节点：**328059** 条
- 两级去重后（完整链接 + 服务器:端口）：**67218** 条（剔除重复 260841 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 56411、xray 55082、clash 66423、singbox 64445
- 耗时：398 秒

### TCP 延迟分布

- 可达服务器：**0/67197**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**10215** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 67197 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **54** 个仓库在 README 里给出订阅链接，从中提取 **328059** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| DarkRoyalty/shnajder-vpn-configs | 6 | 40000 |
| Edsel-Rahimi/Ariston | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| MaxFreudDrethe/VCC | 6 | 25721 |
| SoliSpirit/v2ray-configs | 5 | 24939 |
| DukeMehdi/FreeList-V2ray-Configs | 3 | 16919 |
| AmazingCoderA/PypsCFG | 6 | 16054 |
| Adan03ac/ADAN-V2Ray-Free-Pack | 1 | 14791 |
| aviamastersgh/vpn-free-russia | 4 | 14016 |
| sakha1370/OpenRay | 6 | 12346 |
| kasesm/Free-Config | 6 | 9812 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5846 |
| Andy181-github/Autoscrapefreenodes | 6 | 3995 |
| rekt0ro/ProxyRift | 6 | 3538 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 27876 |
| ss | 21110 |
| vmess | 7145 |
| trojan | 7094 |
| hysteria2 | 2965 |
| ssr | 886 |
| tuic | 98 |
| hysteria | 44 |

### 输出文件

- `v2ray_sub.txt`（56411 条，base64 订阅）
- `xray_sub.txt`（55082 条，base64 订阅）
- `clash_sub.yaml`（66423 个代理）
- `singbox_sub.json`（64445 个 outbound）
- `nodes_uris.txt`（67218 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 73.8 | 71%（40/56） | 1023ms | 369 |
| zhuhaiuk/free-nodes | 59.1 | 56%（66/119） | 1629ms | 743 |
| st0rer/proxy-sub | 43.2 | 32%（45/142） | 1502ms | 1228 |
| ZendanTeam/SS44-sub | 34.4 | 14%（9/63） | 933ms | 5666 |
| HotDrify/drifyconfigs | 31.1 | 19%（6/31） | 2085ms | 137 |
| lucas8864/freesub | 30.5 | 14%（39/272） | 1593ms | 11499 |
| JHC000abc/ProxyParseForSing-box | 30.5 | 20%（51/249） | 2304ms | 1749 |
| jichangx/free-nodes | 29.1 | 16%（149/935） | 2008ms | 7985 |
| rekt0ro/ProxyRift | 28.0 | 13%（265/2022） | 1855ms | 123609 |
| 0xRadikal/Free-v2ray-Configs | 27.8 | 16%（76/485） | 2205ms | 450130 |
| Mehinator/Derafsh | 26.4 | 11%（25/225） | 1899ms | 17500 |
| sakha1370/OpenRay | 25.2 | 3%（121/3611） | 1192ms | 764800 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分63.3/可用率71%/push0天前)、zhuhaiuk/free-nodes(分56.2/可用率56%/push0天前)、rtwo2/FastNodes(分55.2/可用率0%/push0天前)、rekt0ro/ProxyRift(分53.5/可用率13%/push0天前)、MaxFreudDrethe/VCC(分53.2/可用率0%/push0天前)、10Dream/sub-mod(分51.1/可用率1%/push1天前)、sakha1370/OpenRay(分50.4/可用率3%/push1天前)、AmazingCoderA/PypsCFG(分49.7/可用率0%/push0天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐683 | 2026-12-01 |
| zhuhaiuk/free-nodes | ⭐478 | 2026-12-01 |
| rtwo2/FastNodes | ⭐112 | 2026-12-01 |
| 10Dream/sub-mod | ⭐24 | 2026-12-01 |
| sakha1370/OpenRay | ⭐257 | 2026-12-01 |
| rekt0ro/ProxyRift | ⭐7 | 2026-12-01 |
| MaxFreudDrethe/VCC | ⭐0 | 2026-12-01 |
| aviamastersgh/vpn-free-russia | ⭐90 | 2026-12-01 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-12-01 |
| st0rer/proxy-sub | ⭐0 | 2026-12-01 |
| 0xRadikal/Free-v2ray-Configs | ⭐962 | 2026-12-01 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-12-01 |
| kasesm/Free-Config | ⭐43 | 2026-12-01 |
| Mehinator/Derafsh | ⭐6 | 2026-12-01 |
| lucas8864/freesub | ⭐4 | 2026-12-01 |
| jichangx/free-nodes | ⭐273 | 2026-12-01 |
| whoahaow/rjsxrd | ⭐902 | 2026-12-01 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-12-01 |
| Adan03ac/ADAN-V2Ray-Free-Pack | ⭐0 | 2026-12-01 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-12-01 |
| FLAT447/v2ray-lists | ⭐118 | 2026-12-01 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-30 |
| HotDrify/drifyconfigs | ⭐11 | 2026-12-01 |
| zueston/proxy-hub | ⭐3 | 2026-12-01 |
| Mai-kun/vless-sub-hub | ⭐3 | 2026-12-01 |
| FanchangWang/clash_config | ⭐12 | 2026-12-01 |
| V2HUBIR/V2HUBIR-Free-V2Ray-Configs-free-Sub | ⭐1 | 2026-12-01 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-12-01 |
| F0rc3Run/F0rc3Run | ⭐341 | 2026-12-01 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-12-01 |
| Agumuzi/crhopper | ⭐1 | 2026-12-01 |
| BIN-Network/Free-VPN-Configs | ⭐1 | 2026-12-01 |
| igareck/vpn-configs-for-russia | ⭐9903 | 2026-12-01 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-12-01 |
| MohammadBahemmat/V2ray-Collector | ⭐98 | 2026-12-01 |
| snakem982/proxypool | ⭐2304 | 2026-12-01 |
| Andrejewild/megavpn-russia-official | ⭐2 | 2026-12-01 |
| hysteria350/free-jichang | ⭐75 | 2026-12-01 |
| nichecer/clash-node-share | ⭐1 | 2026-12-01 |
| Andrejewild/vless-free-keys-russia | ⭐4 | 2026-12-01 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-12-01 |
| Mahdi0024/ProxyCollector | ⭐332 | 2026-12-01 |
| VPNLK-online/VPNLK.online | ⭐1 | 2026-12-01 |
| 029danio/jichangfree | ⭐164 | 2026-12-01 |
| 1000ttank/free-vpn-clash-aggregator | ⭐7 | 2026-12-01 |
| 1157457050/ClashConfig | ⭐0 | 2026-12-01 |
| 2dust/v2rayN | ⭐121878 | 2026-12-01 |
| 4n0nymou3/multi-proxy-config-fetcher | ⭐112 | 2026-12-01 |
| 7Sageer/sublink-worker | ⭐5644 | 2026-12-01 |
| AbbeyMcDermotts/55--miaona-jichang | ⭐0 | 2026-12-01 |
| AbbeyMcDermotts/56--666-jichang | ⭐0 | 2026-12-01 |
| AdamWilliam69/nowhere- | ⭐27 | 2026-12-01 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6895 | 2026-12-01 |
| Alirewa/V2ray-Configs | ⭐44 | 2026-12-01 |
| Andrejewild/youtube-discord-vless-2026 | ⭐2 | 2026-12-01 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-12-01 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-12-01 |
| BROadmin/BROray | ⭐8 | 2026-12-01 |
| BX-Team/Nyx | ⭐29 | 2026-12-01 |
| Banten-IT-Solutions/BITS-VPN-Cloudflare | ⭐31 | 2026-12-01 |
| CB-X2-Jun/verified-v2ray-lists | ⭐2 | 2026-12-01 |
| CCSH/IPTV | ⭐585 | 2026-12-01 |
| DaMistic727/Bob-auto-xray | ⭐17 | 2026-12-01 |
| DarkRoyalty/shnajder-vpn-configs | ⭐13 | 2026-12-01 |
| DiningFactory/panda-vpn-pro | ⭐18514 | 2026-12-01 |
| DroidProger/XrayKeyParser | ⭐8 | 2026-12-01 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐226 | 2026-12-01 |
| Edsel-Rahimi/Ariston | ⭐8 | 2026-12-01 |

### 节点来源分布（去重后，前 20）

- `Edsel-Rahimi/Ariston/README→raw.githubusercontent.com`：22301 个节点
- `MaxFreudDrethe/VCC/README→raw.githubusercontent.com`：15607 个节点
- `rtwo2/FastNodes/README→raw.githubusercontent.com`：11888 个节点
- `DarkRoyalty/shnajder-vpn-configs/githubmirror/2.txt`：4161 个节点
- `DarkRoyalty/shnajder-vpn-configs/README→raw.githubusercontent.com`：3212 个节点
- `10Dream/sub-mod/sub/base64/mix.txt`：2899 个节点
- `SoliSpirit/v2ray-configs/Protocols/vmess.txt`：1503 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：1102 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：803 个节点
- `Alirewa/V2ray-Configs/config.txt`：717 个节点
- `Adan03ac/ADAN-V2Ray-Free-Pack/subscription_base64.txt`：602 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：387 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：313 个节点
- `DukeMehdi/FreeList-V2ray-Configs/Configs/All-DukeMehdi-Configs.txt`：260 个节点
- `kasesm/Free-Config/vless_raw.txt`：258 个节点
- `DarkRoyalty/shnajder-vpn-configs/githubmirror/1.txt`：128 个节点
- `AmazingCoderA/PypsCFG/output/LiteWhiteList.txt`：108 个节点
- `Andy181-github/Autoscrapefreenodes/artifacts/subs/mihomo.yaml`：96 个节点
- `Agumuzi/crhopper/CR-Hopper.txt`：89 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：55 个节点

## 2026-11-30 21:12

### 概览

- 扫描仓库：**68** 个
- 抓取订阅文件：**31** 个
- 原始提取节点：**151466** 条
- 两级去重后（完整链接 + 服务器:端口）：**48658** 条（剔除重复 102808 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 33569、xray 35036、clash 47943、singbox 46448
- 耗时：380 秒

### TCP 延迟分布

- 可达服务器：**0/48647**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2083** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 48647 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **42** 个仓库在 README 里给出订阅链接，从中提取 **151466** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| sakha1370/OpenRay | 6 | 12818 |
| AmazingCoderA/PypsCFG | 6 | 12125 |
| aviamastersgh/vpn-free-russia | 4 | 11778 |
| kasesm/Free-Config | 6 | 9594 |
| Barabama/FreeNodes | 6 | 5488 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5102 |
| rekt0ro/ProxyRift | 6 | 3002 |
| whoahaow/rjsxrd | 6 | 2458 |
| YawStar/Proxy-Hunter | 6 | 1926 |
| lucas8864/freesub | 6 | 1263 |
| yy1588133/proxy-pool | 4 | 1142 |
| F0rc3Run/F0rc3Run | 6 | 1096 |
| jichangx/free-nodes | 2 | 732 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 30902 |
| trojan | 7069 |
| ss | 6061 |
| vmess | 3332 |
| hysteria2 | 1097 |
| tuic | 108 |
| ssr | 55 |
| hysteria | 34 |

### 输出文件

- `v2ray_sub.txt`（33569 条，base64 订阅）
- `xray_sub.txt`（35036 条，base64 订阅）
- `clash_sub.yaml`（47943 个代理）
- `singbox_sub.json`（46448 个 outbound）
- `nodes_uris.txt`（48658 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 69.2 | 66%（37/56） | 1185ms | 357 |
| zhuhaiuk/free-nodes | 48.3 | 42%（46/109） | 1872ms | 707 |
| st0rer/proxy-sub | 40.6 | 35%（38/108） | 2345ms | 815 |
| ZendanTeam/SS44-sub | 33.2 | 12%（7/61） | 802ms | 4842 |
| JHC000abc/ProxyParseForSing-box | 32.9 | 22%（45/208） | 2030ms | 1627 |
| HamoonSoleimani/Pr0xySh4rk | 29.2 | 15%（11/73） | 1902ms | 7336 |
| jichangx/free-nodes | 29.2 | 16%（141/903） | 1953ms | 6592 |
| 0xRadikal/Free-v2ray-Configs | 27.7 | 14%（64/469） | 1967ms | 437436 |
| lucas8864/freesub | 27.6 | 13%（35/267） | 1932ms | 7371 |
| WhiteDNS/WhiteVPN | 26.6 | 38%（19/50） | -ms | 632 |
| rekt0ro/ProxyRift | 25.3 | 10%（204/2064） | 1945ms | 115839 |
| Mehinator/Derafsh | 24.4 | 8%（19/225） | 1919ms | 16500 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分57.2/可用率66%/push1天前)、rtwo2/FastNodes(分51.2/可用率0%/push1天前)、sakha1370/OpenRay(分49.9/可用率3%/push1天前)、aviamastersgh/vpn-free-russia(分49.5/可用率0%/push1天前)、rekt0ro/ProxyRift(分47.9/可用率10%/push1天前)、zhuhaiuk/free-nodes(分46.8/可用率42%/push1天前)、0xRadikal/Free-v2ray-Configs(分44.9/可用率14%/push1天前)、Mehinator/Derafsh(分42.6/可用率8%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐683 | 2026-11-30 |
| sakha1370/OpenRay | ⭐257 | 2026-11-30 |
| aviamastersgh/vpn-free-russia | ⭐89 | 2026-11-30 |
| rekt0ro/ProxyRift | ⭐7 | 2026-11-30 |
| rtwo2/FastNodes | ⭐112 | 2026-11-29 |
| zhuhaiuk/free-nodes | ⭐478 | 2026-11-30 |
| 0xRadikal/Free-v2ray-Configs | ⭐957 | 2026-11-30 |
| Mehinator/Derafsh | ⭐6 | 2026-11-30 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-30 |
| FLAT447/v2ray-lists | ⭐118 | 2026-11-30 |
| whoahaow/rjsxrd | ⭐901 | 2026-11-30 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-30 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-29 |
| kasesm/Free-Config | ⭐43 | 2026-11-30 |
| jichangx/free-nodes | ⭐266 | 2026-11-28 |
| FanchangWang/clash_config | ⭐12 | 2026-11-30 |
| F0rc3Run/F0rc3Run | ⭐341 | 2026-11-30 |
| yy1588133/proxy-pool | ⭐64 | 2026-11-30 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-30 |
| st0rer/proxy-sub | ⭐0 | 2026-11-27 |
| MohammadBahemmat/V2ray-Collector | ⭐98 | 2026-11-30 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-30 |
| Barabama/FreeNodes | ⭐3468 | 2026-11-29 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-27 |
| snakem982/proxypool | ⭐2301 | 2026-11-30 |
| hysteria350/free-jichang | ⭐75 | 2026-11-30 |
| lucas8864/freesub | ⭐4 | 2026-11-27 |
| igareck/vpn-configs-for-russia | ⭐9884 | 2026-11-30 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-11-30 |
| HotDrify/drifyconfigs | ⭐11 | 2026-11-30 |
| 10Dream/sub-mod | ⭐24 | 2026-11-30 |
| crashgfw/free-airport-nodes | ⭐314 | 2026-11-30 |
| 2dust/v2rayN | ⭐121798 | 2026-11-30 |
| AandStep/ResultV | ⭐83 | 2026-11-30 |
| Abao130/jichangtizi-tuijian | ⭐1415 | 2026-11-30 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6894 | 2026-11-30 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-30 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-30 |
| CCSH/IPTV | ⭐581 | 2026-11-30 |
| CatEacc/vps-singbox-runbook | ⭐35 | 2026-11-30 |
| CatEacc/vps-xray-runbook | ⭐52 | 2026-11-30 |
| Egor051/vpnbot | ⭐7 | 2026-11-30 |
| G1oow/SubBoost-Worker-Lite | ⭐23 | 2026-11-30 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-30 |
| LancelotRar/free-subs | ⭐139 | 2026-11-30 |
| Leadaxe/LxBox | ⭐805 | 2026-11-30 |
| MFSGA/Chimera | ⭐5 | 2026-11-30 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-11-30 |
| Mistgate/mistgate | ⭐333 | 2026-11-30 |
| Mr-Meshky/vify | ⭐61 | 2026-11-30 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-30 |
| OpenNetCN/clash | ⭐669 | 2026-11-30 |
| PavelLizunov/VPNRouter | ⭐9 | 2026-11-30 |
| Romaxa55/MegaV_Public | ⭐110 | 2026-11-30 |
| Rxflex/BedolagaBD | ⭐74 | 2026-11-30 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-11-30 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-30 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-30 |
| TelegaVPN/free-vpn-keys | ⭐15 | 2026-11-30 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-30 |
| V2RayRoot/V2RayConfig | ⭐178 | 2026-11-30 |
| Voya9e/Clash-meta-Config | ⭐5 | 2026-11-30 |
| XVSVTsama/XVSVT-Clash-Config | ⭐27 | 2026-11-30 |
| YuanDevTeam/OneXray | ⭐885 | 2026-11-30 |
| ZeroDeng01/sublinkPro | ⭐1775 | 2026-11-30 |
| abshare3/abshare3.github.io | ⭐352 | 2026-11-30 |
| bq2015/FreeProxies | ⭐955 | 2026-11-30 |
| bujiwa/vpn | ⭐198 | 2026-11-30 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/README→raw.githubusercontent.com`：35745 个节点
- `10Dream/sub-mod/sub/base64/mix.txt`：9149 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：734 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：655 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：609 个节点
- `AmazingCoderA/PypsCFG/output/merged_all.txt`：486 个节点
- `kasesm/Free-Config/vless_raw.txt`：305 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：186 个节点
- `rekt0ro/ProxyRift/subscriptions/all-base64.txt`：154 个节点
- `Barabama/FreeNodes/nodes/nodev2ray.txt`：125 个节点
- `Barabama/FreeNodes/nodes/clashmeta.txt`：118 个节点
- `crashgfw/free-airport-nodes/README→ndxy.fn0821.xyz`：44 个节点
- `yy1588133/proxy-pool/v2ray.txt`：42 个节点
- `0xRadikal/Free-v2ray-Configs/verified/clash.yaml`：34 个节点
- `st0rer/proxy-sub/clash.yaml`：21 个节点
- `FLAT447/v2ray-lists/BLACK_LTE.txt`：19 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-all.txt`：19 个节点
- `aviamastersgh/vpn-free-russia/verified_configs.txt`：19 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：18 个节点
- `FanchangWang/clash_config/dist/config.yaml`：17 个节点

## 2026-11-29 21:11

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**34** 个
- 原始提取节点：**173333** 条
- 两级去重后（完整链接 + 服务器:端口）：**52427** 条（剔除重复 120906 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 38162、xray 38725、clash 51669、singbox 50418
- 耗时：289 秒

### TCP 延迟分布

- 可达服务器：**0/52405**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2926** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 52405 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **49** 个仓库在 README 里给出订阅链接，从中提取 **173333** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 6 | 40000 |
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24737 |
| sakha1370/OpenRay | 6 | 12685 |
| aviamastersgh/vpn-free-russia | 4 | 12046 |
| shabane/kamaji | 6 | 10908 |
| Barabama/FreeNodes | 6 | 5488 |
| 0xRadikal/Free-v2ray-Configs | 6 | 3972 |
| kasesm/Free-Config | 6 | 3882 |
| rekt0ro/ProxyRift | 6 | 2648 |
| zueston/proxy-hub | 5 | 2608 |
| whoahaow/rjsxrd | 6 | 2041 |
| MohammadBahemmat/V2ray-Collector | 6 | 1930 |
| YawStar/Proxy-Hunter | 6 | 1890 |
| yy1588133/proxy-pool | 4 | 1350 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 29267 |
| trojan | 7284 |
| ss | 7201 |
| vmess | 7191 |
| hysteria2 | 1287 |
| tuic | 110 |
| ssr | 57 |
| hysteria | 30 |

### 输出文件

- `v2ray_sub.txt`（38162 条，base64 订阅）
- `xray_sub.txt`（38725 条，base64 订阅）
- `clash_sub.yaml`（51669 个代理）
- `singbox_sub.json`（50418 个 outbound）
- `nodes_uris.txt`（52427 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 61.5 | 53%（28/53） | 914ms | 345 |
| st0rer/proxy-sub | 44.2 | 41%（31/76） | 2385ms | 677 |
| zhuhaiuk/free-nodes | 40.7 | 35%（32/92） | 2272ms | 683 |
| JHC000abc/ProxyParseForSing-box | 33.7 | 23%（21/90） | 2098ms | 1505 |
| ZendanTeam/SS44-sub | 33.5 | 10%（4/41） | 555ms | 4051 |
| HamoonSoleimani/Pr0xySh4rk | 31.4 | 18%（13/72） | 1882ms | 6953 |
| lucas8864/freesub | 29.6 | 13%（29/223） | 1591ms | 4926 |
| jichangx/free-nodes | 29.0 | 18%（123/687） | 2253ms | 5154 |
| 0xRadikal/Free-v2ray-Configs | 26.8 | 19%（63/335） | 2720ms | 427777 |
| Mehinator/Derafsh | 26.7 | 7%（10/139） | 1393ms | 15500 |
| FLAT447/v2ray-lists | 26.7 | 9%（23/267） | 1545ms | 13778 |
| WhiteDNS/WhiteVPN | 26.6 | 38%（19/50） | -ms | 614 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分53.9/可用率53%/push1天前)、sakha1370/OpenRay(分51.3/可用率2%/push1天前)、rtwo2/FastNodes(分51.2/可用率0%/push1天前)、aviamastersgh/vpn-free-russia(分47.5/可用率0%/push1天前)、kasesm/Free-Config(分47.4/可用率0%/push1天前)、rekt0ro/ProxyRift(分47.3/可用率9%/push1天前)、0xRadikal/Free-v2ray-Configs(分44.8/可用率19%/push1天前)、FLAT447/v2ray-lists(分42.9/可用率9%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐680 | 2026-11-29 |
| sakha1370/OpenRay | ⭐257 | 2026-11-29 |
| rtwo2/FastNodes | ⭐112 | 2026-11-29 |
| aviamastersgh/vpn-free-russia | ⭐88 | 2026-11-29 |
| kasesm/Free-Config | ⭐43 | 2026-11-29 |
| rekt0ro/ProxyRift | ⭐7 | 2026-11-29 |
| 0xRadikal/Free-v2ray-Configs | ⭐952 | 2026-11-29 |
| Mehinator/Derafsh | ⭐6 | 2026-11-29 |
| FLAT447/v2ray-lists | ⭐118 | 2026-11-29 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-29 |
| zhuhaiuk/free-nodes | ⭐474 | 2026-11-29 |
| whoahaow/rjsxrd | ⭐900 | 2026-11-29 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-11-29 |
| Barabama/FreeNodes | ⭐3468 | 2026-11-29 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-29 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-28 |
| igareck/vpn-configs-for-russia | ⭐9869 | 2026-11-29 |
| st0rer/proxy-sub | ⭐0 | 2026-11-27 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-27 |
| AzadNetCH/Clash | ⭐464 | 2026-11-29 |
| lucas8864/freesub | ⭐4 | 2026-11-27 |
| F0rc3Run/F0rc3Run | ⭐340 | 2026-11-29 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-29 |
| yy1588133/proxy-pool | ⭐64 | 2026-11-29 |
| MohammadBahemmat/V2ray-Collector | ⭐98 | 2026-11-29 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-26 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-29 |
| jichangx/free-nodes | ⭐266 | 2026-11-26 |
| snakem982/proxypool | ⭐2301 | 2026-11-29 |
| hysteria350/free-jichang | ⭐75 | 2026-11-29 |
| grisha-seleznev/free-vless-keys-russia | ⭐6 | 2026-11-29 |
| shabane/kamaji | ⭐174 | 2026-11-28 |
| zueston/proxy-hub | ⭐2 | 2026-11-27 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-29 |
| WhiteDNS/WhiteVPN | ⭐406 | 2026-11-27 |
| AdamWilliam69/nowhere- | ⭐27 | 2026-11-29 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6894 | 2026-11-29 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-29 |
| CCSH/IPTV | ⭐579 | 2026-11-29 |
| CatEacc/vps-singbox-runbook | ⭐35 | 2026-11-29 |
| CatEacc/vps-xray-runbook | ⭐50 | 2026-11-29 |
| DiningFactory/panda-vpn-pro | ⭐18440 | 2026-11-29 |
| Dokoyamo-Lisa/Meridian | ⭐25 | 2026-11-29 |
| Dushnilin/tachyon-proxy | ⭐41 | 2026-11-29 |
| JohnWatsoon/WatTunnel | ⭐153 | 2026-11-29 |
| Jsnzkpg/Jsnzkpg | ⭐4454 | 2026-11-29 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-29 |
| LancelotRar/free-subs | ⭐139 | 2026-11-29 |
| Leadaxe/LxBox | ⭐805 | 2026-11-29 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-11-29 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-29 |
| Mr-Meshky/vify | ⭐61 | 2026-11-29 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-29 |
| OpenNetCN/clash | ⭐669 | 2026-11-29 |
| Phoenix15049/Phi2ray | ⭐6 | 2026-11-29 |
| RikkaSaiko1/clash_config | ⭐9 | 2026-11-29 |
| Romaxa55/MegaV_Public | ⭐110 | 2026-11-29 |
| Rxflex/BedolagaBD | ⭐70 | 2026-11-29 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-11-29 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-29 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-29 |
| TelegaVPN/free-vpn-keys | ⭐15 | 2026-11-29 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-29 |
| V2RayRoot/V2RayConfig | ⭐178 | 2026-11-29 |
| XVSVTsama/XVSVT-Clash-Config | ⭐27 | 2026-11-29 |
| YuanDevTeam/OneXray | ⭐881 | 2026-11-29 |
| abshare/abshare.github.io | ⭐1136 | 2026-11-29 |
| abshare3/abshare3.github.io | ⭐352 | 2026-11-29 |
| aimalygin/xray-rust | ⭐57 | 2026-11-29 |
| animeshkundu/github-router | ⭐6 | 2026-11-29 |
| bq2015/FreeProxies | ⭐952 | 2026-11-29 |
| chaishpish/free_server_v2ray | ⭐8 | 2026-11-29 |
| chenwr727/ShortDeck | ⭐259 | 2026-11-29 |
| clashbest/clashbest.github.io | ⭐7 | 2026-11-29 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-29 |
| clashstash/clashstash.github.io | ⭐10 | 2026-11-29 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐327 | 2026-11-29 |
| clashv2ray-hub/clashv2rayshare | ⭐7 | 2026-11-29 |
| crossxx-labs/free-proxy | ⭐1882 | 2026-11-29 |
| currycan/sb-xray | ⭐16 | 2026-11-29 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/README→raw.githubusercontent.com`：36996 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：4872 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：2867 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：1725 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1316 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：1006 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs.txt`：576 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：434 个节点
- `kasesm/Free-Config/vless_raw.txt`：340 个节点
- `Barabama/FreeNodes/nodes/nodev2ray.txt`：287 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：274 个节点
- `Barabama/FreeNodes/nodes/clashmeta.txt`：200 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：184 个节点
- `jichangx/free-nodes/README→raw.githubusercontent.com`：152 个节点
- `yy1588133/proxy-pool/v2ray.txt`：144 个节点
- `aviamastersgh/vpn-free-russia/verified_configs.txt`：142 个节点
- `sakha1370/OpenRay/output/site_access/aistudio_iran_verified.txt`：94 个节点
- `lucas8864/freesub/output/v2ray.txt`：92 个节点
- `MohammadBahemmat/V2ray-Collector/servers/vless_servers.txt`：60 个节点
- `Mehinator/Derafsh/derafsh_sub.txt`：58 个节点

## 2026-11-28 21:11

### 概览

- 扫描仓库：**68** 个
- 抓取订阅文件：**36** 个
- 原始提取节点：**209458** 条
- 两级去重后（完整链接 + 服务器:端口）：**35697** 条（剔除重复 173761 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 26237、xray 27539、clash 35246、singbox 34253
- 耗时：297 秒

### TCP 延迟分布

- 可达服务器：**0/35671**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**3574** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 35671 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **46** 个仓库在 README 里给出订阅链接，从中提取 **209458** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 6 | 40000 |
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24498 |
| sakha1370/OpenRay | 6 | 14671 |
| shabane/kamaji | 6 | 10908 |
| aviamastersgh/vpn-free-russia | 4 | 10363 |
| 0xRadikal/Free-v2ray-Configs | 6 | 3993 |
| kasesm/Free-Config | 6 | 3882 |
| Barabama/FreeNodes | 6 | 3842 |
| rekt0ro/ProxyRift | 6 | 2778 |
| YawStar/Proxy-Hunter | 6 | 1924 |
| zueston/proxy-hub | 5 | 1908 |
| MohammadBahemmat/V2ray-Collector | 6 | 1703 |
| lucas8864/freesub | 6 | 1410 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 18029 |
| vmess | 6146 |
| ss | 6070 |
| trojan | 4392 |
| hysteria2 | 925 |
| tuic | 71 |
| ssr | 39 |
| hysteria | 25 |

### 输出文件

- `v2ray_sub.txt`（26237 条，base64 订阅）
- `xray_sub.txt`（27539 条，base64 订阅）
- `clash_sub.yaml`（35246 个代理）
- `singbox_sub.json`（34253 个 outbound）
- `nodes_uris.txt`（35693 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 57.3 | 49%（26/53） | 1170ms | 333 |
| zhuhaiuk/free-nodes | 42.0 | 35%（28/79） | 2123ms | 658 |
| st0rer/proxy-sub | 41.8 | 32%（23/73） | 1713ms | 545 |
| WhiteDNS/WhiteVPN | 41.6 | 59%（19/32） | -ms | 594 |
| jichangx/free-nodes | 35.1 | 20%（164/828） | 1465ms | 3775 |
| 0xRadikal/Free-v2ray-Configs | 33.7 | 17%（56/322） | 1421ms | 420017 |
| HamoonSoleimani/Pr0xySh4rk | 31.7 | 23%（18/79） | 2381ms | 6581 |
| JHC000abc/ProxyParseForSing-box | 29.0 | 17%（22/129） | 2166ms | 1388 |
| ZendanTeam/SS44-sub | 27.9 | 10%（5/51） | 1487ms | 3252 |
| grisha-seleznev/free-vless-keys-russia | 27.8 | 15%（11/75） | 2076ms | 928 |
| rekt0ro/ProxyRift | 26.1 | 11%（226/2134） | 1882ms | 103999 |
| FLAT447/v2ray-lists | 25.7 | 8%（20/246） | 1668ms | 13528 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分47.7/可用率49%/push2天前)、rtwo2/FastNodes(分47.4/可用率0%/push2天前)、sakha1370/OpenRay(分46.1/可用率2%/push2天前)、0xRadikal/Free-v2ray-Configs(分44.4/可用率17%/push2天前)、rekt0ro/ProxyRift(分44.0/可用率11%/push2天前)、kasesm/Free-Config(分43.6/可用率0%/push2天前)、whoahaow/rjsxrd(分43.1/可用率3%/push1天前)、st0rer/proxy-sub(分42.8/可用率32%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐678 | 2026-11-28 |
| rtwo2/FastNodes | ⭐112 | 2026-11-28 |
| sakha1370/OpenRay | ⭐256 | 2026-11-28 |
| 0xRadikal/Free-v2ray-Configs | ⭐946 | 2026-11-28 |
| rekt0ro/ProxyRift | ⭐7 | 2026-11-28 |
| kasesm/Free-Config | ⭐43 | 2026-11-28 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-28 |
| whoahaow/rjsxrd | ⭐896 | 2026-11-28 |
| zhuhaiuk/free-nodes | ⭐470 | 2026-11-28 |
| FLAT447/v2ray-lists | ⭐116 | 2026-11-28 |
| 10Dream/sub-mod | ⭐24 | 2026-11-28 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-28 |
| SoliSpirit/v2ray-configs | ⭐654 | 2026-11-28 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-28 |
| st0rer/proxy-sub | ⭐0 | 2026-11-27 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-28 |
| aviamastersgh/vpn-free-russia | ⭐86 | 2026-11-28 |
| jichangx/free-nodes | ⭐266 | 2026-11-26 |
| WhiteDNS/WhiteVPN | ⭐406 | 2026-11-27 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-27 |
| Areral/ScarletDevil | ⭐16 | 2026-11-28 |
| Mehinator/Derafsh | ⭐6 | 2026-11-26 |
| F0rc3Run/F0rc3Run | ⭐340 | 2026-11-28 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-26 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-28 |
| MohammadBahemmat/V2ray-Collector | ⭐97 | 2026-11-28 |
| shabane/kamaji | ⭐174 | 2026-11-28 |
| yy1588133/proxy-pool | ⭐63 | 2026-11-28 |
| igareck/vpn-configs-for-russia | ⭐9853 | 2026-11-28 |
| zueston/proxy-hub | ⭐2 | 2026-11-27 |
| crashgfw/free-airport-nodes | ⭐312 | 2026-11-28 |
| snakem982/proxypool | ⭐2297 | 2026-11-28 |
| grisha-seleznev/free-vless-keys-russia | ⭐6 | 2026-11-26 |
| cbusifabcap/daily_free_vpn | ⭐461 | 2026-11-28 |
| hysteria350/free-jichang | ⭐75 | 2026-11-28 |
| lucas8864/freesub | ⭐4 | 2026-11-27 |
| Andrejewild/vless-free-keys-russia | ⭐2 | 2026-11-27 |
| 029danio/jichangfree | ⭐164 | 2026-11-28 |
| 2dust/v2rayN | ⭐121645 | 2026-11-28 |
| 7Sageer/sublink-worker | ⭐5630 | 2026-11-28 |
| Aethersailor/Custom_OpenClash_Rules | ⭐6894 | 2026-11-28 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-28 |
| Barabama/FreeNodes | ⭐3464 | 2026-11-28 |
| BillBlueInnit/boxpilot | ⭐7 | 2026-11-28 |
| CCSH/IPTV | ⭐575 | 2026-11-28 |
| CatEacc/vps-singbox-runbook | ⭐33 | 2026-11-28 |
| CatEacc/vps-xray-runbook | ⭐42 | 2026-11-28 |
| DiningFactory/panda-vpn-pro | ⭐18403 | 2026-11-28 |
| G1oow/SubBoost-Worker-Lite | ⭐20 | 2026-11-28 |
| JohnWatsoon/WatTunnel | ⭐151 | 2026-11-28 |
| JustRin/aurora-vpn | ⭐14 | 2026-11-28 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-28 |
| LancelotRar/best-cf-ips | ⭐1756 | 2026-11-28 |
| LancelotRar/free-subs | ⭐139 | 2026-11-28 |
| Leadaxe/LxBox | ⭐802 | 2026-11-28 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-11-28 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-28 |
| Mr-Meshky/vify | ⭐61 | 2026-11-28 |
| Nelxi/ghostly-vpn | ⭐10 | 2026-11-28 |
| NezZeen/CoreShift-Release | ⭐17 | 2026-11-28 |
| OpenNetCN/clash | ⭐668 | 2026-11-28 |
| PavelLizunov/VPNRouter | ⭐9 | 2026-11-28 |
| Romaxa55/MegaV_Public | ⭐110 | 2026-11-28 |
| ScrewCodeArm/Hola-Vpn-2026 | ⭐0 | 2026-11-28 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-11-28 |
| SnishaperTeam/FlowWeaver | ⭐7 | 2026-11-28 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-28 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-28 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/README→raw.githubusercontent.com`：15989 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：5692 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：3529 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：2282 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：1875 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1368 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：935 个节点
- `Barabama/FreeNodes/nodes/nodev2ray.txt`：528 个节点
- `kasesm/Free-Config/vless_raw.txt`：505 个节点
- `Barabama/FreeNodes/README→gh-proxy.com`：490 个节点
- `lucas8864/freesub/output/v2ray.txt`：436 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：319 个节点
- `rekt0ro/ProxyRift/subscriptions/all-base64.txt`：292 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：211 个节点
- `yy1588133/proxy-pool/README→gh-proxy.com`：135 个节点
- `jichangx/free-nodes/README→raw.githubusercontent.com`：93 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs_base64.txt`：93 个节点
- `aviamastersgh/vpn-free-russia/verified_configs.txt`：88 个节点
- `sakha1370/OpenRay/output/site_access/aistudio_iran_verified.txt`：78 个节点
- `kasesm/Free-Config/ss_raw.txt`：72 个节点

## 2026-11-27 06:16

### 概览

- 扫描仓库：**68** 个
- 抓取订阅文件：**31** 个
- 原始提取节点：**114667** 条
- 两级去重后（完整链接 + 服务器:端口）：**17431** 条（剔除重复 97236 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 14186、xray 15490、clash 17230、singbox 16720
- 耗时：230 秒

### TCP 延迟分布

- 可达服务器：**0/17401**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2529** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 17401 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **41** 个仓库在 README 里给出订阅链接，从中提取 **114667** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24670 |
| sakha1370/OpenRay | 6 | 14404 |
| aviamastersgh/vpn-free-russia | 4 | 10128 |
| 0xRadikal/Free-v2ray-Configs | 6 | 4652 |
| shabane/kamaji | 3 | 4167 |
| kasesm/Free-Config | 6 | 4038 |
| rekt0ro/ProxyRift | 6 | 3228 |
| YawStar/Proxy-Hunter | 6 | 2093 |
| whoahaow/rjsxrd | 6 | 1914 |
| yy1588133/proxy-pool | 4 | 1242 |
| F0rc3Run/F0rc3Run | 6 | 968 |
| Mehinator/Derafsh | 1 | 500 |
| ProblemTheCode/SylphNet-public | 2 | 458 |
| jichangx/free-nodes | 2 | 411 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 7379 |
| vmess | 5116 |
| ss | 3294 |
| trojan | 1117 |
| hysteria2 | 506 |
| hysteria | 15 |
| ssr | 2 |
| tuic | 2 |

### 输出文件

- `v2ray_sub.txt`（14186 条，base64 订阅）
- `xray_sub.txt`（15490 条，base64 订阅）
- `clash_sub.yaml`（17230 个代理）
- `singbox_sub.json`（16720 个 outbound）
- `nodes_uris.txt`（17431 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| WhiteDNS/WhiteVPN | 67.3 | 64%（21/33） | 1196ms | 501 |
| hello-world-1989/cn-news | 51.0 | 38%（20/53） | 901ms | 315 |
| zhuhaiuk/free-nodes | 41.9 | 31%（25/80） | 1650ms | 621 |
| st0rer/proxy-sub | 41.8 | 36%（19/53） | 2209ms | 373 |
| jichangx/free-nodes | 34.2 | 21%（108/515） | 1757ms | 2214 |
| HamoonSoleimani/Pr0xySh4rk | 33.3 | 22%（14/65） | 1953ms | 6000 |
| JHC000abc/ProxyParseForSing-box | 32.3 | 17%（18/108） | 1571ms | 1257 |
| 0xRadikal/Free-v2ray-Configs | 31.9 | 20%（53/270） | 1970ms | 408627 |
| ermaozi01/free_clash_vpn | 25.4 | 8%（15/189） | 1684ms | 2260 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 5016 |
| aviamastersgh/vpn-free-russia | 22.8 | 0%（10/2878） | 1235ms | 73995 |
| FLAT447/v2ray-lists | 22.5 | 7%（20/293） | 2041ms | 13248 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分51.4/可用率0%/push0天前)、sakha1370/OpenRay(分49.0/可用率2%/push0天前)、hello-world-1989/cn-news(分48.1/可用率38%/push0天前)、aviamastersgh/vpn-free-russia(分48.0/可用率0%/push0天前)、0xRadikal/Free-v2ray-Configs(分47.3/可用率20%/push0天前)、rekt0ro/ProxyRift(分45.1/可用率8%/push0天前)、HamoonSoleimani/Pr0xySh4rk(分43.5/可用率22%/push0天前)、WhiteDNS/WhiteVPN(分43.4/可用率64%/push2天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐111 | 2026-11-26 |
| sakha1370/OpenRay | ⭐256 | 2026-11-26 |
| hello-world-1989/cn-news | ⭐676 | 2026-11-26 |
| aviamastersgh/vpn-free-russia | ⭐84 | 2026-11-26 |
| 0xRadikal/Free-v2ray-Configs | ⭐940 | 2026-11-26 |
| rekt0ro/ProxyRift | ⭐7 | 2026-11-26 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-26 |
| WhiteDNS/WhiteVPN | ⭐406 | 2026-11-24 |
| kasesm/Free-Config | ⭐43 | 2026-11-26 |
| jichangx/free-nodes | ⭐266 | 2026-11-26 |
| zhuhaiuk/free-nodes | ⭐462 | 2026-11-26 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-26 |
| FLAT447/v2ray-lists | ⭐116 | 2026-11-26 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-26 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-26 |
| SoliSpirit/v2ray-configs | ⭐651 | 2026-11-26 |
| Mehinator/Derafsh | ⭐6 | 2026-11-26 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-26 |
| ermaozi01/free_clash_vpn | ⭐844 | 2026-11-26 |
| igareck/vpn-configs-for-russia | ⭐9836 | 2026-11-26 |
| yy1588133/proxy-pool | ⭐60 | 2026-11-26 |
| Areral/ScarletDevil | ⭐15 | 2026-11-26 |
| grisha-seleznev/free-vless-keys-russia | ⭐6 | 2026-11-26 |
| st0rer/proxy-sub | ⭐0 | 2026-11-24 |
| whoahaow/rjsxrd | ⭐894 | 2026-11-24 |
| F0rc3Run/F0rc3Run | ⭐339 | 2026-11-26 |
| cbusifabcap/daily_free_vpn | ⭐456 | 2026-11-26 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-26 |
| hysteria350/free-jichang | ⭐75 | 2026-11-26 |
| FanchangWang/clash_config | ⭐12 | 2026-11-25 |
| snakem982/proxypool | ⭐2296 | 2026-11-26 |
| crashgfw/free-airport-nodes | ⭐312 | 2026-11-26 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-11-26 |
| shabane/kamaji | ⭐173 | 2026-11-25 |
| Maskkost93/kizyak-vpn-4.0 | ⭐64 | 2026-11-26 |
| 2dust/v2rayN | ⭐121511 | 2026-11-26 |
| 5VNetwork/VX | ⭐263 | 2026-11-26 |
| AandStep/ResultV | ⭐83 | 2026-11-26 |
| Abao130/jichangtizi-tuijian | ⭐1402 | 2026-11-26 |
| AdamWilliam69/nowhere- | ⭐25 | 2026-11-26 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-26 |
| BROadmin/BROray | ⭐8 | 2026-11-26 |
| CCSH/IPTV | ⭐573 | 2026-11-26 |
| CatEacc/vps-singbox-runbook | ⭐31 | 2026-11-26 |
| CatEacc/vps-xray-runbook | ⭐16 | 2026-11-26 |
| DiningFactory/panda-vpn-pro | ⭐18330 | 2026-11-26 |
| DreamOfXM/diskwise | ⭐34 | 2026-11-26 |
| Dushnilin/tachyon-proxy | ⭐40 | 2026-11-26 |
| Egor051/vpnbot | ⭐7 | 2026-11-26 |
| FanzhouStudio/HexagonProxy | ⭐24 | 2026-11-26 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-26 |
| LancelotRar/best-cf-ips | ⭐1745 | 2026-11-26 |
| LancelotRar/free-subs | ⭐137 | 2026-11-26 |
| Leadaxe/LxBox | ⭐797 | 2026-11-26 |
| Lemonochka/keqdroid | ⭐198 | 2026-11-26 |
| MFSGA/Chimera | ⭐5 | 2026-11-26 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-11-26 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-26 |
| Mr-Meshky/vify | ⭐61 | 2026-11-26 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-26 |
| OpenNetCN/clash | ⭐667 | 2026-11-26 |
| PavelLizunov/VPNRouter | ⭐8 | 2026-11-26 |
| Romaxa55/MegaV_Public | ⭐110 | 2026-11-26 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-11-26 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-26 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-26 |
| TelegaVPN/free-vpn-keys | ⭐14 | 2026-11-26 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-26 |

### 节点来源分布（去重后，前 20）

- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：6864 个节点
- `SoliSpirit/v2ray-configs/Protocols/vmess.txt`：2452 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：2065 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1619 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：948 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：571 个节点
- `rekt0ro/ProxyRift/subscriptions/all-base64.txt`：465 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs.txt`：432 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：262 个节点
- `shabane/kamaji/hub/self/tested/merged.txt`：205 个节点
- `kasesm/Free-Config/vless_raw.txt`：197 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：177 个节点
- `jichangx/free-nodes/README→raw.githubusercontent.com`：169 个节点
- `yy1588133/proxy-pool/v2ray.txt`：138 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：105 个节点
- `rekt0ro/ProxyRift/subscriptions/light.txt`：86 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：86 个节点
- `0xRadikal/Free-v2ray-Configs/top100.txt`：49 个节点
- `sakha1370/OpenRay/output/site_access/aistudio_iran_verified.txt`：47 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-2.txt`：45 个节点

## 2026-11-26 21:11

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**33** 个
- 原始提取节点：**163185** 条
- 两级去重后（完整链接 + 服务器:端口）：**20989** 条（剔除重复 142196 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 15859、xray 17855、clash 20832、singbox 20158
- 耗时：283 秒

### TCP 延迟分布

- 可达服务器：**0/20961**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**3458** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 20961 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **46** 个仓库在 README 里给出订阅链接，从中提取 **163185** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24283 |
| sakha1370/OpenRay | 6 | 14554 |
| shabane/kamaji | 6 | 11330 |
| aviamastersgh/vpn-free-russia | 4 | 10103 |
| 0xRadikal/Free-v2ray-Configs | 6 | 4526 |
| kasesm/Free-Config | 6 | 4048 |
| rekt0ro/ProxyRift | 6 | 3622 |
| YawStar/Proxy-Hunter | 6 | 2153 |
| whoahaow/rjsxrd | 6 | 2103 |
| yy1588133/proxy-pool | 4 | 1246 |
| F0rc3Run/F0rc3Run | 6 | 916 |
| FLAT447/v2ray-lists | 6 | 693 |
| ProblemTheCode/SylphNet-public | 2 | 604 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 10057 |
| vmess | 5257 |
| ss | 3729 |
| trojan | 1499 |
| hysteria2 | 424 |
| hysteria | 19 |
| ssr | 2 |
| tuic | 2 |

### 输出文件

- `v2ray_sub.txt`（15859 条，base64 订阅）
- `xray_sub.txt`（17855 条，base64 订阅）
- `clash_sub.yaml`（20832 个代理）
- `singbox_sub.json`（20158 个 outbound）
- `nodes_uris.txt`（20987 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| WhiteDNS/WhiteVPN | 56.7 | 54%（20/37） | 1861ms | 491 |
| st0rer/proxy-sub | 50.3 | 42%（11/26） | 1553ms | 308 |
| hello-world-1989/cn-news | 43.5 | 29%（16/56） | 1092ms | 309 |
| HamoonSoleimani/Pr0xySh4rk | 34.4 | 22%（10/45） | 1853ms | 5782 |
| zhuhaiuk/free-nodes | 32.9 | 19%（12/62） | 1776ms | 609 |
| jichangx/free-nodes | 31.9 | 18%（40/225） | 1756ms | 1803 |
| 0xRadikal/Free-v2ray-Configs | 28.7 | 15%（25/170） | 1930ms | 403975 |
| shabane/kamaji | 28.1 | 13%（26/196） | 1872ms | 83277 |
| JHC000abc/ProxyParseForSing-box | 25.8 | 13%（11/84） | 2223ms | 1200 |
| grisha-seleznev/free-vless-keys-russia | 23.2 | 9%（4/44） | 2200ms | 549 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 4752 |
| sakha1370/OpenRay | 22.1 | 1%（41/3982） | 1430ms | 630053 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分47.9/可用率0%/push2天前)、asgharkapk/Sub-Config-Extractor(分46.3/可用率0%/push2天前)、sakha1370/OpenRay(分45.4/可用率1%/push2天前)、WhiteDNS/WhiteVPN(分44.0/可用率54%/push2天前)、shabane/kamaji(分43.7/可用率13%/push1天前)、0xRadikal/Free-v2ray-Configs(分42.1/可用率15%/push2天前)、hello-world-1989/cn-news(分41.3/可用率29%/push2天前)、SoliSpirit/v2ray-configs(分41.0/可用率0%/push2天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐111 | 2026-11-26 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-26 |
| sakha1370/OpenRay | ⭐256 | 2026-11-26 |
| 0xRadikal/Free-v2ray-Configs | ⭐940 | 2026-11-26 |
| hello-world-1989/cn-news | ⭐676 | 2026-11-26 |
| SoliSpirit/v2ray-configs | ⭐651 | 2026-11-26 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-26 |
| rekt0ro/ProxyRift | ⭐7 | 2026-11-26 |
| jichangx/free-nodes | ⭐266 | 2026-11-26 |
| 10Dream/sub-mod | ⭐24 | 2026-11-26 |
| WhiteDNS/WhiteVPN | ⭐406 | 2026-11-24 |
| shabane/kamaji | ⭐173 | 2026-11-25 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-26 |
| zhuhaiuk/free-nodes | ⭐462 | 2026-11-26 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-26 |
| aviamastersgh/vpn-free-russia | ⭐84 | 2026-11-26 |
| kasesm/Free-Config | ⭐43 | 2026-11-26 |
| st0rer/proxy-sub | ⭐0 | 2026-11-24 |
| Areral/ScarletDevil | ⭐15 | 2026-11-26 |
| grisha-seleznev/free-vless-keys-russia | ⭐6 | 2026-11-26 |
| whoahaow/rjsxrd | ⭐894 | 2026-11-24 |
| F0rc3Run/F0rc3Run | ⭐339 | 2026-11-26 |
| cbusifabcap/daily_free_vpn | ⭐456 | 2026-11-26 |
| FLAT447/v2ray-lists | ⭐116 | 2026-11-26 |
| Mehinator/Derafsh | ⭐6 | 2026-11-26 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-26 |
| ishalumi/proxy-node-collector | ⭐39 | 2026-11-26 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-26 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-11-26 |
| yy1588133/proxy-pool | ⭐60 | 2026-11-26 |
| FanchangWang/clash_config | ⭐12 | 2026-11-25 |
| snakem982/proxypool | ⭐2296 | 2026-11-26 |
| hysteria350/free-jichang | ⭐75 | 2026-11-26 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-26 |
| crashgfw/free-airport-nodes | ⭐312 | 2026-11-26 |
| igareck/vpn-configs-for-russia | ⭐9836 | 2026-11-26 |
| Maskkost93/kizyak-vpn-4.0 | ⭐64 | 2026-11-26 |
| ermaozi01/free_clash_vpn | ⭐844 | 2026-11-26 |
| 2dust/v2rayN | ⭐121511 | 2026-11-26 |
| AandStep/ResultV | ⭐83 | 2026-11-26 |
| Abao130/jichangtizi-tuijian | ⭐1402 | 2026-11-26 |
| AdamWilliam69/nowhere- | ⭐25 | 2026-11-26 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-26 |
| BROadmin/BROray | ⭐8 | 2026-11-26 |
| CCSH/IPTV | ⭐573 | 2026-11-26 |
| CatEacc/vps-singbox-runbook | ⭐31 | 2026-11-26 |
| CatEacc/vps-xray-runbook | ⭐16 | 2026-11-26 |
| DiningFactory/panda-vpn-pro | ⭐18330 | 2026-11-26 |
| DreamOfXM/diskwise | ⭐34 | 2026-11-26 |
| Dushnilin/tachyon-proxy | ⭐40 | 2026-11-26 |
| Egor051/vpnbot | ⭐7 | 2026-11-26 |
| FanzhouStudio/HexagonProxy | ⭐24 | 2026-11-26 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-26 |
| LancelotRar/best-cf-ips | ⭐1745 | 2026-11-26 |
| LancelotRar/free-subs | ⭐137 | 2026-11-26 |
| Leadaxe/LxBox | ⭐797 | 2026-11-26 |
| Lemonochka/keqdroid | ⭐198 | 2026-11-26 |
| MFSGA/Chimera | ⭐5 | 2026-11-26 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-11-26 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-26 |
| Mr-Meshky/vify | ⭐61 | 2026-11-26 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-26 |
| OpenNetCN/clash | ⭐667 | 2026-11-26 |
| PavelLizunov/VPNRouter | ⭐8 | 2026-11-26 |
| Romaxa55/MegaV_Public | ⭐110 | 2026-11-26 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-11-26 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-26 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-26 |
| TelegaVPN/free-vpn-keys | ⭐14 | 2026-11-26 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-26 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-26 |
| WUXM5/AuthBaton | ⭐5 | 2026-11-26 |
| XIIIFOX/flutter_vless | ⭐54 | 2026-11-26 |
| XVSVTsama/XVSVT-Clash-Config | ⭐25 | 2026-11-26 |
| ZaunEkko/ekko-rules | ⭐6 | 2026-11-26 |
| aaANDkk/ClashConfig | ⭐13 | 2026-11-26 |
| abshare3/abshare3.github.io | ⭐352 | 2026-11-26 |
| binbankm/Sub-One | ⭐196 | 2026-11-26 |
| bq2015/FreeProxies | ⭐947 | 2026-11-26 |
| cfal/shoes | ⭐1331 | 2026-11-26 |

### 节点来源分布（去重后，前 20）

- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：6503 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：3710 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：2613 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/Surfboardv2ray/TGParse/splitted/mixed.yaml`：1567 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1118 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：1002 个节点
- `rekt0ro/ProxyRift/subscriptions/all-base64.txt`：671 个节点
- `kasesm/Free-Config/vless_raw.txt`：585 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：541 个节点
- `0xRadikal/Free-v2ray-Configs/verified/clash.yaml`：463 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：360 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：212 个节点
- `shabane/kamaji/hub/self/tested/merged.txt`：181 个节点
- `jichangx/free-nodes/README→raw.githubusercontent.com`：173 个节点
- `yy1588133/proxy-pool/README→gh-proxy.com`：154 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：146 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：124 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：98 个节点
- `kasesm/Free-Config/vmess_raw.txt`：66 个节点
- `kasesm/Free-Config/ss_raw.txt`：65 个节点

## 2026-11-25 21:12

### 概览

- 扫描仓库：**108** 个
- 抓取订阅文件：**38** 个
- 原始提取节点：**212598** 条
- 两级去重后（完整链接 + 服务器:端口）：**33695** 条（剔除重复 178903 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 24066、xray 26301、clash 33204、singbox 32215
- 耗时：331 秒

### TCP 延迟分布

- 可达服务器：**0/33665**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2878** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 33665 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **61** 个仓库在 README 里给出订阅链接，从中提取 **212598** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 23947 |
| sakha1370/OpenRay | 6 | 15527 |
| shabane/kamaji | 6 | 11330 |
| aviamastersgh/vpn-free-russia | 4 | 10180 |
| kasesm/Free-Config | 6 | 6966 |
| 0xRadikal/Free-v2ray-Configs | 6 | 4244 |
| rekt0ro/ProxyRift | 6 | 2576 |
| zueston/proxy-hub | 5 | 2156 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 2045 |
| whoahaow/rjsxrd | 6 | 2027 |
| YawStar/Proxy-Hunter | 6 | 1983 |
| MohammadBahemmat/V2ray-Collector | 6 | 1778 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 17265 |
| vmess | 6199 |
| ss | 5451 |
| trojan | 3698 |
| hysteria2 | 919 |
| tuic | 64 |
| hysteria | 50 |
| ssr | 49 |

### 输出文件

- `v2ray_sub.txt`（24066 条，base64 订阅）
- `xray_sub.txt`（26301 条，base64 订阅）
- `clash_sub.yaml`（33204 个代理）
- `singbox_sub.json`（32215 个 outbound）
- `nodes_uris.txt`（33691 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| WhiteDNS/WhiteVPN | 44.0 | 44%（11/25） | 2803ms | 489 |
| hello-world-1989/cn-news | 43.5 | 29%（16/56） | 1092ms | 303 |
| st0rer/proxy-sub | 40.4 | 25%（1/4） | 1184ms | 316 |
| JHC000abc/ProxyParseForSing-box | 30.1 | 12%（22/185） | 1364ms | 1143 |
| grisha-seleznev/free-vless-keys-russia | 25.5 | 9%（3/33） | 1811ms | 464 |
| rtwo2/FastNodes | 23.5 | 0%（9/8122） | 1089ms | 10037326 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 4488 |
| rekt0ro/ProxyRift | 21.6 | 8%（133/1653） | 2339ms | 85829 |
| FLAT447/v2ray-lists | 21.2 | 5%（16/296） | 2093ms | 12224 |
| yy1588133/proxy-pool | 19.9 | 3%（15/482） | 2044ms | 7404 |
| shabane/kamaji | 17.5 | 13%（24/188） | 3569ms | 71947 |
| HamoonSoleimani/Pr0xySh4rk | 17.5 | 25%（8/32） | -ms | 5585 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分52.8/可用率0%/push1天前)、asgharkapk/Sub-Config-Extractor(分48.4/可用率0%/push1天前)、SoliSpirit/v2ray-configs(分47.3/可用率0%/push1天前)、sakha1370/OpenRay(分46.2/可用率1%/push1天前)、rekt0ro/ProxyRift(分45.4/可用率8%/push1天前)、hello-world-1989/cn-news(分44.8/可用率29%/push1天前)、kasesm/Free-Config(分42.4/可用率1%/push1天前)、WhiteDNS/WhiteVPN(分41.6/可用率44%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐110 | 2026-11-25 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-25 |
| SoliSpirit/v2ray-configs | ⭐650 | 2026-11-25 |
| sakha1370/OpenRay | ⭐256 | 2026-11-25 |
| rekt0ro/ProxyRift | ⭐7 | 2026-11-25 |
| hello-world-1989/cn-news | ⭐675 | 2026-11-25 |
| kasesm/Free-Config | ⭐43 | 2026-11-25 |
| FLAT447/v2ray-lists | ⭐116 | 2026-11-25 |
| 10Dream/sub-mod | ⭐24 | 2026-11-25 |
| shabane/kamaji | ⭐174 | 2026-11-25 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-25 |
| WhiteDNS/WhiteVPN | ⭐406 | 2026-11-24 |
| yy1588133/proxy-pool | ⭐58 | 2026-11-25 |
| st0rer/proxy-sub | ⭐0 | 2026-11-24 |
| 0xRadikal/Free-v2ray-Configs | ⭐937 | 2026-11-25 |
| aviamastersgh/vpn-free-russia | ⭐83 | 2026-11-25 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-25 |
| Areral/ScarletDevil | ⭐15 | 2026-11-25 |
| FanchangWang/clash_config | ⭐12 | 2026-11-25 |
| F0rc3Run/F0rc3Run | ⭐339 | 2026-11-25 |
| cbusifabcap/daily_free_vpn | ⭐453 | 2026-11-25 |
| jichangx/free-nodes | ⭐265 | 2026-11-25 |
| whoahaow/rjsxrd | ⭐894 | 2026-11-25 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-23 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-25 |
| grisha-seleznev/free-vless-keys-russia | ⭐5 | 2026-11-24 |
| MohammadBahemmat/V2ray-Collector | ⭐97 | 2026-11-25 |
| ishalumi/proxy-node-collector | ⭐39 | 2026-11-25 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-25 |
| crashgfw/free-airport-nodes | ⭐312 | 2026-11-25 |
| snakem982/proxypool | ⭐2296 | 2026-11-25 |
| hysteria350/free-jichang | ⭐75 | 2026-11-25 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-25 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-24 |
| AzadNetCH/Clash | ⭐463 | 2026-11-24 |
| igareck/vpn-configs-for-russia | ⭐9823 | 2026-11-25 |
| Maskkost93/kizyak-vpn-4.0 | ⭐63 | 2026-11-25 |
| zhuhaiuk/free-nodes | ⭐461 | 2026-11-25 |
| RKPchannel/RKP_bypass_configs | ⭐153 | 2026-11-25 |
| zueston/proxy-hub | ⭐2 | 2026-11-24 |
| ermaozi01/free_clash_vpn | ⭐843 | 2026-11-25 |
| Mehinator/Derafsh | ⭐6 | 2026-11-24 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐47 | 2026-11-25 |
| 029danio/jichangfree | ⭐164 | 2026-11-25 |
| 2lab-ai/llmux | ⭐10 | 2026-11-25 |
| AdamWilliam69/nowhere- | ⭐25 | 2026-11-25 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-25 |
| Ars1027/astrbot_plugin_twitter | ⭐50 | 2026-11-25 |
| BillBlueInnit/boxpilot | ⭐7 | 2026-11-25 |
| CCSH/IPTV | ⭐573 | 2026-11-25 |
| CatEacc/vps-singbox-runbook | ⭐23 | 2026-11-25 |
| CatEacc/vps-xray-runbook | ⭐13 | 2026-11-25 |
| Dokoyamo-Lisa/Meridian | ⭐24 | 2026-11-25 |
| FrontierTM/Pantegnos | ⭐112 | 2026-11-25 |
| GXUser7/yumi | ⭐20 | 2026-11-25 |
| Hades-Heyds/P7Show | ⭐14 | 2026-11-25 |
| Jsnzkpg/Jsnzkpg | ⭐4423 | 2026-11-25 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-25 |
| LancelotRar/best-cf-ips | ⭐1729 | 2026-11-25 |
| LancelotRar/free-subs | ⭐137 | 2026-11-25 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-11-25 |
| Mistgate/mistgate | ⭐324 | 2026-11-25 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-25 |
| Mr-Meshky/vify | ⭐60 | 2026-11-25 |
| Nelxi/ghostly-vpn | ⭐10 | 2026-11-25 |
| OpenNetCN/clash | ⭐666 | 2026-11-25 |
| Romaxa55/MegaV_Public | ⭐109 | 2026-11-25 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-11-25 |
| SocialYjj/clash-sub-merger | ⭐7 | 2026-11-25 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-25 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-25 |
| TelegaVPN/free-vpn-keys | ⭐14 | 2026-11-25 |
| V2RayRoot/V2RayConfig | ⭐178 | 2026-11-25 |
| YuanDevTeam/OneXray | ⭐871 | 2026-11-25 |
| aaANDkk/ClashConfig | ⭐13 | 2026-11-25 |
| abshare/abshare.github.io | ⭐1131 | 2026-11-25 |
| abshare3/abshare3.github.io | ⭐352 | 2026-11-25 |
| andrewbakercloudscale/claude-burst | ⭐17 | 2026-11-25 |
| bq2015/FreeProxies | ⭐946 | 2026-11-25 |
| cfm019/subone | ⭐8 | 2026-11-25 |
| chaishpish/free_server_v2ray | ⭐8 | 2026-11-25 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-25 |
| clashtaiwan/clashtaiwan.github.io | ⭐10 | 2026-11-25 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐326 | 2026-11-25 |
| clashv2ray-hub/clashv2rayshare | ⭐7 | 2026-11-25 |
| clashxmeta/clashxmeta.github.io | ⭐22 | 2026-11-25 |
| crazypeace/v2rayN-3.29-VLESS | ⭐173 | 2026-11-25 |
| crossxx-labs/free-proxy | ⭐1876 | 2026-11-25 |
| currycan/sb-xray | ⭐16 | 2026-11-25 |
| cybersecplayground/V2Hive | ⭐7 | 2026-11-25 |
| deezertidal/fee-based | ⭐129 | 2026-11-25 |
| deezertidal/freevpn | ⭐907 | 2026-11-25 |
| dhkts1/tcr | ⭐25 | 2026-11-25 |
| dimthink/PriceAI | ⭐6061 | 2026-11-25 |
| dtzp555-max/ocp | ⭐145 | 2026-11-25 |
| duckerapp/ducker | ⭐8 | 2026-11-25 |
| ermaozi/get_subscribe | ⭐9537 | 2026-11-25 |
| everett7623/airport-recommendations-2026 | ⭐1664 | 2026-11-25 |
| fiamitaa/jichangtuijian | ⭐6 | 2026-11-25 |
| free-nodes/v2rayfree | ⭐15428 | 2026-11-25 |
| freev2raynodes/freev2raynodes.github.io | ⭐13 | 2026-11-25 |
| freevpntuijian/freevpntuijian.github.io | ⭐20 | 2026-11-25 |
| hm4reggggg/jichang | ⭐20 | 2026-11-25 |
| hoatv2211/BrProxies | ⭐8 | 2026-11-25 |
| hongkongclash/hongkongclash.github.io | ⭐45 | 2026-11-25 |
| indiavpn/indiavpn.github.io | ⭐41 | 2026-11-25 |
| jctz123/jichang-tuijian | ⭐74 | 2026-11-25 |
| jctz123/jichangtizi-youhuima | ⭐31 | 2026-11-25 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：12325 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：7435 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：3483 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：2946 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/Surfboardv2ray/TGParse/splitted/mixed.yaml`：2115 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/moneyfly1_merged_proxies_new.yaml`：1002 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：555 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：522 个节点
- `kasesm/Free-Config/vless_raw.txt`：451 个节点
- `sakha1370/OpenRay/output/converted/all_valid_proxies_singbox_config.json`：378 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：369 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：357 个节点
- `rekt0ro/ProxyRift/subscriptions/all-base64.txt`：258 个节点
- `rtwo2/FastNodes/sub/top.txt`：231 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：160 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：129 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：86 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs_base64.txt`：85 个节点
- `MohammadBahemmat/V2ray-Collector/all_servers.txt`：76 个节点
- `yy1588133/proxy-pool/v2ray.txt`：70 个节点

## 2026-11-24 21:11

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**44** 个
- 原始提取节点：**173758** 条
- 两级去重后（完整链接 + 服务器:端口）：**27327** 条（剔除重复 146431 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 18948、xray 20318、clash 26779、singbox 25822
- 耗时：293 秒

### TCP 延迟分布

- 可达服务器：**0/27295**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1517** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 27295 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **52** 个仓库在 README 里给出订阅链接，从中提取 **173758** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 23637 |
| sakha1370/OpenRay | 6 | 16626 |
| aviamastersgh/vpn-free-russia | 4 | 11871 |
| shabane/kamaji | 6 | 11294 |
| kasesm/Free-Config | 6 | 4096 |
| 0xRadikal/Free-v2ray-Configs | 6 | 3895 |
| rekt0ro/ProxyRift | 6 | 2788 |
| YawStar/Proxy-Hunter | 6 | 2769 |
| whoahaow/rjsxrd | 6 | 2091 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 2001 |
| zueston/proxy-hub | 5 | 1956 |
| wa3duck/freenodes | 6 | 1479 |
| MohammadBahemmat/V2ray-Collector | 6 | 1263 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 15474 |
| vmess | 3935 |
| ss | 3838 |
| trojan | 3090 |
| hysteria2 | 817 |
| tuic | 63 |
| hysteria | 60 |
| ssr | 50 |

### 输出文件

- `v2ray_sub.txt`（18948 条，base64 订阅）
- `xray_sub.txt`（20318 条，base64 订阅）
- `clash_sub.yaml`（26779 个代理）
- `singbox_sub.json`（25822 个 outbound）
- `nodes_uris.txt`（27325 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 50.1 | 36%（23/63） | 906ms | 291 |
| WhiteDNS/WhiteVPN | 49.0 | 39%（9/23） | 1394ms | 432 |
| grisha-seleznev/free-vless-keys-russia | 45.8 | 40%（2/5） | 2026ms | 315 |
| zhuhaiuk/free-nodes | 36.4 | 36%（27/74） | 3198ms | 561 |
| HamoonSoleimani/Pr0xySh4rk | 35.0 | 23%（8/35） | 1833ms | 5127 |
| shabane/kamaji | 28.5 | 16%（23/143） | 2126ms | 56470 |
| sakha1370/OpenRay | 26.3 | 0%（13/2763） | 683ms | 584750 |
| 0xRadikal/Free-v2ray-Configs | 26.3 | 8%（32/383） | 1599ms | 390118 |
| rtwo2/FastNodes | 23.4 | 0%（9/7371） | 1108ms | 9957326 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 3960 |
| rekt0ro/ProxyRift | 22.5 | 8%（121/1613） | 2133ms | 80103 |
| FLAT447/v2ray-lists | 21.7 | 5%（12/257） | 1928ms | 10593 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分52.8/可用率0%/push1天前)、SoliSpirit/v2ray-configs(分51.6/可用率1%/push0天前)、sakha1370/OpenRay(分51.5/可用率0%/push1天前)、hello-world-1989/cn-news(分51.2/可用率36%/push0天前)、10Dream/sub-mod(分48.8/可用率0%/push1天前)、rekt0ro/ProxyRift(分45.9/可用率8%/push1天前)、kasesm/Free-Config(分45.2/可用率2%/push1天前)、0xRadikal/Free-v2ray-Configs(分44.8/可用率8%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐110 | 2026-11-24 |
| sakha1370/OpenRay | ⭐256 | 2026-11-24 |
| 10Dream/sub-mod | ⭐24 | 2026-11-24 |
| SoliSpirit/v2ray-configs | ⭐650 | 2026-11-24 |
| hello-world-1989/cn-news | ⭐672 | 2026-11-24 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-24 |
| kasesm/Free-Config | ⭐43 | 2026-11-24 |
| 0xRadikal/Free-v2ray-Configs | ⭐930 | 2026-11-24 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-24 |
| WhiteDNS/WhiteVPN | ⭐406 | 2026-11-24 |
| aviamastersgh/vpn-free-russia | ⭐81 | 2026-11-24 |
| FLAT447/v2ray-lists | ⭐116 | 2026-11-24 |
| grisha-seleznev/free-vless-keys-russia | ⭐5 | 2026-11-24 |
| whoahaow/rjsxrd | ⭐894 | 2026-11-24 |
| zhuhaiuk/free-nodes | ⭐460 | 2026-11-24 |
| MohammadBahemmat/V2ray-Collector | ⭐97 | 2026-11-24 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-24 |
| zueston/proxy-hub | ⭐2 | 2026-11-24 |
| Areral/ScarletDevil | ⭐15 | 2026-11-24 |
| Mehinator/Derafsh | ⭐6 | 2026-11-24 |
| wa3duck/freenodes | ⭐1 | 2026-11-24 |
| yy1588133/proxy-pool | ⭐56 | 2026-11-24 |
| shabane/kamaji | ⭐173 | 2026-11-22 |
| cbusifabcap/daily_free_vpn | ⭐450 | 2026-11-24 |
| F0rc3Run/F0rc3Run | ⭐337 | 2026-11-24 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-24 |
| igareck/vpn-configs-for-russia | ⭐9803 | 2026-11-24 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-24 |
| snakem982/proxypool | ⭐2296 | 2026-11-24 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-23 |
| ishalumi/proxy-node-collector | ⭐39 | 2026-11-24 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-24 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-24 |
| crashgfw/free-airport-nodes | ⭐311 | 2026-11-24 |
| rzashakeri/v2ray-configs | ⭐3 | 2026-11-24 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-24 |
| hysteria350/free-jichang | ⭐75 | 2026-11-24 |
| Maskkost93/kizyak-vpn-4.0 | ⭐63 | 2026-11-24 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-23 |
| st0rer/proxy-sub | ⭐0 | 2026-11-24 |
| Andrejewild/bypass-whitelist-vpn | ⭐2 | 2026-11-24 |
| Andrejewild/megavpn-russia-official | ⭐2 | 2026-11-24 |
| Andrejewild/vless-free-keys-russia | ⭐2 | 2026-11-24 |
| ermaozi01/free_clash_vpn | ⭐843 | 2026-11-24 |
| v2raydog-node/free-nodes | ⭐1 | 2026-11-24 |
| nichecer/clash-node-share | ⭐0 | 2026-11-24 |
| nichecer/v2ray-node-share | ⭐3 | 2026-11-24 |
| jichangx/free-nodes | ⭐265 | 2026-11-24 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-23 |
| 735754647/Free-Nodes | ⭐47 | 2026-11-24 |
| Andrejewild/youtube-discord-vless-2026 | ⭐1 | 2026-11-24 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-24 |
| AzadNetCH/Clash | ⭐463 | 2026-11-24 |
| CCSH/IPTV | ⭐571 | 2026-11-24 |
| CatEacc/vps-singbox-runbook | ⭐8 | 2026-11-24 |
| CatEacc/vps-xray-runbook | ⭐8 | 2026-11-24 |
| Egor051/vpnbot | ⭐7 | 2026-11-24 |
| JohnWatsoon/WatTunnel | ⭐146 | 2026-11-24 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-24 |
| LancelotRar/best-cf-ips | ⭐1725 | 2026-11-24 |
| LancelotRar/free-subs | ⭐137 | 2026-11-24 |
| Leadaxe/LxBox | ⭐783 | 2026-11-24 |
| LuoPoJunZi/sing-box | ⭐10 | 2026-11-24 |
| MFSGA/Chimera | ⭐5 | 2026-11-24 |
| Medium1992/mihomo-proxy-ros | ⭐154 | 2026-11-24 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-24 |
| Mistgate/mistgate | ⭐324 | 2026-11-24 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-24 |
| Mr-Meshky/vify | ⭐59 | 2026-11-24 |
| NamiraNet/V2Configs | ⭐2 | 2026-11-24 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-24 |
| OpenNetCN/clash | ⭐665 | 2026-11-24 |
| PavelLizunov/VPNRouter | ⭐8 | 2026-11-24 |
| Q7DF1/XrayFA | ⭐148 | 2026-11-24 |
| RikkaSaiko1/clash_config | ⭐9 | 2026-11-24 |
| Romaxa55/MegaV_Public | ⭐109 | 2026-11-24 |
| ScrewCodeArm/Hola-Vpn-2026 | ⭐0 | 2026-11-24 |
| Shawshank01/proxy_sh | ⭐6 | 2026-11-24 |
| Shayanthn/V2ray-Tester-Pro | ⭐70 | 2026-11-24 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-24 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：12825 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：3240 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：2613 个节点
- `SoliSpirit/v2ray-configs/all_configs.txt`：2243 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1048 个节点
- `kasesm/Free-Config/vless_raw.txt`：619 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：545 个节点
- `yy1588133/proxy-pool/v2ray.txt`：498 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：469 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：302 个节点
- `zueston/proxy-hub/out/plain.txt`：297 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：287 个节点
- `AzadNetCH/Clash/AzadNet.txt`：231 个节点
- `shabane/kamaji/hub/self/tested/merged.txt`：221 个节点
- `rtwo2/FastNodes/sub/top.txt`：206 个节点
- `wa3duck/freenodes/output/singbox.json`：195 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：137 个节点
- `MohammadBahemmat/V2ray-Collector/all_servers.txt`：135 个节点
- `aviamastersgh/vpn-free-russia/verified_configs.txt`：126 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：116 个节点

## 2026-11-23 21:12

### 概览

- 扫描仓库：**108** 个
- 抓取订阅文件：**36** 个
- 原始提取节点：**177025** 条
- 两级去重后（完整链接 + 服务器:端口）：**28142** 条（剔除重复 148883 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 20846、xray 20649、clash 27529、singbox 26676
- 耗时：336 秒

### TCP 延迟分布

- 可达服务器：**0/28125**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1440** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 28125 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **54** 个仓库在 README 里给出订阅链接，从中提取 **177025** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24943 |
| sakha1370/OpenRay | 6 | 16475 |
| kasesm/Free-Config | 6 | 11452 |
| shabane/kamaji | 6 | 11294 |
| aviamastersgh/vpn-free-russia | 4 | 9704 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5563 |
| rekt0ro/ProxyRift | 6 | 3046 |
| YawStar/Proxy-Hunter | 6 | 2613 |
| whoahaow/rjsxrd | 6 | 2123 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 1926 |
| MohammadBahemmat/V2ray-Collector | 6 | 1514 |
| F0rc3Run/F0rc3Run | 6 | 960 |
| 15605875200-spec/abaaba | 2 | 800 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 16925 |
| vmess | 3983 |
| ss | 3904 |
| trojan | 2290 |
| hysteria2 | 866 |
| tuic | 75 |
| ssr | 52 |
| hysteria | 47 |

### 输出文件

- `v2ray_sub.txt`（20846 条，base64 订阅）
- `xray_sub.txt`（20649 条，base64 订阅）
- `clash_sub.yaml`（27529 个代理）
- `singbox_sub.json`（26676 个 outbound）
- `nodes_uris.txt`（28142 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| WhiteDNS/WhiteVPN | 44.8 | 33%（3/9） | 1424ms | 359 |
| zhuhaiuk/free-nodes | 43.5 | 42%（35/84） | 2610ms | 527 |
| hello-world-1989/cn-news | 42.0 | 36%（23/63） | 2260ms | 279 |
| HotDrify/drifyconfigs | 36.0 | 23%（9/39） | 1698ms | 75 |
| JHC000abc/ProxyParseForSing-box | 35.2 | 18%（70/400） | 1178ms | 931 |
| HamoonSoleimani/Pr0xySh4rk | 31.2 | 25%（6/24） | 2715ms | 4692 |
| shabane/kamaji | 29.1 | 15%（21/138） | 1930ms | 33882 |
| VoroninaYanina/free-nodes | 28.2 | 20%（21/104） | 2660ms | 6196 |
| Areral/ScarletDevil | 25.9 | 12%（84/716） | 2052ms | 43446 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 3696 |
| rtwo2/FastNodes | 22.0 | 0%（9/6155） | 1349ms | 9877326 |
| rekt0ro/ProxyRift | 21.6 | 6%（103/1805） | 2057ms | 73901 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分52.0/可用率0%/push1天前)、sakha1370/OpenRay(分47.4/可用率0%/push1天前)、Areral/ScarletDevil(分46.1/可用率12%/push1天前)、zhuhaiuk/free-nodes(分43.3/可用率42%/push1天前)、hello-world-1989/cn-news(分43.2/可用率36%/push1天前)、HamoonSoleimani/Pr0xySh4rk(分42.8/可用率25%/push1天前)、shabane/kamaji(分42.2/可用率15%/push1天前)、rekt0ro/ProxyRift(分41.9/可用率6%/push2天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐109 | 2026-11-23 |
| sakha1370/OpenRay | ⭐256 | 2026-11-23 |
| Areral/ScarletDevil | ⭐15 | 2026-11-23 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-23 |
| zhuhaiuk/free-nodes | ⭐459 | 2026-11-23 |
| hello-world-1989/cn-news | ⭐671 | 2026-11-23 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-23 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-23 |
| WhiteDNS/WhiteVPN | ⭐405 | 2026-11-23 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-23 |
| kasesm/Free-Config | ⭐43 | 2026-11-23 |
| FLAT447/v2ray-lists | ⭐116 | 2026-11-23 |
| MohammadBahemmat/V2ray-Collector | ⭐97 | 2026-11-23 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-23 |
| shabane/kamaji | ⭐173 | 2026-11-22 |
| whoahaow/rjsxrd | ⭐893 | 2026-11-23 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-23 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-23 |
| 0xRadikal/Free-v2ray-Configs | ⭐927 | 2026-11-23 |
| HotDrify/drifyconfigs | ⭐10 | 2026-11-22 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-23 |
| F0rc3Run/F0rc3Run | ⭐336 | 2026-11-23 |
| cbusifabcap/daily_free_vpn | ⭐443 | 2026-11-23 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-23 |
| snakem982/proxypool | ⭐2295 | 2026-11-23 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-23 |
| clash-s/clash-s.github.io | ⭐37 | 2026-11-23 |
| Mehinator/Derafsh | ⭐6 | 2026-11-23 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-23 |
| ishalumi/proxy-node-collector | ⭐39 | 2026-11-23 |
| cheshi888/freesub-v2 | ⭐6 | 2026-11-23 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-11-23 |
| crashgfw/free-airport-nodes | ⭐311 | 2026-11-23 |
| FanchangWang/clash_config | ⭐12 | 2026-11-22 |
| Maskkost93/kizyak-vpn-4.0 | ⭐63 | 2026-11-23 |
| hysteria350/free-jichang | ⭐75 | 2026-11-23 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-11-23 |
| igareck/vpn-configs-for-russia | ⭐9780 | 2026-11-23 |
| aviamastersgh/vpn-free-russia | ⭐79 | 2026-11-23 |
| ermaozi01/free_clash_vpn | ⭐843 | 2026-11-23 |
| SoliSpirit/v2ray-configs | ⭐650 | 2026-11-23 |
| 10Dream/sub-mod | ⭐24 | 2026-11-23 |
| 15605875200-spec/abaaba | ⭐4 | 2026-11-23 |
| 2dust/v2rayN | ⭐121238 | 2026-11-23 |
| A-z-exe/SchnellVPN | ⭐4 | 2026-11-23 |
| ANT1VEN0M/BunkerVPN | ⭐6 | 2026-11-23 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-23 |
| BillBlueInnit/boxpilot | ⭐7 | 2026-11-23 |
| CCSH/IPTV | ⭐568 | 2026-11-23 |
| DiningFactory/panda-vpn-pro | ⭐18211 | 2026-11-23 |
| GXUser7/yumi | ⭐20 | 2026-11-23 |
| Jsnzkpg/Jsnzkpg | ⭐4418 | 2026-11-23 |
| KH-Danial/my.vtoray.con | ⭐4 | 2026-11-23 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-23 |
| LancelotRar/best-cf-ips | ⭐1722 | 2026-11-23 |
| LancelotRar/free-subs | ⭐137 | 2026-11-23 |
| Leadaxe/LxBox | ⭐778 | 2026-11-23 |
| Lemonochka/keqdroid | ⭐189 | 2026-11-23 |
| MFSGA/Chimera | ⭐5 | 2026-11-23 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-23 |
| Mistgate/mistgate | ⭐321 | 2026-11-23 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-23 |
| Mr-Meshky/vify | ⭐58 | 2026-11-23 |
| MrTheory/os-xray | ⭐93 | 2026-11-23 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-23 |
| OpenNetCN/clash | ⭐663 | 2026-11-23 |
| PavelLizunov/VPNRouter | ⭐8 | 2026-11-23 |
| Romaxa55/MegaV_Public | ⭐109 | 2026-11-23 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-23 |
| Surfboardv2ray/TGParse | ⭐297 | 2026-11-23 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-23 |
| TelegaVPN/free-vpn-keys | ⭐13 | 2026-11-23 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-23 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-23 |
| Voya9e/Clash-meta-Config | ⭐5 | 2026-11-23 |
| XVSVTsama/XVSVT-Clash-Config | ⭐23 | 2026-11-23 |
| ZeroDeng01/sublinkPro | ⭐1760 | 2026-11-23 |
| abshare/abshare.github.io | ⭐1128 | 2026-11-23 |
| animeshkundu/github-router | ⭐5 | 2026-11-23 |
| binbankm/Sub-One | ⭐195 | 2026-11-23 |
| bq2015/FreeProxies | ⭐942 | 2026-11-23 |
| braydos-h/vless-xtls-vision-installer | ⭐6 | 2026-11-23 |
| chaishpish/free_server_v2ray | ⭐8 | 2026-11-23 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-23 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐326 | 2026-11-23 |
| clashv2ray-hub/clashv2rayshare | ⭐7 | 2026-11-23 |
| crazypeace/xray-vless-reality | ⭐604 | 2026-11-23 |
| crossxx-labs/free-proxy | ⭐1874 | 2026-11-23 |
| currycan/sb-xray | ⭐16 | 2026-11-23 |
| cybersecplayground/V2Hive | ⭐7 | 2026-11-23 |
| deezertidal/fee-based | ⭐129 | 2026-11-23 |
| deezertidal/freevpn | ⭐903 | 2026-11-23 |
| dudul19/tomato-tunnel | ⭐6 | 2026-11-23 |
| eishare/Xray-go | ⭐98 | 2026-11-23 |
| elanski/proxy-preflight | ⭐6 | 2026-11-23 |
| ermaozi/get_subscribe | ⭐9521 | 2026-11-23 |
| fiamitaa/jichangtuijian | ⭐5 | 2026-11-23 |
| free-nodes/v2rayfree | ⭐15359 | 2026-11-23 |
| grisha-seleznev/free-vless-keys-russia | ⭐4 | 2026-11-23 |
| hm4reggggg/jichang | ⭐20 | 2026-11-23 |
| hshjmm/jichang | ⭐81 | 2026-11-23 |
| jacek4yang/rust-reality | ⭐6 | 2026-11-23 |
| jichangtuijian-cheap/cheap-airports | ⭐650 | 2026-11-23 |
| junjun266/FreeProxyGo | ⭐164 | 2026-11-23 |
| kazeyukiro/3m-ui | ⭐205 | 2026-11-23 |
| kilbertert/quick2api | ⭐20 | 2026-11-23 |
| kort0881/vpn-checker-backend | ⭐42 | 2026-11-23 |
| lerjtl/Testfree | ⭐23 | 2026-11-23 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：14049 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：4106 个节点
- `SoliSpirit/v2ray-configs/Protocols/vmess.txt`：2643 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：2456 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：1230 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：732 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：708 个节点
- `kasesm/Free-Config/vless_raw.txt`：465 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：319 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：226 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：162 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：143 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：126 个节点
- `15605875200-spec/abaaba/clash.yaml`：88 个节点
- `rtwo2/FastNodes/sub/top.txt`：88 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：86 个节点
- `aviamastersgh/vpn-free-russia/verified_configs.txt`：71 个节点
- `FLAT447/v2ray-lists/BLACK_LTE.txt`：60 个节点
- `VoroninaYanina/free-nodes/README→ndxy.fn0821.xyz`：44 个节点
- `MohammadBahemmat/V2ray-Collector/all_servers.txt`：40 个节点

## 2026-11-22 21:10

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**32** 个
- 原始提取节点：**97403** 条
- 两级去重后（完整链接 + 服务器:端口）：**20616** 条（剔除重复 76787 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 13875、xray 14260、clash 20051、singbox 19335
- 耗时：247 秒

### TCP 延迟分布

- 可达服务器：**0/20616**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**453** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 20616 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **46** 个仓库在 README 里给出订阅链接，从中提取 **97403** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 6 | 40000 |
| sakha1370/OpenRay | 6 | 16655 |
| shabane/kamaji | 6 | 11294 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5007 |
| kasesm/Free-Config | 6 | 3912 |
| cbusifabcap/daily_free_vpn | 6 | 3434 |
| rekt0ro/ProxyRift | 6 | 2754 |
| whoahaow/rjsxrd | 6 | 2239 |
| Areral/ScarletDevil | 3 | 2228 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 1980 |
| MohammadBahemmat/V2ray-Collector | 6 | 1472 |
| YawStar/Proxy-Hunter | 6 | 1301 |
| F0rc3Run/F0rc3Run | 6 | 947 |
| FLAT447/v2ray-lists | 6 | 741 |
| ProblemTheCode/SylphNet-public | 2 | 582 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 13368 |
| ss | 2649 |
| trojan | 1887 |
| vmess | 1796 |
| hysteria2 | 739 |
| tuic | 73 |
| ssr | 57 |
| hysteria | 47 |

### 输出文件

- `v2ray_sub.txt`（13875 条，base64 订阅）
- `xray_sub.txt`（14260 条，base64 订阅）
- `clash_sub.yaml`（20051 个代理）
- `singbox_sub.json`（19335 个 outbound）
- `nodes_uris.txt`（20616 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 56.2 | 53%（35/66） | 1823ms | 267 |
| zhuhaiuk/free-nodes | 47.0 | 50%（47/95） | 2945ms | 516 |
| WhiteDNS/WhiteVPN | 36.9 | 17%（1/6） | 804ms | 268 |
| JHC000abc/ProxyParseForSing-box | 32.8 | 23%（102/450） | 2190ms | 814 |
| Areral/ScarletDevil | 29.7 | 16%（106/649） | 1956ms | 41434 |
| hysteria350/free-jichang | 28.9 | 22%（7/32） | 2745ms | 5668 |
| VoroninaYanina/free-nodes | 28.2 | 20%（21/104） | 2660ms | 5932 |
| FLAT447/v2ray-lists | 26.6 | 9%（25/286） | 1574ms | 7660 |
| rekt0ro/ProxyRift | 26.2 | 12%（244/2111） | 1991ms | 67983 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 3432 |
| rtwo2/FastNodes | 20.0 | 0%（7/4034） | 1698ms | 9797326 |
| clash-s/clash-s.github.io | 18.5 | 1%（1/118） | 2011ms | 626 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分51.0/可用率0%/push1天前)、hello-world-1989/cn-news(分49.9/可用率53%/push1天前)、Areral/ScarletDevil(分48.2/可用率16%/push1天前)、rekt0ro/ProxyRift(分48.2/可用率12%/push1天前)、zhuhaiuk/free-nodes(分44.7/可用率50%/push1天前)、kasesm/Free-Config(分42.2/可用率3%/push1天前)、JHC000abc/ProxyParseForSing-box(分41.0/可用率23%/push1天前)、FLAT447/v2ray-lists(分40.9/可用率9%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐108 | 2026-11-22 |
| hello-world-1989/cn-news | ⭐669 | 2026-11-22 |
| Areral/ScarletDevil | ⭐15 | 2026-11-22 |
| zhuhaiuk/free-nodes | ⭐458 | 2026-11-22 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-21 |
| kasesm/Free-Config | ⭐43 | 2026-11-22 |
| FLAT447/v2ray-lists | ⭐116 | 2026-11-22 |
| hysteria350/free-jichang | ⭐75 | 2026-11-22 |
| sakha1370/OpenRay | ⭐256 | 2026-11-22 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-22 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-22 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-22 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-21 |
| 0xRadikal/Free-v2ray-Configs | ⭐920 | 2026-11-22 |
| cbusifabcap/daily_free_vpn | ⭐442 | 2026-11-22 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-22 |
| WhiteDNS/WhiteVPN | ⭐398 | 2026-11-20 |
| Mehinator/Derafsh | ⭐6 | 2026-11-21 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-22 |
| F0rc3Run/F0rc3Run | ⭐334 | 2026-11-22 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-22 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-21 |
| FanchangWang/clash_config | ⭐12 | 2026-11-22 |
| snakem982/proxypool | ⭐2294 | 2026-11-22 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-22 |
| clash-s/clash-s.github.io | ⭐37 | 2026-11-22 |
| whoahaow/rjsxrd | ⭐893 | 2026-11-22 |
| ishalumi/proxy-node-collector | ⭐39 | 2026-11-22 |
| Maskkost93/kizyak-vpn-4.0 | ⭐63 | 2026-11-22 |
| crashgfw/free-airport-nodes | ⭐310 | 2026-11-22 |
| cheshi888/freesub-v2 | ⭐6 | 2026-11-21 |
| HotDrify/drifyconfigs | ⭐10 | 2026-11-22 |
| ermaozi01/free_clash_vpn | ⭐842 | 2026-11-22 |
| igareck/vpn-configs-for-russia | ⭐9760 | 2026-11-22 |
| shabane/kamaji | ⭐173 | 2026-11-22 |
| MohammadBahemmat/V2ray-Collector | ⭐97 | 2026-11-22 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-22 |
| NiREvil/vless | ⭐1385 | 2026-11-22 |
| ZendanTeam/SS44-sub | ⭐4 | 2026-11-21 |
| 029danio/jichangfree | ⭐164 | 2026-11-22 |
| 2dust/v2rayN | ⭐121169 | 2026-11-22 |
| 7Sageer/sublink-worker | ⭐5611 | 2026-11-22 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-22 |
| BigDataScholar/claude-antiban-network | ⭐11 | 2026-11-22 |
| BillBlueInnit/boxpilot | ⭐7 | 2026-11-22 |
| CCSH/IPTV | ⭐567 | 2026-11-22 |
| DarknessShade/Masque-Generator | ⭐36 | 2026-11-22 |
| IRNova/NovaWorker | ⭐3457 | 2026-11-22 |
| John19187/The-40-Best-VPNs | ⭐2540 | 2026-11-22 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-22 |
| LancelotRar/best-cf-ips | ⭐1722 | 2026-11-22 |
| LancelotRar/free-subs | ⭐135 | 2026-11-22 |
| Leadaxe/LxBox | ⭐775 | 2026-11-22 |
| Lemonochka/keqdroid | ⭐188 | 2026-11-22 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-22 |
| Mistgate/mistgate | ⭐319 | 2026-11-22 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-22 |
| Mr-Meshky/vify | ⭐58 | 2026-11-22 |
| OpenNetCN/clash | ⭐663 | 2026-11-22 |
| PavelLizunov/VPNRouter | ⭐8 | 2026-11-22 |
| Re0XIAOPA/AutoScrapeFreeNodes | ⭐120 | 2026-11-22 |
| Romaxa55/MegaV_Public | ⭐109 | 2026-11-22 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-22 |
| SnishaperTeam/FlowWeaver | ⭐7 | 2026-11-22 |
| Surfboardv2ray/TGParse | ⭐296 | 2026-11-22 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-22 |
| TelegaVPN/free-vpn-keys | ⭐13 | 2026-11-22 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-22 |
| XVSVTsama/XVSVT-Clash-Config | ⭐23 | 2026-11-22 |
| YuanDevTeam/OneXray | ⭐858 | 2026-11-22 |
| ZaunEkko/ekko-rules | ⭐5 | 2026-11-22 |
| abshare/abshare.github.io | ⭐1126 | 2026-11-22 |
| abshare3/abshare3.github.io | ⭐352 | 2026-11-22 |
| adiwzx/freenode | ⭐383 | 2026-11-22 |
| alireza0/s-ui | ⭐10368 | 2026-11-22 |
| bgpeer/nodekit | ⭐14 | 2026-11-22 |
| bojieli/agentswap | ⭐7 | 2026-11-22 |
| bq2015/FreeProxies | ⭐942 | 2026-11-22 |
| chaishpish/free_server_v2ray | ⭐8 | 2026-11-22 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-22 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：14822 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1136 个节点
- `kasesm/Free-Config/vless_raw.txt`：596 个节点
- `shabane/kamaji/hub/self/tested/merged.txt`：520 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：447 个节点
- `MohammadBahemmat/V2ray-Collector/all_servers.txt`：445 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：424 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：324 个节点
- `rekt0ro/ProxyRift/subscriptions/all-base64.txt`：289 个节点
- `rtwo2/FastNodes/sub/top.txt`：243 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：177 个节点
- `ZendanTeam/SS44-sub/SS44-gold.txt`：105 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：93 个节点
- `kasesm/Free-Config/ss_raw.txt`：84 个节点
- `adiwzx/freenode/adispeed.txt`：77 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：75 个节点
- `kasesm/Free-Config/vmess_raw.txt`：72 个节点
- `FLAT447/v2ray-lists/BLACK_LTE.txt`：58 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/Config_no_cf.txt`：57 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：57 个节点

## 2026-11-21 21:13

### 概览

- 扫描仓库：**108** 个
- 抓取订阅文件：**33** 个
- 原始提取节点：**171829** 条
- 两级去重后（完整链接 + 服务器:端口）：**28433** 条（剔除重复 143396 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 20861、xray 20939、clash 27818、singbox 26945
- 耗时：364 秒

### TCP 延迟分布

- 可达服务器：**0/28397**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1959** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 28397 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **62** 个仓库在 README 里给出订阅链接，从中提取 **171829** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24936 |
| sakha1370/OpenRay | 6 | 15693 |
| aviamastersgh/vpn-free-russia | 4 | 11264 |
| kasesm/Free-Config | 6 | 8002 |
| cbusifabcap/daily_free_vpn | 6 | 7592 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5498 |
| rekt0ro/ProxyRift | 6 | 4042 |
| Andy181-github/Autoscrapefreenodes | 6 | 2928 |
| Areral/ScarletDevil | 3 | 2186 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 2048 |
| Maskkost93/kizyak-vpn-4.0 | 6 | 1575 |
| YawStar/Proxy-Hunter | 6 | 1432 |
| F0rc3Run/F0rc3Run | 6 | 968 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 17449 |
| vmess | 4049 |
| ss | 3749 |
| trojan | 2253 |
| hysteria2 | 755 |
| tuic | 74 |
| ssr | 56 |
| hysteria | 48 |

### 输出文件

- `v2ray_sub.txt`（20861 条，base64 订阅）
- `xray_sub.txt`（20939 条，base64 订阅）
- `clash_sub.yaml`（27818 个代理）
- `singbox_sub.json`（26945 个 outbound）
- `nodes_uris.txt`（28433 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| zhuhaiuk/free-nodes | 59.4 | 55%（48/88） | 1451ms | 494 |
| hello-world-1989/cn-news | 37.2 | 53%（33/62） | -ms | 255 |
| WhiteDNS/WhiteVPN | 36.9 | 17%（1/6） | 804ms | 199 |
| JHC000abc/ProxyParseForSing-box | 30.6 | 23%（99/434） | 2568ms | 705 |
| 0xRadikal/Free-v2ray-Configs | 30.4 | 14%（106/776） | 1524ms | 360700 |
| VoroninaYanina/free-nodes | 29.2 | 22%（15/68） | 2712ms | 5404 |
| hysteria350/free-jichang | 28.9 | 22%（7/32） | 2745ms | 5140 |
| ermaozi01/free_clash_vpn | 26.7 | 20%（57/285） | 2885ms | 1883 |
| rekt0ro/ProxyRift | 26.4 | 11%（244/2203） | 1887ms | 61611 |
| Areral/ScarletDevil | 25.9 | 17%（155/916） | 2648ms | 37020 |
| rtwo2/FastNodes | 23.3 | 0%（11/4083） | 1153ms | 9717326 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 2904 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分52.7/可用率0%/push1天前)、zhuhaiuk/free-nodes(分50.5/可用率55%/push1天前)、rekt0ro/ProxyRift(分48.8/可用率11%/push1天前)、0xRadikal/Free-v2ray-Configs(分46.9/可用率14%/push1天前)、Areral/ScarletDevil(分46.2/可用率17%/push1天前)、10Dream/sub-mod(分41.0/可用率0%/push1天前)、WhiteDNS/WhiteVPN(分40.8/可用率17%/push1天前)、hello-world-1989/cn-news(分40.5/可用率53%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐108 | 2026-11-21 |
| zhuhaiuk/free-nodes | ⭐458 | 2026-11-21 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-21 |
| 0xRadikal/Free-v2ray-Configs | ⭐915 | 2026-11-21 |
| Areral/ScarletDevil | ⭐15 | 2026-11-21 |
| 10Dream/sub-mod | ⭐24 | 2026-11-21 |
| hello-world-1989/cn-news | ⭐668 | 2026-11-21 |
| kasesm/Free-Config | ⭐43 | 2026-11-21 |
| SoliSpirit/v2ray-configs | ⭐647 | 2026-11-21 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-21 |
| aviamastersgh/vpn-free-russia | ⭐78 | 2026-11-21 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-21 |
| hysteria350/free-jichang | ⭐74 | 2026-11-21 |
| sakha1370/OpenRay | ⭐256 | 2026-11-21 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-21 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-21 |
| WhiteDNS/WhiteVPN | ⭐398 | 2026-11-20 |
| ermaozi01/free_clash_vpn | ⭐841 | 2026-11-21 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-21 |
| igareck/vpn-configs-for-russia | ⭐9733 | 2026-11-21 |
| cbusifabcap/daily_free_vpn | ⭐439 | 2026-11-21 |
| Maskkost93/kizyak-vpn-4.0 | ⭐63 | 2026-11-21 |
| cheshi888/freesub-v2 | ⭐6 | 2026-11-21 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-21 |
| fmw86/free-proxy-pool | ⭐10 | 2026-11-21 |
| F0rc3Run/F0rc3Run | ⭐331 | 2026-11-21 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-21 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-21 |
| snakem982/proxypool | ⭐2292 | 2026-11-21 |
| FLAT447/v2ray-lists | ⭐115 | 2026-11-21 |
| FanchangWang/clash_config | ⭐12 | 2026-11-21 |
| clash-s/clash-s.github.io | ⭐37 | 2026-11-21 |
| ishalumi/proxy-node-collector | ⭐39 | 2026-11-21 |
| Mehinator/Derafsh | ⭐6 | 2026-11-21 |
| crashgfw/free-airport-nodes | ⭐309 | 2026-11-21 |
| RKPchannel/RKP_bypass_configs | ⭐151 | 2026-11-21 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-20 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-21 |
| NiREvil/vless | ⭐1385 | 2026-11-21 |
| 2dust/v2rayN | ⭐121110 | 2026-11-21 |
| 2lab-ai/llmux | ⭐10 | 2026-11-21 |
| 3000S-HTTP/sNSub | ⭐5 | 2026-11-21 |
| 5VNetwork/VX | ⭐263 | 2026-11-21 |
| 7Sageer/sublink-worker | ⭐5604 | 2026-11-21 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-11-21 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-21 |
| BROadmin/BROray | ⭐7 | 2026-11-21 |
| CCSH/IPTV | ⭐565 | 2026-11-21 |
| CMMUU/serylane | ⭐45 | 2026-11-21 |
| HlONGlin/IceFlow | ⭐7 | 2026-11-21 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-21 |
| LancelotRar/best-cf-ips | ⭐1716 | 2026-11-21 |
| LancelotRar/free-subs | ⭐135 | 2026-11-21 |
| Lemonochka/keqdroid | ⭐187 | 2026-11-21 |
| MFSGA/Chimera | ⭐5 | 2026-11-21 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-21 |
| Mistgate/mistgate | ⭐318 | 2026-11-21 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-21 |
| Mr-Meshky/vify | ⭐58 | 2026-11-21 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-21 |
| OpenNetCN/clash | ⭐660 | 2026-11-21 |
| PavelLizunov/VPNRouter | ⭐8 | 2026-11-21 |
| Romaxa55/MegaV_Public | ⭐109 | 2026-11-21 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-21 |
| SplitGemini/Clash_configuration | ⭐24 | 2026-11-21 |
| SubBoost/subboost | ⭐1096 | 2026-11-21 |
| Surfboardv2ray/TGParse | ⭐296 | 2026-11-21 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-21 |
| TelegaVPN/free-vpn-keys | ⭐13 | 2026-11-21 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-21 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-21 |
| VpnNetwork01/vpn-net | ⭐477 | 2026-11-21 |
| XVSVTsama/XVSVT-Clash-Config | ⭐22 | 2026-11-21 |
| aaANDkk/ClashConfig | ⭐13 | 2026-11-21 |
| abshare/abshare.github.io | ⭐1125 | 2026-11-21 |
| alireza0/s-ui | ⭐10362 | 2026-11-21 |
| animeshkundu/github-router | ⭐5 | 2026-11-21 |
| bgpeer/nodekit | ⭐14 | 2026-11-21 |
| bq2015/FreeProxies | ⭐937 | 2026-11-21 |
| chaishpish/free_server_v2ray | ⭐7 | 2026-11-21 |
| chuali-zi/Clash_chain_builder | ⭐7 | 2026-11-21 |
| clashnode2025/clashnode2025.github.io | ⭐17 | 2026-11-21 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-21 |
| clashnyanpasunode/clashnyanpasunode.github.io | ⭐9 | 2026-11-21 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐326 | 2026-11-21 |
| clashv2ray-hub/clashv2rayshare | ⭐7 | 2026-11-21 |
| clashxray/clashxray.github.io | ⭐7 | 2026-11-21 |
| crazypeace/v2rayN-3.29-VLESS | ⭐149 | 2026-11-21 |
| crossxx-labs/free-proxy | ⭐1874 | 2026-11-21 |
| currycan/sb-xray | ⭐16 | 2026-11-21 |
| cybersecplayground/V2Hive | ⭐7 | 2026-11-21 |
| deezertidal/fee-based | ⭐129 | 2026-11-21 |
| deezertidal/freevpn | ⭐903 | 2026-11-21 |
| dmulle12/rules | ⭐5 | 2026-11-21 |
| elanski/proxy-preflight | ⭐6 | 2026-11-21 |
| ermaozi/get_subscribe | ⭐9513 | 2026-11-21 |
| farvater-app/farvater | ⭐84 | 2026-11-21 |
| fiamitaa/jichangtuijian | ⭐5 | 2026-11-21 |
| free-nodes/v2rayfree | ⭐15306 | 2026-11-21 |
| free-v2ray/free-v2ray.github.io | ⭐67 | 2026-11-21 |
| freeclashn/freeclashn.github.io | ⭐8 | 2026-11-21 |
| freeclashssr/freeclashssr.github.io | ⭐8 | 2026-11-21 |
| freev2rayw/freev2rayw.github.io | ⭐21 | 2026-11-21 |
| fscarmen/ArgoX | ⭐2093 | 2026-11-21 |
| getmeridian/meridian | ⭐507 | 2026-11-21 |
| githubloon/githubloon.github.io | ⭐10 | 2026-11-21 |
| hm4reggggg/jichang | ⭐20 | 2026-11-21 |
| jacek4yang/rust-reality | ⭐6 | 2026-11-21 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：14659 个节点
- `10Dream/sub-mod/sub/base64/mix.txt`：3387 个节点
- `SoliSpirit/v2ray-configs/all_configs.txt`：2243 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：1796 个节点
- `kasesm/Free-Config/vless_raw.txt`：1262 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：847 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：558 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：385 个节点
- `kasesm/Free-Config/ss_raw.txt`：370 个节点
- `Andy181-github/Autoscrapefreenodes/artifacts/subs/mihomo.yaml`：366 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：342 个节点
- `Andy181-github/Autoscrapefreenodes/artifacts/subs/all.yaml`：277 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：277 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：220 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：189 个节点
- `kasesm/Free-Config/vmess_raw.txt`：180 个节点
- `kasesm/Free-Config/trojan_raw.txt`：135 个节点
- `rtwo2/FastNodes/sub/top.txt`：126 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：106 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：106 个节点

## 2026-11-20 21:19

### 概览

- 扫描仓库：**108** 个
- 抓取订阅文件：**30** 个
- 原始提取节点：**171464** 条
- 两级去重后（完整链接 + 服务器:端口）：**27402** 条（剔除重复 144062 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 19832、xray 19898、clash 26809、singbox 25999
- 耗时：749 秒

### TCP 延迟分布

- 可达服务器：**0/27366**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1248** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 27366 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **62** 个仓库在 README 里给出订阅链接，从中提取 **171464** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24842 |
| sakha1370/OpenRay | 6 | 15869 |
| shabane/kamaji | 6 | 10768 |
| aviamastersgh/vpn-free-russia | 4 | 10739 |
| cbusifabcap/daily_free_vpn | 6 | 6971 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5461 |
| rekt0ro/ProxyRift | 6 | 3210 |
| ishalumi/proxy-node-collector | 5 | 2550 |
| Areral/ScarletDevil | 3 | 2192 |
| whoahaow/rjsxrd | 6 | 1903 |
| MohammadBahemmat/V2ray-Collector | 6 | 1565 |
| YawStar/Proxy-Hunter | 6 | 1391 |
| F0rc3Run/F0rc3Run | 6 | 869 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 16616 |
| vmess | 3966 |
| ss | 3549 |
| trojan | 2259 |
| hysteria2 | 834 |
| tuic | 74 |
| ssr | 56 |
| hysteria | 48 |

### 输出文件

- `v2ray_sub.txt`（19832 条，base64 订阅）
- `xray_sub.txt`（19898 条，base64 订阅）
- `clash_sub.yaml`（26809 个代理）
- `singbox_sub.json`（25999 个 outbound）
- `nodes_uris.txt`（27402 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 65.8 | 58%（36/62） | 815ms | 243 |
| zhuhaiuk/free-nodes | 57.3 | 54%（53/99） | 1687ms | 467 |
| ermaozi01/free_clash_vpn | 41.8 | 26%（71/271） | 1089ms | 1763 |
| JHC000abc/ProxyParseForSing-box | 35.6 | 27%（85/317） | 2189ms | 600 |
| FLAT447/v2ray-lists | 34.5 | 15%（38/256） | 976ms | 5547 |
| 0xRadikal/Free-v2ray-Configs | 29.6 | 14%（110/798） | 1676ms | 350312 |
| VoroninaYanina/free-nodes | 29.2 | 22%（15/68） | 2712ms | 4876 |
| hysteria350/free-jichang | 28.9 | 22%（7/32） | 2745ms | 4612 |
| rekt0ro/ProxyRift | 25.0 | 12%（275/2304） | 2226ms | 54115 |
| Areral/ScarletDevil | 24.9 | 15%（150/986） | 2621ms | 32696 |
| rtwo2/FastNodes | 24.0 | 0%（14/4825） | 1041ms | 9637326 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 2376 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分54.9/可用率58%/push1天前)、rtwo2/FastNodes(分53.0/可用率0%/push1天前)、zhuhaiuk/free-nodes(分49.8/可用率54%/push1天前)、rekt0ro/ProxyRift(分47.8/可用率12%/push1天前)、0xRadikal/Free-v2ray-Configs(分46.6/可用率14%/push1天前)、Areral/ScarletDevil(分45.5/可用率15%/push1天前)、ermaozi01/free_clash_vpn(分43.9/可用率26%/push1天前)、FLAT447/v2ray-lists(分43.8/可用率15%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐668 | 2026-11-20 |
| rtwo2/FastNodes | ⭐108 | 2026-11-20 |
| zhuhaiuk/free-nodes | ⭐456 | 2026-11-20 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-20 |
| 0xRadikal/Free-v2ray-Configs | ⭐910 | 2026-11-20 |
| Areral/ScarletDevil | ⭐14 | 2026-11-20 |
| ermaozi01/free_clash_vpn | ⭐840 | 2026-11-20 |
| FLAT447/v2ray-lists | ⭐114 | 2026-11-20 |
| sakha1370/OpenRay | ⭐256 | 2026-11-20 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-20 |
| 10Dream/sub-mod | ⭐23 | 2026-11-20 |
| SoliSpirit/v2ray-configs | ⭐645 | 2026-11-20 |
| aviamastersgh/vpn-free-russia | ⭐77 | 2026-11-20 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-20 |
| hysteria350/free-jichang | ⭐74 | 2026-11-20 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-20 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-20 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-20 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-20 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-20 |
| Maskkost93/kizyak-vpn-4.0 | ⭐62 | 2026-11-20 |
| fmw86/free-proxy-pool | ⭐10 | 2026-11-20 |
| cheshi888/freesub-v2 | ⭐6 | 2026-11-20 |
| igareck/vpn-configs-for-russia | ⭐9723 | 2026-11-20 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-20 |
| MohammadBahemmat/V2ray-Collector | ⭐94 | 2026-11-20 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-20 |
| cbusifabcap/daily_free_vpn | ⭐436 | 2026-11-20 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-20 |
| snakem982/proxypool | ⭐2290 | 2026-11-20 |
| crashgfw/free-airport-nodes | ⭐309 | 2026-11-20 |
| F0rc3Run/F0rc3Run | ⭐326 | 2026-11-20 |
| Mehinator/Derafsh | ⭐6 | 2026-11-20 |
| TG-NAV/clashnode | ⭐44 | 2026-11-20 |
| clash-s/clash-s.github.io | ⭐36 | 2026-11-20 |
| clashv2rayu/clashv2rayu.github.io | ⭐27 | 2026-11-20 |
| FanchangWang/clash_config | ⭐12 | 2026-11-20 |
| HotDrify/drifyconfigs | ⭐8 | 2026-11-20 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-20 |
| NiREvil/vless | ⭐1383 | 2026-11-20 |
| SnapdragonLee/SystemProxy | ⭐139 | 2026-11-20 |
| shabane/kamaji | ⭐173 | 2026-11-19 |
| ishalumi/proxy-node-collector | ⭐38 | 2026-11-20 |
| 2dust/v2rayN | ⭐121044 | 2026-11-20 |
| 411A/V2RayDAR | ⭐35 | 2026-11-20 |
| 4n0nymou3/proxy-core-builder | ⭐81 | 2026-11-20 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-20 |
| Arman2122/tikray | ⭐5 | 2026-11-20 |
| BROadmin/BROray | ⭐7 | 2026-11-20 |
| CCSH/IPTV | ⭐564 | 2026-11-20 |
| CMMUU/serylane | ⭐45 | 2026-11-20 |
| DreamOfXM/diskwise | ⭐34 | 2026-11-20 |
| Gozargah/Masir | ⭐6 | 2026-11-20 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-20 |
| LancelotRar/free-subs | ⭐134 | 2026-11-20 |
| Lemonochka/keqdroid | ⭐186 | 2026-11-20 |
| MFSGA/Chimera | ⭐5 | 2026-11-20 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-20 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-20 |
| Mr-Meshky/vify | ⭐57 | 2026-11-20 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-20 |
| OpenNetCN/clash | ⭐660 | 2026-11-20 |
| Romaxa55/MegaV_Public | ⭐108 | 2026-11-20 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-20 |
| Surfboardv2ray/TGParse | ⭐296 | 2026-11-20 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-20 |
| TelegaVPN/free-vpn-keys | ⭐13 | 2026-11-20 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-20 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-20 |
| WhiteDNS/WhiteVPN | ⭐398 | 2026-11-20 |
| WiselessGroup/Crocell | ⭐22 | 2026-11-20 |
| XVSVTsama/XVSVT-Clash-Config | ⭐22 | 2026-11-20 |
| YuanDevTeam/OneXray | ⭐847 | 2026-11-20 |
| abshare/abshare.github.io | ⭐1125 | 2026-11-20 |
| afengleafs/ferridex | ⭐5 | 2026-11-20 |
| agentram/ovpn | ⭐18 | 2026-11-20 |
| aimalygin/xray-rust | ⭐48 | 2026-11-20 |
| bgpeer/nodekit | ⭐14 | 2026-11-20 |
| bq2015/FreeProxies | ⭐932 | 2026-11-20 |
| chaishpish/free_server_v2ray | ⭐7 | 2026-11-20 |
| clashbest/clashbest.github.io | ⭐7 | 2026-11-20 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-20 |
| clashstash/clashstash.github.io | ⭐10 | 2026-11-20 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐326 | 2026-11-20 |
| clashv2ray-hub/clashv2rayshare | ⭐7 | 2026-11-20 |
| crossxx-labs/free-proxy | ⭐1873 | 2026-11-20 |
| currycan/sb-xray | ⭐14 | 2026-11-20 |
| cybersecplayground/V2Hive | ⭐7 | 2026-11-20 |
| deezertidal/fee-based | ⭐129 | 2026-11-20 |
| deezertidal/freevpn | ⭐901 | 2026-11-20 |
| eiler2005/ghostroute | ⭐8 | 2026-11-20 |
| ermaozi/get_subscribe | ⭐9512 | 2026-11-20 |
| fiamitaa/jichangtuijian | ⭐5 | 2026-11-20 |
| flclashnode/flclashnode.github.io | ⭐169 | 2026-11-20 |
| free-nodes/v2rayfree | ⭐15271 | 2026-11-20 |
| freeclashmeta/freeclashmeta.github.io | ⭐23 | 2026-11-20 |
| freeclashx/freeclashx.github.io | ⭐9 | 2026-11-20 |
| freessrnode/freessrnode.github.io | ⭐10 | 2026-11-20 |
| freesurfboard/freesurfboard.github.io | ⭐13 | 2026-11-20 |
| freevpn2025/freevpn2025.github.io | ⭐10 | 2026-11-20 |
| hm4reggggg/jichang | ⭐20 | 2026-11-20 |
| huawuhen/vless-vision-reality-ash | ⭐10 | 2026-11-20 |
| hysteria2/hysteria2.github.io | ⭐22 | 2026-11-20 |
| hysteria2node/hysteria2node.github.io | ⭐16 | 2026-11-20 |
| imrui/xray-pilot | ⭐9 | 2026-11-20 |
| itzsepanta/RyxoN | ⭐6 | 2026-11-20 |
| jctz123/jichangtizi-youhuima | ⭐31 | 2026-11-20 |
| jdnei/JiChangTuiJian | ⭐1976 | 2026-11-20 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/ipv4_only.txt`：14151 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：2894 个节点
- `SoliSpirit/v2ray-configs/Protocols/vmess.txt`：2168 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：1870 个节点
- `ishalumi/proxy-node-collector/output/nodes_base64.txt`：1238 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：862 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：710 个节点
- `ishalumi/proxy-node-collector/output/nodes.txt`：570 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：449 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：311 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：283 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：227 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：201 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：176 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：142 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：138 个节点
- `rtwo2/FastNodes/sub/top.txt`：132 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：87 个节点
- `MohammadBahemmat/V2ray-Collector/all_servers.txt`：85 个节点
- `WhiteDNS/WhiteVPN/README→raw.githubusercontent.com`：70 个节点

## 2026-11-19 21:11

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**31** 个
- 原始提取节点：**165607** 条
- 两级去重后（完整链接 + 服务器:端口）：**28914** 条（剔除重复 136693 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 21060、xray 21345、clash 28292、singbox 27442
- 耗时：324 秒

### TCP 延迟分布

- 可达服务器：**0/28878**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2188** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 28878 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **39** 个仓库在 README 里给出订阅链接，从中提取 **165607** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 25034 |
| sakha1370/OpenRay | 6 | 15338 |
| aviamastersgh/vpn-free-russia | 4 | 11662 |
| shabane/kamaji | 6 | 10768 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5087 |
| rekt0ro/ProxyRift | 6 | 2802 |
| cbusifabcap/daily_free_vpn | 6 | 2147 |
| MohammadBahemmat/V2ray-Collector | 6 | 2050 |
| Areral/ScarletDevil | 3 | 1996 |
| whoahaow/rjsxrd | 6 | 1701 |
| YawStar/Proxy-Hunter | 6 | 1652 |
| F0rc3Run/F0rc3Run | 6 | 839 |
| Maskkost93/kizyak-vpn-4.0 | 6 | 663 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 18106 |
| vmess | 3957 |
| ss | 3682 |
| trojan | 2193 |
| hysteria2 | 803 |
| tuic | 73 |
| ssr | 54 |
| hysteria | 46 |

### 输出文件

- `v2ray_sub.txt`（21060 条，base64 订阅）
- `xray_sub.txt`（21345 条，base64 订阅）
- `clash_sub.yaml`（28292 个代理）
- `singbox_sub.json`（27442 个 outbound）
- `nodes_uris.txt`（28914 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 62.3 | 53%（31/58） | 846ms | 231 |
| zhuhaiuk/free-nodes | 55.5 | 50%（49/99） | 1529ms | 435 |
| JHC000abc/ProxyParseForSing-box | 39.1 | 30%（65/220） | 1924ms | 473 |
| ermaozi01/free_clash_vpn | 37.9 | 32%（81/251） | 2448ms | 1643 |
| Areral/ScarletDevil | 31.8 | 15%（147/979） | 1446ms | 28508 |
| FLAT447/v2ray-lists | 30.2 | 16%（37/233） | 1829ms | 5005 |
| 0xRadikal/Free-v2ray-Configs | 30.1 | 17%（100/582） | 1983ms | 339513 |
| hysteria350/free-jichang | 28.9 | 22%（7/32） | 2745ms | 4348 |
| rekt0ro/ProxyRift | 27.9 | 13%（279/2179） | 1846ms | 47523 |
| VoroninaYanina/free-nodes | 27.2 | 22%（7/32） | 3023ms | 4612 |
| YawStar/Proxy-Hunter | 25.2 | 15%（13/88） | 2528ms | 19260 |
| free-proxy-nodes/free-nodes | 22.9 | 10%（3/29） | 2384ms | 2112 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分53.1/可用率53%/push1天前)、10Dream/sub-mod(分50.5/可用率1%/push1天前)、rtwo2/FastNodes(分49.8/可用率0%/push1天前)、SoliSpirit/v2ray-configs(分49.2/可用率3%/push1天前)、Areral/ScarletDevil(分49.0/可用率15%/push1天前)、rekt0ro/ProxyRift(分48.9/可用率13%/push1天前)、zhuhaiuk/free-nodes(分48.6/可用率50%/push1天前)、0xRadikal/Free-v2ray-Configs(分47.0/可用率17%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐668 | 2026-11-19 |
| 10Dream/sub-mod | ⭐23 | 2026-11-19 |
| rtwo2/FastNodes | ⭐107 | 2026-11-19 |
| SoliSpirit/v2ray-configs | ⭐645 | 2026-11-19 |
| Areral/ScarletDevil | ⭐14 | 2026-11-19 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-19 |
| zhuhaiuk/free-nodes | ⭐454 | 2026-11-19 |
| 0xRadikal/Free-v2ray-Configs | ⭐909 | 2026-11-19 |
| ermaozi01/free_clash_vpn | ⭐840 | 2026-11-19 |
| FLAT447/v2ray-lists | ⭐112 | 2026-11-19 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-19 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-18 |
| aviamastersgh/vpn-free-russia | ⭐76 | 2026-11-19 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-19 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-19 |
| hysteria350/free-jichang | ⭐74 | 2026-11-19 |
| sakha1370/OpenRay | ⭐256 | 2026-11-19 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-19 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-19 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-19 |
| fmw86/free-proxy-pool | ⭐9 | 2026-11-19 |
| cheshi888/freesub-v2 | ⭐6 | 2026-11-19 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-18 |
| Maskkost93/kizyak-vpn-4.0 | ⭐62 | 2026-11-19 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-19 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-19 |
| MohammadBahemmat/V2ray-Collector | ⭐94 | 2026-11-19 |
| F0rc3Run/F0rc3Run | ⭐325 | 2026-11-19 |
| hamedcode/port-based-v2ray-configs | ⭐141 | 2026-11-19 |
| Alirewa/V2ray-Configs | ⭐43 | 2026-11-19 |
| snakem982/proxypool | ⭐2285 | 2026-11-19 |
| cbusifabcap/daily_free_vpn | ⭐433 | 2026-11-19 |
| crashgfw/free-airport-nodes | ⭐307 | 2026-11-19 |
| shabane/kamaji | ⭐173 | 2026-11-19 |
| cxddgtb/dljdsjq | ⭐26 | 2026-11-19 |
| Mehinator/Derafsh | ⭐6 | 2026-11-19 |
| SnapdragonLee/SystemProxy | ⭐139 | 2026-11-19 |
| miladtahanian/Config-Collector | ⭐49 | 2026-11-19 |
| MahanKenway/Freedom-V2Ray | ⭐124 | 2026-11-19 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-19 |
| chenzhihan1751-cyber/node-sub-zixf | ⭐10 | 2026-11-19 |
| HotDrify/drifyconfigs | ⭐8 | 2026-11-19 |
| NiREvil/vless | ⭐1382 | 2026-11-19 |
| igareck/vpn-configs-for-russia | ⭐9712 | 2026-11-19 |
| adop1344-bot/LetoVPN_free | ⭐6 | 2026-11-19 |
| 029danio/jichangfree | ⭐163 | 2026-11-19 |
| 2dust/v2rayN | ⭐120966 | 2026-11-19 |
| 2lab-ai/llmux | ⭐10 | 2026-11-19 |
| AdamWilliam69/nowhere- | ⭐19 | 2026-11-19 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-19 |
| CCSH/IPTV | ⭐564 | 2026-11-19 |
| CMMUU/serylane | ⭐45 | 2026-11-19 |
| DevDock-AI/claude-unlimited | ⭐354 | 2026-11-19 |
| Egor051/vpnbot | ⭐7 | 2026-11-19 |
| G1oow/SubBoost-Worker-Lite | ⭐15 | 2026-11-19 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-19 |
| LancelotRar/free-subs | ⭐134 | 2026-11-19 |
| Leadaxe/LxBox | ⭐769 | 2026-11-19 |
| MFSGA/Chimera | ⭐5 | 2026-11-19 |
| MaksimSamarin/AntiGoblin | ⭐31 | 2026-11-19 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-19 |
| Mistgate/mistgate | ⭐316 | 2026-11-19 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-19 |
| Mr-Meshky/vify | ⭐57 | 2026-11-19 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-19 |
| OpenNetCN/clash | ⭐658 | 2026-11-19 |
| PavelLizunov/VPNRouter | ⭐8 | 2026-11-19 |
| Q7DF1/XrayFA | ⭐148 | 2026-11-19 |
| Romaxa55/MegaV_Public | ⭐108 | 2026-11-19 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-19 |
| Surfboardv2ray/TGParse | ⭐296 | 2026-11-19 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-19 |
| TG-NAV/clashnode | ⭐44 | 2026-11-19 |
| TelegaVPN/free-vpn-keys | ⭐13 | 2026-11-19 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-19 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-19 |
| abshare/abshare.github.io | ⭐1125 | 2026-11-19 |
| abshare3/abshare3.github.io | ⭐351 | 2026-11-19 |
| aimalygin/xray-rust | ⭐47 | 2026-11-19 |
| aimalygin/xray-rust-mobile | ⭐11 | 2026-11-19 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：14080 个节点
- `10Dream/sub-mod/sub/base64/mix.txt`：4993 个节点
- `SoliSpirit/v2ray-configs/Protocols/vmess.txt`：2358 个节点
- `SoliSpirit/v2ray-configs/all_configs.txt`：2074 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：953 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：757 个节点
- `0xRadikal/Free-v2ray-Configs/verified/clash.yaml`：566 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：359 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：334 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：312 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：306 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：189 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：187 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：165 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：158 个节点
- `VOID-Anonymity/V.O.I.D-VPN_Bypass/url_work.txt`：139 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：125 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：106 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-2.txt`：101 个节点
- `rtwo2/FastNodes/sub/top.txt`：97 个节点

## 2026-11-18 21:11

### 概览

- 扫描仓库：**68** 个
- 抓取订阅文件：**37** 个
- 原始提取节点：**181951** 条
- 两级去重后（完整链接 + 服务器:端口）：**30455** 条（剔除重复 151496 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 22466、xray 22176、clash 29792、singbox 28878
- 耗时：302 秒

### TCP 延迟分布

- 可达服务器：**0/30423**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2363** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 30423 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **45** 个仓库在 README 里给出订阅链接，从中提取 **181951** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| 10Dream/sub-mod | 6 | 40000 |
| rtwo2/FastNodes | 6 | 40000 |
| SoliSpirit/v2ray-configs | 5 | 24288 |
| sakha1370/OpenRay | 6 | 15187 |
| shabane/kamaji | 6 | 11432 |
| aviamastersgh/vpn-free-russia | 4 | 10695 |
| AmazingCoderA/PypsCFG | 6 | 8735 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5622 |
| rekt0ro/ProxyRift | 6 | 3414 |
| Areral/ScarletDevil | 3 | 2466 |
| ishalumi/proxy-node-collector | 5 | 2352 |
| MohammadBahemmat/V2ray-Collector | 6 | 2145 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 2060 |
| cbusifabcap/daily_free_vpn | 6 | 1950 |
| bzfq21/proxy-singbox | 5 | 1911 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 19661 |
| vmess | 3934 |
| ss | 3378 |
| trojan | 2419 |
| hysteria2 | 891 |
| tuic | 69 |
| ssr | 56 |
| hysteria | 47 |

### 输出文件

- `v2ray_sub.txt`（22466 条，base64 订阅）
- `xray_sub.txt`（22176 条，base64 订阅）
- `clash_sub.yaml`（29792 个代理）
- `singbox_sub.json`（28878 个 outbound）
- `nodes_uris.txt`（30455 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 62.3 | 52%（26/50） | 677ms | 219 |
| HamoonSoleimani/Pr0xySh4rk | 56.5 | 50%（5/10） | 1415ms | 2446 |
| zhuhaiuk/free-nodes | 50.7 | 47%（43/92） | 1993ms | 408 |
| ermaozi01/free_clash_vpn | 50.6 | 38%（109/288） | 977ms | 1526 |
| HotDrify/drifyconfigs | 48.8 | 40%（6/15） | 1534ms | 20 |
| JHC000abc/ProxyParseForSing-box | 42.9 | 36%（35/98） | 2015ms | 361 |
| Areral/ScarletDevil | 30.3 | 16%（148/908） | 1857ms | 24242 |
| rekt0ro/ProxyRift | 30.2 | 15%（270/1827） | 1687ms | 41761 |
| 0xRadikal/Free-v2ray-Configs | 29.4 | 16%（88/539） | 1996ms | 328498 |
| hysteria350/free-jichang | 28.9 | 22%（7/32） | 2745ms | 3820 |
| VoroninaYanina/free-nodes | 27.2 | 22%（7/32） | 3023ms | 4084 |
| YawStar/Proxy-Hunter | 25.2 | 15%（13/88） | 2528ms | 16003 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分53.3/可用率0%/push1天前)、hello-world-1989/cn-news(分52.3/可用率52%/push1天前)、rekt0ro/ProxyRift(分49.6/可用率15%/push1天前)、HamoonSoleimani/Pr0xySh4rk(分49.1/可用率50%/push1天前)、sakha1370/OpenRay(分48.9/可用率0%/push1天前)、Areral/ScarletDevil(分47.8/可用率16%/push1天前)、ermaozi01/free_clash_vpn(分47.7/可用率38%/push1天前)、0xRadikal/Free-v2ray-Configs(分46.2/可用率16%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐107 | 2026-11-18 |
| hello-world-1989/cn-news | ⭐668 | 2026-11-18 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-18 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-18 |
| sakha1370/OpenRay | ⭐256 | 2026-11-18 |
| Areral/ScarletDevil | ⭐14 | 2026-11-18 |
| ermaozi01/free_clash_vpn | ⭐837 | 2026-11-18 |
| 0xRadikal/Free-v2ray-Configs | ⭐906 | 2026-11-18 |
| zhuhaiuk/free-nodes | ⭐452 | 2026-11-18 |
| JHC000abc/ProxyParseForSing-box | ⭐5 | 2026-11-18 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-18 |
| MohammadBahemmat/V2ray-Collector | ⭐94 | 2026-11-18 |
| HotDrify/drifyconfigs | ⭐7 | 2026-11-18 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-18 |
| aviamastersgh/vpn-free-russia | ⭐75 | 2026-11-18 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-18 |
| asgharkapk/Sub-Config-Extractor | ⭐63 | 2026-11-18 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-18 |
| hysteria350/free-jichang | ⭐74 | 2026-11-18 |
| ishalumi/proxy-node-collector | ⭐38 | 2026-11-18 |
| fmw86/free-proxy-pool | ⭐9 | 2026-11-18 |
| FLAT447/v2ray-lists | ⭐110 | 2026-11-18 |
| cheshi888/freesub-v2 | ⭐6 | 2026-11-18 |
| Maskkost93/kizyak-vpn-4.0 | ⭐60 | 2026-11-18 |
| Mehinator/Derafsh | ⭐5 | 2026-11-18 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-18 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-18 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-18 |
| hamedcode/port-based-v2ray-configs | ⭐141 | 2026-11-18 |
| Alirewa/V2ray-Configs | ⭐43 | 2026-11-18 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-18 |
| snakem982/proxypool | ⭐2285 | 2026-11-18 |
| crashgfw/free-airport-nodes | ⭐307 | 2026-11-18 |
| cxddgtb/dljdsjq | ⭐26 | 2026-11-18 |
| shabane/kamaji | ⭐173 | 2026-11-16 |
| SnapdragonLee/SystemProxy | ⭐139 | 2026-11-18 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-18 |
| miladtahanian/Config-Collector | ⭐49 | 2026-11-18 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-11-18 |
| MahanKenway/Freedom-V2Ray | ⭐123 | 2026-11-18 |
| chenzhihan1751-cyber/node-sub-zixf | ⭐10 | 2026-11-18 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-17 |
| NiREvil/vless | ⭐1382 | 2026-11-18 |
| RKPchannel/RKP_bypass_configs | ⭐149 | 2026-11-18 |
| SoliSpirit/v2ray-configs | ⭐644 | 2026-11-18 |
| 10Dream/sub-mod | ⭐23 | 2026-11-18 |
| adop1344-bot/LetoVPN_free | ⭐6 | 2026-11-18 |
| igareck/vpn-configs-for-russia | ⭐9678 | 2026-11-18 |
| cbusifabcap/daily_free_vpn | ⭐429 | 2026-11-18 |
| 2dust/v2rayN | ⭐120878 | 2026-11-18 |
| 2lab-ai/llmux | ⭐10 | 2026-11-18 |
| AandStep/ResultV | ⭐83 | 2026-11-18 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-18 |
| CCSH/IPTV | ⭐561 | 2026-11-18 |
| DreamOfXM/diskwise | ⭐33 | 2026-11-18 |
| Egor051/vpnbot | ⭐7 | 2026-11-18 |
| FanchangWang/clash_config | ⭐12 | 2026-11-18 |
| JohnWatsoon/WatTunnel | ⭐142 | 2026-11-18 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-18 |
| LancelotRar/free-subs | ⭐134 | 2026-11-18 |
| Leadaxe/LxBox | ⭐764 | 2026-11-18 |
| Lemonochka/keqdroid | ⭐184 | 2026-11-18 |
| Maoyangui/godusevpn | ⭐5 | 2026-11-18 |
| Medium1992/mihomo-proxy-ros | ⭐154 | 2026-11-18 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-18 |
| Mistgate/mistgate | ⭐314 | 2026-11-18 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-18 |
| Mr-Meshky/vify | ⭐57 | 2026-11-18 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：13900 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：5813 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：2634 个节点
- `SoliSpirit/v2ray-configs/Protocols/vmess.txt`：2548 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：702 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：689 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：499 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：338 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：313 个节点
- `ishalumi/proxy-node-collector/output/nodes_base64.txt`：309 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：227 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：213 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：194 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：193 个节点
- `FLAT447/v2ray-lists/BLACK_FULL.txt`：179 个节点
- `VOID-Anonymity/V.O.I.D-VPN_Bypass/url_work.txt`：176 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：168 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：153 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：148 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：136 个节点

## 2026-11-17 21:10

### 概览

- 扫描仓库：**68** 个
- 抓取订阅文件：**30** 个
- 原始提取节点：**119852** 条
- 两级去重后（完整链接 + 服务器:端口）：**24375** 条（剔除重复 95477 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 15873、xray 17294、clash 23640、singbox 22990
- 耗时：240 秒

### TCP 延迟分布

- 可达服务器：**0/24358**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**821** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 24358 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **39** 个仓库在 README 里给出订阅链接，从中提取 **119852** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 6 | 40000 |
| sakha1370/OpenRay | 6 | 16527 |
| AmazingCoderA/PypsCFG | 6 | 12107 |
| shabane/kamaji | 6 | 11432 |
| aviamastersgh/vpn-free-russia | 4 | 10849 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5086 |
| rekt0ro/ProxyRift | 6 | 3444 |
| cheshi888/freesub-v2 | 6 | 2496 |
| ishalumi/proxy-node-collector | 5 | 2473 |
| Areral/ScarletDevil | 3 | 2146 |
| MohammadBahemmat/V2ray-Collector | 6 | 2034 |
| bzfq21/proxy-singbox | 5 | 1971 |
| YawStar/Proxy-Hunter | 6 | 1790 |
| whoahaow/rjsxrd | 6 | 1737 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | 3 | 1030 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 16577 |
| ss | 2664 |
| trojan | 2025 |
| vmess | 2005 |
| hysteria2 | 940 |
| tuic | 70 |
| ssr | 52 |
| hysteria | 42 |

### 输出文件

- `v2ray_sub.txt`（15873 条，base64 订阅）
- `xray_sub.txt`（17294 条，base64 订阅）
- `clash_sub.yaml`（23640 个代理）
- `singbox_sub.json`（22990 个 outbound）
- `nodes_uris.txt`（24372 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| HamoonSoleimani/Pr0xySh4rk | 55.0 | 50%（2/4） | 1660ms | 1995 |
| HotDrify/drifyconfigs | 48.8 | 40%（6/15） | 1534ms | 16 |
| hello-world-1989/cn-news | 48.2 | 29%（12/42） | 307ms | 210 |
| ermaozi01/free_clash_vpn | 47.3 | 44%（134/307） | 2201ms | 1408 |
| zhuhaiuk/free-nodes | 45.3 | 42%（28/67） | 2333ms | 380 |
| YawStar/Proxy-Hunter | 31.9 | 19%（12/63） | 1900ms | 12772 |
| 0xRadikal/Free-v2ray-Configs | 31.4 | 18%（97/548） | 1824ms | 316953 |
| Areral/ScarletDevil | 31.3 | 14%（114/785） | 1483ms | 19630 |
| snakem982/proxypool | 30.0 | 14%（34/251） | 1581ms | 6531 |
| VoroninaYanina/free-nodes | 27.2 | 22%（7/32） | 3023ms | 3556 |
| rtwo2/FastNodes | 25.0 | 0%（16/5545） | 876ms | 9397326 |
| F0rc3Run/F0rc3Run | 23.6 | 11%（7/62） | 2387ms | 23944 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分53.5/可用率0%/push1天前)、aviamastersgh/vpn-free-russia(分48.7/可用率0%/push1天前)、Areral/ScarletDevil(分47.8/可用率14%/push1天前)、sakha1370/OpenRay(分47.3/可用率0%/push1天前)、0xRadikal/Free-v2ray-Configs(分46.8/可用率18%/push1天前)、hello-world-1989/cn-news(分46.3/可用率29%/push1天前)、HamoonSoleimani/Pr0xySh4rk(分45.8/可用率50%/push1天前)、ermaozi01/free_clash_vpn(分45.2/可用率44%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐106 | 2026-11-17 |
| aviamastersgh/vpn-free-russia | ⭐72 | 2026-11-17 |
| Areral/ScarletDevil | ⭐14 | 2026-11-17 |
| sakha1370/OpenRay | ⭐256 | 2026-11-17 |
| 0xRadikal/Free-v2ray-Configs | ⭐899 | 2026-11-17 |
| hello-world-1989/cn-news | ⭐667 | 2026-11-17 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-17 |
| ermaozi01/free_clash_vpn | ⭐837 | 2026-11-17 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-17 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-17 |
| zhuhaiuk/free-nodes | ⭐447 | 2026-11-17 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-17 |
| MohammadBahemmat/V2ray-Collector | ⭐94 | 2026-11-17 |
| snakem982/proxypool | ⭐2281 | 2026-11-17 |
| HotDrify/drifyconfigs | ⭐7 | 2026-11-17 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-17 |
| asgharkapk/Sub-Config-Extractor | ⭐62 | 2026-11-17 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-17 |
| shabane/kamaji | ⭐173 | 2026-11-16 |
| Maskkost93/kizyak-vpn-4.0 | ⭐60 | 2026-11-17 |
| fmw86/free-proxy-pool | ⭐9 | 2026-11-17 |
| ishalumi/proxy-node-collector | ⭐38 | 2026-11-17 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-17 |
| hamedcode/port-based-v2ray-configs | ⭐141 | 2026-11-17 |
| Alirewa/V2ray-Configs | ⭐43 | 2026-11-17 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-17 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-17 |
| cxddgtb/dljdsjq | ⭐26 | 2026-11-17 |
| crashgfw/free-airport-nodes | ⭐307 | 2026-11-17 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-15 |
| Mehinator/Derafsh | ⭐5 | 2026-11-15 |
| SnapdragonLee/SystemProxy | ⭐139 | 2026-11-17 |
| hysteria350/free-jichang | ⭐74 | 2026-11-17 |
| miladtahanian/Config-Collector | ⭐49 | 2026-11-17 |
| MahanKenway/Freedom-V2Ray | ⭐123 | 2026-11-17 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-17 |
| chenzhihan1751-cyber/node-sub-zixf | ⭐9 | 2026-11-17 |
| Eleven1985/Scrape-By-Country | ⭐29 | 2026-11-16 |
| jichangx/free-nodes | ⭐258 | 2026-11-17 |
| cheshi888/freesub-v2 | ⭐5 | 2026-11-15 |
| JHC000abc/ProxyParseForSing-box | ⭐4 | 2026-11-16 |
| adop1344-bot/LetoVPN_free | ⭐6 | 2026-11-17 |
| 2lab-ai/llmux | ⭐10 | 2026-11-17 |
| ATang007ZH/freenode | ⭐8 | 2026-11-17 |
| AdamWilliam69/nowhere- | ⭐18 | 2026-11-17 |
| Amesu-afk/TarnVPN | ⭐8 | 2026-11-17 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-17 |
| CCSH/IPTV | ⭐561 | 2026-11-17 |
| DiningFactory/panda-vpn-pro | ⭐17925 | 2026-11-17 |
| Dushnilin/tachyon-proxy | ⭐35 | 2026-11-17 |
| Egor051/vpnbot | ⭐7 | 2026-11-17 |
| G1oow/SubBoost-Worker-Lite | ⭐15 | 2026-11-17 |
| Jsnzkpg/Jsnzkpg | ⭐4399 | 2026-11-17 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-17 |
| LancelotRar/best-cf-ips | ⭐1692 | 2026-11-17 |
| LancelotRar/free-subs | ⭐134 | 2026-11-17 |
| Lemonochka/keqdroid | ⭐184 | 2026-11-17 |
| Leon406/SubCrawler | ⭐1583 | 2026-11-17 |
| LuckyOneTwoThree/dsh-hitchfin | ⭐7 | 2026-11-17 |
| MFSGA/Chimera | ⭐5 | 2026-11-17 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-17 |
| Mistgate/mistgate | ⭐307 | 2026-11-17 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-17 |
| Mr-Meshky/vify | ⭐57 | 2026-11-17 |
| Nelxi/ghostly-vpn | ⭐9 | 2026-11-17 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-17 |
| OpenNetCN/clash | ⭐657 | 2026-11-17 |
| RandomJackor/jichangtuijian2026 | ⭐59 | 2026-11-17 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/ipv4_only.txt`：14758 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：1838 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1244 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：728 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：567 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：510 个节点
- `ishalumi/proxy-node-collector/output/nodes_base64.txt`：496 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：461 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs.txt`：427 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：355 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：336 个节点
- `MohammadBahemmat/V2ray-Collector/servers/vless_servers.txt`：238 个节点
- `rtwo2/FastNodes/sub/top.txt`：226 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：218 个节点
- `YawStar/Proxy-Hunter/configs/proxy_configs.txt`：207 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：186 个节点
- `VOID-Anonymity/V.O.I.D-VPN_Bypass/url_work.txt`：184 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：181 个节点
- `Mehinator/Derafsh/derafsh_sub.txt`：134 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：128 个节点

## 2026-11-16 21:18

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**27** 个
- 原始提取节点：**160917** 条
- 两级去重后（完整链接 + 服务器:端口）：**29411** 条（剔除重复 131506 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 19190、xray 21406、clash 28678、singbox 27795
- 耗时：711 秒

### TCP 延迟分布

- 可达服务器：**0/29396**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2178** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 29396 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **42** 个仓库在 README 里给出订阅链接，从中提取 **160917** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| sakha1370/OpenRay | 6 | 16092 |
| aviamastersgh/vpn-free-russia | 4 | 11955 |
| AmazingCoderA/PypsCFG | 6 | 11487 |
| shabane/kamaji | 6 | 11432 |
| 0xRadikal/Free-v2ray-Configs | 6 | 6137 |
| rekt0ro/ProxyRift | 6 | 3278 |
| Areral/ScarletDevil | 3 | 2686 |
| ishalumi/proxy-node-collector | 5 | 2638 |
| cheshi888/freesub-v2 | 6 | 2310 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 2197 |
| whoahaow/rjsxrd | 6 | 2064 |
| bzfq21/proxy-singbox | 5 | 2027 |
| YawStar/Proxy-Hunter | 6 | 1515 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 20155 |
| ss | 3391 |
| trojan | 2480 |
| vmess | 2271 |
| hysteria2 | 944 |
| tuic | 70 |
| ssr | 56 |
| hysteria | 44 |

### 输出文件

- `v2ray_sub.txt`（19190 条，base64 订阅）
- `xray_sub.txt`（21406 条，base64 订阅）
- `clash_sub.yaml`（28678 个代理）
- `singbox_sub.json`（27795 个 outbound）
- `nodes_uris.txt`（29408 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| HamoonSoleimani/Pr0xySh4rk | 55.0 | 50%（2/4） | 1660ms | 1555 |
| ermaozi01/free_clash_vpn | 49.8 | 45%（132/292） | 1972ms | 1302 |
| hello-world-1989/cn-news | 46.5 | 29%（11/38） | 623ms | 198 |
| zhuhaiuk/free-nodes | 42.4 | 38%（27/71） | 2373ms | 337 |
| 0xRadikal/Free-v2ray-Configs | 30.7 | 14%（80/577） | 1505ms | 305064 |
| YawStar/Proxy-Hunter | 29.6 | 19%（6/31） | 2327ms | 9310 |
| VoroninaYanina/free-nodes | 27.2 | 22%（7/32） | 3023ms | 3292 |
| snakem982/proxypool | 25.8 | 20%（47/231） | 3064ms | 6187 |
| rtwo2/FastNodes | 25.5 | 0%（10/4189） | 778ms | 9317326 |
| Areral/ScarletDevil | 23.9 | 10%（41/400） | 2207ms | 15114 |
| F0rc3Run/F0rc3Run | 23.2 | 12%（7/56） | 2597ms | 22394 |
| Mehinator/Derafsh | 22.4 | 5%（6/124） | 1825ms | 3500 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分53.8/可用率0%/push1天前)、ermaozi01/free_clash_vpn(分46.0/可用率45%/push1天前)、0xRadikal/Free-v2ray-Configs(分45.1/可用率14%/push1天前)、HamoonSoleimani/Pr0xySh4rk(分45.0/可用率50%/push1天前)、hello-world-1989/cn-news(分44.8/可用率29%/push1天前)、sakha1370/OpenRay(分44.2/可用率0%/push1天前)、whoahaow/rjsxrd(分43.9/可用率2%/push1天前)、ishalumi/proxy-node-collector(分43.4/可用率0%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐105 | 2026-11-16 |
| ermaozi01/free_clash_vpn | ⭐836 | 2026-11-16 |
| 0xRadikal/Free-v2ray-Configs | ⭐893 | 2026-11-16 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-16 |
| hello-world-1989/cn-news | ⭐661 | 2026-11-16 |
| sakha1370/OpenRay | ⭐256 | 2026-11-16 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-16 |
| ishalumi/proxy-node-collector | ⭐38 | 2026-11-16 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-16 |
| Areral/ScarletDevil | ⭐14 | 2026-11-16 |
| 10Dream/sub-mod | ⭐23 | 2026-11-16 |
| zhuhaiuk/free-nodes | ⭐443 | 2026-11-16 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-16 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-16 |
| snakem982/proxypool | ⭐2281 | 2026-11-16 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-16 |
| aviamastersgh/vpn-free-russia | ⭐72 | 2026-11-16 |
| Mehinator/Derafsh | ⭐5 | 2026-11-15 |
| fmw86/free-proxy-pool | ⭐9 | 2026-11-16 |
| Maskkost93/kizyak-vpn-4.0 | ⭐60 | 2026-11-16 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-15 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-14 |
| Eleven1985/Scrape-By-Country | ⭐29 | 2026-11-16 |
| hamedcode/port-based-v2ray-configs | ⭐141 | 2026-11-16 |
| Alirewa/V2ray-Configs | ⭐43 | 2026-11-16 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-16 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-16 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-16 |
| MohammadBahemmat/V2ray-Collector | ⭐94 | 2026-11-16 |
| crashgfw/free-airport-nodes | ⭐305 | 2026-11-16 |
| cheshi888/freesub-v2 | ⭐5 | 2026-11-15 |
| cxddgtb/dljdsjq | ⭐26 | 2026-11-16 |
| asgharkapk/Sub-Config-Extractor | ⭐62 | 2026-11-14 |
| hysteria350/free-jichang | ⭐74 | 2026-11-16 |
| SnapdragonLee/SystemProxy | ⭐138 | 2026-11-16 |
| miladtahanian/Config-Collector | ⭐49 | 2026-11-16 |
| shabane/kamaji | ⭐173 | 2026-11-16 |
| MahanKenway/Freedom-V2Ray | ⭐123 | 2026-11-16 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-16 |
| chenzhihan1751-cyber/node-sub-zixf | ⭐9 | 2026-11-16 |
| adop1344-bot/LetoVPN_free | ⭐6 | 2026-11-16 |
| 029danio/jichangfree | ⭐162 | 2026-11-16 |
| 2dust/v2rayN | ⭐120739 | 2026-11-16 |
| 2lab-ai/llmux | ⭐10 | 2026-11-16 |
| 735754647/Free-Nodes | ⭐42 | 2026-11-16 |
| Amesu-afk/TarnVPN | ⭐8 | 2026-11-16 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-16 |
| CCSH/IPTV | ⭐558 | 2026-11-16 |
| Egor051/vpnbot | ⭐7 | 2026-11-16 |
| HotDrify/drifyconfigs | ⭐5 | 2026-11-16 |
| John19187/The-40-Best-VPNs | ⭐2451 | 2026-11-16 |
| KaWaIDeSuNe/dijiajichang | ⭐2309 | 2026-11-16 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-16 |
| LancelotRar/best-cf-ips | ⭐1688 | 2026-11-16 |
| LancelotRar/free-subs | ⭐134 | 2026-11-16 |
| Leadaxe/LxBox | ⭐759 | 2026-11-16 |
| Lemonochka/keqdroid | ⭐182 | 2026-11-16 |
| MFSGA/Chimera | ⭐5 | 2026-11-16 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-16 |
| Mistgate/mistgate | ⭐305 | 2026-11-16 |
| MohammadBahemmat/npvt-collector | ⭐10 | 2026-11-16 |
| Mr-Meshky/vify | ⭐57 | 2026-11-16 |
| Nelxi/ghostly-vpn | ⭐9 | 2026-11-16 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-16 |
| OpenNetCN/clash | ⭐655 | 2026-11-16 |
| PDFCraftTool/LibrePDF | ⭐20 | 2026-11-16 |
| Romaxa55/MegaV_Public | ⭐108 | 2026-11-16 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-16 |
| SubBoost/subboost | ⭐1081 | 2026-11-16 |
| Surfboardv2ray/TGParse | ⭐296 | 2026-11-16 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-16 |
| TG-NAV/clashnode | ⭐44 | 2026-11-16 |
| TelegaVPN/free-vpn-keys | ⭐11 | 2026-11-16 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-16 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-16 |
| YuanDevTeam/OneXray | ⭐809 | 2026-11-16 |
| ZaoHub/HopWorld | ⭐9 | 2026-11-16 |
| ZloyRadetski/skipi-box | ⭐26 | 2026-11-16 |
| aaANDkk/ClashConfig | ⭐13 | 2026-11-16 |
| aimalygin/xray-rust | ⭐43 | 2026-11-16 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：14471 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：5116 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：2369 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：1371 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：718 个节点
- `0xRadikal/Free-v2ray-Configs/verified/clash.yaml`：566 个节点
- `ishalumi/proxy-node-collector/output/nodes_base64.txt`：543 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：458 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：435 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：275 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：261 个节点
- `AmazingCoderA/PypsCFG/output/LiteWhiteList.txt`：236 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：217 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：197 个节点
- `rtwo2/FastNodes/sub/top.txt`：196 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：194 个节点
- `YawStar/Proxy-Hunter/configs/proxy_configs.txt`：181 个节点
- `HamoonSoleimani/Pr0xySh4rk/Pr0xySh4rk_SubBase64.txt`：180 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：176 个节点
- `VOID-Anonymity/V.O.I.D-VPN_Bypass/url_work.txt`：153 个节点

## 2026-11-15 21:10

### 概览

- 扫描仓库：**108** 个
- 抓取订阅文件：**34** 个
- 原始提取节点：**163245** 条
- 两级去重后（完整链接 + 服务器:端口）：**28210** 条（剔除重复 135035 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 19017、xray 20226、clash 27418、singbox 26668
- 耗时：278 秒

### TCP 延迟分布

- 可达服务器：**0/28196**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1536** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 28196 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **56** 个仓库在 README 里给出订阅链接，从中提取 **163245** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| sakha1370/OpenRay | 6 | 15892 |
| aviamastersgh/vpn-free-russia | 4 | 12115 |
| AmazingCoderA/PypsCFG | 6 | 10533 |
| shabane/kamaji | 6 | 10290 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5281 |
| rekt0ro/ProxyRift | 6 | 3394 |
| fmw86/free-proxy-pool | 4 | 3255 |
| ishalumi/proxy-node-collector | 5 | 2859 |
| Areral/ScarletDevil | 3 | 2270 |
| cheshi888/freesub-v2 | 6 | 2214 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 2126 |
| MohammadBahemmat/V2ray-Collector | 6 | 2105 |
| bzfq21/proxy-singbox | 5 | 2039 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 18338 |
| ss | 3301 |
| vmess | 2927 |
| trojan | 2496 |
| hysteria2 | 975 |
| tuic | 72 |
| ssr | 58 |
| hysteria | 43 |

### 输出文件

- `v2ray_sub.txt`（19017 条，base64 订阅）
- `xray_sub.txt`（20226 条，base64 订阅）
- `clash_sub.yaml`（27418 个代理）
- `singbox_sub.json`（26668 个 outbound）
- `nodes_uris.txt`（28209 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 54.7 | 52%（147/280） | 2011ms | 1198 |
| hello-world-1989/cn-news | 47.6 | 40%（15/38） | 1678ms | 186 |
| zhuhaiuk/free-nodes | 45.8 | 38%（21/56） | 1742ms | 313 |
| Areral/ScarletDevil | 30.6 | 21%（35/169） | 2322ms | 10142 |
| rtwo2/FastNodes | 26.8 | 0%（6/2688） | 563ms | 9237326 |
| shabane/kamaji | 25.5 | 5%（37/710） | 1359ms | 268472 |
| MohammadBahemmat/V2ray-Collector | 25.0 | 2%（7/338） | 1076ms | 31359 |
| aviamastersgh/vpn-free-russia | 24.8 | 0%（9/1972） | 922ms | 129883 |
| whoahaow/rjsxrd | 23.3 | 2%（110/6276） | 1326ms | 91766 |
| rekt0ro/ProxyRift | 23.3 | 10%（21/221） | 2226ms | 21383 |
| jichangx/free-nodes | 21.6 | 0%（1/368） | 1439ms | 7416 |
| FLAT447/v2ray-lists | 18.7 | 27%（16/60） | -ms | 2659 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分54.5/可用率0%/push1天前)、aviamastersgh/vpn-free-russia(分47.8/可用率0%/push1天前)、ermaozi01/free_clash_vpn(分47.7/可用率52%/push1天前)、Areral/ScarletDevil(分45.6/可用率21%/push1天前)、whoahaow/rjsxrd(分44.5/可用率2%/push1天前)、hello-world-1989/cn-news(分43.9/可用率40%/push1天前)、rekt0ro/ProxyRift(分42.9/可用率10%/push1天前)、MohammadBahemmat/V2ray-Collector(分42.2/可用率2%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐105 | 2026-11-15 |
| aviamastersgh/vpn-free-russia | ⭐71 | 2026-11-15 |
| ermaozi01/free_clash_vpn | ⭐835 | 2026-11-15 |
| Areral/ScarletDevil | ⭐14 | 2026-11-15 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-15 |
| hello-world-1989/cn-news | ⭐659 | 2026-11-15 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-15 |
| MohammadBahemmat/V2ray-Collector | ⭐94 | 2026-11-15 |
| zhuhaiuk/free-nodes | ⭐439 | 2026-11-15 |
| 10Dream/sub-mod | ⭐23 | 2026-11-15 |
| ishalumi/proxy-node-collector | ⭐38 | 2026-11-15 |
| fmw86/free-proxy-pool | ⭐9 | 2026-11-15 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-15 |
| 0xRadikal/Free-v2ray-Configs | ⭐884 | 2026-11-15 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-14 |
| asgharkapk/Sub-Config-Extractor | ⭐62 | 2026-11-14 |
| sakha1370/OpenRay | ⭐256 | 2026-11-15 |
| cheshi888/freesub-v2 | ⭐5 | 2026-11-15 |
| Mehinator/Derafsh | ⭐5 | 2026-11-15 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-15 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-15 |
| Eleven1985/Scrape-By-Country | ⭐29 | 2026-11-15 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-15 |
| hamedcode/port-based-v2ray-configs | ⭐140 | 2026-11-15 |
| Alirewa/V2ray-Configs | ⭐43 | 2026-11-15 |
| shabane/kamaji | ⭐173 | 2026-11-13 |
| Maskkost93/kizyak-vpn-4.0 | ⭐60 | 2026-11-15 |
| snakem982/proxypool | ⭐2277 | 2026-11-15 |
| cxddgtb/dljdsjq | ⭐26 | 2026-11-15 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-15 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-15 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-15 |
| crashgfw/free-airport-nodes | ⭐305 | 2026-11-15 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-15 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-15 |
| SnapdragonLee/SystemProxy | ⭐138 | 2026-11-15 |
| miladtahanian/Config-Collector | ⭐49 | 2026-11-15 |
| MahanKenway/Freedom-V2Ray | ⭐123 | 2026-11-15 |
| chenzhihan1751-cyber/node-sub-zixf | ⭐8 | 2026-11-15 |
| jafarm83/ConfigV2Ray | ⭐7 | 2026-11-15 |
| adop1344-bot/LetoVPN_free | ⭐6 | 2026-11-15 |
| 2dust/v2rayN | ⭐120662 | 2026-11-15 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-15 |
| ArixWorks/G-Tunnel | ⭐38 | 2026-11-15 |
| CCSH/IPTV | ⭐555 | 2026-11-15 |
| FanzhouStudio/HexagonProxy | ⭐24 | 2026-11-15 |
| G1oow/SubBoost-Worker-Lite | ⭐14 | 2026-11-15 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-15 |
| LancelotRar/best-cf-ips | ⭐1681 | 2026-11-15 |
| LancelotRar/free-subs | ⭐134 | 2026-11-15 |
| Leadaxe/LxBox | ⭐754 | 2026-11-15 |
| MFSGA/Chimera | ⭐5 | 2026-11-15 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-15 |
| MohammadBahemmat/npvt-collector | ⭐9 | 2026-11-15 |
| Mr-Meshky/vify | ⭐57 | 2026-11-15 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-15 |
| OpenNetCN/clash | ⭐652 | 2026-11-15 |
| RKPchannel/RKP_bypass_configs | ⭐146 | 2026-11-15 |
| RomanovCaesar/m-ui | ⭐46 | 2026-11-15 |
| Romaxa55/MegaV_Public | ⭐108 | 2026-11-15 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-15 |
| SnishaperTeam/FlowWeaver | ⭐7 | 2026-11-15 |
| Surfboardv2ray/TGParse | ⭐296 | 2026-11-15 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-15 |
| TG-NAV/clashnode | ⭐44 | 2026-11-15 |
| TelegaVPN/free-vpn-keys | ⭐10 | 2026-11-15 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-15 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-15 |
| XVSVTsama/XVSVT-Clash-Config | ⭐20 | 2026-11-15 |
| YuanDevTeam/OneXray | ⭐808 | 2026-11-15 |
| abshare/abshare.github.io | ⭐1123 | 2026-11-15 |
| abshare3/abshare3.github.io | ⭐345 | 2026-11-15 |
| adiwzx/freenode | ⭐382 | 2026-11-15 |
| aimalygin/xray-rust | ⭐42 | 2026-11-15 |
| aimalygin/xray-rust-mobile | ⭐11 | 2026-11-15 |
| bin1site1/V2rayFree | ⭐95 | 2026-11-15 |
| cfal/shoes | ⭐1309 | 2026-11-15 |
| chaishpish/free_server_v2ray | ⭐7 | 2026-11-15 |
| clash-s/clash-s.github.io | ⭐35 | 2026-11-15 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-15 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐326 | 2026-11-15 |
| clashv2ray-hub/clashv2rayshare | ⭐7 | 2026-11-15 |
| clashv2rayu/clashv2rayu.github.io | ⭐27 | 2026-11-15 |
| clashxw/clashxw.github.io | ⭐7 | 2026-11-15 |
| crossxx-labs/free-proxy | ⭐1870 | 2026-11-15 |
| currycan/sb-xray | ⭐14 | 2026-11-15 |
| cybersecplayground/V2Hive | ⭐7 | 2026-11-15 |
| deezertidal/fee-based | ⭐129 | 2026-11-15 |
| deezertidal/freevpn | ⭐896 | 2026-11-15 |
| eiler2005/ghostroute | ⭐8 | 2026-11-15 |
| ermaozi/get_subscribe | ⭐9483 | 2026-11-15 |
| everett7623/airport-recommendations-2026 | ⭐1528 | 2026-11-15 |
| fiamitaa/jichangtuijian | ⭐5 | 2026-11-15 |
| free-nodes/v2rayfree | ⭐15095 | 2026-11-15 |
| freeclashpro/freeclashpro.github.io | ⭐36 | 2026-11-15 |
| freejichang/freejichang.github.io | ⭐11 | 2026-11-15 |
| freevpnlist/freevpnlist.github.io | ⭐12 | 2026-11-15 |
| freevpnnode/freevpnnode.github.io | ⭐7 | 2026-11-15 |
| freevpnshare/freevpnshare.github.io | ⭐8 | 2026-11-15 |
| fscarmen/ArgoX | ⭐2089 | 2026-11-15 |
| fscarmen/sba | ⭐345 | 2026-11-15 |
| fscarmen/sing-box | ⭐6051 | 2026-11-15 |
| giantlucy/latest_jichang | ⭐9 | 2026-11-15 |
| hm4reggggg/jichang | ⭐20 | 2026-11-15 |
| hshjmm/jichang | ⭐66 | 2026-11-15 |
| hysteria350/free-jichang | ⭐74 | 2026-11-15 |
| inferno1978/Chimera-Project | ⭐74 | 2026-11-15 |
| jdnei/JiChangTuiJian | ⭐1776 | 2026-11-15 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：14474 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：2867 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：2289 个节点
- `ishalumi/proxy-node-collector/output/nodes_base64.txt`：1254 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：899 个节点
- `fmw86/free-proxy-pool/nodes_alive.txt`：806 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：713 个节点
- `ishalumi/proxy-node-collector/output/nodes.txt`：602 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：478 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：450 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：447 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：335 个节点
- `MohammadBahemmat/V2ray-Collector/all_servers.txt`：298 个节点
- `YawStar/Proxy-Hunter/configs/proxy_configs.txt`：250 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：207 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：203 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：198 个节点
- `VOID-Anonymity/V.O.I.D-VPN_Bypass/url_work.txt`：175 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：156 个节点
- `rtwo2/FastNodes/sub/top.txt`：123 个节点

## 2026-11-14 21:11

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**33** 个
- 原始提取节点：**196903** 条
- 两级去重后（完整链接 + 服务器:端口）：**30321** 条（剔除重复 166582 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 20812、xray 25930、clash 29859、singbox 28700
- 耗时：291 秒

### TCP 延迟分布

- 可达服务器：**0/30308**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2210** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 30308 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **44** 个仓库在 README 里给出订阅链接，从中提取 **196903** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 10 | 40000 |
| asgharkapk/Sub-Config-Extractor | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| sakha1370/OpenRay | 6 | 15306 |
| aviamastersgh/vpn-free-russia | 4 | 10886 |
| AmazingCoderA/PypsCFG | 6 | 10776 |
| shabane/kamaji | 6 | 10290 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5308 |
| fmw86/free-proxy-pool | 4 | 3213 |
| rekt0ro/ProxyRift | 6 | 2898 |
| cheshi888/freesub-v2 | 6 | 2427 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 6 | 2052 |
| Areral/ScarletDevil | 3 | 1932 |
| whoahaow/rjsxrd | 6 | 1833 |
| bzfq21/proxy-singbox | 5 | 1803 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 17089 |
| vmess | 5483 |
| ss | 3967 |
| trojan | 3200 |
| hysteria2 | 519 |
| ssr | 50 |
| hysteria | 8 |
| tuic | 5 |

### 输出文件

- `v2ray_sub.txt`（20812 条，base64 订阅）
- `xray_sub.txt`（25930 条，base64 订阅）
- `clash_sub.yaml`（29859 个代理）
- `singbox_sub.json`（28700 个 outbound）
- `nodes_uris.txt`（30272 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| rtwo2/FastNodes | 93.5 | 100%（1/1） | 1086ms | 9157326 |
| ermaozi01/free_clash_vpn | 59.6 | 60%（158/265） | 2019ms | 1126 |
| hello-world-1989/cn-news | 53.2 | 42%（16/38） | 1044ms | 174 |
| F0rc3Run/F0rc3Run | 51.3 | 49%（18/37） | 2125ms | 19275 |
| zhuhaiuk/free-nodes | 45.8 | 38%（21/56） | 1742ms | 291 |
| LeilaoMi/AutoMergePublicNodes-Optimized | 42.8 | 33%（1/3） | 1756ms | 2505 |
| FLAT447/v2ray-lists | 41.8 | 34%（16/47） | 1997ms | 2557 |
| Areral/ScarletDevil | 39.1 | 31%（28/91） | 2075ms | 5932 |
| rekt0ro/ProxyRift | 33.9 | 23%（11/47） | 2077ms | 15349 |
| 0xRadikal/Free-v2ray-Configs | 32.4 | 19%（175/929） | 1786ms | 284185 |
| Mehinator/Derafsh | 27.4 | 14%（3/21） | 2097ms | 1500 |
| bzfq21/proxy-singbox | 26.3 | 9%（3/32） | 1719ms | 5529 |

- 本次采集优先级（质量从高到低）：rtwo2/FastNodes(分63.1/可用率100%/push1天前)、10Dream/sub-mod(分52.8/可用率0%/push1天前)、ermaozi01/free_clash_vpn(分50.2/可用率60%/push1天前)、Areral/ScarletDevil(分48.7/可用率31%/push1天前)、rekt0ro/ProxyRift(分47.8/可用率23%/push1天前)、F0rc3Run/F0rc3Run(分47.4/可用率49%/push1天前)、aviamastersgh/vpn-free-russia(分45.0/可用率0%/push1天前)、hello-world-1989/cn-news(分44.9/可用率42%/push1天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| rtwo2/FastNodes | ⭐104 | 2026-11-14 |
| 10Dream/sub-mod | ⭐23 | 2026-11-14 |
| ermaozi01/free_clash_vpn | ⭐835 | 2026-11-14 |
| Areral/ScarletDevil | ⭐14 | 2026-11-14 |
| rekt0ro/ProxyRift | ⭐6 | 2026-11-14 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-14 |
| aviamastersgh/vpn-free-russia | ⭐71 | 2026-11-14 |
| hello-world-1989/cn-news | ⭐656 | 2026-11-14 |
| 0xRadikal/Free-v2ray-Configs | ⭐867 | 2026-11-14 |
| LeilaoMi/AutoMergePublicNodes-Optimized | ⭐47 | 2026-11-14 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-14 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-14 |
| MohammadBahemmat/V2ray-Collector | ⭐93 | 2026-11-14 |
| sakha1370/OpenRay | ⭐256 | 2026-11-14 |
| Mehinator/Derafsh | ⭐5 | 2026-11-14 |
| zhuhaiuk/free-nodes | ⭐434 | 2026-11-14 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-14 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-14 |
| fmw86/free-proxy-pool | ⭐8 | 2026-11-14 |
| FLAT447/v2ray-lists | ⭐104 | 2026-11-13 |
| shabane/kamaji | ⭐173 | 2026-11-13 |
| cheshi888/freesub-v2 | ⭐5 | 2026-11-14 |
| Eleven1985/Scrape-By-Country | ⭐29 | 2026-11-14 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-14 |
| hamedcode/port-based-v2ray-configs | ⭐140 | 2026-11-14 |
| Alirewa/V2ray-Configs | ⭐43 | 2026-11-14 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-14 |
| Mokafela/Config-Finder | ⭐17 | 2026-11-14 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-14 |
| SnapdragonLee/SystemProxy | ⭐138 | 2026-11-14 |
| cxddgtb/dljdsjq | ⭐26 | 2026-11-14 |
| Maskkost93/kizyak-vpn-4.0 | ⭐60 | 2026-11-14 |
| crashgfw/free-airport-nodes | ⭐305 | 2026-11-13 |
| miladtahanian/Config-Collector | ⭐48 | 2026-11-14 |
| snakem982/proxypool | ⭐2272 | 2026-11-14 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-11-14 |
| MahanKenway/Freedom-V2Ray | ⭐123 | 2026-11-14 |
| Idolvpn/Automate-V2ray-Config-Collector | ⭐16 | 2026-11-14 |
| chenzhihan1751-cyber/node-sub-zixf | ⭐8 | 2026-11-14 |
| adop1344-bot/LetoVPN_free | ⭐6 | 2026-11-14 |
| 2dust/v2rayN | ⭐120599 | 2026-11-14 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-14 |
| Bailin-Love/CFLark-Harmony | ⭐30 | 2026-11-14 |
| CCSH/IPTV | ⭐554 | 2026-11-14 |
| Dushnilin/tachyon-proxy | ⭐32 | 2026-11-14 |
| Efration/ZerondOne | ⭐5 | 2026-11-14 |
| Egor051/vpnbot | ⭐7 | 2026-11-14 |
| EikeiDev/remnawave-configs | ⭐10 | 2026-11-14 |
| G1oow/SubBoost-Worker-Lite | ⭐14 | 2026-11-14 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-14 |
| LancelotRar/best-cf-ips | ⭐1668 | 2026-11-14 |
| LancelotRar/free-subs | ⭐134 | 2026-11-14 |
| MFSGA/Chimera | ⭐5 | 2026-11-14 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-14 |
| Mistgate/mistgate | ⭐299 | 2026-11-14 |
| MohammadBahemmat/npvt-collector | ⭐9 | 2026-11-14 |
| Mr-Meshky/vify | ⭐56 | 2026-11-14 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-14 |
| NezZeen/CoreShift-Release | ⭐14 | 2026-11-14 |
| OpenNetCN/clash | ⭐652 | 2026-11-14 |
| Q7DF1/XrayFA | ⭐145 | 2026-11-14 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-14 |
| RandomJackor/jichangtuijian2026 | ⭐54 | 2026-11-14 |
| Re0XIAOPA/AutoScrapeFreeNodes | ⭐118 | 2026-11-14 |
| Romaxa55/MegaV_Public | ⭐107 | 2026-11-14 |
| Saekisui/claude-p-pipeline | ⭐96 | 2026-11-14 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-14 |
| SpecterLogic/Drkozol | ⭐5 | 2026-11-14 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-14 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-14 |
| TG-NAV/clashnode | ⭐44 | 2026-11-14 |
| TelegaVPN/free-vpn-keys | ⭐10 | 2026-11-14 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-14 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-14 |
| YuanDevTeam/OneXray | ⭐803 | 2026-11-14 |
| ZeroDeng01/sublinkPro | ⭐1754 | 2026-11-14 |
| aaANDkk/ClashConfig | ⭐13 | 2026-11-14 |
| aimalygin/xray-rust-mobile | ⭐11 | 2026-11-14 |
| asgharkapk/Sub-Config-Extractor | ⭐62 | 2026-11-14 |
| bin1site1/V2rayFree | ⭐95 | 2026-11-14 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/verified_tls.txt`：8204 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：6296 个节点
- `10Dream/sub-mod/sub/normal/mix.txt`：5919 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：2877 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/Surfboardv2ray/TGParse/splitted/mixed.yaml`：1853 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：754 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：511 个节点
- `rtwo2/FastNodes/sub/verified.txt`：491 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：400 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：372 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：301 个节点
- `sakha1370/OpenRay/output/converted/all_valid_proxies_singbox_config.json`：274 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：252 个节点
- `rtwo2/FastNodes/sub/top.txt`：237 个节点
- `F0rc3Run/F0rc3Run/Best-Results/proxies.txt`：223 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：194 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：158 个节点
- `R3ZARAHIMI/tg-v2ray-configs-every2h/conf-week.txt`：139 个节点
- `rekt0ro/ProxyRift/subscriptions/all.txt`：133 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：110 个节点

## 2026-11-13 21:12

### 概览

- 扫描仓库：**108** 个
- 抓取订阅文件：**43** 个
- 原始提取节点：**166119** 条
- 两级去重后（完整链接 + 服务器:端口）：**16853** 条（剔除重复 149266 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 11828、xray 14064、clash 16645、singbox 16013
- 耗时：376 秒

### TCP 延迟分布

- 可达服务器：**0/16824**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**2004** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 16824 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **71** 个仓库在 README 里给出订阅链接，从中提取 **166119** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| Eleven1985/Scrape-By-Country | 6 | 40000 |
| 10Dream/sub-mod | 6 | 40000 |
| aviamastersgh/vpn-free-russia | 4 | 11505 |
| shabane/kamaji | 6 | 10290 |
| AmazingCoderA/PypsCFG | 6 | 9462 |
| hamedcode/port-based-v2ray-configs | 6 | 6661 |
| MahanKenway/Freedom-V2Ray | 6 | 6010 |
| 0xRadikal/Free-v2ray-Configs | 6 | 5800 |
| Andy181-github/Autoscrapefreenodes | 6 | 4384 |
| fmw86/free-proxy-pool | 4 | 3198 |
| rekt0ro/ProxyRift | 6 | 2902 |
| chenzhihan1751-cyber/node-sub-zixf | 3 | 2718 |
| cheshi888/freesub-v2 | 6 | 2379 |
| Alirewa/V2ray-Configs | 4 | 2266 |
| cxddgtb/dljdsjq | 4 | 2258 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 9181 |
| vmess | 3333 |
| ss | 2400 |
| trojan | 1492 |
| hysteria2 | 384 |
| ssr | 51 |
| hysteria | 9 |
| tuic | 3 |

### 输出文件

- `v2ray_sub.txt`（11828 条，base64 订阅）
- `xray_sub.txt`（14064 条，base64 订阅）
- `clash_sub.yaml`（16645 个代理）
- `singbox_sub.json`（16013 个 outbound）
- `nodes_uris.txt`（16798 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 47.1 | 37%（17/46） | 1461ms | 162 |
| ermaozi01/free_clash_vpn | 41.1 | 59%（125/213） | -ms | 1038 |
| zhuhaiuk/free-nodes | 40.7 | 32%（12/38） | 1908ms | 278 |
| Maskkost93/kizyak-vpn-4.0 | 33.4 | 19%（11/58） | 1647ms | 1950 |
| 0xRadikal/Free-v2ray-Configs | 32.0 | 19%（174/929） | 1844ms | 273683 |
| crashgfw/free-airport-nodes | 31.4 | 26%（29/111） | 2818ms | 6304 |
| F0rc3Run/F0rc3Run | 28.6 | 41%（20/49） | -ms | 17694 |
| shabane/kamaji | 25.5 | 5%（37/710） | 1359ms | 227312 |
| hamedcode/port-based-v2ray-configs | 24.6 | 0%（1/1317） | 916ms | 213796 |
| miladtahanian/Config-Collector | 24.4 | 2%（1/43） | 1204ms | 939 |
| igareck/vpn-configs-for-russia | 22.6 | 5%（42/814） | 1833ms | 24002 |
| jichangx/free-nodes | 21.6 | 0%（1/368） | 1439ms | 7416 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(分34.0/可用率37%/push?天前)、ermaozi01/free_clash_vpn(分32.3/可用率59%/push?天前)、zhuhaiuk/free-nodes(分31.0/可用率32%/push?天前)、Maskkost93/kizyak-vpn-4.0(分28.3/可用率19%/push?天前)、0xRadikal/Free-v2ray-Configs(分27.0/可用率19%/push?天前)、crashgfw/free-airport-nodes(分26.9/可用率26%/push?天前)、miladtahanian/Config-Collector(分25.2/可用率2%/push?天前)、F0rc3Run/F0rc3Run(分24.5/可用率41%/push?天前)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| hello-world-1989/cn-news | ⭐655 | 2026-11-13 |
| ermaozi01/free_clash_vpn | ⭐835 | 2026-11-13 |
| zhuhaiuk/free-nodes | ⭐433 | 2026-11-13 |
| Maskkost93/kizyak-vpn-4.0 | ⭐59 | 2026-11-13 |
| 0xRadikal/Free-v2ray-Configs | ⭐856 | 2026-11-13 |
| crashgfw/free-airport-nodes | ⭐305 | 2026-11-13 |
| miladtahanian/Config-Collector | ⭐48 | 2026-11-13 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-13 |
| rekt0ro/ProxyRift | ⭐5 | 2026-11-13 |
| shabane/kamaji | ⭐173 | 2026-11-13 |
| hamedcode/port-based-v2ray-configs | ⭐139 | 2026-11-13 |
| igareck/vpn-configs-for-russia | ⭐9574 | 2026-11-13 |
| whoahaow/rjsxrd | ⭐890 | 2026-11-13 |
| 029danio/jichangfree | ⭐160 | 2026-11-13 |
| 1000ttank/free-vpn-clash-aggregator | ⭐7 | 2026-11-13 |
| 10Dream/sub-mod | ⭐23 | 2026-11-13 |
| 2dust/v2rayN | ⭐120530 | 2026-11-13 |
| 4n0nymou3/multi-proxy-config-fetcher | ⭐103 | 2026-11-13 |
| Alirewa/V2ray-Configs | ⭐43 | 2026-11-13 |
| AmazingCoderA/PypsCFG | ⭐5 | 2026-11-13 |
| Andy181-github/Autoscrapefreenodes | ⭐5 | 2026-11-13 |
| Areral/ScarletDevil | ⭐14 | 2026-11-13 |
| Arianlavi/RebeldevConfig | ⭐30 | 2026-11-13 |
| BROadmin/BROray | ⭐7 | 2026-11-13 |
| Banten-IT-Solutions/BITS-VPN-Cloudflare | ⭐28 | 2026-11-13 |
| CCSH/IPTV | ⭐552 | 2026-11-13 |
| Edsel-Rahimi/Ariston | ⭐7 | 2026-11-13 |
| Egor051/vpnbot | ⭐7 | 2026-11-13 |
| Eleven1985/Scrape-By-Country | ⭐29 | 2026-11-13 |
| FLAT447/v2ray-lists | ⭐104 | 2026-11-13 |
| G1oow/SubBoost-Worker-Lite | ⭐14 | 2026-11-13 |
| HakurouKen/free-node | ⭐179 | 2026-11-13 |
| HamoonSoleimani/Pr0xySh4rk | ⭐7 | 2026-11-13 |
| Idolvpn/Automate-V2ray-Config-Collector | ⭐16 | 2026-11-13 |
| JHC000abc/ProxyParseForSing-box | ⭐4 | 2026-11-13 |
| LalatinaHub/LatinaSub | ⭐12 | 2026-11-13 |
| LancelotRar/best-cf-ips | ⭐1665 | 2026-11-13 |
| LancelotRar/free-subs | ⭐134 | 2026-11-13 |
| LeilaoMi/AutoMergePublicNodes-Optimized | ⭐47 | 2026-11-13 |
| Lemonochka/keqdroid | ⭐168 | 2026-11-13 |
| MFSGA/Chimera | ⭐5 | 2026-11-13 |
| MahanKenway/Freedom-V2Ray | ⭐123 | 2026-11-13 |
| Maoyangui/m-ui | ⭐21 | 2026-11-13 |
| Mehinator/Derafsh | ⭐4 | 2026-11-13 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-13 |
| MohammadBahemmat/V2ray-Collector | ⭐93 | 2026-11-13 |
| MohammadBahemmat/npvt-collector | ⭐9 | 2026-11-13 |
| Mokafela/Config-Finder | ⭐17 | 2026-11-13 |
| Mr-Meshky/vify | ⭐56 | 2026-11-13 |
| Nelxi/ghostly-vpn | ⭐9 | 2026-11-13 |
| NeuralNode-Dev/vpn | ⭐6 | 2026-11-13 |
| OgdenThomas/freesub | ⭐27 | 2026-11-13 |
| OpenNetCN/clash | ⭐652 | 2026-11-13 |
| ProblemTheCode/SylphNet-public | ⭐15 | 2026-11-13 |
| Romaxa55/MegaV_Public | ⭐107 | 2026-11-13 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-13 |
| SnapdragonLee/SystemProxy | ⭐138 | 2026-11-13 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-13 |
| T3stAcc/V2Ray | ⭐19 | 2026-11-13 |
| TG-NAV/clashnode | ⭐44 | 2026-11-13 |
| TG-NAV/nodeshare | ⭐87 | 2026-11-13 |
| TelegaVPN/free-vpn-keys | ⭐10 | 2026-11-13 |
| TheCrowCreature/v2rayExtractor | ⭐6 | 2026-11-13 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-13 |
| VOID-Anonymity/V.O.I.D-VPN_Bypass | ⭐46 | 2026-11-13 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-13 |
| XVSVTsama/XVSVT-Clash-Config | ⭐20 | 2026-11-13 |
| Xiongdaxz/shenbi-maliang-gpt-image-workbench | ⭐40 | 2026-11-13 |
| YawStar/Proxy-Hunter | ⭐11 | 2026-11-13 |
| YuanDevTeam/OneXray | ⭐800 | 2026-11-13 |
| ZaoHub/HopWorld | ⭐8 | 2026-11-13 |
| abshare/abshare.github.io | ⭐1122 | 2026-11-13 |
| adop1344-bot/LetoVPN_free | ⭐6 | 2026-11-13 |
| aimalygin/xray-rust | ⭐42 | 2026-11-13 |
| aimalygin/xray-rust-mobile | ⭐11 | 2026-11-13 |
| andrewbakercloudscale/claude-burst | ⭐17 | 2026-11-13 |
| aviamastersgh/vpn-free-russia | ⭐70 | 2026-11-13 |
| begoniacommunity/MaterialXray | ⭐32 | 2026-11-13 |
| bgpeer/nodekit | ⭐13 | 2026-11-13 |
| bin1site1/V2rayFree | ⭐95 | 2026-11-13 |
| bzfq21/proxy-singbox | ⭐8 | 2026-11-13 |
| ch-vpn/vpn2026 | ⭐57 | 2026-11-13 |
| chaishpish/free_server_v2ray | ⭐7 | 2026-11-13 |
| chenzhihan1751-cyber/node-sub-zixf | ⭐6 | 2026-11-13 |
| cheshi888/freesub-v2 | ⭐5 | 2026-11-13 |
| clash-s/clash-s.github.io | ⭐35 | 2026-11-13 |
| clashbest/clashbest.github.io | ⭐7 | 2026-11-13 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐168 | 2026-11-13 |
| clashstash/clashstash.github.io | ⭐10 | 2026-11-13 |
| clashv2ray-hub/clashfree | ⭐316 | 2026-11-13 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐326 | 2026-11-13 |
| clashv2ray-hub/clashv2rayshare | ⭐7 | 2026-11-13 |
| clashv2ray-hub/v2rayfree | ⭐304 | 2026-11-13 |
| clashv2rayu/clashv2rayu.github.io | ⭐27 | 2026-11-13 |
| crackbest/V2ray-Config | ⭐68 | 2026-11-13 |
| crossxx-labs/free-proxy | ⭐1866 | 2026-11-13 |
| currycan/sb-xray | ⭐14 | 2026-11-13 |
| cxddgtb/dljdsjq | ⭐26 | 2026-11-13 |
| cybersecplayground/V2Hive | ⭐7 | 2026-11-13 |
| deezertidal/fee-based | ⭐128 | 2026-11-13 |
| deezertidal/freevpn | ⭐894 | 2026-11-13 |
| ermaozi/get_subscribe | ⭐9467 | 2026-11-13 |
| fiamitaa/jichangtuijian | ⭐5 | 2026-11-13 |
| flclashnode/flclashnode.github.io | ⭐165 | 2026-11-13 |
| fmw86/free-proxy-pool | ⭐8 | 2026-11-13 |
| free-nodes/v2rayfree | ⭐15033 | 2026-11-13 |
| free-proxy-nodes/free-nodes | ⭐41 | 2026-11-13 |
| free-v2ray-node/free-v2ray-node.github.io | ⭐5 | 2026-11-13 |

### 节点来源分布（去重后，前 20）

- `10Dream/sub-mod/sub/normal/mix.txt`：7062 个节点
- `aviamastersgh/vpn-free-russia/all_configs.txt`：3230 个节点
- `MahanKenway/Freedom-V2Ray/configs/mix_sub.txt`：1251 个节点
- `Alirewa/V2ray-Configs/config.txt`：765 个节点
- `cxddgtb/dljdsjq/README→raw.githubusercontent.com`：722 个节点
- `AmazingCoderA/PypsCFG/output/WhiteList.txt`：532 个节点
- `AmazingCoderA/PypsCFG/output/LiteBlackList.txt`：435 个节点
- `F0rc3Run/F0rc3Run/Best-Results/clash.yaml`：257 个节点
- `aviamastersgh/vpn-free-russia/verified_configs.txt`：252 个节点
- `VOID-Anonymity/V.O.I.D-VPN_Bypass/url_work.txt`：222 个节点
- `AmazingCoderA/PypsCFG/output/BlackList.txt`：209 个节点
- `Eleven1985/Scrape-By-Country/configs/protocols/AllProtocols.txt`：200 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：166 个节点
- `MohammadBahemmat/V2ray-Collector/all_servers.txt`：164 个节点
- `Areral/ScarletDevil/README→scarlet-devil.vercel.app`：135 个节点
- `MahanKenway/Freedom-V2Ray/configs/vless.txt`：112 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：106 个节点
- `adop1344-bot/LetoVPN_free/checked1.txt`：96 个节点
- `Andy181-github/Autoscrapefreenodes/artifacts/subs/mihomo.yaml`：94 个节点
- `crackbest/V2ray-Config/config.txt`：79 个节点

## 2026-11-12 04:17

### 概览

- 扫描仓库：**160** 个
- 抓取订阅文件：**50** 个
- 原始提取节点：**1055702** 条
- 两级去重后（完整链接 + 服务器:端口）：**105551** 条（剔除重复 950151 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 70941、xray 73012、clash 103147、singbox 100607
- 耗时：646 秒

### TCP 延迟分布

- 可达服务器：**0/105528**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**9333** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 105528 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **79** 个仓库在 README 里给出订阅链接，从中提取 **1055702** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 10 | 696721 |
| pog7x/vpn-configs | 10 | 133692 |
| asgharkapk/Sub-Config-Extractor | 10 | 68595 |
| SoliSpirit/v2ray-configs | 5 | 23659 |
| MustafaBaqer/VestraNet-Nodes | 6 | 18218 |
| hamedcode/port-based-v2ray-configs | 10 | 15986 |
| sakha1370/OpenRay | 10 | 14842 |
| shabane/kamaji | 10 | 12998 |
| NiREvil/vless | 10 | 11576 |
| aviamastersgh/vpn-free-russia | 4 | 10747 |
| cbusifabcap/daily_free_vpn | 10 | 9646 |
| 0xRadikal/Free-v2ray-Configs | 10 | 8097 |
| MahanKenway/Freedom-V2Ray | 10 | 7012 |
| Hidashimora/free-vpn-anti-rkn | 10 | 3488 |
| whoahaow/rjsxrd | 10 | 3080 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 75529 |
| ss | 9399 |
| vmess | 9384 |
| trojan | 8308 |
| hysteria2 | 2326 |
| ssr | 292 |
| tuic | 243 |
| hysteria | 70 |

### 输出文件

- `v2ray_sub.txt`（70941 条，base64 订阅）
- `xray_sub.txt`（73012 条，base64 订阅）
- `clash_sub.yaml`（103147 个代理）
- `singbox_sub.json`（100607 个 outbound）
- `nodes_uris.txt`（105550 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 60.0 | 60%（150/250） | 1993ms | 958 |
| zhuhaiuk/free-nodes | 40.7 | 32%（12/38） | 1908ms | 248 |
| 0xRadikal/Free-v2ray-Configs | 31.6 | 17%（205/1197） | 1723ms | 248658 |
| hello-world-1989/cn-news | 31.6 | 45%（19/42） | -ms | 144 |
| crashgfw/free-airport-nodes | 31.4 | 26%（29/111） | 2818ms | 5600 |
| snakem982/proxypool | 31.0 | 21%（71/336） | 2290ms | 4881 |
| F0rc3Run/F0rc3Run | 28.6 | 41%（20/49） | -ms | 16114 |
| cbusifabcap/daily_free_vpn | 25.6 | 8%（19/234） | 1678ms | 192832 |
| shabane/kamaji | 25.5 | 5%（37/710） | 1359ms | 204024 |
| jichangx/free-nodes | 21.6 | 0%（1/368） | 1439ms | 6531 |
| igareck/vpn-configs-for-russia | 20.4 | 4%（29/703） | 2078ms | 21568 |
| NiREvil/vless | 19.1 | 0%（86/18719） | 1876ms | 299721 |

- 本次采集优先级（质量从高到低）：ermaozi01/free_clash_vpn(可用率60%/质量60.0)、hello-world-1989/cn-news(可用率45%/质量31.6)、F0rc3Run/F0rc3Run(可用率41%/质量28.6)、zhuhaiuk/free-nodes(可用率32%/质量40.7)、crashgfw/free-airport-nodes(可用率26%/质量31.4)、snakem982/proxypool(可用率21%/质量31.0)、0xRadikal/Free-v2ray-Configs(可用率17%/质量31.6)、Pawdroid/Free-servers(可用率14%/质量9.5)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| 2dust/v2rayN | ⭐120418 | 2026-11-11 |
| mack-a/v2ray-agent | ⭐22337 | 2026-11-09 |
| Pawdroid/Free-servers | ⭐19899 | 2026-11-11 |
| DiningFactory/panda-vpn-pro | ⭐17694 | 2026-11-11 |
| free-nodes/clashfree | ⭐17272 | 2026-11-11 |
| free-nodes/v2rayfree | ⭐14991 | 2026-11-11 |
| alireza0/s-ui | ⭐10296 | 2026-11-10 |
| igareck/vpn-configs-for-russia | ⭐9549 | 2026-11-11 |
| ermaozi/get_subscribe | ⭐9459 | 2026-11-11 |
| chengaopan/AutoMergePublicNodes | ⭐8375 | 2026-11-11 |
| yonggekkk/argosbx | ⭐6071 | 2026-11-11 |
| free18/v2ray | ⭐5886 | 2026-11-11 |
| VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy | ⭐5731 | 2026-11-11 |
| nguyenphutrong/quotio | ⭐4914 | 2026-11-11 |
| Jsnzkpg/Jsnzkpg | ⭐4375 | 2026-11-11 |
| anaer/Sub | ⭐3684 | 2026-11-11 |
| peasoft/NoMoreWalls | ⭐3609 | 2026-11-11 |
| Barabama/FreeNodes | ⭐3409 | 2026-11-11 |
| barry-far/V2ray-Config | ⭐2673 | 2026-11-11 |
| John19187/The-40-Best-VPNs | ⭐2392 | 2026-11-09 |
| ripaojiedian/freenode | ⭐2389 | 2026-11-11 |
| KaWaIDeSuNe/dijiajichang | ⭐2286 | 2026-11-10 |
| snakem982/proxypool | ⭐2262 | 2026-11-11 |
| fscarmen/ArgoX | ⭐2081 | 2026-11-09 |
| PuddinCat/BestClash | ⭐2075 | 2026-11-11 |
| qusong0627/QuantMind | ⭐1906 | 2026-11-11 |
| xrayfree/free-ssr-ss-v2ray-vpn-clash | ⭐1872 | 2026-11-11 |
| crossxx-labs/free-proxy | ⭐1865 | 2026-11-11 |
| LancelotRar/best-cf-ips | ⭐1664 | 2026-11-11 |
| jdnei/JiChangTuiJian | ⭐1659 | 2026-11-11 |
| everett7623/airport-recommendations-2026 | ⭐1507 | 2026-11-11 |
| NiREvil/vless | ⭐1374 | 2026-11-11 |
| shaoyouvip/free | ⭐1331 | 2026-11-11 |
| cfal/shoes | ⭐1306 | 2026-11-11 |
| Hidashimora/free-vpn-anti-rkn | ⭐1191 | 2026-11-09 |
| myikuns/jichangtz-tuijian | ⭐1151 | 2026-11-11 |
| deezertidal/freevpn | ⭐894 | 2026-11-11 |
| whoahaow/rjsxrd | ⭐887 | 2026-11-11 |
| pengchujin/tower | ⭐852 | 2026-11-11 |
| ermaozi01/free_clash_vpn | ⭐833 | 2026-11-11 |
| 0xRadikal/Free-v2ray-Configs | ⭐820 | 2026-11-11 |
| YuanDevTeam/OneXray | ⭐791 | 2026-11-11 |
| dongchengjie/airport | ⭐767 | 2026-11-11 |
| Leadaxe/LxBox | ⭐741 | 2026-11-10 |
| ts-sf/fly | ⭐717 | 2026-11-11 |
| MatinGhanbari/v2ray-configs | ⭐706 | 2026-11-11 |
| gslege/CloudflareIP | ⭐683 | 2026-11-11 |
| hello-yunshu/Xray_bash_onekey | ⭐671 | 2026-11-11 |
| hello-world-1989/cn-news | ⭐653 | 2026-11-11 |
| OpenNetCN/clash | ⭐652 | 2026-11-11 |
| SoliSpirit/v2ray-configs | ⭐643 | 2026-11-11 |
| kort0881/vpn-vless-configs-russia | ⭐638 | 2026-11-11 |
| jichangtuijian-cheap/cheap-airports | ⭐633 | 2026-11-10 |
| bannedbook/v2ray.vpn | ⭐614 | 2026-11-10 |
| sunmiao4458/free-proxy-airport | ⭐568 | 2026-11-11 |
| CCSH/IPTV | ⭐551 | 2026-11-11 |
| Huibq/TrojanLinks | ⭐547 | 2026-11-11 |
| tolinkshare2/tolinkshare2.github.io | ⭐539 | 2026-11-11 |
| kooker/FreeSubsCheck | ⭐456 | 2026-11-11 |
| sinavm/SVM | ⭐449 | 2026-11-11 |
| itsyebekhe/PSG | ⭐448 | 2026-11-11 |
| zhuhaiuk/free-nodes | ⭐429 | 2026-11-11 |
| cbusifabcap/daily_free_vpn | ⭐404 | 2026-11-11 |
| ShatakVPN/ConfigForge-V2Ray | ⭐382 | 2026-11-11 |
| Delta-Kronecker/V2ray-Config | ⭐372 | 2026-11-11 |
| mkshare3/mkshare3.github.io | ⭐345 | 2026-11-11 |
| Mahdi0024/ProxyCollector | ⭐331 | 2026-11-11 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐325 | 2026-11-11 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-11 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-11 |
| clashv2ray-hub/clashfree | ⭐316 | 2026-11-11 |
| WLget/V2Ray_configs_64 | ⭐313 | 2026-11-11 |
| crashgfw/free-airport-nodes | ⭐304 | 2026-11-11 |
| clashv2ray-hub/v2rayfree | ⭐303 | 2026-11-11 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-11 |
| Mistgate/mistgate | ⭐292 | 2026-11-11 |
| shenaba/2s-ui | ⭐285 | 2026-11-11 |
| wenxig/dongtai-sub | ⭐279 | 2026-11-09 |
| yanisplugg/yptun | ⭐259 | 2026-11-11 |
| sakha1370/OpenRay | ⭐253 | 2026-11-11 |
| jichangx/free-nodes | ⭐252 | 2026-11-10 |
| crystalmasta/unbihex | ⭐240 | 2026-11-09 |
| Wunderlandmedia/HotkeyClash | ⭐233 | 2026-11-10 |
| xmwengxing/CFPilot | ⭐216 | 2026-11-11 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐215 | 2026-11-11 |
| nyeinkokoaung404/V2ray-Configs | ⭐204 | 2026-11-11 |
| tglaoshiji/nodeshare | ⭐201 | 2026-11-11 |
| iboxz/free-v2ray-collector | ⭐195 | 2026-11-11 |
| xyfqzy/free-nodes | ⭐194 | 2026-11-11 |
| mheidari98/.proxy | ⭐193 | 2026-11-11 |
| kazeyukiro/3m-ui | ⭐192 | 2026-11-11 |
| sinavm/sing-box | ⭐189 | 2026-11-11 |
| xOS/Config | ⭐183 | 2026-11-11 |
| HakurouKen/free-node | ⭐180 | 2026-11-11 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-11 |
| shabane/kamaji | ⭐173 | 2026-11-10 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐168 | 2026-11-11 |
| Stintik-123/StintikVPN | ⭐166 | 2026-11-10 |
| junjun266/FreeProxyGo | ⭐163 | 2026-11-11 |
| mhmdxahmd/mafly | ⭐162 | 2026-11-11 |
| danmaifu/mianfeijiedian | ⭐162 | 2026-11-11 |
| enriquephl/QuantumultX_config | ⭐161 | 2026-11-10 |
| 029danio/jichangfree | ⭐160 | 2026-11-11 |
| thsrite/configflow | ⭐157 | 2026-11-11 |
| Danialsamadi/v2go | ⭐156 | 2026-11-11 |
| licheng527/Free-servers | ⭐153 | 2026-11-11 |
| fafnirov/KaproTUN | ⭐153 | 2026-11-10 |
| Medium1992/mihomo-proxy-ros | ⭐152 | 2026-11-11 |
| Firmfox/Proxify | ⭐148 | 2026-11-11 |
| Q7DF1/XrayFA | ⭐145 | 2026-11-11 |
| RKPchannel/RKP_bypass_configs | ⭐143 | 2026-11-10 |
| hamedcode/port-based-v2ray-configs | ⭐139 | 2026-11-11 |
| Lemonochka/keqdroid | ⭐139 | 2026-11-11 |
| SnapdragonLee/SystemProxy | ⭐138 | 2026-11-11 |
| LancelotRar/free-subs | ⭐132 | 2026-11-11 |
| nikships/droidproxy | ⭐129 | 2026-11-11 |
| deezertidal/fee-based | ⭐128 | 2026-11-11 |
| splify2/steer | ⭐123 | 2026-11-11 |
| MahanKenway/Freedom-V2Ray | ⭐122 | 2026-11-11 |
| Re0XIAOPA/AutoScrapeFreeNodes | ⭐116 | 2026-11-11 |
| nodesfree/v2raynode | ⭐109 | 2026-11-11 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-11 |
| Romaxa55/MegaV_Public | ⭐107 | 2026-11-11 |
| rtwo2/FastNodes | ⭐104 | 2026-11-11 |
| 4n0nymou3/multi-proxy-config-fetcher | ⭐103 | 2026-11-11 |
| mohamadfg-dev/telegram-v2ray-configs-collector | ⭐100 | 2026-11-11 |
| FLAT447/v2ray-lists | ⭐100 | 2026-11-11 |
| bin1site1/V2rayFree | ⭐95 | 2026-11-11 |
| MohammadBahemmat/V2ray-Collector | ⭐93 | 2026-11-11 |
| MustafaBaqer/VestraNet-Nodes | ⭐92 | 2026-11-11 |
| TG-NAV/nodeshare | ⭐87 | 2026-11-11 |
| queencindy927/jichangtuijian | ⭐84 | 2026-11-10 |
| nodesfree/clashnode | ⭐82 | 2026-11-11 |
| lufficc/clash-traffic | ⭐80 | 2026-11-10 |
| eishare/Xray-go | ⭐78 | 2026-11-09 |
| WLget/V2ray_free | ⭐75 | 2026-11-11 |
| toml66l/fanqiang | ⭐74 | 2026-11-11 |
| inferno1978/Chimera-Project | ⭐74 | 2026-11-11 |
| v2raynnodes/v2rayfree | ⭐74 | 2026-11-11 |
| hysteria350/free-jichang | ⭐73 | 2026-11-11 |
| krambovic/Lumen | ⭐73 | 2026-11-10 |
| nozikov/vless-relay-setup | ⭐73 | 2026-11-10 |
| jctz123/jichang-tuijian | ⭐72 | 2026-11-11 |
| fodmod-one/jichangtuijian | ⭐71 | 2026-11-10 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-11 |
| aviamastersgh/vpn-free-russia | ⭐68 | 2026-11-11 |
| crackbest/V2ray-Config | ⭐68 | 2026-11-11 |
| penhandev/AutoAiVPN | ⭐66 | 2026-11-11 |
| pog7x/vpn-configs | ⭐65 | 2026-11-11 |
| liangshengyong/LanWan | ⭐63 | 2026-11-11 |
| asgharkapk/Sub-Config-Extractor | ⭐62 | 2026-11-10 |
| Maskkost93/kizyak-vpn-4.0 | ⭐59 | 2026-11-11 |
| rockbenben/free-llm-intel | ⭐58 | 2026-11-11 |
| SoliSpirit/SolVPN | ⭐56 | 2026-11-11 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-11 |
| Mr-Meshky/vify | ⭐56 | 2026-11-11 |
| lanzm/MetaFetch | ⭐54 | 2026-11-11 |
| XIIIFOX/flutter_vless | ⭐54 | 2026-11-11 |
| pathetixx/190x4-Ninety | ⭐52 | 2026-11-11 |
| yy1588133/proxy-pool | ⭐49 | 2026-11-11 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/ipv4_only.txt`：78625 个节点
- `pog7x/vpn-configs/githubmirror/2.txt`：13754 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：2579 个节点
- `pog7x/vpn-configs/githubmirror/3.txt`：2160 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：1301 个节点
- `pog7x/vpn-configs/githubmirror/10.txt`：1084 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/moneyfly1_merged_proxies_new.yaml`：996 个节点
- `rtwo2/FastNodes/sub/stable.txt`：618 个节点
- `rtwo2/FastNodes/sub/top.txt`：561 个节点
- `pog7x/vpn-configs/githubmirror/1.txt`：508 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：388 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/vmess.txt`：348 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/vless.txt`：312 个节点
- `rtwo2/FastNodes/sub/verified.txt`：263 个节点
- `F0rc3Run/F0rc3Run/Best-Results/proxies.txt`：237 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/trojan.txt`：183 个节点
- `MustafaBaqer/VestraNet-Nodes/subscriptions/mix-base64.txt`：171 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/Surfboardv2ray/TGParse/splitted/mixed.yaml`：168 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-9.txt`：160 个节点
- `rtwo2/FastNodes/sub/top_ipv6.txt`：94 个节点

## 2026-11-11 04:33

### 概览

- 扫描仓库：**160** 个
- 抓取订阅文件：**45** 个
- 原始提取节点：**1044406** 条
- 两级去重后（完整链接 + 服务器:端口）：**106098** 条（剔除重复 938308 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 70497、xray 74381、clash 103723、singbox 101107
- 耗时：601 秒

### TCP 延迟分布

- 可达服务器：**0/106078**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**9295** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 106078 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **74** 个仓库在 README 里给出订阅链接，从中提取 **1044406** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| rtwo2/FastNodes | 10 | 694203 |
| pog7x/vpn-configs | 10 | 132963 |
| asgharkapk/Sub-Config-Extractor | 10 | 68601 |
| SoliSpirit/v2ray-configs | 5 | 23380 |
| MustafaBaqer/VestraNet-Nodes | 6 | 17997 |
| hamedcode/port-based-v2ray-configs | 10 | 15959 |
| sakha1370/OpenRay | 10 | 14305 |
| shabane/kamaji | 10 | 12998 |
| NiREvil/vless | 10 | 11301 |
| aviamastersgh/vpn-free-russia | 4 | 10554 |
| cbusifabcap/daily_free_vpn | 10 | 9473 |
| 0xRadikal/Free-v2ray-Configs | 10 | 8980 |
| MahanKenway/Freedom-V2Ray | 10 | 7112 |
| whoahaow/rjsxrd | 10 | 2700 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | 10 | 2223 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 76520 |
| vmess | 9253 |
| ss | 9214 |
| trojan | 8161 |
| hysteria2 | 2347 |
| ssr | 290 |
| tuic | 243 |
| hysteria | 70 |

### 输出文件

- `v2ray_sub.txt`（70497 条，base64 订阅）
- `xray_sub.txt`（74381 条，base64 订阅）
- `clash_sub.yaml`（103723 个代理）
- `singbox_sub.json`（101107 个 outbound）
- `nodes_uris.txt`（106098 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 60.0 | 60%（150/250） | 1993ms | 916 |
| zhuhaiuk/free-nodes | 40.7 | 32%（12/38） | 1908ms | 240 |
| 0xRadikal/Free-v2ray-Configs | 31.6 | 17%（205/1197） | 1723ms | 240561 |
| hello-world-1989/cn-news | 31.6 | 45%（19/42） | -ms | 138 |
| crashgfw/free-airport-nodes | 31.4 | 26%（29/111） | 2818ms | 5160 |
| snakem982/proxypool | 31.0 | 21%（71/336） | 2290ms | 4702 |
| F0rc3Run/F0rc3Run | 28.6 | 41%（20/49） | -ms | 15349 |
| cbusifabcap/daily_free_vpn | 25.6 | 8%（19/234） | 1678ms | 183186 |
| shabane/kamaji | 25.5 | 5%（37/710） | 1359ms | 191026 |
| jichangx/free-nodes | 21.6 | 0%（1/368） | 1439ms | 5612 |
| igareck/vpn-configs-for-russia | 20.4 | 4%（29/703） | 2078ms | 20711 |
| NiREvil/vless | 19.1 | 0%（86/18719） | 1876ms | 288145 |

- 本次采集优先级（质量从高到低）：ermaozi01/free_clash_vpn(可用率60%/质量60.0)、hello-world-1989/cn-news(可用率45%/质量31.6)、F0rc3Run/F0rc3Run(可用率41%/质量28.6)、zhuhaiuk/free-nodes(可用率32%/质量40.7)、crashgfw/free-airport-nodes(可用率26%/质量31.4)、snakem982/proxypool(可用率21%/质量31.0)、0xRadikal/Free-v2ray-Configs(可用率17%/质量31.6)、Pawdroid/Free-servers(可用率14%/质量9.5)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| 2dust/v2rayN | ⭐120343 | 2026-11-10 |
| mack-a/v2ray-agent | ⭐22330 | 2026-11-09 |
| yanue/V2rayU | ⭐20183 | 2026-11-08 |
| Pawdroid/Free-servers | ⭐19890 | 2026-11-10 |
| DiningFactory/panda-vpn-pro | ⭐17653 | 2026-11-10 |
| free-nodes/clashfree | ⭐17259 | 2026-11-10 |
| free-nodes/v2rayfree | ⭐14967 | 2026-11-10 |
| alireza0/s-ui | ⭐10291 | 2026-11-10 |
| igareck/vpn-configs-for-russia | ⭐9538 | 2026-11-10 |
| ermaozi/get_subscribe | ⭐9458 | 2026-11-10 |
| chengaopan/AutoMergePublicNodes | ⭐8367 | 2026-11-10 |
| yonggekkk/argosbx | ⭐6065 | 2026-11-09 |
| fscarmen/sing-box | ⭐6014 | 2026-11-08 |
| free18/v2ray | ⭐5884 | 2026-11-10 |
| VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy | ⭐5727 | 2026-11-10 |
| XTLS/REALITY | ⭐5605 | 2026-11-08 |
| nguyenphutrong/quotio | ⭐4910 | 2026-11-10 |
| Jsnzkpg/Jsnzkpg | ⭐4367 | 2026-11-09 |
| anaer/Sub | ⭐3683 | 2026-11-10 |
| peasoft/NoMoreWalls | ⭐3606 | 2026-11-10 |
| Barabama/FreeNodes | ⭐3406 | 2026-11-10 |
| barry-far/V2ray-Config | ⭐2665 | 2026-11-10 |
| lxhao61/integrated-examples | ⭐2536 | 2026-11-08 |
| ripaojiedian/freenode | ⭐2390 | 2026-11-09 |
| John19187/The-40-Best-VPNs | ⭐2368 | 2026-11-09 |
| KaWaIDeSuNe/dijiajichang | ⭐2283 | 2026-11-10 |
| snakem982/proxypool | ⭐2259 | 2026-11-10 |
| fscarmen/ArgoX | ⭐2079 | 2026-11-09 |
| PuddinCat/BestClash | ⭐2073 | 2026-11-10 |
| qusong0627/QuantMind | ⭐1905 | 2026-11-10 |
| xrayfree/free-ssr-ss-v2ray-vpn-clash | ⭐1871 | 2026-11-10 |
| crossxx-labs/free-proxy | ⭐1863 | 2026-11-10 |
| LancelotRar/best-cf-ips | ⭐1660 | 2026-11-10 |
| jdnei/JiChangTuiJian | ⭐1637 | 2026-11-10 |
| everett7623/airport-recommendations-2026 | ⭐1505 | 2026-11-10 |
| nevertoday/xiaoxiaodong-vps | ⭐1491 | 2026-11-08 |
| NiREvil/vless | ⭐1373 | 2026-11-10 |
| shaoyouvip/free | ⭐1330 | 2026-11-10 |
| cfal/shoes | ⭐1303 | 2026-11-10 |
| Hidashimora/free-vpn-anti-rkn | ⭐1190 | 2026-11-09 |
| iluobei/miaomiaowu | ⭐1172 | 2026-11-08 |
| myikuns/jichangtz-tuijian | ⭐1150 | 2026-11-08 |
| deezertidal/freevpn | ⭐894 | 2026-11-10 |
| whoahaow/rjsxrd | ⭐883 | 2026-11-10 |
| pengchujin/tower | ⭐851 | 2026-11-09 |
| supvpn/supvpn | ⭐834 | 2026-11-10 |
| ermaozi01/free_clash_vpn | ⭐832 | 2026-11-10 |
| 0xRadikal/Free-v2ray-Configs | ⭐815 | 2026-11-10 |
| YuanDevTeam/OneXray | ⭐788 | 2026-11-09 |
| dongchengjie/airport | ⭐766 | 2026-11-10 |
| Leadaxe/LxBox | ⭐733 | 2026-11-10 |
| ts-sf/fly | ⭐717 | 2026-11-10 |
| MatinGhanbari/v2ray-configs | ⭐706 | 2026-11-10 |
| gslege/CloudflareIP | ⭐683 | 2026-11-10 |
| hello-yunshu/Xray_bash_onekey | ⭐671 | 2026-11-10 |
| hello-world-1989/cn-news | ⭐653 | 2026-11-10 |
| OpenNetCN/clash | ⭐651 | 2026-11-10 |
| SoliSpirit/v2ray-configs | ⭐643 | 2026-11-10 |
| kort0881/vpn-vless-configs-russia | ⭐638 | 2026-11-10 |
| jichangtuijian-cheap/cheap-airports | ⭐633 | 2026-11-10 |
| bannedbook/v2ray.vpn | ⭐607 | 2026-11-10 |
| sunmiao4458/free-proxy-airport | ⭐569 | 2026-11-10 |
| CCSH/IPTV | ⭐550 | 2026-11-10 |
| Huibq/TrojanLinks | ⭐547 | 2026-11-10 |
| tolinkshare2/tolinkshare2.github.io | ⭐538 | 2026-11-10 |
| kooker/FreeSubsCheck | ⭐456 | 2026-11-10 |
| sinavm/SVM | ⭐449 | 2026-11-10 |
| itsyebekhe/PSG | ⭐448 | 2026-11-10 |
| fev125/dstatus | ⭐423 | 2026-11-09 |
| zhuhaiuk/free-nodes | ⭐422 | 2026-11-10 |
| cbusifabcap/daily_free_vpn | ⭐404 | 2026-11-10 |
| ShatakVPN/ConfigForge-V2Ray | ⭐382 | 2026-11-10 |
| Delta-Kronecker/V2ray-Config | ⭐373 | 2026-11-10 |
| mkshare3/mkshare3.github.io | ⭐346 | 2026-11-09 |
| DevDock-AI/claude-unlimited | ⭐343 | 2026-11-09 |
| Mahdi0024/ProxyCollector | ⭐331 | 2026-11-10 |
| MhdiTaheri/V2rayCollector | ⭐325 | 2026-11-10 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐325 | 2026-11-10 |
| F0rc3Run/F0rc3Run | ⭐324 | 2026-11-10 |
| clashv2ray-hub/clashfree | ⭐317 | 2026-11-10 |
| WLget/V2Ray_configs_64 | ⭐313 | 2026-11-10 |
| crashgfw/free-airport-nodes | ⭐304 | 2026-11-10 |
| clashv2ray-hub/v2rayfree | ⭐304 | 2026-11-10 |
| ghuntley/underclass | ⭐296 | 2026-11-10 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-10 |
| Mistgate/mistgate | ⭐287 | 2026-11-10 |
| shenaba/2s-ui | ⭐284 | 2026-11-10 |
| wenxig/dongtai-sub | ⭐278 | 2026-11-09 |
| yanisplugg/yptun | ⭐257 | 2026-11-10 |
| sakha1370/OpenRay | ⭐253 | 2026-11-10 |
| jichangx/free-nodes | ⭐247 | 2026-11-10 |
| crystalmasta/unbihex | ⭐238 | 2026-11-09 |
| Wunderlandmedia/HotkeyClash | ⭐233 | 2026-11-10 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐215 | 2026-11-10 |
| nyeinkokoaung404/V2ray-Configs | ⭐204 | 2026-11-10 |
| tglaoshiji/nodeshare | ⭐200 | 2026-11-10 |
| iboxz/free-v2ray-collector | ⭐195 | 2026-11-10 |
| xyfqzy/free-nodes | ⭐194 | 2026-11-10 |
| mheidari98/.proxy | ⭐193 | 2026-11-10 |
| kazeyukiro/3m-ui | ⭐192 | 2026-11-10 |
| sinavm/sing-box | ⭐189 | 2026-11-08 |
| xOS/Config | ⭐183 | 2026-11-10 |
| HakurouKen/free-node | ⭐180 | 2026-11-10 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-10 |
| shabane/kamaji | ⭐173 | 2026-11-10 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-10 |
| Stintik-123/StintikVPN | ⭐166 | 2026-11-10 |
| junjun266/FreeProxyGo | ⭐163 | 2026-11-10 |
| danmaifu/mianfeijiedian | ⭐163 | 2026-11-10 |
| mhmdxahmd/mafly | ⭐161 | 2026-11-10 |
| 029danio/jichangfree | ⭐160 | 2026-11-10 |
| thsrite/configflow | ⭐157 | 2026-11-10 |
| Danialsamadi/v2go | ⭐156 | 2026-11-10 |
| licheng527/Free-servers | ⭐153 | 2026-11-10 |
| Medium1992/mihomo-proxy-ros | ⭐152 | 2026-11-10 |
| fafnirov/KaproTUN | ⭐152 | 2026-11-10 |
| Firmfox/Proxify | ⭐148 | 2026-11-10 |
| Q7DF1/XrayFA | ⭐144 | 2026-11-10 |
| hamedcode/port-based-v2ray-configs | ⭐139 | 2026-11-10 |
| SnapdragonLee/SystemProxy | ⭐138 | 2026-11-10 |
| JohnWatsoon/WatTunnel | ⭐134 | 2026-11-08 |
| LancelotRar/free-subs | ⭐133 | 2026-11-10 |
| nikships/droidproxy | ⭐129 | 2026-11-10 |
| deezertidal/fee-based | ⭐128 | 2026-11-10 |
| Lemonochka/keqdroid | ⭐125 | 2026-11-09 |
| MahanKenway/Freedom-V2Ray | ⭐122 | 2026-11-10 |
| Re0XIAOPA/AutoScrapeFreeNodes | ⭐116 | 2026-11-10 |
| nodesfree/v2raynode | ⭐109 | 2026-11-10 |
| VoroninaYanina/free-nodes | ⭐107 | 2026-11-10 |
| Romaxa55/MegaV_Public | ⭐106 | 2026-11-10 |
| rtwo2/FastNodes | ⭐104 | 2026-11-10 |
| 4n0nymou3/multi-proxy-config-fetcher | ⭐103 | 2026-11-10 |
| FLAT447/v2ray-lists | ⭐101 | 2026-11-10 |
| mohamadfg-dev/telegram-v2ray-configs-collector | ⭐100 | 2026-11-10 |
| bin1site1/V2rayFree | ⭐95 | 2026-11-10 |
| MohammadBahemmat/V2ray-Collector | ⭐93 | 2026-11-10 |
| MustafaBaqer/VestraNet-Nodes | ⭐92 | 2026-11-10 |
| TG-NAV/nodeshare | ⭐89 | 2026-11-10 |
| queencindy927/jichangtuijian | ⭐85 | 2026-11-10 |
| nodesfree/clashnode | ⭐83 | 2026-11-10 |
| WLget/V2ray_free | ⭐75 | 2026-11-10 |
| eishare/Xray-go | ⭐75 | 2026-11-09 |
| inferno1978/Chimera-Project | ⭐74 | 2026-11-10 |
| toml66l/fanqiang | ⭐74 | 2026-11-10 |
| v2raynnodes/v2rayfree | ⭐74 | 2026-11-10 |
| hysteria350/free-jichang | ⭐73 | 2026-11-10 |
| nozikov/vless-relay-setup | ⭐73 | 2026-11-10 |
| fodmod-one/jichangtuijian | ⭐71 | 2026-11-10 |
| jctz123/jichang-tuijian | ⭐71 | 2026-11-08 |
| Shayanthn/V2ray-Tester-Pro | ⭐69 | 2026-11-10 |
| aviamastersgh/vpn-free-russia | ⭐69 | 2026-11-10 |
| crackbest/V2ray-Config | ⭐68 | 2026-11-10 |
| penhandev/AutoAiVPN | ⭐66 | 2026-11-10 |
| pog7x/vpn-configs | ⭐65 | 2026-11-10 |
| liangshengyong/LanWan | ⭐63 | 2026-11-10 |
| asgharkapk/Sub-Config-Extractor | ⭐62 | 2026-11-10 |
| Maskkost93/kizyak-vpn-4.0 | ⭐59 | 2026-11-10 |
| SoliSpirit/SolVPN | ⭐56 | 2026-11-10 |
| Mr-Meshky/vify | ⭐56 | 2026-11-10 |
| R3ZARAHIMI/tg-v2ray-configs-every2h | ⭐56 | 2026-11-10 |

### 节点来源分布（去重后，前 20）

- `rtwo2/FastNodes/sub/everything.txt`：68095 个节点
- `pog7x/vpn-configs/githubmirror/2.txt`：13267 个节点
- `rtwo2/FastNodes/sub/verified_tls.txt`：12515 个节点
- `pog7x/vpn-configs/githubmirror/3.txt`：2144 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/rasool083-sub.yaml`：2073 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/rasool083-sub.yaml`：1166 个节点
- `pog7x/vpn-configs/githubmirror/10.txt`：1121 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/mixed/moneyfly1_merged_proxies_new.yaml`：996 个节点
- `rtwo2/FastNodes/sub/top.txt`：592 个节点
- `pog7x/vpn-configs/githubmirror/1.txt`：514 个节点
- `rtwo2/FastNodes/sub/ipv6_only.txt`：422 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/vmess.txt`：324 个节点
- `rtwo2/FastNodes/sub/verified.txt`：251 个节点
- `hamedcode/port-based-v2ray-configs/sub/port_443.txt`：243 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/vless.txt`：239 个节点
- `F0rc3Run/F0rc3Run/Best-Results/proxies.txt`：237 个节点
- `asgharkapk/Sub-Config-Extractor/output_configs/clash/Surfboardv2ray/TGParse/splitted/mixed.yaml`：160 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-9.txt`：160 个节点
- `MustafaBaqer/VestraNet-Nodes/protocols/trojan.txt`：131 个节点
- `hamedcode/port-based-v2ray-configs/sub/vmess.txt`：128 个节点

## 2026-11-10 21:14

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**26** 个
- 原始提取节点：**91838** 条
- 两级去重后（完整链接 + 服务器:端口）：**9578** 条（剔除重复 82260 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 8054、xray 8252、clash 9462、singbox 9070
- 耗时：443 秒

### TCP 延迟分布

- 可达服务器：**0/9568**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1045** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 9568 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **47** 个仓库在 README 里给出订阅链接，从中提取 **91838** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| SoliSpirit/v2ray-configs | 5 | 23329 |
| sakha1370/OpenRay | 10 | 13698 |
| shabane/kamaji | 10 | 12998 |
| NiREvil/vless | 10 | 11393 |
| cbusifabcap/daily_free_vpn | 10 | 10440 |
| 0xRadikal/Free-v2ray-Configs | 10 | 9264 |
| whoahaow/rjsxrd | 10 | 3039 |
| Danialsamadi/v2go | 10 | 1964 |
| danmaifu/mianfeijiedian | 2 | 1303 |
| F0rc3Run/F0rc3Run | 7 | 801 |
| igareck/vpn-configs-for-russia | 10 | 730 |
| kooker/FreeSubsCheck | 5 | 676 |
| jichangx/free-nodes | 2 | 604 |
| peasoft/NoMoreWalls | 1 | 452 |
| chengaopan/AutoMergePublicNodes | 2 | 444 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 5330 |
| vmess | 2408 |
| ss | 1058 |
| trojan | 457 |
| hysteria2 | 314 |
| hysteria | 8 |
| tuic | 2 |
| ssr | 1 |

### 输出文件

- `v2ray_sub.txt`（8054 条，base64 订阅）
- `xray_sub.txt`（8252 条，base64 订阅）
- `clash_sub.yaml`（9462 个代理）
- `singbox_sub.json`（9070 个 outbound）
- `nodes_uris.txt`（9554 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| ermaozi01/free_clash_vpn | 60.6 | 60%（144/240） | 1892ms | 858 |
| hello-world-1989/cn-news | 58.0 | 49%（21/43） | 1029ms | 132 |
| snakem982/proxypool | 34.4 | 21%（64/300） | 1746ms | 4534 |
| crashgfw/free-airport-nodes | 31.4 | 26%（29/111） | 2818ms | 4720 |
| F0rc3Run/F0rc3Run | 30.3 | 26%（27/103） | 3010ms | 14607 |
| 0xRadikal/Free-v2ray-Configs | 29.2 | 14%（194/1341） | 1818ms | 231581 |
| kooker/FreeSubsCheck | 26.4 | 2%（22/1449） | 780ms | 16082 |
| cbusifabcap/daily_free_vpn | 24.8 | 7%（14/198） | 1696ms | 173713 |
| danmaifu/mianfeijiedian | 23.2 | 2%（39/1793） | 1391ms | 14335 |
| igareck/vpn-configs-for-russia | 21.4 | 4%（23/583） | 1896ms | 19969 |
| whoahaow/rjsxrd | 19.5 | 2%（161/9874） | 1941ms | 70961 |
| sakha1370/OpenRay | 18.9 | 0%（1/231） | 1903ms | 183891 |

- 本次采集优先级（质量从高到低）：ermaozi01/free_clash_vpn(可用率60%/质量60.6)、hello-world-1989/cn-news(可用率49%/质量58.0)、F0rc3Run/F0rc3Run(可用率26%/质量30.3)、crashgfw/free-airport-nodes(可用率26%/质量31.4)、zhuhaiuk/free-nodes(可用率26%/质量17.9)、snakem982/proxypool(可用率21%/质量34.4)、0xRadikal/Free-v2ray-Configs(可用率14%/质量29.2)、Pawdroid/Free-servers(可用率14%/质量9.5)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| 2dust/v2rayN | ⭐120326 | 2026-11-10 |
| Pawdroid/Free-servers | ⭐19882 | 2026-11-10 |
| DiningFactory/panda-vpn-pro | ⭐17634 | 2026-11-10 |
| free-nodes/clashfree | ⭐17252 | 2026-11-10 |
| free-nodes/v2rayfree | ⭐14955 | 2026-11-10 |
| igareck/vpn-configs-for-russia | ⭐9532 | 2026-11-10 |
| ermaozi/get_subscribe | ⭐9455 | 2026-11-10 |
| chengaopan/AutoMergePublicNodes | ⭐8365 | 2026-11-10 |
| free18/v2ray | ⭐5884 | 2026-11-10 |
| VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy | ⭐5726 | 2026-11-10 |
| peasoft/NoMoreWalls | ⭐3605 | 2026-11-10 |
| Barabama/FreeNodes | ⭐3404 | 2026-11-10 |
| barry-far/V2ray-Config | ⭐2664 | 2026-11-10 |
| KaWaIDeSuNe/dijiajichang | ⭐2280 | 2026-11-10 |
| snakem982/proxypool | ⭐2260 | 2026-11-10 |
| PuddinCat/BestClash | ⭐2072 | 2026-11-10 |
| qusong0627/QuantMind | ⭐1904 | 2026-11-10 |
| xrayfree/free-ssr-ss-v2ray-vpn-clash | ⭐1871 | 2026-11-10 |
| crossxx-labs/free-proxy | ⭐1863 | 2026-11-10 |
| LancelotRar/best-cf-ips | ⭐1660 | 2026-11-10 |
| jdnei/JiChangTuiJian | ⭐1628 | 2026-11-10 |
| everett7623/airport-recommendations-2026 | ⭐1505 | 2026-11-10 |
| NiREvil/vless | ⭐1372 | 2026-11-10 |
| shaoyouvip/free | ⭐1328 | 2026-11-10 |
| deezertidal/freevpn | ⭐894 | 2026-11-10 |
| whoahaow/rjsxrd | ⭐883 | 2026-11-10 |
| supvpn/supvpn | ⭐834 | 2026-11-10 |
| ermaozi01/free_clash_vpn | ⭐832 | 2026-11-10 |
| 0xRadikal/Free-v2ray-Configs | ⭐813 | 2026-11-10 |
| dongchengjie/airport | ⭐765 | 2026-11-10 |
| ts-sf/fly | ⭐717 | 2026-11-10 |
| MatinGhanbari/v2ray-configs | ⭐706 | 2026-11-10 |
| gslege/CloudflareIP | ⭐683 | 2026-11-10 |
| hello-world-1989/cn-news | ⭐652 | 2026-11-10 |
| OpenNetCN/clash | ⭐650 | 2026-11-10 |
| SoliSpirit/v2ray-configs | ⭐643 | 2026-11-10 |
| kort0881/vpn-vless-configs-russia | ⭐637 | 2026-11-10 |
| jichangtuijian-cheap/cheap-airports | ⭐633 | 2026-11-10 |
| bannedbook/v2ray.vpn | ⭐605 | 2026-11-10 |
| sunmiao4458/free-proxy-airport | ⭐569 | 2026-11-10 |
| CCSH/IPTV | ⭐550 | 2026-11-10 |
| tolinkshare2/tolinkshare2.github.io | ⭐538 | 2026-11-10 |
| kooker/FreeSubsCheck | ⭐456 | 2026-11-10 |
| sinavm/SVM | ⭐449 | 2026-11-10 |
| itsyebekhe/PSG | ⭐448 | 2026-11-10 |
| zhuhaiuk/free-nodes | ⭐421 | 2026-11-10 |
| cbusifabcap/daily_free_vpn | ⭐403 | 2026-11-10 |
| ShatakVPN/ConfigForge-V2Ray | ⭐382 | 2026-11-10 |
| Delta-Kronecker/V2ray-Config | ⭐373 | 2026-11-10 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐325 | 2026-11-10 |
| MhdiTaheri/V2rayCollector | ⭐324 | 2026-11-10 |
| F0rc3Run/F0rc3Run | ⭐323 | 2026-11-10 |
| clashv2ray-hub/clashfree | ⭐317 | 2026-11-10 |
| WLget/V2Ray_configs_64 | ⭐313 | 2026-11-10 |
| crashgfw/free-airport-nodes | ⭐304 | 2026-11-10 |
| clashv2ray-hub/v2rayfree | ⭐304 | 2026-11-10 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-10 |
| Mistgate/mistgate | ⭐281 | 2026-11-10 |
| shenaba/2s-ui | ⭐281 | 2026-11-10 |
| sakha1370/OpenRay | ⭐253 | 2026-11-10 |
| jichangx/free-nodes | ⭐247 | 2026-11-10 |
| Wunderlandmedia/HotkeyClash | ⭐232 | 2026-11-10 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐215 | 2026-11-10 |
| nyeinkokoaung404/V2ray-Configs | ⭐204 | 2026-11-10 |
| tglaoshiji/nodeshare | ⭐200 | 2026-11-10 |
| iboxz/free-v2ray-collector | ⭐195 | 2026-11-10 |
| xyfqzy/free-nodes | ⭐194 | 2026-11-10 |
| mheidari98/.proxy | ⭐193 | 2026-11-10 |
| xOS/Config | ⭐183 | 2026-11-10 |
| HakurouKen/free-node | ⭐180 | 2026-11-10 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-10 |
| shabane/kamaji | ⭐173 | 2026-11-10 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-10 |
| danmaifu/mianfeijiedian | ⭐163 | 2026-11-10 |
| junjun266/FreeProxyGo | ⭐163 | 2026-11-10 |
| mhmdxahmd/mafly | ⭐161 | 2026-11-10 |
| 029danio/jichangfree | ⭐160 | 2026-11-10 |
| thsrite/configflow | ⭐157 | 2026-11-10 |
| Danialsamadi/v2go | ⭐156 | 2026-11-10 |
| licheng527/Free-servers | ⭐153 | 2026-11-10 |

### 节点来源分布（去重后，前 20）

- `NiREvil/vless/README→raw.githubusercontent.com`：4401 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：820 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：630 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs_base64.txt`：540 个节点
- `cbusifabcap/daily_free_vpn/Z.txt`：349 个节点
- `kooker/FreeSubsCheck/kooker.jp.txt`：336 个节点
- `jichangx/free-nodes/README→raw.githubusercontent.com`：224 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：213 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-9.txt`：211 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：204 个节点
- `F0rc3Run/F0rc3Run/splitted-by-protocol/shadowsocks.txt`：199 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-7.txt`：173 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-8.txt`：146 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-2.txt`：144 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：120 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-6.txt`：115 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：114 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：95 个节点
- `shabane/kamaji/hub/self/tested/merged.txt`：74 个节点
- `danmaifu/mianfeijiedian/feed/v2ray-20261110.txt`：68 个节点

## 2026-11-09 21:11

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**24** 个
- 原始提取节点：**76708** 条
- 两级去重后（完整链接 + 服务器:端口）：**9298** 条（剔除重复 67410 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 8007、xray 7992、clash 9183、singbox 8826
- 耗时：325 秒

### TCP 延迟分布

- 可达服务器：**0/9287**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1066** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 9287 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **43** 个仓库在 README 里给出订阅链接，从中提取 **76708** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| SoliSpirit/v2ray-configs | 5 | 23150 |
| sakha1370/OpenRay | 10 | 13613 |
| NiREvil/vless | 10 | 11233 |
| cbusifabcap/daily_free_vpn | 10 | 10462 |
| 0xRadikal/Free-v2ray-Configs | 10 | 9778 |
| whoahaow/rjsxrd | 10 | 3038 |
| danmaifu/mianfeijiedian | 2 | 1351 |
| F0rc3Run/F0rc3Run | 7 | 783 |
| igareck/vpn-configs-for-russia | 10 | 728 |
| kooker/FreeSubsCheck | 5 | 642 |
| crashgfw/free-airport-nodes | 10 | 440 |
| peasoft/NoMoreWalls | 1 | 421 |
| chengaopan/AutoMergePublicNodes | 2 | 421 |
| sinavm/SVM | 10 | 226 |
| snakem982/proxypool | 3 | 172 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 5135 |
| vmess | 2419 |
| ss | 1048 |
| trojan | 365 |
| hysteria2 | 321 |
| hysteria | 6 |
| tuic | 2 |
| ssr | 2 |

### 输出文件

- `v2ray_sub.txt`（8007 条，base64 订阅）
- `xray_sub.txt`（7992 条，base64 订阅）
- `clash_sub.yaml`（9183 个代理）
- `singbox_sub.json`（8826 个 outbound）
- `nodes_uris.txt`（9276 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 62.0 | 51%（22/43） | 647ms | 120 |
| ermaozi01/free_clash_vpn | 56.6 | 51%（118/230） | 1551ms | 790 |
| zhuhaiuk/free-nodes | 46.2 | 38%（16/42） | 1750ms | 212 |
| F0rc3Run/F0rc3Run | 39.6 | 27%（62/226） | 1602ms | 13033 |
| crashgfw/free-airport-nodes | 35.4 | 28%（23/82） | 2373ms | 4280 |
| Pawdroid/Free-servers | 34.5 | 14%（8/59） | 844ms | 345 |
| 0xRadikal/Free-v2ray-Configs | 32.3 | 17%（222/1326） | 1559ms | 211141 |
| snakem982/proxypool | 24.1 | 10%（35/333） | 2207ms | 4180 |
| igareck/vpn-configs-for-russia | 23.0 | 2%（12/488） | 1466ms | 18482 |
| danmaifu/mianfeijiedian | 22.8 | 2%（34/1484） | 1476ms | 11729 |
| kooker/FreeSubsCheck | 20.6 | 2%（20/1364） | 1742ms | 14748 |
| NiREvil/vless | 19.7 | 1%（72/12098） | 1780ms | 253979 |

- 本次采集优先级（质量从高到低）：ermaozi01/free_clash_vpn(可用率51%/质量56.6)、hello-world-1989/cn-news(可用率51%/质量62.0)、zhuhaiuk/free-nodes(可用率38%/质量46.2)、crashgfw/free-airport-nodes(可用率28%/质量35.4)、F0rc3Run/F0rc3Run(可用率27%/质量39.6)、0xRadikal/Free-v2ray-Configs(可用率17%/质量32.3)、Pawdroid/Free-servers(可用率14%/质量34.5)、snakem982/proxypool(可用率10%/质量24.1)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| 2dust/v2rayN | ⭐120259 | 2026-11-09 |
| mack-a/v2ray-agent | ⭐22315 | 2026-11-09 |
| Pawdroid/Free-servers | ⭐19873 | 2026-11-09 |
| free-nodes/clashfree | ⭐17239 | 2026-11-09 |
| free-nodes/v2rayfree | ⭐14928 | 2026-11-09 |
| igareck/vpn-configs-for-russia | ⭐9508 | 2026-11-09 |
| ermaozi/get_subscribe | ⭐9454 | 2026-11-09 |
| chengaopan/AutoMergePublicNodes | ⭐8356 | 2026-11-09 |
| yonggekkk/argosbx | ⭐6054 | 2026-11-09 |
| free18/v2ray | ⭐5879 | 2026-11-09 |
| Jsnzkpg/Jsnzkpg | ⭐4360 | 2026-11-09 |
| peasoft/NoMoreWalls | ⭐3606 | 2026-11-09 |
| Barabama/FreeNodes | ⭐3403 | 2026-11-09 |
| Alvin9999-newpac/fanqiang | ⭐3238 | 2026-11-09 |
| barry-far/V2ray-Config | ⭐2661 | 2026-11-09 |
| ripaojiedian/freenode | ⭐2389 | 2026-11-09 |
| snakem982/proxypool | ⭐2261 | 2026-11-09 |
| fscarmen/ArgoX | ⭐2077 | 2026-11-09 |
| PuddinCat/BestClash | ⭐2069 | 2026-11-09 |
| qusong0627/QuantMind | ⭐1896 | 2026-11-09 |
| xrayfree/free-ssr-ss-v2ray-vpn-clash | ⭐1871 | 2026-11-09 |
| crossxx-labs/free-proxy | ⭐1862 | 2026-11-09 |
| ZeroDeng01/sublinkPro | ⭐1748 | 2026-11-09 |
| LancelotRar/best-cf-ips | ⭐1657 | 2026-11-09 |
| jdnei/JiChangTuiJian | ⭐1602 | 2026-11-09 |
| NiREvil/vless | ⭐1372 | 2026-11-09 |
| Hidashimora/free-vpn-anti-rkn | ⭐1190 | 2026-11-09 |
| deezertidal/freevpn | ⭐893 | 2026-11-09 |
| whoahaow/rjsxrd | ⭐880 | 2026-11-09 |
| pengchujin/tower | ⭐849 | 2026-11-09 |
| ermaozi01/free_clash_vpn | ⭐831 | 2026-11-09 |
| 0xRadikal/Free-v2ray-Configs | ⭐812 | 2026-11-09 |
| YuanDevTeam/OneXray | ⭐785 | 2026-11-09 |
| sylearn/AIUsage | ⭐740 | 2026-11-09 |
| Leadaxe/LxBox | ⭐728 | 2026-11-09 |
| ts-sf/fly | ⭐716 | 2026-11-09 |
| MatinGhanbari/v2ray-configs | ⭐705 | 2026-11-09 |
| gslege/CloudflareIP | ⭐683 | 2026-11-09 |
| hello-world-1989/cn-news | ⭐652 | 2026-11-09 |
| OpenNetCN/clash | ⭐647 | 2026-11-09 |
| SoliSpirit/v2ray-configs | ⭐642 | 2026-11-09 |
| jichangtuijian-cheap/cheap-airports | ⭐633 | 2026-11-09 |
| kort0881/vpn-vless-configs-russia | ⭐630 | 2026-11-09 |
| sunmiao4458/free-proxy-airport | ⭐567 | 2026-11-09 |
| CCSH/IPTV | ⭐548 | 2026-11-09 |
| tolinkshare2/tolinkshare2.github.io | ⭐538 | 2026-11-09 |
| kooker/FreeSubsCheck | ⭐455 | 2026-11-09 |
| sinavm/SVM | ⭐449 | 2026-11-09 |
| itsyebekhe/PSG | ⭐447 | 2026-11-09 |
| zhuhaiuk/free-nodes | ⭐418 | 2026-11-09 |
| cbusifabcap/daily_free_vpn | ⭐400 | 2026-11-09 |
| ShatakVPN/ConfigForge-V2Ray | ⭐381 | 2026-11-09 |
| Delta-Kronecker/V2ray-Config | ⭐372 | 2026-11-09 |
| mkshare3/mkshare3.github.io | ⭐345 | 2026-11-09 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐325 | 2026-11-09 |
| F0rc3Run/F0rc3Run | ⭐323 | 2026-11-09 |
| MhdiTaheri/V2rayCollector | ⭐322 | 2026-11-09 |
| clashv2ray-hub/clashfree | ⭐317 | 2026-11-09 |
| WLget/V2Ray_configs_64 | ⭐313 | 2026-11-09 |
| Alvin9999-newpac/Sing-Box-Plus | ⭐312 | 2026-11-09 |
| crashgfw/free-airport-nodes | ⭐305 | 2026-11-09 |
| clashv2ray-hub/v2rayfree | ⭐304 | 2026-11-09 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-09 |
| wenxig/dongtai-sub | ⭐277 | 2026-11-09 |
| Mistgate/mistgate | ⭐267 | 2026-11-09 |
| sakha1370/OpenRay | ⭐253 | 2026-11-09 |
| crystalmasta/unbihex | ⭐235 | 2026-11-09 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐215 | 2026-11-09 |
| nyeinkokoaung404/V2ray-Configs | ⭐204 | 2026-11-09 |
| tglaoshiji/nodeshare | ⭐200 | 2026-11-09 |
| iboxz/free-v2ray-collector | ⭐194 | 2026-11-09 |
| xyfqzy/free-nodes | ⭐194 | 2026-11-09 |
| mheidari98/.proxy | ⭐193 | 2026-11-09 |
| xOS/Config | ⭐183 | 2026-11-09 |
| HakurouKen/free-node | ⭐180 | 2026-11-09 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-09 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-09 |
| danmaifu/mianfeijiedian | ⭐162 | 2026-11-09 |
| mhmdxahmd/mafly | ⭐160 | 2026-11-09 |
| thsrite/configflow | ⭐157 | 2026-11-09 |

### 节点来源分布（去重后，前 20）

- `NiREvil/vless/README→raw.githubusercontent.com`：4443 个节点
- `sakha1370/OpenRay/output/all_valid_proxies.txt`：692 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：649 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs.txt`：596 个节点
- `danmaifu/mianfeijiedian/feed/v2ray-20261109.txt`：356 个节点
- `kooker/FreeSubsCheck/kooker.jp.txt`：334 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-9.txt`：211 个节点
- `F0rc3Run/F0rc3Run/splitted-by-protocol/shadowsocks.txt`：205 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：204 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：202 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-7.txt`：172 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-2.txt`：155 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-8.txt`：146 个节点
- `cbusifabcap/daily_free_vpn/Z.txt`：141 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-6.txt`：132 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：122 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：81 个节点
- `igareck/vpn-configs-for-russia/BLACK_VLESS_RUS_mobile.txt`：47 个节点
- `0xRadikal/Free-v2ray-Configs/top100.txt`：46 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-1.txt`：45 个节点

## 2026-11-08 21:11

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**24** 个
- 原始提取节点：**58551** 条
- 两级去重后（完整链接 + 服务器:端口）：**8272** 条（剔除重复 50279 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 7286、xray 7205、clash 8159、singbox 7869
- 耗时：295 秒

### TCP 延迟分布

- 可达服务器：**0/8261**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**953** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 8261 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **47** 个仓库在 README 里给出订阅链接，从中提取 **58551** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| SoliSpirit/v2ray-configs | 5 | 23113 |
| NiREvil/vless | 10 | 11402 |
| 0xRadikal/Free-v2ray-Configs | 10 | 9262 |
| nyeinkokoaung404/V2ray-Configs | 10 | 6635 |
| whoahaow/rjsxrd | 10 | 3118 |
| cbusifabcap/daily_free_vpn | 10 | 943 |
| F0rc3Run/F0rc3Run | 7 | 771 |
| kooker/FreeSubsCheck | 5 | 676 |
| igareck/vpn-configs-for-russia | 10 | 658 |
| chengaopan/AutoMergePublicNodes | 2 | 443 |
| crashgfw/free-airport-nodes | 10 | 440 |
| peasoft/NoMoreWalls | 1 | 418 |
| sinavm/SVM | 10 | 250 |
| snakem982/proxypool | 3 | 157 |
| free-nodes/clashfree | 1 | 83 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 4465 |
| vmess | 2386 |
| ss | 917 |
| trojan | 322 |
| hysteria2 | 176 |
| hysteria | 5 |
| ssr | 1 |

### 输出文件

- `v2ray_sub.txt`（7286 条，base64 订阅）
- `xray_sub.txt`（7205 条，base64 订阅）
- `clash_sub.yaml`（8159 个代理）
- `singbox_sub.json`（7869 个 outbound）
- `nodes_uris.txt`（8249 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 57.9 | 49%（21/43） | 1042ms | 108 |
| ermaozi01/free_clash_vpn | 54.7 | 52%（119/231） | 1894ms | 692 |
| crashgfw/free-airport-nodes | 35.4 | 30%（15/50） | 2599ms | 3400 |
| F0rc3Run/F0rc3Run | 34.3 | 22%（63/286） | 1850ms | 11480 |
| 0xRadikal/Free-v2ray-Configs | 31.8 | 17%（233/1372） | 1685ms | 193093 |
| Pawdroid/Free-servers | 26.6 | 10%（7/70） | 1730ms | 305 |
| snakem982/proxypool | 24.1 | 7%（27/410） | 1755ms | 3848 |
| cbusifabcap/daily_free_vpn | 23.3 | 3%（21/693） | 1460ms | 139508 |
| SoliSpirit/v2ray-configs | 22.9 | 0%（8/3380） | 1200ms | 366735 |
| danmaifu/mianfeijiedian | 22.8 | 2%（34/1484） | 1476ms | 10378 |
| igareck/vpn-configs-for-russia | 22.6 | 4%（16/405） | 1698ms | 17035 |
| kooker/FreeSubsCheck | 20.9 | 1%（10/1191） | 1617ms | 13471 |

- 本次采集优先级（质量从高到低）：ermaozi01/free_clash_vpn(可用率52%/质量54.7)、hello-world-1989/cn-news(可用率49%/质量57.9)、crashgfw/free-airport-nodes(可用率30%/质量35.4)、zhuhaiuk/free-nodes(可用率26%/质量18.6)、F0rc3Run/F0rc3Run(可用率22%/质量34.3)、0xRadikal/Free-v2ray-Configs(可用率17%/质量31.8)、Pawdroid/Free-servers(可用率10%/质量26.6)、sinavm/SVM(可用率8%/质量18.7)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| 2dust/v2rayN | ⭐120187 | 2026-11-08 |
| Pawdroid/Free-servers | ⭐19857 | 2026-11-08 |
| DiningFactory/panda-vpn-pro | ⭐17555 | 2026-11-08 |
| free-nodes/clashfree | ⭐17231 | 2026-11-08 |
| free-nodes/v2rayfree | ⭐14900 | 2026-11-08 |
| igareck/vpn-configs-for-russia | ⭐9491 | 2026-11-08 |
| ermaozi/get_subscribe | ⭐9453 | 2026-11-08 |
| chengaopan/AutoMergePublicNodes | ⭐8353 | 2026-11-08 |
| fscarmen/sing-box | ⭐6002 | 2026-11-08 |
| free18/v2ray | ⭐5874 | 2026-11-08 |
| VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy | ⭐5720 | 2026-11-08 |
| XTLS/REALITY | ⭐5599 | 2026-11-08 |
| nguyenphutrong/quotio | ⭐4910 | 2026-11-08 |
| peasoft/NoMoreWalls | ⭐3604 | 2026-11-08 |
| Barabama/FreeNodes | ⭐3400 | 2026-11-08 |
| Alvin9999-newpac/fanqiang | ⭐3230 | 2026-11-08 |
| barry-far/V2ray-Config | ⭐2656 | 2026-11-08 |
| John19187/The-40-Best-VPNs | ⭐2331 | 2026-11-08 |
| snakem982/proxypool | ⭐2260 | 2026-11-08 |
| PuddinCat/BestClash | ⭐2068 | 2026-11-08 |
| qusong0627/QuantMind | ⭐1889 | 2026-11-08 |
| xrayfree/free-ssr-ss-v2ray-vpn-clash | ⭐1869 | 2026-11-08 |
| crossxx-labs/free-proxy | ⭐1863 | 2026-11-08 |
| LancelotRar/best-cf-ips | ⭐1655 | 2026-11-08 |
| jdnei/JiChangTuiJian | ⭐1579 | 2026-11-08 |
| everett7623/airport-recommendations-2026 | ⭐1495 | 2026-11-08 |
| nevertoday/xiaoxiaodong-vps | ⭐1431 | 2026-11-08 |
| NiREvil/vless | ⭐1370 | 2026-11-08 |
| shaoyouvip/free | ⭐1324 | 2026-11-08 |
| cfal/shoes | ⭐1295 | 2026-11-08 |
| Hidashimora/free-vpn-anti-rkn | ⭐1186 | 2026-11-08 |
| deezertidal/freevpn | ⭐893 | 2026-11-08 |
| whoahaow/rjsxrd | ⭐880 | 2026-11-08 |
| ermaozi01/free_clash_vpn | ⭐830 | 2026-11-08 |
| 0xRadikal/Free-v2ray-Configs | ⭐807 | 2026-11-08 |
| YuanDevTeam/OneXray | ⭐785 | 2026-11-08 |
| dongchengjie/airport | ⭐764 | 2026-11-08 |
| ts-sf/fly | ⭐716 | 2026-11-08 |
| MatinGhanbari/v2ray-configs | ⭐705 | 2026-11-08 |
| gslege/CloudflareIP | ⭐683 | 2026-11-08 |
| hello-yunshu/Xray_bash_onekey | ⭐670 | 2026-11-08 |
| hello-world-1989/cn-news | ⭐652 | 2026-11-08 |
| OpenNetCN/clash | ⭐646 | 2026-11-08 |
| SoliSpirit/v2ray-configs | ⭐641 | 2026-11-08 |
| kort0881/vpn-vless-configs-russia | ⭐630 | 2026-11-08 |
| sunmiao4458/free-proxy-airport | ⭐566 | 2026-11-08 |
| CCSH/IPTV | ⭐547 | 2026-11-08 |
| tolinkshare2/tolinkshare2.github.io | ⭐536 | 2026-11-08 |
| kooker/FreeSubsCheck | ⭐453 | 2026-11-08 |
| sinavm/SVM | ⭐449 | 2026-11-08 |
| itsyebekhe/PSG | ⭐447 | 2026-11-08 |
| zhuhaiuk/free-nodes | ⭐418 | 2026-11-08 |
| cbusifabcap/daily_free_vpn | ⭐400 | 2026-11-08 |
| ShatakVPN/ConfigForge-V2Ray | ⭐381 | 2026-11-08 |
| Delta-Kronecker/V2ray-Config | ⭐372 | 2026-11-08 |
| clashv2ray-hub/clashv2ray-hub.github.io | ⭐325 | 2026-11-08 |
| F0rc3Run/F0rc3Run | ⭐323 | 2026-11-08 |
| MhdiTaheri/V2rayCollector | ⭐322 | 2026-11-08 |
| clashv2ray-hub/clashfree | ⭐315 | 2026-11-08 |
| WLget/V2Ray_configs_64 | ⭐313 | 2026-11-08 |
| Alvin9999-newpac/Sing-Box-Plus | ⭐311 | 2026-11-08 |
| crashgfw/free-airport-nodes | ⭐305 | 2026-11-08 |
| clashv2ray-hub/v2rayfree | ⭐304 | 2026-11-08 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-08 |
| wenxig/dongtai-sub | ⭐277 | 2026-11-08 |
| Mistgate/mistgate | ⭐260 | 2026-11-08 |
| sakha1370/OpenRay | ⭐253 | 2026-11-08 |
| nbsklang-blip/CF-APEX | ⭐219 | 2026-11-08 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐214 | 2026-11-08 |
| nyeinkokoaung404/V2ray-Configs | ⭐204 | 2026-11-08 |
| tglaoshiji/nodeshare | ⭐201 | 2026-11-08 |
| iboxz/free-v2ray-collector | ⭐194 | 2026-11-08 |
| xyfqzy/free-nodes | ⭐194 | 2026-11-08 |
| mheidari98/.proxy | ⭐193 | 2026-11-08 |
| kazeyukiro/3m-ui | ⭐191 | 2026-11-08 |
| sinavm/sing-box | ⭐188 | 2026-11-08 |
| xOS/Config | ⭐183 | 2026-11-08 |
| HakurouKen/free-node | ⭐180 | 2026-11-08 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-08 |
| clashnodev2ray/clashnodev2ray.github.io | ⭐169 | 2026-11-08 |

### 节点来源分布（去重后，前 20）

- `NiREvil/vless/README→raw.githubusercontent.com`：2357 个节点
- `nyeinkokoaung404/V2ray-Configs/All_Configs_Sub.txt`：1661 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：648 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs.txt`：541 个节点
- `kooker/FreeSubsCheck/kooker.jp.txt`：392 个节点
- `nyeinkokoaung404/V2ray-Configs/Sub1.txt`：364 个节点
- `nyeinkokoaung404/V2ray-Configs/Sub2.txt`：277 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-9.txt`：211 个节点
- `F0rc3Run/F0rc3Run/splitted-by-protocol/shadowsocks.txt`：194 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：186 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：180 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-7.txt`：163 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-8.txt`：143 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：125 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：121 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-6.txt`：118 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-1.txt`：68 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-2.txt`：67 个节点
- `F0rc3Run/F0rc3Run/Best-Results/proxies.txt`：45 个节点
- `crashgfw/free-airport-nodes/README→ndxy.fn0821.xyz`：44 个节点

## 2026-11-07 21:12

### 概览

- 扫描仓库：**80** 个
- 抓取订阅文件：**28** 个
- 原始提取节点：**109529** 条
- 两级去重后（完整链接 + 服务器:端口）：**11475** 条（剔除重复 98054 条）
- 各内核可处理节点数（按协议/传输/加密分流）：v2ray 10201、xray 10048、clash 11346、singbox 11053
- 耗时：314 秒

### TCP 延迟分布

- 可达服务器：**0/11451**（延迟中位数 Nonems，最低 Nonems）
- Cloudflare 前置节点：**1834** 条（TCP 握手快但代理多不通，已整体排在真实节点之后）

| 延迟区间 | 节点数 |
|---|---|
| <100ms | 0 |
| 100-300ms | 0 |
| 300-800ms | 0 |
| >800ms | 0 |
| 不可达（排在订阅末尾） | 11451 |

> 订阅文件已按 TCP 握手延迟升序排列：低延迟节点在最前面，客户端测速/选路时优先命中。

### README 订阅链接采集

共 **45** 个仓库在 README 里给出订阅链接，从中提取 **109529** 条节点。

| 仓库 | 声明链接数 | 提取节点数 |
|---|---|---|
| SoliSpirit/v2ray-configs | 5 | 23238 |
| barry-far/V2ray-Config | 10 | 22185 |
| shabane/kamaji | 10 | 14260 |
| NiREvil/vless | 10 | 11026 |
| cbusifabcap/daily_free_vpn | 10 | 10494 |
| 0xRadikal/Free-v2ray-Configs | 10 | 9449 |
| nyeinkokoaung404/V2ray-Configs | 10 | 6673 |
| PuddinCat/BestClash | 10 | 3995 |
| whoahaow/rjsxrd | 10 | 2982 |
| danmaifu/mianfeijiedian | 2 | 1283 |
| F0rc3Run/F0rc3Run | 7 | 707 |
| igareck/vpn-configs-for-russia | 10 | 677 |
| kooker/FreeSubsCheck | 5 | 645 |
| crashgfw/free-airport-nodes | 10 | 440 |
| peasoft/NoMoreWalls | 1 | 427 |

### 协议分布

| 协议 | 数量 |
|---|---|
| vless | 4269 |
| vmess | 3767 |
| ss | 2333 |
| trojan | 778 |
| hysteria2 | 311 |
| hysteria | 8 |
| ssr | 6 |
| tuic | 3 |

### 输出文件

- `v2ray_sub.txt`（10201 条，base64 订阅）
- `xray_sub.txt`（10048 条，base64 订阅）
- `clash_sub.yaml`（11346 个代理）
- `singbox_sub.json`（11053 个 outbound）
- `nodes_uris.txt`（11441 条，内部主清单，验证阶段的输入）
- `nodes_meta.json`（节点 TCP 延迟 + 来源仓库）

### 仓库质量排行（历史四内核实测）

| 仓库 | 质量分 | 实测可用率 | 平均延迟 | 累计贡献 |
|---|---|---|---|---|
| hello-world-1989/cn-news | 57.0 | 51%（22/43） | 1477ms | 96 |
| ermaozi01/free_clash_vpn | 54.6 | 49%（98/199） | 1648ms | 620 |
| crashgfw/free-airport-nodes | 45.8 | 44%（8/18） | 2544ms | 2960 |
| zhuhaiuk/free-nodes | 41.1 | 26%（12/46） | 1190ms | 174 |
| F0rc3Run/F0rc3Run | 36.3 | 25%（88/356） | 1835ms | 9984 |
| 0xRadikal/Free-v2ray-Configs | 33.8 | 17%（244/1419） | 1379ms | 175368 |
| shabane/kamaji | 25.4 | 6%（36/595） | 1473ms | 122250 |
| snakem982/proxypool | 24.6 | 7%（29/420） | 1708ms | 3538 |
| kooker/FreeSubsCheck | 24.0 | 1%（12/1246） | 1121ms | 12147 |
| NiREvil/vless | 23.2 | 0%（37/15084） | 1151ms | 209014 |
| peasoft/NoMoreWalls | 21.9 | 0%（6/1416） | 1404ms | 8881 |
| SoliSpirit/v2ray-configs | 21.0 | 0%（5/1616） | 1533ms | 320432 |

- 本次采集优先级（质量从高到低）：hello-world-1989/cn-news(可用率51%/质量57.0)、ermaozi01/free_clash_vpn(可用率49%/质量54.6)、crashgfw/free-airport-nodes(可用率44%/质量45.8)、zhuhaiuk/free-nodes(可用率26%/质量41.1)、F0rc3Run/F0rc3Run(可用率25%/质量36.3)、0xRadikal/Free-v2ray-Configs(可用率17%/质量33.8)、Pawdroid/Free-servers(可用率9%/质量6.4)、sinavm/SVM(可用率8%/质量18.7)

### 当天接触到的仓库

| 仓库 | Stars | 最近推送 |
|---|---|---|
| 2dust/v2rayN | ⭐120138 | 2026-11-07 |
| Pawdroid/Free-servers | ⭐19842 | 2026-11-07 |
| free-nodes/clashfree | ⭐17213 | 2026-11-07 |
| free-nodes/v2rayfree | ⭐14873 | 2026-11-07 |
| alireza0/s-ui | ⭐10266 | 2026-11-07 |
| igareck/vpn-configs-for-russia | ⭐9482 | 2026-11-07 |
| ermaozi/get_subscribe | ⭐9446 | 2026-11-07 |
| chengaopan/AutoMergePublicNodes | ⭐8344 | 2026-11-07 |
| yonggekkk/argosbx | ⭐6047 | 2026-11-07 |
| free18/v2ray | ⭐5862 | 2026-11-07 |
| VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy | ⭐5718 | 2026-11-07 |
| nguyenphutrong/quotio | ⭐4910 | 2026-11-07 |
| XTLS/Xray-install | ⭐3677 | 2026-11-07 |
| peasoft/NoMoreWalls | ⭐3602 | 2026-11-07 |
| Barabama/FreeNodes | ⭐3400 | 2026-11-07 |
| Alvin9999-newpac/fanqiang | ⭐3223 | 2026-11-07 |
| barry-far/V2ray-Config | ⭐2654 | 2026-11-07 |
| snakem982/proxypool | ⭐2258 | 2026-11-07 |
| PuddinCat/BestClash | ⭐2067 | 2026-11-07 |
| xrayfree/free-ssr-ss-v2ray-vpn-clash | ⭐1868 | 2026-11-07 |
| crossxx-labs/free-proxy | ⭐1861 | 2026-11-07 |
| LancelotRar/best-cf-ips | ⭐1652 | 2026-11-07 |
| Leon406/SubCrawler | ⭐1580 | 2026-11-07 |
| jdnei/JiChangTuiJian | ⭐1569 | 2026-11-07 |
| NiREvil/vless | ⭐1368 | 2026-11-07 |
| shaoyouvip/free | ⭐1322 | 2026-11-07 |
| cfal/shoes | ⭐1293 | 2026-11-07 |
| Hidashimora/free-vpn-anti-rkn | ⭐1184 | 2026-11-07 |
| bq2015/FreeProxies | ⭐927 | 2026-11-07 |
| deezertidal/freevpn | ⭐893 | 2026-11-07 |
| whoahaow/rjsxrd | ⭐879 | 2026-11-07 |
| ermaozi01/free_clash_vpn | ⭐829 | 2026-11-07 |
| 0xRadikal/Free-v2ray-Configs | ⭐803 | 2026-11-07 |
| dongchengjie/airport | ⭐759 | 2026-11-07 |
| ts-sf/fly | ⭐715 | 2026-11-07 |
| MatinGhanbari/v2ray-configs | ⭐703 | 2026-11-07 |
| gslege/CloudflareIP | ⭐683 | 2026-11-07 |
| hello-yunshu/Xray_bash_onekey | ⭐669 | 2026-11-07 |
| hello-world-1989/cn-news | ⭐652 | 2026-11-07 |
| OpenNetCN/clash | ⭐646 | 2026-11-07 |
| SoliSpirit/v2ray-configs | ⭐641 | 2026-11-07 |
| kort0881/vpn-vless-configs-russia | ⭐629 | 2026-11-07 |
| jichangtuijian-cheap/cheap-airports | ⭐628 | 2026-11-07 |
| sunmiao4458/free-proxy-airport | ⭐566 | 2026-11-07 |
| CCSH/IPTV | ⭐545 | 2026-11-07 |
| tolinkshare2/tolinkshare2.github.io | ⭐536 | 2026-11-07 |
| IvanSolis1989/Smart-Config-Kit | ⭐458 | 2026-11-07 |
| kooker/FreeSubsCheck | ⭐454 | 2026-11-07 |
| sinavm/SVM | ⭐449 | 2026-11-07 |
| itsyebekhe/PSG | ⭐447 | 2026-11-07 |
| zhuhaiuk/free-nodes | ⭐416 | 2026-11-07 |
| cbusifabcap/daily_free_vpn | ⭐397 | 2026-11-07 |
| ShatakVPN/ConfigForge-V2Ray | ⭐380 | 2026-11-07 |
| Delta-Kronecker/V2ray-Config | ⭐371 | 2026-11-07 |
| F0rc3Run/F0rc3Run | ⭐322 | 2026-11-07 |
| MhdiTaheri/V2rayCollector | ⭐322 | 2026-11-07 |
| WLget/V2Ray_configs_64 | ⭐314 | 2026-11-07 |
| crashgfw/free-airport-nodes | ⭐305 | 2026-11-07 |
| Surfboardv2ray/TGParse | ⭐295 | 2026-11-07 |
| wenxig/dongtai-sub | ⭐277 | 2026-11-07 |
| Mistgate/mistgate | ⭐258 | 2026-11-07 |
| sakha1370/OpenRay | ⭐253 | 2026-11-07 |
| DukeMehdi/FreeList-V2ray-Configs | ⭐214 | 2026-11-07 |
| nyeinkokoaung404/V2ray-Configs | ⭐204 | 2026-11-07 |
| xyfqzy/free-nodes | ⭐194 | 2026-11-07 |
| iboxz/free-v2ray-collector | ⭐192 | 2026-11-07 |
| mheidari98/.proxy | ⭐192 | 2026-11-07 |
| v2rayclashnode/v2rayclashnode.github.io | ⭐192 | 2026-11-07 |
| kazeyukiro/3m-ui | ⭐191 | 2026-11-07 |
| xOS/Config | ⭐183 | 2026-11-07 |
| HakurouKen/free-node | ⭐180 | 2026-11-07 |
| V2RayRoot/V2RayConfig | ⭐177 | 2026-11-07 |
| shabane/kamaji | ⭐173 | 2026-11-07 |
| junjun266/FreeProxyGo | ⭐163 | 2026-11-07 |
| danmaifu/mianfeijiedian | ⭐162 | 2026-11-07 |
| 029danio/jichangfree | ⭐159 | 2026-11-07 |
| mhmdxahmd/mafly | ⭐158 | 2026-11-07 |
| thsrite/configflow | ⭐157 | 2026-11-07 |
| licheng527/Free-servers | ⭐154 | 2026-11-07 |
| Firmfox/Proxify | ⭐147 | 2026-11-07 |

### 节点来源分布（去重后，前 20）

- `PuddinCat/BestClash/README→raw.githubusercontent.com`：2914 个节点
- `SoliSpirit/v2ray-configs/Protocols/vless.txt`：1645 个节点
- `nyeinkokoaung404/V2ray-Configs/All_Configs_Sub.txt`：1638 个节点
- `SoliSpirit/v2ray-configs/Protocols/ss.txt`：839 个节点
- `0xRadikal/Free-v2ray-Configs/verified/configs.txt`：595 个节点
- `danmaifu/mianfeijiedian/feed/v2ray-20261107.txt`：365 个节点
- `nyeinkokoaung404/V2ray-Configs/Sub1.txt`：344 个节点
- `NiREvil/vless/README→raw.githubusercontent.com`：304 个节点
- `kooker/FreeSubsCheck/kooker.jp.txt`：301 个节点
- `nyeinkokoaung404/V2ray-Configs/Sub2.txt`：282 个节点
- `F0rc3Run/F0rc3Run/Best-Results/proxies.txt`：224 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-9.txt`：211 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-4.txt`：168 个节点
- `SoliSpirit/v2ray-configs/Protocols/trojan.txt`：163 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-7.txt`：161 个节点
- `barry-far/V2ray-Config/All_Configs_Sub.txt`：156 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-3.txt`：153 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-8.txt`：146 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-5.txt`：116 个节点
- `whoahaow/rjsxrd/githubmirror/bypass/bypass-6.txt`：114 个节点
