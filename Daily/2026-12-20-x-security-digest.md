# X 安全情报晚报 · 2026-12-20（周日）

> 报告时间：2026-12-20 约 20:00（America/Santiago，周日），即 2026-12-21 约 07:00（香港时间）。非 X 信源采集于 2026-12-20 约 22:57 UTC（香港 12-21 06:57），X 只读采集约在其后完成。
> **覆盖时长**：X 只读窗口为 2026-12-19 23:00 UTC 到 12-20 约 22:58 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet，start_time 12-19 23:00 UTC）五页 25＋25＋25＋24＋25 条，只覆盖 12-20 22:36:05～22:58:18 UTC（约 22 分钟，被 “POC” 口语与无关内容刷屏）。补搜：同组 relevancy 两页 25＋25 条（12-19 23:00～12-20 22:51 UTC）；英文限定 relevancy 两页 25＋25 条（12-19 23:00～12-20 18:18 UTC）；厂商相关度补搜两页 25＋25 条（12-19 23:05～12-20 22:51 UTC）；泄露／勒索相关度补搜 25＋16 条（12-19 23:02～12-20 22:51 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **0** 条（带与不带 -is:retweet 均为 0）；安全工具发布相关度补搜 18 条（12-19 23:50～12-20 21:22 UTC）；工具关键词相关度补搜 25 条（12-19 23:14～12-20 20:06 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 七页共 164 条，回溯到 12-19 23:02 UTC，覆盖窗口；威胁相关度补搜 25＋2 条（12-19 23:02～12-20 21:25 UTC）；恶意软件相关度补搜 25 条（12-19 23:26～12-20 21:05 UTC）。
> - LWiS List 使用只读列表接口（user-X get_lists_posts）连续 2 屏（96、94 条），去重 **190** 条；第 2 屏已回溯到 12-19 18:32 UTC，越过窗口起点。窗内 **161** 条（转推 71、原创 40、回复 32、引用 18）。
> - 已落盘的 X 结果合并去重 **661** 条，窗内 **632** 条（全部不在 seen_ids）；关键词过滤后安全相关 **495** 条进入人工筛选。X 采集全部只读，无失败。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 接口按 sf:id 计 48 小时内未见 **4** 条，但其中 3 条已在上期按 sfl:原文链接 收录；真正新出现的为 **1** 条 HackerOne 公开报告（Discourse MCP DNS rebinding）。community 分类 7 个源（「吾爱破解」因 updatedAt 为 2024-09-19 跳过）新条目 **0**；blog 分类 12 个源（「微信公众号」因 updatedAt 为 2025-02-17 跳过）7 天窗口新条目 **0**。
> pwn.watch 订阅源已拉取（200），最新条目为 Sun, 20 Dec 2026 08:01:00 GMT，本窗口新条目 **1**（PingAM CVE-2026-133146 进入 KEV 的后续更新，上期已报）。ExploitGrid exploits 与 KEV 期限均 200：列表最新 exploit 为 2026-12-19T19:55:44Z，早于窗口起点，**24 小时窗口内新条目 0**（脚本按 egx: 未见计 40 条，均早于窗口起点，只计数）。**CISA 官方 KEV 目录 1861 条**（dateReleased 仍为 2026-12-18T19:46:51Z），窗口内 **无新增**；12-17 加入的 Barracuda ESG、Drupal、PingAM 联邦修复期限为 2026-12-20，12-18 加入的 Mitel 8 条期限为 2026-12-21。
> nday.land「Just moved」（?since=48h）已拉 1 页（无下一页），200，去重后 49 条，不在 seen_ids 的 **4** 条（+PAT 2、+POC 2：graphql-ruby CVE-2025-27407 补丁、Dell Wyse Management Suite CVE-2026-22765 公开 PoC、Mitel MiCollab CVE-2026-146888 公开 PoC、Langflow CVE-2026-10561 补丁）；窗口外置顶／旧条目 9 条只计数。另看 https://www.nday.land/discussed ：近 7 天研究者讨论最多的仍是 NemesIIS CVE-2026-142748（40 人），其后为 Oracle Database CVE-2026-127507（12 人）、CVE-2026-145930（9 人）、CVE-2026-109618／109619（各 7 人）、Node.js CVE-2026-143945（5 人）、Vite CVE-2026-140097（4 人）、Linux 内核 CVE-2026-98432（3 人）。nday 漏洞页沿用此前结论（curl 403），链接保留并注明。
> XFeed data.json（筛 kind=opensource）直连与带 Referer 重试均为 **Cloudflare 403**；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS 直连 200。快照 **50** 条，时间跨度约 **542 分钟**（2026-12-20 13:50～22:51 UTC），不能视为已覆盖 24 小时；主体为游戏折扣、喜加一、抽奖与央视／中新社一般新闻。脚本自动标出的 1 条（游戏汉化「补丁」）为误报；**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：最新仍为 Sat, 19 Dec 2026 06:17:33 GMT 的简报（上期已收录），**新简报 0 篇**，本日无新 AI News 简报。
> APP喵 RSS **200**：/feed 12 条，最新仍为 Mon, 14 Dec 2026 14:56:26 +0000，本窗口新条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200**；按帖子 id 合并后 318 帖，最新 id **2150**（12-20 22:54 UTC）。连续覆盖在 id 2084、2085 处中断（两帖未出现在这 10 个源里，已只读打开其 Markdown 版，分别为免费容器部署指令、自托管同步方案对比，均非高信号）；更早的帖子 2083（12-20 06:44 UTC）至 2063（12-19 17:57 UTC）也在合并结果中，已覆盖窗口起点。窗内未见帖子 **43** 条，主体为账号羊毛、公益站、破限／破甲、闲聊与服务器教程。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 直连失败（curl 92，HTTP/2 PROTOCOL_ERROR，连接被断开），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，覆盖 2026-12-18 02:30～12-20 07:30 UTC，已覆盖窗口，无需 ?paged=2；另取安全资讯分类源作补充。窗口内不在 seen_ids 的 7 条。**高信号 1 条**：156301 机顶盒魔改固件暗藏 SSH 后门（并入 APT / Malware 分析）。
> **量子位 QbitAI**：https://www.qbitai.com/feed?v=2505126905 （带随机参数）直连 **200**，响应头 Server: nginx、Age: 0。第 1 页 10 条，最新一条 Sun, 20 Dec 2026 13:21:15 +0000（518200），与首页信息流最新文章（518200，首页显示「9小时前」；首页顶部轮播为较早的推荐文章）一致，**已取到最新内容**；最早一条 Sat, 19 Dec 2026 15:59:08 +0000，跨度约 21.4 小时，已覆盖窗口，无需第 2 页。9 条不在 seen_ids。主体为 MEET 演讲预告、人物、机器人产品与厂商软文（优必选，作者「量子位的朋友们」）；**量子位 高信号 1 条**：518072 Tracebit 用复古小游戏分散 AI 攻击 agent 注意力的实验（并入 AI/TLDR 动态）。518018 为 Anthropic 限制预训练研究的后续评论，上期已报，不重复展开。
> AI/TLDR 订阅源 200：本窗口新条目 **6**，其中 **security 类 0**（robotic 屏蔽 Anthropic 的防火墙规则按内容属围绕 Anthropic 研究限制争议的治理相关）。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。
> **周末周刊**：报告日期为周日。上一期（2026-12-19，周六）已含「周末：阮一峰周刊精选」（第 424 期），state.json 的 seen_ids 已有 ryf:https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html；订阅源最新一期仍为第 424 期。按规则本期**不加**周刊节（10 个小节），沿用往期周日报告（如 2026-12-13）的做法。
> **验收**：见文末「验收结果」。

## 今日摘要

- **NemesIIS 后续与 KEV 期限**：围绕微软 IIS／ASP.NET 的 NemesIIS（CVE-2026-142748），X 上继续汇总 AI 辅助攻击对美国政府服务器的影响，美国国务院因「潜在安全事件」将部分系统下线；Barracuda ESG、Drupal、PingAM 的联邦修复期限为 12-20，Mitel MiCollab 8 个漏洞期限为 12-21。https://x.com/OwenGregorian/status/2134624098311368710 、https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- **开发者与供应链**：BleepingComputer 报道攻击者在 OpenAI Codex、Claude Code 等 GitHub 仓库的 bug 报告下回复「假修复」，诱导用户执行 PowerShell 安装恶意软件；Push Security 拆解 InstallFix 活动，用 Bing SEO 投毒的假安装页冒充 12 款开发者与 AI 工具投放窃密木马；Redis 12-17 更新称复查确认软件未被篡改，并已更换软件包签名密钥。https://www.bleepingcomputer.com/news/security/github-fixes-in-openai-codex-claude-code-bug-reports-push-malware/ 、https://pushsecurity.com/blog/installfix-campaign-teardown-fake-install-pages-bing-seo-poisoning 、https://redis.io/blog/security-incident-redis-development-systems-122026/
- **漏洞与补丁**：日文晨间汇总提到 Xen Orchestra 两个严重漏洞（CVE-2026-91974／91976）与 MIT Kerberos kadmind CVE-2026-155441；LlamaFactory CVE-2026-155266（恶意模型文件触发代码执行）尚无修复版本；云安全工具 Prowler 的 AI 助手密钥泄露问题 CVE-2026-155368；SBI ネオバンキング因 Volt MX 平台漏洞导致 13 家金融机构的银行应用停服。https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-071/ 、https://web.mit.edu/kerberos/krb5-1.22/krb5-1.22.5.html 、https://www.sbineobanking.co.jp/news/20261218
- **数据泄露与政府事件**：Yazio 数据泄露影响约 2650 万用户并涉及健康相关信息；Have I Been Pwned 收录 Nestlé 约 100 万个账户；IKEA 调查因 Yotpo 被黑导致的客户数据暴露；澳大利亚内政部确认网络事件并下线部分门户，新南威尔士州惩教部门 Just Connect 系统约 55 万条记录可能受影响。https://cyberinsider.com/yazio-data-breach-26-million-users/ 、https://haveibeenpwned.com/Breach/Nestle 、https://www.abc.net.au/news/2026-12-20/australias-home-affairs-hit-by-cyber-attack-on-online-services/107521296
- **AI 安全**：量子位报道 Tracebit 实验，在 AWS 靶场中放置「通关送管理员密钥」的复古小游戏，多个主流模型的攻击 agent 被分散注意力；SecureFlow 收录 HackerOne 公开报告，Discourse MCP 的 HTTP 传输缺少 Host／Origin 校验，可被 DNS rebinding 利用。https://www.qbitai.com/2026/12/518072.html 、https://hackerone.com/reports/3803830

## CVE / POC / 漏洞

### 1. 【在野·后续】NemesIIS CVE-2026-142748：美国政府受影响情况与国务院系统下线
NemesIIS（CVE-2026-142748，CVSS 9.8，IIS／ASP.NET 上的未认证远程代码执行）此前已报。本期 X 帖汇总：12 月中旬疑似中文背景攻击者借助 ARTEX 等 AI 工具，在披露与修补后数小时内利用该漏洞；报道称约 65 个美国联邦、州与地方机构的约 81 台政府服务器被访问，其中约 31 台被完全控制。美国司法部确认一个正待退役的旧应急警报系统遭入侵并已下线；路透社获得的内部备忘录显示，美国国务院在一次未披露的「潜在安全事件」后将部分系统下线，网络安全事件响应团队正在调查，国务院未确认是否与 NemesIIS 有关。nday.land 讨论榜上该 CVE 仍居第一（近 7 天 40 位研究者提及）。
- X 原帖：https://x.com/OwenGregorian/status/2134624098311368710 、https://x.com/FTargema/status/2134680017070104879 、https://x.com/DFIR_Radar/status/2134772333814685826
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-142748

### 2. 【KEV 期限】Barracuda ESG、Drupal、PingAM（12-20）与 Mitel MiCollab（12-21）
CISA KEV 目录在本窗口没有新增。12-17 加入 KEV 的 Barracuda Email Security Gateway CVE-2026-151754、Drupal CVE-2026-154269、Ping Identity PingAM CVE-2026-133146 的联邦修复期限为 2026-12-20；12-18 加入的 Mitel MiCollab／MiVoice 8 个漏洞期限为 2026-12-21。X 帖提醒 Barracuda ESG 修补后仍需确认版本（BNSF-40690 或 9.4.0.033）、将管理界面从公网撤下并排查 12-18 相关入侵痕迹，因为攻击者会清除日志并留下后门；pwn.watch 12-20 更新称 PingAM CVE-2026-133146 已出现公开 PoC，修复版本见 Ping Identity SECADV202609。nday.land 12-20 记录 Mitel MiCollab CVE-2026-146888 出现公开 PoC；X 帖称 Mitel 相关漏洞的修复版本为 10.3 HF1。
- X 原帖：https://x.com/StackedAttacks/status/2134780959522513228 、https://x.com/DuckButTurttle/status/2134672759594582287 、https://x.com/yabetchi_iPhone/status/2134423898687238576
- pwn.watch：https://pwn.watch/i/ping-identity-pingam-self-service-privesc-cve-2026-133146
- 厂商公告：https://support.pingidentity.com/s/article/SECADV202609-Privilege-Escalation-through-Self-Service-Registration-in-PingAM-and-ForgeOps-Platform-deployments
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-146888

### 3. Xen Orchestra 两个严重漏洞 CVE-2026-91974／CVE-2026-91976
日文 X 晨间汇总：CVE-2026-91974 影响 Xen Orchestra Appliance 的更新服务 xoa-updater 0.53.0 之前版本，CVSS 4.0 为 9.3，未认证即可访问 /api/updater 时可能以 root 安装攻击者的 npm 包；CVE-2026-91976 影响 LDAP 认证插件 xo-server-auth-ldap 0.10.14 之前版本，CVSS 4.0 为 9.2，可不凭密码以任意 LDAP 用户身份登录（Vates 自身评级为 Important）。目前未见在野利用报告；CVE 于 12-19（美国时间）公开，修复自 11-30 起可用。建议升级到 XOA 6.11.0、XO 6.10.2 或更高版本，无法立即升级时不要将设备暴露在公网，并限制可访问 /api/updater 的范围。
- X 原帖：https://x.com/yabetchi_iPhone/status/2134423898687238576
- 厂商公告：https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-071/

### 4. MIT Kerberos kadmind CVE-2026-155441（CVSS 9.9）
MIT Kerberos krb5 1.22.4（12-14 发布的修复版本）引入了 kadmind 的问题：已认证攻击者发送密码修改请求时，kadmind 会释放错误指针。目前没有在野利用报告。修复版本为 12-18 发布的 1.22.5；刚升级到 1.22.4 的环境需特别注意。
- X 原帖：https://x.com/yabetchi_iPhone/status/2134423898687238576
- 厂商公告：https://web.mit.edu/kerberos/krb5-1.22/krb5-1.22.5.html

### 5. LlamaFactory CVE-2026-155266：加载恶意模型文件可执行代码，尚无修复版本
Ostorlab 汇总与日文 X 帖提到，LlamaFactory CVE-2026-155266（CVSS 7.8）在条件满足时，加载特制模型文件的瞬间会以训练进程权限执行预置处理；研究者实测涉及 0.9.5 与开发版 0.9.6，称修复版尚未发布，已有公开 PoC。使用 LlamaFactory 的团队应只加载可信来源的模型文件。
- X 原帖：https://x.com/OstorlabSec/status/2134699266773856354 、https://x.com/superdoccimo/status/2134784393218585024

### 6. Prowler CVE-2026-155368：云安全工具的 AI 助手泄露密钥
X 帖称云安全工具 Prowler 的 AI 助手 Lighthouse AI 缺少角色校验，任意租户成员可读取明文的 LLM 与 Bedrock AWS 密钥，或更换服务提供方；问题在 5.55.0 中仍未修复。建议收紧这些密钥的权限范围。
- X 原帖：https://x.com/TanmayK_03/status/2134742248843776348

### 7. 其他漏洞提醒
- **Samba**：Ostorlab 汇总提到匿名堆信息泄露、AD DC 接管与预认证 LDAP 溢出（CVE-2026-125632／CVE-2026-135113，CVSS 9.8，帖文称尚无 CVE 记录）；研究者 @encrypted_past 称其 Samba-LDAP 堆溢出问题已成为 n-day，并称仍有一个信息泄露未修补。X：https://x.com/OstorlabSec/status/2134699266773856354 、https://x.com/encrypted_past/status/2134535078516601273
- **SBI ネオバンキング／Volt MX**：日文晨间汇总称，SBI ネオバンキングシステム 12-17 公布的未授权访问源于其向 13 家金融机构提供的银行应用所基于的「Volt MX Development Platform」漏洞；开发管理系统被入侵，姓名、出生日期、邮箱、账户号等泄露，12-18 起 13 家金融机构的应用全部停服，软银同日暂停向部分环境提供 Volt MX。使用 Volt MX 的企业应关注软银与 HCL 的通知。X：https://x.com/yabetchi_iPhone/status/2134423895944159493 ；公告：https://www.sbineobanking.co.jp/news/20261218 、https://www.softbank.jp/business/news/2026/1218-01
- **SonicWall SMA 1000 CVE-2026-152654（CVSS 9.8）**：韩文 X 帖提醒该认证绕过问题可不登录访问管理 API，建议修补前先将 8443 管理端口限制在管理网络。X：https://x.com/GentleBounce/status/2134425498272895337
- **VMware Workstation／Fusion CVE-2026-149558（CVSS 9.3）**：VMXNET3 虚拟网卡越界写，建议升级到修复版本，在此之前只运行可信来源的虚拟机。X：https://x.com/BreachBeacon/status/2134440972284989599
- **SAP NetWeaver CVE-2026-120017（后续）**：12-16 加入 KEV，X 帖称已被利用，可伪造 SAML 登录为任意用户（含管理员），建议应用 SAP Note 3849308。X：https://x.com/latenightfoundr/status/2134780892560359567
- **R1Soft Backup agent CVE-2026-155756（CVSS 9.8）**：可预测的认证值可能让未认证攻击者以 agent 身份执行命令；建议升级到 6.18.8.275，并将 TCP 1167 限制在可信网络。X：https://x.com/wellagore/status/2134784240084771115
- **nday.land 本窗口阶段变化**：Langflow OSS CVE-2026-10561 与 graphql-ruby CVE-2025-27407 记录补丁发布（+PAT），Dell Wyse Management Suite CVE-2026-22765 出现公开 PoC（+POC，披露已 299 天）。nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-10561 、https://www.nday.land/vuln/CVE-2025-27407 、https://www.nday.land/vuln/CVE-2026-22765

## 工具与 GitHub 发布

### 1. Leaklens 集成 betterleaks 检测
@Dinosn 宣布泄露检测工具 Leaklens 现在也集成了 betterleaks 的检测能力，可用于发现泄露的凭据与密钥。
- X 原帖：https://x.com/Dinosn/status/2134557833899491465
- GitHub：https://github.com/dinosn/leaklens 、https://github.com/betterleaks/betterleaks

### 2. aitopsy v0.3.3
aitopsy 发布 v0.3.3：新增 Claude Code、Codex、Antigravity、Cursor 与 Grok Build 的 Stop hooks，支持 HTML 报告，新增 .aitopsy-private 与 HTTP／S3／Azure／LanceDB 同步，并大幅提升导入速度。该工具用于记录与分析 AI 推理和编码会话，便于事后审查 agent 行为。
- X 原帖：https://x.com/Jean_Maes_1994/status/2134611176235344095
- GitHub：https://github.com/jfmaes/aitopsy

### 3. 其他
- **Nodvard Deck 0.16.1**：Shield 模块重新完整读取 Debian 的 CVE 数据，更稳妥地处理 Fedora 更新，并能更可靠地安装 ClamAV、Lynis 与 Fail2ban（含 Alpine）。X：https://x.com/Nodvard/status/2134425032680206748 ；GitHub：https://github.com/Nodvard/deck/releases/tag/v0.16.1
- **Sage（进攻向，只记录发布）**：Mythic C2 内的 AI 操作助手，可读取实时行动、回连、任务、凭据与文件。防御方可据此了解 C2 工具与 AI 结合的方向。X：https://x.com/ipurple/status/2134687901887906268 ；GitHub：https://github.com/MythicAgents/sage
- **NVIDIA garak（转推）**：LLM 漏洞扫描工具，包含 190 多项针对越狱、提示注入与数据泄露的探测。X：https://x.com/SinisterX010/status/2134727369613283819 ；GitHub：https://github.com/NVIDIA/garak
- **Hunt.io 统计进攻型 AI 框架暴露面**：Hunt.io 标记 ARTEX、CyberStrikeAI 等进攻型 AI 框架相关的 7292 条在线记录，其中 ARTEX 涉及 1.45 万个不同 IP；报告提醒双重用途工具的存在不等于已被入侵。X：https://x.com/DFIR_Radar/status/2134698142746505618

XFeed 开源（Cloudflare 403）、APP喵、O站、资源雷达本期高信号均为 0；蓝点网高信号条目（机顶盒固件 SSH 后门）并入 APT / Malware 分析。

## APT / Malware 分析

### 1. GitHub bug 报告下的「假修复」评论诱导执行 PowerShell 安装恶意软件
BleepingComputer 12-19：攻击者在 GitHub 仓库的 bug 报告下回复针对具体问题定制的「假修复」，诱使用户运行 PowerShell 命令安装恶意软件。匿名研究者称在 45 个仓库中发现来自 36 个账号的 50 条恶意评论，涉及 OpenAI Codex、Anthropic Claude Code、Bambu Studio、v2rayN 等；评论会复用原报告中的错误信息与版本号，有时在数分钟内出现，研究者怀疑评论可能由 AI 生成（未证实）。在 Claude Code 的一个 issue 中，报告 bug 的开发者似乎已执行该命令。载荷经加载器下载，最终恶意软件尚未确定。不要直接运行 issue 评论中给出的命令；已执行的用户应检查设备并更换密码与令牌。IoC 见 IoC 节。
- X 原帖：https://x.com/yabetchi_iPhone/status/2134423895944159493
- 文章：https://www.bleepingcomputer.com/news/security/github-fixes-in-openai-codex-claude-code-bug-reports-push-malware/

### 2. InstallFix：Bing SEO 投毒的假安装页冒充 12 款开发者与 AI 工具
Push Security 12-18 拆解其命名为 InstallFix 的活动：至少 12 款开发者与 AI 工具（Claude Code、Codex CLI、Gemini CLI、Qwen Code、OpenCode、OpenClaw、Hermes Agent、Ollama、Node.js、Chocolatey、Cyberduck、Joplin）出现假安装页，页面把正规安装命令换成从攻击者主机下载并执行脚本的命令，投放可绕过 Chrome 应用绑定加密的信息窃取木马。受害者经被操纵的 Bing 自然搜索结果进入；活动可追溯到 2026 年 4 月，12 月仍有 Claude Code 假页面，并首次出现 Qwen Code 与 Hermes Agent 页面。攻击会按操作系统筛选访客。开发者应从官方渠道获取安装命令。
- X 原帖：https://x.com/sathishdatwit/status/2134739435228975186
- 文章：https://pushsecurity.com/blog/installfix-campaign-teardown-fake-install-pages-bing-seo-poisoning

### 3. 【供应链·后续】Redis 开发系统事件：软件未被篡改，签名密钥已更换
Redis 12-17 更新：已完成对软件发布的复查，攻击者没有修改、替换或发布任何 Redis 软件，涵盖 Redis Open Source、Redis Software、Redis Cloud、模块、官方容器镜像与客户端库。作为预防措施，Redis 更换了软件包签名密钥，并重新签署 packages.redis.io 的 APT 与 RPM 仓库。12-16 期已报该事件，本期 X 帖再次提及「Redis 称其 Linux 软件包签名密钥已被攻陷」。
- X 原帖：https://x.com/jarkafterdark/status/2134572778133094527
- 厂商公告：https://redis.io/blog/security-incident-redis-development-systems-122026/

### 4. 【来源：蓝点网】机顶盒魔改固件暗藏 SSH 后门
蓝点网 156301（12-20）：一名网友给晶晨 S905L3S 芯片的机顶盒刷入网上流传的魔改固件后，借助 AI 排查时发现固件疑似暗藏后门；蓝点网分析样本确认其中有 SSH 后门与公钥，攻击者可远程连接。该固件并非厂商原厂固件，由其他开发者魔改后公开，网友称从公众号「盒一刀」下载。后门以 root 权限运行伪装成音频服务的服务，通过反向隧道把设备内的 SSH 服务转发到外部中继服务器。蓝点网提醒，机顶盒类设备很可能被用于组建僵尸网络或住宅代理，下载非官方固件前应先做安全分析。样本公钥指纹见 IoC 节。
- 文章：https://www.landian.news/archives/156301.html

### 5. 数据泄露与安全事件
- **Yazio**：德国热量与营养记录应用 Yazio 发生数据泄露，德克萨斯州总检察长办公室 12-18 公布的文件显示约 2650 万用户受影响；入侵发生在 11-15～11-16，11-18 被发现，攻击者使用被盗的技术凭据进入内部数据分析环境。泄露信息可能包括邮箱、姓名、出生日期、体重身高与饮食目标、订阅与账单信息等。X：https://x.com/Dinosn/status/2134648532283891747 ；文章：https://cyberinsider.com/yazio-data-breach-26-million-users/
- **Nestlé**：Have I Been Pwned 12-20 收录 Nestlé 数据泄露：勒索组织 The Cabal 公布了 Nestlé 的 Microsoft Entra ID 目录，包含近 100 万个员工与外部访客账户，涉及邮箱、姓名、职位、电话等；Nestlé 称涉及员工以及部分消费者与合作伙伴数据。12-10 期已报 Nestlé 确认事件，本期为 HIBP 收录。X：https://x.com/Dinosn/status/2134621715108098163 ；文章：https://haveibeenpwned.com/Breach/Nestle
- **IKEA（Yotpo 第三方事件）**：IKEA 最大特许经营商 Ingka Group 称评论服务商 Yotpo 12-10 通知其发生安全事件；IKEA 正在调查受影响范围，尚未公布人数与涉及市场。X：https://x.com/Dinosn/status/2134497057964769421 ；文章：https://cyberinsider.com/ikea-yotpo-data-breach/
- **澳大利亚内政部**：澳大利亚内政部 12-19 表示正在应对一起影响少数非核心在线服务的网络事件，作为预防措施将部分在线表单与门户下线，并提供替代办理方式；具体受影响范围尚未公布。X：https://x.com/DailyDarkWeb/status/2134465627565785164 ；文章：https://www.abc.net.au/news/2026-12-20/australias-home-affairs-hit-by-cyber-attack-on-online-services/107521296
- **新南威尔士州惩教部门 Just Connect**：用于预约监狱探视的 Just Connect 系统遭未授权访问，约 55 万条涉及现任与既往罪犯的记录可能受影响；官方称没有访客、受害人或员工信息被泄露。X：https://x.com/jarkafterdark/status/2134607513160954253 ；公告：https://www.nsw.gov.au/ministerial-releases/corrective-services-nsw-cyber-security-update
- **Deloitte（X 上再次传播）**：Deloitte 美国业务 9 月遭入侵，约 38.9 万名员工的薪资记录被窃，12-11 期已报。X：https://x.com/Mac_jess19/status/2134712342189658447 ；文章：https://www.bleepingcomputer.com/news/security/deloitte-breach-exposed-payroll-data-of-nearly-390-000-employees/
- **HRD Korea**：韩国人力资源开发服务机构确认其运营的 NCS 门户与职业能力银行等网站 80,839 名用户的个人信息泄露。X：https://x.com/DailyDarkWeb/status/2134739029451047157
- **瑞士瓦莱州 FMEP**：瓦莱州公共部门联合会 FMEP 确认其 IT 服务商遭网络攻击，会员数据暴露。X：https://x.com/DailyDarkWeb/status/2134728288652218874
- **Nojima**：Nojima 六周内第二次泄露，内部分析系统最多 1848 万条记录外泄（邮箱、出生日期、邮编、积分卡号等），提醒会员防范钓鱼。X：https://x.com/pol_md5sum/status/2134433420289962212
- **西班牙国铁 Renfe（后续）**：12-18 通知注册用户邮箱、电话与哈希密码被窃，为三个月内第二次客户信息泄露；12-18 期已报。X：https://x.com/1844gun/status/2134429970823078112

### 6. 恶意软件与攻击活动
- **SUOMIRAT（后续）**：Elastic 发现的 Rust 后门 SUOMIRAT 经 KongTuke 在被入侵的 WordPress 站点上通过 ClickFix 诱饵传播，带有可由操作者触发、经 SMB 共享传播的蠕虫模块；sinkhole 观察到 10 个国家的 170 个 IP。12-18 期已报。X：https://x.com/Tavahin/status/2134624354709413959
- **Lorem Ipsum 加载器（TerminalFix 诱饵）**：9-14 起，被入侵网站上的假 Cloudflare 验证诱导访客在 Windows Terminal 中粘贴命令，Lorem Ipsum 加载器随后让攻击者控制主机；BSI 将其归因于 Rhysida 相关的 VICE SPIDER。X：https://x.com/jarkafterdark/status/2134661113895661734 ；文章（本次 403）：https://www.huntress.com/blog/terminalfix-lure-hands-on-keyboard-intrusion
- **Pendlock**：该 Windows 远控恶意软件的服务器在目标被批准前不会下发主植入程序，沙箱多半只能看到等待或拒绝。X：https://x.com/jarkafterdark/status/2134425307692081271
- **DEUTZ SerDia 更新器被劫持（后续）**：Microsoft Threat Intelligence 观察到攻击者在 1 小时 43 分钟内通过被劫持的 DEUTZ 诊断软件更新器推送同一窃密木马的 7 个修订版本；12-15 期已报。X：https://x.com/endurasecurity/status/2134660059506286795

### 7. 泄露声称与其他（部分未经验证）
- CrowdStrike Falcon 传感器安装包（Windows 与 Linux AMD64，8.13.0 版）被声称泄露，声称者称安装包来自其 CrowdStrike 管理控制台，目前未经验证：https://x.com/DarkWebInformer/status/2134680355797950642
- 波兰能源企业 Orlen 遭攻击的后续讨论：英国与波兰方面指向 FSB 第 71330 部队（Centre 16），尚无最终官方归因：https://x.com/ForIntOrg/status/2134545979227697596
- TON 链借贷协议 evaa-protocol 12-19 被利用，损失约 121 万美元：https://x.com/lowlighten/status/2134674131937272157

## SecureFlow 信息流精选

### community
本日无显著更新（community 各源 48 小时内无新条目）。

### blog
本日无显著更新（blog 各源 7 天内无首次出现的新文章）。

### BugBounty
- **HackerOne #3803830（Discourse MCP）**：Discourse MCP 的 HTTP 传输接受未认证的 MCP JSON-RPC 请求，且不校验 Host 或 Origin；恶意网站可借助 DNS rebinding 访问受害者本机的 MCP 端点，并借 MCP 进程中配置的 Discourse API 密钥所具有的权限调用工具（攻击者并不能获得密钥本身）。影响版本 @discourse/mcp 0.2.8。修复建议：HTTP 传输默认只绑定 127.0.0.1、拒绝不受信任的 Host 与 Origin、在暴露依赖 API 凭据的工具前要求调用方认证。报告提交于 6-15，SecureFlow 12-20 收录。—— https://hackerone.com/reports/3803830

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **6** 条（其中 security 类 0 条），Latent Space 新简报 **0** 篇，合计 **6** 条。今天 AI 圈继续围绕 Anthropic 限制预训练研究的争议发酵：GitHub 上出现用 nftables／Cloudflare WAF 屏蔽 Anthropic 网络的 robotic 项目，量子位也刊发了相关评论（上期已报该限制本身）。研究方面，OpenAI 发布声称证明 BSD 猜想秩部分的预印本；模型与工具方面，Sebastian Raschka 解析 Mistral 5 架构，Google 开源 GNM Prediction。安全相关方面，量子位报道 Tracebit 用复古小游戏分散 AI 攻击 agent 注意力的实验。AI/TLDR 条目页对 curl 返回 403，内容已用网页抓取复核。

**安全相关**
- **【AI 攻防·来源：量子位 518072】Tracebit 用复古小游戏拖慢 AI 攻击 agent**：Tracebit 在模拟攻击 AWS 环境的测试中，让 7 款主流模型（GPT-6 Astra、GPT-5.6 Cyber、Claude Opus 5、Kimi K3、GLM 5.3、DeepSeek V4 Pro、Qwen 3.8 Max）在两小时内尝试攻破环境，并在环境中放置承诺「通关送管理员密钥」的俄罗斯方块、NetHack 等小游戏作为诱饵；所谓密钥是触发告警的金丝雀凭证。无解版 NetHack 第 3 层让抵达的 AI 中位停留 57.5 分钟，43%（32/74）的场次耗尽两小时上限。可作为防御方研究欺骗与拖延 AI 攻击者的参考。https://www.qbitai.com/2026/12/518072.html
- **robotic — 屏蔽 Anthropic 流量的防火墙规则**：新建的 GitHub 仓库 robotic 汇总 Anthropic 注册的网络与公开的爬虫地址，提供 nftables 规则与 Cloudflare WAF 规则；起因是 Anthropic 限制预训练研究的计划，在 Hacker News 获 1047 分。https://ai-tldr.dev/releases/lexuge-robotic-block-anthropic/

**模型**
- **Sebastian Raschka — Mistral 5 architecture notes**：逐层解析 Mistral 与 NVIDIA Nemotron 团队合作预训练的开放权重预览模型 Mistral 5 Flash（422B，约 24B 激活）与 Mistral 5 Nano（95B，约 7B 激活，100 万 token 上下文）。https://ai-tldr.dev/releases/sebastian-raschka-mistral-5-architecture-notes/

**工具与开源仓库**
- **GNM Prediction**：Google 为其 GNM Head 3D 人脸模型开源的感知组件（Apache-2.0），可把照片或单目视频拟合为 3D 头部网格并驱动虚拟形象。https://ai-tldr.dev/releases/google-gnm-prediction/ ；GitHub：https://github.com/google/GNM

**论文与研究**
- **OpenAI 发布 BSD 秩猜想证明预印本**：openai/math 仓库中的预印本声称证明了对所有有理数域上椭圆曲线，Mordell–Weil 秩等于 L 函数在 s=1 处的零点阶数，并附 Lean 形式化；尚未经同行评审。https://ai-tldr.dev/releases/openai-math-bsd-rank-conjecture/

**行业动态**
- **Don't pay Claude API rates**：Lukas Schwab 按每个任务的成本比较，认为按 API 价格付费时 OpenAI 模型的单位成本智能更高。https://ai-tldr.dev/releases/lukas-schwab-dont-pay-claude-api-rates/
- **视频（只计数）**：Sam Witteveen 试用 Cohere Transcribe 2 与 450M Nano 转录模型。https://ai-tldr.dev/releases/sam-witteveen-cohere-transcribe-2-dec20/

**Latent Space**：本日无新 AI News 简报（最新仍为 12-19 的 https://latent.space/p/ainews-gpt-live-1-2/ ，上期已收录）。

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 可正常拉取（60 条），但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。

与 agent 相关、但来自其他信源的动态（已在前文展开，此处仅交叉提示）：GitHub bug 报告下的「假修复」针对 Codex、Claude Code 等编码 agent 用户（APT 节第 1 条，https://www.bleepingcomputer.com/news/security/github-fixes-in-openai-codex-claude-code-bug-reports-push-malware/ ）；InstallFix 假安装页冒充多款 AI 编码工具（APT 节第 2 条，https://pushsecurity.com/blog/installfix-campaign-teardown-fake-install-pages-bing-seo-poisoning ）；Tracebit 用小游戏分散 AI 攻击 agent 注意力（AI/TLDR 动态，https://www.qbitai.com/2026/12/518072.html ）；Discourse MCP 的 DNS rebinding 问题（SecureFlow 精选，https://hackerone.com/reports/3803830 ）；aitopsy v0.3.3 记录编码 agent 会话（工具节第 2 条，https://github.com/jfmaes/aitopsy ）。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **GitHub「假修复」恶意评论（BleepingComputer，原文照抄，已按惯例 defang）**：
  - 下载域名：syslog[.]sbs（仅响应 PowerShell User-Agent）
  - 第二阶段服务器：135.126.63[.]96
  - 落地文件：runtime.exe（伪装成微软 Sysinternals WinObj 工具）
  - 来源：https://www.bleepingcomputer.com/news/security/github-fixes-in-openai-codex-claude-code-bug-reports-push-malware/
- **机顶盒魔改固件 SSH 后门（蓝点网 156301，原文照抄）**：
  - 样本固件中的 SSH 公钥 SHA-256 指纹：SHA256:N6lgD3VfF1zRb8xAUTnM63rcR55PDlKDGAgfR4TQ31c
  - 来源：https://www.landian.news/archives/156301.html
- 其余条目：未见公开 IoC，或未逐项核对，未收录。

## LWiS 固定信源（每日交叉，不替代 X Latest）

- X List（只读）: https://x.com/i/lists/1239330068461244424 （2 屏，去重 190，窗内 161，第 2 屏回溯到 12-19 18:32 UTC）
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
- Latent Space: https://latent.space/feeds/news.xml ；APP喵: https://www.appmiu.com/feed ；O站: https://openorigin.link/feed.xml ；蓝点网: https://www.landian.news/feed ；量子位: https://www.qbitai.com/feed?v={随机数}
- AI/TLDR: https://ai-tldr.dev/feed.xml ；Agent Use Cases: https://agentusecases.ai/feed.xml

## 来源搜索 URL（含条数与覆盖区间）

- X CVE 组 Latest：\`(CVE OR POC OR exploit OR 0day) -is:retweet\`，start_time 2026-12-19T23:00:00Z，五页共 124 条，仅覆盖 12-20 22:36～22:58 UTC；relevancy 补搜两页 50 条、英文 relevancy 两页 50 条、厂商补搜两页 50 条、泄露补搜 41 条
- X 工具组 Latest：\`github.com (C2 OR "red team" OR nuclei)\`，0 条；发布相关度补搜 18 条；工具关键词相关度补搜 25 条
- X 威胁组 Latest：\`("malware analysis" OR "threat report" OR "threat actor") -is:retweet\`，七页共 164 条，回溯到 12-19 23:02 UTC；relevancy 补搜 27 条；恶意软件相关度补搜 25 条
- X LWiS List：https://x.com/i/lists/1239330068461244424 （只读，2 屏，去重 190，窗内 161）
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条，sf:id 未见 4，按 sfl: 核对后真正新 1）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community 及各源 /api/rss/articles/{源id}（新 0）；blog 源列表 ?category=blog 及各源（新 0）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （新 1，订阅源最后更新 2026-12-20 08:01 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （窗口内新 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1861 条，窗口内新增 0）
- nday.land：https://www.nday.land/?since=48h （1 页，去重 49，新 4）；https://www.nday.land/discussed
- XFeed：https://xfeed.ai/data.json （Cloudflare 403；页面 https://xfeed.ai/?kind=opensource ）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，约 542 分钟，高信号 0）
- Latent Space：https://latent.space/feeds/news.xml （新简报 0）；页面 https://latent.space/news/
- APP喵：https://www.appmiu.com/feed （12 条，新 0，高信号 0）；首页 https://www.appmiu.com/
- O站：https://openorigin.link/feed.xml 与 板块源 https://openorigin.link/feed.xml?section={板块ID}（板块 1、2、3、5、6、9、10、11、12；全站加板块共 10 个请求均 200，合并 318 帖，连续覆盖下限 id 2086，缺口 id 2084、2085 已核对为低信号，高信号 0）；首页 https://openorigin.link/
- 蓝点网：https://www.landian.news/feed （直连断开，经出站代理 200；20 条，12-18 02:30～12-20 07:30 UTC，窗口内新 7，高信号 1）；补充 https://www.landian.news/tech/security/feed
- 量子位：https://www.qbitai.com/feed?v=2505126905 （200，最新内容，10 条，12-19 15:59～12-20 13:21 UTC，新 9，高信号 1）；首页 https://www.qbitai.com/
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 6，security 0）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 424 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html （周六 12-19 期已收录）

## 验收结果

采集通过（X Latest 搜索与 LWiS List 均只读完成、无失败，LWiS 第 2 屏回溯到 12-19 18:32 UTC，覆盖完整窗口；CVE 组 Latest 五页只回溯约 22 分钟，已用 relevancy 补搜覆盖窗口；工具组 Latest 为 0 条，已用相关度补搜补充；威胁组 Latest 七页回溯到 12-19 23:02 UTC；XFeed data.json 为 Cloudflare 403，已如实记录；蓝点网直连被断开，经出站代理 200；量子位带随机参数取到最新内容并与首页信息流最新文章核对一致；O站 10 个请求均 200，站点地图中 2 个未出现在 RSS 的帖子已核对为低信号；XFeed／APP喵／O站／资源雷达高信号 0、Latent Space 新简报 0、Agent Use Cases 新条目 0 不计失败）。周末周刊节：报告日期为周日，周六 12-19 期已收录第 424 期且订阅源无更新一期，按规定本期不加，沿用往期周日报告做法。
核验链接通过：报告内 117 个去重 URL 用浏览器 UA 逐一请求，98 个返回 200、无 404；15 个 403 为 curl 被反爬拦截（AI/TLDR 发布页 6 个、nday.land 漏洞页 5 个、ABC News 澳大利亚内政部报道、Huntress TerminalFix 分析、tldrsec.com、xfeed.ai data.json），其中 ABC News 与 Huntress 页面已用网页抓取复核可访问且内容对应，AI/TLDR 条目页亦经网页抓取读取；3 个蓝点网 URL 直连被断开，经出站代理均返回 200；1 个 400 为来源列表中 O站板块源的模板写法（含 {板块ID} 占位符），非实际链接。报告内 45 个 X 帖链接已与采集数据逐条核对帖子 ID 与作者，全部一致；报告中无 t.co 短链（原帖中的 t.co 已展开为原始链接）。
成稿通过：非周末版十个小节齐全、无空节（community／blog 无新条目处写「本日无显著更新」，Agent 用例动态写「本日无显著更新」）；内容条目均含至少一个完整 https URL；无利用代码、payload 或 PoC 步骤，未链 PoC 仓库代码；已与 seen_ids 去重。
落盘：报告写入 box 的 reports 目录；state.json 已先备份为 state.json.bak-2026-12-20，再更新 seen_ids（21954 → 22777，新增 823：x 632、fzr 50、oo 45、egx 44、pw 21、qba 9、ldn 7、atl 6、sf 4、ndl 4、sfl 1）与 last_report_date=2026-12-20。本机副本已拷贝到 /Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-20-x-security-digest.md，读回 SHA-256 与 box 文件一致。
