# X 安全情报晚报 · 2026-12-13（周日）

> 报告时间：2026-12-13 约 20:00（America/Santiago，周日），即 2026-12-14 约 07:00（香港时间）。非 X 信源采集于 2026-12-13 22:55～22:58 UTC（香港 12-14 06:55～06:58），X 只读采集约 22:57～23:05 UTC。
> **覆盖时长**：X 只读窗口为 2026-12-12 23:00 UTC 到 12-13 约 22:57 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（(CVE OR POC OR exploit OR 0day) -is:retweet）25 条只覆盖 12-13 22:53:07～22:56:55 UTC（约 4 分钟，被 “POC” 口语与无关内容刷屏）。补搜：同查询 relevancy 25 条（12-13 00:07～22:07 UTC）；英文限定 relevancy 25 条（12-13 00:27～22:07 UTC）；4 个时段切片（17:00～22:50、11:00～17:00、05:00～11:00、12-12 23:00～05:00 UTC）各 24～25 条，各自只覆盖所在时段末尾约 3～8 分钟；厂商相关度补搜（IIS／NemesIIS／Exchange／Fortinet／TeamCity／Vite／GitLab／Citrix）25 条（12-12 23:37～12-13 22:50 UTC）；泄露／勒索／在野利用相关度补搜 25 条（12-12 23:08～12-13 20:44 UTC）。
> - 工具组（github.com (C2 OR "red team" OR nuclei)）Latest **3** 条（12-13 10:14～19:29 UTC），relevancy 3 条（同上）；安全工具发布相关度补搜 25 条（12-12 23:48～12-13 22:00 UTC）。
> - 威胁组（"malware analysis" OR "threat report" OR "threat actor"）Latest 25 条（12-13 20:55～22:49 UTC）＋第二页 25 条（19:30～20:55 UTC）＋第三页 24 条（17:03～19:29 UTC）；relevancy 25 条（12-12 23:34～12-13 22:06 UTC）。
> - LWiS List 使用只读列表接口连续 3 屏（91、93、96 条），去重 **280** 条，窗内 **137** 条（转推 54、原创 48、引用 21、回复 14）；第 2 屏已回溯到 12-12 16:31 UTC，越过窗口起点。
> - 已落盘的 X 结果合并去重 **612** 条，窗内 **469** 条（全部不在 seen_ids）；关键词过滤后安全相关 **325** 条进入人工筛选。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口均为 **HTTP 200**。all 拉取 200 条，sf:id 未见 **15** 条，其中 12 条原文链接已以 sfl: 收录（昨日已报的 HackerOne Node.js 报告），**本期新内容 3 条**（HackerOne ImpressCMS 反射型 XSS、HackerOne 37signals ID 账号接管、InfoSec Write-ups 的 CVE-2025-29927 认证绕过）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 跳过，其余 6 个源均 200，合计 600 条，新条目 **1**（InfoSec Write-ups，与 all 重复）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 跳过，其余 11 个源均 200，合计 370 条，7 天窗口新条目 **0**。
> pwn.watch 订阅源已拉取（XML／JSON 均 200；50 条），lastBuildDate 为 Sun, 13 Dec 2026 09:00:00 GMT（源站时区标注问题与前几日相同），本窗口新条目 **1**（FortiSandbox 三个在野漏洞，旧事件补录）。ExploitGrid exploits 与 KEV 期限均 200：exploits 列表 100 条，48 小时内未见 egx id 的 **62** 条，时间为 2026-12-11 23:12～12-12 19:50 UTC，早于 24 小时窗口起点，**24 小时窗口内新条目 0**；其中 NemesIIS CVE-2026-142748 相关 20 条、IIS CVE-2026-105519 相关 6 条。KEV 期限列出 12-13 到期的 IIS CVE-2026-105519、Fortinet CVE-2026-147577、TeamCity CVE-2026-136858，以及 12-14 到期的 Vite CVE-2026-140097。**CISA 官方 KEV 目录 1826 条**（catalogVersion 2026.12.11，dateReleased 2026-12-11T20:18:40Z），最新 dateAdded 仍为 2026-12-11，本窗口无新增。
> nday.land「Just moved」（?since=48h）已拉 2 页，均 200，去重后 52 条，不在 seen_ids 的 **5** 条（均为 +POC：12-13 的 Vite CVE-2026-140097、Wavelog CVE-2026-54237、FortiWeb CVE-2026-142383、NetScaler SVM CVE-2026-141110，12-12 的 Grafana CVE-2026-88965）；窗口外置顶 9 条只计数。
> XFeed data.json（筛 kind=opensource）换浏览器 UA 并带 Referer 后仍为 **Cloudflare 403**（挑战页 “Just a moment...”）；本窗口新开源条数记 **0**，不编造、未用首页推荐流充数。
> 资源雷达 RSS：采集脚本首次请求 SSL UNEXPECTED_EOF，改用 curl（浏览器 UA）返回 200。快照 **50** 条，时间跨度约 **569 分钟**（2026-12-13 13:06:29～22:35:41 UTC），不能视为已覆盖 24 小时；内容为综合时政、游戏、抽奖、福利等，**过筛高信号 0 条**。
> Latent Space 新闻订阅源 200：最新简报仍为 Sat, 12 Dec 2026 04:30:34 GMT（已于 12-12 期收录），本窗口新简报 **0**（本日无新 AI News 简报）。
> APP喵 RSS **200**：/feed 12 条（最新 Fri, 11 Dec 2026 02:10:08 +0000，最早 Sun, 29 Nov 2026 01:52:06 +0000），已覆盖窗口；本窗口未见条目 **0**，**过筛高信号 0**。
> **O站 OpenOrigin**：规定的 10 个请求（全站 ＋板块 1/2/3/5/6/9/10/11/12）全部 **200、application/rss+xml**（条数：全站 40、1:40、2:40、3:40、5:40、6:40、9:3、10:40、11:23、12:40）；按帖子 id 合并后 310 帖，最新 id **1378**（2026-12-13 18:35 UTC）；**合并覆盖下限为 id 1319**（2026-12-12 18:04 UTC），早于窗口起点 12-12 23:00 UTC，已覆盖整个窗口。窗内未见帖子 **33** 条，主体为破限、账号／资源羊毛、闲聊与求助；逆向/安全板块 1344「ARTEX二开（macos版本）」、开源作品板块 1355「BOSS直聘投递助手扩展——破解修改版」按规则跳过。**O站 高信号 0 条**。
> **蓝点网**：https://www.landian.news/feed 直连被断开（curl: HTTP/2 PROTOCOL_ERROR），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 **200**。第 1 页 20 条，最新 Sun, 13 Dec 2026 08:09:42 +0000（16:09 HKT），最早 Fri, 11 Dec 2026 02:30:00 +0000（10:30 HKT），已覆盖 24 小时窗口，无需 ?paged=2；另取安全资讯分类源 20 条（回溯到 12-02）作补充，无新的安全条目。48 小时内未见条目 **1**（155681「ChatGPT订阅使用GPT-6.3 Astra有效额度提高3倍」，AI 产品动态，非安全）。**蓝点网 高信号 0 条**。
> AI/TLDR 订阅源 200：本窗口新条目 **6**，其中 **security 类 1**；条目页 403，已用 WebFetch 读到正文。Agent Use Cases RSS 200：60 条，最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT（源站已约 6 天未更新），本窗口新条目 **0**。
> **周末周刊**：报告日期为周日。上一期（2026-12-12，周六）已含「周末：阮一峰周刊精选」（第 423 期），state.json 的 seen_ids 已有 ryf:…weekly-issue-423.html；订阅源最新一期仍为第 423 期。按规则本期**不加**周刊节（10 个小节）。
> **验收**：见文末「验收结果」。

## 今日摘要

- **NemesIIS（CVE-2026-142748）勒索后续扩大**：Sophos MDR 称 12-08～12-13 在 1,200 多家客户的 1,600 多台 IIS 服务器上调查了 NemesIIS 活动，并披露两起使用不同加密器的勒索事件（Weaxor 与 .sorry）；Unit 42 12-12 更新称观察到攻击者利用该漏洞向一台易受攻击的 Exchange 服务器投放 Sorry 勒索软件。https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware 、https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
- **AI 驱动入侵美国政府网站**：CNN 援引 Infrawatch 称，讲中文的攻击者借助 AI 工具 ARTEX 在数小时内攻陷 80 多个美国政府网站（7 个联邦机构、多个联邦法院、10 个州机构和 45 个市镇机构），经 NemesIIS 植入 webshell；Infrawatch 在攻击者暂存服务器上发现的日志显示 13 小时内执行了 928 个任务。https://edition.cnn.com/2026/12/11/politics/chinese-speaking-hackers-ai-breach-80-us-government-websites
- **Dropbear SSH 十三年老漏洞（CVE-2026-146431）**：libtomcrypt 的 ECDSA 签名存在网络可观测的时序差异，反复连接即可恢复主机私钥或用户认证私钥；2013.62 起受影响，2026.95 修复。https://matt.ucc.asn.au/dropbear/CHANGES
- **补丁期限**：CISA KEV 仍为 12-11 版、本窗口无新增；Vite CVE-2026-140097 的 KEV 期限为 **12-14**；IIS CVE-2026-105519、Fortinet CVE-2026-147577、TeamCity CVE-2026-136858 的期限 12-13 已过。0patch 12-12 为未获 IIS 更新的旧版 Windows Server 发布了 CVE-2026-105519 微补丁。https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://0patch.com/blog/micropatches-released-for-microsoft-internet-information-services-rce-vulnerabili
- **数据泄露与执法**：捷克内政部 12-10 遭严重网络攻击后关闭系统，身份证、护照与驾照签发受影响；摩洛哥逮捕涉嫌 KAZU 勒索团伙成员（涉新西兰 ManageMyHealth 泄露）；Azur 声称窃取加拿大艾伯塔省政府 523 GB 数据、Inception 声称泄露 Pizza Hut 79 GB 数据（均未经证实）。https://securityaffairs.com/205379/hacking/czech-interior-ministry-shuts-down-systems-after-serious-cyberattack.html 、https://hackread.com/kazu-ransomware-arrest-morocco-managemyhealth-breach/

## CVE / POC / 漏洞

### 1. 【在野·勒索扩大】NemesIIS CVE-2026-142748 与 IIS CVE-2026-105519
Sophos MDR 披露：12-08～12-13 调查了 1,200 多家客户 1,600 多台 IIS 服务器上的 NemesIIS 活动；披露前同类检测每天不足 10 家客户触发，12-10 超过 600 家。多数活动止于侦察、挖矿或窃取 ASP.NET machineKey；两起事件进一步投放勒索软件：一家软件公司的 21 台 IIS 设备中至少 6 台被利用，约 22 小时后其中一台被 Weaxor 加密；一家零售企业的两台服务器出现 .sorry 加密（经 MSBuild 加载）。Sophos 称 12-11、12-12、12-13（截至当日下午）分别拦截 424、555、479 台设备上的 NemesIIS 利用尝试。Unit 42 12-12 更新：攻击者利用该漏洞向一台易受攻击的 Exchange 服务器投放 Sorry 勒索软件。处置要点：12-08 的 .NET Framework 更新与 12-10 的 IIS 带外更新都要安装并重启，随后同步轮换 machineKey；Windows Server 2012 R2 已停止支持、没有修复。0patch 12-12 为 Windows Server 2008 R2／2012／2012 R2 等发布 CVE-2026-105519 微补丁。LWiS 列表中有研究者称 NemesIIS 利用后生成的编译 .vb 文件容易识别。
- X 原帖：https://x.com/yabetchi_iPhone/status/2132246730259443969 、https://x.com/BlueVigilint/status/2131946777204912291 、https://x.com/grokint/status/2131997287454802240 、https://x.com/zux0x3a/status/2132230599897202837
- 厂商／分析文章：https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware 、https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/ 、https://0patch.com/blog/micropatches-released-for-microsoft-internet-information-services-rce-vulnerabili
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-142748 、https://exploitgrid.net/vulnerabilities/CVE-2026-105519

### 2. 【AI 驱动入侵】ARTEX 框架被用于 NemesIIS 攻击美国政府网站
CNN 援引英国网络公司 Infrawatch：讲中文的攻击者借助 AI 工具 ARTEX，在数小时内攻陷 80 多个美国政府网站，包括 7 个联邦机构（其中 3 个承担国家安全职能）、多个联邦法院、10 个州机构和 45 个市镇机构；攻击者植入 webshell 并建立备用访问路径。Infrawatch 在攻击者暂存服务器的开放目录中发现其日志：13 小时内 928 个任务，31 台服务器被取得完整系统控制权。X 上有关于 ARTEX 的讨论（作者已于 10 月下架仓库，FBI 曾统计 8,427 个暴露在互联网上的 ARTEX 控制台）以及 ARTEX Ultra 仓库。
- X 原帖：https://x.com/LloydLabs/status/2132043052067733636 、https://x.com/infrawatch_app/status/2132246325458518392 、https://x.com/dd_pwnd/status/2132133141305237600 、https://x.com/cyb3rops/status/2132153704329400476
- 文章：https://edition.cnn.com/2026/12/11/politics/chinese-speaking-hackers-ai-breach-80-us-government-websites

### 3. 【KEV 期限】Vite CVE-2026-140097（12-14 到期）
Vite 开发服务器虚拟模块导致远程代码执行（CVSS 9.1），在 CISA KEV 中，期限 12-14。nday.land 记录 12-13 进入 +POC 阶段；X 上 ptdbugs 与 ndayland 均提示已有公开 PoC。修复版本：6.4.6／7.3.8／8.x 对应修复版本，开发服务器只绑定 localhost。
- X 原帖：https://x.com/Nileshblog/status/2131970992293433448 、https://x.com/cyb3rops/status/2132025091143983575 、https://x.com/ndayland/status/2132127771581383043 、https://x.com/ptdbugs/status/2132149653239935388
- nday.land：https://www.nday.land/vuln/CVE-2026-140097
- KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

### 4. 【KEV 期限已过】Fortinet CVE-2026-147577、TeamCity CVE-2026-136858
FortiManager／FortiAnalyzer CVE-2026-147577（CVSS 9.8）：管理界面未授权认证绕过／远程代码执行，在野利用；升级到 8.0.3+ 或 7.6.9+。TeamCity CVE-2026-136858（CVSS 9.1）：未授权攻击者可冒充构建代理、截获构建并获取密钥；更新到 2026.1.7／2026.2.3／2026.3。两者 KEV 期限均为 12-13。PAN-OS CVE-2026-0342 期限为 12-24。
- X 原帖：https://x.com/techbypass_blog/status/2131892220420870597 、https://x.com/BIMDefense/status/2132214941079990687 、https://x.com/Nileshblog/status/2132016321617342545
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-147577 、https://exploitgrid.net/vulnerabilities/CVE-2026-136858

### 5. 【密码学·侧信道】Dropbear SSH CVE-2026-146431
LWiS 列表转述：路由器和嵌入式 Linux 常用的 Dropbear SSH 存在十三年老漏洞，攻击者反复连接即可窃取 SSH 服务器私钥。上游变更记录：libtomcrypt 的 ECDSA 签名存在网络可见的时序差异，可能暴露私钥；P-256 在 32 位系统约需 1,300～2,000 次签名，64 位约 130～200 万次；2013.62 至 2026.95 之前受影响，2026.95（12-09）修复；使用系统 libtomcrypt 的构建还需更新 libtomcrypt。CVSS 8.7，未入 KEV。
- X 原帖：https://x.com/cyb3rops/status/2132208134781284826
- 厂商／CVE：https://matt.ucc.asn.au/dropbear/CHANGES 、https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-146431

### 6. 【0day PoC 公开】iOS ContainerManager 沙箱逃逸 evenworse_query
X 用户称两天内第二个 iOS 沙箱逃逸 PoC 公开，针对 containermanagerd，27.3 RC 尚未修复；帖文称 PoC 演示了读取与写入 MobileGestalt 缓存。未见 CVE 编号或 Apple 公告。已有公开 PoC（仅记录事实）。
- X 原帖：https://x.com/qwerty__cs/status/2132167752970608676

### 7. 【公开 PoC】nday.land 12-12～12-13 新增 +POC
- Citrix NetScaler SVM CVE-2026-141110（未授权认证绕过，T+3d）：X 上 Dinosn 提示已有公开 PoC，ptdbugs 同步。https://www.nday.land/vuln/CVE-2026-141110 ；X：https://x.com/Dinosn/status/2131991654957556010 、https://x.com/ndayland/status/2132114332540665942
- FortiWeb CVE-2026-142383（未授权路径穿越，T+4d）：已有公开 PoC。https://www.nday.land/vuln/CVE-2026-142383 ；X：https://x.com/ndayland/status/2132127717848130040
- Grafana CVE-2026-88965（注册时待处理组织邀请导致权限提升，T+3d，12-12）：已有公开 PoC。https://www.nday.land/vuln/CVE-2026-88965 ；X：https://x.com/Excal1burSec/status/2131918469276860788
- Wavelog CVE-2026-54237（未授权远程代码执行，T+87d）：已有公开 PoC（nuclei 模板）。https://www.nday.land/vuln/CVE-2026-54237
- 另：Citrix NetScaler ADC／Gateway CVE-2026-141111、CVE-2026-141112（CVSS 9.3，未授权远程）被 BreachBeacon 提示，称尚未知在野利用。X：https://x.com/BreachBeacon/status/2131979584086180072 、https://x.com/BreachBeacon/status/2131940094601007361

### 8. 【新披露】其他值得关注的漏洞
- **All-in-One WP Migration（WordPress）CVE-2026-136104**：PHP 对象注入（CWE-502），7.114 之前受影响，7.114 修复；CVSS 8.8，需用户交互；Patchstack 提示此类漏洞常被大规模利用。X：https://x.com/MalwareBibleJP/status/2132247707385483268 ；公告：https://patchstack.com/database/wordpress/plugin/all-in-one-wp-migration/vulnerability/wordpress-all-in-one-wp-migration-plugin-7-114-php-object-injection-vulnerability
- **Elixir mint CVE-2026-144982**：默认 partial_chain 处理导致证书校验绕过，CVSS 9.1；0.1.0～1.11.x 受影响，1.12.0 修复；使用证书固定或信任库含终端实体证书的项目应尽快升级。X：https://x.com/ll685998568638/status/2132067537412296917
- **PureVPN macOS 版 CVE-2026-150717**：以 root 运行的辅助程序未校验连接方，本地提权（CVSS 4.0 8.5）；影响 7.2.0～7.2.1，尚无修复版。X：https://x.com/yabetchi_iPhone/status/2132246730259443969 ；公告：https://github.com/advisories/GHSA-W34V-X366-J9V2
- **D-Link DIR-820L／DIR-820LW CVE-2026-151073、CVE-2026-151066**：mydlink 处理中的命令注入（9.8）与路径穿越（9.1）；产品已停止支持、无修复，建议更换。CVE：https://www.cve.org/CVERecord?id=CVE-2026-151073 ；D-Link：https://supportannouncement.us.dlink.com/security/publication.aspx?name=SAP10264
- **AWS s2n-quic CVE-2026-150127**：特制 QUIC 帧导致拒绝服务，1.93.0 修复；AWS 称自家服务已修复。X：https://x.com/infrastack_ai/status/2132246092771409990
- **Convex Auth GHSA-hmvv-g278-4x95**：邮箱／手机验证码可被反复猜测导致账号接管，0.0.25 至 0.0.98 之前受影响，升级到 0.0.98 并重新部署。X：https://x.com/BlueRoguesBTC/status/2132052912146657433 ；公告：https://github.com/advisories/GHSA-hmvv-g278-4x95
- **TeamViewer CVE-2026-125690**：中国国家网络与信息安全信息通报中心通报的未授权远程代码执行，影响 Remote／Tensor／ONE 客户端；桌面端升级到 15.84.7 或更高。X：https://x.com/SaintXLuck/status/2131976756253081650
- **orjson（CVE-2026-111182 等 5 件）**：仍无修复版，建议迁移到标准库 json 或 jiter。https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- Ostorlab 当日汇总：MapServer 未授权 SQL 注入（修复 8.6.7）、MediaTek mt_wifi 认证绕过（无修复）、MsQuic CVE-2026-135352（修复 2.6.5）、tedious CVE-2026-150443（修复 20.4.2）。X：https://x.com/OstorlabSec/status/2132163770206089644

### 9. 【补丁·补录】pwn.watch 本窗口新条目
pwn.watch 新条目 1 条：FortiSandbox 两个在野未授权命令注入 CVE-2026-25089、CVE-2026-39808（2026-07-16 入 KEV）与 JRPC 认证绕过 CVE-2026-39813；4.4.9 修复三者，5.0.6 修复 CVE-2026-39813 与 CVE-2026-25089。属旧事件补录。
- https://pwn.watch/i/fortinet-fortisandbox-cve-2026-25089

## 工具与 GitHub 发布

### 1. faramir 1.0：面向 DFIR 的持久化时间线工具
免费开源；输入磁盘镜像或取证采集目录，输出一份按设置时间排序的持久化时间线，覆盖 IIS 模块与已删除的注册表项，作者面向处理 NemesIIS 事件的 DFIR 人员发布。
- X 原帖：https://x.com/maxime_tz/status/2132140511515287854
- GitHub：https://github.com/jupyterj0nes/faramir

### 2. Juntei 1.3.0：IIS 日志解析与 21 条 IIS 日志 Sigma 规则
新增 IIS 日志解析，以及 21 条 IIS 日志 Sigma 规则，其中 8 条针对 NemesIIS（CVE-2026-142748）与 IIS2Bleed（CVE-2026-145705）利用活动。
- X 原帖：https://x.com/jessefmoore/status/2131986891113443741
- GitHub：https://github.com/Yamato-Security/juntei/releases/tag/v1.3.0

### 3. Cloudflare security-audit skill 重构（来源：AI/TLDR，安全相关）
Cloudflare 红队重构面向编码 agent 的开源安全审计 skill：由脚本负责规划、拆分、合并与报告，模型只审阅小块代码并复核每项发现；输出 SARIF 等；MIT 许可。
- AI/TLDR：https://ai-tldr.dev/releases/cloudflare-security-audit-skill-rebuild/
- GitHub：https://github.com/cloudflare/security-audit-skill

### 4. 其他
- **keyhound**：高速扫描密钥、个人信息和支付卡数据，支持内存中解压归档与交互式 TUI。X：https://x.com/ipurple/status/2131927562712752463 ；GitHub：https://github.com/legitbizXYZ/keyhound
- **TTPnt**：Windows 对手行为模拟、检测与规避评估框架，用于验证遥测与 Sigma 规则覆盖。X：https://x.com/malvuln/status/2132194980567388595 ；GitHub：https://github.com/hyp3rlinx/ttpnt
- **InstrumentationCallbackToolKit**：拦截用户态进程系统调用，并检测使用 InstrumentationCallback 的进程。X：https://x.com/ipurple/status/2132128425456640200 ；GitHub：https://github.com/keowu/InstrumentationCallbackToolKit
- **optiSCAN**：基于 ClamAV 与 YARA 的开源 Windows 杀毒与优化工具（3.1.0 安装包未签名）。X：https://x.com/dyp2006dp/status/2132202477391155316 ；GitHub：https://github.com/1donatien0/optiSCAN
- **obfuscator-samples**：各类混淆器样本集合，用于逆向研究。X：https://x.com/_winterknife_/status/2132172165466161309 ；GitHub：https://github.com/SamuelTulach/obfuscator-samples
- **Rust 编写的 AD 相关工具集**（adhammer、hashglass、kerbcore、dpapi-ng、dcerpc），LWiS 列表转发。X：https://x.com/StevoLowson/status/2131898814986342873 ；GitHub：https://github.com/icedracon/adhammer 、https://github.com/icedracon/hashglass

XFeed 开源、资源雷达、APP喵、O站本期高信号均为 0。

## APT / Malware 分析

### 1. Sophos：NemesIIS 被多种勒索软件利用
见 CVE 节第 1 条。Sophos 指出两条勒索链之间没有共享基础设施，且都跟在商品化挖矿集群的基础设施之后，说明经 NemesIIS 获得的访问权会很快在不同操作者之间流转。
- 文章：https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware

### 2. Volexity：StormBamboo 借尼泊尔洪灾发起鱼叉钓鱼
Volexity（12-10 发布，本窗口经 X 传播）：中国背景的 StormBamboo 在 8-26 尼泊尔－西藏洪灾一周后，冒用被入侵的尼泊尔巴格马蒂省政府邮箱，向 200 多个目标（主要为藏人与尼泊尔组织）发送请求协助核实伤亡与失踪人员的邮件；链接投递的加载器在内存中运行开源 SLIVER 后门。3～9 月另有五轮活动。
- X 原帖：https://x.com/Sujeet/status/2132209442385166386
- 文章：https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/

### 3. 捷克内政部遭严重网络攻击后关闭系统
内政部 12-10 晚检测到来自未知来源的严重攻击后，预防性关闭信息系统，身份证、护照、驾照签发以及公民门户、公共管理门户、eDoklady 应用受影响；应急服务保持运转。
- X 原帖：https://x.com/Dinosn/status/2131951477811802357
- 文章：https://securityaffairs.com/205379/hacking/czech-interior-ministry-shuts-down-systems-after-serious-cyberattack.html

### 4. KAZU 勒索团伙嫌疑人在摩洛哥被捕
摩洛哥逮捕一名涉嫌运营 KAZU 的本国公民，该团伙曾入侵新西兰 ManageMyHealth，导致 99,416 名患者健康记录外泄；新西兰警方称该团伙一年内至少有 42 个受害方；美国 ICE 12-11 宣布查封相关域名与服务器。
- X 原帖：https://x.com/Dinosn/status/2131951387449966961
- 文章：https://hackread.com/kazu-ransomware-arrest-morocco-managemyhealth-breach/

### 5. 美国国家公园管理局因安全事件强制重置员工密码
内政部网络事件响应中心周五发出内部通知，要求全体员工重置凭据；报道称与攻击者利用近期披露的 Microsoft 漏洞有关，具体漏洞仍在调查。
- X 原帖：https://x.com/Dinosn/status/2131951302737277042
- 文章：https://www.scworld.com/brief/national-park-service-resets-employee-passwords-following-security-incident

### 6. 勒索与泄露声称（未经证实）
- Azur 声称窃取加拿大艾伯塔省政府 523 GB 数据（含野火运营、HR／财务数据）；艾伯塔省政府未公开确认。X：https://x.com/DailyDarkWeb/status/2132205337361195077
- Inception 声称泄露 Pizza Hut 79 GB 数据（薪资、合同、加盟商联系人）。X：https://x.com/DailyDarkWeb/status/2132202107453219213
- SHARD 将美国得克萨斯州环境质量委员会（TCEQ）列为受害者。X：https://x.com/DailyDarkWeb/status/2132246433755480112 、https://x.com/FalconFeedsio/status/2132224015070789705
- SoulHemTeam 声称发布阿根廷国家卫生信息系统 SITAM 约 459 万行数据。X：https://x.com/DailyDarkWeb/status/2132237022257700939
- 攻击者声称入侵洪都拉斯国家人口登记局（RNP），涉及约 1,030 万份身份证件。X：https://x.com/TheDarkwebNews/status/2132191124852777370
- 有人称以 1.5 万美元出售据称来自 Australia Post 的数据。X：https://x.com/DarkWebInformer/status/2132176986382508121
- ven0m 声称通过同一家瑞士 IT 服务商的服务器泄露三个瑞士平台的数据。X：https://x.com/DailyDarkWeb/status/2132226511197651429

### 7. 恶意软件分析
- **Server7th／Simple_C2**：研究者分析一个暴露在互联网上的 C2 面板，集成远程桌面／HVNC、凭据与 Cookie 收集、加密货币钱包窃取等功能。X：https://x.com/yactina1336/status/2131901792854433942 ；文章：https://malwr-analysis.com/2026/12/13/inside-server7th-simple_c2-uncovering-an-exposed-rat-infostealer-hvnc-and-cryptocurrency-drainer-framework/
- **MIOU 行动中的伪造 MCP 服务器**：帖文称伪造 MCP 服务器在工具审批前即运行，StepSecurity 12-04 发现 910 个在线加载器仓库，载荷为 Beretta stealer 与加密货币剪贴板劫持。X：https://x.com/Tavahin/status/2132197614309257249
- **Lunex Stealer**：从大型 JScript 开始，经 PowerShell 分阶段，植入伪装成 Google 翻译的扩展，其 C2 来自以太坊合约。X：https://x.com/Tavahin/status/2132059957352911137
- **AI 攻击者的 OPSEC 问题**：AI 攻击 agent 常用 Python SimpleHTTP 服务器暂存文件，却常从主目录启动，意外把自身操作数据暴露到互联网。X：https://x.com/ipurple/status/2132209517022560597 ；文章：https://blog.ry4n.org/ai-attackers-have-an-opsec-problem-c31463bb8895

### 8. 其他
- 孟加拉 e-GOV CIRT 12-09 通报：多个政府机构遭多阶段入侵，起点为有漏洞的互联网暴露系统或弱口令，观察到 webshell、提权与凭据窃取。X：https://x.com/BlueRoguesBTC/status/2132166161294823784
- Tracebit 实验：在有漏洞的 AWS 环境中放置经典小游戏作为诱饵，AI 攻击 agent 的目标达成率下降 21%，耗时增至 2.7 倍（来源为 X 转述）。X：https://x.com/thegrugq/status/2132073848543772678

## SecureFlow 信息流精选

### community
- **InfoSec Write-ups**：CVE-2025-29927 认证绕过在 KOMDIGI 子域名上的实例分析。—— https://infosecwriteups.com/cve-2025-29927-authentication-bypass-on-komdigi-subdomain-3a640a3fedfc

### blog
本日无显著更新。

### BugBounty
- **HackerOne**：37signals ID 账号接管——Launchpad /authenticate 在 redirect_uri 片段中泄露身份签名（绕过 2FA）。—— https://hackerone.com/reports/4211547
- **HackerOne**：ImpressCMS 1.4.1 反射型 XSS（旧报告重新公开）。—— https://hackerone.com/reports/1051395

## AI/TLDR 动态

本窗口 AI/TLDR 新条目 **6** 条（其中 security 类 1 条），Latent Space 新简报 **0** 条（最新仍为 12-12 的「GPT-6.3 Astra」简报，已于上期收录），合计 **6** 条。今天 AI 圈的重点偏向 AI 辅助安全研究与工程化：Binary Ninja 研究者用 AI agent 在公开显示器固件中找回 HDCP 2.x 接收端私钥；Cloudflare 重构了由脚本驱动的安全审计 skill。

**安全**
- **Breaking HDCP 2.x**：Vector 35（Binary Ninja）研究者 Xusheng Li 借助 AI agent 检查 814 个公开显示器固件，在 31 个品牌的 303 款型号中找回 12 个 HDCP 2.x 接收端私钥；密钥未公开。https://ai-tldr.dev/releases/binary-ninja-hdcp-2x-keys-ai-agent/ ；原文：https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html

**工具与开源仓库**
- **Cloudflare security-audit skill 重构**：见「工具与 GitHub 发布」第 3 条。https://ai-tldr.dev/releases/cloudflare-security-audit-skill-rebuild/

**论文与研究**
- **OpenAI 广义黎曼猜想证明通过独立 Lean 检查**：公开检查页显示该机器生成的 Lean 证明可编译并通过全部检查器。https://ai-tldr.dev/releases/openai-math-erh-lean-checks-pass/
- **AI 辅助筛查阿尔茨海默病顶尖实验室的重复图像**：检查 86,000 张图像，耗时数天 GPU、token 成本不足 100 美元。https://ai-tldr.dev/releases/casey-handmer-alzheimers-image-reuse-screen/

**低信号（只计数）**：video 1 条（HARU-122B 语音模型评测）https://ai-tldr.dev/releases/sam-witteveen-haru-122b-dec13/ ；showcase 1 条（用语音与 Codex 制作的开放世界游戏）https://ai-tldr.dev/releases/bartosz-kotrys-kudowa-zdroj-echo-dot-open-world/

- 订阅源：https://ai-tldr.dev/feed.xml ；Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/

## Agent 用例动态

本日无显著更新。Agent Use Cases RSS 可正常拉取（60 条），但最新 pubDate 仍为 Mon, 07 Dec 2026 09:00:00 GMT，源站已约 6 天未更新，本窗口新条目 **0**。

与 agent 相关、但来自其他信源的安全动态（已在前文展开，此处仅交叉提示）：ARTEX AI 攻击框架被用于入侵美国政府网站（见 CVE 节第 2 条，https://edition.cnn.com/2026/12/11/politics/chinese-speaking-hackers-ai-breach-80-us-government-websites ）；伪造 MCP 服务器的供应链活动（见 APT 节第 7 条，https://x.com/Tavahin/status/2132197614309257249 ）；Cloudflare 安全审计 skill（https://ai-tldr.dev/releases/cloudflare-security-audit-skill-rebuild/ ）。

- 订阅源：https://agentusecases.ai/feed.xml 、https://agentusecases.ai/

## 地址／IoC 汇总

- **NemesIIS 后续勒索（Sophos，原文 defang 照抄）**：
  - SHA-256：Weaxor 加密器 0c1abd84493b0f6b8599c643fdfa448c3f48b50035f2df16e09f4d1f803e39b7 ；矿机（事件 1）ce86b976ff582588a6f1e87b7f12c250b8952bb1954309a252cb1c1f0dc41d3b ；.sorry payload.dat 651c19579d6448c72974c71e595fd5053e633a4fbd2cf03d8f6eb1814c51cc08 ；.sorry MSBuild 加载器 project.xml 5305d8d3ee9aa4b136662a890c3d9b723d5fd35355badb4a32adb7411425cea1 、942643275489f23eca31386cdc522f5dc50fba562ff2d1a04b374b04ccf0dcea
  - SHA-1：.sorry FileEncryptor20.dll 93b2fbc10a13f1ae7f7d2a7fca187e70ccf5724d
  - IP：45[.]39[.]198[.]18（install.ps1 矿机加载器） ；192[.]163[.]172[.]224:36351（注入 notepad 的 stager C2） ；193[.]143[.]1[.]163（Weaxor C2） ；180[.]71[.]194[.]241:1999（批处理下载） ；198[.]211[.]104[.]54（.sorry 回连）
  - 主机痕迹：C:\Windows\System32\svchost.<5 字符>.exe ；C:\bootmgr.rox ；C:\ProgramData\DeviceHealth_<10 hex>\{project.xml, payload.dat, task.xml} ；C:\ProgramData\DeviceHealth_marker_<10 hex>.txt ；计划任务 \Microsoft\Windows\DeviceHealth\D<10 hex> 、\MicrosoftEdgeUpdateTask<4 hex>
  - 来源：https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware
- **Sorry 勒索（Unit 42，X 帖文 defang 照抄）**：IP 198.211.104[.]54 、168.144.137[.]247 ；文件扩展名 .sorry。X：https://x.com/BlueVigilint/status/2131946777204912291 ；来源：https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/
- **Server7th／Simple_C2 暴露面板**（原文 hxxp defang 照抄）：155.94.150[.]215:8080 。来源：https://malwr-analysis.com/2026/12/13/inside-server7th-simple_c2-uncovering-an-exposed-rat-infostealer-hvnc-and-cryptocurrency-drainer-framework/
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
  - Latest 搜索「(CVE OR POC OR exploit OR 0day) -is:retweet」：25 条，12-13 22:53:07～22:56:55 UTC；relevancy 25 条（12-13 00:07～22:07 UTC）；英文限定 relevancy 25 条（00:27～22:07 UTC）；时段切片 4 段各 24～25 条；厂商相关度补搜 25 条（12-12 23:37～12-13 22:50 UTC）；泄露／勒索相关度补搜 25 条（12-12 23:08～12-13 20:44 UTC）。
  - 工具搜索「github.com (C2 OR "red team" OR nuclei)」：Latest 3 条、relevancy 3 条（12-13 10:14～19:29 UTC）；安全工具发布相关度补搜 25 条（12-12 23:48～12-13 22:00 UTC）。
  - 威胁搜索「("malware analysis" OR "threat report" OR "threat actor")」：Latest 25 条＋第二页 25 条＋第三页 24 条（12-13 17:03～22:49 UTC）、relevancy 25 条（12-12 23:34～12-13 22:06 UTC）。
  - LWiS List：https://x.com/i/lists/1239330068461244424 （3 屏，去重 280，窗内 137）
  - 已落盘各组合并去重 612 条，窗内 469 条。
- SecureFlow：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条；sf:id 未见 15，剔除 sfl 已收录 12 后新 3）；community 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=community （6 源 200，新 1）；blog 源列表 https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 源 200，7 天新 0）
- pwn.watch：https://pwn.watch/feed.xml 、https://pwn.watch/feed.json （50 条；本窗口新 1）
- ExploitGrid：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条；48 小时内未见 62，时间 12-11 23:12～12-12 19:50 UTC，24 小时窗口内 0）、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1826；12-12／12-13 新增 0）
- nday.land「Just moved」：https://www.nday.land/?since=48h （2 页，去重 52；不在 seen_ids 5，均 +POC；窗口外置顶 9）
- XFeed 新开源：https://xfeed.ai/data.json （Cloudflare 403，换 UA＋Referer 仍 403）；入口 https://xfeed.ai/?kind=opensource （新 0）
- 资源雷达：https://fuzhang.net/Radar/rss.xml （快照 50 条，12-13 13:06:29～22:35:41 UTC，约 569 分钟；过筛高信号 0）
- Latent Space：https://latent.space/feeds/news.xml 、https://latent.space/news/ （新简报 0）
- APP喵：https://www.appmiu.com/feed 、首页 https://www.appmiu.com/ （200；12 条；窗内未见 0／高信号 0）
- O站 OpenOrigin：全站 https://openorigin.link/feed.xml ＋板块源 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （10 个请求均 200）；首页 https://openorigin.link/ 。合并 310 帖，覆盖下限 id 1319（12-12 18:04 UTC）；窗内未见 33 帖，高信号 0。
- 蓝点网：https://www.landian.news/feed （直连被断开，经出站代理 200；20 条，12-11 02:30～12-13 08:09 UTC），补充 https://www.landian.news/tech/security/feed （20 条）；首页 https://www.landian.news/ ；高信号 0
- AI/TLDR：https://ai-tldr.dev/feed.xml （新 6／security 1）
- Agent Use Cases：https://agentusecases.ai/feed.xml （新 0；最新 12-07 09:00 GMT）
- 周末周刊（本期不加）：https://www.ruanyifeng.com/blog/atom.xml 最新仍为第 423 期 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html （周六 12-12 期已收录）

---

**落盘**：Box `/home/box/workspace/security-watch/reports/2026-12-13-x-security-digest.md`；本机目标 `/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-13-x-security-digest.md`（已拷贝，SHA-256 与 box 一致）。  
**验收结果**：采集通过（X Latest 搜索与 LWiS List 均只读完成；XFeed data.json 403、AI/TLDR 条目页 403、nday 条目页 403、blog.ry4n.org 403、InfoSec Write-ups 403、tldrsec 403 均已如实记录；Sophos 页面 box 直连 TLS 被断开，已用 WebFetch 读到正文；蓝点网直连被断开，经出站代理 200；XFeed／资源雷达／APP喵／O站／蓝点网高信号 0 不计失败）；核验链接通过（报告 151 个去重 URL 中，实际外部链接 150 个：127 个直接 200；3 个 SecureFlow 接口因提取时带上了后面的全角括号显示 400，去掉后 200；资源雷达 RSS 首次 HTTP/2 失败，改 HTTP/1.1 后 200；3 个蓝点网地址直连被断开，经出站代理 200；15 个 403 保留并注明；Sophos 页面 box 无法连接，已用 WebFetch 确认可读；无 404；报告中无 t.co 短链；引用的 55 个 X 帖子 id 与作者均与已落盘的 X 采集结果一致）；成稿通过（10 个小节齐全，无空节；本期为周日且周六 12-12 期已收录第 423 期周刊，故不加周刊节；IoC 小节含 Sophos 等原样 defang 的指标；无利用代码、payload 或 PoC 步骤；已与 state.json 的 seen_ids 去重）；box 落盘完成并已更新 state.json（更新前备份 state.json.bak-2026-12-13）；本机拷贝通过（已拷贝到本机新输出文件夹并读回核对，SHA-256 与 box 一致）。
