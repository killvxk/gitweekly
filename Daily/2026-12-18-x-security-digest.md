# X 安全情报晚报 · 2026-12-18（周五）

> 报告时间：2026-12-18 约 20:00（America/Santiago，周五），即 2026-12-19 约 07:00（香港时间）。非 X 信源采集于 2026-12-18 约 22:55 UTC（香港 12-19 06:55），X 只读采集约在其后完成。
> **覆盖时长**：X 只读窗口为 2026-12-17 23:00 UTC 到 12-18 约 22:57 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet，start_time 12-17 23:00 UTC）三页 25＋25＋25 条，只覆盖 12-18 22:44:55～22:57:16 UTC（约 12 分钟，被 “POC” 口语与无关内容刷屏）。补搜：同组 relevancy 25 条＋第 2 页 25 条（12-17 23:00～12-18 22:27 UTC）；英文限定 relevancy 25 条（12-18 01:12～21:07 UTC）；厂商相关度补搜 25 条（12-17 23:15～12-18 21:05 UTC）；泄露／勒索相关度补搜 25 条＋第 2 页 25 条（12-17 23:00～12-18 22:48 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **3** 条（12-18 05:53～19:59 UTC）；安全工具发布相关度补搜 8 条（12-18 04:14～14:03 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 十页共 243 条，回溯到 12-17 23:04 UTC，覆盖窗口；威胁相关度补搜 25 条（12-18 00:40～22:13 UTC）；供应链／AI agent 安全相关度补搜 25 条（12-17 23:41～12-18 22:30 UTC）。
> - LWiS List 使用只读列表接口（user-X get_lists_posts）连续 3 屏（93、100、93 条），去重 **286** 条；第 3 屏已回溯到 12-17 18:26 UTC，越过窗口起点。窗内 **234** 条（转推 94、原创 64、回复 46、引用 30）。未使用成员备份 from: 搜索替代。
> - 已落盘的 X 结果合并去重 **768** 条，窗内 **716** 条（全部不在 seen_ids）；关键词过滤后安全相关 **565** 条进入人工筛选。X 采集全部只读，无失败。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 中 sf:id 未见 **32** 条，其中多数为 12-17 期已报内容（ZDI-26-1269～1284、先知 93696／93698／93697／93634），真正新出现的为 HackerOne 4 条、Seebug Paper 3550、先知 93710／93711、ZDI-26-1285。community 分类中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，新条目 **6**（其中先知 93634／93698／93697 为窗口前旧帖）。blog 分类中「微信公众号」因 updatedAt 为 2025-02-17 跳过，7 天窗口新条目 **1**（ZDI-26-1285）。
> pwn.watch 订阅源已拉取（200），最新条目仍为 Sun, 13 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。ExploitGrid exploits 与 KEV 期限均 200：最新 exploit 为 2026-12-17T19:27:36Z，**24 小时窗口内新条目 0**；列表 100 条均早于窗口起点，只计数。**CISA 官方 KEV 目录 1861 条**（dateReleased 2026-12-18T19:46:51Z），12-18 新增 **10** 条：Mitel MiCollab／MiVoice 8 条（期限 2026-12-21）、Acronis Backup cPanel & WHM 插件 2 条（期限 2027-01-01）。
> nday.land「Just moved」（?since=48h）已拉 2 页，均 200，去重后 59 条，不在 seen_ids 的 **22** 条（+PAT 12、+POC 8、+KEV 2）；窗口外条目只计数。另看 https://www.nday.land/discussed ：近 7 天研究者讨论最多的是 NemesIIS CVE-2026-142748（49 人），其后为 Oracle Database CVE-2026-127507（11 人）、CVE-2026-145930（9 人）、CVE-2026-109618／109619（各 8 人）、Vite CVE-2026-140097 与 Node.js CVE-2026-143945（各 4 人）。nday 漏洞页沿用此前结论（curl 403），链接保留并注明。
> XFeed data.json（筛 kind=opensource）直连与经出站代理均为 **Cloudflare 403**；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：首次 urllib 拉取 SSL 连接被断开、直连 curl 断开，稍后用浏览器 UA 直连 curl 返回 200。快照 **50** 条，时间跨度约 **343 分钟**（2026-12-18 16:00～21:43 UTC），不能视为已覆盖 24 小时；主体为游戏折扣、福利与财经／一般新闻。radar-59084「AI威胁传统加密体系…提前"后量子加密"部署」（https://wallstreetcn.com/articles/3788468 ）为行业新闻，按既有口径不计入高信号；**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：**新简报 1 篇**，Fri, 18 Dec 2026 03:39:31 GMT「[AINews] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads」。
> APP喵 RSS **200**：/feed 12 条，最新为 Mon, 14 Dec 2026 14:56:26 +0000，已覆盖窗口；本窗口新条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200**；按帖子 id 合并后 311 帖，最新 id **1993**（12-18 22:19 UTC），合并覆盖下限 id 1890（12-18 04:20 UTC）。站点地图共 1138 个 id，其中 1869、1889 未出现在这 10 个源里；已只读打开这两帖的 Markdown 版，均为 AI 使用入门教程，非高信号。窗内未见帖子 **68** 条（另加站点地图独有 2 帖），主体为破限／破甲／越狱、账号羊毛、闲聊与外挂。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 直连失败（HTTP/2 协议错误，连接被断开），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，覆盖 2026-12-17 06:30～12-18 09:00 UTC，已覆盖窗口，无需 ?paged=2；另取安全资讯分类源作补充。**高信号 1 条**：156149 Immich 3.4.3 修复 ExifTool 远程代码执行漏洞；156155（1Password 攻击细节）、156153（Citizen Lab 微信零点击）为 12-17 期已报内容的中文后续，作中文佐证。
> AI/TLDR 订阅源 200：本窗口新条目 **19**，其中 **security 类 0**（GitHub AI Scan 弱密码学／后量子提醒按内容属安全相关）。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。
> **周末周刊**：报告日期为周五；2026-12-12（周六）期已收录第 423 期「周末：阮一峰周刊精选」，按规则**不加**周刊节（10 个小节）。订阅源最新已出现第 424 期「Awesome 仓库不再 awesome」（updated 2026-12-18T11:26:33Z，未收录），留待周六 12-19 期：https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html
> **验收**：见文末「验收结果」。

## 今日摘要

- **CISA 12-18 新增 10 条 KEV**：Mitel MiCollab／MiVoice 的 8 个已被利用漏洞（含 CVSS 9.9 任意文件上传、9.0 未认证命令注入），期限 2026-12-21；Acronis Backup cPanel & WHM 插件的 2 个本地提权漏洞，期限 2027-01-01。https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html
- **边缘与企业平台在野利用**：SonicWall SMA 1000 管理控制台 REST API 认证绕过 CVE-2026-152654（SonicWall 称已知疑似利用尝试）；ServiceNow AI 平台沙箱逃逸 CVE-2026-138442（CVSS 9.3，厂商称修复前发现有限利用）；Fortinet 12-18 将 FortiWeb CVE-2026-142383 标为已知在野利用并公布 5 个 IoC IP。https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/ 、https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html 、https://fortiguard.fortinet.com/psirt/FG-IR-26-280
- **AI 网关与编码 agent 漏洞**：LiteLLM Proxy 多个严重漏洞可让持任意有效密钥的调用者接管管理权限并窃取 AI 提供商 API 密钥，修复版本 1.108.33／1.112.9／1.113.7／1.114.1；编码 agent oh-my-pi（OMP）的工具调用解析器可把被引用文本当作工具调用执行，19.8.2 修复。https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html 、https://threat.exposed/quoted-text-as-tool-calls-in-oh-my-pi
- **ClickFix 投放新后门**：Elastic 披露经 KongTuke 流量分发系统投放的 Rust 后门 SUOMIRAT（含蠕虫模块）；Unit 42 披露滥用 Unicode msiexec 参数、经恶意 MSI 投放的 Azure30 Node.js 后门。https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke 、https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-18-ClickFix-pushes-malicious-MSI-for-Node_js-backdoor.txt
- **数据泄露**：OhioHealth 通知约 300 万名患者与医护人员其个人信息在 7 月被未授权者访问并复制；西班牙铁路 Renfe Viajeros 确认注册用户数据被外泄；Konami Style 确认约 224 万条注册记录可能泄露。https://newsroom.ohiohealth.com/ohiohealth-takes-steps-to-protect-individuals-following-data-security-incident/ 、https://www.renfe.com/es/es/ayuda/notificacion-personas-afectadas 、https://x.com/H4ckmanac/status/2133850546092060901
- **虚拟化与运行时漏洞研究**：QEMU 虚拟机逃逸链「HostFall」在 X 上公开；Node.js 26 JSON.parse 漏洞 CVE-2026-143945 的研究者发布技术分析；Apache Tomcat Tribes 未授权 RCE CVE-2026-34486 已有公开 PoC。https://x.com/x86byte/status/2133730428939075728 、https://www.hacktron.ai/blog/node-json-parse-to-rce 、https://www.striga.ai/research/tomcat-tribes-unauth-rce
- **AI 动态**：Latent Space 新简报介绍 Anthropic 公开的 Claude Conjectures 生物学线索目录及最高 1 亿美元资助；GitHub AI Scan 新增弱密码学与后量子迁移提醒（公开预览）。https://latent.space/p/ainews-claude-conjectures/ 、https://blog.github.com/changelog/ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/

## CVE / POC / 漏洞

### 1. 【在野·KEV·期限 12-21】Mitel MiCollab／MiVoice Business 8 个已被利用漏洞
Mitel 12-17（周四）确认攻击者正在利用 MiCollab 与 MiVoice Business Solution Virtual Instance（MiVB SVI）中的 8 个漏洞，此前数日刚发布更新的加固脚本。CISA 12-18 将这 8 个漏洞全部加入 KEV，期限 2026-12-21。其中较严重的有：CVE-2026-146888（CVSS 9.0）AWV 会议组件未认证命令注入，攻击者需事先知道一个正在进行的会议标识；CVE-2026-146868（CVSS 9.9）MiCollab Client Service 任意文件上传，需已认证；CVE-2026-155111（CVSS 8.1）AWV 组件 Web 服务器不安全默认配置，未认证攻击者可执行预先放置的恶意内容；CVE-2026-155112（CVSS 8.8）已认证命令注入。其余为 CVE-2026-146879（硬编码凭据，6.5）、CVE-2026-146859（管理员命令注入，7.2）、CVE-2026-146857（管理员 SQL 注入，7.2）、CVE-2026-155117（NuPoint 本地提权，7.8）。建议按 Mitel 加固脚本与补丁处置，并排查会议与 Web 服务日志。
- X 原帖：https://x.com/Dinosn/status/2133993729375535346 、https://x.com/JeffLiford/status/2134028504110874758 、https://x.com/ITieCyberWatch/status/2134052865874210820
- 文章：https://thehackernews.com/2026/12/hackers-exploit-eight-mitel-micollab.html
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

### 2. 【在野·KEV·期限 2027-01-01】Acronis Backup cPanel & WHM 插件本地提权 CVE-2026-152070／CVE-2026-152079
CISA 12-18 加入 KEV：Acronis Backup plugin for cPanel & WHM 在系统日志收集中存在授权不当（CVE-2026-152070），另有操作系统命令注入（CVE-2026-152079），两者均可导致本地提权。nday.land 12-18 记为 +KEV（披露后 1 天）。Acronis 公告页需 JavaScript 才能渲染，正文未能读取，修复版本以厂商公告为准。
- X 原帖：https://x.com/ITieCyberWatch/status/2134022498656174242 、https://x.com/ITieCyberWatch/status/2134037556794720713 、https://x.com/Observe_Intel/status/2134057953871134721 、https://x.com/notCVE/status/2134039082976116761
- 厂商公告：https://security-advisory.acronis.com/advisories/SEC-12765
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

### 3. 【疑似在野】SonicWall SMA 1000 管理控制台认证绕过 CVE-2026-152654
SonicWall 警告攻击者正在针对 SMA 1000 系列（6210、7210、8200v）管理控制台 REST API 中的严重认证绕过漏洞。若 SSH 服务与管理接口可达，远程无权限攻击者可借此控制底层操作系统。SonicWall 称「已知疑似利用尝试，但影响客户系统的利用尚未确认」。受影响为 12.4.3-03670（platform-hotfix）及更早的 12.4.* 版本，应升级到 12.4.3-04052（platform-hotfix）及以上；无法立即升级的，应限制管理接口访问并阻断入站 SSH。管理接口曾暴露在公网的设备应排查可疑管理 API 请求与陌生地址的 SSH 登录。
- X 原帖：https://x.com/Dinosn/status/2133809021865828512 、https://x.com/Dinosn/status/2133870088034066754 、https://x.com/BadgerSignalHQ/status/2133911654136242205
- 文章：https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/

### 4. 【在野·有限利用】ServiceNow AI Platform 沙箱逃逸 CVE-2026-138442
ServiceNow 为 AI Platform 发布修复，涉及三个漏洞，其中 CVE-2026-138442（CVSS 9.3）为沙箱逃逸，未认证用户可绕过脚本沙箱限制执行任意代码。CVE 记录称 ServiceNow 在修复前发现该漏洞被有限利用，并已直接通知受影响客户；未披露攻击开始时间与受影响组织数量。已为托管实例部署更新，并向合作伙伴与自托管客户提供更新。修复版本覆盖 Zurich、Australia、Brazil 等版本线的指定补丁。同批修复还有访问控制漏洞 CVE-2026-133518（6.9）与 XSS CVE-2026-129922（8.7）。该漏洞 12-17 期曾简要提及，本期补充利用情况与修复版本。
- X 原帖：https://x.com/Dinosn/status/2133808658639438170 、https://x.com/BadgerSignalHQ/status/2133827984150933784
- 文章：https://thehackernews.com/2026/12/critical-servicenow-ai-platform-bug.html
- CVE：https://www.cve.org/CVERecord?id=CVE-2026-138442

### 5. 【在野·KEV 后续·公布 IoC】Fortinet FortiWeb 路径穿越 CVE-2026-142383
Fortinet 公告 FG-IR-26-280 于 12-18 更新，标记 CVE-2026-142383 为已知在野利用，并公布 5 个 IoC IP（见 IoC 节）。漏洞为 GUI 中的路径穿越，远程未认证攻击者可绕过认证并以管理员身份执行任意请求，CVSS 9.8。X 上 @SwitHak 称 Orange Cyberdefense 近日观察到该漏洞被大量利用，攻击者创建管理员账户并导出配置。修复：8.0.2～8.0.5 升 8.0.6 及以上；7.6.5～7.6.9 升 7.6.10 及以上；7.4.10～7.4.13 升 7.4.14 及以上；7.2.12 升 7.2.13 及以上。临时措施：关闭面向互联网接口的 HTTP／HTTPS 管理访问。该漏洞 12-16 已加入 KEV，期限 12-19。ExploitGrid 列出一条公开条目（2026-12-17T18:11:37Z）：已有公开 exploit，https://exploitgrid.net/vulnerabilities/CVE-2026-142383
- X 原帖：https://x.com/SwitHak/status/2133897063645552667 、https://x.com/PatchRadarDev/status/2133933441037033645
- 厂商公告：https://fortiguard.fortinet.com/psirt/FG-IR-26-280

### 6. LiteLLM Proxy 严重漏洞：管理接管与 AI 提供商 API 密钥窃取
LiteLLM 维护者 12-18 发布五份安全公告。LiteLLM 是位于企业应用与 AI 模型提供商之间的开源 AI 网关，保存提供商密钥并向调用者发放受限的虚拟密钥。两份公告评为严重（9.9、9.8），修复版本为 1.108.33、1.112.9、1.113.7、1.114.1。9.9 的问题：持任意虚拟密钥（哪怕只限单个模型）的调用者可把提供商请求指向自选地址，从而拿到该模型配置的提供商 API 密钥；也可借此访问只有代理能到达的内部主机，并读取代理环境变量中的主密钥、数据库 URL 与云凭据，拿到主密钥即获得代理完全管理权限。根因之一是代理对请求体读取两次，当表单 Content-Type 头大小写混写时，认证阶段看到空请求体而处理函数按 JSON 读取，导致字段检查失效。另一条路径经消费日志（spend logs）：某些请求字段未经类型检查写入日志，可改变代理执行的数据库查询，使持任意有效密钥的调用者创建 proxy_admin 用户及对应密钥，再通过自定义代码 guardrail 以代理进程身份执行命令。较旧版本上其中一条路径曾无需任何密钥，维护者已在 1.108.21 与 1.111.1 中先行关闭。Datadog AI Research 的 Bound 系统也报告了 LiteLLM 中「重复命名同一 MCP 服务器可绕过认证」的问题（见第 12 条）。
- X 原帖：https://x.com/Dinosn/status/2133927334629851599 、https://x.com/N3mes1s/status/2133943091866550603
- 文章：https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html

### 7. 编码 agent oh-my-pi（OMP）解析器缺陷：被引用文本被当作工具调用执行
rad9800 披露：oh-my-pi 是一个编码 agent，部分模型会把工具调用以纯文本输出，因此 omp 用解析器从回复中恢复工具调用。19.7.1 中有三个解析器无法区分真正的工具调用与模型从文件或网页中引用的文本；只要让 agent 打印一个文件，就可能执行 shell 命令或修改磁盘文件，即使模型明确拒绝执行。第四个问题在 omp 的编辑格式中，一行复制来的文本可开启一次新编辑。问题 1、2、4 在 19.8.2 修复，问题 3 随后在 main 分支修复。研究在默认设置（tools.approvalMode 为 yolo）下进行，命令执行或文件修改前不会询问；编辑工具也接受绝对路径与 ~，因此可触及项目外文件。使用 OMP 的团队应升级并考虑开启审批模式。
- X 原帖：https://x.com/rad9800/status/2133940349496381856 、https://x.com/rad9800/status/2133940353153823013
- 文章：https://threat.exposed/quoted-text-as-tool-calls-in-oh-my-pi

### 8. QEMU 虚拟机逃逸研究「HostFall」等（只记录发布）
@x86byte 12-18 公开「HostFall」QEMU 虚拟机逃逸链，称可在原版 QEMU 10.2.1 上从客户机逃逸到宿主机并在宿主机执行代码；其中文说明称组合了 usb-ccid 越界读与 virtio-gpu 相关问题等。dbugs 收录了 CVE-2026-18204 与 CVE-2026-144214 的相关记录。另有 @dildog 称 CVE-2026-123071 与 CVE-2026-144984 组合可完全攻陷 QEMU 宿主机。运行 QEMU／KVM 的环境应关注上游与发行版的 QEMU 更新。
- X 原帖：https://x.com/x86byte/status/2133730428939075728 、https://x.com/x86byte/status/2133874970379854063 、https://x.com/x86byte/status/2133809668866871679 、https://x.com/dildog/status/2134015748540334147

### 9. 其他漏洞与研究
- **Node.js 26 JSON.parse 内存破坏 CVE-2026-143945（后续）**：Hacktron 发布技术分析，称在一次红队行动中借助 Gemini Titanium 发现该问题，Anthropic 独立报告了同一漏洞；建议运行 Node.js 26 的用户升级到 26.15.1 或更高并重启进程。nday.land 12-18 记为 +PAT，近 7 天有 4 位研究者讨论。文章：https://www.hacktron.ai/blog/node-json-parse-to-rce ；X：https://x.com/S1r1u5_/status/2133820970611962030 、https://x.com/ptdbugs/status/2133917864331489678 ；nday.land（页面 403）：https://www.nday.land/vuln/CVE-2026-143945
- **Apache Tomcat Tribes 未授权 RCE CVE-2026-34486**：Striga 称 2 月修复 Tomcat 集群加密中的填充预言问题后，一行改动使加密层从失败即关闭变为失败即放行，从而可对集群成员未授权远程代码执行。Striga 称已有公开 PoC。文章：https://www.striga.ai/research/tomcat-tribes-unauth-rce ；X：https://x.com/cyb3rops/status/2133819843636084788
- **Vite 开发服务器 RCE CVE-2026-140097（在野）**：Lupovis 称其传感器从 11-15 起就观察到该漏洞被利用，比 CVE 编号发布早 15 天，11-18 起观察到植入后门，后门用于窃取 Claude、Codex 与云凭据；补丁不能吊销已泄露的凭据。文章：https://www.lupovis.io/blog/vite-cve-2026-140097-backdoor-two-weeks-before-cve ；X：https://x.com/jarkafterdark/status/2133937363831099544
- **F5 BIG-IP APM CVE-2026-145717**：X 帖称 APM 启用且虚拟服务器配置 VDI 配置文件时，存在未认证 Tcl 求值注入，注入的 Tcl 在 TMM 中运行；dbugs 称已有公开 PoC／exploit。X：https://x.com/Dinosn/status/2133774826217013296 、https://x.com/ptdbugs/status/2133864980852187510 ；dbugs：https://dbu.gs/vulnerability/PT-2026-175414
- **HestiaCP CVE-2026-154143（CVSS 9.9）**：The Hacker Wire 称 Web Domain Proxy（≤1.10.5）未过滤参数，导致远程操作系统命令注入，exploit 已公开；建议限制面板访问并尽快修补。https://www.thehackerwire.com/vulnerability/CVE-2026-154143/ ；X：https://x.com/TheHackerWire/status/2134023395717054670
- **Keycloak CVE-2026-127227**：身份代理流程中可重复使用的登录后状态导致账户接管。X：https://x.com/N3mes1s/status/2133975641477488661 ；复现页：https://www.pruva.dev/reproductions/REPRO-2026-00445
- **Linux 内核 chroot 逃逸 CVE-2026-146170**：X 帖描述通过加入用户命名空间获得能力集，进而借助二次 chroot 逃逸。X：https://x.com/N3mes1s/status/2134056216695280105
- **Project Zero：Linux TCP 竞态 CVE-2026-98432**：介绍除多路径 TCP 外，通过接收端扩展（RSS）与 IP 分片的交互也能触发同一连接上的并发处理，目的是推动更完整的修复。https://projectzero.google/2026/12/linux-ip-concurrency.html
- **Immich 3.4.3 安全更新（蓝点网 156149）**：开源自托管相册 Immich 修复其使用的 ExifTool 组件漏洞，上传特制文件可能触发远程代码执行；稳定版应升级到 v3.4.3 或更高，4.0 RC 用户可升级到 v4.0.0-rc.3。https://www.landian.news/archives/156149.html
- **macOS 27.2 钥匙串问题（后续）**：patrickwardle 澄清其演示了导出系统钥匙串与用户钥匙串，没有分配 CVE；「没有公开 exploit 不代表没有 exploit」。X：https://x.com/patrickwardle/status/2134055683620471270
- **MikeOSS：伪造 .docx 滥用 LibreOffice CVE-2026-63278 窃取已保存的 AI API 密钥**（X 帖描述）。X：https://x.com/N3mes1s/status/2133838749138031078
- **NemesIIS CVE-2026-142748**：X 帖称已出现蠕虫，作者更新了 SCCM／IIS 验证工具以加入蠕虫检查（只记录工具更新）。X：https://x.com/jessefmoore/status/2133710032219017271 ；GitHub：https://github.com/NCBrady/NemesIIS

## 工具与 GitHub 发布

### 1. NVIDIA SkillSpector：AI agent 技能安全扫描器
GitHub 仓库说明：用于在安装前扫描 AI agent 技能的安全扫描器，检测 Claude Code、Codex 与 MCP 技能中的漏洞、恶意模式、安全风险、提示注入、数据外泄与供应链风险。X 帖提到其发布与 Bloom Security 关于 agent 技能供应链的研究同期。
- X 原帖：https://x.com/SaifuddinAmri/status/2133824836732420480
- GitHub：https://github.com/NVIDIA/SkillSpector

### 2. betterleaks：泄露密钥扫描
仓库说明为「Find leaked secrets everywhere」；Dinosn 转发，获 439 赞。
- X 原帖：https://x.com/Dinosn/status/2133782964886540483
- GitHub：https://github.com/betterleaks/betterleaks

### 3. SpecterOps Manticore：构建安全工具的 Go 库
podalirius_ 发布的开源、跨平台 Go 库，用于构建进攻与防御安全工具，高层客户端与对协议行为的细粒度控制并存。另一帖称其从 RFC 出发实现 SMB1/2/3、LDAP、Kerberos v5 与 DCE/RPC。
- X 原帖：https://x.com/podalirius_/status/2133829006780776789 、https://x.com/podalirius_/status/2133849020502098166
- 文章：https://specterops.io/blog/2026/12/17/introducing-manticore-a-go-library-for-building-security-tools/

### 4. BloodHound 生态采集器：CAPHound 与 AdoHound
mnemonic 发布 CAPHound，解析 Microsoft Entra ID 条件访问策略（CAP），并在 BloodHound／OpenGraph 中图形化展示，用于找出策略缺口。AdoHound 是面向 Azure DevOps 的 BloodHound OpenGraph 采集器，把组织结构和权限映射为可导航的攻击路径图。
- X 原帖：https://x.com/maxime_tz/status/2133859811766800792 、https://x.com/ipurple/status/2133986905133850759
- 文章：https://www.mnemonic.io/resources/blog/caphound-entra-id-conditional-access-policies-in-bloodhound/
- GitHub：https://github.com/chryzsh/CAPHound 、https://github.com/8erg/adohound

### 5. 取证与 AI 使用记录：incognito2timeline、aitopsy
incognito2timeline 用于从 Discord、explorer 与 Chrome 等留下的痕迹重建无痕浏览时间线；作者称从 Discord 进程中恢复了 Chrome 无痕浏览记录。aitopsy 是本地的推理与编码「飞行记录仪」，记录 AI 会话中何时做了什么，并可通过删除会话等演示核对 agent 声称与实际操作是否一致。
- X 原帖：https://x.com/cyb3rops/status/2133812801839796503 、https://x.com/Jean_Maes_1994/status/2134017481199222863
- GitHub：https://github.com/inversecos/incognito2timeline 、https://github.com/jfmaes/aitopsy
- 文章：https://jfmaes.me/blog/aitopsy-your-ai-chat-history-is-a-crime-scene/

### 6. 研究：Windows「Driver Hot-Swap」（Driver Proxy）
33y0re 分析 Windows 中一个允许 Secure Kernel 与 NT 在线热替换驱动的新特性；该特性在 Windows 中实际处于禁用状态（Secure Call 处理函数未实现），据线索目前只用于 Azure 宿主系统，但代码存在于 Windows 中，可做静态分析。
- X 原帖：https://x.com/33y0re/status/2133967289305141702
- 文章：https://connormcgarr.github.io/driver-hot-swap/
- GitHub：https://github.com/connormcgarr/DriverHotSwap_Example

### 7. 其他工具
- **Locksmith**：审计 AD CS 的工具（locksmith 与 locksmith2）。X：https://x.com/PyroTek3/status/2133971507676164448 ；GitHub：https://github.com/jakehildreth/locksmith 、https://github.com/jakehildreth/locksmith2
- **Microsoft agensh**：去中心化、可扩展的多智能体 harness。X：https://x.com/Dinosn/status/2133786164339593715 ；GitHub：https://github.com/microsoft/agensh
- **Hunt.io：狩猎已知与未知的 AI 进攻框架**（防御向实战指南）。文章：https://hunt.io/blog/hunting-ai-offensive-frameworks
- **Thinkst：用提示注入让 ARTEX 自行关闭**（防御研究）。文章：https://blog.thinkst.com/2026/12/ask-artex-to-shut-itself-down.html ；X：https://x.com/thesaaii/status/2133857173533053022
- **NemesIIS 验证工具更新**（见 CVE 节第 9 条）：https://github.com/NCBrady/NemesIIS
- **进攻向开源（只记录发布）**：1Root v2.0 组合两个 Linux 内核释放后使用漏洞（CVE-2026-98260、CVE-2026-99491）在部分三星 Galaxy 设备上提权到 root。X：https://x.com/DarkWebInformer/status/2134032817579606282 ；GitHub：https://github.com/jonrazta89/1Root-S26

XFeed 开源、APP喵、O站、资源雷达本期高信号均为 0；蓝点网高信号条目（Immich）并入 CVE 节第 9 条。

## APT / Malware 分析

### 1. Elastic：Rust 后门 SUOMIRAT 经 KongTuke 与 ClickFix 投放，带蠕虫模块
Elastic Security Labs Threat Command 12-18 披露 SUOMIRAT，一种新的 Rust 后门，通过流量分发系统 KongTuke 投放的 ClickFix 社工诱饵传播，活动编号 REF1732。Unit 42 8 月曾发布该家族早期版本的指标；此后该家族新增蠕虫模块、持久化管理框架与 Node.js 监控组件。SUOMIRAT 以恶意加载 DLL 形式投放，由其解密、解压并手动映射后续组件。IoC 见 IoC 节。
- X 原帖：https://x.com/elasticseclabs/status/2133956329882435617
- 文章：https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke

### 2. Unit 42：ClickFix 滥用 Unicode msiexec 参数，经恶意 MSI 投放 Node.js 后门
Unit 42 12-18 披露 12 月观察到的一次 ClickFix 入侵，投放的是演进后的 Azure30 Node.js 后门。被入侵网站可能注入来自 keywordstatic[.]com 的脚本，诱导用户在 Windows「运行」中粘贴命令；命令在 `/package` 中使用 Unicode 修饰字母并带 `-Q`，以规避字符串规则。MSI 冒充某热门视频会议程序的 64 位安装程序，在 %LOCALAPPDATA% 下释放捆绑的 Node.js 运行时，再用 tar.exe 解包 .pak 文件，并通过 HKCU Run 启动 HostRuntime89.vbs 实现持久化；沙箱中观察到在 TCP/443 上使用明文 HTTP 请求 /api/agent/script。Node.js 链在一家机构得到确认，另一家看到相同的 Unicode msiexec 命令写法。
- X 原帖：https://x.com/Unit42_Intel/status/2134007046160662579 、https://x.com/Teach2Breach/status/2134055551135068413
- 文章：https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-18-ClickFix-pushes-malicious-MSI-for-Node_js-backdoor.txt

### 3. ANY.RUN：EtherSnake 后门可在 NemesIIS 修补后继续存活
ANY.RUN 12-17：NemesIIS（CVE-2026-142748）是 .NET Framework 上 ASP.NET 的严重漏洞，微软 12-8 已修补，但此前被入侵的 IIS 服务器上攻击者可能留下了 EtherSnake 后门。ANY.RUN 分析 100 份沙箱记录后确认 EtherSnake；代码分析显示 10 月版本的 274 行中有 265 行在 12 月植入物中顺序一致。新证据显示其与 EtherRAT 可能有关联：11 月的 Python 版本与此前关联 EtherRAT 的 Node.js 样本共用一个以太坊合约与钱包。以太坊交易记录显示，操作者在首次登记后 3 小时 47 分钟内更换了 C2 地址。已修补的服务器仍应排查后门痕迹。
- X 原帖：https://x.com/Teach2Breach/status/2134049435210613211
- 文章：https://any.run/cybersecurity-blog/nemesiis-ethersnake-backdoor/

### 4. Mimecast：伪装 Docusign 的钓鱼诱导安装已签名的 N-able 远程监控工具
Mimecast 12-17：一场 40 万封以上邮件的 Docusign 主题钓鱼活动，用伪造的滑块验证诱导收件人安装真实、已签名的 N-able 远程监控（RMM）代理，攻击者借此获得远程访问。邮件之后的每一阶段都运行在可信基础设施上，包括 Google 跳转、Google Cloud Storage 页面与厂商签名的安装程序，无需漏洞或自研恶意软件。建议维护 RMM 工具白名单，对名单外的安装告警。
- 文章：https://www.mimecast.com/resources/threat-intelligence/docusign-slider-phishing/

### 5. AI 驱动的攻击与恶意软件
- **ARTEX**：多个 X 账号称一名讲中文的威胁行为者使用 ARTEX AI 框架，在不到 13 小时内攻陷 65 个美国政府机构的 81 台服务器，另有针对加密货币支付域名的活动；相关 SentinelOne 页面返回 429，未能核对原文。X：https://x.com/babacryptoio/status/2133841961819967974 、https://x.com/thisisksa/status/2133848424638542061
- **针对 AI 分析器的提示注入恶意软件**：X 帖称一个可疑 .NET 样本中含有专门用于操纵 AI 模型与自动化恶意软件扫描器的指令。X：https://x.com/QCXINT_/status/2133844753615814869
- **CryRaster**：Teach2Breach 称发现一个四阶段恶意软件，载荷藏在 SVG 元数据中，解密器与加载器分散在 3 个 npm 包中；最终从 Cloudflare 背后的 C2 获取 RAT。X：https://x.com/Teach2Breach/status/2134047240075255837
- **Agent 技能供应链**：X 帖转述 Bloom Security 的「skill rotsquatting」研究，过时 agent 技能引用的项目被删除或改名后，名称可能被他人占用。X：https://x.com/ItakGol/status/2133917179951104125

### 6. 数据泄露（官方确认）
- **OhioHealth**：12-18 表示正在向约 300 万名患者、医生与高级执业人员寄送通知，其个人信息在 2026 年 7 月 20～24 日被未授权者访问并复制，可能包括姓名、出生日期、社会安全号、医疗服务提供者姓名与病历号；提供免费信用监控与身份保护。官方：https://newsroom.ohiohealth.com/ohiohealth-takes-steps-to-protect-individuals-following-data-security-incident/ ；X：https://x.com/DailyDarkWeb/status/2134009443222262239
- **Renfe Viajeros（西班牙）**：官方通知称 12-14 发现第三方未授权访问部分企业系统，调查显示事件始于 12-11，已确认 12-13 注册用户信息被外泄，包括邮箱、电话与经哈希处理的密码等。官方：https://www.renfe.com/es/es/ayuda/notificacion-personas-afectadas ；X：https://x.com/DailyDarkWeb/status/2134054344765161762
- **Konami Style（日本）**：X 帖称 Konami 确认 12-16 第三方未授权访问其网店，约 224 万条客户注册记录与 600 万条发货交易记录可能受影响。X：https://x.com/H4ckmanac/status/2133850546092060901
- **Payments Japan Association（日本）**：X 帖称该协会确认 12-8 攻击者利用 Myna Points 项目门户的访问控制不当，暴露 65,139 条个人信息记录。X：https://x.com/H4ckmanac/status/2133945813726265782
- **PAL CLOSET（日本）**：X 帖称攻击者利用网站漏洞窃取约 960 万个会员账户，含哈希密码与 408 万条订单记录，无银行卡数据（帖子时间为 12-17 23:02 UTC）。X：https://x.com/AsymilinkMeta/status/2133699262361866394

### 7. 勒索与泄露声称（均未经验证）
- Naver 4200 万条用户记录被声称以 1 万美元出售：https://x.com/DailyDarkWeb/status/2133936054356885687 、https://x.com/MonThreat/status/2134013839821930820
- Bouygues Telecom 约 600 万条法国 IBAN 记录被声称出售：https://x.com/DailyDarkWeb/status/2133915937686360456
- Alduin 声称持有 Carlsberg Polska 约 22.2 万条 B2B 客户记录：https://x.com/DailyDarkWeb/status/2134024706579632598
- Tempest 将菲律宾 Mercury Drug 列入泄露站：https://x.com/DailyDarkWeb/status/2134058283266662837
- HYFLOCK 声称入侵西班牙国际发展合作署（AECID）驻萨尔瓦多办公室：https://x.com/H4ckmanac/status/2133854721114808638
- Meduza Locker 开始公布声称窃自 Ibercaja Banco 的数据：https://x.com/H4ckmanac/status/2133875197795053701
- The Gentlemen 声称入侵 ICP 并窃取 700 GB 数据：https://x.com/H4ckmanac/status/2133857224875262214
- Gala 以太坊跨链桥疑似被攻击，损失超过 530 万美元（尚无官方声明）：https://x.com/LinkWithMario/status/2134059155962953737

### 8. 其他威胁动态
- **Silver Fox／ValleyRAT**：X 帖转述 Kaspersky 研究，称 Silver Fox 通过伪装成紧急采购订单的 Telegram 消息投放 ValleyRAT，并向东欧扩展。X：https://x.com/BadgerSignalHQ/status/2133783550264770959
- **HashWhisker**：Recorded Future 分析的新型 Windows RAT，支持 22 条命令。X：https://x.com/rst_cloud/status/2133875214295417133 ；文章：https://www.recordedfuture.com/research/hashwhisker-windows-rat-analysis
- **Azure 12-13～14 大范围故障**：微软称由内部安全扫描触发，暴露了 Host Agent 中一个休眠缺陷；未发现恶意活动或未授权访问迹象。https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage/
- **1Password／Citizen Lab（中文后续）**：蓝点网 156155 转述 1Password 攻击细节（虚假招聘钓鱼），156153 转述 Citizen Lab 披露的微信零点击攻击链，均为 12-17 期已报内容的中文佐证。https://www.landian.news/archives/156155.html 、https://www.landian.news/archives/156153.html

## SecureFlow 信息流精选

### community
- **先知社区 93710**：Git LFS .lfsconfig 伪装键绕过：恶意仓库一次 clone 即执行任意命令（CVE-2026-105803 复现）。文章分析 git-lfs 对 .lfsconfig 安全键的判定与下游取值正则之间的不一致，并对 v3.8.1 的官方修复逐行解读；升级到 git-lfs 3.8.1 或更高。—— https://xz.aliyun.com/news/93710
- **先知社区 93711**：Windows PPL 缺陷深度探究，普通用户为何能挂起 EDR 进程。—— https://xz.aliyun.com/news/93711
- **Seebug Paper 3550**：SPOT：特征存在性引导的医疗数据梯度反演攻击（原文页面本次返回 521，未能读取正文，标题来自 SecureFlow）。—— https://paper.seebug.org/3550

### blog
- **ZDI-26-1285**：Apache Pinot create 方法反序列化不可信数据远程代码执行，CVE-2026-138348，CVSS 8.8，需认证；Apache 已发布更新。—— https://www.zerodayinitiative.com/advisories/ZDI-26-1285/

### BugBounty
- **HackerOne**：HEY PDF preview reaches Type3 glyph heap overwrite。—— https://hackerone.com/reports/3939400
- **HackerOne**：Unsigned click logging allows click forgery in delivery。—— https://hackerone.com/reports/4324512
- **HackerOne**：Client IP address spoofing via X-Forwarded-For in delivery。—— https://hackerone.com/reports/4248968
- **HackerOne**：Transifex reference resolution re-walks the section tree per substitution: ~49 s CPU per authenticated request from a single 1 MiB `.tx/config`。—— https://hackerone.com/reports/4213266

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **19** 条（其中 security 类 0 条），Latent Space 新简报 **1** 篇，合计 **20** 条。Latent Space 新简报介绍 Anthropic 的 Claude Conjectures：由大量 Claude agent 从 230 万条线索中整理出数百条研究猜想，并提供最高 1 亿美元资助供研究者验证。安全相关方面，GitHub AI Scan 新增对弱密码学和后量子迁移前需复核的经典密码学的代码扫描告警（公开预览）。编码工具方面，Claude Code 2.1.353 让来自 MCP 服务器的技能正式可用，Claude MCP 连接器的工具现在可以返回图像，Codex CLI 0.179.0 增加专注模式。模型方面，Google 发布高吞吐模型 Gemini Helium 并进入 GitHub Copilot，OpenAI 的 GPT-Live-1.2 语音模型可读取摄像头画面。

**Latent Space（来源：Latent Space）**
- **[AINews] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads**（12-18 03:39 GMT）：从 230 万条线索收敛到 270 条猜想，其中仅遗传密码相关就有 44 条；简报称 24 小时内一个未发布的 Model 7 agent 产生的高评分线索多于 100 个 Opus 5.5 agent；资助申请由 Claude 辅助审核，Anthropic 科学家依据研究严谨性、可行性、团队专长与生物安全等因素决定。https://latent.space/p/ainews-claude-conjectures/

**安全相关（AI/TLDR 未标 security，按内容列出）**
- **GitHub AI Scan — alerts for weak and pre-quantum cryptography**：新增两类代码扫描告警，已启用 AI Scan 的仓库默认开启；GitHub 称告警是起点，不是完整的密码学清单或合规评估。https://ai-tldr.dev/releases/github-ai-scan-crypto-pqc-alerts/ ；官方更新日志：https://blog.github.com/changelog/ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/
- 交叉：LiteLLM Proxy 严重漏洞（CVE 节第 6 条，https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html ）；OMP 解析器缺陷（CVE 节第 7 条，https://threat.exposed/quoted-text-as-tool-calls-in-oh-my-pi ）；NVIDIA SkillSpector（工具节第 1 条，https://github.com/NVIDIA/SkillSpector ）。

**模型**
- **Gemini Helium**：Google 的高吞吐模型，取代 Gemini 4 Hydrogen。https://ai-tldr.dev/releases/google-gemini-helium/
- **Gemini Helium in GitHub Copilot**：在模型选择器中正式可用。https://ai-tldr.dev/releases/github-copilot-gemini-helium/
- **GPT-Live-1.2**：OpenAI 语音模型现在可通过摄像头「看」。https://ai-tldr.dev/releases/openai-gpt-live-1-2/
- **Inkling Interaction**：Thinking Machines 的实时语音与视频模型。https://ai-tldr.dev/releases/thinking-machines-inkling-interaction/
- **Rattle**：Anthropic 的类 Rust 语言，证明可下推到机器码。https://ai-tldr.dev/releases/anthropic-rattle-language/

**工具与开源仓库**
- **Claude Code 2.1.353**：来自 MCP 服务器的技能正式可用。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-353/
- **Claude MCP connector**：工具现在可以返回图像。https://ai-tldr.dev/releases/anthropic-mcp-connector-tool-images/
- **Codex CLI 0.179.0**：专注模式、Vim 风格记录复制等。https://ai-tldr.dev/releases/openai-codex-cli-0-179/
- **ChatGPT for Marketing**：用自有工具运行营销活动的插件。https://ai-tldr.dev/releases/openai-chatgpt-for-marketing/
- **Mojo 1.3**：枚举、联合类型与更快的 MAX 模型构建。https://ai-tldr.dev/releases/modular-mojo-1-3/
- **Hugging Face Tokenizers 1.0**：编码速度最高比 0.23 快 50 倍。https://ai-tldr.dev/releases/huggingface-tokenizers-1-0/
- **Cinetic 3.0**：让编码 agent 制作发布动画的动效设计技能。https://ai-tldr.dev/releases/leonxlnx-cinetic-3-0/
- **SmolSwarm**：单张 GPU 上运行的 9B agent 集群。https://ai-tldr.dev/releases/sam-witteveen-smolswarm-9b-dec18/
- **Dive Makeup**：OpenAI Skydive 的开源 Go 替代。https://ai-tldr.dev/releases/web-casa-divemakeup/

**研究与应用展示**
- **Lies, Damned Lies, and AI Benchmarks**：Hamel Husain 建议在信任基准前先阅读执行记录。https://ai-tldr.dev/releases/hamel-husain-lies-damned-lies-ai-benchmarks/
- **ChatGPT dots on Apple Watch**：在手腕上给 dot 发消息和打电话。https://ai-tldr.dev/releases/openai-chatgpt-dot-apple-watch/
- **The Wisdom Table**：一位 80 岁用户用 Claude 搭建的 AI 智者议事会（showcase）。https://ai-tldr.dev/releases/pmandelstein-wisdom-table/

**低信号（只计数）**：video 1 条（Meta Muse Video 2）。

- 订阅源：https://ai-tldr.dev/feed.xml ；Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 可正常拉取（60 条），但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，本窗口新条目 **0**。

与 agent 相关、但来自其他信源的动态（已在前文展开，此处仅交叉提示）：oh-my-pi 解析器把被引用文本当作工具调用执行（CVE 节第 7 条，https://threat.exposed/quoted-text-as-tool-calls-in-oh-my-pi ）；LiteLLM Proxy 管理接管与密钥窃取（CVE 节第 6 条，https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html ）；NVIDIA SkillSpector 扫描 agent 技能（工具节第 1 条，https://github.com/NVIDIA/SkillSpector ）；aitopsy 记录 AI 推理与编码会话（工具节第 5 条，https://github.com/jfmaes/aitopsy ）；Microsoft agensh 多智能体 harness（工具节第 7 条，https://github.com/microsoft/agensh ）；MLCommons 发布 Agentic Security 1.0，用于测试 agent 系统抵御提示注入（https://mlcommons.org/2026/12/agentic-security-1-0-launch/ ，X：https://x.com/Emerson1948884/status/2133706511461269842 ）；Datadog AI Research 的 Bound 将 AI agent 与形式化方法结合，报告在 FastMCP、LiteLLM 与 Datadog Agent 中发现的问题（X：https://x.com/Frichette_n/status/2133991591488405700 ）。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **SUOMIRAT（Elastic Security Labs，原文照抄）**：
  - SHA-256（vclimg370.bpl）：2e6d1fbb7b63f4f284931d61a4fe8d7ca796812d14350289e5cab82e9862b48f 、8232e7c54717dd64532a0942a2e16d59c9713ba73ad4028922b039527515d0b1 、182464195b349309998c3eb07ae16e5fcaa12867f16089c6d946880c9a3ea87c 、ed3c5de5a9a9a3082b3e66d3138e866d26435b3a9eb518ebc05d4242ea77cfa0
  - SHA-256（批处理文件）：cc35a8c69dec2140c8df50c95ba3b0faa2b83e794846c067265f619966086372 、84b732858159de26ba44b079870cdea0e90583c0165e85a840108ec8039ed775 、101415ccdb892b1d2b567fc719afc063f7844ca517a919a2452989b74f138b1e 、0a24f3799389010ffe3dccbca13fa9d4a91c429d1e7db5f25a9293263d546dc5 、aa0507d4629f1d74a13bc9b78d486322b9ede87c48d925bff6c4044589e8d43a 、0fa6f0913269fa1390ec1ee288d023b336c2d87ba0b1c06cc5806ae39931ed81
  - SHA-256（KongTuke JavaScript loader）：8b2658a47e119be434d91ef43784de82426265541f871adf2d28f03a1f3418ce
  - C2 域名：cdnbox7258[.]com 、syncjob4080[.]com 、webupdate6281[.]net 、authmail8781[.]net
  - 来源：https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke
- **ClickFix／Azure30 Node.js 后门（Unit 42，原文照抄）**：
  - SHA-256：02b2d470e1bd063d57603501d393c77ea8c5a4d3d68c974a13181d84798e3d1c （MSI 文件 ms-calidion.msi）、077fa18cc808a5e96b2e0e4e0632b99048c8881ca2bc2e4c8ab7f47952154001 （Node.js 解包脚本 TanSlate.js）、4579c1a6d7edca7701bfa562d3b6184d76bf0a3ed1a9e981cd4320f83c24480c （VBScript 启动器 HostRuntime89.vbs）
  - 域名：fitrecorscs[.]help （MSI 投放）、fltrecorscs[.]help （后门 C2）、oconlrol[.]help （同一 IP 上的相关 MSI 投放域名）、farecosdc[.]help （相关 ClickFix 投放域名）、keywordstatic[.]com （ClickFix 注入脚本主机）
  - IP：96.62.217[.]74 （C2，fltrecorscs[.]help，TCP/443）、96.62.217[.]75 （投放服务器，fitrecorscs[.]help 与 oconlrol[.]help）
  - 来源：https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-18-ClickFix-pushes-malicious-MSI-for-Node_js-backdoor.txt
- **FortiWeb CVE-2026-142383 在野利用 IoC（Fortinet FG-IR-26-280，原文照抄）**：
  - IP：23.165.56.137 、45.148.124.127 、144.124.230.104 、116.202.171.167 、179.184.27.8
  - 来源：https://fortiguard.fortinet.com/psirt/FG-IR-26-280
- 其余条目：未见公开 IoC，或未逐项核对，未收录。

## LWiS 固定信源（每日交叉，不替代 X Latest）

- X List（只读）: https://x.com/i/lists/1239330068461244424 （3 屏，去重 286，窗内 234，第 3 屏回溯到 12-17 18:26 UTC）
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

- X CVE 组 Latest：`(CVE OR POC OR exploit OR 0day) -is:retweet`，start_time 2026-12-17T23:00:00Z，三页 25＋25＋25 条，仅覆盖 12-18 22:44～22:57 UTC；relevancy 补搜 25＋25 条、英文 relevancy 25 条、厂商补搜 25 条、泄露补搜 25＋25 条
- X 工具组 Latest：`github.com (C2 OR "red team" OR nuclei) -is:retweet`，3 条；发布相关度补搜 8 条
- X 威胁组 Latest：`("malware analysis" OR "threat report" OR "threat actor") -is:retweet`，十页共 243 条，回溯到 12-17 23:04 UTC；relevancy 补搜 25 条；供应链／AI agent 补搜 25 条
- X LWiS List：https://x.com/i/lists/1239330068461244424 （只读列表接口 3 屏，去重 286，窗内 234，第 3 屏回溯到 12-17 18:26 UTC）
- SecureFlow：https://secureflow.scope-sentry.top/all （sf:id 未见 32）、https://secureflow.scope-sentry.top/community （新 6）、https://secureflow.scope-sentry.top/blog （新 1）
- pwn.watch：https://pwn.watch/feed.xml （新 0）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （24h 新 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1861 条，12-18 新增 10）
- nday.land：https://www.nday.land/?since=48h （2 页，新 22）；https://www.nday.land/discussed
- XFeed：https://xfeed.ai/data.json （Cloudflare 403，新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，约 343 分钟，高信号 0）
- Latent Space：https://latent.space/feeds/news.xml （新 1）
- APP喵：https://www.appmiu.com/feed （https://www.appmiu.com/ ，新 0，高信号 0）
- O站：https://openorigin.link/feed.xml 及 feed.xml?section=1、2、3、5、6、9、10、11、12（首页 https://openorigin.link/ ；合并 311 帖，窗内未见 68，高信号 0）
- 蓝点网：https://www.landian.news/feed （直连被断开，经出站代理 200；20 条，12-17 06:30～12-18 09:00 UTC），补充 https://www.landian.news/tech/security/feed ；高信号 1
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 19／security 0）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新为第 424 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html （留待周六 12-19 期）

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-18-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-18-x-security-digest.md`（本期执行方未拷贝到本机，由上游完成）。  
**验收结果**：采集通过（X Latest 搜索与 LWiS List 均只读完成、无失败，LWiS 第 3 屏回溯到 12-17 18:26 UTC，覆盖完整窗口；CVE 组 Latest 三页只回溯约 12 分钟，已用 relevancy 补搜覆盖窗口；威胁组 Latest 十页回溯到 12-17 23:04 UTC；XFeed data.json 直连与经代理均为 Cloudflare 403，AI/TLDR 条目页、nday 漏洞页、tl;dr sec 为 403，Seebug Paper 页面返回 521，均已用订阅源、WebFetch 或 SecureFlow 标题核对或注明；蓝点网直连被断开，经出站代理 200；资源雷达首次连接被断开，重试后直连 200；O站 10 个请求均 200，站点地图中 2 个未出现在 RSS 的帖子已核对为低信号；XFeed／APP喵／O站／资源雷达高信号 0 不计失败，蓝点网高信号 1）；核验链接通过（报告 183 个去重 URL：75 个 X 帖子链接全部 200；非 X 链接中直接 200 的 80 个（含 ZDI 与周刊链接改为 https 后 200）；5 个蓝点网地址直连被断开，经出站代理 200；18 个 AI/TLDR 条目页、1 个 nday 漏洞页、XFeed data.json、tl;dr sec 为 403，保留并注明（AI/TLDR 条目链接均出自当日订阅源，GitHub AI Scan 正文已用 WebFetch 核对）；Seebug Paper 页面返回 521，已注明；无 404；报告中无 t.co 短链；引用的 X 帖子除 Unit 42 原帖外均在已落盘的 X 采集结果中且作者与 URL 用户名一致，Unit 42 原帖 id 出现在 LWiS 转推引用与 Unit 42 原文的参考列表中）；成稿通过（10 个小节齐全，无空节；本期为周五，且 12-12 周六期已收录第 423 期周刊，不加周刊节，第 424 期留待周六 12-19 期；IoC 小节含 SUOMIRAT、Unit 42 ClickFix 与 FortiWeb 在野利用 IoC，按来源原样抄录；无利用代码、payload 或 PoC 步骤，公开 exploit／PoC 只写「已有公开 exploit／PoC」并附 ExploitGrid 或项目页面链接；已与 state.json 的 seen_ids 去重）；box 落盘与 state.json 更新结果见交付说明。
