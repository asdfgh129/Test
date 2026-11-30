---
name: free-nodes-collector
description: GitHub 免费节点每日采集与自检。用于每天跟踪 v2ray/xray/clash/sing-box 免费节点仓库的当日更新：读 README 跟随订阅链接、两级去重、按四内核能力分流成 4 个订阅文件、TCP 延迟排序、四内核实测可用性、跨天可用节点池、内核版本与能力漂移检查、采集后自检。触发词：收集今天的免费节点、更新节点订阅、采集 GitHub 免费节点、合并去重节点、检查采集是否有问题、免费节点每日任务。
agent_created: true
---

# free-nodes-collector — GitHub 免费节点每日采集

采集 GitHub 上有更新的免费节点仓库，合并、两级去重，**按四内核各自能力分流**，输出可直接导入客户端的订阅文件。链路：读 README → 按仓库质量排序采集 → TCP 延迟排序 → 跨天可用节点池 → 四内核实测 → 自检。

**产物不分日期**，按 `nodes/`（节点产物）、`Docs/`（文档与日志）、`src/`（脚本与采集状态）、`Skills/`（技能定义）四层存放；根目录只留 `README.md` 与 `CHANGELOGS.md`，每次运行覆盖更新。免费节点过期就没意义，留历史日期目录只会制造「看起来有、其实已死」的误导。

## 核心工作流

**采集在 GitHub Actions，本机做三件事：本地探测 → 验证 → 自检。**

2026-10-31 起「采集」这一步搬到了 CI（仓库根 `.github/workflows/collect.yml`，workflow 内挂了两条 cron：北京 21:05 与 21:20）。原因是本机到 `github.com` 长期被阻断，采集要靠池内节点自建上行代理 + 镜像回退，通道是全链路最脆的一环；runner 直连 GitHub，不用代理、不用镜像、配额 5000/时。

**触发靠 workflow_dispatch，不靠 cron**（2026-11-04 定案）：`schedule` 不是偶尔迟到，而是**稳定拖后 5~9 小时**——连续 4 天，应派发的 13:05Z/13:20Z 全部落在 18:20Z~22:19Z（北京 02:20~06:19）才启动，22:00 那一刻一条 run 都没有；同期权限/分支/YAML/配额全正常（known-issues 58）。所以 21:05 由本地定时任务跑 `ci_dispatch.py --wait 900` 主动触发，22:00 主窗口一开窗就是 `CI_READY=1`；两条 cron 只当机会性备份，迟到那条由 workflow 内的「跳过判定」跳过。

**跳过判定只认远端产物**：`concurrency` 只保证「后一条等前一条跑完」，但 `actions/checkout` 默认按事件里的 sha 检出，排队 run 看不到前一条刚推上去的产物 ⇒ 必重复采集、push 非快进失败。现在检出用 `ref: ${{ github.ref_name }}`，守卫从 `origin/master` 取 `nodes_meta.json` 再喂给 `--ci-status`（判据仍只有一处实现）。

**但 CI 只做「下载 → 解析 → 去重 → 落盘」，不做 TCP 探测**（`--no-latency-sort`）。免费节点的可达性高度依赖出口位置：runner 出口是 Azure 数据中心 IP，大量节点封数据中心 ASN，在那里判「不可达」是系统性假阴性；反过来「海外通、国内不通」的节点又会被误判为可用。所以探测留在本机 `--probe-only`：

```bash
# 0. 先把 CI 提交的采集产物拉到本地（不拉就探的是昨天的清单）——顺带复用推送那套自建通道
#    实测 52 秒：直连 fetch 必然先失败 → 自建通道（候选第 1 个就命中）→ 成功，先失败是常态不是故障
#    退出码 1：原样重试一次；仍失败直接兜底采集，不要空等（本地文件不会自己变新）
#    同步成功后它会自动打印 CI_READY=1|0，等价于再跑一次 --ci-status（判据见下方「兜底」）
#    硬约束只是「早于第 2 步」；放到内核检查之后并不能复用它的通道，见 Docs/known-issues.md 第 50 条
python <free-nodes>/src/publish_free_nodes.py --sync-only --proxy auto

# 1. 内核检查（独立跑即可；采集搬走后不再需要和采集共用一条代理通道）
# 1. 内核检查：默认走直连（实测 api.github.com 直连 0.43s 可用，四个内核查完 22 秒）
#    加 --uplink off 就不会为了查版本白建一条代理（建通道 15~20 秒且可能失败）
#    出现连接类错误（退出码 2）才换 --uplink auto 重跑；--update 下载安装包时必须用 auto（走 github.com）
python <free-nodes>/src/check_kernels.py --root <输出根目录> --uplink off

# 2. 本地 TCP 可达探测（取代原来的采集步骤）：读 CI 的候选清单 → 探测 → 只留可达 → 重写订阅与元数据
python <free-nodes>/src/collect_nodes.py --out <输出根目录> --probe-only \
  --latency-workers 128 --latency-timeout 1.5

# 3. 四内核可用性验证（全量策略；--time-budget 见下方「硬约束」）
python <free-nodes>/src/test_nodes.py --input <输出根目录> --cores v2ray,xray,clash,singbox \
  --full-below 2500 --max-test 2500 --time-budget <剩余秒数> --workers 24 --test-timeout 3 --retry 0

# 4. 自检：只诊断、不改动，输出待修复清单
python <free-nodes>/src/health_check.py --dir <输出根目录>

# 5. 发布（暂存 free-nodes + .github/workflows，不碰仓库里其他项目）
python <free-nodes>/src/publish_free_nodes.py --proxy auto --date <date +%F 的输出>

# 6. 收尾（第一窗口，主窗口专用）：闸门判定 + 决策第 2/3 窗口开关
#    --first-window 写 Docs/window_switch.json 并输出 SWITCH / SWITCH_ACTION；
#    SWITCH_ACTION=pause|resume 要用 automation_update 同步两个窗口的 status（只改 status）
#    不带 --date 时按本机时钟校验 summary 新鲜度（停在昨天且已过 06:00、或更早 ⇒ continue）
python <free-nodes>/src/window_gate.py --input <输出根目录> --first-window

# 6b. 开工（第 2/3 窗口）：先读开关；off 直接 GATE: done 跳过，on 才跑闸门
#     **不带任何开关的旧命令也会自动读开关**，行为一致，所以旧 prompt 不用改命令；
#     第三窗口仍必须带 --date <采集日>（取 Docs/summary.json 的 date，不是 date +%F）
python <free-nodes>/src/window_gate.py --input <输出根目录> --check-switch --window 2 [--date <采集日>]
```

**兜底**：先判「今天的 CI 产物到位没有」——判据只有一处实现，别自己数 `date`：

```bash
python <free-nodes>/src/publish_free_nodes.py --ci-status   # 0=就绪 / 1=未就绪，并打印 CI_READY=1|0
```

就绪 = `nodes_meta.date` 是今天 **且** `generated_at` 不早于今天 20:00（**或** `generated_at` 距现在 ≤90 分钟，
`CI_FRESH_MINUTES`：调度器把 cron 拖过零点时，「今天 20:00」是 13 小时后的未来，只留绝对钟点会让后一条 cron
必然重复采集并推送失败，known-issues 57）。**只看 `date` 会被跨零点补跑骗**：
调度器迟到时 runner 的 `date +%F` 已经是「明天」，10-31→11-01 那次就迟了 5 小时 16 分
（Docs/known-issues.md 第 54、56 条）。不就绪时按顺序处理：

1. **主动触发 CI**（最省时间，一次采集约 11 分钟）：`python <free-nodes>/src/ci_dispatch.py`，
   然后每 60 秒重跑一次 `--sync-only`，最多等 15 分钟；
2. 仍未就绪但 `nodes_meta` **有货**（`total > 0`）→ **用现有批次开工**并在汇报里写明它的生成时刻，
   不要为「更新一点」花 1 小时重采（窗口只有 90 分钟）；
3. `nodes_meta` 缺失或 `total = 0`（真的没产物）→ 退回本地采集：

```bash
python <free-nodes>/src/collect_nodes.py --out <输出根目录> --readme-only \
  --max-repos 80 --search-pages 2 --search-days 3 --readme-date-tolerance 0 \
  --drop-dead --check-kernels
```

这条老命令自带上行代理与内核检查，跑通后 `--probe-only` 仍可再筛一次（无害）。

**口径差异是有意的**：`Docs/report.md`、`Docs/collection_logs.md` 记的是 CI 采集口径（探测前，含 TCP 不可达）；`nodes/nodes_uris.txt` 与 `nodes/nodes_meta.json` 是本地探测口径（只含可达）。两处数字不同不是故障。

**日期识别口径（`--readme-date-tolerance` 的依据）**：链接自身带的日期优先于小标题日期；8 位紧凑形式（`20261122`）与分隔形式（`2026-11-22` / `2026/11/22` / `2026年11月22日`）都认，且**紧凑形式先匹配**——否则「年/月目录 + 紧凑文件名」（`.../uploads/2026/11/20261122.yaml`）会被贪婪读成 `2026-11-20`，当天的真订阅被判成 3 天前、tolerance=0 下整批丢弃（known-issues 73）。排查时**先比对日志里的「声明 N 个」与 README 真订阅数**：少了就是链接筛选层丢了，此时在本机跑 `extract_text_into()` 出多少条都不代表链接被选中。

**`--probe-only` 的实现要点**：复用 `probe_latencies` / `write_outputs` / `write_nodes_meta`，不复制格式转换；合成记录必须带 `parsed`（`record_hostport()` 先读 `parsed`，缺失会返回 None，探测目标数直接归零）；仓库/来源字段从 CI 写下的 `nodes_meta.json` 按 host:port 继承。

**参数名陷阱（踩过）**：`test_nodes.py` 用 `--full-below` / `--max-test` / `--time-budget`（**不带** `--test-` 前缀）；`--test-full-below` / `--test-max-test` 是 `collect_nodes.py` 的透传名，传给 `test_nodes.py` 会直接报错退出。

**退出码**：`health_check.py` 0 健康 / 1 有告警 / 2 有严重问题。`collect_nodes.py` 0 正常 / 3 本次没产出且**保留旧结果**（采集模式=0 条；`--probe-only` 模式=没有候选清单）。`window_gate.py` 0 = 今晚已跑完、不用下一个窗口 / 1 = 需要继续。`publish_free_nodes.py --ci-status` 0 = 今天的产物就绪 / 1 = 未就绪。`ci_dispatch.py` 0 = 已触发（或已在跑）/ 1 = 触发失败 / 2 = 凭据或仓库信息缺失。`test_nodes.py` 非 0 不要整轮重跑，先看日志——已测结果通常已落盘。

**push 的成败不看退出码就够了**：自建通道可能拿到**陈旧的远端 ref 广告**，git 会回 `Everything up-to-date`
并以 0 退出，而本地还有未推送提交。`push_landed()` 在退出码 0 之后再取两次事实：先 `rev-list --count
origin/<branch>..HEAD`，仍领先就 `git ls-remote --heads origin <branch>` 直问远端 sha —— 与本地 `HEAD`
相等判成功（本地跟踪 ref 陈旧，推送其实早已落地），不相等才判「未推送」并换节点重试
（known-issues 第 68、69 条；`ls-remote` 要出境，所以留在 `do_push` 的 `try` 块里）。
看到日志里「退出码 0 但远端 ref 陈旧」或「本地跟踪 ref 陈旧，但远端已是 …」都是护栏生效，不是故障。

**`denied to deploy key` 不是网络问题**：报这个错时说明 remote 被换成了 SSH，而默认密钥是**别的仓库**的
deploy key（`ssh -T git@github.com` 会直接告诉你它是哪个仓库），换节点、换内核都推不上去。
`push_once()` 会先照常推，只在命中这个错误时用 `-c remote.origin.pushurl=<同名 https>` 再推一次
（凭据走 credential helper，token 不进 URL/日志；**不写 `.git/config`、不改用户 remote**），
所以日志里出现「SSH 推送被拒…改用 HTTPS」是自动回退生效，不必人工干预（known-issues 76）。
同理，`denied` 之后若看到「非快进/分叉」，那是 `do_sync` 的 `merge --ff-only` 失败后仍照常提交造成的：
用 `git merge --no-ff` 造合并提交，**节点清单三个冲突文件一律取 `--ours`**（远端那份是 CI 原始清单、
`reachable=0`，覆盖上去等于把死节点发布出去）。

**起通道的候选按「最近通过」排序**（known-issues 79）：`pool.all_uris()` 用
`(last_ok 降序, ok_count 降序, 延迟升序)`。别看 `ok_count`——它跨天累加，老节点带着历史高分排在
今天刚通过的节点前面，实测会导致起核 20+ 次全失败。所以日志里若仍出现一长串
`[uplink] … 起核失败：探测失败`，先看这批候选的 `last_ok` 是不是今天，而不是先怀疑池内通率下降。

**纯 Python 标准库实现，无需安装任何依赖**（CI 侧也只需要 `setup-python`，无 pip 安装步骤）。

## 硬约束（平台行为，任务内部改不掉）

| 约束 | 数值 | 正确应对 |
|---|---|---|
| 单次运行墙钟上限 | **90 分钟**（超时报 `[CANCELLED] Run timed out`） | 传 `--time-budget` 主动收尾，不要压缩测试量 |
| `--time-budget` 取值 | `5400 - 已用秒数 - 600`（给自检+发布留 10 分钟） | 先 `date +%s` 记开始时刻再算 |
| 多窗口续跑 | 22:00 探测+验证 / 23:45 续跑 / 01:30 再续跑 | 后续窗口加 `--resume-tested`，**首窗口绝对不能加**；2026-11-14 起后两窗口默认停用，只在第一窗口判定需要时恢复（见下） |
| 后两个窗口空转 | 第一窗口通常已测满四内核 | 每个窗口收尾跑 `window_gate.py`：`GATE: done` 就跳过，别再白跑 90 分钟 |
| 内核顺序跑，首个内核吃光预算 | 实测首窗口 v2ray 吃满 2321s，其余三内核零数据 | 第二/第三窗口加 `--fair-budget` 均分墙钟 |
| 增量落盘 | 每内核测完立即写 available / summary / 池 | 被强杀只丢当前内核，不会新旧混排 |
| 后窗口接手时 summary 停在昨天 | 第一窗口整晚没跑（休眠/未触发），清单也是 CI 原始未探测版 | 先看 `nodes_meta.json` 的 `generated_at` 与 `reachable`：`reachable=0` 且 `generated_at` 是 CI 时刻 ⇒ 探测也归自己做，跑完 `test_nodes.py` 后补 `collect_nodes.py --probe-only --date <采集日>`（详见 known-issues 第 75 条；不补会把 2~3 万条死节点当主清单发出去） |

**测试量不设人为上限**：`--max-test` 一律给 2500，与 `layout.py` 的 `FULL_BELOW = MAX_TEST = 2500` 保持一致（10-28 从 3000 下调，理由见 known-issues 第 40 条）。不要因为「怕超时」自行降到 1000 或 600——那些数字是拍脑袋估的，与实测吞吐对不上，压了反而白少测一批；也不要自己抬回 3000，那是另外两条口径（3s 超时 / 24 并发）定下来之前的旧值。

**第 2/3 窗口自动开关（2026-11-14 起，详见 known-issues 第 65 条）**：判定权**只在第一窗口**。近 7 个有运行的夜晚首窗全部 `GATE: done` 且每晚验证耗时 ≤50 分钟 → `SWITCH: off`，把两个窗口置 PAUSED；当晚 `GATE: continue` / 有 pending 内核 / 耗时 >50 分钟 / 主窗口断档 ≥2 天 → `SWITCH: on`，当夜恢复 ACTIVE 让它们接手。状态与历史在 `Docs/window_switch.json`，`src/window_gate.py` 的 `--first-window` 写、`--check-switch`（以及不带开关的旧命令）只读。

**现行上限与「结果不理想时按什么顺序提高」见 `Docs/quota.md`**：按现状运行，连续 3 晚命中触发条件才动手，一次只动一档、观察 3 晚，不要凭感觉调参数。

## 2026-11-11 架构改造：仓库池 / 评分 / 三步测试 / 弹性（现行链路）

> 代码唯一事实来源仍是 `src/`；本节是流程摘要，参数与调整顺序见 `Docs/quota.md`，
> 上线经过见 known-issues 第 66 条。

**CI 侧（只碰 GitHub）**

- `src/repo_pool.json`（`repo_pool.py` 维护，吸收旧 `seed_repos.json`）：每天搜索命中入池，
  `pushed_at` 超过 5 天没更新 → `state=evicted`（保留 90 天复盘、不再采集），被搜索再次命中自动复活。
- 评分 `100 × (0.40·可用率 + 0.25·产量 + 0.20·新鲜度 + 0.15·延迟) × 惩罚`；
  可用率样本 <20 向先验 0.25 收缩，**产量按仓库数均分**（防搬运型聚合站霸榜）。
  高分仓 10 链接/90s、中分 6/60、低分 3/40 —— 这就是「优先从高质量仓库提取」的落地方式。
- 两级去重（完整 URI → host:port）时 `repos[]` 取**并集**，并与 `nodes/pool/pool_state.json`
  对照回填 `in_pool` 与池中已登记的仓库；`nodes_meta.json` 每节点带 `repos` / `in_pool`。
  产量统计写 `Docs/repo_yield.md`（原始条数 / 去重后归属 / 独有率）。

**本机侧（三步测试，第一窗口）**

1. TCP 可达探测：`collect_nodes.py --probe-only`，128 并发 / 1.5s，不可达整条丢弃；
2. 四内核多目标延迟：主判据 `gstatic/generate_204`，通过后**同一内核会话**补测
   GitHub / X / Cloudflare / YouTube 各自延迟（不重复启动内核，额外成本几乎为零）；
3. 带宽：`speed.cloudflare.com/__down` 2MB，只测「主目标 + ≥1 附加目标」里延迟最低的
   `DEFAULT_BW_MAX=20` 个/内核，**必须带浏览器 UA**（否则全 403，见第 64 条）。
- 产物：`nodes/available_nodes.json` + `Docs/available_nodes.md`（各目标延迟 / 带宽 / 所属仓库 /
  内核 / TCP 延迟）；四份订阅文件保持可直接导入的格式不变。
- 弹性：`--target-avail 30` 反推每内核测试量，clamp **1000**~2500（下限 2026-11-19 由 800 抬升，
  见 known-issues 第 71 条：反推用上一晚可用率，率下滑那晚恒偏小，下限会变成天花板）；
  采集仓库数按昨日可用总数在 80~120 间伸缩。
  当前因可用率 0.7~2.2% 夜夜顶到 2500，属已知结论，**不要提高 target**（见 `Docs/quota.md`）。

## 关键口径（结论，理由见参考文件）

- **探测地址用裸域 HTTPS**：默认 `https://gstatic.com/generate_204`。不能带 `www`（会命中国内缓存节点、直连就返回 204、毫无区分度），不能用明文 HTTP（可被篡改、且触发宿主明文确认弹窗打断自动化），必须走代理。
- **超时 3s、并发 24**：实测单节点 p50=1.39s / p90=1.87s，3s 只误杀 2.5%；复测收益仅 1.7% 而吞吐腰斩，故 `--retry` 默认 0。
- **只发布 TCP 可达节点**：`tcp_latency = null` 的整条丢弃（`--keep-dead` 可保留）。实测 16620 条里仅约 6800 条可达，留在订阅里只撑大文件还拖慢验证。
- **Cloudflare 前置节点整体降权**：握手 10-40ms 但回源多是死的，排在真实可达节点之后、不可达之前（否则采样 200 个只通 0-3 个）。
- **验证不跟随重定向**：3xx 直接判不可用，只认 2xx。跟着跳等于替节点访问陌生域名，既暴露本机 IP 也可能触发网络拦截弹窗。
- **每内核可用数个位数到十几个是免费节点的正常水位**，不要为数字好看换回 `www.gstatic.com` 或明文 HTTP。
- **README 链接只跟订阅文件，不跟网页**：以 `/` 结尾的地址（分类页 `v2raya.net/categories/free-nodes/`、博客文章 `blog.zrf.me/p/GUI-for-Clash/`）一律跳过——它们会占掉 `MAX_README_LINKS=10` 的名额，下载回来是 HTML、解析 0 条，还让日志误报「有链接下载成功」（known-issues 第 49 条）。

## 产物

| 位置 | 内容 |
|---|---|
| `nodes/*_sub.*` | 四内核订阅：`v2ray_sub.txt` / `xray_sub.txt`（base64）、`clash_sub.yaml`、`singbox_sub.json` |
| `nodes/nodes_uris.txt` / `nodes_meta.json` | 全量唯一节点主清单 / 每节点延迟 + 来源仓库（验证取样与仓库质量依据） |
| `nodes/available_*` | 验证后的可用清单，与上面四件一一对应 |
| `nodes/pool/` | 每内核一个池文件 + 共用 `pool_state.json`（跨天累积，可直接导入） |
| `nodes/tested_state.json` | 本日已测进度，供后续窗口 `--resume-tested` 续跑 |
| `Docs/` | `report.md`、`summary.md/.json`、`health_check.md/.json`、`known-issues.md`（知识库 + 末尾自检区块）、`collection_logs.md`、`review_logs.md`、`protocol.md`、`proxy.md`、`sources.md`、`tools-setup.md` |
| 根目录 | `CHANGELOGS.md`（按日期倒序，同天同标题替换） |
| `.workbuddy/memory/` | 项目记忆，纳入 git 跟踪 |

`collect_nodes.py` 一条命令自动串完：搜索当天更新仓库 → 读 README 取订阅链接 → 挑候选文件 → 下载解析 → 两级去重 → TCP 延迟探测排序 → 按四内核能力分流写出 4 个订阅文件 + 节点元数据 + 报告。

完整文件清单见 `references/09-outputs.md`。

## 运行后必做

0. 跑 `health_check.py`，有 critical/warn 按下方修复闭环处理
1. 读 `Docs/report.md`、`collection_logs.md`、`summary.md`、`health_check.md` 的**第一小节**（时间倒序，最新在最前）汇报
2. 提示用户：免费节点时效极短，当天导入当天用；只要低延迟精品直接导入 `nodes/pool/pool_<core>.<ext>`
3. 结果为 0 条时查网络与 GitHub 限额（匿名搜索 10 次/分、核心 60 次/时），建议配 token 重试

**配额一行的读法**：`health_check` 的「GitHub 配额剩余」现在带身份标注——
`（已配置 token ghp_…x6hY）` 表示走的是凭据文件里的 token（核心 5000/时），
`（匿名）` 表示没有任何凭据（60/时）。**`limit` 字段就是身份的指纹**：60 = 匿名桶、5000 = token 桶，
两者混杂说明取数身份和干活身份不一致（第 45 条就是这么被抓到的）。
身份判断一律调 `collect_nodes.load_github_token()`，不要在别处再写 `os.environ.get("GITHUB_TOKEN")`。

## 故障排查（修复闭环）

1. 读 `Docs/health_check.md` 的待办清单，取最靠前的 critical
2. 对照 `Docs/known-issues.md` 找同类症状（多数问题那里已有答案，条目按编号，第 31/36/37/38 条与多窗口、超时、预算均分相关）
3. 抓 **1 个失败样本**（仓库 / URI / 内核）单独复现，不要靠猜
4. 改脚本并用该样本单点回归；解析类问题重跑采集，验证类重跑 `test_nodes.py`
5. 再跑 `health_check.py`，确认 finding 消失且未引入新问题
6. 记录：`Docs/known-issues.md` 上方知识库按编号追加（现象/根因/修复/教训）、根 `CHANGELOGS.md` 按日期倒序写小节、观察项写 `Docs/review_logs.md`；行为有变化同步更新本文件
7. 提交推送（只暂存 free-nodes）

只改有证据支撑的地方。成片 `config` 是转换器有 Bug，成片 `unsupported` 是能力矩阵要对齐内核，都不代表节点质量下降。

**失败归因与数字口径（2026-10-28 起）**：
- 采集日志里 `- repo：下载失败（HTTP 404）`：**先怀疑自己拼的 URL，再怀疑上游**。
  GitHub「复制链接」给的是 `raw.githubusercontent.com/<o>/<r>/refs/heads/main/<path>`，
  解析漏掉 `refs/heads` 就会拼出 `heads/main/...` → 必然 404（known-issues 第 43 条，一天白丢约 2 万条候选）。
  确认上游是否真失效，最短路径是把 README 原文打出来和我们的请求地址比对。
  不带括号的是老日志，要自己抓样本确认。自检对「失败仓库里 ≥60% 是 404/410」降级为 warn（第 42 条）
  **第三种成因（第 77 条，2026-11-28）**：上游把产物搬到**非默认分支**（如 `rtwo2/FastNodes` 的 `outputs`），
  链接本身合法、ref 也解析出来了，但 `repo_path` 下载固定拼 `/HEAD/<path>`（默认分支）⇒ 整仓 404。
  判别法：拿链接原文里的 ref 直接打镜像，**200 就是「我们丢了 ref」**，不是通道故障。
- 采集日志里 `- repo：0 条（3/10 个链接下载失败，其余已下载但解析不到节点）`：原因是**下载**不是解析，
  自检把它计入 `pfail` 桶，不要按「解析能力不足」去改格式覆盖
- **「下载成功但 0 条」先看正文有没有 `#` 订阅头**（第 47 条）：`#profile-title` / `#subscription-userinfo`
  挡在 sing-box JSON 前面会让 `json.loads` 直接失败、兜底当纯文本抽 URI → 必然 0 条。
  `_strip_leading_comments()` 已处理；若又见 0 条，先打正文前 200 字符确认格式，别再往「文件太大/网络慢」上猜
- **「下载成功但 0 条」也要先量正文长度**（第 48 条）：镜像/CDN 边缘缓存未命中时会返回
  `200 + 0 字节`，旧代码当成功 → 回退链第一跳就返回空串，日志只剩「解析不到节点」。
  现在 `http_get()` 遇空正文抛 `EmptyBody`、日志标签 `空响应`，回退链会继续换通道。
  看到 `下载失败(空响应)` 说明**所有通道都给空**，属通道/上游问题，不是解析缺陷
- **外链不再默认走上行通道**（第 48 条）：通道只为翻 github 而建。实测同一个免费节点
  对 github 通、对某个订阅站 TLS 掐断（`SSL: UNEXPECTED_EOF`，10~15s）。
  现在非 GitHub 域名**直连优先**（`DIRECT_TIMEOUT=8`）+ 通道兜底，镜像与 jsDelivr 两条腿
  固定走直连；raw 与 contents API 仍走通道。若某域名一直失败，先区分是直连失败还是通道失败
- **仓库质量闸门只按「近 5 次实测累计 ≥20 且可用 0 个、且该结论在 7 天内」跳过**（第 46、53、59 条）：
  不要恢复「可用率 < 2% 也跳」的判据，大仓库可用率天生 0.5%~1.3%，按率切会把每天 18% 的可用节点砍掉。
  **也不要改回「单次实测直接覆盖历史」**：单次样本量在几十到几千之间波动，最小那次会把量源打成 0 可用；
  闸门命中后仓库不再实测、`tested/ok` 永不刷新，是一道单向门（11-01 实测因此掉了 54% 的候选）。
  `QUALITY_WINDOW=5`（滚动窗口）与 `BAD_REPO_TTL_DAYS=7`（结论有效期）是两个必须一起存在的护栏。
  **有效期的起算点是「最后一次真正给过它机会」而不是 `last_tested`**（第 59 条）：被跳过的仓库仍会因
  「池内复测」每天拿到几条样本、把 `last_tested` 刷成当天，`today - last_tested` 永远是 0 天，
  7 天有效期形同不存在。现在取 `max(last_collected, 样本量 ≥ min_tests 的最近实测日)`；
  跳过当天两个日期都不前进 ⇒ 每 7 天必然重新采样一次
- **外部订阅链接已带一次重试（2026-10-29 起，第 44 条）**：`URLError`（连接重置/拒绝/DNS 抖动）、
  `429`、`5xx` 会整链再走一次（429 尊重 `Retry-After`，封顶 3s）；**`404/410` 与「超时」不重试**
  （前者是死链快失败的成果，后者会翻倍单仓 90s 预算）。所以日志里还出现 `下载失败(URLError)`
  = 已经重试过一次仍然失败，属真不可达，不要再怀疑重试次数不够
- 看节点量一律看采集日志的 `- TCP 过滤：丢弃不可达 N 条（采集总量 M 条），保留 K 条`：
  **M 才是和历史可比的口径**，K 是发布量（10-28 起默认只发 TCP 可达节点），拿 K 跟历史比会误判减产

## 参考文件索引（按需读，不要一次全读）

细节都在 `Skills/free-nodes-collector/references/` 下。**一律按下面的绝对路径读**，不要按 `references/xxx.md` 相对路径解析——宿主技能目录 `~/.workbuddy/skills/free-nodes-collector/` 里的 `references` 软链指向 `Docs/`，相对解析会找错地方。只在遇到对应场景时读：

根路径：`C:\Users\bemin\WorkBuddy\Test\free-nodes\Skills\free-nodes-collector\references\`

| 什么时候读 | 文件 |
|---|---|
| 要调参数、查某个开关的默认值与含义 | `01-params.md` |
| README 一条链接都没识别到 / 候选文件挑错 / 下载老失败 | `02-collect-internals.md` |
| 想理解仓库质量分怎么算、延迟排序为何这样排、池怎么复用淘汰 | `03-quality-and-pool.md` |
| 某内核「全死」、要改能力矩阵、内核升级要查漂移 | `04-core-caps.md` |
| 验证口径、失败分层、取样排序、协议回归、重定向弹窗 | `05-verify.md` |
| GitHub 直连不通、代理建不起来、推送失败 | `06-uplink-publish.md` |
| 自检各项触发条件与完整修复闭环 | `07-healthcheck.md` |
| 节点数不足要扩量、去重规则、搜索关键词与黑名单 | `08-expansion.md` |
| 产物文件全表与目录职责 | `09-outputs.md` |
