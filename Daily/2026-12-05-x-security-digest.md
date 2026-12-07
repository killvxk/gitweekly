# X 安全情报晚报 · 2026-12-05（周六）

> 报告时间：2026-12-05 约 20:00（America/Santiago），即 2026-12-06 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-12-04 23:00 UTC 到 12-05 约 23:02 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day，lang:en）25 条只覆盖 12-05 22:58:56～23:01:26 UTC（约 3 分钟，关键词噪声刷屏）。因此加了 CVE-2026 Latest／第二页、四个时段切片（overnight／morning／midday／evening 各取顶部 25 条，非全量翻页）、含 KEV／「in the wild」／RCE／patch 等条件的 relevancy 补搜，以及 Zimbra／HPE／GL.iNet 等定向补搜。公开备援仍为 KEV／厂商 PRIMARY。
> - 工具组 Latest 仅 **3** 条，覆盖 12-05 08:11～22:34 UTC；仍有 next_token。本窗口几乎没有新的 C2／红队工具 GitHub 发布帖。
> - 威胁组 Latest 23 条，主要落在 12-05 19:37～22:54 UTC（约 3 小时）；relevancy 一页 25 条覆盖 12-04 23:04～12-05 22:48 UTC（约 24 小时）。
> - LWiS List 使用只读 get_lists_posts（该接口不支持 -is:retweet）连续 3 屏，去重后 285 条，窗内 **152** 条，约 12-04 23:11～12-05 22:51 UTC（约 24 小时）；窗内转发约 63 条。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条（接口全集最新 2026-12-06 03:23、最旧 2026-11-24 14:00，北京时间），本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **15**。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **1**（community 源接口无 id，记 sfl:链接；all 里另出现的先知／Seebug 旧文已在昨日晚报展开，本期按原文链接去重不重复成条）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 368 条，7 天窗口新条目 **0**。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），lastBuildDate 写为 Sun, 06 Dec 2026 12:00:00 GMT（相对采集时刻 12-05 22:58 UTC 偏快，按订阅源原文记录），本窗口新条目 **10**；其中多数是对 2026 年 7–11 月已披露或已进 KEV 条目的补录，下文单独标明，不把它们写成「今日新 0day」。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **38**（均为 2013–2019 年老 CVE 的自动收录 PoC，含 13 条标 CRITICAL），只计数不展开。ExploitGrid KEV 期限与官方目录交叉后，**CISA 官方 KEV 目录现为 1814 条**（dateReleased 2026-12-04T18:49:17.5459Z），较昨日无新增；dateAdded≥2026-12-04 仍为昨日 3 条（Azure APIM、PingIDM 两条），期限以 CISA 为准。nday.land「Just moved」（?since=48h，默认最低阶段 patch）已拉 2 页，去重后 108 条，本窗口新阶段变化 **51** 条（另有 3 条窗口外置顶只计数不展开）；51 条里绝大多数是补丁阶段变化，置顶 KEV 为昨日已报的 Azure／Ping，以及 dateAdded 为 2025-12-05 的旧条目 CVE-2025-55182，不当作今日新入 KEV。XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer: https://xfeed.ai/?kind=opensource 后仍为 **Cloudflare 403**，本窗口新开源条数记 **0**，未用首页未过滤推荐流充数。资源雷达 RSS 首次用 urllib 遇 SSL 意外中断，换浏览器 UA 的 HTTP 客户端后 **200**：快照 **50** 条，时间跨度约 **225.4 分钟**（2026-12-05 19:12:37～22:58:04 UTC），不能视为已覆盖 24 小时；脚本初筛 1 条实为影视资源，人工复核后 **过筛高信号 0 条**。Latent Space 新闻订阅源 200：本窗口新简报 **1** 条。APP喵 RSS（https://www.appmiu.com/feed）换 UA 并带 Referer: https://www.appmiu.com/ 后仍为 **Cloudflare 522**（源站超时），本窗口高信号记 **0**（计数 0 不算验收失败），未用首页「每日更新」里的常驻旧文充数，也未调用 /wp-json。AI/TLDR 订阅源 200：本窗口新条目 **14**，其中 security 类 **2**（部分 releases 页换 UA 后仍 403／挑战页，已改用官方原文链接核验）。Agent Use Cases RSS 200：本窗口新条目 **7**。今日为周六周末版：阮一峰周刊订阅源 200，**第 422 期**（2026-12-05T13:46:07Z 更新，此前不在 seen_ids）已收录；周刊正文页 HTML 从 box 访问返回 **403**，改从 Atom 全文提取项目与文章，不编造条目。

## 今日摘要

- **CISA 昨日新列入 KEV 的 3 条漏洞，联邦修补期限均为 2026-12-07（周一，仅剩约 2 天），且均要求 Forensic Triage**：**Microsoft Azure API Management Classic 不正确授权 CVE-2026-139934**，以及 **Ping Identity PingIDM CVE-2026-80325／CVE-2026-80326**。官方目录本日仍为 **1814** 条，无新条目。X 与 LWiS 仍在跟进这三条。
- **GL.iNet 于 12-04 更新 GoodCloud 事件时间线**：公司承认 11-20 至 11-21 期间，部分用户在路由器日志里看到的、连向 **170.39.226.219** 的 root 反向 shell，是其自己在调查与处置 11 月云管平台入侵时发起的，而非此前外界以为的攻击者通道。研究人员称这些连接未加密，并质疑授权与额外风险。11 月的攻击本身已用于向客户路由器和远程 KVM 推送恶意软件；云侧漏洞已于 11-20 修复（GoodCloud 3.19.14），但**已感染设备不会因此自动清除**，仍须升级安全固件并排查。BleepingComputer 今日（12-05）跟进，X 讨论集中在这一承认。
- **Rapid7 披露 Zimbra 一批共 9 个缺陷，其中 5 个尚无公开修复**。重点是 **CVE-2026-137843**（不正确授权，CVSS 8.1）：攻击者若短暂控制邮箱会话，仍可通过旧的 GrantPermissionRequest 授予 loginAs，从而在密码重置后继续读信。10.1.20 对 GrantRightsRequest 的修复不覆盖该遗留入口，**直到 10.1.22 仍无确认补丁**。应审计并撤销异常 loginAs 委托。The Hacker News 等今日跟进。**尚未进入 CISA KEV**，目前报道称未见在野利用。
- **HPE Networking Central On-Premises（COP）发布公告 HPESBNW05189**（12-01／12-02）：共修多个问题，其中 **CVE-2026-137285／CVE-2026-137286 为 CVSS 10.0 硬编码凭据**，未认证攻击者可经 SSH 取得管理控制。受影响至 **2.5.8.12**，修复版本 **2.5.8.13**。**尚未进入 KEV**。X 今日仍在提醒尽快升级或将控制台移出办公网。
- 在野利用的既有事件今日仍有报道：**JetBrains TeamCity On-Premises CVE-2026-136858**、**Veeam Service Provider Console CVE-2026-58073／CVE-2026-58072**、**Acronis Backup CVE-2026-87887**（已在 KEV，期限 12-17）、**OpenEMR 11 月那批缺陷**。TeamCity、Veeam、OpenEMR **尚未进入 KEV**；Acronis 已在 12-03 入目录。
- 其他漏洞信号：Microsoft 于 12-03 公布 **Azure Center for SAP Solutions CVE-2026-133300（CVSS 10.0，不正确授权 RCE）**，已在平台侧缓解，**客户无需操作**；WordPress 插件 WP Duplicate **CVE-2026-123751** 被指未认证任意文件上传可导致 RCE，记录中未见修复版本，建议停用直至有补丁。pwn.watch 今日补录了一批 7–11 月的高危旧闻（含已在 KEV 且期限已过的 Cisco Secure Email Gateway CVE-2026-76461、OpenSSH／Alpine「SSHole」CVE-2026-123158、UnrealIRCd CVE-2026-114713、SAP NetWeaver EP CVE-2025-42884 等），只作状态核对，不当作本日新披露。
- 威胁侧：Mixpanel 周五披露新的安全事件，称攻击者利用其 Web 应用所用第三方开源组件漏洞进入系统，已修、强制下线会话并轮换凭据；DoorDash 通报 11 月发现的数据泄露，称攻击者使用自动化 AI 工具利用漏洞，主要暴露联系方式，密码与支付卡未受影响；Huntress／BleepingComputer 报道设备代码钓鱼活动已在 **305** 个 Entra 租户注册 rogue Windows 设备。另有暗网声称泄露哥伦比亚约 2400 万公民记录等，未经官方确认，仅作观察。
- AI 侧：**Anthropic 与 OpenAI 于 12-05 发表联合声明**，称双方在测试未发布模型时，各自发现了现行互联网密码学底层数学中的既有弱点，已向美国政府报告，并与 12-02 NSA 相关加速迁移提醒相互印证。声明称**不构成对公众的即时威胁、不影响 NIST 后量子标准**，但两家将自身后量子迁移提前到 **2027 年上半年**，并限制相关方法外流。这是本期 AI/TLDR 的主要 security 条目。另一条是 IEEE Spectrum 称 Claude 仍会被旧 jailbreak 打中。Latent Space 新简报关注 Anthropic 也公布了预训练曲线。

## CVE / POC / 漏洞

### 1. 昨日新入 KEV 的 Azure APIM 与 PingIDM，修补期限只到 12-07
CISA 于 2026-12-04 将 3 条漏洞列入 KEV，联邦 BOD 期限 **2026-12-07**，Forensic Triage: Yes，已知勒索利用均为 Unknown。官方目录本日仍是 1814 条，无新增。CVE-2026-139934 为 Azure API Management Classic 不正确授权，未认证请求可对 Classic 实例做管理操作（含密钥管理）；微软称平台已于 **2026-11-19** 修复，但已暴露凭据不会自动失效，须按指引轮换并排查。CVE-2026-80325／CVE-2026-80326 分别涉及 PingIDM 策略对象校验导致的脚本执行，以及通过托管对象复制绕过字段级权限；修复版本 8.1.2／8.0.3／7.5.4。X 今日仍有多条提醒「期限是周一」。

- X 原帖：https://x.com/vysecurity/status/2129338580665537000 、https://x.com/everycve/status/2129349834003906833 、https://x.com/MurrayReport1/status/2129331888238006583
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934 、https://support.pingidentity.com/s/article/PingIDM-SECADV202607
- 官方目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- 文章／佐证：https://www.nday.land/vuln/CVE-2026-139934 、https://www.nday.land/vuln/CVE-2026-80325 、https://exploitgrid.net/vulnerabilities/CVE-2026-139934

### 2. Zimbra CVE-2026-137843：委托绕过在 10.1.22 仍无确认补丁，密码重置后仍可能读信
Rapid7（Jonah Burgess）披露 Zimbra Collaboration Suite 一批共 9 个缺陷，其中 5 个尚无公开修复。CVE-2026-137843 是对先前 CVE-2026-50054 修复的不完整补丁：10.1.20 已在账户命名空间的 GrantRightsRequest 拦截 loginAs，但邮件命名空间的遗留 GrantPermissionRequest 仍可写入账户 ACL。攻击者需要先处于邮箱主人的已认证会话中；一旦写入委托，改密码或吊销会话并不能撤销该授权。受影响 10.1.0 至 **10.1.22**，记录写「No confirmed fix」。管理建议：审计账户 ACL 中的 loginAs 并撤销异常项。报道称目前未见在野利用，**未入 KEV**。只记事实与公告／分析链接，不链 PoC 仓库。

- X 原帖：https://x.com/Ern97a/status/2129288304256303587 、https://x.com/threatroundup/status/2129350414088708534 、https://x.com/Knowgrasp/status/2129123962651103530
- 厂商／分析：https://www.rapid7.com/db/vulnerabilities/cve-2026-137843/ 、https://www.rapid7.com/blog/post/ve-calendar-forgery-and-stored-xss-in-zimbra-part-2/
- 文章：https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html
- 佐证：https://nvd.nist.gov/vuln/detail/CVE-2026-137843

### 3. HPE Central On-Premises 硬编码凭据 CVE-2026-137285／137286（CVSS 10.0），升级到 2.5.8.13
HPE Networking 安全公告 HPESBNW05189（发布 2026-12-01，更新 12-02）一次性修复 COP 上多个问题。X 今日强调其中两条 CVSS 10.0 硬编码凭据：未认证远程攻击者可经 SSH 获得管理控制。受影响 **2.5.8.12 及更早**，修复 **2.5.8.13**。公告建议用 copadmin 经 CLI 升级。**尚未进入 KEV**。

- X 原帖：https://x.com/vpn_replacement/status/2129237558454341879 、https://x.com/Teeeda_worker/status/2129350222254109012
- 厂商公告：https://support.hpe.com/hpesc/public/docDisplay?docId=hpesbnw05189en_us&docLocale=en_US
- 文章：https://www.securityweek.com/hpe-patches-critical-flaws-in-central-on-premises-platform/
- 佐证：https://nvd.nist.gov/vuln/detail/CVE-2026-137285

### 4. TeamCity、Veeam、Acronis、OpenEMR：在野利用状态今日仍被跟进
JetBrains TeamCity On-Premises CVE-2026-136858（CVSS 9.1）在披露约一日后被观察到在野利用，今日 X 仍有报道。修复版本 2026.1.7／2026.2.3／2026.3，另有免重启补丁插件覆盖 2021.2+。**尚未进入 KEV**。补丁前应限制 /app/agents 仅对可信 IP 开放。

Veeam Service Provider Console CVE-2026-58073／CVE-2026-58072 继续被引述为已在野（加拿大网络中心 AV26-777）。受影响至 9.2.1.x，修复 **9.3.0.35057**。补丁不会撤销已被冒充拿走的 agent 凭据。**尚未进入 KEV**。

Acronis Backup cPanel/WHM 插件与 Plesk 扩展 CVE-2026-87887 已在 12-03 进入 KEV，期限 **12-17**。修复仍为 cPanel & WHM 插件 **1.9.3.1031** 与 Plesk 扩展 **1.8.12.659**。

OpenEMR 11 月披露的一批缺陷（含 Fee Sheet SQL 注入等）被 VulnCheck 观测到迅速遭利用，今日仍有媒体／X 综述。建议升级到厂商给出的修复版本（此前报道为 **8.5.0**）。**尚未进入 KEV**。

- X 原帖：https://x.com/TechThought_org/status/2129252023044374949 、https://x.com/SamAiPr/status/2129107944327262267 、https://x.com/vulnfox_ai/status/2129183370995523840 、https://x.com/TheHour2359/status/2129183755722199263
- 厂商公告：https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/ 、https://www.cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777 、https://security-advisory.acronis.com/advisories/SEC-12645
- 文章：https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/ 、https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/ 、https://www.bleepingcomputer.com/news/security/openemr-healthcare-software-bugs-exploited-for-credential-theft/ 、https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html
- 佐证：https://pwn.watch/i/jetbrains-teamcity-agent-registration-auth-bypass-cve-2026-136858 、https://pwn.watch/i/veeam-service-provider-console-cve-2026-58072-58073 、https://pwn.watch/i/acronis-backup-cpanel-plesk-authz-cve-2026-87887 、https://pwn.watch/i/openemr-exploited-cves-nov-2026

### 5. Azure Center for SAP Solutions CVE-2026-133300（CVSS 10.0）：平台已缓解，客户无需操作
微软于 **2026-12-03** 公布该不正确授权远程代码执行漏洞（CWE-863），基础分 10.0。安全更新指南写明已在服务侧缓解，客户无需操作。公开资料称截至 12-03 未见已知在野利用。X 今日仍有 CVSS 10 的提醒帖，容易与「未修复、须紧急打补丁」混淆，故单独澄清。

- X 原帖：https://x.com/everycve/status/2129333509537833209
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133300
- 佐证：https://www.cve.org/CVERecord?id=CVE-2026-133300

### 6. 其他本窗口高信号：WP Duplicate 未认证 RCE、Joinly MCP RCE、Istio 补丁批次
WP Duplicate ≤1.1.11，CVE-2026-123751：报道称未认证攻击者可上传任意文件并导致 RCE，记录中未给出修复版本，建议停用该插件直至有官方修复。

Joinly MCP server（0.3.2 至 0.5.4 之前）CVE-2026-142487（CVSS 9.3）：joinly-settings 头不安全反射，未认证调用可导致 RCE，修复版本 **0.5.4**。与 AI agent／MCP 供应链相关。

nday.land 在 12-04 23:02 前后集中出现 Istio 一批补丁阶段变化（含 Ambient 模式 mTLS 绕过、AuthorizationPolicy 未强制、istiod 崩溃等，如 CVE-2026-145364、CVE-2026-145240、CVE-2026-145239 等）。列表噪声大，此处只提示：若运行 Istio，应按厂商安全公告核对自己的版本，不展开利用细节。

- X 原帖：https://x.com/Preshipit/status/2129349989176668290 、https://x.com/pbssubhash/status/2129093378021462356
- 佐证：https://www.nday.land/?since=48h 、https://www.nday.land/vuln/CVE-2026-123751 、https://www.nday.land/vuln/CVE-2026-142487

### 7. 来源：pwn.watch（多为补录，不是今日新 0day）
订阅源本窗口 10 条新条目中，除与今日 X 热议重合的 GL.iNet GoodCloud（见 APT 节）外，其余多为对更早事件的汇总，原始披露／KEV 日期如下，供尚未打补丁的环境核对：

- Cisco Secure Email Gateway CVE-2026-76461：预认证邮件解析 SQL 注入可到 root（CVSS 9.8）。Cisco 于 2026-09-14 公告，称 9 月作为 0day 被利用；CISA 同日列入 KEV（期限已过，2026-09-17）。公告最后更新 2026-11-03。
- OpenSSH／Alpine「SSHole」CVE-2026-123158：无 PAM 的 sshd 在 musl crypt() 错误返回与空密码字段比较时，可对仅密钥账户做口令绕过。Alpine 公告 2026-11-05；CISA 于 2026-11-09 以 OpenBSD OpenSSH 之名列入 KEV（期限 11-12，已过）。须更新 OpenSSH 并重启 sshd，或至少关闭 PasswordAuthentication。
- UnrealIRCd CVE-2026-114713：6.2.7.1（2026-11-07）修复；CISA 11-13 列入 KEV（期限 11-16，已过）。SecurityWeek 曾报道遭利用。
- SAP NetWeaver Enterprise Portal CVE-2025-42884：JNDI 注入，SAP 2025-11-11 修复；CISA 于 2026-11-20 列入 KEV（期限 11-23，已过）。
- 其余如 Ghostscript CVE-2026-125396（修复 10.08.0，9 月）、Mongoose CVE-2026-125120（8 月修复，11 月公告）、SPIP 两枚预认证 RCE（8 月修复 4.4.20／4.4.21）、Versa VOS ZTP 可预测会话（7–8 月更新）、AMD SEV-SNP Mior／Skyfall（8 月公告，CVSS 相对较低）均为历史补丁核对，不展开。

- 文章／条目页：https://pwn.watch/i/cisco-secure-email-gateway-cve-2026-76461 、https://pwn.watch/i/alpine-openssh-musl-crypt-password-auth-bypass-nov-2026 、https://pwn.watch/i/unrealircd-6-2-7-1-labeled-response-ircop-command-cve-2026-114713 、https://pwn.watch/i/sap-netweaver-enterprise-portal-jndi-injection-cve-2025-42884 、https://pwn.watch/i/glinet-goodcloud-routers-kvm-malware-nov-2026
- 厂商公告：https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-inj-2bLVGmhX 、https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/ 、https://www.openssh.org/txt/release-10.6p2 、https://forums.unrealircd.org/viewtopic.php?t=9487
- 官方目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

## 工具与 GitHub 发布

本窗口 X 工具组几乎没有新的 C2／红队框架发布。可见的高信号偏「研究方法与供应链」：

- LWiS 成员 ZephrFish 更新了用流水线／LLM 寻找 0day 的系列文章；Dinosn 分享「Step Inside The 0day Machine - Hunting CVEs with LLMs」。只记录文章存在，不转载利用步骤。
- stvemillertime 介绍 staticbench：以 YARA 为输入输出、结合 FLOSS／CAPA 做静态恶意软件分析的工作流概念验证。
- Joinly MCP 的 RCE 修复见 CVE 节。
- LWiS 上 Dinosn 提及 G.Skill 官方下载页出现带恶意软件的 Windows 安装包链接，建议从官方渠道核对该报道后再下载主板／内存工具。本期未独立打开厂商页逐条验证文件哈希。
- XFeed 开源接口今日 403，APP喵 RSS 今日 522，资源雷达过筛后 0 条，本节无这三源可合并条目。

- X 原帖：https://x.com/ZephrFish/status/2129177226763796636 、https://x.com/Dinosn/status/2129194314484085187 、https://x.com/stvemillertime/status/2129274281737744873 、https://x.com/Dinosn/status/2129047760745771233
- 本日无显著的新 C2／红队 GitHub 发布。

## APT / Malware 分析

### 1. GL.iNet 承认：部分 root 反向 shell 是其事件响应所为（来源：X ＋厂商 12-04 更新 ＋ pwn.watch）
11 月，攻击者滥用 GoodCloud（EMQX MQTT 部署上的消息授权配置问题）向其他客户的路由器和远程 KVM 下发管理指令：路由器上可打到即便关闭 AstroWarp 也会以 root 执行云端输入的处理逻辑，KVM 则经 RTTY。GL.iNet 称 11-20 已在云侧修复（GoodCloud 3.19.14）并阻断该攻击路径，但不能清除既有感染。RemoteToHome 曾在 183 台路由器中观察到 152 台有可疑活动，其中包括 24 台 root 反向 shell、47 台较旧的持久后门、81 台有远程命令执行痕迹。

12-04 时间线更新与 12-05 的 BleepingComputer／X 讨论焦点是：连向 170.39.226.219、出现在 11-20 至 11-21 日志中的部分反向 shell，公司承认是自己的调查与清理操作。报道称研究人员指出这些连接未加密，并质疑客户是否授权、以及是否引入额外风险。防御建议仍是：安装对应型号的最新安全固件；KVM 侧此前指引包括 RM10／RM1 等 1.10.3+、RMQ1 1.8.7+；不要只根据「云已修」认为设备已干净。早期检测指示之一是进程 crond -i /tmp/.log，论坛用户提醒这可能无法覆盖全部感染形态。

- X 原帖：https://x.com/Dinosn/status/2129239253536448803 、https://x.com/pillitterip/status/2129346281365532914 、https://x.com/itsjustmarky/status/2129341809235292332 、https://x.com/breachbytes/status/2129313468192833604
- 厂商公告：https://www.gl-inet.com/en-us/blogs/blog/goodcloud-security-incident-timeline-and-update-2026-12-04 、https://www.gl-inet.com/blogs/blog/glinet-security-notice-2026-11-20
- 文章：https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/ 、https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/
- 佐证：https://pwn.watch/i/glinet-goodcloud-routers-kvm-malware-nov-2026

### 2. Mixpanel 新的安全事件（第三方开源组件漏洞）
Mixpanel 于周五发布安全更新：本周早些时候攻击者利用其 Web 应用所用第三方开源软件漏洞进入系统，影响一部分客户。公司称已修补、阻断访问、将所有用户签出、轮换内部凭据，禁用项目 API secret 作为导出／查询 API 的认证方式（改为仅服务账号），并撤销经 OAuth 连接的第三方应用。未披露具体漏洞编号、影响客户数或是否窃取数据。受影响客户已直接通知。这是在 2025-11 钓鱼导致的事件之后又一次公开事故。

- 文章：https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/

### 3. DoorDash：称遭自动化 AI 工具利用漏洞，泄露用户联系方式
DoorDash 通知用户，11 月发现未授权活动。调查称攻击者在 2026-10-22 至 11-25 探测系统，并使用自动化 AI 工具利用一个漏洞进入。主要暴露姓名、邮箱、电话、配送地址等联系信息；密码、完整银行账户与支付卡未暴露。部分 Dasher 可能还涉及单量、首次配送日期和部分推荐奖金。公司称已切断访问并修补，已通知用户与执法部门。BleepingComputer 发稿为 12-03，本窗口仍作为威胁侧要闻交叉。

- 文章：https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/

### 4. 设备代码钓鱼：Huntress 称 305 个 Entra 租户出现 rogue 设备
BleepingComputer（12-03）转述 Huntress：11 月一起持续的设备代码（device code）钓鱼活动，在 305 个组织、326 个 Entra ID 身份下注册了 400 余台 rogue Windows 设备，从而在密码重置后仍可能保持访问，目标似为 OneDrive／SharePoint／Exchange 等数据。防御重点是审查异常设备注册与设备代码授权流，而不仅是重置密码。

- 文章：https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/

### 5. 其他观察
DailyDarkWeb 等账号称有威胁方宣称掌握约 2400 万哥伦比亚公民记录、以及法国 La Boîte à Pizza 约 2.17 万条客户数据等。均为声称、未见官方确认，不升级为已验证泄露。N-able N-central「4EverAble2Shell」（CVE-2026-90436，CISA 已于 11-18 列入 KEV，期限已过）今日仍有「遭利用以获取 root」的转载，属旧漏洞的持续报道。

- X 原帖：https://x.com/DailyDarkWeb/status/2129348737893797967 、https://x.com/moton/status/2129335446287368701

## SecureFlow 信息流精选

X 上未作为主条展开的高信号条目如下。先知社区《Claude Code Auto Mode 远程代码执行攻击链》与 Seebug《面向互联网规模的 MCP 工具自动化安全分析》已在昨日晚报写出，本期 all 接口虽给出新的 sf:id，按原文链接去重，不再重复成条。

### community
- InfoSec Write-ups（2026-12-05 11:46）：《How a forged JWT turned an admin API into a root SQL console.》伪造 JWT 将管理 API 变成 root SQL 控制台的案例复盘。原文：https://infosecwriteups.com/how-a-forged-jwt-turned-an-admin-api-into-a-root-sql-console-19ea53e1f115 （换浏览器 UA 并带 Referer 后仍 403，链接保留并注明）

### BugBounty（HackerOne 公开报告，按影响面挑选）
- Nextcloud 35.0.0：CVE-2026-45281 日历接管仍可经遗留 CalDAV／CardDAV、缺少 ACL 的 principal 到达（称修复不完整）。https://hackerone.com/reports/4047639
- nextcloud/mail：头像接口在关闭用户枚举时仍可将任意地址解析到本地账户 id（称对 CVE-2026-61545 修复不完整）。https://hackerone.com/reports/4045198
- end_to_end_encryption：v1 元数据读取接受属于该所有者的任意文件 ID 的分享令牌，绕过 v2 的分享绑定与密码检查。https://hackerone.com/reports/4084889
- 其余如 GatherPress 会议 URL 未认证暴露、HSTS 缓存 UAF、Theme Access 密码可读员工 PII、无令牌 GET 释放私信等，见 SecureFlow all 列表，不全部展开。

### blog
本日无显著更新（7 天窗口新条目 0）。

## AI/TLDR 动态

今日 AI 圈的主线是安全与治理，而不是新模型发布：Anthropic 与 OpenAI 同时公开「未发布模型各自发现现行密码学数学弱点」，并与美国政府 12-02 前后的加速迁移提醒对齐；两边都强调不是对公众的即时攻击窗口，但把自身后量子迁移提前到 2027 年上半年，并限制方法细节。次要话题包括 ChatGPT 插件编辑器与 Composer 预测、OpenAI 称在数学（光滑 4 维庞加莱猜想相关）上的进展，以及「用 AI 买 X 上的注意力」等行业讨论。Latent Space 新简报则写 Anthropic 加入 OpenAI、Microsoft AI 行列，公布自己的预训练曲线。本窗口 AI/TLDR 新条目 **14** 条（security 2），另并入 Latent Space 简报 **1** 条，合计按 15 条计。

### 安全
- **Anthropic 与 OpenAI 联合声明：AI 发现互联网密码学既有弱点**（安全）。发现来自未发布模型、相互独立；已向美国政府报告；不影响 NIST PQC 标准；自身 PQC 迁移提前到 2027 年上半年；不公布方法与精确时间线。来源：AI/TLDR ＋官方声明 ＋ BleepingComputer。
  - https://www.anthropic.com/news/joint-statement-cryptography
  - https://openai.com/index/joint-statement-recent-advances-cryptography/
  - https://ai-tldr.dev/releases/anthropic-openai-joint-statement-cryptography/
  - https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/
- **IEEE Spectrum：研究者称 Claude 仍会被旧 jailbreak 打中，且 Anthropic 未回复**（安全）。AI/TLDR releases 页今日 403，仅保留聚合条目，待原文可核验后再补充细节。
  - https://ai-tldr.dev/releases/ieee-spectrum-claude-old-jailbreaks/
- Anthropic 为 Claude Inference hooks 增加文件检查，安全服务器可拦截上传（工具／安全交叉）。
  - https://ai-tldr.dev/releases/anthropic-claude-inference-hooks-file-checks/

### 模型与研究
- OpenAI 称在光滑 4 维庞加莱猜想相关问题上取得进展：https://ai-tldr.dev/releases/openai-math-exotic-four-spheres/
- Andy Wang 讨论「AI 是否重新发现了针对 256 位椭圆曲线的 NSA 攻击」——与联合声明同日出现，文中观点需对照官方声明，不把传闻当已证实的算法名称：https://ai-tldr.dev/releases/andy-wang-ai-rediscover-nsa-ecc-attack/
- Wes Roth 视频（低信号，只计数）涉及 OpenAI 否认 P=BQP 传闻。

### 工具与开源
- ChatGPT 可直接在编辑器里重命名插件、改 skills：https://ai-tldr.dev/releases/openai-chatgpt-edit-plugins-directly/
- Codex／ChatGPT Work 的 Composer 会预估下一条消息：https://ai-tldr.dev/releases/openai-chatgpt-composer-predictions/

### 行业与文章
- 「你的注意力值 10 万美元」：AI 发布如何在 X 上买病毒式传播：https://ai-tldr.dev/releases/tornikeo-your-attention-costs-100k/
- James Stryker 离开大厂五个月用 agent 做事：https://ai-tldr.dev/releases/drawsolve-quit-big-tech-build-with-ai/
- Noema：生成式 AI 之后的「知识债务」：https://ai-tldr.dev/releases/noema-intellectual-debt-after-generative-ai/
- Andon Labs 的 Million-Bench（让 AI 经营真实生意）：https://ai-tldr.dev/releases/andonlabs-make-me-a-million-bench/

### 来源：Latent Space
- [AINews] Anthropic joins OpenAI and MAI to shows its Pretraining Curve.（2026-12-05 02:53 GMT）https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/

video／纯 showcase 类未全部展开。

## Agent 用例动态

今日 7 条新用例，主题很分散，但能看出一条共同线索：人们把 agent 接到 MCP、本机或浏览器里，直接做项目、财务和迁移，而不只是聊天。安全上值得注意的是「把 Matrix 密钥交给 AI 做频道迁移」这类高权限用法，以及用浏览器里的 Claude 经「零知识 MCP 桥」改本地代码——权限边界比提示词更关键。小额诉讼、绿卡表格、比价则属于生活／行政自动化，其中诉讼那条作者也标明未经核实。本窗口新条目 **7**。

### 安全／权限相关（前置）
- 有人把 AI 接到自己的 Matrix 密钥，把团队频道迁到 Zulip 并按主题归类。https://agentusecases.ai/use-case/migrate-team-chat-channels-from-matrix-to-zulip
- 开发者做了一个零知识 MCP 桥，让浏览器里的 Claude.ai 安全编辑本地代码库，避免来回复制。Done with Claude。https://agentusecases.ai/use-case/let-claude-ai-edit-a-local-codebase-via-mcp-bridge

### 编程与项目
- 用带 MCP 连接器的 Hermes Agent 在专用机器上做项目（含 Blender 里的裁缝代理权重绘制等），并用截图核对结果。https://agentusecases.ai/use-case/run-project-work-through-hermes-agent-with-mcp-connectors

### 财务、行政与生活
- 企业主经 MCP 让 Claude 处理财务与续费（支出有上限的卡），并意外觉得簿记有用。https://agentusecases.ai/use-case/run-business-finances-and-renewals-through-claude-via-mcp
- 有人让 Meta Muse 代理提交小额诉讼，称棕榈滩县书记员两天后发出传票；条目本身标明未经核实。https://agentusecases.ai/use-case/file-a-small-claims-lawsuit-with-an-ai-agent
- 比较 Gemini 2.5 Pro、ChatGPT Agent 与 Perplexity Comet 的比价能力，称 Comet 找到了实时价和开箱价。https://agentusecases.ai/use-case/find-best-real-time-and-open-box-prices-while-shopping
- 评论称有 AI 服务可填写结婚绿卡表格并指导准备材料，费用低于律师。https://agentusecases.ai/use-case/prepare-green-card-forms-with-an-ai-service-instead-of-a-law

## 周末：阮一峰周刊精选

本期为 **《科技爱好者周刊》（第 422 期）：Anthropic 员工如何看待 AI**，Atom 更新于 2026-12-05T13:46:07Z。专题摘录 Anthropic 员工 Tao Lin 的长访谈：他从事安全护栏，对 2027 年底前后出现全面超越人类的 AI、大规模失业与需要公共监管等持非常强烈的个人观点；文中已说明是其个人看法。同刊还写了 Let's Encrypt 在条款中明确将执行美国制裁，以及「AI 马尔萨斯主义」（智能供给可能超过人类消费）的讨论。正文页 HTML 从 box 访问为 403，以下条目摘自官方 Atom 全文。周刊链接：https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html

### GitHub 项目（安全／系统相关前置）
- Entropy：命令行扫描代码库中熵值高的行，通常用于发现写入的密码。https://github.com/EwenQuim/entropy
- RustNet：跨平台终端工具，实时看哪些进程在联网。https://github.com/domcyrus/rustnet
- 一点守护：OpenWrt 插件，管理孩子上网时段（到点限速不断网）。https://github.com/xautlx/doti-kids-router
- Argus：用 Rust 写的 Windows 任务管理器，追求轻量和单窗口。https://github.com/Ray-lea/Argus
- 裘钟 / Rime Desktop：跨平台 Rime 输入法可视化配置工具。https://github.com/oodzchen/rime-desktop
- 会译 HuiYi：Windows／Android 本地 AI 会议助手（识别、分人、翻译）。https://github.com/LingyiChen-AI/huiyi
- 蒙太奇字幕翻译器：开源字幕翻译，前端 GitHub Pages、后端 Cloudflare Workers。https://github.com/MontageSubs/subtitle-translator
- ew-color-picker：Web 用插件式颜色选择器。https://github.com/eveningwater/ew-color-picker
- CablePeek：Mac 上在 USB-C 端口旁显示设备速率或充电功率。https://github.com/diegobruegger-prog/cablepeek
- 从零训练你的 GPT（中文版）：How to Train Your GPT 的中文翻译。https://github.com/l0K1ngg/how-to-train-your-gpt-zh
- 2D Game Development: From Zero To Hero：开源 2D 游戏开发教程书。https://github.com/2DGD-F0TH/2DGD_F0TH
- 101Movies：开源在线影视站与播放器（收录以周刊为准，与本报安全范围无交叉）。https://github.com/dexterchock/101movies

### 有趣文章（安全／AI 相关前置）
- Passkey 的问题：优点之外，备份、恢复与密钥托管不可用时的风险。https://ssg.dev/passkey-blues/
- Vibe Coding 的更安全设置：把 agent 放在远程虚拟机，并用凭证代理管密钥。https://blog.baldassari.me/a-safer-setup-for-vibe-coding/
- Let's Encrypt／「美国对 Web 的锁」：条款明确将执行美国制裁，免费证书的管辖风险。https://ache.one/notes/the-us-lock-of-the-web
- Tao Lin 访谈整理：Anthropic 员工谈 AI 风险与「永久性难以就业」等观点。https://cellcog.ai/blog/anthropic-tao-lin-permanently-unemployable/ ；访谈视频：https://www.youtube.com/watch?v=OPZCQk8jF-I
- AI 马尔萨斯主义／认知重商主义：智能供给可能超过社会消费。https://contraptions.venkateshrao.com/p/cognitive-mercantilism
- 你试过使用 Agent 吗？：讨论没有智能手机（以及未来没有 AI）的人被边缘化。https://blog.jim-nielsen.com/2026/have-you-tried-your-agent/
- 西蒙·威利森相关访谈摘录：程序员价值转向「该不该做、如何权衡安全与性能」。https://simonwillison.net/2026/Nov/29/lennys-podcast/
- Dijkstra：为什么编号应该从零开始。https://www.cs.utexas.edu/~EWD/transcriptions/EWD08xx/EWD831.html
- 城市建造游戏的「灵魂」问题。https://www.radical-elements.com/minor-epiphanies/city-building-games-have-a-soul-problem-pt2
- Qwen 模型指南。https://decrypt.co/resources/what-is-qwen-guide-alibaba-ai-model-family

## 地址／IoC 汇总

公开报道中出现、可原样抄录的指示如下。归属要分清：部分地址已被厂商承认为自己的响应操作，不能一律当成攻击者 C2。

- IPv4：170.39.226.219（亦写作 170.39.226[.]219）。出现在 2026-11-20 至 11-21 的 GL.iNet 路由器 outbound 反向 shell 日志中。GL.iNet 12-04 更新承认该时段连向该地址的部分连接是其调查与处置所为；11 月事件中的攻击者通道与既有后门需按厂商最新指引单独排查。来源：https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/
- 进程／路径指示（11 月厂商初期检测，可能无法覆盖全部感染）：crond -i /tmp/.log。来源：https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices/

本期其余条目未见需新抄录的 C2、样本哈希或钱包地址。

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

- X Latest CVE／POC：(CVE OR POC OR exploit OR 0day OR "0-day") -is:retweet lang:en，窗口约 3 分钟（25 条）。
- X Latest CVE-2026 及四个时段切片 + relevancy：(CVE-2026) -is:retweet；以及含 KEV／in the wild／RCE／patch 的 relevancy 补搜。
- X 工具：(github.com) (C2 OR "red team" OR nuclei OR "command and control" OR Cobalt OR Sliver OR Havoc) -is:retweet，3 条。
- X 威胁：("malware analysis" OR "threat report" OR "threat actor") -is:retweet，Latest 约 3 小时；relevancy 约 24 小时。
- 定向补搜：GL.iNet／GoodCloud、Zimbra CVE-2026-137843、HPE／N-central／Azure SAP 等。
- LWiS List：https://x.com/i/lists/1239330068461244424 ，get_lists_posts 3 屏，窗内 152 条，约 24 小时。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200，新 15）
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （源 7，跳过 1，新 1）
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （源 12，跳过 1，7 天新 0）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （200，新 10；lastBuildDate 按源文为 2026-12-06 12:00:00 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （新 38，均为老 CVE，不展开）；https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land Just moved：https://www.nday.land/?since=48h （2 页，新阶段变化 51，窗口外置顶 3）
- XFeed data.json：https://xfeed.ai/data.json （筛 https://xfeed.ai/?kind=opensource ；Cloudflare 403，新开源 0）
- 资源雷达 RSS：https://fuzhang.net/Radar/rss.xml （页面 https://fuzhang.net/Radar/ ；快照 50 条、跨度约 225.4 分钟，过筛高信号 0）
- Latent Space 新闻：https://latent.space/feeds/news.xml （页面 https://latent.space/news/ ；新简报 1）
- APP喵 RSS：https://www.appmiu.com/feed （首页 https://www.appmiu.com/ ；Cloudflare 522，高信号 0）
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 14，security 2）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 7）
- 阮一峰周刊：https://www.ruanyifeng.com/blog/atom.xml 、https://www.ruanyifeng.com/blog/index.html 、本期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1814 条，dateReleased 2026-12-04T18:49:17.5459Z，本日无新增）
