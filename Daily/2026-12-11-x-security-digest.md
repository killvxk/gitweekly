# X 安全情报晚报 · 2026-12-11（周五）

> 报告时间：2026-12-11 约 20:00（America/Santiago，周五），即 2026-12-12 约 07:00（香港时间）。非 X 信源采集于 2026-12-11T23:00Z（香港 12-12 07:00），X 只读采集约 23:00～23:05Z。
> **覆盖时长**：X 只读窗口为 2026-12-10 23:00 UTC 到 12-11 约 23:02 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet）25 条只覆盖 12-11 22:58:59～23:00:43 UTC（约 2 分钟，被 “POC” 口语、政治与无关内容刷屏）。补搜：同查询 relevancy 25 条（12-10 23:05～12-11 21:57 UTC）；英文限定 relevancy（CVE-2026／0day／"proof of concept"／"security advisory"／"actively exploited"／"in the wild"）24 条（12-11 00:29～22:29 UTC）；另做 4 个 start/end_time 时段切片（23:00～05:00、05:00～11:00、11:00～17:00、17:00～23:02），每段 25 条、各自只覆盖该段末尾约 3～10 分钟。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **4** 条（12-11 01:28～18:53 UTC），relevancy 同为 4 条；均非安全工具发布。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 25 条（12-11 21:13～23:00 UTC）＋第二页 24 条（18:06～21:12 UTC）；relevancy（加 ransomware 等）25 条（12-10 23:11～12-11 21:22 UTC）。
> - LWiS List 使用只读 get_lists_posts 连续 3 屏（99＋98＋92 条），去重 **289** 条，窗内 **273** 条（转推 139、原创 73、回复 37、引用 24），第 3 屏回溯到 12-10 21:46 UTC，已越过窗口起点。
> - 已落盘的 X 结果合并去重 **403** 条，窗内 **387** 条（全部不在 seen_ids）；威胁组两页、工具组与前三个时段切片的返回为内联结果、未单独落盘，已逐条审阅并把重要帖并入下文（计数未并入 403）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，sf:id 未见 **29** 条，其中 26 条原文链接已以 sfl: 收录（昨日已报的 ZDI-26-1246～1266、HackerOne CampTix 2 条、leavesongs NemesIIS 简析、Seebug Paper 3546 等），**本期新内容 3 条**（Seebug Paper 3547、ZDI-26-1267、HackerOne Apollo 报告 3989292）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，其余 6 个源均 200，合计 600 条，新条目 **1**（Seebug Paper 3547）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 跳过，其余 11 个源均 200，合计 370 条，7 天窗口新条目 **1**（ZDI-26-1267）。
> pwn.watch 订阅源已拉取（XML／JSON 均 200；50 条），lastBuildDate 为 Sat, 12 Dec 2026 10:00:00 GMT（比采集时刻晚约 11 小时，与昨日相同的源站时区标注问题），本窗口新条目 **11**。ExploitGrid exploits 与 KEV 期限均 200：exploits 列表 100 条均为未见 egx id 的条目，但时间均为 2026-12-10 05:01～19:41 UTC，早于 24 小时窗口起点，**24 小时窗口内新条目 0**；KEV 期限列出 12-12 到期的 NemesIIS CVE-2026-142748、F5 BIG-IP APM CVE-2026-145717、Cisco SEG CVE-2026-131530、Linux BPF CVE-2026-52910，以及 12-13 到期的 IIS CVE-2026-105519、Fortinet CVE-2026-147577、TeamCity CVE-2026-136858，与官方目录一致，但列表中**尚未出现 12-11 新入 KEV 的 Vite CVE-2026-140097**。**CISA 官方 KEV 目录 1826 条**（dateReleased 2026-12-11T20:18:40Z），较昨日 **+1**：Vite CVE-2026-140097（due 2026-12-14）。
> nday.land「Just moved」（?since=48h）已拉 3 页，均 200，去重后 115 条，不在 seen_ids 的 **46** 条（12-11：PAT 35、POC 3、KEV 1；12-10：POC 3、PAT 3、ANA 1）；窗口外置顶 4 条只计数。阶段取行内 “+KEV/+POC/+ANA/+PAT/+ITW/+DIS” 标记。
> XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer（curl 重试）后仍为 **Cloudflare 403**（挑战页 “Just a moment...”），本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：Python urllib 与 curl 默认（HTTP/2）均 SSL UNEXPECTED_EOF；改用 curl --http1.1 加浏览器 UA 返回 **200**，WebFetch 亦读到同一内容。快照 **50** 条，时间跨度约 **448 分钟**（2026-12-11 15:14:17～22:41:49 UTC），不能视为已覆盖 24 小时；**过筛高信号 1 条**（Principal 遭网络攻击，见 APT 节）。
> Latent Space 新闻订阅源 200：最新一篇仍为 Thu, 10 Dec 2026 04:44:23 GMT（昨日已收录），本窗口新简报 **0** 条。
> APP喵 RSS **200**：/feed 12 条（最新 Fri, 11 Dec 2026 02:10:08 +0000，最早 Sun, 29 Nov 2026 01:52:06 +0000），已覆盖 24 小时，无需翻 paged=2；本窗口未见条目 **2**（均为影视客户端／影视站），**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:40、3:39、5:40、6:40、9:3、10:40、11:18、12:40）；按帖子 id 合并后 301 帖，最新 id **1235**（2026-12-11 19:02 UTC）；**合并覆盖下限为 id 1069**（2026-12-10 16:39 UTC），早于窗口起点 12-10 23:00 UTC，已覆盖整个 24 小时窗口。窗内未见帖子 **66** 条，主体为破限、账号／资源羊毛、闲聊与求助；**O站 高信号 1 条**（1234 LocalMCP，开源作品板块）。
> AI/TLDR 订阅源 200：本窗口新条目 **21**，其中 **security 类 2**。Agent Use Cases RSS 200：60 条，最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT（源站已 4 天未更新），本窗口新条目 **0**。
> **周末周刊**：报告日期为周五，不是周六。最近的周六 12-05 那期已含「周末：阮一峰周刊精选」（第 422 期），之后各期无需补漏。按说明「其他日子不加此节」，本期不加周末节。第 423 期（北京时间 2026-12-11 发布）留给周六 12-12 那期收录，不写入 seen_ids。
> **验收**：见文末「验收结果」。

## 今日摘要

- **CISA KEV 新增 Vite 开发服务器 RCE CVE-2026-140097**（CVSS 4.0 9.1）：Unit 42 12-10 报告暴露在公网的 Vite dev server 遭在野利用，投放伪装成电池工具的 Rust 加载器并部署 Havoc Demon；联邦期限 **12-14**。修复版本：Vite 6.4.6／7.3.8／8.1.7／8.2.5／8.3.7，vite-plus 1.5.1。https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog
- **IIS 三线并行**：NemesIIS（CVE-2026-142748）截至 12-10 21:16 UTC 已影响 3,247 台服务器（约 2,945 个组织）；新修补的 HTTP.sys 漏洞 IIS2Bleed（CVE-2026-145705，CVSS 7.5）已被探测（61 次尝试、7 个 IP）；带外修复的 CVE-2026-105519 继续被利用。https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html
- **orjson 五个严重漏洞仍无上游修复**：Trail of Bits 与 OpenAI 披露，涉及键替换（可绕过鉴权）与序列化堆溢出（可致代码执行），建议迁移到标准库 json 或临时分支 meteorjson。https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html
- **事件与 APT**：GitHub 更新称 5 月事件中约 4,300 个内部仓库被复制；NBC 援引消息人士称 USCYBERCOM 两个内部网络遭入侵；SOCRadar 发现暴露的勒索暂存服务器，涉及 238 台 FortiGate；Chaos 勒索基础设施被执法捣毁；Avant 披露近 1,100 万人数据泄露；Citizen Lab 确认泰国反对党领袖 iPhone 遭 Paragon 间谍软件感染。https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/
- **AI 安全**：GitLab 自 19.2 起在工作项页面嵌入面向 AI agent 的隐藏指令，并指向公司可随时修改的 gitlab.com 文件，研究者认为构成提示注入风险。https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html

## CVE / POC / 漏洞

### 1. 【KEV 新入】Vite 开发服务器虚拟模块注入 RCE CVE-2026-140097
- **漏洞**：Vite dev server 的 `__vite-browser-external` 等虚拟模块把原始 URL 文本未转义地放入模块代码（CWE-116）。以 `--host`／`server.host` 暴露到网络的 dev server 可被未认证请求注入脚本，绕过 `server.fs` 限制读取本地文件并执行 OS 命令。CVSS 4.0 9.1。
- **在野利用**：Unit 42 12-10 报告观察到在野利用，成功后借 LOLBin（curl.exe、PowerShell、certutil.exe）投放名为 `cellbudget.exe` 的 Rust 加载器，再部署定制的 Havoc Demon 植入物。
- **修复**：Vite 6.4.6、7.3.8、8.1.7、8.2.5、8.3.7；vite-plus 1.5.1。无法立即升级时去掉 `--host`，只绑定 localhost。
- **官方**：CISA 12-11 加入 KEV（forensic triage: Yes），联邦期限 **2026-12-14**。nday 记 **+KEV（12-11）**。ExploitGrid KEV 期限列表尚未出现该条。

- X 原帖：https://x.com/moton/status/2131373444470341656 、https://x.com/EverThreadLive/status/2131524914960023946 、https://x.com/QuietTiers/status/2131524476143583699
- 厂商公告：https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7 ；CISA KEV 提醒：https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog
- 文章／条目页：https://securityonline.info/cve-2026-140097-vite-dev-server-rce-exploited/ ；nday：https://www.nday.land/vuln/CVE-2026-140097

### 2. 【在野持续】IIS：NemesIIS CVE-2026-142748、IIS2Bleed CVE-2026-145705 被探测、CVE-2026-105519
- **NemesIIS（CVE-2026-142748，CVSS 9.8）**：.NET Framework 运行时编译代码注入，未认证 RCE。Huntress 称利用始于 12-09，截至 12-10 21:16 UTC 已有 3,247 台服务器（约 2,945 个组织）受影响；Previdian 记录近 24,000 次利用尝试。LWiS 列表中的研究者帖子描述了攻击后行为：常见 w3wp.exe 启动 vbc.exe，随后侦察、投放 webshell、窃取 machineKey。已在 KEV，联邦期限 **12-12**。
- **IIS2Bleed（CVE-2026-145705，CVSS 7.5）**：Windows HTTP.sys 越界读，可泄露 web.config 内容（含显式 machineKey），特定配置下可进一步导致 RCE；12 月补丁星期二已修复。Previdian 在蜜罐中记录 61 次探测、来自 7 个 IP，尚未确认成功利用。
- **CVE-2026-105519（CVSS 8.1）**：IIS 路径等价解析不当，未认证绕过应用访问限制；Microsoft 12-10 发布带外更新，已知在野利用。已在 KEV，联邦期限 **12-13**。nday 记 +POC（12-10，置顶，14 名研究者提及）。nday 显示已有公开 PoC。
- **处置**：优先为互联网暴露的 IIS 安装 12 月更新与带外更新并完成重启；若怀疑已被入侵，检查 machineKey 是否泄露并按 Microsoft 指引轮换。

- X 原帖：https://x.com/Dinosn/status/2131392056023273745 、https://x.com/DFIR_Radar/status/2131163378517459264 、https://x.com/0J0BIT/status/2131184949319373281 、https://x.com/GadiolaGRC/status/2131524171738001829
- 厂商公告：https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519
- 文章／条目页：https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html 、https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/ 、https://pwn.watch/i/microsoft-iis-oob-zero-day-cve-2026-105519 ；nday：https://www.nday.land/vuln/CVE-2026-105519 、https://www.nday.land/vuln/CVE-2026-142748

### 3. 【无上游修复】orjson 五个严重漏洞（CVE-2026-111182 等）
- **漏洞**：orjson 反序列化键缓存使用弱哈希，攻击者可替换 JSON 键，演示中让有效签名的 JWT 被当作管理员令牌读取（CVE-2026-111182，2.0.10～3.13.0）；序列化深层嵌套数组、NumPy 浮点数组、字符串与数字混合列表时堆缓冲区溢出（CVE-2026-120505、CVE-2026-120506、CVE-2026-111186），可致崩溃、跨请求数据泄露乃至代码执行；另有 memoryview 释放后读取（CVE-2026-111189）。
- **影响面**：月下载超过 2.38 亿次，约 3,000 个直接、17,000 个间接依赖。
- **状态**：截至 3.13.0 无修复。建议把不可信数据的 JSON 处理迁到 Python 标准库 json 或 pydantic_core；临时可用 Trail of Bits 的 meteorjson 分支（承诺安全修复至 2027-05-31）。研究者与 CERT/CC 均未报告在野利用。

- X 原帖：https://x.com/Dinosn/status/2131222538243936296 、https://x.com/Dinosn/status/2131458754021396522 、https://x.com/N3mes1s/status/2131263111974006878
- 文章／条目页：https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html 、https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/ 、https://pwn.watch/i/orjson-unpatched-critical-vulnerabilities-meteorjson-dec-2026

### 4. 【KEV 后续】Fortinet FortiManager／FortiAnalyzer CVE-2026-147577、Cisco SEG CVE-2026-131530、F5 BIG-IP APM CVE-2026-145717
- Fortinet CVE-2026-147577：未认证认证绕过，已被在野利用；KEV 期限 **12-13**。建议升级到 7.6.9 或 8.0.3，并检查 /tmp/a_auth_keys.bak。
- Cisco Secure Email Gateway CVE-2026-131530：反垃圾邮件引擎代码注入，一封构造邮件即可未认证以 root 执行代码；KEV 期限 **12-12**；dbugs 显示已有公开 PoC。
- F5 BIG-IP APM CVE-2026-145717（CVSS 9.8）：VDI 配置下的未认证 RCE，F5 已确认在野利用并发布热修复；KEV 期限 **12-12**；nday 记 +POC（12-10，置顶）。
- PAN-OS SAML 签名校验 CVE-2026-0342：重复 SAML 尝试可令防火墙重启进入维护模式，或使其向内部服务发请求；KEV 期限 12-24。

- X 原帖：https://x.com/NCIIPC/status/2131281201575158057 、https://x.com/myz8x9/status/2131384672106274901 、https://x.com/ptdbugs/status/2131424834991136970 、https://x.com/securitytopic/status/2131524445366071619 、https://x.com/so_sthbryan/status/2131524437518549152 、https://x.com/RedLegg/status/2131516672917873128
- 厂商公告：https://fortiguard.fortinet.com/psirt/FG-IR-26-290 、https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW
- 文章／条目页：https://security.entamec.com/article/f5-big-ip-apm-vdi-rce-cve-2026-145717/ 、https://dbu.gs/vulnerability/PT-2026-175435 ；nday：https://www.nday.land/vuln/CVE-2026-145717 ；ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-147577

### 5. 【补丁】Citrix NetScaler 12 月公告：6 个严重漏洞（CVE-2026-141110～141123）
- Citrix 12-10 发布 CTX697390／CTX697402，修复 NetScaler ADC、Gateway、SVM 与 Console 的 12 个 CVE，其中 6 个严重：SVM 管理 IP 未认证认证绕过（CVE-2026-141110），Gateway/AAA、LB/CS 等数据路径内存问题可致 RCE（CVE-2026-141111/141112/141113），Console 与 Console Agent 内存与注入问题（CVE-2026-141122/141123）。Citrix 称未知晓被利用。
- 修复：14.1-73.64、13.1-64.43 等；Console 14.1-74.36。

- X 原帖：https://x.com/fessaesone/status/2131322814867145154
- 文章／条目页：https://pwn.watch/i/citrix-netscaler-cve-2026-141110-141123

### 6. 【补丁】其他高危
- **Incus 7.7**：11-27 发布并公布 46 个安全问题（14 个严重，CVSS 9.9），严重问题可让受限项目用户、受限 TLS 客户端、恶意镜像／备份逃逸项目限制并在宿主机以 root 执行；VulnCheck 12-11 为仅有 GHSA 的公告分配 CVE。来源：pwn.watch。https://pwn.watch/i/incus-7-7-critical-host-escape-advisories-nov-2026
- **tedious（Node.js SQL Server 驱动）CVE-2026-150443**：BulkLoad 列名未转义 `]`，应用若用攻击者输入作列名可执行任意 T-SQL；CVSS 9.8，修复 20.4.2。来源：pwn.watch。https://pwn.watch/i/tedious-bulkload-column-name-sql-injection-cve-2026-150443
- **vBulletin CVE-2026-137331（CVSS 9.1）**：类型混淆使未认证访客可永久删除任意帖子、私信或频道；修复各分支 Patch Level 2。https://pwn.watch/i/vbulletin-unauthenticated-content-deletion-cve-2026-137331 ；另 vBulletin2Shell CVE-2026-137330（CVSS 9.8）已有公开 PoC：https://vulncue.com/blog/vulnerabilidad-critica-vbulletin-ejecucion-codigo-sin-autenticacion
- **Microsoft Teams SDK CVE-2026-139933（CVSS 9.1）**：签名校验不当，未认证请求可冒充基于该 SDK 的 bot；修复 2.2.2。https://pwn.watch/i/microsoft-teams-sdk-signature-spoofing-cve-2026-139933
- **MongoDB Server CVE-2026-118383**：副本集复制追赶中的 UAF，未认证客户端可触发崩溃，特定条件下可致代码执行；已有公开 PoC（仅复现崩溃）。https://pwn.watch/i/mongodb-server-replication-catchup-use-after-free-cve-2026-118383
- **Linux 内核 CVE-2026-143532（CVSS 7.8）**：SO_REUSEPORT 绑定快速路径允许非特权本地用户劫持已被监听的 TCP 端口，已有公开 PoC，修复已发布。X 原帖：https://x.com/N3mes1s/status/2131262934420689260 ；https://x.com/demistificator1/status/2131381144172027954
- **pgAdmin 4 CVE-2026-145783**：Kerberos 认证绕过，4.30 至 9.20 之前。X 原帖：https://x.com/CyhawkAfrica/status/2131298785145815239
- **Todoist MCP server CVE-2026-76807**：HTTP 模式下未校验 Host／Origin，网站可借 DNS rebinding 以其 API key 调用工具。X 原帖：https://x.com/rollbar/status/2131524948120248377
- **Apache OFBiz CVE-2026-68524**：预认证 RCE，nday 记 +POC（12-11，披露后 36 天）。nday：https://www.nday.land/vuln/CVE-2026-68524
- **Apache HTTP Server mod_http2 CVE-2026-137827**：nday 记 +POC（12-10，置顶）。nday：https://www.nday.land/vuln/CVE-2026-137827
- **Windows Audio Service 提权 CVE-2026-97799（CVSS 7.8）**：Fortra 发布技术细节，已有公开 PoC；Microsoft 已在 2026 年 10 月更新中修复。X 原帖：https://x.com/moton/status/2131372584923259256 ；https://securityonline.info/cve-2026-97799-windows-audio-service-eop-poc/

## 工具与 GitHub 发布

### 1. ProjectDiscovery SecurityContext：按 CVE／产品检索 62.8M 互联网主机暴露面
- 可按已知漏洞或产品搜索互联网主机，查看仍运行受影响版本的主机；提供 MCP server，可在 AI agent 中使用。示例：仍运行 ProxyLogon 未修补 Exchange 的主机 342 台；运行带 KEV 漏洞版本的 Tomcat 主机 128,855 台。

- X 原帖：https://x.com/pdiscoveryio/status/2131467443063390364
- 文章／条目页：https://securitycontext.com/exposure 、https://mcp.securitycontext.com

### 2. EyeHound：把 BloodHound CE 接入 SOC
- 为 SOAR playbook 提供身份信息增强、Cypher 规则扫描、攻击路径告警与安全态势跟踪。

- X 原帖：https://x.com/ipurple/status/2131517138435203319
- GitHub：https://github.com/MrSacre/EyeHound

### 3. DVWA 新增 AI 模块
- 支持多种模型，可在实验过程中切换，比较不同模型对输入的处理。

- X 原帖：https://x.com/digininja/status/2131324815479050577
- GitHub：https://github.com/digininja/DVWA

### 4. NeversKey Emergency Access 1.0
- 面向 Entra ID 宕机或被入侵场景的应急访问方案：不在服务器安装软件，仅使用原生 Windows 配置，离线根密钥签发短期密钥。

- X 原帖：https://x.com/jessefmoore/status/2131461307576820052
- 文章／条目页：https://www.neverskey.com/emergency-access/

### 5. O站分享：LocalMCP（开源作品）
- 通过内网穿透隧道把本机环境接入网页版 Gemini，由网页端调度本地 Claude Code 或 Cursor CLI；帖子称内置限制越权操作的护栏。此类把本地开发环境暴露给网页端 agent 的工具，部署时应注意隧道暴露面与权限边界（风险评估为编者提示）。

- O站帖子页：https://openorigin.link/msg?id=1234
- GitHub：https://github.com/ssesweb/local-mcp

- 交叉信源：XFeed 新开源 Cloudflare 403，0 条；APP喵窗口内 2 条均为影视类，高信号 0；资源雷达无安全工具类高信号。

## APT / Malware 分析

### 1. GitHub：5 月事件中约 4,300 个内部仓库被复制
- GitHub CISO 更新称，攻击者复制了「approximately 4,300 internal repositories」，并在 11 个内部仓库运行未授权 GitHub Actions 工作流以提取其中可用的密钥；活动限于 GitHub 内部仓库外泄及查询内部 API 与 Slack 中的密钥，客户数据未受影响。入侵源于 TanStack npm 供应链攻击中被植入恶意代码的 Nx Console VS Code 扩展窃取员工笔记本上的 GitHub CLI OAuth token。TeamPCP 曾在论坛声称掌握相关数据。

- X 原帖：https://x.com/Dinosn/status/2131346182001619305
- 文章：https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/

### 2. HashiCorp 事件后续（社区转述，官方未公开更新）
- X 上有研究者称，跨组织 GitHub 记录显示 hashicorp-forge 中第三个被劫持的 bot、私有 vault-enterprise 的分支写入，以及 1 天有效期产物中 43 个绕过 toJSON 屏蔽的命名密钥；HCP Terraform 与 Waypoint 离线超过 44 小时。另有转述称 HashiCorp 私下告知部分客户其「不知道」攻击者是否仍在系统内。以上均为社区说法，未经官方确认。

- X 原帖：https://x.com/N3mes1s/status/2131372538991128996 、https://x.com/cyb3rops/status/2131515376450318762

### 3. 据报 USCYBERCOM 遭入侵，五角大楼软件供应链另遭攻击
- NBC News 援引知情人士称，未知攻击者进入 USCYBERCOM 两个内部网络；国防部另因针对其软件供应链的攻击暂停部分软件开发工作，称计划中的临时停机不影响关键任务能力。

- X 原帖：https://x.com/Dinosn/status/2131305292692697297 、https://x.com/PyroTek3/status/2131469048307482886
- 文章：https://www.bleepingcomputer.com/news/security/hackers-reportedly-breach-us-cyber-command-target-pentagon/

### 4. SOCRadar：暴露的勒索暂存服务器揭示 238 台 FortiGate 被入侵
- 攻击者误将工作目录通过未认证的 Python HTTP 服务暴露，其中有 238 台 FortiGate 的管理员会话与 60 份导出配置；34 份配置由植入的后门管理员账号（如 "forticloud-sync"）导出，18 份配置含被滥用的 Automation Stitch，用于每天恢复后门账号。涉及 27 个国家，关联自称 "Contracon" 的勒索加密器。

- X 原帖：https://x.com/Dinosn/status/2131221245408555380 、https://x.com/BreachBeacon/status/2131169999154827396
- 文章：https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/

### 5. PLUME CASTLE：SharePoint 零日与 NetScaler 固件级 bootkit（后续讨论）
- Google GTIG／Mandiant 报告：疑似中国背景的 PLUME CASTLE 在 2026 年 5 月把 SharePoint CVE-2026-56164 当作零日利用，并在 NetScaler 上部署可在重启、配置重置与固件升级后存活的 FLASHHILL bootkit，Windows 端使用内存驻留的 COLDSTART 框架；目标为北美与欧洲的电信、航空航天等机构。仅打补丁无法清除已植入的 bootkit。

- X 原帖：https://x.com/Dinosn/status/2131346394145284312 、https://x.com/editortargett/status/2131402563060928894
- 文章：https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework 、https://pwn.watch/i/microsoft-sharepoint-server-cve-2026-56164

### 6. Chaos 勒索基础设施被捣毁
- 德国警方宣布，11 月中旬的国际行动查封 Chaos 的 4 台服务器与 9 个域名；乌克兰执法部门逮捕 4 名嫌疑人。警方称 Chaos 与全球 670 多个受害者和超过 5 亿美元赎金要求有关。

- X 原帖：https://x.com/Dinosn/status/2131374109691085193 、https://x.com/Dinosn/status/2131440133031485473
- 文章：https://www.securityweek.com/authorities-dismantle-chaos-ransomware-infrastructure/ 、https://www.bleepingcomputer.com/news/security/police-seize-chaos-ransomware-sites-confirm-link-to-blacksuit/

### 7. Avant 数据泄露影响近 1,100 万人
- 在线贷款平台 Avant 披露，攻击者自 4 月 8 日起利用第三方供应商凭据访问数据，涉及 10,986,148 人，信息可能包括 SSN、政府证件及银行账号等。N0n 勒索组织 12-2 将其列入泄露站。

- X 原帖：https://x.com/Dinosn/status/2131374191182286904
- 文章：https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/

### 8. Citizen Lab：泰国反对党领袖 iPhone 遭 Paragon 间谍软件感染
- 泰国反对党领袖 Natthaphong Ruengpanyawut 的 iPhone 在 2～6 月至少 5 次被 Paragon 雇佣间谍软件入侵，部分功能设计为可在重启与 iOS 更新后存活；未归因到具体客户。

- X 原帖：https://x.com/Dinosn/status/2131311360700993931
- 文章：https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html

### 9. Cleafy：恶意 Chrome 扩展 WalletLink 劫持银行转账
- 扩展经 Windows 恶意软件借助 Chrome 企业策略安装（非应用商店），在用户发起转账时篡改收款方或金额并改写页面，针对意大利与德国 14 个银行应用。发现后建议重装系统并从干净设备重置银行密码。

- X 原帖：https://x.com/Dinosn/status/2131311465005277517
- 文章：https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html

### 10. 其他
- **Principal 遭网络攻击**：资源雷达收录的华尔街见闻报道称，Principal 遭网络攻击，导致美国运通等企业员工无法访问 401(k) 退休账户。资源雷达原文：https://wallstreetcn.com/articles/3787935
- **Secret Blizzard**：俄罗斯国家背景组织使用 .NET 间谍框架 ShadowWraith、FrostyStash 及已知的 Kazuar。X 原帖：https://x.com/lefterispan/status/2131457063729385757
- **TURNTAG**：Censys ARC 对 Dragos 本周发现的 TURNTAG 做互联网扫描数据与攻击者日志对比。X 原帖：https://x.com/stvemillertime/status/2131463818047783347 ；https://censys.com/blog/turntag-by-the-numbers-internet-scan-data-versus-attacker-logs
- **伪装客户投诉的钓鱼投放新型 RMM 工具**。X 原帖：https://x.com/Dinosn/status/2131221219399860292 ；https://www.scworld.com/brief/phishing-campaign-uses-fake-customer-complaints-to-deploy-new-rmm-tool
- **Deloitte 薪资数据据报被窃**（Bloomberg，X 转述）。X 原帖：https://x.com/Teach2Breach/status/2131483672029069492

## SecureFlow 信息流精选

### community
- **Seebug Paper 3547**：论文《一种模型无法适配所有攻击：面向 IEEE 802.11 入侵检测的稀疏专家专业化》（2026-12-11 16:34 北京时间）。原文页从 box 与抓取服务均返回 **521**，未能打开正文，仅据标题收录。https://paper.seebug.org/3547

### blog
- **ZDI-26-1267**：7-Zip CAB LZX 解码器未初始化内存导致远程代码执行（CVE-2026-149744，CVSS 7.0，需用户打开恶意文件或页面），修复于 7-Zip 26.06。https://www.zerodayinitiative.com/advisories/ZDI-26-1267/

### BugBounty
- **HackerOne 3989292**：Apollo Upload Server 配置问题，CVE-2021-39880 单请求稀疏数组 DoS。页面可打开（200）但正文需登录渲染，仅据标题收录。https://hackerone.com/reports/3989292

## AI/TLDR 动态

本窗口 **21** 条，其中 **security 类 2**；Latent Space 新闻订阅源本窗口新简报 **0** 条（最新一篇为 12-10，昨日已收录）；合计 **21** 条。AI/TLDR 的 releases 页面换 UA 后仍 **403**（Cloudflare 挑战），以下依据订阅源标题与摘要。

- 今日 AI 圈重点：OpenAI 发布旗舰模型 **GPT-6.3 Astra**（音频输入、持久推理，可围绕一个目标运行最长 24 小时）；108 名密码学研究人员发表声明，认为 AI 实验室新的代码破解相关限制对防御者伤害大于攻击者；美国众议院 TRACE 法案拟要求 Hugging Face 与 GitHub 对部分开源模型及黑客工具的下载者进行身份核验。
- **安全**：GitLab 在工作项页面嵌入面向 AI agent 的隐藏指令，开发者认为属于提示注入（与 X 上 The Hacker News 报道交叉）——https://ai-tldr.dev/releases/gitlab-hidden-ai-agent-instructions/ ；Anthropic 12 月风险更新称，其最新内部模型使其对「AI 训练自身继任者」风险是否较低更不确定——https://ai-tldr.dev/releases/anthropic-dec-2026-risk-report-updates/
- **安全相关（非 security 类）**：密码学研究人员声明——https://ai-tldr.dev/releases/cryptography-researchers-statement-anthropic-openai/ ；TRACE 法案——https://ai-tldr.dev/releases/us-house-trace-act-open-weight-kyc/ ；Claude Code 2.1.346 收紧沙箱并对 MCP 密钥做脱敏——https://ai-tldr.dev/releases/anthropic-claude-code-2-1-346/
- **模型**：GPT-6.3 Astra、Zyphra ZAYA1.5-8B-Diffusion 开源编码模型、Grafana O11y-1 Flash 与 Gavel-1、Ideogram 4.6 Dev、RaDaR 罕见病推理模型、DeepMind 电网模型 CANOS-PST／CANOS-Switch、Gemini 4 提示缓存计费调整。
- **工具与开源仓库**：Claude Code 2.1.345／2.1.346、Codex CLI 0.177.0、LangChain 1.6.0 工具检索中间件、Gemini in Chrome skills、Instinct 独立 app 与 RCS、OpenFace 基于 BitTorrent 的开源模型永久存档。
- **论文与研究**：Anthropic 关于 AI 能力加速的 2028 预测。
- **行业动态**：Google 将 TensorFlow 2.22 转为仅修 bug 的维护模式。

- 订阅源：https://ai-tldr.dev/feed.xml
- 其他：https://ai-tldr.dev/releases/openai-gpt-6-3-astra/ 、https://ai-tldr.dev/releases/google-tensorflow-2-22-maintenance-mode/ 、https://ai-tldr.dev/releases/openface-open-model-archive/ 、https://ai-tldr.dev/releases/langchain-1-6-0/ 、https://ai-tldr.dev/releases/anthropic-acceleration-in-ai-capabilities/
- Latent Space：本日无新 AI News 简报。https://latent.space/feeds/news.xml 、https://latent.space/news/
- GitLab 隐藏指令（X／THN）：https://x.com/Dinosn/status/2131327058831933570 、https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 返回 200，但最新 pubDate 与 lastBuildDate 均为 Mon, 07 Dec 2026 09:00:00 GMT，源站已约 4 天没有新用例，且 60 条均已在 seen_ids；本窗口新条目 **0**。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **Vite CVE-2026-140097 在野利用**（securityonline.info 转述 Unit 42，原文 defang 照抄）：
  - 攻击者 IP：185.189.160[.]75
  - 暂存 IP：167.254.242[.]39
  - C2 域名：verify.windows-upgrade[.]app
  - 文件：cellbudget.exe，SHA-256 ed8381e7d14b8df61dc73133c030d1cce3e51c867853f192792cf5f1518516f0
  - 来源：https://securityonline.info/cve-2026-140097-vite-dev-server-rce-exploited/
- **FortiGate 后门账号**（SOCRadar 报告，经 BleepingComputer 转述；属狩猎特征）：
  - 后门管理员账号名：forticloud-sync
  - 来源：https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/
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

- X（只读，内置公开读取工具与已连接 X 插件的只读列表接口；无写操作）：
  - Latest 搜索「(CVE OR POC OR exploit OR 0day) -is:retweet」：25 条，12-11 22:58:59～23:00:43 UTC（约 2 分钟）；relevancy 补搜 25 条（12-10 23:05～12-11 21:57 UTC）；英文限定 relevancy 24 条（12-11 00:29～22:29 UTC）；时段切片 4 段各只覆盖该段末尾约 3～10 分钟。
  - 工具搜索「github.com (C2 OR "red team" OR nuclei)」：Latest 4 条、relevancy 4 条（12-11 01:28～18:53 UTC）。
  - 威胁搜索「("malware analysis" OR "threat report" OR "threat actor")」：Latest 25 条（12-11 21:13～23:00 UTC）＋第二页 24 条（18:06～21:12 UTC）、relevancy 25 条（12-10 23:11～12-11 21:22 UTC）。
  - LWiS List：https://x.com/i/lists/1239330068461244424 （3 屏 99＋98＋92 条，去重 289，窗内 273，12-10 21:46～12-11 22:49 UTC，已覆盖窗口起点）
  - 已落盘各组合并去重 403 条，窗内 387 条；威胁组两页、工具组与前三个时段切片为内联返回，已审阅但未计入。
- SecureFlow：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条；sf:id 未见 29，剔除 sfl 已收录 26 后新 3）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community （6 源 200，新 1）；blog 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 源 200，7 天新 1）；页面 https://secureflow.scope-sentry.top/all 、https://secureflow.scope-sentry.top/community 、https://secureflow.scope-sentry.top/blog
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （50 条；本窗口新 11；lastBuildDate Sat, 12 Dec 2026 10:00:00 GMT）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条；未见 egx 100 条，时间 12-10 05:01～19:41 UTC，24 小时窗口内 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land「Just moved」：https://www.nday.land/?since=48h （3 页，去重 115；不在 seen_ids 46：12-11 PAT 35／POC 3／KEV 1，12-10 POC 3／PAT 3／ANA 1；窗口外置顶 4；阶段按行内标记）
- XFeed 新开源：https://xfeed.ai/data.json （Cloudflare 403，换 UA＋Referer 仍 403）；入口 https://xfeed.ai/?kind=opensource （新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （urllib 与 curl HTTP/2 均 SSL UNEXPECTED_EOF；curl --http1.1 加浏览器 UA 返回 200，WebFetch 亦读到同一 RSS：快照 50 条，12-11 15:14:17～22:41:49 UTC，约 448 分钟；过筛高信号 1）
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/ （新简报 0）
- APP喵：https://www.appmiu.com/feed 、首页 https://www.appmiu.com/ （200；12 条，最早 11-29；窗内未见 2／高信号 0）
- O站 OpenOrigin：全站 https://openorigin.link/feed.xml ＋板块源 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （10 个请求均 200）；首页 https://openorigin.link/ 。合并 301 帖，覆盖下限 id 1069（12-10 16:39 UTC），已覆盖窗口起点。窗内未见 66 帖，高信号 1。
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 21／security 2）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1826；12-11 新增 1）
- 周末周刊：今日为周五，本期不加阮一峰周刊节。第 423 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html 留给周六收录，未写入 seen_ids。

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-11-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-11-x-security-digest.md`。  
**验收**：采集通过（XFeed data.json 403、nday 单条页 403、AI/TLDR 条目页 403、tldrsec 403、Seebug Paper 521、securityonline TLS 中断后改用 WebFetch 读到正文，均已如实记录；XFeed／APP喵 高信号 0 不计失败；Latent Space 新简报 0 不计失败）；核验链接通过（报告全部 187 个 URL 已用浏览器 UA 检查，159 个 200；真实链接无 404；404／400 仅出现在 LWiS 固定信源说明中的占位模板，如 `ainews-...`、`{id}`、`{帖子id}`；403／521／TLS 中断项保留并注明，其中 nday Vite 条目页与 securityonline 两篇已用 WebFetch 打开确认）；成稿结构齐全（周五版，无周末节）；box 落盘完成并已更新 state.json（更新前备份 state.json.bak-2026-12-11）；本机拷贝成功，读回 SHA-256 与 box 文件一致。
