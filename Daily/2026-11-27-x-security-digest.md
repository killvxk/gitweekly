# X 安全情报晚报 · 2026-11-27（周五）

> 报告时间：2026-11-27 约 20:00（America/Santiago），即 2026-11-28 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-11-26 23:00 UTC 到 11-27 约 23:03 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest 25 条只覆盖 11-27 22:56:00～22:59:25 UTC（约 3.4 分钟，CVE／POC／exploit 关键词噪声刷屏），所以加了 relevancy 补搜 25 条（11-26 23:04:36～11-27 21:56:11 UTC，约 22.9 小时），以及 GeoServer／Drupal、Cacti、CISA KEV、vCenter／VMSA 等定向 relevancy 补搜。窗口主要靠 relevancy、定向补搜与 LWiS List 补上。
> - 工具组 Latest 11 条覆盖 11-27 01:07:32～22:57:24 UTC（约 21.8 小时；另做 relevancy 9 条）。窗口起点到 01:07 UTC 的缺口由 LWiS List 承担。
> - 威胁组 Latest 25 条只覆盖 11-27 22:00:03～22:58:19 UTC（约 58 分钟），relevancy 补搜与越南关联活动／FIFA／Dragos 等定向检索补满窗口。
> - LWiS List（list:1239330068461244424 只读 Latest）共翻 6 屏，合并去重后 **145** 条，整体 11-26 23:13:02～11-27 22:52:10 UTC（约 23.65 小时，距窗口起点约 13 分钟；最晚一条距出报约 8 分钟）。第 7 屏在 `start_time` 边界返回 0 条。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条，本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **5**，其中先知社区 2 条、HackerOne 1 条、Seebug Paper 1 条、奇安信攻防社区 1 条。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **2**（与 all 中社区条目对应；按 sfl:原文链接去重后仍为这 2 条）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 367 条，7 天窗口新条目 **0**。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），**本窗口无新条目**（订阅源最后更新于 2026-11-10 01:13:32 GMT）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **62**（列表最新 date 为 2026-11-26 19:03:45 UTC；其中 CRITICAL／HIGH 55 条），绝大多数是老 CVE 或自动收录的 GitHub PoC，只对与本窗口讨论／KEV 相关的条目展开，其余只计数。ExploitGrid KEV 期限接口返回 10 条，覆盖 11-25 入目录、期限在 11-28／12-09 的条目，**尚未包含**今日新增的 3 条 KEV（GeoServer 两条与 Drupal CVE-2026-136716），期限以 CISA 官方为准。CISA KEV 目录当前为 **1808** 条（dateReleased 2026-11-27T18:03:12.5733Z），较昨日 1805 条新增 **3**。nday.land「Just moved」（https://www.nday.land/?since=48h ，默认最低阶段 patch）公开 HTML 已拉取，**HTTP 200**，首页可见阶段变化 **32** 条（页面无 `rel=next` 分页链接，未能继续翻页；与上一次采集时 4 页／209 条的可见列表不同）。噪声仍在，只展开 KEV／在野、本窗口高信号新 PoC，以及与 X／KEV／ExploitGrid 交叉的条目。AI/TLDR 订阅源 50 条，本窗口（约 36 小时，且不在 seen_ids）新条目 **9**，其中 category 为 security 的 **0** 条。Agent Use Cases RSS 60 条，本窗口（约 48 小时）新条目 **18**。本日为周五（America/Santiago），不加阮一峰周刊节；第 **421** 期已于 2026-11-27 发布（https://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html ，标题「AI 的疯狂造富」），将在周六那期收录。
> **验收**：采集——X Latest 与 LWiS List 均已尝试，各 HTTP 信源已用浏览器 UA 拉取并按窗口筛选，失败项已如实写明。核验链接——主链接已用浏览器 UA 抽查：CISA KEV 目录页、GeoServer 官方 11-23 安全更新、GitHub GHSA-39mw-5chv-jh47／GHSA-rv5g-g2r9-58rj、The Hacker News（WeaveLotus、Cacti）、Previdian Cacti 分析、Tor Browser 15.0.23 官方发布说明、Calif 博客、SecurityAffairs（FIFA、Cloud One）、先知社区 Jpom 文章、Claude-BugHunter／Flamingo／Mirage／devzat／SlopSquatShield 仓库、CISA 官方账号帖均为 **200**。Drupal 官方 SA-CORE-2026-019／017 返回 Cloudflare「Client Challenge」（不是 404，正文未出），保留官方 URL，技术事实以 CISA KEV、X 转述与 nday.land 阶段记录为准。NVD／cve.org／ExploitGrid 漏洞页／Broadcom 支持门户仍是前端壳。AI/TLDR releases 详情页仍 **403**，报告保留订阅链接。Seebug Paper 条目页返回 **521**，保留原文链接并注明。forum.butian.net（奇安信攻防社区）从 box 出现 TLS／连接失败（不是 403），标注为「box 网络无法连接，浏览器可开」。Dragos 博客页为 200，但正文偏前端渲染，报告以已抽出的可核验段落为准，不把未经页面正文核验的厂商名写成官方结论。成稿——每日十节齐全（非周末，无阮一峰节），无利用代码／payload／PoC 步骤；落盘与交付见文末。

## 今日摘要

- **CISA 今天将 3 条漏洞加入 KEV 目录**（现为 1808 条，dateReleased 2026-11-27 18:03 UTC）：OSGeo GeoServer 的 **CVE-2026-120705**（WFS GetFeatureById 未认证 XML 注入）与 **CVE-2026-129243**（带前缀的服务名可绕过服务级权限检查），以及 Drupal 核心 **CVE-2026-136716**（SA-CORE-2026-019，不完整／异常安装状态下的访问绕过，可导致站点被接管）。联邦机构修补期限均为 **2026-11-30**。官方账号 @CISACyber 已发帖确认。CISA 写明两条 GeoServer 漏洞可与 CVE-2026-129244、CVE-2026-129245、CVE-2026-129242 等串联，造成未认证远程代码执行。官方建议升级到 **GeoServer 3.0.2／2.28.6／2.27.7**。
- **Drupal 两条安装器相关漏洞都已进入「已利用 + 公开 PoC」状态**。CVE-2026-136716 今天入 KEV；已在 11-24 入 KEV、联邦期限为 **今天（11-27）** 的 CVE-2026-132165 继续有公开 PoC 讨论。请按官方公告升级核心，并检查安装器接口是否仍暴露。
- **Cacti 出现尚未分配 CVE 的未认证 RCE 0day**（研究者称为 4HTTP2SHELL／4HTTP2ROOT）：在启用 guest 的前提下，可对最新版 Cacti Core 1.2.31 造成以应用进程权限执行命令。guest 自 0.8.7 起默认关闭。目前**没有官方补丁**；The Hacker News 与 Previdian 均建议立即关闭 guest 并限制 Web 管理面暴露。Previdian 称 11-27 已在真实实例上观测到针对该问题的 SQL 注入探测（22 次，来自单一源 IP），尚未确认成功的远程命令执行。
- **Tor Browser 的真实 IP 泄漏 CVE-2026-92027 今天在 X 上大量传播**（@IntCyberDigest 帖约 1792 赞／230 转）。Calif 展示针对 **Tor Browser 15.0.22（默认设置）** 的一键去匿名化，问题来自 Firefox 的内存缺陷。官方已在 **15.0.23**（2026 年 9 月）修复，当前稳定版为 16.0.3 一带；仍在使用 15.0.22 或更早版本的用户应立即升级。
- 另外：Broadcom **VMSA-2026-0011**（11-24）修复 vCenter 目录服务认证绕过 **CVE-2026-123903**（CVSS 9.8，只需网络可达）及两条严重 ESX 缺陷，补丁版本包括 vCenter **8.0 U3m／9.0.2.0300／9.1.2**，nday 显示 11-26 出现公开 PoC，公开报道称尚未看到此编号的在野利用。SOCRadar 披露代号 **WeaveLotus** 的东南亚间谍活动（The Hacker News 报道；有研究者对「越南关联」归因提出异议）。FIFA 确认遭受网络攻击、攻击方声称 12 GB 内部文件。Dragos 发布 AI 供应链金丝雀研究。明天（11-28）到期的 KEV 仍包括 Juniper Session Smart、Xen Orchestra 与多条 Mitel／Danfoss。

## CVE / POC / 漏洞

### 1. CISA 今日新增 3 条 KEV：GeoServer CVE-2026-120705／CVE-2026-129243，Drupal CVE-2026-136716（期限 11-30）

CISA 于 2026-11-27 18:03 UTC 更新已知被利用漏洞目录至 **1808** 条，新增 3 条，联邦期限均为 **2026-11-30**。@CISACyber 官方帖同时点名这三条。已知勒索活动利用情况均为 Unknown。

**GeoServer（OSGeo）**：官方 11-23 安全更新（Jody Garnett）说明，这些问题已随 10 月发布的 **3.0.2、2.28.6、2.27.7** 修复，CVE 与咨询今天已公开。CVE-2026-120705 是未认证的 WFS 2.0 GetFeatureById XML 注入，可让攻击者读取 GeoServer 进程能访问的本地文本文件，或拉取指定的 HTTP／HTTPS URL（GitHub 咨询 GHSA-39mw-5chv-jh47；受影响版本包括 ≤2.27.6、2.28.0–2.28.5、3.0.0–3.0.1）。CVE-2026-129243 是错误授权：带前缀的服务参数（如 `service=x/WFS`）可绕过仅依赖服务级角色检查的保护（GHSA-rv5g-g2r9-58rj，受影响版本范围相同）。CISA 明确它们可与 CVE-2026-129244、CVE-2026-129245（可预测的 remember-me 密钥、可伪造管理员会话，官方标 Critical）、CVE-2026-129242 等串联，达到未认证 RCE。同一份官方博文还列出 WPS／GeoWebCache／GeoFence 等扩展上的多条高危问题。请尽快按官方版本升级，并核对外网暴露的 GeoServer。SOCRadar 所称 WeaveLotus 活动也将 GeoServer 列为初始入口之一（见 APT 节），与今日 KEV 形成交叉。

**Drupal 核心 CVE-2026-136716**（SA-CORE-2026-019）：CISA 描述为对异常／不完整安装状态检查不当，未认证攻击者可在安装器仍暴露时接管站点。该漏洞昨天已有「已遭活跃利用」的报道，今天正式进入 KEV，nday.land 记录为今日 +KEV 并被置顶。修复版本转述仍为 **11.4.14／11.3.23／10.6.23** 一带（Drupal 官方公告页今日遇 Cloudflare 质询，正文未出，请以官方 SA 为准）。

- 厂商公告：https://geoserver.org/vulnerability/2026/11/23/cve-update.html
- GitHub 咨询：https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47 · https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj
- Drupal 公告（box 上为 Cloudflare Client Challenge，浏览器可开）：https://www.drupal.org/sa-core-2026-019
- CISA KEV 目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- CISA 官方 JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-120705 · https://nvd.nist.gov/vuln/detail/CVE-2026-129243 · https://nvd.nist.gov/vuln/detail/CVE-2026-136716
- nday.land：https://www.nday.land/vuln/CVE-2026-120705 · https://www.nday.land/vuln/CVE-2026-129243 · https://www.nday.land/vuln/CVE-2026-136716
- ExploitGrid（交叉，前端壳）：https://exploitgrid.net/vulnerabilities/CVE-2026-120705 · https://exploitgrid.net/vulnerabilities/CVE-2026-136716
- X 原帖：https://x.com/CISACyber/status/2126406492567781433 · https://x.com/ndayland/status/2126395803820523535 · https://x.com/ndayland/status/2126395871734714791 · https://x.com/ndayland/status/2126395619149480367 · https://x.com/DailyDarkWeb/status/2126443881789268086

### 2. Drupal CVE-2026-132165（KEV，期限即今天 11-27）公开 PoC 仍在传播

该漏洞 11-24 已入 KEV，联邦期限为 **2026-11-27（今天）**。昨天的晚报已记录 nday 上出现公开 PoC；本窗口 X 上继续有人转发 PoC 存在的事实（只记「已有公开 PoC」，不链仓库、不写步骤）。它与 CVE-2026-136716 同属安装器／不完整安装路径，应一并升级并关闭仍暴露的安装器接口。

- Drupal 公告（Client Challenge）：https://www.drupal.org/sa-core-2026-017
- CISA KEV 目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land：https://www.nday.land/vuln/CVE-2026-132165
- X 原帖：https://x.com/_aircorridor/status/2126355070455316945 · https://x.com/vulnfox_ai/status/2126314689441280114

### 3. Cacti 未修补 0day（4HTTP2SHELL／4HTTP2ROOT）：启用 guest 时可未认证 RCE，尚无 CVE 与官方补丁

The Hacker News（11-27）与 Previdian（11-26 分析，11-27 更新）报道，研究者 ek0ms savi0r（Church of Malware）公开了一条针对 Cacti 的未认证利用链，称为 4HTTP2SHELL／4HTTP2ROOT，**尚未分配 CVE**。公开演示针对 **Cacti Core 1.2.31（当前最新版）**，前提是 **guest 账户已启用**（Cacti 文档称自 0.8.7 起默认关闭）。问题本质是 guest 可写入的配置未做整数校验，形成二次存储型 SQL 注入，并可进一步发展为以 Cacti 进程权限执行操作系统命令；若进程以 root 运行，实验室中可达到 root。完整受影响版本范围尚未公布。目前**没有已确认的官方补丁**。防御建议是：立即关闭 guest、限制 Web 界面对可信网络的暴露、检查轮询相关配置是否被改动，并避免管理／轮询进程以 root 运行。Previdian 称 11 月 27 日在其真实 Cacti 应用上观测到来自单一源 IP 的 22 次 SQL 注入探测，时间晚于公开披露不到 24 小时，**尚未确认成功的远程命令执行**。X 上 @Netlas_io 等亦有传播。报告只记录「已有公开 exploit／PoC」和上述缓解措施，不写请求序列或 payload。

- 文章：https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html · https://blog.previdian.com/cacti-zero-day-what-we-know-so-far/
- X 原帖：https://x.com/Netlas_io/status/2126262698107175079 · https://x.com/TheCyberSecHub/status/2126199452205719985 · https://x.com/ChurchofMalware/status/2126372631675093323

### 4. Tor Browser CVE-2026-92027：一键泄漏真实 IP，15.0.23 已修复，请升级仍停在 15.0.22 的用户

本窗口互动最高的安全帖是 @IntCyberDigest 关于 Tor Browser 在恶意页面上一次点击即可泄漏真实 IP 的演示（约 1792 赞／230 转）。安全公司 Calif 针对 **Tor Browser 15.0.22、默认设置** 做了演示，问题来自 Firefox 的内存缺陷，编号 **CVE-2026-92027**。公开 PoC 于 11 月 26 日前后出现，今天继续在多种语言社区传播。多条可靠转述与 Tor 官方发布说明交叉后的结论是：该问题已在 **Tor Browser 15.0.23**（2026 年 9 月）修复，当前稳定通道已到 16.0.3 一带；风险集中在长期未升级、仍停留在 15.0.22 或更早的用户。请直接从 Tor 官方渠道升级，不必等待新的 CVE 编号解读。Mozilla Firefox ESR 安全页可作交叉。

- 厂商公告：https://blog.torproject.org/new-release-tor-browser-15023/
- 下载：https://www.torproject.org/download/
- Calif 研究页：https://calif.io/blog/tor-browser-ip-leak
- Mozilla Firefox ESR 公告汇总：https://www.mozilla.org/en-US/security/known-vulnerabilities/firefox-esr/
- X 原帖：https://x.com/IntCyberDigest/status/2126109750009995629 · https://x.com/XBToshi/status/2126150260422762620 · https://x.com/lalgorisme/status/2126202418568262047 · https://x.com/__kokumoto/status/2126150578594308106

### 5. Broadcom VMSA-2026-0011：vCenter 认证绕过 CVE-2026-123903（CVSS 9.8）已有公开 PoC

Broadcom 于 11 月 24 日发布 **VMSA-2026-0011**（Critical），修复 VMware ESX、vCenter、Workstation、Fusion、Tools 等共 23 个问题。其中 **CVE-2026-123903** 是 vCenter 目录服务认证绕过，CVSS 9.8，攻击者只需网络可达，无需有效凭据；公开转述还提到两条 CVSS 9.8 的 ESX 缺陷（在没有虚拟机访问的情况下，网络可达的攻击者可能在宿主机上执行代码）。建议升级到 vCenter **8.0 U3m、9.0.2.0300、9.1.2** 等咨询给出的版本（亦涉及 VCF 5.x 与 Telco Cloud，以咨询为准）。nday.land 记录该 CVE 于 11-26 进入 PoC 阶段。多条报道称**尚未看到此编号的在野利用**，但强调这是一周内第二条 vCenter 认证绕过（此前为 CVE-2026-123890）。另有 The Hacker News 风格标题流传「中国关联组织利用 vCenter 0day」，与本条「尚未报告利用」的 123903 可能不是同一编号，未在本窗口核验到可独立确认的厂商／CERT 声明，不把两者合并写成同一事件。

- 厂商公告（支持门户页为 200，正文偏前端壳，请以顾问编号检索）：https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/VMSA-2026-0011
- VMware 安全咨询入口：https://www.broadcom.com/support/vmware-security-advisories
- nday.land：https://www.nday.land/vuln/CVE-2026-123903
- X 原帖：https://x.com/itriskmgr/status/2126415011916701875 · https://x.com/TheHackerWire/status/2126315112571027469 · https://x.com/0days_off/status/2126291957274075619 · https://x.com/MalwareBibleJP/status/2126188778889126214

### 6. CISA KEV 期限跟踪：今天到期 3 条；明天（11-28）仍有 Juniper／Xen Orchestra／Mitel／Danfoss

CISA 目录今日新增见第 1 条。需要盯期限：

- **今天（11-27）到期**：Optimizely Web Experimentation CVE-2026-132224、Idunno AntiCsrf／CodePlex CVE-2026-131914、Drupal 核心 CVE-2026-132165。
- **明天（11-28）到期**（11-25 入目录）：HPE Juniper Session Smart CVE-2026-103406、Vates Xen Orchestra CVE-2026-133469、Danfoss AK-SM 800A 的 CVE-2023-25914 与 CVE-2023-25915，以及 Mitel MiCollab 的 CVE-2026-133323、CVE-2026-133324、CVE-2026-133275、CVE-2026-133303 等。
- **11-30 到期**：今日新增的 GeoServer 两条与 Drupal CVE-2026-136716。
- 稍后：Perforce Puppet Enterprise CVE-2026-115731（12-01）、BerriAI LiteLLM CVE-2026-40217（12-02）、Danfoss CVE-2025-41450 与 Mitel CVE-2026-133311（12-09）。

ExploitGrid 的 KEV 期限列表仍只有 10 条，未纳入今日新增的 3 条，期限一律以 CISA 官方为准。pwn.watch 本窗口无新条目。

- CISA KEV 目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- CISA 官方 JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- ExploitGrid KEV 期限（仅交叉）：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines

### 7. 其他跟进（防御向摘要）

- **Fortinet FortiMail CVE-2026-104286**：nday.land 记录今日进入公开 PoC 阶段（路径遍历，T+57d）。只记「已有公开 PoC」并附 nday 条目页，不链 PoC 仓库。https://www.nday.land/vuln/CVE-2026-104286
- **CVE-2026-123007 编号在 X 上出现混用**：nday 将其记为 NGINX HTTP/2 流控内存问题；另有 @NCIIPC 把同一编号与 CVE-2026-123633 写成 HP Poly PrivateConnect 公告。在没有核验到一致的厂商公告之前，不把两者写成同一漏洞。https://www.nday.land/vuln/CVE-2026-123007 · https://x.com/NCIIPC/status/2126247060500582673
- 昨日已跟踪的 AWS SSM Agent CVE-2026-134069、OpenSSL 12 月 1 日修复计划、Airbyte Java4Shell 等，本窗口没有需要改写结论的新官方材料。

## 工具与 GitHub 发布

### 1. Claude-BugHunter 仍在 GitHub 趋势（约 25.7k star，今日约 +1615）

elementalsouls/Claude-BugHunter 本周多次占据 GitHub 趋势前列，是面向漏洞狩猎与外部红队工作的 Claude Code skill 包（公开介绍为约 85 个 skills、16 个斜杠命令，以及从已披露报告中整理的模式）。仅作工具动态记录。

- GitHub：https://github.com/elementalsouls/Claude-BugHunter
- X 原帖：https://x.com/trending_repos/status/2126385122916409585 · https://x.com/yaro360/status/2126386843604148705

### 2. Atredis Flamingo：内部渗透中的监听、投毒与 NTLM relay 套件更新

X 上有人介绍 Atredis 的 Flamingo 已从凭据捕获扩展为更完整的内部套件（SMB／MSRPC／WinRM／ADWS／Kerberos 监听、LLMNR／NBT-NS／mDNS 投毒、可选 NTLM relay）。仅记录项目存在与仓库地址，不写使用步骤。

- GitHub：https://github.com/atredispartners/flamingo
- X 原帖：https://x.com/l0rdmalware/status/2126337151268729180

### 3. 其他开源发布

- **Mirage**（kagexai/mirage）：开源浏览器扩展，用于对当前标签页中的 AI 应用做侦察与自动化评测。https://github.com/kagexai/mirage · https://x.com/kagex_ai/status/2126307869838414113
- **SlopSquatShield**（agivanttechnologies/SlopSquatShield）：在 AI agent 执行 npm／pip／mvn 安装前检查包是否不存在、过新或属于知名包的拼写仿冒。https://github.com/agivanttechnologies/SlopSquatShield · https://x.com/jenistranger/status/2126340076867338422
- **devzat 分支与桌面客户端**（Teach2Breach/devzat）：在 SSH 上提供可自建的聊天服务。https://github.com/Teach2Breach/devzat · https://x.com/Teach2Breach/status/2126380534771442089
- **ProjectDiscovery Neo**：宣布可在自有环境中运行、连接本机。https://x.com/pdiscoveryio/status/2126297061192765713
- **llama-cpp-rdna-boosts**：面向 AMD GPU／Ryzen AI APU 的 llama.cpp 补丁集（来自 AI/TLDR）。https://ai-tldr.dev/releases/stew675-llama-cpp-rdna-boosts/

## APT / Malware 分析

### 1. SOCRadar「WeaveLotus」：针对泰国、菲律宾等东南亚机构的南中国海相关间谍活动（归因有争议）

The Hacker News 11-27 转发 SOCRadar 分析：一套此前未文档化的入侵活动被称作 **WeaveLotus**，评估针对东南亚军事、政府与立法机构，目的是收集南中国海防务与军事协议情报。活动包括泰国与菲律宾的 **5 起入侵**，以及对印尼政府机构的侦察；报道还提到近 **35 万** 条政府记录被取走、对 30 余个印尼组织的探测。初始访问被描述为主要利用 Web 应用漏洞和开源软件的默认凭据，点名 **GeoServer、JasperReports、osTicket** 以及暴露的 Laravel 调试配置，随后以反向 SSH 隧道维持访问并横向移动。SOCRadar 将部分活动与 UTC+07:00 工作时间、越南语代码注释和地区目标联系起来；另有代号 RedOps、2026 年 8–9 月的相关描述。X 上 @TheHackersNews 帖约 61 赞／11 转。研究者 @kishou_yusa 公开质疑该归因，认为仅凭 AI 可生成的越南语注释并不足够，并指出部分基础设施使用了 https://github.com/ysrc/xunfeng，同时给出两个 IP 作为讨论对象（见 IoC 节）。本报同时列出双方材料，不作国家归因结论。

- 文章：https://thehackernews.com/2026/11/suspected-vietnam-linked-hackers-target.html
- X 原帖：https://x.com/TheHackersNews/status/2126354603549888690 · https://x.com/Dinosn/status/2126380153593069619 · https://x.com/TheCyberSecHub/status/2126395329851297937 · https://x.com/kishou_yusa/status/2126157835147026927 · https://x.com/kishou_yusa/status/2126158170620105007

### 2. Dragos：用约 200 万条金丝雀提示词审计 AI 供应链

Dragos 发布《AI Supply Chain Security: What Canary Tokens Found》。公开页面中可核验的要点包括：研究者向多种广泛使用的 AI 服务提交了约 **200 万** 条带唯一 URL 与金丝雀凭据的提示词；发现金丝雀凭据随后被用于访问受控测试系统与金丝雀 AWS 账户；推理市场中的转售方只需上架低价模型并打开请求日志，即可查看并保留客户提示词，而不需要利用漏洞；还观察到隐私／「不存储」类设置未被遵守。X 上 @runZeroInc、@rohanpaul_ai 等今天继续讨论该研究。部分转述点名了具体模型厂商；本次从 Dragos 页面抽出的正文**未能核验到该厂商名**（页面含较多前端渲染内容），故不把未经原文证实的厂商名写成官方结论，请以 Dragos 原文为准。防御建议见原文：为 agent 流水线放置金丝雀、启用密钥过滤、审慎选择推理转售方。

- 文章：https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens
- X 原帖：https://x.com/runZeroInc/status/2126326550479946110 · https://x.com/rohanpaul_ai/status/2126214860421914884

### 3. FIFA 确认遭受网络攻击，攻击方声称 12 GB 内部文件

SecurityAffairs 11-27 报道，FIFA 确认发生网络攻击，攻击方声称取得约 12 GB 内部文件。这是对昨日晚报相关通告的跟进，本窗口仍未见随报道公布的可核验样本哈希、C2 或官方事件页之外的 IoC。@Dinosn 等在 LWiS List 中转发。

- 文章：https://securityaffairs.com/204100/data-breach/fifa-confirms-a-cyberattack-hackers-claim-12-gb-of-internal-files.html
- X 原帖：https://x.com/Dinosn/status/2126257164935217252

### 4. 美国空军 Cloud One：公开报道称更新受阻、迁移暂停、范围不明

SecurityAffairs 另文标题为「Air Force Cloud One Breach: Updates Blocked, Migration Paused, Scope Unknown」。X 上同时出现大量汇总式转述，来源参差，细节尚未看到可并列的官方声明。此处仅记录该报道存在及其标题中的三点（更新受阻、迁移暂停、范围不明），不作额外情节补充。

- 文章：https://securityaffairs.com/204136/security/air-force-cloud-one-breach-updates-blocked-migration-paused-scope-unknown.html

### 5. 其他跟进

1Password 员工 GitHub 账号、PolinRider 投毒、瑞士 NCSC 确认的 AI agent 协助攻击等仍是昨日主线的余波，本窗口没有需要改写结论的新官方材料。

## SecureFlow 信息流精选

### community

- **先知社区**：CVE-2026-120201，Jpom 认证绕过与命令执行的全链路分析（2026-11-26 09:57，北京时间）。https://xz.aliyun.com/news/93469
- **奇安信攻防社区**：core_pattern 中的命令注入——`%e` 如何变成提权入口。https://forum.butian.net/share/5215 （从 box 无法建立 TLS 连接，浏览器可开，不是 403）
- 另有一条先知社区「阿里云安全 Agentic SOC 招聘」属于非技术招聘帖，不展开。https://xz.aliyun.com/news/93497

### blog

本日无显著更新。

### BugBounty

- **HackerOne／Nextcloud Notes**（报告 3490059）：上传文件名中的 Unicode RTLO 字符可造成可执行文件上传与误导性 UI。https://hackerone.com/reports/3490059
- **Seebug Paper**：PseuDRAGON——面向封闭网络金融数据假名化的知识引导本地大语言模型。https://paper.seebug.org/3538 （条目页返回 521，保留链接）

## AI/TLDR 动态

来自 ai-tldr.dev 订阅源，本窗口新条目 **9** 条，其中 category 为 security 的 **0** 条。今日 AI 圈相对平静：Moonshot 向科研团队提供 Kimi API 额度、有文章讨论 OpenAI 新模型是否在控成本、以及 AMD 上加速 llama.cpp 的补丁；视频类条目较多，低信号视频只计数。Dragos 的 AI 供应链金丝雀研究已并入 APT 节，不在此重复展开。

### 文章、资源与仓库

- Moonshot 推出 Kimi for Science，向入选的科学与工程研究团队提供最高 2 万美元 API 额度。https://ai-tldr.dev/releases/moonshot-kimi-for-science/
- 有文章根据 Agent Duel 对战数据提出：OpenAI 的 GPT-6.2 Astra／Sol 每任务推理更少，可能进入成本控制模式。https://ai-tldr.dev/releases/micjm-openai-cost-control-mode/
- Jan-Lukas Else 写道，AI agent 让他重新觉得自托管有乐趣。https://ai-tldr.dev/releases/janlukas-ai-made-self-hosting-fun-again/
- stew675 发布 llama-cpp-rdna-boosts，为 AMD Radeon GPU 与 Ryzen AI APU 加速 llama.cpp，并提供预构建 ROCm 容器。https://ai-tldr.dev/releases/stew675-llama-cpp-rdna-boosts/

### 视频与展示（只计数，不展开）

本窗口 4 条 video、1 条 showcase（Fireship、Sam Witteveen／Inkling 2 Mini、Two Minute Papers／Gemini 4 Neon、Wes Roth／Hermes Agent，以及用 GPT-6.2 Astra 鉴定 1808 年素描本作者的展示）未逐条展开。AI/TLDR 详情页抽查仍为 403，链接保留订阅地址。

## Agent 用例动态

来自 agentusecases.ai，本窗口新条目 **18** 条。今天的用例一边是把 agent 接到邮箱、网盘、浏览器和服务器上做研究、运维与生活助理，一边是权限与平台风控开始显形：有人用 Muse 清理 Facebook 时间线后认为导致封号；Operator／浏览器 agent 在登录和速度上被挡住；也有人直接让 agent SSH 进内网机器安装自托管应用。安全相关条目放在前面。

### 安全与权限（优先）

- 用 Meta Muse 清理 Facebook 时间线，使用者认为这与账号被暂停有关。https://agentusecases.ai/use-case/clean-up-a-facebook-timeline-ended-in-suspension
- 让 agent SSH 进入本地服务器安装自托管应用，并配置 Cloudflare 隧道。https://agentusecases.ai/use-case/self-host-open-source-apps-by-having-an-agent-do-the-setup
- 把 Meta Muse 接到 Google Drive 与 Gmail 的共享对话里持续办事。https://agentusecases.ai/use-case/work-across-gmail-and-google-drive-in-a-shared-chat
- 用 Operator 设置新闻提醒；路径合理但偏慢，且 Google 阻止登录。https://agentusecases.ai/use-case/set-up-news-alerts-with-a-browser-agent

### 工程、研究与招聘

- 用 Claude Code、Browser Use 与 Chrome 把重复的网页调研整理成表格。https://agentusecases.ai/use-case/automate-repetitive-web-research-into-tables
- 测试用 agent 做竞品情报，并做了一套证据检索工具，作者指出来源加权与过度确定是主要问题。https://agentusecases.ai/use-case/build-a-competitor-intelligence-tool-for-evidence-search
- Meta 工程描述用 AI agent 帮助把机器学习创新扩展到广告排序模型。https://agentusecases.ai/use-case/scale-ml-innovations-across-ads-ranking-models-with-ai-agent
- MapleStats 把 AI 接到 186 个加拿大官方数据源回答统计问题。https://agentusecases.ai/use-case/answer-canadian-statistics-questions-from-official-data-sour
- 用 Operator 扫描职位、汇编联系人；部分网站会拦截。https://agentusecases.ai/use-case/scan-job-listings-and-compile-contact-lists-with-operator
- 用 ChatGPT Agent 模式查日历并发预约邮件，但明显更慢，会话还过期。https://agentusecases.ai/use-case/book-an-appointment-using-chatgpt-agent-mode

### 生活、购物与个人助理

- 用 Grok Bot 远程做应用 QA、查失败的部署。https://agentusecases.ai/use-case/qa-your-app-and-check-failed-deployments-from-your-phone
- 用 Grok Bot 处理 LinkedIn 积压与生活行政事务。https://agentusecases.ai/use-case/handle-linkedin-backlog-and-life-admin-tasks-with-a-bot
- 用三套 Grok Bot 分别做私人助理、内容转写和品牌合作（含 NDA）。https://agentusecases.ai/use-case/run-personal-assistant-content-and-brand-deal-bots
- 用 Meta Muse 更新网站、买 Walmart 购物；另有购物 agent 超时失败的案例。https://agentusecases.ai/use-case/update-a-website-automatically · https://agentusecases.ai/use-case/buy-groceries-through-a-walmart-account · https://agentusecases.ai/use-case/order-groceries-from-walmart-via-a-shopping-agent
- 用 Muse 做社交信息流里的 AI agent 日报、内容排期与提醒。https://agentusecases.ai/use-case/get-a-daily-digest-of-top-ai-agent-posts-from-social-feeds · https://agentusecases.ai/use-case/run-content-scheduling-reminders-and-research-with-muse

## 地址／IoC 汇总

本窗口绝大多数条目没有随文给出可核验的样本哈希、C2 域名或钱包地址。下列地址来自公开 X 讨论，仅供狩猎参考，**不是已确认的官方 IoC**：

- IPv4（@kishou_yusa 在质疑 WeaveLotus／「越南关联」归因时给出，用于讨论相关基础设施，不能直接当成该活动的已确认 C2）：`172.235.255.195`、`172.235.245.49`
- GitHub 项目（同一讨论中提到被使用的开源资产探测／管理工具）：https://github.com/ysrc/xunfeng

Cacti 探测被描述为「单一源 IP 的 22 次 SQL 注入尝试」，Previdian 文章未在已抽出正文中给出该 IP，故不编造。FIFA、Cloud One、Dragos 金丝雀研究亦未见可原样抄录的攻击方哈希或 C2。若后续厂商或 CERT 公布指标，再行补充。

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

### Agent Use Cases（用户 2026-11-05 加入，单独成节）

- 站点：https://agentusecases.ai/ ，持续扫描收录人们实际用 AI agent 做的事。
- RSS：https://agentusecases.ai/feed.xml （约 60 条，覆盖约 3 天，每天约 20 条，pubDate 为 GMT，带浏览器 UA 访问）。
- 去重键：auc:<use-case 链接>。

### 阮一峰《科技爱好者周刊》（用户 2026-11-05 加入，仅周末版）

- 博客：https://www.ruanyifeng.com/blog/index.html ；订阅源：https://www.ruanyifeng.com/blog/atom.xml
- 周刊一般每周五北京时间早上发布；报告日期（Santiago）为周六的那期收录 GitHub 项目和有趣文章。去重键：ryf:<周刊链接>。

### AI/TLDR（每日，ai-tldr.dev）

- 首页：https://ai-tldr.dev/
- Atom 订阅源：https://ai-tldr.dev/feed.xml （约 50 条／6 天；category 含 security、model、tool、repo、paper、article 等）
- security 类条目与 X／SecureFlow 交叉合并；去重键 atl:条目链接

### pwn.watch 与 ExploitGrid（2026-11-12 加入，与 X 交叉）

- pwn.watch 实时安全事件 RSS：https://pwn.watch/feed.xml （JSON：https://pwn.watch/feed.json）
- ExploitGrid 最新公开 exploit：https://api.exploitgrid.net/api/exploits?page=1&limit=100
- ExploitGrid KEV 修补期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- 页面：https://exploitgrid.net/vulnerabilities/<CVE> 、https://exploitgrid.net/exploits/<internalId>

### nday.land（2026-11-27 加入，与 X 交叉，不单独成节）

- 首页「Just moved」：https://www.nday.land/ ；采集用 https://www.nday.land/?since=48h （与 ?since=2d 等价；默认最低阶段 patch）
- 漏洞页：https://www.nday.land/vuln/<CVE> ；信源说明：https://www.nday.land/src ；讨论热度：https://www.nday.land/discussed
- 去重键：ndl:<CVE编号>:<阶段>:<变化日期>（阶段为 KEV／POC／ANA／PAT／ITW／DIS）
- 只用公开 HTML（带浏览器 UA），不登录；官方 API 与 feed.xml 需账户令牌，未提供令牌时不调用。只写阶段变化与「已有公开 PoC」并附 nday 条目页，不链 PoC 仓库。

## 来源搜索 URL

- X Latest CVE／POC／exploit／0day：https://x.com/search?q=(CVE%20OR%20POC%20OR%20PoC%20OR%20exploit%20OR%200day%20OR%20%220-day%22)%20-is%3Aretweet&f=live （25 条，仅约 3.4 分钟；另做 relevancy 与定向补搜，relevancy 约 22.9 小时）
- X Latest github.com + C2／red team／nuclei：https://x.com/search?q=url%3Agithub.com%20(C2%20OR%20%22red%20team%22%20OR%20redteam%20OR%20nuclei%20OR%20implant)%20-is%3Aretweet&f=live （11 条，约 21.8 小时）
- X Latest malware analysis／threat report／threat actor：https://x.com/search?q=(%22malware%20analysis%22%20OR%20%22threat%20report%22%20OR%20%22threat%20actor%22)%20-is%3Aretweet&f=live （Latest 约 58 分钟；relevancy 与定向补搜覆盖其余窗口）
- LWiS List：https://x.com/i/lists/1239330068461244424 （6 屏，145 条，约 23.65 小时）
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条，窗口新 5）
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （6 个源 600 条，窗口新 2；吾爱破解已跳过）
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 个源 367 条，7 天窗口新 0；微信公众号已跳过）
- pwn.watch RSS：https://pwn.watch/feed.xml （50 条，窗口新 0，最后更新 2026-11-10 01:13:32 GMT）
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条，48 小时新 62，CRITICAL／HIGH 55；只展开交叉项）
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （10 条，未含今日 3 条新 KEV）
- nday.land Just moved：https://www.nday.land/?since=48h （1 页，可见 32 条阶段变化，无 rel=next）
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1808 条，11-27 新增 3）
- AI/TLDR：https://ai-tldr.dev/feed.xml （50 条，窗口新 9，security 0）
- Agent Use Cases：https://agentusecases.ai/feed.xml （60 条，窗口新 18）
- 阮一峰周刊订阅源：https://www.ruanyifeng.com/blog/atom.xml （第 421 期已发布但本日非周末，不出节，留待周六）

覆盖区间：X 为 2026-11-26 23:00 UTC 至 11-27 约 23:03 UTC；SecureFlow／ExploitGrid／nday／Agent Use Cases 约 48 小时（blog 分类 7 天）；AI/TLDR 约 36 小时；pwn.watch 订阅源无本窗口新条目。

## 落盘与交付

- Box：/home/box/workspace/security-watch/reports/2026-11-27-x-security-digest.md
- 本机（PRIMARY）：/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-11-27-x-security-digest.md
- state.json 已更新 last_report_date=2026-11-27，并写入本窗口新的 seen_ids（x／sf／sfl／egx／ndl／atl／auc）。
