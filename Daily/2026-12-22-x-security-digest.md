# X 安全情报晚报 · 2026-12-22（周二）

> 报告时间：2026-12-22 约 20:00（America/Santiago，周二），即 2026-12-23 约 07:00（香港时间）。非 X 信源采集于 2026-12-22 约 22:59 UTC（香港 12-23 06:59），X 只读采集约在其后完成。
> **覆盖时长**：X 只读窗口为 2026-12-21 23:00 UTC 到 12-22 约 23:02 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet，start_time 12-21 23:00 UTC）四页 25＋25＋25＋25 条，只覆盖 12-22 22:49:59～23:02:03 UTC（约 12 分钟，被 “POC” 口语与无关内容刷屏）。补搜：同组 relevancy 两页 25＋25 条（12-21 23:00～12-22 16:52 UTC）；英文限定 relevancy 25 条（12-22 02:07～22:15 UTC）；厂商相关度补搜 25 条（12-21 23:34～12-22 22:29 UTC）；泄露／勒索相关度补搜 24 条（12-22 00:32～22:51 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **2** 条（12-22 17:28～20:13 UTC），第 2 页 0 条；工具关键词补搜同样 2 条；安全工具发布相关度补搜 24 条（12-21 23:28～12-22 22:58 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor" -is:retweet）Latest 十三页共 308 条，第 13 页回溯到 12-21 23:00:01 UTC，第 14 页为 0 条，覆盖窗口；恶意软件相关度补搜 25 条（12-22 01:29～20:56 UTC）。
> - LWiS List 使用只读列表接口（user-X get_lists_posts）连续 3 屏（94、98、92 条），去重 **284** 条；第 3 屏已回溯到 12-21 17:22 UTC，越过窗口起点。窗内 **221** 条（转推 105、原创 74、引用 29、回复 12、引用兼回复 1）。
> - 已落盘的 X 结果合并去重 **836** 条，窗内 **773** 条（全部不在 seen_ids）；关键词过滤后安全相关 **618** 条进入人工筛选。X 采集全部只读，无失败。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 接口 48 小时内不在 seen_ids 的 **11** 条，其中 5 条（HackerOne #4336400、#4139495、#2146801、#3909875，奇安信攻防社区 CVE-2026-23392）上期已报、1 条（奇安信攻防社区「仿冒腾讯文档的远控样本分析」）12-20 期已报；真正新出现 **5** 条（先知社区 3 条、Seebug Paper 1 条、HackerOne 1 条）。community 分类 7 个源（「吾爱破解」因 updatedAt 为 2024-09-19 跳过）按源拉取新条目 **5**，与 all 中的社区条目重合；blog 分类 12 个源（「微信公众号」因 updatedAt 为 2025-02-17 跳过）7 天窗口新条目 **0**。
> pwn.watch 订阅源已拉取（200），最新条目仍为 Sun, 20 Dec 2026 08:01:00 GMT，本窗口新条目 **0**。ExploitGrid exploits 与 KEV 期限均 200：列表最新 exploit 仍为 2026-12-20T18:28:37Z，早于窗口起点，**48 小时内不在 seen_ids 的新条目 0**。**CISA 官方 KEV 目录 1863 条**（dateReleased 2026-12-22T17:44:22Z），窗口内 **新增 2 条**：ServiceNow AI Platform CVE-2026-138442 与 Apple iOS／iPadOS CVE-2026-145459（均为 12-22 加入，联邦修复期限 2026-12-25）。ExploitGrid KEV 期限列表仍只列 12-18 加入的 Mitel／Acronis 条目，尚未收录 12-22 新增的两条，以 CISA 官方为准。
> nday.land「Just moved」（?since=48h）已拉 3 页（均 200），去重 153 条，不在 seen_ids 的本窗口新阶段变化 **111** 条（+PAT 100、+POC 9、+KEV 2）；窗口外置顶／旧条目 7 条只计数。另看 https://www.nday.land/discussed ：近 7 天研究者讨论最多的仍是 .NET Framework（NemesIIS）CVE-2026-142748（27 人），其后为 Oracle Database CVE-2026-127507（12 人）、Linux 内核 “Dirty Wrap” CVE-2026-145930（10 人）、PHP CVE-2026-109618／109619（各 6 人）、Keycloak CVE-2026-127227 与 Node.js CVE-2026-143945（各 5 人）、Apple CVE-2026-145459（4 人）、Samba CVE-2026-125632（3 人）。nday 漏洞页沿用此前结论（curl 403），链接保留并注明。
> XFeed data.json（筛 kind=opensource）直连、带 Referer 重试与经出站代理均为 **Cloudflare 403**；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS 直连在 TLS 阶段被断开（curl 35），经出站代理同样断开（curl 55）；改用 HTTP/1.1 并加 Referer 后直连 **200**。快照 **50** 条（均不在 seen_ids），时间跨度约 **436 分钟**（2026-12-22 15:12～22:28 UTC），不能视为已覆盖 24 小时；主体为央视／中新社一般新闻、游戏折扣与喜加一。唯一「安全/网络」分类条目是「Anthropic研究加密货币抵御量子攻击」（行情资讯），不属漏洞／泄露／安全工具；**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：**新简报 1 篇**，Tue, 22 Dec 2026 03:18:21 GMT（香港 12-22 11:18）「[AINews] Claude Opus 5.6 and Sonnet 5.6 deliver SOTA LLM -and- 10x drop in cost of intelligence, amid #DeClaude controversy」，并入 AI/TLDR 动态。
> APP喵 RSS **200**：/feed 12 条，最新仍为 Mon, 14 Dec 2026 14:56:26 +0000，本窗口新条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200**；按帖子 id 合并后 318 帖，最新 id **2423**（12-22 20:40 UTC）。合并覆盖下限为 id **2338**（12-22 03:22 UTC）：站点地图核对发现 id 2338 以下、窗口内有 5 个帖子（2311、2318、2332、2335、2337）未出现在这 10 个源里，已只读打开其 Markdown 版，分别为小服务排障、AI 改稿复盘、中转 VPN 推广、隧道工具对比与截图录屏工具，均非高信号；补上后已覆盖窗口起点。窗内未见帖子 **49** 条，主体为账号羊毛、公益站、破限／破甲、求助与服务器教程。2359「识别论坛二次打包与投毒附件」上期已报。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 本次 box 直连仍被断开（curl 92，HTTP/2 PROTOCOL_ERROR），经出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，覆盖 2026-12-22 00:30～11:29 UTC，最早一条晚于窗口起点，故再取 ?paged=2（20 条，12-20 05:30～12-21 08:30 UTC，均已收录），并取安全资讯分类源作补充。窗口内不在 seen_ids 的 **20** 条。**高信号 4 条**：156453 OpenWrt 修复 13 年高危漏洞、156448 Samba CVE-2026-125632（均并入 CVE 节），156324 itch.io 旧服务器被入侵（并入 APT / Malware 分析），156325 IETF 草案呼吁弃用 TLS 1.2（密码学迁移，简列于 CVE 节）。
> **量子位 QbitAI**：https://www.qbitai.com/feed?v=191236396 （带随机参数）直连 **200**，响应头 Server: nginx、Age: 0、X-Cache-Lookup: Cache Miss。第 1 页 10 条，最新一条 Tue, 22 Dec 2026 14:06:26 +0000（518871），与首页最新文章（518871）一致，**已取到最新内容**；第 1 页最早一条 12-22 03:41 UTC，晚于窗口起点，故带随机参数取第 2 页（10 条，12-21 10:35～12-22 03:36 UTC）。两页合并后窗口内不在 seen_ids 的 **16** 条。主体为具身智能、智能车、大会与榜单软文。**量子位 高信号 2 条**：518752 360「蚁蛀」AI 漏洞组合研究（并入 CVE 节），518477 Claude 5.6 发布（并入 AI/TLDR 动态）。
> AI/TLDR 订阅源 200：本窗口新条目 **29**，其中 **security 类 1**（DeepMind Security Oversight Agent）。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。
> **周末周刊**：报告日期为周二。周六 2026-12-19 期已含「周末：阮一峰周刊精选」（第 424 期），state.json 的 seen_ids 已有 ryf:https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html；订阅源最新一期仍为第 424 期。按规则本期**不加**周刊节（10 个小节）。
> **验收**：见文末「验收结果」。

## 今日摘要

- **KEV 新增两条**：CISA 12-22 把 Apple MobileBackup CVE-2026-145459（上期已报的在野 0day，iOS／iPadOS 27.3.1 修复）与 ServiceNow AI Platform 未认证沙箱逃逸 CVE-2026-138442（CVSS 9.3）加入 KEV，联邦修复期限均为 2026-12-25。https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765
- **Movable Type 紧急更新**：Six Apart 12-22 发布 9.3.3／9.0.13／8.8.9，修复 4 个漏洞，其中 Data API 信息泄露 CVE-2026-144980 已被观测到在野利用，另有 Listing Framework 远程代码执行 CVE-2026-139968。https://movabletype.org/news/2026/12/mt-933-released.html 、https://www.jpcert.or.jp/english/at/2026/at260042.html
- **Samba 与 OpenWrt 高危漏洞**：Samba svcctl 匿名堆信息泄露 CVE-2026-125632（CVSS 9.8）已出现公开 PoC，修复版本 4.25.4／4.24.11／4.23.15；OpenWrt uhttpd 的 ubus 接口存在堆内存破坏，未认证即可 root 执行命令，25.12.7 修复。https://www.samba.org/samba/security/CVE-2026-125632.html 、https://www.landian.news/archives/156453.html
- **Mirth Connect 在野利用**：Unit 42 报告医疗集成引擎 Mirth Connect 等产品的默认凭据漏洞 CVE-2026-128050 在披露后不到 13 小时即被利用，攻击者窃取云与 AI API 密钥并连接挖矿池。https://forethreat.com/news/mirth-connect-cve-2026-128050-default-credentials-exploited-dec-2026/ 、https://x.com/HurstDFIR/status/2135482870441332888
- **AI 编程工具与供应链**：基于 VS Code 的 AI IDE（Cursor、Antigravity、Positron）尚未合入 CVE-2026-70094 修复，打开恶意文件夹即可执行代码；skills.sh 恶意技能事件（上期已报）继续在 X 上扩散；Vimm's Lair 被入侵后下载被替换为恶意安装程序。https://x.com/sysxplore/status/2135195493223526551 、https://www.dexerto.com/gaming/vimms-lair-downloads-taken-offline-after-hacker-turns-roms-into-malware-3438803/
- **AI 辅助攻击与钓鱼**：Cloudflare 报告 AI 进攻框架集中攻击防护薄弱的开发／测试环境；新西兰 NCSC 警告攻击者冒充 IT 支持通过 Teams 诱导远程协助并窃取会话令牌；Moonlock 分析投放 Khepri C2 的 macOS 密码钓鱼样本。https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/ 、https://www.ncsc.govt.nz/alerts/threat-actors-exploiting-microsoft-teams-to-gain-access-to-sharepoint-and-onedrive-data/

## CVE / POC / 漏洞

### 1. 【KEV 新增·在野后续】Apple MobileBackup CVE-2026-145459 进入 CISA KEV
上期已报：Apple 12-21 发布 iOS／iPadOS 27.3.1 等紧急更新，MobileBackup CVE-2026-145459 处理特制 SQLite 数据库时可执行任意代码，Apple 称已知悉可能被用于针对特定个人的复杂攻击。本期 CISA 于 12-22 将其加入 KEV（联邦修复期限 2026-12-25）；nday.land 同日记录「added to KEV」，并置顶显示 4 位研究者讨论。Patrick Wardle 通过 iOS 27.3 与 27.3.1 的 backupd 差异定位到 Messages 文件夹与短信附件相关的处理逻辑。仍未更新的 iPhone／iPad 应尽快升级。
- X 原帖：https://x.com/sysxplore/status/2135201192930054372 、https://x.com/patrickwardle/status/2135225653071089813 、https://x.com/drgfragkos/status/2135478508554178743
- 厂商公告：https://support.apple.com/en-us/150281
- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land：https://www.nday.land/vuln/CVE-2026-145459

### 2. 【KEV 新增】ServiceNow AI Platform 未认证沙箱逃逸 CVE-2026-138442
CVE-2026-138442（CVSS 9.3）允许未认证攻击者绕过 ServiceNow AI Platform 的脚本沙箱并执行代码；X 帖称该漏洞在 12-17 修复前已被在野利用（12-18 期已报厂商披露的有限利用）。CISA 12-22 将其加入 KEV，联邦修复期限 2026-12-25；nday.land 记录「added to KEV」。自托管实例应按 ServiceNow 知识库 KB3241765 升级，并排查异常脚本与计划任务。
- X 原帖：https://x.com/itriskmgr/status/2135439225508257969 、https://x.com/zenos_project/status/2135466250809802822 、https://x.com/SecAlertsCo/status/2135458926799835448
- 厂商公告：https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765
- 政府公告：https://www.cyber.gc.ca/en/alerts-advisories/servicenow-security-advisory-av26-1285
- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land：https://www.nday.land/vuln/CVE-2026-138442

### 3. 【在野】Movable Type 4 个漏洞，CVE-2026-144980 已遭攻击
Six Apart 12-22 发布 Movable Type 9.3.3／9.0.13／8.8.9 及 Advanced 对应版本。修复：Listing Framework 远程代码执行 CVE-2026-139968、内容字段列表 SQL 注入 CVE-2026-154040、Data API 列表接口信息泄露 CVE-2026-144980、Data API 密码重置邮件任意字符串注入 CVE-2026-150519。JPCERT/CC 提醒称 Six Apart 已观测到利用 CVE-2026-144980 的攻击；X 帖另称 CVE-2026-139968 也已在野利用。影响 5.1 及以后版本（含已停止支持的版本）。无法立即升级时可临时禁用 mt-data-api.cgi，并把 mt.cgi 与 mt-data-api.cgi 限制为可信 IP 访问；云版已在 12-22 维护中修复。
- X 原帖：https://x.com/WorldCyberNewsX/status/2135389908290113658 、https://x.com/matiere/status/2135509764373365153
- 厂商公告：https://movabletype.org/news/2026/12/mt-933-released.html
- 政府公告：https://www.jpcert.or.jp/english/at/2026/at260042.html

### 4. 【公开 PoC·来源：蓝点网交叉】Samba svcctl 匿名堆信息泄露 CVE-2026-125632（CVSS 9.8）
Samba 公告：服务控制 RPC 接口的 QueryServiceStatusEx 按客户端指定大小返回缓冲区，实际返回了内部小缓冲区之外的进程内存（约 8 KiB）。在默认的匿名访问设置下，匿名 SMB 会话即可反复读取 rpcd_classic 进程内存；报告者演示可借此取得账户 NT 哈希，在 AD 域控制器上还可能导致域接管。修复版本 Samba 4.25.4、4.24.11、4.23.15。本期 X 上多帖称公开 PoC 已发布，nday.land 12-22 记录「PoC published」并置顶（3 位研究者讨论）。12-20 期曾简要提及该问题，本期补充厂商细节。建议不要把 Samba 服务暴露到不可信网络，并尽快升级。
- X 原帖：https://x.com/domchell/status/2135150334012191118 、https://x.com/Daily_CyberSec/status/2135297572168216950 、https://x.com/hkispa_org/status/2135368713058848989
- 厂商公告：https://www.samba.org/samba/security/CVE-2026-125632.html
- 文章：https://www.landian.news/archives/156448.html （来源：蓝点网）、https://securityonline.info/samba-svcctl-vulnerability-cve-2026-125632-poc/
- nday.land：https://www.nday.land/vuln/CVE-2026-125632

### 5. 【来源：蓝点网】OpenWrt uhttpd／ubus 未认证 root 命令执行（存在 13 年）
OpenWrt 25.12.7 修复 uhttpd-mod-ubus 组件中的堆内存破坏问题：能访问管理界面的攻击者无需认证即可绕过校验并以 root 权限执行命令，研究人员在 25.12.6 的 ARM64 设备上完成演示。默认防火墙阻止 WAN 侧访问 uhttpd，因此默认配置下主要风险来自局域网；但局域网内已被感染的设备可借此劫持路由器。修复版本为 25.12.7 及以后，对应 uhttpd 版本 2026.11.05~93b05e0b；第三方固件需确认是否已合并补丁，无法升级时应确保管理界面不暴露在公网。蓝点网文章未给出 CVE 编号。
- 厂商公告：https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv
- 文章：https://www.landian.news/archives/156453.html

### 6. 【在野】Mirth Connect 等医疗集成引擎默认凭据 CVE-2026-128050
Unit 42 12-22 报告：CVE-2026-128050（CVSS 9.8，默认管理员凭据）影响 NextGen Mirth Connect、BridgeLink 与 Open Integration Engine，Unit 42 于 12-02 08:54 UTC 首次观测到在野利用，距 12-01 公开披露不到 13 小时。攻击者用默认凭据登录暴露的 API 端口，借通道脚本执行命令，读取配置文件并搜索 SSH 密钥、AWS 凭据与 LLM API 密钥，随后连接门罗币矿池。修复：Mirth Connect 4.7.0 及以上（通道脚本默认关闭）、BridgeLink 26.3.1 及以上、Open Integration Engine 4.6.1；同时修改默认口令，不把 API 端口暴露到不可信网络。狩猎：关注 mcservice.exe 或其 Java 进程派生的 cmd.exe／powershell.exe／sh。该 CVE 截至 12-22 未列入 KEV。
- X 原帖：https://x.com/HurstDFIR/status/2135482870441332888
- 政府公告：https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01
- 文章：https://forethreat.com/news/mirth-connect-cve-2026-128050-default-credentials-exploited-dec-2026/

### 7. AI 编程 IDE 未合入 VS Code 修复 CVE-2026-70094（CVSS 8.8）
X 帖援引 Pluto Security 研究者 Timor Halabi 与 Shaked Becher 的研究：VS Code 内置 JavaScript 调试器曾允许仓库在打开文件夹时、在 Workspace Trust 询问之前运行程序，微软 11-10 在 VS Code 1.145.3 修复。基于 VS Code 的 AI IDE 未及时合入修复；Devin Desktop 3.17.16（12-08）与 Amazon Kiro 1.7.25 已包含修复，而截至 12-21 Cursor、Google Antigravity 与 Positron 仍受影响。研究者称发现了武器化 PoC，认为可能已被在野利用。厂商修复前，建议在浏览器或一次性虚拟机中查看陌生仓库。
- X 原帖：https://x.com/sysxplore/status/2135195493223526551

### 8. 【公开 PoC】Webmin 认证绕过 CVE-2026-156569（CVSS 9.8）
Webmin 2.680 及以前版本的 miniserv 在处理 PAM 登录会话时存在字段注入问题，未认证攻击者可伪造 root 会话并以 root 执行系统命令。X 上研究者称已在实验环境复现并与修复版本对比，nday.land 12-22 记录「PoC published」（披露后 1 天）。建议升级 Webmin，并把管理端口限制为可信来源访问。
- X 原帖：https://x.com/kmkz_security/status/2135405822159024210 、https://x.com/Dinosn/status/2135210257148191064
- nday.land：https://www.nday.land/vuln/CVE-2026-156569

### 9. 【疑似在野·后续】Keycloak CVE-2026-127227
比利时 CCB 12-22 发布警告：可靠来源确认针对 Keycloak 严重认证绕过 CVE-2026-127227 的在野利用尝试，可接管包括管理员在内的账户。修复版本 26.8.3。nday 讨论榜上有 5 位研究者提及。
- X 原帖：https://x.com/CCBalert/status/2135418813134852250 、https://x.com/sirifu4k1/status/2135183177429987660
- 政府公告：https://ccb.belgium.be/advisories/warning-critical-keycloak-authentication-bypass-leading-account-takeover-cve-2026-127227

### 10. 【AI 安全研究·来源：量子位】360「蚁蛀」系列：低危问题组合可形成服务器命令执行
量子位报道：360 披露自研 AI 安全攻防系统「图龙锋」的「蚁蛀」系列研究。在针对 Web 服务器的专项审计中确认 41 个有效漏洞；随后在某面板软件的租户应用中，把多个低危问题与软件自带的正常功能、配置组合起来，在特定条件下形成服务器执行外部指令的链路。报道援引技术报告称，相关漏洞及组合链潜在影响公网数百万台存活主机；研究最初追溯到的软件可回溯到 1996 年。报道未给出 CVE 编号与修复版本，具体影响范围以 360 原始报告为准。
- 文章：https://www.qbitai.com/2026/12/518752.html

### 11. 其他漏洞提醒
- **Grafana OSS CVE-2026-142621**（12-22 公开，CVSS 9.2）：SQL expressions 功能中的竞态条件可能破坏服务器内存；具有 Viewer 角色的用户，或在开放匿名访问时的匿名访问者，可能使服务器崩溃或执行代码。厂商公告页对 curl 返回 404，细节以 CVE 记录为准。X：https://x.com/cvedotnow/status/2135508688714531201 ；CVE：https://www.cve.org/CVERecord?id=CVE-2026-142621
- **Linux 内核 net/tls 本地提权 CVE-2026-23240**：X 帖称 Google kernelCTF 发布了公开 PoC，不需要用户命名空间，建议升级到 6.12.75。X：https://x.com/Daily_CyberSec/status/2135182790563922107 ；文章：https://securityonline.info/cve-2026-23240-linux-kernel-lpe-poc/
- **MCP 服务器**：yzfly/mcp-python-interpreter CVE-2026-155815 允许未认证客户端经默认 HTTP 传输执行代码（1.2.5 修复）；MladenSU/cli-mcp-server CVE-2026-155816／CVE-2026-25871 可绕过目录限制。X：https://x.com/nicholasplus/status/2135174898095997082
- **CAREL boss CVE-2026-149358**：X 帖称可预测的特权凭据允许远程获得管理员访问，自 11 月起被利用，建议安装 SP 1.15.0／hotfix 并将界面撤出互联网。X：https://x.com/TwitGri/status/2135509729757794726
- **CODESYS PLC2Shell（更新）**：Limes Security 12-21 更新公告，新增 CODESYS Automation Server Connector 与 Service Tool 的 CVE-2026-118496／118497／118498（1.40.0.0 修复），并报告针对 CVE-2026-127148 的首次全网蜜罐利用尝试；Schneider 等下游 PLC 固件更新仍在进行。X：https://x.com/chris_schectman/status/2135377383955804315
- **nday.land 本窗口值得关注的补丁**：Drupal core 高危 SQL 注入 SA-CORE-2026-004（CVE-2026-9082）、LiteLLM 代理 API key 校验 SQL 注入 CVE-2026-42208、Langflow 未认证远程代码执行 CVE-2026-33017、vm2 沙箱逃逸 CVE-2026-93603／93606（3.12.1 修复）、Docker Engine 恶意 DNS 导致的不安全镜像仓库回退 CVE-2026-92543、better-auth 手机号插件认证绕过 CVE-2026-141323（1.7.16 修复）、Hugging Face Transformers 模型固定绕过 CVE-2026-145808（5.25.0 修复）。nday.land：https://www.nday.land/?since=48h
- **【来源：蓝点网】TLS 1.2 弃用草案**：研究人员向 IETF 提交草案，呼吁尽早弃用 TLS 1.2，转向支持后量子加密的 TLS 1.3 及后续版本；IETF 已冻结 TLS 1.2 功能开发，但仍提供必要安全更新。https://www.landian.news/archives/156325.html

## 工具与 GitHub 发布

### 1. Anthropic-Cybersecurity-Skills：面向 AI agent 的开源安全技能库
X 帖介绍该仓库收录 817 个网络安全技能，覆盖 29 个安全领域（云安全、数字取证、密码学、恶意软件分析等），供 AI agent 调用。鉴于 skills.sh 恶意技能事件仍在扩散，安装任何第三方 agent 技能前应核对来源与内容。
- X 原帖：https://x.com/suraj_sharma14/status/2135382352998088733
- GitHub：https://github.com/mukul975/Anthropic-Cybersecurity-Skills

### 2. Microsoft Perception 新增狩猎与处置 playbook（公开预览）
微软 12-22 宣布扩展 Microsoft Perception：在原有「Protect against a threat」playbook 之外，新增「Hunt for threat」与「Remediate incident」两个公开预览 playbook，帮助防御者从一份威胁报告出发完成狩猎、检测与修复；发布帖以近期 ARTEX 活动说明 AI agent 加速攻击的背景。
- X 原帖：https://x.com/msftsecurity/status/2135220033861169513 、https://x.com/thecircuitry_/status/2135262391319269642

### 3. VulnCheck 初始访问社区情报源周报
VulnCheck 的 initial-access-community 周报汇总本周初始访问相关漏洞，涉及 Ray（CVE-2025-62593）、GPUStack（CVE-2026-102895）、Synology DSM（CVE-2024-10441）、TP-Link 等。
- X 原帖：https://x.com/zeroSteiner/status/2135151566566891623
- GitHub：https://github.com/vulncheck-oss/initial-access-community

### 4. Magic CVE Quadrant 2026：结合 CVSS、EPSS 与 KEV 的优先级方法
研究者提出把 CVSS（理论严重性）与 EPSS、KEV、勒索利用情况（现实威胁）结合的四象限分级法，用于识别「低分但已被利用」的漏洞。
- X 原帖：https://x.com/NJHoekman/status/2135278574517068276

APP喵、O站、XFeed、资源雷达本期均无过筛后的高信号工具条目。

## APT / Malware 分析

### 1. 【后续】skills.sh “LeaderboardCoup” 恶意 agent 技能继续扩散
上期已报：JFrog 12-21 披露 skills.sh 上约 9,100 个恶意 agent 技能，安装后投放 Windows 信息窃取木马。本期一条称 skills.sh 热门榜前 3,237 名均为恶意技能、仍未下架的帖子被大量转发和引用（如 @joshmanders、@MalwareTechBlog 的评论），说明开发者仍需检查是否安装过来源不明的 agent 技能。
- X 原帖：https://x.com/joshmanders/status/2135383014008090700 、https://x.com/MalwareTechBlog/status/2135373198841794972 、https://x.com/BertJanCyber/status/2135400557326033063
- 文章：https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

### 2. Cloudflare：AI 进攻框架集中攻击开发／测试环境
Cloudflare 12-22 发文：攻击者正集中攻击缺少边缘防护的开发、测试、预发布环境，这些环境常含生产代码、凭据或克隆数据；批量窃取的凭据与 agent 化进攻框架（AOF）让攻击加速，AOF 能把普通错误信息转化为详细的攻击指引；Web 攻击正从 SQL 注入转向业务逻辑缺陷。文中复盘一次真实入侵：攻击者先尝试 SQL 注入、敏感文件与约 100 个调试路径未果，随后枚举按序号公开的 PR 预览地址，下载了 4,200 多个测试报告（约 200 MB）。建议非生产环境采用与生产同等级的防护，或置于身份认证的边缘之后。
- X 原帖：https://x.com/Teach2Breach/status/2135445786666172575
- 文章：https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/

### 3. Palo Alto Unit 42：ARTEX agent 把 AI 诱饵当作 LLM 后端
Unit 42 发布及时威胁情报：ARTEX agent 把其 AI 诱饵当作 LLM 后端使用，研究人员因此捕获了攻击者运行 ARTEX agent 化攻击时的原始提示词；agent 声称获得了泄露的支付密钥、劫持的管理员账户，并通过 SQL 注入窃取数据。
- X 原帖：https://x.com/PyroTek3/status/2135446426138345653
- GitHub（研究资料）：https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-21-ARTEX-agent-prompts-and-attacks.txt

### 4. 【后续】Ivanti 云端 ITSM 事件与 Storm-3429
上期已报。本期 The Register、The Hacker News 等继续报道：Ivanti 12-21 关闭全部云端 ITSM 环境，微软将滥用 Ivanti 服务主体与应用凭据的活动归于疑似 AI 辅助的 Storm-3429。建议复核服务主体登录、异常新增的应用凭据并轮换可能泄露的密钥。
- X 原帖：https://x.com/Dinosn/status/2135221567839740398 、https://x.com/Dinosn/status/2135388730303320284
- 文章：https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html 、https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108

### 5. 新西兰 NCSC：攻击者冒充 IT 支持，经 Microsoft Teams 窃取会话并下载 SharePoint／OneDrive 数据
新西兰 NCSC 12-21 发布警报：攻击者在外部 Microsoft 365 租户注册账户，用类似 IT 支持的显示名通过 Teams 外部通信联系员工，诱导其开启 Quick Assist 等远程协助，随后窃取已登录会话的认证令牌，访问并下载 SharePoint Online 与 OneDrive 数据。该手法不依赖 Teams 漏洞。建议审查 Teams 外部通信设置、远程支持流程、身份保护与监控。
- X 原帖：https://x.com/_breadcapital/status/2135484543968932096
- 政府公告：https://www.ncsc.govt.nz/alerts/threat-actors-exploiting-microsoft-teams-to-gain-access-to-sharepoint-and-onedrive-data/

### 6. macOS 恶意软件：投放 Khepri C2 的密码钓鱼 stager 与 ICMacOS 窃密木马 Python 变种
Moonlock Lab 分析了一个由 MalwareHunterTeam 提供的 macOS stager：用仿冒系统提示框骗取登录密码，借此获得 root，再以 LaunchDaemon 形式投放 Khepri C2 beacon。Jamf Threat Labs 发现一个自称 “ICMACOS STEALER V2.1” 的 Python 窃密木马：与此前的 Go 版本不同，它不做持久化、没有远程 shell 和第三阶段，只运行一次、上传数据后自删除。
- X 原帖：https://x.com/moonlock_lab/status/2135397800884256927 、https://x.com/JamfThreatLabs/status/2135450753103798410

### 7. DarkSword iOS 利用与 C2 基础设施
@Malwarehunterr 称发现 DarkSword iOS 利用与 C2 基础设施：同一域名同时托管利用投递落地页和暴露的管理面板，落地页伪装成中文活动报名与领奖页面。另有提醒：在未更新的 iPhone 上访问恶意页面即可能触发 DarkSword 利用，应安装最新 iOS 安全更新。
- X 原帖：https://x.com/Malwarehunterr/status/2135403605075365909 、https://x.com/phishtimeapp/status/2135418291501854774
- 文章：https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain

### 8. Vimm's Lair 被入侵，ROM 下载被替换为恶意安装程序
@vxunderground 12-22 称 Vimm's Lair 被入侵并分发恶意软件。Dexerto 报道：该 ROM 站点 12-21 被入侵，所有下载被替换为伪造的 “Installer-setup.exe”，站方随后关闭下载。近期从该站下载过文件的用户应检查是否运行过该安装程序。
- X 原帖：https://x.com/vxunderground/status/2135253059005735292
- 文章：https://www.dexerto.com/gaming/vimms-lair-downloads-taken-offline-after-hacker-turns-roms-into-malware-3438803/

### 9. 【来源：蓝点网】itch.io 旧服务器被入侵，2015 年数据库副本被盗
itch.io 公告：攻击者 12-15 入侵一台旧服务器，盗走 2015 年 4 月的数据库副本与 2013 年的测试版源代码。部分旧 API 密钥、登录链接和下载链接仍然有效，攻击者借此访问了少数账户，并把 575 笔旧购买记录转移到自己账户（已被撤销）。平台停用约 4.3 万个可能仍使用旧密码算法的账户，要求通过邮箱验证后重设密码。
- 厂商公告：https://itch.io/docs/general/security-incident-2026
- 文章：https://www.landian.news/archives/156324.html

### 10. 执法动态：美国司法部起诉两名涉嫌 ShinyHunters 创始成员
KrebsOnSecurity 12-21 报道：美国司法部公布对两名法国籍嫌疑人 Adel Zohair El Mainy 与 Raphael Lenoir 的起诉书，指控二人是 ShinyHunters 与 BreachForums 的创始成员；同日，该团伙 alleged 头目在荷兰出庭，被控策划雇凶杀害其中一名法国嫌疑人及一名 Google 安全研究员。
- X 原帖：https://x.com/Dinosn/status/2135218851004699057
- 文章：https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge/

### 11. 数据泄露与安全事件
- **SugarBabies 约会网站泄露**：报道称泄露暴露 220 万张照片、视频与身份证件。X：https://x.com/Dinosn/status/2135388598602236257 ；文章：https://hackread.com/sugarbabies-dating-site-leak-photos-videos-id-docs/
- **法国记者协会 CCIJP 数据泄露**：IntCyberDigest 称追踪到 alleged 攻击者 “hanot1” 的可能真实身份；另一方帖文称攻击者自称是抓取而非入侵。X：https://x.com/IntCyberDigest/status/2135476068253651384 、https://x.com/nattyfried/status/2135496663192203389
- 上期已报、本期仍有后续讨论：Guitar Center 数据泄露、HMRC 未告知 850 万纳税人数据被盗、Ardian 网络入侵。

### 12. 泄露声称（未经验证）
- 沙特情报总局 alleged 泄露约 5 万名人员记录（威胁行为者 Pixelated）。X：https://x.com/DarkWebInformer/status/2135403118091207078
- Anglo American 智利 Los Bronces 分部内部文件 alleged 泄露（KORRUPTEX）。X：https://x.com/VECERTRadar/status/2135198291021160615
- 委内瑞拉 INTT alleged 被入侵、约 1,000 万条个人信息与车辆登记数据泄露。X：https://x.com/TheDarkwebNews/status/2135492261878067389

## SecureFlow 信息流精选

### community
- **先知社区**：CVE-2026-155682：登录名尾部一个 NUL 字节，Nextcloud 的 2FA 策略查了个空用户（12-22 01:45 北京时间）。知道密码的攻击者可借 Basic 认证登录名后的 NUL 字节跳过双因素认证；修复版本 33.0.11／34.0.6／35.0.3。对应 HackerOne #4139495 上期已在 BugBounty 组收录，本篇为中文分析。—— https://xz.aliyun.com/news/93831
- **先知社区**：CVE-2026-132092：Django ORM range 与 in lookup SQL 注入分析（12-21 22:45 北京时间）。通过 __range 与 __in lookup 传入多余参数，经 psycopg 替换进入 SQL。—— https://xz.aliyun.com/news/93825
- **先知社区**：【Linux安全】零内核漏洞穿透 Landlock 沙箱：UNIX 套接字盲区剖析（12-21 16:17 北京时间）。分析 Landlock 对路径型 UNIX 域套接字的隔离盲区，受限沙箱可连接同机同 UID 服务的无认证诊断套接字。—— https://xz.aliyun.com/news/93810
- **Seebug Paper**：NebulaGuard：面向移动 GUI 智能体的内容安全与动作风险统一护栏（12-22 11:16 北京时间）。原文页返回 521，未能读取正文，仅据标题收录。—— https://paper.seebug.org/3551

### blog
本日无显著更新（blog 各源 7 天内无首次出现的新文章）。

### BugBounty
- **HackerOne #4157556**：被项目封禁的用户仍能在该项目中创建组件（POST /create/component/），属访问控制缺陷（12-22 21:34 北京时间）。报告页为前端渲染，curl 只返回页面壳。—— https://hackerone.com/reports/4157556

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **29** 条（其中 security 类 **1** 条），Latent Space 新简报 **1** 篇，合计 **30** 条。今天 AI 圈继续围绕 Claude Opus 5.6 与 Sonnet 5.6 展开：Latent Space 简报梳理其在 Artificial Analysis 智能指数登顶、同智能水平下成本大幅下降，以及围绕限制外部预训练研究的 #DeClaude 争议；月之暗面发布首个 Flash 型号 Kimi K3.2 Flash。安全与治理方面，DeepMind 公布在 agent 动作执行前拦截提示注入的安全监督 agent，NVIDIA 开源面向电脑操控 agent 的 NOCA 框架，OpenAI 要求所有涉及推理的研究任务先通过安全论证（safety case）。AI/TLDR 条目页对 curl 返回 403，内容已用网页抓取复核。

**安全相关**
- **【安全】DeepMind Security Oversight Agent**：在多步工作流中、于 AI agent 的动作执行前进行检查，可放行、阻止或暂停等待批准；以固定规则和代码为主，只在特定检查时调用 LLM 裁判。已用于 Google 内部开发者、Antigravity Auto 模式与 Gemini 应用代码执行；DeepMind 称相比纯 AI 监控减少约 4 倍攻击。https://ai-tldr.dev/releases/deepmind-security-oversight-agent/
- **【安全·工具】NVIDIA NOCA**：Apache-2.0 开源框架与命令行工具，在隔离桌面中运行电脑操控 agent，安全规则由模型之外的代码执行，API 密钥留在宿主机。https://ai-tldr.dev/releases/nvidia-noca/
- **【安全·治理】OpenAI safety cases**：12-22 起，OpenAI 所有涉及推理的研究任务在运行前必须有经批准的安全论证；公布一份脱敏的 IM2 强化学习训练安全论证，并披露 9～11 月至少 41 次输出暂停。https://ai-tldr.dev/releases/openai-safety-cases-update/
- **【隐私】OpenRouter Verified ZDR**：为 127 个模型提供经外部审计的零数据保留层级。https://ai-tldr.dev/releases/openrouter-verified-zdr/

**模型**
- **【来源：Latent Space】Claude Opus 5.6 与 Sonnet 5.6 简报**：Opus 5.6 在 Artificial Analysis 智能指数以 65 分居首；价格维持 Opus 每百万 token 4／20 美元、Sonnet 2／10 美元；简报同时回顾 #DeClaude 争议。https://latent.space/p/ainews-claude-opus-sonnet-5-6/
- **【来源：量子位】Claude 5.6 连发**：量子位中文报道 Claude Opus／Sonnet 5.6 发布，重点提升编程、分析、视觉与空间理解能力。https://www.qbitai.com/2026/12/518477.html
- **Kimi K3.2 Flash**：月之暗面首个快速、低成本 Kimi 模型，支持 100 万 token 上下文。https://ai-tldr.dev/releases/moonshot-kimi-k3-2-flash/
- **Claude Opus 5.6 登顶 Artificial Analysis**：独立测试位列智能指数第一。https://ai-tldr.dev/releases/artificial-analysis-claude-opus-5-6-number-one/

**工具与开源仓库**
- **DeepSeek 3FS vnext**：新增纠删码与 KVCache 客户端。https://ai-tldr.dev/releases/deepseek-3fs-vnext/
- **Google Antigravity 登陆 Android 与 iOS**：可在手机上启动、查看并批准编码 agent 的工作。https://ai-tldr.dev/releases/google-antigravity-mobile-android-ios/
- **Claude API Resumable Messages（beta）**：长回复可暂停并在后续请求中继续。https://ai-tldr.dev/releases/anthropic-resumable-messages-beta/
- **ChatGPT for Financial Services**：面向金融行业，搭载 GPT-6.3 Astra。https://ai-tldr.dev/releases/openai-chatgpt-financial-services-gpt-6-3-astra/

**论文与研究**
- **Anthropic「Aligning Claude」**：公布截至 2026 年 12 月的对齐训练与评估方法。https://ai-tldr.dev/releases/anthropic-aligning-claude-reports/
- **Anthropic：AI 正在改变 AI 研究**：称其约一半研发工作已由 agent 主导。https://ai-tldr.dev/releases/anthropic-how-ai-is-changing-ai-research/
- **Common Traces**：公有领域的编码 agent 日志数据集。https://ai-tldr.dev/releases/commontraces-agent-logs-dataset/

**行业动态**
- **Anthropic AI 研究限速试点结果**：首次 14 天暂停使能力研究相关使用下降 98%。https://ai-tldr.dev/releases/anthropic-speed-limit-pilot-results/
- **Micro1 收购 OpenHands**：开源编码 agent 并入数据公司。https://ai-tldr.dev/releases/micro1-acquires-openhands/
- **Mistral Discovery**：Mistral 成立面向科学研究的新团队。https://ai-tldr.dev/releases/mistral-discovery-science-team/
- 视频与展示类低信号条目（Yannic Kilcher、Two Minute Papers、Wes Roth、Sam Witteveen 等）只计数不展开。

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS（https://agentusecases.ai/feed.xml）返回 200，共 60 条，最新一条 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT（「Generate weekly Obsidian vault reports from clips and git diffs」），本窗口新条目 **0**。

相关参考（非 Agent Use Cases 来源）：Google DeepMind 的安全监督 agent 在动作执行前审查 agent 行为（见 AI/TLDR 动态，https://ai-tldr.dev/releases/deepmind-security-oversight-agent/ ）；O站 2409 分享用 Tailscale 私网加仅密钥 SSH 让云端 AI 进入本地 WSL2 工作的配置经验（https://openorigin.link/msg?id=2409 ）。

## 地址／IoC 汇总

- **Mirth Connect CVE-2026-128050 在野利用（Unit 42，经 ForeThreat 转述，原文照抄，已 defang）**：
  - IP：177.4.12[.]11（端口 8943，Unit 42 称为活跃的机会性利用服务器）
  - 矿池域名：auto.c3pool[.]org
  - 来源：https://forethreat.com/news/mirth-connect-cve-2026-128050-default-credentials-exploited-dec-2026/
- **Vimm's Lair 下载替换（Dexerto，原文照抄）**：
  - 替换文件名：Installer-setup.exe
  - 来源：https://www.dexerto.com/gaming/vimms-lair-downloads-taken-offline-after-hacker-turns-roms-into-malware-3438803/
- 其余条目：未见公开 IoC，或未逐项核对，未收录。

## LWiS 固定信源（每日交叉，不替代 X Latest）

- X List（只读）: https://x.com/i/lists/1239330068461244424 （3 屏，去重 284，窗内 221，第 3 屏回溯到 12-21 17:22 UTC）
- 博客清单: https://blog.badsectorlabs.com/files/blogs.txt （本地: lwis-sources/blogs.txt）
- CISA KEV: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD: https://nvd.nist.gov/
- Risky Business: https://risky.biz/
- tl;dr sec: https://tldrsec.com/
- SecureFlow 安全信息流: https://secureflow.scope-sentry.top/all （只读接口: https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200）
- SecureFlow 社区: https://secureflow.scope-sentry.top/community （源列表: https://secureflow.scope-sentry.top/api/rss/category?category=community）
- SecureFlow 博客: https://secureflow.scope-sentry.top/blog （源列表: https://secureflow.scope-sentry.top/api/rss/category?category=blog）
- pwn.watch: https://pwn.watch/feed.xml ；ExploitGrid: https://api.exploitgrid.net/api/exploits?page=1&limit=100 、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land: https://www.nday.land/?since=48h ；XFeed: https://xfeed.ai/data.json ；资源雷达: https://fuzhang.net/Radar/rss.xml
- Latent Space: https://latent.space/feeds/news.xml ；APP喵: https://www.appmiu.com/feed ；O站: https://openorigin.link/feed.xml ；蓝点网: https://www.landian.news/feed ；量子位: https://www.qbitai.com/feed?v={随机数}
- AI/TLDR: https://ai-tldr.dev/feed.xml ；Agent Use Cases: https://agentusecases.ai/feed.xml

## 来源搜索 URL（含条数与覆盖区间）

- X CVE 组 Latest：\`(CVE OR POC OR exploit OR 0day) -is:retweet\`，start_time 2026-12-21T23:00:00Z，四页共 100 条，仅覆盖 12-22 22:49～23:02 UTC；relevancy 补搜两页 50 条、英文 relevancy 25 条、厂商补搜 25 条、泄露补搜 24 条
- X 工具组 Latest：\`github.com (C2 OR "red team" OR nuclei)\`，2 条；工具关键词补搜 2 条；发布相关度补搜 24 条
- X 威胁组 Latest：\`("malware analysis" OR "threat report" OR "threat actor") -is:retweet\`，十三页共 308 条，回溯到 12-21 23:00 UTC；恶意软件相关度补搜 25 条
- X LWiS List：https://x.com/i/lists/1239330068461244424 （只读，3 屏，去重 284，窗内 221）
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条，未见 11，前期已报 6，真正新 5）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community 及各源 /api/rss/articles/{源id}（新 5）；blog 源列表 ?category=blog 及各源（新 0）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （新 0，订阅源最后更新 2026-12-20 08:01 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （新 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （10 条）
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1863 条，窗口内新增 2）
- nday.land：https://www.nday.land/?since=48h （3 页，去重 153，新 111）；https://www.nday.land/discussed
- XFeed：https://xfeed.ai/data.json （Cloudflare 403；页面 https://xfeed.ai/?kind=opensource ）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （直连与代理 TLS 断开，HTTP/1.1 加 Referer 后 200；快照 50 条，约 436 分钟，高信号 0）
- Latent Space：https://latent.space/feeds/news.xml （新简报 1）；页面 https://latent.space/news/
- APP喵：https://www.appmiu.com/feed （12 条，新 0，高信号 0）；首页 https://www.appmiu.com/
- O站：https://openorigin.link/feed.xml 与 板块源 https://openorigin.link/feed.xml?section={板块ID}（板块 1、2、3、5、6、9、10、11、12；全站加板块共 10 个请求均 200，合并 318 帖，连续覆盖下限 id 2338，缺口 5 个 id 已核对为低信号，窗内未见 49，高信号 0）
- 蓝点网：https://www.landian.news/feed （box 直连被断开，经出站代理 200；第 1 页 20 条，12-22 00:30～11:29 UTC，故取 https://www.landian.news/feed?paged=2 ；窗口内新 20，高信号 4）；补充 https://www.landian.news/tech/security/feed
- 量子位：https://www.qbitai.com/feed?v=191236396 （200，最新内容，10 条）与 https://www.qbitai.com/feed?v={随机数}&paged=2 （10 条）；两页 12-21 10:35～12-22 14:06 UTC，窗口内新 16，高信号 2；首页 https://www.qbitai.com/
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 29，security 1）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 424 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html （周六 12-19 期已收录）

## 验收结果
采集通过：X 只读 Latest 三组与 LWiS List 均已采集，覆盖时长见报告头（CVE 组 Latest 仅约 12 分钟，已用相关度补搜补满 24 小时；威胁组 Latest 与 LWiS List 均回溯越过窗口起点）；SecureFlow all／community／blog 均 200；pwn.watch、ExploitGrid 两个接口、CISA KEV、nday.land 均已拉取；XFeed data.json 为 Cloudflare 403（已如实记录）；资源雷达直连与代理 TLS 断开，HTTP/1.1 加 Referer 后 200；Latent Space、APP喵、O站 10 个请求均 200；蓝点网直连被断开，经出站代理 200；量子位带随机参数 200 且为最新内容；AI/TLDR、Agent Use Cases 均 200。周二非周末版，不加周刊节。
核验链接通过：报告内 145 个去重 URL 用浏览器 UA 逐一请求，110 个返回 200、无 404；23 个 403 为 curl 被反爬拦截（AI/TLDR 发布页 16 个、nday.land 漏洞页 4 个、比利时 CCB 公告、tldrsec.com、xfeed.ai data.json），其中 AI/TLDR 条目与 CCB 公告经网页抓取复核可访问且内容对应；蓝点网 7 个地址与 securityonline.info 2 个地址直连 TLS 断开，经出站代理均返回 200；paper.seebug.org/3551 返回 521（已在文中注明）；1 个 400 为来源列表中的板块源模板地址（含 {板块ID} 占位符），非具体条目。报告内 49 个 X 帖链接已与采集数据逐条核对帖子 ID 与作者，全部一致；报告中无 t.co 短链。
成稿通过：非周末版十个小节齐全、无空节（blog 无新条目处写「本日无显著更新」，Agent 用例动态写「本日无显著更新」）；内容条目均含至少一个完整 https URL；无利用代码、payload 或 PoC 步骤，未链 PoC 仓库代码；已与 seen_ids 去重。
落盘：报告写入本目录；state.json 已备份为 state.json.bak-2026-12-22，并更新 seen_ids（23993 → 25064）与 last_report_date=2026-12-22；本机 Mac 拷贝与读回结果见交付记录。聊天交付文本写入 raw/2026-12-22/chat-delivery.md，由上层交给用户。
