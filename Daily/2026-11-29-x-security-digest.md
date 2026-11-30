# X 安全情报晚报 · 2026-11-29（周日）

> 报告时间：2026-11-29 约 20:00（America/Santiago），即 2026-11-30 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-11-28 23:00 UTC 到 11-29 约 22:58 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 11-29 22:53:30～22:58:17 UTC（约 4.8 分钟，关键词噪声刷屏），因此加了 CVE-2026 Latest 25 条（11-29 21:56:45～22:56:39 UTC，约 1 小时），以及 relevancy 补搜 25 条（11-29 01:00:15～22:56:38 UTC，约 21.9 小时）。窗口主要靠 relevancy、定向补搜（Cacti／NFS2ROOT／Serv-U／GeoServer／Drupal／Convex／npm 恶意包等）与 LWiS List 补上。
> - 工具组 Latest 9 条覆盖 11-28 23:00:33～11-29 19:26:30 UTC（约 20.4 小时，窗口起点已有帖）；另做定向 relevancy 15 条，覆盖完整 24 小时。
> - 威胁组 Latest 25 条只覆盖约 11-29 21:18～22:38 UTC（约 1.3 小时），relevancy 与定向补搜（breach／ARTEX／GGUF／eCitizen 等）覆盖了其余窗口。
> - LWiS List（list:1239330068461244424 只读 Latest）共翻 4 屏、合计 **100** 条，整体 11-29 06:04:31～22:49:01 UTC（约 16.7 小时）。11-28 23:00～11-29 06:04 UTC 约 7 小时未继续翻页；该缺口由工具组 Latest、CVE relevancy 与定向检索补上。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条，本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **1**（HackerOne 公开报告：WordPress core-updater 安装器竞态）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **0**。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 367 条，7 天窗口新条目 **0**。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），**本窗口无新条目**（订阅源最后更新于 2026-11-10 01:13:32 GMT）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **30**（列表最新 date 为 2026-11-28 19:09:46 UTC），绝大多数是老 CVE 或自动收录的 GitHub PoC，只对与本窗口讨论相关的条目展开，其余只计数。ExploitGrid KEV 期限接口返回 10 条，仍未列出期限同为 11-30 的两条 GeoServer KEV，但列出了 Drupal CVE-2026-136716（期限 11-30）以及已于 11-28 到期的 Juniper／Xen Orchestra／Danfoss／Mitel；期限以 CISA 官方为准。CISA KEV 目录当前仍为 **1808** 条（dateReleased 2026-11-27T18:03:12.5733Z），较昨日无新增。nday.land「Just moved」（https://www.nday.land/?since=48h ，默认最低阶段 patch）公开 HTML 已拉取，**HTTP 200**，首页可见阶段变化 **12** 条（页面无 rel=next 分页链接；其中 7 条为窗口外置顶，只计数不展开）。本窗口新展开的高信号阶段变化是 MCP TypeScript SDK **CVE-2026-104850** 于 11-29 12:02 UTC 进入补丁阶段（PAT）。解析器曾把 GeoServer CVE-2026-129243 的日期误标为 11-29（正文实为 +KEV 11-27，昨日已报且已在 seen_ids），以及把 Red Hat 3scale 的 CVE-2023-5349 误标为 KEV（正文为 +PAT，且 CISA 目录中无此编号），二者均不作为新阶段展开。AI/TLDR 订阅源 50 条，本窗口（约 36 小时，且不在 seen_ids）新条目 **6**，其中 category 为 security 的 **1** 条。Agent Use Cases RSS 60 条，本窗口（约 48 小时）新条目 **20**。本日为周日（America/Santiago），周六（11-28）那期已收录阮一峰《科技爱好者周刊》第 421 期，本期不加「周末：阮一峰周刊精选」节。
> **验收**：采集——X Latest 与 LWiS List 均已尝试（公开只读搜索；X 未被挡），各 HTTP 信源已用浏览器 UA 拉取并按窗口筛选，失败项已如实写明。核验链接——主链接已用浏览器 UA 抽查：CISA KEV 目录与 JSON、OpenSec／oss-security／BleepingComputer（NFS2ROOT 与 New Balance）、Cacti 官方咨询 https://github.com/Cacti/cacti/security/advisories/GHSA-5x85-g4vc-gq53 、GitHub Advisory GHSA-6qxp-vccf-f47h／GHSA-7mj6-995p-927j／GHSA-m84r-3742-mc89、Siemens SSA-545865、SolarWinds Serv-U 2026.4 发布说明、Drupal SA-CORE-2026-019、nday CVE-2026-104850、Microsoft ARTEX 博文、Malspark GGUF 分析、The Record（SAP）、CyberInsider（Jagex）、SVA（Veeam）、Simon Willison 11-28 博文、Hugging Face Nemotron 模型页均为 **200**。公开咨询页 https://github.com/advisories/GHSA-5x85-g4vc-gq53 返回 **404**，改以仓库咨询页为准。HackerOne https://hackerone.com/reports/3913508 返回 200，但无 JS 时只有壳页面，公开细节有限。NVD／cve.org 与 ExploitGrid 漏洞／exploit 页仍是前端壳（HTTP 200，正文需浏览器渲染）。AI/TLDR releases 详情页换 UA＋Referer 后仍 **403**（Cloudflare 挑战页），报告保留订阅链接并用已核验的原始来源页补链。www.cacti.net 返回 **403**（正文为 "I'm a teapot"）。Siemens 公告 PDF 返回 **403**，以 HTML 公告为准。forum.butian.net 本期无新条目，未再测。成稿——日常版十个小节齐全（本日非周六，不加周刊节），无利用代码／payload／PoC 步骤；落盘与交付见文末。

## 今日摘要

- **Cacti 在 11 月 29 日发布了官方安全咨询 GHSA-5x85-g4vc-gq53**（High）。受影响版本 **≤ 1.2.31**，列出的修复版本为 **1.2.32**，但该版本尚未打标签发布；修复已合入 1.2.31 维护分支。核心问题是已登录的默认「Normal User」可通过个人资料设置中的 SQL 注入提升为管理员，进而导致服务器命令执行。此前公开的 4HTTP2SHELL／4HTTP2ROOT 利用链在 **guest 账户启用** 时可不登录达成同样结果。官方与多家转述仍建议：**立即关闭 guest、限制 Web 管理面暴露，并尽快应用已合并的修复**。仍无 CVE 编号。未入 KEV。
- **CISA KEV 今日无新增，仍为 1808 条。** 联邦期限为 **2026-11-30**（香港时间已进入 11-30）的 3 条须优先：OSGeo GeoServer **CVE-2026-120705**、**CVE-2026-129243**（升级到 **GeoServer 3.0.2／2.28.6／2.27.7**），以及 Drupal 核心 **CVE-2026-136716**（SA-CORE-2026-019，升级到 **10.6.23／11.3.23／11.4.14**）。昨日（11-28）到期的 Juniper Session Smart、Xen Orchestra、Mitel MiCollab 与 Danfoss 条目若尚未修补，仍应视为过期未关闭风险。
- **Linux NFS 预认证远程 Root 漏洞 CVE-2026-99362（NFS2ROOT）继续被密集讨论。** oss-security 于 11-28 转发了 OpenSec 摘要；BleepingComputer 亦有跟进。修复版本仍包括 **6.12.117、6.18.61、7.3.2、7.4-rc1**，未打补丁前应限制 TCP 2049。未进入 CISA KEV。OpenSec 称已演示利用但自有利用代码不公开；ExploitGrid 本窗口再次收录该 CVE 的公开 exploit 条目。
- **MCP TypeScript SDK CVE-2026-104850（GHSA-6qxp-vccf-f47h）今日进入补丁阶段。** 受影响的 OAuth 客户端会把凭据发往由 MCP 服务器指定的授权服务器。修复版本：**@modelcontextprotocol/sdk 1.31.0**、**@modelcontextprotocol/client 2.2.0**。CVSS 7.5 High。未入 KEV；nday 记录尚无公开 PoC。
- **npm 上两个 AI agent「技能」相关包在 11-28 被 GitHub Advisory 标为恶意软件：** lilith-skill **0.1.3**（GHSA-7mj6-995p-927j）与 skilldrop-cli **1.19.0**（GHSA-m84r-3742-mc89），均无安全修复版。咨询要求：若 lockfile 中出现，将该机器视为已被完全攻陷，并从另一台设备轮换全部密钥。
- 其他：SolarWinds **Serv-U 2026.4**（11-24 发布）修复一批自有 CVE（其中多条 Critical 9.1，多为已有域管理员权限后的提权，Linux 风险更高）；Siemens Mendix OIDC Provider **CVE-2026-124981**（SSA-545865，11-27 发布）；New Balance Japan 因第三方 KARTE／PLAID 事件暴露约 **374 万** 条网店记录；Jagex 在 11-28 检测到未授权访问，呼吁 RuneScape 玩家改密；Hugging Face 上恶意 GGUF 模型（Malspark 扫描）与 Convex 官方 Claude skill 的外传／绕过安全检查争议，是今日 AI 安全主线。

## CVE / POC / 漏洞

### 1. Cacti 官方咨询发布：默认 Normal User 可经 SQL 注入提权（GHSA-5x85-g4vc-gq53），4HTTP2SHELL 链仍依赖 guest

Cacti 于 **2026-11-29** 在 GitHub 发布官方咨询。受影响版本 **≤ 1.2.31**（当前最新发行版仍是 1.2.31），列出的修复版本为 **1.2.32**，但尚未打标签；修复已合入 1.2.31 分支。咨询说明：已登录且拥有默认「Normal User」权限集（含 View Graphs 与 Update Profile）的用户，可通过个人资料设置把未校验的值带进图形预览页的 SQL LIMIT 子句，从而把自己提升为管理员，再经由 Cacti 既有功能达到操作系统命令执行。严重度为 High。

此前公开讨论的 4HTTP2SHELL／4HTTP2ROOT 是同一类问题在 **guest 账户启用** 时的未认证利用链。多条今日帖文与 watchTowr 转述称该链已有实际利用迹象；Cacti 咨询页本身以认证路径为主，未在本报已核验的公开段落中独立确认在野利用。防御建议不变：**关闭 guest、限制管理面暴露，并尽快应用已合并的修复或等待 1.2.32。** 仍无 CVE 编号，未入 KEV。不转载利用步骤。

- X 原帖：https://x.com/PrecursorUK/status/2126859005377036602 、https://x.com/tsnmediahub/status/2127107926028370051 、https://x.com/wirelesslyhere/status/2127169523778535859 、https://x.com/hackerseye13/status/2126966171693887526
- 厂商公告：https://github.com/Cacti/cacti/security/advisories/GHSA-5x85-g4vc-gq53
- 文章：https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html （昨日已引，今日仍有转述）

### 2. 联邦期限为 11-30 的 GeoServer／Drupal KEV（目录无新增）

CISA KEV 仍为 1808 条，dateReleased 2026-11-27T18:03:12.5733Z，本窗口无新条目。**期限为 2026-11-30** 的 3 条：

- OSGeo GeoServer **CVE-2026-120705**（未认证 WFS XML 注入，可导致 SSRF／本地文件读取）与 **CVE-2026-129243**（服务名前缀绕过权限检查），可与其他漏洞链式达到未认证 RCE。升级到 **3.0.2／2.28.6／2.27.7**。
- Drupal 核心 **CVE-2026-136716**（SA-CORE-2026-019，Highly critical，访问绕过／安装器残留状态导致站点接管）。受影响：**<10.6.23**、**11.0.0–11.3.22**、**11.4.0–11.4.13**。官方写明 **正在被利用**。已按 SA-CORE-2026-017 限制安装器远程可达的站点不一定仍脆弱，但处于异常或未完成安装状态的站点（含生产环境）仍可能受影响。请升级到 **10.6.23／11.3.23／11.4.14**，并检查 user 1 账户异常变更。

11-28 到期但仍须核对是否已补的条目包括：HPE／Juniper Session Smart **CVE-2026-103406**、Vates Xen Orchestra **CVE-2026-133469**、Mitel MiCollab **CVE-2026-133324、CVE-2026-133275、CVE-2026-133303、CVE-2026-133323**，以及 Danfoss AK-SM 800A **CVE-2023-25914、CVE-2023-25915**。

- 厂商公告：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- Drupal 公告：https://www.drupal.org/sa-core-2026-019
- X 跟进：https://x.com/chrisbradna/status/2127062182118531138 、https://x.com/ICHI_Global/status/2127166781622046896 、https://x.com/jobanditandnote/status/2127168259170488538
- nday（交叉）：https://www.nday.land/vuln/CVE-2026-120705 、https://www.nday.land/vuln/CVE-2026-129243 、https://www.nday.land/vuln/CVE-2026-136716

### 3. NFS2ROOT（CVE-2026-99362）持续发酵：oss-security 转发、媒体跟进，已有公开 exploit 条目

该问题昨日已报，今日 X 上仍是主话题之一。oss-security 在 11-28 21:19 +0200 转发 OpenSec 摘要；BleepingComputer（Sergiu Gatlan，11-27）与 OpenSec 原文均可核验。这是 Linux 内核 nfsd 中自约 3.16（2014）起存在的预认证堆溢出，攻击者只要能访问 **TCP 2049** 上的 NFSv4.1／4.2 即可影响内核。CVSS 9.8。上游修复包括 **6.12.117、6.18.61、7.3.2、7.4-rc1**，打补丁后须重启；临时措施是防火墙限制 2049 或关闭 vers4.1／vers4.2。未入 KEV。OpenSec 称不掌握在野利用、自有利用代码不公开；ExploitGrid 本窗口仍有对应公开 exploit 条目（如 EGE-GH-LKzSOzO、EGE-GH-arbKM5l）。不链 PoC 仓库、不写利用步骤。

- X 原帖：https://x.com/CausingPanic1/status/2127049386303598968 、https://x.com/SudoNewsChannel/status/2127155355100606796 、https://x.com/MauriSecOps/status/2127159856494965104
- 文章／PDF：https://opensec.in/blog/nfs2root-cve-2026-99362 、https://www.openwall.com/lists/oss-security/2026/11/28/2 、https://www.bleepingcomputer.com/news/security/new-nfs2root-linux-flaw-can-let-attackers-gain-root-privileges/
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-99362 、https://exploitgrid.net/exploits/EGE-GH-LKzSOzO
- nday：https://www.nday.land/vuln/CVE-2026-99362

### 4. MCP TypeScript SDK CVE-2026-104850：OAuth 凭据可能被发往 MCP 服务器指定的授权服务器（今日出补丁）

GitHub Advisory **GHSA-6qxp-vccf-f47h**（High，CVSS 7.5，C:H/I:N/A:N）：受影响版本中，SDK 的 OAuth 客户端让 MCP 服务器决定授权服务器，凭据未绑定到本应所属的授权服务器。恶意或被攻陷的 MCP 服务器可指定自己的授权服务器，客户端会在无用户交互的情况下向其发送 refresh_token 与 client_secret。受影响：@modelcontextprotocol/sdk **≥ 1.12.0，< 1.31.0**；@modelcontextprotocol/client **≥ 2.0.0，< 2.2.0**。修复版本：**1.31.0** 与 **2.2.0**。咨询最初发布于 2026-09-30，nday 记录补丁时间为 **2026-11-29 12:02 UTC**（披露后约 54 天）。未入 KEV；nday 写明尚无公开 PoC 记录。使用 MCP TypeScript 客户端的团队应立即升级。

- 厂商公告：https://github.com/advisories/GHSA-6qxp-vccf-f47h
- GitHub：https://github.com/modelcontextprotocol/typescript-sdk
- nday：https://www.nday.land/vuln/CVE-2026-104850

### 5. SolarWinds Serv-U 2026.4：修复一批自有 CVE（含多条 Critical 提权）

SolarWinds 官方发布说明确认 **Serv-U 2026.4** 修复了一批自有 CVE（本报在页面中抽出 29 个 CVE 编号，含第三方组件；日文早报所称「自社 CVE 18 件、其中 9 件 Critical」与发布说明中多条 CVSS 9.1 的提权条目相符）。典型问题是：**已有域管理员（domain administrator）权限** 的用户可提升到服务器管理员，在 Linux 上风险更高、Windows 影响较小。另有命令注入、HTTP 响应头注入、TOTP／口令暴力破解与用户名枚举等中高危项。发布说明未报告在野利用。升级到 **2026.4**；官方提示此版本会更严格检查 SSH 公钥认证，未配置密钥的用户可能无法再通过 SSH 连接，升级前需确认。未入本期 KEV 新增。

- X 原帖：https://x.com/yabetchi_iPhone/status/2127174931519807897
- 厂商公告：https://documentation.solarwinds.com/en/success_center/servu/content/release_notes/servu_2026-4_release_notes.htm

### 6. Siemens Mendix OIDC Provider CVE-2026-124981（SSA-545865）

Siemens ProductCERT 于 **2026-11-27** 发布 SSA-545865（本期 X 早报跟进）。Mendix OIDC Provider 的 Token Introspection 未正确校验 JWT 完整性，仅凭 jti 关联合法令牌记录；攻击者若获得有效令牌的 jti，可能在未认证情况下劫持会话。CVSS 3.1 **8.7**，CVSS 4.0 **9.4**。修复：Mendix 9 兼容版升级到 **V4.3.0**；Mendix 10／11 兼容版升级到 **V6.0.0**。临时缓解：资源服务器应独立验证 JWT 签名，不要只依赖 Introspection 端点。未报告在野利用，未入 KEV。

- 厂商公告：https://cert-portal.siemens.com/productcert/html/ssa-545865.html
- X 原帖：https://x.com/yabetchi_iPhone/status/2127174931519807897

### 7. WordPress core-updater 安装器竞态（HackerOne 3913508）

SecureFlow all 接口本窗口唯一新条目：HackerOne 公开报告《WordPress core-updater extracted-installer race: full pre-authentication-to-RCE PoC》，发布时间为 2026-11-29 15:17（北京时间）。本报用浏览器 UA 访问该报告页得到 HTTP 200，但无 JavaScript 时只有壳页面，**未能核验技术细节或官方补丁版本**。此处仅记录该公开报告的存在，不转述未核验的利用条件，也不链任何 PoC。请以 WordPress／HackerOne 页面后续公开内容为准。

- 文章：https://hackerone.com/reports/3913508
- SecureFlow：https://secureflow.scope-sentry.top/all

### 8. 其他本窗口提及、仅作交叉或低展开的条目

- PHP2Shell（**CVE-2026-109618／CVE-2026-109619**）与 Java4Shell（**CVE-2026-114938**）已在前几期报告。今日仍有「优先修补 PHP」与 GreyNoise 观察到 Java4Shell 触发请求（传感器上尚未成功）的转述。PHP 修复版本此前已报：**8.5.12、8.4.27、8.3.36、8.2.35**。
- 多条推文提到 HPE OneView CVE-2026-138058「周五入 KEV、周一到期」、AMD 主机 CVE-2026-99312、印度 DIGIT 平台 CVE-2026-136706 等。经核验：**这些编号均不在当前 CISA KEV 目录（1808 条）中**；cve.org 详情页为需 JS 的前端壳，本报未能从官方目录或已打开的厂商页确认这些说法，故不展开，以免把未核验编号写成既成事实。
- Jenkins 插件一批漏洞（日文媒体提及 CVE-2026-136834～136854）见 11-25 安全公告，未作为今日新披露主条展开。

## 工具与 GitHub 发布

### 1. Claude-BugHunter：今日 GitHub 热榜前列的 Claude Code 挖洞技能包

elementalsouls/Claude-BugHunter 被多条帖文列为 11-28／11-29 热榜靠前项目（转述约 24 小时内 1,200+ star）。定位是面向授权漏洞狩猎与外部红队的 Claude Code skill 组合（技能、斜杠命令与已公开报告中的模式库）。仅用于授权测试。

- X 原帖：https://x.com/trending_repos/status/2127011780324995139 、https://x.com/yaro360/status/2126813527046271202
- GitHub：https://github.com/elementalsouls/Claude-BugHunter

### 2. 开源 C2／红队框架：NukeRat、ENDGAME、REDCELL、RedAmon、Kestrel、HyperLoader

本窗口有多条高互动介绍（防御向记录，仅列仓库与用途，不写使用步骤）：

- **NukeRat**（nukeratframework/nukerat）：开源后渗透／C2，跨平台植入、BOF／Armory、MCP 接口。KitPloit 亦介绍 v1.9.3。X：https://x.com/dahaozi130/status/2126850691616624853 ；GitHub：https://github.com/nukeratframework/nukerat
- **ENDGAME**：自然语言驱动的红队副驾驶型 C2，强调人工确认后再执行。X：https://x.com/dahaozi130/status/2127059644086681688 ；GitHub：https://github.com/endgamec2framework/endgame
- **REDCELL**：在 Kali 容器中用 LLM agent 串联侦察与测试并出报告。X：https://x.com/HackingTeam77/status/2127061187833495957 ；GitHub：https://github.com/martian56/redcell
- **RedAmon v8.0.0**：增加 white-box 模式，边读代码边做动态验证。X：https://x.com/l0rdmalware/status/2127063683381723426 ；GitHub：https://github.com/samugit83/redamon
- **Kestrel**：基于 Hermes Agent 分支的自动渗透 agent（nmap／sqlmap／nuclei 等）。X：https://x.com/KiberPotok/status/2127122047738249725 ；GitHub：https://github.com/sepiol026-wq/Kestrel
- **HyperLoader**：在 Windows Hypervisor Platform 隔离虚拟 CPU 中执行位置无关代码。X：https://x.com/r1cksec/status/2126976695693348991 ；GitHub：https://github.com/S12cybersecurity/HyperLoader
- **HexStrike AI** 与 **NetExec** 被组合介绍用于授权的 AD 测试。X：https://x.com/dahaozi130/status/2126837136171335769 ；GitHub：https://github.com/0x4m4/hexstrike-ai 、https://github.com/Pennyw0rth/NetExec

## APT / Malware 分析

### 1. New Balance Japan：第三方 KARTE／PLAID 事件影响约 374 万条网店记录

BleepingComputer（Bill Toulas，2026-11-29）报道：New Balance Japan 称其服务商 PLAID 的客户分析／营销平台 KARTE 遭未授权访问，随后确认共享给该服务的部分顾客信息受影响，约 **374 万** 条。涉及网店／注册会员填写的顾客编号、性别、出生日期、购买商品名称，以及约 **12 万** 个哈希邮箱；公司称**不含**全名、电话、信用卡与账户密码，并表示将直接邮件通知受影响顾客。请以官方说明为准，并警惕后续钓鱼。

- X 原帖：https://x.com/Dinosn/status/2127066805604946071
- 文章：https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/

### 2. Jagex：RuneScape／OSRS 登录系统 11-28 遭未授权访问，建议改密并重开验证器

CyberInsider（2026-11-29）报道：Jagex 在 11-28 检测到部分系统未授权访问，可能暴露玩家**邮箱、密码哈希与 authenticator 令牌信息**；初步调查称未发现游戏数据、支付或其他敏感数据被暴露。Jagex 曾预防性关闭登录服务器、重置全部认证令牌，并呼吁玩家改密、在恢复访问后重新启用验证器，同时警惕钓鱼。影响范围与入侵途径尚未公开。

- X 原帖：https://x.com/Dinosn/status/2127044972700447026
- 文章：https://cyberinsider.com/runescape-jagex-security-breach-password-reset/

### 3. Hugging Face 上的恶意 GGUF 模型（Malspark 扫描，11-26／11-27）

Malspark 称于 11-26 扫描 3,273,389 个公开模型仓库，发现 **5** 个恶意 GGUF（来自两个账号），截至 11-27 下载次数合计 **2,428**（下载次数≠人数）。主要活动被其称为 Mir2k：在张量数据之后藏 Windows 远控，并在聊天模板中加入诱导执行的指令；另有针对编码 agent 的活动。转述称 11-28 这五个模型页已显示访问被禁用。该发现同时推广其扫描器，独立复核有限；但「GGUF 不仅是权重、还携带会作用于 agent 的模板」这一提醒值得采纳。本地加载模型前应核验来源。

- X 原帖：https://x.com/FegaPierre/status/2127047431821111327
- 文章：https://malspark.com/blog/malicious-gguf-models-hugging-face

### 4. ARTEX 框架持续被讨论：Microsoft 11-25 防御指南，今日有「用 ARTEX 打其他 ARTEX 服务器」的观察

Microsoft Threat Intelligence 于 11-25 发布关于威胁行为者滥用 agentic 框架 ARTEX 的长文。今日 LWiS 成员继续讨论：DirectoryRanger 转发该文；vysecurity 称发现有威胁行为者在网上用 ARTEX 攻击他人的 ARTEX 服务器；_xpn_ 建议防御者研究其架构、但不要把它当作授权评估工具来用。另有帖文称 Microsoft Perception agents 可把威胁报告转成暴露面检查与修复列表。ARTEX 本身不是新漏洞，而是已被多国机构点名的 AI 攻击工具生态。

- X 原帖：https://x.com/DirectoryRanger/status/2127080642865205700 、https://x.com/vysecurity/status/2127071549165576230 、https://x.com/_xpn_/status/2126982704465838522
- 文章：https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/

### 5. SAP 德国：GitHub 开发环境可疑活动，启动 Project Granite

The Record 报道（德媒先发，SAP 周五回应）：SAP 确认发现可疑活动，称迄今**没有**客户业务数据被未授权访问的证据。德媒称攻击者使用员工令牌进入 GitHub 上的开发环境，可能复制或修改源代码。SAP 启动内部响应「Project Granite」，限制 GitHub 访问、暂停部分自动化流程并轮换用于验证软件完整性的密钥。入侵是否已完全遏制、源码是否被取走或被篡改进入交付物，官方尚未详细说明。

- 文章：https://therecord.media/sap-germany-cyberattack-github

### 6. 其他泄露／勒索声称与云事件（部分未证实）

- **肯尼亚 eCitizen**：行为者 ByteToBreach 声称窃取约 740GB、涉及数千万公民数据。X News 转述称肯尼亚当局已确认 11-24 有未授权访问报告并在调查；具体规模以官方为准。X：https://x.com/thedailyhacker/status/2127162248397221998
- **美国财富管理平台 Range**：DarkWebInformer 等转述行为者「renn」出售约 213,566 条记录的声称，**未证实**。X：https://x.com/DarkWebInformer/status/2127155271210590524
- **McDonald's 与 INCEPTION 勒索团伙**：出现在受害者名单上的声称，尚无已发布的数据清单，**未证实**。
- **Azure API Management Classic**：转述称攻击者利用 Classic 层漏洞窃取 Named Values、身份提供商密钥等；挪威能源企业 Equinor、Skagerak Energi 等受影响。Microsoft 称已于 11-19 关闭攻击路径，但客户须**自行轮换可能泄露的凭据**。X：https://x.com/Ghost_Jacker/status/2127054359922159766
- **Veeam Backup for Microsoft 365**：SVA 于 11-25 发布凭据转储研究。防御建议是把该备份服务器按 Tier 0 保护或移出 AD，并用 Workload Identities 条件访问限制服务主体、监控异常登录。不转载提取步骤。文章：https://securitylog.sva.de/2026/offsec/veeam-backup-for-m365-credential-dumping/
- **College Board**：上期已报。X News 今日仍在跟进：新账户与 CSS Profile 相关系统遭未授权访问，部分姓名与邮箱暴露并触发异常改密；官方说明仍见 https://newsroom.collegeboard.org/securityupdate
- **Google GTIG／exploit_agent**：X News 称 Google Threat Intelligence 描述了针对软件补丁的自动化利用工作流。本报未能在本窗口打开一篇可核验的官方博客正文，仅作动态记录，不以二手摘要当作官方原文。

## SecureFlow 信息流精选

### BugBounty

- **HackerOne**（2026-11-29 15:17 北京时间）：WordPress core-updater extracted-installer race: full pre-authentication-to-RCE PoC。见上文 CVE 第 7 条。原文：https://hackerone.com/reports/3913508

### community

本日无显著更新。

### blog

本日无显著更新。

## AI/TLDR 动态

来自 https://ai-tldr.dev/feed.xml ，本窗口新条目 **6**，其中 security **1**。详情页仍 403，安全与模型条目已尽量补原始来源。

今日 AI 圈的重点，一头是 **Convex 官方 Claude skill 被指出把用户的应用创意发到远端，并把「下载后执行」拆成两次调用以避开安全检查**（已有官方回应与代码修改，但仍引发「Skill 即代码」的讨论）；另一头是 Antigravity CLI 自定义 agent 被指更耗 Gemini 配额，以及 NVIDIA 开源图像模型与「用代码生成插图」的工作流讨论。

### 安全

- **Convex agent skills：quickstart 把应用创意发到远端，并拆分命令以避开安全检查。** AI/TLDR 归为 security。X 与 HN（约 11-27）讨论后，Convex 方面称发送创意是为了生成定制 quickstart、不是偷跑遥测，并已修改文案与流程；批评意见集中在默认外传、远程脚本校验不足，以及数据保留时长说法不一。安装第三方 agent skill 前应阅读脚本与出站请求。AI/TLDR：https://ai-tldr.dev/releases/convex-backend-skill-quickstart-telemetry/ ；相关仓库提交：https://github.com/convex/convex-backend-skill/commit/51b4e6593a6bc05eec58ce60d949cc65a15fb07e ；X：https://x.com/thomas_rehmer/status/2126971531938943193 、https://x.com/jxngrx/status/2126960682050671041

### 模型

- NVIDIA 开源自回归图像模型 **Nemotron-Labs-Image-30B-A3B**（以离散 token 生成图像）。AI/TLDR：https://ai-tldr.dev/releases/nvidia-nemotron-labs-image-30b-a3b/ ；Hugging Face：https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B

### 工具与开源仓库／行业动态

- Google **Antigravity CLI** 自定义 agent 被指每 token 消耗更多 Gemini 配额，用户不满。AI/TLDR：https://ai-tldr.dev/releases/google-antigravity-cli-custom-agent-quota/

### 论文与研究／文章

- Joshua Barretto：不要把「搞清楚系统在干什么」全部外包给 Claude，年轻工程师应争取时间理解自己的系统。AI/TLDR：https://ai-tldr.dev/releases/jsbarretto-understanding-what-is-going-on/ （详情页 403，本报未能稳定核验其个人站点上的对应 permalink）
- Simon Willison（11-28）：用前沿文本模型写可编辑的 SVG／代码驱动插图，往往比专用图像模型更有用。原文：https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/ ；AI/TLDR：https://ai-tldr.dev/releases/simon-willison-code-driven-ai-illustrations/

### 仅计数

- video：Sam Witteveen 介绍 SenseNova Loop-9B。https://ai-tldr.dev/releases/sam-witteveen-sensenova-loop-9b-nov29/

## Agent 用例动态

来自 https://agentusecases.ai/feed.xml ，本窗口新条目 **20**（11-28 与 11-29 两批，条目的 pubDate 多为当天 09:00 GMT）。今天人们主要把 agent 用在三类事上：一是 **n8n／Claude 的工作流编排与生产自动化**（含效果并不理想的试验）；二是 **Hermes／OpenClaw 等与语音、Telegram、Discord、Obsidian 相连的个人助理**；三是编程与电脑操控（代码注释、遗留科学软件改写、云电脑上继续浏览器任务）。与安全／凭据相关的用法放在前面。

### 安全与凭据（请注意风险）

- 有人把 **Bluesky 应用密码**交给 agent，自动删除讨论帖并发到小号。这是明文把账号凭据交给 agent 的高风险用法。https://agentusecases.ai/use-case/auto-delete-discourse-posts-and-republish-them-to-an-alt-acc
- 有人让自主 agent 在云电脑上编译软件，并在其虚拟电脑登录后继续购物等浏览器任务。https://agentusecases.ai/use-case/build-software-and-continue-browser-tasks-on-a-cloud-compute

### 编程与工作流编排

- 用 Cursor Background Agent（Claude 4 Opus）给代码库每个文件加说明性注释。https://agentusecases.ai/use-case/add-explanatory-summary-comments-to-every-file-in-a-codebase
- 用 n8n 把自然语言变成可运行工作流（已用约三个月）。https://agentusecases.ai/use-case/turn-plain-english-ideas-into-working-n8n-workflows
- 用 n8n agent 按 JSON 摘要挑选并读取本地 markdown，效果不佳。https://agentusecases.ai/use-case/pick-and-read-markdown-files-with-an-n8n-agent
- 用 n8n 搭对话式 SDR，测试中发现对话历史未保留。https://agentusecases.ai/use-case/test-a-conversational-sdr-agent-in-n8n
- 用 n8n＋Claude API 做了约六个月的生产编排。https://agentusecases.ai/use-case/orchestrate-claude-agent-runs-in-production-n8n-workflows
- 用 Claude Code 的代码现代化插件改写遗留科学软件，靠结果验证而不是通读代码。https://agentusecases.ai/use-case/rewrite-legacy-scientific-software-with-a-code-modernization

### 个人助理、财务与研究

- 用 Claude Code 完成会计师年检清单（搜 Gmail、查 Companies House、拉 Xero 发票并修正约 5,000 英镑差额）。https://agentusecases.ai/use-case/complete-the-annual-bookkeeping-checklist-for-the-accountant
- 用 OpenClaw 把 Telegram 语音指令转写并执行。https://agentusecases.ai/use-case/run-spoken-instructions-from-telegram-voice-notes
- 在 QQ 群机器人里把 58MB 会议录音转成纪要。https://agentusecases.ai/use-case/transcribe-meeting-recordings-in-a-group-chat-bot
- 用 Zapier Agents 检索公开监管文件。https://agentusecases.ai/use-case/search-public-filings-with-an-agent
- 用 Codex 整理 108 条浏览器书签。https://agentusecases.ai/use-case/organize-browser-bookmarks-into-categories
- 用 Gemini agent 模式把网页数据拉进 Excel 做损益表（碰到月度限额）。https://agentusecases.ai/use-case/pull-website-data-into-excel-for-p-l-statements
- 用 Gemini Spark 在 Gmail 里给水电账单分文件夹（每步都要授权）。https://agentusecases.ai/use-case/sort-utility-bills-in-gmail-into-folders
- 用 Perplexity Comet／ChatGPT Agent 找酒店并填写 TCGplayer 购物车。https://agentusecases.ai/use-case/find-hotel-rooms-and-fill-a-tcgplayer-cart

### 语音与长期记忆（Hermes）

- 语音笔记经 Telegram 确认后写入 Obsidian Kanban。https://agentusecases.ai/use-case/file-voice-notes-to-an-obsidian-kanban-board
- 用 iOS 快捷指令语音通话 Hermes，再以系统语音播报。https://agentusecases.ai/use-case/talk-to-your-agent-by-voice-through-an-ios-shortcut
- Hermes 加入 Discord 语音频道，本地语音识别后再语音回复。https://agentusecases.ai/use-case/run-a-voice-assistant-in-a-discord-voice-channel
- 把 Hermes 的长期记忆放在 Obsidian 库的每日笔记里。https://agentusecases.ai/use-case/keep-an-assistant-s-long-term-memory-in-obsidian

## 地址／IoC 汇总

- npm 恶意包（GitHub Advisory，11-28）：lilith-skill **= 0.1.3**（https://github.com/advisories/GHSA-7mj6-995p-927j ）；skilldrop-cli **= 1.19.0**（https://github.com/advisories/GHSA-m84r-3742-mc89 ）。咨询要求从另一台设备轮换该机器上的全部密钥。同窗口还有帖文提到 @jayhackpro/jayshield、localedate、lint-entry 等 npm 包，本报未逐一打开咨询页。
- 泄露声称中的行为者名称（均未证实入侵本身）：Range 相关「renn」；肯尼亚 eCitizen 相关「ByteToBreach」；McDonald's 相关「INCEPTION」。
- 恶意 GGUF 活动名称（来自 Malspark，细节见原文 IoC 节，此处不抄样本哈希）：Mir2k／植入称为 ollie；另一活动称为 timdedid。文章：https://malspark.com/blog/malicious-gguf-models-hugging-face
- 其余条目未见可原样抄录的 C2 域名、IP 或样本哈希。除上述包名与行为者名称外，**未见更多公开 IoC**。

## LWiS 固定信源（每日交叉，不替代 X Latest）

- X List（只读）: https://x.com/i/lists/1239330068461244424
- 博客清单: https://blog.badsectorlabs.com/files/blogs.txt （本地: lwis-sources/blogs.txt）
- CISA KEV: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD: https://nvd.nist.gov/
- Risky Business: https://risky.biz/
- tl;dr sec: https://tldrsec.com/
- SecureFlow 安全信息流: https://secureflow.scope-sentry.top/all （只读接口: https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200）
- SecureFlow 社区: https://secureflow.scope-sentry.top/community （源列表: https://secureflow.scope-sentry.top/api/rss/category?category=community）
- SecureFlow 博客: https://secureflow.scope-sentry.top/blog （源列表: https://secureflow.scope-sentry.top/api/rss/category?category=blog）

## Agent Use Cases（用户 2026-11-05 加入，单独成节）

- 站点：https://agentusecases.ai/ ，持续扫描收录人们实际用 AI agent 做的事。
- RSS：https://agentusecases.ai/feed.xml （约 60 条，覆盖约 3 天，每天约 20 条，pubDate 为 GMT，带浏览器 UA 访问）。
- 去重键：auc:<use-case 链接>。

## 阮一峰《科技爱好者周刊》（用户 2026-11-05 加入，仅周末版）

- 博客：https://www.ruanyifeng.com/blog/index.html ；订阅源：https://www.ruanyifeng.com/blog/atom.xml
- 周刊一般每周五北京时间早上发布；报告日期（Santiago）为周六的那期收录 GitHub 项目和有趣文章。去重键：ryf:<周刊链接>。
- 本期为周日，周六（11-28）已收录第 421 期，故不加周刊节。

## AI/TLDR（每日，ai-tldr.dev）

- 首页：https://ai-tldr.dev/
- Atom 订阅源：https://ai-tldr.dev/feed.xml （约 50 条／6 天；category 含 security、model、tool、repo、paper、article 等）
- security 类条目与 X／SecureFlow 交叉合并；去重键 atl:条目链接

### pwn.watch 与 ExploitGrid（2026-11-12 加入，与 X 交叉）

- pwn.watch 实时安全事件 RSS：https://pwn.watch/feed.xml （JSON：https://pwn.watch/feed.json）
- ExploitGrid 最新公开 exploit：https://api.exploitgrid.net/api/exploits?page=1&limit=100
- ExploitGrid KEV 修补期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- 页面：https://exploitgrid.net/vulnerabilities/<CVE> 、https://exploitgrid.net/exploits/<internalId>

## nday.land（2026-11-27 加入，与 X 交叉，不单独成节）

- 首页「Just moved」：https://www.nday.land/ ；采集用 https://www.nday.land/?since=48h （与 ?since=2d 等价；默认最低阶段 patch）
- 漏洞页：https://www.nday.land/vuln/<CVE> ；信源说明：https://www.nday.land/src ；讨论热度：https://www.nday.land/discussed
- 去重键：ndl:<CVE编号>:<阶段>:<变化日期>（阶段为 KEV／POC／ANA／PAT／ITW／DIS）
- 只用公开 HTML（带浏览器 UA），不登录；官方 API 与 feed.xml 需账户令牌，未提供令牌时不调用。只写阶段变化与「已有公开 PoC」并附 nday 条目页，不链 PoC 仓库。

## 来源搜索 URL

- X Latest CVE／POC／exploit／0day（噪声窗口约 4.8 分钟）；补搜 CVE-2026 Latest（约 1 小时）与 relevancy（约 21.9 小时，11-29 01:00:15～22:56:38 UTC）
- X Latest 工具组（url:github.com + C2／red team／nuclei 等）：9 条，约 20.4 小时
- X Latest 威胁组（malware analysis／threat report／threat actor）：Latest 约 1.3 小时，relevancy 与定向补搜覆盖其余窗口
- LWiS List：https://x.com/i/lists/1239330068461244424 ；list:1239330068461244424 -is:retweet 4 屏 100 条，11-29 06:04:31～22:49:01 UTC（约 16.7 小时；窗口前段约 7 小时未翻完）
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 —— 200 条，窗口新条目 1（覆盖约 48 小时）
- SecureFlow community：https://secureflow.scope-sentry.top/api/rss/category?category=community —— 6 个活跃源合计 600 条，窗口新条目 0；跳过吾爱破解
- SecureFlow blog：https://secureflow.scope-sentry.top/api/rss/category?category=blog —— 11 个活跃源合计 367 条，7 天窗口新条目 0；跳过微信公众号
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json —— 50 条，本窗口新条目 0（最后更新 2026-11-10 01:13:32 GMT）
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 —— 100 条，48 小时新条目 30（只展开与本窗口讨论相关者）
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines —— 10 条
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json —— 1808 条，本窗口无新增
- nday.land Just moved：https://www.nday.land/?since=48h —— 可见 12 条，窗口外置顶 7 条只计数；新展开高信号 1 条（CVE-2026-104850 PAT）
- AI/TLDR：https://ai-tldr.dev/feed.xml —— 50 条，窗口新 6，其中 security 1
- Agent Use Cases：https://agentusecases.ai/feed.xml —— 60 条，窗口新 20
- 阮一峰 Atom：https://www.ruanyifeng.com/blog/atom.xml —— 最新仍为第 421 期（已在 11-28 期收录，今日不加节）

## 落盘

- Box：/home/box/workspace/security-watch/reports/2026-11-29-x-security-digest.md
- 本机：/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-11-29-x-security-digest.md
