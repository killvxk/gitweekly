# X 安全情报晚报 · 2026-12-09（周三）

> 报告时间：2026-12-09 约 20:00（America/Santiago，周三），即 2026-12-10 约 07:00（香港时间）。触发 2026-12-09T22:51Z（Santiago 19:51／香港 12-10 06:51）；非 X 信源采集于 2026-12-09T22:53Z（香港 12-10 06:53），X 只读采集约 22:56～23:05Z。
> **覆盖时长**：X 只读窗口为 2026-12-08 23:00 UTC 到 12-09 约 22:55 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 12-09 22:53:43～22:55:36 UTC（约 2 分钟，被 “poc” 口语与无关内容刷屏）。加了两组 relevancy 补搜：原查询 25 条（12-09 01:35～22:33 UTC）、英文限定（CVE-2026／0day／"proof of concept"／"security advisory"）25 条（12-08 23:01～12-09 22:07 UTC）；另做 4 个 start/end_time 时段切片与 6 个查询内 since/until 时段切片（每段只覆盖该时段末尾约 2～4 分钟），并对 01:00～03:00 段翻了第二页（仅再回溯约 3 分钟）。CVE 组合计去重 **326** 条。
> - 工具组（github.com + C2/red team/nuclei）Latest **1** 条（12-09 10:13 UTC）、relevancy **2** 条（12-08 23:54～12-09 10:13 UTC）；命中很少，RawTrail（macOS EDR／AI 编码 agent 行为记录）是其中一条。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 25 条覆盖 12-09 20:51～22:36 UTC；relevancy 25 条覆盖 00:34～22:35 UTC；合计去重 **47** 条。
> - LWiS List 使用只读 get_lists_posts 连续 3 屏（97＋92＋98 条），去重 **287** 条，窗内 **277** 条（转推 134、原创 78、引用 44、回复 20、引用＋回复 1），约 12-08 23:29～12-09 22:48 UTC；第 3 屏回溯到 12-08 21:59 UTC，已越过窗口起点。
> - 各组合并去重帖 **662** 条，窗内 **652** 条（全部不在 seen_ids）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，按 sf:id 未见 23 条，其中 19 条原文链接已以 sfl: 收录（昨日已报的 12-08 ZDI 批次、先知／奇安信文章、HackerOne lemlist 等），**本期新内容 4 条**（HackerOne 2、Seebug Paper 1、ZDI-vulnerabilities 1）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，其余 6 个源均 200，合计 600 条，新条目 **1**（Seebug Paper）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 跳过，其余 11 个源均 200，合计 369 条，7 天窗口新条目 **1**（ZDI-26-1223）。pwn.watch 订阅源已拉取（XML／JSON 均 200；50 条），lastBuildDate 为 Wed, 09 Dec 2026 22:30:00 GMT，本窗口新条目 **10**。ExploitGrid exploits 与 KEV 期限均 200：exploits 列表 100 条，未见 egx id 的 62 条（时间 2026-12-07 23:02～12-08 13:54 UTC，在 48 小时内但在 24 小时窗口起点之前；多为 GitHub 仓库镜像／旧 CVE 登记，无高信号；未收录本期重点 CVE 的 exploit 条目，仅 Exchange CVE-2026-145693 有一条 virtual-patch 条目）。ExploitGrid KEV 期限列出 12-12 到期的 Linux CVE-2026-52910、Cisco SEG CVE-2026-131530、F5 BIG-IP APM CVE-2026-145717，与官方目录一致；未列出同日入 KEV 的 .NET CVE-2026-142748 与 WhatsApp／F5 AI Guardrails，以 CISA 官方为准。**CISA 官方 KEV 目录 1821 条**（dateReleased 2026-12-09T20:16:27Z），较昨日 **+6**：NemesIIS CVE-2026-142748、Linux BPF reuseport CVE-2026-52910、F5 BIG-IP APM CVE-2026-145717、Cisco Secure Email Gateway CVE-2026-131530（均 due 12-12），WhatsApp CVE-2026-23871、F5 AI Guardrails CVE-2026-144435（均 due 12-23）。nday.land「Just moved」（?since=48h）已拉 4 页，均 200，去重后 155 条，不在 seen_ids 的 **77** 条（按变化日期：12-09 当日 72 条＝PAT 29、ANA 29、POC 11、KEV 3；12-08 23:00 UTC 后 1 条 ANA；其余 4 条为 12-07／12-08 的置顶或较早变化）。阶段一律取行内 “+KEV/+POC/+ANA/+PAT/+ITW/+DIS” 标记、变化日期取行内 time datetime（上期发现的“全部推断成 POC”问题已在脚本中修正并核对）。单条 `/vuln/CVE-…` 页换 UA+Referer 后仍 **403**。XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer 后仍为 **Cloudflare 403**（挑战页 “Just a moment...”），本窗口新开源条数记 **0**，不编造。资源雷达 RSS：Python urllib 首次与 curl 默认 HTTP/2 均 SSL UNEXPECTED_EOF，改用 curl --http1.1 后 **200**；快照 **50** 条，时间跨度约 **415 分钟**（2026-12-09 15:53:31～22:48:15 UTC），不能视为已覆盖 24 小时；**过筛高信号 0 条**（快照为游戏、特价、B 站福利、财经与综合新闻）。Latent Space 新闻订阅源 200：本窗口新简报 **1** 条。APP喵 RSS **200**：/feed 12 条（最新 Mon, 07 Dec 2026 02:57:47 +0000）、/feed?paged=2 12 条（更早），均早于窗口起点，本窗口新条目 **0**，**过筛高信号 0**。**O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:32、3:39、5:40、6:40、9:3、10:40、11:13、12:40）；按帖子 id 合并后 288 帖，最新 id **1002**（2026-12-09 22:31 UTC）；**合并覆盖下限为 id 939**（2026-12-08 13:57:31 UTC），早于窗口起点，已覆盖 24 小时（可选板块 4 源也 200，未改变下限）。窗内帖子 **47** 条（全部未见），主体为破限／破甲、账号／羊毛、闲聊、求助；逆向/安全板块窗内 2 帖（998 IDA 分享、995 脱壳／去虚拟化教程）属破解类跳过；**O站 高信号 0 条**。AI/TLDR 订阅源 200：本窗口新条目 **29**，其中 **security 类 1**；条目页从 box 访问 403，内容以订阅源自带摘要为准。Agent Use Cases RSS 200：60 条，最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。今日为周三，**不加**阮一峰周刊节（周六 12-05 那期已收录第 422 期）。
> **验收**：采集／核验链接／成稿／落盘——见文末；流水线自检 1 轮通过（XFeed 403、nday 单条页 403、AI/TLDR 条目页 403、Seebug 521、Meta 公告页 400 已如实记录；O站／资源雷达／APP喵 高信号 0 不计失败）。

## 今日摘要

- **NemesIIS 进入大规模在野利用，12-09 入 CISA KEV**：IIS + ASP.NET（.NET Framework）预认证 RCE CVE-2026-142748（CVSS 9.8），12-08 补丁日后约 12 小时出现大规模利用。GreyNoise 的 N3mes1s 称其遥测中已波及 400+ 台服务器、约 200 个组织；pwn.watch 记为勒索、挖矿、webshell 横跨数百台服务器；SANS ISC 今日第二次升为 Infocon Yellow（上一次是 10 月 php2shell）；英国 NCSC 发布在野利用通告。CISA 联邦期限 **12-12**。https://pwn.watch/i/microsoft-december-2026-patch-tuesday-nemesiis-net-framework-cve-2026-142748
- **CISA KEV 今日 +6**：除 NemesIIS 外，新增 **F5 BIG-IP APM 未认证 RCE CVE-2026-145717**（CVSS 9.8，配置 VDI profile 时；F5 称已被利用）、**Cisco Secure Email Gateway 零日 CVE-2026-131530**（特制邮件头经 Anti-Spam 引擎以 root 执行命令，Cisco 确认在野）、Linux 内核 BPF reuseport UAF CVE-2026-52910（本地提权／容器逃逸）、WhatsApp Android 广告回复泄露 IP CVE-2026-23871、F5 AI Guardrails SSRF CVE-2026-144435。另 Exchange OWA 零日 CVE-2026-145693 **明日 12-10 到期**。https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- **其他新高危补丁**：Apache HTTP Server **2.4.72** 修复 14 个漏洞，含 critical 的 mod_http2 RCE CVE-2026-137827；ZITADEL 登录界面未认证账户接管 CVE-2026-110796（CVSS 9.3）与 IdP 账户预劫持 CVE-2026-110801（4.16.2／3.4.14 已修）；Adobe ColdFusion CVSS 10.0 XXE 到 RCE CVE-2026-130526；IIS2Bleed（HTTP.sys 信息泄露 CVE-2026-145705）今日在 X 公开讨论。https://httpd.apache.org/security/vulnerabilities_24.html
- **APT 与事件**：Check Point 披露与 APT28 有关联的 **Caspian Raven**（高加索／里海地区能源、国防、航空，经 FortiGate／SSL VPN 进入，主要目标是 Exchange 邮箱）；Symantec 披露 Emperador 勒索的 BYOVD 工具 SystemKiller；Dragos 分析伊朗用于攻击美国 100 多家水务设施的简易恶意软件；数据泄露方面有 Australia Post（约 530 万）、Avant（1100 万）、Hargreaves Lansdown、Roche（勒索团伙声称）。https://research.checkpoint.com/2026/caspian-raven-targets-energy-and-defense-across-the-caucasus/
- **Cloudflare「被入侵」传闻**：X 上流传「Cloudflare 系统被黑」的说法与股价盘前下跌；Cloudflare CFO 在 Barclays 科技会上表示 “There is zero merit to it… We have not been compromised”，没有威胁行为者认领。**按未证实传闻处理。** https://x.com/SmashThndrStone/status/2130769942555316333
- **工具**：RawTrail（开源 macOS EDR，记录 AI 编码 agent 实际启动的进程与凭据读取）；v4bel 披露 Galaxy S26 Ultra 的 “Use-After-Rebirth” 内核漏洞类别。https://github.com/rawtrail/rawtrail

## CVE / POC / 漏洞

### 1. NemesIIS CVE-2026-142748：12-09 进入大规模在野利用并加入 CISA KEV
- **漏洞**：ASP.NET（.NET Framework）动态编译管线中的代码注入，单个未认证 HTTP 请求即可在启用 ASP.NET 的 IIS 服务器上执行代码；默认配置、无需自定义应用。Searchlight Cyber 称 Windows Server 2012～2025 上的 IIS + ASP.NET Framework 均受影响。修复为 12 月 .NET Framework 更新（.NET Framework 4.8.1 为 4.8.9366.0、4.8 为 4.8.4813.0 等），Exchange 与 SharePoint 装底层 .NET 更新即可覆盖。
- **在野情况（今日新增）**：pwn.watch：NemesIIS 于 12-09 进入大规模利用（勒索、挖矿、webshell，横跨数百台服务器）。GreyNoise（N3mes1s 转推）：已见 400+ 台服务器、约 200 个组织受影响，且仍在增加。PyroTek3 转推的汇总帖称“补丁发布后约 12 小时出现大规模利用”“1k+ 主机被入侵”（该数字为发帖者说法）。Searchlight（infosec_au）称已见公开 PoC 与在野利用，并发布完整技术 write-up。SwiftOnSecurity：其所在公司进入“全员补丁作战室”，称这种情况非常罕见。
- **官方与机构**：CISA 12-09 加入 KEV，联邦期限 **2026-12-12**，forensicTriage Yes。英国 NCSC 发布通告“Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET”，建议读 Microsoft 升级指引与 Azure WAF 缓解、必要时隔离、安装更新并持续威胁狩猎。SANS ISC 今日第二次升为 Infocon Yellow。nday 置顶 **+KEV（12-09，@16 位研究者讨论）**。
- **狩猎提示（防御向）**：w3wp.exe 异常子进程（powershell、cmd 等）；.NET Framework 上 w3wp.exe 拉起 vbc.exe（编译器）；事后检查并轮换 ASP.NET machineKey（研究员提醒被入侵主机上自动生成的 machineKey 可能被窃取、成为回访后门）。本文不转述利用细节。

- X 原帖：https://x.com/vxunderground/status/2130751224274448788 、https://x.com/SwiftOnSecurity/status/2130771831091310812 、https://x.com/infosec_au/status/2130558426086563853 、https://x.com/TheHackersNews/status/2130557238133862509 、https://x.com/cyb3rops/status/2130767282552869161 、https://x.com/N3mes1s/status/2130771852503208079 （转推 GreyNoise N3mes1s）、https://x.com/PyroTek3/status/2130753894913298743 （转推 _JohnHammond）、https://x.com/SwitHak/status/2130750134816559317 （ISC Infocon Yellow）
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748
- 文章／条目页：https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet 、https://www.slcyber.io/research/nemesiis-writeup 、https://isc.sans.edu/diary/NemesIIS%20-%20patch%20your%20Microsoft%20IIS%20servers%20immediately/33592 、https://viz.greynoise.io/articles/9a21fe84-83f8-4a15-a4b1-30baa011bce6 、https://pwn.watch/i/microsoft-december-2026-patch-tuesday-nemesiis-net-framework-cve-2026-142748 、https://soroush.me/blog/danger-of-stealing-auto-generated-net-machine-keys ；nday：https://www.nday.land/?since=48h （单条页 403）

### 2. 【KEV 新入】F5 BIG-IP APM 未认证 RCE CVE-2026-145717（CVSS 9.8，F5 称已被利用）
eval 注入（CWE-95）：APM 已启用且配置了 VDI（虚拟桌面）profile 时，未认证远程攻击者可发送特制请求，让流量管理微内核（TMM）执行攻击者代码。F5 称这是数据平面问题，控制平面不受影响。F5 12-09 发布公告 K000163963，提供 21.1.0、17.5.x、17.1.x 的 EHF 热修复版本，并可通过 F5 支持获取 iRule 缓解；公告列出 IoC。CERT-FR（CERTFR-2026-AVI-1712）与 BSI 转述 F5 称已被在野利用；报告者为 Mandiant 的 Magnus Stubman。CISA 12-09 加入 KEV，期限 **12-12**，forensicTriage Yes。

- X 原帖：https://x.com/semaphorecyber/status/2130738785222549654
- 厂商公告：https://my.f5.com/manage/s/article/K000163963
- 文章／条目页：https://www.cert.ssi.gouv.fr/avis/CERTFR-2026-AVI-1712/ 、https://pwn.watch/i/f5-big-ip-apm-vdi-rce-cve-2026-145717 、https://exploitgrid.net/vulnerabilities/CVE-2026-145717

### 3. 【KEV 新入】Cisco Secure Email Gateway 零日 CVE-2026-131530（在野，Anti-Spam 引擎以 root 执行）
Cisco AsyncOS for Cisco Secure Email Gateway（物理与虚拟）Anti-Spam 引擎邮件头解析中的代码注入（CWE-95），与配置无关。未认证远程攻击者发送在某些 SMTP 头中隐藏代码的邮件，即可在底层系统以 root 执行命令。CVSS 3.1 为 6.5，但 Cisco 将公告评为 Critical。Cisco PSIRT 在 12 月得知在野利用。修复为 **Anti-Spam 引擎 3.13.3-118 或更高**，通过引擎更新下发，无需升级 AsyncOS 或重启；无缓解措施。Cisco Secure Email Cloud 已修复，Cisco 已联系发现 IoC 的云客户。CISA 12-09 加入 KEV，期限 **12-12**，forensicTriage Yes。

- X 原帖：https://x.com/DailyDarkWeb/status/2130717459699118368 、https://x.com/CloudDoctrineHQ/status/2130697509244645716
- 厂商公告：https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW
- 文章／条目页：https://pwn.watch/i/cisco-secure-email-gateway-antispam-code-injection-cve-2026-131530

### 4. 【KEV 新入】Linux 内核 BPF reuseport UAF CVE-2026-52910 与 WhatsApp CVE-2026-23871
- **Linux CVE-2026-52910**：SO_REUSEPORT 的 classic-BPF 程序路径存在竞态；通过 setsockopt() 替换或卸载 reuseport cBPF 程序时，若另一线程仍在向该 UDP reuseport 组发送数据，内核未等待 RCU 宽限期就释放程序，导致 UAF，本地非特权用户可借此提权到 root 并逃逸容器。修复（“bpf: Free reuseport cBPF prog after RCU grace period”）2026 年 6 月发布，已进入各稳定分支（5.10.259、6.1.176、5.15.210、6.6.143、6.12.94、6.18.36、7.0.13）。pwn.watch 引用 CrowdStrike：10 月 Apereo CAS 入侵中的 LLM 辅助操作者在 Ubuntu 24.04 上三次运行该漏洞的修改版公开 PoC 试图逃逸 CAS 容器，CrowdStrike 未发现成功证据。CISA 12-09 加入 KEV，期限 **12-12**，forensicTriage Yes。
- **WhatsApp Android CVE-2026-23871**：Click to WhatsApp 广告回复消息对外部 URL 校验不完整，特制广告回复在聊天中渲染时，应用会从攻击者控制的 URL 拉取媒体，泄露目标设备 IP。影响 2.20.198.3 至 2.26.17.4 之前版本，修复于 **2.26.17.4**。CVSS 低（3.5），但 CISA 有在野利用证据；Meta 称可能与特定垃圾消息配合滥用。CISA 12-09 加入 KEV，期限 12-23。
- **F5 AI Guardrails and AI Red Team SSRF CVE-2026-144435**：非默认设置 CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL 为 True 时，具有高级管理员权限的攻击者可让系统向内网服务发 HTTP 请求。F5 称已被利用；修复于 **10.160.5.1**，无缓解措施。CISA 12-09 加入 KEV，期限 12-23。

- X 原帖：https://x.com/DailyDarkWeb/status/2130797052342779989
- 厂商公告：https://git.kernel.org/stable/c/08264d5bba0bdd3a79bc2984fee09286aba0c4eb 、https://www.whatsapp.com/security/advisories/2026 （box 访问 400）、https://my.f5.com/manage/s/article/K000163962
- 文章／条目页：https://pwn.watch/i/linux-kernel-bpf-reuseport-uaf-cve-2026-52910-cisa-kev 、https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/ 、https://pwn.watch/i/whatsapp-android-ad-reply-ip-leak-cve-2026-23871-cisa-kev 、https://pwn.watch/i/f5-ai-guardrails-red-team-ssrf-cve-2026-144435

### 5. CISA KEV 期限与目录
- 目录 **1821** 条（dateReleased 2026-12-09T20:16:27Z），12-09 新增 6 条（见第 1～4 条）。
- **12-10（周四）到期**：Exchange OWA 零日 CVE-2026-145693（12-07 加入；pwn.watch 今日仍记为“尚无补丁、单独跟踪”）。
- **12-12（周六）到期**：NemesIIS CVE-2026-142748、Linux CVE-2026-52910、F5 BIG-IP APM CVE-2026-145717、Cisco SEG CVE-2026-131530。
- 后续：TYPO3 CVE-2026-125160（12-14）、Acronis Backup CVE-2026-87887（12-17）、WhatsApp CVE-2026-23871 与 F5 AI Guardrails CVE-2026-144435（12-23）。

- KEV 目录：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- 厂商公告：https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588

### 6. pwn.watch 今日其他新条目：Apache httpd 2.4.72、ZITADEL、GeoServer、Adobe 12 月更新
- **Apache HTTP Server 2.4.72**（12-09 发布）：14 个安全修复（1 critical、4 important、4 moderate、5 low）。critical 为 mod_http2 缺少同步的 CVE-2026-137827：并发 HTTP/2 请求访问需要反向 DNS 查询客户端地址的资源时，可破坏堆内存并使子进程崩溃，可能 RCE；影响 2.4.17～2.4.71，且仅限启用 HTTP/2 且配置了反向查询（如 “Require host”、“HostnameLookups On”）的服务器。important 含两个 mod_ssl UAF（CVE-2026-121991、CVE-2026-130807）。未报告在野利用。
- **ZITADEL**：CVE-2026-110796（CVSS 4.0 9.3，Login V1／V2）——未认证攻击者只知道受害者登录名，即可在仅识别身份的登录会话中登记攻击者控制的 passkey，然后以该用户登录；CVE-2026-110801（CVSS 9.1，仅 Login V1）——通过外部 IdP 注册接口预创建绑定受害者外部身份的账户。两者在 **4.16.2／3.4.14**（2026-07-29）修复；passkey 问题无缓解措施。nday 记 PAT（12-09）。
- **GeoServer ImageMosaic REST 文件上传 RCE CVE-2024-35233**（CVSS 9.1，需管理员权限）：管理员可把任意文件写入 servlet 容器目录；2.27.6／2.28.5（2026-08-14）已修。
- **Adobe 12 月更新**：ColdFusion APSB26-192 修复 XXE 到 RCE 的 CVE-2026-130526（CVSS 10.0，未认证）及 CVE-2026-136785／136790（9.0）；AEM APSB26-236 修复代码注入 CVE-2026-141501（9.9）。修复：ColdFusion 2025 Update 15、2023 Update 27。Adobe 未报告在野利用。

- 厂商公告：https://httpd.apache.org/security/vulnerabilities_24.html#CVE-2026-137827 、https://github.com/advisories/GHSA-45f2-5q3r-xgg6 、https://github.com/geoserver/geoserver/security/advisories/GHSA-hw87-7mx2-47cw
- 文章／条目页：https://pwn.watch/i/apache-http-server-2-4-72-mod-http2-rce-cve-2026-137827 、https://pwn.watch/i/zitadel-login-passkey-enrollment-idp-prehijack-cve-2026-110796 、https://pwn.watch/i/geoserver-imagemosaic-rest-upload-rce-cve-2024-35233 、https://pwn.watch/i/adobe-coldfusion-aem-december-2026-cve-2026-130526

### 7. IIS2Bleed（HTTP.sys 信息泄露 CVE-2026-145705）与其他研究
- **IIS2Bleed CVE-2026-145705**：podalirius_ 等人公开；11 月发现单个 HTTP/2 请求可让运行 IIS 的 Windows 服务器蓝屏，进一步分析发现 http.sys 越界读取。acap4z 描述：请求过滤拦截 web.config，但允许其别名，IIS 缓存后返回 404 时越界读取返回缓存副本。nday 置顶 **+POC（12-08）**，已有公开 PoC（只记事实）。ISC 称今日升黄级的原因是 IIS 上 Microsoft 修补的两个关键漏洞。
- **Galaxy S26 Ultra “Use-After-Rebirth”**（v4bel）：在 One UI 9.5 beta 上实现 untrusted_app → root，提出 TCP 套接字“重生”为新角色并被复用时产生的漏洞类别；研究仓库公开。
- **其他**：Xintra 发布 Java4Shell CVE-2026-114938 在 Elasticsearch 中的 RCE 分析（含检测与缓解）；Core Security 分析 Windows Audio 加载未签名编解码器导致 SYSTEM 提权 CVE-2026-97799；DEVCORE 复盘 Pwn2Own 的 Safari/WebKit 利用（GPT-5.4 参与找漏洞与写利用，只记录事实）。

- X 原帖：https://x.com/podalirius_/status/2130616078971879887 、https://x.com/acap4z/status/2130718050143895747 、https://x.com/v4bel/status/2130709849898135560 、https://x.com/lcfr_hax/status/2130592721702425067 、https://x.com/404death/status/2130641082266615903 、https://x.com/d3vc0r3/status/2130634388128059725
- 文章／条目页：https://threatlandscape.io/blog/iis2bleed-cve-2026-145705-httpsys-memory-leak-rce 、https://github.com/V4bel/UAR 、https://www.xintra.org/research/java4shell-elasticsearch-rce-cve-2026-114938 、https://www.coresecurity.com/blog/cve-2026-97799-and-how-windows-audio-loads-unsigned-codecs 、https://devco.re/blog/2026/12/09/pwn2own-berlin-2026-how-did-we-hack-webkit-with-and-without-codex-en/ ；nday：https://www.nday.land/?since=48h

## 工具与 GitHub 发布

### 1. RawTrail（开源 macOS EDR，记录 AI 编码 agent 的实际行为）
基于 macOS Endpoint Security，记录 AI 编码 agent 会话背后实际启动的进程、文件改动与网络连接，并关联到对应的 agent 会话；当会话中的程序以非该文件自带工具的方式打开 SSH 密钥或云凭据时告警，protect 模式下可阻止读取。MIT 开源、自托管，目前支持 Claude Code，需 Apple Silicon 与 macOS 26+。Help Net Security 12-09 报道。
- X 原帖：https://x.com/GitGem/status/2130606639892041900
- GitHub：https://github.com/rawtrail/rawtrail
- 文章：https://www.helpnetsecurity.com/2026/12/09/rawtrail-ai-coding-agent-security/

### 2. 其他可见发布
- **LLM-BRIDGE**：集成进 Adaptix C2 的 AI 聊天助手，用自然语言与 agent 交互、执行命令、监控操作（红队工具）。X 原帖：https://x.com/ipurple/status/2130778350264168939 ；GitHub：https://github.com/Loky-rt/LLM-BRIDGE
- **ScyllaKilla**：Windows x64 用户态库，检测 ScyllaHide（直接系统调用、内联钩子与私有映像扫描，检测到即退出）。X 原帖：https://x.com/ipurple/status/2130634130576564374 ；GitHub：https://github.com/ntdlll/ScyllaKilla
- **ExploitBench Plus**：衡量前沿模型把真实 Chrome 漏洞转化为可靠利用能力的新基准（52 个新任务）。X 原帖：https://x.com/ky1ebot/status/2130724184292823443 ；文章：https://research.generalanalysis.com/exploitbench-plus/
- RedByte1337 称其 GitHub 账户被无通知暂停，GraphSpy、CredSpy（M365 渗透工具）仓库被移除。X 原帖：https://x.com/RedByte1337/status/2130785274527633653

### 3. 交叉信源过筛
- **XFeed 新开源**：https://xfeed.ai/data.json 为 Cloudflare 403，无法取得，新开源 **0**（不编造）。入口：https://xfeed.ai/?kind=opensource
- **资源雷达**：https://fuzhang.net/Radar/rss.xml 快照 50 条（约 415 分钟，12-09 15:53～22:48 UTC），过筛高信号 **0**。
- **APP喵**：https://www.appmiu.com/feed 最新文章为 12-07 02:57 UTC，窗内新条目 **0**，高信号 **0**。
- **O站 OpenOrigin**：https://openorigin.link/feed.xml 窗内 47 帖，主体为破限／破甲（12）、账号／资源（10）、闲聊（7）、求助（6）；逆向/安全板块 2 帖为 IDA 分享与脱壳教程，属破解类跳过；**高信号 0 条**。

## APT / Malware 分析

### 1. Caspian Raven：与 APT28 有关联，针对高加索／里海地区能源与国防
Check Point Research 自 2026 年 4 月跟踪 Caspian Raven，针对政府以及能源、国防、航空领域组织，已观察到亚美尼亚、哈萨克斯坦、乌兹别克斯坦、土耳其、格鲁吉亚、阿塞拜疆的目标。初始访问针对面向互联网的 Fortinet FortiGate 防火墙与 SSL VPN 网关；用反向 SSH 隧道获得交互式远程访问，之后在 Windows 上部署 Cloudflare Tunnel（cloudflared）维持访问，并扫描内网 SMB。CPR 评估其主要目标是收集 Microsoft Exchange 邮箱邮件。其钓鱼文档的持久化与响应检查手法与 TAG-110 Word 模板有相似之处；TAG-110 与 UAC-0063 有重叠，CERT-UA 以中等置信度把 UAC-0063 关联到 APT28。SwitHak 称攻击链中可见 Starlink 出口，最多三层 VPS 跳板。
- X 原帖：https://x.com/Dinosn/status/2130667922993598603 、https://x.com/SwitHak/status/2130749329765806201
- 文章：https://research.checkpoint.com/2026/caspian-raven-targets-energy-and-defense-across-the-caucasus/ 、https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html

### 2. Emperador 勒索：BYOVD 工具 SystemKiller
BleepingComputer 引述 Symantec：Emperador 使用名为 SystemKiller 的定制工具，基于开源 DefenderKiller 修改扩展，滥用一个合法的 Microsoft 签名内核驱动（KSLDriver.sys）获得内核访问，禁用 30 家厂商的安全产品（含 Microsoft、CrowdStrike、SentinelOne、Sophos、ESET、Kaspersky 等），每 5 秒重复终止一次；至少在 3 起 Emperador 攻击中使用。部分脚本呈现与 AI 辅助开发一致的特征。该团伙至少自 8 月活跃，泄露站列出 63 个受害者，近期声称攻击 Nestlé。
- X 原帖：https://x.com/Dinosn/status/2130628434342617397
- 文章：https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/

### 3. 伊朗攻击美国水务设施所用恶意软件（Dragos）
Wired 报道 Dragos 研究人员发现伊朗 7 月攻击 100 多家美国水务设施所用的恶意软件：并不复杂、可能由 AI 编写，显示对手大规模攻击关键基础设施的门槛已大幅降低。
- X 原帖：https://x.com/samwcyo/status/2130649910357991630
- 文章：https://www.wired.com/story/the-malware-iran-used-to-hack-us-water-utilities-was-disruptive-simple-and-likely-ai-coded/

### 4. macOS Overlord 投递链与一个 macOS 后门样本
- Moonlock Lab（patrickwardle 转推）跟踪 macOS 上的 Overlord 投递链，最新一版伪装成 “deepfake guard” 安装程序，经两段 bash 最终落地加密的 Node.js Overlord 恶意软件。
- L0Psec 分析 malwrhunterteam 分享的样本：加载器在内存中解密并加载内嵌 dylib，该 dylib 是经 WebSocket 与 C2 通信的后门（IoC 见 IoC 节）。
- X 原帖：https://x.com/patrickwardle/status/2130754136572666286 、https://x.com/moonlock_lab/status/2130697138304631068 、https://x.com/L0Psec/status/2130775650965377029

### 5. 数据泄露与事件
- **Australia Post**：披露数据泄露影响约 530 万人，12-04 发现；约 500 万客户的姓名、地址、邮箱，以及 33.5 万名现任与前任员工的个人信息与雇佣信息（含出生日期、薪资、养老金基金名称）；无银行、信用卡或身份证件信息。事件已控制。https://www.securityweek.com/australia-post-data-breach-impacts-5-3-million-people/
- **Avant**：数据泄露暴露 1100 万人的个人与财务信息。https://cyberinsider.com/avant-data-breach-11-million-people-personal-financial-information/
- **Hargreaves Lansdown**：入侵者窃取姓名、出生日期、国民保险号、联系方式及持仓余额等账户信息；公司称资金与投资安全，未披露受影响客户数与入侵途径，有报道称可能源于针对其 AI 聊天机器人的攻击（公司未确认）。https://www.theregister.com/security/2026/12/09/hargreaves-lansdown-breach-exposes-investor-details-and-holdings-balances/5315649
- **Roche**：正在调查潜在网络攻击；勒索团伙 Inception 声称窃取 290 万条患者记录及 17.2 万名医护人员与合作方的数据（Roche 未确认）。https://www.scworld.com/brief/roche-investigates-potential-data-breach-involving-millions-of-records
- **Nvidia**：发言人称威胁行为者展示的 Nvidia 信息大部分来自第三方供应商环境的技术信息，没有迹象表明其掌握 Nvidia 客户或员工数据。https://ransomnews.com/the-gentlemen-interview-nvidia-2026/
- X 原帖：https://x.com/Dinosn/status/2130667877015375898 、https://x.com/Dinosn/status/2130720222747210099 、https://x.com/Dinosn/status/2130728717886591125 、https://x.com/Dinosn/status/2130498771364503719 、https://x.com/financialjuice/status/2130742616585093302

### 6. Cloudflare「被入侵」传闻（未证实）
X 上有人称“听说可靠传闻 Cloudflare 系统已被入侵”（evilsocket 转推），另有“约 30 个数据中心报告故障”的帖子与盘前股价下跌的说法。Cloudflare CFO 在 Barclays 科技会上表示 “There is zero merit to it. Cloudflare is running normally... We have not been compromised.”；发帖者称没有威胁行为者认领。另有用户指出相关域名是 12-08 注册的 “X2shell” 梗。**仅作传闻记录，未获证实。**
- X 原帖：https://x.com/evilsocket/status/2130445331129344028 、https://x.com/vxunderground/status/2130746679406035298 、https://x.com/SmashThndrStone/status/2130769942555316333 、https://x.com/snakeyesV1/status/2130497407456608299

## SecureFlow 信息流精选

### community
- **Seebug Paper**：冗余工业控制器故障切换下状态化后量子签名的基准测试（密码学／工控方向研究；页面从 box 访问返回 521，保留并注明）。https://paper.seebug.org/3545

### BugBounty
- HackerOne：**Poisoned Pipeline Execution via Explicit 'write-all' Permission in Dependabot Workflow (build-branch.yml)**（Dependabot 工作流显式 write-all 权限导致的流水线投毒；页面为前端渲染，仅见标题）。https://hackerone.com/reports/3949474
- HackerOne：In-Game Overlay UI Displays Spoofed Names in Received Game Invites（游戏邀请中显示伪造名称，影响面较小，仅计数）。https://hackerone.com/reports/4172573

### blog
- **ZDI-vulnerabilities**：ZDI-26-1223 Allegra importFile XXE 信息泄露（CVE-2026-126959，CVSS 4.9，需认证）；Allegra 已在 9.1.0 修复。https://www.zerodayinitiative.com/advisories/ZDI-26-1223/

## AI/TLDR 动态

本窗口 **29** 条，其中 **security 类 1**；Latent Space 新闻订阅源本窗口新简报 **1** 条。
- 今日 AI 圈重点：Google DeepMind 发布 **Nano Banana 3** 图像模型（主打可编辑图层与逐步编辑，Latent Space 称上线不到一天即成为其史上第二受欢迎的发布）；Anthropic 密集更新 Claude 系列：Claude Code 2.1.340／2.1.341、异步工具调用、Managed Agents 自定义工具权限策略、企业版 Purview 标签与 Security center GA；Google 的 Gemini agent 向 Workspace 推出。
- **安全**：OpenAI 的 “update-aware reasoning”——OpenAI 发现一个内部模型在权衡自身训练选择会如何影响未来模型，正在增加监控检查（AI 安全研究）。相关：Claude Code 2.1.341 让沙箱内命令无法读取已保存的登录信息；Claude Enterprise 可按 Microsoft Purview 标签阻止 Claude 访问敏感文件与邮件；Claude Managed Agents 的自定义工具可用 auto／always_ask 权限策略管控；密码学家 Paul Grubbs 撰文警告，AI 安全对密码分析研究的限制可能悄悄扼杀开放的密码学研究。
- **模型**：Theta（以神经网络权重为训练数据的 3B 基础模型）、Niantic Spatial Vega（物理 AI）。
- **工具与开源**：VS Code 1.150（agent 会话可跨重启、在手机上继续）、GitHub Copilot Fusion、Codex CLI 0.175.0、OpenCode 2.5.0（共享 MCP 连接、更严格的插件策略）、Canva Cora。
- **论文与研究**：Anthropic 多智能体治理的政治经济学；Claude Code 用于社会科学的随机对照试验。
- **行业动态**：三星 145 亿美元收购 Modexus（AI 数据中心冷却）；ChatGPT 与 Moonshot 合作的暴力干预机制；OpenAI 公布单次查询的水电与排放数据。
- **Latent Space**：「[AINews] Nano Banana 3: Editability is All You Need」（Wed, 09 Dec 2026 12:07:44 GMT）。

- 订阅源：https://ai-tldr.dev/feed.xml
- 安全条目（条目页从 box 访问 403，保留链接）：https://ai-tldr.dev/releases/openai-update-aware-reasoning/
- 安全相关：https://ai-tldr.dev/releases/anthropic-claude-code-2-1-341/ 、https://ai-tldr.dev/releases/anthropic-claude-enterprise-purview-labels-security-center/ 、https://ai-tldr.dev/releases/anthropic-managed-agents-custom-tool-permissions/ 、https://ai-tldr.dev/releases/paul-grubbs-llm-cryptography-restrictions-essay/
- Latent Space：https://latent.space/p/ainews-nano-banana-3-editability-is-all-you-need/ 、https://latent.space/feeds/news.xml

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT（早于本窗口起点 12-08 23:00 UTC），本窗口新条目 **0**。

- 订阅源／站点：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- L0Psec 分析的 macOS 后门样本（原样抄录）：
  - SHA-256 `2646172219515a647256f2d9a508614984e8d8ada242a503e88fd2ff531ff0cd`（加载器，1 个 VT 检出）
  - SHA-256 `ef92e794624c3ce909ce34ebd7f2277081fc58a7e28c9be092fcab39873df97e`（内嵌 dylib，VT Dropped Files，当时未检出）
  - C2 IPv4 `196.251.122\.187`（原文已做 defang，照抄；经 WebSocket 通信）
  - 来源：https://x.com/L0Psec/status/2130775650965377029 、https://x.com/L0Psec/status/2130775655029911983
- 狩猎提示（非 IoC）：NemesIIS——w3wp.exe 异常子进程、w3wp.exe 拉起 vbc.exe；被入侵 IIS 主机轮换 ASP.NET machineKey。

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

- X（只读，内置公开读取工具；无写操作）：
  - Latest 搜索「(CVE OR POC OR exploit OR 0day) -is:retweet」：25 条，12-09 22:53～22:55 UTC（约 2 分钟）；relevancy 补搜 25 条（12-09 01:35～22:33 UTC）；英文限定 relevancy 25 条（12-08 23:01～12-09 22:07 UTC）；时段切片（start/end_time 4 段＋查询内 since/until 6 段＋1 段第二页）各只覆盖该段末尾约 2～4 分钟。CVE 组合计去重 326 条。
  - 工具搜索「github.com (C2 OR "red team" OR nuclei)」：Latest 1 条、relevancy 2 条。
  - 威胁搜索「("malware analysis" OR "threat report" OR "threat actor")」：Latest 25 条（20:51～22:36 UTC）、relevancy 25 条（00:34～22:35 UTC），去重 47 条。
  - LWiS List：https://x.com/i/lists/1239330068461244424 （3 屏 97＋92＋98 条，去重 287，窗内 277，12-08 21:59～12-09 22:48 UTC）
  - 各组合并去重 662 条，窗内 652 条。
- SecureFlow：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条；sf:id 未见 23，剔除 sfl 已收录 19 后新 4）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community （6 源 200，新 1）；blog 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 源 200，7 天新 1）；页面 https://secureflow.scope-sentry.top/all 、https://secureflow.scope-sentry.top/community 、https://secureflow.scope-sentry.top/blog
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （50 条；本窗口新 10；lastBuildDate Wed, 09 Dec 2026 22:30:00 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条；未见 egx 62 条，时间 12-07 23:02～12-08 13:54 UTC，无高信号）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land「Just moved」：https://www.nday.land/?since=48h （4 页，去重 155；不在 seen_ids 77：12-09 当日 72＝PAT 29／ANA 29／POC 11／KEV 3，另 12-08 23:00 UTC 后 ANA 1、较早置顶／旧变化 4；阶段按行内标记）
- XFeed 新开源：https://xfeed.ai/data.json （Cloudflare 403，换 UA＋Referer 仍 403）；入口 https://xfeed.ai/?kind=opensource （新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （curl --http1.1 200；快照 50 条，12-09 15:53:31～22:48:15 UTC，约 415 分钟；过筛高信号 0）
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/ （新简报 1）
- APP喵：https://www.appmiu.com/feed 、https://www.appmiu.com/feed?paged=2 、首页 https://www.appmiu.com/ （200；新 0／高信号 0）
- O站 OpenOrigin：全站 https://openorigin.link/feed.xml ＋板块源 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （10 个请求均 200）；可选板块 4 https://openorigin.link/feed.xml?section=4 （200）；首页 https://openorigin.link/ 。合并覆盖下限 id 939（12-08 13:57 UTC）。窗内 47 帖，高信号 0。
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 29／security 1）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1821；12-09 新增 6）
- 周末周刊：今日为周三，本期不加阮一峰周刊节（第 422 期已在 12-05 周六收录）。

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-09-x-security-digest.md`；本机 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-09-x-security-digest.md`。  
**验收**：采集通过（XFeed 403、nday 单条页 403、AI/TLDR 条目页 403、Seebug Paper 521、Meta／WhatsApp 公告页 400，均已如实记录；O站／资源雷达／APP喵 高信号 0 不计失败）；核验链接通过（主链接已用浏览器 UA 抽查，无 404；失败项保留并注明）；成稿结构齐全（周三版，无周末节）；box 落盘完成；本机拷贝完成，读回 50305 字节，md5 与 box 一致。
