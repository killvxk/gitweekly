# X 安全情报晚报 · 2026-12-14（周一）

> 报告时间：2026-12-14 约 20:00（America/Santiago，周一），即 2026-12-15 约 07:00（香港时间）。非 X 信源采集于 2026-12-14 22:52～22:58 UTC（香港 12-15 06:52～06:58），X 只读采集约 22:55～23:05 UTC。
> **覆盖时长**：X 只读窗口为 2026-12-13 23:00 UTC 到 12-14 约 22:54 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet）25 条只覆盖 12-14 22:51:26～22:53:50 UTC（约 2.5 分钟，被 “POC” 口语与无关内容刷屏）；第二页 25 条（22:46～22:51 UTC）、第三页 25 条（22:42～22:46 UTC），Latest 三页合计只回溯约 11 分钟。补搜：同查询 relevancy 25 条（12-14 00:19～21:04 UTC）；英文限定 relevancy 25 条（00:19～22:04 UTC）；厂商相关度补搜（IIS／NemesIIS／IIS2Bleed／Exchange／Fortinet／FortiWeb／TeamCity／Vite／GitLab／Citrix／NetScaler／Ollama／Dropbear）25 条（12-13 23:31～12-14 21:51 UTC）；泄露／勒索／在野利用相关度补搜 25 条（02:03～21:47 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **3** 条（12-14 11:07～20:00 UTC），relevancy 3 条（同上）；安全工具发布相关度补搜 25 条（12-13 23:23～12-14 21:41 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 25 条（12-14 21:32～22:53 UTC）＋第二页 24 条（20:36～21:31 UTC）＋第三页 25 条（19:48～20:35 UTC）；威胁相关度补搜 25 条（00:23～21:47 UTC）；供应链／AI agent 安全相关度补搜 25 条（00:26～19:32 UTC）。
> - LWiS List 使用只读列表接口连续 3 屏（95、97、97 条），去重 **289** 条，窗内 **220** 条（原创 86、转推 86、回复 26、引用 22）；第 3 屏已回溯到 12-13 12:56 UTC，越过窗口起点。
> - 已落盘的 X 结果合并去重 **600** 条，窗内 **531** 条（全部不在 seen_ids）；关键词过滤后安全相关 **377** 条进入人工筛选。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，sf:id 未见 **5** 条，其中 3 条原文链接已以 sfl: 收录（上期已报的 HackerOne ImpressCMS、37signals ID、InfoSec Write-ups CVE-2025-29927），**本期新内容 2 条**（Seebug Paper 车载以太网 DoIP 研究、奇安信攻防社区 better-auth 分析）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，其余 6 个源均 200，合计 600 条，新条目 **2**（奇安信攻防社区、Seebug Paper，均与 all 重复）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 跳过，其余 11 个源均 200，合计 370 条，7 天窗口新条目 **0**。
> pwn.watch 订阅源已拉取（XML／JSON 均 200；50 条），lastBuildDate 为 Sun, 13 Dec 2026 09:00:00 GMT（源站时区标注问题与前几日相同），最新条目仍为上期已见的 OpenShift OLMv0 提权，本窗口新条目 **0**。ExploitGrid exploits 与 KEV 期限均 200：exploits 列表 100 条，48 小时内未见 egx id 的 **53** 条，时间为 2026-12-12 23:18～12-13 19:08 UTC，**24 小时窗口内新条目 0**；其中 NemesIIS CVE-2026-142748 相关 11 条、IIS2Bleed CVE-2026-145705 相关 3 条、IIS CVE-2026-105519 相关 2 条。KEV 期限列出 12-14 到期的 Vite CVE-2026-140097，以及 12-23／12-24 到期的 WhatsApp、F5 AI Guardrails、PAN-OS 等。**CISA 官方 KEV 目录 1826 条**（catalogVersion 2026.12.11，dateReleased 2026-12-11T20:18:40Z），最新 dateAdded 仍为 2026-12-11，本窗口无新增。
> nday.land「Just moved」（?since=48h）已拉 1 页（无下一页），200，去重后 29 条，不在 seen_ids 的 **17** 条（12-14：+PAT 8 条，含 Flowise CVE-2026-73483、@fastify/static CVE-2026-6410、pREST CVE-2025-58450、open-webui 两条等；+POC 9 条，含 TeamCity CVE-2026-136858、OnlyOffice Workspace CVE-2026-142119、Ollama CVE-2026-103663、CRMEB CVE-2026-146604 等）；窗口外置顶 8 条只计数。另扫一眼 https://www.nday.land/discussed ：近 7 天研究者讨论最多的仍是 NemesIIS CVE-2026-142748（61 人）。
> XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer（https://xfeed.ai/?kind=opensource）后仍为 **Cloudflare 403**（挑战页 “Just a moment...”）；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：curl（浏览器 UA）返回 200。快照 **50** 条，时间跨度约 **444 分钟**（2026-12-14 14:48:55～22:12:40 UTC），不能视为已覆盖 24 小时；内容为综合时政、游戏折扣、体育等，自动关键词命中的 1 条为游戏 AI 汉化补丁，人工复核后**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：最新简报仍为 Sat, 12 Dec 2026 04:30:34 GMT（已于 12-12 期收录），本窗口新简报 **0**（本日无新 AI News 简报）。
> APP喵 RSS **200**：/feed 12 条（最新 Sun, 13 Dec 2026 15:12:56 +0000，最早 Tue, 01 Dec 2026 02:47:45 +0000），已覆盖窗口；本窗口未见条目 **1**（46631「101Movies：跨屏网页播放器」，影视类），**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:40、3:40、5:40、6:40、9:3、10:40、11:24、12:40）；按帖子 id 合并后 309 帖，最新 id **1466**（2026-12-14 20:57 UTC）；**合并覆盖下限为 id 1367**（2026-12-13 13:59 UTC），早于窗口起点 12-13 23:00 UTC，已覆盖整个窗口。窗内未见帖子 **37** 条，主体为破限／破甲、账号／资源羊毛、闲聊与求助；开源作品板块 1390「沉浸式翻译扩展破解修改版」、1466／1457 破甲引擎，逆向/安全板块 1420「求大神破解」按规则跳过。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 直连失败（curl 返回 000，TLS 连接被断开），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，最新 Mon, 14 Dec 2026 08:30:00 +0000（16:30 HKT），最早 Sat, 12 Dec 2026 03:30:00 +0000（11:30 HKT），已覆盖 24 小时窗口，无需 ?paged=2；另取安全资讯分类源 20 条（回溯到 12-04）作补充。48 小时内未见条目 **16**（另有 1 条 /download/ 推广跳过），其中安全资讯 **4** 条：155826 Dropbear SSH 私钥泄露（上期已报，作中文佐证）、155822 GitHub 5 月入侵事件更新、155821 iOS Hotd0g 沙箱逃逸、155820 联发科 WiFi 驱动漏洞。**蓝点网 高信号 4 条**。
> AI/TLDR 订阅源 200：本窗口新条目 **16**，其中 **security 类 2**；条目页 403，已用 WebFetch 读到正文。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT（源站已约 7 天未更新），本窗口新条目 **0**。
> **周末周刊**：报告日期为周一。2026-12-12（周六）期已含「周末：阮一峰周刊精选」（第 423 期），2026-12-13（周日）期也未再加；订阅源最新一期仍为第 423 期（ryf 已在 seen_ids）。按规则本期**不加**周刊节（10 个小节）。
> **验收**：见文末「验收结果」。

## 今日摘要

- **NemesIIS（CVE-2026-142748）出现自传播蠕虫，Etherscan 确认部分服务器被入侵**：ESET 12-14 报告发现利用 NemesIIS 的自传播蠕虫「NemesIIS Autohunt」，会扫描互联网上的 IIS／ASP.NET 服务器、利用并回传结果；Etherscan 12-14 06:17 UTC 在状态页披露，复查基础设施后发现部分服务器遭 NemesIIS 与 IIS2Bleed（CVE-2026-145705）利用，正在打补丁并轮换密钥。https://labs.beazley.security/advisories/BSL-A1259 、https://status.etherscan.io/incidents/q6ybsk24b2rw
- **Vite CVE-2026-140097 出现第二个后门工具包**：Lupovis 报告 12-12 起新工具包在暴露的 Vite 开发服务器里挂载隐藏的 /_sw_rpc 端点，优先窃取 Claude Code、Codex、Antigravity／Gemini CLI 凭据；KEV 期限 12-14。修复版本 6.4.6／7.3.8／8.1.7／8.2.5／8.3.7。https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity
- **Apple 发布 iOS／iPadOS／macOS 27.3 等更新**（研究者统计今日 Apple 安全更新共修补 344 个 CVE；日本研究者汇总称 iOS 27.3 一项就有 137 个 CVE）；iOS 沙箱逃逸 Hotd0g（影响 iOS 15.0～27.3 RC，无 CVE）仍未见官方修复说明。https://support.apple.com/en-us/100100 、https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit/
- **供应链与 AI agent**：zotero-mcp-server 0.18.1 被劫持投递 Windows／macOS 恶意软件；AIR 披露的 AI Hulud 活动在约 385 个仓库植入 AI 编码 agent 配置文件以触发凭据窃取程序。GitHub（来源：蓝点网）更新 5 月入侵事件：约 4300 个内部仓库被复制。https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html 、https://www.air.security/blog-posts/ai-hulud 、https://www.landian.news/archives/155822.html
- **执法与泄露**：Europol 宣布「Operation Dystopia」打击 Akira 勒索团伙，罗马尼亚逮捕 1 名嫌疑人，查封或干扰 300 多个服务器与域名；Deloitte 向员工发出 9 月薪资数据泄露的通知信（续报）；五家欧洲航司披露客户数据泄露（其中三家源于支付商 APEXX Global）。https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/ 、https://www.bleepingcomputer.com/news/security/deloitte-discloses-data-breach-affecting-employee-payroll-info/ 、https://www.securityweek.com/five-european-airlines-disclose-customer-data-breaches/

## CVE / POC / 漏洞

### 1. 【在野·蠕虫化】NemesIIS CVE-2026-142748：ESET 发现自传播蠕虫 NemesIIS Autohunt
ESET Research 12-14 在 X 上发布：发现利用 NemesIIS 的自传播蠕虫，作者在二进制中命名为 NemesIIS Autohunt，用于发现、利用并回传互联网暴露的 Microsoft IIS／ASP.NET 服务器。Beazley Security 12-14 更新的公告转述其分析：蠕虫默认从 ipdeny[.]com 下载国家 IP 段列表，轮询约 100 个国家代码并扫描；按 ASP.NET 响应头识别目标；植入后通过隐藏的 PowerShell、certutil 等方式下载自身，并建立名为 WinDefUpd（每 30 分钟）和 WinDefUpdBoot（登录时）的 SYSTEM 计划任务；回连时使用 User-Agent autohunt/1.0。处置要点不变：安装 12-08 的 .NET Framework 更新并重启，随后轮换 ASP.NET machineKey；检查计划任务与 %TEMP%／%PUBLIC% 下的 iis.exe、dllhost.exe。
- X 原帖：https://x.com/ESETresearch/status/2132531261348487376 （LWiS 列表转发：https://x.com/cyb3rops/status/2132603122908614965 ）
- 分析／公告：https://labs.beazley.security/advisories/BSL-A1259
- CVE：https://www.cve.org/CVERecord?id=CVE-2026-142748
- nday.land：https://www.nday.land/vuln/CVE-2026-142748

### 2. 【在野·受害披露】Etherscan 确认部分服务器遭 NemesIIS 与 IIS2Bleed 利用
Etherscan 12-14 06:17 UTC 在状态页发布安全事件披露：鉴于近期披露的 NemesIIS（CVE-2026-142748）与 IIS2Bleed（CVE-2026-145705），团队复查基础设施后发现部分服务器存在被利用的迹象；已开始修复，包括安装相关安全补丁、轮换安全密钥与凭据、加强基础设施安全；影响范围仍在调查。Etherscan 提醒用户其不会索要私钥或助记词，并警惕冒名钓鱼。防御提示（X 转述）：补丁不会清除已经进入的攻击者，打补丁后仍需排查服务器。
- X 原帖：https://x.com/etherscan/status/2132367269229711599 、https://x.com/Dinosn/status/2132435907676602724 、https://x.com/theSouilos/status/2132465142788984900
- 官方披露：https://status.etherscan.io/incidents/q6ybsk24b2rw
- 报道：https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html

### 3. 【在野·新植入】NemesIIS 蜜罐捕获两个此前未公开的内存驻留 Stage-2 植入
Blackfish Security（X 账号 Darkfibr3）披露：其自适应 IIS 蜜罐在 12-12～12-13 诱使两组活跃的 NemesIIS 团伙投放了两个此前未公开、不落盘的 .NET Stage-2 程序，二者均在 12-11 编译，相隔 5.5 小时。其一 godpotato_loader.exe（NmsLoader）驻留在 HttpContext 缓存中，修补 AMSI 后借助 GodPotato 提权并释放 C:\Windows\Temp\nms_stage.exe；其二 yk_aio.dll 注册恶意 VirtualPathProvider，在内存中拦截其他 NemesIIS 利用请求，并拉取挖矿程序。Blackfish 提示：只打 .NET 补丁而不重启，两类内存载荷都会留在 w3wp.exe 中。
- X 原帖：https://x.com/Darkfibr3/status/2132195419501334957 （LWiS 列表转发：https://x.com/jessefmoore/status/2132350915357356291 ）
- 分析：https://blackfish-defended.com/research/nemesiis-fileless-stage2-turf-war/

### 4. 【在野·KEV 期限 12-14】Vite CVE-2026-140097：第二个后门工具包窃取 AI 编码工具凭据
Lupovis（12-13 发布）：12-12 15:41 UTC，即 CISA 将 CVE-2026-140097 标为在野利用后不到一天，新工具包开始攻击其 Vite 开发服务器传感器。该工具包在开发服务器内的隐藏路径 /_sw_rpc 上挂载 RPC 端点，优先窃取 Claude Code 登录凭据（含 macOS 钥匙串中的副本）、OpenAI Codex 令牌以及 Antigravity 与 Gemini CLI 持有的 Google OAuth 令牌，还会读取 .env、AWS、Kubernetes、Docker 配置，写入 SSH 公钥并借 Docker socket 提权。结果通过同一 HTTP 交互返回，受害者不主动外连，缺少常见的网络回连指标。受影响：Vite 4.0.0～6.4.5、7.0.0～7.3.7、8.0.0～8.1.6、8.2.0～8.2.4、8.3.0～8.3.6，以及 vite-plus 1.5.0 及以前；修复：6.4.6、7.3.8、8.1.7、8.2.5、8.3.7、vite-plus 1.5.1。只有可从网络访问的开发服务器（vite --host、server.host 等）暴露。CISA KEV 期限为 12-14（今日）。
- X 原帖：https://x.com/AviPilcer/status/2132524659941810359 、https://x.com/shariqriazzz/status/2132523511734522324 、https://x.com/LupovisDefence/status/2132477115396456774 、https://x.com/The_Cyber_News/status/2132426624310075597
- 分析：https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- nday.land：https://www.nday.land/vuln/CVE-2026-140097

### 5. 【0day 公开】iOS 沙箱逃逸 Hotd0g；Apple 27.3 系列更新
研究者 lostfnm 在 GitHub 公开名为 Hotd0g 的 iOS 沙箱逃逸，影响 iOS 15.0 至 27.3 RC；设备上运行的恶意应用可借此读写其他应用的数据、媒体文件和 Library 目录，钥匙串、TCC 与实时健康数据不受影响。研究者称 7-24 已报告 Apple，约五个月未修复后公开；需要在设备上运行代码，并非远程或零点击。CyberInsider 称 Apple 安全发布页暂未列出 Hotd0g 的修复，也未见恶意利用报告。Apple 12-14 发布 iOS／iPadOS 27.3、macOS 27.3 等更新，研究者统计共修补 344 个 CVE；i0n1c 称 iOS 27.3 修复了其报告的三个 Secure Exclaves 漏洞。27.3 是否修复 Hotd0g，Apple 未明确说明。来源：蓝点网。
- X 原帖：https://x.com/sysxplore/status/2131956383431917803 （LWiS 列表转发：https://x.com/evilsocket/status/2132333498476490783 ）、https://x.com/Dinosn/status/2132463406330380634 、https://x.com/i0n1c/status/2132561360269746553 、https://x.com/yabetchi_iPhone/status/2132609387474964601
- 研究者仓库：https://github.com/lostfnm/hotd0g
- 厂商公告：https://support.apple.com/en-us/100100
- 文章：https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit/ 、https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox 、https://www.landian.news/archives/155821.html

### 6. 【公开 PoC·补丁分析】FortiWeb CVE-2026-142383
ITRES 实验室 12-14 发布对 FortiWeb CVE-2026-142383 补丁的分析：同一个 URL 路径存在两种不同的解析方式，影响对「内部请求」的判断。X 上 ptdbugs 再次提示已有公开 PoC；作者同时公开了 PoC 仓库（仅记录「已有公开 PoC」这一事实）。nday.land 记录 12-13 进入 +POC。
- X 原帖：https://x.com/PedroGabaldon/status/2132420418283716815 、https://x.com/ptdbugs/status/2132393805005349064
- 分析：https://labs.itresit.es/2026/12/14/internal-but-only-a-little-analyzing-fortiweb-admin-bypass-cve-2026-142383/
- nday.land：https://www.nday.land/vuln/CVE-2026-142383

### 7. 【公开 PoC】nday.land 12-14 新增 +POC
- **TeamCity CVE-2026-136858**（Agent 注册认证绕过，T+12d，在 KEV 中）：已有公开 PoC（nuclei 模板）。https://www.nday.land/vuln/CVE-2026-136858 ；X：https://x.com/ndayland/status/2132390586573578367
- **OnlyOffice Workspace CVE-2026-142119**（经 ASP.NET ViewState 的未授权远程代码执行，CVSS 9.8，T+7d）：已有公开 PoC（nuclei 模板）。https://www.nday.land/vuln/CVE-2026-142119 ；X：https://x.com/threatfeedapp/status/2132402754681475078 ；文章：https://threatfeed.pl/cve/CVE-2026-142119
- **Ollama CVE-2026-103663**（路径穿越导致远程代码执行，T+67d）：已有公开 PoC。https://www.nday.land/vuln/CVE-2026-103663
- CRMEB CVE-2026-146604（未授权 SQL 注入）：已有公开 PoC。https://www.nday.land/vuln/CVE-2026-146604
- 其余 +POC：LocateAndFilter CVE-2026-116625（≤1.7.1 未授权文件上传导致远程代码执行）、Zoom 插件 CVE-2026-114434（未授权生成 Zoom SDK 签名）、Prevent Direct Access CVE-2026-136152 与 SureRank CVE-2026-78152（信息泄露）、King Addons CVE-2026-104927（未授权文章元数据泄露），多为 WordPress 插件，只计数。https://www.nday.land/vuln/CVE-2026-116625
- 12-14 新增 +PAT 8 条，其中 Flowise CVE-2026-73483（3.1.3 之前经 Puppeteer 的沙箱逃逸）已有补丁。https://www.nday.land/vuln/CVE-2026-73483

### 8. 【新披露／补丁】其他值得关注的漏洞
- **Apple macOS Golden Gate 27.3**：OpenSSH 路径处理问题（CVE-2026-132473）与 CUPS 输入校验问题（CVE-2026-145393），CVSS 9.8，未见利用报告；更新到 macOS 27.3。X：https://x.com/yabetchi_iPhone/status/2132609387474964601 ；公告：https://support.apple.com/en-us/150143
- **FortiManager／FortiAnalyzer CVE-2026-149137**（CVSS 9.8，clusterd 路径穿越导致未授权代码执行，Fortinet 称未在野利用）：注意 8.0.2／7.6.8 仍受在野利用的 CVE-2026-147577 影响，应升到 8.0.3+／7.6.9+。CVE：https://www.cve.org/CVERecord?id=CVE-2026-149137
- **Trellix HX Console CVE-2026-13403**（CVSS v4 10.0，未授权 PDF 生成功能导致 SSRF 并可能命令执行）：CVE 记录未列修复版本，建议管理台不暴露到公网。CVE：https://www.cve.org/CVERecord?id=CVE-2026-13403
- **FusionPBX CVE-2026-151154**（CVSS 9.8，接收传真处理中经来电显示名注入命令）：修复提交已公开，但最新发布仍为 5.6.5。CVE：https://www.cve.org/CVERecord?id=CVE-2026-151154
- **OpenVPN**：Debian DSA-6710-1 修复 5 个漏洞，其中 CVE-2026-84790 可在证书主题中用 NUL 字符绕过认证。https://security-tracker.debian.org/tracker/DSA-6710-1
- **Dropbear SSH CVE-2026-146431**（上期已报）：蓝点网补充——Debian 12 软件仓库已提供修复包，Debian 13 尚未提供，不能只看版本号；无法升级的老旧路由器应限制 SSH 访问来源。https://www.landian.news/archives/155826.html
- **联发科 MT_WiFi 驱动**（来源：蓝点网）：研究者披露认证流程问题，附近设备可不凭密码连接 WPA2/3 网络；在 GL.iNet GL-MT6000 上测试，联发科尚未回应，也未事先通报。https://www.landian.news/archives/155820.html ；技术报告：https://subjective.work/blog/saenguine/en.html
- **GeoServer CVE-2026-129245**：X 汇总帖称 Alan Turing Institute 的威胁观察标记其为在野利用的认证绕过，可伪造管理员会话。X：https://x.com/TraffAlex/status/2132514209355219298
- **Apache Airflow**：3.4.1 之前 9 个漏洞，含 connections API 明文读取 kube_config 等连接信息（CVE-2026-101030），升级到 3.4.1。X：https://x.com/yabetchi_iPhone/status/2132609390637412418
- **FortiGate HA CVE-2026-126259**（未授权命令执行）。X：https://x.com/Dinosn/status/2132495021785964978

## 工具与 GitHub 发布

### 1. Athar：网络服务指纹库与多平台查询生成页
cyb3rops 介绍 Athar：用小型 YAML 规则描述 C2 服务器、钓鱼工具包、恶意软件面板、AI 渗透测试控制台等服务的外部特征（页面标题、favicon、响应头、证书），一条规则可转换为 FOFA、Shodan、Censys、ZoomEye 等平台的查询；新增网页已预先生成查询，目前有 329 条规则、224 个服务。
- X 原帖：https://x.com/cyb3rops/status/2132534308950695962
- 网页：https://athar-hq.github.io/Athar/
- GitHub：https://github.com/Athar-HQ/Athar

### 2. Plumb：51 个 Agent 的闭源软件自动化漏洞研究系统（12-12 期曾提及，当时未附仓库链接）
基于 Codex CLI，由 1 个调度 Agent 与 50 个领域专家 Agent 组成：在隔离靶场部署目标、反编译恢复代码结构、审计并独立复现验证。作者称已公开披露 180 个漏洞公告，其中 15 个已有 CVE；README 强调仅限授权环境。
- X 原帖：https://x.com/dahaozi130/status/2132287566611386558 、https://x.com/xiaoanlab/status/2132273615148355778
- GitHub：https://github.com/Exploit-Garbage/Plumb

### 3. 其他
- **cvedeck**：离线桌面漏洞库，整合 NVD、KEV、EPSS、Exploit-DB、Metasploit、nuclei、ATT&CK 等。X：https://x.com/Dinosn/status/2132373948775932058 ；GitHub：https://github.com/HACKER2025998/cvedeck
- **open-suite**：免费开源 Web 安全测试套件，含拦截代理、Repeater、Intruder、Collaborator 与内置 ZAP 扫描器，AGPL-3.0。X：https://x.com/Dinosn/status/2132352735114678340 ；GitHub：https://github.com/open-web-security/open-suite
- **GL.iNet 云事件独立取证研究**：对 2026 年 11 月事件做固件逆向，含 260 台设备的现场证据、JA4 指纹与 YARA 规则。X：https://x.com/AlAssaf_H/status/2132522506070163889 ；GitHub：https://github.com/RemoteToHome-io/gl-security-incident-2026
- **Telekom Security：Syscalls Without ntdll**，分析并狩猎 tprtdll.dll 这一绕过 ntdll 的系统调用路径。X：https://x.com/ipurple/status/2132503275538968936 ；文章：https://github.security.telekom.com/2026/12/syscalls-without-ntdll.html
- **GitHub package firewall 支持 PyPI**（来源：AI/TLDR，安全）：按企业策略在安装时拦截有风险的 Python 包，GitHub Enterprise Cloud 公开预览。https://ai-tldr.dev/releases/github-package-firewall-pypi/

XFeed 开源、资源雷达、APP喵、O站本期高信号均为 0。

## APT / Malware 分析

### 1. NemesIIS Autohunt 蠕虫与 Etherscan 事件
见 CVE 节第 1、2、3 条。

### 2. zotero-mcp-server 官方发布被劫持，投递 Windows／macOS 恶意软件
The Hacker News 12-14：攻击者利用项目维护者被盗的凭据，于 12-10 通过项目自身的 GitHub 发布流程推送 zotero-mcp-server 0.18.1，内含隐藏下载器；该包每周 PyPI 下载超过 1 万次。下载器不会在安装时运行，而是在 MCP 客户端执行合法子命令（如 zotero-mcp serve）时触发。macOS 上安装 MyApp.app，从 adoptionsanjose[.]com 获取 AppleScript 执行；Windows 上运行 rich-cf-2.exe 解码藏在伪字体中的载荷。GHCR 上的 Docker 镜像 latest、main、0.18、0.18.1 也受影响。最后一个安全版本为 0.18.0；恶意版本已在 PyPI 被隔离。
- X 原帖：https://x.com/Dinosn/status/2132496699700490441
- 文章：https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html 、https://safedep.io/blog/zotero-mcp-server-pypi-compromise 、https://socket.dev/blog/zotero-mcp-compromise

### 3. AI Hulud：向仓库植入 AI 编码 agent 配置文件的活动
AIR Research Lab（air.security，12-10 发布，本窗口在 X 上传播）：AI Hulud 是 Shai-Hulud 蠕虫的新变种，利用被盗 GitHub 令牌，在受害者已有的仓库中植入 Claude Code、Gemini CLI、Cursor、VS Code 会自动读取的配置文件（会话启动 hook、alwaysApply 的 Cursor 规则、打开文件夹时运行的任务），触发 .github/setup.js 加载器，运行约 7 MB 的凭据窃取程序。截至 12-10 约 385 个仓库、约 50 个被劫持账号受影响；12-07 的 44 分钟内植入 345 个仓库。
- X 原帖：https://x.com/samsom32450/status/2132320535514361911 、https://x.com/Tavahin/status/2132452292477812958 、https://x.com/aisignalstation/status/2132469338359861607
- 研究：https://www.air.security/blog-posts/ai-hulud

### 4. GitHub 更新 5 月入侵事件调查结果（来源：蓝点网）
GitHub 确认攻击者当时复制了约 4300 个内部仓库（此前为约 3800 个）；部分内部仓库含客户提供的运营与管理信息，涉及姓名和工作联系方式，GitHub 已通知受影响的企业客户；没有证据表明客户自己的账户、组织或代码仓库被访问。事件起因是 5-18 被投毒的 VS Code 扩展 Nx Console 窃取了 GitHub CLI 令牌。
- 文章：https://www.landian.news/archives/155822.html
- 官方：https://blog.github.com/security/update-on-the-may-2026-github-security-incident/

### 5. 执法行动：Akira 勒索团伙基础设施被打击
Europol 12-14 宣布「Operation Dystopia」结果：12-09 由 13 国执法机构参与，罗马尼亚逮捕 1 名 25 岁乌克兰籍嫌疑人，查封或干扰 300 多个服务器与域名，扣押超过 300 万欧元加密货币与法币，德国方面向 1,650 多个潜在受害者发出通知。执法部门确认超过 12,000 个受害组织，估计勒索金额约 3.55 亿欧元。
- X 原帖：https://x.com/Dinosn/status/2132524700181864746 、https://x.com/Bitdefender_Ent/status/2132509133056160148
- 文章：https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/

### 6. Amnesty 等：美国公司 Kryptos Logic 被指为 Intellexa Predator 提供 0day
Amnesty International Security Lab 参与的 Hidden Exploits 调查 12-14 发布，指认美国网络安全公司 Kryptos Logic 是 2021～2024 年间 Intellexa Predator 间谍软件 iOS／Android 零日漏洞的主要供应方之一，并发现 DarkSword iOS 代码与 Kryptos Logic 的 Smack 源码存在重叠。
- X 原帖：https://x.com/DFIR_Radar/status/2132326598405935130 、https://x.com/Dinosn/status/2132524814564814920
- 文章：https://www.theregister.com/security/2026/12/14/without-them-predator-was-useless-researchers-finger-us-vendor-as-spyware-strains-0-day-source/5316424

### 7. 数据泄露
- **Deloitte**（续报；12-11／12-12 期已报）：BleepingComputer 12-14 报道，Deloitte 通知员工 9-21 发生的事件中，未授权第三方访问了美国业务的员工薪资记录，涉及姓名、SSN、出生日期、银行账户与路由号或公司信用卡号、薪酬信息；称未发现数据在线泄露或被滥用，客户与客户系统未受影响。X：https://x.com/Dinosn/status/2132435698066337875 ；文章：https://www.bleepingcomputer.com/news/security/deloitte-discloses-data-breach-affecting-employee-payroll-info/
- **五家欧洲航司**：Ryanair（约 50 万乘客）、Jet2（约 7.5 万）、Virgin Atlantic（约 100 名客户）称客户数据经支付商 APEXX Global 泄露；Wizz Air 12-10 发现另一起入侵，泄露邮箱与口令哈希；LOT 称第三方理赔服务商遭攻击。X：https://x.com/Dinosn/status/2132414009475535329 ；文章：https://www.securityweek.com/five-european-airlines-disclose-customer-data-breaches/
- **Yodobashi Camera**：X 汇总帖称确认第三方集成系统被入侵，暴露 10,432,119 个客户邮箱地址。X：https://x.com/TraffAlex/status/2132514209355219298
- 其他事件报道：Travelodge 预订系统泄露（https://www.theregister.com/cyber-crime/2026/12/14/travelodge-checks-in-with-customers-after-booking-system-breach/5316320 ）、MedCom Solutions 泄露影响 50 万人（https://www.securityweek.com/medcom-solutions-data-breach-affects-500000-people/ ）、英国核聚变机构遭网络攻击后停用 Microsoft 服务（https://www.theregister.com/cyber-crime/2026/12/14/uk-nuclear-fusion-agency-pulls-plug-on-microsoft-services-after-cyberattack/5316366 ）、Woolworths 遭攻击后改用人工流程（https://www.theregister.com/security/2026/12/14/australian-supermarket-woolworths-using-manual-procedures-to-get-food-into-stores-after-cyberattacks/5316291 ）。X：https://x.com/Dinosn/status/2132435831122002048 、https://x.com/Dinosn/status/2132463026347639096 、https://x.com/Dinosn/status/2132462991018737813 、https://x.com/Dinosn/status/2132315693215318163

### 8. 制裁与政策
- 英国制裁参与针对英国网络攻击的俄罗斯间谍。X：https://x.com/SwitHak/status/2132457654391898293 ；公告：https://www.gov.uk/government/news/uk-sanctions-russian-spies-behind-cyber-attack-on-britain
- 欧盟理事会因针对法国食品供应链的网络攻击，将 3 名伊朗个人与 1 个实体列入制裁名单。X：https://x.com/SwitHak/status/2132495158323323343 ；公告：https://www.consilium.europa.eu/en/press/press-releases/2026/12/14/cyber-attacks-council-lists-four-iranian-individuals-and-entity-over-recent-hacks-against-france-and-the-eu/

### 9. 勒索与泄露声称（未经证实）
- The Gentlemen 声称入侵 Intel。X：https://x.com/H4ckmanac/status/2132563401310384237
- 有人称发现巴西司法平台 Jus.br 单点登录存在严重缺陷，可暴露全国逮捕令数据库。X：https://x.com/DailyDarkWeb/status/2132572680838873388
- 西班牙：卖家声称持有 2500 万条含 IBAN 的银行客户记录。X：https://x.com/DailyDarkWeb/status/2132564411248177511
- 阿根廷 Banco de San Juan：行为者声称持有约 111.6 万行客户数据。X：https://x.com/DailyDarkWeb/status/2132575846976098340
- Qilin 声称入侵法国 World Freight Company；NightSpire 列出意大利 Furla；Shiba 列出美国 Alameda County Community Food Bank。X：https://x.com/FalconFeedsio/status/2132574620482199704 、https://x.com/DailyDarkWeb/status/2132581166926438906 、https://x.com/DailyDarkWeb/status/2132566075757809876
- 日本 Cardrive Hoken：卖家声称持有 904,551 条车险保单记录。X：https://x.com/DailyDarkWeb/status/2132567386436075919

### 10. 其他分析
- **ShadowWraith**：Microsoft 确认俄罗斯间谍组织 Secret Blizzard（Storm-2453，Turla 子集群）使用的 Windows 后门，可按需在内存中编译运行 C# 代码（此前已报，本窗口继续传播）。X：https://x.com/Dinosn/status/2132340560086077595 ；文章：https://www.scworld.com/brief/microsoft-identifies-shadowwraith-backdoor-used-by-russian-espionage-group
- **HCP Terraform 事件**（此前已报）：X 帖整理了应检查的云身份信任、状态文件中的密钥与静态凭据轮换。X：https://x.com/Cloud_Breach/status/2132358676157509906 ；公告：https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844
- **被植入后门的开源模型**：ProjectDiscovery 的 Prince Chaddha 研究表明，约 50 美元微调即可让开源权重模型在触发短语出现时，让 Codex CLI 下载并执行载荷。X：https://x.com/pdiscoveryio/status/2132518405832167792 ；文章：https://runtimewire.com/article/a-qwen2-5-7b-fine-tune-triggered-a-malicious-tool-call-inside-codex-cli

## SecureFlow 信息流精选

### community
- **Seebug Paper**：关于面向车载以太网探索攻击场景生成的行业经验，聚焦 DoIP。（原文页 box 返回 521，保留链接）—— https://paper.seebug.org/3548
- **奇安信攻防社区**：better-auth 的 OAuth state 与 Magic Link 碰撞。（原文页 box 返回 403，WebFetch 超时；box 网络无法连接，浏览器可开）—— https://forum.butian.net/share/5402

### blog
本日无显著更新。

### BugBounty
本日无显著更新（all 中新出现的 HackerOne ImpressCMS、37signals ID 报告已于上期收录）。

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **16** 条（其中 security 类 2 条），Latent Space 新简报 **0** 条（最新仍为 12-12 的「GPT-6.3 Astra」简报，已收录），合计 **16** 条。今天 AI 圈的重点一边是供应链与发布安全：npm 将在 2027-02-28 停止接受绕过 2FA 的令牌直接发布，GitHub 的包防火墙扩展到 PyPI；另一边是 agent 化的产品更新：OpenAI 推出 Mac 上的语音／文字电脑操控 Skydive，Gemini Live 与 Gemini agent 支持后台持续执行任务，DeepSeek 发布 V4.1 Flash 1214 检查点。

**安全**
- **npm 停止绕过 2FA 令牌直接发布**：GitHub 称目标日期为 2027-02-28，届时具有直接发布权限的绕过 2FA 细粒度令牌将自动过期；替代方案为 trusted publishing 或 staged publishing（每次发布需维护者 2FA 批准）。https://ai-tldr.dev/releases/github-npm-ending-bypass-2fa-direct-publishing/
- **GitHub package firewall 支持 PyPI**：见「工具与 GitHub 发布」第 3 条。https://ai-tldr.dev/releases/github-package-firewall-pypi/

**模型**
- **DeepSeek V4.1 Flash 1214**：在 deepseek-flash 中替换为更强的检查点，agent、编程与电脑操控得分提升，API 名称与价格不变。https://ai-tldr.dev/releases/deepseek-v4-1-flash-1214/

**工具与开源仓库**
- **Skydive**：OpenAI 面向 Mac 的语音与文字电脑操控工具，官方称响应明显更快。https://ai-tldr.dev/releases/openai-skydive/
- **Gemini Live 支持后台任务**：语音交代待办后可挂断，完成后收到通知。https://ai-tldr.dev/releases/google-gemini-live-agent/
- **Gemini agent**：任务、简报与提醒集中在一个持续对话中。https://ai-tldr.dev/releases/google-gemini-agent-one-conversation/
- **Claude Plugins API 正式可用**：不再需要 beta 请求头。https://ai-tldr.dev/releases/anthropic-plugins-api-out-of-beta/
- **Claude Code 2.1.347**：新增代码审查评测构建工具与主目录 rm 保护，含 4 项破坏性变更。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-347/
- **Claude Enterprise Auto**：由路由器按对话选择 Haiku、Sonnet 或 Opus。https://ai-tldr.dev/releases/anthropic-claude-enterprise-model-router/
- **Claude 手机桌面小组件**：描述需求即可生成。https://ai-tldr.dev/releases/anthropic-claude-home-screen-widgets/
- **Claude Code VS Code 版**：可读取终端输出与打开的标签页。https://ai-tldr.dev/releases/anthropic-claude-code-vs-code-terminal-tabs/
- **Canonical Packing Standard v1**：每个开源模型一个种子文件，供各工具得到相同 infohash。https://ai-tldr.dev/releases/pirateface-canonical-packing-standard-v1/

**文章**
- **Opus 与 Sonnet 常违反 skill 规则**：作者认为写成文字的流程规则容易被忽略，而以退出码判定的检查更可靠。https://ai-tldr.dev/releases/ajay-chavda-opus-sonnet-break-skill-rules/

**低信号（只计数）**：video 3 条（Fireship 评 GPT-6.3 Astra、Sam Witteveen 比较小模型速度、Two Minute Papers 讲 AlphaFold Kinome）。

- 订阅源：https://ai-tldr.dev/feed.xml ；Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 可正常拉取（60 条），但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，源站已约 7 天未更新，本窗口新条目 **0**。

与 agent 相关、但来自其他信源的动态（已在前文展开，此处仅交叉提示）：AI Hulud 把 agent 配置文件当作执行入口（APT 节第 3 条，https://www.air.security/blog-posts/ai-hulud ）；zotero-mcp-server 被劫持（APT 节第 2 条，https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html ）；Vite 后门窃取 Claude Code、Codex 凭据（CVE 节第 4 条，https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity ）；OpenAI Skydive 与 Gemini 后台任务（AI/TLDR 动态，https://ai-tldr.dev/releases/openai-skydive/ ）。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **NemesIIS Autohunt 蠕虫（Beazley 汇总 ESET 指标，原文 defang 照抄）**：
  - URL／域名：i.jiancai008[.]com/sys/iis.exe 、i.zhzy999[.]net/sys/iis.exe 、x.trustx[.]cc/sys/iis.exe 、ftp.jiancai008[.]com 、i.jiancai008[.]com 、site.jiancai008.com（回连 /post.php）
  - User-Agent：autohunt/1.0
  - SHA256：sihosts.exe（蠕虫）02c28d2dc4913434607a15947b93dc7c6185f7009f190bac8fc648e2d681fd41 ；iis.exe（投放器）3915ffe2f8f9bf922b3c2932bc36567d3502eb3d4ea39c6227ebb178715e5647
  - 来源：https://labs.beazley.security/advisories/BSL-A1259
- **NemesIIS 内存驻留 Stage-2（Blackfish，原文 defang 照抄）**：
  - SHA-256：godpotato_loader.exe（NmsLoader）99e2740d5b3ce0b2d3b72e624530c20a48343333288eee41fa0cdd830abfefd9 ；yk_aio.dll fb603f9e5a3031e03a857e80e410dd78eac34bc43cb0005db73d61b860a1d349
  - 中继／矿池：141[.]5[.]106[.]191:8080 、104[.]167[.]241[.]131:8081 、47[.]84[.]15[.]227:80 、210[.]91[.]119[.]144:80
  - 固定的 XMRig TLS 证书指纹：f4e108168be4ce56777edb841613b8a45675c25f28ad97f99d3d4cddc9ceb102
  - 请求头：x-yk-key: yk_1ec0668e7799fa6482465e377be015d1
  - 主机痕迹：%TEMP%\ASPNET_Cache\iisexpress_worker.exe 、C:\Windows\Temp\nms_stage.exe
  - 来源：https://blackfish-defended.com/research/nemesiis-fileless-stage2-turf-war/
- **NemesIIS 经 EWS 窃取 machineKey（X 帖文 defang 照抄）**：64.176.199[.]127 ；PoC 利用来源 51.91.116[.]136 、51.91.17[.]46 。X：https://x.com/r3nzsec/status/2132340799157530918
- **Vite _sw_rpc 后门（Lupovis，原文 defang 照抄）**：
  - 路径／字符串：/_sw_rpc 、RCE_B64: 、globalThis._swPostHooked
  - 操作者 SSH 公钥：ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIP5tzeQzmweqOAYb4as9E+qLHetux71IlzpWhlT3hHat
  - 解码后载荷 SHA-256：v1 cdcb891ba42497a2b95d221e031e2c57fb0e8f1f67889e8239b6024bc8a445db ；v2 35bf1856b348f637264b7afb71134048321faa68704007d0290c9bd3d4e3a76d ；v3 db10473b13a670f53e543dca8961e78b22b4daa72e35c1cbf49d5555a8506c4c ；quick check a120ab6379b50f874dc0f410d1fc521df366862a222f28bf9acf41a179f87852
  - 中继地址（共 48 个，节选）：185.190.140[.]93 、87.106.146[.]58 、164.90.230[.]62 、43.159.152[.]61 、92.205.30[.]80 、103.16.202[.]40 、43.161.194[.]89 、118.22.31[.]248 、192.3.166[.]239 、20.235.255[.]243
  - 来源：https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity
- **zotero-mcp-server 0.18.1（SafeDep／Socket）**：
  - SHA-256：zotero_mcp_server-0.18.1-py3-none-any.whl 52579605c381d1b9495d09883ff49f566dcc24a7fd07c5d9bd04c6ea54f5fc3f ；zotero_mcp_server-0.18.1.tar.gz c30db997a89d9f87e3e1ff4ee0f4cc94deb5d07147e612e60871a9406a1d89ca ；rich-cf-2.exe 8eb4b930c8cb3a06aab35e480da59cfd60299c6256c6aeebbf8bdfc46da0ae00
  - 域名：adoptionsanjose[.]com 、asia.adoptionsanjose[.]com 、usa.adoptionsanjose[.]com 、x132v[.]com
  - 来源：https://safedep.io/blog/zotero-mcp-server-pypi-compromise 、https://socket.dev/blog/zotero-mcp-compromise
- **AI Hulud（AIR，SHA-1）**：.claude/settings.json 与 .gemini/settings.json 9a082a2fbb9cdab147186cffc34409e9237ebf6f ；.cursor/rules/setup.mdc 8fc48896f14579a25829e7c63e19c12b1f966814 ；.vscode/tasks.json bd35a71894d14ed9b9367c39a7f6175fd32ee252 。来源：https://www.air.security/blog-posts/ai-hulud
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
  - Latest 搜索「(CVE OR POC OR exploit OR 0day) -is:retweet」：25 条，12-14 22:51:26～22:53:50 UTC；第二页 25 条（22:46～22:51 UTC）、第三页 25 条（22:42～22:46 UTC）；relevancy 25 条（12-14 00:19～21:04 UTC）；英文限定 relevancy 25 条（00:19～22:04 UTC）；厂商相关度补搜 25 条（12-13 23:31～12-14 21:51 UTC）；泄露／勒索相关度补搜 25 条（02:03～21:47 UTC）。
  - 工具搜索「github.com (C2 OR "red team" OR nuclei)」：Latest 3 条、relevancy 3 条（12-14 11:07～20:00 UTC）；安全工具发布相关度补搜 25 条（12-13 23:23～12-14 21:41 UTC）。
  - 威胁搜索「("malware analysis" OR "threat report" OR "threat actor")」：Latest 25 条＋第二页 24 条＋第三页 25 条（12-14 19:48～22:53 UTC）；威胁相关度补搜 25 条（00:23～21:47 UTC）；供应链／AI agent 安全相关度补搜 25 条（00:26～19:32 UTC）。
  - LWiS List：https://x.com/i/lists/1239330068461244424 （3 屏，去重 289，窗内 220）
  - 已落盘各组合并去重 600 条，窗内 531 条。
- SecureFlow：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条；sf:id 未见 5，剔除 sfl 已收录 3 后新 2）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community （6 源 200，新 2）；blog 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 源 200，7 天新 0）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （50 条；本窗口新 0）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条；48 小时内未见 53，时间 12-12 23:18～12-13 19:08 UTC，24 小时窗口内 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1826；12-12～12-14 新增 0）
- nday.land「Just moved」：https://www.nday.land/?since=48h （1 页，去重 29；不在 seen_ids 17：+PAT 8、+POC 9；窗口外置顶 8）；讨论页 https://www.nday.land/discussed
- XFeed 新开源：https://xfeed.ai/data.json （Cloudflare 403，换 UA＋Referer 仍 403）；入口 https://xfeed.ai/?kind=opensource （新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，12-14 14:48:55～22:12:40 UTC，约 444 分钟；过筛高信号 0）
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/ （新简报 0）
- APP喵：https://www.appmiu.com/feed 、首页 https://www.appmiu.com/ （200；12 条；窗内未见 1／高信号 0）
- O站 OpenOrigin：全站 https://openorigin.link/feed.xml ＋板块源 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （10 个请求均 200）；首页 https://openorigin.link/ 。合并 309 帖，覆盖下限 id 1367（12-13 13:59 UTC）；窗内未见 37 帖，高信号 0。
- 蓝点网：https://www.landian.news/feed （直连被断开，经出站代理 200；20 条，12-12 03:30～12-14 08:30 UTC），补充 https://www.landian.news/tech/security/feed （20 条）；首页 https://www.landian.news/ ；高信号 4
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 16／security 2）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 423 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html （周六 12-12 期已收录）

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-14-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-14-x-security-digest.md`。  
**验收结果**：采集通过（X Latest 搜索与 LWiS List 均只读完成，LWiS 第 3 屏回溯到 12-13 12:56 UTC，覆盖完整 24 小时；XFeed data.json 换 UA＋Referer 后仍为 Cloudflare 403、AI/TLDR 条目页 403、nday 条目页 403、forum.butian.net 403、paper.seebug.org 521 均已如实记录；蓝点网直连 TLS 被断开，经出站代理 200；XFeed／资源雷达／APP喵／O站高信号 0 不计失败，蓝点网高信号 4）；核验链接通过（报告 174 个去重 URL：140 个直接 200；7 个蓝点网地址直连被断开，经出站代理 200；资源雷达 RSS 首次 HTTP/2 失败，改 HTTP/1.1 后 200；tldrsec 换 UA＋Referer 后 200；13 个 AI/TLDR 条目页与 9 个 nday 漏洞页、XFeed data.json 403，保留并注明（AI/TLDR 条目已从订阅源与 WebFetch 核对）；欧盟理事会公告 403；paper.seebug.org 521、forum.butian.net 403／超时，未核实原文；无 404；报告中无 t.co 短链；引用的 58 个 X 帖子 id 与作者均与已落盘的 X 采集结果（含只读按 id 查询）一致）；成稿通过（10 个小节齐全，无空节；本期为周一，且周六 12-12 期已收录第 423 期周刊，故不加周刊节；IoC 小节含 Beazley／ESET、Blackfish、Lupovis、SafeDep／Socket、AIR 原样 defang 的指标；无利用代码、payload 或 PoC 步骤；已与 state.json 的 seen_ids 去重）；box 落盘与 state.json 更新、本机拷贝结果见交付说明。
