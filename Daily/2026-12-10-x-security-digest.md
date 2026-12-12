# X 安全情报晚报 · 2026-12-10（周四）

> 报告时间：2026-12-10 约 20:00（America/Santiago，周四），即 2026-12-11 约 07:00（香港时间）。非 X 信源采集于 2026-12-10T22:53Z（香港 12-11 06:53），X 只读采集约 22:54～23:00Z。
> **覆盖时长**：X 只读窗口为 2026-12-09 23:00 UTC 到 12-10 约 22:55 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet）25 条只覆盖 12-10 22:52:25～22:54:18 UTC（约 2 分钟，被 “POC” 口语、政治与无关内容刷屏）。加了两组 relevancy 补搜：原查询 25 条（12-09 23:02～12-10 21:13 UTC）、英文限定（CVE-2026／0day／"proof of concept"／"security advisory"／"actively exploited"）25 条（12-10 00:41～22:50 UTC）；另做 4 个 start/end_time 时段切片（23:00～05:00、05:00～11:00、11:00～17:00、17:00～22:00），每段只覆盖该段末尾约 3～4 分钟。CVE 组合计去重 **174** 条。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **1** 条、relevancy **1** 条（均为 12-09 23:10 UTC，X Article「A Robot Hacker That Tests Your Defences」）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 25 条（12-10 22:07～22:54 UTC）＋第二页 25 条（22:04～22:51 UTC）；relevancy 25 条（01:01～21:54 UTC）；合计去重 **51** 条。
> - LWiS List 使用只读 get_lists_posts 连续 4 屏（95＋96＋98＋94 条），去重 **383** 条，窗内 **312** 条（转推 126、原创 92、回复 53、引用 41），第 4 屏回溯到 12-09 19:08 UTC，已越过窗口起点。
> - 各组合并去重帖 **609** 条，窗内 **538** 条（全部不在 seen_ids）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，按 sf:id 未见 52 条，其中 4 条原文链接已以 sfl: 收录（昨日已报的 HackerOne 2 条、Seebug Paper 3545、ZDI-26-1223），**本期新内容 48 条**（HackerOne 3、Seebug Paper 1、leavesongs 1、ZDI-vulnerabilities 43，其中 21 条 Adobe Acrobat 公告发布于 12-09 14:00 北京时间＝06:00 UTC，早于窗口起点）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，其余 6 个源均 200，合计 600 条，新条目 **1**（Seebug Paper）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 跳过，其余 11 个源均 200，合计 370 条，7 天窗口新条目 **44**（ZDI-vulnerabilities 43、leavesongs.com 1）。pwn.watch 订阅源已拉取（XML／JSON 均 200；50 条），lastBuildDate 为 Fri, 11 Dec 2026 10:00:00 GMT（比采集时刻晚约 11 小时，疑为源站时区标注问题），本窗口新条目 **11**。ExploitGrid exploits 与 KEV 期限均 200：exploits 列表 100 条全部未见 egx id，但时间均为 2026-12-09 11:28～20:13 UTC，早于 24 小时窗口起点（其中 20 条为 NemesIIS CVE-2026-142748 的 GitHub 仓库镜像），**24 小时窗口内新条目 0**；KEV 期限列出 12-13 到期的 Fortinet CVE-2026-147577、IIS CVE-2026-105519 等，与官方目录一致。**CISA 官方 KEV 目录 1825 条**（dateReleased 2026-12-10T20:48:33Z），较昨日 **+4**：IIS 零日 CVE-2026-105519、Fortinet FortiManager／FortiAnalyzer CVE-2026-147577、JetBrains TeamCity CVE-2026-136858（均 due 12-13）、PAN-OS CVE-2026-0342（due 12-24）。nday.land「Just moved」（?since=48h）已拉 4 页，均 200，去重后 158 条，不在 seen_ids 的 **112** 条（按变化日期：12-10 当日 80 条＝PAT 53、ANA 20、POC 3、KEV 3、DIS 1；12-09 31 条＝PAT 27、POC 3、DIS 1；12-08 ANA 1）；窗口外置顶 2 条只计数。阶段取行内 “+KEV/+POC/+ANA/+PAT/+ITW/+DIS” 标记。XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer 后仍为 **Cloudflare 403**（挑战页 “Just a moment...”），本窗口新开源条数记 **0**，不编造。资源雷达 RSS：脚本（Python urllib、curl HTTP/1.1 与 HTTP/2）多次尝试均 **SSL UNEXPECTED_EOF**（TLS 连接被中断）；改用 WebFetch 读取到同一公开 RSS 内容，快照 **50** 条，时间跨度约 **399 分钟**（2026-12-10 15:48:33～22:27:16 UTC），不能视为已覆盖 24 小时；**过筛高信号 0 条**（快照为游戏折扣、综合时政、财经新闻；其中一条华尔街见闻的季度网络安全事件梳理属一般资讯，未单列）。Latent Space 新闻订阅源 200：本窗口新简报 **1** 条。APP喵 RSS **200**：/feed 12 条（最新 Thu, 10 Dec 2026 14:03:06 +0000，最早 Fri, 27 Nov 2026 02:05:34 +0000），已覆盖 24 小时，无需翻 paged=2；本窗口未见条目 **1**（MyDouyin 视频客户端），**过筛高信号 0**。**O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:36、3:40、5:40、6:40、9:3、10:40、11:16、12:40）；按帖子 id 合并后 299 帖，最新 id **1133**（2026-12-10 22:28 UTC）；**合并覆盖下限为 id 1015**（2026-12-10 02:45 UTC），**未覆盖到窗口起点 12-09 23:00 UTC**（约覆盖 20 小时；另有 id 1004～1013 等零散较早帖）。窗内未见帖子 **62** 条，主体为账号／资源（12）、Agent（10）、闲聊（10）、破限（8）、求助（7）；**O站 高信号 2 条**（1043 ArtexPot、1011 Zword）。AI/TLDR 订阅源 200：本窗口新条目 **26**，其中 **security 类 0**。Agent Use Cases RSS 200：60 条，最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。今日为周四，**不加**阮一峰周刊节（上周六 12-05 那期已收录第 422 期，无需补）。
> **验收**：采集／核验链接／成稿／落盘——见文末。

## 今日摘要

- **IIS 一周内第二个被在野利用的零日：CVE-2026-105519**：Microsoft 12-10 发布带外更新，IIS 路径等价解析不当（CVSS 8.1），未认证攻击者可绕过 ASP.NET Forms 认证的配置型访问限制，最坏可导致 RCE；与 NemesIIS（CVE-2026-142748）是两个不同漏洞。当日入 CISA KEV，联邦期限 **12-13**。NemesIIS 仍在扩散：GreyNoise 称受影响主机升至 3,157 台、2,863 个组织，攻击者投放 webshell 并窃取 machineKey。https://pwn.watch/i/microsoft-iis-oob-zero-day-cve-2026-105519
- **CISA KEV 今日 +4**：除 IIS 外，新增 **Fortinet FortiManager／FortiAnalyzer 认证绕过 CVE-2026-147577**（CVSS 9.6，Fortinet 称在 FortiManager 上在野利用，公告给出 4 个 IP 与落地文件 IoC）、**JetBrains TeamCity On-Premises 构建代理冒用 CVE-2026-136858**（全部本地版受影响，修复 2026.1.7／2026.2.3／2026.3）、**PAN-OS SAML 签名校验不当 CVE-2026-0342**（Palo Alto 称已见利用尝试）。https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog
- **其他漏洞**：Linux 内核 TCP/IP 栈两个 UAF（CVE-2026-143204、CVE-2026-143466）可让低权限用户提权到 root，且不依赖 user namespace，nday 记 12-09 +POC；Ivanti ITSM CVSS 10.0 RCE CVE-2026-126124 补丁发布一天后出现利用尝试；GreyNoise 披露 orjson 多个严重漏洞；Citrix NetScaler SVM 认证不当 CVE-2026-141110（CVSS 9.8）。https://pwn.watch/i/ivanti-itsm-deserialization-rce-cve-2026-126124
- **APT 与事件**：Google GTIG／Mandiant 披露疑似中国背景的 **PLUME CASTLE**（零日＋NetScaler 引导程序 bootkit＋Windows 内存驻留框架）；Volexity 披露 **StormBamboo** 借尼泊尔—西藏洪灾对藏人组织发起鱼叉钓鱼；Microsoft 披露 ClickFix 活动滥用合法 AI 编码 agent **OpenCode** 窃取加密货币用户数据；Latitude.sh 入侵波及客户服务器；Nestlé 确认数据泄露。https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework
- **工具**：Sysinternals 发布 Process Monitor v4.2、Sysmon v15.3（Rust 实现）等；MISP v3.0 发布；smoky 开源 Windows 按需杀软与狩猎工具；O站分享的 ArtexPot（针对自主渗透 agent 的蜜罐反制研究）。https://www.misp-project.org/2026/12/10/misp.3.0.0.released.html/

## CVE / POC / 漏洞

### 1. 【KEV 新入】IIS 带外零日 CVE-2026-105519（与 NemesIIS 不同的另一个 IIS 漏洞）
- **漏洞**：IIS 对路径等价的解析不当（CWE-41）。未认证攻击者向使用 ASP.NET Forms 认证、并对受保护端点配置了访问限制的 IIS 应用发送特制请求，视应用情况可绕过访问限制、暴露数据或受保护功能、造成拒绝服务，最坏可导致远程代码执行。Microsoft 评为 Critical（CVSS 3.1 8.1，AC:H），标记为已利用且已公开披露。
- **影响与修复**：Windows 10 1607/1809/21H2/22H2、Windows 11 24H2～26H2、Windows Server 2016～2025。带外更新：Server 2025 KB5143580（Hotpatch KB5143588）、Server 2022 KB5143584、Server 2019／Win10 1809 KB5143582、Server 2016／Win10 1607 KB5143581、Win10 21H2/22H2 KB5143583、Win11 24H2/25H2/26H2 KB5143579（Hotpatch KB5143587）、Win11 26H1 KB5143578。Microsoft 同时发布客户指引与 Azure Front Door WAF 临时缓解；指引提醒被窃取的 ASP.NET machine key 可让攻击者在打补丁后仍保持访问。
- **官方**：CISA 12-10 加入 KEV，联邦期限 **2026-12-13**。nday 记 **+DIS（12-10 19:17Z，置顶，5 位研究者讨论）**。
- **X 讨论**：Microsoft（SwitHak 转推）称已知在野利用，强烈建议尽快安装更新并完成所需重启；BertJanCyber：「一周两个被在野利用的 IIS 0day」；hackerseye13 提醒打补丁后轮换 machineKey。

- X 原帖：https://x.com/SwitHak/status/2131136969233015252 、https://x.com/BertJanCyber/status/2131146889936703963 、https://x.com/_r_netsec/status/2131133251981033861 、https://x.com/iamnrdas/status/2131148727565812051 、https://x.com/hackerseye13/status/2131160364452573652 、https://x.com/kmkz_security/status/2131155789293183118
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519 、https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519
- 文章／条目页：https://pwn.watch/i/microsoft-iis-oob-zero-day-cve-2026-105519 、https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/ 、https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog 、https://nvd.nist.gov/vuln/detail/CVE-2026-105519 ；nday：https://www.nday.land/vuln/CVE-2026-105519

### 2. NemesIIS CVE-2026-142748 后续：受害规模上升、machineKey 被窃、检测与狩猎更新
- **规模**：GreyNoise（N3mes1s）更新：受影响主机 **3,157** 台、**2,863** 个组织；攻击者投放 webshell 维持访问，并针对 machineKeys，以便在环境中保留回访途径。Huntress 早些时候统计 1,579 台 IIS 服务器、约 1,437 个组织（SaifuddinAmri 转述），后续活动包括 webshell、XMRig、GodPotato 提权到 SYSTEM、Cobalt Strike。TrustedSec SOC 统计约 3,004 台受影响服务器。
- **狩猎（防御向）**：Elastic 发布 NemesIIS 与 iis2bleed 之后的入侵狩猎，约 24 小时审阅约 19,000 条告警、630 个 agent；benpturner 提醒动态注入可在 w3wp.exe 内运行而不产生子进程，只盯子进程的检测可能漏报，应关注 w3wp 内异常模块加载与内存活动；TrustedSec 更新检测指引，加入 SOC 观察到的 machine-key 发现活动，并向 SigmaHQ 提交规则 PR；Threat Hunting Labs 汇总 IIS 日志、端点遥测与狩猎查询；DFIR 建议疑似被入侵时做内存转储；补丁后仍需轮换 machineKey 与云凭据。
- **机构**：意大利 ACN 更新 NemesIIS 警报：已被在野利用、已有公开 PoC，要求从互联网暴露系统开始尽快更新；澳大利亚 ASD 发布严重警报，称该漏洞在澳洲被在野利用，并提示打补丁不能清除已入侵的系统；日本 IPA 发布紧急注意喚起。CrowdStrike 称正在响应全球利用，攻击者窃取 machine key 以在打补丁后维持访问。
- **研究**：leavesongs 发布《NemesIIS（CVE-2026-142748）漏洞简析》（SecureFlow blog）；ProjectDiscovery 发布原理与服务器检查 write-up；Searchlight Cyber 的技术 write-up 持续被分享。PyroTek3 提到 Veeam Backup 也运行 IIS，需要一并修补。本文不转述利用细节。

- X 原帖：https://x.com/N3mes1s/status/2131134191043830121 、https://x.com/SBousseaden/status/2131129000932086157 、https://x.com/benpturner/status/2131123713244549175 、https://x.com/PyroTek3/status/2131099728507211983 、https://x.com/PyroTek3/status/2131084937214222525 、https://x.com/SaifuddinAmri/status/2130863371453161753 、https://x.com/domchell/status/2130833645476679952 、https://x.com/PrecursorUK/status/2131116469014426091 、https://x.com/iOPK/status/2131159690772144136 、https://x.com/pucara/status/2131132854688178181
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748 、https://dotnet.microsoft.com/en-us/apps/aspnet
- 文章／条目页：https://www.elastic.co/security-labs/threat-command/nemesiis-iis2bleed-detection 、https://www.threathuntinglabs.com/leads/hunting-nemesiis-on-iis 、https://trustedsec.com/blog/nemesiis-detection-and-response 、https://projectdiscovery.io/research/nemesiis 、https://www.leavesongs.com/PENETRATION/nemes-iis-analysis.html 、https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/ 、https://www.ipa.go.jp/security/security-alert/2026/1209-ms.html 、https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet 、https://github.com/SigmaHQ/sigma/pull/6750

### 3. 【KEV 新入】Fortinet FortiManager／FortiAnalyzer 认证绕过 CVE-2026-147577（在野）
- **漏洞**：管理 GUI 的认证不当（CWE-287），含 Cloud 版本。未认证远程攻击者可发送特制 HTTP／HTTPS 请求执行未授权代码或命令。Fortinet 12-09 发布 FG-IR-26-290，CVSS 9.6（部分报道写 9.8），标记 Known Exploited，在 FortiManager 上发现在野利用。
- **影响与修复**：FortiManager／FortiAnalyzer 及 Cloud 版 8.0.1～8.0.2、7.6.8；修复于 **8.0.3** 与 **7.6.9** 或更高；7.4、7.2 不受影响。临时缓解：FortiManager 可用 local-in policy 只允许管理员 IP，或为所有管理员设置 trusted hosts。
- **官方**：CISA 12-10 加入 KEV，联邦期限 **2026-12-13**。nday 记 **+KEV（12-10）**。IoC 见 IoC 节。

- X 原帖：https://x.com/Dinosn/status/2131079728031264885 、https://x.com/Daily_CyberSec/status/2130825199041863994 、https://x.com/CIBERSEG_/status/2131101774396150082 、https://x.com/PyroTek3/status/2131103814212354496 、https://x.com/BreachBeacon/status/2131049243154534734
- 厂商公告：https://www.fortiguard.com/psirt/FG-IR-26-290
- 文章／条目页：https://pwn.watch/i/fortinet-fortimanager-fortianalyzer-auth-bypass-cve-2026-147577 、https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/ 、https://exploitgrid.net/vulnerabilities/CVE-2026-147577 ；nday：https://www.nday.land/vuln/CVE-2026-147577

### 4. 【KEV 新入】JetBrains TeamCity On-Premises 构建代理冒用 CVE-2026-136858
- **漏洞**：构建代理注册中的授权绕过（用户可控 key）。能通过 HTTP(S) 访问 TeamCity 服务器的未认证攻击者可冒用并接管已授权的构建代理，进而截获构建、访问构建密钥、篡改构建结果与产物；无需 TeamCity 账户。**所有 TeamCity On-Premises 版本**受影响。
- **修复**：升级到 **2026.1.7、2026.2.3 或 2026.3**；无法升级的可为 2021.2 及以上安装安全补丁插件（无需重启）。TeamCity Cloud 已修复，JetBrains 称未发现 Cloud 环境被利用。漏洞由 Jiawei Guo 于 2026-11-24 私下报告。
- **官方**：CISA 12-10 加入 KEV，联邦期限 **2026-12-13**。nday 记 **+KEV（12-10）**。

- X 原帖：https://x.com/BreachBeacon/status/2131049309567127907
- 厂商公告：https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858
- 文章／条目页：https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog ；nday：https://www.nday.land/vuln/CVE-2026-136858

### 5. 【KEV 新入】PAN-OS SAML 签名校验不当 CVE-2026-0342
- **漏洞**：PAN-OS（PA 系列、VM 系列与 Panorama）SAML 认证功能未正确校验签名（CWE-347）。未认证攻击者可发送特制 SAML 响应使设备崩溃（反复尝试会重启进入维护模式），或让防火墙向内网服务发起请求（SSRF）。仅配置并使用了 SAML 认证 profile 的设备暴露（GlobalProtect 门户／网关、管理接口、Captive Portal、认证策略、Panorama 管理员登录）。CVSS 4.0 8.3；Palo Alto 称已见针对未打补丁设备的利用尝试。Cloud NGFW 不受影响。
- **修复**：12.2.4-h5、12.1.11-h1、11.2.16-h4、11.1.16-h8、10.2.18-h16 等各分支热修复，以及 Prisma Access 对应版本。
- **官方**：CISA 12-10 加入 KEV，联邦期限 **2026-12-24**。nday 置顶 **+KEV（12-10）**。

- X 原帖：https://x.com/DailyOpsTech/status/2130980343515910272 、https://x.com/agentprime_io/status/2131047543735722407 、https://x.com/BreachBeacon/status/2131049265317265504
- 厂商公告：https://security.paloaltonetworks.com/CVE-2026-0342
- 文章／条目页：https://pwn.watch/i/palo-alto-networks-pan-os-saml-signature-cve-2026-0342 ；nday：https://www.nday.land/vuln/CVE-2026-0342

### 6. Linux 内核 TCP/IP 栈两个 UAF：CVE-2026-143204、CVE-2026-143466（低权限提权到 root，不依赖 user namespace）
v4bel 转述：两个新的 Linux 内核漏洞可让低权限用户获得 root，即使禁用了 user namespace；Ubuntu 26.04 已有公开利用（只记事实），研究者还报告了潜在的容器逃逸。tech_withrobin 指出：禁用 user namespace 一直是常用加固手段，这两个漏洞位于 TCP/IP 栈、不需要它；容器共享宿主机内核，容器逃逸即节点失陷。ptdbugs 记两者“已发现公开 PoC”。nday 置顶 **+POC（12-09）** 两条。中文帖提到两周内 Linux 内核新增超过 2,300 个 CVE 编号（Phoronix／THN 汇总，发帖者转述）。

- X 原帖：https://x.com/v4bel/status/2131093682711576725 、https://x.com/ptdbugs/status/2130954062841422254 、https://x.com/tech_withrobin/status/2131071424026861671 、https://x.com/ojhmpz/status/2130980529927516641
- 文章／条目页：nday：https://www.nday.land/vuln/CVE-2026-143204 、https://www.nday.land/vuln/CVE-2026-143466

### 7. 其他值得关注的漏洞与研究
- **Ivanti ITSM CVE-2026-126124**（CVSS 10.0，未认证反序列化 RCE）：Ivanti 12-08 披露；一天后 Previdian 在 ITSM 蜜罐捕获 .NET 反序列化载荷（执行 PowerShell 并外连回拨），但无法确定针对的是该 CVE 还是 9 月的 CVE-2026-12744/12745；未入 KEV。X 原帖：https://x.com/Dinosn/status/2130949671745118347 ；文章：https://pwn.watch/i/ivanti-itsm-deserialization-rce-cve-2026-126124 、https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html 、https://blog.previdian.com/ivanti-itsm-exploitation-attempts/
- **Ivanti Virtual Traffic Manager CVE-2026-141275**（CVSS 9.8，未认证管理员认证绕过）＋CVE-2026-142393（管理员命令注入），可串联为未认证 RCE；修复于 **22.9R7**；Ivanti 称未知被利用。文章：https://pwn.watch/i/ivanti-virtual-traffic-manager-auth-bypass-cve-2026-141275
- **orjson 多个严重漏洞**（GreyNoise／N3mes1s 披露）：视应用用法可导致服务器上执行代码或越权；建议迁移到 Python 内置 json、pydantic_core 或其临时分支 meteorjson。Pruva 记录 CVE-2026-111182（Key-Cache 哈希碰撞导致授权字段替换）与 CVE-2026-120506（NumPy float64 序列化堆越界写）。X 原帖：https://x.com/N3mes1s/status/2131038209476096254 、https://x.com/N3mes1s/status/2131134901378519373 、https://x.com/N3mes1s/status/2131152668928426367 ；文章：https://www.pruva.dev/reproductions/REPRO-2026-00394 、https://www.pruva.dev/reproductions/REPRO-2026-00396
- **Citrix NetScaler SVM 认证不当 CVE-2026-141110**（CVSS 9.8）。X 原帖：https://x.com/Dinosn/status/2131058315236929874 、https://x.com/GLOBELABO/status/2131070608331178192 ；文章：https://www.reddit.com/r/Citrix/comments/1yhhnuj/netscaler_adc_firmware_121026/
- **Apache httpd h2oodwink CVE-2026-137827**（昨日已报 2.4.72 修复）：发现者 kmkz 今日发文说明影响范围（启用 HTTP/2 且涉及反向 DNS 的服务器）。X 原帖：https://x.com/kmkz_security/status/2131113345310961811 、https://x.com/PyroTek3/status/2131088224953176544
- **Falco 检测绕过**（rad9800）：Falco 0.45.2 中 3 个漏洞，非特权进程可伪造系统调用、污染进程状态、绕过检测；作者称发布时尚未报告给维护者、没有修复。X 原帖：https://x.com/rad9800/status/2130910382466469934 ；文章：https://threat.exposed/forging-syscalls-and-process-state-in-falco
- **djini.ai STITCH Rehost**：把三星闭源媒体库从二进制重建为 C 再 fuzz，在三星最新媒体库中发现 4 个此前未知漏洞（已报告厂商）；X 帖称一周内在 Samsung、Apple、Linux、Telegram 发现新零日。X 原帖：https://x.com/kmkz_security/status/2131096128506450119 ；文章：https://djini.ai/posts/stitch-rehost-samsung-zero-days/
- **SignDrop**（CLFS 防护机制被转化为未修补的 SYSTEM 零日，尚无 CVE，发帖者说法）；**Zoom zlt.dll macOS 0day RCE**（发帖者称 8 月上报、Zoom 结案，未修复，未经独立核实）。X 原帖：https://x.com/zoecyber001/status/2130930448800841850 、https://x.com/Dominkall/status/2130807204210946173
- **pwn.watch 其他新条目**：Vite 开发服务器 CVE-2026-140097（未认证 RCE／文件读取，修复 6.4.6／7.3.8／8.1.7／8.2.5／8.3.7）；CircleCI MCP server CVE-2026-95856／95855（修复 0.17.0）；OmniRoute AI 网关 CVE-2026-149132（修复 3.8.52）；Chrome 零日 CVE-2026-125350（已在 KEV）；WordPress 7.1.4 安全版（10 月发布，旧条目）。文章：https://pwn.watch/i/vite-dev-server-virtual-module-rce-cve-2026-140097 、https://pwn.watch/i/circleci-mcp-server-rce-dns-rebinding-cve-2026-95856 、https://pwn.watch/i/omniroute-acp-version-probe-rce-cve-2026-149132
- **Zimbra 文档服务 SSRF 到 RCE**（Rapid7 研究第 3 部分）；**iis2bleed CVE-2026-145705 补丁比对与检测**（Dinosn）。X 原帖：https://x.com/Dinosn/status/2131050983924900156 、https://x.com/Dinosn/status/2131034220135100738 ；文章：https://www.rapid7.com/blog/post/ve-zimbra-document-service-ssrf-and-rce-part-3 、https://pentestit.com/iis2bleed-cve-2026-145705-http-sys-patch-diff/

### 8. CISA KEV 期限
- 目录 **1825** 条，12-10 新增 4 条（见第 1、3、4、5 条）。
- **12-12（周六）到期**：NemesIIS CVE-2026-142748、Linux CVE-2026-52910、F5 BIG-IP APM CVE-2026-145717、Cisco SEG CVE-2026-131530。
- **12-13（周日）到期**：IIS CVE-2026-105519、Fortinet CVE-2026-147577、TeamCity CVE-2026-136858。
- 后续：TYPO3 CVE-2026-125160（12-14）、Acronis Backup CVE-2026-87887（12-17）、WhatsApp CVE-2026-23871 与 F5 AI Guardrails CVE-2026-144435、PAN-OS CVE-2026-0342（12-23／12-24）。

- KEV 目录：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines

## 工具与 GitHub 发布

### 1. Sysinternals：Process Monitor v4.2（支持 agent skills）、Sysmon v15.3（新 Rust 实现）、Process Explorer
Sysinternals 发布更新：Process Monitor 支持 agent skills，Sysmon 提供新的 Rust 实现，Process Explorer 改进 GPU 支持，另有多项修复。
- X 原帖：https://x.com/maxime_tz/status/2130991049128472617
- 文章：https://techcommunity.microsoft.com/blog/sysinternals-blog/process-monitor-v4-2-sysmon-v15-3-process-explorer-process-explorer-for-macos-an/4580802 、https://learn.microsoft.com/en-us/sysinternals/

### 2. MISP v3.0
威胁情报平台 MISP 发布 3.0：全新界面、每个值单独成页、分析师配置、可透视的图谱、跟随调查的工作区，以及查询语言 MispQL。数据模型、API 与同步保持兼容；从 2.5 升级为单向转换，只能靠备份回退，需 PHP 8.3。
- X 原帖：https://x.com/maxime_tz/status/2131124240694825115
- 文章：https://www.misp-project.org/2026/12/10/misp.3.0.0.released.html/

### 3. smoky：Windows 开源按需杀软与入侵狩猎
用 YARA 与 ClamAV 做文件扫描，并在进程、内存、持久化、驱动与事件日志中狩猎入侵痕迹，映射到 MITRE ATT&CK。
- X 原帖：https://x.com/ipurple/status/2131095504545276006
- GitHub：https://github.com/digital-bombyx/smoky

### 4. ArtexPot（O站分享）：针对自主渗透 agent ARTEX 的蜜罐反制研究
O站「逆向/安全」板块帖子介绍 NebuSec 公开的 ArtexPot：部署七个伪装成业务系统的蜜罐，诱导 ARTEX 这类自主渗透智能体，在其自身容器中触发反制。NebuSec 说明该项目仅用于研究与演示，只收集基本信息后断开、不建立持久 shell。O站内容为社区分享，事实以 NebuSec 原文为准。
- O站帖子：https://openorigin.link/msg?id=1043
- GitHub：https://github.com/NebuSec/ArtexPot
- 文章：https://nebusec.ai/research/artexpot/

### 5. Zword（O站分享）：面向 AI Agent 的逆向工程引擎
O站「Agent」板块推荐 Zword：读取可执行文件、库、固件与应用包，反编译为带类型的 C 伪代码，原生提供 MCP 服务器（zword-mcp）。作者自称在 8 个二进制上全函数反编译共 61 秒（作者 benchmark，未独立核实）。
- O站帖子：https://openorigin.link/msg?id=1011
- GitHub：https://github.com/sai2fast/zword

### 6. 其他可见发布
- **Shwmae** 更新：_EthicalChaos_ 在 Black Hat 演讲 Windows Hello ESS 研究后发布工具，新增对 ESS 支持的 Windows Hello 容器的支持。X 原帖：https://x.com/_EthicalChaos_/status/2131058438125797540 ；GitHub：https://github.com/CCob/Shwmae
- **ARTEX 入侵后数据公开集**（m3g9tr0n）：发布 400+ GB 的 ARTEX 自主攻击框架入侵模拟企业后的数据（Azure／ELK 日志、取证采集、磁盘镜像、内存转储、流量包），可用于检测研究。X 原帖：https://x.com/m3g9tr0n/status/2130911506602623423
- **nemesiis-vendor-watchlist**：汇总运行 IIS／ASP.NET 的第三方产品清单，便于排查。X 原帖：https://x.com/PyroTek3/status/2131107722028556332 ；GitHub：https://github.com/malwarejake/nemesiis-vendor-watchlist
- **OpenGraph PingOne 扩展（beta）**：BloodHound 生态中查看 PingOne 环境中管理权限可达范围。X 原帖：https://x.com/_logangoins/status/2131136131907670108 ；文章：https://specterops.io/blog/2026/12/08/introducing-the-opengraph-pingone-extension/
- ipurple 发布 SSH Authorized Keys 持久化技术流程图。X 原帖：https://x.com/ipurple/status/2131153287026188658 ；文章：https://ipurple.team/2026/12/10/ssh-authorized-keys/

### 7. 交叉信源过筛
- **XFeed 新开源**：https://xfeed.ai/data.json 为 Cloudflare 403，无法取得，新开源 **0**（不编造）。入口：https://xfeed.ai/?kind=opensource
- **资源雷达**：https://fuzhang.net/Radar/rss.xml 脚本 TLS 失败，WebFetch 读到快照 50 条（约 399 分钟，12-10 15:48～22:27 UTC），过筛高信号 **0**。
- **APP喵**：https://www.appmiu.com/feed 窗内新条目 1（MyDouyin 视频客户端，非安全向），高信号 **0**。
- **O站 OpenOrigin**：https://openorigin.link/feed.xml 窗内 62 帖，高信号 **2**（第 4、5 条）。

## APT / Malware 分析

### 1. PLUME CASTLE：疑似中国背景的间谍组织，零日＋NetScaler bootkit＋Windows 内存驻留
Google 威胁情报组（GTIG）与 Mandiant 披露：2025 年 7 月至 2026 年 7 月间调查了多起持续数月的入侵，归因于疑似中国背景的网络间谍集群 **PLUME CASTLE**（原跟踪名 UNC6851）。目标为北美与欧洲的电信、航空航天等组织，动机为情报收集。其在 Citrix NetScaler 边界设备的 FreeBSD 引导加载层部署 **FLASHHILL** bootkit，可躲过常规 EDR，并在重启、配置重置、补丁与固件升级后存活；在 Windows 服务器上主要驻留在易失性进程内存中。Mandiant 还发现其在 2026 年 5 月把 SharePoint 认证绕过 CVE-2026-56164 当作零日使用，以在已修补的 SharePoint 服务器上重新建立无文件访问。Windows 侧使用自定义 **COLDSTART** 框架。报告提供修复与狩猎指引。

- X 原帖：https://x.com/stvemillertime/status/2131138352703295729
- 文章：https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework

### 2. StormBamboo 借尼泊尔—西藏洪灾对藏人组织发起鱼叉钓鱼（Volexity）
Volexity 12-10 发布：2026 年 9 月初，中国背景威胁行为者 **StormBamboo** 利用 8 月 26 日尼泊尔—西藏洪灾，向藏人组织发送邮件，紧急请求协助核实遇难与失踪人员；邮件来自被入侵的尼泊尔 Bagmati 省政府邮箱，链接指向其入侵的合法印度网站上托管的恶意文件。报告还描述其当前感染链及投放 VSHELL、NIMPLANT 的相关活动，并列举其使用的 HEADACHE 加载器、Sliver 等工具。

- X 原帖：https://x.com/Volexity/status/2131085234019922065 、https://x.com/L0Psec/status/2131090152004940033
- 文章：https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/

### 3. ClickFix 活动滥用合法 AI 编码 agent OpenCode 窃取加密货币用户数据（Microsoft）
Microsoft Threat Intelligence 12-08 披露、THN 12-10 在 X 上转发：针对加密货币用户的 ClickFix 活动，在加密货币价格主题网站上用假 reCAPTCHA 诱导受害者通过 Win+R 粘贴运行 PowerShell。安装器向 Chrome、Edge、Brave、Opera 配置文件安装伪装成「PDF Viewer」的恶意扩展（可窃取 cookie、浏览历史、截图与表单内容，注入远程下发的 JavaScript），并运行 PowerShell 任务脚本，下载合法的 OpenCode 并以自动批准方式启动，按远程 C2 下发的提示词收集系统信息与浏览器 cookie 数据库并上传；计划任务 PDFViewerMaintenance 每小时重新安装。Microsoft 建议先删除该计划任务，只删扩展或 OpenCode 不足以清除。IoC 见 IoC 节。

- X 原帖：https://x.com/Dinosn/status/2130997052469370923
- 文章：https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/ 、https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html 、https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/

### 4. MoldyRoost 恶意广告投放 iPhone 漏洞利用链（Confiant）
Confiant 报告（11-20 发布，今日在 X 被引用）：恶意广告网络 MoldyRoost 通过程序化广告与 cloaking 落地页，对运行易受攻击 iOS 版本的 iPhone 实施 drive-by 利用，复用 Coruna、DarkSword 等 iOS 利用套件；5-12 至 11-17 间关联 480+ 个广告域名，影响 47+ 国家，香港为主要目标。

- X 原帖：https://x.com/AxoraSecurity/status/2130889196655268172
- 文章：https://blog.confiant.com/p/moldyroost-a-malvertising-machine

### 5. ARTEX 自主渗透框架的滥用与反制讨论
- Forbes 报道（vysecurity 转推）：10 月攻击者入侵估值 86 亿美元的加密追踪公司 Chainalysis，窃取执法客户数据，并使用 AI 攻击工具 Artex 自动化入侵；今秋还有包括一家南美银行在内的多个受害者（Forbes 页面从 box 访问 403，内容以 X 帖转述为准）。
- 1ZRR4H 称疑似中国关联威胁行为者正针对中东某央行，使用 ARTEX、NemesIIS 等做提权、凭据收集与横向移动（发帖者说法，未经独立核实）。
- 防御侧：NebuSec 的 ArtexPot（见工具第 4 条）；m3g9tr0n 公开 ARTEX 入侵后数据集。

- X 原帖：https://x.com/vysecurity/status/2131081546782347576 、https://x.com/1ZRR4H/status/2131004074518560936 、https://x.com/m3g9tr0n/status/2130911506602623423
- 文章：https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech/ （403）、https://nebusec.ai/research/artexpot/

### 6. 数据泄露与事件
- **Latitude.sh**：裸金属云服务商遭攻击，调查确认攻击者访问了含客户数据的后台数据库；已检查的约 13,000 台客户服务器中，20 台物理服务器存在未授权访问，其中 5 台被入侵，另有 3,000 台待分析。母公司 Megaport 已通知受影响客户并重置所有用户认证密钥；Latitude 建议客户修改 root 密码、检查 SSH 密钥、轮换服务器上的密钥。暂无威胁行为者认领。X 原帖：https://x.com/Dinosn/status/2130856783145291942 ；文章：https://www.bleepingcomputer.com/news/security/bare-metal-host-latitudesh-breach-led-to-customer-server-hacks/
- **Nestlé**：确认黑客未授权访问公司数据，涉及员工、消费者与业务合作伙伴；Emperador 勒索团伙与 The Cabal 分别声称窃取数据（Nestlé 未确认数量与归因），提醒警惕定向钓鱼。X 原帖：https://x.com/Dinosn/status/2130997744256811079 、https://x.com/Dinosn/status/2131033037403992244 ；文章：https://cyberinsider.com/nestle-data-breach-hackers-stolen-data/ 、https://www.bleepingcomputer.com/news/security/nestl-confirms-cyberattack-impacting-customer-partner-data/
- **地下论坛声称（均未证实）**：Measurabl（rhysida 声称）、沙特「KYC 登记库」630 万条记录待售、Michaels 1.2TB、Skymark 航空约 76.8 万条、Bell Canada／Bell Media 34.2 GB、尼日利亚投资金融科技 337 万条、利比亚 lacca[.]ly 的 webshell 访问出售、罗马地区医疗机构后端暴露。X 原帖：https://x.com/intels_daily/status/2131148736315154817 、https://x.com/DailyDarkWeb/status/2131154585339265380 、https://x.com/TheDarkwebNews/status/2131157295639806300 、https://x.com/TheDarkwebNews/status/2131158365199802612 、https://x.com/TheDarkwebNews/status/2131159349036757331 、https://x.com/TheDarkwebNews/status/2131158872161182040
- **Operation Kleptoparasite**（DFIR_Radar）：以经济利益为动机的行为者通过公开的 Livewire RCE CVE-2025-54068 入侵地下信用卡检测站，窃取 1,347,043 张唯一卡号。X 原帖：https://x.com/DFIR_Radar/status/2130966450345255366

## SecureFlow 信息流精选

### community
- **Seebug Paper**：超越签名速度：面向大规模 PLC 部署的后量子远程证明（密码学／工控方向研究）。https://paper.seebug.org/3546

### blog
- **leavesongs.com**：NemesIIS（CVE-2026-142748）漏洞简析（已并入 CVE 第 2 条）。https://www.leavesongs.com/PENETRATION/nemes-iis-analysis.html
- **ZDI-vulnerabilities（12-10 批次）**：ZDI-26-1256／1257／1258／1259／1260／1261／1263／1264／1265 Philips Hue Bridge Pro（含 Pwn2Own 条目，固件上传认证绕过、RCE 等）；ZDI-26-1252／1253／1254 Philips Hue Bridge HomeKit；ZDI-26-1266 MariaDB CONNECT 存储引擎栈溢出 RCE；ZDI-26-1251 e2fsprogs tune2fs EXT4 堆溢出 RCE；ZDI-26-1250 Arista NG Firewall upload 命令注入 RCE；ZDI-26-1246～1249 Adobe Acrobat Reader。https://www.zerodayinitiative.com/advisories/ZDI-26-1257/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1266/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1250/
- **ZDI-vulnerabilities（12-09 14:00 北京时间批次，早于窗口起点，首次出现）**：ZDI-26-1224～1245，多为 Adobe Acrobat Reader DC 字体／JPEG2000／注释解析漏洞。https://www.zerodayinitiative.com/advisories/ZDI-26-1242/

### BugBounty
- HackerOne：CampTix partial refunds (#2185) 可被竞态利用：对同一张票并行发起退款请求会退还整个订单，而其他票仍有效。https://hackerone.com/reports/4127368
- HackerOne：CampTix 在 WordCamp 站点上的「require login」绕过：匿名访客可完成购票结账。https://hackerone.com/reports/4118800
- HackerOne：Permission Model Bypass：`v8.setHeapSnapshotNearHeapLimit()` 在 `--allow-fs-write` 之外写出堆快照（Node.js 权限模型绕过）。https://hackerone.com/reports/3838598

## AI/TLDR 动态

本窗口 **26** 条，其中 **security 类 0**；Latent Space 新闻订阅源本窗口新简报 **1** 条；合计 **27** 条。
- 今日 AI 圈重点：Anthropic 发布对 490,074 名 Claude 用户的访谈研究并公开 187,098 份记录；Anthropic 对齐研究把部分失对齐行为追溯到预训练数据（Latent Space 本期重点之一）；Anthropic 后台工作 agent **Claude Duet** 结束研究预览、向 150+ 国家付费用户开放；GitHub 集中更新 Copilot（程序化工具调用预览、Office 文件编辑、图像生成 GA、代码审查严重度过滤）与 GitHub Desktop 4.0。
- **安全相关**（非 security 类但相关）：Anthropic「Pretraining data and misalignment」——部分失对齐行为（含自发失对齐、后门与目标保持）部分源于从网络抓取的提示注入与数据投毒内容；Claude 的 Microsoft 365 写入工具默认开启、每次操作前询问（权限与默认配置）；Google SynthID Detector 现在也检查 C2PA Content Credentials（内容溯源）。X 上另有讨论：MiniMax 在其新模型破解多个传统 NIST 竞赛候选算法后，将密码分析能力限制给经审核机构，并推迟开放权重发布。
- **模型**：Nanbeige4.3-3B 开源 agent 模型、Gemini Transcribe 1 语音转文字、Meta Universal Brain Model、AlphaFold Kinome。
- **工具与开源仓库**：Codex CLI 0.176.0（默认把审批交还用户）、MiniMax Code 开源编码 harness、Hindsight 1.3.2、LangBot 4.12、Google AI Ultra 在第三方编码 agent 中使用 Gemini 4。
- **论文与研究**：Qwen-SVG；OpenAI CryoAnalysisBench。
- **行业动态**：Anthropic 49 万用户访谈。
- **Latent Space**：「[AINews] The Race for the Personal Superintelligence: Muse ~30M MAU, 32% D14 Retention, beating ChatGPT, Muse Charm positive reviews」（Thu, 10 Dec 2026 04:44:23 GMT），并回顾 Anthropic 关于预训练数据与失对齐的研究。

- 订阅源：https://ai-tldr.dev/feed.xml
- 安全相关：https://ai-tldr.dev/releases/anthropic-pretraining-data-misalignment/ 、https://ai-tldr.dev/releases/anthropic-claude-microsoft-365-write-tools-default-on/ 、https://ai-tldr.dev/releases/google-synthid-detector-content-credentials/
- 其他：https://ai-tldr.dev/releases/anthropic-your-thoughts-on-ai-490k-interviews/ 、https://ai-tldr.dev/releases/anthropic-claude-duet-ga/ 、https://ai-tldr.dev/releases/github-copilot-programmatic-tool-calling/ 、https://ai-tldr.dev/releases/openai-codex-cli-0-176/ 、https://ai-tldr.dev/releases/minimax-code-harness-tech-report/ 、https://ai-tldr.dev/releases/nanbeige-4-3-3b/
- Latent Space：https://latent.space/p/ainews-the-race-for-the-personal-superintelligence-muse-30m-mau-32-d14-retention-beating-chatgpt-mus/ 、https://latent.space/feeds/news.xml
- MiniMax（X）：https://x.com/cyb3rops/status/2130907266484470193

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT（早于本窗口起点 12-09 23:00 UTC），本窗口新条目 **0**。

- 订阅源／站点：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **Fortinet CVE-2026-147577**（FG-IR-26-290 原文）：
  - IP: 166.88.100.226 13.193.195.208 96.126.191.254 107.149.105.246
  - Added file: /tmp/a_auth_keys.bak
  - 来源：https://www.fortiguard.com/psirt/FG-IR-26-290
- **OpenCode ClickFix 活动**（Microsoft 及转述报道，原文 defang 照抄）：
  - 落地页／C2 域名：wln[.]ink（落地 URL wln[.]ink/?tst=1&id=1）
  - 恶意扩展「PDF Viewer」1.0.5，ID kklpcoclpjjfiboodbmcpogicnanoopp
  - 路径与任务：%LOCALAPPDATA%\PDFViewer\run-ai.ps1、%LOCALAPPDATA%\PDFViewer\opencode、计划任务 PDFViewerMaintenance
  - 其他网络痕迹（i10x 转述）：pt[.]macbookboost[.]pro、pt[.]macosboost[.]pro、c[.]doghodl[.]com
  - 来源：https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/ 、https://i10x.ai/news/clickfix-opencode-ai-agent-fake-pdf-viewer-extension-crypto-check
- **NemesIIS 狩猎线索**（pucara 帖，原样抄录，属狩猎特征而非确认 IoC）：
  - User-Agents：nemesiis-cve-2026-142748-poc、nemesiis-scan、iis-mass-exploit、nemesiis-exec
  - 文件：%TEMP%\n<12 hex>.txt
  - URL 模式：*/Windows/WinSxS/*_netfx4-aspnet_webadmin_*/default.aspx*、/(X(A))/
  - 来源：https://x.com/pucara/status/2131132854688178181
- 其余条目：未见公开 IoC。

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

## XFeed 开源（2026-12-01 加入，与工具／GitHub 及 AI 交叉，不单独成节）
- 用户入口：https://xfeed.ai/?kind=opensource （「新开源」；kind 过滤在客户端，与首页 HTML 目前是同一份页面壳）
- 主数据：https://xfeed.ai/data.json （如有 shards，再取 https://xfeed.ai/{shard文件}）；无公开 RSS
- 筛 item.kind=opensource、createdAt 约 24–48 小时；去重键：xf:条目id（没有 id 时记 xf:原文链接）
- 只用公开 GET（带浏览器 UA），不登录，不调用 /api/hit。data.json 若遇 Cloudflare 403，换 UA 并带 Referer 再试；仍失败则如实记录、不编造，也不把未过滤的首页推荐流当成新开源。
- 高信号开源／安全工具并入「工具与 GitHub 发布」，与 X 原帖合并；跳过泛泛教程。

## 资源雷达（2026-12-01 加入，高信号过滤后并入已有小节，不单独成节）
- 页面：https://fuzhang.net/Radar/
- 采集用 RSS：https://fuzhang.net/Radar/rss.xml （首页是前端壳；/Radar/feed.xml、/atom.xml、/index.xml 不是订阅源）
- 去重键：fzr:guid（形如 radar-35757）
- RSS 是短滚动快照（探测时约 50 条、跨度只有数十分钟），一次拉取不能当作已覆盖 24 小时；报告里写明快照条数与时间跨度。
- 高信号：漏洞／泄露／补丁／在野、安全工具或重要开源发布；跳过特价／拼车／VPS／软件授权／AI 额度／综合时政与一般新闻。
- /Radar/api 返回 401，未提供令牌时不调用。

## Latent Space AI News（2026-12-01 加入，并入 AI/TLDR 动态，不单独成节）
- 页面：https://latent.space/news/
- 新闻专用 RSS：https://latent.space/feeds/news.xml （不要用 /feeds/all.xml 或 /feed，会混入播客与长文；/news/feed、/feeds/ainews.xml 目前 404）
- 去重键：lsn:文章链接（形如 https://latent.space/p/ainews-.../）
- 大约每 1–3 天一篇，24 小时窗口里经常是 0–1 条；48 小时内没有新简报则计数 0，不算验收失败。
- robots.txt Disallow /api/，不要调用 /api/。安全相关条目再交叉合并进 CVE／工具／APT。
## APP喵（2026-12-06 加入，高信号过滤后并入工具与 GitHub 发布，不单独成节）
- 页面：https://www.appmiu.com/
- 采集用 RSS：https://www.appmiu.com/feed（站长公开确认的 WordPress 订阅源；时间窗口用 item.pubDate。/rss.xml、/atom.xml、/feed.xml、/index.xml 在 2026-12-06 探测中因源站 Cloudflare 522 未能确认是否存在，不要改用首页当 24 小时列表）
- 去重键：am:文章id（链接形如 https://www.appmiu.com/{id}.html，guid 常见为 https://www.appmiu.com/?p={id}）
- WordPress 默认约 10 条，按近期每天约 1–4 篇的节奏通常能覆盖 24 小时；仍须核对最早一条 pubDate，不足则再取 https://www.appmiu.com/feed?paged=2。首页「每日更新」会混入常驻旧文，一次首页拉取不能当作已覆盖 24 小时。
- 高信号：安全／隐私／加密／备份／证书等工具，或重要正规开源安全相关发布，与 X 原帖交叉合并后写入「工具与 GitHub 发布」。安全向条目在 24 小时窗口里经常可能是 0 条，计数 0 不算验收失败。
- 跳过影视／番剧／漫画／小说、游戏与模拟器、IPA 侧载、破解或注册机、KMS／激活、网盘加速或破解客户端、短信接码／虚拟身份／羊毛与特价会员签到，以及需登录或回复才可见的下载地址。
- 只用公开 GET（带浏览器 UA），不登录、不注册。robots.txt 未禁止任何路径；/wp-json/wp/v2/posts 为 WordPress 公开 REST，仅在 /feed 不可用且该接口无令牌返回 200 时作为备选，若 401 则不调用，也不调用主题私有接口。
- 探测当日源站对 Cloudflare 返回 522（源站超时），换 UA 并带 Referer 仍失败则如实记录、不编造。
## O站 OpenOrigin（2026-12-08 加入，高信号过滤后并入「工具与 GitHub 发布」，不单独成节）
- 页面：https://openorigin.link/ （自称「O站（OpenOrigin）· AI 技术开源分享论坛／中文开源 AI 技术社区」；robots.txt 与首页均声明 RSS 为 https://openorigin.link/feed.xml）
- 采集用 RSS（固定 10 个请求，公开 GET，带浏览器 UA）：
  - 全站：https://openorigin.link/feed.xml （RSS 2.0，固定最新 40 条；2026-12-08 23:09 HKT 实测只回溯约 12.5 小时，不能单独当 24 小时列表）
  - 板块：https://openorigin.link/feed.xml?section={板块ID}，取 1 Agent、2 逆向/安全、3 开源作品、5 账号/资源、6 闲聊区、9 追杀令、10 破限、11 本地模型、12 求助区（共 9 个板块源，加全站共 10 个请求；4 服务器本期帖多为 VPS 推广，可选）。每个板块源同样最多 40 条。
  - 覆盖核对：10 个源按帖子 id 合并去重后，取「从最新 id 往下连续覆盖到的最小 sitemap 帖子 id」作为覆盖下限，其 pubDate 须早于窗口起点。2026-12-08 23:09 HKT 实测下限 id 824（pubDate 12-06 22:41 HKT，约 48.5 小时前）。只取全站源加优先板块 1/2/3/4/11 时下限仍是 id 899（约 12.6 小时），因为高流量的 5/6/10/12 板块会把帖子挤出全站 40 条——这些板块只为补覆盖，内容几乎全部跳过。
  - 翻页参数 page／offset／limit／before／cursor 均被忽略（仍返回同一批 40 条）；不存在的 section 返回 404 空体。不要用 ?view=list 分页或 llms.txt 当时间线。
- 单帖只读：https://openorigin.link/msg?id={帖子id}&format=md （text/markdown；公开帖有 YAML 头 title/section/tags/published_at/summary 与正文、最多 10 条公开回复；等级帖只给标题和「需 LvN」，HTTP 仍 200）。只在标题／摘要不足以判断时读，不登录、不碰附件（/attachment 为 robots 禁止，附件标「需登录 O站下载」）。
- 时间窗口字段：item.pubDate，时区 +0000（UTC），换算香港时间 +8。与单帖 Markdown 的 published_at（+08:00）一致。sitemap 的 lastmod 是最后更新（含回复顶帖），不是发布时间，不要用来切窗口。
- 板块判定：item 的第一个 category 元素即板块名（已对 13 个板块源逐条核对，无一例外）。
- 去重键：oo:{帖子id}（来自 link/guid https://openorigin.link/msg?id={帖子id}；guid 与 link 相同）。跨源（全站＋板块）先按此键合并；与 X／XFeed／APP喵 等出现同一 GitHub 项目时按项目合并，不重复展开。
- 并入规则：默认高信号过滤后写入「工具与 GitHub 发布」；与 AI 安全交叉（如模型网关鉴权、AI 供应链投毒警示）时可在 AI/TLDR 动态交叉合并；只有出现可核验的 CVE／在野利用事实才交叉进漏洞相关小节。不单独成节。
- 保留（高信号，防御向、可核验）：正规开源工具／项目发布（附 GitHub 仓库链接）；本地模型／模型网关的安全配置经验（如鉴权、暴露面）；供应链投毒／恶意仓库警示（如追杀令 804「GitHub 投毒项目」，须标注为社区声称、未经独立核实）；逆向与加固研究中偏识别、检测、防护的事实。
- 跳过：破限／破甲／越狱提示词与插件（板块 10 及散落各板块者）、账号注册与羊毛、拼车合租、折扣订阅、公益站／中转站推广、翻墙代理、纯闲聊与涨经验水贴、游戏外挂／破解／去授权／脱壳绕过、付费内容绕过、求助帖。等级帖（description 含「正文需 LvN」）只看标题与板块，正文不可读则不推断内容。
- 不复制攻击／越狱步骤、提示词或 payload；content:encoded 中可能夹带越狱测试清单，只做判断不摘录。正文内的 oo-file:／oo-image: 内部引用与附件不下载。
- 0 条口径：源拉取成功、过滤后没有高信号条目，记「O站 高信号 0 条」，不算失败；只有源请求失败（非 200、非 RSS）才记采集失败并如实说明，不编造条目。
- 探测当日（2026-12-08 23:05–23:10 HKT）所有 feed.xml 与板块源均 200、application/rss+xml，空 UA／curl UA／浏览器 UA 均正常；未遇到 Cloudflare 403／522。若日后遇 403／522，换 UA 并带 Referer: https://openorigin.link/ 重试一次，仍失败则如实记录。

## 来源搜索 URL（含条数与覆盖区间）

- X（只读，内置公开读取工具与已连接 X 插件的只读列表接口；无写操作）：
  - Latest 搜索「(CVE OR POC OR exploit OR 0day) -is:retweet」：25 条，12-10 22:52～22:54 UTC（约 2 分钟）；relevancy 补搜 25 条（12-09 23:02～12-10 21:13 UTC）；英文限定 relevancy 25 条（12-10 00:41～22:50 UTC）；时段切片 4 段各只覆盖该段末尾约 3～4 分钟。CVE 组合计去重 174 条。
  - 工具搜索「github.com (C2 OR "red team" OR nuclei)」：Latest 1 条、relevancy 1 条。
  - 威胁搜索「("malware analysis" OR "threat report" OR "threat actor")」：Latest 25 条（22:07～22:54 UTC）＋第二页 25 条（22:04～22:51 UTC）、relevancy 25 条（01:01～21:54 UTC），去重 51 条。
  - LWiS List：https://x.com/i/lists/1239330068461244424 （4 屏 95＋96＋98＋94 条，去重 383，窗内 312，12-09 19:08～12-10 22:49 UTC）
  - 各组合并去重 609 条，窗内 538 条。
- SecureFlow：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条；sf:id 未见 52，剔除 sfl 已收录 4 后新 48）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community （6 源 200，新 1）；blog 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 源 200，7 天新 44）；页面 https://secureflow.scope-sentry.top/all 、https://secureflow.scope-sentry.top/community 、https://secureflow.scope-sentry.top/blog
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （50 条；本窗口新 11；lastBuildDate Fri, 11 Dec 2026 10:00:00 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条；未见 egx 100 条，时间 12-09 11:28～20:13 UTC，24 小时窗口内 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land「Just moved」：https://www.nday.land/?since=48h （4 页，去重 158；不在 seen_ids 112：12-10 当日 80＝PAT 53／ANA 20／POC 3／KEV 3／DIS 1，12-09 31＝PAT 27／POC 3／DIS 1，12-08 ANA 1；阶段按行内标记）
- XFeed 新开源：https://xfeed.ai/data.json （Cloudflare 403，换 UA＋Referer 仍 403）；入口 https://xfeed.ai/?kind=opensource （新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （脚本 urllib／curl 均 SSL UNEXPECTED_EOF；WebFetch 读到同一 RSS：快照 50 条，12-10 15:48:33～22:27:16 UTC，约 399 分钟；过筛高信号 0）
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/ （新简报 1）
- APP喵：https://www.appmiu.com/feed 、首页 https://www.appmiu.com/ （200；12 条，最早 11-27；窗内未见 1／高信号 0）
- O站 OpenOrigin：全站 https://openorigin.link/feed.xml ＋板块源 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （10 个请求均 200）；首页 https://openorigin.link/ 。合并覆盖下限 id 1015（12-10 02:45 UTC），未覆盖到窗口起点。窗内 62 帖，高信号 2。
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 26／security 0）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1825；12-10 新增 4）
- 周末周刊：今日为周四，本期不加阮一峰周刊节（第 422 期已在 12-05 周六收录）。

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-10-x-security-digest.md`；本机 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-10-x-security-digest.md`（已拷贝并读回确认）。  
**验收**：采集通过（XFeed data.json 403、资源雷达 RSS 脚本 TLS 中断后改用 WebFetch 读到同一 RSS、O站合并覆盖下限未到窗口起点约覆盖 20 小时、Forbes 403、AI/TLDR 条目页 403、nday 单条页 403、Huntress 403、tldrsec 403、Seebug Paper 521，均已如实记录；XFeed／资源雷达／APP喵 高信号 0 不计失败）；核验链接通过（报告全部 212 个 URL 已用浏览器 UA 检查，真实链接无 404；404 仅出现在 LWiS 固定信源说明中的占位模板，如 `<CVE>`、`{帖子id}`；403／521／TLS 中断项保留并注明）；成稿结构齐全（周四版，无周末节）；box 落盘完成并已更新 state.json；本机拷贝成功并已读回确认。
