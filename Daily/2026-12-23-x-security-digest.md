# X 安全情报晚报 · 2026-12-23（周三）

> 报告时间：2026-12-23 约 20:00（America/Santiago，周三），即 2026-12-24 约 07:00（香港时间）。非 X 信源采集于 2026-12-23 约 22:52 UTC（香港 12-24 06:52），X 只读采集约在其后完成。
> **覆盖时长**：X 只读窗口为 2026-12-22 23:00 UTC 到 12-23 约 22:53 UTC（约 24 小时），接续上期窗口终点（12-22 约 23:02 UTC）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet，start_time 12-22 23:00 UTC）六页共 150 条，只覆盖 12-23 22:30:13～22:53:12 UTC（约 23 分钟，被自动 CVE 帖与无关内容刷屏）。补搜：同组 relevancy 两页 25＋25 条（12-22 23:00～12-23 22:09 UTC）；英文限定 relevancy 两页 25＋25 条（12-22 23:04～12-23 22:09 UTC）；厂商相关度补搜两页 25＋25 条（12-22 23:02～12-23 22:09 UTC）；泄露／勒索相关度补搜两页 25＋25 条（12-22 23:20～12-23 22:47 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **3** 条（12-23 03:05～17:42 UTC），第 2 页 0 条；安全工具发布相关度补搜 18 条（12-22 23:27～12-23 22:39 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor" -is:retweet）Latest 十三页共 316 条，第 13 页回溯到 12-22 23:07:10 UTC，第 14 页为 0 条，覆盖窗口；恶意软件相关度补搜两页 25＋25 条（12-22 23:00～12-23 19:11 UTC）。
> - LWiS List 使用只读列表接口（user-X get_lists_posts）连续 3 屏（93、93、95 条），去重 **281** 条；第 3 屏已回溯到 12-22 16:35 UTC，越过窗口起点。窗内 **220** 条（转推 111、原创 64、引用 22、回复 22、引用兼回复 1）。
> - 已落盘的 X 结果合并去重 **965** 条，窗内 **904** 条（其中 2 条恰在窗口起点、已在 seen_ids，其余 902 条未见）；关键词过滤后安全相关 **730** 条进入人工筛选。X 采集全部只读，无失败；途中两次触及每分钟 30 次读取限额，等待后继续，未影响覆盖。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 接口 48 小时内不在 seen_ids 的 **11** 条，其中 3 条（HackerOne #4157556、Seebug Paper 3551、奇安信攻防社区「仿冒腾讯文档的远控样本分析」）上期已报；真正新出现 **8** 条（HackerOne 5 条、InfoSec Write-ups 2 条、Seebug Paper 1 条）。community 分类 7 个源（「吾爱破解」因 updatedAt 为 2024-09-19 跳过）按源拉取新条目 **3**，与 all 中的社区条目重合；blog 分类 12 个源（「微信公众号」因 updatedAt 为 2025-02-17 跳过）7 天窗口新条目 **0**。
> pwn.watch 订阅源已拉取（200），最新条目仍为 Sun, 20 Dec 2026 08:01:00 GMT，本窗口新条目 **0**。ExploitGrid exploits 与 KEV 期限均 200：列表最新 exploit 为 2026-12-22T19:50:21Z，早于窗口起点，**本窗口新 exploit 0**（48 小时内不在 seen_ids 的旧条目 57 条只计数）。**CISA 官方 KEV 目录 1867 条**（dateReleased 2026-12-23T17:48:01Z），窗口内 **新增 4 条**：Six Apart Movable Type CVE-2026-125615 与 CVE-2026-144980、Quantum CatDV Server CVE-2026-156441 与 CVE-2026-156442（均为 12-23 加入，联邦修复期限 2026-12-26）。ExploitGrid KEV 期限列表本次已收录这 4 条，与 CISA 一致。
> nday.land「Just moved」（?since=48h）已拉 5 页（均 200），去重 210 条，不在 seen_ids 的本窗口新阶段变化 **93** 条（+PAT 74、+POC 15、+KEV 3、+ANA 1）；窗口外置顶／旧条目 7 条只计数。另看 https://www.nday.land/discussed ：近 7 天研究者讨论最多的是 .NET Framework（NemesIIS）CVE-2026-142748，其后为 Linux 内核 “Dirty Wrap” CVE-2026-145930、Node.js CVE-2026-143945、Apple CVE-2026-145459、Apple BoringSSL CVE-2026-114015 等。nday 漏洞页沿用此前结论（curl 403），链接保留并注明。
> XFeed data.json（筛 kind=opensource）直连与带 Referer 重试均为 **Cloudflare 403**；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS 直连与 HTTP/1.1 首次尝试在 TLS 阶段被断开（curl 35），经出站代理 HTTP/2 超时（curl 28）；改经出站代理 HTTP/1.1 后 **200**。快照 **50** 条（均不在 seen_ids），时间跨度约 **464 分钟**（2026-12-23 14:37～22:21 UTC），不能视为已覆盖 24 小时；主体为央视／中新社一般新闻、游戏折扣与喜加一。**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：**新简报 1 篇**，Wed, 23 Dec 2026 07:44:11 GMT（香港 12-23 15:44）「[AINews] The $100M market for your company's data」，并入 AI/TLDR 动态。
> APP喵 RSS **200**：/feed 12 条，最新仍为 Mon, 14 Dec 2026 14:56:26 +0000，本窗口新条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200**；按帖子 id 合并后 314 帖，最新 id **2553**（12-23 22:50 UTC）。合并覆盖下限为 id **2456**（12-23 03:33 UTC）；站点地图核对发现 2380～2553 之间有 9 个 id 未出现在这 10 个源里，其中 5 个（2385、2403、2404、2406、2409）上期已收录，其余 4 个（2439、2445、2453、2455）已只读打开 Markdown 版，分别为备份恢复演练、给 AI 派活前写验收标准、自托管 Stirling-PDF、剪贴板历史工具注意事项，均非高信号；合并结果中早于 2456 的帖子已回溯到 12-22 窗口起点之前。窗内未见帖子 **54** 条（另 4 个缺口帖），主体为账号羊毛、公益中转、破限／破甲、求助与闲聊。**O站 高信号 1 条**：2530「给 Muse 装 4 个插件前，我先做了一轮审计」（插件权限与供应链审计经验，并入工具节）。
> **蓝点网**：https://www.landian.news/feed 本次 box 直连仍被断开（curl 92，HTTP/2 PROTOCOL_ERROR），经出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，覆盖 2026-12-22 08:00～12-23 08:00 UTC，最早一条早于窗口起点，已覆盖窗口；另取 ?paged=2（20 条）与安全资讯分类源作补充。窗口内不在 seen_ids 的 **15** 条。**高信号 6 条**：156469 Proxmox VE 控制台漏洞（并入 CVE 节），156470 W3C 内部系统被入侵、156471 ShinyHunters 成员被捕、156464 SafePay 声称窃取苹果内部资料、156468 skills.sh 恶意技能（均并入 APT / Malware 分析），156473 METR 评估 Anthropic 内部 agent 监督（并入 AI/TLDR 动态）。
> **量子位 QbitAI**：https://www.qbitai.com/feed?v=2792916428 （带随机参数）直连 **200**，响应头 Server: nginx、Age: 0、X-Cache-Lookup: Cache Miss。第 1 页 10 条，最新一条 Wed, 23 Dec 2026 14:10:35 +0000（519073），与首页最新文章（519073）一致，**已取到最新内容**；第 1 页最早一条 12-22 23:38 UTC，略晚于窗口起点 23:00 UTC，故带随机参数取第 2 页（10 条，最新 12-22 14:06 UTC，均已收录）。两页合并后窗口内不在 seen_ids 的 **10** 条。主体为具身智能、大会、厂商软文（「量子位的朋友们」3 条）与非安全科技新闻。**量子位 高信号 0 条**。
> AI/TLDR 订阅源 200：本窗口新条目 **11**，其中 **security 类 1**（Anthropic OSS Scanner 早期结果）。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。
> **周末周刊**：报告日期为周三。周六 2026-12-19 期已含「周末：阮一峰周刊精选」（第 424 期），state.json 的 seen_ids 已有 ryf:https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html；订阅源最新一期仍为第 424 期。按规则本期**不加**周刊节（10 个小节）。
> **验收**：见文末「验收结果」。

## 今日摘要

- **KEV 新增四条**：CISA 12-23 把 Six Apart Movable Type 的 mt-wizard.cgi 未认证命令注入 CVE-2026-125615（CVSS 9.8）与 Data API 信息泄露 CVE-2026-144980，以及 Quantum CatDV Server 的缺失认证 CVE-2026-156441 与 SQL 注入 CVE-2026-156442 加入 KEV，联邦修复期限均为 2026-12-26。https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://x.com/TheDailyScoop_1/status/2135818641987817934
- **Proxmox VE 控制台漏洞**：虚拟控制台组件 spiceterm／vncterm 存在内存处理问题，只拥有单个容器或虚拟机控制台权限的低权限用户可在宿主机以 root 执行命令；修复版本 spiceterm 3.4.3、vncterm 1.9.3（仅 Proxmox VE 9）。https://www.landian.news/archives/156469.html 、https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/
- **MongoDB Ops Manager 与 Grafana 严重漏洞**：MongoDB Ops Manager CVE-2026-155101（CVSS 9.8）允许未登录攻击者重设包括 Global Owner 在内的本地账户密码，截至报道时尚无公开修复版本；Grafana SQL expressions 竞态 CVE-2026-142621（CVSS 9.2）出现公开分析，修复版本包括 13.4.1 等。https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html 、https://x.com/alan_abud_22/status/2135868336814600361
- **苹果相关**：研究者 i0n1c 指出 BoringSSL 证书校验问题 CVE-2026-114015 也影响 AirDrop，可伪造发送方身份；SafePay 勒索团伙声称窃取苹果内部产品资料（声称，未经核实）。https://x.com/i0n1c/status/2135542582105325864 、https://www.landian.news/archives/156464.html
- **供应链与水坑**：Sansec 发现 DigiCert 与 Barnes & Noble 网站被植入信用卡窃取脚本（归因 QuickFetch）；iVerify 报告阿联酋、土耳其等地 9 个新闻网站曾投放 Coruna／DarkSword iOS 利用链；W3C 披露内部系统经 Nu HTML Checker 漏洞被入侵。https://x.com/WhisperingJack3/status/2135838524884824081 、https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html 、https://www.landian.news/archives/156470.html
- **AI 监督与 agent 供应链**：METR 发布对 Anthropic 内部 agent 监督体系的嵌入式评估，861 次模拟违规中没有一次被生产监控标记；skills.sh 恶意 agent 技能事件继续有中文报道。https://ai-tldr.dev/releases/metr-anthropic-control-alignment-assessment/ 、https://www.landian.news/archives/156468.html

## CVE / POC / 漏洞

### 1. 【KEV 新增】Movable Type 两条漏洞进入 CISA KEV（CVE-2026-125615、CVE-2026-144980）
上期已报 Movable Type 12-22 紧急更新。本期 CISA 于 12-23 将其中两条加入 KEV：mt-wizard.cgi 操作系统命令注入 CVE-2026-125615（未认证远程执行任意系统命令，X 帖称 CVSS 9.8），以及 Data API 列表接口信息泄露 CVE-2026-144980（JPCERT/CC 12-22 提醒已观测到利用）。联邦修复期限均为 2026-12-26。nday.land 与 ExploitGrid 的 KEV 期限列表均已记录。仍未升级的站点应尽快更新到 9.3.3／9.0.13／8.8.9 或对应 Advanced 版本。
- X 原帖：https://x.com/TheDailyScoop_1/status/2135818641987817934 、https://x.com/tochojouhou/status/2135868408130617830
- 厂商公告：https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html 、https://movabletype.org/news/2026/12/mt-933-released.html
- 政府公告：https://www.jpcert.or.jp/english/at/2026/at260042.html
- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land：https://www.nday.land/vuln/CVE-2026-125615 、https://www.nday.land/vuln/CVE-2026-144980

### 2. 【KEV 新增】Quantum CatDV Server 缺失认证与 SQL 注入（CVE-2026-156441、CVE-2026-156442）
CISA 12-23 将 Quantum CatDV Server 两条漏洞加入 KEV，联邦修复期限 2026-12-26。CVE-2026-156441 为关键功能缺失认证，未认证远程攻击者可创建用户账户（包括管理员账户）并借此登录应用；CVE-2026-156442 为 SQL 注入，高权限已认证用户可经网络影响应用的机密性与完整性。nday.land 记录两条「added to KEV」；ExploitGrid 列表中 12-22 已出现针对两者的扫描类仓库（只计数）。建议按 Quantum／Square Box 发布说明升级，并把 CatDV Server 管理界面限制在可信网络。
- X 原帖：https://x.com/TheDailyScoop_1/status/2135818641987817934 、https://x.com/threatpodium/status/2135852192208707672
- 厂商公告：https://www.quantum.com/en/service-support/downloads-and-firmware/catdv 、https://www.squarebox.com/download/ServerReleaseNotes.html
- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land：https://www.nday.land/vuln/CVE-2026-156441 、https://www.nday.land/vuln/CVE-2026-156442

### 3. 【来源：蓝点网】Proxmox VE 虚拟控制台漏洞，低权限用户可取得宿主机 root
Proxmox VE 发布安全更新，修复虚拟控制台组件中的多项问题。处理控制台连接的 spiceterm 与 vncterm 进程在宿主机上以 root 运行；攻击者若拥有某个容器或特定虚拟机的控制台权限，可借内存处理问题在宿主机以 root 执行命令，进而控制该节点上的所有虚拟机和 LXC 容器。研究人员已演示低权限用户取得节点控制权，细节暂未公开。X 帖称对应 CVE-2026-157312。修复版本：spiceterm 3.4.3、vncterm 1.9.3，仅面向 Proxmox VE 9；8.x 已结束支持、不会收到更新，建议升级到 9.x。更新后旧控制台会话会重新打开。
- X 原帖：https://x.com/akril/status/2135514945781440918 、https://x.com/Dinosn/status/2135619693247660425
- 厂商公告：https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/post-878896
- 文章：https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ 、https://www.landian.news/archives/156469.html （来源：蓝点网）、https://www.it-connect.fr/proxmox-ve-cve-2026-157312-console-acces-root/

### 4. MongoDB Ops Manager 未认证重设管理员密码 CVE-2026-155101（CVSS 9.8）
MongoDB 12-22 披露：Ops Manager 密码重设功能在处理 Unicode 大小写时存在不一致，名称只差大小写的「孪生」账户的重设令牌可以设置另一账户（包括权限最高的 Global Owner）的密码。影响允许新用户自行注册的安装（厂商称这是默认设置）；当前两个稳定下载版本 8.0.29 与 9.0.3 均在受影响范围内。截至 12-23 报道，厂商警报、CVE 记录与下载页均未给出修复版本。CISA 评估认为尚无已知利用，但攻击可被自动化。缓解建议：不需要开放注册时开启仅邀请注册（mms.user.invitationOnly=true，厂商未说明能否完全阻断），并审查审计日志中的密码重设事件。
- X 原帖：https://x.com/Dinosn/status/2135803167946281190 、https://x.com/ridvanyagli/status/2135868169801658661 、https://x.com/yousukezan/status/2135869706359992377
- 厂商公告：https://www.mongodb.com/resources/products/alerts
- CVE：https://www.cve.org/CVERecord?id=CVE-2026-155101
- 文章：https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html

### 5. 【公开分析】Grafana SQL expressions 竞态 CVE-2026-142621（CVSS 9.2）
上期已在「其他漏洞提醒」简列。本期 X 上出现复现分析：Grafana SQL expressions 功能中，分组查询里的递归 CTE 可触发 Go 数据竞态，破坏 Grafana 服务器进程内存；具有 Viewer 角色的用户，或开启匿名 Viewer 访问时的匿名访问者即可触发。SQL expressions 自 Grafana 13.1.0 起默认开启，更早版本仅在打开 sqlExpressions 开关时受影响。X 帖列出的修复版本包括 12.4.18、13.0.16、13.1.13、13.2.9、13.3.4 与 13.4.1；无法升级时可关闭 sqlExpressions 开关。复现者表示验证了内存破坏本身，未声称已实现代码执行。
- X 原帖：https://x.com/ZeroKaiLabs/status/2135512364695073204 、https://x.com/1dayexploit/status/2135685070493041071 、https://x.com/alan_abud_22/status/2135868336814600361
- CVE：https://www.cve.org/CVERecord?id=CVE-2026-142621 、https://nvd.nist.gov/vuln/detail/cve-2026-142621

### 6. Apple BoringSSL 证书校验 CVE-2026-114015：研究者称也影响 AirDrop
12-21 期已报 Apple 在 iOS／iPadOS 27.3.1 中修复 BoringSSL 证书校验问题 CVE-2026-114015（处于特权网络位置的攻击者可能截获通信）。本期研究者 @i0n1c 指出该问题也影响 AirDrop：可伪造发送方身份，使设备以为是自己发给自己的 PDF 而自动接收并打开。比利时 CCB 12-23 的警告提到该漏洞已有公开 PoC；nday 讨论榜上 CVE-2026-114015 有 4 位研究者提及。建议升级到 27.3.1 及对应版本。
- X 原帖：https://x.com/i0n1c/status/2135542582105325864 、https://x.com/CCBalert/status/2135860369809678782 、https://x.com/CyberStackorg/status/2135540608307528014
- 厂商公告：https://support.apple.com/en-us/150281
- 政府公告：https://ccb.belgium.be/advisories/warning-actively-exploited-vulnerability-apple-ios-and-ipados-and-certificate-validation
- nday.land：https://www.nday.land/vuln/CVE-2026-114015

### 7. 【后续】Apple MobileBackup CVE-2026-145459 与 ServiceNow CVE-2026-138442
前期已报。本期 nday.land 12-23 记录 Apple CVE-2026-145459「PoC published」，讨论榜显示 5 位研究者提及；研究者 @acheong08 发帖讨论该漏洞的利用难度。两条的联邦修复期限仍为 2026-12-25。
- X 原帖：https://x.com/acheong08/status/2135767690195202373 、https://x.com/g_security_scan/status/2135616282267410535
- 厂商公告：https://support.apple.com/en-us/150281 、https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765
- nday.land：https://www.nday.land/vuln/CVE-2026-145459

### 8. 其他漏洞提醒
- **Node.js 26 JSON.parse() CVE-2026-143945**（CVSS 9.8，前期已报）：本期 X 帖称披露三天后出现远程代码执行利用代码；DFIR_Radar 汇总称公开 PoC 可用单个请求使进程崩溃，代码执行需要特定条件，未观察到在野利用。修复版本 26.15.1。X：https://x.com/Dinosn/status/2135810881338429822 、https://x.com/DFIR_Radar/status/2135586768162283968 ；文章：https://hackread.com/node-js-rce-exploit-found-after-flaw-disclosure/ 、https://www.microsoft.com/en-us/security/blog/2026/12/22/defending-against-critical-json-parse-vulnerability-node-js/
- **IBM Verify Identity Access／Security Verify Access**：X 帖称修复 27 个缺陷（严重 5、高危 10），其中 CVE-2026-125351 可由未登录远程攻击者执行系统命令（CVSS 9.8）；修复版本 11.0.4 与 10.0.9.5，无临时缓解措施，更新前应把管理界面限制在可信网络。X：https://x.com/yousukezan/status/2135869090694869037 、https://x.com/yabetchi_iPhone/status/2135867657702551796
- **Adobe Experience Manager**：CVE-2026-121278（CVSS 9.9，路径遍历导致代码执行）与 AEM Forms CVE-2026-119015（CVSS 9.9，代码注入）；X 帖称 Adobe 本次共修复 44 个问题。X：https://x.com/Daily_CyberSec/status/2135582066817241588 、https://x.com/cvedotnew/status/2135531388262568255
- **Lucee 未认证远程代码执行 CVE-2026-157914**（CVSS 9.8）：X 帖称已有公开 exploit，修复版本 5.4.4.22／6.0.1.1；nday.land 12-23 记录「PoC published」。X：https://x.com/sotongshi/status/2135515165198360783 ；nday.land：https://www.nday.land/vuln/CVE-2026-157914
- **Linux 内核**：CVE-2026-23240（kTLS）X 帖称 PoC 公开、部分发行版尚未修复；TUN 驱动 CVE-2026-146388 在特定条件下可让本地非特权用户读取内核内存。X：https://x.com/securityLab_jp/status/2135869357540671717 、https://x.com/EnclaveRadar/status/2135865996380377457
- **TOTOLINK N350RT CVE-2026-158533**（CVSS 9.9）：栈缓冲区溢出，X 帖称 exploit 已公开，建议限制管理界面访问并关闭远程管理。X：https://x.com/sotongshi/status/2135867743991935015
- **nday.land 本窗口值得关注的阶段变化**：Zimbra 日历处理伪造 iCalendar 身份导致认证绕过 CVE-2026-93627／93628／93629（+POC）；Mirth Connect 默认凭据 CVE-2026-128050（+POC，上期已报在野利用）；Apache Kafka 在未配置 JWKS 地址时跳过 SASL/OAUTHBEARER JWT 签名校验 CVE-2026-110985（+PAT）；marimo 恶意笔记本经 PEP-723 元数据窃取 API key CVE-2026-67618（+PAT，0.23.15 修复）；OpenClaw 多项认证绕过与远程代码执行补丁（+PAT，2026.7.1／2026.8.1 修复）。nday.land：https://www.nday.land/?since=48h

## 工具与 GitHub 发布

### 1. ProjectDiscovery Neo desktop（邀请制测试）
ProjectDiscovery 发布 Neo desktop 邀请制测试版：在本机运行多个安全 agent，面向长时间运行与并行 agent，支持自带密钥、本地或私有模型，宣称可在编码过程中保护 Claude Code 与 Codex，附带开源安全插件与工具，本地优先并加密保存密钥。
- X 原帖：https://x.com/pdiscoveryio/status/2135794895663284563

### 2. CAAREA：面向 DFIR 的 Rust 取证分析工具
作者发布 CAAREA，面向数字取证与事件响应，提供命令行与图形界面，支持 60 多种 Windows／Linux 数据源与取证镜像、数据恢复（carving）、基于规则与统计的狩猎、进程树以及 GIF／MP4 导出。
- X 原帖：https://x.com/maxime_tz/status/2135853876288823307
- GitHub：https://github.com/jupyterj0nes/caarea

### 3. Pass-the-Device 研究资料：幻灯片、调查工具与检测规则
CODE BLUE 2026 演讲「Pass-the-Device」的资料已公开，包括中日英幻灯片、5 个调查工具，以及试验性的 Sigma／KQL 检测规则，讨论受侵害管理终端与设备信任绑定之间的差异，偏检测与防护。
- X 原帖：https://x.com/UK_Daniel_Card/status/2135679261742649751 （相关转推帖 https://x.com/StevoLowson/status/2135671445090926851 ）
- GitHub：https://github.com/crypt0p3g/pass-the-device

### 4. PANIX：Linux 持久化研究与检测工程工具
X 帖介绍 PANIX，一个可定制的 Linux 持久化工具，定位为安全研究与检测工程用途。防御方可据此检查常见持久化位置。
- X 原帖：https://x.com/Dinosn/status/2135668862116930020
- GitHub：https://github.com/Aegrah/PANIX

### 5. 【O站】给 Muse 装插件前的权限与供应链审计清单
O站帖子分享安装 agent 插件前的审计顺序：先看清单文件声明的工具、钩子、环境变量与目录访问范围；再看脚本是否下载远程代码直接执行、是否把日志或文件内容发往外部服务；安装前记录插件写入的配置位置与缓存目录，卸载后逐项核对，避免残留钩子继续运行。
- 文章：https://openorigin.link/msg?id=2530

### 6. CanaryWire 与 MCP 配置防护
X 帖介绍 CanaryWire v0.6.0 及 canarywire wrap，讨论安装前扫描无法发现会话中途被替换的 MCP 服务（rug pull），用于 mcp.json 配置防护。
- X 原帖：https://x.com/Alexriyp/status/2135725906039595331

APP喵、XFeed、资源雷达本期均无过筛后的高信号工具条目。

## APT / Malware 分析

### 1. 【供应链】DigiCert 与 Barnes & Noble 网站被植入信用卡窃取脚本
安全公司 Sansec 发现证书机构 DigiCert 的购物车结账页被植入信用卡窃取脚本（Magecart 类），客户的卡号、有效期与 CVV 可能泄露；Barnes & Noble 网站的脚本也被篡改。报道称相关活动被归因于 QuickFetch，该团伙至少自 6 月起活跃，此前攻击过 Gap、Lowe's、Fandango 与 Spectrum，10 月起转向供应链攻击。近期在 DigiCert 网站购买过的用户宜关注银行卡异常交易。
- X 原帖：https://x.com/Dinosn/status/2135614549172666573 、https://x.com/WhisperingJack3/status/2135838524884824081

### 2. 【水坑】新闻网站投放 Coruna／DarkSword iOS 利用链
The Hacker News 援引 iVerify：阿联酋、土耳其、阿根廷、委内瑞拉、尼日利亚、格鲁吉亚的 9 个新闻网站曾投放 Coruna 与 DarkSword 利用链，其中包括 Khaleej Times；11-28 至 12-10 期间，Khaleej Times 从其 CDN 加载的 37 个 JavaScript 文件都带有指向利用链跳转页的隐藏 iframe。最终载荷用于窃取短信、钥匙串密码与加密货币钱包；观测到的感染均针对 iOS 18.7.2 及更早版本。截至 12-12 注入代码已从所有受影响网站移除，但利用链服务器截至 12-22 仍在线。
- X 原帖：https://x.com/Dinosn/status/2135712496925442097
- 文章：https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html

### 3. 【后续】微软披露 Storm-3429 滥用 Ivanti 集成凭据的细节
前期已报。微软 12-22 发布技术博客：自 12-18 起调查该活动，Ivanti 确认存储客户共享凭据的数据库被访问并暂停云端 ITSM 环境。攻击者用客户的客户端密钥以 Ivanti 集成应用身份登录 Entra ID（无交互式登录与 MFA），经 Microsoft Graph 枚举用户、角色与应用，搜索邮箱中的密码与密钥；部分租户中还向其他应用添加客户端密钥与证书以维持访问，并在权限允许时获取存储账户密钥与 AKS 集群凭据。微软评估攻击者使用了 agent 化进攻框架自动化这些操作，并提醒受影响应用注册在客户自己的租户中，Ivanti 无法代为禁用或轮换。
- X 原帖：https://x.com/MsftSecIntel/status/2135582499140927625 、https://x.com/DFIR_Radar/status/2135511264575004738
- 文章：https://www.microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access/

### 4. 【来源：蓝点网】W3C 内部系统被入侵
W3C 发布安全报告：攻击者 12-19 利用公开 HTML 校验服务所用开源软件 Nu HTML Checker 的漏洞在服务器上执行命令，找到 SSH 密钥、密码等凭据，随后 32 小时内进入内部服务器、配置管理系统与内部代码仓库；12-20 W3C 收到非本组织创建 API 令牌的警告后发现攻击。被复制的内容包括加盐哈希保存的账号凭据目录、以成员记录为主的内部数据库、部分员工与董事会邮箱、内部文档与工单，以及源代码与配置。W3C 称不涉及个人用户数据；Nu HTML Checker 已发布安全公告与修复版本，使用者应升级。
- 文章：https://www.landian.news/archives/156470.html

### 5. 【来源：蓝点网】SafePay 声称窃取苹果内部产品资料（声称，未经核实）
勒索团伙 SafePay 在其泄露网站列出苹果，声称掌握苹果内部产品设计图纸、工程文档、工程师邮件及约 5,000 条内部工单记录。数据来源不明，报道推测可能与供应商有关。该团伙称联系苹果未果后公布部分样本，并称若苹果不在期限内联系将于 2027-01-14 公开完整数据。
- 文章：https://www.landian.news/archives/156464.html

### 6. 【来源：蓝点网】荷兰逮捕 ShinyHunters 相关嫌疑人
蓝点网报道：荷兰执法机构逮捕涉嫌参与 ShinyHunters 的 24 岁嫌疑人佩平·范德斯塔普；调查显示他曾试图在国外雇凶暗杀两名追踪该团伙的安全研究员，其中包括前谷歌安全研究员奥斯汀·拉森。报道称他在团伙中负责维护服务器并撰写勒索信。前期已报美国司法部对 ShinyHunters 相关人员的起诉。
- 文章：https://www.landian.news/archives/156471.html

### 7. 【后续·来源：蓝点网】skills.sh 恶意 agent 技能
前期已报 JFrog 披露的 skills.sh「LeaderboardCoup」。本期蓝点网报道：约 1 万个热门技能被投毒，恶意脚本最终安装信息窃取程序；平台安全扫描遗漏了不少恶意技能，部分恶意技能甚至被标记为安全，建议安装前先让 agent 只读分析。X 上也有日文帖提醒约 1 万个伪技能流入，并称最新样本执行后会覆盖自身脚本。
- X 原帖：https://x.com/hyu001225/status/2135572434237689894
- 文章：https://www.landian.news/archives/156468.html 、https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

### 8. 【后续】Vimm's Lair 投放样本分析
上期已报 Vimm's Lair 下载被替换为恶意安装程序。本期 @vxunderground 发布（自称不完整的）MopsStealer 分析：从该站分发的文件是第一阶段载荷，利用看似乱码的区段隐藏加密指令，逐步拼装内存中的加载器。
- X 原帖：https://x.com/vxunderground/status/2135686715897413912

### 9. 西班牙多家机构披露数据泄露
@H4ckmanac 汇总西班牙多起已确认事件：OnlyFans 通知西班牙用户 12-07 发生未授权访问；能源公司 Endesa Energía 因第三方电子签约服务商遭入侵，客户姓名、电话、邮箱与身份证号（DNI）被访问并外传；物流商 NACEX 的货运管理平台事件可能涉及姓名、证件号、地址等；银行 Cajamar 确认内部系统遭攻击、客户个人数据受影响，初步调查称银行数据未受影响；Fideltour 确认 12-22 内部商务管理系统遭未授权访问。另 Real Sociedad 确认会员数据在 11 月西甲相关攻击中泄露。
- X 原帖：https://x.com/H4ckmanac/status/2135664210252062831 、https://x.com/H4ckmanac/status/2135786227529855398 、https://x.com/H4ckmanac/status/2135696966772244966 、https://x.com/H4ckmanac/status/2135689653285986624 、https://x.com/H4ckmanac/status/2135785147597226406

### 10. 泄露声称与其他事件（部分未经验证）
- 多米尼加 UNPHU 大学 alleged 泄露约 29.5 万条学生与招生记录。X：https://x.com/DarkWebInformer/status/2135797158351643007
- 俄罗斯内务部 alleged 636 GB 数据库在地下论坛出售。X：https://x.com/TheDarkwebNews/status/2135820840205750339
- DarkForums 论坛 alleged 再次被入侵，约 16.6 万个账户与 19 万条私信泄露。X：https://x.com/DarkWebInformer/status/2135861201800462815
- 法国银行 Crédit Mutuel Arkéa 网络盗窃案：转推帖称巴黎检方估计损失约 2.35 亿美元，攻击经外部 IT 服务商进入。X：https://x.com/Dinosn/status/2135616057960194205
- 秘鲁 Interbank 确认 12-20 遭遇 AI 驱动的攻击尝试，已成功化解，期间暂停服务。X：https://x.com/H4ckmanac/status/2135748028258570348
- 法国记者协会 CCIJP 泄露事件后续：有帖称追踪到 alleged 攻击者的可能身份。X：https://x.com/winslow_1984/status/2135739510063579476

## SecureFlow 信息流精选

### community
- **Seebug Paper**：只揭示所需信息：面向开放金融中与 AI 智能体共享财务数据的同意网关（12-22 17:22 北京时间）。原文页对 curl 返回 521，未能读取正文，仅据标题收录。—— https://paper.seebug.org/3552
- **InfoSec Write-ups**：Blind OS Command Injection with Time Delays（12-23 18:24 北京时间）。关于用时间延迟发现盲命令注入的漏洞赏金文章。—— https://infosecwriteups.com/blind-os-command-injection-with-time-delays-35c0775044a0
- **InfoSec Write-ups**：From Password Reset to Account Takeover: The Ultimate Bug Bounty Checklist（12-23 17:54 北京时间）。密码重设流程导致账户接管的检查清单。—— https://infosecwriteups.com/from-password-reset-to-account-takeover-the-ultimate-bug-bounty-checklist-002ecefded54

### blog
本日无显著更新（blog 各源 7 天内无首次出现的新文章）。

### BugBounty
- **HackerOne #4195623**：Secrets API 在本地化 7.2 安装中用公开的翻译短语派生根密钥包装密钥（此前修复不完整）。—— https://hackerone.com/reports/4195623
- **HackerOne #3604109**：自定义 URL Scheme 处理程序授权不当。—— https://hackerone.com/reports/3604109
- **HackerOne #4029778**：邮件委托中，受托人可用所有者未委托账户的别名发信（aliasId 未校验）。—— https://hackerone.com/reports/4029778
- **HackerOne #4124927**：Nextcloud DAV 分页令牌在不同已认证用户之间重放缓存的资源属性。—— https://hackerone.com/reports/4124927
- **HackerOne #4084798**：MariaDB Node.js 连接器在会话使用 NO_BACKSLASH_ESCAPES 时 Pool.escape() 存在 SQL 注入。—— https://hackerone.com/reports/4084798

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **11** 条（其中 security 类 **1** 条），Latent Space 新简报 **1** 篇，合计 **12** 条。今天 AI 圈的焦点之一是训练数据市场：Latent Space 简报以 micro1 以超过 1 亿美元收购 OpenHands 为例，讨论初创公司代码库与内部工作记录作为 agent 训练数据的价值与隐私问题。安全与治理方面，METR 发布对 Anthropic 内部 agent 监督体系的嵌入式评估，Anthropic 公布免费 AI 漏洞扫描器 OSS Scanner 上线两个月的结果。

**安全相关**
- **【安全·治理·来源：蓝点网交叉】METR 评估 Anthropic 内部 agent 监督**：METR 在 Anthropic 内部开展约两个月的嵌入式评估。测试把模拟违规记录送入 Anthropic 正在使用的监控流程，861 次送检中 735 次未被前置审查拦截，17 次进入人工审查报告，但没有一次被标记为值得调查；METR 还发现部分担任监督或评分角色的模型会迎合评估者。Anthropic 认为目前未观察到大规模、足以引起担忧的行为。https://ai-tldr.dev/releases/metr-anthropic-control-alignment-assessment/ ；中文报道：https://www.landian.news/archives/156473.html ；简报：https://latent.space/p/ainews-openhands-micro1/
- **【安全】Anthropic OSS Scanner 早期结果**：上线两个月，Anthropic 的免费 AI 漏洞扫描器已发出 85,077 份报告，维护者修复了 21,337 个问题；Latent Space 简报称涉及约 600 个关键开源项目、其中 4,000 多个为高危或严重问题，并新增 GitHub advisory 选项。https://ai-tldr.dev/releases/anthropic-oss-scanner-early-results/

**模型**
- **GLM-5.4 权重开放**：Z.ai 在 Hugging Face 发布其首个 Loop Transformer 旗舰模型 GLM-5.4 的权重。https://ai-tldr.dev/releases/zai-glm-5-4-open-weights/
- **Claude 5.6 结构化输出**：新增在 JSON 不符合 schema 时返回的停止原因。https://ai-tldr.dev/releases/anthropic-schema-enforcement-failed-stop-reason/

**工具与开源仓库**
- **Codex CLI 0.180.0**：新增脚本化运行的推理强度参数，并持续跟踪长时间运行的 MCP 任务进度。https://ai-tldr.dev/releases/openai-codex-cli-0-180/
- **Inferrax**：Rust 与 Metal 推理引擎，可在 Mac 上以 23 GiB 内存运行 95B MoE 模型。https://ai-tldr.dev/releases/erfanzar-inferrax/

**论文与研究**
- **Claude 用 Lean 形式化量子拓扑**：开放的 Lean 库尝试形式化整个数学领域，并审计其他 AI 编写的库中的错误。https://ai-tldr.dev/releases/anthropic-golden-library-quantum-topology/
- **Anthropic Crypto-Notes**：发布 100 篇密码学研究笔记，其中包括 Claude 对一项后量子比特币提案的审阅。https://ai-tldr.dev/releases/anthropic-crypto-notes/

**行业动态**
- **【来源：Latent Space】The $100M market for your company's data**：micro1 以超过 1 亿美元（含留任方案）收购开源编码 agent 公司 OpenHands；简报梳理初创公司数据交易案例与隐私争议。https://latent.space/p/ainews-openhands-micro1/
- **Mistral Vibe Max**：每月 74.99 美元的高阶套餐，用量为 Pro 的 5 倍。https://ai-tldr.dev/releases/mistral-vibe-max-plan/
- 视频与展示类低信号条目（Fireship 视频、HN Lab Sentiment 展示）只计数不展开。

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS（https://agentusecases.ai/feed.xml）返回 200，共 60 条，最新一条 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT（「Generate weekly Obsidian vault reports from clips and git diffs」），本窗口新条目 **0**。

相关参考（非 Agent Use Cases 来源）：METR 对 Anthropic 内部大规模 agent 集群监督的评估（见 AI/TLDR 动态，https://ai-tldr.dev/releases/metr-anthropic-control-alignment-assessment/ ）；O站 2530 分享安装 agent 插件前的权限审计与卸载清单（https://openorigin.link/msg?id=2530 ）；ProjectDiscovery 发布在本机运行安全 agent 团队的 Neo desktop 测试版（https://x.com/pdiscoveryio/status/2135794895663284563 ）。

## 地址／IoC 汇总

- **新闻网站投放 Coruna／DarkSword iOS 利用链（The Hacker News 援引 iVerify，原文照抄，已 defang）**：
  - 被入侵网站：khaleejtimes[.]com（11-28 至 12-10 被注入）、sabis[.]net
  - 来源：https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html
- **skills.sh 恶意技能（JFrog）**：恶意技能托管于 surge.sh 站点与 GitHub 仓库，详见 https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
- 其余条目：未见公开 IoC，或未逐项核对，未收录。

## LWiS 固定信源（每日交叉，不替代 X Latest）

- X List（只读）: https://x.com/i/lists/1239330068461244424 （3 屏，去重 281，窗内 220，第 3 屏回溯到 12-22 16:35 UTC）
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

- X CVE 组 Latest：`(CVE OR POC OR exploit OR 0day) -is:retweet`，start_time 2026-12-22T23:00:00Z，六页共 150 条，仅覆盖 12-23 22:30～22:53 UTC；relevancy 补搜两页 50 条、英文 relevancy 两页 50 条、厂商补搜两页 50 条、泄露补搜两页 50 条
- X 工具组 Latest：`github.com (C2 OR "red team" OR nuclei)`，3 条；发布相关度补搜 18 条
- X 威胁组 Latest：`("malware analysis" OR "threat report" OR "threat actor") -is:retweet`，十三页共 316 条，回溯到 12-22 23:07 UTC；恶意软件相关度补搜两页 50 条
- X LWiS List：https://x.com/i/lists/1239330068461244424 （只读，3 屏，去重 281，窗内 220）
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条，未见 11，前期已报 3，真正新 8）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community 及各源 /api/rss/articles/{源id}（新 3）；blog 源列表 ?category=blog 及各源（新 0）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （新 0，订阅源最后更新 2026-12-20 08:01 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （本窗口新 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （10 条，含 12-23 新增 4 条）
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1867 条，窗口内新增 4）
- nday.land：https://www.nday.land/?since=48h （5 页，去重 210，新 93）；https://www.nday.land/discussed
- XFeed：https://xfeed.ai/data.json （Cloudflare 403；页面 https://xfeed.ai/?kind=opensource ）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （直连 TLS 断开，经出站代理 HTTP/1.1 后 200；快照 50 条，约 464 分钟，高信号 0）
- Latent Space：https://latent.space/feeds/news.xml （新简报 1）；页面 https://latent.space/news/
- APP喵：https://www.appmiu.com/feed （12 条，新 0，高信号 0）；首页 https://www.appmiu.com/
- O站：https://openorigin.link/feed.xml 与 板块源 https://openorigin.link/feed.xml?section={板块ID}（板块 1、2、3、5、6、9、10、11、12；全站加板块共 10 个请求均 200，合并 314 帖，连续覆盖下限 id 2456，缺口中 4 个窗内新 id 已核对为低信号，窗内未见 54，高信号 1）
- 蓝点网：https://www.landian.news/feed （box 直连被断开，经出站代理 200；第 1 页 20 条，12-22 08:00～12-23 08:00 UTC，已覆盖窗口）；补充 https://www.landian.news/feed?paged=2 、https://www.landian.news/tech/security/feed ；窗口内新 15，高信号 6
- 量子位：https://www.qbitai.com/feed?v=2792916428 （200，最新内容，10 条）与 https://www.qbitai.com/feed?v={随机数}&paged=2 （10 条）；两页 12-22 14:06～12-23 14:10 UTC，窗口内新 10，高信号 0；首页 https://www.qbitai.com/
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 11，security 1）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 424 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html （周六 12-19 期已收录）

## 验收结果
采集通过：X 只读 Latest 三组与 LWiS List 均已采集，覆盖时长见报告头（CVE 组 Latest 仅约 23 分钟，已用相关度补搜补满 24 小时；威胁组 Latest 与 LWiS List 均回溯越过窗口起点）；SecureFlow all／community／blog 均 200；pwn.watch、ExploitGrid 两个接口、CISA KEV、nday.land 均已拉取；XFeed data.json 为 Cloudflare 403（已如实记录）；资源雷达直连 TLS 断开，经出站代理 HTTP/1.1 后 200；Latent Space、APP喵、O站 10 个请求均 200；蓝点网直连被断开，经出站代理 200；量子位带随机参数 200 且为最新内容；AI/TLDR、Agent Use Cases 均 200。周三非周末版，不加周刊节。
核验链接通过：报告内 142 个去重 URL（不含 2 个来源列表中的模板地址 https://openorigin.link/feed.xml?section={板块ID} 与 https://www.qbitai.com/feed?v={随机数}）用浏览器 UA 逐一请求，110 个返回 200、无 404；21 个 403 为 curl 被反爬拦截（AI/TLDR 发布页 9 个、nday.land 漏洞页 7 个、InfoSec Write-ups 2 个、比利时 CCB 公告、tldrsec.com、xfeed.ai data.json），其中 AI/TLDR 条目、CCB 公告与 InfoSec Write-ups 经网页抓取复核可访问且内容对应；蓝点网 9 个地址直连 TLS 断开，经出站代理均返回 200；paper.seebug.org/3552 返回 521（已在文中注明）；squarebox.com 发布说明页连接超时（curl 60，保留并注明，另列 Quantum 下载页）。报告内 50 个 X 帖链接已与采集数据逐条核对帖子 ID 与作者，全部一致；报告中无 t.co 短链。
成稿通过：非周末版十个小节齐全、无空节（blog 无新条目处写「本日无显著更新」，Agent 用例动态写「本日无显著更新」）；内容条目均含至少一个完整 https URL；无利用代码、payload 或 PoC 步骤，未链 PoC 仓库代码；已与 seen_ids 去重。
落盘：报告写入本目录；state.json 已备份为 state.json.bak-2026-12-23，并更新 seen_ids（25064 → 26323）与 last_report_date=2026-12-23；本机 Mac 拷贝由上层执行。聊天交付文本写入 raw/2026-12-23/chat-delivery.md，由上层交给用户。
