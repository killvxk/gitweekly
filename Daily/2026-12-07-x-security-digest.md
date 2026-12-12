# X 安全情报晚报 · 2026-12-07（周日）

> 报告时间：2026-12-07 约 20:00（America/Santiago），即 2026-12-08 约 07:00（香港时间）。本文件为 routine 于 2026-12-07T22:56:12Z 中断后的**补刊**，采集窗口仍以失败当次 raw（约至 12-07 23:00 UTC）为准；未改 routine／memory／skills／profile，亦未加入尚未写入 routine 的 openorigin。
> **覆盖时长**：X 只读窗口为 2026-12-06 23:00 UTC 到 12-07 约 23:04 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 12-07 22:59:44～23:03:46 UTC（约 4 分钟，关键词噪声刷屏）。因此加了 CVE-2026 Latest（25 条，12-07 22:50～23:04 UTC）、四个时段切片（overnight／morning／midday／evening；因量大正序每段往往只覆盖该时段末尾约 0.5–1 小时）、含 KEV／「in the wild」／RCE／patch 等条件的 relevancy 补搜（25+12 条，约 12-06 23:01～12-07 22:56 UTC）、以及 Exchange／TeamViewer／Apereo／HashiCorp／Submarine 等命名跟进。公开备援仍为 KEV／厂商 PRIMARY。
> - 工具组 Latest 仅 **6** 条，覆盖 12-07 09:58～17:33 UTC；可见 ShadowSync CLI、Decepticon 等讨论，几乎没有新的传统 C2 框架发布帖。
> - 威胁组 Latest 25 条主要落在 12-07 20:20～23:00 UTC；第二页 25 条覆盖 18:30～20:20 UTC；relevancy 25 条覆盖 12-07 00:23～20:03 UTC。
> - LWiS List 使用只读 get_lists_posts（该接口不支持 -is:retweet）连续 2 屏，去重后约 186 条，窗内 **167** 条（文本以 `RT @` 计转发约 76、其余约 91），约 12-06 23:02～12-07 22:53 UTC（约 24 小时）。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **32**（其中 ZDI-vulnerabilities 批次约 27，其余 5）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **2**。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 368 条，7 天窗口新条目 **27**（几乎全为同日 ZDI 公告批次）。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），lastBuildDate 为 Mon, 07 Dec 2026 18:00:00 GMT，本窗口新条目 **6**（Exchange／TeamViewer／Apereo CAS 为今日主线；PingIDM、IBM Aspera、Alpine、GL.iNet、NebulaGraph、LiteLLM、pnpm 等为订阅源刷新或既报跟进，下文不把它们写成新 0day）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内未见 id 的条目 **64**（列表最新 2026-12-06T19:40:42Z；多为仓库镜像／旧 CVE 登记，高信号与 X／pwn 交叉后写入 CVE 节，不单列）。ExploitGrid KEV 期限与官方目录交叉后，**CISA 官方 KEV 目录现为 1815 条**（dateReleased 2026-12-07T17:52:49.0146Z），较昨日 **+1**：新增 Exchange [CVE-2026-145693](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693)（dateAdded 12-07，due 12-10，forensicTriage Yes）。nday.land「Just moved」（?since=48h）已拉 1 页（无 rel=next），去重后 35 条，本窗口新阶段变化 **26** 条（另有窗口外置顶只计数）；列表页 200，部分单条 `/vuln/CVE-…` 换 UA+Referer 后仍 **403**，已保留列表／交叉链接并注明。XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer 后仍为 **Cloudflare 403**，本窗口新开源条数记 **0**。资源雷达 RSS 失败当次曾 **200**：快照 **50** 条，时间跨度约 **474 分钟**（2026-12-07 15:02:55～22:56:54 UTC），不能视为已覆盖 24 小时；脚本初筛「高信号」1 条经人工复核为时政／综合稿，**过筛高信号 0 条**。补刊时用 curl 再拉同一 RSS 遇 **SSL UNEXPECTED_EOF**，仍以失败当次快照为准、不编造。Latent Space 新闻订阅源 200：本窗口新简报 **0** 条（最新仍为 12-05 已收录的预训练曲线简报）。APP喵 RSS（https://www.appmiu.com/feed）**200**，共 12 条，最早一条 pubDate 可覆盖 24 小时窗口；本窗口新条目 **2**，均为影音播放器类，**过筛高信号 0**。AI/TLDR 本窗口新条目 **16**（security 类 **0**）。Agent Use Cases RSS 本窗口新条目 **17**。今日为周日，阮一峰周刊第 422 期已在 12-05 周六收录，本期**不加**周刊专节。
> **验收**：采集／核验链接／成稿／落盘与本机拷贝——见文末；流水线自检 1 轮通过（XFeed 403、雷达 SSL 重试失败、nday 单页 403、部分 AI/TLDR 与 Cobalt Strike 博客 403 已按规则如实记录）。

## 今日摘要

- **CISA KEV 今日 +1**：Microsoft Exchange Server OWA XSS [CVE-2026-145693](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693)（CVSS 9.3，Exploitation Detected，**尚无正式补丁**；due **2026-12-10**，须 Forensic Triage）。缓解与 5 月 [CVE-2026-42897](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-42897) 相同：确认 EEMS／EOMT 缓解已启用。
- **今日到期（12-07）的既有 KEV**：Azure APIM Classic [CVE-2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934)；PingIDM [CVE-2026-80325](https://support.pingidentity.com/s/article/PingIDM-SECADV202607)／[CVE-2026-80326](https://support.pingidentity.com/s/article/PingIDM-SECADV202607)（升到 8.1.2／8.0.3／7.5.4 并按公告改配置）。
- **TeamViewer** [CVE-2026-125690](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)：CVSS **10.0** 未认证 RCE 链，修复客户端 **15.84.7**；厂商称未见在野，并加了服务端临时限制。
- **CrowdStrike**：10 月 LLM 辅助入侵三家企业 Apereo CAS，疑用 9 月已修、**无 CVE** 的 theme 头 SpEL 预认证 RCE；约 **9000** 枚 TOTP 等被窃；请升到 **CAS 7.3.8.3+**。
- **供应链**：HashiCorp GitHub bot 被滥用、发布签名等凭据外流（Aikido／报道）；Fortra Cobalt Strike 因安全事件发 **4.13.1** 并重发许可。
- **其他高危披露**：OpenBao [CVE-2026-104088](https://github.com/openbao/openbao/security/advisories/GHSA-rh46-vc3j-w2w3)（升到 ≥2.6.2）；Elixir Ash／Flop／Plausible 分页游标 RCE；Apache Submarine [CVE-2026-129817](https://thehackernews.com/2026/12/apache-warns-of-critical-98-rated.html)（项目已退役、**无补丁计划**）。
- **事件**：Liberty Mutual（第三方厂商／Redwire 勒索邮件）、NHN Cloud（NVIDIA GPU 驱动漏洞打到 hypervisor；IoC `84.32.70.155`／`66.165.226.43`）、南非 Transnet 港口、DoorDash 进 HIBP（约 2.739 亿邮箱）等。
- **AI／Agent**：AI/TLDR 16 条、security 0；Cursor Multiplayer Agents、Interoperable Context 工作组等。Agent 用例 17 条，主线是 OpenClaw／本机 agent 运维与多机编排。

## CVE / POC / 漏洞

### 1. 【KEV 新入】Exchange OWA XSS 零日 CVE-2026-145693（在野，尚无补丁）
Microsoft 披露本地 Exchange Server Outlook on the web（OWA）跨站脚本 [CVE-2026-145693](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693)（CVSS 9.3，CWE-79）。未认证攻击者发送特制邮件；用户在 OWA 打开并满足交互条件后，恶意 JavaScript 在**受害者浏览器会话**中执行，可读写／发送该用户邮件。影响 **Exchange Server Subscription Edition（任意更新级别）**；**Exchange Online 不受影响**；已停服的 2016／2019 应视为永久易受攻击。微软标记 Exploitation Detected，**暂无安全更新**，永久性补丁日期未公布。缓解与 5 月 CVE-2026-42897 **完全相同**：若当时缓解仍在，则已覆盖；否则通过 EEMS 自动下发的 XML 定义，或更新后的 EOMT 脚本重新启用。CISA 于 **2026-12-07** 将其加入 KEV，due **2026-12-10**，要求 Forensic Triage，并遵循 BOD 26-04。nday 记披露／讨论升温；个别 `/vuln/` 页 403，以 MSRC／Exchange 博客／pwn.watch 为准。防御建议：立即核验 EEMS／EOMT；限制 OWA 暴露面；狩猎异常 OWA 会话与异常外发邮件；补丁发布后尽快安装。

- X 原帖：https://x.com/Dinosn/status/2129847145071321426 、https://x.com/PyroTek3/status/2129933892459045094 、https://x.com/DarkWebInformer/status/2130073078231175579
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693 、https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588
- 文章／条目页：https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html 、https://pwn.watch/i/microsoft-exchange-server-owa-xss-zero-day-cve-2026-145693 、https://www.nday.land/?since=48h 、https://exploitgrid.net/vulnerabilities/CVE-2026-145693
- 官方目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

### 2. 【今日到期 KEV】Azure APIM Classic CVE-2026-139934；PingIDM CVE-2026-80325／80326
昨日已入目录、**due 2026-12-07** 的条目今日仍是强制窗口：Azure API Management Classic [CVE-2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934)（平台侧已于 11-19 修复；已暴露密钥须按 Service Health 指引轮换并排查）；PingIDM [CVE-2026-80325](https://support.pingidentity.com/s/article/PingIDM-SECADV202607)／[CVE-2026-80326](https://support.pingidentity.com/s/article/PingIDM-SECADV202607)（升到 8.1.2／8.0.3／7.5.4，并按 SECADV202607 更新配置，如 `conf/access.json`）。pwn.watch 今日再次推送 PingIDM，属订阅源刷新，不是新披露。临近期限：Danfoss AK-SM 800A [CVE-2025-41450](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)／Mitel MiCollab [CVE-2026-133311](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) due **12-09**；TYPO3 [CVE-2026-125160](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) due **12-14**；Acronis Backup [CVE-2026-87887](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) due **12-17**。

- 厂商／目录：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 、https://support.pingidentity.com/s/article/PingIDM-SECADV202607 、https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://pwn.watch/feed.xml

### 3. TeamViewer 客户端 RCE 链 CVE-2026-125690（CVSS 10.0，已修）
TeamViewer 发布公告 [TV-2026-1017](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)：Remote／Tensor／ONE 客户端存在漏洞链 [CVE-2026-125690](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)，CVSS **10.0**，未认证即可经网络执行代码。修复版本客户端 **15.84.7**（以公告为准）。厂商称经漏洞赏金于 12-04 收到报告，**暂无在野利用迹象**，技术细节暂扣；并部署服务端临时措施：受影响旧版设备暂时只接受「曾经成功连通过」的伙伴，新连接需先升级——**不能替代补丁**。DEX／Frontline／Engage 据称不受影响。无法立即升级时应停止相关 TeamViewer 进程直至打补丁。尚未入 KEV。nday 记披露升温。

- X 原帖：https://x.com/Dinosn/status/2129948877726056456 、https://x.com/PyroTek3/status/2129933858841715111 、https://x.com/Dinosn/status/2129923490639757577
- 厂商公告：https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/
- 文章／条目页：https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html 、https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/ 、https://pwn.watch/i/teamviewer-rce-chain-cve-2026-125690 、https://www.nday.land/?since=48h

### 4. Apereo CAS 预认证 SpEL RCE（无 CVE；CrowdStrike：AI 辅助在野）
CrowdStrike 披露：2026-10-04 至 10-09，未知威胁行为体以「人工引导的 LLM agent」连续入侵三家实体（美国物流、跨国保险、美国保险）的 Apereo CAS SSO。疑似入口是 9 月 8 日已在 **CAS 7.3.8.3** 修复、**未分配 CVE** 的 theme 请求头 Spring Expression Language 注入：对公开登录端点发送特制 `theme` 头即可未认证 RCE，无需凭据或可选模块。后续动作包括反弹 shell、凭据收割、尝试内核 LPE／容器逃逸（报道提及 CVE-2026-52910）、以及从 Oracle MFA 库等处窃取约 **9000** 枚 TOTP seed、Kerberos keytab、SAML／OAuth／JWT 签名材料。补丁不会「收回」已泄露的 MFA 种子——须轮换。扫描器可能因无 CVE 号而漏检。防御：所有 CAS 7.3.x 升到 **≥7.3.8.3**；审计暴露的登录面；轮换 MFA／签名密钥并排查横向。

- X 原帖：https://x.com/Dinosn/status/2130016013785633211 、https://x.com/DFIR_Radar/status/2129954876667101502
- 文章／条目页：https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html 、https://pwn.watch/i/apereo-cas-theme-header-spel-rce-exploited-dec-2026

### 5. OpenBao 内部操作签发带策略令牌 CVE-2026-104088
OpenBao（HashiCorp Vault 开源分支）未正确校验内部构建请求的操作类型，部分内部操作被当作登录并签发令牌；若实体解析附带策略，令牌可能获得意外权限。[GHSA-rh46-vc3j-w2w3](https://github.com/openbao/openbao/security/advisories/GHSA-rh46-vc3j-w2w3)／CVE-2026-104088；修复已在 **v2.6.2**（8 月静默合入），顾问今日公开。社区插件在默认路径上限制了影响面，但仍应升级并审计异常登录类令牌。

- 厂商公告：https://github.com/openbao/openbao/security/advisories/GHSA-rh46-vc3j-w2w3 、https://github.com/openbao/openbao/releases/tag/v2.6.2
- 条目页：https://pwn.watch/i/openbao-internal-operation-token-creation-cve-2026-104088

### 6. Elixir 分页游标反序列化 RCE（Ash／Flop／Plausible 等）
hex.pm 在自身事件跟进中披露：多款 Elixir 软件把客户端回传的分页游标用 Erlang `binary_to_term` 解码，`:safe` 模式下仍可构造映射／结构，进而触发攻击者选定函数，导致 OS 命令执行。涉及 Ash keyset 分页 [CVE-2026-124283](https://github.com/ash-project/ash/security/advisories/GHSA-m5v6-3qwf-6w9r) 等，以及 Flop、Plausible CE 同类问题。请按各项目安全公告升级，并审查自定义游标解码路径。hex 博文：https://hex.pm/blog/security-incident-follow-up 。

- 厂商公告：https://hex.pm/blog/security-incident-follow-up 、https://github.com/ash-project/ash/security/advisories/GHSA-m5v6-3qwf-6w9r 、https://github.com/plausible/analytics/security/advisories/GHSA-g297-gc38-5wjr
- 条目页：https://pwn.watch/i/elixir-binary-to-term-cursor-rce-ash-flop-plausible-nov-2026

### 7. Apache Submarine API 认证可被绕过 CVE-2026-129817（无补丁计划）
[CVE-2026-129817](https://thehackernews.com/2026/12/apache-warns-of-critical-98-rated.html)（CVSS 9.8）允许绕过 Submarine API 鉴权规则。项目已于 2024-07 进入 Apache Attic，**不会发布补丁**。仍在运行的实例应立即下线或严格网络隔离，并迁移到受支持平台。nday 今日记披露相关变化。

- X 原帖：https://x.com/Dinosn/status/2129847047729930746
- 文章／条目页：https://thehackernews.com/2026/12/apache-warns-of-critical-98-rated.html 、https://www.nday.land/?since=48h

### 8. 既报高危跟进（非今日新 0day）
NebulaGraph metad 缺认证 [CVE-2026-145810](https://pwn.watch/i/nebulagraph-metad-missing-auth-cve-2026-145810)（默认端口 9559，尚无修复，限制内网）；WP Rocket [CVE-2026-125812](https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/) 在野；LiteLLM Enterprise [CVE-2026-145672](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8)；pnpm 12 [CVE-2026-145650](https://github.com/pnpm/pnpm/security/advisories/GHSA-jg5c-8mvg-5wph)；Alpine sshd／musl「SSHole」、GL.iNet GoodCloud、IBM Aspera Faspex [CVE-2026-123218](https://pwn.watch/i/ibm-aspera-faspex-authorization-bypass-cve-2026-123218)（已在 KEV）等仍在订阅源与讨论中出现。TeamCity／Veeam／Acronis／Zimbra 等昨日条目继续有噪声转发。

- 交叉条目：https://pwn.watch/feed.xml 、https://www.nday.land/?since=48h 、https://api.exploitgrid.net/api/exploits?page=1&limit=100

## 工具与 GitHub 发布

### 1. ShadowSync CLI（红队／攻防协作上下文）
X 上出现 [ShadowSync CLI](https://github.com/MateoV101/shadowsync-cli)：面向多操作员渗透／红队与其 AI agent 的共享上下文工具。仅记录公开仓库存在与定位，不转载使用步骤。

- X 原帖：https://x.com/ipurple/status/2129982704842072087
- GitHub：https://github.com/MateoV101/shadowsync-cli

### 2. 其他可见讨论
- 开源红队 agent「Decepticon」等在工具组检索中出现（星标／宣传帖较多）；只作存在性记录，**不**链 exploit／攻击流程。
- XFeed 开源接口今日仍 403；APP喵本窗口 2 条均为影音客户端（CupO-X、Stream Tube），过筛后 **0** 条并入本节；资源雷达过筛后 **0** 条。
- 本日无显著的新传统 C2 框架 GitHub 首发帖。

- X 原帖（工具组样例）：https://x.com/HenryPengu/status/2129893720564658376 、https://x.com/ipurple/status/2129982704842072087

## APT / Malware 分析

### 1. HashiCorp GitHub：bot 账户被滥用，发布签名等凭据外流
Aikido 与多家媒体报道：约 12-05，两个 HashiCorp bot（如 `hc-github-team-secure-vault-core`、`hashibot-web`）向至少 12 个仓库推送含窃密逻辑的 GitHub Actions／测试，覆盖 Vault、Packer、Terraform 云厂商 provider、开发者门户等，外带生产／预发签名密钥、Artifactory／Terraform Registry／GitHub／Vercel 等令牌。攻击者多用临时分支＋PR 触发后删除。报道称**尚未**在默认分支或已发布制品中看到恶意代码，但签名凭据失守意味着「带有效签名的未来版本」不能再默认信任。建议：钉住已知良好版本、暂停自动升级、保留 Terraform lockfile，直至 HashiCorp／IBM 确认轮换并给出官方说明。截至采稿时公开声明仍有限，以 BC／Register 报道为准。

- X 原帖：https://x.com/Dinosn/status/2129952725697986818
- 文章：https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/ 、https://www.theregister.com/security/2026/12/07/hashicorps-keys-to-the-kingdom-allegedly-nicked-in-github-raid/5314969

### 2. Fortra Cobalt Strike：安全事件后发布 4.13.1 并重发许可
官方账号称 Fortra 确认安全事件，相关地发布 Cobalt Strike **4.13.1** 并重新签发 license key；称客户信息未受影响。官方博文对本机请求返回 **403**（换 UA+Referer 仍失败），已保留链接并注明。许可持有者应按厂商邮件／控制台指引轮换。

- X 原帖：https://x.com/_CobaltStrike/status/2130029091432608173 、https://x.com/NinjaParanoid/status/2130030917267882263
- 厂商页（采时 403）：https://www.cobaltstrike.com/blog/cobalt-strike-4131-and-license-reissuance

### 3. Liberty Mutual：第三方厂商事件，Redwire 向客户群发勒索邮件
Liberty Mutual 确认涉及业主索赔拍照所用**第三方厂商**的安全事件；新勒索组织 Redwire 向客户发邮件，声称约 16.5 万保险记录与 25.7 万房屋照片（约 47 GB）已在暗网公布。公司称正调查并通知受影响方。

- X 原帖：https://x.com/Dinosn/status/2129772897124143339
- 文章：https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/

### 4. NHN Cloud：利用 NVIDIA GPU 驱动漏洞打穿 Gwangju 区 hypervisor
韩国 NHN Cloud 确认外部攻击者利用 NVIDIA GPU 驱动漏洞进入光州（Gwangju）区域容器后影响 hypervisor，并安装恶意软件；已向 KISA 报告。公司阻断攻击者 IP、隔离节点、撤销疑似泄露权限；客户应检查与 `84.32.70.155`、`66.165.226.43` 的通信。尚未确认个人数据外泄。具体 CVE 编号厂商未点名。

- X 原帖：https://x.com/LandscapeThreat/status/2130075114347917577 、https://x.com/N3mes1s/status/2129867884440805821
- 文章：https://www.bleepingcomputer.com/news/security/hackers-exploit-nvidia-driver-flaws-in-nhn-cloud-hypervisor-breach/

### 5. 南非 Transnet 港口网络事件与强制履行不能；其他跟进
Transnet 在网络事件后宣布 force majeure，港口运营受扰。另有希腊税务门户遇袭下线、LG Energy Solution 全球工厂受网络攻击影响、G.SKILL 官网下载链投毒、GitHub 假 Windows 应用＋ClickFix 窃密、DoorDash 数据集进入 HIBP（约 **2.739 亿**唯一邮箱，事件发生约 2026-10）等报道。HiveMind 后门、Patchwork 等分析帖亦有传播；暗网／勒索对 Nestlé 等声称仍待官方确认，仅作观察。

- X 原帖：https://x.com/Dinosn/status/2129772870876442912
- 文章：https://securityaffairs.com/204834/cyber-crime/transnet-declares-force-majeure-after-cyber-incident-disrupts-south-african-ports.html 、https://haveibeenpwned.com/PwnedWebsites#DoorDash 、https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/ 、https://www.bleepingcomputer.com/news/security/hackers-flood-github-with-fake-windows-apps-in-clickfix-attacks/ 、https://securityaffairs.com/204752/intelligence/greece-takes-tax-portal-offline-after-cyberattack-on-government-systems.html

### 6. CrowdStrike 所述 CAS 入侵的后续手法（与 CVE 节交叉）
除初始入口外，报告描述凭据收割、失败的 LPE／逃逸尝试、以及 MFA／密钥材料批量导出，手法更接近初始访问经纪（IAB）为勒索前置。防御重点仍是 CAS 版本、MFA 种子轮换与签名密钥作废。

- 文章：https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html

## SecureFlow 信息流精选

### community
- **奇安信攻防社区**：Windows 样本链分析「从伪装 Chrome 到内核驱动」（https://forum.butian.net/share/5360）。**box 网络无法连接该论坛（超时，非 UA 问题），浏览器可开**。
- **Seebug Paper**：全同态加密相关论文笔记（https://paper.seebug.org/3543）；采时源站返回 **521**，保留链接。

### BugBounty
- HackerOne 公开报告：顺序 IDOR 导致客户 PII 泄露（https://hackerone.com/reports/4205414）；组件仓库配置经 Linked Component API 披露（https://hackerone.com/reports/4162522）。昨日已报的 v0.dev DNS rebinding SSRF（https://hackerone.com/reports/3757841）再次出现在 all 流，不重复展开。

### blog
- **ZDI-vulnerabilities**：12-07 北京时间约 14:00 批次大量公告（MLflow 多条代码注入 RCE、Netdata／LibreOffice／内核／NetBSD 等）。与 X 无一一对应热帖的，作批次记录；高优先级可对照 ZDI 站点按产品过滤。例：http://www.zerodayinitiative.com/advisories/ZDI-26-1208/ （MLflow PyTorch pickle 模块代码注入 RCE）。

## AI/TLDR 动态

本窗口 **16** 条，其中 **security 类 0**；Latent Space 新闻订阅源本窗口新简报 **0**。主线偏模型与生态：Cohere Transcribe 2；OpenAI／Microsoft／NVIDIA／Notion 等推动的 [Interoperable Context](https://ai-tldr.dev/releases/interoperable-context-working-group/) 可移植 agent 上下文；Meta Muse 登陆欧盟成人用户；Claude Code 默认代写反馈／bug 报告引发反感；Vitalik 评 AI 数学证明；Jane Street 向 CoreWeave 追加约 30 亿美元；Black Forest Labs 首个语言模型 FLUNG 8B；Qwen4／oMLX／Basalt／Magnitude 等本地推理更新；以及 [Cursor Multiplayer Agents](https://ai-tldr.dev/releases/cursor-multiplayer-agents/)（多人共同驾驭同一云端 agent）。部分条目页换 UA 后仍 **403**，已保留 https://ai-tldr.dev/ 列表链接。

- 订阅源／首页：https://ai-tldr.dev/feed.xml 、https://ai-tldr.dev/
- 代表性条目：https://ai-tldr.dev/releases/interoperable-context-working-group/ 、https://ai-tldr.dev/releases/cursor-multiplayer-agents/ 、https://ai-tldr.dev/releases/claude-code-auto-drafted-feedback-backlash/ 、https://ai-tldr.dev/releases/cohere-transcribe-2/
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/

## Agent 用例动态

本窗口 **17** 条。主线：用 OpenClaw／Hermes／ChatGPT Agent／Grok Bot 做个人运维（服务器巡检、邮件摘要、SSL 检查）、Obsidian 周报、Telegram 驱动双业务工作流、本机 Qwen4 编程 agent、以及从聊天机器人向多台机器拉起 agent 舰队（Stampede）。与安全较近的是「个人 ops 助手」会触达服务器与邮箱凭据边界，以及隔夜／定时任务失败时的权限面。

- 订阅源／站点：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/
- 代表性条目：https://agentusecases.ai/use-case/run-a-personal-ops-assistant-for-servers-email-and-notes 、https://agentusecases.ai/use-case/spin-up-a-fleet-of-agents-on-remote-machines-from-a-chat-bot 、https://agentusecases.ai/use-case/generate-weekly-obsidian-vault-reports-from-clips-and-git-di 、https://agentusecases.ai/use-case/run-two-businesses-workflows-from-telegram

## 地址／IoC 汇总

- IPv4 `84.32.70.155`、`66.165.226.43`：NHN Cloud 事件中建议客户检查的外部通信地址（来源：BleepingComputer 对 NHN 通知的报道）。
- GL.iNet 事件中此前记录的 `170.39.226.219` 仍为厂商已承认的部分处置流量，不能一律当成攻击者 C2（非今日新 IoC，仅提醒）。
- 其余条目多见暗网站点／样本哈希未在公开报道中原样给出完整可复核列表；**未见**更多可安全抄录的公开 IoC。
- 狩猎提示（非 IoC）：Exchange OWA 异常会话与异常外发；TeamViewer 未升级客户端的新连接被服务端拒绝的日志；Apereo CAS 登录端异常 `theme` 头（补丁前）；HashiCorp／Terraform 供应连应核对签名密钥轮换公告而非单一 IP。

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

## 来源搜索 URL（含条数与覆盖区间）

- X Latest／relevancy／切片与 LWiS：见文首覆盖说明；合并去重帖约 449 条（含 List）。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （新 32）
- SecureFlow community／blog 分类源列表与按源 articles 接口；community 新 2，blog 新 27
- pwn.watch：https://pwn.watch/feed.xml （新 6；lastBuild Mon, 07 Dec 2026 18:00:00 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （窗内未见 id 64）；https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land：https://www.nday.land/?since=48h （新阶段变化 26；单页部分 403）
- XFeed：https://xfeed.ai/data.json （403；开源新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （失败当次 200／50 条／约 474 分钟／过筛高信号 0；补刊 curl SSL 失败）
- Latent Space：https://latent.space/feeds/news.xml （新简报 0）
- APP喵：https://www.appmiu.com/feed （新 2／高信号 0）
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 16／security 0）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 17）
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1815；+1 Exchange）
- 周末周刊：本期不加（第 422 期已在 12-05 收录）

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-07-x-security-digest.md`；本机 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-07-x-security-digest.md`。  
**验收**：采集通过（XFeed 403、雷达补刊 SSL、nday 单页 403、部分站点 403／521／butian 超时已如实记录，0 高信号不计失败）；核验链接通过（主链接已用浏览器 UA 抽查，失败项已注明）；成稿结构齐全；落盘与本机拷贝见交付记录。
