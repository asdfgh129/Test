# 已知问题与修复档案

本文是**一个文件、两类内容**（2026-10-26 合并：此前 `known-issues.md` 与 `known_issues.md`
两个文件并存，名字只差一个连字符，实际内容还会互相抄串，极易混淆）：

1. **踩坑知识库**（本文上方，人工维护）：每条 = 症状 → 根因 → 修复方式（含关键代码位置）
2. **自检发现**（本文末尾区块，`health_check.py` 自动写入，按日期倒序）

自检报出的症状，先上来对照。**修复完任何一条，都要按编号把新发现追加到末尾（自检区块之前）。**

---

## 1. 节点数远低于目标，仓库明细大量「下载失败」

- **症状**：`[warn] xxx → 全部文件下载失败`，节点数骤降
- **根因**：`raw.githubusercontent.com` 直连被墙；镜像代理对 >2MB 文件几乎必然截断
- **修复**（`collect_nodes.py`）：
  - 四级回退：raw → 镜像前缀 → jsDelivr → contents API
  - `fetch_repo_file_text(..., size=)`：`size > LARGE_FILE_BYTES`(2MB) 时**优先 jsDelivr**，超时放宽到 90s
  - `_score_entry()`：候选文件打分时给 >2MB 的文件减分，优先挑体积适中的
  - `collect_from_repos()`：根目录文件全部下载失败时，回落扫描子目录里更小的文件

## 2. 仓库「无可候选文件」

- **根因**：订阅文件不在根目录，而在 `Subscriptions/`、`source/`、`output/`、`dist/` 等子目录
- **修复**：`SUBDIR_HINTS` + `MAX_SUBDIR_SCAN`（默认 2 个目录），`pick_candidate_files()` 在根目录无货时自动下钻一层
- **注意**：子目录扫描会多消耗 contents API 配额，只在根目录无货时才触发

## 3. 仓库「0 条（文件已下载但解析不到节点）」

- **根因**：环境没有 PyYAML，块状 YAML（`- name: xxx` 换行缩进式）的 clash 配置**整体解析失败**，
  旧实现只能勉强处理 flow 式 `- {name: xx}`，导致大量真实可用的 clash 配置被丢弃
- **修复**：`collect_nodes.parse_clash_proxies_min()` —— 纯标准库的 YAML 子集解析器
  （支持块状 mapping、sequence、嵌套 `ws-opts`/`reality-opts`、flow map、引号、布尔/数字）
- **验证窍门**：抓 1 个失败样本，直接调 `try_parse_clash_yaml(text, 'x')` 看返回条数

## 4. 某内核可用数为 0（内核启动即失败）

| 内核 | 症状 | 根因 | 修复位置 |
|---|---|---|---|
| mihomo | 全部 3ms 内失败 | 并发实例共用数据目录 → 会话冲突 | `test_nodes.py` 每个实例独立 `-d` |
| mihomo | 全部 TLS 报错 | 共享证书节点校验证书失败 | clash 配置加 `skip-cert-verify: true` |
| mihomo | reality 节点全挂 | 缺 `reality-opts` / `client-fingerprint` | `collect_nodes.uri_to_clash` |
| sing-box | 启动即 fatal | reality 必须开 uTLS | `collect_nodes.uri_to_singbox` 加 `tls.utls` |
| v2ray(v2fly) | 可用率很低（<10%） | 内核本身不支持 reality/xhttp（**正常现象**） | 无需修复，但需在汇报中说明 |

## 5. GitHub API 配额耗尽（每日采集卡住的主因）

- **症状**：`[warn] GitHub 核心 API 配额仅剩 N 次，跳过本阶段`；三个阶段全跳过，节点数 0
- **根因**：匿名核心配额只有 **60 次/小时**，而"列仓库目录"每仓库都要 1 次；30 个仓库 + 子目录扫描轻松超限
- **修复**：`list_repo_files()` **默认走 jsDelivr data API 列目录**
  （`https://data.jsdelivr.com/v1/packages/gh/<repo>@<branch>?structure=flat`，返回完整扁平文件树，**不消耗 GitHub 配额**）
  - jsDelivr 不可用时才回落 contents API（只列根目录）
  - 配额 ≤3 时跳过 contents API 下载兜底，把配额留给列目录
  - 实测：配额只剩 2 次时仍能采到 6400+ 节点
- **注意**：jsDelivr 列表可能是**旧快照**（如 `source/clash-meta-2.yaml` 在快照里叫 `clash-meta.yaml`）→
  某仓库文件全部下载失败时，用 `list_repo_files(..., force_api=True)` 重新核对 HEAD 再重试一次

## 5b. 采到 0 条却把已有结果覆盖成空

- **症状**：昨天/上午还有几千条，跑一次之后 `v2ray_sub.txt` 变成空文件
- **修复**：`main()` 里若 `uniq` 为空且目标目录已有非空订阅，**不写任何输出**，
  以退出码 `3` 结束并在采集日志里记「本次 0 条，已保留原有输出未覆盖」
- **配套**：定时任务看到退出码 3 时不要重试刷屏，先查配额/网络

## 6. 镜像前缀失效

- **症状**：`health_check` 报「镜像失效：https://...」
- **处理**：替换脚本顶部 `DEFAULT_MIRROR_PREFIXES`，候选：`gh-proxy.com`、`ghfast.top`、
  `ghproxy.net`、`hub.gitmirror.com`、`gh.llkk.cc`、`gitdl.cn`
- **必须验证**：改完后用 `health_check.py` 重跑镜像探测，确认至少有 1 个可用

## 6b. 镜像候选池成批烂掉，只剩 1 个可用（2026-10-24）

- **症状**：`health_check` 报「镜像失效 10/11」，只剩 `gh-proxy.com` 一个能通
- **根因（实测）**：不是脚本问题，是**这批公共代理域名在本机出口网络上大面积失效**，
  且失效形态以 **DNS 解析失败**为主（`getaddrinfo failed`），其次是 TCP 被重置/超时。
  同一批域名在别的网络可能仍然可用，所以 `DEFAULT_MIRROR_PREFIXES` 必须当**候选池**看，
  不能当可信清单
- **取证方法（不要凭感觉换域名）**：对候选逐个拉固定小文件
  `https://raw.githubusercontent.com/octocat/Hello-World/master/README`，
  判定条件 = `status 200` **且正文含 `Hello World`**（只判 200 不够：`ghproxy.cn`
  返回 200 但内容是落地页 HTML 400 字节，不是代理）；再拿**真实节点文件**复核内容完整性
  （本次用 `mahdibland/V2RayAggregator/Eternity.txt`，三个可用镜像均 33352 字节 / 199 条 URI，完全一致）
- **2026-10-24 批量探测结论**（54 个候选，可用 3 个）：
  - 可用：`gh-proxy.com`（原有）、`gh-proxy.org`（新增）、`gh.monlor.com`（新增）
  - DNS 解析失败：`ghp.ci`、`gitdl.cn`、`hub.gitmirror.com`、`raw.gitmirror.com`、
    `ghproxy.cfd`、`gitproxy.click`、`proxy.yaohud.cn`、`ghfile.geekbang.org` 等
  - 解析成功但连接被重置/超时：`ghfast.top`、`ghproxy.net`、`gh-proxy.net`、`gh.llkk.cc`、
    `ghproxy.cc`、`ghps.cc`、`github.moeyy.xyz`、`mirror.ghproxy.com`、`gh.nxnow.top`、`gh.yylh.xyz`
  - 返回 200 但不是代理（落地页/错误页）：`ghproxy.cn`、`gh.h233.eu.org`（403）、`gh-proxy.moyu.im`（436）
- **修复**：
  1. 把实测可用的 `gh-proxy.org`、`gh.monlor.com` 加进 `DEFAULT_MIRROR_PREFIXES`（1 → 3 个可用）
  2. 新增 `MIRROR_SPARE_CANDIDATES`：只在主清单**存活 <2 个**时补测，救回的节点并入 `alive` 并持久化；
     `get_mirror_prefixes()` 的白名单同时放行主清单与备用候选（只放行 `base` 会把救回的过滤掉）
  3. 备用池只收「域名能解析、当前被墙/限流」的站点——已确认 DNS 不存在的域名补测纯属浪费 12s 超时
- **注意**：备用池本次**实际救回 0 个**（备用域名当前也全死），机制有效性是用可控样本验证的：
  把主清单临时设为 `ghfast.top`（死）、备用设为 `gh-proxy.org`（活），日志出现
  「已从备用候选救回 1 个」且 `get_mirror_prefixes()` 返回该节点。**不要把「备用池存在」
  当成「备用池有货」**，存活数仍以每次探活结果为准
- **残留**：`health_check` 的「镜像失效 N/M」告警在公共代理大面积失效时无法消除，
  这是环境事实而非脚本缺陷；只要 `alive ≥2` 有冗余就不影响采集


## 7. 三种输出格式节点数不一致

- **症状**：`URI 98 / clash 86 / singbox 86`，差距 >15%
- **根因**：`uri_to_clash` / `uri_to_singbox` 不支持某些新协议参数，转换时被丢弃
- **处理**：拿丢失的 URI 样本逐字段对照（security/type/path/host/flow/pbk/sid/fp 等），补转换逻辑

## 8. 采集耗时异常（>45 分钟）

- **根因**：多为镜像/CDN 慢速传输或反复超时重试
- **处理**：确认大文件是否走 CDN；必要时降低每仓库候选文件数、跳过超大文件

## 9. README 里明明有订阅链接，却没采到（或少采）

- **症状**：`health_check` 报「扫描 N 个仓库，没有任何 README 被识别出订阅链接」，或 README 提取节点数为 0
- **根因**（按出现频率）：
  1. 链接是 `clash://install-config?url=<编码后的订阅地址>` 一键导入式 → 裸 URL 正则抓不到，必须先解 `?url=`
  2. 链接是 `github.com/x/y/blob/main/a.txt` → 直接下载得到 HTML，必须换写成 `raw.githubusercontent.com/...`
  3. 同一文件在 README 里写了 4 个 CDN 域名（cdn/fastly/testingcf/gcore.jsdelivr.net）→ 不归一会重复下载、浪费链接配额
  4. 分类过宽：`?repos=xxx/NoMoreWalls`、`peasoft.github.io/NWalls.html`、`jsdelivr.com/package/...`、`/forks` 被当成订阅链接
- **修复**（`collect_nodes.py`）：
  - `IMPORT_LINK_RE` 单独抓一键导入链接，`classify_readme_link()` 里用 `_q()` 取 `url` 参数
  - `_repo_path_from_url()` 统一识别 raw / github blob+raw / jsDelivr `/gh/<owner>/<repo>@<ref>/<path>`，跨仓库自动换 raw 地址
  - `extract_readme_links()` 用「仓库+路径」做身份归一去重，保留 README 中的原始顺序
  - 扩展名必须命中 `CANDIDATE_EXT`；无扩展名的订阅接口必须命中 `SUB_URL_STRONG_HINT`（sub/clash/v2ray/sing-box/node）
  - 过滤 `example/template/sample` 示例配置与 `BAD_LINK_RE` 里的一堆网页形态
- **验证窍门**：`python -c` 调 `extract_readme_links(text, repo)` 打印命中列表，再跑 `collect_from_readme()` 看节点数

## 9b. 延迟排序没生效 / 订阅头部全是死节点

- **症状**：`v2ray_sub.txt` 前几十条连不上；`health_check` 报「前 50 条里有 N 条不可达」
- **根因**：
  1. `probe_latencies()` 没跑（加了 `--no-latency-sort`，或 `--keep-nodes` 截断发生在排序之前）
  2. 排序写在了 `write_outputs()` 之后（顺序必须：去重 → 探测 → 排序 → 写文件）
- **修复**：`main()` 中严格按 `dedupe → probe_latencies → uniq.sort(key=(latency is None, latency)) → write_outputs`
- **注意**：`tcp_latency = None` 表示不可达，排序键必须把 None 放最后（`x.get("tcp_latency") is None` 作首要键）

## 9c. 仓库质量分一直不出现 / 一直是 0

- **症状**：`seed_repos.json` 里没有 `quality` 字段，或所有仓库都是 0 分
- **根因**：质量分靠「节点 → 来源仓库」的映射，映射断了两头都算不出账
  1. `nodes_meta.json` 缺 `repo` 字段（采集时没走 `extract_text_into()` 打标记）
  2. `test_nodes.py` 没传 `--seed-file`，回写到了别的目录
- **修复**：采集端 `extract_text_into()` 给新记录 `setdefault("repo", repo_full)`；
  验证端 `c.update_repo_quality(seed_file, repo_stats, date_str)` 按仓库累计 tested/ok/延迟
- **注意**：`is_known_bad_repo()` 只跳过「实测 ≥20 且可用 0 个」的仓库，样本太少不跳，避免误杀新仓库

## 9d. 节点池不增长 / 池里节点越来越少

- **症状**：`pool_<core>.json` 的 nodes 数量连续下降，或池文件根本不存在
- **根因**：
  1. `--no-pool` 被加上了
  2. `prune()` 的 `last_ok` 比 `--pool-days` 更早被清掉（日期格式必须是 `YYYY-MM-DD`，`date_str` 要前后一致）
  3. `--pool-retest 0` 导致池内节点从不复测，很快就全部过期
- **修复**：保持 `--pool-retest` ≥ 30；`date_str` 统一用东八区当天；池上限 `--pool-max` 别设太小（免费节点通过率低，2000-3000 合理）

---

## 9e. 延迟排序后实测可用率反而暴跌（0-3/200）

- **症状**：加了延迟排序/延迟优先取样后，四个内核可用数从十几个掉到个位数甚至 0
- **根因**：**Cloudflare 任播入口的 TCP 握手延迟极低（10-40ms），但代理根本不通**。
  免费节点里 CF 前置（104.16.0.0/13、172.64.0.0/13、162.158.0.0/15 等）占比很高，
  纯按 TCP 延迟排序/取样会让它们霸占头部，测的全是死节点
- **实测**（2026-10-24）：11755 条里 707 条 <60ms，其中 90% 是 CF；
  按延迟取前 200 测，xray 0/200、v2ray 1/200、mihomo 2/200、singbox 3/200
- **修复**：
  - `collect_nodes.is_cf_fronted()` + `CF_NET_CIDRS`：离线判定 CF 网段（含 IPv6）
  - 排序键改成 `(不可达, 是CF, 延迟)`：真实节点 → CF 前置 → 不可达
  - `test_nodes` 取样时桶内同样 `(是CF, 延迟)` 排序，CF 只做补位
  - `nodes_meta.json` 增加 `cf` 字段与 `cf_fronted` 统计，自检会提示 CF 占比
- **注意**：CF 前置节点不是全死（回源正常时能用），所以**降权而非丢弃**；不要直接过滤掉

## 9f. 仓库明明有节点文件，却判「无可候选文件」

- **症状**：采集日志里一批仓库写着「无可候选文件」，但打开仓库首页就能看到订阅文件
- **根因**（2026-10-24 复盘 11 个漏采仓库，四类全中）：
  1. **无扩展名订阅文件**：`ts-sf/fly` 的 `clash` 和 `v2`、各种 proxypool 的 `configs`——
     文件名本身就是格式声明，靠 `CANDIDATE_EXT` 筛会整仓漏掉
  2. **无扩展名文件按纯文本解析**：`clash` 是 YAML（200 条），当文本解析得 0 条
  3. **中文 / 内核名目录**：`IvanSolis1989/Smart-Config-Kit` 的 `Xray内核系`、`Sing-box内核系`，
     英文锚定正则匹配不到
  4. **子目录只认一层**：`ovmvo/FreeSub` 的订阅在 `sub/raw/01.yaml`（两层），一层过滤直接漏掉
  5. **`github_api` 不转义路径**：中文目录名触发 `UnicodeEncodeError`，被上层当成"没有文件"静默跳过
- **修复**（`collect_nodes.py`）：
  - `BARE_SUB_NAMES` 白名单收无扩展名裸文件（要求体积 ≥4KB，避免误收脚本/标记文件）
  - `sniff_ext()` 按内容嗅探格式：先认 `proxies:`（YAML），再认 `outbounds`/`{`/`[`（JSON），否则按纯 URI 文本
  - `SUBDIR_HINTS_LOOSE` + `is_subdir_hint()`：中文与内核名按"包含"匹配
  - `pick_candidate_files()` 子目录允许任意深度；文件树来自 contents API 且只有 `dir` 条目时，
    才额外付配额进目录扫（仅限命中提示词的目录）
  - `_quote_api_path()`：`github_api` 统一转义非 ASCII，查询串原样保留
    （注意：`fetch_repo_file_text` 的 contents 回退要传**未转义** path，传已 quote 的会二次编码）
  - `SKIP_FILE_PATTERNS` 补 `white|black|cidr|ip-list|allowlist|bypass`——
    否则 `whitelist-all.txt`、`cidrwhitelist.txt` 会被当节点文件抓下来
- **验证窍门**：
  ```bash
  python -c "import collect_nodes as c; print(c.pick_candidate_files('ts-sf/fly', None))"
  python -c "import collect_nodes as c; print(c.sniff_ext(open('clash').read()))"
  ```
- **不打算修的部分**：订阅藏在两层以上目录（`Mihomo内核系/OpenClash/xxx.yaml`）的仓库，
  递归扫描要烧大量 GitHub 配额（匿名 60/h），交给 README 链接通道解决；README 也没链接的直接放弃

## 9g. 镜像探活「可用 1 个」但采集仍奇慢

- **症状**：`镜像探活：可用 1/6` 之后，每个下载失败的文件都要等几十秒
- **根因**：`get_mirror_prefixes()` 返回「活的 + 死的」，死镜像排在后面照样被逐个尝试，
  5 个死镜像 × 20s 超时 ≈ 100s/文件
- **修复**：探活过就**只返回活的**（全死则返回空，退回 raw 直连 + jsDelivr）；
  未探活过才返回全量候选池
- **配套**：
  - `_repo_path_from_url()` 归一化链接时必须用 `_base_mirrors()`（全量候选），
    用可用清单会让失效镜像的链接认不出来 → 同一文件重复下载
  - raw 直连也纳入探活（`raw_alive()`），已知不通时排到最后，省掉每文件一次 TLS 失败
  - 公共镜像存活率随出口网络剧烈变化（同批域名实测 1/11 ~ 7/11），
    所以 `DEFAULT_MIRROR_PREFIXES` 是**候选池**而非可信清单

## 9h. 大文件回退链整体失效（jsDelivr 通道写死单域名）

- **症状**：>2MB 文件几乎全部下载失败或被截断
- **根因**：`fetch_repo_file_text()` 的 CDN 主通道写死 `cdn.jsdelivr.net`，
  该域名在部分网络被 DNS/SNI 阻断，而同一套内容的边缘节点仍然可用
- **实测**（2026-10-24 本机）：`cdn.jsdelivr.net` SSL EOF 失败，
  `fastly.` / `gcore.` / `testingcf.` 三个节点均 200
- **修复**：`JSDELIVR_HOSTS` 四节点全部探活，`get_cdn_hosts()` 只返回可用的；
  下载按「节点 × (main, master)」分组尝试，避免在死节点上把两个分支都等一遍
- **注意**：jsDelivr 有缓存，刚 push 的文件可能取到旧快照；
  下载全失败时用 `list_repo_files(force_api=True)` 重新核对文件名

## 10. 验证节点时被节点「劫持重定向」，访问了陌生第三方域名

- **症状**：运行采集/验证时，宿主系统弹出「是否允许访问 http://某陌生域名」的确认框；
  但在订阅产物、节点清单、仓库 README、脚本代码里**全都搜不到这个域名**
- **根因**：`test_nodes.py` 的 `http_via_proxy()` 用默认 `build_opener()`，
  它会**自动跟随 302/301**。验证时是拿节点的本地代理端口去请求
  `http://www.gstatic.com/generate_204`（明文 HTTP），
  节点若把这个请求重定向到任意站点，urllib 就替它访问了那个站点
- **为什么产物里查不到**：被访问的是**重定向目标**，不是节点本身。
  该域名永远不会出现在 `nodes_meta.json` / 节点池里——这是最容易让人误判为
  「不是我访问的」的陷阱
- **危害**：① 节点可把探测流量导流到任意站点（广告/统计/钓鱼），
  等于我们把本机 IP 暴露给第三方；② 明文 HTTP 跳转必然触发宿主的网络拦截弹窗，
  打断自动化流程
- **修复**：`_NoRedirect` 禁止跟随，3xx 直接判为不可用；判定从 `200<=code<400`
  收紧为 `200<=code<300`（`generate_204` 正常应返回 204，出现重定向本身即不可信）
- **验证手法**：本地起一个返回 302 的 server，确认 opener 抛 `HTTPError 302`
  且目标 server 只收到 1 次请求
- **排查这类「不明访问」的固定路径**（本次实战总结）：
  1. `~/.workbuddy/audit-log/<date>.jsonl` 搜域名 → 得到 `eventType: network.ask-matched/approved` 与 `toolCallId`
  2. `~/.workbuddy/logs/sandbox/<date>/*.log` 搜域名 → 得到 `decide_network`（host/port/scheme/reason）
     与 `拦截 HTTP: host:port`
  3. 据 `scheme=http` + `port=80` 判断是**明文 HTTP**（而非 TCP 探测，后者不走 HTTP 层）
  4. 据时间点对齐当刻在跑的任务；据 `ProcessExit.decisionRecords` 判断进程身份
- **注意**：`helpers`/日志会同时记录你自己排查命令里的关键词，统计命中时要排除这类自污染

## 11. 探测地址用 `www.gstatic.com` 导致「不出境也能通过」

- **症状**：验证出来的"可用节点"实际连不上境外网站；也可能表现为可用率虚高，
  但用户拿去用时大量节点打不开网页
- **根因**：默认探测地址曾是 `http://www.gstatic.com/generate_204`，而
  `www.gstatic.com` 解析到 `120.253.253.34`（国内 Google 缓存节点），
  **本机直连就返回 204 / 111ms** —— 这个地址根本没有区分度：
  - 国内中转节点：解析到国内缓存，直连即通 → 误判为"能翻墙"
  - 配了分流域名规则的节点：同样命中缓存 → 误判
  - 只支持 HTTP 转发、TLS 一塌糊涂的劣质节点：明文 204 通过 → 误判
- **对照实测**（同一批 6 个可用节点 × 4 种地址组合，均禁止跟随重定向）：

  | 地址 | 通过数 | 说明 |
  |---|---|---|
  | `http://www.gstatic.com/...` | 6/6 | 无区分度 |
  | `https://www.gstatic.com/...` | 6/6 | 仍无区分度（国内缓存同样支持 TLS）|
  | `http://gstatic.com/...` | 6/6 | 有区分度但仍走明文 |
  | `https://gstatic.com/...`（裸域 HTTPS）| **4/6** | 正确 |

  被淘汰的两个节点，`www+http` 都是 204，但 HTTPS 表现分别是「连接被重置」和
  「TLS 握手超时」——现代网页全走 HTTPS，这两个节点实际不可用，属于**假可用**
- **修复**：默认改为 `https://gstatic.com/generate_204`。三要素缺一不可：
  **裸域**（`gstatic.com` 只解析到海外 `142.250.196.195`，本机直连 10s 超时）+
  **HTTPS** + **走代理**
- **配套调整**：裸域要真出境，实测耗时 0.9～16.7s，原来的 `--test-timeout 8s`
  会误杀大量真实可用节点 → 默认提到 12s；并发 8 → 12 抵消变慢（总时长基本不变）
- **注意**：换探测地址时不要用 `www.` 前缀的 Google 域名，也不要用国内可达的
  `connectivitycheck.*` 系列（同样有国内节点）。判断标准很简单：
  **本机直连它必须失败**，否则测不出出境能力
- **顺带**：裸域 HTTPS 不会返回 3xx（实测 4/6 直接 204），所以 `_NoRedirect`
  不会误杀；但它仍需保留，因为节点可以把 HTTPS 请求 302 到 `http://` 站点

## 12. github.com 被重置，但 api.github.com 可直连

- **症状**：`git push` 报 `Failed to connect to github.com:443` / `Recv failure: Connection was reset`；
  但 `curl https://api.github.com/rate_limit` 返回 200，`codeload.github.com` 也能下载。
  采集靠 API + 镜像还能跑，推送完全不通
- **根因**：网络层对 `github.com` 这个域名（SNI）做了阻断，同一批 GitHub 域名里
  `api.` / `codeload.` 没被拦。换 IP、加重试都没用，因为不是 DNS 也不是限流
- **修复**：`scripts/uplink.py` —— 用**已实测可用的节点**起一个本地代理内核，让 GitHub 流量走它：
  - 候选顺序：`pool/pool_<core>.json`（ok_count 高、延迟低优先）→ 近 3 天
    `tested/<core>/available_<core>_list.txt` → 近 3 天 `v2ray_sub.txt`
  - 节点 × 内核（mihomo → singbox → xray → v2ray）逐条试，TCP 预筛掉不可达的，省起核开销
  - 探测地址 `https://github.com/`（**只有 2xx 才算通**；`api.github.com` 通了不代表能 push，
    两个地址要分开判）
  - 全失败才直连；直连也不通就等 `--uplink-wait`（默认 600s）重试
  - **代理必须在节点验证前停掉**：验证要独占端口，而且要测的是节点本身
- **推送侧**：`publish_free_nodes.py --proxy auto` 复用它，且「推不通就换节点、换内核，
  直到连通」（`--uplink-rounds`），全失败才回退直连重试
- **坑**：`urllib` 的默认 opener 在首次使用后缓存代理设置，光改环境变量可能不生效 ——
  脚本同时 `set_proxy_env()` + `install_opener()`，两条路都覆盖

## 13. README-only 模式的取舍

- **现象**：目录扫描（按文件名猜 `sub/node/clash` 等）在大量仓库上白耗配额：
  README 没有订阅链接的仓库里，根目录那堆 `*.txt` 多数是分流表/日志/白名单
- **决定**：`--readme-only` 只跟随 README 声明的订阅链接，README 无链接的仓库直接跳过
- **代价**：来源数量变少（很多仓库的真订阅文件就在根目录、但 README 没写），
  节点数可能不达 `--target-nodes`；自检的「仓库效率」会单独统计
  `README 无订阅链接跳过` 的数量（kind=`nolink`），且**不计入产出率分母**
- **何时恢复目录扫描**：节点数长期不足、或自检报「README 无订阅链接」占比 >60% 且
  池内节点在萎缩时，去掉 `--readme-only` 再跑

## 14. 每个内核可用数只有个位数（固定取样不够用）

- **现象**：`tested/summary.md` 里四个内核经常只有 3~8 个可用节点，池内也不涨
- **根因**：验证阶段原来固定按 `--limit`（默认 200）取样，测完就收工。免费节点单节点
  可用率本来就低（裸域 HTTPS 探测下常见 3%~10%），200 个样本期望就只有 6~20 个可用；
  碰上当天源质量差就直接跌到个位数。**候选池里还有大量没测过的节点，白白浪费**
- **改法**：`test_nodes.py` 加自适应扩量（`--min-available`，默认 10）
  - 取样顺序改为「先按协议轮流交错排出**全量**测试顺序」，初始取前 `--limit` 条
  - 某内核可用数 < `--min-available` 时，顺着同一顺序继续追加下一轮（每轮 `--limit` 条），
    不重复、不跳档，协议多样性也保持
  - 停止条件：达标 / 候选耗尽 / 触到 `--limit-cap`（默认 `limit*5`）/ 时间预算
    `--escalate-budget`（默认 1800s/内核）
  - `summary.md` / `summary.json` 增加扩量轮次、`cand`、`exhausted`，便于判断
    「是没测完」还是「候选全测完仍不足」
- **注意**：`exhausted=true` 且可用数仍 <10 时，**不要再加大测试量**（已经测完了），
  问题在源池质量，要扩大采集来源；健康检查对该情形降级为 info，只对「还没测完就停了」报 warn
- **不要**为了让数字好看放宽探测地址（见第 11 条）
- **回归测试注意**：单内核小样本跑 `test_nodes.py` 会把该内核的实测结果**覆盖**写进
  当天的 `seed_repos.json`（仓库质量分被拉偏），回归时请加 `--no-pool --seed-file <临时路径>`，
  或跑完 `git checkout -- free-nodes/seed_repos.json` 还原

## 15. 产物文件膨胀：池 3 件套 + 可用清单 4 件套（大半是冗余）

- **现象**：每内核产出 `pool_<core>.txt` + `pool_<core>_list.txt` + `pool_<core>.json` 三个池文件；
  验证后又产出 `available_<core>.txt` + `_list.txt` + `_clash.yaml` + `_singbox.json` 四个可用文件。
  用户直接问「这些各自什么用途？后两个应该没必要吧」
- **根因**：历史演进时每加一个消费方便新增一份派生文件，没人回收：
  - `_list.txt` = base64 订阅解码后的等价值，**纯冗余**
  - `available_<core>_clash.yaml` / `_singbox.json` = 把某内核的可用清单再转成别的内核格式。
    这在能力矩阵上**根本不成立**：xray 支持 REALITY / VLESS flow，转成 clash 配置要么丢字段
    要么报错；反过来 clash 的 ssr/hysteria2/tuic 也转不进 v2ray。转出来的文件是"看起来能用"的陷阱
  - `pool_<core>.json` 与池文件里的节点列表**存了两份同一数据**，改一份另一份就脏
- **改法**（单文件制 + 扁平布局）：
  - 采集：`nodes_uris.txt`（全量明文主清单）派生 4 个订阅文件
    `v2ray_sub.txt` / `xray_sub.txt` / `clash_sub.yaml` / `singbox_sub.json`，一内核一文件，
    只写该客户端能直接导入的格式
  - 验证：`available_v2ray.txt` / `available_xray.txt` / `available_clash.yaml` / `available_singbox.json`
  - 池：4 个池文件（格式同上）+ **1 份共享** `pool_state.json`（只有元数据，不存节点列表副本）
  - 全部平铺在同一个根目录，**不再按日期建子目录**（过期节点没有意义，留历史目录只会误导）
  - md 日志（`report.md` / `summary.md` / `health_check.md` / `known_issue.md` / `changelog.md` /
    `collection_log.md` / `review_log.md`）统一**时间倒序**累积，同一天重跑替换当天小节，
    超出 30 小节从尾部丢弃（`layout.upsert_section`）
- **命名归一**：对外只用 `v2ray` / `xray` / `clash` / `singbox`；`mihomo`/`meta` → `clash`，
  `v2fly` → `v2ray`，`sing-box`/`sb` → `singbox`（`layout.canon()`）。否则会出现
  `pool_mihomo.txt` 和 `pool_clash.yaml` 两份内容一样、名字不同的池文件

## 16. 内核升级后「所有节点全死」——其实是配置模板过期

同一个症状（某内核 0 可用 / 全样本"未被接受"）背后有两个独立的版本坑，都踩过：

- **Xray 26.x 移除 `tlsSettings.allowInsecure`**
  - 现象：`xray -test -config` 返回码 23，报
    `The feature "allowInsecure" has been removed and migrated to "pinnedPeerCertSha256"(pcs) and "verifyPeerCertByName"(vcn)`
  - 后果：所有带 TLS 的样本配置校验失败 → 看起来"节点全死了"，实际是模板过期
  - 改法：`detect_core_features()` 启动时用带 `allowInsecure` 的样本跑一次校验，被拒就
    后续配置不再写该字段（日志打印「该版本已移除 allowInsecure，TLS 配置改为严格校验证书」）
- **v2fly 5.x 改了配置校验命令**
  - 现象：`v2ray -test -config` 报 `flag provided but not defined: -test`，返回非 0
  - 后果：每个样本都被判"未被接受"，能力指纹全 0
  - 改法：`CHECK_CMDS` 候选链（`v2ray test -c` / `xray -test -config` / `mihomo -t -f` /
    `sing-box check -c`），`check_config()` 逐个试、成功即缓存该内核的命令
- **REALITY `publicKey` 必须是合法 32 字节 base64url**（43 字符），随便填 `aGVsbG8` 会让
  clash/singbox 报 `initialize outbound[0]: invalid public_key`——能力指纹会误判成"不支持 reality"
- **防复发**：`check_kernels.py` 每次比对「本地版本 vs GitHub 最新 release」+「能力指纹
  accepted 集合 vs 基线」，变了就往 `changelog.md` / `known_issue.md` 记一条，
  提醒同步 `layout.CAPS` 与转换逻辑

## 17. 迁移脚本把自己的新文件删了（通配符与新命名撞车）

- **现象**：`migrate_layout.py` 日志明明打印 `[pool] v2ray: 5 条 → pool_v2ray.txt`，
  跑完 `ls pool/` 却只剩 `pool_clash.yaml` + `pool_state.json`
- **根因**：清理旧文件的通配是 `pool_*.json` + `pool_*.txt`，而**新**池文件名恰好是
  `pool_v2ray.txt` / `pool_xray.txt` / `pool_singbox.json`——先写后删，自己把成果删了。
  `pool_clash.yaml` 因为扩展名不在通配里才幸存
- **改法**：清理前先建 `keep = {pool_state.json, *POOL_FILE.values()}` 白名单，命中的跳过；
  另外显式清理旧内核别名文件（`pool_mihomo.txt` / `pool_mihomo_list.txt`）
- **教训**：**"旧命名清理"和"新命名写入"共用同一目录时，必须用白名单而不是黑名单通配**。
  这类 bug 不会报错，只会安静地丢文件——迁移脚本跑完必须 `ls` 复核实际落盘，
  不能只看自己的日志（日志是"我以为我写了"）

## 18. 自检「自己算错」的三个坑（0 条节点 / 多 1 个 / 404）

扁平化改造后第一次跑自检，报出 1 critical + 2 warn，其中两项是自检自身的 bug：

- **critical「本次采集到 0 条节点」，实际有 6632 条**
  - 根因：`read_sub_stats()` 无脑 `base64.b64decode()`——它原本只处理客户端订阅。
    扁平化后传进去的是**明文** `nodes_uris.txt`，解码出来是乱码、按 `://` 过滤后 0 行
  - 改法：`_lines_of_sub()` 先看明文里有没有 `://`，没有再走 base64 解码。
    同一函数现在同时吃「明文主清单」和「base64 订阅」
- **warn「singbox 文件条数 53 ≠ 汇总可用数 52」**
  - 根因：`available_singbox.json` 的 `outbounds` 里除了 52 个节点，还有一个内置
    `{"type":"direct","tag":"direct"}`，被当成节点计入
  - 改法：`read_core_file_count()` 统计 sing-box 时排除
    `direct` / `block` / `dns` / `selector` / `urltest` / `tor` 这类内置出站
- **v2ray 版本查询 404**
  - 根因：`check_kernels.REPOS` 里写的是 `v2fly/v2fly-core`，这个仓库调
    `/releases/latest` 返回 404。v2fly 的发版仓库是 **`v2fly/v2ray-core`**（tag `v5.53.0`）
  - 改法：改仓库名；`parse_version()` 本来就会剥掉 tag 的 `v` 前缀，比较逻辑不用动
- **教训**：自检工具本身也会被布局变更打穿，而且**症状看起来像"采集挂了"**。
  遇到「自检报 0 条但产物文件明显有内容」，先怀疑统计函数读错格式，别急着重跑采集

## 19. 仓库质量分倒挂：全死的仓库反而拿 30 分

用户问「仓库地址的池维护规则」时翻 `seed_repos.json`，发现评分排序明显不合理：

| 仓库 | 可用率 | 均延迟 | 旧质量分 |
|---|---|---|---|
| `MatinGhanbari/v2ray-configs` | **0.0%**（164 测全死） | 无 | **30.0** |
| `Firmfox/Proxify` 等 5 个 | 0.0% | 无 | **30.0** |
| `0xRadikal/Free-v2ray-Configs` | **11.4%**（48/420 可用） | 1499ms | **8.0** |
| `snakem982/proxypool` | 61.9% | 1586ms | 43.3 |

一个节点都没通过的仓库，分数比真有 11% 可用率的仓库高 4 倍。

**两个叠加的根因**（`quality_score()`）：

1. **缺数据被当成满分**：`lat = 100.0 if not avg_latency else ...`
   —— `avg_latency` 为 `None` 是因为「没有任何节点通过 → 没有延迟样本」，
   这是**最差**的情况，却被赋予延迟项满分 30 分。应该记 0
2. **归零点太苛刻**：原文 `100 - latency/15` 意味着 1500ms 就归零。
   免费节点实测延迟普遍 1500~7000ms（实测库里 6 个有延迟的仓库有 4 个 ≥1500ms），
   延迟项对绝大多数仓库**恒为 0**，这 30 分权重等于废掉，可用率就成了唯一变量

**改法**：可用率 ≤0 或延迟缺失时直接 `return rate*70`（延迟项 0）；归零点放到 5000ms
（`100 - latency/50`）。回填后：0% → 0.0，11.4%@1499ms → 29.0，61.9%@1586ms → 63.8，
排序恢复正常。

**为什么没影响采集**：`repo_sort_key()` 用的是 `avail_rate` 而不是 `quality`
（原注释就写了「总分含延迟权重，会把握手快但几乎全死的仓库抬到前面」）。
所以这个 Bug 只污染 `report.md` 的排行和 `seed_repos.json` 的展示，采集优先级一直是安全的。
**但反过来提醒**：谁要是哪天把排序键改成 `quality`，就会立刻踩上这个坑。

**教训**：打分公式里凡是出现「默认值 / 缺省值」，都要问一句
「这个默认值代表最好还是最差？」——`not x` 这种写法在 `x` 为 `0` 或 `None` 时
会走进同一个分支，而这两个值的语义常常相反。

## 20. md 日志「同一天重跑替换」——对事件日志是错的

`upsert_section()` 原本按**日期前缀**删除旧小节（`t[0].startswith(f"## {date}")`），
这是为日报类文件（`report.md` / `summary.md` / `health_check.md`）设计的：
「当天重跑就该替换当天那份结论」。

但 `changelog.md` / `known_issue.md` 是**事件日志**——一天可以有好几条互不相干的记录。
本次往 changelog 补写「修复仓库质量分倒挂」时，把当天先写入的
「布局重构与内核检查」整节（58 行、6 个子节）**整段抹掉**了，只能用
`git checkout HEAD -- free-nodes/changelog.md` 恢复。

**改法**：`upsert_section(..., match_heading=True)` 只替换「同一天 + 同一标题」的小节；
`append_changelog()` / `append_issue()` 固定传 True，日报类保持默认 False。

**连带发现**：`health_check.py` 和 `check_kernels.py` 用 `now.strftime("%H:%M")` 当标题。
对按日期去重的日报无害（当天最后一个小节会替换前一个），但配合 `match_heading=True`
就变成「每跑一次新增一节」，一次排查跑三遍就堆三节。已全部改成固定标题
（`自检发现` / `自检摘要` / `内核检查与升级` / `内核检查发现`）。

**验证方法**：同一个命令连跑两次，`grep "^## " 文件` 的小节数必须不变。

**教训**：凡是「upsert（有则改、无则加）」逻辑，**去重键必须和业务语义一致**。
日报的去重键是「日期」，事件日志的去重键是「日期 + 事件标题」——用错键不会报错，
只会在某天悄悄吞掉数据，而且吞掉的往往是当天最有价值的那条。

## 21. README 按内核 / 按日期筛选的边界

用户要求「README 里一般会给出不同代理的订阅链接，直接按内核收集；有的还会分日期提供，就只取当天」。
实现见 `extract_readme_links()` / `classify_readme_link()`，几个必须守住的边界：

**内核识别（`KERNEL_LINK_HINTS`）**
- 判定顺序：文件名 → 目录名 → 链接文字 → 域名。最贴近内容的优先，
  因为 `.../clash/v2ray_sub.txt` 这种混合路径要以文件名为准
- `singbox` 必须排在 `clash` 之前判：`sing-box-clash` 这类命名会被 clash 的宽泛规则抢走
- 认不出就记 `None`（通用订阅），**不要瞎猜**——猜错会让节点被归到不支持它的内核
- 内核标记的作用是**豁免 `layout.CAPS` 预筛**，不是「只准进这个内核」。
  作者声明「这是 clash 订阅」，那这些节点一定能进 clash 文件，不该被 CAPS 判死；
  但它们同样可能被 v2ray/xray 支持，所以照常参与那些内核的分流，不能独占

**日期筛选**
- 两种写法都要认：① 链接自带（`.../2026-10-25/all.txt`、`Nodes-20261025.txt`）；
  ② 日期小标题给上下文（`### 2026-10-25` 下面列的链接自己没日期）
- 上下文只回溯 4000 字符且取「最近的带日期标题」：README 里 `## 2026-10-24 … ## 2026-10-25`
  两节时，10-25 节下的链接会正确归到 10-25，不会继承上面的 10-24
- **只认 4 位年份的完整日期**。`1025` / `10-25` 这类缩写一律不认——免费节点仓库里
  `1025` 出现在端口、UUID 片段、随机文件名里的概率太高，误杀成本远大于收益
- **整份 README 一个日期都没提 → 全部保留**。否则所有非日更仓库（占多数）会被一刀砍死
- 严格当天（`tolerance=0`）会让「凌晨跑、仓库当天还没更新」的日更仓库全军覆没。
  这属于运行时策略而不是代码 bug：用 `--readme-date-tolerance 1` 放宽，**不要改判定逻辑**

**日志必须区分三种 0 产出**（`phase_log` 的 kind）
- `-3` README 未声明订阅链接（没链接）
- `-4` README 有链接但日期不是当天（有链接，被策略跳过）
- `-1` / `0` 链接下载失败 / 下载了但解析不到节点

这里有个容易踩的空值陷阱：`if links and ...` 在 `links == 0` 时会直接落到
「未声明订阅链接」分支——而 `links == 0` 恰恰可能是「日期全被筛掉」造成的。
所以判断顺序必须**先查 `lstats["date_skipped"]`，再查 `links`**，否则日志会把
「按策略跳过」误报成「仓库没写链接」，进而误导下次去调采集逻辑。

**顺带补掉的老缺口：sing-box 来源不反解 URI**

`record_uri()` 里对 `kind=="singbox"` 一直返回空串（旧注释「sing-box 来源暂不反解」）。
在 README 按内核识别之前，这个缺口影响有限；识别之后 `kernel=singbox` 的链接变多，
后果就明显了：

- sing-box JSON 订阅里的节点**进不了 `nodes_uris.txt` 主清单**
- 主清单是 `test_nodes.py` 的取样来源 → 这些节点**根本不参与四内核可用性验证**
- 于是它们未经测试就写进 `available_singbox.json`，也进不了跨天池

补 `singbox_to_uri()` 覆盖 ss / trojan / vless / vmess / hysteria2 / tuic 六种，
其余类型返回 None。验证方式：
1. **往返一致性**：sing-box → URI → `uri_to_singbox()`，server/port 必须一致（6/6 通过）
2. **内核原生校验**：反解出的 URI 交给四个内核各自的配置校验命令，
   vless(reality/ws) 与 vmess 四内核全接受；hysteria2 只有 clash/singbox 能构造配置
   （v2ray/xray 的 `build_config` 返回 None，符合能力边界）
3. **端到端**：解析含 `{"type":"direct"}` 的 sing-box JSON → `write_outputs` →
   `nodes_uris.txt` 里有该节点，且四个 sub 文件都有它

注意 sing-box 里的 `direct`/`block`/`dns` 不是节点，解析阶段已经排除（同第 18 条第二个坑）。

**已知误判风险**（可接受，未修）
- URL 路径里出现 `2026xxxx` 形式的构建号会被当日期。若某仓库因此被整仓跳过，
  日志里会显示 `-4` 并带上「见到的日期」，能一眼看出来
- README 里若用 `10/25` 这种无年份写法，不会被识别为日期，链接按通用订阅保留（宁多不漏）

## 22. 传输层「静默退化」：不认识的 type 一律当 tcp（最大的一类假阴性）

**现象**：`type=xhttp / httpupgrade / kcp / quic / http / h2` 的节点，在对应内核上
全部「测不过」，可用率看起来正常，但用户反馈这些节点在客户端里其实是能用的。

**根因**：两个转换器都用了白名单 + 兜底：

```python
stream = {"network": net if net in ("tcp", "ws", "grpc", "http", "h2") else "tcp"}
```

vmess 的 `net`、`_ws_opts()` 只处理 `ws` / `grpc`，其余全部落回 `tcp`。
配置本身是「合法」的 —— 内核校验通过、进程能起、代理端口能监听，
所以它会一路走到「请求失败」，最后被记成**节点不可达**。
参数丢了 ≠ 节点死了，这是判定口径被污染最严重的一处。

**修复**：

1. 新增 `layout.canon_net()` 统一网络名（`h2`→`http`、`splithttp`→`xhttp`、`none`→`tcp`）。
2. 每个内核的传输能力写进 `layout.CAPS[core]["nets"]`，逐条来自内核实测：
   - v2ray 5.53：tcp/kcp/ws/http/quic/grpc（无 httpupgrade/xhttp）
   - xray 26.10：tcp/kcp/ws/grpc/httpupgrade/xhttp（HTTP、QUIC 传输已移除）
   - clash 1.19：tcp/ws/grpc/http/h2/xhttp
   - singbox 1.14：tcp/ws/grpc/http/httpupgrade/quic（无 xhttp）
3. 转换器改成**要么完整映射、要么返回 None**，禁止兜底成 tcp。
4. `protocol_check.py` 增加「参数保真」断言：生成出来的配置里 network/transport
   必须与 URI 声明一致，退化会直接报错。

**回归**：`protocol_check.py` 样本矩阵 29 组 × 4 内核全部一致；其中 `type=h2` 在
xray 上判为「不支持」（内核已移除该传输），而不是生成一份会失败的 tcp 配置。

## 23. Trojan 链接不写 security=tls，被当成明文 trojan

**现象**：形如 `trojan://pwd@host:443?sni=a.com#tag` 的节点（不带 `security=tls`）
在四个内核上都失败；带 `security=tls` 的同样节点却能用。

**根因**：`_stream_settings()` 只在 `security in ("tls","reality")` 时才补 TLS，
Trojan 协议本体必须跑在 TLS 上，链接里省略这个参数是常见写法。

**修复**：转换器里对 trojan 强制补 TLS（clash `tls: true`；v2ray/xray
`security: tls`；sing-box `tls.enabled: true`）。Xray 26 更进一步：
`trojan without TLS is prohibited unless the server address is a private IP`。

## 24. `tuic://uuid:password@host` 的口令被 URL 解析吃掉

**现象**：tuic 节点全部「配置生成失败」（旧日志里是「配置生成失败」直接跳过）。

**根因**：`urllib.parse.urlsplit("tuic://uuid:pwd@h:443")` 会把 `uuid` 放进 `.username`、
`pwd` 放进 `.password`。代码只取 `.username`，于是 `partition(":")` 拿不到分隔符，
`uuid` 有值、`password` 为空 → 转换器返回 None。

**修复**：三处转换器统一改成「有 `.password` 就拼回 `user:pass`」。

## 25. 「测不过」被一律记成不可用，配置错误和节点失效混在一起

**现象**：`summary.md` 只有一个「可用率」；某次内核升级后可用率骤降，无法判断是
节点变差了我们配错了。

**根因**：`test_one()` 把所有失败压成一句「请求失败」，内核 stderr 直接丢进 DEVNULL。

**修复**：

1. 失败后先跑内核 `check` 复核 —— 配置被拒记 `config`，不计入不可达。
2. 抓内核日志 + 客户端异常文本做归类（`tls / auth / refused / reset / timeout / config`）。
3. 网络类失败复测 1 次（`--retry`），两次都失败才定案。
4. `summary.md` 增加「不支持 / 配置错误 / 不可达」三列 + 「失败原因分布」表。

判定口径写进 `Docs/protocol.md` 第 4 节，包含每条原因的原文证据。
成片出现 `config` = 转换器有 Bug；成片 `unsupported` = 能力矩阵需要对齐内核；
只有 `tls / auth / refused / reset / timeout` 才是节点侧的证据。

## 26. v2ray 的 hysteria2 被误标为不支持（用户质疑后核实）

**现象**：protocol.md / SKILL.md / CAPS 都写「v2ray 不支持 hysteria2」，hysteria2
节点从不进 `v2ray_sub.txt`、测试阶段直接跳过。

**核实过程（2026-10-25）**：

1. 二进制检索：`v2ray.exe` 含 66 处 hysteria 字样（**此处对 xray 的结论是错的**，
>   当时用 `xray.exe | grep` 扫的是进程 stdout 而非二进制文件，漏检；xray 26.10.21
>   实际含 678 处 hysteria 字样，见第 27 条）
2. 配置校验：`protocol: "hysteria2"` 对 v2ray 5.53 通过且能启动；对 xray 26.10 被拒
3. 官方文档：v2fly 文档仓库 `docs/v5/config/proxy/hy2.md` + `stream/hy2.md` 白纸黑字
4. **端到端**：v2ray（hysteria2 代理层 + hysteria2 传输层 + `hy2Settings.password`）
   → sing-box hysteria2 服务端，HTTP 200 全通

**根因**：v2fly 的 hysteria2 装填方式特殊——代理层 `settings.servers` 只有
`address/port` 没有密码，密码在传输层 `hy2Settings.password`；且 v2fly 对未知
字段宽松（静默忽略不报错），早期只跑 config check 根本看不出问题，就当作不支持
写进了文档。另一个干扰源：v2rayN 等客户端宣传「支持 Hysteria2」指的是捆绑了
独立的 hysteria 官方内核，容易被误读成内核本体支持。

**修复**：

1. `layout.CAPS`：v2ray protocols 加 `hysteria2`
2. `test_nodes.uri_to_v2ray_outbound()`：hysteria2 分支按官方两层结构装填；
   带 `obfs` / `mport` 的节点判不支持（v2fly 静默忽略这些字段，违反「不静默降级」）
3. `protocol_check.py`：hysteria2 用例 v2ray 由 SKIP 改 OK；obfs / mport 保持 SKIP
4. 文档勘误（protocol.md §3.1 / §3.6 / §5）

**教训**：「config check 通过」≠「支持」≠「装填正确」。v2fly 不校验未知字段，
能力判定必须用端到端实测兜底；每个内核的协议支持清单应以其官方文档 + 实测为准，
不能凭社区直觉。（本条「Xray 系全都不支持 hysteria」的判断同样有误，已由第 27 条修正。）

---

## 27. Xray 的 hysteria2 也被误标为不支持（用户提示 v26.1.23 后核实）

**现象**：紧接第 26 条之后，protocol.md / SKILL.md / CAPS 仍写「xray 不支持
hysteria2」，hysteria2 节点从不进 `xray_sub.txt`、xray 测试阶段直接跳过。

**核实过程（2026-10-25，用户提供「Xray v26.1.23 引入 Hysteria2」线索后）**：

1. 二进制检索（**这次 grep 的是二进制文件本身**）：`xray.exe` 含 **678 处 hysteria**
   字样 + `HysteriaClientConfig` / `HysteriaServerConfig` / `HysteriaInboundValidator` /
   `salamander`(124) / `udphop`(66) / `obfs`——铁证
2. 官方源码（api.github.com 拉 `XTLS/Xray-core`）：`infra/conf/hysteria.go` 定义
   `HysteriaClientConfig`（version/address/port 平铺）；`proxy/hysteria/client.go`
   校验 `config.Server != nil`；`transport/internet/hysteria/dialer.go` 用
   `hysteriaSettings.auth` 发 `Hysteria-Auth` 头
3. 配置校验：`protocol: "hysteria"` + `settings.version:2` + `settings.address/port`
   （平铺）+ `streamSettings.network:"hysteria"` + `hysteriaSettings.version:2`
   → `xray run -test` 全过
4. 端到端：xray 客户端能拨号并完成到 xray hysteria2 服务端的 TLS 握手（日志见下）

**根因（双重误判）**：① 早先用 `xray.exe | grep hysteria` 扫的是**进程 stdout**
而非二进制文件，且当时以为没输出就是没有；② 不知道 Xray 把 Hysteria2 实现为
`protocol: "hysteria"` + `version: 2`（**协议名里没有 "2"**），按 `hysteria2` 去写
配置自然报 `unknown transport protocol: hysteria2` / `unknown config id`。

**修复**：

1. `layout.CAPS`：xray protocols 加 `hysteria2`
2. `test_nodes.uri_to_v2ray_outbound()`：新增 xray hysteria2 分支——
   `protocol:"hysteria"`、`settings:{version:2,address,port}`（平铺，**不是**
   `servers[]`/`server`，那两种会在拨号时 nil 指针 panic）、
   `streamSettings:{network:"hysteria", hysteriaSettings:{version:2,auth,up,down,
   [udphop]}, security:"tls", tlsSettings:{serverName,[verifyPeerCertByName]},
   [finalmask.udp=salamander]}`；insecure 节点用 `verifyPeerCertByName`（Xray 26
   已移除 `tlsSettings.allowInsecure`）
3. `protocol_check.py`：hysteria2 用例 xray 由 SKIP 改 OK
4. 文档勘误（protocol.md §3.1 / §3.6 / §5；本条修正第 26 条里关于 xray 的错误结论）

**遗留 / 边界**：

- 本机回环 E2E（xray 客户端 ↔ xray 服务端）卡在**服务端** TLS 报
  `CRYPTO_ERROR 0x170: tls: unrecognized name`——Go 服务端按 **DNS 名**匹配证书，
  测试证书 SAN 是 `IP:127.0.0.1,DNS:localhost`，客户端 SNI 无论填 `127.0.0.1` 还是
  `localhost` 服务端都不认（疑似 xray hysteria 服务端 SNI 选证书的怪癖）。这是
  **回环测试服务端**的问题，客户端配置本身正确（能拨号、能发起 TLS 握手）；对真实
  节点（证书匹配域名 + 正确 SNI）预期可用，但**尚未拿真实 hysteria2 节点端到端验证**
- 因此 xray 的 hysteria2 测试结论需与 v2ray/clash/singbox 交叉印证：若只有 xray
  失败而其他内核可用，优先怀疑 xray 侧配置/兼容，别急着判节点不可达

---

## 28. 输出根目录平铺 20+ 文件，找东西全靠猜（目录布局调整）

**现象**：`free-nodes/` 根目录长期平铺——4 个订阅 + 4 个可用清单 + `nodes_uris.txt` /
`nodes_meta.json` + `pool/` + 6 个报告类 md + 2 个 json + 3 个仓库状态文件 + `changelog.md`，
共 20+ 个条目混在一起。用户反馈「新建 nodes 目录存节点信息、Docs 目录存文档、src 目录存脚本」。

**处理（2026-10-25，当晚又按用户要求做了二次整合，见第 30 条）**：

1. 新布局：根目录只留 `README.md` + `CHANGELOGS.md`（changelog.md 更名）；
   `nodes/`（订阅 / available / nodes_uris / nodes_meta / pool/）；
   `Docs/`（protocol / proxy / known-issues / sources / tools-setup / report /
   summary±json / health_check±json / known_issues / collection_logs / review_logs）；
   `src/`（流水线脚本 + seed_repos / repo_quality / kernel_state）
2. `layout.py` 做**唯一事实来源**：所有脚本经 `lay.sub_path/avail_path/pool_path/
   uris_path/meta_path/report_path/summary_path/health_path/issue_path/seed_file_path`
   等助手取路径，改布局只改 layout.py 即全链路传播；硬编码 join 已全部清除
3. 仓库文件用 `git mv` 迁移（保历史）；`migrate_legacy_flat(root)` 提供幂等的一次性迁移

**教训**：路径常量散落在各脚本里，每加一个文件就要全局搜一遍 join。
收敛到 layout.py 的路径助手后，「调整目录结构」从改 N 个文件变成改一个文件。

---

## 29. 固定取样 200 个，晚上供给充足时白白浪费（全量测试策略）

**现象**：旧策略每内核单轮只测 `--limit`（200）个，可用数 <10 才逐级扩量。
夜里候选经常只有几百到两三千个，200 的取样既测不完也排不尽——
排序靠后的节点永远测不到，而它们的协议/仓库分布与头部并无本质差异。

**处理（2026-10-25，用户要求「未超过 3000 个就全测，超过只测 TCP 排序前 3000 个」；
注意上限最初笔误写成了 30000，当晚用户纠正为 3000）**：

1. `test_nodes.py` 新参数：`--full-below`（默认 3000）、`--max-test`（默认 3000）、
   `--no-full-test`（显式回退旧模式）
2. 取样逻辑：候选 ≤ `full_below` **全测**；超过则按既有排序
   （协议轮流交错 + 仓库质量优先 + CF 前置排最后 + TCP 延迟升序）截取前 `max_test` 个
3. 扩量循环只在 `--no-full-test` 旧模式生效；全量模式单内核上限即 `--max-test`
4. `summary.json` 新增 `policy` 字段（`full` / `limited`），health_check 按策略
   给不同措辞（全量 + 候选测完 = info「已无优化空间」，不再误报「扩量未达标」）
5. `collect_nodes.py` 透传 `--test-full-below` / `--test-max-test` / `--test-no-full-test`

**教训**：「默认参数」要跟着真实供给调整：200 是早期供给紧张时代的遗产，
全量实测成本（每节点一次内核拨号 ≈ 6s，3000 个 ≈ 5 小时）在夜间空闲窗口可接受，
供给更多时就截断到上限——所以阈值本身要做成参数，而不是写死的策略。
另外用户随口报的数（「30000」）先落文档再实现时发现了笔误——**关键数字要在文档与
代码里逐处核对**，本次 30000→3000 的纠正涉及 layout.py 常量、三个脚本默认值、
SKILL/protocol/proxy/known-issues 五处文档与定时任务 prompt。

---

## 30. 技能目录 / 脚本 / 文档三处副本互相同步，改了总漏一边（目录整合）

**现象**：第 28 条布局调整后留下「同步」尾巴：技能在 `~/.workbuddy/skills/free-nodes-collector/`
（SKILL.md + references/ + scripts/），仓库里又有一份 `free-nodes/src/`（脚本同步副本）
与 `Docs/protocol.md` / `Docs/proxy.md`（文档副本）。每次改脚本要跑 `sync_src()` 拷贝、
改文档要记着两边同步——漏一次就两边漂移（本次就发现 `health_check.py` 的修复只在
技能侧、src 副本是旧的）。用户要求：「技能目录直接移到 freenodes/Skills 下，脚本直接用
src 目录的，references 文档直接用 Docs 目录的，不再进行不同目录间文件的同步」。

**处理（2026-10-25）**：

1. 技能迁入仓库：`~/.workbuddy/skills/free-nodes-collector/` → `free-nodes/Skills/free-nodes-collector/`
   （只留 SKILL.md；references/ 下的 known-issues / sources / tools-setup 全部并入 `Docs/`，
   protocol / proxy 的重复副本删除）
2. **`src/` 成为脚本唯一事实来源**：9 个流水线脚本 + `publish_free_nodes.py`
   （从 tools/ 迁入）直接住在仓库里，改脚本即改发布物；`sync_src()` 与
   `package_skill.py`（打包分发已无意义）一并删除
3. `publish_free_nodes.py` 相应改造：workspace 默认值改为「脚本上溯三级」
   （src → free-nodes → 仓库根），`--skill-scripts` 默认即自身所在目录
4. 文件名复数规范化：`known_issue.md`→`known_issues.md`、
   `collection_log.md`→`collection_logs.md`、`review_log.md`→`review_logs.md`
   （layout.py 路径助手单一修改 + git mv，全链路自动传播）
5. `Test/.workbuddy/memory/`（项目记忆）移入 `free-nodes/.workbuddy/memory/` 并纳入
   git 跟踪推送；`.gitignore` 的 `.workbuddy/` 改为根目录锚定 `/.workbuddy/`，
   仓库根的 junction 兼容宿主记忆系统的读取路径

**教训**：「同步两份」是假需求——真需求是「一份、可版本控制、可推送」。
技能住进仓库后，git 历史即分发链，`git clone` 即安装，同步动作归零。
代价是技能不再被 WorkBuddy 技能列表自动发现，定时任务与手工运行都改用
`free-nodes/src/` 绝对路径——对「脚本本来就走绝对路径」的自动化场景没有损失。

## 31. 定时任务 90 分钟超时，全量测试没跑完（夜间窗口不够）

**现象（2026-10-25 夜）**：22:00 的定时任务在 90 分钟窗口内失败
（`[CANCELLED] Run timed out`）。时间线：采集 43 分钟（22:01→22:44）→
任务发现旧技能目录被删、自行从 `src/`+`Docs/` 重建花了几分钟 → 补跑
`test_nodes.py` 全量测试 44 分钟被砍（23:30），健康检查与提交推送都没轮到，
当晚无发布。当晚 `nodes/available_*`、`Docs/summary.*` 停留在下午的旧产物。

**根因链**：① 晚间会话与定时任务并发改同一批文件（删旧技能目录、Docs 文件
复数改名），任务 22:45 起花时间自救；② 任务按旧 prompt 补跑测试时传了
`--limit 200`，但**全量模式下该参数被忽略**，实际按默认全量策略跑
（每内核候选 ≤3000 全测），44 分钟没跑完；③ 平台对单次自动化运行有
90 分钟硬上限，采集（30~45 分钟）+ 全量测试（50~70 分钟）+ 自检发布
（~7 分钟）本来就放不进一个窗口。

**处理**：
1. 当晚由主会话补跑：`src/test_nodes.py --full-below 3000 --max-test 3000`
   （**参数名坑**：`test_nodes.py` 用 `--full-below/--max-test`，
   `collect_nodes.py` 的透传参数才带 `--test-` 前缀；传错直接 exit 2）
2. 新版 prompt（`Docs/automation-prompt.md`）：采集不带内联测试 → 独立
   `test_nodes.py` 全量步 → 自检 → 发布；并写明时间预算与降级规则
   （时间紧就 `--max-test 1500` 减半，优先保证发布成功，别为多测而超时）
3. `~/.workbuddy/skills/free-nodes-collector/` 改为 junction 兼容层
   （scripts→src、references→Docs），旧 prompt 的路径持续有效、零同步

**教训**：
- 90 分钟是硬约束： nightly 流程要按「采集 → 测试 → 自检 → 发布」分步估时，
  测试量可降级，发布不能省（超时=整晚白干）
- 大改动（删目录、批量改名）尽量避开 22:00 任务窗口；万一撞上，任务当次
  可能失败，事后补跑即可，不要为此回滚已完成的重构
- 两套参数名（collect 透传带前缀 / test_nodes 不带）是长期易错点，
  prompt 与 SKILL.md 都要写全名并标注区别

## 32. 目录重构漏改函数名，写池崩溃害三个内核白等（已修复）

- **现象**：2026-10-25 夜间全量测试，v2ray 跑满 1000 个（可用 43、耗时 776s、`available_v2ray.txt`
  已落盘）后进程直接崩：`NameError: name 'pool_dir_of' is not defined`（`pool.py:201`）。
  后果是 **xray / clash / singbox 三个内核一个都没测**，且 `pool_state.json` 也没更新
- **根因**：目录布局重构（`pool/` 迁到 `nodes/pool/`）时，只把 `load_state()` 等处的
  路径改成了 `lay.pool_dir(root)`，**漏了 `save()` 里这一处** `os.makedirs(pool_dir_of(root))`。
  该函数名在重构前就不存在（应该是笔误残留），而它只在「每个内核测完写池」的分支被调用，
  **导入期和常规冒烟都碰不到**，所以直到 v2ray 跑完 13 分钟才炸
- **影响面判断**（重要）：`available_<core>.txt` 的写入在 `save()` **之前**，
  所以 v2ray 的 43 条结果没丢；丢的是池文件与共享状态 + 后续三个内核的全部测试
- **修复**：改为 `os.makedirs(lay.pool_dir(root), exist_ok=True)`；
  用 tempdir 调 `pool.save()` 冒烟，确认能写出 `nodes/pool/pool_v2ray.txt`
- **教训**：
  1. 「路径单一事实来源 = `layout.py`」这条约定只管住**新代码**，管不住历史函数名残留——
     改完必须全局 grep 旧标识符（`grep -rn "_dir_of\|_path_of" src/`），
     **「能导入」不等于「每条分支都能跑」**
  2. 崩溃发生在 per-core 循环内部：前面内核的成果已落盘、后面的跳过。补跑时要判断
     「已落盘的可用清单」与「池/状态」是否一致——不一致就整轮重跑，别只补跑缺失的内核，
     否则 available 与 pool 会长期对不上
  3. 长任务（单内核 10 分钟级）动手前先用小样本（`--max-test` 取几十）跑通**完整写盘链路**，
     别等真跑完才在最后一步炸

## 33. 池目录被拼成 nodes/nodes/pool（静默错位，比崩溃更危险）（已修复）

- **现象**：2026-10-26 补跑四核测试，日志一路正常（v2ray 32 / xray 37 / clash 43 / singbox 46、
  `[done] 可用节点池：…/nodes/pool`），退出码 0。但实际产物：
  - `nodes/available_*` 写在**正确位置**（`nodes/` 下）
  - 池文件却写到了 **`nodes/nodes/pool/`**（多一层），而 **`nodes/pool/` 仍是昨天 13:39 的旧数据**
- **根因**：`test_nodes.py:1067` 写成
  `pool_root = dirname(args.pool_dir or lay.pool_dir(root))`。
  旧平铺布局下 `pool_dir = <root>/pool`，`dirname` 得 `<root>` → 正确；
  三分层后 `lay.pool_dir()` 返回 `<root>/nodes/pool`，`dirname` 得 `<root>/nodes`，
  `pool.save()` 内部再拼一次 `nodes` → `<root>/nodes/nodes/pool`。
  `collect_nodes.py` 还会把 `lay.pool_dir(out_dir)` 透传给 `--pool-dir`，同样踩坑
- **为什么没人报错**：`os.makedirs` 会自己建目录，写入成功、返回值正常，
  日志照样打印「池内共 N 条」——**不崩、不红、退出码 0**，只能靠交叉核对发现
- **真实影响**（三条，都比"文件放错"本身更麻烦）：
  1. `pool_state.json` 停在昨天（节点数 27/43/56/54），`uplink` 自建代理读的是旧池
  2. 本轮池是**从空池起跑**的（加载的是新位置、尚不存在），历史累积节点没继承
  3. available 与 pool 长期对不上，越跑越偏
- **发现方式**：`find free-nodes -type f -newermt "2026-10-26 08:00"` 看今天到底改了哪些文件，
  再比对 `nodes/pool/pool_state.json` 的 `updated` 与 `cores` 节点数 ——
  **看时间戳和计数，比看日志可靠**
- **修复**：
  1. `pool_root` 语义回归「根」：不传 `--pool-dir` 时直接用 `root`，
     显式传池目录时才 `dirname`（接口语义不变，`collect_nodes` 透传链自然正确）
  2. 误写目录的数据**按 key 合并**回 `nodes/pool`（不是覆盖）：
     v2ray 27→48、xray 43→66、clash 56→85、singbox 54→84，历史节点一个没丢；
     随后删除 `nodes/nodes/`
- **教训**：
  1. **路径必须由 `layout` 一次性给全，调用方不许对助手返回值再 `dirname`/拼接**——
     「助手算路径 + 调用方二次加工」就是重构地雷，本条与第 32 条同源
  2. **静默错位比崩溃危险**：第 32 条崩在明处，13 分钟就暴露；本条一路绿灯，
     直到核对时间戳才发现。长任务收工后固定抽查：产物路径 + mtime + 关键计数
  3. 补救历史数据用**合并**（`pool.merge` 按 `host:port` 去重、累加 `ok_count`），
     不要图省事直接覆盖

## 34. 分步执行时「第 1 步建的代理」活不到第 2 步（环境限制，已绕开）

- **背景**：用户要求「内核检查那一步就自建代理保证连通，采集时直接用这条通道，不要重复搭建」。
  直觉做法是把通道信息落盘（`runtime/uplink_session.json`）、内核子进程 detached 启动，
  下一步读文件探活接管。
- **现象**：登记成功、pid 也拿到了，但**下一个进程一启动就发现 pid 已死**
  （`[uplink] 上次登记的通道进程已退出，准备重建`），复用 100% 失败
- **根因**（本机执行环境）：命令跑在一个 job object 里，结束时整个 job 关闭，
  `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 会连带杀掉 detached 子进程；
  试图用 `CREATE_BREAKAWAY_FROM_JOB`(0x01000000) 脱离 job，直接被拒 `[WinError 5] 拒绝访问`
  （job 没开 breakaway 权限）。也就是说**这不是代码 bug，是环境不允许子进程活过父进程**
- **解决（绕开）**：把第 1、2 步合并到**同一进程**——`check_kernels.py` 拆出可复用的
  `run_check(...) -> (rc, uplink_mod, uplink_handle)`，`collect_nodes.py --check-kernels`
  直接调用它，把返回的通道 handle 传给采集逻辑。实测 `[uplink] 通道就绪` 只出现一次，
  采集期间不再试连节点
- **保留的能力**：跨进程「交接」仍然实现了（状态文件 + pid 存活校验 + 探活），
  环境允许时（例如普通桌面会话）能真的复用；分步执行时退化为重建（10~30 秒），不影响正确性
- **教训**：
  1. 任何「子进程要活过父进程」的设计，**先在目标环境实测存活**再动手写状态机
     （`Popen(detached)` 立刻返回 alive=True 不代表父进程退出后还活着）
  2. `CREATE_BREAKAWAY_FROM_JOB` 不是万能钥匙，job 没授权就是 WinError 5
  3. 与其和沙箱较劲，不如**把需要共享状态的两步放进同一进程**——最省事也最可靠

## 35. README 用反引号/加粗包裹的裸链接，尾随装饰符被吸进 URL 导致 404

- **现象**：采集日志里两条订阅链接名字带装饰符且一律「下载失败」：
  `ts-sf/fly` 的 `` clash` ``、`tglaoshiji/nodeshare` 的 `freenode**`。
  该仓库 README 明明声明了订阅链接，却被判成「声明的链接全部下载失败」，节点全丢
- **根因**：中文 README 极爱用行内代码 `` `https://...` `` 与 `**https://...**` 两种写法标记裸链接。
  `URL_RE` 的排除字符集只有 `空白 ) ] " ' < >` 与中文标点，**没有反引号和星号**，
  于是匹配到的 URL 尾部带上 `` ` `` 或 `**`；`_strip_url_tail()` 也没剥这两个字符。
  拼出来的地址必然 404，而日志里只显示「下载失败」，看起来像站点挂了
- **修复**：`URL_RE` 排除集加 `` ` ``、`*`、`|`；`_strip_url_tail()` 的 rstrip 集合同步加 `` ` ``、`*`、`|`
  （`|` 是 markdown 表格单元格分隔符，同理）
- **验证**：单点回归 `ts-sf/fly` —— 修复前 1 个链接目标为 `.../main/clash`` ` ``（404），
  修复后目标为干净的 `.../main/clash`，且被正确识别为 `kernel=clash` 的订阅
- **教训**：markdown 装饰符是 URL 抽取的**天然污染源**，排除集要按「README 实际怎么写」来列，
  不能只列「URL 语法里不可能出现的字符」；日志里出现带怪符号的文件名，先怀疑抽取而不是站点
- **遗留观察**：`ts-sf/fly` 的 README 把同一个文件写成「raw 直连 + `mirror.v2gh.com` 前缀」两行，
  无扩展名的 raw 形式（`/main/v2`、`/main/clash`）在 `repo_path` 分支因 `CANDIDATE_EXT` 不含空扩展名被丢弃，
  只有镜像前缀那一条能进采集；本次该镜像返回 403、raw 又被重置，故未能端到端取回节点

## 36. 「35 分钟必须降级 / 测试量 600」是我们自己拍的，平台只认 90 分钟硬上限

- **背景（用户 2026-10-27 追问）**：「35 分钟上限、90 分钟硬上限是我们自己定的吗？
  不是的话都可以放长，不要设限」
- **结论**：
  - **35 分钟 / `--max-test 600`**：**纯属我们自己写的启发式**，只存在于定时任务 prompt 里，
    没有任何平台或脚本依据。它按「每内核 600 个 ≈ 10 分钟」估的，实测吞吐根本对不上
    （2026-10-26 夜 v2ray 一个内核 600 个就跑了 40 分钟）→ 已删除，改为不设测试量上限
  - **90 分钟**：**不是我们定的**，是平台对单次自动化运行的强制取消（10-25 22:00 起跑、
    23:30 被砍，消息 `[CANCELLED] Run timed out`，正好 90 分钟，见第 31 条）。
    它在任务内部改不掉，`automation_update` 也没有超时字段 → 只能从「被砍时别丢数据」入手
- **真正的病根**：`test_nodes.py` 只在**四个内核全部跑完**后才写 `summary.*` 与 `pool_state.json`。
  一旦被强杀，前面几分钟到一小时的工作等于白干（2026-10-26 夜就是这样：v2ray 已落盘 52 条，
  但 summary 还是晨间的 32，多出一个「文件 52 ≠ 汇总 32」的假告警）
- **修复**：
  1. **增量落盘**：每个内核结束就把 `summary.md`/`summary.json`/仓库质量/`pool_state.json` 写一次
     （`lay.upsert_section` 按日期替换，同一天重复写是幂等的），被砍只丢「正在测的那个内核」
  2. **`--time-budget`（默认 0 = 不限）**：到期不再提交新节点、跳过未开始的内核，
     `summary.md` 明确标「本轮未跑完（主动收尾，不是失败）」，下次 `--cores <剩余>` 补跑。
     它的用途是**给发布留时间**，不是压测试量
  3. `summary.json` 增加 `sampled` / `partial` 字段，能区分「测完了就这么多」和「时间不够没测完」
- **修复过程中踩的两个坑（都已修）**：
  - `ThreadPoolExecutor.map(worker, gen)` 会**一次性把迭代器吃空**（内部先对所有入参 `submit`），
    写在生成器里的预算检查形同虚设，600 个照样全提交。改成按 `workers*2` 一块一块提交，
    每块之间重查表
  - `write_summary` 里我新加的 `for c in partial_cores:` 把模块别名 `c`（`import collect_nodes as c`）
    覆盖成字符串，导致下游 `c.quality_score(...)` 抛
    `AttributeError: 'str' object has no attribute 'quality_score'`，而且异常被 `| grep` 吃掉了。
    **教训：本模块顶层有 `as c`/`as lay` 别名，函数内禁止用 `c`、`lay` 当循环变量**
- **验证**：临时目录 `_tn_test`（复制真实 `nodes_uris.txt`/`nodes_meta.json`/订阅）跑两轮——
  ① 预算在 TCP 预筛阶段就用完 → 正确跳过内核并写出「未开始：v2ray」；
  ② 预算在测试中途用完 → `已提交 96/2260`、`partial=true`、汇总表 `截断（上限 600）` 与
  「中途截断：v2ray（96/2260）」都写对了
- **教训**：**「限时」要落在脚本里、写成可观测的收尾动作**，不要写成 prompt 里的固定数字。
  拍数字的结果是既没跑满窗口，又丢了一整轮的汇总

## 37. 分窗口跑验证：不跳过已测就等于没分窗口，不并回旧结果就会冲掉可用清单

- **现象**：为了绕过 90 分钟硬上限，一夜拆成 22:00 / 23:45 / 01:30 三个窗口接力跑验证。
  第一版只加了 `--time-budget` 就直接接力，结果两个问题都冒出来：
  ① 第二个窗口**从排序头部重测**——`sampled = ordered[:max_test]` 每次都从头取，
     前一个窗口测过的节点被原样重测一遍，90 分钟白扔；
  ② 重测的是否有效另说，但只要这一窗口没有可用节点，`write_core_outputs()` 就用
     **本窗口的结果覆盖** available 文件——实测第二轮测 96 个全不可用，
     第一轮辛苦验出的 20 个可用节点直接清零
- **根因**：`test_nodes.py` 原本假设「一次运行把四个内核全测完」，所有状态都是**单轮内**的：
  候选取样没有进度记忆，可用清单没有历史合并，`Docs/summary.json` 是整体覆盖写
- **修复**（三处，全部只在 `--resume-tested` 下生效，默认行为不变）：
  1. **进度记忆**：`nodes/tested_state.json` 记 `{date, cores:{core:[host:port]}}`，
     开跑跳过本日已测、每测完一个内核回写；日期不符视为空（跨天不继承，读坏也只当空，
     宁可多测不能整批判跳过）
  2. **当日可用并回**：测试结束后从 `summary.json` 取出该内核当日已可用的节点，
     用 `host:port` 反查 `nodes_uris.txt` 里的 uri 还原成结果条目再合并去重
     ——查不到 uri 就丢弃，绝不写残缺配置
  3. **汇总累积**：写 `summary.*` 前把同一天前面窗口的内核条目并进 stats，
     否则本窗口只测 clash 时 v2ray 会从 `summary.json` 里消失（自检会当成没验证）
- **配套口径**：`tested` 记**本日累计**（去重后），`partial` 只针对**本窗口**；
  「本轮未跑完」说明里只列本窗口真跑过的内核，合并进来的前窗口结果不算截断
- **验证**（临时目录复制真实清单，四轮）：
  ① 窗口 1 测 168 个 → 19 可用；② 窗口 2 跳过 141 个已测、新测 48 个（1 可用），
  **并回 19 个 → 累计 20 个**，available 文件 20 行（不再是 1 行）；
  ③ 换 `--cores xray` → `summary.json` 同时保留 xray 与 v2ray，md 表两行都在；
  ④ 单测 `ran_cores=['xray']` → 说明里只写 xray 截断，不误报 v2ray
- **教训**：**接力赛的第二棒必须知道第一棒跑到哪**。任何「分片/续跑」设计都要同时回答
  三个问题：① 进度怎么记；② 已完成的部分怎么不丢；③ 汇总怎么累积。少一个都会静默降级

## 38. 内核顺序跑：第一个内核吃光整窗预算，后面三个内核当天零数据

- **现象**（2026-10-27 首窗口日志，正是本文档第 37 条上线当晚）：`--time-budget` 的 2321s 全花在
  v2ray 上（1584/3005），紧接着三行「xray：墙钟预算已用满，跳过该内核」「clash…」「singbox…」。
  当晚 xray / clash / singbox 的 `available_*` 全是 **10-26 的旧文件**——对这三个内核来说，
  这一天等于没有产出
- **根因**：`for core in cores:` 顺序执行，而 `args._deadline` 是**整轮**的 deadline，
  每个内核都拿「整轮剩余时间」去测。只要第一个内核的候选量超过一个窗口的吞吐就会被它吃光：
  实测吞吐约 **0.62 个/秒（≈37 个/分钟）**，3000 个要 80 分钟 ≈ 整窗。
  四内核全量（4×3000 ≈ 5.4 小时）本来就大于一夜三个窗口（3×80 分钟 = 4 小时），
  所以只要按顺序跑，排在后面的内核**必然**一个都测不到
- **修复**：新增 `--fair-budget`（默认关）：内核开始前把「剩余墙钟 ÷ 本内核 + 后面还没跑的内核数」
  作为该内核的 deadline，逐个重算——前面内核提前测完留下的空档会被后面自动吸收，不浪费。
  **只改时间分配，不改取样口径**：`--full-below` / `--max-test` 仍是 3000，单内核测试上限没降
- **口径取舍**：要「四个内核都有当天新数据」而不是「一个内核测满 3000、三个内核停在前一天」。
  免费节点的价值在新鲜度；某一内核从 1500 测到 3000 通常只多出个位数可用节点，
  而另外三个内核的清单整体过期
- **验证**（2026-10-27 第二窗口实跑，`--time-budget 3900 --fair-budget --resume-tested`）：
  v2ray 分到 891s → 测 576 个（可用 7）；xray 分到 878s → 624 个（65）；clash 867s → 792 个（75）；
  singbox 839s → 840 个（68）。四个内核**全部拿到当天数据**（61/65/75/68），
  对比首窗口「1 个内核有数据、3 个内核零数据」
- **副作用（须知）**：均分后每个内核只测到候选的一部分，`summary` 里四个内核都是 `partial=true`、
  `exhausted=false`。这是预期结果，不是故障；下一窗口继续 `--resume-tested` 接力即可
- **观察**：v2ray 排序尾部（第 1585 名之后）实测可用率只有 1.2%（7/576），
  而头部 1584 个是 3.4%（54/1584）→ 「按排序取前 3000」对 v2ray 明显过量，
  尾部那 1400 个基本是白测。暂不改参数（用户明确要求测试量不设人为上限），
  记录在 `Docs/review_logs.md` 观察

## 39. 自检写 review_logs 时按日期判重，把同日期的手写「窗口」小节整段删掉

- **现象**（2026-10-27 第三窗口，跑完 `health_check.py --date 2026-10-27`）：
  `Docs/review_logs.md` 里手写的「## 2026-10-27 第二窗口（23:45 起跑…）」整段消失，
  只剩脚本生成的「## 2026-10-27 自检摘要」。日志文件本身没报错、退出码 0
- **根因**：`layout.upsert_section` 默认 `match_heading=False`（日报模式），
  判重是 `t[0].startswith(f"## {date_str}")`——只要标题以日期开头就算「同一天旧小节」，
  于是手写小节（标题同样以 `## 2026-10-27` 开头）被当成旧摘要覆盖掉
- **为什么日报用前缀匹配**：`summary.md` / `report.md` 的小节标题带时间
  （`## 2026-10-27 00:56`），每次运行标题都不同，只能按日期前缀替换，否则会越积越多
- **修复**：`review_logs.md` 这个「混装手写小节」的文件改为 `match_heading=True`
  （只替换「同日期 + 同标题=自检摘要」的小节），一行参数，不动日报类的行为
- **验证**：修完连跑两次 `health_check.py --date 2026-10-27`（一次 `--skip-network`、一次完整），
  两次小节列表都是「自检摘要 / 第三窗口 / 第二窗口 / 10-26 / 10-25」，手写小节完好，
  自动摘要仍只有一条且被正确替换
- **教训**：凡是「脚本自动写 + 人手也会写」的同一个 md，判重键必须带上标题，
  不能只用日期；这类丢数据的事退出码永远是 0，只能靠看文件内容发现

## 40. 90 分钟跑不完的真正原因：12s 超时 × 复测一次 × 12 并发（2026-10-28 实测定位）

- **现象**：三窗口接力（22:00 / 23:45 / 01:30）仍然测不完四个内核。
  2026-10-27 整晚 75 分钟只测了 7321 个节点（v2ray 3097 / xray 2592 / clash 792 / singbox 840），
  clash、singbox 各只跑了 800 个左右，候选还有 5~6 千没动。
  之前的应对一直是在「测试量」上打补丁（3000→1000→600、加窗口、多加续跑），从没量过单节点成本
- **实测定位**（早上 8 点用当天节点清单 + 昨天已验证可用的 80 个节点各测一遍）：
  | 环节 | 实测 |
  |---|---|
  | 内核启动到本地端口就绪 | 366~396ms（p50），最慢 1.1s；24 并发下涨到 p50 1.2s —— **不是瓶颈** |
  | 可用节点的 HTTP 耗时 | p50 1.39s / p90 1.87s / max 2.24s |
  | 失败节点的 HTTP 耗时 | p50 2.78s，几乎全部顶到 12s 超时上限或 2.3~2.8s 断开 |
  | 12 并发吞吐 | 1.3 节点/s（昨晚实测 1.62，吻合） |
  | 24 并发吞吐 | 4.9~5.7 节点/s（**瓶颈是网络等待，不是 CPU**，4 核机器照跑） |
- **根因三条叠加**：① `--test-timeout` 默认 12s，而真实可用节点 p90 只有 1.87s——
  95% 的失败节点白等 12s；② `--retry 1` 对网络类失败再跑一遍，等于把 12s 翻倍，
  而实测收益只有 1.7%（3s 判失败的 117 个节点放宽到 12s 只有 2 个变可用，都是 4~5s 慢节点）；
  ③ `--workers 12` 太保守，单节点等待全落在网络 IO 上，并发翻倍吞吐就翻倍
- **修复**：
  - `test_nodes.py`：`--test-timeout` 12 → **3.0**（用户要求 3000ms；实测误杀率 2.5%，
    即 80 个可用节点里 2 个 4~5s 的慢节点被砍，换来失败节点成本降 4 倍）
  - `test_nodes.py`：`--retry` 1 → **0**，且代码层面**超时类永不重试**（`reason == "timeout"` 直接跳出）
  - `test_nodes.py`：`--workers` 12 → **24**
  - `test_nodes.py`：`--tcp-workers` 64 → **256**、`--tcp-timeout` 2.0 → **1.5**：
    预筛是纯 TCP 握手，16620 个节点在 64 并发下要 ~8 分钟，**会把 `--time-budget` 整块吃光**，
    导致「预算已用满，跳过该内核」——实测复现：预算 300s 时预筛跑完就只剩 0s，四个内核全部跳过
  - `collect_nodes.py`：默认 **只发布 TCP 可达节点**（`--keep-dead` 可关闭）。
    TCP 都不通的节点在订阅里只是死重量（16620 条里仅 ~6800 条可达），
    订阅文件从 5~6MB 降到 2MB 上下，验证侧候选也从 5~6 千降到 3 千
  - `layout.py`：`FULL_BELOW` / `MAX_TEST` 3000 → **2500**（4 核 × 2500 = 10000 个 ÷ 5 节点/s ≈ 29 分钟，
    加上采集 36 分钟、自检发布 7 分钟 ≈ 72 分钟，90 分钟红线里还有真实余量）
- **附带修掉**：`write_summary` 写 `src/repo_quality.json` 前没建目录，
  用 `--out` 指向非采集目录时 `FileNotFoundError` 把整轮汇总写崩（诊断时踩到）
- **顺带兜底**：预算被准备阶段耗尽时，若一个内核都还没跑过，强制给第一个内核 180s，
  避免「整晚一个节点都没测、产物全空」
- **验证**：`--limit 200/400/600` 三轮单点回归，吞吐 3.45→4.88→5.66 节点/s（含预筛的整体墙钟），
  可用数正常（600 个出 44 个），产物/汇总/池写入无异常
- **教训**：跑不完先量「单节点成本 × 节点数 ÷ 并发」，再决定调哪个旋钮。
  之前一直在砍测试量（3000→1000→600），等于用「少测」掩盖「测得慢」；
  真正贵的是「等一个必然超时的节点等到 12s 再重试一次」

## 41. 死链多的日子，采集会被默认 2400s 预算截断（2026-10-28 首窗口实测）

**现象**：80 个候选只跑到 52 个就出现
`[warn] 已达采集时间预算，剩余 28 个仓库留到下次`；唯一节点 6931 条（前一日 16629）、
TCP 可达 2744 条（前一日 6859）。自检报 critical「14/51 个仓库文件下载失败（27%）」，
并附带 warn「今日 2744 条，近几日中位数 13021 条（降幅 >60%）」。

**根因（两层，都不是解析器或能力矩阵的问题）**：

1. **预算层**：`collect_nodes.py` 默认 `--time-budget 2400`（40 分钟），本来就是保护 90 分钟
   窗口的闸门。今天单仓库成本从 ~27s 涨到 ~52s，40 分钟只够走完 52 个仓库。
2. **成本层**：一个「死链」要把回退链全试一遍——raw + 7 个存活镜像 + 4 个 CDN × 2 个分支
   ≈ 16 次尝试，非大文件每次 20s。今天被扫的 51 个仓库里有 14 个是「README 声明的链接全部下载失败」
   （`crashgfw/free-airport-nodes`、`sakha1370/OpenRay`、`cbusifabcap/daily_free_vpn`、
   `WLget/V2Ray_configs_64` 等），单个仓库就能吃掉几分钟；这些链接直连多为 404 / HTML 落地页，
   再叠加「本次镜像只有 3/13 存活」的环境。

**判定**：这是**既定护栏按预期生效**，不是采集故障——已采到的结果完整可用，
丢的只是「没扫到的那 28 个仓库」。验证侧未受损（四内核仍全部测完）。

**待办（要先做单点验证，本次未改代码）**：同一仓库连续 2 个链接「全通道失败」即跳过其余链接，
避免为同一批死链重复支付 16 次超时。改法应拿 `sakha1370/OpenRay`（10 个链接全挂）做回归，
并确认不会误伤「前 2 个挂、后面还有活链」的仓库。观察项已记入 `Docs/review_logs.md`。

**2026-10-28 第二窗口补充**：这批死链的形态主要是 HTTP 404，已改为「404/410 立即放弃剩余镜像」
（见第 42 条，单条 37s → 1s），无需再做启发式短路；只有「失败原因是超时」的仓库
还值得考虑「连续 2 个全挂即跳过」。

**教训**：节点数腰斩时先 grep `已达采集时间预算` 和时间账，再怀疑解析器。
只发布 TCP 可达节点之后，「唯一节点数」同时受采集覆盖度与可达率影响，两件事不能混着看。



1. **单点回归**：用触发问题的样本（仓库 / 节点 URI）单独验证修复生效，不能只看整体数字
2. **重跑受影响环节**：解析类改动重跑采集；验证类改动重跑 `test_nodes.py`
3. **跑自检**：`health_check.py` 确认对应 finding 消失、且没引入新问题
4. **更新文档**：本文件追加条目；行为有变化时同步 `Skills/free-nodes-collector/SKILL.md`
5. **提交推送**：`src/publish_free_nodes.py --proxy auto`（脚本自身就在 src/ 里，无需同步/打包）
6. **写日志**：向用户说明「改了什么、为什么、验证结果」

## 42. 「下载通道 critical」误报：失败其实是上游 404，且 404 还把整条镜像链走完（2026-10-28 第二窗口）

**现象**：自检连续报
`[critical] [下载通道] 14/51 个仓库的文件下载失败（27%）`，建议动作是「查 stderr 确认是超时还是截断」——
可日志里只有「下载失败」四个字，没有任何原因，这条 critical 实际上无法归因。

**根因（三层）**：

1. **归因缺失**：`collect_from_readme.work()` 用 `except Exception` 把异常全吞了，
   只记 `(label, None)`；仓库级也只记 `-1`。404（路径不存在）和超时（通道慢）在日志里长得完全一样。
2. **实测是 404，不是通道**：抓样本单点复现 `SoliSpirit/v2ray-configs` 与 `ts-sf/fly`，
   都是 `HTTPError: HTTP Error 404: Not Found`。镜像只做转发，原站 404 时其余镜像必然也是 404。
3. **404 也在白等**：`fetch_url_text` 对失败会依次试 raw + 存活镜像，每条 404 链接要
   23~37 秒才放弃（14 条 ≈ 5 分钟以上），这也是 known-issues 第 41 条「单仓库成本 52s」的主因之一。

**改动**：

- `collect_nodes.py` 新增 `err_tag(e)`：把异常压成 `HTTP 404` / `超时` / 异常类名短标签；
  README 链接的失败明细变成 `clash:下载失败(HTTP 404)`，仓库级日志变成 `- repo：下载失败（HTTP 404）`
- `fetch_url_text`：遇到 **404/410 立即 break**，不再试剩余镜像（永久错误，重试零收益）。
  实测该样本从 37s → **1.0s**；正常链接不受影响（`NiREvil/vless` README 6.6s / 148KB 正常）
- 仓库级 -1 的判定从 `detail.endswith("下载失败")` 改成 `"下载失败" in detail`——
  带原因后缀后 endswith 会全部落空，这些仓库会被误判成「已下载但解析不到节点」（改完已回归）
- `health_check.py`：解析失败原因；当失败仓库里 **≥60% 是 HTTP 404/410** 时降级为 warn
  并写明「上游路径失效，不是通道问题」，其余情况仍报 critical（无标签的历史日志走原分支，向后兼容）

**顺带修的第二个误报**：趋势告警「今日 2744 条 vs 中位数 13021 条（降幅 >60%）」是**口径不一致**——
采集侧 10-28 起默认丢弃 TCP 不可达节点，日志里的 `uniq` 变成过滤后发布量，
而更早的日志 `uniq` 本来就是过滤前总量。今日本来是 **6931 条采集 / 2744 条发布**，
拿 2744 去比 13021 必然天天报降幅。改法：日志多记一行
`- TCP 过滤：丢弃不可达 N 条（采集总量 M 条），保留 K 条`，
`health_check.collected_of()` 统一按「采集总量」比较（历史条目 `tcp_dead=0`，天然兼容）。

**验证**：单点回归（404 样本 1.0s 带 `HTTP 404` 标签、正常链接正常）；合成日志回归三例——
带 4/5 个 404 标签 → warn 且文案正确、无标签 → 仍 critical、日志渲染后回读 `tcp_dead` 与 `fail_reasons` 均正确。
真实数据重跑自检：告警 6 → 5（趋势误报消失）。

**注意**：本次（10-28）的采集日志产生于改动之前，没有原因标签，所以当天的 critical 仍按原逻辑报出。
抽样 2 例均为 HTTP 404，机制生效从下一次采集开始。

**2026-10-28 第三窗口更正**：这里把 404 全归给「上游路径失效」是**错的**。
复现 4 个仓库、8 条链接逐个打印 README 原文后确认：至少 `SoliSpirit/v2ray-configs`、
`free18/v2ray`、`whoahaow/rjsxrd`、`cbusifabcap/daily_free_vpn` 的 404 是**我们自己拼错了路径**
（`raw.githubusercontent.com/.../refs/heads/main/...` 被解析成 `heads/main/...`），
详见第 43 条。真正的上游 404 只占少数（如 `ts-sf/fly` 走第三方镜像 `mirror.v2gh.com`）。

**教训**：把异常吞成 `None` 等于放弃了归因能力——失败必须带原因，否则自检只能报「有个东西坏了」。
**顺带**：拿到 404 标签也别急着归因上游，先看那条 URL 是不是自己拼出来的。

## 43. GitHub 的 `refs/heads` 链接被解析成 `heads/main/...`：404 是我们自己拼出来的（2026-10-28 第三窗口）

**现象**：第 42 条那批「下载失败」的仓库，改成带原因标签后本该一目了然，可抽 4 个重跑仍然是 404。
打印 README 原文才发现链接长这样：

```
https://raw.githubusercontent.com/SoliSpirit/v2ray-configs/refs/heads/main/Protocols/ss.txt
```

**根因**：`_repo_path_from_url()` 的 raw 分支只按「`parts[2]` 是分支、`parts[3:]` 是路径」拆。
GitHub 页面右上角「复制链接」给出的是 **`/refs/heads/<branch>/<path>`** 形态（2026-10 起很普遍），
多出来的两段被吞进路径，于是解析结果是：

```
('SoliSpirit/v2ray-configs', 'heads/main/Protocols/ss.txt', 'refs')   # rel 与 ref 全错
```

随后 `fetch_repo_file_text()` 按这个 rel 拼 raw 地址，必然 404——**失败是我们自己制造的**。
`github.com/<o>/<r>/blob/refs/heads/...` 分支当时已经处理过 `refs`，唯独 raw 分支（以及
`raw.gitmirror.com` / `raw.githack.com` 这类同形状的镜像）漏了。

**改动**：

- `collect_nodes.py` 新增 `_split_raw_parts(parts)`：`parts[2] == "refs"` 且 `parts[3]` 是
  `heads`/`tags` 时，ref 取 `parts[4]`、路径从 `parts[5:]` 起；否则维持旧规则。
  三条 raw 形状分支（raw.githubusercontent / gitmirror+kgithub / githack）统一走它
- 顺带修日志归因：仓库总节点为 0 但**部分链接下载失败**时，原来记成
  「0 条（文件已下载但解析不到节点）」——把排查方向带到「格式覆盖」。
  现在记成「0 条（3/10 个链接下载失败，其余已下载但解析不到节点）」，
  `health_check` 把它单列成 `pfail` 桶，不再算进「解析不到节点」，
  也就不会误触发「解析能力 critical」

**验证**：

- 单测 8 例：refs/heads、refs/tags、普通 main、镜像前缀包裹、githack、github blob refs、
  `github.com/…/raw/main/…`、jsDelivr 全部解析正确
- 端到端（同一批仓库，改前 0 条）：`SoliSpirit/v2ray-configs`
  5 个文件共 **10980 条**（ss 1399 / trojan 689 / vless 5134 / vmess 3850 / all_configs 10980）、
  `free18/v2ray` 350、`whoahaow/rjsxrd` 2293、`cbusifabcap/daily_free_vpn` 7674、
  `crashgfw/free-airport-nodes` 150
- 合成日志回归：`0 条（3/10 个链接下载失败…）` 被 `health_check` 读成 `pfail`（不再是 `zero`），
  `下载失败（HTTP 404）` 仍是 `fail`

**影响**：至少 5 个仓库、约 2 万条候选节点此前每天被静默丢掉（相当于当日全量采集量的 3 倍），
而且自检还把它报成「上游失效」——**最贵的一类 bug：不报错、有告警、告警方向还是错的**。
生效从下一次采集开始（本窗口不采集）。

**教训**：看到 404 先怀疑自己拼的 URL。判断「上游是否真的失效」的最短路径是把 README 原文打出来，
比对一下我们请求的地址与它写的地址——差一段 `refs/heads`，一目了然。

## 44. 外部订阅链接一次失败就整仓归零：瞬时抖动吃掉历史千条的仓库（2026-10-29 第二窗口）

**现象**：自检报「1 个高贡献仓库本次 0 条：`crashgfw/free-airport-nodes`（历史 1050 条，部分链接下载失败）」。
采集日志：

```
README 声明 10 个订阅链接 → 0 条节点（2raya.net/categories/free-nodes/:0、
1bf54d…:下载失败(URLError)、c8e0f2…:下载失败(URLError)、30645a…:下载失败(超时)）
→ README 声明的 10 个链接部分下载失败（9/10）
```

**归因（不是解析问题，是下载问题）**：这个仓库的 9 条节点链接全在同一个订阅域名
`ndxy.fn0821.xyz/nodes/<32hex>` 上。窗口内单点复现：同一批链接 **0.3~0.8s 全部 200、
每条 8860 字节、能正常解出 30 个节点**（`extract_uris` 实测）；IPv6 走不通（curl -6 exit 6），
IPv4 正常。所以既不是解析覆盖不足，也不是我们拼错 URL（第 43 条那种），
而是采集当时该站对我们是瞬时不可达。当天 19 条下载失败的真实分布也印证这一点：
`URLError` 6、`HTTP 429` 4、`HTTP 503` 3、`HTTP 404` 3、`HTTP 403` 2、`超时` 1
——**13/19 属瞬时/可重试**，其中 `HTTP 404` 那 3 条才是真的上游路径失效。

**根因**：`fetch_url_text()` 对外部链接固定 `retries=0`（当初为了不让慢站拖住整仓），
于是**任何一次瞬时失败都等于永久失败**；而这个仓库 10 条链接共用一个域名，
一次抖动就让整个仓库归零——一个千条级来源被单点故障抹掉。

**改动**（`collect_nodes.py`）：新增 `RETRYABLE_HTTP = {408,425,429,500,502,503,504}` 与
`_retryable_fetch_error(e)`，`fetch_url_text()` 把原逻辑收成内部 `once()` 后：
瞬时类失败（连接重置/拒绝/DNS 抖动/429/5xx）**整条链再走一次，只重试一次**，
429 尊重 `Retry-After` 但封顶 3s。

两条明确的「不重试」边界，都是刻意留的：

- **404/410 不重试**（第 42 条的成果不能退回去：死链走完镜像链 23~37s）
- **超时不重试**：外部站点慢时再来一轮 15s 会把单仓 90s 预算翻倍，
  宁可记失败等下一天（吞吐优先，同第 40 条口径）

**验证**（单点回归 4 例 + 整仓回归）：

| 用例 | 结果 | 耗时 | 说明 |
|---|---|---|---|
| 正常订阅（ndxy） | OK 8860B | 0.3~0.8s | 重试不影响正常路径 |
| 连接重置（v2raya.net） | FAIL URLError，retryable=True | 2.50s | 确实再试了一次（+1s 退避） |
| HTTP 404（api.github.com 假路径） | FAIL HTTP 404，retryable=False | 0.48s | 不重试，快失败保持 |
| 超时（10.255.255.1，timeout=2） | FAIL 超时，retryable=False | 2.01s | 只等一次，预算不翻倍 |

整仓回归：该仓库 10 条链接 **9 条 OK**（第 10 条是 `v2raya.net` 分类网页，本就不是订阅，
超时 15.0s 且不重试——规则按预期生效）。

**影响**：恢复一个千条级来源在瞬时抖动下的鲁棒性，代价是失败链接最多多花 1s 退避。
本次不采集，**生效从下一次采集（2026-10-30 22:00）开始**。

**教训**：`retries=0` 这种「为了不让慢站拖住整仓」的取舍是对的，但「慢」和「抖动」
是两类失败——按错误类型区分重试，比一刀切 0 次或 N 次都准。

## 45. 自检的「配额」是错的：只看环境变量、查询也不带 token，天天把 5000/5000 报成匿名 60/60（2026-10-29 第三窗口）

**现象**：连续三天（10-27 / 10-28 / 10-29）自检 info 都写
「GitHub 配额剩余 core **60/60**、search **10/10**（**匿名**）」，而采集实际是带 token 跑的。
`core['limit']=60` 就是匿名桶的上限——这个数字本身就说明查询没用 token。

**根因**（`health_check.py::check_quota`，两处独立缺陷叠在一起）：

```python
d = c.github_api("/rate_limit")          # ① 不带 token → 查到的是匿名桶
token = bool(os.environ.get("GITHUB_TOKEN"))  # ② 只看环境变量，漏了凭据文件
```

- ② 与 `collect_nodes.load_github_token()` 的查找链（`--token` > `GITHUB_TOKEN`/`GH_TOKEN` >
  `~/.workbuddy/data/free-nodes-tools/github_token.txt`）不一致。本机环境变量为空、token 存在凭据文件里，
  所以采集走 token，自检却判「匿名」
- ① 更隐蔽：即使判对了身份，不带 token 查出来的仍是**匿名桶余量**，被当成「本次采集能用多少额度」

**验证（先证伪再改）**：用 `c.load_github_token()` + `c.github_api('/rate_limit', token)` 直查，
`core 5000/5000、search 30/30`，`token_desc` 显示 `ghp_…x6hY` —— 与自检的 60/60 差两个数量级，
确认是**报告错**而非采集缺配额。

**改动**（`health_check.py::check_quota`）：统一走 `c.load_github_token()` 取身份，
并把 token 传给 `rate_limit`；显示用 `c.token_desc()` 打码（只出前 4 后 4，绝不打印完整 token）。
新增一条「带 token 查失败 → 退回匿名查一次」的分支：匿名能查通说明是**凭据问题**（过期/吊销），
报 warn 并注明「本条配额是匿名桶，不代表采集实际额度」；两边都失败才是网络问题。

**回归（三分支单点）**：

| 场景 | 结果 |
|---|---|
| 真实 token | `info`：core 5000/5000、search 30/30（已配置 token ghp_…x6hY） |
| 伪造 token（`ghp_bogus…`） | `warn`：鉴权查询失败已回退匿名，附 `HTTP Error 401: Unauthorized` |
| 无任何凭据 | `info`：core 60/60、search 10/10（匿名）——与原行为一致 |

整轮复跑 `health_check --date 2026-10-29`：仍 0 严重 / 5 告警（告警集合与修复前完全一致），
`Docs/health_check.json` 的配额一行已变为 5000/5000。

**教训**：**「报告用的身份」必须和「干活的身份」用同一个取数函数**。
自检里凡是「要不要用 token / 用哪个 token」的判断，一律调 `load_github_token()`，
不要自己再写一遍 `os.environ.get()`——两套判断迟早分叉，而且分叉的表现是
「数字看着正常、其实测的是另一个桶」，不会报错。

## 46. 仓库质量闸门按「可用率 < 2%」一刀切，一天砍掉 18% 的可用节点（2026-10-30 第一窗口）

**现象**：采集日志里 6 个仓库被判「历史质量过低（实测 N 个、可用 0 个），跳过以省配额」，
其中 `sakha1370/OpenRay`（实测 1490、**可用 20**）、`SoliSpirit/v2ray-configs`（实测 5591、**可用 27**）、
`Delta-Kronecker/V2ray-Config`（实测 1531、**可用 7**）——日志说「可用 0 个」，实际显然不是 0。
同日采集原始提取 70149 条（10-29 是 117984）、唯一 8935（10-29 是 10177）。

**根因**（`collect_nodes.py::is_known_bad_repo`）：函数里塞了**两条**判据，第二条是
`tested >= 50 and ok / tested < 0.02`。这条从 fc40e08（目录三层重构）起就在，但
`known-issues` 第 149 行与 docstring 的名义口径都只写「实测 ≥20 且可用 **0** 个」——
即代码比文档多了一条从没被数据验证过的规则。而**大仓库的可用率天生就低**：
两万条量级的聚合仓库可用率只有 0.5%~1.3%，但绝对值有 20~27 个可用节点，
按可用率一刀切等于把最有价值的量源全砍掉。日志里「可用 0 个」是硬编码字符串，把问题盖住了。

**量化影响**（10-29 已验证结果反查）：当日四核可用合计 257 条（按内核计），
其中 47 条（18.3%）来自今天被跳过的仓库（SoliSpirit 27、OpenRay 20）。

**修复**：判据收敛回「实测 ≥20 且可用 **0** 个」一条；日志改成打印真实的 `ok` 值。

**回归**（拿真实 `seed_repos.json` 单点）：

| 仓库 | tested/ok | 修复前 | 修复后 | 期望 |
|---|---|---|---|---|
| sakha1370/OpenRay | 1490/20 | 跳过 | 采集 | 采集 ✓ |
| SoliSpirit/v2ray-configs | 5591/27 | 跳过 | 采集 | 采集 ✓ |
| Delta-Kronecker/V2ray-Config | 1531/7 | 跳过 | 采集 | 采集 ✓ |
| Barabama/FreeNodes | 182/0 | 跳过 | 跳过 | 跳过 ✓ |
| MatinGhanbari/v2ray-configs | 164/0 | 跳过 | 跳过 | 跳过 ✓ |
| gslege/CloudflareIP | 76/0 | 跳过 | 跳过 | 跳过 ✓ |
| snakem982/proxypool | 15/8 | 采集 | 采集 | 采集 ✓ |
| barry-far/V2ray-Config | 3/0 | 采集 | 采集 | 采集 ✓（样本 <20 不跳） |
| 清单外新仓库 | — | 采集 | 采集 | 采集 ✓ |

**教训**：**闸门要按「绝对值」判，不要按「率」判**——率对小样本敏感、对大样本失真，
而这两种情况恰好都在同一张表里。另外，日志里凡是写死的结论性文字（「可用 0 个」）
都可能变成谎报，能打印真实字段就打印真实字段。

## 47. 订阅头 `#profile-title` 挡在 JSON 前面，9 个链接 319 个节点全丢（2026-10-30 第一窗口）

**现象**：`sinavm/SVM` 连续两天「README 声明的 9 个链接已下载但解析不到节点」，
10-29 还因此单仓吃掉 9 分钟采集时间（当时误判成「大文件超时」，API 查出最大文件仅 0.03MB，猜测被否定）。
今天自检仍把 `free-nodes/clashfree` 之类列进「解析不到节点」。

**根因**（`collect_nodes.py::extract_text_into`）：这类订阅站点把 sing-box 配置当订阅分发，
文件名叫 `*.json`、正文确实是合法 sing-box 配置，**但开头插了一段 `#` 订阅头**：

```
#profile-title: base64:QFNpTkFWTSB8IHZsZXNz
#subscription-userinfo: upload=0; download=0; total=...
#announce: nodes=25 updated=2026-10-30T09:23:41Z

{ "log": {...}, "outbounds": [...] }
```

`json.loads()` 碰到第一行 `#` 必失败 → 落到「按纯文本抽分享链接」的兜底 → 正文是 JSON 不是 URI 列表
→ 0 条。`sniff_ext()` 也会因为正文里有 `"outbounds"` 把它认成 `.json`，但真正卡住的是 `json.loads`。

**修复**：新增 `_strip_leading_comments()`，只剥「首个非注释非空行之前」的那段 `#` 行再交给
`json.loads`（正文里的 `#` 是 v2ray 分享链接备注，绝不全局删；文件本身以 `{`/`[` 开头时原样返回）。

**回归**（真样本 + 本地既有产物，确认不误伤正常格式）：

| 样本 | 修复前 | 修复后 |
|---|---|---|
| `sinavm/SVM` singbox/vless.json（带 `#` 头） | 0 | **26** |
| `sinavm/SVM` singbox/mix.json（带 `#` 头） | 0 | **147** |
| 该仓库 9 个链接合计 | 0 | **319**（tuic/hy2 上游本身就是空壳 selector，0 属正常） |
| `lite/.../alive-fast`（`#` 头 + URI 列表） | 25 | 25（不变） |
| `nodes/singbox_sub.json`（我们自己的产物） | 3238 | 3238（不变） |
| `nodes/clash_sub.yaml` | 3390 | 3390（不变） |
| `nodes/v2ray_sub.txt`（base64） | 3124 | 3124（不变） |

**教训**：**「下载成功但 0 条」优先怀疑格式前置噪声，不要先怀疑文件太大或网络慢**。
`json.loads` 失败时的兜底是「当文本抽链接」，这条兜底对「JSON 正文」完全无效，
所以真正的信号是「有 `#` 头 + 正文是 `{`」——两者同时出现就该先剥头。

## 48. 「200 + 0 字节」被当成下载成功，两个通道选择错误让千条仓库连续两晚归零（2026-10-30 第二窗口）

**现象**：自检连续两晚报两个高贡献仓库 0 条：
`free-nodes/clashfree`（历史 324 条，报「解析不到节点」）、
`crashgfw/free-airport-nodes`（历史 1050 条，报「9/10 链接下载失败」）。
第一窗口的结论（「clashfree 上游文件当日为空，实测正文 0 字节，不是解析缺陷」）**是错的**。

**根因 A：空正文被当成成功**（`collect_nodes.py::fetch_repo_file_text`）
逐通道单点探测同一个文件 `free-nodes/clashfree/clash20261030.yml`（真实存在，688KB）：

| 通道 | 结果 |
|---|---|
| `gh-proxy.com` / `gh-proxy.org` | **200 + 0 字节** |
| `fastly.jsdelivr.net` / `gcore.jsdelivr.net` @main | **200 + 0 字节** |
| `testingcf.jsdelivr.net` @main | **200 + 559669 字节**（正文完整，81 条节点） |
| `cdn.jsdelivr.net` | 连接被重置（已知不可达） |
| contents API | 200（JSON 元数据，未取正文） |

`http_get()` 只 `return resp.read()`，不看长度。镜像边缘缓存未命中时返回 200 + 空体，
于是**回退链在第一跳就"成功"返回空串**，后面真正有内容的边缘再没被尝试；
上层看到的是「文件下载成功、只是解析不到节点」，把通道故障伪装成格式缺陷。
两晚的归因都因此跑偏。

**根因 B：所有外链都在走上行通道**（`fetch_url_text` / `fetch_repo_file_text`）
上行通道是**只为翻 github 那堵墙**建的（`uplink.py`），却被当成全部外链的默认出口。
实测 `crashgfw/free-airport-nodes` 的 9 条链接（全在 `ndxy.fn0821.xyz` 一个域）：

| 路径 | 结果 |
|---|---|
| 直连 | **5/5 成功**，0.3~2.7s，每条 8860B |
| 经通道（v2ray @ 202.50.253.81:19999，与采集同款） | **5/5 失败**，`SSL: UNEXPECTED_EOF_WHILE_READING`，10~15s |

同一个免费节点对不同目的域的行为完全不可控：github 通、这个订阅站被 TLS 掐断。
22:00 那次采集正好整段时间都在通道上，9 条全挂 → 整仓归零；
而「一次瞬时失败 = 整仓归零」的放大器第 44 条已经修过（重试 1 次），
但重试仍在同一条坏路上，所以没有救回来。

**修复**（三处，都有上面的实测支撑）：

1. `http_get()` 新增 `EmptyBody` 异常：正文 0 字节即判失败，回退链继续往下走；
   `err_tag()` 把标签打成 `空响应`，日志不再和「解析不到节点」混为一谈；
   `_retryable_fetch_error()` 明确**空响应不整链重试**（所有通道已试过一轮）
2. `fetch_url_text()`：非 GitHub 域名**直连优先**（超时压到 `DIRECT_TIMEOUT=8`），
   失败再走通道；`_HOST_DIRECT_BAD` 记住直连失败的域名，同域后续链接不再白等 8s
3. `fetch_repo_file_text()`：镜像（gh-proxy 等）与 jsDelivr 两条腿**改走直连**
   ——它们本来就是"绕过 raw 被墙"的公网 CDN，再套一层通道既多一跳又不稳；
   raw 直连与 contents API 仍走通道（这两个确实要翻墙）

**回归**（同一代理环境，修复前后对比）：

| 用例 | 修复前 | 修复后 |
|---|---|---|
| gh-proxy 的 688KB 文件 | 静默返回空串（0 条） | `EmptyBody`，标签 `空响应` |
| `fetch_repo_file_text('free-nodes/clashfree', 'clash20261030.yml')` | 0 条，日志「解析不到节点」 | **81 条**（559669B，8.0s） |
| `ndxy.fn0821.xyz` 5 条链接 | 5/5 失败 | **5/5 成功**，0.3~0.8s |

**教训**：
- **「下载成功但 0 条」先量正文长度**。0 字节是通道问题，不是格式问题；
  第一窗口就是跳过这步直接下了「上游为空」的结论，白丢一晚
- **代理只该为它存在的理由服务**。github 要翻墙，不等于外链都要翻墙；
  一个免费节点对不同域名是两套行为，把全局 opener 当默认出口等于把采集质量
  押在那个节点的脾气上
- 逐通道探测（每个 URL 单独打 状态码/长度/耗时）比"整体重跑一次看看"快得多，
  也比读代码猜快得多

## 49. README 里的「分类页/博客页」被当成订阅链接，占掉 10 个配额中的 1 个（2026-10-30 第三窗口）

**现象**：`crashgfw/free-airport-nodes` 的采集日志常年是「10 条链接，9 条下载失败」，
但其中那条"成功"的链接 `https://v2raya.net/categories/free-nodes/` 解析出 0 条节点；
`shaoyouvip/free` 的明细里也有 `s://blog.zrf.me/p/GUI-for-Clash/:0`。

**根因**：`classify_readme_link()` 对无扩展名的外链要求命中
`SUB_URL_STRONG_HINT = (sub|clash|v2ray|sing-box|node)`，而这两个地址分别是
V2RayA 的**分类页**和一篇**博客文章**——路径里的 `free-nodes` / `GUI-for-Clash`
恰好命中 `node` / `clash`，于是被当成订阅文件放行。后果有两层：

1. **占配额**：`MAX_README_LINKS = 10`，分类页吃掉 1 个名额，
   同仓库第 11 条真实订阅（`c184ad1a…`，30 条节点）反而被截掉
2. **污染归因**：下载回来是 HTML，解析 0 条，日志记成「1/10 链接下载成功」，
   自检把「9 条真链接全失败」稀释成「部分失败」，看起来像解析格式覆盖不全

**修复**（`collect_nodes.py::classify_readme_link`）：
外链路径以 `/` 结尾直接判为非订阅文件跳过。订阅接口（`/api/v1/client/sub?token=…`、
`/sub`、`…/list.txt`）都不会以 `/` 收尾，所以这条规则不误伤；
仓库内路径本来就已有 `rel.endswith("/")` 的同款判断，这次只是把外链补齐。

**回归**（2026-10-30 采集日当天的 README，全部走真实网络）：

| 用例 | 修复前 | 修复后 |
|---|---|---|
| `crashgfw/free-airport-nodes` 提取链接 | 10 条（含分类页），9 条下载失败 | **10 条全是订阅**，10/10 成功、每条 8860B / 30 节点（300 条候选） |
| `shaoyouvip/free` 提取链接 | 4 条（含博客页） | **3 条**，全是 all.yaml/base64.txt/mihomo.yaml |
| `NiREvil` / `peasoft` / `snakem982` / `F0rc3Run` / `Pawdroid` / `zhuhaiuk` | — | kept 数量不变（10/1/3/7/2/3），末段全是 .txt/.yaml/.json |

**教训**：
- 「有没有下载成功」不等于「拿到的是不是订阅」——HTML 页面也是 200 + 非空正文。
  以 `/` 结尾是最省事的判别特征，比维护域名黑名单可靠
- 日志里的 `<名字>:0` 要能一眼区分三种 0：**空文件**、**HTML 网页**、**格式未覆盖**。
  本次只修了前者的入口（网页不再被当链接），后两种仍靠 `err_tag` / `sniff_ext` 兜
- 顺带核实（同窗口，一次 API 调用）：`free-nodes/clashfree` 的 `clash20261030.yml`
  在上游 git tree 里 **`size=0`**（`clash20261027.yml` 也是 0，`1026/1028/1029` 都是 688KB 级），
  提交历史 `683e7d01`（2026-10-30T06:26Z）把它改成了空文件。所以「0 条」是上游真空，
  不是解析缺陷；上一窗口记的「该文件 688KB / 81 条」应来自 CDN 边缘的陈旧副本

## 50. 采集搬上 GitHub Actions：CI 只能做采集，可达探测必须留在本地（2026-10-31 第一窗口）

- **动机**：本机到 `github.com` 长期被阻断，采集一直靠「用池内已验证节点自建上行代理 + 镜像回退」
  撑着。这条通道是全链路最脆的一环——镜像失效、raw 路径 404（第 43 条）、匿名配额在共享出口 IP
  上必然 403、边缘缓存返回 0 字节（第 48 条）。runner 直连 GitHub，不用代理、不用镜像，
  配额从匿名 60/时 变成 token 5000/时，每天白丢的两万条候选大概率能捞回来。
- **为什么不能整条流水线一起搬**：探测口径是「**从这个网络位置能不能用**」，换位置就换语义。
  ① runner 出口是 Azure 数据中心 IP，大量免费节点封数据中心 ASN → **假阴性**（好节点被判死）；
  ② 反过来「海外通、国内不通」的节点会被判可用 → **假阳性**，订阅质量直接崩；
  ③ 延迟排序（`tcp_latency` 升序）从美西到香港的数字，对本地用户毫无意义；
  ④ hysteria2 / tuic 走 UDP，runner 的 UDP 出站不保证，未实测前不能假设能通。
- **落地方案**：
  - CI（`.github/workflows/collect.yml`，北京 21:05）：`--readme-only --no-latency-sort --uplink direct`，
    只做「下载 → 解析 → 去重 → 落盘」，提交 `nodes_uris.txt` / `nodes_meta.json` / `Docs/` /
    `seed_repos.json` / `repo_quality.json`。**不提交订阅文件**——那一刻还含 TCP 不可达节点。
  - 本地第一窗口：`collect_nodes.py --probe-only` 读候选清单 → 探测 → 按（不可达、CF 前置、延迟）
    排序 → 只留可达 → 重写主清单、四份订阅、`nodes_meta.json`（仓库/来源从 CI 的 meta 按
    host:port 继承）。后续 `test_nodes.py` 一行不用改。
  - `--no-latency-sort` 是现成开关：跳过探测、排序与过滤，产物只由「上游内容 + 代码规则」决定，
    所以 CI 与本地的采集结果逐条相同（差异只剩镜像缓存新旧与配额多寡，方向上 CI 更全更新）。
- **踩到的三个坑**：
  1. `--probe-only` 的合成记录必须带 `parsed`：`record_hostport()` 优先读 `record["parsed"]`，
     只给 `{"kind":"uri","uri":u}` 会走到 clash/singbox 分支再返回 None，探测目标数直接归零；
     带 `parsed=parse_uri_hostport(u)` 才能复用 `probe_latencies` / `write_outputs` / `write_nodes_meta`。
  2. `publish_free_nodes.py` 原本只暂存 `free-nodes/`，`.github/workflows/` **永远上不了 GitHub**，
     CI 也就永远不会跑。已改为「路径限定地额外暂存 `.github/workflows`」，仍然不碰仓库里的 C++ 项目。
  3. **拉取顺序**：CI 21:05 提交、本地 22:00 探测，中间必须先把远端拉下来，否则探的是**昨天的清单**
     （CI 白跑、本地白测）。而拉取同样要翻墙，所以新增 `publish_free_nodes.py --sync-only --proxy auto`
     （fetch + `merge --ff-only`，复用推送那套自建通道），作为第一窗口的第一步。
     **只用 ff-only，绝不 rebase / reset / stash**——工作区里还有用户的 C++ 改动；
     快进不了就告警返回 1，按本地已有清单继续。正常发布路径里也插了一次同步，避免 push 被拒（非快进）。
     - **实测（2026-10-31 21:05，全量池）**：直连 fetch 必然先失败（`github.com` 阻断）→ 自建通道
       （40 候选 / TCP 预筛 34 / 第 1 个命中 v2ray @ 202.50.253.81，github.com 1407ms）→ fetch 成功，
       **全程 52 秒**。所以「先失败一条日志再成功」是常态，不是故障。
     - **顺序只能是「早于 `--probe-only`」，不必早于内核检查**。有人会想「先让内核检查把代理建好，
       再拿这条通道去拉」——**行不通，也划不来**：① `check_kernels.py` 默认 `close_uplink=True`，
       命令结束就 `stop()` 掉通道，加 `--keep-uplink` 也是尽力而为（本机 job 回收 detached 内核子进程，
       见第 34 条）；② `do_sync` 的实现是「先直连、失败才 `start(register=False)` 自建」，**根本不调
       `resume()`**，前一步的通道它看不见；③ 真要改成复用，`resume()` 探活本身要 12 秒
       （`probe_timeout=12`），接不上还要清理重建，省下的十几秒全赔进去。结论：换顺序换不来通道复用。
     - **失败分支必须分两种**（这里踩过逻辑漏洞）：**同步成功 + `nodes_meta.date` 是旧日期** = CI 还没
       跑完或跑挂了，值得等——每 60 秒**重跑一次同步**（关键：不能只重查本地文件，文件不会自己变新），
       最多 15 分钟；**同步失败（退出码 1）** = 拉不下来，等多久都不会变新，**扩池重试一次
       （`--uplink-candidates 120`）后直接兜底采集**，绝不要空等 15 分钟。早期版本把两种情况混成
       「一律等 15 分钟」，在网络阻断时纯属白耗预算；也不能「原样重试」——`candidates()` 是确定性
       排序，原样重试挑到的是同一批 40 个节点。
- **口径差异是有意的，别当 bug 修**：`Docs/report.md` 与 `Docs/collection_logs.md` 是 CI 采集口径
  （探测前，含 TCP 不可达，数字偏大）；`nodes/nodes_uris.txt` 与 `nodes_meta.json` 是本地探测口径
  （只含可达）。健康检查若因两处条数不同报 warn，指回本条。
- **配套的窗口闸门**：`window_gate.py` 读 `Docs/summary.json`，四分支判定（`partial` / `exhausted` /
  `tested >= min(cand, cap)` / 内核漏跑），输出 `GATE: done|continue`。第二、三窗口开工先跑它，
  `done` 就直接结束（只补推遗留提交），别再空跑 90 分钟。**第三窗口必须带 `--date <采集日期>`**：
  summary 的 date 是采集日（前一天），用 `date +%F` 会一直判「日期不符」，等于每晚白跑一次。
- **教训**：新加模式要复用既有写出路径（`write_outputs` / `write_nodes_meta`），不要另写一套格式转换——
  分叉的实现早晚会在内核格式演进时走调。

## 51. 内核检查 / 同步 / 探测为什么不共用一个上行通道（2026-10-31）

- **疑问来源**：改造后第一窗口有四步要联网，其中内核检查与同步看起来都得翻墙，很自然会想
  「像原来 `--check-kernels` 那样，把内核检查 + 同步 + 探测塞进一条通道，代理只建一次」。
- **结论：按环节拆开更省，合并反而没有收益。** 实测每个环节的真实网络需求：

  | 环节 | 访问什么 | 需要通道吗 | 实测 |
  |---|---|---|---|
  | 内核检查（日常，不带 `--update`） | 只有 `api.github.com`（查 release 版本） | **不需要**，直连可用 | 0.43s / HTTP 200；四内核查完 **22 秒** |
  | 同步 `--sync-only` | `github.com:443` | **必须**（直连 RemoteDisconnected） | **52 秒**（含建通道） |
  | `--probe-only` | 各节点服务器的 TCP 握手 | **不需要**，且不过墙 | 3 秒 / 400 条 |
  | 推送 `--proxy auto` | `github.com:443` | **必须** | — |

- **为什么"合并"合不出来（三条硬事实）**：
  1. **物理互斥**：`--probe-only` 在 `collect_nodes.py:3604` 就 `sys.exit()`，`--check-kernels` 在
     3611 行——同一个命令里两者**不可能同时生效**。要合并必须改执行顺序，让探测跑在内核检查之后。
  2. **合并没有收益**：探测要 2~4 分钟，塞进内核检查的进程里只会让通道白活那么久；而它本身是
     到节点的 TCP 握手，压根不用代理。真正需要通道的只有同步和推送，它们各自建一次就够了。
  3. **`ensure()` 的顺序是反的**：它先 `start()` 建代理，建不到才 `direct_ok()`。而 `direct_ok` 是
     「任一探测地址通即算通」，所以哪怕 `api.github.com` 直连好得很，默认 `--uplink auto` 也会先花
     15~20 秒建一条**用不上的**代理。→ 日常内核检查应当显式用 **`--uplink off`**。
     **顺带修掉一个坑**：`run_check` 原来只对 `"off"` 特判跳过建通道，传 `"direct"` 会走到 else 分支、
     被 `set_proxy_env()` 把字面量写进 `HTTP_PROXY`（"代理地址叫 direct"，和第 34 条 `GIT_PROXY=auto`
     同一类坑）。现已把 `off` / `direct` 一起排除，实测 `--uplink direct` 10 秒正常完成。
- **「同步失败时自建代理再拉一下」这个提议——已经是现有行为**：`do_sync()` 的流程就是
  「直连 `git fetch` → 失败则 `uplink.start()` 建通道 → 带 `GIT_PROXY` 再 fetch」。
  退出码 1 的含义是**连这一步也失败了**（通道建不起来，或建起来了 fetch 仍不通），不是"没试过代理"。
- **真正值得做的是「扩池重试」**：`candidates()` 按池内质量**确定性排序**取前 N 个（默认 40），
  所以原样重试会挑到**完全同一批节点**，边际收益接近零。失败后必须加 `--uplink-candidates 120`
  才取得到第 41~120 个候选。这是零代码改动、只改命令参数的改进。
- **风险与退路**：`--uplink off` 依赖 `api.github.com` 可达。若哪天该域名也被阻断，内核检查会以
  退出码 2 失败 → 换回 `--uplink auto` 重跑一次；`--update` 下载安装包走 `github.com` /
  `objects.githubusercontent.com`，**必须**用 `auto`。

## 52. CI 工作流只活在工作区、从未入库，GitHub Actions 一次都没跑过（2026-10-31 第一窗口）

- **现象**：22:00 第一窗口按新流程跑 `--sync-only` 成功（退出码 0、`已与 origin/master 对齐`），
  但 `nodes/nodes_meta.json` 的 `date` 仍是 `2026-10-30`（昨天的本地口径），`git log` 里也没有
  任何「CI 采集」提交。按规则该「等 15 分钟重试」，但进一步取证发现**等下去毫无意义**。
- **取证三步**（都在 30 秒内完成，比空等 15 分钟便宜得多）：
  1. `git log --oneline -6` → 最近提交全是 `chore(free-nodes): 更新 2026-10-30 …`（本地三窗口产物），无 CI 提交；
  2. `git status --porcelain .github/` → `?? .github/`，`git ls-files .github/` → **空**，`git log -- .github/workflows/collect.yml` → **空**
     ⇒ 工作流文件在工作区里存在（mtime 当天 20:45），但**从未被 commit**；
  3. `GET /repos/{o}/{r}/actions/runs` → `total_count=0`；`GET .../contents/.github/workflows/collect.yml` → **404**
     ⇒ 远端根本没有这个工作流，自然不存在「CI 正在跑、稍后就有产物」。
- **根因**：`.github/workflows/collect.yml` 是在当天 20:45 才落到工作区的（改造落地时间晚于上一次发布），
  21:05 的定时点来临时它既没入库、远端也 404，Actions 无从调度。
  `publish_free_nodes.py` 确实带了 `.github/workflows` 的路径限定暂存（第 324~331 行），
  但**「脚本支持暂存」≠「已经提交」**——那一刻文件还不存在，暂存清单里也就没有它。
- **修复**：本窗口的发布把 `.github/workflows/collect.yml` 一并入库并推送（路径限定 add，未碰用户 C++ 工程）；
  用 API 复核 `contents` 由 404 变 200，`git ls-files .github/` 有输出。明晚 21:05 才是 CI 的**首次真正运行**。
- **教训**：
  1. **「新增基础设施」类改动（工作流/密钥/定时点）落地后必须双确认**：`git ls-files` 看本地是否入库、
     远端 API 看是否真的存在。只听脚本日志「已暂存/已提交」会漏掉「文件当时还不存在」这种情形。
  2. **等待类分支要先花 30 秒取证再决定等不等**：`actions/runs` 的 `total_count=0` + 工作流 404
     直接证明「等 15 分钟」是白等，应立刻转本地兜底采集（本次 80/80 仓库、23 分钟跑完，未耽误窗口）。
  3. 兜底命令本身是完整的（含 `--check-kernels`、`--drop-dead`），只是要多给一个 `--time-budget`
     让它在 90 分钟窗口里给后续验证留够时间（本次给 1500s，实测 23 分钟收尾）。

## 53. 仓库质量闸门是道单向门：一次小样本 0 可用就把量源永久踢出（2026-11-01 第一窗口）

- **现象**：第一窗口兜底采集只产出唯一 8479 条、TCP 可达 3698 条，比前一天（18259 / 7760）
  掉了一半多；`Docs/collection_logs.md` 里 80 个仓库有 15 个被「历史质量过低」跳过，其中
  **昨天贡献最大的三个量源全在名单里**：`sakha1370/OpenRay`（实测 60 个、可用 0）、
  `SoliSpirit/v2ray-configs`（416、0）、`Barabama/FreeNodes`（179、0）。
- **取证**：读 `src/seed_repos.json` 的质量字段，OpenRay 的历史是
  `10-29: 1490 测 / 1.3%`（约 19 个可用）→ `10-30: 2 测 / 0` → `10-31: 60 测 / 0`。
  也就是说它的「0 可用」结论来自**两个极小样本**，而 `update_repo_quality()` 的写法是
  `entry["tested"]=tested; entry["ok"]=ok; entry["avail_rate"]=ok/tested` —— **单次结果直接覆盖历史**。
  全量重算后同样的历史暴露 25 个仓库被低估：`cbusifabcap/daily_free_vpn` 61/0 → 266/14、
  `Pawdroid/Free-servers` 11/0 → 49/12、`SoliSpirit` 416/0 → 6007/28、`OpenRay` 60/0 → 1552/19。
- **根因（两层）**：
  1. **统计口径**：单次实测的样本量在几十到几千之间剧烈波动（取决于去重后还剩多少「独有」节点），
     用当日样本覆盖历史，等于让最小的那次决定仓库命运；
  2. **单向门**：`is_known_bad_repo()` 命中后仓库被跳过 → **不再实测 → `tested/ok` 永远不刷新**，
     旧结论永久生效。上游换订阅、补新节点都不会被发现。这是最难察觉的地方：日志只写
     「跳过以省配额」，看起来完全正常，产出却在无声下降。
- **修复**（`src/collect_nodes.py`）：
  1. `update_repo_quality()` 改为**最近 5 个不同日期的实测滚动汇总**（`QUALITY_WINDOW=5`）：
     `tested/ok` 取窗口内样本求和，可用率 `sum(ok)/sum(tested)`（样本多的那次自然权重大）；
     同一天四内核各写一次时**覆盖同日条目**而不是追加，否则窗口会被同一天占满
     （旧数据里同一天最多 4 条重复，窗口 3 个全是当天，历史直接被挤出去）；
     旧条目没有 `ok` 字段时按 `rate*tested` 反推，升级不会把历史直接归零。
  2. `is_known_bad_repo()` 加**有效期** `max_age_days=7`：0 可用的结论只在 7 天内有效，
     过期就重新采样一次（成本只有几十个节点）。缺 `last_tested` 时不封杀（宁可多花配额，不可永久误杀）。
  3. 闸门日志改成「近 5 次实测 X 个、可用 Y 个，最后实测 <日期>」，避免把窗口汇总读成当日数字。
  4. 按新口径对 `src/seed_repos.json` 做了一次性迁移（用 `quality_history` 重算聚合值）。
- **验证**：`~/.workbuddy/data/free-nodes-tools/debug/test_repo_quality_gate.py`（真实 seed 副本 + 合成用例，
  11 项全 PASS）：7 天内 0 可用仍跳过 / 30 天前恢复重采 / 缺日期不封杀 / 大样本+小样本不被清零
  （1492 测 20 可用）/ 同日重复写入只占一个窗口位 / 只保留最近 N 次 / 真全死的大样本仍跳过。
  迁移脚本 `~/.workbuddy/data/free-nodes-tools/debug/migrate_repo_quality_window.py` 按「每天一条 + 最近 5 天」
  重算了 22 个仓库的聚合值；迁移后仍被闸门跳过的是 11 个**历史全 0 可用**的仓库（原 15 个）。
- **教训**：
  1. **任何「跳过」优化都在造单向门**：跳过意味着不再采样，而质量判断依赖采样。
     凡是「用历史结论决定要不要产出数据」的闸门，都必须配一个有效期或衰减，
     否则一次偶然的坏样本就能把量源永久赶走。
  2. **产出腰斩先看「谁被跳过了」**，不要先怀疑网络：本次三个量源占前一日原始量的 48%，
     日志里它们的失败行都长得像正常优化。
  3. 质量字段要区分「样本」与「聚合」：`quality_history` 存每次实测的原始样本，
     聚合值单独存 `tested/ok/avail_rate`，两者不要互相写脏（否则下次反推 ok 会重复计算）。

## 54. CI 定时任务挂上了却一次都没触发（actions/runs 的 total_count 恒为 0）（2026-11-01 第一窗口）

- **现象**：昨晚（10-31）把 `.github/workflows/collect.yml` 入库，远超 21:05 的 cron 点，
  今天 22:40 第一窗口 `--sync-only` 一次成功、`nodes_meta.date` 仍是 `2026-10-31` ⇒ CI 没产物。
- **取证**（1 分钟内完成，避免重演「白等 15 分钟」）：
  1. `git ls-files .github/` → `.github/workflows/collect.yml` 在库；远端 `contents` 200，
     **blob sha 与本地 HEAD 完全一致**（`21bd807f`）⇒ 文件内容与位置都没问题；
  2. `GET /repos/{o}/{r}` → `default_branch=master`（与 cron 生效前提一致）、`fork=false`、
     `visibility=public`、`archived=false`；
  3. `GET .../actions/permissions` → `enabled=true`、`allowed_actions=all`；工作流 `state=active`；
  4. `GET .../actions/runs` 与 `.../workflows/collect.yml/runs` → **两条都是 `total_count=0`**，
     即这个仓库**历史上从没有任何一次 workflow 运行**，连失败都没有。
- **判定**：不是 YAML、不是分支、不是 fork、不是权限、不是配额，而是**调度侧没派发**。
  社区同类报告（2026 年 9~10 月）显示：`total_count=0` 且推送/手动触发都正常时，
  常见原因是「60 天无活动自动禁用」或「调度为新注册的 cron 排低优先级、延迟可达数小时」。
  本仓库显然不属于前者（昨天刚有提交）。因此今天**按调度延迟处理**：不空等，直接本地兜底采集；
  同时记录「明晚 21:05 后必须复核一次 `actions/runs?event=schedule`」。
- **未做的事（有意）**：本窗口**没有**用 `workflow_dispatch` 手动触发 CI 来「验证能不能跑」——
  CI 跑完会提交 `nodes_uris.txt` / `nodes_meta.json`，与本窗口正在做的探测、验证抢同一批文件，
  发布阶段 `--sync-only` 的 `merge --ff-only` 会因工作区已修改而失败，把当晚产物整个卡住。
  要验证就等发布完成之后，或用独立分支/workflow 验证。
- **待办**：若连续两晚 `event=schedule` 仍为 0，则改用外部触发兜底（本机在**同步之前**调
  `POST .../actions/workflows/collect.yml/dispatches`，成功就不要本地再采），并把这一步写进定时任务口径。

**2026-11-02 复核（结论：是「迟到」，不是「没派发」）**

- 取证：`GET .../workflows/collect.yml/runs` → `total_count=1`，唯一一条 `event=schedule`、
  created `2026-11-01T18:20:49Z`，即**北京 11-02 02:20:49**，比应派发的 13:05Z 迟了 **5 小时 15 分 49 秒**；
  执行本身 success（11 分钟采集 + 推送成功）。GitHub 状态页 11-01 无 Actions 事件（最近一次是 10-30 的 major），
  所以不是平台宕机，是调度器排队/低优先级延迟。
- **代价比「没跑」更隐蔽**：runner 里 `TZ=Asia/Shanghai date +%F` 在 02:20 取到的是**次日**日期，
  于是这次补跑采的是 11-02 的数据（`chore(free-nodes): CI 采集 2026-11-02`、`total=93793`），
  11-01 那天的 CI 采集**永久缺失**；当晚靠本地兜底兜住（`_collect_20261101.log`，80 仓库全量，多花约 1 小时）。
- 另一个证据：那次日志里「阶段1（当天更新仓库）：发现 0 个候选」——凌晨 02:20 上游当天日文件还没生成，
  只能靠「放宽前 3 天」凑出候选。**这也是「跨零点补跑不可信」的物理原因**，不只是日期标错。
- 已修：① 第二条 cron（北京 21:20，放在主 cron 之后而非之前，见第 56 条末段）互为备份 + workflow 内的「跳过判定」；② `publish_free_nodes.py --ci-status`
  给出统一判据（`date` 是今天 **且** `generated_at` 不早于 20:00，见第 56 条）；③ `src/ci_dispatch.py` 提供
  `workflow_dispatch` 兜底触发（`--check` 用不存在的 ref 换 422，验证权限但不排采集）。

**2026-11-02 22:00 第一窗口复核（追加：连续第二天不可靠，dispatch 才是确定手段）**

- 今晚 21:05 / 21:20 两条 cron 到 22:01 检查时**一条新 run 都没有**（`actions/runs` 仍 `total_count=1`，
  唯一那条还是昨晚 02:20 的补跑）。昨晚迟到 5h16m、今晚 40 分钟过去仍无派发
  ⇒ **调度器不可靠是常态，不是偶发**，别再把它当「偶尔会迟到」。
- 直接 `src/ci_dispatch.py` 触发（api.github.com 直连，不用建通道）：22:02:58 启动 → 22:11:55 success，
  **9 分钟**出全套产物（80 仓库、原始 128827、去重 13982）；再 `--sync-only` 即 `CI_READY=1`。
- 所以「最多等 15 分钟」实际只需 9 分钟。第一窗口的正确顺序是
  **`--sync-only`（判就绪）→ 不就绪立刻 dispatch → 每 60s `--sync-only` 复查**，不要先空等；
  与 11-01 那次（判 `total_count=0` 后直接本地兜底，多花 1 小时）相比，dispatch 便宜太多。

## 55. 404 也可能是「当日文件还没生成」——clashfree 连续三天每日文件都是 0 字节空壳（2026-11-01 第三窗口）

- **现象**：`health_check` 连续两晚报「1 个高贡献仓库本次 0 条：free-nodes/clashfree（历史 324 条，下载失败）」。
  `Docs/collection_logs.md` 里同一个仓库三天三种措辞：10-30「0 条（文件已下载但解析不到节点）」、
  10-31「下载失败（HTTP 404）」、11-01「下载失败（HTTP 404）」。（`<名字>:0` 的三义见第 49 条）
- **取证**（一次 API 调用定案）：
  `GET /repos/free-nodes/clashfree/git/trees/HEAD?recursive=1` →
  `clash20261028.yml 688207` / `clash20261029.yml 688511` / `clash20261030.yml 0` /
  `clash20261031.yml 0` / `clash20261101.yml 0`，`sub.yml` 同样 0 字节。
- **判定**：上游从 10-30 起按日新建的文件就只有壳、没有内容，属**上游生成器停摆**，不是我们的 URL/路径 bug。
  同一个 404 有两个成因，别混：① 我们拼错路径（第 43 条，`refs/heads` 被吃掉）；
  ② **当日文件在我们采集的时刻还不存在**——本仓库的文件是按日新建的 0 字节占位，创建时刻晚于 21:05 的采集点，
  所以「文件现在在、当时 404」。区分方法：**先看 `git/trees` 里文件在不在、size 是不是 0**，
  文件在而 size=0 → 上游空壳；文件不在才轮到怀疑自己拼的地址。
- **处理**：不改代码。0 字节是上游事实，`--keep-dead`、放宽探测、加镜像都救不回来；
  该仓库质量分会自然衰减，不影响当晚其他来源。上游若恢复（size 回到 688KB 级），下一轮采集自动接回。
- **口诀**：**404 不一定是自己的 bug，先查 git tree 里文件在不在、size 是否为 0。**

## 56. 「CI 产物就绪」只看 `nodes_meta.date` 不够：跨零点补跑会把明天的日期提前写进来（2026-11-02 排查）

- **现象**：11-01 那次定时任务被调度器延迟到 11-02 02:20 才跑，`date +%F` 已经是 11-02，
  于是 `nodes_meta.date` 在 11-02 凌晨就变成了「今天」。按老判据（`date == date +%F`），
  当晚 22:00 的第一窗口会认为「CI 已就绪」直接开工——探的是**凌晨那批**，而这批恰好漏掉
  当天新更的仓库（那次日志里「阶段1 发现 0 个候选」，全靠放宽 3 天才凑出候选）。
  症状极轻：不报错、不空转、产物看起来正常，只是数据比应有的旧一天。
- **根因**：判据用了一个**会被时间旅行污染的字段**。`date` 是「这批数据属于哪一天」，
  不是「这批数据是什么时候采的」；跨零点运行时两者必然错位。真正的就绪语义是
  「**今天 20:00 之后采的那一批**」。
- **修复**（2026-11-02）：判据收敛到一处 `src/publish_free_nodes.py: ci_ready_status()`：
  `date == 今天` **且** `generated_at >= 今天 20:00`（`CI_READY_AFTER`）。20:00 这个下限的取法：
  早于两条 cron（北京 21:05 / 21:20，留足启动余量），又晚于任何跨零点补跑，两边都不误伤。
  `--ci-status` 只读 JSON、不碰 git/网络，退出码 0/1 + 机器可读行 `CI_READY=1|0`；
  CI 的跳过判定与本地窗口的第 0.2 步都调它，**不允许再各写一份判据**。
- **教训**：凡是「等某个外部产物就绪」的地方，判据要落在**生成时刻**上，不要落在内容自带的日期字段上；
  日期字段由跑它的机器算，而机器的时钟会因为延迟而跨天。同类风险：`Docs/summary.json` 的 `date`
  也是这类字段，`window_gate.py` 依赖它，所以第三窗口必须显式传 `--date <采集日>`（known-issues 37）。
- **教训二（加备份 cron 时的陷阱）**：守卫是「先到先采」，所以**备份必须比主 cron 更晚**。
  第一版把备份放在 20:20（主 cron 21:05 之前），结果是备份每天成功、主 cron 每天被跳过，
  每晚固定使用早 45 分钟的数据——20:20~21:05 之间更新当日文件的仓库会**系统性**漏掉。
  最终落在 21:05（主）+ 21:20（备份）：只隔 15 分钟对「整体延迟数小时」帮助有限，
  那种情况交给本地窗口的 `ci_dispatch.py`（`workflow_dispatch` 不看调度队列）。

## 57. 调度器拖过零点时，「今天 20:00」还在未来：两条 cron 必定重复采集，后一条推送失败（2026-11-03 第一窗口）

- **现象**：11-02 那天两条 cron（北京 21:05 主 / 21:20 备份）都被拖到 **11-03 凌晨**才跑：
  备份 run#3 `06:15:23 → 06:30:50` success，主 run#4 `06:30:53 → 06:46:28` **failure**，
  失败步骤是「提交采集产物」（`采集` 那一步是 success，说明它**又采了一遍**）。
  数据没丢（run#3 已推上 `generated_at=06:30:17 / date=2026-11-03`），但白烧 11 分钟 runner，
  且仓库 Actions 页面挂一个红叉——连续两晚都这样，红叉多了就没人看得见真正的事故。
- **根因**：`ci_ready_status()` 的判据是 `date == 今天 且 generated_at >= 今天 20:00`。
  这个 20:00 是**当天晚间**的口径。凌晨 06:31 跑守卫时，「今天 20:00」是 13.5 小时之后的未来，
  于是**刚推上去的产物也永远判不就绪** ⇒ 后一条 cron 必然 skip=0 再采一遍 ⇒ 两个 run 都产出了
  同一批文件，「先到先推」的那条成功、后到的那条 non-fast-forward 失败。
  线程组（`concurrency`）没问题：run#4 的 job 确实等到 run#3 结束（22:30:50）才启动（22:30:53）。
  **坏的不是并发，是判据在「凌晨」这个时段结构性不可满足。**
- **证据**：本机对同一份产物直接跑 `--ci-status`，输出
  `CI_READY=0 —— 日期对但生成于 2026-11-03 06:30:17，早于 2026-11-03 20:00`。
  取证边界：失败步骤的日志取不到（logs 端点 401，本机 token 无 `actions:logs` 读权限），
  所以「提交步骤失败于 push 非快进」是**推断**（两个 run 写同一批文件 + 只有一条 push 能赢）；
  「守卫不就绪 → 重复采集」这一环是**确证**的（采集步骤 success 而当日产物已存在）。
  该 token 权限缺口一并记入 `Docs/review_logs.md`。
- **修复**（2026-11-03）：`ci_ready_status()` 增加一条**新鲜度豁免**
  `CI_FRESH_MINUTES = 90`：`generated_at` 距现在 ≤90 分钟即判就绪（打印 `CI_READY=1 —— 产物生成于 N 分钟前`）。
  20:00 下限**原样保留**——它是拒绝「隔夜残留」的唯一屏障，隔夜至少 8 小时以上，绝不会落进 90 分钟窗口。
- **单点回归**（合成 `nodes_meta.json`，6 例全 PASS）：刚生成 → 就绪；今天 20:30 → 就绪（走 20:00 分支）；
  今天 02:35 → **不就绪**（跨零点残留仍被拒，这是本次修复最容易踩坏的一条）；昨天 22:06 → 不就绪；
  `after=23:59` 时刚生成 → 就绪（走新鲜度分支）；`after=23:59` 时 180 分钟前 → 不就绪。
- **教训**：判据里出现**绝对钟点**（「今天 20:00」）时，先问一句「在什么时段这个钟点还没到」。
  凡是「同一轮产物被两条触发路径共用」的设计，判据必须在**任何时刻**都自洽：
  用相对时间（新鲜度）+ 绝对钟点（拒绝隔夜）两条一起判，任一条满足即可，比只留绝对钟点稳。

## 58. 「cron 不派发」有两层：平台稳定拖后 5~9 小时 + 排队 run 检出的是「事件那一刻」的旧提交（2026-11-04 排查）

- **现象**：连续 4 天，北京 21:05 / 21:20 两条 cron 到 22:00 一条 run 都没有（每晚靠
  `ci_dispatch.py` 手动触发，9~11 分钟才拿到产物）；而每天凌晨 02:20~06:20 又冒出**成对**的
  schedule run，后一条稳定失败在「提交采集产物」。
- **第一层（平台侧，确定不是配置问题）**：把 4 天的「应派发 → 实际 created_at」排开：

  | 应派发（UTC） | 实际 created（UTC） | 北京时刻 | 迟到 |
  |---|---|---|---|
  | 11-01 13:05 | 11-01 18:20:49 | 02:20 | +5h16m |
  | 11-02 13:05 | 11-02 22:15:20 | 06:15 | +9h10m |
  | 11-02 13:20 | 11-02 22:19:31 | 06:19 | +8h59m |
  | 11-03 13:05 | 11-03 20:00:18 | 04:00 | +6h55m |
  | 11-03 13:20 | 11-03 20:07:04 | 04:07 | +6h47m |

  全部落在 **18:20Z~22:19Z 这条窄带**里，与目标时刻无关；`created_at` 与 `run_started_at`
  同秒（run 41708508135 两者都是 20:00:18Z，job 20:00:21Z 启动）⇒ 延迟发生在**调度器出队**，
  不是 runner 排队、也不是 `concurrency`。同期 `actions/permissions` = enabled/allowed=all、
  workflow `state=active`、`default_branch=master`、`fork=false`、仓库 public、
  `ci_dispatch.py --check` 用不存在的 ref 换到 422 ⇒ YAML / 分支 / 权限 / 配额全部无罪；
  githubstatus 这几日也没有 Actions 事故。**结论：`schedule` 被平台稳定拖后 5~9 小时，
  「21:05 有产物」靠 cron 做不到，只能靠 workflow_dispatch。**
- **第二层（我们自己的 bug，才是不停冒红叉的元凶）**：`concurrency` 只保证「后一条等前一条跑完」，
  但 `actions/checkout` 默认按**事件里带的 sha** 检出——排队后才启动的 run 拿到的是
  「事件那一刻」的提交，前一条 run 刚推上去的产物它**看不见**，于是守卫看到的是隔夜的
  `nodes_meta`（`date` 不是今天）→ 判不就绪 → 重复采集 11 分钟 → `git push` 非快进失败。
  **决定性证据**：11-03 那对 run 里，第 57 条的新鲜度豁免（`CI_FRESH_MINUTES`）当时已经在
  被检出的代码里（失败 run 41709562786 的 `head_sha=351b590`，是 11-03 22:48 发布提交的后继），
  守卫仍然 `skip=0` ⇒ 第 57 条的「20:00 下限在凌晨不可满足」只解释了**更早那晚**的成因，
  修掉它并没有修掉红叉。
- **修复**（`.github/workflows/collect.yml` 三处）：
  1. 检出加 `ref: ${{ github.ref_name }}`：传分支名时 checkout 会在 run 启动时重新 fetch
     分支尖端，等于总是拿到最新提交（不再用事件 sha）；
  2. 跳过判定改成**只认远端**：`git fetch --depth=1 origin +refs/heads/master:refs/remotes/origin/master`
     → `git show origin/master:free-nodes/nodes/nodes_meta.json` 落到 `$RUNNER_TEMP/ci-prod/nodes/`
     → `publish_free_nodes.py --ci-status --workspace "$RUNNER_TEMP" --dir ci-prod`。
     判据仍然只有 `ci_ready_status()` 一处实现，只是把「远端那份」喂给它。因为 `concurrency`
     是串行的，前一条 run 必然已经 push 完，这一条必然看得见 ⇒ 排队 run 一律 `skip=1`；
  3. 提交步骤：`git push` 被拒时先问「远端有没有今天的产物」，有就 `::warning::` 不判失败
     （数据没丢，别再挂红叉），没有才 `::error::` + `exit 1`。
- **验证**（都在本地做，不占 CI 配额）：浅克隆里原样跑守卫脚本 → 取到 `origin/master` 的
  nodes_meta（1164103 字节）、打印 `CI_READY=0`、写 `skip=0`、步骤退出码 0；
  `--ci-status --workspace <tmp> --dir ci-prod` 三分支回归：真实产物（昨天）→ 1、
  伪造「今天 20:30」→ 0、产物缺失 → 1；YAML 解析通过（两触发、6 个 step 顺序正确）。
- **另一条腿（把触发变成确定事件）**：新增 **21:05 的本地定时任务「免费节点·CI 采集触发」**，
  只跑 `ci_dispatch.py --wait 900`（`workflow_dispatch` 不看调度队列，9~11 分钟出全套产物）。
  这样 22:00 主窗口一开窗就是 `CI_READY=1`，省掉每晚约 10 分钟等待；本机没开机时，
  22:00 主窗口原有的「不就绪就 dispatch」分支照旧兜底。
- **教训**：`concurrency` 只解决「同时跑」，不解决「拿着过期快照跑」。凡是「判据读工作区文件、
  而工作区由并发方写入」的设计，判据必须读**共享事实源（远端/上游）**，不能读本地副本。
  另外：「昨晚修了 A，今晚还报同样症状」时，先证明 A 的修复**在被检出的那份代码里**，
  再谈是不是 A 没修对——否则会沿着旧结论反复加固一个不是元凶的地方。

## 59. 质量闸门的 7 天有效期被「池内复测」废掉：被跳过的仓库每天仍刷新 `last_tested`（2026-11-04 第一窗口）

- **现象**：`2026-11-04` 的 CI 原始量 93763，比前一日 119663 少 21%，去重后只少 5%
  （12274 vs 12916）。查采集日志，最大量源 `sakha1370/OpenRay`（历史累计 128877 条、日均约 1.9 万）
  当天记录是「质量过低跳过」，一条没采。
- **矛盾点**：它明明被跳过了，`seed_repos.json` 里却是 `last_tested = 2026-11-04`（今天），
  而 `last_collected = 2026-11-03`（真正采集的最后一天）。两个日期差一天，正是缺陷入口。
- **根因**：`is_known_bad_repo()` 用 `today - last_tested <= 7` 判有效期，但 `last_tested` 由
  `update_repo_quality()` 无条件写成当天。被跳过的仓库不再采集，可它的旧节点还留在 `nodes/pool/` 里，
  `test_nodes.py` 的「池内复测」每天照样测它们并把仓库归属算进来 —— OpenRay 当天就是这么拿到
  `tested=2` 的（Barabama 11 条、VPN-Subcription-Links 类似）。于是 `today - last_tested == 0` 天天成立，
  **7 天有效期永远到不了**，第 53 条修好的「单向门」从池内复测这条侧路再次闭合。
  一旦 OpenRay 复活，也永远不会被发现（它连被重新采集的机会都没有）。
- **修复**：新增 `_bad_repo_anchor(entry)`，有效期起算点改成
  `max(last_collected, quality_history 里样本量 ≥ min_tests 的最近一次实测日)`：
  1. `last_collected` 只在真的采到节点时写，跳过当天不前进（已用 OpenRay 当天两个日期差验证）；
  2. 样本量 < 20 的复测「既不足以判死，也不足以延长封杀」，不参与起算；
  3. 两者都缺时回落 `last_tested`，仍缺则不封杀（沿用第 53 条「宁可多花配额，不可永久误杀」）。
  同时把 `7` 提成常量 `BAD_REPO_TTL_DAYS`，跳过日志从「最后实测 X」改为「机会起算 X，有效期 7 天」，
  下次复盘能直接看到到期日。
- **验证**：新增 10 例单点回归全 PASS（`/tmp/_reg_58.py` 口径，含 4 个关键反例）：
  ① OpenRay 真实数据（可信实测 1 天前、`last_tested` 今天）仍然跳过 —— 今天的封杀是**对的**；
  ② 同款仓库若可信实测已 8 天前、且这 8 天只被小样本刷新 `last_tested` → 必须放行（这就是修复点）；
  ③ 7 天整跳过 / 8 天放行边界；④ 样本 <20 不跳；⑤ 有可用节点不跳；⑥ 老条目无 history 回落。
  真实清单复核：今晚跳过名单 12 个，新旧判据**完全一致**（行为不变），但每个仓库现在都有明确到期日
  （`free18/v2ray`、`ovmvo/FreeSub`、`gslege/CloudflareIP` 2026-11-06；`OpenRay` 2026-11-11；
  `Hidashimora` 2026-11-12），不再无限期封杀。
- **教训**：给「跳过」加的豁免机制，必须验证**跳过的那个动作本身不会把豁免的时钟推走**。
  只要豁免依赖的字段会被「与被豁免行为无关的路径」写入，读它就必须先问一句「这条路径今天执行过吗」。
  另外：`tested/ok` 是**跨来源混合**的（真实采集 + 池内复测），任何拿它当「本仓健康度唯一依据」的
  判据，都要先剔除小样本，否则复测会污染结论。

## 60. crashgfw 的「下载失败」不是 README 抖动，是 CI 出口到第三方订阅域不可达（2026-11-06 第一窗口）

- **现象**：`crashgfw/free-airport-nodes` 连续三晚（11-03、11-05、11-06）整仓 0 条，日志一律记
  「下载失败（URLError）」，`health_check` 报「高贡献仓库本次 0 条（历史 2220 条）」。11-04 正常。
- **昨日结论不成立**：11-05 的复盘写的是「用镜像实取 README 200/6076B ⇒ 链接有效，CI 侧瞬时失败」。
  本次逐层拆开才看清：**README 根本没失败**——采集日志里该仓库出现在「README 订阅链接」段，
  写着「声明 10 个 → 提取 0 条」。README 读到了、链接也解析出来了，失败在**下载这 10 个链接**。
  「README 能取到」完全不能证明「订阅链接能取到」，它们是两个不同的主机。
- **根因**：这 10 个链接全部指向第三方订阅站 `ndxy.fn0821.xyz`（形如 `/nodes/<md5>`），
  不是 GitHub 域名。本机实取 **200 / 660B**，base64 解出是真实 trojan 节点（每文件约 10 条），
  说明订阅**活着**；而 CI（Azure 出口）三天里对该域整批失败 ⇒ 属**出口位置限制**
  （机场面板常只放行中国大陆出口），与第 50 条「CI 出口是数据中心 IP」同一类，不是代码缺陷。
- **代价评估（决定不修的依据）**：满打满算 10 × 10 ≈ 100 条原始节点，占当日 11453 条的 0.9%，
  去重后与四大源（SoliSpirit 23205 / barry-far 22407 / NiREvil 11272 / 0xRadikal 8814）完全不在一个量级。
  要保住它只能在第一窗口（本机）额外下载该域并合流，等于给「probe-only 只做本地 TCP 握手」这条边界
  开个下载口子，架构代价远大于收益 ⇒ **不改代码**，按已知的出口限制接受。
- **未证实的放大机制（不要再凭空归因）**：`fetch_url_text()` 里 `_HOST_DIRECT_BAD` 会在**第一条**
  外链直连失败后就把整域标记为「直连不可用」，剩下 9 条直接走通道；CI 里没有通道，于是整仓必 0。
  若首条失败只是瞬时超时，这一条就会放大成整仓归零。但**本次拿不到 CI 作业日志**
  （`/actions/jobs/{id}/logs` 仍返回 401，token 缺 `actions:logs` 读权限，与 11-03 同），
  无法区分「该域从 Azure 整体不可达」还是「首条超时后被放大」，故**只记观察、不改判据**。
  要证实需先补 token 权限。
- **教训**：「仓库 0 条」的归因必须落到**具体是哪一层失败**（README / 链接解析 / 链接下载 / 解析节点）。
  凭「某个 URL 我能打开」就去否定「下载失败」是错的——同一个仓库里 README 和订阅链接可以是两台主机、
  两条完全不同的可达性。同理，日志里「下载失败」这个词把这两种成因压成了一句话，复盘时必须回原文拆。
- **顺带确认（时间代价可接受）**：这 10 条失败大约吃掉该仓库 80% 的单仓预算（约 80s），
  并未挤压其它仓库——当日 CI 总耗时 432s，预算 1500s，且 80 个仓库全部走到（report 口径 80/80）。
  所以「为了省时间而给同域连续失败加短路」在这里没有收益，不做。
- **2026-11-16 复核（同一成因，且这次是「四个仓库 = 一份内容」）**：今晚 `crashgfw/free-airport-nodes`、
  `VoroninaYanina/free-nodes`、`hysteria350/free-jichang`、`free-proxy-nodes/free-nodes` 四个仓库
  同时记「声明 6 个 → 提取 0 条」，`health_check` 因此报「4 个高贡献仓库本次 0 条（历史 7096/3292/3028/792）」。
  逐仓取 README 原文化验：四个仓库的外链域名分布**完全同形**（`ndxy.fn0821.xyz` 17 条 + `docs.proxyguide.org` 10 条
  + `f2.st0103.top` 5~7 条），说明它们是**同一个机场面板的镜像仓库**，不是四个独立量源。
  实据还有一条更硬的：历史上这四个仓库每次的提取数**都恰好是 264 条**——同一份订阅被四个 README 各抄一遍。
  本机直取 `ndxy.fn0821.xyz/nodes/<md5>` **6/6 全 200 / 13552B**（`fetch_url_text` 全链路同样 6/6 成功），
  而 CI（Azure）整批失败 ⇒ 与本文原结论一致，属出口限制，**不是代码缺陷，本次同样不改代码**。
- **由此得到的新判断（下一轮照着看，别再逐个仓库当独立故障查）**：`health_check` 的「高贡献仓库本次 0 条」
  在镜像仓库场景会**按仓库数放大**：一份 264 条的内容被记成 14208 条历史贡献、4 个「高贡献仓库」。
  真实损失只是 264 条原始节点（占当日 29411 的 0.9%），可用面历史上也只有个位数
  （`VoroninaYanina` 昨日 7/32）。所以要动它的理由比原文更弱，**继续保持不修**。
  若以后要收紧告警信噪比，方向是「按外链主域名聚合后再判高贡献」，但需要先把 repo→README 域名落盘，
  属独立改造，不要在夜间窗口顺手改。
- **2026-11-22 复核（第三个域，同一个机制：`clash-s/clash-s.github.io` 连续两晚 0 条）**：
  `health_check` 报「高贡献仓库本次 0 条（历史 626 条，解析不到节点）」，采集日志「声明 2 个 → 提取 0 条」。
  两个链接指向 `sfdr.zaixianyouxi.dpdns.org/uploads/2026/11/20261122.{yaml,txt}`（URL 里就是当天日期，
  不存在「日期不符被跳过」）。本机直取 **200 / 81609B(yaml) + 19738B(txt)**，再拿仓库自己的
  `extract_text_into()` 解析同一份内容得 **104 + 105 = 209 条**（vless 为主）⇒ **解析器无缺陷**，
  CI 侧拿到的是另一份内容（datacenter IP 被该域拦成 HTML/空壳，与本文原结论同因）。
  **判别方法可复用**：日志只要说「已下载但解析不到」，就在本机取同一 URL 并用 `extract_text_into()` 回归——
  能出节点即出口问题，出 0 条才是格式/解析问题。本次历史贡献 626 条（0.6% 量级）⇒ 同样**不改代码**。
- **2026-11-23 订正（上面这条结论错了，真因是链接筛选层的日期误解析）**：所谓「不存在日期不符被跳过」不成立。
  当晚 README 实际声明 **3 个**订阅链接（`.yaml/.txt/.json`），而 CI 日志写「声明 **2** 个」——那 2 个是
  `install.appcenter.ms/...clashx` 与 `play.google.com/...psiphon3` 两个**应用商店链接**，三个真订阅全在
  链接筛选阶段被 `date_skipped` 丢掉了：`2026/11/20261122` 被 `DATE_TOKEN_RE` 切成 `2026-11-20`，
  差 3 天 ⇒ tolerance=0 全砍。所以「下载的是另一份内容」这个推断不成立，CI 根本没下载那三个文件；
  本机 `extract_text_into()` 出 209 条只能证明**内容→节点**没问题，证明不了**链接被选中**。
  详见第 73 条（已修）。教训：`extract_text_into()` 回归只能排除「解析」这一层，**还要先看日志里的
  「声明 N 个」与 README 里真订阅数是否一致**——不一致就是筛选层丢了，别再往下猜出口。

## 61. `window_gate` 只信 summary 内容不信日期：本地连续几晚没跑，闸门会一直回 done（2026-11-13 第二窗口）

- **现象**：11-13 09:26 第二窗口按规程先跑闸门，输出
  「采集日 2026-11-10（生成于 2026-11-10 22:35:35）… GATE: done」，而当天实际采集日是 11-13。
  照 done 走就等于「今晚已跑完，跳过」——但本地 11-11、11-12 两晚**根本没跑过验证**。
- **取证**：① 远端 CI 一直正常，`038324c`(11-11)、`6f409a1`(11-12)、`a75934c`/`f80af2c`(11-13) 四次采集提交都在；
  ② 本地 `_test_20261111.log` / `_test_20261112.log` 不存在（最新是 `_test_20261110.log`）⇒ 是**本机没跑**，不是 CI 停摆；
  ③ 本地 `Docs/summary.json`、`nodes/available_*` 的 mtime 全停在 11-10 22:3x，
  而 `--sync-only` 同步到 `f80af2c` 后 summary **仍然是 11-10**——因为 summary 是**本地验证**的产物，CI 不产出它。
- **根因**：`window_gate._core_done()` 只看 `partial/exhausted/tested`，`main()` 只在显式给了 `--date` 时才校验日期。
  而三窗口 prompt 里给的闸门命令**都没带 `--date`**，于是「summary 是哪天的」从来不参与判定。
  后果不是单次误判而是**永久空转**：机器休眠/窗口没触发过一晚，第二天起每天都拿同一份旧 summary 回 done，
  订阅跟着一起停在旧日期（本次订阅实际停在 11-10 三天），而且不会有任何报错。
- **修法**（`src/window_gate.py`）：没给 `--date` 时按本机时钟判新鲜度——
  summary 日期 == 今天 → 认可；== 昨天且当前 < 06:00 → 认可（01:30 那次跨零点窗口处理的就是前一天）；
  其它一律 `GATE: continue` 并打印「已过期 N 天（本地验证没跑）」。显式 `--date` 的行为不变（严格相等）。
  容忍「昨天」只在凌晨时段生效，是为了不把「22:00 窗口拿昨天的 summary 判 done」也放过去。
- **回归**：纯函数 6 例（今天/昨天凌晨/昨天 22:00/三天前/空日期）+ CLI 7 例（今天达标→0、今天 partial→1、
  三天前达标→**1（本次修的坑）**、`--date` 不符→1、`--date` 相符→0、无 summary→1、坏 JSON→1）全绿；
  真实仓库上跑同一条命令，输出由 `GATE: done` 变为
  「summary 停在 2026-11-10，已过期 3 天（本地验证没跑）→ GATE: continue」。
- **教训**：**判「跑没跑完」必须先判「是不是今天的数据」**。任何读 summary 的自动化都要自带日期校验，
  不能依赖调用方记得传 `--date`——漏传时默认值必须是「保守（continue）」，不能是「乐观（done）」。

## 62. 单仓产量上限在并发下超发 17 倍：一个聚合站 69.6 万条把探测拖长 5 倍（2026-11-13 补跑）

- **现象**：CI 产物 `total=117770`（前一晚 9568），探测 117,760 条耗时 **490s**（往常约 90s）；
  采集日志单仓明细出现 `rtwo2/FastNodes：696108 条`、`MustafaBaqer/VestraNet-Nodes：18289 条`。
- **根因**：`collect_from_readme` 的上限判断写在「**开始下一个链接**」处（`counter["n"] >= max_nodes`），
  但 links 是 4 并发下载、解析在锁外完成——一个仓库放 4 条各约 17 万条的大文件时，4 个 worker 会同时解析完，
  `counter` 一次性冲到 69.6 万，默认上限 4 万形同虚设（超发 17 倍）。
- **修复**：解析结果在锁内按 `remain = max_nodes - counter["n"]` 截断后再并入 records，
  超出的部分记 `超出单仓上限`；上限判断本身保留（提前放弃后续链接）。
- **回归**：8 链接 × 1 万条、`max_nodes=40000` → 旧代码 80000 条，新代码**精确 40000**。
- **教训**：并发 + 「先判断后执行」的配额必然超发；配额截断只能发生在**写入点**，不能只做前置检查。

## 63. 单仓库垄断取样：一个聚合站占 90% 样本，可用数 24/55 塌到 5/7（2026-11-13 补跑）

- **现象**：v2ray 第一轮 2504 个样本里 2254 个（90%）来自 `rtwo2/FastNodes`，可用 5（往常 24）；
  xray 1284/1371 同源，可用 7（往常 55）；clash 3、singbox 1，合计 16（往常 157）。
- **根因**：取样顺序按「仓库实测可用率」降序，**未实测仓库用 `RATE_PRIOR=0.25` 的先验**，
  于是一个新出现的聚合站（先验 25%）排在实测 14%~21% 的老仓库之前；它一家有 11.7 万条，
  其余仓库只有几百条，样本被它吃光。第 62 条的超发正是它的放大器。
- **修复**：新增 `limit_per_repo()`——单仓最多占样本 `15%`（不少于 30 条），**只限制谁进样本、不改排序口径**；
  仓库数不足填满样本时按原顺序回补，保证测试量不缩水。
- **回归**：10 仓×500/上限 1200 → 每仓 ≤180；agg 9000 条 + 21 仓×300/上限 2500 → agg 恰 375 条、样本 2500 无重复。
- **真实数据验证**（同日 `--resume-tested --time-budget 1200` 补测）：xray 15/1200 = 1.25%（上一轮 0.5%）、
  clash 9/1248 = 0.72%（上一轮 0.13%）、singbox 5/1440 = 0.35%（0.06%）、v2ray 2/1392 = 0.14%（仍低）；
  合计可用 16 → **47**。⇒ 配额确实把预算还给了质量仓库，但**今日源池本身偏弱**（v2ray 未回升），
  不能把 157→16 全算在取样上：这是「源池差 + 取样被垄断」两个因素叠加。
- **教训**：任何「按分数取前 N」的取样，只要有单一来源能贡献 10 倍于他人的量，就一定要加**单源配额**；
  否则排序再合理，样本也会被一家占满。

## 64. 带宽测速连续两天全 0：Cloudflare 测速端点对 urllib 默认 UA 直接 403（2026-11-13 第一窗口）

- **现象**：2026-11-11 上线带宽测试后，连续两晚 77 个样本（每内核 `--bw-max 20`）
  **没有一条拿到数值**，`nodes/available_nodes.json` 的 `bw_mbps` 全是 `null`，
  `Docs/available_nodes.md` 带宽列全是 `-`。汇总里只有 `bw: {tested: 20, ok: 0, median: None}`。
- **误判纠正**：11-11 记的是「2MB 全部超时，考虑降到 512KB」——**错**。昨晚日志里的 77 条 `[bw]` 失败原因
  逐条统计为：**403 Forbidden 73 条**、SSL EOF 3 条、连接重置 1 条，**没有一条是超时**。
  两天的「全 0」不是慢，是被目标站拒了。
- **根因**：`_download_bandwidth()` 用 `urllib.request.build_opener(...).open(url)` 直接发请求，
  没有设 `User-Agent`，urllib 默认发 `Python-urllib/3.13`；`speed.cloudflare.com/__down` 对该 UA
  直接回 403。本机对照实验（同一 URL、同一时刻）：
  默认 UA → `HTTPError 403`（0.95s）；浏览器 UA → `200`、200000 字节（1.82s）。
  延迟测试用的 gstatic/api.github.com/cdn-cgi/trace 不校验 UA，所以只有带宽这一列全灭，很容易被漏看。
- **修复**（`src/test_nodes.py`）：新增 `DEFAULT_BW_UA`（Chrome 131 UA 串），`_download_bandwidth` 改为
  `urllib.request.Request(url, headers={"User-Agent": DEFAULT_BW_UA, "Accept": "*/*"})` 再交给 opener。
  只动带宽下载这一步，延迟/多目标的请求保持原样（改 UA 会改可用性口径，不能顺手改）。
- **回归**（`debug/bw_ua_regression.py`，真实节点 v2ray @ 202.50.253.54:19999）：
  旧行为 `HTTPError 403`（8.2s）；新实现 `{'ok': True, 'mbps': 0.26, 'bytes': 720896, 'secs': 21.98, 'err': '超时截断'}`。
  即 2MB 在 0.26Mbps 的节点上 15s 只能下 0.7MB，`ok=True` 且 mbps 按「已下载字节/已用时」计算，数值仍可用。
- **教训**：① 「全部失败」先按**失败原因分类**，别按第一印象归因（超时 ≠ 被拒，前者调参、后者改请求头）；
  ② 新增的外部探测端点，第一次上线就要抓一条原始响应码；③ 任何走 `urllib` 访问 CDN 的请求都带浏览器 UA，
  否则会被 WAF 静默拒掉，且错误长得和「网络慢」一模一样。

## 65. 第 2/3 窗口长期空转：把「要不要开后续窗口」的判定权收归第一窗口（2026-11-14）

- **现象**：三窗口接力是 2026-10-27 为「首窗跑不完」设计的兜底。10-28 把口径改成
  3s / 24 并发 / 不复测后，首窗稳定在 **31.8~41.1 分钟**跑完四内核；
  2026-11-01~11-13 连续 13 晚 `GATE: done`，第二窗口记忆里连续 12 晚写着
  「本窗口没跑验证」，第三窗口同期每夜都是「未占用验证资源」。两个窗口每天仍被平台唤起、
  各跑一次闸门与 git 检查，纯空转；而真正需要它们的夜晚（首窗被 90 分钟强杀）近一个月一次都没有。
- **用户口径**：「最近一段时间都用不到第 2、第 3 窗口就关掉，以后遇到执行时间不够再开启；
  把要不要开启的开关逻辑固定在本窗口中控制」。关键是**判定只能发生在第一窗口**——
  若让第 2/3 窗口各自判断，会出现「第二窗口认为跑完了、第三窗口认为没跑完」的老问题（第 50 条闸门四分支）。
- **实现**（`src/window_gate.py`，状态文件 `Docs/window_switch.json`）：
  - `--first-window`（唯一写开关）：跑原有闸门 → 把今晚 `{date, gate, elapsed_min, pending}` 记入 history
    → 决策 → 输出 `SWITCH: on|off` 与 `SWITCH_ACTION: pause|resume|keep`。主窗口 prompt 每晚按
    `SWITCH_ACTION` 用 `automation_update` **只改**两个 automation 的 status（幂等对齐）。
  - **关闭**：最近 7 个**有运行的夜晚**（不要求日历连续，机器离线的空档不算）全部 done
    且每晚耗时 ≤50 分钟。用 `Docs/summary.json` 新增的 `elapsed_min` 字段判定，不解析 md 文本。
  - **立即开启**（当夜生效）：`GATE: continue` / 有 pending 内核 / 耗时 >50 分钟 /
    开关 off 但主窗口断档 ≥2 天（fail-safe）。
  - `--check-switch` 与**不带任何开关的旧闸门命令**都先读开关：off 直接打印
    `GATE: done（第 2/3 窗口已停用…）` 退出 0。所以第二/三窗口的 prompt 一行都不用改，
    即使平台状态漂移、窗口被误触发也不会空转验证。
  - `--backfill` 一次性从 `Docs/summary.md` 回填近 7 晚，避免「上线后还要空等 7 天才能关」。
- **回归**：构造 6 个临时目录覆盖 ① 单晚达标维持 on ② 连续 7 晚达标 → off/pause
  ③ 今晚 continue → on/resume ④ 耗时 70min → on/resume ⑤ 开关 off 正常跳过
  ⑥ 主窗口断档 → 自动恢复；并验证默认旧命令在 off 下返回 0、在 on 下照常跑闸门。
- **踩过的两个坑**：① history 若用 `summary.date` 当「运行日」，summary 过期时最后记录会是几天前，
  fail-safe 会把「今晚没跑完」误报成「主窗口断档」——改用 `datetime.now()` 的运行日；
  ② fail-safe 的理由会覆盖当晚首要原因，改成追加而非覆盖，汇报才看得出真正触发点。
- **教训**：① 「兜底窗口」用不上就该自动停，但停之前要留一条**当晚就能自动恢复**的路径，
  否则下次真需要时没人开；② 状态要落在随发布入库的文件里（可复盘），不能只靠平台配置；
  ③ 让旧命令自动读开关，比逐个改三个 prompt 更抗漂移；④ 仍有边界：若第一窗口自己连续多晚没运行，
  三个窗口会一起停摆，需手动恢复或跑一次 `--check-switch`（写在 `Docs/quota.md` 第五节）。
- **关联**：第 36 条（90 分钟硬上限）、第 37 条（多窗口续跑）、第 50 条（闸门四分支）、
  第 61 条（summary 新鲜度校验）。上限调整规则另见 `Docs/quota.md`（用户同日拍板「按现状运行」）。

## 66. 11-11 架构改造上线后流程文档没跟上：代码入库 ≠ 口径已同步（2026-11-14 补齐）

- **现象**：2026-11-11 的架构改造（仓库地址池 + 评分 + 去重登记多仓库 + 三步测试 + 弹性测试量）
  代码已全部入库，11-13 夜间真实跑出了 `Docs/available_nodes.md`、`nodes/available_nodes.json`、
  `Docs/repo_yield.md`，带宽 403 也修了（第 64 条）。但 `Skills/free-nodes-collector/SKILL.md`
  里 `repo_pool` / `仓库池` / `三步` / `带宽` / `弹性` / `available_nodes` 关键词命中数**全为 0**，
  `CHANGELOGS.md` 没有 11-11 小节，知识库没有对应的改造条目。
- **根因**：改造当晚端到端验证跑到最后一步时会话被网络错误（502）打断，收尾的文档同步没执行；
  而代码改动被后续几晚的日常发布**顺带提交**了，`git status` 干净、产物也在，
  从仓库状态完全看不出流程文档缺了一块。三个窗口的 prompt 第一句都写着「按 SKILL.md 的流程执行」，
  agent 因此看不到仓库池、评分、三步测试和带宽口径，排查时容易把新产物当成多余文件。
- **修复**（2026-11-14）：SKILL.md 新增「2026-11-11 架构改造」节（CI 侧仓库池/评分/去重登记 +
  本机侧三步测试 + 弹性 + 产物清单）；`CHANGELOGS.md` 补记 11-11 小节；
  `Docs/quota.md` 列出改造后的全部现行上限与调整顺序；本条入知识库。
  **没有改任何代码或参数**——代码在 11-13 已验证可用。
- **教训**：① 架构改造的收尾清单要把「代码入库」和「流程文档同步」分开验收，
  前者会被日常发布自动完成、后者不会；② 长任务被中断后，恢复时先核对「产物 + 文档 + 变更日志」
  三件套，别只看 git 是否干净；③ 无人值守窗口引用了哪个文档，那个文档就是必须同步的事实来源。

## 67. 单仓配额的「余量回补」把配额吃了回去：日志写 375 条，实际 1105 条（2026-11-14 第一窗口）

- **现象**：`Docs/summary.json` 里日志写「单仓上限 375 条」（`cap_eff * MAX_REPO_SHARE`），
  但 `nodes/tested_state.json` 按仓库归属统计，v2ray 的 2514 条测试里有 **1105 条（44%）来自
  `rtwo2/FastNodes`**，xray 24%、clash 30%、singbox 27%。三个可用率 0.0~0.2% 的聚合仓
  （rtwo2/FastNodes、asgharkapk/Sub-Config-Extractor、10Dream/sub-mod）合计吃掉
  **62.6%（5174/8269）** 的当晚测试预算，四核可用数只有 15/11/12/12。
- **根因**：`limit_per_repo()`（`src/test_nodes.py`）的配额主循环是对的，但**回补段**按
  `ordered` 的原顺序补齐：`for n in ordered: if id(n) in taken: continue`。当候选池被少数超大
  聚合仓垄断（当晚可达池 rtwo2 6699 / asgharkapk 3326 / 10Dream 1369，占 92%），
  配额主循环只填到 ~1770 条就无人可填，剩下 730 个名额又按头部顺序回到 rtwo2 ⇒ 配额形同虚设。
  单点复现：用当晚真实仓库比例构造 8444 条候选，`limit_per_repo(ordered, 2500)` 得
  rtwo2 **1088** 条，与实测 1105 条吻合。
- **修复**（2026-11-14）：回补改为**按仓库轮转**——先按仓库分组（组内保持原顺序），再一圈一圈
  各取一条，直到填满 cap。同一复现输入下 rtwo2 由 1088 → **613**，另两个大仓 375 → 613
  （余量在超出配额的大仓之间均分，而不是全给排第一的那个）。日志措辞由「单仓上限」改为
  「单仓配额 … 条，余量按仓库轮转回补」，避免日志与实际不符。
  回归 4 例全 PASS：双仓候选 100 取 250 → 100（仍填满）；候选 80 取 250 → 80；
  10 仓取 300 → 300 且单仓最大 30；无 `repo` 字段 400 取 300 → 300 不崩。
- **教训**：① 「保底填满」和「单仓配额」是两个互相拉扯的目标，回补路径必须也用同一套公平规则，
  否则配额只在候选充足时有效、在候选垄断（正是最需要它的时候）失效；
  ② 配额类修复不能只看主循环的单测，必须用**真实仓库分布**跑一遍端到端取样数；
  ③ 日志里印出的限额如果和实际行为不符，等于把缺陷藏起来——修复时同步改措辞。

## 68. push 退出码 0 却说「Everything up-to-date」：远端 ref 陈旧会把「没发布」写成「发布成功」（2026-11-18 第一窗口）

- **现象**：2026-11-17 第一窗口发布，第 1 轮自建通道（xray @ 202.50.253.81）的 push 产出末行是
  `Everything up-to-date`，换节点第 2 轮（v2ray @ 202.50.253.54）才真正推上去（`d748ed4`）。
  当时脚本把非 0 退出码当失败重试，侥幸没出事；但**同样的「陈旧 ref 广告」若以退出码 0 出现**，
  `do_push()` 会当成功、`clear_pending()` 清掉待推状态，远端永远拿不到当晚订阅，而日志写着
  「推送成功」——比失败更糟，因为没人会去补推。
- **根因**：`git push` 的成败只看退出码。走自建通道时链路上可能拿到**陈旧的远端 ref 广告**，
  git 据此认为本地已是最新，直接回 `Everything up-to-date` 并以 0 退出，而
  `rev-list --count origin/<branch>..HEAD` 其实还大于 0。
- **修复**：新增 `push_landed()`，退出码 0 之后**再取一次事实**——只在文案命中 `up-to-date`
  （含中文「一切都是最新的」）**且** `origin/<branch>..HEAD` 仍领先时判「没真正推送」，
  由调用方换节点重试（`do_push` 的两处）或计入失败并写 pending（`push_with_retry`）。
  正常推送的产出是 `abcd1234..def5678  master -> master`，不含这两个词，**不受影响** ——
  这个短路条件很重要，否则「推成功但跟踪 ref 没更新」的反向误判会把成功当失败。
- **回归 4 例全 PASS**（临时仓库，不碰用户仓库）：陈旧 ref + 英文 up-to-date + 领先 1 → 判失败；
  中文文案同上；正常 ref 更新输出 → 判成功；ahead=0 + up-to-date → 判成功（本来就无需推送）。
- **教训**：**「发布成功」要验证结果，不是验证命令返回值**。凡是「幂等命令 + 通道可能撒谎」的组合，
  退出码只能证伪、不能证真，必须再取一次事实（远端 ref 是否已包含 HEAD）。

## 69. 「Everything up-to-date」连吃 4 轮：判据只看本地跟踪 ref，该问的是远端（2026-11-19 第一窗口）

- **现象**：11-18 发布前 4 轮全部报 `Everything up-to-date`、第 5 轮才成功（`89cd780`，事后用
  `api.github.com/commits/master` 核实远端 sha 一致）。每轮要重新起一个内核（约 30~45 秒），
  白花 2~3 分钟，而且**成功与失败看起来一样**——都是同一句文案。
- **根因**：第 68 条只解决了「退出码 0 + up-to-date 就当真成功」的**单向误判**，
  用的是 `rev-list --count origin/<branch>..HEAD > 0` 这一个判据。可 `origin/<branch>` 是**本地
  跟踪 ref**，走自建通道时它同样可能陈旧：远端早已收下提交，本地 ref 却还停在旧位，
  于是 `rev-list` 说「领先 N 个」，脚本判失败、换节点、再来一轮，直到某个节点碰巧给出
  新的 ref 广告才结束。**判据取错了事实来源**。
- **修复**：`push_landed()` 在「up-to-date 且本地看似领先」时再向远端求一次证 ——
  `git ls-remote --heads origin <branch>` 取远端 sha，与本地 `rev-parse HEAD` 相等即判**成功**
  （日志写明「本地跟踪 ref 陈旧，但远端已是 <sha>」）；不相等才判失败换节点。
  `ls-remote` 同样要出境，所以把它挪进 `do_push` 的 `try` 块（`finally` 一清 `GIT_PROXY` 就发不出去）。
- **回归 4 例全 PASS**（临时仓库）：正常推送文案 → True；up-to-date + 远端已含该提交（人为把跟踪
  ref 退回旧 sha，ahead=1）→ True；up-to-date 但远端确无该提交 → False；`ls-remote` 失败 → False（保守）。
- **教训**：**同一个「陈旧缓存」缺陷会以两个相反方向各咬一口**。第 68 条防的是「假成功」，
  这一条防的是「假失败」；两者都源于拿本地跟踪 ref 当远端事实。凡是能直问权威源的，
  就别拿缓存推断——多花一次 `ls-remote`（约 1 秒）胜过 4 轮换节点（2~3 分钟）。

## 70. 每晚给每个历史小节多一行空行：`known-issues.md` 的自检区块天天长胖（2026-11-19 第一窗口）

- **现象**：一次运行 `git diff Docs/known-issues.md` 是 34 增 40 删，**全是空行**，没有任何内容变化；
  文件里「### 2026-11-17 自检发现」这类老小节下面空行逐日递增。
- **根因**：`layout.append_issue()` 写小节时固定输出「标题 → 空行 → 正文」。读回来时
  `_split_self_check()` 从标题下一行开始收集正文，那行**格式空行**就进了 body 首行；
  再写一遍就成了两行，每晚 +1。原来只剥尾部空行（`while out[-1] 为空: pop`），没剥头部。
- **修复**：写入前对每个小节的 body 首尾空行都剥一遍，再统一补一行；空 body 不再追加尾空行。
- **回归**：拿当日真文件连写三次，字符数与「连续空行处数」三次完全一致（幂等），
  知识库首条 `## 1.`、区块标题、当日小节数均保持 1 份。
- **教训**：md 区块「按天追加」这类逻辑必须做**幂等回归**（同一输入写 N 次，字节数不变）。
  只验「内容对不对」看不出格式漂移，而格式漂移会让 diff 噪音盖住真改动。

## 71. 四核连续三晚被 cap 截断、墙钟只用一半：抬的是 `--min-test` 不是 `MAX_TEST`（2026-11-19 第一窗口）

- **现象**：11-17/11-18/11-19 三晚，四核全部 `exhausted=false` 且 `tested >= cap`（2507/802/878/803、
  800×4、1298/802/807/803），可用数却一路走低 326 → 157 → 94；首窗墙钟只有 32.5 / 28.4 / 29.5 分钟，
  预算 72 分钟，**每晚空转约 40 分钟**。命中的是 `Docs/quota.md` 第二节「候选没测完」这一条。
- **根因**：弹性反推 `cap = clamp(target/上一晚可用率, min-test, max-test)` 用的是**上一晚**的率。
  率当夜往下掉时（11-18 四核全落 800，实测率 2.3/4.7/4.3/8.1% 全低于前一日），反推值恒偏小，
  于是每晚每核少测 100~200 条。第二晚更糟：`min-test 800` 本身成了硬天花板——
  xray/clash/singbox 的反推值是 634/693/372，被下限顶回 800。**下限在低产期反而限制了产量**。
- **修复**：`--min-test` 默认 800 → 1000（`src/test_nodes.py`，两处：函数默认与 CLI 默认；
  `elastic_test_cap` 的 docstring 写明依据）。**没有动 `MAX_TEST 2500`**：三晚实际 cap 是
  800~1284，抬上限零效果。`Docs/quota.md` 第二节按「cap 贴着哪个边界就抬哪个」重写，
  并新增第六节「调整记录」，记下证据、时间账（4284 条约 38 分钟）与回退条件
  （连续 3 晚 >50 分钟或可用数仍 <110 就退回 800）。
- **验证**：`elastic_test_cap` 四点回归 —— v2ray 1284（反推值本身 > 1000，不受下限影响）、
  xray/clash/singbox 均取 1000（原 800）。今晚这一轮已按旧值跑完，新值明晚生效。
- **教训**：**「结果不理想就提高上限」要分清上限和下限**。这种弹性设计的失效方向不是「测得不够多」，
  而是「下限把反推压平」；抬错那一边等于白改。判据要从产物反推（cap 贴着谁），不要凭印象。

## 72. v2ray 可用率 0.3% 不是 v2ray 故障：产量全在头部，尾部 1481 条 0 产出（2026-11-20 第一窗口）

- **现象**：11-20 首窗 v2ray 只有 **5/1781 = 0.3%**，同日 xray 1.6% / clash 1.3% / singbox 1.8%，
  自检连报四条「可用率异常低」。可疑点是**取样深度**：v2ray 的 cap 1770 占其候选池 5505 的 **32%**，
  另三核只有 14~19%（1002/5158、1274/7293、1000/7000）。
- **复现**（隔离目录，`--no-pool --no-bw --no-escalate`，不碰今晚产物）：把 `nodes/` 复制到
  `~/.workbuddy/data/free-nodes-tools/debug/diag_v2ray`，只测 v2ray **排序头部 300 条**
  → **5/300 = 1.67%**，与 11-19 的 1.7% 完全一致；而全量 1781 条命中的那 5 个可用节点
  **全部落在这 300 条里** ⇒ 后 1481 条产出为 **0**。
- **根因**：不是 v2ray 的转换器或内核问题（头部率与前晚持平），而是**弹性反推按全局率线性外推**：
  按 1.7% 反推「目标 30 个需 1770 条」，于是把池子三分之一都测了，而可用节点在头部就已被覆盖，
  多出的 1481 条是**纯空转**（约 12 分钟，占本窗 27.6 分钟的 43%）。排序把高价值节点排前，
  尾部天生是死节点——这与 `is_known_bad_repo`、CF 前置排末尾是同一个道理。
- **处置**：本次**不改参数、不改代码**（quota 第二节要求同向连续 3 晚才动；且今晚是
  `--min-test 1000` 的观察首晚，混入第二个变量会让 3 晚对比失效）。已记 `Docs/review_logs.md`。
  待 3 晚复现后才考虑两条改法之一：① `test_nodes.py` 加「连续 N 条 0 产出即提前收尾」的自适应停止
  （省墙钟、不影响产出）；② 弹性反推改用**最近窗口的边际产出率**而不是全程累计率。
- **教训**：单核率骤降先看两件事——**取样深度占候选池的比例**，以及**头部单独复测**；
  别一上来怀疑内核、转换器或探测地址。`health_check` 的「可用率异常低」只反映比例、不反映分布。
  也**别为了让率好看去缩 cap**：头部之外偶尔仍有可用节点，缩 cap 会漏测。

## 73. 日期误解析把当天的真订阅挤掉：`2026/11/20261122.yaml` 被读成 `2026-11-20`（2026-11-23 第三窗口）

- **现象**：`clash-s/clash-s.github.io` 连续两晚 0 条，`health_check` 报「高贡献仓库本次 0 条
  （历史 626 条，解析不到节点）」，采集日志「声明 2 个 → 提取 0 条」。11-22 首窗判为「CI 出口受限」，
  **该结论已被本文第 60 条的订正推翻**。
- **决定性证据（一句话）**：README 里其实有 3 个真订阅链接（同一批文件的 `.yaml/.txt/.json`），
  日志却说「声明 2 个」——多出来的 2 个是 `install.appcenter.ms/.../clashx` 与
  `play.google.com/.../psiphon3.subscription`。出口受限只会让**下载**失败，不可能让**声明数变少**；
  声明数少 = 链接在筛选阶段就被丢了。
- **复现**（本机，只调函数不跑采集）：
  ```
  parse_date_token("https://…/uploads/2026/11/20261122.yaml")  ->  2026-11-20   # 应为 2026-11-22
  extract_readme_links(README, repo, today=2026-11-22)
      -> declared 2, date_skipped 3, dates_seen {"2026-11-20": 3}
  ```
- **根因**：`DATE_TOKEN_RE = (20\d{2})[-_/.年]?(\d{1,2})[-_/.月]?(\d{1,2})` 的分隔符全可省，
  在「**年/月目录 + 紧凑日期文件名**」这种 URL 上从最左开始匹配、且每组贪婪两位：
  `2026` + `/` + `11` + `/` + 文件名前两位 `20` ⇒ `2026-11-20`。当天的链接因此被判成 3 天前，
  `--readme-date-tolerance 0` 下全数 `date_skipped`，只剩两个无日期的应用商店链接（通用订阅）被保留，
  下载后自然解析 0 条 ⇒ 整仓归零。
- **还有一层放大**：`day = parse_date_token(raw) or ctx_date(pos)` 意味着链接自身日期读错时会**静默采用错的日期**，
  而不是回退到上下文或直接放行；日志只记一条 `date_skipped` 计数，不带样本，肉眼极难发现。
  「`313 条` / `0 条` 交替」也由此解释：取决于当天 README 用的是「年/月目录 + 紧凑日期」还是别的形态
  （历史上能出 313 条的那晚，README 的链接形态不同）。
- **修法**（`src/collect_nodes.py`，两处）：新增 `DATE_COMPACT_RE = (?<!\d)(20\d{2})(\d{2})(\d{2})(?!\d)`，
  `parse_date_token()` 改为**两遍扫描**——先 8 位紧凑日期，再分隔形式。顺序不能反：
  同一起点上的分隔式正则仍会先吃掉 `20` 那两位。
- **验证**：
  1. 单点回归 14 个用例全过（`uploads/2026/11/20261122.yaml`→11-22、`2026/10/25/…`→10-25、
     `Nodes-2026-10-25.txt`→10-25、`20261025/clash.yaml`→10-25、`2026年10月25日`→10-25、
     `2026/20261122`→11-22、`20261399`→None、`?token=abc`→None）。
  2. A/B 12 个真实 README（`DATE_COMPACT_RE` 换成永不匹配即旧行为）：只有 `clash-s` 变化
     （2 个 → 5 个，`date_skipped` 3 → 0），其余 11 个仓库结果完全一致 ⇒ 无误伤。
  3. 端到端：3 个链接按新逻辑被保留，内容解析 **105+104+104 = 313 条**，与历史「声明 5 个 → 313 条」吻合。
- **代价/收益**：改动只影响「链接自带日期」的判定，且只在有 8 位紧凑日期时生效；不动 tolerance 口径、
  不动探测地址、不动 cap。预期该仓次日恢复约 300 条原始候选（历史贡献 626，量级 0.6%）。
- **教训（判据留用）**：日志出现「已下载但解析不到」时，**先核对「声明 N 个」是否等于 README 里的真订阅数**。
  少于真订阅数 ⇒ 问题在**链接筛选层**（日期/内核/去重），此时在本机跑 `extract_text_into()` 出多少条都没用，
  它证明不了「链接被选中」。判层顺序应是：README 取到没 → 链接**筛出**几个（与 README 真订阅数比）→
  链接下载成功没 → 内容能解析出节点没。

## 74. 可用数 140 → 60 不是网络变差：池内复测按「历史最低延迟」取样，专门挑到最陈旧的死节点（2026-11-24 第一窗口；2026-11-26 已落地）

- **现象**：可用总数 140（11-23）→ **60**（11-24），而测试量几乎不变（7518 → 7523）、候选规模同量级
  （可达 8583 → 7517，率 30.5% → 27.5%）、中位延迟 235 → 250ms（+6%）。四核同向下滑：
  v2ray 24→7、xray 63→14、clash 25→14、singbox 28→25；四核可用率 0.3 / 1.4 / 0.6 / 1.0%。
- **控制组证明本机网络正常**（本次核心取证）：从 11-23 四份 available 产物（git HEAD）抽出 **90 个唯一端点**，
  与今日 `nodes_uris.txt` 求交后 42 个仍 TCP 可达（另 48 个即 53% 在 24h 内 TCP 死亡，免费节点即如此短命），
  把这 42 个放进隔离目录跑同一套 `test_nodes.py`（同 URL/超时/并发）：**v2ray 8/12、xray 21/41、
  clash 7/42、singbox 22/38 = 58/133 通过（≈44%）**。而今日 2500 条候选取样只有 ≈0.8%。
  ⇒ 本机出口、链路、探测参数都没问题，差的是「取样里有多少已经证明能用的节点」。
- **池内复测为什么没救回来**：`pool.retest_candidates()` 的排序是 `best_latency` 升序
  （`src/pool.py:238`），`best_latency` 是**历史最小值**，最能排到前面的恰恰是「很久以前很快、现在早已消失」的节点。
  实测今日取样：v2ray 池 202 条取 40，其中 `last_ok ≥ 11-20` 的只有 **18** 个；xray 487 取 40 → 18；
  clash 311 取 40 → 10；singbox 328 取 40 → 14。后果直接可见：**singbox 池内复测 40 个，TCP 可达仅 3 个**
  （3/40 = 7.5%，而池里「近 3 天还 ok」的条目本应远高于此）。
- **代价**：`--pool-retest` 默认只有 40/内核（`pool.DEFAULT_RETEST`），这 40 个名额是每晚最贵的一档
  （已验证过），却被历史最低延迟占满，几乎全打在死节点上。
- **拟修（待单点回归后落地，一次只动一个变量）**：`retest_candidates()` 改为三级稳定排序
  —— **`last_ok` 倒序 → `ok_count` 倒序 → `best_latency` 升序**（实现上用三次 `list.sort`，Python 稳定排序）：
  ```python
  cand.sort(key=lambda n: (1 if n.get("best_latency") is None else 0, n.get("best_latency") or 0))
  cand.sort(key=lambda n: int(n.get("ok_count") or 0), reverse=True)
  cand.sort(key=lambda n: str(n.get("last_ok") or ""), reverse=True)
  ```
  **名额仍留 40**（不抬 `DEFAULT_RETEST`，避免同晚改两个变量）。预期：40 个名额全落在近 1~3 天的节点上，
  按控制组 44% 的通过率，单核可多出 10~15 个可用节点。
- **验证方式（留给落地那晚）**：改完直接用真实池状态跑 `retest_candidates()` 出 40 条 → `tcp_prefilter()`
  统计可达率，与今日「3/40」对比；再跑一次受影响内核的 `test_nodes.py` 确认 available 条数不回退。
- **教训**：判断「可用数下滑」时，**先做控制组，再谈上游**。本次三点取证（可达率仅 −3pt、中位延迟持平、
  失败构成同形）本来足以判「上游波动」就收工，但控制组把矛头指向了**取样组成**——这是本项目第一次证明
  「不是源池变差，是我们取样时把已验证节点排在了后面」。同类判断以后都该带一个控制组：
  「昨天的 available 今天还能过多少」，成本 2 分钟（42 个端点、`--no-bw`），信息量远高于翻查历史失败分布。
- **落地（2026-11-26 第一窗口）**：按上面拟改实现三级稳定排序（`last_ok` 倒序 → `ok_count` 倒序 →
  `best_latency` 升序），`DEFAULT_RETEST` 仍为 40，未动任何其它参数。
  验证用真实池状态跑 `pool.retest_candidates()` + `test_nodes.tcp_prefilter()`（64 并发 / 1.5s）：
  改前 v2ray 16/40、xray 7/40、clash 10/40、singbox 26/40 = **59/160（37%）**，
  改后 27/40、30/40、24/40、39/40 = **120/160（75%）**；选中条目的 `last_ok` 中位从 11-18/19 前移到
  11-24/25、最旧从 11-13 前移到 11-22/23。单测 6 例（含 `last_ok` 缺失、`best_latency` 为 null、
  limit 截断、exclude 过滤）全 PASS。**注意**：排序变的是「哪 40 个名额被复测」，不改变取样总量与
  验证参数，所以不必等 3 晚观察期；短期看可用数应回补，若连续 3 晚仍低再谈抬 `DEFAULT_RETEST`。

## 75. 自检报「所有节点 TCP 均不可达」不等于网络故障：多半是第一窗口没跑 `--probe-only`（2026-11-25 第二窗口）

- **现象**：第二窗口闸门 `GATE: continue（summary 停在昨天）`，说明本地验证没跑。开工后自检报 **1 critical**
  ：「[延迟排序] 所有节点 TCP 均不可达」「订阅前 50 条里有 50 条不可达」，而 `nodes_uris.txt` 明明有 33421 行。
- **归因（1 分钟可判）**：读 `nodes/nodes_meta.json` 三个字段即可 ——
  `generated_at=2026-11-25 07:01:44`（**CI 的生成时间**，不是本地探测时间）、`reachable=0`、
  `latency.buckets.不可达 = total`、`nodes[*].tcp_latency` 全为 null。
  ⇒ 这份清单是 **CI 的原始产物**（CI 只跑 `--readme-only --no-latency-sort`，从不做可达探测），
  文件 mtime 是 `--sync-only` 拉下来的时刻（本次 09:48），**不代表探测过**。
- **为什么危险**：`nodes_uris.txt` 的既定口径是「本地探测后只含可达」，一旦第一窗口缺跑，
  清单会以 CI 原始版（33421 条，其中 **23537 条 TCP 不可达**）被发布出去；自检 critical 也会天天复现，
  文案却写着「网络出口异常或节点集体失效，先确认本机连通性」——**极易把人带向排查本机网络**。
- **处置**（本窗口实测可行，约 5.5 分钟）：
  1. 先跑 `test_nodes.py` 拿验证结果（它自带 256 并发/1.5s 预筛，不依赖 meta，结果可信）；
  2. 再补 `collect_nodes.py --out <root> --probe-only --date <采集日>`（默认 128 并发/1.5s）：
     实测 33419 条 → 可达 **9882**（29.6%），313s；只重写 `nodes_uris.txt` / 四份 `*_sub` / `nodes_meta.json`，
     **不碰 `available_*`**（`write_outputs` 写的是候选订阅），所以不会冲掉已验证结果；
  3. 复跑自检 → critical 消失（本次 0 critical / 6 warn）。
  两个步骤顺序可反，但 **probe 必须补**：只发布验证结果而不补 probe，等于把 2.3 万条死节点当主清单发出去。
- **交叉验证**：`test_nodes` 自己的预筛得 9963/33419 可达，独立 probe 得 9882/33385 —— 两者相差 0.2%，
  说明预筛与 probe 口径一致，任一方都不会把「可达」判错。
- **教训**：`health_check` 的「所有节点 TCP 均不可达」先把 `nodes_meta.generated_at` 与 `reachable` 读一遍
  （30 秒），再谈本机网络；`generated_at` 停在 CI 时刻 + `reachable=0` 就是「没探测」的铁证。
  第二窗口接手时若看到 summary 停在昨天，应默认「第一窗口没跑」，把「探测」也当成自己的活。

## 76. 每晚推送必失败：「deploy key 对该仓库无写权限」不是网络问题，而是 remote 被换成 SSH（2026-11-26 第三窗口）

- **现象**：第三窗口 `GATE: done` 但有尾巴 —— `.git/free-nodes-pending-push.json` 写着
  `ERROR: Permission to asdfgh129/Test.git denied to deploy key`。同一晚 `git fetch` 却正常，
  `git ls-remote --heads origin master` 也回得到 sha ⇒ **读通、写不通**。
- **30 秒判据（关键：不要按「github.com 被墙」去修通道）**：`ssh -T git@github.com` 回
  `Hi asdfgh129/tracker-client!` —— 默认身份 `~/.ssh/github_ed25519` 是**另一个仓库**的 deploy key。
  再 `git config --get remote.origin.url` 看到 `ssh://git@github.com/asdfgh129/Test.git`，
  `.git/config` 的 mtime 是当天上午（被人改过）⇒ SSH 推送从一开始就不可能成功。
  **判据口诀：`denied to deploy key` + `ssh -T` 报出的仓库名与 origin 不一致 = 密钥配错仓库，与网络无关。**
- **为什么自建通道救不了**：`GIT_PROXY` 只给 git 的 http/https 传输生效，SSH 传输完全不经过它；
  原来的「换节点、换内核、重试 5 轮」会白烧几分钟再报同样的错。
- **修法（本次落地在 `publish_free_nodes.py`）**：新增 `push_once()` —— 先照常 `git push origin`，
  只在输出命中 `denied to deploy key` / `Permission to … denied` 时，把 `origin` 的 SSH 地址换成
  HTTPS 同名地址（`https_counterpart()`，支持 `ssh://git@host/owner/repo(.git)` 与 `git@host:owner/repo.git`
  两种写法，非 github 主机一律不改），用 **`-c remote.origin.pushurl=<https>` 命令级覆盖**再推一次。
  凭据由 credential helper（本机 GCM 已存 `asdfgh129`）提供，**token 不进城任何 URL/日志/文件**。
- **为什么不直接改 `remote.origin.url`**：用户明确要求自动化不得改 git 配置/remote（SSH 可能是他给自己
  别的仓库准备的）。命令级 `-c` 只影响这一次 push，`.git/config` 原样保留；SSH 哪天能推了，回退分支自动不触发。
- **验证**：`_ssh_denied` 4 例、URL 转换 5 例单测全过；真实仓库实跑 `push_once()` →
  日志 `SSH 推送被拒（deploy key 对该仓库无写权限），改用 HTTPS …`，随后 `Everything up-to-date`（rc 0）。
  当晚上下游：`b65484c`（合并远端 CI）→ `1402676`（订阅）已推上 origin/master。
- **另一个坑（同一晚遇到）**：CI 当晚 21:12 的采集提交在本地 00:48 那次 fetch 才进来，而第二窗口
  **在 fetch 之后 4 秒**才 `git commit`，提交仍挂在旧 HEAD 上 ⇒ 直接分叉（`rev-list --left-right` = `1 1`）。
  `do_sync` 的 `merge --ff-only` 此时必然失败、又**不阻断**后续提交，于是「同步失败 → 照常提交 → push 被
  非快进拒绝」。处置：`git merge --no-ff origin/master` 造合并提交，**三个冲突文件（`nodes_uris.txt` /
  `nodes_meta.json` / `seed_repos.json`）一律取 `--ours`** —— 本地版才是「探测后只含可达」的口径，
  远端版是 CI 原始清单（`reachable=0`、含死节点）。Docs 只远端改的（report/collection_logs/repo_yield）取远端更新。
  合并后 `git diff <本地提交> HEAD -- <三文件>` 必须为空，才能确认没把口径换掉。

## 77. 「下载失败（HTTP 404）」的第三种成因：上游把产物搬到了**非默认分支**，`repo_path` 固定走 `/HEAD/`（2026-11-28 第一窗口）

- **现象**：`rtwo2/FastNodes` 连续两晚整仓 0 条，`- rtwo2/FastNodes：下载失败（HTTP 404）`、
  `README 声明 6 个 → 提取 0 条`。该仓历史上是最大量源（单仓常触 4 万条上限），
  自检因此报「2 个高贡献仓库本次 0 条」。同批另外 66 个仓库正常 ⇒ 不是通道、不是镜像、不是配额。
- **根因**：该仓把生成产物迁到了 **`outputs` 分支**（README 首行即写
  「Generated subscriptions are published on the `outputs` branch」），链接形如
  `https://raw.githubusercontent.com/rtwo2/FastNodes/outputs/sub/top.txt`。
  `_split_raw_parts()` 其实**正确解析出** ref=`outputs`、rel=`sub/top.txt`，但 `classify_readme_link()`
  在同仓库分支里把 ref 丢掉、返回 `("repo_path", rel, kernel)`，而 `repo_path` 由
  `fetch_repo_file_text()` 下载，它固定拼 `{RAW_BASE}/{repo}/HEAD/{path}` —— HEAD 是**默认分支 main**，
  于是 `main/sub/top.txt` 必然 404。**解析没错，是「ref 在分类阶段被丢弃」。**
- **取证（单点复现）**：同一路径两条腿直接对比 ——
  `gh-proxy.com` + `.../FastNodes/HEAD/sub/top.txt` → **HTTP 404**；
  `gh-proxy.com` + `.../FastNodes/outputs/sub/top.txt` → **200 / 311687B**（gh.monlor.com 同）。
- **修复**（`src/collect_nodes.py` `classify_readme_link()`）：同仓库但 ref 不属于
  `HEAD/main/master` 时，不再返回 `repo_path`，改为返回 `("url", .../raw.githubusercontent.com/<repo>/<ref>/<rel>, ...)`
  —— 走 `fetch_url_text()`，镜像/CDN 各腿会原样带上该 ref。默认分支情形完全不变（`repo_path` 少一次 URL 拼接，仍最优）。
  只改 4 行、未动任何参数、未改 `fetch_repo_file_text()` 的多腿逻辑。
- **回归**：① 分类 9 例 —— rtwo2 四条（raw / github blob / 镜像前缀）全部转 `url` 且 ref=`outputs`；
  默认分支 5 例（`main`/`master`/`refs/heads/main`/`HEAD`/跨仓库）仍返回 `repo_path`（或跨仓库 url），**无一变化**。
  ② 端到端：修复后 `fetch_url_text()` 取 `top.txt` 311687B → 提取 **995 条**；
  `everything.txt` 52MB → 提取 **186257 条**（单仓 4 万上限照常生效）。修复前同两个文件 0 条。
- **影响面**：CI 侧与本机跑的是同一份 `src/`，本次提交后**下一轮 CI 采集**即恢复该仓（约 4 万条量源）。
  今晚这批产物已生成、不重采（窗口只有 90 分钟，且回补只影响明天的量级）。
- **教训**：`404` 现在有三种成因，排查顺序固定为
  ① 自己拼的 URL（`refs/heads` 漏段，第 43 条）→ ② 当日文件还没生成（0 字节占位，第 55 条）→
  ③ **上游换了分支/目录结构，链接本身仍合法**（本条）。第 ③ 种最容易误判成「通道坏了」，
  判别法是**拿链接原文里的 ref 路径直接打镜像**：HTTP 200 就说明链路没问题、是我们丢了这个 ref。
  另：`_repo_path_from_url()` 的返回值里本来就有 `branch`，**任何把它丢掉的下游都该被怀疑一次**。

## 79. 起通道一次要试 25 个节点：代理候选按 `ok_count` 排序，排在最前的是「历史高分但早已死掉」的老节点（2026-11-30 第一窗口）

- **现象**：每晚发布都会先看到一长串 `[uplink] <core> 起核失败：探测失败`，11-29 起核 **17 次**、
  11-30 起核 **25 次**才命中（再前几晚 14、18、10 次）。25 次 ≈ 4~6 分钟纯等待，
  且这些失败会被误读成「池内节点对 github 的通率在降」。
- **根因**：`uplink.candidates()` 的池来源走 `pool.all_uris()`，而它的排序键是
  `(-ok_count, latency_none, best_latency)`。`ok_count` 是**跨天累加**的：
  一个 10-25 首次入池、11-26 最后一次通过、累计 23 次的老节点，排在「今天刚通过 1 次」的新节点前面。
  起通道要的是「此刻还能出境」，历史通过次数几乎无预测力，于是逐个探活全失败。
- **取证**：同一份池（1078 条）对比新旧排序的前 40 名 `last_ok` 分布——
  旧排序 `{11-30:16, 11-28:2, 11-26:13, 11-25:4, 11-21:3, 11-19:1, 11-17:1}`（**24/40 已过期**），
  新排序 **40/40 全是 11-30**。命中顺序与「25 次才成功」线性吻合（先走完 24 个陈旧项）。
- **修复**：`pool.all_uris()` 排序改为 `(last_ok 降序, ok_count 降序, 延迟升序)`，
  新增 `_last_ok_rank()` 把 `YYYY-MM-DD` 压成整数便于比较，缺失/异常记 0 排最后。
  名额仍是每内核 10 个（共 40），**只改顺序不改取样规模**；调用方只有 `uplink.py` 一处，不影响采集/验证口径。
- **回归**：真实池跑 `all_uris()` → 前 40 全为当日通过；`uplink.candidates(limit=40)` 正常返回 40 条；
  下次发布即端到端验证（应几次内命中）。
- **教训**：凡是「拿来马上用」的排序，**必须按最近一次成功的时间排，而不是累计次数**；
  累计次数适合描述节点质量（入池/淘汰决策），不适合回答「现在还能不能用」。
  这也和第 74 条同源：那次的坑是 `best_latency` 升序挑到陈旧条目，这次是 `ok_count` 降序挑到陈旧条目——
  **同一个池里凡是「历史最优」开头的排序键，都要先确认它不会把死节点顶上来**。

## 78. 「下载失败（HTTP 402）」多半是上游托管平台把部署暂停了，不是我们的通道/配额（2026-11-28 第一窗口）

- **现象**：`Areral/ScarletDevil` 自 11-22 起每天 `- Areral/ScarletDevil：下载失败（HTTP 402）`，
  `README 声明 3 个 → 提取 0 条`，自检每晚报「1 个高贡献仓库本次 0 条（历史 43446 条）」。
  同批 46 个声明链接的仓库里另 45 个正常 ⇒ 不是通道、不是镜像、不是我们的 token 配额。
- **根因**：该仓 README 的订阅链接**不在 GitHub 上**，而是自家站点 `https://scarlet-devil.vercel.app/`。
  Vercel 在「超额/账单异常」时对整站返回 **402 Payment Required**（部署被暂停），
  GitHub 的 `raw`/`contents` **从不返回 402**，所以 402 这个状态码本身就说明失败发生在第三方托管侧。
- **取证**：本机 `curl -o /dev/null` 该域根与 `/sub` → `000`（15s 超时，国内出口被墙）；
  CI（Azure 出口）→ 402。两端都拿不到内容，但状态码不同不影响结论：**上游站已不可用**。
- **处置**：不改代码、不改参数、不改镜像链。等上游复建（或该仓换域名）后自动恢复；
  期间每天少这一个仓（占 68 个名额中的 1 个），对总量无实质影响。
  该仓仍会被 `repo_pool` 保留——它每天照常 push，`evict_stale` 的 5 天判据不会命中；
  质量闸门也不会命中，因为**下载失败时 `tested` 恒为 0**，凑不满「近 5 次 ≥20 个样本」。
- **教训**：判 402/403 时先看**域名归属**——
  ① 域名是 `raw.githubusercontent.com` / `api.github.com` → 查我们的请求（第 43/48 条）；
  ② 域名是第三方订阅站且属于 Vercel / Netlify / Cloudflare Pages 这类托管平台 → **先怀疑部署暂停/超配额**
  （402 几乎只有这一种解释），不要去查我们的镜像前缀或 GitHub 权限；
  ③ 域名是自建 VPS → 多半是站点限流或证书问题。
  这条与第 44 条（`URLError`/429/5xx 已重试过一次）互补：**402 不属于可重试类别**，重试只会白烧单仓预算。

## 80. 开工发现 `src/`、`Docs/`、`.workbuddy/memory` 被整体清空：61 个跟踪文件消失（2026-12-01 第一窗口）

- **现象**：22:00 开窗，`publish_free_nodes.py --sync-only` 报 `can't open file
  ...\free-nodes\src\publish_free_nodes.py`。核对磁盘：`src/`、`Docs/` **目录存在但为空**，
  `nodes/`（订阅、池、tested_state）完好；`git status` 给出 **61 个 ` D`**（src 15 + Docs 17 +
  .workbuddy/memory 29），无任何 ` M`。时间戳显示三个目录同时被改到当天 17:05。
- **根因**：不在本仓库代码里——是**外部（宿主/清理动作）把这三个目录的内容删掉**，只留下空目录。
  61 个文件全部是 git 跟踪的，`nodes/` 未被波及，所以「删除」不等于「发布产物丢失」，但**整条链路没有脚本可跑**。
  注意这不是 `collect_nodes.py` 的清理逻辑（它只清 `free-nodes/` 下的历史日期目录，见第 28/30 条），
  也不是 `.gitignore` 生效——被删的是跟踪文件，状态是 ` D` 而不是「忽略」。
- **修复**：`git checkout HEAD -- free-nodes/src free-nodes/Docs free-nodes/.workbuddy`。
  前置判断是**先 `git status --porcelain` 确认 free-nodes 下没有 ` M`**（当晚确实只有 61 个 ` D`
  和 14 个仓库根的 `??` 草稿），所以这条命令只补删除、不可能覆盖任何未提交修改；
  路径限定在 free-nodes 内，绝不碰 `Test\`、`Test.sln` 等用户的 C++ 改动。
- **教训**：① 开窗第一件事不是跑脚本，而是**先确认脚本还在**——固定路径报 `No such file` 时，
  先 `ls src` 再看 `git status`，不要怀疑参数或解释器；② 恢复用**路径限定的 `checkout HEAD --`**，
  而不是 `reset --hard`/`stash`（后者会连用户的 C++ 改动一起动手，见 prompt 的红线）；
  ③ 恢复后必须核对 `git status` 只剩恢复前的条目，才算没顺手改坏别的东西。

## 81. prompt 里写死的 Python 路径 `versions/3.13.12` 已不存在（2026-12-01 第一窗口）

- **现象**：`C:\Users\bemin\.workbuddy\binaries\python\versions\3.13.12\python.exe` 报
  `No such file or directory`；`versions/` 下只剩一个内容为 `3.13.12` 的 `current` 指针文件，
  实际版本目录已不在。同理 `envs/default/Scripts/python.exe` 也起不来（`pyvenv.cfg` 的
  `home` 仍指向 3.13.12），`PATH` 上的 `python` 是同一套 shim，一样失败。
- **可用替代**：`C:\Users\bemin\.workbuddy\binaries\python\envs\py311\Scripts\python.exe`（3.11.5，
  `home` 指向 `AppData\Local\Programs\Python\Python311`，该解释器存在）。
  本链路全部脚本是**纯标准库**（第 122 行「无需安装任何依赖」），3.11 与 3.13 无行为差异，实测四个内核全部跑通。
- **处置**：本次全程用 py311；**没有去改 prompt 里的绝对路径**（那是定时任务配置，改错会让后续窗口全挂），
  改由本条记录「路径失效时按 `envs/py311` 兜底」这一事实。若后续 3.13 恢复，直接切回即可。
- **教训**：宿主升级 Python 时会留下 `current` 指针却删掉版本目录，**`current` 文件有内容不代表解释器存在**；
  判断可用性只能靠 `python -c "import sys"` 真的跑一次。

## 82. 仓库「0 条」的第四种成因：README 声明的文件被上游清成 **0 字节占位**，真数据搬到了未声明的新文件（2026-12-04 第一窗口）

- **现象**：`HotDrify/drifyconfigs` 历史 206 条、前一日（12-03）还有 23 条，今日自检报
  「高贡献仓库本次 0 条（下载失败）」，采集日志为 `下载失败（HTTP 404）`、明细是「声明 2 个 → 提取 0 条」。
- **取证**（三步，都别再猜）：
  1. `git/trees/master?recursive=1` 看清产物：`subscribes/subs.txt` **size=0**（blob sha `e69de29b` = 空文件），
     同目录另有 `subscribes/nonsort.txt` 与 `nonsort-20k.txt` 各 **3549249 字节**；
  2. `commits?path=subscribes/subs.txt`：最后一次改动是当日 05:30Z 的 `push logs`，正是它把文件清空
     （此前 12-01 的 `new subs` 还在写内容）——上游自己的发布步骤把主文件写成了日志占位；
  3. README 只有一条订阅链接（指向 `subs.txt`），另一条声明项是 `.github/workflows/mirrors.txt`（该路径在 master 上不存在 → 这就是日志里那个 404）。
- **结论**：不是我们的 URL 拼错（第 43/77 条）、不是通道问题（第 48 条）、也不是「当日文件还没生成」（第 55 条）。
  真数据在**未被 README 声明**的文件里，而 `--readme-only` 的既定策略就是「只跟随 README 声明的链接，不扫仓库目录」，
  所以这次 0 条是**策略下的正确结果**，损失约 206 条（历史口径 0.5%）。
- **不要做的事**：不要为单个仓库去扫目录、不要给它开白名单、不要放宽 `--readme-only`。让它按
  `repo_quality` 自然降权即可（连续 0 条会被质量闸门与评分淘汰）。
- **教训**：判「上游失效」前先看**文件大小**。`200 + 0 字节` 与 `404` 在日志里可能落到同一句「下载失败」，
  但前者是「上游把内容搬走了」，后者才是「路径错了 / 分支错了」。

## 自检发现（health_check 自动维护，按日期倒序）

### 2026-12-04 自检发现

**结论：无严重问题，5 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 1 个高贡献仓库本次 0 条：HotDrify/drifyconfigs(历史 206 条, 下载失败) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 0.5%（13/2513） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 2.2%（23/1028） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 2.2%（22/1022） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-12-04 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级
- singbox 有新版本 1.14.7（本地 1.14.4），可用 --update 自动升级

### 2026-12-03 自检发现

**结论：无严重问题，2 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 验证 | v2ray 可用率异常低 0.5%（13/2509） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-12-03 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级
- singbox 有新版本 1.14.7（本地 1.14.4），可用 --update 自动升级

### 2026-12-02 自检发现

**结论：无严重问题，5 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 验证 | v2ray 可用率异常低 0.4%（10/2511） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | xray 可用率异常低 2.4%（24/1016） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 1.6%（41/2513） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 2.6%（30/1159） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 10/13：https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-12-02 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级
- singbox 有新版本 1.14.7（本地 1.14.4），可用 --update 自动升级

### 2026-12-01 自检发现

**结论：无严重问题，4 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 验证 | v2ray 可用率异常低 0.6%（14/2513） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 1.1%（11/1016） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 2.7%（27/1015） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-12-01 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级
- singbox 有新版本 1.14.7（本地 1.14.4），可用 --update 自动升级

### 2026-11-30 自检发现

**结论：无严重问题，2 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 验证 | v2ray 可用率异常低 1.2%（28/2375） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 10/13：https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-30 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级
- singbox 有新版本 1.14.6（本地 1.14.4），可用 --update 自动升级

### 2026-11-29 自检发现

**结论：无严重问题，2 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 验证 | v2ray 可用率异常低 1.3%（32/2509） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-29 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级
- singbox 有新版本 1.14.6（本地 1.14.4），可用 --update 自动升级

### 2026-11-28 自检发现

**结论：无严重问题，3 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 1 个高贡献仓库本次 0 条：Areral/ScarletDevil(历史 43446 条, 下载失败) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 1.1%（27/2512） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 10/13：https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-28 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级
- singbox 有新版本 1.14.6（本地 1.14.4），可用 --update 自动升级

### 2026-11-26 自检发现

**结论：无严重问题，4 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 2 个高贡献仓库本次 0 条：rtwo2/FastNodes(历史 10006197 条, 下载失败)、Areral/ScarletDevil(历史 43446 条, 下载失败) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 1.4%（34/2510） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 2.2%（54/2511） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-26 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级

### 2026-11-25 自检发现

**结论：无严重问题，6 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 1 个高贡献仓库本次 0 条：Areral/ScarletDevil(历史 43446 条, 下载失败) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 0.6%（16/2513） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | xray 可用率异常低 1.2%（26/2156） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 0.5%（12/2503） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 2.4%（59/2503） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 10/13：https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-24 自检发现

**结论：无严重问题，6 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 1 个高贡献仓库本次 0 条：Areral/ScarletDevil(历史 43446 条, 下载失败) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 0.3%（7/2511） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | xray 可用率异常低 1.4%（14/1004） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 0.6%（14/2505） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 1.0%（25/2503） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-24 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级

### 2026-11-23 自检发现

**结论：无严重问题，5 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 1 个高贡献仓库本次 0 条：Areral/ScarletDevil(历史 43446 条, 下载失败) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 1.0%（24/2510） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 1.0%（25/2502） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 1.1%（28/2501） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 10/13：https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-23 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级

### 2026-11-22 自检发现

**结论：无严重问题，5 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 1 个高贡献仓库本次 0 条：clash-s/clash-s.github.io(历史 626 条, 解析不到节点) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 0.9%（23/2510） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 0.8%（21/2504） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 1.0%（14/1393） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-22 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级

### 2026-11-21 自检发现

**结论：无严重问题，6 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 1 个高贡献仓库本次 0 条：clash-s/clash-s.github.io(历史 626 条, 解析不到节点) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 1.2%（29/2511） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | xray 可用率异常低 3.0%（56/1882） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 0.5%（12/2402） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 2.2%（36/1671） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 10/13：https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-21 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级

### 2026-11-20 自检发现

**结论：无严重问题，6 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 来源稳定性 | 6 个高贡献仓库本次 0 条：crashgfw/free-airport-nodes(历史 8680 条, 下载失败)、VoroninaYanina/free-nodes(历史 4876 条, 下载失败)、hysteria350/free-jichang(历史 4612 条, 下载失败)、free-proxy-nodes/free-nodes(历史 2376 条, 下载失败)、TG-NAV/clashnode(历史 313 条, 部分链接下载失败) | 按括号里的原因分别处理：下载失败查通道/大文件策略，解析不到查格式覆盖，无候选文件查命名/子目录规则；都不是则属上游停更，无需处理 |
| warn | 验证 | v2ray 可用率异常低 0.3%（5/1781） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | xray 可用率异常低 1.6%（16/1003） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 1.3%（16/1279） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | singbox 可用率异常低 1.8%（18/1002） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 11/13：https://gh.monlor.com/、https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-20 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级

### 2026-11-19 自检发现

**结论：无严重问题，4 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 验证 | v2ray 可用率异常低 1.7%（22/1298） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | xray 可用率异常低 3.0%（24/802） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 验证 | clash 可用率异常低 2.4%（19/807） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 9/13：https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/、https://ghfast.top/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |

### 2026-11-19 内核检查发现

- xray 有新版本 26.11.9（本地 26.10.21），可用 --update 自动升级
- clash 有新版本 1.19.34（本地 1.19.33），可用 --update 自动升级

### 2026-11-18 自检发现

**结论：无严重问题，2 个告警可优化**

| 级别 | 领域 | 问题 | 建议动作 |
|---|---|---|---|
| warn | 验证 | v2ray 可用率异常低 2.3%（19/813） | 同上，先看单节点日志；若为协议不支持（如 v2fly 不支持 reality）属正常。注意探测地址是裸域 HTTPS（必须真出境），可用率天然低于旧版明文 HTTP 标准 |
| warn | 下载通道 | 镜像失效 10/13：https://ghfast.top/、https://ghproxy.net/、https://gh-proxy.net/、https://hub.gitmirror.com/、https://gh.llkk.cc/、https://gitdl.cn/、https://ghproxy.cc/、https://ghp.ci/、https://ghps.cc/、https://raw.gitmirror.com/；可用：https://gh-proxy.com/、https://gh-proxy.org/、https://gh.monlor.com/ | 失效项已从下载链剔除（不再逐个重试），本次不影响采集。若可用数降到 1 个，建议在 DEFAULT_MIRROR_PREFIXES 补新候选 |
