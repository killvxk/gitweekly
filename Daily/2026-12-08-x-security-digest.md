# X 安全情报晚报 · 2026-12-08（周二）

> 报告时间：2026-12-08 约 20:00（America/Santiago，周二），即 2026-12-09 约 07:00（香港时间）。采集完成于 2026-12-08T22:58:44Z（12-09 06:58 香港时间）。
> **覆盖时长**：X 只读窗口为 2026-12-07 23:00 UTC 到 12-08 约 22:59 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 12-08 22:56:45～22:59:09 UTC（约 2.5 分钟，被 “poc” 口语与无关内容刷屏）；CVE-2026 Latest 25 条覆盖 22:48～22:59 UTC。因此加了 relevancy 补搜（25 条，12-08 00:01～22:39 UTC）及其第二页（25 条，12-07 23:01～23:57 UTC），以及四个时段切片（overnight／morning／midday／evening，各两段，每段约 10～25 分钟）。CVE 组合计窗内 **268** 条，覆盖 12-07 23:01～12-08 22:59 UTC（约 24 小时）。
> - 工具组（github.com + C2/red team/nuclei）Latest 与 relevancy 各 **10** 条，覆盖 12-08 01:14～22:09 UTC；多为非安全内容，几乎没有新的传统 C2 框架发布帖。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 25 条覆盖 12-08 20:38～22:51 UTC；第二页 25 条覆盖 19:15～20:38 UTC；relevancy 25 条覆盖 01:00～22:29 UTC。
> - LWiS List 使用只读 get_lists_posts 连续 3 屏（88＋95＋94 条），窗内 **185** 条（转推 94、原创 59、引用 20、回复 12），约 12-07 23:21～12-08 22:44 UTC（约 23.4 小时；第 3 屏回溯到 12-07 13:10 UTC）。
> - 各组合并去重帖 **627** 条，窗内 **535** 条，其中不在 seen_ids 的 **533** 条。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，按 sf:id 未见 **50** 条，其中 **29** 条原文链接已以 sfl: 收录（多为 12-07 ZDI 公告批次），再剔除昨日正文已报的 2 条 HackerOne 后，本期新内容 **19** 条（ZDI-vulnerabilities 14、ZDI-Blog 1、先知社区 2、奇安信攻防社区 1、HackerOne 1）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，新条目 **3**。blog 分类中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余源均 200，合计 369 条，7 天窗口新条目 **15**（ZDI-vulnerabilities 14、ZDI-Blog 1）。pwn.watch 订阅源已拉取（XML／JSON 均为 200；50 条），lastBuildDate 为 Tue, 08 Dec 2026 14:00:00 GMT，本窗口新条目 **5**（另有 6 条更早日期的旧条目未在 seen_ids 中，已一并记入去重，不写成今日新条目）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，未见 egx id 的 **100** 条（列表时间 2026-12-07 13:42～19:50 UTC，在 48 小时内、在 24 小时窗口起点之前；多为仓库镜像／旧 CVE 登记，无高信号）。ExploitGrid KEV 期限与官方目录一致。**CISA 官方 KEV 目录 1815 条**（dateReleased 2026-12-08T17:37:16Z），12-08 当日**无新增**；最新一条仍是 12-07 加入的 Exchange CVE-2026-145693（due 12-10）。nday.land「Just moved」（?since=48h）已拉 3 页，均 200，去重后 104 条，本窗口新阶段变化 **77** 条（PAT 35、ANA 30、POC 10、DIS 2；另有窗口外置顶 5 条只计数）；采集脚本原先把所有行的阶段都推断成 POC，已按行内 “+KEV/+POC/+ANA/+PAT/+ITW/+DIS” 标记修正去重键。单条 `/vuln/CVE-…` 页换 UA+Referer 后仍 **403**。XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer 后仍为 **Cloudflare 403**，本窗口新开源条数记 **0**，不编造。资源雷达 RSS **200**：快照 **50** 条，时间跨度约 **465 分钟**（2026-12-08 15:05:51～22:50:33 UTC），不能视为已覆盖 24 小时；脚本初筛「高信号」2 条经人工复核为 GPU 金融稿与游戏汉化补丁，**过筛高信号 0 条**。Latent Space 新闻订阅源 200：本窗口新简报 **1** 条。APP喵 RSS **200**：/feed 与 /feed?paged=2 各 12 条，最新一条 pubDate 为 Mon, 07 Dec 2026 02:57:47 +0000（早于窗口起点），本窗口新条目 **0**，**过筛高信号 0**。**O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:30、3:37、5:40、6:40、9:3、10:40、11:12、12:40）；按帖子 id 合并后 286 帖，最新 id **951**（2026-12-08 22:54 UTC）；**合并覆盖下限为 id 906**（2026-12-08 05:28:44 UTC），晚于窗口起点，因为 sitemap 中的 id 904（板块 4「服务器」，翻墙／VPS 类，跳过）不在 10 个规定源中；加上可选板块 4 源（200）后，连续覆盖下限延到 **id 824**（2026-12-06 14:41:32 UTC），早于窗口起点。sitemap 不含 id 905（单帖可读，闲聊区「涨等级」水贴）。窗内帖子 **49** 条（全部未见），**O站 高信号 0 条**。AI/TLDR 订阅源 200：本窗口新条目 **30**，其中 **security 类 4**；条目页与首页换 UA 后仍 403，内容以订阅源自带摘要为准。Agent Use Cases RSS 200：60 条，最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。今日为周二，**不加**阮一峰周刊节。
> **验收**：采集／核验链接／成稿／落盘（box）——见文末；流水线自检 1 轮通过（XFeed 403、nday 单页 403、AI/TLDR 条目页 403、Huntress／Akamai 403、butian 网络层连不上已按规则如实记录；O站／资源雷达／APP喵 高信号 0 不计失败）。

## 今日摘要

- **Microsoft 12 月补丁日（Patch Tuesday）创纪录，但 Exchange OWA 零日仍无补丁**：BleepingComputer 统计修复 **1,541** 个漏洞（105 个 Critical，含 2 个在野利用零日与 2 个公开披露零日）；SecurityWeek 统计 Microsoft 产品自身 **1,329** 个 CVE，并指出新修复的漏洞中没有在野利用的新漏洞。两家口径不同：在野的两个是上周末披露的 Azure APIM CVE-2026-139934 与 Exchange OWA CVE-2026-145693；**Exchange CVE-2026-145693 本次仍未发布正式补丁**，只能靠 EEMS／EOMT 缓解。CISA 已要求联邦机构在 **周四 12-10** 前完成缓解。https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/
- **NemesIIS：IIS + .NET Framework 预认证 RCE（CVE-2026-142748，CVSS 9.8）**：Searchlight Cyber 的 Adam Kues 借助 OpenAI Codex／Daybreak 模型发现，默认配置下单个 HTTP 请求即可触发，纯逻辑漏洞链；12 月 .NET Framework 更新已覆盖，Exchange 与 SharePoint 也受影响（装底层 .NET 更新即可）。Unit 42 表示正在监控在野利用，目前未见在野利用报告。https://www.slcyber.io/research/nemesiis
- **CISA KEV 今日无新增**；明日（12-09）到期：Danfoss AK-SM 800A CVE-2025-41450、Mitel MiCollab CVE-2026-133311。Exchange CVE-2026-145693 周四（12-10）到期。https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- **pwn.watch 新 5 条高危**：Siemens SICAM FCM Configurator CVE-2026-121879（无修复）、HEOS AIOS-6 未认证固件上传 CVE-2026-143944／137830、OpenShift OLMv0 角色聚合提权 CVE-2026-133354（CVSS 9.9）、SAP 12 月补丁日（Commerce Cloud CVE-2026-120171 CVSS 10）、Versity S3 Gateway LDAP 过滤注入 CVE-2026-64854。https://pwn.watch/feed.xml
- **Linux 内核 9 年老漏洞 CVE-2026-143532**：非特权本地用户可劫持监听 0.0.0.0 的 TCP 端口并接管新连接；已修复于 6.1.194／6.6.164／6.12.121／6.18.67／7.3.8。https://lists.openwall.net/linux-cve-announce/2026/12/07/76
- **数据泄露与事件**：Nestlé 正在调查网络事件，Emperador 与 The CABAL 两个勒索／勒索团伙均声称入侵，两边放出的 Entra ID 记录约 98.7 万条且相互吻合；DoorDash 研究员称 4 月报告的配送追踪 PII 泄露仍可利用；云主机商 Latitude.sh 暂停虚拟机并要求客户轮换 root 密码、SSH 密钥与密钥材料。https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/
- **AI 安全**：UK AISI 网攻靶场测试中开源权重模型 Kimi K3.1 Pro 达到闭源前沿水平；Anthropic 使用政策新增禁止开发密码学攻击；先知社区复盘一起 AI 辅助入侵并盗走数百万元的应急案例（列出 3 个海外 IP）。https://ai-tldr.dev/releases/uk-aisi-kimi-k3-1-pro-cyber-ranges/

## CVE / POC / 漏洞

### 1. Microsoft 2026 年 12 月补丁日：创纪录规模，Exchange OWA 零日 CVE-2026-145693 仍无正式补丁
- **规模**：BleepingComputer 统计本次修复 **1,541** 个漏洞，为 Microsoft 史上最大的一次补丁日，其中 105 个 Critical（78 个 RCE、26 个提权、1 个欺骗）；SecurityWeek 统计 Microsoft 产品自身 **1,329** 个 CVE（Windows 811、Office 220）。
- **零日口径**：BleepingComputer 写「2 个公开披露＋2 个在野利用」；SecurityWeek 写本次新修复的漏洞中没有在野利用的，2 个补丁前已公开披露：Windows 讲述人 CVE-2026-135312（锁屏可绕过登录限制）、Entra Connect CVE-2026-20961（已认证提权），两者均为 “Exploitation Less Likely”。两个在野利用的是 Azure APIM CVE-2026-139934 与 Exchange OWA CVE-2026-145693。
- **Exchange OWA CVE-2026-145693（CVSS 9.3，在野）**：存储型 XSS，未认证攻击者发一封特制邮件，目标在 OWA 打开时脚本在其浏览器会话中执行，可代其读写邮件。ZDI 与 SecurityWeek 均确认**尚无补丁**。缓解与 5 月 CVE-2026-42897 相同：EEMS 自动下发；无法使用 EEMS 或隔离环境用最新 EOMT（参数 `-CVE "CVE-2026-42897"`）。缓解依赖 CSP，**通过 IE 或 Edge IE 模式访问 OWA 的会话不受保护**。若 7 月补丁后曾把缓解 M2 加入 MitigationsBlocked，EEMS 不会重新下发，需要人工核对。Exchange 2016／2019 已停止支持，不会有补丁。
- **CISA**：12-07 将 CVE-2026-145693 加入 KEV，要求 FCEB 机构在 **2026-12-10（周四）**前缓解；CISA 也鼓励私营部门跟进。
- **ZDI 列出的本月重点**：Azure APIM CVE-2026-139934（云端修复，客户需轮换 APIM 与 Key Vault 密钥）；Windows OLE RCE CVE-2026-135353（越界写，可蠕虫化，“Exploitation More Likely”）；SharePoint RCE CVE-2026-130196／136562；.NET Framework RCE CVE-2026-142748（即 NemesIIS，见第 2 条）；Exchange 附件处理堆溢出 RCE CVE-2026-132569。ZDI 统计满足蠕虫化条件的漏洞 17 个，含 Azure Center for SAP Solutions CVE-2026-133300（本次唯一 CVSS 10.0）、Windows Kerberos CVE-2026-132566、Windows Imaging Component CVE-2026-141666、Microsoft QUIC CVE-2026-135352、OpenSSH for Windows CVE-2026-125570。

- X 原帖：https://x.com/Dinosn/status/2130393994798461407 、https://x.com/QuietTiers/status/2130435403949703417 、https://x.com/Dinosn/status/2130282504867529131
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693
- 文章／条目页：https://www.bleepingcomputer.com/news/microsoft/microsoft-december-2026-patch-tuesday-fixes-1-541-flaws-four-zero-days/ 、https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/ 、https://www.thezdi.com/blog/2026/12/8/the-december-2026-security-update-review 、https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/ 、https://exploitgrid.net/vulnerabilities/CVE-2026-145693

### 2. NemesIIS：IIS + .NET Framework 预认证 RCE CVE-2026-142748（CVSS 9.8，12 月 .NET 更新已修）
Searchlight Cyber 的 Adam Kues 在 OpenAI Daybreak 模型辅助下审查 Microsoft IIS，发现 NemesIIS：影响 IIS 与 ASP.NET Framework 的预认证远程代码执行，**完全由逻辑漏洞链构成、不涉及内存破坏**，默认配置、单个 HTTP 请求即可触发；在全新 Windows 安装、启用 IIS 与 ASP.NET、默认网站配置不变的情况下复现，Windows Server 2012～2025 均受影响。OpenAI 表示其测试中 Exchange 服务器可被未认证 RCE，SharePoint 需要有添加／编辑站点内容权限的账户；ZDI 指出 Exchange 与 SharePoint 通过 ASP.NET 编译管线受影响，**在底层 Windows 安装 .NET Framework 更新即可同时覆盖三者**。双方于 12-02 联合报告 Microsoft，并向 Cloudflare、Akamai 提供了临时缓解思路；Searchlight 暂不公开详细技术文章。Unit 42 表示正在监控在野利用；目前未见在野利用报告。Microsoft 评为 “Exploitation More Likely”。

- X 原帖：https://x.com/infosec_au/status/2130371488981401952 、https://x.com/Unit42_Intel/status/2130422255599427842
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748
- 文章／条目页：https://www.slcyber.io/research/nemesiis 、https://openai.com/index/vulnerability-response-with-ai/ 、https://ai-tldr.dev/releases/openai-nemesiis-coordinated-vulnerability-response/ （AI/TLDR 条目页从 box 访问 403，订阅源可取）

### 3. Linux 内核 SO_REUSEPORT 端口劫持 CVE-2026-143532（本地非特权，存在 9 年）
内核 4.11（2017-04）引入的 SO_REUSEPORT 绑定缓存快速路径漏比了部分决定冲突的属性，非特权本地用户可在他人监听 0.0.0.0 的 TCP 端口上建立监听，接管该服务的新连接，而原服务仍在运行、不会报错。CVSS 7.8。修复版本：6.1.194、6.6.164、6.12.121、6.18.67、7.3.8。研究人员称没有无副作用的通用缓解，建议升级内核；多租户主机、容器宿主与共享开发机优先排查。nday 置顶，记 DIS（12-07）。

- X 原帖：https://x.com/TheHackersNews/status/2130261964672909575
- 厂商公告：https://lists.openwall.net/linux-cve-announce/2026/12/07/76
- 文章／条目页：https://www.openwall.com/lists/oss-security/2026/12/07/3 、https://kernelpost.com/linux-tcp-port-hijack-cve-2026-143532/ 、https://www.nday.land/?since=48h

### 4. pwn.watch 今日新条目（5 条，均为 critical）
- **Siemens SICAM FCM Configurator 路径穿越到代码执行 CVE-2026-121879**（Siemens SSA-924499，12-08；ZDI 报告）：未认证网络可达，CVSS 9.8；**所有版本受影响，尚无修复**，Siemens 建议网络分段、防火墙、VPN。
- **HEOS（AIOS-6）音箱／功放未认证固件上传 CVE-2026-137830／CVE-2026-143944**：固件更新接口无认证，且更新包内根文件系统未做真实性校验，链式可装入被改固件并以 root 持久运行；3.139.175 只是遏制版（关闭本地更新路径，仅走 HEOS 云更新），签名校验将在后续版本加入。
- **OpenShift OLMv0 角色聚合提权 CVE-2026-133354（CVSS 9.9）**：OLM 为 operator 生成的 ClusterRole 被聚合进内置 admin／edit 角色，拥有命名空间 edit／admin 权限的租户可借此获得 operator 自定义资源权限，部分情况下可到 cluster-admin；OCP 4／5 的 OLM 镜像受影响，尚无修复版本，现有集群需调整 OLMConfig（roleAggregation）。
- **SAP 2026 年 12 月补丁日**：32 个新安全说明；Commerce Cloud（yForms）CVE-2026-120171 CVSS 10.0；SAP Cloud SDK for JavaScript OpenAPI 生成器代码注入 CVE-2026-120166（CVSS 9.6，修复于 4.10.0）；SAP HANA 网络协议内存破坏 CVE-2026-120172（CVSS 9.1，说明 3804938）；Web Dispatcher EPP 头解析内存破坏 CVE-2026-120161（CVSS 9.0）。
- **Versity S3 Gateway < 1.7.0 预认证 LDAP 过滤注入 CVE-2026-64854（CVSS 9.8）**：启用 LDAP IAM 后端时，签名校验前将 access-key-id 未转义拼入 LDAP 过滤器，可盲注逐字符提取任意 LDAP 用户（含管理员）的 S3 密钥；修复于 1.7.0。nday 记 PAT（12-07 23:02 UTC）。

- 条目页：https://pwn.watch/i/siemens-sicam-fcm-configurator-path-traversal-rce-cve-2026-121879 、https://pwn.watch/i/heos-aios-6-unauthenticated-firmware-update-rce-cve-2026-143944 、https://pwn.watch/i/openshift-olmv0-role-aggregation-privesc-cve-2026-133354 、https://pwn.watch/i/sap-security-patch-day-dec-2026-commerce-cloud-cvss-10 、https://pwn.watch/i/versity-gateway-ldap-filter-injection-cve-2026-64854
- 厂商公告：https://support.sap.com/en/my-support/knowledge-base/security-notes-news/december-2026.html
- X 原帖：https://x.com/DailyCyberNews_/status/2130269927399370870 、https://x.com/Rachidmarcil/status/2130261384126402908

### 5. CISA KEV 与期限
- 12-08 当日无新增，目录 1815 条。
- **12-09（周三）到期**：Danfoss AK-SM 800A CVE-2025-41450、Mitel MiCollab CVE-2026-133311。
- **12-10（周四）到期**：Exchange OWA CVE-2026-145693（须取证排查 forensicTriage Yes）。
- 后续：TYPO3 CVE-2026-125160（12-14）、Acronis Backup CVE-2026-87887（12-17）。
- nday 置顶：PingIDM CVE-2026-80325 **+POC（12-08）**，已有公开 PoC（KEV 条目，12-07 到期）；Acronis CVE-2026-87887 +DIS；vLLM CVE-2026-54236／CVE-2026-22778 +POC（远程未认证信息泄露）。

- KEV 目录：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday 列表：https://www.nday.land/?since=48h

### 6. 既报高危跟进（非今日新 0day）
TeamViewer 客户端 RCE 链 CVE-2026-125690（CVSS 10.0，桌面修复 15.84.7）仍有大量讨论；Solace 事件代理 SMF XA 事务栈溢出 CVE-2026-145737（CVSS 4.0 9.9，12-08 披露）；AD DS msDS-HostServiceAccount 链接劫持提权 CVE-2026-118148（X 上称已有公开 PoC）；WatchGuard 12 月更新修复 46 个 Fireware 漏洞与 WSM CVE-2026-142511（CVSS 9.9）；Apereo CAS 预认证 RCE 的 AI 辅助入侵报道继续转发。

- X 原帖：https://x.com/ll685998568638/status/2130167487870497273 、https://x.com/opindonesiangov/status/2130109945999757333

## 工具与 GitHub 发布

### 1. CISA ScubaGear v2.0（M365 安全基线评估）
CISA 的免费 M365 评估工具 ScubaGear 发布 v2.0：改为直接调用 Microsoft API，新增 Security Suite 基线（Defender、Purview、Exchange、Teams），并可为高风险应用打分。防御向基线核查工具。
- X 原帖：https://x.com/david_das_neves/status/2130219337143201879 （PyroTek3 转推：https://x.com/PyroTek3/status/2130365453767708818 ）
- GitHub：https://github.com/cisagov/ScubaGear
- 厂商页：https://www.cisa.gov/resources-tools/services/secure-cloud-business-applications-scuba

### 2. Watcher（Thales Group CERT 开源 AI 威胁情报与狩猎平台）
Django + React 平台，用于发现与监控新兴威胁，支持 Docker 部署，AGPL-3.0。
- X 原帖：https://x.com/Dinosn/status/2130291772861608300
- GitHub：https://github.com/thalesgroup-cert/Watcher

### 3. CVEDeck（本地漏洞情报桌面库）
把 NVD、CISA KEV、EPSS、Exploit-DB、Metasploit、Nuclei、MITRE ATT&CK 等公开数据整合进本地 SQLite（约 1.5 GB、42 万+ 漏洞），离线查阅。
- X 原帖：https://x.com/StevoLowson/status/2130391803631198718
- GitHub：https://github.com/HACKER2025998/cvedeck

### 4. 交叉信源过筛
- **XFeed 新开源**：https://xfeed.ai/data.json 为 Cloudflare 403，无法取得，新开源 **0**（不编造）。入口：https://xfeed.ai/?kind=opensource
- **资源雷达**：https://fuzhang.net/Radar/rss.xml 快照 50 条（约 465 分钟），过筛高信号 **0**。
- **APP喵**：https://www.appmiu.com/feed 最新文章为 12-07 02:57 UTC，窗内新条目 **0**，高信号 **0**。
- **O站 OpenOrigin**：https://openorigin.link/feed.xml 窗内 49 帖，主体为破限、账号／羊毛、闲聊、VPS／住宅代理推广；逆向/安全板块窗内 2 帖（908 游戏服务端逆向、920 VMP 破解询问）属破解类跳过；**高信号 0 条**。

## APT / Malware 分析

### 1. Nestlé 调查网络事件，Emperador 与 The CABAL 均声称入侵
Nestlé 表示正在调查网络安全事件迹象，已聘请第三方专家评估性质与范围，目前未发现对运营的影响。Emperador 周日晚声称入侵并索要 8,000 万美元赎金，称窃取 51 GB、36 万个文件（含 Entra ID 记录、员工证件照、财务与客户信息、SAP 数据）；周一 The CABAL 也声称入侵，放出约 98.7 万条 Entra ID 记录。BleepingComputer 比对样本确认两边数据含相同的 Entra ID 用户记录。vxunderground 称还有第三个团伙声称入侵（未经证实）。The CABAL 此前与 DoorDash 事件相关。
- X 原帖：https://x.com/vxunderground/status/2130348773842747713 、https://x.com/vxunderground/status/2130250581562245551
- 文章：https://www.bleepingcomputer.com/news/security/nestl-investigates-cyberattack-claimed-by-two-hacking-groups/

### 2. DoorDash 配送追踪 PII 泄露后续：研究员称仍可利用
研究员 j4eva 公开称 DoorDash Drive 订单追踪流程存在两条未认证的 PII 泄露路径（聊天系统凭据可枚举客户；订单状态接口顺序 IDOR），最早 4 月报告，被按重复关闭。vxunderground 多条高互动转发。本文只记录泄露事实与处置状态，不转述利用细节。
- X 原帖：https://x.com/vxunderground/status/2130244968249749741 、https://x.com/vxunderground/status/2130247529812181431
- 文章：https://j4eva.io/blog/doordash-sendbird-pii

### 3. Latitude.sh 安全事件：暂停虚拟机，要求轮换凭据
云基础设施商 Latitude.sh 暂停客户虚拟机访问、下线管理 API，并要求所有客户立即修改 root 密码、检查 SSH 密钥中的异常条目、轮换服务器上保存的密钥、监控账户与服务器异常活动。母公司 Megaport 周二在澳交所暂停交易。截至 12-08 10:17 UTC 的更新，公司未说明原因、是否有客户系统被入侵及恢复时间。
- X 原帖：https://x.com/Dinosn/status/2130374014195441763
- 文章：https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html

### 4. ARTEX 智能体攻击框架：检测特征与事后数据集
Huntress 总结 ARTEX 智能体入侵的“快但吵”特征：一小时内 270+ 条命令、大量 echo 测试，遗留标记、zz 前缀文件与 SQL Agent 作业、artx*.ps1 脚本等。domchell 宣布放出 400+ GB 的 ARTEX 入侵后数据（Azure／ELK 日志、取证采集、磁盘镜像、内存转储、抓包），供防御研究。Huntress 博客从 box 访问 403（换 UA+Referer 仍 403）。
- X 原帖：https://x.com/domchell/status/2130261217037951139 、https://x.com/domchell/status/2130311953994367465
- 文章：https://www.huntress.com/blog/detecting-artex-intrusions （403，保留并注明）

### 5. 朝鲜相关基础设施研究（12-06 发布，12-08 在 X 传播）
VerySerious「Putting DPRK infrastructure on the map」：三个月追踪，梳理 6 个行动背后 63 台服务器、106 个域名、21 个网络，多数托管在欧美商业云（美国 27、英国 18）。Michael Koczwara「Tracking Lazarus Group CryptoCore」：通过证书复用、历史 DNS 与恶意样本记录关联 CryptoCore 基础设施。
- X 原帖：https://x.com/thegrugq/status/2130288993929707646 、https://x.com/thegrugq/status/2130348425019617552
- 文章：https://research.veryserious.systems/dprk-infrastructure-mapped/ 、https://michalkoczwara.substack.com/p/tracking-lazarus-group-cryptocore

### 6. gVisor 沙箱逃逸到宿主机 root（Xint）
Xint 披露 4 个串联的 gVisor 漏洞，恶意 OCI 镜像可逃逸沙箱并在宿主机以 root 执行代码；受影响 release-20261019.0～release-20261109.0，建议升级到 **release-20261130.0** 或更高。对用沙箱隔离 AI agent 执行环境的场景有直接意义。
- X 原帖：https://x.com/SinSinology/status/2130354162705617312
- 文章：https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape

### 7. 其他
- **AARP**：因 AI 带来的安全形势变化，预防性下线部分系统，影响会员登录、Rewards、续费等；未说明具体原因，并提醒警惕冒充 AARP 的诈骗。https://www.bleepingcomputer.com/news/security/aarp-takes-systems-offline-over-ai-related-security-concerns/
- **NHN Cloud（韩国国家 AI 数据中心）后续**：The Register 报道攻击者经未更新的 NVIDIA 驱动入侵 hypervisor；X 上称关联公司 NHN PAYCO 披露 12-05 被窃 606 万条会员与商户记录。https://www.theregister.com/security/2026/12/08/koreas-national-ai-datacenter-cracked-through-an-insecure-nvidia-driver/5315179
- **先知社区应急案例**：某企业被 AI 辅助攻击盗走数百万元，链路为非法资料注册 → 管理端弱口令 → 批量处理资金数据 → 修改余额单 → 自动审批提现；文章指出日志有明显 AI／Agent 辅助特征，但不能认定全程无人参与。https://xz.aliyun.com/news/93625

## SecureFlow 信息流精选

### community
- **先知社区**：Obot MCP 网关越权 CVE-2026-145654——普通用户把用户名改成 “anonymous” 即可绕过授权检查调用他人 vMCP 工具，**0.28.2 已修复**（改为按 UnauthenticatedGroup 组判断）。https://xz.aliyun.com/news/93626
- **先知社区**：【应急案例】某企业被AI盗走数百万元人民币（Solar 应急响应团队，见 APT 节第 7 条）。https://xz.aliyun.com/news/93625
- **奇安信攻防社区**：DNR 动态规则如何在安装后把广告拦截扩展变成劫持浏览器智能体总线的后门。https://forum.butian.net/share/5398 ——**box 网络无法连接该论坛（TLS 握手被中断，非 UA 问题），浏览器可开**。

### BugBounty
- HackerOne：已移除的 lemlist 团队成员仍可通过移除前签发的 JWT 保留 API 读写权限（https://hackerone.com/reports/4246282 ；页面为前端渲染，正文未能抓取，仅标题）。昨日已报的两条 HackerOne 报告不再重复。

### blog
- **ZDI-Blog**：「The December 2026 Security Update Review」（12-08），见 CVE 节第 1 条。https://www.thezdi.com/blog/2026/12/8/the-december-2026-security-update-review
- **ZDI-vulnerabilities**：12-08 北京时间 14:00 批次 14 条新公告，含多个 0Day：Microsoft Qlib 反序列化／表达式解析代码注入／qrun 模板注入（ZDI-26-1211／1212／1213）、Microsoft WinDbg 不可信指针解引用 RCE（ZDI-26-1210）、DLR-RM Stable Baselines3 反序列化（ZDI-26-1215～1218）、Windows LNK／EMF 解析 NTLM 响应泄露（ZDI-26-1214／1220／1221）、RDP 客户端未初始化内存泄露（ZDI-26-1222）、VMware ESXi 栈溢出本地提权（ZDI-26-1209）、MaterialX CgltfLoader 越界写（ZDI-26-1219）。例：https://www.zerodayinitiative.com/advisories/ZDI-26-1210/

## AI/TLDR 动态

本窗口 **30** 条，其中 **security 类 4**；Latent Space 新闻订阅源本窗口新简报 **1** 条。
- **security**：OpenAI NemesIIS——Codex 与 Daybreak 协助协调修复 Windows .NET 漏洞（与 CVE 节第 2 条交叉）；UK AISI 网攻靶场测试显示开源权重 Kimi K3.1 Pro 达到 2026 年 6 月闭源前沿的网络攻击能力；Claude 使用政策新增禁止开发针对已部署加密的密码学攻击；Hugging Face 将 Git、Spaces、Jobs 的 SSH 服务迁移到后量子密钥，**12-09 轮换主机密钥**，客户端需更新 known_hosts。
- 其他主线：OpenRouter《State of AI 2026》（agent 已占 79% 的 token）；Workload Authorization Grant（为 agent 提供短期凭据的 OAuth 标准）；vLLM v0.35.0；Claude Code 2.1.339；Microsoft 呼吁国会 2027 年出台前沿 AI 立法。
- **Latent Space**：「[AINews] Top 100 Papers of 2026 and NeurIPS 2026 field report」（Tue, 08 Dec 2026 04:26:52 GMT），NeurIPS 悉尼现场报告，涉及 Finetuning with Sampling、LeJEPA、Recursive Language Models、MiMo-V2.6 等。

- 订阅源：https://ai-tldr.dev/feed.xml
- 安全条目（条目页从 box 访问 403，保留链接）：https://ai-tldr.dev/releases/openai-nemesiis-coordinated-vulnerability-response/ 、https://ai-tldr.dev/releases/uk-aisi-kimi-k3-1-pro-cyber-ranges/ 、https://ai-tldr.dev/releases/anthropic-usage-policy-cryptographic-attacks/ 、https://ai-tldr.dev/releases/huggingface-post-quantum-ssh/
- Latent Space：https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/ 、https://latent.space/feeds/news.xml

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT（早于本窗口起点 12-07 23:00 UTC），站点地图最新 lastmod 也是 2026-12-07，本窗口新条目 **0**。

- 订阅源／站点：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- 先知社区应急案例（AI 辅助入侵盗款）列出的三个海外 IP（原样抄录）：
  - IPv4 `159.203.30.77`（加拿大 DigitalOcean 机房；约 152.5 万次请求；扫描、爆破、接口探测）
  - IPv4 `207.57.190.11`（美国 NTT 线路；登录后台，操作余额、审批、提现）
  - IPv4 `27.102.115.211`（韩国 Daou 机房；Log4Shell、Nacos 等漏洞探测与 DNSLog 回连验证）
  - 来源：https://xz.aliyun.com/news/93625
- CryptoCore 研究中的证书关联地址（原文已做 defang，照抄）：`83.136.209[.]22`、`104.145.210[.]107`、`163.5.254[.]207`。来源：https://michalkoczwara.substack.com/p/tracking-lazarus-group-cryptocore
- 狩猎提示（非 IoC）：Exchange OWA 异常会话与异常外发；IIS／ASP.NET 服务器是否已装 12 月 .NET 更新；Hugging Face SSH 主机密钥 12-09 轮换后的 known_hosts 告警。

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

- X（只读）CVE 组：Latest `(CVE OR POC OR exploit OR 0day)` 25 条（12-08 22:56～22:59 UTC）；CVE-2026 Latest 25 条（22:48～22:59 UTC）；relevancy 25＋25 条（12-07 23:01～12-08 22:39 UTC）；四个时段切片共 8 段。窗内 CVE 组合计 268 条，约 24 小时。搜索入口：https://x.com/search?q=CVE%20OR%20POC%20OR%20exploit%20OR%200day&f=live
- X（只读）工具组：`github.com (C2 OR "red team" OR nuclei)` Latest／relevancy 各 10 条（12-08 01:14～22:09 UTC）。搜索入口：https://x.com/search?q=github.com%20(C2%20OR%20%22red%20team%22%20OR%20nuclei)&f=live
- X（只读）威胁组：`"malware analysis" OR "threat report" OR "threat actor"` Latest 25＋第二页 25＋relevancy 25 条（12-08 01:00～22:51 UTC）。搜索入口：https://x.com/search?q=%22malware%20analysis%22%20OR%20%22threat%20report%22%20OR%20%22threat%20actor%22&f=live
- LWiS List（只读）：https://x.com/i/lists/1239330068461244424 （3 屏，窗内 185 条，12-07 23:21～12-08 22:44 UTC）
- 合并去重帖 627 条（含 List），窗内 535 条，窗内未见 533 条。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200；sf:id 未见 50，按 sfl 链接去重后 21，剔除昨日已报 2 条后新 19）
- SecureFlow community／blog：https://secureflow.scope-sentry.top/api/rss/category?category=community 、https://secureflow.scope-sentry.top/api/rss/category?category=blog （community 新 3，blog 新 15）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （新 5；lastBuild Tue, 08 Dec 2026 14:00:00 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （未见 id 100；列表 12-07 13:42～19:50 UTC）；https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land：https://www.nday.land/?since=48h （3 页，新阶段变化 77；单条页 403）
- XFeed：https://xfeed.ai/data.json （Cloudflare 403；开源新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （200；快照 50 条／约 465 分钟／过筛高信号 0）
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/ （新简报 1）
- APP喵：https://www.appmiu.com/feed 、https://www.appmiu.com/feed?paged=2 、首页 https://www.appmiu.com/ （200；新 0／高信号 0）
- O站 OpenOrigin：全站 https://openorigin.link/feed.xml ＋板块源 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （10 个请求均 200）；首页 https://openorigin.link/ 。合并覆盖下限 id 906（12-08 05:28 UTC）；含可选板块 4 时下限 id 824（12-06 14:41 UTC）。窗内 49 帖，高信号 0。
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 30／security 4）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1815；12-08 无新增）
- 周末周刊：今日为周二，本期不加阮一峰周刊节。

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-08-x-security-digest.md`；本机 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-08-x-security-digest.md`（本机拷贝由交付方执行）。  
**验收**：采集通过（XFeed 403、nday 单条页 403、AI/TLDR 条目页 403、Huntress／Akamai 403、butian 网络层连不上，均已如实记录；O站／资源雷达／APP喵 高信号 0 不计失败）；核验链接通过（主链接已用浏览器 UA 抽查，无 404；失败项保留并注明）；成稿结构齐全（周二版，无周末节）；box 落盘完成。
