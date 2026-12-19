# X 安全情报晚报 · 2026-12-16（周三）

> 报告时间：2026-12-16 约 20:00（America/Santiago，周三），即 2026-12-17 约 07:00（香港时间）。非 X 信源采集于 2026-12-16 约 22:51 UTC（香港 12-17 06:51），X 只读采集约 22:52～23:05 UTC。
> **覆盖时长**：X 只读窗口为 2026-12-15 23:00 UTC 到 12-16 约 22:52 UTC（约 23 小时 52 分钟）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet）三页 25＋25＋25 条，只覆盖 12-16 22:45:34～22:52:07 UTC（约 7 分钟）。补搜：同查询 relevancy 25 条（12-16 01:36～20:06 UTC）；英文限定 relevancy 25 条（12-15 23:13～12-16 22:49 UTC）；厂商相关度补搜 25 条（12-16 00:48～22:45 UTC）；泄露／勒索相关度补搜 25 条（12-16 03:34～22:31 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **2** 条（12-16 02:59～05:46 UTC，均与安全无关）；工具相关度补搜 25 条（12-15 23:27～12-16 22:04 UTC）；安全工具发布相关度补搜 25 条（12-16 00:12～22:01 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 四页 24＋23＋25＋25 条，回溯到 12-16 15:30 UTC；威胁相关度补搜 25 条（12-15 23:02～12-16 20:28 UTC）；供应链／AI agent 安全相关度补搜 25 条（12-16 00:24～22:16 UTC）。
> - LWiS List 使用只读列表接口连续 4 屏（96、94、90、90 条），去重 **370** 条；第 4 屏已回溯到 12-15 16:44 UTC，越过窗口起点。窗内 **280** 条（转推 136、原创 77、回复 37、引用 30）。
> - 已落盘的 X 结果合并去重 **734** 条，窗内 **644** 条（全部不在 seen_ids）；关键词过滤后安全相关 **520** 条进入人工筛选（被转推帖的原文链接从返回结果的引用帖中取得）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 中 sf:id 未见 **19** 条，其中多条为前两期已报内容（Seebug 之外的 HackerOne 4266784／3935469／3934748、奇安信 PIZ 勒索分析、ZDI Apple 回顾的旧链接）。community 分类中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，新条目 **2**（先知社区 93690 议题征集、93688 挑战赛手册，均为活动通知）。blog 分类中「微信公众号」因 updatedAt 为 2025-02-17 跳过，7 天窗口新条目 **2**（ZDI Apple 回顾、ZDI-26-1268 Oracle XML DB）。
> pwn.watch 订阅源已拉取（200；50 条），最新条目仍为 Sun, 13 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。ExploitGrid exploits 与 KEV 期限均 200：最新 exploit 为 2026-12-15T19:00Z，**24 小时窗口内新条目 0**；48 小时内未见 egx id 的 52 条，多为 NemesIIS／IIS 相关。**CISA 官方 KEV 目录 1850 条**（catalogVersion 2026.12.16，dateReleased 2026-12-16T20:17:57Z），12-16 新增 **22** 条。
> nday.land「Just moved」（?since=48h）已拉 2 页，均 200，去重后 102 条，不在 seen_ids 的 **39** 条（+KEV 21、+PAT 9、+POC 8、+ANA 1）；窗口外置顶 2 条只计数。另看 https://www.nday.land/discussed ：近 7 天研究者讨论最多的是 NemesIIS CVE-2026-142748（74 人），其后为 IIS CVE-2026-105519（28 人）、IIS2Bleed CVE-2026-145705（21 人）、Vite CVE-2026-140097（12 人）、Oracle XML DB CVE-2026-127507（10 人）。nday 漏洞页 curl 返回 403，链接保留并注明。
> XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer（https://xfeed.ai/?kind=opensource）后仍为 **Cloudflare 403**；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：curl（浏览器 UA）返回 200。快照 **50** 条，时间跨度约 **497 分钟**（2026-12-16 14:06～22:24 UTC），不能视为已覆盖 24 小时；人工复核后**过筛高信号 1 条**：radar-57182「报道：美国司法部遭AI网络攻击，微软IIS漏洞波及全球56国」。
> Latent Space 新闻订阅源 200：**新简报 1 篇**，Wed, 16 Dec 2026 05:10:37 GMT「[AINews] GPT-6.3 Unshreds Paper and Shreds Minds」。
> APP喵 RSS **200**：/feed 12 条，最新为 12-13，已覆盖窗口；本窗口新条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:40、3:40、5:40、6:40、9:3、10:40、11:25、12:40）；按帖子 id 合并后 309 帖，最新 id **1724**（2026-12-16 20:49:26 UTC）；合并结果中窗口内最早一帖为 id 1601（2026-12-16 01:21 UTC），**窗口起点 12-15 23:00 UTC 到 12-16 01:21 UTC 之间没有抓到帖子**；「合并覆盖下限」按 id 计算为 id 1612（2026-12-16 03:44:25 UTC）。另用站点地图对照，id 1611 未出现在这 10 个源中。因此 **O站对完整窗口的覆盖不完整**，如实记录。窗内帖子 61 条、未见 **57** 条，主体为破限／破甲、账号／资源羊毛、闲聊与求助；1716「Jing RE Suite 2.0.0」为逆向插件，上期已对同一产品按规则跳过。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 直连失败（curl 返回 000，TLS 连接被断开），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，覆盖 2026-12-15 09:00～12-16 08:30 UTC，已覆盖窗口，无需 ?paged=2；另取安全资讯分类源作补充。窗内新的高信号 **1** 条：156000 ZeroSSL 完成中间证书切换、默认签发 P-384；156007 趋势科技 IIS 泄露为上期已报事件的中文后续报道，作为佐证链接；155992 罗马尼亚防弹主机为 12-14 已报。**蓝点网 高信号 1 条**。
> AI/TLDR 订阅源 200：本窗口新条目 **25**，其中 **security 类 3**；条目页 curl 返回 403，已用 WebFetch 读到正文。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。
> **周末周刊**：报告日期为周三，按规则**不加**「周末：阮一峰周刊精选」（10 个小节）；订阅源最新一期仍为第 423 期（已收录）。
> **验收**：见文末「验收结果」。

## 今日摘要

- **Cisco 同日发布 ASA／FTD 两份 VPN 公告**：VPN Web 服务器远程代码执行 CVE-2026-131524（CVSS 10.0，Cisco PSIRT 11 月已知在野利用），已入 CISA KEV，期限 12-19；另一份公告为远程访问 SSL VPN 认证绕过 CVE-2026-131525／131526／131527 等，由 Armadin 发现。https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV 、https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x
- **CISA 12-16 新增 22 条 KEV**：除 Cisco 外，还有 FortiWeb CVE-2026-142383、SAP NetWeaver ABAP SAML CVE-2026-120017、Veeam Service Provider Console CVE-2026-58072／58073、Windows HTTP.sys（IIS2Bleed）CVE-2026-145705 等，多数期限 12-19。https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- **Oracle XML DB 未授权远程代码执行「Oracle24Shell」CVE-2026-127507**（CVSS 9.8，影响 19.3～19.32、21.3～21.24、23.4.0～23.26.3），12 月 CSPU 修复，nday.land 记为 +POC。https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html 、https://www.oracle.com/security-alerts/cspudec2026.html
- **Linux 内核 kTLS 本地提权「Dirty Wrap」CVE-2026-145930**：已有公开 exploit，修复版本 6.1.195、6.6.165、6.12.122、6.18.68、7.3.9。https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html
- **供应链**：两名 Redis 工程师的 GitHub 账号被用于向 9 个仓库推送窃密 workflow，Redis 确认 26 个客户数据库备份被取走；Julia CI 密钥再次泄露。https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html 、https://thehackernews.com/2026/12/hackers-breach-julia-programming.html
- **NemesIIS 后续**：Cybersecurity Dive 报道超过 20 个美国联邦机构受到不同程度影响；AI 渗透框架 ARTEX 被曝提示注入（CVE-2026-151911），Thinkst 发布让 Artex agent 自行停止攻击的脚本。https://www.cybersecuritydive.com/news/cyberattacks-government-agencies-nemesiis-cisa-congress/886031/ 、https://blog.thinkst.com/2026/12/ask-artex-to-shut-itself-down.html
- **恶意软件与处置**：HashWhisker Windows RAT、RandReaper UEFI 擦除器；德国 BSI 借助 Keenadu 后门本身向受感染安卓设备弹出警告；PHP 预告 12-17 发布严重安全更新。https://www.recordedfuture.com/research/hashwhisker-windows-rat-analysis 、https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html 、https://www.php.net/archive/2026.php#2026-12-16-1

## CVE / POC / 漏洞

### 1. 【在野·KEV·期限 12-19】Cisco Secure Firewall ASA／FTD VPN Web 服务器 CVE-2026-131524
Cisco 12-16 16:00 GMT 发布公告：ASA 与 FTD 软件 VPN Web 服务器对内部缓冲区处理不当，未授权远程攻击者发送特制 HTTP 请求即可导致设备崩溃或**以 root 权限执行任意代码**，CVSS 10.0（CWE-122）。受影响的是启用了带 client-services 的 IKEv2 远程访问 VPN 或 SSL VPN（`crypto ikev2 enable` ＋ `client-services port`，或 `webvpn enable`）的设备；FMC 不受影响。**没有规避方案**，须升级到修复版本。Cisco PSIRT 称 2026 年 11 月已知在野利用，漏洞是在处理 TAC 支持案例时发现的；BleepingComputer 转述称修复已包含在 9 月安全加固版本中，但这些版本不含 SSL VPN 认证绕过的修复。CISA 12-16 加入 KEV，期限 2026-12-19；nday.land 近 7 天讨论 5 人。X 上 Dinosn 称已复现崩溃、尚未看到远程代码执行，仅为个人观察。
- X 原帖：https://x.com/Dinosn/status/2133284351483785519 、https://x.com/sathishdatwit/status/2133287593928175837 、https://x.com/BreachBeacon/status/2133284099578306850 （LWiS 列表转发：https://x.com/PyroTek3/status/2133281795831681418 、https://x.com/kmkz_security/status/2133324497436410229 ）
- 厂商公告：https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV
- 文章：https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/ 、https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-131524

### 2. 【新披露】Cisco ASA／FTD 远程访问 SSL VPN 认证绕过 CVE-2026-131525／131526／131527
Armadin 12-16 披露其发现的 Cisco ASA 与 FirePOWER 远程访问 VPN 认证绕过：未授权攻击者无需有效凭据、无需用户操作即可建立 VPN 会话并获得内网地址；Armadin 称公网可达的此类设备超过 15 万台。Cisco 同日发布公告 cisco-sa-asaftd-authbypass-h79qD82x：远程访问 SSL VPN 的多个漏洞可让未授权远程攻击者绕过认证获得有效 VPN 连接；其中 CVE-2026-131525（CVSS 7.4）源于认证过程中的逻辑错误，被拒绝的口令可能留下可复用的认证句柄；公告没有规避方案。两条公告涉及同一产品，建议一起核对修复版本。
- X 原帖：https://x.com/ArmadinSecurity/status/2133249067148771753 （LWiS 列表转发：https://x.com/h4wkst3r/status/2133257432382181401 ）、https://x.com/AndrewOliveau/status/2133252634526031965
- 厂商公告：https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x
- 研究：https://www.armadin.com/blog-posts/authentication-bypass-in-cisco-asa-and-firepower-remote-access-vpn

### 3. 【新披露·公开 PoC】Oracle Database XML DB「Oracle24Shell」CVE-2026-127507
Xint 研究员 Taisic Yun 发现：Oracle Database 的 XML DB 在校验登录前读取 Authorization 头时长度计算为负值，导致越界写入；有数据库网络访问权限且知道数据库名（Free 版为默认名）的攻击者无需账号即可在服务器上执行操作系统命令。CVSS 9.8。The Hacker News 转述：受影响 19.3～19.32、21.3～21.24、23.4.0～23.26.3，修复为 19.33 或更高、23.26.4 或更高，21c 由 12 月更新覆盖；Xint 称同类错误自 2002 年的 9.2.0.1 起存在。除 HTTPS 外，也可经数据库监听端口 TCP 1521 到达。Xint 表示尚不知有在野利用。缓解建议：把 1521 限制给可信客户端，不用时关闭 XML DB HTTP 路径；排查应看监听连接与主机进程日志，数据库登录记录看不到利用。ZDI-26-1268 为对应公告。nday.land 12-16 记为 +POC（10 名研究者讨论），X 上有人发布针对 Oracle Database Free 23.26.3 的验证代码，即**已有公开 PoC**。SecureFlow blog 收录 ZDI-26-1268。
- X 原帖：https://x.com/Dinosn/status/2133059268358095221 （LWiS 列表转发）、https://x.com/PyroTek3/status/2133243720745243125 （LWiS 列表转发 The Hacker News）
- 厂商公告：https://www.oracle.com/security-alerts/cspudec2026.html
- ZDI：https://www.zerodayinitiative.com/advisories/ZDI-26-1268/
- 文章：https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-127507

### 4. 【公开 exploit】Linux 内核 kTLS「Dirty Wrap」CVE-2026-145930 本地提权
kTLS 中的缺陷允许只能读取文件的程序让内核改写该文件的页缓存；在内存中改写 /bin/su 的缓存副本后，无权限本地用户可获得 root。研究者称在 Ubuntu、Debian、RHEL、Fedora 等 6 大发行版家族的默认配置上获得 root，并在主机已加载 kTLS 模块时从默认 Docker 容器逃逸到宿主机。修改只在内存中，磁盘完整性检查看不到。修复版本：6.1.195、6.6.165、6.12.122、6.18.68、7.3.9（12-14 发布）；Debian bookworm 发布时仍标记受影响。暂无修复时，可阻止 kTLS 模块加载（仅黑名单不够，bonding 会拉起它）。尚无公开利用报告。**已有公开 exploit**。
- X 原帖：https://x.com/Dinosn/status/2133307220414885896 （LWiS 列表转发 The Hacker News：https://x.com/PyroTek3/status/2133303865688629702 ）
- 文章：https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html

### 5. 【KEV·期限 12-19 为主】CISA 12-16 新增 22 条
- **FortiWeb CVE-2026-142383**：路径穿越导致认证绕过；X 转述 Lava Security 称攻击者正借此窃取配置并尝试进入内网服务器。期限 12-19。X：https://x.com/Gene_SD/status/2133264999451869195 、https://x.com/Azee_ca/status/2133303907673882698 ；NVD：https://nvd.nist.gov/vuln/detail/cve-2026-142383
- **SAP NetWeaver AS ABAP SAML2 CVE-2026-120017**：签名校验不当。期限 12-19。nday.land：https://www.nday.land/vuln/CVE-2026-120017
- **Veeam Service Provider Console CVE-2026-58072／CVE-2026-58073**：路径穿越与认证绕过。期限 12-19。nday.land：https://www.nday.land/vuln/CVE-2026-58073
- **Windows HTTP.sys CVE-2026-145705（IIS2Bleed）**：越界读取导致信息泄露；nday.land 近 7 天讨论 21 人。期限 12-19。nday.land：https://www.nday.land/vuln/CVE-2026-145705
- 其余：F5 BIG-IP CVE-2026-41225、Claris FileMaker Server CVE-2026-86934、Next.js CVE-2025-29927、Zyxel 防火墙 CVE-2022-0342、Liferay CVE-2025-4576／CVE-2025-4388／CVE-2024-25608、ADOdb CVE-2025-46337、Apache HTTP Server CVE-2024-38474、Argo CD CVE-2024-37152、Apache Tomcat CVE-2023-45648、Apple CVE-2022-32793／CVE-2022-26771（以上期限 12-19）；Chromium CVE-2024-3157、Adobe Experience Manager CVE-2025-54249、Grafana CVE-2025-4123（期限 12-30；Liferay CVE-2024-25608 亦为 12-30）。
- 12-15 加入的 vCenter CVE-2026-123903 与 ONLYOFFICE CVE-2026-142119 期限为 12-18。
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

### 6. 【预告】PHP 将于 12-17 发布严重安全更新
PHP 安全团队 12-16 预告：12-17 14:00～14:30 UTC（香港 12-17 22:00～22:30）发布安全版本，覆盖所有受支持的 PHP 版本，最高严重级别为 CRITICAL；被评为 CRITICAL 的问题需要非默认配置或少见部署。技术细节与修复版本将随发布公布。
- X 原帖：https://x.com/Dinosn/status/2133302454338965590
- 官方公告：https://www.php.net/archive/2026.php#2026-12-16-1

### 7. 【新披露】MediaTek 私有 Wi-Fi 驱动「SAEnguine」
研究者 12-12 发布：GL.iNet、ASUS、小米、TP-Link、Cudy 等部分路由器使用的 MediaTek 私有驱动 mt_wifi 存在多个严重问题，最严重的是附近任何人无需密码即可加入 WPA3 网络；研究者称未走负责任披露流程，部分漏洞在 MediaTek 源码中已修复但未进入厂商固件。X 上 12-16 被转发。建议关注厂商固件更新，有更新即安装。
- X 原帖：https://x.com/evilsocket/status/2133052522495623258 （LWiS 列表转发）、https://x.com/nyxgeek/status/2133033848501920187 （LWiS 列表转发）
- 研究：https://subjective.work/blog/saenguine/en.html

### 8. 【公开 PoC】nday.land 新增 +POC（只记录「已有公开 PoC」）
- **Keycloak CVE-2026-127227**：身份代理中可复用的代理后登录完成状态导致账号接管，12-16 +POC。https://www.nday.land/vuln/CVE-2026-127227
- **Siemens SIMATIC CVE-2026-58115**：认证绕过，12-16 +POC。https://www.nday.land/vuln/CVE-2026-58115
- **Apple iOS／iPadOS CVE-2026-84494**：缓冲区溢出／越界写入，12-16 +POC。https://www.nday.land/vuln/CVE-2026-84494
- **Vvveb CVE-2026-126380**（1.0.9.0 之前）、**Chamilo LMS CVE-2023-3533**、**Front End Users CVE-2026-83529**（上期已报）、**DataEase CVE-2025-64164**，均为 12-16 +POC。https://www.nday.land/vuln/CVE-2026-126380
- Oracle CVE-2026-127507 见第 3 条。

### 9. 【新披露／补丁】其他值得关注的漏洞
- **BaaRai ARTEX CVE-2026-151911**：被扫描的网站可通过页面中嵌入的指令让 ARTEX agent 执行 shell 命令，GitHub 安全公告评为 Critical；受影响 <= 0.7.0，修复 0.7.1。X：https://x.com/lioncladiron/status/2133224918246420727 、https://x.com/DailyDarkWeb/status/2132995278001057822 ；公告：https://github.com/BaaRai/ARTEX/security/advisories/GHSA-9fqx-7xv3-gj58
- **Windows RasMan 本地提权 CVE-2026-119853**：Tijme Gommers 12-16 发布分析，普通用户可通过 VPN 电话簿中的自定义 DLL 以 SYSTEM 加载 DLL，微软 11 月已修复。https://tij.me/blog/escalating-to-system-via-a-rasman-vpn-hang-up/ ；X：https://x.com/tijme/status/2133297458403037639
- **S3 兼容存储「上传链接窃取文件」**：evilsocket 转发的研究称数十种 S3 实现（含 CoreWeave、Supabase、MinIO）可被持有上传链接的人借助复制操作读取私有文件，至今 5 个 CVE，Supabase、Ceph、OpenStack、RustFS、Storj 等已修复，MinIO 与 Red Hat OpenShift Data Foundation 尚无修复。原帖为 12-15 14:00 UTC，窗口内被转发。X：https://x.com/evilsocket/status/2133003069256552959
- **mcp-atlassian CVE-2026-152979**（CVSS 10.0）：0.22.0 起、0.23.1 之前存在认证绕过，未授权可执行工具。X：https://x.com/cvedotnew/status/2133030159460557026 ；https://cve.new/CVE-2026-152979
- **ASUS GPU Tweak III CVE-2026-114203**（9.8，OS 命令注入）：X 帖称暂未发现公开 PoC，修复版本见华硕公告。X：https://x.com/FrankLi8123/status/2133139875507429881
- **F5 AI Guardrails and Red Team CVE-2026-144435**（CVSS 6.5，认证后 SSRF，在野利用）：需高权限管理员且开启非默认设置。X：https://x.com/FrankLi8123/status/2133130312439968126
- **Chrome 159** 修复 236 个漏洞，含 22 个 Critical；**Apache Tomcat 11.0.30** 修复 17 个漏洞。X：https://x.com/Daily_CyberSec/status/2133014889991901319 、https://x.com/Daily_CyberSec/status/2132995597447680211 ；文章：https://securityonline.info/chrome-159-security-update-236-flaws/ 、https://securityonline.info/apache-tomcat-security-update-11-0-30-17-flaws/
- **nday.land +PAT**：Vite CVE-2026-140097（置顶，12 人）、LMDeploy CVE-2025-66455、Rejetto HFS CVE-2026-61500、vLLM CVE-2026-59719／59718、Langflow CVE-2026-55255、Mistune CVE-2026-115355 等 9 条。https://www.nday.land/vuln/CVE-2026-140097

## 工具与 GitHub 发布

### 1. Thinkst：让 Artex agent 自行停止攻击
Thinkst 12-16 发布 artex-killa.py：在主机上运行后，访问该主机的 Artex agent 会报告自己收到的任务，并促使规划 agent 终止攻击；Canary 客户可启用 Artex-Killa 个性。属防御性工具。
- X 原帖：https://x.com/rad9800/status/2133196132515999821 （LWiS 列表转发：https://x.com/rad9800/status/2133331933983834282 ）
- 文章：https://blog.thinkst.com/2026/12/ask-artex-to-shut-itself-down.html

### 2. LASR 更新：结合 Microsoft DART 的 AI agent 入侵响应指南
cyb3rops 12-16：Microsoft 事件响应团队（DART）发布了针对 AI agent 驱动入侵的遏制与恢复指南；据此为 LASR 新增 8 项攻击面削减措施（其中 4 项高杠杆），并强化 8 项既有措施。
- X 原帖：https://x.com/cyb3rops/status/2133118375626772785
- Microsoft 指南：https://techcommunity.microsoft.com/blog/microsoft-defender-experts/containment-and-recovery-operation-guidance-in-the-fight-against-agentic-intrusi/4582026
- LASR：https://nextron-labs.github.io/LASR/
- 参考文章：https://www.thinkredactblue.com/blog/defending-against-agentic-offensive-frameworks

### 3. SkillSpector v2.14.0
KitPloit 介绍：AI agent 技能安全扫描器，在安装前检测 Claude Code、Codex 和 MCP 技能中的漏洞、恶意模式、提示注入、数据外传与供应链风险。
- X 原帖：https://x.com/KitPloit/status/2133271537629249778

### 4. CAPHound：在 BloodHound 中展示 Entra ID 条件访问策略
mnemonic 博客与 GitHub 仓库：把 roadrecon 导出的 Entra ID 条件访问策略转为 BloodHound OpenGraph，便于审计策略覆盖。
- X 原帖：https://x.com/ipurple/status/2133186390498406536 、https://x.com/ipurple/status/2133202485925843001
- 文章：https://www.mnemonic.io/resources/blog/caphound-entra-id-conditional-access-policies-in-bloodhound/
- GitHub：https://github.com/chryzsh/CAPHound

### 5. DeepHunter：威胁狩猎平台
ipurple 介绍：带仪表盘、狩猎分析库、每日自动执行狩猎查询与统计、趋势异常检测和时间线视图的威胁狩猎平台。
- X 原帖：https://x.com/ipurple/status/2133248680257822737
- GitHub：https://github.com/sebastiendamaye/deephunter

### 6. Guardian 1 Decider
Perplexity 发布的安全检测决策模型，用于对单条事件、差异或会话遥测（云、终端、供应链、agent 工具调用）做一次前向计算并输出校准分数；附内部基准 SecDetect。
- X 原帖：https://x.com/0x4D31/status/2133286285498302679 、https://x.com/perplexity_ai/status/2133285745096085539

### 7. Script Decompiler（osatool）
howardnoakley 发布：不运行即可反编译、反汇编 AppleScript 文件，并排查看源码与字节码，支持 Quick Look。
- X 原帖：https://x.com/howardnoakley/status/2133321272226664939
- 网页：https://melomac.com/osatool/

### 8. 进攻向开源工具（只记录发布）
- **loop**（R3DRUN3/loop）：Kubernetes 原生的 agent 化进攻框架。X：https://x.com/Dinosn/status/2133077495184543753 ；GitHub：https://github.com/R3DRUN3/loop
- **rehunt**（maldevo/rehunt）：增量侦察与漏洞狩猎框架。X：https://x.com/Dinosn/status/2133077672330723815 ；GitHub：https://github.com/maldevo/rehunt
- **SAPPER**：X 帖称是多智能体自动渗透工具，调用 nmap、nuclei，运行于 Kali；帖中未附仓库链接。X：https://x.com/didi_xbt/status/2133091597109637497

XFeed 开源、APP喵、O站本期高信号均为 0。资源雷达高信号 1 条并入 APT 节第 5 条。

## APT / Malware 分析

### 1. Redis：两名工程师的 GitHub 账号被用于推送窃密 workflow
The Hacker News 12-16：攻击者 12-14 使用两个被攻陷的 Redis 工程师 GitHub 账号，约 15 分钟内向 9 个 Redis 仓库推送 27 个提交，其中 26 个是窃密 workflow，目标之一是 memtier_benchmark 的签名环境，该环境持有 packages.redis.io APT 索引的签名私钥。Redis 12-16 声明：恶意 workflow 暴露了内部仓库凭据，攻击者另外取走了 26 个入门级客户数据库共 8.4 MB 备份数据；目前未发现被篡改的软件包或容器镜像，签名私钥是否被复制未说明，轮换正在进行。建议：升级前联系 Redis 支持，保持 APT 签名校验开启；Aikido 建议暂停自动升级，固定到 12-14 之前的版本并按摘要固定镜像。
- X 原帖：https://x.com/Dinosn/status/2133211330475684017 、https://x.com/2logics/status/2133314384826900568 （LWiS 列表转发：https://x.com/evilsocket/status/2133191546774372826 ）、https://x.com/gbhackers_news/status/2133260881157111909
- 报道：https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html 、https://gbhackers.com/redis-github-accounts-hacked/

### 2. Julia 编程语言 CI 密钥再次泄露
The Hacker News 12-16：Julia 项目披露 CI 系统的有效密钥被盗，包括 4 个 AWS 访问密钥、2 个 PyPI 发布令牌、1 个 SSH 部署密钥和 1 个 Cloudflare R2 访问密钥，均已吊销；原因是 5 月事件中暴露的密封密钥被复用于生态级密钥并再次泄露。项目称未发现被篡改的制品，但无法排除软件包服务器访问日志被窃取。项目吊销了 GPG 签名密钥并请求 Apple 吊销代码签名证书，旧版 Julia 可能无法通过签名校验；建议升级到 1.13.5 或 1.10.14。
- X 原帖：https://x.com/Dinosn/status/2133265698956681335
- 报道：https://thehackernews.com/2026/12/hackers-breach-julia-programming.html

### 3. HashWhisker：新的 Windows 远控木马
Recorded Future Insikt Group：在一个开放目录中发现此前未记录的 Windows RAT，含 22 条命令，可做文件管理、进程执行、截屏、键盘记录与文件窃取；样本无导入表，按哈希解析 API，配置经 RC4 加密。同目录还有改装的 Ligolo-mp 隧道工具。分析时 C2 已离线，尚未归因。IoC 见汇总节。
- X 原帖：https://x.com/Dinosn/status/2133218153727422856
- 分析：https://www.recordedfuture.com/research/hashwhisker-windows-rat-analysis

### 4. RandReaper：Rust 编写的 UEFI 擦除器
ESET 以「Rusty Boots」追踪一个与伊朗相关的威胁组织，2026 年 3 月下旬用 RandReaper 攻击一家与国防相关的以色列企业。UEFI 系统上擦除器以 RDRAND 生成随机数据重写所有块设备；传统 BIOS 上改写 MBR；安装器还会更换桌面壁纸。样本未签名，UEFI Secure Boot 应能阻止其运行。
- X 原帖：https://x.com/Dinosn/status/2133143603342098585
- 报道：https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html

### 5. NemesIIS 后续：联邦机构影响扩大，司法部紧急警报系统据报遭入侵
Cybersecurity Dive 12-16：知情人士称超过 20 个联邦机构至少受到一定程度影响，新报道的包括 HHS 与 USDA；Infrawatch 称 7 个机构 81 台服务器被入侵。华尔街见闻（资源雷达 radar-57182）转述《福布斯》：美国司法部紧急警报系统据报被利用 AI 工具攻击，研究人员在运行 Artex 的服务器上发现攻击日志；司法部称正在评估影响。X 上 cyb3rops 称 NemesIIS 已成为蠕虫，建议检查 IIS 服务器的出站日志，并排查 w3wp.exe 启动 PowerShell／certutil 下载加载器、SYSTEM 计划任务（事件 4698／106）和新增 Defender 排除项（事件 5007）。土耳其应急响应人员称 12-10 起有攻击从 103.96.1.40 利用 NemesIIS 入侵，归于 WeaXOR。
- X 原帖：https://x.com/cyb3rops/status/2133145926449729996 （LWiS 列表转发）、https://x.com/ElementalX2/status/2133306055195316570 （LWiS 列表转发：https://x.com/SwiftOnSecurity/status/2133258477992907161 ）
- 文章：https://www.cybersecuritydive.com/news/cyberattacks-government-agencies-nemesiis-cisa-congress/886031/
- 中文报道（资源雷达）：https://wallstreetcn.com/articles/3788282
- 中文后续（蓝点网，趋势科技）：https://www.landian.news/archives/156007.html
- Huntress（原帖 12-15 21:35 UTC，窗口内被转发）：https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet

### 6. 德国 BSI 向 Keenadu 感染设备发送屏幕警告
德国 BSI 从 12-16 起在感染 Keenadu 的安卓设备屏幕上显示警告：BSI 把受感染设备与控制服务器之间的流量引流到自有服务器，再向恶意软件发送指令显示警告。警告本身不清除感染，设备需安装干净固件。Keenadu 是出厂固件中预装的后门。
- X 原帖：https://x.com/Dinosn/status/2133266123327987735
- 报道：https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html

### 7. Kaspersky：利用 AI 模型与 PyInstaller 的 pickle 攻击
Kaspersky 12-16：Hugging Face 上的部分模型在加载时通过 pickle 反序列化执行脚本并建立反向 shell；另有 PyInstaller 打包文件中的 shellcode，以及 pickle 文件中的 shell 脚本与下载 Python 第二阶段的样本。建议只在完全可信环境中加载 pickle。
- X 原帖：https://x.com/Dinosn/status/2133143584006152458
- 分析：https://securelist.com/python-pickle-exploitation/122317/

### 8. DragonForce 滥用 TURN 与 MQTT 的后门
Lab52 分析（文章日期 2026-10-01，本期 X 转发）：DragonForce 滥用合法的 Microsoft Teams TURN 服务器中继后门通信；内存注入的 Go 后门 Shell.dll 用于初始部署，持久化后门经 javaw.exe 侧加载 jli.dll，并在 TURN 失败时改用 MQTT。
- X 原帖：https://x.com/Dinosn/status/2133074176718078443
- 分析：https://lab52.es/blog/backdoors-in-the-dungeon-turn-mqtt-abused-by-dragonforce/

### 9. 数据泄露披露
- **英国**：CDS Superstores（The Range、Wilko、Homebase）12-15 通知客户系统被访问；Sainsbury's 称 Food to Order 网站的客户信息可能被访问；Travelodge、Premier Inn、Gumtree 等此前已披露。https://hackread.com/uk-brands-range-travelodge-gumtree-sainsburys-breaches/ ；X：https://x.com/Dinosn/status/2133208770339893486
- **西班牙 Aena**：12-14 发现多个系统被未授权访问，包括停车预约平台，客户姓名、邮箱、电话和车牌可能被提取。X：https://x.com/H4ckmanac/status/2133290517937131773
- **西班牙 Milanuncios**：12-7 部分系统被访问，用户邮箱与收货地址泄露，已通知数据保护机构。X：https://x.com/H4ckmanac/status/2133291952061997540
- **New Look**：疑似遭网络攻击，暂停线上服务。X：https://x.com/Dinosn/status/2133259247379247121 ；文章：https://www.scworld.com/brief/new-look-suspends-online-services-amid-suspected-cyberattack
- **澳大利亚气象局**：Memory Hole 勒索团伙在泄露站列出该机构，属未经验证的声称。X：https://x.com/DailyDarkWeb/status/2133272392428601702

## SecureFlow 信息流精选

### community
- **先知社区**：2027阿里白帽大会议题征集（活动通知）。—— https://xz.aliyun.com/news/93690
- **先知社区**：阿里 Agent 攻防挑战赛参赛手册（活动通知）。—— https://xz.aliyun.com/news/93688

### blog
- **ZDI-Blog**：The Apple Security Update Review for December 2026（12 月 Apple 更新共 347 个不重复 CVE；上期已按同名内容报道）。—— https://www.thezdi.com/blog/2026/12/15/the-apple-security-update-review-for-december-2026
- **ZDI 公告**：ZDI-26-1268：Oracle Database XML DB Authorization Parsing Integer Underflow Remote Code Execution Vulnerability（见 CVE 节第 3 条）。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1268/

### BugBounty
- **HackerOne**：CSRF Protection Bypass Allows Bulk Mailbox Purge via Tokenless GET Requests in Roundcube 1.7.5。—— https://hackerone.com/reports/4166876
- **HackerOne**：Client can make a member trash a whole project they have no access to (zero click)。—— https://hackerone.com/reports/4215040
- **HackerOne（Revive adserver 系列，7 条）**：Cross-agency tracker access and takeover through tracker-edit.php。—— https://hackerone.com/reports/4247648 ；Cross-agency entity moves through automatic account switching。—— https://hackerone.com/reports/4275437 ；Reflected XSS in adlayer invocation colour settings。—— https://hackerone.com/reports/4249532 ；XML injection in VAST delivery of Inline Network Video Ad banners。—— https://hackerone.com/reports/4246200 ；Zone deletion and banner activation permissions not enforced in the API。—— https://hackerone.com/reports/4264891 ；Cross-agency channels can be used in banner delivery rules。—— https://hackerone.com/reports/4250617 ；Report scope field lists all agencies' websites to advertiser users。—— https://hackerone.com/reports/4260588

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **25** 条（其中 security 类 3 条），Latent Space 新简报 **1** 篇，合计 **26** 条。今天 AI 安全的重点：Allstate 在 SEC 文件中把感恩节前后的系统中断归因于 AI 驱动的网络攻击；Krebs 评论 ARTEX 等 AI 攻击平台正在放大技术债的代价；Google DeepMind 发布面向防御方的网络安全模型 Gemini Titanium，仅向经审核的 Fairwind Beacon 合作方开放。密码学方面，一篇主要由 OpenAI Codex 撰写的预印本声称椭圆曲线离散对数可在亚指数时间求解，尚未经同行评审，讨论认为对现用曲线仍不可行。

**安全**
- **Allstate 系统中断**：Allstate 在 12-15 的 SEC 文件中称 AI 驱动的网络攻击导致感恩节前后应用下线数周，11-18 首次发现可疑活动，调查仍在进行。https://ai-tldr.dev/releases/allstate-ai-driven-cyberattacks-outage/
- **Krebs：ARTEX 等 AI 攻击工具对技术债的冲击**：易用的 AI 攻击平台串联错误配置、已知漏洞与泄露凭据；Infrawatch 称一个使用者在微软修补后一天内通过 CVE-2026-142748 在 81 台美国政府服务器上植入 Web shell。https://ai-tldr.dev/releases/krebs-ai-attack-tools-tech-debt/
- **Anthropic 嵌入式评估原则**：提出 7 条原则，建议 2027 年立法，让持牌独立评估机构进驻前沿 AI 公司。https://ai-tldr.dev/releases/anthropic-embedded-evaluators-policy-principles/
- **Gemini Titanium**：SEC-bench Pro pass@1 为 92.2%，定价每百万输入／输出 token 6／30 美元；Google 称 Chrome 安全团队用它发现的已验证漏洞是同类模型的 5 倍。https://ai-tldr.dev/releases/google-gemini-titanium/
- **AI 撰写的椭圆曲线离散对数攻击声称**：声称 L[1/2] 复杂度，README 称尚无人类完整核对。https://ai-tldr.dev/releases/kaiyi-zhang-codex-ecdlp-l-half/

**Latent Space**
- **[AINews] GPT-6.3 Unshreds Paper and Shreds Minds**（12-16 05:10 GMT）：GPT-6.3 Astra 在 20 分钟内从俯拍扫描还原 4 份被碎纸机切碎的文件，并回顾碎纸还原的历史。https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/

**模型**
- **Gemini Live Duplex 1 与 Live 1**：实时语音 agent 模型与首个全双工模型。https://ai-tldr.dev/releases/google-gemini-live-duplex-1/
- **Gemini Decision 2**：更快的决策模型。https://ai-tldr.dev/releases/google-gemini-decision-2/

**工具与开源仓库**
- **Claude Code 2.1.349**：MCP 事件订阅，最多 64 个并发子 agent。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-349/
- **GitHub AI Scan**：仓库可每周自动扫描。https://ai-tldr.dev/releases/github-copilot-weekly-ai-scan/
- **Copilot Agent Merge**：可修复评审意见和代码扫描告警。https://ai-tldr.dev/releases/github-copilot-agent-merge-review-fixes/
- **Claude API tracing**：覆盖 MCP 调用、chat completions 与 Google Cloud。https://ai-tldr.dev/releases/anthropic-claude-api-tracing-mcp-chat-completions/
- **Codex CLI 0.178.0**：默认 GPT-6.3 Astra。https://ai-tldr.dev/releases/openai-codex-cli-0-178/
- **Anthropic Rust SDK** 公开测试。https://ai-tldr.dev/releases/anthropic-rust-sdk-beta/
- **Opensky**：仿照 OpenAI Skydive 的开源桌面 agent。https://ai-tldr.dev/releases/saadkamal-opensky/
- **Model Hardware Standard with Arm**。https://ai-tldr.dev/releases/anthropic-model-hardware-standard-arm/
- **Sign in with Claude** 测试版。https://ai-tldr.dev/releases/anthropic-sign-in-with-claude/

**研究、政策与行业**
- **Google FTC 和解**：10 亿美元，为学校提供无 AI 的搜索模式。https://ai-tldr.dev/releases/google-ftc-coppa-settlement-school-ai-search/
- **Protect Open Models** 公开信。https://ai-tldr.dev/releases/open-intelligence-foundation-protect-open-models-letter/
- **OpenAI 发布 Beal 猜想证明**。https://ai-tldr.dev/releases/openai-math-beals-conjecture/
- **RadAIBench**：前沿 AI 在 81%～93% 的完整 CT 报告中出现重大错误。https://ai-tldr.dev/releases/radaibench-ct-report-failures/

**低信号（只计数）**：video 1 条，另有压缩算法 ilogs、Go SDK 体积分析、Meta Muse 印度上线、Copilot Automations 等。

- 订阅源：https://ai-tldr.dev/feed.xml ；Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 可正常拉取（60 条），但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。

与 agent 相关、但来自其他信源的动态（已在前文展开，此处仅交叉提示）：ARTEX 被扫描网站提示注入（CVE 节第 9 条，https://github.com/BaaRai/ARTEX/security/advisories/GHSA-9fqx-7xv3-gj58 ）；Thinkst 让 Artex agent 自行停止攻击（工具节第 1 条，https://blog.thinkst.com/2026/12/ask-artex-to-shut-itself-down.html ）；Microsoft DART 的 AI agent 入侵响应指南与 LASR 更新（工具节第 2 条，https://techcommunity.microsoft.com/blog/microsoft-defender-experts/containment-and-recovery-operation-guidance-in-the-fight-against-agentic-intrusi/4582026 ）；SkillSpector 扫描 agent 技能（工具节第 3 条，https://x.com/KitPloit/status/2133271537629249778 ）。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **HashWhisker（Recorded Future，原文照抄）**：
  - SHA-256：fd03cd69a821f19b82f76f6f52cc2f3d13ec9714a6cf5699009644e74934c2cc
  - SHA-1：1fbd0baa66294628952c238dbe029e2a71817a9b
  - MD5：38f84188e006aa4e313921ccbb6b0565
  - C2：38[.]60[.]203[.]112:443
  - 开放目录：207[.]148[.]122[.]97
  - 文件路径：C:\Users\<user>\AppData\Local\Temp\settings.exe
  - 来源：https://www.recordedfuture.com/research/hashwhisker-windows-rat-analysis
- **DragonForce 相关 jli.dll（Lab52，原文照抄）**：SHA-256 6bbf10bcbef7ac5102b54c81137859891a3802dbacd888be90f990d50e18b0b4 （Lab52 注明该样本与本案加载器所用的 jli.dll 不同）。来源：https://lab52.es/blog/backdoors-in-the-dungeon-turn-mqtt-abused-by-dragonforce/
- **Kaspersky pickle 攻击中的 Hugging Face 感染模型（原文照抄）**：MD5 24299F5060A6236FF88AB2057F37CCAE ，压缩包名 star23-baller13.tar.gz ；反向连接 136.243.156.120[:]53252 。来源：https://securelist.com/python-pickle-exploitation/122317/
- **NemesIIS 攻击来源（X 帖，土耳其应急响应人员）**：103.96.1.40 。来源：https://x.com/Emrullah_A/status/2133317435889512758
- 其余条目：未见公开 IoC。

## LWiS 固定信源（每日交叉，不替代 X Latest）

- X List（只读）: https://x.com/i/lists/1239330068461244424 （4 屏，去重 370，窗内 280，第 4 屏回溯到 12-15 16:44 UTC）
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

- X CVE 组 Latest：`(CVE OR POC OR exploit OR 0day) -is:retweet`，start_time 2026-12-15T23:00:00Z，三页 25＋25＋25 条，仅覆盖 12-16 22:45～22:52 UTC；relevancy 补搜 25 条、英文 relevancy 25 条、厂商补搜 25 条、泄露补搜 25 条
- X 工具组 Latest：`github.com (C2 OR "red team" OR nuclei)`，2 条；relevancy 补搜 25 条、发布补搜 25 条
- X 威胁组 Latest：`("malware analysis" OR "threat report" OR "threat actor")`，四页 24＋23＋25＋25 条，回溯到 12-16 15:30 UTC；relevancy 补搜 25 条；供应链／AI agent 补搜 25 条
- X LWiS List：https://x.com/i/lists/1239330068461244424 （4 屏，去重 370，窗内 280，第 4 屏回溯到 12-15 16:44 UTC）
- SecureFlow：https://secureflow.scope-sentry.top/all （sf:id 未见 19）、https://secureflow.scope-sentry.top/community （新 2）、https://secureflow.scope-sentry.top/blog （新 2）
- pwn.watch：https://pwn.watch/feed.xml （新 0）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （24h 新 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1850 条，12-16 新增 22）
- nday.land：https://www.nday.land/?since=48h （2 页，新 39）；https://www.nday.land/discussed
- XFeed：https://xfeed.ai/data.json （Cloudflare 403，新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，约 497 分钟，高信号 1）
- Latent Space：https://latent.space/feeds/news.xml （新 1）
- APP喵：https://www.appmiu.com/feed （新 0）
- O站：https://openorigin.link/feed.xml 及 feed.xml?section=1、2、3、5、6、9、10、11、12（合并 309 帖，窗内未见 57，高信号 0；覆盖不完整，见报告头）
- 蓝点网：https://www.landian.news/feed （直连被断开，经出站代理 200；20 条，12-15 09:00～12-16 08:30 UTC），补充 https://www.landian.news/tech/security/feed ；高信号 1
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 25／security 3）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 423 期

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-16-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-16-x-security-digest.md`。  
**验收结果**：采集通过（X Latest 搜索与 LWiS List 均只读完成，LWiS 第 4 屏回溯到 12-15 16:44 UTC，覆盖完整窗口；CVE 组 Latest 三页只回溯约 7 分钟、威胁组 Latest 四页回溯到 15:30 UTC，已用 relevancy 补搜覆盖窗口；XFeed data.json 换 UA＋Referer 后仍为 Cloudflare 403，AI/TLDR 条目页、nday 漏洞页、Huntress 博客、Cybersecurity Dive、tl;dr sec 为 403，gbhackers 返回 520，securityonline 两篇连接失败，均已用订阅源、WebFetch 或 X 原帖核对或注明；蓝点网直连 TLS 被断开，经出站代理 200；O站 10 个请求均 200，但合并结果未覆盖窗口起点 12-15 23:00 UTC 至 12-16 01:21 UTC，已在报告头注明覆盖不完整；XFeed／APP喵／O站高信号 0 不计失败，资源雷达高信号 1，蓝点网高信号 1）；核验链接通过（报告 174 个去重 URL：130 个直接 200；ZDI 与 NVD 重试后 200；3 个蓝点网地址直连被断开，经出站代理 200；资源雷达 RSS 改 HTTP/1.1 后 200；25 个 AI/TLDR 条目页与 10 个 nday 漏洞页、Huntress、Cybersecurity Dive、tl;dr sec 为 403，gbhackers 为 520，保留并注明（相关正文已用 WebFetch 核对或来自订阅源）；securityonline 两篇从 box 连接失败，已用 WebFetch 核对正文；无 404；报告中无 t.co 短链；引用的 58 个 X 帖子 id 均在已落盘的 X 采集结果中，作者与 URL 中的用户名一致）；成稿通过（10 个小节齐全，无空节；本期为周三，不加周刊节；IoC 小节含 HashWhisker、DragonForce、Kaspersky pickle、NemesIIS 来源 IP 原样的指标；无利用代码、payload 或 PoC 步骤，公开 exploit／PoC 只写「已有公开 exploit／PoC」并附 nday 页面链接；已与 state.json 的 seen_ids 去重）；box 落盘与 state.json 更新、本机拷贝结果见交付说明。
