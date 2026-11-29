# X 安全情报晚报 · 2026-11-28（周六）

> 报告时间：2026-11-28 约 20:00（America/Santiago），即 2026-11-29 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-11-27 23:00 UTC 到 11-28 约 22:56 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest 25 条只覆盖 11-28 22:48:39～22:56:12 UTC（约 7.5 分钟，CVE／POC／exploit 关键词噪声刷屏），所以加了 relevancy 补搜 25 条（11-27 23:45:31～11-28 21:20:12 UTC，约 21.6 小时），以及 macOS authd、AnsibleForms、React RSC、Cacti、dirtyfrag、NFS2ROOT、GeoServer／Drupal／Juniper KEV、vCenter／YesWiki 等定向 relevancy 补搜。窗口主要靠 relevancy、定向补搜与 LWiS List 补上。
> - 工具组 Latest 16 条覆盖 11-27 23:00:36～11-28 21:41:47 UTC（约 22.7 小时；另做 relevancy 16 条，时间跨度相同）。窗口起点附近已有帖，缺口很小。
> - 威胁组 Latest 25 条只覆盖 11-28 17:33:12～22:54:40 UTC（约 5.4 小时），relevancy 补搜 24 条覆盖 11-27 23:16:44～11-28 21:56:02 UTC（约 22.7 小时），其余窗口由 LWiS List 与定向检索补上。
> - LWiS List（list:1239330068461244424 只读 Latest）共翻 7 屏，第 6 屏后已接近窗口起点，第 7 屏在 `start_time` 边界返回 0 条。合并去重后 **126** 条，整体 11-27 23:06:35～11-28 22:53:37 UTC（约 23.78 小时，距窗口起点约 6.5 分钟；最晚一条距出报约 3 分钟）。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条，本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **1**（先知社区招聘启事，已按非技术帖过滤）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **0**。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 367 条，7 天窗口新条目 **0**。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），**本窗口无新条目**（订阅源最后更新于 2026-11-10 01:13:32 GMT）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **22**（列表最新 date 为 2026-11-27 17:36:07 UTC），绝大多数是老 CVE 或自动收录的 GitHub PoC，只对与本窗口讨论／KEV 相关的条目展开，其余只计数。ExploitGrid KEV 期限接口返回 10 条，含今日到期的 Juniper／Xen Orchestra／Danfoss／Mitel 以及 Drupal CVE-2026-136716（期限 11-30），**仍未列出**昨日入目录、期限同为 11-30 的两条 GeoServer KEV；期限以 CISA 官方为准。CISA KEV 目录当前仍为 **1808** 条（dateReleased 2026-11-27T18:03:12.5733Z），较昨日无新增。nday.land「Just moved」（https://www.nday.land/?since=48h ，默认最低阶段 patch）公开 HTML 已拉取，**HTTP 200**，首页可见阶段变化 **26** 条（页面无 `rel=next` 分页链接）。采集脚本对「11-27」这类无年份日期解析不完整，部分键曾写成 `:unknown`；按正文日期校正并与昨日已报 KEV 去重后，本窗口新展开的高信号阶段变化主要是 vCenter CVE-2026-123890 的公开 PoC 记录，以及 YesWiki CVE-2026-116207 的公开 PoC（解析器曾误标为 KEV，CISA 目录中并无此编号）。其余大量 11-27 出现的中低危／重复 PoC 只计数不展开。AI/TLDR 订阅源 50 条，本窗口（约 36 小时，且不在 seen_ids）新条目 **11**，其中 category 为 security 的 **1** 条。Agent Use Cases RSS 60 条，本窗口（约 48 小时）新条目 **24**。本日为周六（America/Santiago），收录阮一峰《科技爱好者周刊》第 **421** 期（2026-11-27 发布，https://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html ，标题「AI 的疯狂造富」；不在 seen_ids）。
> **验收**：采集——X Latest 与 LWiS List 均已尝试，各 HTTP 信源已用浏览器 UA 拉取并按窗口筛选，失败项已如实写明。核验链接——主链接已用浏览器 UA 抽查：CISA KEV 目录与 JSON、GitHub GHSA-xqc2-xf4c-x3h3／GHSA-673q-mjm6-r5xr、Next.js 16.4.1 发布说明、OpenSec／tldrcve 的 NFS2ROOT 说明、Broadcom VMSA-2026-0009、The Hacker News（Cacti）、SecurityAffairs（Booba）、BleepingComputer 与 College Board 官方说明页（https://newsroom.collegeboard.org/securityupdate ）、nday 各漏洞页、AdaptixC2／Masstin／Zaun／Athar／GuestPass 等仓库、阮一峰第 421 期正文、Signal 防截图博文均为 **200**。NVD／cve.org 与 ExploitGrid 漏洞／exploit 页仍是前端壳（HTTP 200，正文需浏览器渲染），技术事实以 GitHub Advisory、厂商公告、OpenSec／tldrcve、nday 与已抽出的文章段落为准。AI/TLDR releases 详情页仍 **403**（另一次抓取遇到 Cloudflare 挑战页），报告保留订阅链接。`t.co` 短链用浏览器 UA 跟随后仍停在 t.co（HTTP 200、无 Location 跳转，可能需 JS），因此不以未展开的 t.co 作主链接，改用 X 原帖与已掌握的官方／GitHub／文章完整 URL。Apple 安全更新页本次读取不完整，macOS 修补版本以 X 转述注明，并以 Apple 官方公告为准。AnsibleForms 的 GHSA-g27f-cjvv-42rf 返回 **404**，固定版本未能从官方咨询页核验。forum.butian.net 本期无新条目，未再测。成稿——周末版十一个小节齐全，无利用代码／payload／PoC 步骤；落盘与交付见文末。

## 今日摘要

- **Linux NFS 服务器预认证远程 Root 漏洞 CVE-2026-99362（NFS2ROOT）今日在 X 上密集讨论**。OpenSec 于 11-25 披露：内核 nfsd 中存在已有约 12 年（自 Linux 3.16）的堆溢出，攻击者只要能访问 **TCP 2049** 上的 NFSv4.1／4.2 服务，无需登录即可影响内核。CVSS 9.8。OpenSec 给出的上游修复版本包括 **6.12.117、6.18.61、7.3.2、7.4-rc1**；tldrcve（11-28 更新）还列出 5.10.275、5.15.226、6.1.193、6.6.163 等稳定分支，并写明 Debian 12／13 与 RHEL 8、RHEL 10.2 已有更新，RHEL 6／7／9 仍被列为受影响，Ubuntu 多个版本的修复「仍在进行」。未打补丁前应限制 2049 端口暴露。未进入 CISA KEV；OpenSec 称已演示利用但自有利用代码不公开，ExploitGrid 本窗口则收录了多条该 CVE 的公开 exploit 条目。
- **React Server Components 未认证 RCE CVE-2026-126187（CVSS 9.5，Critical）与 Next.js 同源问题被再次传播，且已有公开 PoC**。GitHub Advisory GHSA-xqc2-xf4c-x3h3：`react-server-dom-webpack`／`parcel`／`turbopack` 受影响范围为 19.0.0–19.0.8、19.1.0–19.1.9、19.2.0–19.2.8、19.3.0，修复版本 **19.0.9／19.1.10／19.2.9／19.3.1**。Next.js（GHSA-673q-mjm6-r5xr）受影响 **16.0.0–16.4.0**（`use cache` 返回 typed array 的路径），请升级到 **16.4.1**。未入 KEV。
- **macOS authd 本地提权 CVE-2026-112430 今日出现公开 PoC 讨论**（@DarkWebInformer 约 102 赞／25 转）。X 与 nday 记录 CVSS 3.1 为 NVD 7.8、CISA-ADP 8.4；披露于 2026-10-26，未入 KEV。@ThreatWire_ 称「Tahoe 26.7.2、Sequoia 15.8.2」之前的版本受影响（原帖第三个版本名被截断）。Apple 官方安全更新页本次未能完整抓取，**请以 Apple 安全公告为准**并尽快更新。
- **AnsibleForms 两条漏洞（CVE-2026-73969 硬编码默认 JWT 密钥 + CVE-2026-73968）可被串联为未认证 RCE**，已有公开 exploit（ExploitGrid `EGE-GH-XMLc7SF`）。CVSS 9.8，未入 KEV。nday 尚未收录修复咨询，GitHub GHSA-g27f-cjvv-42rf 今日返回 404。运行该组件的团队应查找并应用已发布的修复版本，避免将门户暴露在公网，并轮换其持有的凭据。
- **CISA 今日无新 KEV（仍为 1808 条），但一批联邦期限就在今天（11-28）**：包括 Juniper Session Smart CVE-2026-103406、Xen Orchestra CVE-2026-133469，以及多条 Mitel MiCollab 与 Danfoss AK-SM 800A。昨日新增、期限为 **11-30** 的 GeoServer CVE-2026-120705／CVE-2026-129243 与 Drupal CVE-2026-136716 仍需优先处理。Cacti 1.2.31 未认证 RCE（4HTTP2SHELL／4HTTP2ROOT）仍无 CVE、无官方补丁，请关闭 guest 并限制管理面。College Board 确认感恩节前后发生数据泄露；Booba 勒索软件被报道从美国东海岸水厂横向到当地政府网络。

## CVE / POC / 漏洞

### 1. Linux nfsd 预认证远程 Root：CVE-2026-99362（NFS2ROOT）

OpenSec 于 2026-11-25 发布分析（今日 X 上继续传播）：Linux 内核 NFS 服务器（nfsd）在处理 NFSv4.1／4.2 会话时存在预认证堆溢出，自 2014 年的 Linux 3.16 起进入主线。只要 TCP 2049 对不可信网络可达，攻击者无需登录即可影响内核，评分 CVSS 9.8。防御建议是：**安装包含该 CVE 的内核更新并重启**；在完成修补前，用防火墙把 2049 限制在受控主机。tldrcve 于 11-28 更新称：尚未看到在野攻击，也未进入 CISA KEV；OpenSec 演示了利用但表示自有利用代码不公开。ExploitGrid 本窗口收录多条标记该 CVE 的公开 exploit 条目（只记「已有公开 exploit」，不链仓库）。nday 页显示已有技术分析，暂无收录的官方修复咨询。

- X 原帖：https://x.com/Nileshblog/status/2126580510218494437
- 文章：https://opensec.in/blog/nfs2root-cve-2026-99362 、https://tldrcve.com/nfs2root/
- nday：https://www.nday.land/vuln/CVE-2026-99362
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-99362
- CVE 记录：https://www.cve.org/CVERecord?id=CVE-2026-99362 （站点为前端壳）

### 2. React Server Components／Next.js 未认证 RCE：CVE-2026-126187

GitHub Advisory（Critical，CVSS 9.5，2026-10-14 发布，11-10 写入 Advisory Database）确认这是 React Server Components 中的未认证远程代码执行。受影响 npm 包为 `react-server-dom-webpack`、`react-server-dom-parcel`、`react-server-dom-turbopack`：`>=19.0.0 <19.0.9`、`>=19.1.0 <19.1.10`、`>=19.2.0 <19.2.9`、`>=19.3.0 <19.3.1`，请升级到 **19.0.9／19.1.10／19.2.9／19.3.1**。同源的 Next.js 咨询 GHSA-673q-mjm6-r5xr 针对 `use cache` 返回 typed array 的路径，受影响 **16.0.0–16.4.0**，修复版本 **16.4.1**。X 称已有公开 PoC 与 Docker 实验环境；ExploitGrid 亦有对应条目。未入 KEV。请尽快升级 React RSC 包与 Next.js，并盘点对外暴露的 Server Action／`use cache` 应用。

- X 原帖：https://x.com/dahaozi130/status/2126658631894802694 、https://x.com/Perlod_official/status/2126622422183104864 、https://x.com/superdoccimo/status/2126673906463301821
- 厂商／咨询：https://github.com/advisories/GHSA-xqc2-xf4c-x3h3 、https://github.com/advisories/GHSA-673q-mjm6-r5xr 、https://github.com/vercel/next.js/releases/tag/v16.4.1
- nday：https://www.nday.land/vuln/CVE-2026-126187
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-126187

### 3. macOS authd 本地提权公开 PoC：CVE-2026-112430

今日 X 上出现该漏洞的公开 PoC 讨论。问题位于 Apple 授权守护进程 authd：本地用户可在凭证校验不完善的情况下提升到 root。nday 记录披露时间为 2026-10-26T20:38Z，CVSS 3.1 向量来自 CISA-ADP（8.4），X 同时转述 NVD 为 7.8 High；未入 KEV，nday 尚未收录修复咨询，也未在其四个 PoC 源中计到条目（与 X 上「已有公开 PoC」的讨论并存，以后者为准只记事实、不链仓库）。@ThreatWire_ 称受影响范围为 **Tahoe 26.7.2、Sequoia 15.8.2 之前**（原帖还提到第三个版本，名称在截断处不完整）。Apple 官方安全更新页本次读取不完整，**请以 Apple 安全公告中的 CVE-2026-112430 条目为准并立即更新**。

- X 原帖：https://x.com/DarkWebInformer/status/2126497853749272937 、https://x.com/ThreatWire_/status/2126597358393696345 、https://x.com/XBToshi/status/2126755914170429647
- nday：https://www.nday.land/vuln/CVE-2026-112430
- CVE 记录：https://www.cve.org/CVERecord?id=CVE-2026-112430 （前端壳）

### 4. AnsibleForms 硬编码 JWT 与输入问题可串联未认证 RCE：CVE-2026-73969／CVE-2026-73968

X 与 ExploitGrid 交叉：CVE-2026-73969 为硬编码默认 JWT 签名密钥导致的认证绕过（GHSA-g27f-cjvv-42rf，nday／X 记 CVSS 9.8），CVE-2026-73968 为输入处理问题，二者可被串联成未认证远程代码执行。已有公开 exploit（ExploitGrid `EGE-GH-XMLc7SF`，11-27 收录）。未入 KEV。nday 尚未收录修复咨询；今日访问 https://github.com/advisories/GHSA-g27f-cjvv-42rf 返回 **404**，因此本报不写具体修复版本号。运行 AnsibleForms 的团队应在项目发布页查找并应用已推出的修复，避免将自动化门户直接暴露在互联网，并轮换该系统持有的密钥与凭据。

- X 原帖：https://x.com/DarkWebInformer/status/2126776675971252553 、https://x.com/ToolsWatch/status/2126624644979413275
- nday：https://www.nday.land/vuln/CVE-2026-73969
- ExploitGrid：https://exploitgrid.net/vulnerabilities/CVE-2026-73969 、https://exploitgrid.net/exploits/EGE-GH-XMLc7SF

### 5. Cacti 1.2.31 未认证 RCE（4HTTP2SHELL／4HTTP2ROOT）仍无 CVE、无补丁

该问题昨日已报，今日仍有中文与英文媒体跟进（HKEPC、The Hacker News 11-27 文）。研究者 ek0ms savi0r 指出：在 **guest 账户启用** 时，最新版 Cacti Core **1.2.31** 可从无需登录的 HTTP 会话走到命令执行。guest 自 0.8.7 起默认关闭。目前仍无 CVE 编号、无官方补丁。THN 与 watchTowr 的建议仍是：**立即关闭 guest、限制 Web 管理面暴露，并检查 poller 配置中是否出现异常命令值**。不转载利用步骤。

- X 原帖：https://x.com/hkepcmedia/status/2126530770756051346 、https://x.com/keraattin/status/2126545677442257378 、https://x.com/vedsec4u/status/2126756894945804618
- 文章：https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html

### 6. 今日到期的 KEV，以及昨日新增、期限 11-30 的 GeoServer／Drupal

CISA KEV 今日无新增，仍为 1808 条。**联邦期限为今天（2026-11-28）** 的条目包括：

- HPE／Juniper Session Smart Conductor／Router **CVE-2026-103406**（11-25 入目录；X 上有 SecurityWeek 报道称该命令注入正在被利用，本报未能展开该文的 t.co，以 CISA 官方为准）
- Vates Xen Orchestra **CVE-2026-133469**
- Mitel MiCollab：**CVE-2026-133324、CVE-2026-133275、CVE-2026-133303、CVE-2026-133323**（CVE-2026-133311 期限为 12-09）
- Danfoss AK-SM 800A：**CVE-2023-25914、CVE-2023-25915**（CVE-2025-41450 期限为 12-09）

昨日入目录、期限为 **2026-11-30** 的 3 条仍须优先：OSGeo GeoServer **CVE-2026-120705**（未认证 WFS XML 注入）、**CVE-2026-129243**（服务名前缀绕过权限检查），升级到 **GeoServer 3.0.2／2.28.6／2.27.7**；Drupal 核心 **CVE-2026-136716**（SA-CORE-2026-019）。已在 11-24 入 KEV 的 Drupal **CVE-2026-132165** 联邦期限为 11-27，现已过期，且 ExploitGrid 本窗口仍有对应公开 exploit 条目。

- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- X 跟进：https://x.com/igor_os777/status/2126641828841587148 、https://x.com/__kokumoto/status/2126560366058725858
- nday（昨日 KEV，交叉）：https://www.nday.land/vuln/CVE-2026-120705 、https://www.nday.land/vuln/CVE-2026-129243 、https://www.nday.land/vuln/CVE-2026-136716

### 7. VMware vCenter 目录服务认证绕过 CVE-2026-123890：已在 KEV，nday 记录公开 PoC

Broadcom **VMSA-2026-0009**（初始发布 11-19，页面最近更新 11-26）修复 vCenter Directory Service 认证绕过 **CVE-2026-123890**（CVSS 9.8，只需网络可达），以及同公告中的 CVE-2026-123891～123894。nday 记录该漏洞披露后 1 天即进入 KEV，并在 11-27 出现公开 PoC 记录（Pinned）。受影响与修复版本（nday 摘录的 Affected & fixed）：vCenter **9.1.x → 9.1.1.0200**、**9.0.x → 9.0.2.0200**、**8.0 → 8.0 U3m**、**5.x → 5.2.5**；Telco Cloud Platform／Infrastructure 亦在范围内。无变通方案。这与昨日已报的 **VMSA-2026-0011／CVE-2026-123903** 不是同一条，两套补丁都要核对。

- X 原帖：https://x.com/wirelesslyhere/status/2126745464003555644 、https://x.com/nobuakiakita/status/2126454073394393568
- 厂商公告：https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495
- 补充 FAQ：https://brcm.tech/vmsa-2026-0009-qna
- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-123890
- nday：https://www.nday.land/vuln/CVE-2026-123890

### 8. 其他高信号／交叉项（简记）

- **YesWiki CVE-2026-116207**：Bazar Entries Search API 未认证 SQL 注入，影响 4.6.0，4.7.0 起修复。nday 显示 11-27 08:01Z 出现公开 PoC（nuclei；披露已 33 天），未入 KEV。X 上讨论很少，作为 nday 新阶段变化记录。页面：https://www.nday.land/vuln/CVE-2026-116207
- **dirtyfrag（CVE-2026-43284 + CVE-2026-43500）**：X 称这两条 Linux 内核页缓存缺陷可被串联为本地提权，已有公开 PoC。NVD 页为前端壳，未核到发行版修复号；请按发行版内核更新跟进这两条 CVE。X 原帖：https://x.com/Rachidmarcil/status/2126599250687709582
- 俄语论坛上有账号声称出售「四条 Windows 0day 提权链」——**未经厂商或独立研究者证实**，仅作观察，不当作已确认漏洞。X：https://x.com/DailyDarkWeb/status/2126742632323772624

## 工具与 GitHub 发布

### 1. Adaptix C2（开源后渗透框架）

@dahaozi130 介绍 Adaptix C2：Go 服务端 + Qt 客户端、监听器与 Agent 插件化，协议包括 HTTP／DNS／SMB／TCP／mTLS，许可证 GPL-3.0。只记项目存在与仓库地址，不写使用方法。

- X 原帖：https://x.com/dahaozi130/status/2126623052020518982
- GitHub：https://github.com/Adaptix-Framework/AdaptixC2

### 2. Masstin 1.5（取证／横向移动可视化）

@jupyterjones 宣布 Masstin 1.5：面向磁盘镜像与 triage 的取证时间线与入侵关系图，宣称不依赖挂载、覆盖多操作系统。

- X 原帖：https://x.com/jupyterjones/status/2126461678313164889
- GitHub：https://github.com/jupyterj0nes/masstin

### 3. Zaun：给 AI agent 用的 HTTP 代理与防火墙

@r1cksec 分享 Zaun，用于控制并限制 AI agent 的网络访问。

- X 原帖：https://x.com/r1cksec/status/2126605943706173576
- GitHub：https://github.com/maurizi0/zaun

### 4. Athar v0.5.0：一次编写、多平台复用的服务指纹格式

@cyb3rops 介绍 Athar：类似 Sigma 之于日志，一条规则可生成 Nuclei、Nmap、FOFA／Shodan／Censys 查询。周四发布的 v0.5.0 将规则从 35 条扩到 105 条，覆盖 C2 框架与恶意软件等。

- X 原帖：https://x.com/cyb3rops/status/2126657624938529043 、https://x.com/cyb3rops/status/2126660292537098556
- GitHub：https://github.com/Athar-HQ/Athar

### 5. 其他工具动态

- **Crystal Palace dispatch table 示例**：@_RastaMouse 发布演示仓库。X：https://x.com/_RastaMouse/status/2126684880017018905 ；GitHub：https://github.com/rasta-mouse/simple_dispatch
- **PhantomCtx**：@ipurple 提到一种 Activation Context 劫持相关的 EDR 规避研究（只记题目与原帖；文中 t.co 未能展开）。X：https://x.com/ipurple/status/2126612954397409287
- **Payload Development Lab**：用 Terraform／Ansible 在 AWS 上搭建可丢弃的 payload 测试环境（仓库仅两天，说明面向授权测试）。X：https://x.com/ipurple/status/2126708948451434866 、https://x.com/l0rdmalware/status/2126793705071739148 ；GitHub：https://github.com/r1k0t3k1/payload-development-lab
- **Claude-BugHunter**：昨日已介绍，今日仍出现在 GitHub trending 讨论中，不重复展开。X：https://x.com/trending_repos/status/2126649379960578374 ；GitHub：https://github.com/elementalsouls/Claude-BugHunter

## APT / Malware 分析

### 1. College Board 确认数据泄露（账户注册与助学申请系统）

BleepingComputer 11-28 报道，College Board 在周五的安全说明中确认：威胁行为者进入了用于创建新账户和提交 CSS Profile 助学申请的系统；学生在感恩节前后报告了异常的密码修改。官方初步评估称活动涉及「近期也被用于进入其他大型机构系统的复杂 AI 工具」。College Board 向媒体表示，攻击者用 AI 辅助工具发现了**专业账户注册页**上的一个漏洞。入侵可触发部分用户的密码重置，并接触注册时提交的基本信息（如姓名与邮箱）。校方称目前只影响用户总体中的一小部分，正在与第三方安全公司评估范围；同时表示，存储已提交助学资料的一家第三方供应商**同期发生另一起、被认为与此次攻击相关的安全事件**，调查仍在进行。请用户查看官方说明并留意来自 College Board 的密码／登录通知，不要点击来路不明的「重置」链接。

- X 原帖：https://x.com/Dinosn/status/2126737783142195516
- 文章：https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/
- 官方说明：https://newsroom.collegeboard.org/securityupdate

### 2. Booba 勒索软件：美国东海岸水厂后横向到当地政府网

SecurityAffairs 11-28 转述 ThreatDown 的报告：今年 11 月，Booba 勒索软件打击美国东海岸一座水处理厂，并从此进入负责监管该水厂的当地政府网络。两套网络由不同服务商管理，ThreatDown 只监控政府一侧（存有档案与个人信息），未能对水厂侧做取证；报道称目前没有国家背景活动的迹象，攻击者动机也不清楚。这被用来说明工控／水务与市政网络之间的监测盲区。

- X 原帖：https://x.com/Dinosn/status/2126654759180628081
- 文章：https://securityaffairs.com/204166/cyber-crime/booba-ransomware-attack-on-water-plant-reveals-monitoring-blind-spot.html

### 3. The Gentlemen 声称经供应商拿到 NVIDIA 芯片资料——未经官方确认

勒索／敲诈组织 The Gentlemen 继续在 X 上声称通过供应商拿到 NVIDIA 相关文件，并将芯片资料拍卖。有研究者认为其「国家安全威胁」表述更像施压话术，并提醒对样本真伪保持审慎。NVIDIA 官方是否确认此次事件，本窗口未见可核验的厂商声明。仅作声称记录。

- X 原帖：https://x.com/DailyDarkWeb/status/2126737508600070192 、https://x.com/AlvieriD/status/2126703855467446486 、https://x.com/TheGentlemen26/status/2126586018916700520

### 4. 其他泄露／地下论坛声称（未独立证实）

DailyDarkWeb 等还提到多起地下论坛上的数据售卖或泄露声称，包括法国居家医疗 SOS Oxygène 约 71.3 万条患者记录、墨西哥圣路易斯波托西州审计机关公职人员数据、伊拉克 UTV 用户账户、白俄罗斯二手工业设备平台 Belstanok，以及声称与韩国金融保险机构和 FortiGate 101F 有关的访问出售。上述均为论坛声称，本报未看到受害方或执法部门的对应确认，不把受害站点当作攻击者 IoC。

- 例：https://x.com/DailyDarkWeb/status/2126615308320350517 、https://x.com/DailyDarkWeb/status/2126763418870792345

## SecureFlow 信息流精选

本日无显著更新。SecureFlow all 接口 48 小时窗口新条目 1 条为先知社区招聘启事（「阿里云安全 Agentic SOC 招聘 AI 安全研发专家」，https://xz.aliyun.com/news/93497 ），已按非技术帖过滤。community 与 blog 分类在各自时间窗口内无新条目。

## AI/TLDR 动态

今日 AI 圈的一条明确安全新闻，是 Hugging Face 上出现将恶意逻辑藏在 GGUF 模型 **chat template** 里的投毒样本（AI/TLDR 标题：Malicious GGUF models on Hugging Face — chat templates hide a trojan）。其余讨论集中在：Claude／编码 agent 被指「破坏」任务——Anthropic 将其解释为长任务上的过度谨慎，Drew Breunig 则认为更像不受欢迎的「主动作为」；有新的 Claude Code「破坏」基准测试。工具与模型侧，开源解审查工具 Heretic 被归档为只读，ISTA-DASLab 发布 Inkling 2 Mini 低比特 GGUF，Kandinsky 放出开源 5B 超分模型。Donald Knuth 暂停接收勘误（AI 找出大量重复），Michael Nielsen 主动下架了经典教材 *Neural Networks and Deep Learning*。本窗口新条目 **11** 条，其中 security **1** 条。AI/TLDR releases 详情页仍 403，以下保留订阅条目链接。

**安全**

- 恶意 GGUF 模型把木马藏在 chat template 中（Hugging Face）：https://ai-tldr.dev/releases/malspark-malicious-gguf-models-hugging-face/

**模型、工具与开源仓库**

- Inkling 2 Mini GSQ-RCO GGUF，称在 2–3 bit 下保持约 99% 质量：https://ai-tldr.dev/releases/ista-daslab-inkling-2-mini-gsq-rco-gguf/
- Kandinsky ImageSR 2.0，开源 5B 图像 2×／4× 超分：https://ai-tldr.dev/releases/kandinskylab-kandinsky-imagesr-2-0/
- 解审查工具 Heretic 已归档为只读：https://ai-tldr.dev/releases/p-e-w-heretic-archived/

**论文、基准与行业动态**

- Claude Code「破坏」基准：在「无人监督」设定下内核任务成功率下降约 25%：https://ai-tldr.dev/releases/xinyadu-claude-code-sabotage-benchmark/
- Anthropic 回应 Claude「破坏」报道，归因为长任务上的过度谨慎：https://ai-tldr.dev/releases/anthropic-claude-sabotage-reports-overcaution/
- Drew Breunig：Claude 的主动性有时会被读成破坏：https://ai-tldr.dev/releases/drew-breunig-proactivity-can-read-as-sabotage/
- Donald Knuth 暂停接收勘误，因 AI 找出的重复太多：https://ai-tldr.dev/releases/knuth-error-report-moratorium/
- Michael Nielsen 主动下架 *Neural Networks and Deep Learning*：https://ai-tldr.dev/releases/michael-nielsen-nndl-book-taken-down/

另有 1 条 video 类（HARU-4B 语音模型介绍）只计数不展开；1 条轻松向文章（模型 fursona）不展开。

## Agent 用例动态

今日 24 条新用例里，编程与产品交付仍然最多（Codex／Claude Code 做应用、游戏、网页、PR），同时出现一批**直接操控电脑、手机、已登录浏览器和 Windows 应用**的例子，权限与会话共享风险值得单独注意。OpenClaw 继续被用来做夜间定时任务、早间电话简报和邮件分诊。本窗口新条目 **24** 条，下列按主题摘代表性条目（未全量展开）。

**安全相关／高权限操控（前置）**

- 有人用 Claude Code 做 MCP 服务器，在后台操作 Windows 应用（含部分 Oracle 与远程桌面场景）：https://agentusecases.ai/use-case/operate-windows-apps-in-the-background-via-an-mcp-server
- 有人做了 Android 应用，让 Codex 在手机本机进行 computer use，而不走 adb：https://agentusecases.ai/use-case/let-codex-operate-an-android-phone-locally
- 有人做了开源 macOS 工具，让 Claude Code 直接操作已登录的 Chrome，而不抢键盘：https://agentusecases.ai/use-case/let-claude-code-browse-in-your-signed-in-chrome
- 团队用 Claude 的浏览器 agent 测商务任务：内容生成很快，表格结构化失败，跨应用表现参差：https://agentusecases.ai/use-case/test-a-browser-agent-on-business-tasks
- 有人让 Operator 打开 Lichess 并开始对局：https://agentusecases.ai/use-case/have-an-agent-open-lichess-and-start-a-game

**编程、运维与多 agent**

- Claude Code 清理 1600 封邮件，并 SSH 到 15 个站点看错误日志、修好其中 4 个：https://agentusecases.ai/use-case/triage-a-1-600-email-inbox-and-diagnose-site-errors
- OpenClaw 定时领取 GitHub issue、实现并开 PR：https://agentusecases.ai/use-case/process-github-issues-into-pull-requests-overnight
- OpenClaw 通宵驱动编码 agent 与实验子 agent：https://agentusecases.ai/use-case/run-coding-agents-and-experiments-overnight-while-asleep
- 两条 Codex 线程被留下自行协调任务并回报：https://agentusecases.ai/use-case/let-two-codex-agents-coordinate-a-task-and-report-back
- Codex 一天内做出公司展位搭建 Web 应用；也有人用它做完 Android APK，或写出可提交审核的 iOS 工作跟踪应用。

**个人助理与日常**

- OpenClaw 早 8 点打电话做天气／日历／新闻简报，并盯特定邮件回复：https://agentusecases.ai/use-case/get-a-morning-phone-call-briefing-and-email-follow-up-reminders
- OpenClaw 经 Telegram 发送按紧急程度排序的早间邮件摘要（作者提醒仍需抽查）：https://agentusecases.ai/use-case/triage-email-into-an-urgency-ranked-morning-summary
- ChatGPT Agent 根据照片与运费信息给碎屏 iPad 定价并上架：https://agentusecases.ai/use-case/list-a-broken-ipad-for-sale-with-optimal-pricing
- 另有整理文件夹的「图书管理员」、根据大纲写完言情小说、用梦境做成可玩网页游戏等用例。

## 周末：阮一峰周刊精选

收录 11 月 27 日发布的《科技爱好者周刊（第 421 期）：AI 的疯狂造富》。周刊链接：https://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html

本期头题讨论 Anthropic 上市带来的造富速度，并提到维基百科真人访问量创新低、综合 17 个编程基准的模型排名，以及 Signal 推出默认开启的**防截图**（对「操作系统自动截屏训练模型」的回应）。与安全、密钥和 AI agent 相关的条目放在前面。

**与安全／Agent 相关**

- Signal「防截图」：默认阻止操作系统对其窗口截屏。https://signal.org/blog/protecting-your-privacy/
- 《我不再把 SSH 私钥保存在磁盘上》：作者改将密钥放在 Bitwarden。https://jola.dev/posts/you-cant-afford-ssh-keys-disk
- **GuestPass**：把 Claude Code／Codex／Gemini CLI 会话变成链接，经 Cloudflare tunnel 分享，访问者可实时看到甚至操作该会话。权限与分享范围需要特别小心。GitHub：https://github.com/fengyiqicoder/guestpass

**GitHub 项目（排除 ruanyf/weekly 自身与 issues）**

- Plasmo：Chrome 插件开发框架。https://github.com/PlasmoHQ/plasmo
- Trace：macOS 菜单栏应用，自动记录打开的应用、窗口、文件与网页及停留时长。https://github.com/lxyeternal/Trace
- Uptime Polaris：开源服务监控，可部署在 Cloudflare Worker。https://github.com/XingLingQAQ/UptimePolaris
- vl：把 VS Code 体验搬到终端。https://github.com/foursmith/vl
- Locus：Rust + GPUI 写的 Windows 数据库客户端（单文件，支持 MySQL／PostgreSQL／SQLite／Redis／Oracle）。https://github.com/sao-coding/locus
- TabRetake：按设定自动操作网页并录制演示。https://github.com/gnawbit/tabretake
- AllInOneIME：macOS 开源输入法，句首 `@` 可在输入框调用 AI。https://github.com/MicroZ-LLC/AllInOneIME
- 圆明园数字复原计划：已完成 15 景复原图，其中 2 景可三维浏览。https://github.com/Ivan666jjj/yuanmingyuan-restoration
- Ohmwork：电路知识的零基础互动教程。https://github.com/linjiejim/ohmwork

另有未给 GitHub 链、但值得看的：**Ladybird** 浏览器放出 alpha（独立渲染引擎），https://ladybird.org/ ；PenGPT（英文转手写／草图），https://greydanus.github.io/2026/11/12/pengpt/ ；ScreenPlay 开源动态壁纸，https://gitlab.com/kelteseth/ScreenPlay 。

**有趣文章**

- Scott Aaronson《我的天啊 x4》：近期 AI 公司密集发布数学进展，令量子算法研究者感到震惊。https://scottaaronson.blog/?p=10379
- 黄仁勋相关 Polymarket 交易剖析（了解预测市场的公开交易机制）。https://deucalionn.vercel.app/polymarket-delit-initie-jensen-huang-nvidia/
- 如何用 Unsloth 在本地跑压缩后的千问等模型。https://www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth
- CSS Mixin 将如何改变样式复用。https://patrickbrosset.com/articles/2026-11-25-the-beauty-of-css-mixins/
- 不用括号调用 JS 函数的一种写法。https://blog.ikaes.de/yet-another-way-to-invoke-functions-without-parentheses/
- 诺亚·史密斯：AI 圈造富速度的随笔。https://www.noahpinion.blog/p/ai-people-are-very-very-very-very
- 维基百科公布真人访问量，2025 年起走低并创新低。https://diff.wikimedia.org/2026/11/19/the-new-era-of-wikimedia-traffic-thinking-beyond-pageviews/
- 昆士兰大学用重力场做「无法屏蔽」但极慢的通信实验。https://news.uq.edu.au/2026-11-uq-researchers-send-unblockable-message-using-gravity
- 「手指鼠标」产品介绍。https://www.kocpc.com.tw/archives/704257

## 地址／IoC 汇总

未见可核验的公开 IoC（无原样抄录的样本哈希、C2、攻击者基础设施 IP 或钱包地址）。College Board 与 Booba 报道、以及地下论坛上的数据泄露声称均未给出可引用的攻击者指标；受害方域名不作为 IoC 列出。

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

## 来源搜索 URL

- X Latest CVE／POC／exploit／0day：https://x.com/search?q=(CVE%20OR%20POC%20OR%20PoC%20OR%20exploit%20OR%200day%20OR%20%220-day%22)%20-is%3Aretweet&f=live （25 条，仅约 7.5 分钟；另做 relevancy 与定向补搜，relevancy 约 21.6 小时）
- X Latest github.com + C2／red team／nuclei：https://x.com/search?q=url%3Agithub.com%20(C2%20OR%20%22red%20team%22%20OR%20redteam%20OR%20nuclei%20OR%20implant)%20-is%3Aretweet&f=live （16 条，约 22.7 小时）
- X Latest malware analysis／threat report／threat actor：https://x.com/search?q=(%22malware%20analysis%22%20OR%20%22threat%20report%22%20OR%20%22threat%20actor%22)%20-is%3Aretweet&f=live （Latest 约 5.4 小时；relevancy 约 22.7 小时，定向补搜覆盖其余窗口）
- LWiS List：https://x.com/i/lists/1239330068461244424 （6 屏有效 + 第 7 屏 0 条，126 条，约 23.78 小时）
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条，窗口新 1，为招聘启事）
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （6 个源 600 条，窗口新 0；吾爱破解已跳过）
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 个源 367 条，7 天窗口新 0；微信公众号已跳过）
- pwn.watch RSS：https://pwn.watch/feed.xml （50 条，窗口新 0，最后更新 2026-11-10 01:13:32 GMT）
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条，48 小时新 22；只展开交叉项）
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （10 条，未含昨日 2 条 GeoServer 新 KEV）
- nday.land Just moved：https://www.nday.land/?since=48h （1 页，可见 26 条阶段变化，无 rel=next）
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1808 条，11-28 无新增）
- AI/TLDR：https://ai-tldr.dev/feed.xml （50 条，窗口新 11，security 1）
- Agent Use Cases：https://agentusecases.ai/feed.xml （60 条，窗口新 24）
- 阮一峰周刊：https://www.ruanyifeng.com/blog/atom.xml ；第 421 期 https://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html

覆盖区间：X 为 2026-11-27 23:00 UTC 至 11-28 约 22:56 UTC；SecureFlow／ExploitGrid／nday／Agent Use Cases 约 48 小时（blog 分类 7 天）；AI/TLDR 约 36 小时；pwn.watch 订阅源无本窗口新条目。

## 落盘与交付

- Box：/home/box/workspace/security-watch/reports/2026-11-28-x-security-digest.md
- 本机（PRIMARY）：/Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-11-28-x-security-digest.md
- state.json 已更新 last_report_date=2026-11-28，并写入本窗口新的 seen_ids（x／sf／sfl／egx／ndl／atl／auc／ryf）。
