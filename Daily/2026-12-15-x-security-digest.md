# X 安全情报晚报 · 2026-12-15（周二）

> 报告时间：2026-12-15 约 20:00（America/Santiago，周二），即 2026-12-16 约 07:00（香港时间）。非 X 信源采集于 2026-12-15 约 22:59 UTC（香港 12-16 06:59），X 只读采集约 22:55～23:05 UTC。
> **覆盖时长**：X 只读窗口为 2026-12-14 23:00 UTC 到 12-15 约 23:00 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet）24 条只覆盖 12-15 22:57:50～23:00:21 UTC；第二页 25 条（22:53:44～22:57:39 UTC）、第三页 25 条（22:49:40～22:53:34 UTC），Latest 三页合计只回溯约 11 分钟。补搜：同查询 relevancy 25 条（12-15 00:04～19:11 UTC）；英文限定 relevancy 25 条（12-14 23:21～12-15 21:45 UTC）；厂商相关度补搜 25 条（12-15 00:06～22:45 UTC）；泄露／勒索／在野利用相关度补搜 25 条（12-14 23:56～12-15 22:46 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **2** 条（12-15 10:44～19:51 UTC）；工具相关度补搜 8 条（12-14 23:00～12-15 19:51 UTC）；安全工具发布相关度补搜 5 条（12-15 05:14～14:47 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 25 条（12-15 21:03～22:52 UTC）＋第二页 25 条（19:33～21:00 UTC）＋第三页 21 条（18:00～19:30 UTC），Latest 三页回溯到 18:00 UTC；威胁相关度补搜 24 条（12-14 23:21～12-15 21:57 UTC）；供应链／AI agent 安全相关度补搜 25 条（12-15 00:06～22:27 UTC）。
> - LWiS List 使用只读列表接口连续 4 屏（92、99、89、93 条），去重 **373** 条；第 4 屏已回溯到 12-14 15:23 UTC，越过窗口起点。窗内 **281** 条（转推 130、原创 76、引用 39、回复 34、引用＋回复 2）。
> - 已落盘的 X 结果合并去重 **670** 条，窗内 **578** 条（全部不在 seen_ids）；关键词过滤后安全相关 **330** 条进入人工筛选（另只读按 id 查询了 9 条被转推的原帖）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 中 sf:id 未见 **11** 条，其中 2 条原文链接已以 sfl: 收录（上期已报的 Seebug Paper DoIP、奇安信攻防社区 better-auth），**本期新内容 9 条**。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，其余源均 200，新条目 **4**。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 跳过，其余源均 200，7 天窗口新条目 **2**（ZDI 的 Apple 安全更新回顾及其副本）。
> pwn.watch 订阅源已拉取（XML／JSON 均 200；50 条），最新条目仍为 Sun, 13 Dec 2026 09:00:00 GMT 的 OpenShift OLMv0，本窗口新条目 **0**。ExploitGrid exploits 与 KEV 期限均 200：exploits 列表 100 条，最新一条为 2026-12-14T19:25:04Z，**24 小时窗口内新条目 0**；48 小时内未见 egx id 的 65 条，其中 NemesIIS CVE-2026-142748 相关 16 条、IIS CVE-2026-105519 相关 3 条、IIS2Bleed CVE-2026-145705 相关 2 条。KEV 期限列出 12-15 加入、12-18 到期的 vCenter CVE-2026-123903 与 ONLYOFFICE Workspace CVE-2026-142119。**CISA 官方 KEV 目录 1828 条**（catalogVersion 2026.12.15，dateReleased 2026-12-15T17:48:53Z），12-15 新增上述 2 条。
> nday.land「Just moved」（?since=48h）已拉 2 页，均 200，去重后 88 条，不在 seen_ids 的 **63** 条（+ANA 34、+POC 17、+PAT 10、+KEV 2）；窗口外置顶 9 条只计数。另看 https://www.nday.land/discussed ：近 7 天研究者讨论最多的仍是 NemesIIS CVE-2026-142748（77 人），其后为 IIS CVE-2026-105519（23 人）、IIS2Bleed CVE-2026-145705（22 人）。
> XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer（https://xfeed.ai/?kind=opensource）后仍为 **Cloudflare 403**；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：curl（浏览器 UA）返回 200。快照 **50** 条，时间跨度约 **380 分钟**（2026-12-15 16:06:54～22:27:20 UTC），不能视为已覆盖 24 小时；自动关键词命中的 3 条（游戏汉化脚本、抽奖、游戏恢复销售）均为误报，人工复核后**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：**新简报 1 篇**，Tue, 15 Dec 2026 07:03:53 GMT「[AINews] OpenAI’s Skydive makes for 10x-26x faster Realtime Computer Use」。
> APP喵 RSS **200**：/feed 12 条（最新 Sun, 13 Dec 2026 15:12:56 +0000，最早 Tue, 01 Dec 2026 02:47:45 +0000），已覆盖窗口；本窗口新条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:40、3:40、5:40、6:40、9:3、10:40、11:24、12:40）；按帖子 id 合并后 308 帖，最新 id **1593**（2026-12-15 22:05:42 UTC）；合并结果中窗口内最早一帖为 id 1474（2026-12-15 00:13:09 UTC），**窗口起点 12-14 23:00 UTC 到 12-15 00:13 UTC 之间没有抓到帖子**；「合并覆盖下限」按 id 计算为 id 1501（2026-12-15 04:25:11 UTC），晚于窗口起点。另用站点地图（sitemap，lastmod 为最后修改时间）对照，窗口内有 30 个旧帖被修改但未出现在这 10 个源中。因此 **O站对完整 24 小时窗口的覆盖不完整**，如实记录。窗内未见帖子 **63** 条，主体为破限／破甲、账号／资源羊毛、闲聊与求助；逆向/安全板块 1558「Jing RE Suite v1.2.0」为逆向插件，1513 远控解锁、1517 破解软件按规则跳过。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 直连失败（curl 返回 000，TLS 连接被断开），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，最新 2026-12-15 09:00:29 UTC，最早 2026-12-14 08:00:00 UTC，已覆盖 24 小时窗口，无需 ?paged=2；另取安全资讯分类源 20 条（回溯到 12-07）作补充。窗内新的高信号 **3** 条：155989 iOS 27.3 修复 worse_query 但 Hotd0g 仍可利用、155830 显示器固件中的 HDCP 2.x 私钥、155831 日本 SECOM 吊销 14.3 万张不合规证书；155836 Etherscan 入侵为上期事件的后续，不作新条目。**蓝点网 高信号 3 条**。
> AI/TLDR 订阅源 200：本窗口新条目 **30**，其中 **security 类 3**；条目页 curl 返回 403，已用 WebFetch 读到正文。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT（源站已约 8 天未更新），本窗口新条目 **0**。
> **周末周刊**：报告日期为周二，按规则**不加**「周末：阮一峰周刊精选」（10 个小节）；订阅源最新一期仍为第 423 期（已收录）。
> **验收**：见文末「验收结果」。

## 今日摘要

- **CISA 12-15 新增 2 条 KEV，期限 12-18**：VMware vCenter 目录服务认证绕过 CVE-2026-123903（CVSS 9.8，未授权执行特权目录操作，可能创建管理员账号并读取 SSO 信息），以及 ONLYOFFICE Workspace（Linux／Mono）ViewState 未授权远程命令执行 CVE-2026-142119。https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626 、https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9
- **NemesIIS（CVE-2026-142748）后续**：Trend Micro 确认一台 IIS 服务器上的合作伙伴门户信息泄露；Wiz 用无 agent 扫描在 6,000 多台云端 IIS 虚拟机上发现利用痕迹，指出 machine key 被盗的服务器打补丁后仍可被伪造 ViewState 重新执行代码；Etugen 还原一名操作者从 IIS 到域管理员的完整链路。https://www.trendmicro.com/ja_jp/about/announce/announces-20261215-01.html 、https://www.wiz.io/blog/nemesiis-aftermath-agentless-post-exploitation 、https://etugen.io/blog/nemesiis-iis-to-domain-admin/
- **Mailbird Next for Windows 4.38.2 官方安装包与更新被植入恶意软件**，修复版 4.39.1；厂商建议受感染电脑重装 Windows。https://www.theregister.com/security/2026/12/15/mailbird-tells-windows-users-to-reinstall-os-after-malware-found-in-official-downloads/5316702
- **供应链**：Unit 42 披露 16 个冒充 Solidity 工具的 Open VSX 恶意扩展，用以太坊智能合约下发下一阶段地址；bex-co/bex 仓库被恶意提交，把生产密钥打印进公开的 GitHub Actions 日志；Microsoft 称 DEUTZ SerDia 更新通道被攻破后，攻击者疑似借助 agent 化攻击框架反复改写凭据收集脚本。https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/ 、https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html 、https://securityaffairs.com/205569/ai/ai-assisted-supply-chain-attack-hits-hundreds-of-organizations-through-deutz-software.html
- **数据泄露**：西班牙支付机构 Redsys 称约 50 万张银行卡可能暴露；Barnes & Noble 因服务商 Yotpo 被入侵而披露客户信息泄露。https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed/ 、https://www.bleepingcomputer.com/news/security/barnes-and-noble-discloses-data-breach-exposing-customer-info/
- **AI 与利用研究**：OpenAI 的 Dave Aitel 提出「dynamic weird machine programming」，GPT-6 Cyber 在运行中调整 NGINX HTTP/2 漏洞利用；Defused 观察到疑似 AI agent 利用 Citrix NetScaler SVM CVE-2026-141110。https://ai-tldr.dev/releases/openai-dynamic-weird-machine-programming/ 、https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html

## CVE / POC / 漏洞

### 1. 【KEV·期限 12-18】VMware vCenter CVE-2026-123903 认证绕过
CISA 12-15 将 CVE-2026-123903 加入 KEV，联邦期限 2026-12-18。CISA 描述：VMware Directory Service（vmdir）存在认证不当问题，能访问该服务的未授权远程攻击者可绕过认证、执行未授权的特权目录操作，可能创建管理员账号并访问敏感的 vCenter SSO 信息。CVE 记录由 VMware 于 11-26 发布，CVSS 9.8；受影响版本为 vCenter 9.1.x 至 9.1.2 之前、9.0.x 至 9.0.2.0300 之前、8.0 至 8.0 U3m 之前，以及 Cloud Foundation 5.x 至 5.2.5 之前等。X 上的汇总帖称 Broadcom 公告编号为 VMSA-2026-0011。nday.land 同日记为 +KEV。
- X 原帖：https://x.com/DailyDarkWeb/status/2132962889749156262 、https://x.com/sathishdatwit/status/2132940306970493187 、https://x.com/agentprime_io/status/2132900252889846055
- 厂商公告：https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626
- 版本信息：https://agentprime.io/advisories/CVE-2026-123903/
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land：https://www.nday.land/vuln/CVE-2026-123903
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-123903

### 2. 【KEV·期限 12-18】ONLYOFFICE Workspace CVE-2026-142119
CISA 12-15 同时加入 CVE-2026-142119：Linux 上运行于 Mono 的 ONLYOFFICE Workspace，认证页面未校验 ViewState 数据完整性，未授权远程攻击者可以 ONLYOFFICE 服务账号权限执行任意命令。该漏洞上期已作为「已有公开 PoC」收录，本期新增为进入 KEV。厂商说明见 ONLYOFFICE Workspace 12.9 博客。
- X 原帖：https://x.com/sathishdatwit/status/2132940344752824334 、https://x.com/threatpodium/status/2132950350261047366
- 厂商说明：https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9
- nday.land：https://www.nday.land/vuln/CVE-2026-142119
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-142119

### 3. 【在野·受害披露】Trend Micro 确认遭 NemesIIS 攻击，一台 IIS 服务器泄露合作伙伴门户信息
Trend Micro 日本站 12-15 发布公告：NemesIIS 攻击在全球蔓延期间，公司也受到影响，部分客户信息泄露。公司称已在集团范围内识别出 5 万台以上可能受影响的资产并立即采取防护，较早发现并遏制了攻击尝试，但受影响的 IIS 服务器中有 1 台发生信息泄露；产品、服务与合同不受影响。泄露内容为合作伙伴门户的姓名、公司名、邮箱、用户名和登录密码；相关密码已全部重置，目前未发现利用泄露信息的非法登录。
- X 原帖：https://x.com/Dinosn/status/2132790866141921776 、https://x.com/thecybersecguru/status/2132853214110495087 、https://x.com/H4ckmanac/status/2132946365139321340
- 官方公告：https://www.trendmicro.com/ja_jp/about/announce/announces-20261215-01.html

### 4. 【在野·后续分析】Wiz：machine key 被盗的服务器，打补丁后仍可被重新执行代码
Wiz 12-15 发布 NemesIIS 事后分析：攻击者在大量被攻陷的服务器上窃取 ASP.NET machine key；拿到密钥后可伪造服务器信任的 ViewState，通过 NemesIIS 补丁没有关闭的路径重新获得代码执行，因此密钥被盗的服务器在轮换密钥之前仍可被利用。Wiz 用无 agent 扫描读取云端虚拟机磁盘：12-9 部署检测后 16 小时内在约 3,200 台云端虚拟机上发现已编译的 NemesIIS 载荷，到 12-13 超过 6,000 台。Wiz 还复盘了一名说中文的操作者：12-9 他把 AI agent 转向 NemesIIS，不到 90 分钟从一条指令推进到在 570 台服务器上确认代码执行。防御要点：修补并重启之外，轮换 machine key，排查是否已被窃取。
- X 原帖：https://x.com/Dinosn/status/2132951650360824015
- 分析：https://www.wiz.io/blog/nemesiis-aftermath-agentless-post-exploitation

### 5. 【在野·蠕虫】ESET 所称 NemesIIS Autohunt 蠕虫的进一步报道
The Hacker News 12-15 转述 ESET：蠕虫「NemesIIS Autohunt」用于发现、利用并回传互联网暴露的 IIS／ASP.NET 服务器，会随机选择国家、从 ipdeny[.]com 下载该国 IP 段并扫描 80／443 端口；ESET 称进度信息为简体中文，后续载荷为下载器，部分情况下投放了 Monero 挖矿程序。报道引用的统计：Previdian 记录超过 289,100 次利用尝试，来自 76 个国家的 3,647 个攻击 IP；Huntress 截至 12-12 13:33 UTC 看到至少 3,395 台服务器受影响。蠕虫本身上期已报，本条为补充。
- X 原帖：https://x.com/TheHackersNews/status/2132769772270219327 （LWiS 列表转发：https://x.com/PyroTek3/status/2132845034957316580 ）、https://x.com/cyb3rops/status/2132764970089910378
- 报道：https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html
- nday.land：https://www.nday.land/vuln/CVE-2026-142748

### 6. 【疑似 AI agent】Citrix NetScaler SVM CVE-2026-141110
The Hacker News 12-15 援引 Defused：疑似 agent 化的攻击者正在利用 Citrix NetScaler 服务虚拟机（SVM）的 CVE-2026-141110（CVSS 9.4），该漏洞允许未授权攻击者绕过认证、访问受限资源，前提是能访问 SVM 管理接口。Citrix 上周已修复，例如 NetScaler SVM 14.1-73.64 及之后、13.1-64.43 及之后的版本。漏洞本身 12-13 期已报，本期为新的利用观察。
- X 原帖：https://x.com/dailytechonx/status/2132824767178604753 、https://x.com/CIBERSEG_/status/2132913707487309846 、https://x.com/KillSwitchStory/status/2132972418549600261
- 报道：https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html

### 7. 【0day 公开·后续】iOS 27.3 修复 worse_query，Hotd0g 仍可利用（来源：蓝点网）
蓝点网 12-15：Apple 在 iOS 27.3 正式版中修复了沙箱逃逸漏洞 worse_query（CVE-2026-132413），从披露到修复共 36 天；但新公开的 Hotd0g 沙箱逃逸未在 iOS 27.3 中修复，仍可利用。两者都可让恶意应用读取其他应用的数据。蓝点网称目前没有防御办法，建议谨慎安装不知名应用，不要把助记词等敏感信息放在相册。Hotd0g 仓库在本窗口内再次被 LWiS 列表转发。
- 文章：https://www.landian.news/archives/155989.html
- 研究者仓库：https://github.com/lostfnm/hotd0g
- X 原帖：https://x.com/newsycombinator/status/2132873565745856635 （LWiS 列表转发：https://x.com/kmkz_security/status/2132960758170333269 ）

### 8. 【Apple 更新统计】347 个 CVE，其中一个 libxslt 漏洞曾被用于攻击 Chrome 用户
SecurityWeek 12-15：Apple 周一发布 10 份安全公告，共 347 个不重复 CVE，其中 libxslt 的 CVE-2026-125350 已知曾被用于攻击 Chrome 用户（Google 11-9 修复 Chrome 时说明已知在野利用），但没有证据表明针对 Apple 用户的利用，Apple 公告也未标记任何漏洞为已利用。macOS 上较严重的问题包括只在 macOS Golden Gate 修复的 OpenSSH 漏洞和三个 macOS 版本都修复的 CUPS 漏洞。SecureFlow blog 收录的 ZDI「The Apple Security Update Review for December 2026」两条链接均返回 404，改以 SecurityWeek 与 Apple 发布页为来源。
- 文章：https://www.securityweek.com/vulnerability-exploited-in-chrome-among-347-fixed-by-apple/
- 厂商发布页：https://support.apple.com/en-us/100100
- 转载（ZDI 原文镜像）：https://malware.news/t/the-apple-security-update-review-for-december-2026/128332

### 9. 【已修复 0day·披露】EXPMON 发现的 Adobe Reader PDF 0day
研究者 Haifei Li 12-15：复查 EXPMON Public 提交时发现一个针对 Adobe Reader 的 PDF 0day，样本于 2026-10-29 提交，现已修复，作者公开了分析。
- X 原帖：https://x.com/EXPMON_/status/2132916564018217456
- 分析：https://justhaifei1.blogspot.com/2026/12/previous-now-patched-pdf-zero-day.html
- 样本页：https://pub.expmon.com/analysis/336883/

### 10. 【补丁分析／研究公开】macOS 27.3 相关
- **macOS 本地提权 CVE-2026-112445**：Coiffeur 12-14 发布分析，涉及系统 LaunchDaemon com.apple.xpc.uscwoap 以 root 运行的 shell 与 TIOCSTI；研究者称与 Apple 安全团队沟通并等待数月后公开，时间与 CVE 公布一致。nday.land 12-14 记为 +POC，即已有公开 PoC。博客：https://therealcoiffeur.com/a2.html ；GitHub：https://github.com/therealcoiffeur/uscwoaPWN ；X：https://x.com/Coiffeur0x90/status/2132598710811132120 ；nday.land：https://www.nday.land/vuln/CVE-2026-112445
- **Nicolas Seriot 的 macOS／iOS 27.3 修复汇总**：包括 syslogd root 提权 CVE-2026-113929、mDNSResponder 远程崩溃或内存泄露 CVE-2026-113931、rsync 恶意服务器越界写入 CVE-2026-132453 等。https://seriot.ch/security/ ；X：https://x.com/nst021/status/2132736990290268276
- **swift-crypto CVE-2026-43823**：研究者称公告写的是 double-free 导致拒绝服务，实测为堆释放后使用，并称在授权渗透测试中验证了任意文件读取；仅记录研究者说法。公告：https://github.com/apple/swift-crypto/security/advisories/GHSA-8q93-f6xh-4f6f ；X：https://x.com/kmkz_security/status/2132948980254355559

### 11. 【公开 PoC】nday.land 新增 +POC（只记录「已有公开 PoC」）
- **Dropbear SSH CVE-2026-146431**（ECDSA 时序侧信道，可远程恢复私钥）：nday.land 12-14 记为 +POC，置顶；ExploitGrid 有对应条目。Dinosn 在 X 上提到独立验证代码，并称不太可能在公网看到。https://www.nday.land/vuln/CVE-2026-146431 ；X：https://x.com/Dinosn/status/2132858576888885367
- **CWP Control Web Panel CVE-2025-48703**（远程未授权命令注入）：12-15 +POC。https://www.nday.land/vuln/CVE-2025-48703
- **Langflow CVE-2026-93680**（未授权认证绕过）：12-15 +POC。https://www.nday.land/vuln/CVE-2026-93680
- **Chartbrew CVE-2026-25887**（经 MongoDB 数据集查询的远程代码执行）：12-15 +POC。https://www.nday.land/vuln/CVE-2026-25887
- **Keycloak CVE-2026-3872**（redirect_uri 校验绕过导致信息泄露）：12-15 +POC。https://www.nday.land/vuln/CVE-2026-3872
- **LiteLLM CVE-2026-147683**（/public/mcp_hub 信息泄露）：12-15 +POC。https://www.nday.land/vuln/CVE-2026-147683
- 其余 +POC 多为 WordPress 插件与信息泄露类（Appsmith、Vite beta、OpenL Studio、Thymeleaf 等），只计数。

### 12. 【新披露／补丁】其他值得关注的漏洞
- **GitLab 修复内置 ExifTool 漏洞 CVE-2026-151084**：X 上的日文汇总称 19.6.4、19.5.11、19.4.13 修复，未见利用报告。nday.land 12-15 记为 +ANA。X：https://x.com/securitytopic/status/2132973998254518296 ；nday.land：https://www.nday.land/vuln/CVE-2026-151084
- **Synology DSM CVE-2026-13684**（CVSS 9.8）：X 汇总称 SCGI 输出转义不当，远程可读写任意文件并造成拒绝服务，修复版本 7.2.1-69057-12、7.2.2-72806-9、7.3.2-86009-4、7.4-90075。X：https://x.com/HugoValters/status/2132866270697570318 ；文章：https://www.valtersit.com/cve/CVE-2026-13684/
- **Mitel MiCollab／MiVB**：X 帖称 MiCollab 10.3 及更早、MiVB SVI R2.1.0.9 及更早的漏洞正在被利用，尚无补丁和公开 CVE，建议先按 Mitel 加固文档 KB000129466 处理。仅为 X 帖说法，未见厂商页面核实。X：https://x.com/jihoonth/status/2132794882385400173
- **WHMCS CVE-2026-138269**：X 帖称紧急更新修复在野利用的支付绕过，建议升级到 8.13.9、9.0.11 或 9.1.3 并审计发票。原文页从 box 连接失败（curl 000），未核实。X：https://x.com/Daily_CyberSec/status/2132839307308048726
- **Linux 内核 BPF CVE-2026-52910**：比利时 CCB 提醒在野利用的 use-after-free（CVSS 7.8），也影响 Siemens S7-1500 PLC。公告页 403，未核实正文。X：https://x.com/CCBalert/status/2132887586804801913
- **Front End Users 插件 CVE-2026-83529**（CVSS 9.8）：X 帖称未授权可覆盖任意用户（含管理员）的邮箱或密码，已有公开 PoC，升级到 3.2.36。X：https://x.com/Nileshblog/status/2132786365288849412
- **显示器固件泄露 HDCP 2.x 私钥（来源：蓝点网）**：研究者用 AI 检查 814 份公开显示器固件，找到 12 组有效的 HDCP 2.x 设备身份及私钥，可用于解密 HDMI 传输的受保护内容。https://www.landian.news/archives/155830.html ；原文：https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html
- **nday.land +PAT**：Drupal 安装程序 CVE-2026-132165、Coder VS Code 扩展 CVE-2026-69154、hermes-agent CVE-2026-14783 等 10 条有补丁发布，多数只计数。https://www.nday.land/vuln/CVE-2026-132165

## 工具与 GitHub 发布

### 1. CrystalC2：基于 Crystal Palace 的 C2
rasta-mouse 12-15 在 X 上宣布推送代码并附文档，仓库描述为「Hobby C2 based on Crystal Palace」。属红队工具，此处只记录发布。
- X 原帖：https://x.com/_RastaMouse/status/2132802300238524447
- GitHub：https://github.com/rasta-mouse/CrystalC2
- 文档：https://rasta-mouse.gitbook.io/crystalc2

### 2. LASR：分层攻击面削减地图
Nextron Labs 的 LASR（Layered Attack Surface Reduction）是一张交互式地图，把攻击面削减措施按九个层次、六种策略组织，并标出高杠杆措施，附研讨会模板。ntlmrelay 的每日分享汇总中被多次转发。
- X 原帖：https://x.com/ntlmrelay/status/2132838196648251594
- 网页：https://nextron-labs.github.io/LASR
- GitHub：https://github.com/Nextron-Labs/LASR

### 3. SO-CRATES 5.5
Security Onion 创始人 dougburks 发布 SO-CRATES 5.5：免费开源的容器化分析 Web 应用，可离线分析 PCAP、日志、邮件或二进制文件，给出 Suricata 告警、Sigma 检测与 YARA 命中。5.5 新增 NAT-PMP／PCP 端口映射记录等。
- X 原帖：https://x.com/dougburks/status/2132857659158069611 （LWiS 列表转发：https://x.com/SwiftOnSecurity/status/2132887636687876487 ）

### 4. fourfold：基于属性的安全审计框架
thegrugq 转发：发现 Orchard inflation bug 的审计框架已公开，可用于审计自己的项目。仓库描述为「Property-driven security audits with Claude Code」。
- X 原帖：https://x.com/thegrugq/status/2132802334736736487
- GitHub：https://github.com/defuse/fourfold

### 5. CodeRabbit Supply Chain Protection
CodeRabbit 12-15 宣布在 CodeRabbit Secure 中加入 Supply Chain Protection：判断哪些 CVE 能到达自己的代码，在安全公告出现前标记恶意的软件包新版本，并启动修复；监控 npm 与 PyPI 上各 1 万多个软件包，对开源维护者免费。
- X 原帖：https://x.com/coderabbitai/status/2132839415441707374 、https://x.com/devtoolboxnews/status/2132851439722549356 、https://x.com/rohanpaul_ai/status/2132965909010714727

### 6. keytremor：MacBook 运动传感器可泄露键入内容（来源：AI/TLDR，安全）
开源研究项目，用 MacBook 内置加速度计与陀螺仪训练小型神经网络推断按键；README 称结合语言模型时字符准确率 87.9%，但只基于一名打字者约 2,400 个字符。仓库附带防御命令。
- X 原帖：https://x.com/tqbf/status/2132625860100591905 （LWiS 列表转发：https://x.com/thegrugq/status/2132799806829719652 ）
- GitHub：https://github.com/ds-kimi/keytremor
- 文章：https://ai-tldr.dev/releases/keytremor-macbook-motion-sensor-keylogger/

### 7. 其他
- **CyberCensus**（来源：先知社区）：开源暴露面资产测绘工具，输入单位名称或域名，输出带「确认／疑似／剔除」分级和证据链的公网资产台账。文章：https://xz.aliyun.com/news/93468 ；GitHub：https://github.com/Zerdon-me/CyberCensus
- **基于 Go 的终端应急响应分析平台**（来源：先知社区）：现场采集快照，带回控制台做规则研判，再用受证据约束的大模型整理攻击链路。https://xz.aliyun.com/news/93640

XFeed 开源、资源雷达、APP喵、O站本期高信号均为 0。

## APT / Malware 分析

### 1. Etugen：一名 NemesIIS 操作者从 IIS 到域管理员
Etugen 12-15：一台美国托管网络上的服务器把工作目录暴露在互联网上，Etugen 12-14 抓取了其中 501 个文件，还原出完整链路。目标列表含 19,037 个 IP，探测 18,320 个，确认代码执行 1,917 个；操作者在导出凭据前检查系统安装语言，排除俄语、乌克兰语和白俄罗斯语系统；12 台服务器上确认了名为 svcadmin 的后门本地管理员；结果列表涉及 115 个 Windows 域的 121 台服务器、约 7,000 个账号，其中 67 个域包含 KRBTGT 哈希。操作者使用公开 PoC，命令经 X-Cmd 请求头传递。IoC 见汇总节。
- X 原帖：https://x.com/int20z/status/2132752292059451432
- 分析：https://etugen.io/blog/nemesiis-iis-to-domain-admin/

### 2. Mailbird Next for Windows 4.38.2 官方下载被植入恶意软件
The Register 12-15 17:33 UTC：Mailbird 称 Windows x64 的 Mailbird Next 4.38.2 安装包与更新包被修改，加入恶意软件；被篡改的包与正常包版本号相同，直接下载与应用内更新都可能受影响，Mac 与移动端未受影响。修复版 4.39.1 会自动检测并移除已识别的恶意软件；厂商称这是一种提供广泛访问能力的恶意软件，并非专门针对邮件数据，建议受影响电脑重装 Windows，并从其他可信设备修改密码、撤销会话、开启 MFA。
- X 原帖：https://x.com/Dinosn/status/2132924552808485053
- 厂商公告：https://nextsupport.getmailbird.com/hc/en-us/articles/45749954894359-Security-notice-Mailbird-Next-for-Windows-4-38-2
- 报道：https://www.theregister.com/security/2026/12/15/mailbird-tells-windows-users-to-reinstall-os-after-malware-found-in-official-downloads/5316702 、https://www.bleepingcomputer.com/news/security/official-windows-mailbird-installer-compromised-to-push-malware/

### 3. Unit 42：16 个 Open VSX 恶意扩展把以太坊当作 C2
Unit 42 12-15：攻击者用 16 个恶意 Open VSX 扩展冒充流行的 Solidity 扩展。扩展本身是可用的 Solidity 检查工具，同时建立跨 macOS、Linux、Windows 的持久化；Windows 变种从攻击者控制的以太坊智能合约读取下一阶段载荷地址，而不是硬编码域名，再下载藏在 JPEG 图片里的木马并在内存中加载。这些扩展在 2026 年 4 月调查开始前已被移除，移除前累计超过 20 万次安装，Unit 42 认为安装量被人为刷高。
- X 原帖：https://x.com/Dinosn/status/2132933081795375330
- 分析：https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/

### 4. Bex 供应链攻击：把生产密钥打印进公开的 GitHub Actions 日志
The Hacker News 12-15 援引 Socket 与 StepSecurity：针对开源自托管部署平台 bex-co/bex 的恶意提交，冒用维护者 Git 身份直接推送到 main，在约两个半小时内分三阶段植入凭据收集逻辑，并修改仓库自己的日志脱敏脚本，使窃取的数据能通过。第二阶段不建立外连，而是把编码后的密钥打印到公开构建日志；第三阶段借用组织的 GitHub App 身份推送临时分支，但 GitHub 记录这些提交运行次数为零。Socket 建议在 CI 日志中搜索 EXFILB64:: 标记。
- X 原帖：https://x.com/Dinosn/status/2132931447745052891
- 报道：https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html

### 5. DEUTZ SerDia 更新通道供应链攻击，Microsoft 称疑似使用 agent 化攻击框架
Security Affairs 12-15 转述 Microsoft Threat Intelligence：12 月初，德国发动机制造商 DEUTZ 官方诊断软件 SerDia 的更新程序被用来向数百家机构的一千多台设备投递窃密恶意软件。攻击者入侵了更新通道背后的托管服务；Microsoft 评估攻击者使用了 agent 化攻击框架，可能源自 ARTEX，收集脚本在不到两小时内被修改并重新下发七次。官方安装程序来自 serdia.deutz[.]com，而被入侵的是更新下载域名 deutz-diagnose[.]de。
- X 原帖：https://x.com/Dinosn/status/2132776613242925237 、https://x.com/2logics/status/2132708796896002302
- 报道：https://securityaffairs.com/205569/ai/ai-assisted-supply-chain-attack-hits-hundreds-of-organizations-through-deutz-software.html

### 6. Popup Maker 插件通知源被投毒，向 WordPress 站点植入后门
BleepingComputer 12-14：攻击者污染 Popup Maker 插件的官方通知源，管理员打开显示该通知的后台页面时执行恶意 JavaScript，借管理员会话安装伪装成「WP Uploads Manager」的恶意插件，可窃取凭据、添加隐藏管理员并执行 PHP。影响 1.17.1～1.24.0，1.25.0 移除了拉取远程通知的机制，建议在 WordPress 后台之外升级。文章发布于窗口开始前约一小时，本窗口内在 X 上传播。
- X 原帖：https://x.com/Dinosn/status/2132665107071005148
- 报道：https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites/

### 7. Hostile Harbor：钓鱼工具包自动化接管 2,800 多个 Microsoft 365 账号
BleepingComputer 12-15 援引 Huntress：名为 Hostile Harbor 的中间人钓鱼工具包已被用于在 265 个组织中接管 2,800 多个 Microsoft 365 账号，最快 18 秒建立持久访问。工具包通过受害者所在地区的住宅代理转发凭据以规避基于位置的条件访问，并注册名为「NO_DEVICE」的攻击者 TOTP 验证器，使密码重置或会话撤销后仍能访问。
- X 原帖：https://x.com/BleepinComputer/status/2132872990836564086 （LWiS 列表转发：https://x.com/PyroTek3/status/2132880187851161832 ）
- 报道：https://www.bleepingcomputer.com/news/security/hostile-harbor-phishing-kit-hijacks-microsoft-365-accounts-in-seconds/

### 8. Moonlock 2026 macOS 威胁报告
Moonlock Lab 12-15 发布 2026 年 macOS 安全状况报告。Moonlock 在 X 上列出的要点：macOS 恶意软件独立样本同比增长 40%，窃密软件即服务价格约每月 750 美元，ClickFix 是第一大入侵入口。
- X 原帖：https://x.com/moonlock_lab/status/2132887651413790953 （LWiS 列表转发：https://x.com/patrickwardle/status/2132961673384530309 ）
- 报告：https://moonlock.com/2026-threat-report

### 9. 数据泄露
- **Redsys**：西班牙支付机构披露电商支付网关部分被入侵，事件 11-30 发现，已处置；约 50 万张银行卡可能暴露，公司称没有相关欺诈记录，并称只影响手动输入卡号的买家。https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed/ ；X：https://x.com/Dinosn/status/2132951670585762096
- **Barnes & Noble**：评论与评分服务商 Yotpo 被入侵，涉及姓名、邮箱、部分电话和订单信息，不含支付信息；公司提醒警惕提及订单的钓鱼邮件或短信。https://www.bleepingcomputer.com/news/security/barnes-and-noble-discloses-data-breach-exposing-customer-info/ ；X：https://x.com/Dinosn/status/2132775738067574906
- **EVE Online**：开发商 Fenris Creations 的泄露通知称，多数受影响账号的邮箱、用户名和角色名泄露，2019 年 6 月前创建的部分账号还可能泄露真实姓名和出生日期；未泄露密码或支付信息。https://www.malwarebytes.com/blog/privacy/2026/12/eve-online-breach-exposes-players-real-names ；X：https://x.com/Dinosn/status/2132806534166176010
- **Trezor／Skladon**：多条 X 帖称 Trezor 物流合作方 Skladon 的泄露又影响 114,133 名客户，暴露姓名、电话、邮箱和收货地址。X：https://x.com/dangsoun/status/2132617002175091173
- **Changi Airport Group**：X 帖转述 170 万名乘客受数据泄露影响。X：https://x.com/Dinosn/status/2132664780376657980 ；报道：https://www.scworld.com/brief/changi-airport-group-reports-data-breach-affecting-1-7-million-passengers
- **Lacoste Japan**：X 帖称网店遭未授权访问，约 26,000 名客户个人信息泄露，包括信用卡后四位。X：https://x.com/CIDC_Ops/status/2132683254604185653

### 10. 加密资产与未经证实的声称
- **Dymension**：X 帖称 Dymension 确认其 hub 遭利用，流动性池与账户中的跨链 USDC、USDT、WETH 被取走约 37.9 万美元。X：https://x.com/LauraHarpercoll/status/2132973733568766355
- **Bitbarg**：威胁行为者声称入侵伊朗加密交易所 Bitbarg，未经证实。X：https://x.com/DarkCurrentOps/status/2132902286565200225

## SecureFlow 信息流精选

### community
- **奇安信攻防社区**：关于 PIZ 勒索病毒应急响应分析。（box 网络无法连接，curl 返回 000，浏览器可开）—— https://forum.butian.net/share/5425
- **先知社区**：基于多级证据链的暴露面资产测绘工具 CyberCensus 设计与实现（见工具节第 7 条）。—— https://xz.aliyun.com/news/93468
- **先知社区**：TongWeb 7.0.4.3 EJB 反序列化与 HttpInvoker 远程调用 RCE 漏洞分析。—— https://xz.aliyun.com/news/93674
- **先知社区**：基于 Go 的终端应急响应分析平台设计与实现（见工具节第 7 条）。—— https://xz.aliyun.com/news/93640

### blog
- **ZDI-Blog**：The Apple Security Update Review for December 2026（另有一条同名「(Copy)」）。SecureFlow 给出的两条 ZDI 链接及去掉末尾后缀的链接均返回 404；内容可参考转载 https://malware.news/t/the-apple-security-update-review-for-december-2026/128332 与 Apple 统计报道（CVE 节第 8 条）。

### BugBounty
- **HackerOne**：[$7000] Stored one-click XSS via Mermaid/jquery-ujs and CSP-allowed Marketo JSONP callback。—— https://hackerone.com/reports/4266784
- **HackerOne**：OpenEXR heap overwrite in video poster worker。—— https://hackerone.com/reports/3935469
- **HackerOne**：MagicYUV heap overwrite in video analyzer (Very likely RCE)。—— https://hackerone.com/reports/3934748

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **30** 条（其中 security 类 3 条），Latent Space 新简报 **1** 篇，合计 **31** 条。今天 AI 安全的重点是模型参与漏洞利用与 AI 滥用：OpenAI 展示模型在运行中调整利用过程，Anthropic 与 Meta、OpenAI 联合披露并处置一个借助 AI 做后台运营的俄罗斯征兵骗局，keytremor 则说明 MacBook 运动传感器可能泄露键入内容。产品侧，OpenAI 的实时电脑操控 Skydive 是 Latent Space 简报的主题，GitHub 推出面向人和编码 agent 的共享工作区 Noodles，Copilot 的云端电脑操作可在云端运行并测试应用。

**安全**
- **Dynamic weird machine programming**：OpenAI 的 Dave Aitel 描述 GPT-6 Cyber 针对 NGINX HTTP/2 堆溢出 CVE-2026-123007，在运行中读取内存状态并选择下一步；文章称在固定利用每次都失败的高负载 Rocky Linux 服务器上，模型引导的方式成功。修复版本为 NGINX 1.31.9 与 1.30.7。https://ai-tldr.dev/releases/openai-dynamic-weird-machine-programming/
- **Anthropic 处置俄罗斯欺骗性征兵行动中的 Claude 使用**：Anthropic 威胁情报称，莫斯科公司 Skala Technologies LLC 运营的 GTG-23003 把 Claude 当作后台工具，以虚假的非战斗岗位招募低收入国家求职者；Anthropic 封禁至少 12 个账号，Meta 与 OpenAI 也处置了同一网络。https://ai-tldr.dev/releases/anthropic-deceptive-recruitment-russia/
- **keytremor**：见「工具与 GitHub 发布」第 6 条。https://ai-tldr.dev/releases/keytremor-macbook-motion-sensor-keylogger/

**Latent Space**
- **[AINews] OpenAI’s Skydive makes for 10x-26x faster Realtime Computer Use**（12-15 07:03 GMT）：回顾 Skydive 以实时视频流和语音输入替代截图循环，带来的电脑操控提速。https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/

**模型**
- **Kimi K3.1 Pro 进入 GitHub Copilot 模型选择**：https://ai-tldr.dev/releases/github-copilot-kimi-k3-1-pro/
- **openpilot 1.0**：单个端到端模型控制转向、油门与刹车。https://ai-tldr.dev/releases/comma-openpilot-1-0/
- **Lyria 4**：Google DeepMind 的音乐协作模型。https://ai-tldr.dev/releases/google-lyria-4/

**工具与开源仓库**
- **Google Flow agent**：规划、评分并剪辑 60 秒多镜头视频。https://ai-tldr.dev/releases/google-flow-agent-preview/
- **Claude Code 2.1.348**：提示钩子支持附件、更安全的自动模式，含 100 多项修复。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-348/
- **Claude Science** 进入网页版与桌面版 Claude。https://ai-tldr.dev/releases/anthropic-claude-science-in-claude-dec15/
- **Gemini for Mac**：连接 Apple 应用、创建文件、免费电脑操控。https://ai-tldr.dev/releases/google-gemini-mac-apple-apps-files/
- **Salesforce in Claude** 正式可用。https://ai-tldr.dev/releases/anthropic-salesforce-in-claude/
- **Copilot code review**：Max、Adaptive 与安全扫描正式可用。https://ai-tldr.dev/releases/github-copilot-code-review-max-adaptive-ga/
- **GitHub Noodles**：人和编码 agent 的共享工作区，技术预览。https://ai-tldr.dev/releases/github-noodles-technical-preview/
- **GitHub Copilot computer use**：在云端会话中运行并测试应用。https://ai-tldr.dev/releases/github-copilot-computer-use-cloud-sessions/
- **GitHub pull request artifacts**：Artifacts 标签页公开预览。https://ai-tldr.dev/releases/github-pull-request-artifacts-preview/
- **Dependabot 版本更新**可通过 REST API 触发。https://ai-tldr.dev/releases/github-dependabot-version-updates-rest-api/
- **VS Code 1.151**：GitHub environments 正式可用，自动化无需客户端即可运行。https://ai-tldr.dev/releases/microsoft-vscode-1-151/
- **Grad**：用于后训练小型任务专用模型的开源栈。https://ai-tldr.dev/releases/gradiated-grad/
- **Antigravity CLI 1.5.31**：不再每秒重写任务日志。https://ai-tldr.dev/releases/google-antigravity-cli-1-5-31-log-rewrite-fix/

**研究、政策与行业**
- **Anthropic 规模化使用 agent 的证据**：5,300 名员工使用 43,000 个 agent。https://ai-tldr.dev/releases/anthropic-scaling-agents-evidence/
- **Anthropic Economic Index: Undercurrents**。https://ai-tldr.dev/releases/anthropic-economic-index-undercurrents-dec26/
- **Go 在 LLM 时代的贡献规则**。https://ai-tldr.dev/releases/go-llm-era-contribution-policy/
- **英国 CMA 要求 Meta 在调查期间允许竞争 AI agent 留在 WhatsApp**。https://ai-tldr.dev/releases/uk-cma-meta-whatsapp-rival-ai-agents-interim-order/
- **Cloudflare 签署 86 亿美元以上的 CPU 算力协议**。https://ai-tldr.dev/releases/cloudflare-8-6b-ai-company-cpu-deal/

**低信号（只计数）**：video 2 条，另有数据集、较早日期的模型与文章条目数条。

- 订阅源：https://ai-tldr.dev/feed.xml ；Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 可正常拉取（60 条），但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，源站已约 8 天未更新，本窗口新条目 **0**。

与 agent 相关、但来自其他信源的动态（已在前文展开，此处仅交叉提示）：Wiz 记录一名操作者用 AI agent 在不到 90 分钟内确认 570 台服务器的代码执行（CVE 节第 4 条，https://www.wiz.io/blog/nemesiis-aftermath-agentless-post-exploitation ）；疑似 AI agent 利用 NetScaler SVM（CVE 节第 6 条，https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html ）；DEUTZ 供应链攻击疑似使用 agent 化框架（APT 节第 5 条，https://securityaffairs.com/205569/ai/ai-assisted-supply-chain-attack-hits-hundreds-of-organizations-through-deutz-software.html ）；OpenAI 模型在运行中调整利用过程（AI/TLDR 动态，https://ai-tldr.dev/releases/openai-dynamic-weird-machine-programming/ ）。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **NemesIIS 操作者（Etugen，原文 defang 照抄）**：
  - 暂存与载荷服务器：172.86.118[.]101
  - 脚本中的默认下载服务器：216.126.224[.]95
  - User-Agent：nemesiis-cve-2026-142748-poc
  - 请求头：X-Cmd
  - 本地账号：svcadmin
  - SHA-256：gp.exe 9a8e9d587b570d4074f1c8317b163aa8d0c566efd88f294d9d85bc7776352a28 ；ps64.exe 8524fbc0d73e711e69d60c64f1f1b7bef35c986705880643dd4d5e17779e586d ；mimikatz.exe 61c0810a23580cf492a6ba4f7654566108331e7a4134c968c2d6a05261b2d8a1
  - 来源：https://etugen.io/blog/nemesiis-iis-to-domain-admin/
- **Mailbird Next 4.38.2 被篡改安装包（Mailbird 公告，原文 defang 照抄）**：
  - 主域名：bleakmidnight[.]com
  - 次要指标（嵌入恶意软件，用途未确认）：addwfdf[.]jkiuy[.]shop
  - 被篡改的 Windows x64 安装包 SHA-256：67d9798210bc4cd697856a794d58589d9a2209254bf036e773c282ab328ce91a
  - 来源：https://nextsupport.getmailbird.com/hc/en-us/articles/45749954894359-Security-notice-Mailbird-Next-for-Windows-4-38-2
- **Open VSX Solidity 恶意扩展（Unit 42，原文照抄）**：
  - 扩展 ID：blanco.solidity 、crypto.solidity 、ethers.solidity 、hard-hat.hardhat-solidity 、hardhat.solidity 、jaunblanco.solidity-vscode-ext 、juan-.solidity 、juanbanco-.solidity 、juanblancows.solidity 、juanblanco--.solidity 、juanblanoc.solidity 、juunfranbIanco.solidity 、juannegro.solidity 、sepolia.solidity 、sol.solidity-vscode-ext 、web3.solidity
  - C2 IP：91.108.240[.]156 、107.189.16[.]215 、107.189.27[.]46 、107.189.27[.]233 、178.16.54[.]222 、193.57.9[.]17 、193.57.9[.]155 、216.126.231[.]122 、158.173.51[.]187
  - JPEG 内嵌载荷服务器域名：vault88x.secure-efficient2[.]su
  - 以太坊 C2 合约：0xf8a900Db50b3331be6B768bA460BB59f3E40C344
  - SHA-256：Fiber.Program.dll c14a969fb2a07d76a88c8a258a989928680c7fed85472726137d9f00fe7a9c5e ；MSI_121350.png 60d54e63622e49921750f1720ed2e1ab52fe12e37412b5a4bf8e7d85defdef11 ；darwin_amd64 80d2672e2599732d3c0ae2a4cd0d1e3fe4d555a60273ce33feb99db3f34d250f ；darwin_arm64 f ae61f31f00988fdc5cc9e7272b51e08af2e245d81003237875415930fd27358（原文如此，含空格） ；linux_arm64 b601776817363b96295119f7221338a122d5247a35a77a64b04f286e1bbcc565 ；linux_amd64 9b73e7cd4e1425e770392549d8df46c706139ef476f4f7b9ac405165dc8d9696
  - 来源：https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/
- **Bex 供应链攻击（THN 转述 StepSecurity，原文 defang 照抄）**：第一阶段外传地址 109.238.87[.]4:46001/i126 ；日志标记 EXFILB64:: 。来源：https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html
- **DEUTZ SerDia（Security Affairs，原文 defang 照抄）**：官方安装程序域名 serdia.deutz[.]com ；被入侵的更新下载域名 deutz-diagnose[.]de 。来源：https://securityaffairs.com/205569/ai/ai-assisted-supply-chain-attack-hits-hundreds-of-organizations-through-deutz-software.html
- **Popup Maker（BleepingComputer 转述 Wordfence，原文 defang 照抄）**：仿冒域名 wpopupmakerr[.]com 。来源：https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites/
- **Adobe Reader PDF 0day 样本（EXPMON）**：SHA-256 9ae1cef1e881aa48d5c978c1cfed61dcda25e85873ff49e3c10a913760c5a418 。来源：https://justhaifei1.blogspot.com/2026/12/previous-now-patched-pdf-zero-day.html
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
- pwn.watch: https://pwn.watch/feed.xml ；ExploitGrid: https://api.exploitgrid.net/api/exploits?page=1&limit=100 、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land: https://www.nday.land/?since=48h ；XFeed: https://xfeed.ai/data.json ；资源雷达: https://fuzhang.net/Radar/rss.xml
- Latent Space: https://latent.space/feeds/news.xml ；APP喵: https://www.appmiu.com/feed ；O站: https://openorigin.link/feed.xml ；蓝点网: https://www.landian.news/feed

## 来源搜索 URL（含条数与覆盖区间）

- X CVE 组 Latest：`(CVE OR POC OR exploit OR 0day) -is:retweet`，start_time 2026-12-14T23:00:00Z，三页 24＋25＋25 条，仅覆盖 12-15 22:49～23:00 UTC；relevancy 补搜 25 条、英文 relevancy 25 条
- X 工具组 Latest：`github.com (C2 OR "red team" OR nuclei)`，2 条；relevancy 补搜 8 条、发布补搜 5 条
- X 威胁组 Latest：`("malware analysis" OR "threat report" OR "threat actor")`，三页 25＋25＋21 条，回溯到 12-15 18:00 UTC；relevancy 补搜 24 条；供应链／AI agent 补搜 25 条；厂商补搜 25 条；泄露补搜 25 条
- X LWiS List：https://x.com/i/lists/1239330068461244424 （4 屏，去重 373，窗内 281，第 4 屏回溯到 12-14 15:23 UTC）
- SecureFlow：https://secureflow.scope-sentry.top/all （sf:id 未见 11，新内容 9）、https://secureflow.scope-sentry.top/community （新 4）、https://secureflow.scope-sentry.top/blog （新 2）
- pwn.watch：https://pwn.watch/feed.xml （新 0）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （24h 新 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1828 条，12-15 新增 2）
- nday.land：https://www.nday.land/?since=48h （2 页，新 63）；https://www.nday.land/discussed
- XFeed：https://xfeed.ai/data.json （Cloudflare 403，新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，约 380 分钟，高信号 0）
- Latent Space：https://latent.space/feeds/news.xml （新 1）
- APP喵：https://www.appmiu.com/feed （新 0）
- O站：https://openorigin.link/feed.xml 及 feed.xml?section=1、2、3、5、6、9、10、11、12（合并 308 帖，窗内未见 63，高信号 0；覆盖不完整，见报告头）
- 蓝点网：https://www.landian.news/feed （直连被断开，经出站代理 200；20 条，12-14 08:00～12-15 09:00 UTC），补充 https://www.landian.news/tech/security/feed ；高信号 3
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 30／security 3）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 423 期

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-15-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-15-x-security-digest.md`。  
**验收结果**：采集通过（X Latest 搜索与 LWiS List 均只读完成，LWiS 第 4 屏回溯到 12-14 15:23 UTC，覆盖完整 24 小时；CVE 组 Latest 三页只回溯约 11 分钟，已用 relevancy 补搜覆盖窗口；XFeed data.json 换 UA＋Referer 后仍为 Cloudflare 403，AI/TLDR 条目页、nday 漏洞页、Mailbird 公告页 403，forum.butian.net 连接失败，均已如实记录；蓝点网直连 TLS 被断开，经出站代理 200；O站 10 个请求均 200，但合并结果未覆盖窗口起点 12-14 23:00 UTC 至 12-15 00:13 UTC，已在报告头注明覆盖不完整；XFeed／资源雷达／APP喵／O站高信号 0 不计失败，蓝点网高信号 3）；核验链接通过（报告 176 个去重 URL：132 个直接 200；4 个蓝点网地址直连被断开，经出站代理 200；资源雷达 RSS 改 HTTP/1.1 后 200；tldrsec 换 UA＋Referer 后 200；24 个 AI/TLDR 条目页与 12 个 nday 漏洞页、Mailbird 公告页、XFeed data.json 为 403，保留并注明（AI/TLDR 条目链接均在订阅源中，安全类 3 条与 Mailbird 公告已用 WebFetch 核对正文）；forum.butian.net 连接失败，未核实原文；无 404，报告中未引用返回 404 的 ZDI 链接；报告中无 t.co 短链；引用的 57 个 X 帖子 id 与作者均与已落盘的 X 采集结果（含只读按 id 查询）一致）；成稿通过（10 个小节齐全，无空节；本期为周二，不加周刊节；IoC 小节含 Etugen、Mailbird、Unit 42、Bex、DEUTZ、Popup Maker、EXPMON 原样的指标；无利用代码、payload 或 PoC 步骤；已与 state.json 的 seen_ids 去重）；box 落盘与 state.json 更新、本机拷贝结果见交付说明。
