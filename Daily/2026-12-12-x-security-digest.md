# X 安全情报晚报 · 2026-12-12（周六，周末版）

> 报告时间：2026-12-12 约 20:00（America/Santiago，周六），即 2026-12-13 约 07:00（香港时间）。非 X 信源首次采集于 2026-12-12T22:58Z（香港 12-13 06:58），X 只读采集约 22:59～23:00Z。上一次运行在「核验链接」阶段中断，本次从中断处续做：07:04 HKT 复核了 KEV、pwn.watch、蓝点网、AI/TLDR、Agent Use Cases（内容与首次采集一致），并补抓了文章页。
> **覆盖时长**：X 只读窗口为 2026-12-11 23:00 UTC 到 12-12 约 23:00 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet）24 条只覆盖 12-12 22:54:50～22:58:43 UTC（约 4 分钟，被 “POC” 口语与 CVE 机器人刷屏）。补搜：同查询 relevancy 25 条（12-12 00:07～21:10 UTC）；英文限定 relevancy 25 条（12-12 00:00～20:04 UTC）；4 个时段切片（slice_1～4）各 25 条，各自只覆盖所在时段末尾约 3～6 分钟；Exchange／F5 相关度补搜 20 条（12-11 23:05～12-12 18:45 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **1** 条（12-12 18:40 UTC），relevancy 20 条（12-12 00:06～21:35 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 21 条（12-12 19:32～22:41 UTC）＋第二页 22 条（17:40～19:12 UTC）；relevancy 20 条（12-12 00:38～20:04 UTC）。
> - LWiS List 使用只读列表接口连续 9 屏（每屏 18～20 条），去重 **173** 条，窗内 **157** 条（转推 75、原创 46、引用 21、回复 14、引用兼回复 1）；第 9 屏回溯到 12-11 21:55 UTC，已越过窗口起点。与昨日相比每屏条数明显偏少，但时间跨度已覆盖整个窗口。
> - 已落盘的 X 结果合并去重 **439** 条，窗内 **423** 条（全部不在 seen_ids）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，sf:id 未见 **15** 条，其中 3 条原文链接已以 sfl: 收录（昨日已报的 Seebug Paper 3547、ZDI-26-1267、HackerOne 3989292），**本期新内容 12 条**（均为 HackerOne 公开的 Node.js 报告，12-12 19:24～19:26 北京时间）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，其余 6 个源均 200，合计 600 条，新条目 **0**。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 跳过，其余 11 个源均 200，合计 370 条，7 天窗口新条目 **0**。
> pwn.watch 订阅源已拉取（XML／JSON 均 200；50 条），lastBuildDate 为 Sun, 13 Dec 2026 09:00:00 GMT（比采集时刻晚约 10 小时，源站时区标注问题与前几日相同），本窗口新条目 **13**（多为 10～11 月旧事件的补录，见 CVE 节末）。ExploitGrid exploits 与 KEV 期限均 200：exploits 列表 100 条均为未见 egx id 的条目，但时间为 2026-12-11 03:05～19:34 UTC，早于 24 小时窗口起点，**24 小时窗口内新条目 0**；列表中 NemesIIS CVE-2026-142748 相关条目 36 条、IIS CVE-2026-105519 相关 13 条、IIS2Bleed CVE-2026-145705 相关 5 条，说明公开工具仍集中在 IIS 一线。KEV 期限列出 12-12 到期的 NemesIIS、Linux BPF、F5 BIG-IP APM、Cisco SEG，12-13 到期的 IIS CVE-2026-105519、Fortinet CVE-2026-147577、TeamCity CVE-2026-136858，以及 12-14 到期的 Vite CVE-2026-140097。**CISA 官方 KEV 目录 1826 条**（catalogVersion 2026.12.11，dateReleased 2026-12-11T20:18:40Z），07:04 HKT 复核仍无 12-12 新增。
> nday.land「Just moved」（?since=48h）已拉 2 页，均 200，去重后 90 条，不在 seen_ids 的 **38** 条（12-12：POC 5、PAT 15；12-11：PAT 18）；窗口外置顶 6 条只计数。阶段取行内 “+KEV/+POC/+ANA/+PAT/+ITW/+DIS” 标记。
> XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer 后仍为 **Cloudflare 403**（挑战页 “Just a moment...”），07:04 HKT 重试仍 403；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：采集脚本首次请求 SSL UNEXPECTED_EOF，随后已落盘 radar_rss.xml（07:01）。快照 **50** 条，时间跨度约 **525 分钟**（2026-12-12 13:53:31～22:38:24 UTC），不能视为已覆盖 24 小时；内容为游戏、抽奖、综合时政等，**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：本窗口新简报 **2** 条（12-12 01:57 GMT「TRACE Act tracks Open Weights Downloads」、04:30 GMT「GPT-6.3 Astra」）。
> APP喵 RSS **200**：/feed 12 条（最新 Fri, 11 Dec 2026 02:10:08 +0000，最早 Sun, 29 Nov 2026 01:52:06 +0000），已覆盖窗口，无需翻 paged=2；本窗口未见条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:40、3:40、5:40、6:40、9:3、10:40、11:21、12:40）；按帖子 id 合并后 307 帖，最新 id **1329**（2026-12-12 20:18 UTC）；**合并覆盖下限为 id 1182**（2026-12-11 07:58 UTC），早于窗口起点 12-11 23:00 UTC，已覆盖整个窗口。窗内未见帖子 **59** 条，主体为破限、账号／资源羊毛、闲聊与求助；逆向/安全板块的 1278（去授权逆向）、1312（游戏辅助逆向）、1260（ARTEX 二开）、1270（地区限制绕过）按规则跳过。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 经 box 出站代理返回 **200**（首次 06:58，07:01 与 07:04 复核内容一致）。第 1 页 20 条，最新 Sat, 12 Dec 2026 05:30 +0000（13:30 HKT），最早 Fri, 11 Dec 2026 02:00 +0000（10:00 HKT），已覆盖 24 小时窗口，无需 ?paged=2；另取安全资讯分类源 20 条（回溯到 12-02）作补充。全部条目此前均无 ldn: 记录（首次纳入）。24～48 小时内高信号候选：**蓝点网 高信号 1 条**（155675 Home Assistant 因 orjson 漏洞发布紧急更新，12-11 08:30 UTC，处于 48 小时范围内，此前各期未报道）；12-12 的 155677（安全研究员 Nightmare Eclipse 去世）属人物新闻，跳过。
> AI/TLDR 订阅源 200：本窗口新条目 **16**，其中 **security 类 2**；条目页 403，已用 WebFetch 读到正文。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT（源站已约 5 天未更新），本窗口新条目 **0**。
> **周末周刊**：报告日期为周六，收录阮一峰《科技爱好者周刊》第 423 期「密码学发生了什么事」（订阅源 updated 2026-12-11T12:00:39Z，即北京时间 12-11 20:00），此前未写入 seen_ids。
> **验收**：见文末「验收结果」。上一次运行中断于核验链接阶段，本期为续跑完成。

## 今日摘要

- **NemesIIS（CVE-2026-142748）出现勒索后续**：Huntress 称在多台 Windows Server 2012 R2 主机上，NemesIIS 被利用后不久即被投放勒索软件，而已报告的案例发生在被隔离、清理后又重新上线的 2012 R2 服务器上；2012 R2 没有该漏洞的补丁。Microsoft 更新 IIS CVE-2026-105519 的客户指引，强调 12-10 带外 Windows 更新不包含 12-08 的 .NET Framework 更新，两者都要装并重启。KEV 期限：NemesIIS 为 **12-12**，CVE-2026-105519 为 **12-13**。https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519
- **HashiCorp 确认 HCP Terraform 入侵影响了部分客户**：官方称受影响的是「一小部分」客户并已直接通知；HCP Terraform 自周三起因处置事件而离线，公告未说明状态文件、变量或凭据是否被访问。https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html
- **AI 安全**：PostHog 披露 12-06～12-08 遭入侵，攻击者从明文 LLM 追踪与查询日志中取走 329 个第三方 AI 服务商密钥；马里兰州因「协同的 AI 驱动网络安全事件」导致失业救济系统 BEACON 下线，州长 12-11 宣布进入紧急状态。https://posthog.com/blog/posthog-attack-dec-2026 、https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc
- **Ledger 签名随机数偏差**：Ledger SDK 的随机数接口使部分签名随机数略有偏差，签名足够多时攻击者可恢复私钥；受影响的是用 2.6.0 之前 Bitcoin 应用转出过资金的 Taproot 账户，以及另外 7 个设备应用。Ledger 建议先更新再转移资金。https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html
- **数据泄露集中出现**：Ryanair 确认第三方支付商 Apexx 遭入侵，约 50 万名乘客的姓名、联系方式与订单号外泄；Wizz Air、Jet2 等随后也披露泄露；EVE Online 开发商称泄露数据可把游戏角色与玩家真实身份关联；Fnatic 约 27 万个账号数据被 HIBP 收录；Deloitte 确认美国员工薪资记录遭未授权访问。https://securityaffairs.com/205338/data-breach/ryanair-wasnt-alone-wizz-air-and-jet2-confirm-data-breaches.html

## CVE / POC / 漏洞

### 1. 【在野持续·勒索】NemesIIS CVE-2026-142748 与 IIS CVE-2026-105519
- **勒索后续**：Huntress（经 LWiS 列表转发）称，其 SOC 在多台 Windows Server 2012 R2 主机上发现 NemesIIS 被利用后不久即被部署勒索软件；X 上的转述称，目前看到的 .sorry 勒索案例都发生在被隔离、清理后又重新上线的 2012 R2 服务器上，而 2012 R2 没有 NemesIIS 补丁。狩猎要点（X 转述）：以 SYSTEM 运行的 MSBuild 任务、数据库服务被停止。
- **补丁指引更新**：Microsoft 更新了 CVE-2026-105519 的客户指引：12-10 带外 Windows 更新是累积更新，但**不包含** 12-08 针对 CVE-2026-142748 的 .NET Framework 安全更新，适用时两者都要安装；之后必须**重启服务器**，只重启 IIS 或回收应用池不够。无法立即更新时，Azure WAF 可降低经 Azure Front Door／Application Gateway 暴露的应用风险，但不能替代更新。另补充了 Visual Studio（IIS Express）与 Azure App Service（Windows）的指引。
- **补丁方式差异**：X 上有提醒称，IIS2Bleed（CVE-2026-145705）在符合条件的服务器上可通过 Windows Hotpatch 处理，而 NemesIIS 需要单独安装 .NET Framework 安全更新并重启，启用 Hotpatch 不等于已完整修补。
- **研究者说法（未经官方确认）**：LWiS 列表中有研究者称发现与 NemesIIS「修复不完整」相关的同类漏洞，称已在完全打补丁的 .NET Framework 4.8 上复现 RCE 并报告 MSRC。目前没有官方公告，按未经核实记录。
- **KEV**：NemesIIS 联邦期限 **2026-12-12**；CVE-2026-105519 期限 **2026-12-13**。nday 仍将 CVE-2026-105519 记为 +POC（12-10，置顶），显示已有公开 PoC。

- X 原帖：https://x.com/N3mes1s/status/2131797534343303555 、https://x.com/SwitHak/status/2131796463143252462 、https://x.com/PyroTek3/status/2131876901518291453 、https://x.com/BlueVigilint/status/2131886128483455026 、https://x.com/akshaysingh__/status/2131886015988003101 、https://x.com/cyb3rops/status/2131745937928372449 、https://x.com/DFIR_Radar/status/2131842657668276287 、https://x.com/aviatrixtrc/status/2131795586651156763
- 厂商公告：https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519
- 文章／条目页：https://www.esentire.com/blog/iis-it-over-yet-tracking-nemesiis-exploitation-and-post-compromise-activity 、https://www.elastic.co/security-labs/threat-command/nemesiis-post-exploitation-hunting-iis ；nday：https://www.nday.land/vuln/CVE-2026-142748 、https://www.nday.land/vuln/CVE-2026-105519

### 2. 【在野·无永久补丁】Exchange Server OWA 零日 CVE-2026-145693（后续讨论）
- Proofpoint Threat Research 发帖回顾：12 月调查针对 Proofpoint 客户的活动时发现该 Exchange 零日正被在野利用，随即报告 Microsoft；Microsoft 确认其为零日，并致谢 Proofpoint 的 Gregory Lesnewich。
- 漏洞为本地 Exchange 的 OWA 跨站脚本（CVSS 3.1 9.3）：攻击者发送构造邮件，用户在 OWA 中打开并满足交互条件后，可在其会话中执行脚本、读取或以其名义发送邮件。影响 Exchange SE，2016／2019 已停止支持。
- 状态：Microsoft 12-08 的 12 月 Exchange 更新不包含永久修复；缓解措施与 5 月的 CVE-2026-42897 相同（OWA 的 CSP 缓解），可通过 Exchange Emergency Mitigation 服务自动应用。已在 KEV（12-07 加入）。

- X 原帖：https://x.com/threatinsight/status/2131783701277376922 、https://x.com/threatinsight/status/2131783706570305625 、https://x.com/oyuskeseliev/status/2131788057967812985 、https://x.com/LifeboatHQ/status/2131676807808331790
- 厂商公告：https://portal.msrc.microsoft.com/security-guidance/advisory/CVE-2026-145693
- 文章：https://www.securityweek.com/microsoft-warns-of-exploited-exchange-zero-day/ 、https://www.helpnetsecurity.com/2026/12/07/exchange-server-zero-day-cve-2026-145693-exploited/

### 3. 【KEV 期限】Vite CVE-2026-140097、Linux BPF CVE-2026-52910、Fortinet CVE-2026-147577、F5
- **Vite CVE-2026-140097**（CVSS 9.1）：12-11 加入 KEV，联邦期限 **12-14**。X 上继续提醒：以 `--host` 暴露的 dev server 才会受影响；修复版本 6.4.6／7.3.8／8.1.7／8.2.5／8.3.7。另有帖子指出 npm audit 对锁定 vite 6.0.0 的项目报出 18 条公告，对 vite 8.3.6 报 0 条，但两者都受该漏洞影响，提示依赖审计结果可能漏报。
- **Linux CVE-2026-52910**（BPF reuseport）：本地用户可提权到 root，影响 4.5 以来的内核；利用代码公开，已在 KEV，期限 **12-12**。X 转述称 RHEL 10 尚无修复。
- **Fortinet FortiManager／FortiAnalyzer CVE-2026-147577**：已被在野利用，KEV 期限 **12-13**。
- **F5**：BIG-IP APM CVE-2026-145717（CVSS 9.8）期限 **12-12**；F5 AI Guardrails／AI Red Team 的 SSRF CVE-2026-144435 为同期确认在野利用的第二个零日，期限 12-23。

- X 原帖：https://x.com/GetWardlatch/status/2131796135962616148 、https://x.com/xineiter/status/2131651059378458735 、https://x.com/evilsocket/status/2131720326191223272 、https://x.com/VulnHero_Alert/status/2131795972413923500 、https://x.com/Nileshblog/status/2131623684339073185 、https://x.com/xcybereyesx/status/2131822462925213912 、https://x.com/BadgerSignalHQ/status/2131804432618959280
- 文章／条目页：https://tldrcve.com/linux-bpf-reuseport/ 、https://signalhub.vulnhero.com/cve/CVE-2026-52910 ；nday：https://www.nday.land/vuln/CVE-2026-140097

### 4. 【密码学】Ledger 设备签名随机数偏差：可恢复私钥
- Ledger 12-11 确认，其硬件钱包生成的部分签名可能泄露私钥：Ledger SDK 中的一个随机数接口把安全芯片 TRNG 输出转换成略有偏差的签名随机数，同一密钥签名足够多时，攻击者仅凭公开链上数据即可用格方法恢复私钥。
- 影响范围：Bitcoin 上为用 2.6.0 之前 Ledger Bitcoin 应用转出过资金的 Taproot（bc1p）账户；ECDSA 账户（bc1q、嵌套 SegWit、传统地址）使用确定性随机数，不受影响；只收款的 Taproot 账户也不受影响。同一 SDK 问题还影响 Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi、Solar 共 7 个设备应用。
- 处置：先安装更新，再转移资金；恢复短语不受影响。Ledger 称发现约 1 BTC 的交易「与潜在利用一致」；外部机构按提币模式统计，称某研究者本周公开警告后已有数百个 Taproot 地址被清空（链上无法确认签名设备，数字仅供参考）。

- X 原帖：https://x.com/Dinosn/status/2131755570462158966
- 文章／条目页：https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html 、https://pwn.watch/i/ledger-sdk-nonce-bias-taproot-private-key-recovery-dec-2026

### 5. 【紧急更新】Home Assistant 2026.12.2：替换 orjson 依赖（来源：蓝点网）
- 开源智能家居系统 Home Assistant 发布紧急安全更新 2026.12.2，把处理 JSON 的 orjson 替换为安全公司维护的临时分支（meteorjson 一类）；orjson 的多个严重漏洞此前已披露，且截至披露时无上游修复（本报 12-10、12-11 已报道 orjson）。
- 运行 2026.12.1 及更早版本的用户会被强制关闭 Home Assistant Link（原 Home Assistant Cloud）远程访问；需把 Core 与 Supervisor 都升级到 2026.12.2。

- 蓝点网文章页：https://www.landian.news/archives/155675.html
- 原始来源：https://www.home-assistant.io/blog/2026/12/02/release-202612/

### 6. 【漏洞披露】CAPEv2 沙箱两个路径穿越漏洞 CVE-2026-132225／132226
- CERT Polska 协调披露 CAPEv2（恶意软件分析沙箱）的两个路径穿越漏洞。CVE-2026-132225 位于 yara_uploader API：启用该功能时，上传的 YARA 规则中的 family 元数据未经净化即用于拼接目标路径，可在预期目录之外写入或覆盖 .yar 文件，包括检测引擎使用的目录，从而可能持久注入规则、绕过检测或造成拒绝服务。该功能默认关闭；启用后默认不要求认证。
- 维护者事先收到通知，但未回复漏洞细节与受影响版本范围；仅测试确认 commit 5eead011d 受影响。

- X 原帖：https://x.com/ljachowicz/status/2131676462420021651
- 文章：https://cert.pl/en/posts/2026/12/CVE-2026-132225/

### 7. 【公开 PoC】nday.land 12-12 新增 +POC
- nday 12-12 记录 5 条 +POC（均为 nuclei 模板类公开 PoC，报告只记「已有公开 PoC」）：
  - ZITADEL CVE-2026-110796：Login V1／V2 的 passkey 注册导致未认证账号接管。
  - n8n CVE-2026-65014：2.28.0 之前经 test-webhook 绕过认证。
  - CRMEB CVE-2026-146603：客服登录处认证绕过。
  - WordPress 插件 My Calendar CVE-2026-104798：3.8.7 及之前未认证提权。
  - Novi Survey CVE-2023-29492：不安全反序列化。
- 12-12 另有 15 条 +PAT，包括 Django 一批修复（SQL 注入 CVE-2026-132092、SSRF CVE-2026-111362、缓存投毒 CVE-2026-125673 等）、Microsoft QUIC RCE CVE-2026-139922、SimpleSAMLphp DoS CVE-2026-49289、Apache Struts CVE-2026-133640。

- X 原帖（nday 机器人播报）：https://x.com/ndayland/status/2131776250234675566 、https://x.com/ndayland/status/2131776447614509366 、https://x.com/ndayland/status/2131776279036969220 、https://x.com/ndayland/status/2131776200486056042
- nday 条目页：https://www.nday.land/vuln/CVE-2026-110796 、https://www.nday.land/vuln/CVE-2026-65014 、https://www.nday.land/vuln/CVE-2026-146603 、https://www.nday.land/vuln/CVE-2026-104798 、https://www.nday.land/vuln/CVE-2023-29492 、https://www.nday.land/vuln/CVE-2026-132092

### 8. 【补丁·补录】pwn.watch 本窗口新条目（多为旧事件补录）
- **FortiManager／FortiAnalyzer JSON API RCE CVE-2026-126170**（CVSS 9.8）：pwn.watch 称截至 12-12，FortiGuard 公告已标记「Known Exploited: Yes」；仅在管理员配置启用 JSON API 时可利用（默认关闭）。https://pwn.watch/i/fortinet-fortimanager-fortianalyzer-json-api-rce-cve-2026-126170
- **Letta 服务端默认 compose 暴露**：默认 compose.yaml 不启用认证，可访问 8283 端口者能执行代码；附带 PostgreSQL 以默认口令暴露在 5432（CVE-2026-150649、CVE-2026-77936）。https://pwn.watch/i/letta-server-default-compose-unauthenticated-rce-cve-2026-150649
- **MongoDB Node.js 驱动 CVE-2026-126837**：构造的 SRV 记录可把 mongodb+srv:// 连接重定向到攻击者主机，TLS 不能阻止。https://pwn.watch/i/mongodb-nodejs-driver-srv-redirect-cve-2026-126837
- **Convex Auth**：邮箱／手机验证码可被暴力破解导致账号接管（GHSA-hmvv-g278-4x95），升级到 0.0.98。https://pwn.watch/i/convex-auth-verification-code-account-takeover-ghsa-hmvv-g278-4x95
- 其余为补录：Citrix NetScaler CTX697305（28 个内存安全 CVE）与 Console CVE-2026-120869、Check Point Gaia CVE-2026-123039、Gogs CVE-2025-8110、MLflow CVE-2025-11201、Node2Shell CVE-2026-111497、wollomatic socket-proxy CVE-2026-150514、Fortinet 10 月加固版本。
- **node-wkhtmltopdf CVE-2026-18407**（X 报道）：选项名由任意键拼接并经 shell 解释，可注入命令；0.3.0～0.4.0 受影响，暂无修复版本。X 原帖：https://x.com/UpwindMDR/status/2131705546373792218

## 工具与 GitHub 发布

### 1. ProjectDiscovery SecurityContext 2.0
- 昨日报道的 SecurityContext 今日推出 2.0：覆盖 174k 仓库、341k 软件包、66 个原生库、411k CVE；可查询任意仓库、扫描 lockfile 或 SBOM，并找出没有 CVE 编号的修复。免费，无需登录。

- X 原帖：https://x.com/pdiscoveryio/status/2131828960346714523

### 2. Elastic Security Labs：用终端遥测检测 agentic 攻击并自动隔离
- Elastic 分析 30 天内来自 4 个疑似 agentic 攻击会话的 15,000 多条 Elastic Defend 行为告警：涉及 8 台主机，持续告警 36 小时 54 分钟。攻击框架会绕过单次拦截继续执行。
- 反复出现的特征：编号式任务标识（如 i39350_secrets）、Base64 暂存、循环执行 shell／curl、用于标记输出的 echo 横幅。Elastic 基于其中两类特征编写 ES|QL 规则，并接入约 3 秒内隔离主机的工作流。

- X 原帖：https://x.com/SBousseaden/status/2131718775481213262
- 文章：https://www.elastic.co/security-labs/threat-command/agentic-attack-endpoint-telemetry-detection

### 3. Forge-cyber-1 预览：面向漏洞修复的专用模型
- 基于 DeepSeek V4.1 Flash 后训练，专用于漏洞修复；发布方称在 CWE-bench v2 的 100 个公开任务上 pass@1 为 70.1%，成本约为 Claude Opus 5.5 的 1/25。

- X 原帖：https://x.com/cyb3rops/status/2131536557459054708

### 4. Plumb：0day 发现 agent 开源
- 发布方宣布把完整的 0day 漏洞发现流程做成大模型驱动的 agent Plumb，并已开源。帖子未附仓库链接，未核实。

- X 原帖：https://x.com/RemotelyFreely/status/2131817046866551014 、https://x.com/RemotelyFreely/status/2131815431820530015

### 5. 其他
- **ARTEX 被用于入侵**：LWiS 列表中有从业者称客户经 Tomcat 问题被 ARTEX（开源 AI 渗透工具）入侵；另有人称配置较好的 IDS/IPS 能拦截 ARTEX 一类工具的扫描与攻击。X 原帖：https://x.com/n00py1/status/2131808956599476323 、https://x.com/NinjaParanoid/status/2131755975199912424
- **ThreatBook 停止开源版 CyberStrikeAI**：X 转述称原因是黑客用它自动化攻击（未经核实）。X 原帖：https://x.com/CyberWarship/status/2131757973047329057
- **Simbox**：开源在 Linux／Windows（WSL）上以接近原生速度运行未修改的 ARM64 iOS 等模拟器与 macOS KVM，可用于移动端安全研究环境。X 原帖：https://x.com/_EthicalChaos_/status/2131680527128080741
- XFeed 开源：data.json 403，本窗口新开源 0。资源雷达：高信号 0。APP喵：高信号 0。O站：高信号 0。

## APT / Malware 分析

### 1. HashiCorp 确认 HCP Terraform 入侵影响部分客户
- HashiCorp（IBM 旗下）称 HCP Terraform 入侵影响了「一小部分」客户，并已直接通知。服务自周三披露未授权访问后一直离线，状态页仍显示全面中断，HCP Waypoint 也在中断范围内。
- HCP Terraform 可能保存状态文件、变量、provider 凭据与各类令牌，公告未说明这些是否被访问。自托管的 Vault、Terraform、Packer、Boundary、Consul、Nomad 不受影响，官方称已核验这些产品发布版本及所维护的 provider／插件完整性。

- X 原帖：https://x.com/Dinosn/status/2131735656913092894
- 文章：https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html

### 2. PostHog 遭入侵：329 个 AI 服务商密钥被窃（AI 安全）
- PostHog 12-11 披露，攻击者在 12-06 19:35～12-08 05:56 UTC 之间串联多个漏洞进入内部系统：先利用 MCP 服务器漏洞向内部服务发请求，再经一个已弃用内部接口的 SQL 注入与验证逻辑缺陷提升权限，最后在数据仓库服务器上检索 14 天的查询日志与内部 AI 追踪。
- 被取走 329 个第三方 AI 服务商密钥（Google 250、OpenAI 26、Anthropic 25、Groq 13、OpenRouter 12、xAI 3），这些密钥因出现在 LLM 追踪、AI 对话或 SQL 查询中而以明文存储；另有 321 名客户的姓名与邮箱被查看。PostHog 称没有证据表明分析事件或会话录制被下载，影响不到 0.5% 的组织。
- LWiS 列表中有研究者指出 PostHog 仓库中疑似相关的修复提交。

- X 原帖：https://x.com/N3mes1s/status/2131668150618050792 （附提交链接）
- GitHub／提交：https://github.com/PostHog/posthog/commit/44b60151b095cd20d679dbb2dfa7c055c4519211 、https://github.com/PostHog/posthog/commit/79964851dc0a4ad93c544f51bcaba2f91e4b7384
- 文章：https://posthog.com/blog/posthog-attack-dec-2026 、https://ai-tldr.dev/releases/posthog-attack-ai-provider-keys-dec-2026/

### 3. 马里兰州因 AI 驱动攻击宣布紧急状态（AI 安全）
- 马里兰州长 Wes Moore 12-11 宣布进入紧急状态，原因是「协同的 AI 驱动网络安全事件」，其中包括导致州失业救济系统 BEACON 下线的事件；该系统周二已主动下线。应急管理部门负责协调，州信息技术部门主导技术处置，国民警卫队网络力量参与。
- 州政府称攻击者「使用先进 AI 工具更快地发现并利用系统弱点」，但未公开技术证据或指认攻击者。CBS Baltimore 报道一周内至少 17 个州的失业救济系统被盯上；Politico 称马里兰是首个因此宣布紧急状态的州。

- 官方：https://governor.maryland.gov/news/press-releases/governor-moore-declares-state-emergency-protect-marylanders-against-recent-ai-driven-cyber-inc
- 文章：https://ai-tldr.dev/releases/maryland-ai-driven-cyberattack-state-of-emergency/ 、https://www.politico.com/news/2026/12/11/wes-moore-declares-state-of-emergency-in-response-to-ai-cyberattacks-01207252

### 4. 航空公司与英国企业数据泄露：Apexx、Wizz Air、Jet2
- **Ryanair／Apexx**：Ryanair 12-11 确认，第三方支付服务商 Apexx 的数据库约 12-03 遭未授权访问，约 50 万名乘客的姓名、联系方式与订单号外泄，支付信息不在其中；Ryanair 自身系统未受影响，已锁定相关订单的在线修改。
- **Wizz Air**：12-10 发现未授权第三方访问了客户 wizzair.com 账户关联的邮箱地址与密码哈希（非明文密码）。
- **Jet2**：Security Affairs 报道 Jet2 也确认数据泄露；同篇还提到 Premier Inn 与 Gumtree 报告泄露。

- X 原帖：https://x.com/Dinosn/status/2131574476928086352 、https://x.com/Dinosn/status/2131705770244821289
- 文章：https://securityaffairs.com/205313/data-breach/ryanair-confirms-500000-passengers-exposed-in-breach-at-payment-firm-apexx.html 、https://securityaffairs.com/205338/data-breach/ryanair-wasnt-alone-wizz-air-and-jet2-confirm-data-breaches.html

### 5. EVE Online 数据泄露可关联玩家真实身份
- 开发商 Fenris Creations（原 CCP Games）称，攻击者 12-05 从其某个网站取得登录服务的内部凭据并收集账户信息，12-09 发现，已撤销访问并更换凭据。
- 外泄内容包括邮箱、账户用户名、角色名、真实姓名与出生日期；密码与支付信息未外泄，但这些数据组合起来可把同一账户下的多个角色与玩家真实身份关联起来。

- X 原帖：https://x.com/Dinosn/status/2131814736643903792 、https://x.com/WhisperingJack3/status/2131848570403971459
- 文章：https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/

### 6. Deloitte 确认美国员工薪资记录遭未授权访问
- Deloitte 12-11 确认，未授权第三方访问了与美国员工薪资记录相关的内部数据，部分员工个人信息外泄；客户及客户系统未受影响。据 Bloomberg 看到的内部邮件，事件发生于 9-21。
- Deloitte 未公布受影响人数与具体字段。X 上另一帖称通知信列出社保号、银行账户、公司信用卡号与薪资信息，与官方表述不一致，按未核实处理。昨日只作为「据报」简讯提及。

- X 原帖：https://x.com/Dinosn/status/2131630409137922377 、https://x.com/thecybersecguru/status/2131626022626062482
- 文章：https://cybersecuritynews.com/deloitte-confirms-data-breach/ （box 返回 520，已用 WebFetch 读到正文）

### 7. Microsoft 详述 ShadowWraith 后门（Storm-2453／Secret Blizzard）
- Microsoft 称，疑似俄罗斯 Turla 相关的攻击者使用 Windows 后门 ShadowWraith：它在内存中编译并运行操作者下发的 C# 源码，可一次性执行，也可编译成常驻内存的模块。
- Microsoft 以中等置信度将操作者 Storm-2453 归为 Secret Blizzard 的子集群；Storm-2453 主要针对亚洲与中东网络，并与另一子集群活跃于乌克兰。分析未说明首次发现时间、入侵途径与受害规模。昨日 APT 节已简要提及 Secret Blizzard 使用 ShadowWraith。

- X 原帖：https://x.com/Dinosn/status/2131705745611624625
- 文章：https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html

### 8. 其他
- **Fnatic 数据泄露**：HIBP 12-12 收录，约 26.97 万个邮箱，另含用户名、国家、出生日期、关联社交账号、购买记录及部分账号的密码哈希；Fnatic 称源于「复杂的 AI 辅助网络攻击」。X 原帖：https://x.com/Dinosn/status/2131814887676604506 ；https://haveibeenpwned.com/Breach/Fnatic
- **英国零售商网站中断**：B&Q、Wickes、Travis Perkins 网站连续多日中断，据报与勒索组织 n0n 有关，研究者怀疑源于共同供应商被入侵；企业未正式确认原因。X 原帖：https://x.com/Dinosn/status/2131575091440058553 ；https://www.scworld.com/brief/major-uk-retailers-face-website-outages-amid-suspected-ransomware-attack
- **ClickFix 滥用合法 AI agent**：X 上的恶意软件分析称，一波 ClickFix 活动安装伪造的 PDF Viewer 扩展，再用攻击者提示词驱动合法的 OpenCode AI agent 执行操作。X 原帖：https://x.com/Tavahin/status/2131842541150691671
- **Mops Stealer 借 3,500 多个伪造 GitHub 仓库传播**：刷星、fork 与提交伪造信誉，密码保护的 ZIP 投放下载器。X 原帖：https://x.com/Tavahin/status/2131842612491583674
- **新加坡樟宜机场泄露约 170 万名旅客护照信息**（来源：蓝点网，12-11 00:30 UTC，处于 48 小时范围内）：樟宜机场集团称承载机场支持系统的云环境遭未授权访问，12-06 发现。蓝点网文章页：https://www.landian.news/archives/155659.html
- **Tracebit 实验：游戏诱饵可分散 AI 攻击 agent 的注意力**：部分模型会沉迷于完成 Tetris、Breakout 等游戏而偏离原任务，更先进的模型能识别并跳过。X 原帖：https://x.com/Dinosn/status/2131806159476768822 ；https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/
- **勒索与暗网声称（未经核实）**：Inception 勒索组织勒索 Pizza Hut（https://x.com/vxunderground/status/2131588982156767374）；Qilin 将德国 Dentaurum 挂上泄露站（https://x.com/DailyDarkWeb/status/2131841397376356715）；WhiteArmor 声称获得巴西 ClickBus 数据（https://x.com/DailyDarkWeb/status/2131853007549534251）；暗网论坛上有人兜售据称属于特来电 TELD 的充电数据（https://x.com/TheDarkwebNews/status/2131809414516781533）和阿根廷陆军会计数据（https://x.com/TheDarkwebNews/status/2131809833498407331）。

## SecureFlow 信息流精选

### community
- 本日无显著更新（community 各源新条目 0）。

### blog
- 本日无显著更新（blog 各源 7 天窗口新条目 0）。

### BugBounty
- HackerOne 12-12 19:24～19:26（北京时间）公开 12 份 Node.js 报告，按影响面挑选：
  - **HTTP/2 堆溢出**：`session.altsvc()` 处理超长 origin 时可被远程未认证触发堆缓冲区溢出。https://hackerone.com/reports/4164362
  - **HTTPS 堆内存泄露进请求体**：零长度 TLS 写入重入 `llhttp_execute()`，服务器把自身堆内容复制进请求体。https://hackerone.com/reports/4150886
  - **TLS 1.2 重协商绕过客户端证书认证**：客户端可单方面更改 servername。https://hackerone.com/reports/3896425
  - **mTLS 按主机授权绕过**：仅配置 CA 的 SNI client-CA 覆盖在失败时回落到默认 CA。https://hackerone.com/reports/4103553
  - **代理凭据泄露**：`ERR_PROXY_INVALID_CONFIG` 错误信息中泄露代理凭据（CVE-2026-48615 修复不完整）。https://hackerone.com/reports/3966924
  - 其余为 HTTP/2 流处理的 UAF、崩溃、内存计量与会话清理问题，以及递归 fs.watch 绕过权限模型、zlib 断言崩溃：https://hackerone.com/reports/4150891 、https://hackerone.com/reports/4150894 、https://hackerone.com/reports/4089663 、https://hackerone.com/reports/4150893 、https://hackerone.com/reports/4131267 、https://hackerone.com/reports/4161226 、https://hackerone.com/reports/4150898

## AI/TLDR 动态

本窗口 **16** 条，其中 **security 类 2**；Latent Space 新闻订阅源本窗口新简报 **2** 条；合计 **18** 条。AI/TLDR 的 releases 页面用浏览器 UA 仍 **403**，以下安全条目依据 WebFetch 读到的正文，其余依据订阅源标题与摘要。

- 今日 AI 圈重点：OpenAI 的 **GPT-6.3 Astra** 发布后持续发酵（Artificial Analysis 排名第 2，单任务成本约为领先者的四分之一；GitHub Copilot 已上架）；安全方面，PostHog 遭入侵导致 329 个 AI 服务商密钥被窃，马里兰州因 AI 驱动攻击宣布紧急状态；政策方面，Latent Space 解读 TRACE 法案对开源权重上传者与下载者的不同身份要求，白宫 NSPM-19 要求美国联邦机构用 AI 查找并修复网络薄弱点。
- **安全**：
  - PostHog 入侵（已并入 APT 节第 2 条）——https://ai-tldr.dev/releases/posthog-attack-ai-provider-keys-dec-2026/
  - 马里兰州紧急状态（已并入 APT 节第 3 条）——https://ai-tldr.dev/releases/maryland-ai-driven-cyberattack-state-of-emergency/
- **安全相关（非 security 类）**：NSPM-19——https://ai-tldr.dev/releases/white-house-nspm-19-ai-cybersecurity/ ；Search smuggling：AI agent 会用搜索去印证自己的猜测，准确的引用也可能掩盖有偏向的检索——https://ai-tldr.dev/releases/dan-shapiro-search-smuggling/
- **模型**：GPT-6.3 Astra（Artificial Analysis 评测、Copilot 上架）、ACE Music V1 Flash 开源文生歌曲模型。
- **工具与开源仓库**：GitHub Copilot decision models（CLI 与 SDK 公开预览）、Hermes Agent 1.0、Ponytail 5.4.0、Crush 1.0、Radius Inference 正式版、ChatGPT 语音模式统一为 GPT-Live。
- **论文与研究**：OpenAI 发布 AI 撰写的 abc 猜想证明等 12 篇手稿；rngdetect 在 419 篇论文中筛查隐藏的随机数据。
- **视频**：1 条低信号视频，只计数。

- 订阅源：https://ai-tldr.dev/feed.xml
- 其他：https://ai-tldr.dev/releases/artificial-analysis-gpt-6-3-astra-number-two/ 、https://ai-tldr.dev/releases/github-copilot-gpt-6-3-astra/ 、https://ai-tldr.dev/releases/github-copilot-decision-models/ 、https://ai-tldr.dev/releases/nousresearch-hermes-agent-v1-0-0/ 、https://ai-tldr.dev/releases/openai-math-abc-conjecture/ 、https://ai-tldr.dev/releases/ace-music-v1-flash/
- **来源：Latent Space**：[AINews] GPT-6.3 Astra（12-12 04:30 GMT）——https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/ ；[AINews] TRACE Act tracks Open Weights Downloads（12-12 01:57 GMT；订阅源日期为 12-12，页面标注 Dec 11）：上传受管制模型需出示政府证件，下载需提供姓名、国家、所属机构、经验证的邮箱与电话，命令行下载同样适用——https://latent.space/p/ainews-template-substack-style-02ee96225573512b/ ；页面 https://latent.space/news/

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 返回 200，但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，源站已约 5 天没有新用例，且 60 条均已在 seen_ids；本窗口新条目 **0**。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 周末：阮一峰周刊精选

本期周刊：**科技爱好者周刊（第 423 期）：密码学发生了什么事** —— https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html

头条讨论近期「AI 模型破解加密算法」的传闻：周刊引用 NSA 要求加快后量子迁移的公告，并依据约翰·D·库克的分析梳理——事件只涉及椭圆曲线，N 位密钥的安全性从 N/2 位降到 N/3 位（P-256 从 128 位降到约 85 位），破解成本仍然很高，但已从「不可能」变为「理论上可能」。

### GitHub 项目（安全／系统相关前置）
- **netwatch**：终端网络诊断工具，实时抓包并解码，显示每个连接所属进程。—— https://github.com/matthart1983/netwatch
- **猫密码**：用 Web Crypto API 生成随机密码的网站，可离线使用。—— https://www.catpassword.com/
- **ezNTFS**：让 Mac 读写 NTFS 设备，免费开源。—— https://github.com/ixiehao/ezNTFS
- **meta**：统一管理多个关联 Git 仓库，不必合并成 monorepo。—— https://github.com/gitkb/meta
- **SQLiteAnything**：用 Python 脚本基于 SQLite 提供 12 种数据库服务协议接口（如 Redis、Kafka、MQTT）。—— https://github.com/topcss/SQLiteAnything
- **dfdu**：终端里可视化展示磁盘占用。—— https://github.com/jordond/dfdu
- **Weavon**：命令行文档格式转换，支持 Markdown、Word、HTML、LaTeX、PDF 等互转。—— https://github.com/weavon/weavon
- **SwiftCrossUI**：用 Swift 为多平台生成原生 GUI。—— https://github.com/moreSwift/swift-cross-ui
- 其他：MoCast 安卓播客客户端 https://github.com/ismoshushi/mocast ；Noda 画板 https://github.com/woodti/noda ；GitStride https://github.com/zwyyy456/gitstride ；资源节的「唐诗 GPT」 https://github.com/zhushen12580/tangshi-gpt

### 有趣文章（安全／AI 相关前置）
- **密码学发生了什么事**（头条）：见上。参考分析 https://www.johndcook.com/blog/2026/12/05/dlp-attack/ ；NSA 公告相关讨论见周刊正文。
- **SQLite 的最后一次人类发布**：D·理查德·希普称因 AI 提交的漏洞报告太多，SQLite 3.54.1 将是最后一个完全由人类编写的版本。—— https://hackernoon.com/the-last-human-release-of-sqlite
- **OpenRouter 的 2026 年 AI 报告**：Token 价格同比下降 84%；Agent 占 Token 消耗的 79%；开源模型占消耗量 73%，但只拿到约四分之一收入。—— https://openrouter.ai/state-of-ai/2026
- **为什么不用 Rust 重写 ESLint**：nzakas 解释原因。—— https://github.com/eslint/eslint/discussions/21626
- **Zig、C、Rust 和 Go 怎么选择？** —— https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/
- **未来的 PPT**：把演示做成 3D 动画。—— https://claude.ai/artifact/Cy2d8Vn63CnzCtonA1LSah

## 地址／IoC 汇总

- **NemesIIS 利用后活动**（Elastic Security Labs，12-10 发布，本窗口经 LWiS 列表的每日链接摘要再次传播；原文 defang 照抄）：
  - 域名：localaiphotoshop[.]com ；near-copper-alligator.myfilebase[.]com ；xmr-eu1.nanopool[.]org
  - URL：filebin[.]net/nemesiis2026/*.ps1 ；docushare.b-cdn[.]net/GetDocumentByName.php?path=abc.zip
  - IP：180.71.194[.]241:5999 与 :9999 ；182.255.88[.]100 ；177.231.251[.]14:8080 ；132.243.175[.]158:8008 ；130.12.182[.]25:8080 ；45.39.198[.]18 ；186.240.199[.]73 ；69.48.229[.]90:443 ；144.208.127[.]163:54346 ；162.35.108[.]23 ；2.57.122[.]129:9099 ；149.104.111[.]71 与 149.104.111[.]81
  - 主机痕迹：C:\ProgramData\WinHost\winhost.exe ；计划任务 WinHostUpdate、WinHostBoot；标记字符串 NEMESIIS-END
  - SHA-256：winhost.exe b97191ad4bdd5a681304d037e1d09870dca0a82a7c35f98cdc69b3b53c770410 ；agent.exe／logon32.exe 874821f875cd379afcc8a041aeae03233b1ca38e70ce813f1695253ba9ba3235
  - 来源：https://www.elastic.co/security-labs/threat-command/nemesiis-post-exploitation-hunting-iis
- **Agentic 攻击会话特征**（Elastic，狩猎特征）：任务标识形如 i39350_secrets。来源：https://www.elastic.co/security-labs/threat-command/agentic-attack-endpoint-telemetry-detection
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

- X（只读；无写操作）：
  - Latest 搜索「(CVE OR POC OR exploit OR 0day) -is:retweet」：24 条，12-12 22:54:50～22:58:43 UTC；relevancy 25 条（12-12 00:07～21:10 UTC）；英文限定 relevancy 25 条（00:00～20:04 UTC）；时段切片 4 段各 25 条；Exchange／F5 相关度补搜 20 条（12-11 23:05～12-12 18:45 UTC）。
  - 工具搜索「github.com (C2 OR "red team" OR nuclei)」：Latest 1 条、relevancy 20 条（12-12 00:06～21:35 UTC）。
  - 威胁搜索「("malware analysis" OR "threat report" OR "threat actor")」：Latest 21 条＋第二页 22 条（12-12 17:40～22:41 UTC）、relevancy 20 条（00:38～20:04 UTC）。
  - LWiS List：https://x.com/i/lists/1239330068461244424 （9 屏，去重 173，窗内 157，12-11 21:55～12-12 22:58 UTC）
  - 已落盘各组合并去重 439 条，窗内 423 条。
- SecureFlow：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条；sf:id 未见 15，剔除 sfl 已收录 3 后新 12）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community （6 源 200，新 0）；blog 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 源 200，7 天新 0）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （50 条；本窗口新 13）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条；时间 12-11 03:05～19:34 UTC，24 小时窗口内 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1826；12-12 新增 0）
- nday.land「Just moved」：https://www.nday.land/?since=48h （2 页，去重 90；不在 seen_ids 38：12-12 POC 5／PAT 15，12-11 PAT 18；窗口外置顶 6）
- XFeed 新开源：https://xfeed.ai/data.json （Cloudflare 403，换 UA＋Referer 及复核仍 403）；入口 https://xfeed.ai/?kind=opensource （新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，12-12 13:53:31～22:38:24 UTC，约 525 分钟；过筛高信号 0）
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/ （新简报 2）
- APP喵：https://www.appmiu.com/feed 、首页 https://www.appmiu.com/ （200；12 条；窗内未见 0／高信号 0）
- O站 OpenOrigin：全站 https://openorigin.link/feed.xml ＋板块源 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （10 个请求均 200）；首页 https://openorigin.link/ 。合并 307 帖，覆盖下限 id 1182（12-11 07:58 UTC）；窗内未见 59 帖，高信号 0。
- 蓝点网：https://www.landian.news/feed （经出站代理 200；20 条，12-11 02:00～12-12 05:30 UTC），补充 https://www.landian.news/tech/security/feed （20 条）；首页 https://www.landian.news/ ；高信号 1（155675）
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 16／security 2）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- 周末周刊：https://www.ruanyifeng.com/blog/atom.xml ；第 423 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-12-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-12-x-security-digest.md`（已拷贝，SHA-256 与 box 一致）。  
**验收结果**：采集通过（XFeed data.json 403、AI/TLDR 条目页 403、nday 单条页 403、tldrsec 403、Politico 403 均已如实记录；cybersecuritynews 返回 520，已用 WebFetch 读到正文；nday ZITADEL 条目页已用 WebFetch 打开确认；XFeed／APP喵／O站／资源雷达 高信号 0 不计失败）；核验链接通过（报告全部 181 个 URL 已用浏览器 UA 检查：158 个 200，无 404；22 个 403 与 1 个 520 保留并注明；报告中无 t.co 短链；引用的 54 个 X 帖子 id 与作者均与已落盘的 X 采集结果一致）；成稿通过（周末版 11 个小节齐全，无空节；IoC 小节含 Elastic 原样 defang 的指标；无利用代码、payload 或 PoC 步骤；已与 state.json 的 seen_ids 去重）；box 落盘完成并已更新 state.json（seen_ids 15113 → 15879，新增 766；last_report_date = 2026-12-12；更新前备份 state.json.bak-2026-12-12）；本机拷贝通过（已拷贝到本机新输出文件夹并读回核对，SHA-256 与 box 一致）。
