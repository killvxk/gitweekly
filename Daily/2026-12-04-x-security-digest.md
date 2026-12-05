# X 安全情报晚报 · 2026-12-04（周五）

> 报告时间：2026-12-04 约 20:00（America/Santiago），即 2026-12-05 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-12-03 23:00 UTC 到 12-04 约 23:09 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 12-04 22:57:04～23:01:35 UTC（约 4–5 分钟，关键词噪声刷屏）。因此加了 CVE-2026 Latest 两页、四个时段切片（overnight／morning／midday／evening 各取顶部 25 条，非全量翻页）以及含 KEV／「in the wild」／RCE／patch 等条件的 relevancy 补搜，合并去重后 **174** 条，最早约 12-04 00:41 UTC、最晚约 23:04 UTC。公开备援仍为 KEV／厂商 PRIMARY。
> - 工具组 Latest 仅 **2** 条，覆盖 12-04 06:07～19:15 UTC；仍有 next_token（更早于窗口）。本窗口几乎没有新的 C2／红队工具 GitHub 发布帖。
> - 威胁组 Latest 两页合计 50 条，主要落在 12-04 22:04～23:01 UTC（约 1 小时）；relevancy 一页 25 条覆盖 12-04 00:12～21:41 UTC（约 21.5 小时）。
> - LWiS List 使用只读 `get_lists_posts`（该接口不支持 `-is:retweet`）连续 3 屏，窗内 **201** 条，约 12-03 23:02～12-04 22:58 UTC（约 24 小时）；另过滤窗口前 83 条，窗内转发约 73 条。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条（接口全集最新 2026-12-05 05:54、最旧 2026-11-24 14:00，北京时间），本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **34**。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **8**（community 源接口无 id，记 sfl:链接）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 368 条，7 天窗口新条目 **2**（均为 12-03 的 ZDI 公告）。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），昨日订阅源仍停在 2026-11-10，**今日已刷新**：lastBuildDate 为 2026-12-05 00:00:00 GMT，本窗口新条目 **19**。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **3**（均为老 CVE 的自动收录 PoC：CVE-2010-4239、CVE-2010-0738、CVE-2008-4668），只计数不展开。ExploitGrid KEV 期限接口已列出本日新入 KEV 的 Azure APIM 与 PingIDM（到期 12-07）以及昨日的 Acronis（到期 12-17）；**CISA 官方 KEV 目录现为 1814 条**（dateReleased 2026-12-04T18:49:17.5459Z），较昨日 1811 条新增 3 条（另含 12-03 已收录的 Acronis，窗口内累计 4 条 dateAdded≥12-03），期限以 CISA 为准。nday.land「Just moved」（?since=48h，默认最低阶段 patch）已拉 3 页，去重后 131 条，本窗口新阶段变化 **112** 条（另有 5 条窗口外置顶只计数不展开）；112 条里绝大多数是框架／库的 +PAT，少数 +POC／+KEV，只对与本窗口讨论相关或影响面大的条目展开。条目页 `/vuln/CVE-…` 换 UA 并带 Referer 后仍为 **403**，已改用 Just moved 列表、CISA／厂商页与 pwn.watch 条目页核验。XFeed `data.json`（筛 kind=opensource）换浏览器 UA 并带 Referer: https://xfeed.ai/?kind=opensource 后仍为 **Cloudflare 403**，本窗口新开源条数记 **0**，未用首页未过滤推荐流充数。资源雷达 RSS 200：快照 **50** 条，时间跨度约 **227.9 分钟**（2026-12-04 19:08:49～22:56:41 UTC），不能视为已覆盖 24 小时；脚本初筛 1 条，人工复核为「Michaels 儿童工作坊」福利信息，**过筛后高信号 0 条**。Latent Space 新闻订阅源 200：本窗口新简报 **1** 条。AI/TLDR 订阅源 200：本窗口新条目 **19**，其中 security 类 **1**（部分 releases 页换 UA 后仍 403，已改用官方原文链接核验）。Agent Use Cases RSS 200：本窗口新条目 **17**。今日为周五，非周末版，不加阮一峰周刊节（订阅源已拉取，最新第 421 期已在此前 seen_ids 中）。

## 今日摘要

- **CISA 于 2026-12-04 将 3 条漏洞新列入 KEV，联邦修补期限均为 2026-12-07（仅约 3 天），且均要求 Forensic Triage**：**Microsoft Azure API Management Classic 不正确授权 CVE-2026-139934**（未认证请求可对 Classic 实例做管理操作，含密钥管理；微软已于 11-19 在平台侧修复，但已泄露凭据仍然有效，必须轮换）；**Ping Identity PingIDM CVE-2026-80325／CVE-2026-80326**（分别是策略对象校验导致的脚本执行，以及通过托管对象复制绕过字段级权限；修复版本 8.1.2／8.0.3／7.5.4）。已知勒索利用情况均为 Unknown。目录现为 **1814** 条。
- **JetBrains TeamCity On-Premises CVE-2026-136858（CVSS 9.1）在披露约一日后被观察到在野利用**（watchTowr 蜜罐，SecurityWeek 报道）。昨日晚报仍写「目前无已知在野利用」；今日应视为已在野。未认证攻击者可冒充已授权构建代理并窃取构建密钥／篡改产物。修复版本 2026.1.7／2026.2.3／2026.3；可用免重启补丁插件覆盖 2021.2+；TeamCity Cloud 仍称无需操作。**尚未进入 CISA KEV**。在完成补丁前，应限制 `/app/agents` 仅对可信 IP 开放。
- **Acronis Backup cPanel/WHM 插件与 Plesk 扩展 CVE-2026-87887** 继续被媒体与 X 广泛报道为在野利用（CISA 于 12-03 加入 KEV，期限 12-17）。The Hacker News、BleepingComputer 等跟进。修复仍为 cPanel & WHM 插件 **1.9.3.1031**（受影响的 1.9.4 建议降到 1.9.3）与 Plesk 扩展 **1.8.12.659**。
- **Veeam Service Provider Console CVE-2026-58073／CVE-2026-58072** 仍被报道已在野利用（加拿大网络中心 AV26-777；BleepingComputer 今日继续跟进）。**尚未进入 CISA KEV**。受影响至 9.2.1.x，修复 **9.3.0.35057**。补丁不会撤销已被冒充拿走的 agent 凭据，迟补丁环境应轮换 agent 凭据并排查异常。
- **OpenEMR 于 11-08 披露的一批漏洞被 VulnCheck 观测到在一日内开始遭利用**（凭证窃取、webshell）。重点包括 Fee Sheet SQL 注入 CVE-2026-124469 以及 FaxSMS 相关文件读写缺陷。建议升级到 **8.5.0**。**尚未进入 CISA KEV**。来源：pwn.watch 与 BleepingComputer。
- 其他漏洞信号：意大利 ACN／CSIRT 提示 **CODESYS Control CVE-2026-127148** 已有公开 PoC（只记事实，不链 PoC 仓库）；**vBulletin CVE-2026-137330（vBulletin2Shell）** 公开 exploit 讨论仍在继续，应打到 Patch Level 1。pwn.watch 订阅源在停滞约三周后于今日刷新，一次放出 19 条，其中不少是对近日已讨论条目的补丁／KEV 状态汇总（含已在 KEV、期限已过的 GPUStack CVE-2026-102895，建议确认已升到 2.2.2+）。
- 威胁侧：SOCRadar 梳理 **KmeX 行动**，称与墨西哥 IMSS 相关的大规模数据暴露（报道称超 2.80 亿条记录）；X 上传 **Foxconn 已确认遭网络攻击**，名为 WhiteArmor 的威胁方宣称窃取数据并索要 1500 万美元；另有报道称攻击者用约 820 条 YouTube 视频传播 Roblox 主题恶意软件。
- AI 侧：Anthropic 发布 **honeytokens** 研究，用带拒绝串的诱饵密钥在推理钩子处阻断沙箱逃逸（官方文与开源仓库）；AI/TLDR 将其列为本日唯一 security 类条目。Latent Space 新简报关注 agent／「bots」热潮下 Cognition 估值约 780 亿美元、Baseten 约 300 亿美元等融资与市场动态。

## CVE / POC / 漏洞

### 1. Microsoft Azure API Management Classic 不正确授权 CVE-2026-139934 新入 KEV（期限 12-07）
CISA 于 2026-12-04 将 CVE-2026-139934 加入 KEV：不正确授权（CWE-863）允许未认证远程攻击者向受影响的 **APIM Classic** 实例发送特制请求，执行未授权管理操作（含密钥管理）。pwn.watch 转述微软评级为 Critical、CVSS 3.1 9.8，并标记 Exploited: Yes。微软称平台已于 **2026-11-19** 修复，但**已暴露的凭据不会因此失效**，Classic Developer／Basic／Standard／Premium 客户须按厂商指引轮换密钥并排查异常访问。联邦 BOD 修补期限 **2026-12-07**，Forensic Triage: Yes，已知勒索利用 Unknown。nday.land 记录本日 +KEV。

- X 原帖：https://x.com/HashgraphOnline/status/2128982681426030634
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934
- 凭据轮换指引：https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478
- CISA KEV 目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-139934
- pwn.watch：https://pwn.watch/i/azure-api-management-classic-cve-2026-139934
- ExploitGrid 条目页：https://exploitgrid.net/vulnerabilities/CVE-2026-139934
- nday.land 条目页：https://www.nday.land/vuln/CVE-2026-139934 （条目页 403，列表页 https://www.nday.land/?since=48h 为 200）

### 2. Ping Identity PingIDM CVE-2026-80325／CVE-2026-80326 新入 KEV（期限 12-07）
CISA 同日将两条 PingIDM 漏洞列入 KEV，期限均为 **2026-12-07**，Forensic Triage: Yes。CVE-2026-80325（不正确权限分配）允许已认证用户滥用策略对象校验在 IDM 服务器上执行任意脚本；CVE-2026-80326（权限未正确保留）允许较低权限用户通过托管对象复制绕过字段级访问控制。pwn.watch 转述均为 CVSS 4.0 9.3。修复版本：**PingIDM 8.1.2、8.0.3、7.5.4**；升级后还需按 SECADV202607 完成配置更新。已知勒索利用 Unknown。nday.land 记录两条本日 +KEV。

- 厂商公告：https://support.pingidentity.com/s/article/PingIDM-SECADV202607
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-80325 、https://nvd.nist.gov/vuln/detail/CVE-2026-80326
- pwn.watch：https://pwn.watch/i/pingidm-cve-2026-80325-80326
- nday.land：https://www.nday.land/vuln/CVE-2026-80325 、https://www.nday.land/vuln/CVE-2026-80326 （条目页 403）

### 3. TeamCity On-Premises CVE-2026-136858：披露约一日后出现在野利用
未认证攻击者可在 HTTP(S) 可达时冒充已授权构建代理、窃取构建密钥并篡改产物（讨论中 CVSS 9.1）。SecurityWeek 援引 watchTowr：约在 12-02 披露一日后，其蜜罐观测到利用尝试。修复版本 2026.1.7／2026.2.3／2026.3；另有免重启补丁插件覆盖 2021.2+。厂商称 TeamCity Cloud 无需操作。**尚未进入 CISA KEV**。未打补丁前，应限制 `/app/agents` 仅对可信地址开放，并审查异常代理注册与产物改动。

- X 原帖：https://x.com/QuietTiers/status/2128819664491069654 、https://x.com/wirelesslyhere/status/2128905009492627795 、https://x.com/thblockwirenews/status/2128985297056903570
- 厂商公告：https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/
- 文章：https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/
- pwn.watch：https://pwn.watch/i/jetbrains-teamcity-agent-registration-auth-bypass-cve-2026-136858

### 4. Acronis Backup 插件 CVE-2026-87887 持续在野利用报道（已在 KEV，期限 12-17）
CISA 于 12-03 将不正确授权漏洞 CVE-2026-87887 加入 KEV（联邦期限 2026-12-17）。今日 The Hacker News 等报道针对 cPanel & WHM 插件（及 Plesk 扩展）的在野利用与敏感信息泄露。修复：cPanel & WHM 插件 **build 1.9.3.1031**（受影响的 1.9.4 建议降到 1.9.3）、Plesk 扩展 **build 1.8.12.659**。

- X 原帖：https://x.com/Dinosn/status/2128724255957520389 、https://x.com/TheCyberSecHub/status/2128755929177030717 、https://x.com/UpwindMDR/status/2128763788115542190
- 厂商公告：https://security-advisory.acronis.com/advisories/SEC-12645
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-87887
- 文章：https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html
- pwn.watch：https://pwn.watch/i/acronis-backup-cpanel-plesk-authz-cve-2026-87887

### 5. Veeam Service Provider Console CVE-2026-58073／CVE-2026-58072 仍报在野利用（未入 KEV）
加拿大网络中心与 BleepingComputer 继续指出：CVE-2026-58073（未认证冒充托管 agent 并获取其凭据）与 CVE-2026-58072（低权限任意写文件，可导致代码执行）已被开源报道显示在野利用。受影响至 VSPC 9.2.1.33875 及更早的 9.x，修复 **9.3.0.35057**（KB4893）。迟打补丁时需轮换 agent 凭据。**尚未进入 CISA KEV**。

- X 原帖：https://x.com/QuietTiers/status/2128819666264924373 、https://x.com/pwn_all/status/2128816306095026594 、https://x.com/EmunaEliran/status/2128808232294416762
- 厂商／政府公告：https://www.cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777
- 文章：https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/
- pwn.watch：https://pwn.watch/i/veeam-service-provider-console-cve-2026-58072-58073

### 6. OpenEMR 11 月披露漏洞被用于窃取凭据与植入 webshell（来源：pwn.watch／BleepingComputer）
VulnCheck 的金丝雀观测称，11-08 披露后约一日即出现攻击，11-09 至 11-27 针对多条 OpenEMR CVE 记录到大量尝试；较常被打到的包括 Fee Sheet SQL 注入 CVE-2026-124469 以及 FaxSMS 相关文件读写缺陷。攻击者读取数据库配置并写入 PHP webshell。建议升级到 **OpenEMR 8.5.0** 并排查异常 PHP 文件与配置改动。**尚未进入 CISA KEV**。

- X 原帖：https://x.com/Dinosn/status/2128840685252223312
- 文章：https://www.bleepingcomputer.com/news/security/openemr-healthcare-software-bugs-exploited-for-credential-theft/
- pwn.watch：https://pwn.watch/i/openemr-exploited-cves-nov-2026

### 7. CODESYS Control CVE-2026-127148：已有公开 PoC（意大利 ACN 提示）
CODESYS Control 运行时未认证越界写 CVE-2026-127148（讨论中 CVSS 9.8）继续被讨论。意大利 ACN／CSIRT 今日发通告：已有公开 PoC，并指向缓解措施。报告只记「已有公开 PoC」这一事实，不链 PoC 仓库、不写利用步骤。修复版本此前报道为 3.5.22.50（Windows 等）。**尚未进入 CISA KEV**。

- X 原帖：https://x.com/csirt_it/status/2128815640391688295
- 文章／通告：https://www.acn.gov.it/portale/w/codesys-disponibile-poc-per-lo-sfruttamento-della-cve-2026-127148
- pwn.watch：https://pwn.watch/i/codesys-plc2shell-cve-2026-127148

### 8. vBulletin CVE-2026-137330（vBulletin2Shell）：公开 exploit 讨论仍在继续
自托管 vBulletin 6.2.2／6.2.3／6.2.4 在 Patch Level 1 之前存在未认证代码执行缺陷（讨论中 CVSS 约 9.8／9.3）。nday.land 记录 12-03 +POC。应安装相应版本的 Patch Level 1。报告只记已有公开 exploit／PoC，不链仓库。**尚未进入 CISA KEV**。

- X 原帖：https://x.com/fenzlabs/status/2128677453866647870 、https://x.com/kamel_laimene/status/2128815487459246215
- nday.land：https://www.nday.land/vuln/CVE-2026-137330 （条目页 403）
- pwn.watch：https://pwn.watch/i/vbulletin2shell-unauthenticated-rce-cve-2026-137330

### 9. 其他应关注的补丁／阶段变化（pwn.watch／nday 交叉，不全部展开）
- **Rejetto HFS CVE-2026-61500**：CISA 截止日期为 2026-12-03，今日 nday 置顶仍显示已入 KEV；先知社区有分析文。应确认已升到 v3.2.1 或以上。文章：https://xz.aliyun.com/news/93569 ；nday：https://www.nday.land/vuln/CVE-2026-61500
- **GPUStack CVE-2026-102895**：已于 2026-11-09 进入 KEV（期限 11-12），不属本日新 KEV；pwn.watch 今日补发条目，建议确认已升级到 **2.2.2+**。pwn.watch：https://pwn.watch/i/gpustack-loopback-auth-bypass-cve-2026-102895
- **先知社区：AgentDock 运行时管理接口未授权 RCE CVE-2026-138077** 分析。文章：https://xz.aliyun.com/news/93578
- nday 本日大量 +PAT（Istio 跨集群密钥泄露与策略绕过、cross-spawn Windows 命令注入、Socket.IO／websocket-driver 资源耗尽等）以及若干老 CVE 的 +POC（Dataease、Dagu 未认证 RCE CVE-2026-126752 等），中低危与重复 PoC 只计数不展开。Just moved：https://www.nday.land/?since=48h
- ExploitGrid 本窗口 3 条均为 2008–2010 年老 CVE 的自动收录 PoC，只计数不展开。

## 工具与 GitHub 发布

本窗口 X「github.com + C2／red team／nuclei」Latest 仅 2 条，且均为指向 X Article 的短帖，**未见显著的新 C2／红队工具 GitHub 发布**。XFeed 开源接口为 Cloudflare 403，资源雷达快照无过筛后的开源／安全条目。与安全相关的工具向更新如下。

### Anthropic honeytokens：用诱饵密钥+推理钩子阻断 agent 沙箱逃逸
Anthropic Frontier Red Team 介绍将 honeytokens（拒绝串）放在沙箱外敏感资源附近，结合 inference hooks，在模型读到诱饵时立即拒绝并告警。官方评测称可阻断约 93% 的沙箱逃逸尝试。开源了用于校验签名请求的服务端实现。属防御向工具，并入 AI 安全交叉（见「AI/TLDR 动态」）。AI/TLDR releases 页 403，已用官方页核验。

- 厂商文章：https://www.anthropic.com/research/honeytokens
- GitHub：https://github.com/anthropics/honeytokens
- AI/TLDR：https://ai-tldr.dev/releases/anthropic-honeytokens-agent-containment/ （403）

### GitHub Copilot 代码审查增加依赖扫描
AI/TLDR 记录 GitHub Copilot code review 现可标记存在漏洞或异常许可证的依赖包。

- AI/TLDR：https://ai-tldr.dev/releases/github-copilot-code-review-dependency-scans/

### 其他
- Claude Code 2.1.337：支持从 git 地址安装插件、后台 skills。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-337/
- Seebug Paper《行动中的“史密斯探员”：面向互联网规模的 MCP 工具自动化安全分析》（https://paper.seebug.org/3542 ）本日新出，页面核验返回 **521**，链接保留并注明。

## APT / Malware 分析

### 1. KmeX 行动与墨西哥 IMSS 大规模数据暴露报道
SOCRadar 发布关于 KmeX 行动的梳理，称与墨西哥社会保障体系（IMSS）相关的数据暴露规模达数亿条记录（报道写超 2.80 亿）。X 上 @rst_cloud 转发该威胁报告，提及 financially motivated／cyber espionage 动机标签。报告只记公开报道，不转载利用步骤。

- X 原帖：https://x.com/rst_cloud/status/2128909979696406558
- 文章：https://socradar.io/blog/kmex-operation-imss-breach-280m-mexican-record/

### 2. Foxconn 确认遭受网络攻击；WhiteArmor 宣称勒索
@chris_uk2026 引用 Cybernews 帖文：Foxconn 已确认发生网络攻击；名为 WhiteArmor 的威胁方宣称窃取公司数据并索要 1500 万美元。以当事方／媒体后续公告为准，目前公开帖中未见可核验的 IoC。

- X 原帖：https://x.com/chris_uk2026/status/2128968008424976604
- 被引用原帖：https://x.com/Cybernews/status/2128821623167783240

### 3. 约 820 条 YouTube 视频被用于传播 Roblox 主题恶意软件
BleepingComputer 报道攻击者借助大量 YouTube 视频分发 Roblox 主题恶意软件。LWiS／威胁检索中有讨论。

- 文章：https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/

### 4. 其他
- The Hacker News ThreatsDay 汇总（含 AI 攻击、GPU 相关利用等）：https://thehackernews.com/2026/12/threatsday-ai-attacks-hit-100-firms-gpu.html ；X：https://x.com/Dinosn/status/2128691308948869394
- 多家勒索站点监控号继续播报声称受害者（Foxconn 之外还有零售、制造、教育等），多为未证实的泄露站条目，不逐条展开。
- ThreatPodium 12-04 日报自称「3 new KEVs」（与 CISA 本日 3 条新 KEV 相符）。链接：https://threatpodium.com/threat-intelligence-report-2026-12-04/ （换 UA 后仍 403，X 原帖 https://x.com/threatpodium/status/2128798544098218285 为 200）

## SecureFlow 信息流精选

X 上未充分展开、来自 SecureFlow 的高信号条目如下（按 community／blog／BugBounty 分组）。community 源无条目 id，去重键为 sfl:原文链接。

### community
- 先知社区：Claude Code Auto Mode 远程代码执行攻击链复现与分析。只作防御向提示（关注 Auto Mode／工具调用边界），不转载攻击步骤。https://xz.aliyun.com/news/93568
- 先知社区：CVE-2026-138077 AgentDock 运行时管理接口未授权 RCE 分析。https://xz.aliyun.com/news/93578
- 先知社区：CVE-2026-61500 HFS 会话伪造相关分析（与已在 KEV 的 Rejetto HFS 合并理解）。https://xz.aliyun.com/news/93569
- 先知社区：FineReport 报表最新插件 RCE 复现及分析。https://xz.aliyun.com/news/93537
- 先知社区：CVE-2026-67531 FrontMCP CodeCall 沙箱逃逸到宿主命令执行。https://xz.aliyun.com/news/93564
- 先知社区：Apache Tomcat 历史漏洞根因分析与安全审计清单（偏方法论，非 0day）。https://xz.aliyun.com/news/93567
- Seebug Paper：面向互联网规模的 MCP 工具自动化安全分析。https://paper.seebug.org/3542 （核验 521）
- 奇安信攻防社区：musl vs glibc 动态链接器解析差异与二进制审计。https://forum.butian.net/share/5142 （**box 网络无法连接，浏览器可开**）

### blog
- ZDI-26-1181：FreeBSD Kernel AF_UNIX Use-After-Free 本地提权。https://www.zerodayinitiative.com/advisories/ZDI-26-1181/
- ZDI-26-1180：FreeBSD Kernel Resource Limit Use-After-Free 本地提权。https://www.zerodayinitiative.com/advisories/ZDI-26-1180/

### BugBounty
SecureFlow all 接口本窗口还有多份新公开的 HackerOne 报告，高信号择要：
- Theme Access 密码可能经 Admin API 读取员工 PII。https://hackerone.com/reports/3576972
- 无令牌 GET 可释放被挂起的私信并触发邮箱规则。https://hackerone.com/reports/3894647
- solidus_admin 地址保存路径的不完整修复，使用户管理者可能设置管理员密码（GHSA-rw5f 后续）。https://hackerone.com/reports/4180053

其余多为不完整修复跟进、信息泄露或特定站点报告，不全部展开。

## AI/TLDR 动态

今日 AI 圈焦点：一边是 **Anthropic 用 honeytokens 做 agent 沙箱遏制**（本日唯一 security 类），一边是开源与产品节奏——Qwen4-35B-A3B、FLUX 3.1、Transformers v5.26.0、Claude Code 2.1.337、Codex CLI 0.174.0——以及市场侧 Cognition／Baseten 高估值（Latent Space 简报）。另有一则「NSA 要求实验室暂停密码学研究」的传闻条目，**未作为事实收录**，仅计数。本窗口 AI/TLDR 新条目 **19**（security 1），另并入 Latent Space 新简报 **1**，合计按 **20** 计；video／showcase 低信号只点名不展开。

### 安全
- Anthropic honeytokens：诱饵密钥 + inference hooks，用于检测并阻断 agent 越权／逃逸。官方：https://www.anthropic.com/research/honeytokens ；仓库：https://github.com/anthropics/honeytokens ；AI/TLDR：https://ai-tldr.dev/releases/anthropic-honeytokens-agent-containment/ （403）
- GitHub Copilot 代码审查增加依赖漏洞／异常许可证扫描：https://ai-tldr.dev/releases/github-copilot-code-review-dependency-scans/
- UT Austin：为 agent harness 提供可验证策略（文中类比 eBPF）。https://ai-tldr.dev/releases/ut-infraai-agent-harnesses-need-ebpf/

### 模型
- Qwen4-35B-A3B：开源权重多模态 MoE，宣称 1M 上下文。https://ai-tldr.dev/releases/qwen-qwen4-35b-a3b/
- FLUX 3.1 Image：Black Forest Labs 增加蒙版编辑与 4K 细节。https://ai-tldr.dev/releases/black-forest-labs-flux-3-1-image/
- Lumine 2：开源游戏 agent（可通关《赛博朋克 2077》一类演示）。https://ai-tldr.dev/releases/lumineresearch-lumine-2/

### 工具与开源仓库
- Claude Code 2.1.337：从 git 地址安装插件、后台 skills。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-337/
- Gemini API Durable Implicit Caching：缓存前缀存活最长约 12 小时。https://ai-tldr.dev/releases/google-gemini-api-durable-implicit-caching/
- Codex CLI 0.174.0：可用 `codex --cloud` 从终端发起 Cloud 对话。https://ai-tldr.dev/releases/openai-codex-cli-0-174/
- Hugging Face Transformers v5.26.0：加入 Qwen4、Molmo3、Liquid Codec 等支持。https://ai-tldr.dev/releases/huggingface-transformers-5-26-0/
- Rex：Superlogical 提供可被编码 agent 驱动的终端。https://ai-tldr.dev/releases/superlogical-rex-available-to-everyone/
- ChatGPT Tax Checkup：在对话中估算退税或应纳税额。https://ai-tldr.dev/releases/openai-chatgpt-tax-checkup/

### 论文与研究／行业动态
- Anthropic《Measuring capabilities for pacing the frontier》：回应有关能力测量与节奏的讨论。https://ai-tldr.dev/releases/anthropic-measuring-capabilities-pacing-frontier/
- Microsoft Research Freehand：单一工具的 agent harness 评测宣称优于部分现有编码 agent。https://ai-tldr.dev/releases/microsoft-freehand-agent-harness/
- Sebastian Raschka：开源权重模型差距讨论。https://ai-tldr.dev/releases/sebastian-raschka-how-far-behind-open-weight-models/
- Axel Labs：DeepSeek-V4.1-Flash 在单张 RTX 4090 上的解码速度宣称。https://ai-tldr.dev/releases/axel-labs-deepseek-v4-1-flash-rtx-4090/
- **来源：Latent Space**［AINews］Bots drive Cognition to $78B, Baseten at $30B — Bots are Hot！关注 agent／bots 热潮下的融资与估值叙事。https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/
- video（Fireship 评 Amazon 开源权重模型）与 showcase（AI 控制 Jeep 车窗灯光）只计数不展开。传闻类「NSA 要求暂停密码学研究」不作为事实。

## Agent 用例动态

今日 Agent Use Cases 新条目 **17** 条。主题非常集中：**用 n8n／Make 做邮件分类、知识库答复、跟进与预约**，其次是个人事务（日历、家庭行政）和工程向（NixOS、物理引擎、基于 agent 的属性测试、机器自修复）。与安全／权限较相关的放在前面：有人让 agent 在周末无人值守地跟进邮箱并预约会议（出现不合格线索等误操作）；也有人把 NixOS 配置和打包交给 agent，并让其搭建 systemd 容器沙箱——说明「agent 写系统配置／长期值守」已进入日常，凭据与自动化发信权限需要收紧。

### 安全／权限相关
- 有业务方让 agent 在无人值守时监控收件箱、发送跟进并预约发现通话（Make；报道称周末发出 47 封邮件、约到 11 场，其中 3 个为不合格线索）。https://agentusecases.ai/use-case/run-inbox-follow-ups-and-book-discovery-calls-unsupervised
- 用 agent 管理自定义 NixOS 配置并打包仅在 GitHub 发布的软件，还曾让 agent 搭建 systemd 容器沙箱。https://agentusecases.ai/use-case/manage-a-custom-nixos-setup-and-package-software-with-agents
- Hermes Agent 24/7 运行，在内存耗尽或隔夜重启后协助修复机器。https://agentusecases.ai/use-case/fix-machines-after-memory-crashes-and-overnight-restarts
- Ephyra 用 agent 做属性测试，查找开发者遗漏的缺陷。https://agentusecases.ai/use-case/find-missed-bugs-with-agentic-property-based-testing

### 邮件与客服自动化（多为 n8n）
- 从邮件 PDF 抽取数据写入 CRM 并起草回复：https://agentusecases.ai/use-case/extract-pdf-data-from-emails-into-a-crm-and-draft-replies
- 跨六个邮箱分类与处理：https://agentusecases.ai/use-case/classify-and-handle-email-across-six-accounts
- 把邮件路由给四个专用 agent：https://agentusecases.ai/use-case/route-emails-to-four-specialized-agents
- 自动回复项目状态邮件：https://agentusecases.ai/use-case/reply-to-project-status-emails-automatically
- 基于公司知识库回复客户邮件：https://agentusecases.ai/use-case/answer-customer-emails-from-a-company-knowledge-base

### 销售／内容运营
- 用 Make + n8n 按关键词寻找 LinkedIn 潜在客户并做 waitlist 触达：https://agentusecases.ai/use-case/find-linkedin-prospects-for-waitlist-outreach
- 用 Make 把营销内容上传到 ClickUp 与 Dropbox：https://agentusecases.ai/use-case/automate-marketing-content-uploads-to-clickup-and-dropbox
- 在 Make 中搭建带分支的内容自动化：https://agentusecases.ai/use-case/build-branching-content-automation-in-make

### 工程、个人助理与效率
- 硬件工程师用编码 agent 独自搭建工程物理引擎：https://agentusecases.ai/use-case/build-an-engineering-physics-engine-with-coding-agents
- 用 Replit Agent 做项目的 Web 版：https://agentusecases.ai/use-case/build-a-web-app-version-of-a-project-with-replit-agent
- 用 Copilot 在约 20 分钟内完成大量重复性工单修改：https://agentusecases.ai/use-case/knock-out-repetitive-ticket-edits-with-copilot
- 用 Lindy 做日历摘要和长达数月的周期任务：https://agentusecases.ai/use-case/summarize-calendars-and-run-recurring-tasks-with-lindy
- 把家庭行政（校历、找供应商、生日跟进等）交给个人 agent：https://agentusecases.ai/use-case/hand-household-admin-to-personal-agents

## 地址／IoC 汇总

未见可核验且适合原样抄录的公开 IoC（C2、下载地址、IP、域名、钱包或样本哈希）。KmeX、Foxconn／WhiteArmor、YouTube／Roblox 恶意软件等报道均指向文章页，本报告未从原文摘到可独立核验的哈希或基础设施指标。防御侧优先按上文 CVE 的补丁版本、凭据轮换与异常代理／webshell 排查执行。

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

## 来源搜索 URL

- X Latest CVE/POC/exploit/0day：覆盖仅约 4–5 分钟（25 条）；CVE-2026 补搜＋时段切片＋relevancy 合并 174 条，约 12-04 00:41～23:04 UTC。
- X Latest 工具（github.com + C2／red team／nuclei）：2 条，12-04 06:07～19:15 UTC。
- X Latest 威胁组：Latest 约 1 小时（50 条）；relevancy 约 12-04 00:12～21:41 UTC（25 条）。
- LWiS List（https://x.com/i/lists/1239330068461244424 ，`get_lists_posts` 3 页）：窗内 201 条，约 12-03 23:02～12-04 22:58 UTC。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200；窗口新 34）
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （6 个活跃源，窗口新 8；吾爱破解已跳过）
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 个活跃源，7 天窗口新 2；微信公众号已跳过）
- pwn.watch RSS：https://pwn.watch/feed.xml （200，50 条；lastBuildDate 2026-12-05 00:00:00 GMT；本窗口新 19）
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （200；窗口新 3，均为老 CVE PoC，只计数）
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （200；已反映 Azure／PingIDM 12-07 期限）
- nday.land Just moved：https://www.nday.land/?since=48h （200，3 页，窗口新阶段变化 112，窗口外置顶 5 只计数；`/vuln/` 条目页 403）
- XFeed data.json（筛 kind=opensource）：https://xfeed.ai/data.json （Cloudflare **403**，新开源 0）
- 资源雷达 RSS：https://fuzhang.net/Radar/rss.xml （200；快照 50 条、跨度约 227.9 分钟；过筛后高信号 0）
- Latent Space 新闻订阅源：https://latent.space/feeds/news.xml （页面 https://latent.space/news/ ；200；本窗口新简报 1）
- AI/TLDR 订阅源：https://ai-tldr.dev/feed.xml （200；窗口新 19，其中 security 1）
- Agent Use Cases RSS：https://agentusecases.ai/feed.xml （200；窗口新 17）
- 阮一峰 Atom：https://www.ruanyifeng.com/blog/atom.xml （200；周五非周末版，不收录周刊节；第 421 期已在 seen_ids）
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （200；1814 条，dateReleased 2026-12-04T18:49:17.5459Z）

**验收**：采集、成稿结构（周五十节、无空节、无利用步骤）通过。链接核验：主链接已用浏览器 UA 抽查；**通过项附带注明**——`https://paper.seebug.org/3542` 返回 521；`https://forum.butian.net/share/5142` 为 box 网络无法连接（浏览器可开），不是 403；`https://ai-tldr.dev/releases/anthropic-honeytokens-agent-containment/`、`https://www.nday.land/vuln/CVE-…`、`https://threatpodium.com/threat-intelligence-report-2026-12-04/` 换 UA 后仍 403，已保留并改用官方／X 原帖核验。XFeed 403 已如实记录。落盘见文末路径。
