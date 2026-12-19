# X 安全情报晚报 · 2026-12-17（周四）

> 报告时间：2026-12-17 约 20:00（America/Santiago，周四），即 2026-12-18 约 07:00（香港时间）。非 X 信源采集于 2026-12-17 约 22:51 UTC（香港 12-18 06:51），X 只读采集约 22:52～23:00 UTC。
> **覆盖时长**：X 只读窗口为 2026-12-16 23:00 UTC 到 12-17 约 22:52 UTC（约 23 小时 52 分钟）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet，start_time 12-16 23:00 UTC）三页 25＋25＋25 条，只覆盖 12-17 22:43:23～22:52:45 UTC（约 9 分钟，被 “POC” 口语与无关内容刷屏）。补搜：同查询 relevancy 25 条（12-16 23:02～12-17 22:37 UTC）；英文限定 relevancy 25 条（12-17 01:00～22:26 UTC）；厂商相关度补搜 25 条（12-17 02:20～22:28 UTC）；泄露／勒索相关度补搜 23 条（12-16 23:34～12-17 21:38 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **2** 条（12-16 23:18～12-17 15:32 UTC，均为 X 长文且与安全工具发布关系不大）；工具相关度补搜 2 条（同上两条）；安全工具发布相关度补搜 25 条（12-17 00:06～21:54 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 四页 25＋25＋25＋25 条，回溯到 12-17 14:55 UTC；威胁相关度补搜 25 条（12-16 23:52～12-17 21:31 UTC）；供应链／AI agent 安全相关度补搜 25 条（12-16 23:00～12-17 22:48 UTC）。
> - LWiS List 使用只读列表接口连续 3 屏（97、97、94 条），去重 **288** 条；第 3 屏已回溯到 12-16 21:48 UTC，越过窗口起点。窗内 **276** 条（转推 101、原创 85、回复 55、引用 35）。
> - 已落盘的 X 结果合并去重 **625** 条，窗内 **613** 条（全部不在 seen_ids）；关键词过滤后安全相关 **452** 条进入人工筛选（被转推帖的原文链接从返回结果的引用帖中取得）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 中 sf:id 未见 **33** 条，其中部分为前两期已报内容（HackerOne Revive adserver 系列 7 条、Roundcube 4166876、先知 93690／93688、ZDI Apple 回顾）。community 分类中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，新条目 **2**（先知社区 93696 招聘帖，非技术帖；Seebug Paper 3549「MiniMax Code：面向智能体效率的 Harness 工程」）。blog 分类中「微信公众号」因 updatedAt 为 2025-02-17 跳过，7 天窗口新条目 **16**（均为 ZDI 公告 ZDI-26-1269～1284）。
> pwn.watch 订阅源已拉取（200；50 条），最新条目仍为 Sun, 13 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。ExploitGrid exploits 与 KEV 期限均 200：最新 exploit 为 2026-12-16T19:35:57Z，**24 小时窗口内新条目 0**；列表中未见 egx id 的 47 条均早于窗口起点，多为 NemesIIS／Oracle24Shell 相关，只计数。**CISA 官方 KEV 目录 1853 条**（dateReleased 2026-12-17T20:04:47Z），12-17 新增 **3** 条：Barracuda ESG CVE-2026-151754、Drupal Core CVE-2026-154269、Ping Identity PingAM CVE-2026-133146，期限均为 12-20。
> nday.land「Just moved」（?since=48h）已拉 2 页，均 200，去重后 100 条，不在 seen_ids 的 **61** 条（+ANA 28、+PAT 21、+POC 11、+KEV 1）；窗口外置顶条目只计数。另看 https://www.nday.land/discussed ：近 7 天研究者讨论较多的是 IIS2Bleed CVE-2026-145705（8 人），其后为 Vite CVE-2026-140097（3 人）、Node.js CVE-2026-143945（2 人）、Brotli CVE-2026-111497（2 人）。nday 漏洞页沿用上期结论（curl 403），链接保留并注明。
> XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer（https://xfeed.ai/?kind=opensource）后仍为 **Cloudflare 403**；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：curl（浏览器 UA）返回 200。快照 **50** 条，时间跨度约 **324 分钟**（2026-12-17 16:38～22:02 UTC），不能视为已覆盖 24 小时；主体为 Steam 冬促折扣、游戏福利与一般新闻，人工复核后**过筛高信号 0 条**（脚本初筛的 1 条为游戏折扣，人工剔除）。
> Latent Space 新闻订阅源 200：**新简报 1 篇**，Thu, 17 Dec 2026 08:45:17 GMT「[AINews] Gemini Titanium: frontier blue/red team cybersecurity」。
> APP喵 RSS **200**：/feed 12 条，最新为 Mon, 14 Dec 2026 14:56:26 +0000，已覆盖窗口；本窗口新条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:40、3:40、5:40、6:40、9:3、10:40、11:25、12:40）；按帖子 id 合并后 309 帖，最新 id **1849**（2026-12-17 20:12:06 UTC）。窗内最早一帖为 id 1733（2026-12-17 00:06:46 UTC）；站点地图显示 id 1724（12-16 20:49 UTC，窗口起点之前）与 1733 之间没有其他帖子，因此时间上已覆盖窗口起点。「合并覆盖下限」按 id 计算为 id 1767（12-17 06:51 UTC），原因是站点地图中的 1741、1763、1766 未出现在这 10 个源里；已只读打开这三帖的 Markdown 版，分别为提示词写作经验、云服务器推荐与换脸帖，均非高信号。窗内未见帖子 **58** 条，主体为破限／破甲、账号／资源羊毛、闲聊与求助。**O站 高信号 1 条**：1849（社区转述微信安卓版 8.0.80 修复的零点击问题，与 Citizen Lab 报告交叉）。
> **蓝点网**：https://www.landian.news/feed 直连失败（curl 返回 000，TLS 连接被断开），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，覆盖 2026-12-16 07:00～12-17 08:00 UTC，已覆盖窗口，无需 ?paged=2；另取安全资讯分类源作补充。窗内新条目 16 条，**高信号 3 条**：156143 iOS 摄像头权限绕过 CVE-2026-86990、156012 GitLab 修复 ExifTool 严重漏洞（12-15 期已报，作中文佐证）、156014 阿里云提醒 AK 泄露被盗刷；156142 Dirty Wrap 与 156141 PHP 更新预告为上期已报内容的中文后续。**蓝点网 高信号 3 条**。
> AI/TLDR 订阅源 200：本窗口新条目 **25**，其中 **security 类 0**。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。
> **周末周刊**：报告日期为周四；2026-12-12（周六）期已收录第 423 期，按规则**不加**「周末：阮一峰周刊精选」（10 个小节）；订阅源最新一期仍为第 423 期（已收录）。
> **验收**：见文末「验收结果」。

## 今日摘要

- **CISA 12-17 新增 3 条 KEV**：Barracuda Email Security Gateway 未授权命令注入 CVE-2026-151754（攻击者获得 root、植入持久化文件并删除日志）、Drupal Core JSON:API 信息泄露 CVE-2026-154269、Ping Identity PingAM 自助注册提权 CVE-2026-133146，期限均为 12-20。https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- **PHP 12-17 发布安全更新**：共修复 15 个漏洞，5 个评为 Critical（含 2003、2005 年起存在于 Apache 模块中的命令执行问题），修复版本 8.2.37、8.3.38、8.4.29、8.5.14、8.6.1。https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html
- **Node.js 26 JSON.parse 内存破坏 CVE-2026-143945**（Critical）：官方称已有针对官方二进制的远程代码执行被复现，修复 26.15.1。https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability
- **间谍软件与供应链事件**：Citizen Lab 披露 Candiru 针对安卓版微信的零点击利用链「BADFRIEND」，其控制台曾暴露在公网；1Password 公布 11 月事件根因（假招聘编码测试 → 个人设备 → 工作设备 → 窃取 GitHub 令牌 → 恶意代码进入生产）。https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/ 、https://1password.com/blog/security-incident-root-cause-remediation-nov-2026
- **恶意软件**：Iru 与 Moonlock 披露疑似伊朗背景的 RandApp 间谍活动（macOS NativeAOT 后门 DotNetAgent 与 Windows 后门 umpdc.dll）；ESET 发现经虚假投资平台传播、携带 133 个利用配置的安卓木马 GhostBroker。https://www.iru.com/blog/randapp-iranian-espionage-campaign 、https://www.bleepingcomputer.com/news/security/new-ghostbroker-android-malware-uses-133-exploits-to-root-devices/
- **数据泄露与关键基础设施**：Booking.com 通知用户第三方身份验证服务商遭入侵，护照、身份证与自拍照可能被访问；波兰能源集团 Orlen 遭网络攻击，普沃茨克炼油厂与 IT 系统断开、天然气交易暂停。https://tech-ish.com/2026/12/17/booking-com-id-check-breach-passports-selfies/ 、https://securityaffairs.com/205799/security/polands-energy-sector-faces-another-cyberattack-one-year-after-dynowiper.html
- **AI 安全**：Latent Space 新简报聚焦 Google 网络安全模型 Gemini Titanium；Shinigami 披露 Gemini CLI 处理不可信仓库时的宿主机代码执行 CVE-2026-12537。https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/ 、https://shinigami.so/research/gemini-cli-rce/

## CVE / POC / 漏洞

### 1. 【在野·KEV·期限 12-20】Barracuda Email Security Gateway CVE-2026-151754
Barracuda 12-16 披露：ESG 设备 Web 界面中处理设备自身邮件日志的组件未校验登录，能访问该界面的远程攻击者无需登录即可执行操作系统命令，CVSS 4.0 评分 9.2。Barracuda 称已发现影响少数 ESG 设备的利用活动，攻击者获得 root 权限、安装持久化恶意文件并删除日志；漏洞由 Mandiant 披露。命令以设备 Web 服务权限执行，Mandiant 称已安装的权限可能允许提升到 root。修复：9.2.x／9.3.x／9.4.x 安装补丁 BNSF-40690；9.1.x 及更早版本不再提供补丁，需升级到 9.4.0.033。开启自动补丁的设备已自动收到补丁；版本号低于 9.4.0.033 不一定表示未修补，应以是否安装 BNSF-40690 为准。打补丁不能清除已植入的文件，需排查异常文件、异常计划任务和日志缺口。CISA 12-17 加入 KEV，要求取证排查，期限 2026-12-20；nday.land 12-17 记为 +KEV。
- X 原帖：https://x.com/Dinosn/status/2133504298483085588 、https://x.com/DailyDarkWeb/status/2133596583233020085 、https://x.com/rtehrani/status/2133647196620784081 、https://x.com/donrodriguezr/status/2133690336887128575
- 厂商公告：https://trust.barracuda.com/security/cve-2026-151754
- 文章：https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-151754

### 2. 【在野·KEV·期限 12-20·公开 PoC】Drupal Core JSON:API 信息泄露 CVE-2026-154269
Drupal 安全公告 SA-CORE-2026-020（12-16）：核心 JSON:API 模块对受限数据和值的访问检查不足，未安装 JSON:API 模块的站点不受影响；公告写明「正在被在野利用」，由 Anthropic 的 OSS Scanner 发现。修复版本：12.0.1、11.5.1、11.4.15；已停止维护的 Drupal 10 也例外发布了 10.6.24。无法立即升级的站点可先卸载 JSON:API 模块；Drupal Steward 只能拦截部分已知攻击路径。CISA 12-17 加入 KEV，期限 2026-12-20。nday.land 12-17 记为 +POC（置顶，3 名研究者讨论），即**已有公开 PoC**。
- X 原帖：https://x.com/Dinosn/status/2133458652224688435 、https://x.com/CSec88/status/2133555875294204177 、https://x.com/1dayexploit/status/2133567293393125449 、https://x.com/PatchRadarDev/status/2133655306366226788
- 厂商公告：https://www.drupal.org/sa-core-2026-020
- NVD：https://nvd.nist.gov/vuln/detail/cve-2026-154269
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-154269

### 3. 【KEV·期限 12-20】Ping Identity PingAM 自助注册提权 CVE-2026-133146
CISA 描述：PingAM 的禁用输入列表不完整，攻击者可注册与保留身份同名的用户名，获得临时的、非预期的提升权限；影响默认、未加固且在顶层 realm 开放自助注册的自托管部署，包括部分使用 PingIDM 或 ForgeOps 的部署。CISA 12-17 加入 KEV，要求取证排查，期限 2026-12-20。
- X 原帖：https://x.com/BreachBeacon/status/2133661583540645948
- 厂商公告：https://support.pingidentity.com/s/article/SECADV202609-Privilege-Escalation-through-Self-Service-Registration-in-PingAM-and-ForgeOps-Platform-deployments
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

### 4. 【已发布·5 个 Critical】PHP 12-17 安全更新
PHP 12-17 发布安全版本，共修复 15 个漏洞，其中 5 个 Critical、3 个 High。The Hacker News 转述：两个 Critical 问题自 2003 年和 2005 年起就存在于 PHP 的 Apache 模块中，在服务器配置允许时可导致工作进程崩溃，且两者都已演示可执行命令；官方称评为 CRITICAL 的问题需要非默认配置或少见部署，各公告均未报告在野利用。修复版本 8.2.37、8.3.38、8.4.29、8.5.14、8.6.1。
- Critical：CVE-2026-151070（SQL 命令注入，可改变应用执行的 SQL 语句）、CVE-2026-150630 与 CVE-2026-151113（释放后使用，可能导致内存破坏或代码执行；CVE-2026-151113 位于 Apache 模块内部重定向处理，PHP-FPM 与 CGI 不受影响）、CVE-2026-150691（编译期间进程终止后清理不完整导致内存破坏）、CVE-2026-128988（操作系统命令注入）。
- High：CVE-2024-8928、CVE-2026-150185、CVE-2026-150739 等。
- 1dayexploit 称上述部分 CVE 已有公开 PoC，即**已有公开 PoC**。
- X 原帖：https://x.com/Dinosn/status/2133598883322155318 、https://x.com/kmkz_security/status/2133578066932769052 、https://x.com/1dayexploit/status/2133640168426876950 、https://x.com/VulnCue/status/2133694981080801463 、https://x.com/cyb3rops/status/2133496418694561915
- 官方公告：https://github.com/php/php-src/security/advisories 、https://www.php.net/archive/2026.php
- 文章：https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html
- 中文预告（蓝点网）：https://www.landian.news/archives/156141.html

### 5. 【Critical·已有公开 exploit 讨论】Node.js 26 JSON.parse 内存破坏 CVE-2026-143945
Node.js 项目公告：V8 14.6（Node.js 26 内置）在拒绝某些深层嵌套的畸形 JSON 时内部状态不一致，JSON.parse 按预期抛出 SyntaxError，但进程带着损坏的内存继续运行，try/catch 不能避免。远程未授权攻击者可令进程崩溃，项目方已复现针对官方 Node.js 26.15.0 二进制的远程代码执行；该利用对应用有若干前提（例如响应中回显解析后的 JSON、针对特定二进制、中间没有反向代理），但其他利用方式可能存在。受影响：26.x 至 26.15.0、27.0.0-alpha.0.3.0 及更早的 27 alpha；修复 26.15.1、27.0.0-alpha.0.4.0；24 与 22 不受影响。修复随 12-12 的常规版本发布，安全影响确认后才补发公告。nday.land 近 7 天讨论 2 人；X 上 1dayexploit 称已有公开 PoC。
- X 原帖：https://x.com/1dayexploit/status/2133674556330278963 、https://x.com/micci1841/status/2133696277917704611
- 官方公告：https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-143945

### 6. 【新披露·公开 exploit】Wallix Bastion 未授权远程代码执行
Synacktiv 12-17 发布公告 WSA-2026-10-0702：特权访问管理平台 Wallix Bastion 的 libsashimi（libssh 0.7.1 的分支）存在内存破坏问题，能访问 SSH 代理端口 22/tcp 的未授权攻击者可在 sashimi 服务上下文中执行命令，并借助该服务的高权限提升到 root，完全控制设备。受影响 12.0.x 至 12.0.26、12.1.0 至 12.4.x；修复 12.0.27、12.5.0。10-13 报告厂商，10-26 厂商发布修复。Synacktiv 同日公开了验证代码，即**已有公开 exploit**。
- X 原帖：https://x.com/Synacktiv/status/2133535210088300761
- 厂商公告：https://www.wallix.com/support-services/alerts/
- 研究公告：https://www.synacktiv.com/en/advisories/wallix-bastion-remote-code-execution

### 7. 【AI 编码工具·Critical】Gemini CLI 不可信仓库导致宿主机代码执行 CVE-2026-12537
Shinigami 12-17：0.39.1 之前的 Gemini CLI 在无界面（headless）模式下加载仓库中的 .gemini/.env 时不检查仓库是否可信；该文件中的 GEMINI_SANDBOX_PROXY_COMMAND 是沙箱启动器在宿主机上、启动沙箱之前执行的 shell 命令。在审查拉取请求的 CI 任务中，任何 PR 作者都可能在 runner 上执行代码（macOS Seatbelt 沙箱场景）。修复：Gemini CLI 0.39.1、run-gemini-cli 0.1.22。
- X 原帖：https://x.com/0xAsm0d3us/status/2133463131477401767
- 研究：https://shinigami.so/research/gemini-cli-rce/

### 8. 【新披露】VMware VMSA-2026-0012：ESX、vCenter、Workstation、Fusion 等多项漏洞
Broadcom 12-17 发布严重级别为 Critical 的公告 VMSA-2026-0012，涉及 CVE-2026-149556～CVE-2026-149568 共 13 个 CVE，CVSS 4.4～9.3，没有规避方案。其中 CVE-2026-149556 为 ESX、Workstation、Fusion 的 SVGA 设备堆越界访问（最高 9.3），启用 3D 图形加速的虚拟机中具有本地管理员权限的攻击者可能在宿主机上执行代码；CVE-2026-149557 为 Workstation、Fusion 共享文件夹 9PFS 功能的堆溢出（最高 9.3），启用共享文件夹的虚拟机中具有本地管理员权限的攻击者可能在宿主机上执行代码，9PFS 默认关闭。SecureFlow blog 同日收录 ZDI 公告 ZDI-26-1282／1283／1284（VMware Workstation HGFS 与 vmware-authd 本地提权）。
- X 原帖：https://x.com/PyroTek3/status/2133630005984866486 （LWiS 列表转发）
- 厂商公告：https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937
- ZDI：https://www.zerodayinitiative.com/advisories/ZDI-26-1282/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1283/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1284/

### 9. 【紧急更新·来源：蓝点网】GitLab 修复内置 ExifTool 严重漏洞 CVE-2026-151084
GitLab 补丁版本说明：ExifTool 13.20 至 13.68 之前的版本在复制标签时会执行图片元数据中特制 JSON 对象里的 Perl 代码，在特定条件下可能导致代码执行。GitLab.com 已修复；自托管 CE/EE 修复版本为 19.6.4、19.5.11、19.4.13；从源码编译的需确认系统 ExifTool 为 13.68 或更高。其他调用 ExifTool 的应用也应检查版本。12-15 期已报，本期蓝点网发布中文报道并称自托管版须立即升级。
- 厂商公告：https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-4-released/
- 中文报道（蓝点网）：https://www.landian.news/archives/156012.html

### 10. 【细节公开·来源：蓝点网】Apple CMCapture 摄像头权限绕过 CVE-2026-86990
蓝点网转述研究者 ordinal0 12-15 公开的细节：系统查找摄像头资源时未确认请求方是否为资源所有者，应用在用户拒绝摄像头权限后，可借用其他已授权应用创建的摄像头资源继续接收画面，且 iOS 绿色摄像头指示灯会熄灭。影响 iOS、iPadOS、macOS、visionOS；Apple 已在 2026-10-26 的更新中修复：iOS／iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2，visionOS 27.2。
- 中文报道（蓝点网）：https://www.landian.news/archives/156143.html
- 研究：https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/

### 11. 【研究公开】Cloudflare Workers 租户隔离被突破（已修复）
Hacktron 的 S1r1us 与 LiveOverflow 12-17 在 X 上发布研究：8 月 18 日两人突破 Cloudflare Workers 的租户隔离，借助两个漏洞读取其他客户内存中的数据，包括 Stripe 密钥、Cloudflare 内部 API 令牌与部署元数据。研究从 V8 的 n-day 问题（CVE-2026-85046，sort() 类型混淆）出发，结合此前 workerd 研究中的问题完成利用链；作者强调前沿模型能在补丁公开后数小时内把修复变成可用利用，依赖 V8 的下游项目需要重新评估威胁模型。Cloudflare 已修复两个漏洞，研究者获得 1 万美元赏金。
- X 原帖：https://x.com/S1r1u5_/status/2133597817180656121 、https://x.com/S1r1u5_/status/2133597848180760595
- 研究：https://www.hacktron.ai/blog/breaking-cloudflare-workers

### 12. 【研究公开】macOS securityd 向任意进程交出系统钥匙串主密钥
研究者 Nicolas Seriot：本地进程可通过旧版 CSSM 钥匙串接口从 securityd 取得系统钥匙串主密钥，无需提示，非管理员和沙箱进程也可调用；取得的密钥可用于离线解密系统钥匙串中的条目（如 Wi-Fi 密码）。影响 macOS 15.7.4 至 macOS 27.3 beta 2，macOS 27.3 修复。patrickwardle 在 LWiS 列表中转发。
- X 原帖：https://x.com/patrickwardle/status/2133671268956430638 （LWiS 列表转发）
- 研究：https://seriot.ch/security/macos_securityd_system.html

### 13. 【公开 exploit·上期已报】Linux 内核 kTLS「Dirty Wrap」CVE-2026-145930
上期已报。本期 X 上继续传播公开利用代码（nday.land 12-17 记为 +POC，置顶，6 名研究者讨论）；蓝点网中文报道补充：红帽评为本地攻击、评分 7.8，修复版本 6.1.195、6.6.165、6.12.122、6.18.68、7.3.9。
- X 原帖：https://x.com/LandscapeThreat/status/2133340288949342370 、https://x.com/Dinosn/status/2133404868312441150 、https://x.com/thecybersecguru/status/2133408652656849266
- 中文报道（蓝点网）：https://www.landian.news/archives/156142.html
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-145930

### 14. 【公开 PoC／补丁·其他】
- **Keycloak CVE-2026-127227**（上期已报 +POC）：本期 X 帖称该 9.6 分漏洞在使用外部身份代理时可让攻击者以任意本地账号（包括 realm 管理员）登录，公开 PoC 已在 GitHub，修复版本 26.8.3（Red Hat build 26.4.19）。X：https://x.com/thatstraw/status/2133694669582471673 、https://x.com/news0xhw/status/2133694607989051580 ；nday.land：https://www.nday.land/vuln/CVE-2026-127227
- **ServiceNow CVE-2026-138442**（CVSS 9.3）：X 帖称一次沙箱逃逸可让企业 AI 平台变成未授权代码执行，无需登录、无需点击。X：https://x.com/benfernandes/status/2133694576162402529 ；CVE：https://www.cve.org/CVERecord?id=CVE-2026-138442
- **Citrix NetScaler CVE-2026-141110**（CVSS 9.4）：X 帖称蜜罐中疑似 AI agent 使用公开两天的利用代码并在设备内活动 6 小时，属个人观察，未经独立核实。X：https://x.com/whyNexqor/status/2133460130016502254
- **Cisco ASA／FTD CVE-2026-131524**（上期已报）：CERT-FR 12-17 发布警报 CERTFR-2026-ALE-023；nday.land 12-16 记为 +POC。X：https://x.com/SwitHak/status/2133642728797876612 （LWiS 列表转发）；CERT-FR：https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-023/
- **Zimbra 本地提权系列（Rapid7 第 4 部分）**：四个本地提权问题，并演示一封邮件如何导致邮件服务器以 root 执行代码。X：https://x.com/Dinosn/status/2133572781434356158 ；文章：https://www.rapid7.com/blog/post/ve-zimbra-privilege-escalation-and-email-to-root-part-4
- **AMD 显卡 VBIOS 漏洞（来源：蓝点网）**：AMD 披露多代显卡 VBIOS 固件漏洞，部分可用于访问受保护数据或执行代码，需本地或物理访问；RX7000 有固件更新，RX5000／6000 因硬件限制不修复。中文报道：https://www.landian.news/archives/156011.html ；AMD：https://www.amd.com/en/resources/product-security/bulletin/amd-sb-6017.html
- **nday.land +POC**：StoreEngine CVE-2026-145179、Claris FileMaker Server CVE-2026-86934（12-16 已入 KEV）、Jupyter MCP Server CVE-2026-137189、GiveWP CVE-2026-111975、Kirki CVE-2026-8206 等，多为插件类，只计数。https://www.nday.land/vuln/CVE-2026-145179
- **nday.land +PAT**：Drupal core SA-CORE-2026-019 CVE-2026-136716（访问绕过，高危）、Argo CD CVE-2024-37152、Django 多项、Zarf CVE-2026-29064、SFTPGo CVE-2025-24366 等。https://www.nday.land/vuln/CVE-2026-136716
- **KEV 期限提醒**：12-18 到期的有 ONLYOFFICE CVE-2026-142119、vCenter CVE-2026-123903；12-19 到期的有 12-16 加入的 Cisco ASA／FTD CVE-2026-131524、SAP NetWeaver CVE-2026-120017、FortiWeb CVE-2026-142383、IIS2Bleed CVE-2026-145705 等。https://www.cisa.gov/known-exploited-vulnerabilities-catalog

## 工具与 GitHub 发布

### 1. Kumade：Windows 取证采集与现场响应工具
Yamato Security 发布 Kumade：受 Washizumaki 启发的 Windows 取证采集工具。可只采集关键分类数据并存到本地 USB、SFTP 服务器（内置 SFTP 服务）或 S3；可在 Windows 运行时或从 Linux 启动环境获取逻辑分区的逐位镜像；可从 VHDX、E01、DD 镜像提取取证痕迹；现场响应时可用 YARA 扫描进程内存与文件；还可用 Sigma 实时扫描 IIS 日志以发现近期针对 IIS 的攻击。
- X 原帖：https://x.com/SecurityYamato/status/2133492383505633403 （引用原帖：https://x.com/yamatosecurity/status/2133489908081996182 ）
- GitHub：https://github.com/Yamato-Security/kumade
- 文档：https://yamato-security.github.io/kumade/

### 2. VulnerableMCP：研究自动化 agent 行为的 MCP 蜜罐
ipurple 介绍：一个存在漏洞的 MCP 蜜罐，用于研究自动化 agent 如何与诱导性的、权限过大的工作流交互。
- X 原帖：https://x.com/ipurple/status/2133366821856186757
- GitHub：https://github.com/ThreatIntelligenceLab/VulnerableMCP

### 3. Frag 增加命令行与 agent 技能
garethheyes：Frag 新增命令行界面和技能，可供 agent 调用；随后更新支持 Cloudflare Quick Tunnels，便于在真实网站上使用而无需注册域名。
- X 原帖：https://x.com/garethheyes/status/2133590489299562888 、https://x.com/garethheyes/status/2133687876055712109
- GitHub：https://github.com/hackvertor/frag

### 4. ETWSyscallConsumer：Windows 系统调用跟踪
_winterknife_（LWiS 列表转发 SEKTOR7net）：基于 pywintrace 的 Python 消费者，读取 Windows Kernel Trace ETW 提供程序，记录目标进程的 SysCallEnter 事件及调用栈，无需测试签名模式；仅支持 64 位。
- X 原帖：https://x.com/_winterknife_/status/2133566236206264493 （LWiS 列表转发）
- GitHub：https://github.com/winterknife/EVENSTAR/tree/master/ETWSyscallConsumer

### 5. vmlab：一次性虚拟机工具
LWiS 列表转发：为弥补 Windows Sandbox 不能多开的问题而编写，可在数秒内创建一次性虚拟机，支持命令行与 MCP。
- X 原帖：https://x.com/maxime_tz/status/2133534858366292452 （LWiS 列表转发）
- GitHub：https://github.com/nmetulev/vmlab

### 6. 研究：在 Microsoft WESP 上构建 EDR
k4r4nx 12-15 博客（ipurple 转发）：逆向分析 Windows Endpoint Security Platform（WESP），在其上实现一个小型 EDR，测试哪些检测逻辑可以放在内核中完成。属研究性质，不是产品。
- X 原帖：https://x.com/ipurple/status/2133480498425110995
- 文章：https://k4r4nx.github.io/blog/bring-your-own-brain/

### 7. 进攻向开源工具（只记录发布）
- **Decepticon**：X 帖称是在授权范围内工作的开源红队 agent，由 LLM 循环选择工具并读取输出。X：https://x.com/Vats_Ankur452/status/2133401802569638058 ；GitHub：https://github.com/BitterSecurity/Decepticon
- **Thinkst artex-killa**（上期已报）：rad9800 再次推荐运行。X：https://x.com/rad9800/status/2133560367720927576 ；GitHub：https://github.com/thinkst/artex-killa/tree/main

XFeed 开源、APP喵本期高信号均为 0；资源雷达高信号 0；O站高信号条目并入 APT 节第 2 条。

## APT / Malware 分析

### 1. 1Password 公布 11 月安全事件根因与修复
1Password 12-17：2026 年 11 月，攻击者利用窃取的 GitHub 令牌下载 1Password 源代码，并推送恶意代码，发布流程将其部署到生产后端服务；攻击者借此下载了美国环境中部分用户的账户记录。1Password 称访问日志中没有证据表明保险库数据被访问或下载，下载的数据不能用于进入账户或保险库；恶意版本上线 24 分钟后回滚。时间线：11-14 冒充招聘者的人联系开发者，开发者在个人电脑上完成含恶意代码的「现场编码测试」；11-14～17 攻击者经 SSH 连接跳到开发者的 1Password Linux 工作设备并窃取其 CLI OAuth 令牌；11-17 下载仓库；11-19 恶意代码被标记为发布并自动部署到生产，同日下载数据、回滚并轮换凭据。已委托 CrowdStrike 验证调查与处置。SeanWrightSec 总结的教训：个人设备到企业设备的通路、未经评审即可标记部署的代码、未评审分支的工作流可访问仓库级密钥。
- X 原帖：https://x.com/alexanderchopan/status/2133667996258496604 、https://x.com/GrahamHelton3/status/2133634107728957557 、https://x.com/SeanWrightSec/status/2133679258497163752 、https://x.com/UK_Daniel_Card/status/2133683504106139969
- 官方说明：https://1password.com/blog/security-incident-root-cause-remediation-nov-2026

### 2. Citizen Lab：Candiru 针对安卓版微信的零点击利用链「BADFRIEND」
Citizen Lab 12-17 报告：间谍软件公司 Candiru 疑似开发了针对安卓版微信的零点击远程代码执行利用链，受害者只需打开或切回微信；利用链包括微信服务器上的两个问题（URL 校验、XML 属性注入）和安卓版微信中的四个问题（好友请求流程中的 SQL 注入、SQLCipher 库中的 SQL 注入、下载代码中的路径穿越、下载哈希校验逻辑问题）。研究者在一台疑似由 Candiru 运营的服务器上发现公开可读的日志，该服务器还托管了一个界面，看上去允许操作者或任何访客对任意微信用户发起利用（研究者未测试）；日志显示曾对以色列、芬兰、中国和也门的号码发起利用。研究者 10-1 向微信披露。报告称微信在 10-1 收到披露后很快在服务端缓解了该利用链，完整的客户端修复出现在 8.0.80 系列版本中。O站 1849 以社区帖转述该事件并提醒更新安卓版微信到 8.0.80 及以上。
- X 原帖：https://x.com/kmkz_security/status/2133581404537516357 （LWiS 列表转发）、https://x.com/winslow_1984/status/2133583711732187184 （LWiS 列表转发）
- 报告：https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/
- 社区帖（O站）：https://openorigin.link/msg?id=1849

### 3. RandApp：疑似伊朗背景的 macOS 与 Windows 间谍活动
Iru 12-17：12-8 其机器学习分类器发现一个 macOS 应用，12-10 时 VirusTotal 59 个引擎均未检出。该活动用仿冒 CBS News 的域名（2026 年 7 月起）和仿冒 Atlantic Council 的会议门户（8 月首次记录）投放，目标群体被评估为智库研究员、前官员和接受媒体采访的外部专家；Iru 未发现 Atlantic Council、CBS News 或 RAND 的系统受牵连，并以中等把握认为与伊朗国家有关联。仿冒页面显示虚假 Cloudflare 检查，要求 Mac 用户把命令粘贴到终端；下载的 RandApp 安装 .NET NativeAOT 编译的 C# 后门 DotNetAgent，伪装成「更新检查器」LaunchAgent，轮询 C2 执行 shell、下载和上传任务。Windows 访客则被投放单独的 C++ 后门 umpdc.dll。Moonlock Lab 同日在 X 上发布 RandApp 分析线索。IoC 见汇总节。
- X 原帖：https://x.com/patrickwardle/status/2133663325695467537 （LWiS 列表转发 Moonlock Lab：https://x.com/moonlock_lab/status/2133572019870449801 ）
- 分析：https://www.iru.com/blog/randapp-iranian-espionage-campaign

### 4. GhostBroker：携带 133 个利用配置的安卓木马
ESET 研究员 Lukáš Štefanko（BleepingComputer 12-17）：新安卓木马 GhostBroker 经虚假投资平台 AuroraEx 传播，内含 133 个针对不同机型、固件与内核版本的利用配置，利用两个本地提权漏洞 CVE-2026-43499（GhostLock）与 CVE-2026-43284（Dirty Frag）获取 root；ESET 称这是首个公开记录的在野使用 GhostLock 利用的安卓恶意软件。同一平台还分发窃取 Keychain 与加密钱包数据的 iOS 恶意软件 DarkSwordBroker。两者均不经官方应用商店，而是诱导受害者侧载；传播约始于 10 月下旬，最初针对中国用户，后扩展到西方市场。AuroraEx 被认为与恋爱投资诈骗有关。
- X 原帖：https://x.com/Dinosn/status/2133505534376468869
- 报道：https://www.bleepingcomputer.com/news/security/new-ghostbroker-android-malware-uses-133-exploits-to-root-devices/

### 5. 雇佣黑客组织 TA393 针对海湾地区战略行业的定向钓鱼
Proofpoint（The Hacker News 12-17）：TA393 在 2025 年 11 月至 2026 年 9 月间主要针对阿联酋、沙特的政府、投资和能源机构，以及为其服务的咨询公司、律所，采用低频、高度定向的凭据钓鱼，被评估为替一个或多个客户工作的雇佣黑客组织。它与 Bahamut 有重叠；与 4 月披露的、以中等把握归于 Bitter（TA397）的活动不同。超过三分之一的活动是用于维持关系的「无害开场对话」。
- X 原帖：https://x.com/Dinosn/status/2133504905188966449
- 报道：https://thehackernews.com/2026/12/suspected-hack-for-hire-group-targets.html

### 6. NemesIIS 后续：司法部确认遭入侵，Wiz 分析 6000 台 IIS 服务器上的攻击后活动
- 美国司法部向 Reuters 确认，其用于在紧急情况下通知司法部人员的遗留应急通信系统遭入侵，该系统已下线；此前 Forbes 报道 Gambit Security 发现攻击者误暴露的 ARTEX 日志，日志显示访问了据信存有政府雇员电话与短信的数据库。X：https://x.com/Dinosn/status/2133402376522379520 ；报道：https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/
- Wiz 12-15（本期 X 转发）：通过无代理扫描在 6000 多台云端 IIS 服务器上发现 NemesIIS 利用及攻击者执行的命令；大量被入侵服务器上的攻击者窃取 ASP.NET machine key，可用于伪造受信任的 ViewState 重新获得代码执行，因此被盗密钥的服务器在轮换密钥前仍可被利用。X：https://x.com/rst_cloud/status/2133469333514846522 ；分析：https://www.wiz.io/blog/nemesiis-aftermath-agentless-post-exploitation
- thegrugq 转发的分析称，一个被称为「LazyHotel」的俄语威胁行为者大规模利用 NemesIIS，扫描 3 万多个俄语区 IIS 实例，影响俄罗斯多家银行、政府、电信与高校机构（研究者个人命名与统计）。X：https://x.com/thegrugq/status/2133481632653078918 （LWiS 列表转发）

### 7. 波兰能源集团 Orlen 遭网络攻击
SecurityAffairs 12-17 引述 Reuters：Orlen 周四遭网络攻击，普沃茨克炼油厂被迫与 IT 系统断开，以「孤岛模式」运行；公司暂停在波兰电力交易所的天然气交易；部分加油站刷卡支付受影响，现金仍可使用；捷克子公司的燃油订单与配送一度受限。公司发言人称攻击「可能来自东方」。距 2025-12-29 针对波兰能源行业、使用 DynoWiper 的攻击约一年。
- X 原帖：https://x.com/DarkWebInformer/status/2133609195031118065 、https://x.com/Dinosn/status/2133598863747383796
- 报道：https://securityaffairs.com/205799/security/polands-energy-sector-faces-another-cyberattack-one-year-after-dynowiper.html

### 8. 数据泄露披露与调查
- **Booking.com**：开始通知用户，其使用的独立身份验证服务商发生安全事件，证件上的个人信息、验证时提交的图像与验证结果可能被未授权方访问；Booking.com 称自身系统未受影响。多家媒体推测该服务商为 AU10TIX（双方均未确认）。X：https://x.com/Dinosn/status/2133544047444922701 （LWiS 列表转发 IntCyberDigest：https://x.com/IntCyberDigest/status/2133528131566748118 ）；报道：https://tech-ish.com/2026/12/17/booking-com-id-check-breach-passports-selfies/
- **HyperJar**：第三方卡处理商遭入侵，成人与儿童用户的姓名、地址、电话及部分卡信息（卡号与有效期）被暴露，未发现 CVV 或 PIN 被访问。X：https://x.com/Dinosn/status/2133501561469096113 ；报道：https://www.theregister.com/security/2026/12/17/kids-card-details-caught-up-in-hyperjar-payment-processor-breach/5317049
- **OMEGA**：第三方支付连接模块漏洞被利用，2017～2021 年订单相关的客户姓名、邮箱、电话与购买金额可能被访问，支付卡与密码未受影响。X：https://x.com/Dinosn/status/2133399059985781164 ；报道：https://www.bleepingcomputer.com/news/security/luxury-watchmaker-omega-discloses-data-breach-impacting-customers/
- **Hostelworld**：12-10 系统漏洞被利用，住客姓名、邮箱、电话、预订日期与住宿信息可能暴露；此后出现含行程信息的 WhatsApp 诈骗消息。X：https://x.com/Dinosn/status/2133399167514952099 ；报道：https://www.bleepingcomputer.com/news/security/hostelworld-data-breach-exposes-guest-bookings-contact-details/
- **Abbott**：旗下癌症诊断业务（原 Exact Sciences）7 月遭攻击，监管披露数据汇总显示约 1445.9 万人受影响（SecurityWeek 未能独立核实）。X：https://x.com/Dinosn/status/2133526418256753049 ；报道：https://www.securityweek.com/abbott-data-breach-reportedly-impacts-14-5-million-people/
- **西班牙税务局 AEAT**：确认 12-4～9 攻击者使用有效的（可能被盗的）税务中介数字证书，通过 289 表格在线提交系统批量查询税号对应的个人与机构名称，受影响人数未公布。X：https://x.com/H4ckmanac/status/2133659394365608294
- **Bell Canada**：加拿大隐私专员 12-17 宣布对 Bell 11 月数据泄露展开调查，据报攻击者使用 AI 工具进入其内部系统。X：https://x.com/MondoABx/status/2133672934657212731 、https://x.com/paulvieira/status/2133585454167388278 ；公告：https://www.priv.gc.ca/en/opc-news/news-and-announcements/2026/nr-c_261217/
- **阿里云（来源：蓝点网）**：阿里云发布公告提醒用户防范因 AK（调用凭证）泄露导致的接口盗刷；蓝点网分析认为多与 AI 模型调用权限被转卖有关。建议监控告警、定期轮换凭证、使用最小权限子账号。https://www.landian.news/archives/156014.html
- **勒索与泄露声称（均未经验证）**：2027 Dataleaks 一次列出 24 个受害者（含马里兰州总检察长办公室、Legal Aid NSW）；MedusaLocker 声称入侵印度 GSTN；Azur 将对艾伯塔省政府的列出标为「已泄露」；Trezor 与物流商 Skladon 的 4 万余条订单记录被声称出售；Asiana Airlines 1500 万条记录被声称出售。X：https://x.com/DailyDarkWeb/status/2133364496060022833 、https://x.com/DailyDarkWeb/status/2133650235025191400 、https://x.com/DailyDarkWeb/status/2133641303330070539 、https://x.com/DarkWebInformer/status/2133667668578210022 、https://x.com/MonThreat/status/2133677824607154260

### 9. 其他威胁动态
- **Silver Fox**：f1tym1 称这一历来以亚洲为目标的威胁行为者疑似通过 Telegram 向白俄罗斯扩展（页面有自动访问拦截，未能读取正文）。X：https://x.com/f1tym1/status/2133677588576870600
- **UAC-0244**：Tavahin 概述其伪装成「乌克兰女王」的诱饵按平台分流，Windows 投放从 Telegram 获取 C2 地址的 PowerShell RAT SilentLoop 与反向 SOCKS5 植入，安卓投放窃取联系人、照片和位置的 CamelSpy（帖中未附原文链接）。X：https://x.com/Tavahin/status/2133658741887098936
- **AI agent 技能供应链**：Bloom Security 发现多家企业（含财富 500 强）的 AI agent 下载了它以过时 agent 技能中引用的名称发布的无害软件包，暴露出潜在供应链攻击路径。X：https://x.com/TweetThreatNews/status/2133695781588636087 、https://x.com/unccno/status/2133601429822828572

## SecureFlow 信息流精选

### community
- **Seebug Paper**：MiniMax Code：面向智能体效率的 Harness 工程（12-16 17:49 北京时间发布，早于本报告窗口起点，标题来自 SecureFlow；原文页面本次 curl 与 WebFetch 均返回 521，未能读取正文）。—— https://paper.seebug.org/3549
- **先知社区**：阿里云安全招聘二进制安全研究专家（招聘帖，非技术内容）。—— https://xz.aliyun.com/news/93696

### blog
- **ZDI 公告 ZDI-26-1269**：(0Day) Siemens SICAM FCM Configurator 目录穿越远程代码执行。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1269/
- **ZDI-26-1281**：Siemens SICAM FSI Manager 硬编码凭据认证绕过。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1281/
- **ZDI-26-1275**：(Pwn2Own) LiteLLM GOOGLE_EXTERNAL_ACCOUNT_ALLOW_EXECUTABLES 安全特性绕过。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1275/
- **ZDI-26-1276**：KeePassXC 浏览器集成授权不当导致信息泄露。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1276/
- **ZDI-26-1277**：ClamAV UPX 处理堆溢出远程代码执行。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1277/
- **ZDI-26-1270**：Cisco Snort VBA 提取越界读取信息泄露。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1270/
- **ZDI-26-1271／1272／1273／1274**：Dassault Systèmes eDrawings 文件解析远程代码执行（4 条）。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1271/
- **ZDI-26-1278／1279／1280**：Apple macOS PTX／USD 文件解析远程代码执行（3 条）。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1279/
- **ZDI-26-1282／1283／1284**：VMware Workstation 本地提权（见 CVE 节第 8 条）。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1282/

### BugBounty
- **HackerOne**：Unauthenticated Stored XSS via SVG Thumbnail Proxy on api.openverse.org。—— https://hackerone.com/reports/4203838
- **HackerOne**：[$250] libfilezilla reuses plaintext HTTP connection for HTTPS, exposing Authorization。—— https://hackerone.com/reports/4188849
- **HackerOne**：Managers without the delete items permission can delete trackers。—— https://hackerone.com/reports/4322580

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **25** 条（其中 security 类 0 条），Latent Space 新简报 **1** 篇，合计 **26** 条。今天 AI 圈的重点是安全模型：Latent Space 新简报详述 Google 与 Wiz 合作的网络安全模型 Gemini Titanium，覆盖漏洞发现、可利用性判断、授权渗透测试与补丁生成，仅通过 Fairwind Beacon 向经审核的关键基础设施运营方、盟国政府和安全测试机构开放。AI 编码工具的安全问题也较突出：Shinigami 披露 Gemini CLI 处理不可信仓库时的宿主机代码执行（见 CVE 节第 7 条），X 上 Bloom Security 指出过时 agent 技能引用的软件包名可能成为供应链入口。产品方面，Claude 推出跨应用听写与实时翻译，Meta 开放 Muse 实时语音 API，Mistral 发布第五代开放权重预览版。

**Latent Space（来源：Latent Space）**
- **[AINews] Gemini Titanium: frontier blue/red team cybersecurity**（12-17 08:45 GMT）：Chrome 团队借助 CodeMender 与 Titanium 在 Chromium 中发现 140 个此前未知的漏洞；Titanium 在 ExploitBench PLUS 上证明 52 个 Chrome JS 引擎已知漏洞中有 33 个可导致代码执行（63.5%）；在内部测试中让其他 AI 系统执行不可信内容中隐藏指令的比例为 65.3%，而在 Gray Swan 间接提示注入基准上自身被攻破的比例为 0.3%；API 价格为每百万输入／输出 token 6／30 美元。https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/

**安全相关（AI/TLDR 未标 security，按内容列出）**
- **GitHub agentic autofix**：可通过 REST API 把代码扫描告警批量交给 Copilot 自动修复。https://ai-tldr.dev/releases/github-agentic-autofix-rest-api/
- **Enterprise Frontier Safeguards**：基于 Claude 开发的应用可向自己的客户提供零数据保留。https://ai-tldr.dev/releases/anthropic-efs-zdr-for-customers/
- **Claude Code 2.1.352**：一次评审整条堆叠分支，管理员可把 MCP 工具权限限制到单个参数。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-352/
- **Google 暂停一家初创公司的整个 GCP 项目**：起因是怀疑违反 Gemini 条款，未说明具体行为。https://ai-tldr.dev/releases/canarics-gcp-project-suspension/
- 交叉：Gemini CLI CVE-2026-12537（CVE 节第 7 条，https://shinigami.so/research/gemini-cli-rce/ ）；AI agent 技能供应链（APT 节第 9 条，https://x.com/TweetThreatNews/status/2133695781588636087 ）。

**模型**
- **Muse Realtime Voice**：Meta 向开发者开放 Muse 的语音模型 API。https://ai-tldr.dev/releases/meta-muse-realtime-voice-api/
- **Mistral 5 Flash 与 Mistral 5 Nano**：与 NVIDIA 合作的开放权重 MoE 预览版。https://ai-tldr.dev/releases/mistral-5-flash-nano-preview/
- **EmbeddingGemma for Biomedicine**：把医学影像、临床文本与单细胞数据映射到同一空间的开放嵌入模型。https://ai-tldr.dev/releases/google-embeddinggemma-biomed/
- **Muse Video 2 与 Muse Image 2**：Meta 新的视频与图像模型。https://ai-tldr.dev/releases/meta-muse-video-2-image-2/

**工具与开源仓库**
- **Claude quick write**：在几乎任何应用中听写或代写，并支持手机实时翻译。https://ai-tldr.dev/releases/anthropic-claude-quick-write-live-translation/
- **ChatGPT Sheets**：在 ChatGPT Space 中协作编辑表格。https://ai-tldr.dev/releases/openai-chatgpt-sheets-space/
- **GitHub Copilot 云端会话**：通过 dotfiles 同步个人技能与 agent。https://ai-tldr.dev/releases/github-copilot-cloud-dotfiles-customizations/
- **Claude for Microsoft 365**：新的 Word 修订视图、更快的幻灯片与管理控制台。https://ai-tldr.dev/releases/anthropic-claude-microsoft-365-redlining-admin-console/
- **Claude API OpenTelemetry 导出**结束测试。https://ai-tldr.dev/releases/anthropic-claude-api-opentelemetry-ga/
- **OpenCode 2.6.0**：桌面应用改用 Rune 运行时。https://ai-tldr.dev/releases/anomalyco-opencode-2-6-0/
- **MCP Apps 进入 GitHub Copilot 应用**（公开预览）。https://ai-tldr.dev/releases/github-copilot-app-mcp-apps/
- **GitHub Copilot in Xcode** 正式可用。https://ai-tldr.dev/releases/github-copilot-xcode-ga/

**研究、基准与行业**
- **Claude Conjectures**：Anthropic 公开由大量 Claude agent 梳理的生物学线索目录，并提供 1 亿美元资助。https://ai-tldr.dev/releases/anthropic-claude-conjectures/
- **Alpöge–Anonymous–Claude 证明**：MIT 检查页面显示 41 个 Lean 证明全部通过。https://ai-tldr.dev/releases/alpoge-anon-claude-lean-proofs-verified/
- **OpenAI 自助微调 API** 提前三周关闭。https://ai-tldr.dev/releases/openai-self-serve-fine-tuning-api-shutdown/
- **DeepSeek V4.1 Flash 1214**：在 Requesty 编码基准上并列第 4，每任务约 0.13 美元。https://ai-tldr.dev/releases/requesty-deepseek-v4-1-flash-1214-coding-benchmark/

**低信号（只计数）**：video 5 条（含 Gemini Titanium 解读、Perplexity Hydra 1 Flash、OpenAI Skydive 等），showcase 1 条已在研究中列出。

- 订阅源：https://ai-tldr.dev/feed.xml ；Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 可正常拉取（60 条），但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。

与 agent 相关、但来自其他信源的动态（已在前文展开，此处仅交叉提示）：Gemini CLI 不可信仓库导致宿主机代码执行（CVE 节第 7 条，https://shinigami.so/research/gemini-cli-rce/ ）；VulnerableMCP 蜜罐研究自动化 agent 行为（工具节第 2 条，https://github.com/ThreatIntelligenceLab/VulnerableMCP ）；Frag 增加 agent 技能（工具节第 3 条，https://github.com/hackvertor/frag ）；AI agent 技能引用的过时软件包名可能成为供应链入口（APT 节第 9 条，https://x.com/TweetThreatNews/status/2133695781588636087 ）；Seebug Paper 的 MiniMax Code 智能体 Harness 工程（SecureFlow 节，https://paper.seebug.org/3549 ）。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **RandApp／DotNetAgent（Iru 报告，原文照抄）**：
  - SHA-256（十二月通用构建 RandApp）：afa276e9e3539bf0ba3f946b837fff9013911693b70be4da7118b92f08c7e357
  - SHA-256（arm64 切片）：8a21ce8b7448f7fae8e1a4122b581d1c0f91952f32c3c83a313fe9123b139930
  - SHA-256（七月通用构建）：a10f2262f00dbabd45ef9c0646537175515b4a11abd6bcb919bca59d1c2bcd3e
  - SHA-256（诱饵页 HTML）：4fea302b4c2c150aa42e2779d15c2101501d0748a5c934d3db225ffd91f320db
  - SHA-256（Windows 后门 umpdc.dll）：a161b00ecc60e4c53924921336d394f2fc44b2f8f5929738b3015e420ab0b03b
  - SHA-256（Windows COM 处理程序 comdll.dll）：e1b8f23f390256f5e162c99a579c871cf2d215d932943fe4096e60c9e200a21f
  - C2 域名：politicsurvey[.]com 、politicrand[.]org ；备用名 apoliticsurvey[.]com ～ dpoliticsurvey[.]com 、apoliticrand[.]org ～ dpoliticrand[.]org
  - 诱饵域名：meet.atlanticcouncil[.]co 、atlanticcouncil[.]co 、meet.atlanticcouncil[.]live 、cbsnews[.]date
  - IP：89.117.0[.]134 、194.0.206[.]18 、95.164.93[.]127 、77.239.120[.]155 、185.53.179[.]146
  - 主机痕迹：~/Library/Application Support/updatecheckerApp/myrandapp ；~/Library/LaunchAgents/com.updatechecker.myrandapp.plist ；C:\ProgramData\umpdc.dll ；C:\ProgramData\comdll.dll
  - 来源：https://www.iru.com/blog/randapp-iranian-espionage-campaign
- **勒索声称中出现的受害方域名（X 帖，按原样去混淆抄录，均为未经验证的声称）**：kptc[.]com[.]kw 、steptoe-johnson[.]com 、digitec[.]ch 、eink[.]com 、gst[.]gov[.]in 、prima[.]it 。来源：https://x.com/DailyDarkWeb/status/2133349692549349879 、https://x.com/DailyDarkWeb/status/2133650235025191400
- 其余条目：未见公开 IoC。

## LWiS 固定信源（每日交叉，不替代 X Latest）

- X List（只读）: https://x.com/i/lists/1239330068461244424 （3 屏，去重 288，窗内 276，第 3 屏回溯到 12-16 21:48 UTC）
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

- X CVE 组 Latest：`(CVE OR POC OR exploit OR 0day) -is:retweet`，start_time 2026-12-16T23:00:00Z，三页 25＋25＋25 条，仅覆盖 12-17 22:43～22:52 UTC；relevancy 补搜 25 条、英文 relevancy 25 条、厂商补搜 25 条、泄露补搜 23 条
- X 工具组 Latest：`github.com (C2 OR "red team" OR nuclei)`，2 条；relevancy 补搜 2 条、发布补搜 25 条
- X 威胁组 Latest：`("malware analysis" OR "threat report" OR "threat actor")`，四页 25＋25＋25＋25 条，回溯到 12-17 14:55 UTC；relevancy 补搜 25 条；供应链／AI agent 补搜 25 条
- X LWiS List：https://x.com/i/lists/1239330068461244424 （3 屏，去重 288，窗内 276，第 3 屏回溯到 12-16 21:48 UTC）
- SecureFlow：https://secureflow.scope-sentry.top/all （sf:id 未见 33）、https://secureflow.scope-sentry.top/community （新 2）、https://secureflow.scope-sentry.top/blog （新 16）
- pwn.watch：https://pwn.watch/feed.xml （新 0）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （24h 新 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1853 条，12-17 新增 3）
- nday.land：https://www.nday.land/?since=48h （2 页，新 61）；https://www.nday.land/discussed
- XFeed：https://xfeed.ai/data.json （Cloudflare 403，新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，约 324 分钟，高信号 0）
- Latent Space：https://latent.space/feeds/news.xml （新 1）
- APP喵：https://www.appmiu.com/feed （https://www.appmiu.com/ ，新 0，高信号 0）
- O站：https://openorigin.link/feed.xml 及 feed.xml?section=1、2、3、5、6、9、10、11、12（首页 https://openorigin.link/ ；合并 309 帖，窗内未见 58，高信号 1）
- 蓝点网：https://www.landian.news/feed （直连被断开，经出站代理 200；20 条，12-16 07:00～12-17 08:00 UTC），补充 https://www.landian.news/tech/security/feed ；高信号 3
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 25／security 0）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 423 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html （周六 12-12 期已收录）

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-17-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-17-x-security-digest.md`。  
**验收结果**：采集通过（X Latest 搜索与 LWiS List 均只读完成，LWiS 第 3 屏回溯到 12-16 21:48 UTC，覆盖完整窗口；CVE 组 Latest 三页只回溯约 9 分钟、威胁组 Latest 四页回溯到 14:55 UTC，已用 relevancy 补搜覆盖窗口；XFeed data.json 换 UA＋Referer 后仍为 Cloudflare 403，AI/TLDR 条目页、nday 漏洞页、tl;dr sec 为 403，Seebug Paper 页面返回 521，均已用订阅源、WebFetch 或 X 原帖核对或注明；蓝点网直连 TLS 被断开，经出站代理 200；O站 10 个请求均 200，站点地图核对后时间上覆盖窗口起点，3 个未出现在 RSS 中的帖子已核对为低信号；XFeed／APP喵高信号 0、资源雷达高信号 0 不计失败，O站高信号 1，蓝点网高信号 3）；核验链接通过（报告 204 个去重 URL：166 个直接 200；8 个蓝点网地址直连被断开，经出站代理 200；20 个 AI/TLDR 条目页、7 个 nday 漏洞页、XFeed data.json、tl;dr sec 为 403，保留并注明（相关正文已用 WebFetch 核对或来自订阅源）；Seebug Paper 页面返回 521，已注明；无 404；报告中无 t.co 短链；引用的 X 帖子 id 均在已落盘的 X 采集结果中，作者与 URL 中的用户名一致）；成稿通过（10 个小节齐全，无空节；本期为周四，且 12-12 周六期已收录第 423 期周刊，不加周刊节；IoC 小节含 RandApp／DotNetAgent 与勒索声称域名，按来源原样抄录；无利用代码、payload 或 PoC 步骤，公开 exploit／PoC 只写「已有公开 exploit／PoC」并附 nday 页面链接；已与 state.json 的 seen_ids 去重）；box 落盘与 state.json 更新、本机拷贝结果见交付说明。
