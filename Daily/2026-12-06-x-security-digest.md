# X 安全情报晚报 · 2026-12-06（周日）

> 报告时间：2026-12-06 约 20:00（America/Santiago），即 2026-12-07 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-12-05 23:00 UTC 到 12-06 约 22:56 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day，lang:en）25 条只覆盖 12-06 22:52:45～22:56:15 UTC（约 3.5 分钟，关键词噪声刷屏）。因此加了 CVE-2026 Latest（25 条，12-06 21:09～22:52 UTC，仍有 next_token）、四个时段切片（overnight／morning／midday／evening；因量大正序每段往往只覆盖该时段末尾约 1 小时，不是全量翻页）、含 KEV／「in the wild」／RCE／patch 等条件的 relevancy 补搜（25 条，约 12-05 23:03～12-06 19:25 UTC，接近 20 小时）、以及 WP Rocket／Shibboleth／Synology、命名漏洞跟进、NebulaGraph 等定向补搜。公开备援仍为 KEV／厂商 PRIMARY。
> - 工具组 Latest 仅 **4** 条，覆盖 12-06 12:32～21:28 UTC；第二页为空。本窗口几乎没有新的 C2／红队工具 GitHub 发布帖。
> - 威胁组 Latest 25 条，主要落在 12-06 22:04～22:55 UTC（约 50 分钟）；第二页 25 条覆盖 21:12～22:04 UTC；relevancy 21 条覆盖 12-06 00:17～22:53 UTC（约 23 小时，噪声较多）。
> - LWiS List 使用只读 get_lists_posts（该接口不支持 -is:retweet）连续 2 屏，去重后 181 条，窗内 **122** 条（原创 66、转发 56），约 12-05 23:09～12-06 22:09 UTC（约 23 小时）。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条（接口全集最新 2026-12-06 22:03、最旧 2026-11-24 14:00，北京时间），本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **8**。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **0**。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 368 条，7 天窗口新条目 **0**。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），lastBuildDate 为 Sun, 06 Dec 2026 19:55:42 GMT，本窗口新条目 **3**（其中 1 条为今日新披露的 NebulaGraph，另 2 条是昨日已报的 Alpine「SSHole」与 GL.iNet GoodCloud，订阅源 pubDate 被刷新，下文不把它们写成新 0day）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **0**（列表最新 2026-12-04T22:02:05Z）。ExploitGrid KEV 期限与官方目录交叉后，**CISA 官方 KEV 目录现为 1814 条**（dateReleased 2026-12-04T18:49:17.5459Z），较昨日无新增；dateAdded 为 12-04 的仍是 Azure APIM 与两条 PingIDM，期限以 CISA 为准。nday.land「Just moved」（?since=48h，默认最低阶段 patch）已拉 1 页（无 rel=next），去重后 59 条，本窗口新阶段变化 **5** 条（另有 5 条窗口外置顶只计数不展开）；置顶 KEV 仍为已报的 Azure APIM、Acronis，以及 dateAdded 实为 2025-12-05 的旧条目 CVE-2025-55182，不当作今日新入 KEV。XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer: https://xfeed.ai/?kind=opensource 后仍为 **Cloudflare 403**，本窗口新开源条数记 **0**，未用首页未过滤推荐流充数。资源雷达 RSS **200**：快照 **50** 条，时间跨度约 **548.9 分钟**（2026-12-06 13:20:11～22:29:05 UTC），不能视为已覆盖 24 小时；脚本初筛 2 条实为时政通稿与游戏汉化补丁，人工复核后 **过筛高信号 0 条**。Latent Space 新闻订阅源 200：本窗口新简报 **0** 条（最新仍为 12-05 已收录的预训练曲线简报）。APP喵 RSS（https://www.appmiu.com/feed）今日 **200**（此前曾遇 522），共 12 条，最早一条 pubDate 为 2026-11-23，已覆盖超过 48 小时，无需 paged=2；本窗口新条目 0、过筛高信号 **0**（计数 0 不算验收失败）。AI/TLDR 订阅源 200：本窗口新条目 **11**，其中 security 类 **1**（releases 页换 UA 后遇 403／挑战页，已改用微软官方公告核验）。Agent Use Cases RSS 200：本窗口新条目 **16**。今日为周日，非周末加刊日：阮一峰周刊第 422 期已在昨日（周六）收录，本期不加「周末：阮一峰周刊精选」节。

## 今日摘要

- **CISA KEV 仍为 1814 条，无今日新增**。12-04 列入的 **Azure API Management Classic CVE-2026-139934** 与 **PingIDM CVE-2026-80325／CVE-2026-80326** 联邦修补期限均为 **2026-12-07（周一）**，X 与 LWiS 今日仍在密集提醒。微软已于 11-19 在平台侧修复 APIM，但已暴露密钥不会自动失效，须按 Service Health（MZK9-GH0）轮换；Ping 升级到 8.1.2／8.0.3／7.5.4 后仍须按公告检查配置（如 conf/access.json），只看版本号可能误判已修复。
- **WP Rocket CVE-2026-125812（CVSS 9.8）仍是本日讨论最多的在野利用**：未认证 RCE，影响 3.15–3.24.1，且需开启「CSS 背景图 LazyLoad」或「Self-host / Host Fonts Locally」。官方修复为 **3.24.2**（11-19 发布）。Patchstack 称第一次攻击出现在 11-25 15:27 UTC，11-26 一天就拦截数万次。今日 Sucuri／NOC.org／CleanBrowsing 称攻击手法在 24 小时内有变化：多数改为滥用 Self-host Google Fonts、伪造 Google Fonts URL，请求里不再直接带 PHP。应升级或关闭上述两项功能，并检查异常 `rocket_beacon` 请求与站点上突然出现的 PHP 文件。**尚未进入 CISA KEV**。
- **NebulaGraph CVE-2026-145810（CVSS 4.0 9.3／3.1 9.8）今日由 VulnCheck 披露**：到 3.8.0 为止，metad 的 Thrift MetaService（默认端口 9559）用户／角色管理 RPC 不校验调用者，未认证即可列出未加盐 MD5 密码哈希、建账号、授予 GOD 角色并重置密码。3.8.0 仍是最新版，**尚无修复版本**。应立即把 metad 端口限制在可信网络。来源：pwn.watch ＋ VulnCheck。**未入 KEV**。
- 高危但目前报道称未见在野的提醒： **LiteLLM Enterprise 代理未认证读文件 CVE-2026-145672（CVSS 10.0）**（官方 GHSA 署期 10-27，今日在 X 上被广泛转发；修复 1.103.10／1.104.8／1.105.6／1.106.5，建议升到包含全部修复的较新版本如 1.110.0）；**pnpm 12 全局虚拟存储路径遍历 CVE-2026-145650（CVSS 10.0）**，在 `enable-global-virtual-store=true` 时恶意依赖可写出存储目录，修复 **12.10.0**；**Shibboleth OpenSAML C++ CVE-2026-145755（CVSS 9.1）**，默认可达的 ECP 端点可被未认证攻击者伪造 SAML 断言，升级到 OpenSAML **3.3.2**（Windows 上 Shibboleth SP **3.6.1**）。
- 事件侧：美国 **Principal Financial Group** 周日向 BleepingComputer 确认，12-02 晚发现可疑活动后主动把全部系统下线，称调查尚未发现客户数据或账户受影响，服务仍在恢复。澳大利亚 **Monash IVF** 称 12-01 至 12-02 发现有人利用网站漏洞并配合社会工程进入系统，拷走部分患者的健康／生育治疗信息（含证件号、Medicare、银行账户等），影响人数尚未公布。**Woolworths** 14 日万澳大利亚会员记录泄露是 12-04 已披露事件，今日仍在讨论，并出现暗网叫卖约 1030 万条／93 GB 的未证实声称。另有 **LG Energy Solution** 周日确认外部攻击并关停全球 IT、以及 Nestlé／Mount Sinai 等尚未获官方确认的勒索声称。
- AI 侧：微软加入 Chrome 的证书迁移安排——**含 ECDSA P-256 CA 密钥的证书链将在 2027 年初不再被信任**（Windows Trusted Root 计划 2027-02-23，Edge／WebView2 2027-03-15）。这是本期 AI/TLDR 唯一的 security 条目。Latent Space 本日无新简报。

## CVE / POC / 漏洞

### 1. KEV 三条漏洞修补期限到 12-07，官方目录仍是 1814 条
CISA 官方 KEV 本日仍为 **1814** 条，dateReleased 2026-12-04T18:49:17Z，无新增。12-04 列入的三条联邦 BOD 期限均为 **2026-12-07**，Forensic Triage: Yes。CVE-2026-139934 为 Azure API Management Classic 不正确授权，未认证请求可对 Classic 实例做管理操作（含密钥）；平台已于 11-19 修复，但已暴露凭据须按指引轮换并排查 Service Health 条目 MZK9-GH0。CVE-2026-80325／CVE-2026-80326 分别涉及 PingIDM 策略对象校验导致的脚本执行，以及通过托管对象复制绕过字段级权限；修复版本 8.1.2／8.0.3／7.5.4，升级后仍须核对本应一并修改的配置。X 今日强调「期限是周一」。

- X 原帖：https://x.com/deceptioncheck_/status/2129698293273813403 、https://x.com/_Scyvex/status/2129686083214455162 、https://x.com/SamAiPr/status/2129469186900402614 、https://x.com/vishalmasih_/status/2129670656035856503
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 、https://support.pingidentity.com/s/article/PingIDM-SECADV202607
- 官方目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- 文章／佐证：https://www.nday.land/vuln/CVE-2026-139934 、https://www.nday.land/vuln/CVE-2026-80325 、https://exploitgrid.net/vulnerabilities/CVE-2026-139934

### 2. WP Rocket CVE-2026-125812：未认证 RCE 仍在被利用，今日攻击手法有变化
CVE-2026-125812（CVSS 9.8）影响 WP Rocket **3.15 至 3.24.1**，且至少开启了 LazyLoad for CSS background images 或 Self-host / Host Fonts Locally 之一。攻击者向公开的 AJAX 端点（`admin-ajax.php`，action=`rocket_beacon`）提交伪造测量结果，使站点从攻击者控制的地址拉取内容并写成 PHP。厂商修复版本为 **3.24.2**（2026-11-19）；若暂时无法升级，官方建议关闭上述两项功能。Patchstack（11-27 文）称首次利用出现在 **11-25 15:27 UTC**，11-26 单日拦截数万次，并公布了当时最活跃的一批源 IP（见「地址／IoC」）。今日 @danielcid（Sucuri）、NOC.org 与 CleanBrowsing 称近 24 小时手法有变：多数改走 Self-host Google Fonts、使用伪造的 Google Fonts URL，请求中不再直接包含 PHP。建议升级后检查 `wp-content/`、uploads、cache、wp-rocket-config 等处是否出现意外 PHP 文件。**尚未进入 KEV**。只记事实与公告，不写利用步骤、不链 PoC。

- X 原帖：https://x.com/averyjparker/status/2129710565052330438 、https://x.com/_r_netsec/status/2129452176754065763 、https://x.com/danielcid/status/2129460348243906912 、https://x.com/cleanbrowsing/status/2129448820383899980 、https://x.com/perezbox/status/2129450800258875821 、https://x.com/noc_org/status/2129449685798748343
- 厂商公告：https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/
- 文章：https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/ 、https://noc.org/articles/wp-rocket-vulnerability-exploit-cve-2026-125812 、https://www.securityweek.com/critical-wordpress-wp-rocket-vulnerability-exploited-days-after-patching/
- 佐证：https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/wp-rocket/wp-rocket-3242-unauthenticated-remote-code-execution

### 3. 来源：pwn.watch／VulnCheck — NebulaGraph CVE-2026-145810，无修复版本
VulnCheck 于 **2026-12-06** 发布 CVE-2026-145810（CWE-306）：NebulaGraph 至 **3.8.0**（目前仍是最新发布）的 metad Thrift MetaService 用户管理 RPC 缺少认证。能访问 metad 端口（默认 **9559**，本应只在内网）的攻击者可列出未加盐 MD5 密码哈希、创建用户、授予 GOD 角色并重置密码，从而控制所有 graph space。公告写明 **No fixed release**。防御上应立即防火墙限制 9559／元数据端口，仅允许集群内部访问，并关注厂商后续补丁。**未入 KEV**，目前报道未称在野利用。只写事实与公告页，不链源码级利用细节。

- X 原帖：https://x.com/CVEnew/status/2129669104923525527 、https://x.com/EnclaveRadar/status/2129660235505701186 、https://x.com/cvedotnow/status/2129657730168168705
- 厂商／分析：https://www.vulncheck.com/advisories/nebulagraph-through-3.8.0-missing-authentication-in-metad-user-management-rpcs
- 佐证：https://pwn.watch/i/nebulagraph-metad-missing-auth-cve-2026-145810 、https://www.cve.org/CVERecord?id=CVE-2026-145810

### 4. LiteLLM Enterprise 未认证读文件 CVE-2026-145672（CVSS 10.0）；nday 今日另有两条补丁阶段变化
X 今日大量转发：在启用 Enterprise 许可的 LiteLLM 代理上，未认证请求可诱使代理读取本地文件（例如 `/proc/self/environ`）并发送到攻击者指定的 URL，从而泄露 `LITELLM_MASTER_KEY` 与供应商 API 密钥。官方 GitHub Advisory（GHSA-w4c7-34wj-hqm8）署期为 **2026-10-27**，受影响版本线为 1.103.10／1.104.8／1.105.6／1.106.5 之前，对应修复版本同上；今日转发多建议升级到 **1.110.0** 或已包含全部修复的版本。公开资料称未见攻击报告，**未入 KEV**。不要把它写成「今日才首次披露的 0day」。nday.land 本窗口还记录了较旧的 LiteLLM 条目 CVE-2026-59819／CVE-2026-59820 在 12-06 进入补丁阶段（距原披露已约 151 天），同属该项目的路径遍历／本地文件读取家族，可一并核对补丁。

- X 原帖：https://x.com/IntegrityLabAi/status/2129675229421085137 、https://x.com/everycve/status/2129660486652485807 、https://x.com/itriskmgr/status/2129642277475865086
- 厂商公告：https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8
- 佐证：https://pwn.watch/i/litellm-enterprise-unauth-file-read-master-key-cve-2026-145672 、https://www.nday.land/vuln/CVE-2026-59819 、https://www.nday.land/vuln/CVE-2026-59820

### 5. pnpm 12 全局虚拟存储路径遍历 CVE-2026-145650（CVSS 10.0）
GHSA-jg5c-8mvg-5wph（署期 11-20）指出：pnpm v12 在 `enable-global-virtual-store=true`（默认关闭，但某些包装／运行时安装会打开）时，依赖 `package.json` 的 version 字段被原样拼进全局虚拟存储路径且未检查路径遍历，恶意 tarball 或 git 依赖可能在 `pnpm install`／`add`／`update` 时写出存储目录之外（例如覆盖 git hooks）。受影响 **>=12.0.0 且 <12.10.0**，修复 **12.10.0**。今日 X 提醒称未见攻击报告，**未入 KEV**。

- X 原帖：https://x.com/IntegrityLabAi/status/2129708715045703856
- 厂商公告：https://github.com/pnpm/pnpm/security/advisories/GHSA-jg5c-8mvg-5wph 、https://github.com/pnpm/pnpm/releases/tag/v12.10.0
- 佐证：https://pwn.watch/i/pnpm-12-global-virtual-store-path-traversal-cve-2026-145650

### 6. Shibboleth OpenSAML C++ CVE-2026-145755（CVSS 9.1）：ECP 端点可伪造 SAML 登录
OpenSAML C++ **3.3.2 之前**（Windows 上 Shibboleth Service Provider 例如 **3.6.1 之前**）将消息处理与安全检查组合在一起，未认证攻击者可在默认启用的 SAML 2 ECP 端点伪造断言、建立会话。X 与 CVE 记录称目前**尚未观察到在野利用**。修复：升级到 OpenSAML 3.3.2 或关闭／限制 ECP 端点。**未入 KEV**。

- X 原帖：https://x.com/Nileshblog/status/2129630553657766207 、https://x.com/EnclaveRadar/status/2129517738682949843 、https://x.com/BreachBeacon/status/2129524193536754119
- 佐证：https://www.cve.org/CVERecord?id=CVE-2026-145755

### 7. 既有在野／KEV 漏洞今日仍被跟进；其他高信号补丁
JetBrains TeamCity On-Premises CVE-2026-136858、Veeam Service Provider Console CVE-2026-58073／CVE-2026-58072、Acronis Backup CVE-2026-87887（已在 KEV，期限 **12-17**）、OpenEMR 11 月那批缺陷、Zimbra CVE-2026-137843（及同批仍无完整修复的兄弟问题，X 提及 CVE-2026-93643）今日仍有提醒。修复版本与昨日晚报一致：TeamCity 2026.1.7／2026.2.3／2026.3；Veeam SPC **9.3.0.35057**；Acronis cPanel/WHM 插件 **1.9.3.1031**、Plesk 扩展 **1.8.12.659**；OpenEMR **8.5.0**；Zimbra 的 CVE-2026-137843 在 10.1.22 仍无确认补丁，应审计 loginAs。TeamCity、Veeam、OpenEMR、Zimbra **尚未进入 KEV**。

另外：Patchstack 将 WordPress 插件 FireBox（至 3.1.17）CVE-2026-142640 标为已知利用，修复 **3.1.18**。Synology MailPlus Server 公告 Synology-SA-26:11（首次 6 月发布，**12-03 更新**）中的 CVE-2026-13136 为 CVSS **10.0** 不正确授权，可远程读写任意文件；修复为 DSM 7.3 上 **4.0.1-31663**、DSM 7.2.x 上 **4.0.1-21663**。这是旧公告今日被再次传播，不是新 0day。另有帖子提醒 DSM 上已在 KEV、并被标记存在勒索利用的 CVE-2024-10441，以及第二条未登录缺陷 CVE-2026-120382，应安装对应分支最新小版本（例如 7.2.2-72806-11，而不是只停在 -72806-1）。不要把 MailPlus 与 DSM 两条线混为一谈。

- X 原帖：https://x.com/modularciso/status/2129649417217351964 、https://x.com/DreamSIEMLLC/status/2129671423803478421 、https://x.com/wei_kswiss/status/2129683836040773670 、https://x.com/EverThreadLive/status/2129608466125775090 、https://x.com/JeffLiford/status/2129635044444569644
- 厂商公告：https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/ 、https://security-advisory.acronis.com/advisories/SEC-12645 、https://www.synology.com/en-global/security/advisory/Synology_SA_26_11
- 佐证：https://pwn.watch/i/jetbrains-teamcity-agent-registration-auth-bypass-cve-2026-136858 、https://pwn.watch/i/veeam-service-provider-console-cve-2026-58072-58073 、https://pwn.watch/i/acronis-backup-cpanel-plesk-authz-cve-2026-87887

### 8. 来源：pwn.watch／nday.land 的其他本窗口变化（多为补录或低优先级）
pwn.watch 本窗口 3 条「新」条目里，Alpine OpenSSH／musl「SSHole」CVE-2026-123158 与 GL.iNet GoodCloud 事件是昨日晚报已展开的条目，订阅源 pubDate 今日被刷新，只作状态核对。nday 本窗口 5 条阶段变化中，除上述 LiteLLM 补丁外：CVE-2026-139281（Linux nf_conntrack IPv6 nexthdr 偏移被截断，有研究者讨论／置顶，列表写 0/4 公开 PoC 源，**不按「已有公开 PoC」展开**）；CVE-2026-99490（Linux HID wacom 释放后使用，T+17 出现 PoC，中低优先级，只计数）；CVE-2026-144293（websocket-driver 资源耗尽，12-04 补丁阶段，脚本曾误标 KEV，并非新入 CISA 目录）。

- 文章／条目页：https://pwn.watch/i/alpine-openssh-musl-crypt-password-auth-bypass-nov-2026 、https://pwn.watch/i/glinet-goodcloud-routers-kvm-malware-nov-2026 、https://www.nday.land/vuln/CVE-2026-139281
- 官方目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

## 工具与 GitHub 发布

本窗口 X 工具组几乎没有新的 C2／红队框架发布。可见的高信号偏研究与工程：

- LWiS 成员 Dinosn 分享微软开源的 **FreeHand**：约 200 字提示词、一个 bash 工具、由模型自己编辑的上下文，以及成本／时间计量的 agent harness。
- CodeColorist 更新移动运行时检查工具 **igf / Grapefruit v1.2.0**（NSKeyedUnarchiver／Nib／dyld_shared_cache 等可视化、dex／RN／ARM64 反编译），仓库为 https://github.com/ChiChou/grapefruit 。
- Florian Roth（@cyb3rops）指出 Eyal 汇总了 Agentic Offensive Frameworks 的实战例子，与其「防御极简主义」一文交叉；只记录文章存在，不转载攻击步骤。
- @exploitlabHQ 称其红队研究已累计 6 个 CVE 致谢，并给出公开登记页。
- XFeed 开源接口今日仍 403，APP喵本窗口无新文、过筛 0 条，资源雷达过筛后 0 条，本节无这三源可合并条目。

- X 原帖：https://x.com/Dinosn/status/2129464187109654584 、https://x.com/CodeColorist/status/2129573004208447640 、https://x.com/cyb3rops/status/2129619773340176793 、https://x.com/exploitlabHQ/status/2129554526307004913
- GitHub／项目：https://github.com/microsoft/FreeHand 、https://microsoft.github.io/FreeHand/ 、https://github.com/ChiChou/grapefruit 、https://gambit.security/blog-posts/ai-cyberattacks-autonomous-agents 、https://github.com/exploitlabHQ/cve-record/tree/main
- 本日无显著的新 C2／红队 GitHub 发布。

## APT / Malware 分析

### 1. Principal Financial Group 确认安全事件并曾关闭全部系统
美国保险与资产管理公司 Principal Financial Group（号称服务约 8300 万客户）周日向 BleepingComputer 确认：12-02 晚在技术环境中发现可疑活动后，主动将全部系统下线。此前网站只显示故障通知、未说明是安全事件。公司称已遏制可疑活动，调查「尚未发现对客户数据或客户账户的影响」，并正逐步恢复；部分客户仍可能遇到延迟。未说明攻击类型、入口，也未说明是否有数据被窃。LWiS 成员 Dinosn 今日转发了该报道。

- X 原帖：https://x.com/Dinosn/status/2129649563179028514
- 文章：https://www.bleepingcomputer.com/news/security/principal-financial-group-cyberattack-forces-systems-offline/

### 2. Monash IVF：网站漏洞加社会工程，患者生育与健康数据被拷走
澳大利亚生育医疗机构 Monash IVF 称在 12-01 至 12-02 发现入侵：攻击者利用网站漏洞并配合社会工程进入系统，访问并复制了部分患者的「健康与治疗信息」。对部分个人，可能涉及姓名、联系方式、出生日期、政府证件、Medicare 号以及银行账户等。影响人数尚未公布。报道日期为 12-06。LWiS 今日有转发。

- X 原帖：https://x.com/Dinosn/status/2129617578372841785
- 文章：https://www.bleepingcomputer.com/news/security/monash-ivf-data-breach-exposes-fertility-patient-data/

### 3. Woolworths 1400 万会员记录（12-04 已披露）今日仍在讨论，并出现未证实的数据包叫卖
Woolworths Group 于 12-04 公布：攻击者进入一个约 **1400 万** 澳大利亚会员／客户记录的数据库，涉及姓名、出生日期、地址、电子邮箱、电话和 Everyday Rewards 卡号；信用卡、银行账户和密码未受影响，新西兰客户未受影响。门店与线上购物仍开放，Rewards 网站与 App 曾被临时限制。该披露落在周五，周六晚报未单独成条，今日 X 仍在跟进，并出现威胁角色 KrimCo 声称出售约 1030 万条／93 GB 数据包的说法，**未经官方确认**，仅作观察。公司已向澳大利亚网络安全中心和隐私监管机构报备。

- X 原帖：https://x.com/BreachBeacon/status/2129684640122515565 、https://x.com/parriedmsp/status/2129662302819401758 、https://x.com/fredramon/status/2129638007313461248
- 厂商公告：https://woolworthsgroup.com.au/au/en/our-newsroom/media-releases/latest-news/2026/woolworths-group-cyber-incident.html
- 文章：https://www.bleepingcomputer.com/news/security/woolworths-discloses-data-breach-affecting-14-million-australians/ 、https://www.reuters.com/world/asia-pacific/woolworths-says-cyber-incident-exposed-database-14-million-member-records-2026-12-04/

### 4. GL.iNet GoodCloud：继续有人拆解 EMQX 授权与厂商反向 shell（来源：X ＋独立分析）
继昨日晚报后，LWiS 上 @N3mes1s 今日发了技术复核：公司把原因概括为「EMQX 消息授权配置错误」，其对照上游 emqx_topic.erl 与「前导斜杠」过滤；并再次确认 11-20 至 11-21 连向 **170.39.226.219** 的部分 root 反向 shell 是厂商自己的处置，而不是攻击者通道。防御建议不变：安装对应型号最新安全固件，不要只根据「云已修」认为设备已干净。只记阶段事实与可核验链接，不写利用步骤。

- X 原帖：https://x.com/N3mes1s/status/2129591705452134798 、https://x.com/N3mes1s/status/2129591708933362150 、https://x.com/Ern97a/status/2129676946388689249 、https://x.com/fuolpit/status/2129690920257741286
- 厂商公告：https://www.gl-inet.com/en-us/blogs/blog/goodcloud-security-incident-timeline-and-update-2026-12-04
- 文章／分析：https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/ 、https://breachidents.com/incidents/glinet-nov-2026-goodcloud-rce-vendor-reverse-shells
- 佐证：https://pwn.watch/i/glinet-goodcloud-routers-kvm-malware-nov-2026

### 5. 其他事件与未证实声称
- **LG Energy Solution**（韩国电池厂商）周日有报道称其确认遭到外部网络攻击，并预防性关停国内外 IT 系统。应以公司后续官方说明为准。
- 勒索组织 **Emperador** 声称入侵雀巢（Nestlé）并索要 8000 万美元，**雀巢尚未确认**，媒体亦标明未核实。
- **Redwire** 声称从纽约 Mount Sinai Health System 窃取约 240 万条研究／问卷记录（141 个项目），**医院尚未确认**。
- Mixpanel 周五披露的第三方组件入侵（见昨日晚报）今日仍有 LWiS 转发。
- FBI 于 12-05 发布关于 AI 辅助自动化入侵的提醒，今日仍有人引用。暗网还出现 Kotak、巴拿马卫生部、阿根廷 Misiones 卫生与警察等声称，均未证实，只观察不展开。

- X 原帖：https://x.com/Realxvox/status/2129690092155330764 、https://x.com/DarkWebInformer/status/2129686690407305257 、https://x.com/DarkWebInformer/status/2129705472609382888 、https://x.com/Dinosn/status/2129405270161826287
- 文章：https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/

## SecureFlow 信息流精选

X 上基本未讨论这些条目。community／blog 本窗口无新高信号；all 接口 48 小时新条目 8 条，按下述分组。

### BugBounty
- HackerOne／v0.dev（api.v0.dev）公开报告（$4100）：`POST /v1/hooks` 的 SSRF 防护可被 DNS rebinding 绕过，进而向云 IMDS（GCP／AWS）发请求。https://hackerone.com/reports/3757841
- 端到端加密：v1 元数据读取接受「该所有者名下任意文件 ID」的分享令牌，绕过 v2 的绑定与口令检查。https://hackerone.com/reports/4084889
- user_saml：WebDAV 入口会预置环境变量 SSO 会话，但未套用登录路径上的组用户过滤。https://hackerone.com/reports/4084896
- Nextcloud 35.0.0：CVE-2026-45281 日历接管仍可达——遗留 CalDAV／CardDAV 端点使用了没有 ACL 的 Sabre principal collection。https://hackerone.com/reports/4047639
- nextcloud/mail：头像端点可在关闭用户枚举时把任意地址解析到本地账户 id，属于 CVE-2026-61545 的不完整修复。https://hackerone.com/reports/4045198
- GatherPress：已注册的 REST post meta（`gatherpress_online_event_link`）会未认证暴露在线会议 URL。https://hackerone.com/reports/4032763
- HSTS 缓存保存路径上存在可重入写回调导致的堆使用后释放。https://hackerone.com/reports/4265852

### community
- InfoSec Write-ups：一篇关于伪造 JWT 把管理 API 变成 root SQL 控制台的漏洞赏金复盘（防御向记录存在与链接，不转载利用步骤）。https://infosecwriteups.com/how-a-forged-jwt-turned-an-admin-api-into-a-root-sql-console-19ea53e1f115?source=rss----7b722bfd1b8d--bug_bounty

### blog
本日无显著更新。

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **11** 条（其中 security **1**），另并入 Latent Space 新简报 **0** 条。今日 AI 圈一方面继续发布端侧与语音模型（MiniCPM5 MoE、MAI Transcribe 2.5、Strata 对 Qwen4 的本地加速），另一方面微软把证书信任政策推到后量子时间表上：这是本期唯一明确的安全向要闻。视频与纯 showcase 类（周报、SVG／时延视频、Claude 无人机演示）只计数，不展开。

### 安全
- **Microsoft Edge 与 Windows 将停止信任含 ECDSA P-256 CA 密钥的证书链**（来源：AI/TLDR；原始公告已核验）。Windows Trusted Root Program 计划于 **2027-02-23** 移除对 ECDSA P-256 根证书的信任；Edge（及 WebView2 应用）计划于 **2027-03-15** 对证书链中任何带 P-256 CA 密钥的站点显示整页警告。站点应在此之前向 CA／托管方更换不含 P-256 CA 的证书链，并考虑启用 X25519MLKEM768 混合密钥协商。这与上周 OpenAI／Anthropic 关于现有互联网密码学弱点的联合声明在时间线上相邻，但本身是证书生态迁移，不是「加密已被破解」。AI/TLDR 条目页今日返回 403／挑战页，以下以官方公告为准。https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/ 、https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md 、https://ai-tldr.dev/releases/microsoft-edge-windows-p256-ca-distrust/

### 模型
- OpenBMB MiniCPM5-15B-A2.5B：开源 MoE，每 token 约 2.5B，宣传可在 iPhone 上达到约 52 tok/s。https://ai-tldr.dev/releases/openbmb-minicpm5-15b-a2-5b/
- 微软 MAI Transcribe 2.5：语音转写，标价约每音频小时 0.10 美元，宣传覆盖 65 种语言。https://ai-tldr.dev/releases/microsoft-mai-transcribe-2-5/

### 工具与开源仓库
- Strata v0.2.28：本地引擎增加对 Qwen4-35B-A3B 的支持（NVIDIA／AMD／Mac），长提示词读取可快最多约 4 倍。https://ai-tldr.dev/releases/strata-v0-2-28/

### 论文与研究
- 腾讯 Hy4 与 HyProver：称解决 65 道公开数学题，并发布全部运行痕迹。https://ai-tldr.dev/releases/tencent-hy4-hym140-open-math/
- Hatchery：讨论 agent 记忆的「苦涩教训」——原始日志加搜索优于复杂记忆流水线。https://ai-tldr.dev/releases/hatchery-bitter-lesson-agent-memory/
- birep：整理了 8 种「LLM UI 气味」，用于识别 AI 生成界面的装饰习惯。https://ai-tldr.dev/releases/birep-llm-ui-smells/

### 行业动态
本日无显著的独立行业新闻条目。Latent Space 本窗口无新 AI News 简报（最新仍为 12-05 的预训练曲线一期，昨日已收录）。视频／showcase 3 条只计数。

## Agent 用例动态

本窗口 Agent Use Cases 新条目 **16** 条。今天收录的用法很「落地」：一边是客服、招聘、餐厅运营、订单邮件与批发比价等中小业务自动化，一边是用 Grok Bot／Claude Code／Cursor 做博客审计、把重复 CRM 更新存成隔夜 routine、以及用 lead-agent 带分子 bot 做多步任务。与安全较近的是评测环境 Faultline（工具会漂移或失败）以及医师在去标识数据上做质量分析——后者特别依赖数据已去标识这一前提。条目过多时下面按主题挑选代表性条目，安全相关放前。

### 安全与评测（相关）
- Faultline：在退款单和 ITSM 记录上评测会用工具的 agent，MCP 工具会漂移或失败，按最终数据库状态打分。https://agentusecases.ai/use-case/evaluate-tool-using-agents-on-refund-and-itsm-tickets-under-
- 一位医师把去掉 PHI 的人群健康表交给 Claude，寻找诊疗质量改进点。https://agentusecases.ai/use-case/analyze-de-identified-patient-data-to-find-care-gaps

### 业务运营与客服
- 一家机构在 SaaS 客户网站上用 AI agent 接待访客会话，替代增聘客服。https://agentusecases.ai/use-case/handle-website-customer-support-conversations-with-an-ai-age
- 评论者称通过 API 与 MCP，用 ChatGPT 或 Claude 把提示词变成客户社交日历里的草稿并安排发布。https://agentusecases.ai/use-case/draft-and-schedule-client-social-posts-through-a-chatbot-wit
- 品牌主用 ChatGPT 整理望远镜尺寸，再用 Claude 在 Shopify 站点做交互式「是否适合」检查器。https://agentusecases.ai/use-case/build-an-interactive-product-fit-checker-for-an-e-commerce-s
- 餐厅老板用 Claude Code 自建员工系统（进货、供应商、交班、排班加班与税务周报），替代购买多套应用。https://agentusecases.ai/use-case/build-a-restaurant-ops-platform-instead-of-buying-five-apps
- 零件供应商让 agent 每五分钟读取订单邮件并更新采购单。https://agentusecases.ai/use-case/parse-order-emails-and-update-purchase-orders-automatically
- 有人用 AI 从公司邮箱找供应商发票、做批发比价并检查 POS 库存错误。https://agentusecases.ai/use-case/find-vendor-invoices-and-ask-wholesalers-to-beat-pricing
- 招聘负责人用 AI 招聘工具代替猎头，约一周内形成候选人管道并自动安排面试。https://agentusecases.ai/use-case/source-and-schedule-candidates-with-an-ai-recruiting-tool

### 编程、日常助手与编排
- 一位没有编程背景的音乐老师在 Claude 帮助下做了浏览器端音乐工作室（鼓机、记谱与导出）。https://agentusecases.ai/use-case/build-a-free-browser-music-studio-for-composition-students
- 博主用 Grok Bot 检查全部文章的失效链接和松散文笔，再为 Cursor Agent 生成按文件修补的提示。https://agentusecases.ai/use-case/audit-a-whole-blog-for-stale-links-and-sloppy-writing
- 有人把一次 CRM 更新演示给 Grok Bot 并存成隔夜 routine，发送和删除仍设审批点。https://agentusecases.ai/use-case/save-a-repetitive-crm-update-as-an-overnight-routine
- 技术用户用 Grok Bot 做 lead-agent 与子 bot 编排数周，会审批动作和登录，但也遇到 bot 误报「已经做完」。https://agentusecases.ai/use-case/run-lead-agent-and-sub-bot-setups-for-multi-step-tasks
- 有人用 Claude Code 经单一 MCP 连接邮箱和日历，让它直接办事而不只写草稿。https://agentusecases.ai/use-case/handle-inbox-and-calendar-work-through-one-mcp
- 作者用 Perplexity Pro 与 FinChat 做股票研究，并让 agent 在科技 ETF 超 40% 时再平衡。https://agentusecases.ai/use-case/research-stocks-and-rebalance-portfolios-with-agents
- 开发者描述在 VPS 上无界面运行 Codex，再经 Hermes／手机遥控。https://agentusecases.ai/use-case/run-coding-agents-from-a-phone-via-a-vps-hoste

## 地址／IoC 汇总

以下为公开文章或厂商材料中出现的指标，原样抄录，供狩猎与封锁参考；不是利用指南。

- **GL.iNet 事件响应使用的反向 shell 目标**（公司已承认，11-20 至 11-21）：`170.39.226.219`。来源：厂商 12-04 更新与后续分析。https://www.gl-inet.com/en-us/blogs/blog/goodcloud-security-incident-timeline-and-update-2026-12-04
- **WP Rocket CVE-2026-125812 狩猎**：公开 AJAX 端点 `/wp-admin/admin-ajax.php`，action=`rocket_beacon`；关注从未真正加载对应页面的客户端、以及 `wp-content/`、uploads、cache、wp-rocket-config 下突然出现的 PHP 文件。Patchstack 在 11-27 文中列出自 11-25 起拦截量最高的 10 个源 IP（约占当时被拦尝试的一半，存在轮换代理，不能当作今日全部画像）：`103.235.74.71`（Ikubaru，印度尼西亚）、`157.245.122.230`（DigitalOcean）、`152.89.170.194`（C1V Hosting，意大利）、`180.232.236.101`（Eastern Telecom，菲律宾）、`103.235.74.72`（Ikubaru）、`201.79.120.217`（DigitalOcean）、`112.78.154.32`（Biznet，印度尼西亚）、`167.71.75.155`（DigitalOcean）、`43.163.8.253`（Aceville／腾讯云，新加坡）、`51.79.199.209`（OVH，新加坡）。今日厂商／CDN 观察称手法已转向伪造 Google Fonts URL，请同时按新日志特征狩猎，不要只封旧 IP。https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/
- **NebulaGraph metad**：默认 Thrift 端口 `9559` 应仅对集群内网开放。https://www.vulncheck.com/advisories/nebulagraph-through-3.8.0-missing-authentication-in-metad-user-management-rpcs

其余条目未见需单独抄录的新公开哈希或 C2 域名。

## LWiS 固定信源（每日交叉，不替代 X Latest）

# LWiS 固定信源（每日交叉，不替代 X Latest）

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

## 来源搜索 URL

- X Latest CVE／POC／exploit／0day（lang:en，-is:retweet）：约 3.5 分钟窗口，25 条，噪声大；CVE-2026 补搜 25 条（21:09–22:52 UTC）；relevancy 补搜覆盖约 12-05 23:03–12-06 19:25 UTC；另有时段切片与定向补搜（WP Rocket／Shibboleth／NebulaGraph／命名漏洞）。https://x.com/search?q=(CVE%20OR%20POC%20OR%20exploit%20OR%200day)%20lang%3Aen&src=typed_query&f=live
- X Latest 工具（url:github.com 与 C2／red team／nuclei 等）：4 条，12:32–21:28 UTC，第二页为空。https://x.com/search?q=url%3Agithub.com%20(C2%20OR%20%22red%20team%22%20OR%20nuclei)%20lang%3Aen&src=typed_query&f=live
- X Latest 威胁（malware analysis／threat report／threat actor／ransomware）：Latest 首屏约 50 分钟；relevancy 约 23 小时。https://x.com/search?q=(%22malware%20analysis%22%20OR%20%22threat%20report%22%20OR%20%22threat%20actor%22)%20lang%3Aen&src=typed_query&f=live
- LWiS List（只读 get_lists_posts，2 屏，窗内 122 条）：https://x.com/i/lists/1239330068461244424
- SecureFlow all 接口（200，本窗口新 8）：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 ｜页面 https://secureflow.scope-sentry.top/all
- SecureFlow community（源列表 200；6 个源合计 600 条，新 0；吾爱破解已跳过）：https://secureflow.scope-sentry.top/api/rss/category?category=community ｜页面 https://secureflow.scope-sentry.top/community
- SecureFlow blog（源列表 200；11 个源合计 368 条，7 天新 0；微信公众号已跳过）：https://secureflow.scope-sentry.top/api/rss/category?category=blog ｜页面 https://secureflow.scope-sentry.top/blog
- pwn.watch RSS／JSON（均为 200，50 条，本窗口新 3）：https://pwn.watch/feed.xml ｜https://pwn.watch/feed.json ｜https://pwn.watch/
- ExploitGrid exploits（200，48h 新 0）与 KEV 期限（200）：https://api.exploitgrid.net/api/exploits?page=1&limit=100 ｜https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land Just moved（?since=48h，200，1 页 59 条，本窗口新阶段变化 5）：https://www.nday.land/?since=48h
- XFeed data.json（筛 kind=opensource，**Cloudflare 403**，新开源 0）：https://xfeed.ai/data.json ｜页面 https://xfeed.ai/?kind=opensource
- 资源雷达 RSS（200，快照 50 条、跨度约 548.9 分钟，过筛高信号 0）：https://fuzhang.net/Radar/rss.xml ｜页面 https://fuzhang.net/Radar/
- Latent Space 新闻订阅源（200，本窗口新简报 0）：https://latent.space/feeds/news.xml ｜页面 https://latent.space/news/
- APP喵 RSS（200，本窗口高信号 0）：https://www.appmiu.com/feed ｜首页 https://www.appmiu.com/
- AI/TLDR 订阅源（200，本窗口 11 条，security 1）：https://ai-tldr.dev/feed.xml ｜https://ai-tldr.dev/
- Agent Use Cases RSS（200，本窗口 16 条）：https://agentusecases.ai/feed.xml ｜https://agentusecases.ai/
- CISA KEV JSON（200，1814 条，无今日新增）：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- 阮一峰周刊：本期为周日，第 422 期已在昨日周六收录，不加专节。https://www.ruanyifeng.com/blog/atom.xml

**验收**：采集、链接核验、成稿三项通过。落盘与本机拷贝见交付记录。
