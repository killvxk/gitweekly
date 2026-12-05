# X 安全情报晚报 · 2026-12-03（周四）

> 报告时间：2026-12-03 约 20:00（America/Santiago），即 2026-12-04 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-12-02 23:00 UTC 到 12-03 约 22:57 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 12-03 22:55:01～22:57:05 UTC（约 2 分钟，关键词噪声刷屏）。因此加了 CVE-2026 Latest（12-03 22:18～22:55 UTC，仍偏短）、CVE-2026 在 12:00 UTC 之前的 recency 切片（仍被机器人刷在 11:41～11:59 UTC 的数分钟内）、CVE-2026 relevancy（12-03 01:10～22:30 UTC），以及含 KEV／「in the wild」／RCE／patch 等条件的 relevancy 补搜（12-03 01:15～22:06 UTC）。另对 Acronis／Veeam／TeamCity 做了专题 relevancy 检索（Veeam／TeamCity 专题覆盖 12-02 23:00～12-03 22:40 UTC）。公开备援仍为 KEV／厂商 PRIMARY。
> - 工具组 Latest 20 条覆盖 12-02 23:00～12-03 22:16 UTC（约 23.3 小时）；下一页为空。
> - 威胁组 Latest 25 条覆盖约 12-03 21:07～22:52 UTC（约 1.75 小时）；relevancy 一页覆盖 12-02 23:07～12-03 22:26 UTC（约 23.3 小时）。
> - LWiS List（`list:1239330068461244424` 只读 Latest）连续翻 11 屏，合计 **265** 条，整体约 12-02 23:00:45～12-03 22:53:18 UTC（约 23.9 小时）。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条（接口全集最新 2026-12-04 03:12、最旧 2026-11-24 14:00，北京时间），本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **29**（其中 12-02 已用 sfl: 或正文收录过的 voorivex、Seebug Paper 3540、Apple HOF 等不再展开）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **1**（Seebug Paper 3541；community 源接口无 id，记 sfl:链接）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 368 条，7 天窗口新条目 **12**（均为 12-03 的 ZDI 公告）。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），**本窗口无新条目**（订阅源最后更新于 2026-11-10 01:13:32 GMT）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **3**（均为老 CVE 的自动收录 PoC：CVE-2019-3396、CVE-2021-22555、CVE-2021-3163），只计数不展开。ExploitGrid KEV 期限接口第一页仍列出 Rejetto HFS（到期 12-03）、TYPO3（到期 12-14）等，**尚未反映本日新入 KEV 的 Acronis 条目**；**CISA 官方 KEV 目录现为 1811 条**（dateReleased 2026-12-03T17:50:29.3601Z），较昨日新增 1 条，期限以 CISA 为准。nday.land「Just moved」（?since=48h，默认最低阶段 patch）已拉 3 页，去重后 152 条，本窗口新阶段变化 **66** 条（另有 5 条窗口外置顶只计数不展开）；66 条里 54 条为 +PAT、12 条为 +POC，绝大多数是框架／中低危补丁日，只对与本窗口讨论相关或影响面大的条目展开。XFeed `data.json`（筛 kind=opensource）换浏览器 UA 并带 Referer 后仍为 **Cloudflare 403**，本窗口新开源条数记 **0**，未用首页未过滤推荐流充数。资源雷达 RSS 200：快照 **50** 条，时间跨度约 **148.2 分钟**（2026-12-03 20:25:28～22:53:43 UTC），不能视为已覆盖 24 小时；过筛后高信号 **0** 条。Latent Space 新闻订阅源 200：本窗口新简报 **1** 条。AI/TLDR 订阅源 200：本窗口新条目 **23**，其中 security 类 **3**（部分 releases 页换 UA 后仍 403，已改用官方原文链接核验）。Agent Use Cases RSS 200：本窗口新条目 **39**。今日为周四，非周末版，不加阮一峰周刊节（最新第 421 期已在此前 seen_ids 中）。

## 今日摘要

- **CISA 将 Acronis Backup 不正确授权漏洞 CVE-2026-87887 加入 KEV**（dateAdded 2026-12-03，联邦修补期限 **2026-12-17**）。官方描述指向 cPanel & WHM 插件与 Plesk 扩展，可导致敏感信息泄露；已知勒索活动利用情况为 Unknown。厂商公告为 SEC-12645。
- **Veeam Service Provider Console 的 CVE-2026-58073／CVE-2026-58072 被加拿大网络中心更新为「开源报道显示已在野利用」**（AV26-777 Update 1，2026-12-02）。尚未进入 CISA KEV。受影响版本至 9.2.1.x，修复版本 **9.3.0.35057** 起。应升级并审查未知 agent、异常写文件与 agent 证书／通道事件。
- **JetBrains 修复 TeamCity On-Premises 严重认证问题 CVE-2026-136858（讨论中 CVSS 9.1）**：未认证攻击者可在 HTTP(S) 可达时冒充已授权构建代理、窃取构建密钥并篡改产物。修复版本 2026.1.7／2026.2.3／2026.3；厂商称 TeamCity Cloud 无需操作，且目前无已知在野利用。
- **CubeCart 确认预认证 RCE（GHSA-86w8-pwv3-4vph，尚无 CVE）已在野利用**：维护方称 12 月 2 日有店铺（6.7.5）遭植入 webshell。受影响 6.6.0–6.8.6，应升级到 **6.8.7** 并排查异常 PHP 文件与配置改动。
- **CODESYS Control 未认证越界写 CVE-2026-127148** 等一揽子公告持续被讨论，已有公开 PoC（报告只记事实，不链 PoC 仓库）。另：**Rejetto HFS CVE-2026-61500 的 CISA 截止日期就是今天（2026-12-03）**，仍应优先核对该服务是否已升到 v3.2.1 或以上。
- 围绕昨日 NSA／CISA／ONCD 密码学说明，八家科技公司发表**加速迁移到 NIST 后量子密码（PQC）的联合声明**；Latent Space 本日简报与 AI/TLDR 均将其列为安全要闻。WireGuard 维护者同时讨论 v2／后量子路径，但明确尚无已发布的新协议。
- 威胁侧：Huntress 披露大规模 **Microsoft 365／Entra 设备代码钓鱼**（设备名呈 `MH-`+16 位大写十六进制）；Cisco Talos 发布基于 UAT-10147 暴露服务器的复盘；ESET 披露 **TZRat** Android 远控可静默投屏；LifeStance、Accenture／INC 等事件有官方或厂商口径更新。

## CVE / POC / 漏洞

### 1. CISA 新入 KEV：Acronis Backup 不正确授权（CVE-2026-87887），期限 12-17

CISA 官方 KEV 于 2026-12-03 新增第 1811 条：**CVE-2026-87887**（CWE-863）。产品写为 Acronis Backup；简要描述为 Acronis Backup 的 **cPanel & WHM 插件**与 **Plesk 扩展**存在不正确授权，可导致敏感信息泄露。联邦 mitigations 截止日期 **2026-12-17**，knownRansomwareCampaignUse 为 **Unknown**。厂商公告为 [SEC-12645](https://security-advisory.acronis.com/advisories/SEC-12645)（页面需 JavaScript 才能展开正文，HTTP 200）。X 上已有讨论（含「已在野／已入目录」的转述），以 CISA 目录与厂商公告为准。

- X 原帖：https://x.com/iriswakes/status/2128611864519283155 、https://x.com/__kokumoto/status/2128624211501765068
- 厂商公告：https://security-advisory.acronis.com/advisories/SEC-12645
- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-87887

### 2. Veeam VSPC：CVE-2026-58073／CVE-2026-58072，加拿大网络中心称开源报道显示已在野利用

加拿大网络中心安全公告 **AV26-777 Update 1**（初始 2026-08-04，**2026-12-02 更新**）写明：开源报道显示 **CVE-2026-58072** 与 **CVE-2026-58073** 正在被在野利用，并指向 Veeam KB4893（VSPC 9.3）与 KB4892（Veeam ONE 13.1）。受影响的 Service Provider Console 为 **9.3.0.35057 之前**；讨论中的利用链为未认证 agent 冒充叠加写文件至 RCE，作用于 MSP 用来管理租户备份的控制台。X 上多条帖子强调：**尚未进入 CISA KEV**，且 9.2.x 可能没有backport、需升到 9.3。补丁后仍应检查被盗 agent 证书是否仍受信任。

- X 原帖：https://x.com/SaifuddinAmri/status/2128376435991531659 、https://x.com/CipherSecurityN/status/2128380089205416212 、https://x.com/DFIR_Radar/status/2128580787473658304 、https://x.com/ksanjeev284/status/2128496950232436925
- 厂商／政府公告：https://www.cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777 、https://www.veeam.com/kb4893

### 3. JetBrains TeamCity On-Premises 认证问题（CVE-2026-136858）：可冒充构建代理

JetBrains 于 2026-12-02 发布公告：所有 TeamCity On-Premises 版本受 **CVE-2026-136858** 影响——未认证、能经 HTTP(S) 连到服务器的攻击者可冒充已授权构建代理，进而窃取构建密钥、篡改结果或产物。修复版本：**2026.1.7、2026.2.3、2026.3**；若暂时无法升级，厂商提供 CVE-2026-136858-patch 插件（公告称支持 2021.2+）。**TeamCity Cloud 无需操作**。厂商口径为目前**没有已知在野利用**。X 与新闻稿今日大量转发。

- X 原帖：https://x.com/shah_sheikh/status/2128502032005042480 、https://x.com/modularciso/status/2128418966511177935 、https://x.com/ParameterWatch/status/2128264250284237255
- 厂商公告：https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/

### 4. CubeCart 预认证 RCE（GHSA-86w8-pwv3-4vph）已在野利用，升级到 6.8.7

GitHub 安全公告确认：遗留 session 解码路径上的预认证 PHP 对象注入可导致 RCE，**2026-12-02 已观察到对 6.7.5 店铺的在野利用**（讨论中提到 images/ 目录 webshell）。受影响版本 **6.6.0–6.8.6**，修复版本 **6.8.7**。目前公开材料以 GHSA 编号为主、尚无 CVE。应立即升级并排查异常 PHP 文件、设置改动与日志。

- X 原帖：https://x.com/CipherSecurityN/status/2128357175588540842 、https://x.com/PrecursorUK/status/2128348083314454760
- 厂商公告：https://github.com/cubecart/v6/security/advisories/GHSA-86w8-pwv3-4vph

### 5. CODESYS Control 未认证越界写（CVE-2026-127148）等，已有公开 PoC

CODESYS Security Advisory 2026-17（2026-11-30）覆盖 **CVE-2026-127146～CVE-2026-127150** 等。其中 **CVE-2026-127148** 被描述为 CmpChannelMgr／CmpChannelMgrEmbedded 在线协议包处理中的未认证越界写，可导致远程代码执行。讨论中的修复口径为 3.x 产品升至 **3.5.22.50**，部分 Linux／嵌入式产品修复版本计划为 **4.24.0.0**。缓解措施：限制 CODESYS 在线协议只对可信网络开放，避免直接暴露到互联网。LWiS 上 @Dinosn 称已有公开 PoC且修复已发布（本报告不链 PoC 仓库，只记事实）。

- X 原帖：https://x.com/Dinosn/status/2128556744116691168 、https://x.com/Dinosn/status/2128402541620928747
- 厂商公告（PDF）：https://api-us.codesys.com/fileadmin/user_upload/CODESYS_Group/Ecosystem/Up-to-Date/Security/Security-Advisories/Advisory2026-17_RTS-300.pdf
- 文章：https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html

### 6. KEV 期限提醒：Rejetto HFS CVE-2026-61500 截止日期为今日；TYPO3、Mitel 仍在窗口内

- **CVE-2026-61500**（Rejetto HFS，弱伪随机导致会话伪造直至 RCE）：CISA 截止日期 **2026-12-03（本日）**，forensicTriage 为 Yes。修复见 v3.2.1。昨日已报，期限到期仍应核对其是否已下线或升级。
- **CVE-2026-125160**（TYPO3 CMS 信息泄露）：截止日期 **2026-12-14**。
- **CVE-2026-133311**（Mitel MiCollab 弱认证）：截止日期 **2026-12-09**。今日有帖把「Mitel 零日、尚无永久补丁」说得很满，请以 [MISA-2026-0012](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012) 与 KEV 条目为准，不要把未核实的「全线零日」表述当成官方口径。
- **CVE-2026-40217**（BerriAI LiteLLM）截止日期为昨日 **2026-12-02**，若环境仍未处理应补上。

- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- Rejetto 发布：https://github.com/rejetto/hfs/releases/tag/v3.2.1
- TYPO3 公告：https://news.typo3.com/security/advisory/typo3-core-sa-2026-029
- Mitel 公告：https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012
- X 原帖（期限提醒）：https://x.com/XQOPTRX/status/2128566854771790172 、https://x.com/Nileshblog/status/2128377391965671642

### 7. 其他本日补丁与讨论：Devolutions、OpenVPN、Laravel 补丁日

- **Devolutions Server CVE-2026-138114**（讨论中 CVSS 9.1）：官方公告 DEVO-2026-0048，指可能在没有有效密码的情况下以域用户登录；另有 CVE-2026-137601 影响 Entra ID 登录。修复版本讨论中为 **2026.3.16／2026.2.26**，以厂商页为准。
  - X 原帖：https://x.com/Perlod_official/status/2128460206531104786
  - 厂商公告：https://devolutions.net/security/advisories/DEVO-2026-0048/
- **OpenVPN 2.7.10**：发布说明涉及崩溃（CVE-2026-142094）、证书处理停滞（CVE-2026-135412）与非 Windows 系统 DNS 脚本加固（CVE-2026-142125）。
  - X 原帖：https://x.com/IntCyberDigest/status/2128568451425833137
  - GitHub 发布：https://github.com/OpenVPN/openvpn/releases/tag/v2.7.10
- **Laravel 框架**：nday 显示 12-03 有一批 +PAT，部分同步标 +POC（验证绕过、XSS、签名 URL、Sanctum 等）。多为框架补丁日噪声，本报告不逐条展开；有对外 Laravel 应用的环境应按官方安全发布升级。nday 条目例：https://www.nday.land/vuln/CVE-2026-142647
- ZDI 本日批量公告（LibreOffice PDF 整数溢出 RCE、AOMEI Cyber Backup 认证绕过／硬编码密钥、Apple macOS USD 整数溢出 RCE 等）见「SecureFlow 信息流精选」。

## 工具与 GitHub 发布

- **Cobalt Strike 4.13 特性回顾**（Beacon Interpreter 原生 C 脚本等）。来源：LWiS。
  - X 原帖：https://x.com/_CobaltStrike/status/2128556791973679349
- **NetExec 有新功能补充**，LWiS 上 @Oddvarmoe 提示关注。
  - X 原帖：https://x.com/Oddvarmoe/status/2128510025236709676
- **System Informer**：图表滚动等界面打磨已合入 master，将随下一版本发布。
  - X 原帖：https://x.com/jxy__s/status/2128511072735035583
- **HimitsuObfuscator**：基于 LLVM 17 的 C/C++ 白名单驱动混淆器（讨论中称 GPL-free），偏红／蓝队工具向发布。
  - X 原帖：https://x.com/mush_story/status/2128614387720343797
- **Windows 11 迷你过滤器（minifilter）与测试模式相关研究文章**（防御与检测视角）。
  - X 原帖：https://x.com/ipurple/status/2128395233952170117
  - 文章：https://sakouk.me/blog/2026/rootkit.html
- 本窗口 XFeed 开源因 Cloudflare 403 无法采集（0 条）；资源雷达快照过筛后高信号 0 条。

## APT / Malware 分析

### 1. Huntress：设备代码钓鱼在数百个 Entra 租户注册 rogue 设备（命名 MH-…）

Huntress 跟踪到活跃的 Microsoft 365 设备代码（device code）钓鱼活动：攻击者在多个租户注册 rogue Entra 设备，名称模式为 **`MH-` 后接 16 位大写十六进制**，常见上报 Windows 版本 10.0.19041.928、缺少硬件标识。建议在 Entra 审计日志中查找「Register device／Add device」，并关注设备代码认证后的异常客户端。处置顺序讨论中为：**先删除 rogue 设备**，再撤销会话、重置凭据（仅改密码不会移除 PRT）。可用条件访问限制设备代码流，仅给真正需要的账号开放。Huntress 原文页从 box 换 UA 后仍 **403**，同期 BleepingComputer 报道为 200。

- X 原帖：https://x.com/CTI__Updates/status/2128515838068007405 、https://x.com/PyroTek3/status/2128561410879709551
- 文章：https://www.huntress.com/blog/device-code-phishing-m365-registrations （403）
- 文章：https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/

### 2. Cisco Talos：从暴露服务器复盘 UAT-10147 的 AI 辅助攻击链（12-03）

Talos 于 2026-12-03 发布 *Countering AI with AI*：分析来自 **UAT-10147** 一台暴露服务器的 **6360** 个文件（目标列表、利用脚本、密码字典、执行日志、web shell 等），扫描活动涉及全球 **超过 65 万** 台互联网暴露系统，重点在亚太。日志显示扫描面很广，但**成功入侵与持久化的证据相对有限**。文章复盘了对越南政府服务器的侦察与利用尝试，并说明研究方用脚本整理约 15GB 数据、再结合 LLM 做关联、对照原始文件核查。此文是对 2026-08 那篇「该团伙把 agentic AI 融入后渗透」报告的后续。X 与 SecurityWeek／Apiiro 线（公开 GitHub 仓库被用于两年间谍活动的指令与植入管理）同日交叉出现，属相关但需分开看待的两条线。

- 文章（本日）：https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/
- 文章（8 月背景）：https://blog.talosintelligence.com/uat-10147-chinese-speaking-adversary-integrates-agentic-ai-into-post-compromise-operations/
- 文章（GitHub 历史／Apiiro）：https://www.securityweek.com/github-history-exposes-two-years-of-chinese-espionage-orders/
- X 原帖：https://x.com/Dinosn/status/2128527254913430015 、https://x.com/2logics/status/2128603864345805219 、https://x.com/f1tym1/status/2128597532720644302

### 3. ESET：TZRat Android 远控可在无录屏提示下直播屏幕

ESET 披露名为 **TZRat** 的 Android 远控：通过与自身 ADB 守护进程配对、再以 shell 用户运行 scrcpy 类能力静默直播屏幕，从而绕过系统录屏同意提示与录制指示；配对失败时回退到会弹出常规提示的 MediaProjection。报道指向罗马尼亚、阿联酋等地的窃密活动，讨论中与中文使用者有关，属研究方归因、供参考。

- X 原帖：https://x.com/Dinosn/status/2128335236966559974
- 文章：https://www.eset.com/blog/en/research/silent-takeover-new-android-malware-secretly-streams-screens/

### 4. LifeStance：官方确认第三方患者互动供应商遭入侵；EHR 未受访问

LifeStance 发布患者更新：遭入侵的是**第三方患者互动供应商**，涉及姓名、电话、电子邮箱等；声明称自身系统与电子病历**未被访问**，调查仍在进行。媒体报道的「约 170 万／210 万条」与 Have I Been Pwned 统计的唯一邮箱数并不完全一致，以官网声明为准。

- X 原帖：https://x.com/Dinosn/status/2128540908358345087
- 厂商公告：https://lifestance.com/patient-update/

### 5. Accenture 回应 INC Ransom 数据窃取声明：限于单一客户交付环境

SecurityWeek 等报道：INC Ransom 声称窃取 Accenture 及客户数据。Accenture 口径为事件局限于**为某一客户提供服务的环境**，目前没有证据显示其自身网络或其他客户系统遭到大范围影响，并正与该客户联合调查。此为未完全核验的勒索声明 + 厂商有限确认，需继续观察。NVIDIA 遭 INC 声称窃取约 650GB、以及 TP-Link／高校等地下论坛「待售数据包」，本日也有播报，**均为未核实声称**，本报告不当作已确认入侵。

- X 原帖：https://x.com/Dinosn/status/2128476777576116597 、https://x.com/H4ckmanac/status/2128599064828641488
- 文章：https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/

### 6. 其他跟踪项

- 加拿大 NEXCOL 出口许可系统事件有更新口径：约 **12.5 万份文件、约 4600 个个人或组织**受影响（Global Affairs Canada 12-01 更新的转述）。昨日已报，仅作进度补充。
  - X 原帖：https://x.com/DailyDarkWeb/status/2128613235574112431
- 富士康确认入侵的后续报道仍在流传，无实质性新官方细节则不重复展开。
- Microsoft 365 Copilot「零点击」数据窃取（讨论中的 ReLeak 路径）今日仍有文章转发；公开报道称微软已在 9 月 17 日、11 月 11 日与 11 月 15 日修补相关路径，**当时无已知在野利用**。属窗口内讨论、漏洞本身并非本日新披露。

## SecureFlow 信息流精选

### community

- **Seebug Paper 3541**：监控激活值以实现网络滥用的实时检测（2026-12-03 17:49 北京时间）。从 box 访问原文返回 **HTTP 521**（源站出错，不是 UA 问题），链接保留待浏览器复核。
  - 原文：https://paper.seebug.org/3541

### blog（ZDI 12-03 批次，高信号摘录）

同日还有 LibreOffice NTLM／PICT／HWP／HyperSQL、OpenOffice HyperSQL、AOMEI 目录遍历等公告，完整列表见 SecureFlow。下面只展开影响更大的几条（原文均为 HTTPS 200）。

- **ZDI-26-1179**：LibreOffice PDF 解析整数溢出，可导致远程代码执行。
  - 原文：https://www.zerodayinitiative.com/advisories/ZDI-26-1179/
- **ZDI-26-1171**：AOMEI Cyber Backup 用户名字段 SQL 注入，可导致认证绕过。
  - 原文：https://www.zerodayinitiative.com/advisories/ZDI-26-1171/
- **ZDI-26-1168**：AOMEI Cyber Backup 硬编码密码学密钥，可导致权限提升。
  - 原文：https://www.zerodayinitiative.com/advisories/ZDI-26-1168/
- **ZDI-26-1172**：Apple macOS USD 整数溢出，可导致远程代码执行。
  - 原文：https://www.zerodayinitiative.com/advisories/ZDI-26-1172/
- 其余同批：https://www.zerodayinitiative.com/advisories/ZDI-26-1169/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1170/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1173/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1174/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1175/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1176/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1177/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1178/

### BugBounty

HackerOne 公开报告本窗口较多（curl 的 XOAUTH2 CRLF／PASV 解析、WordPress o2 未认证草稿读取、JSON.parse 隔离问题等）。信号弱于上面的在野／KEV 项，需要的可按 SecureFlow all 条目逐份打开；此处不展开利用细节。

- 例：https://hackerone.com/reports/4260460 、https://hackerone.com/reports/4145445

## AI/TLDR 动态

今日 AI 圈的主线是**密码学与安全**：八家科技公司响应美国政府口径、联合呼吁加速迁到 NIST PQC；Anthropic 发表用 agentic 代码审查发现逻辑漏洞的研究；WireGuard 维护者在邮件列表讨论后量子／v2 方向（尚非已发布协议）。模型与产品侧则有 MiniMax M4、Google MedGemma 2、Ai2 Molmo 3、Mistral Crashtral、OpenEuroLLM Prelude 9B，以及 Cognition 高估值融资、GitHub Copilot 新 connectors、Claude Code 小版本更新等。本窗口 AI/TLDR 新条目 **23**（其中 security **3**），另并入 Latent Space 新简报 **1** 条；部分 ai-tldr.dev/releases 页面换 UA 后仍 403，已改用官方原文。

### 安全

- **八家科技公司发表 PQC 联合声明**（OpenAI、Anthropic、Google、Microsoft 等），呼应 NSA／CISA／ONCD 近日评估，敦促尽快迁到 NIST 后量子算法。来源：AI/TLDR + Latent Space。
  - AI/TLDR：https://ai-tldr.dev/releases/big-tech-joint-statement-post-quantum-cryptography/ （403）
  - 官方：https://www.anthropic.com/news/joint-statement-post-quantum-cryptography 、https://openai.com/index/joint-statement-post-quantum-cryptography/ 、https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/
  - Latent Space：https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/
- **Anthropic：无通用 bug oracle 时，agentic 代码审查更擅长发现逻辑漏洞**（官方研究页）。
  - AI/TLDR：https://ai-tldr.dev/releases/anthropic-finding-logic-bugs/ （403）
  - 官方：https://www.anthropic.com/research/finding-logic-bugs
- **WireGuard 维护者讨论 v2／后量子路径**：Jason Donenfeld 在邮件列表说明这是在调查中的方向、**不是已发布的新协议或排期**；现阶段仍可安全分发 256-bit PresharedKey，或经已建立隧道做后量子密钥交换后再写入该槽位。
  - AI/TLDR：https://ai-tldr.dev/releases/wireguard-v2-post-quantum-plan/ （403）
  - 原文：https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html

### 模型

- MiniMax M4（面向华为芯片的超大规模多模态 MoE）：https://ai-tldr.dev/releases/minimax-m4/
- Google MedGemma 2（开放医疗模型，强调调用临床工具）：https://ai-tldr.dev/releases/google-medgemma-2/
- Ai2 Molmo 3（开放视觉模型，深度／三维／分割）：https://ai-tldr.dev/releases/ai2-molmo-3/
- Mistral Crashtral（碰撞物理预测）：https://ai-tldr.dev/releases/mistral-crashtral-crash-dynamics/
- OpenEuroLLM Prelude 9B（项目首个开放基座模型）：https://ai-tldr.dev/releases/openeurollm-prelude-9b/

### 工具与开源仓库

- Claude Code 2.1.336／2.1.335（管理控制台 hooks、Bedrock 代理登录、从终端添加 claude.ai connectors 等）：https://ai-tldr.dev/releases/anthropic-claude-code-2-1-336/ 、https://ai-tldr.dev/releases/anthropic-claude-code-2-1-335/
- GitHub Copilot connectors 17 项服务公共预览：https://ai-tldr.dev/releases/github-copilot-connectors-17-services/
- Claude Terraform provider：https://ai-tldr.dev/releases/anthropic-claude-terraform-provider/
- Gemini API Mid-Conversation Instructions：https://ai-tldr.dev/releases/google-gemini-api-mid-conversation-instructions/
- OpenAI API Health Alerts：https://ai-tldr.dev/releases/openai-api-health-alerts/

### 论文与研究／行业动态

- OpenAI《How we measure alignment》：https://ai-tldr.dev/releases/openai-how-we-measure-alignment/
- Anthropic 幸福感研究（如何用比用多少更重要）：https://ai-tldr.dev/releases/anthropic-wellbeing-ai-use-study/
- Thought Transfer（脑机接口想象句子接入 Qwen）：https://ai-tldr.dev/releases/ruxytrace-thought-transfer/
- Cognition 融资（估值讨论中的 780 亿美元量级）：https://ai-tldr.dev/releases/cognition-raises-3b-78b-valuation/
- DeepSeek 风险政策（前沿模型或不再一律开放权重）：https://ai-tldr.dev/releases/deepseek-systemic-risk-policy/
- OpenAI 与 SpaceX／Grok Build 模型协议：https://ai-tldr.dev/releases/openai-grok-build-models-agreement/
- GameMaker 采用类似 Godot 的 AI 贡献政策：https://ai-tldr.dev/releases/gamemaker-ai-contribution-policy/
- video 类（Two Minute Papers 谈 Claude 与密码学）只计数，不展开。

## Agent 用例动态

今日 Agent Use Cases 新条目 **39**（12-02 与 12-03 两日快照）。主题很集中：**电脑操控与浏览器登录态下的代办**（IT 工单、工资单、家庭行政、邮件进任务列表）、**购物与议价**、以及用 Claude Code／Codex／OpenClaw 做编程、研究、家庭实验室和求职。安全相关的主要是「在已登录浏览器／第二台电脑上放开计算机使用权限」「儿童平板上的自主 agent」这类权限与监控面，而不是新的攻击技术。

### 安全／权限相关（前置）

- 用 Dots 在已登录账号的浏览器里从头到尾处理 IT 工单：https://agentusecases.ai/use-case/resolve-an-it-ticket-start-to-finish-in-the-browser
- 在专用第二台笔记本电脑上运行 Claude computer use：https://agentusecases.ai/use-case/run-claude-computer-use-on-a-dedicated-second-laptop
- 用 OpenClaw 在儿童 Android 平板上自主运行并监控社区（需注意设备与账号边界）：https://agentusecases.ai/use-case/send-a-daily-news-briefing-and-run-an-autonomous-kid-tablet-
- 给 OpenClaw 访问树莓派，配置 syslog 与 cloudflared：https://agentusecases.ai/use-case/configure-a-raspberry-pi-syslog-server-and-cloudflared
- 用 Claude 从压缩 JS 反推 Claude Desktop Cowork 架构：https://agentusecases.ai/use-case/reverse-engineer-claude-desktop-s-cowork-architecture-from-m

### 购物与生活助理

- 用 ChatGPT／CarEdge 匿名向经销商议价：https://agentusecases.ai/use-case/negotiate-out-the-door-car-prices-with-dealers-anonymously
- 用 ChatGPT Agent 跨 10 家零售商比价镜头：https://agentusecases.ai/use-case/price-shop-a-camera-lens-across-10-retailers
- 从优惠网收集仍有效的本地优惠券：https://agentusecases.ai/use-case/collect-valid-local-coupons-from-a-coupon-site
- 每月检查未使用的信用卡权益：https://agentusecases.ai/use-case/check-unused-credit-card-benefits-monthly
- 跟踪杂货店促销并管理消息与日历：https://agentusecases.ai/use-case/track-grocery-sales-and-manage-messages-and-calendar

### 工作与家庭行政

- 上班前完成大部分企业发薪：https://agentusecases.ai/use-case/run-most-of-business-payroll-before-work-starts
- 家庭行政、邮件与语音生成任务：https://agentusecases.ai/use-case/handle-family-admin-and-email-populate-tasks-from-voice
- 把客户邮件按计划转成 Asana 任务：https://agentusecases.ai/use-case/turn-client-emails-into-asana-tasks-on-a-schedule
- 协调本地 Codex worker 处理工单：https://agentusecases.ai/use-case/coordinate-local-codex-workers-on-work-orders
- 收据照片自动做账并生成报税 CSV：https://agentusecases.ai/use-case/turn-receipt-photos-into-bookkeeping-and-a-tax-return-csv
- 用 OpenClaw 管家庭实验室、日历和求职：https://agentusecases.ai/use-case/manage-homelab-calendar-and-job-search-with-an-agent

### 编程与创作

- 用简单提示搭建带 UI 的流程应用：https://agentusecases.ai/use-case/build-a-streamlining-app-with-ui-from-simple-prompts
- 为遗留 Python 功能补测试：https://agentusecases.ai/use-case/add-test-cases-for-a-feature-change-in-legacy-python
- 起草客户技术备忘录：https://agentusecases.ai/use-case/draft-a-client-technical-memo-on-statistical-methodology
- 研究公司并规划面试策略：https://agentusecases.ai/use-case/research-a-company-and-plan-interview-strategy
- 分析大文件并整理表格：https://agentusecases.ai/use-case/analyze-large-data-files-and-clean-up-spreadsheets

其余条目（Blender 动画、硬字幕、D&D 主持等）属低安全信号，已计入总数、不全部展开。

## 地址／IoC 汇总

公开材料中可见如下 IoC（原样抄录，已做防御向 defang；来自 X 上对 Kestrel Linux 僵尸网络代理池的描述）。仅供狩猎与封禁，不附利用步骤。

- 域名：`elwqelwqele[.]duckdns[.]org`
- IP：`108[.]165[.]95[.]35`
- 端口：TCP 9111、80、443、8443、993；UDP 3478
- 样本哈希（SHA-256）：`9744fb841ebb1e18ff0c9da65f67d27861cdd78c5e96b9ee82bdf4639443c33e`
- X 原帖：https://x.com/stop_spammerz/status/2128575429380550803

Huntress 活动的狩猎线索（不是传统 IoC 哈希）：Entra 设备名 **MH-** + 16 位大写十六进制；设备操作系统版本常见 10.0.19041.928。其余条目未见需单独汇总的 C2／钱包／样本哈希。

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

- X Latest CVE/POC/exploit/0day：覆盖约 2 分钟（25 条），已加 CVE-2026／relevancy／专题补搜；公开备援为 KEV／厂商。
- X Latest 工具（url:github.com + C2／red team／nuclei 等）：20 条，约 23.3 小时。
- X Latest 威胁（malware analysis／threat report／threat actor）：Latest 约 1.75 小时；relevancy 约 23.3 小时。
- LWiS List https://x.com/i/lists/1239330068461244424 ：11 屏共 265 条，约 23.9 小时。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200，新 29）
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （6 个活跃源 + 1 个跳过；新 1）
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 个活跃源 + 1 个跳过；7 天窗口新 12）
- pwn.watch RSS：https://pwn.watch/feed.xml （200，本窗口新 0；lastBuildDate 2026-11-10 01:13:32 GMT）
- pwn.watch JSON：https://pwn.watch/feed.json
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （200，窗口新 3，均为老 CVE，只计数）
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （200；未及时反映本日 Acronis 新条目，期限以 CISA 为准）
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （200，1811 条，dateReleased 2026-12-03T17:50:29.3601Z，新 1）
- nday.land Just moved：https://www.nday.land/?since=48h （3 页均 200，窗口新阶段变化 66，窗口外置顶 5）
- XFeed data.json（筛 kind=opensource）：https://xfeed.ai/data.json （Cloudflare 403，新开源 0）
- 资源雷达 RSS：https://fuzhang.net/Radar/rss.xml （200，快照 50 条／约 148.2 分钟，高信号 0）
- Latent Space 新闻 RSS：https://latent.space/feeds/news.xml （200，本窗口新简报 1）；页面 https://latent.space/news/
- AI/TLDR Atom：https://ai-tldr.dev/feed.xml （200，本窗口新 23，security 3）
- Agent Use Cases RSS：https://agentusecases.ai/feed.xml （200，本窗口新 39）
- 阮一峰 Atom（仅核对本周是否已出，本期末收）：https://www.ruanyifeng.com/blog/atom.xml （第 421 期已在 seen_ids）
