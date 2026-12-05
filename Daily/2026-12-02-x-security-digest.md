# X 安全情报晚报 · 2026-12-02（周三）

> 报告时间：2026-12-02 约 20:00（America/Santiago），即 2026-12-03 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-12-01 23:00 UTC 到 12-02 约 22:52 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 12-02 22:47:42～22:51:47 UTC（约 4 分钟，关键词噪声刷屏）。因此加了 CVE-2026 Latest（12-02 22:15～22:50 UTC，仍偏短）、CVE relevancy（p1 覆盖 12-01 23:21～12-02 18:05 UTC；p2 覆盖 12-01 23:00～23:19 UTC）、以及含 patch／KEV／in-the-wild／RCE 等条件的 relevancy 补搜（12-02 01:07～21:43 UTC）。晚间 17:00～22:47 的 recency 切片仍被机器人刷在 22:43～22:46 的数分钟内。公开备援仍为 KEV／厂商 PRIMARY。
> - 工具组 Latest 14 条覆盖 12-01 23:01～12-02 21:37 UTC（约 22.6 小时）；下一页为空。
> - 威胁组 Latest 23 条覆盖约 12-02 20:51～22:51 UTC（约 2 小时）；relevancy 两页合计覆盖 12-01 23:03～12-02 21:11 UTC（约 22 小时）。
> - LWiS List（`list:1239330068461244424` 只读 Latest）连续翻 9 屏有效结果（第 10 屏为空），合计 **210** 条，整体约 12-01 23:10～12-02 22:34 UTC（约 23.4 小时）。12-01 23:00～23:10 UTC 约 10 分钟未再出现 List 新帖。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条，本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **24**（其中 8 条为昨日已用 sfl: 链接收录过的 12-01 ZDI 公告，另有 1 条昨日已收录的 Seebug Paper 3539，本期不再展开）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **6**（与 all 中对应条目为同一批原文，community 源接口无 id，记 sfl:链接）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 368 条，7 天窗口新条目 **1**（voorivex，12-02）。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），**本窗口无新条目**（订阅源最后更新于 2026-11-10 01:13:32 GMT）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **3**（均为老 CVE 的自动收录 PoC：CVE-2024-3094、CVE-2021-41773、CVE-2022-43239），只计数不展开。ExploitGrid KEV 期限接口第一页列出 TYPO3（到期 12-14）、Rejetto HFS（到期 12-03）等；**CISA 官方 KEV 目录仍为 1810 条**（dateReleased 2026-11-30T19:44:39.2733Z），较昨日无新增，期限以 CISA 为准。nday.land「Just moved」（?since=48h，默认最低阶段 patch）已拉 4 页，去重后 179 条，本窗口新阶段变化 **83** 条（另有 5 条窗口外置顶只计数不展开）；83 条里绝大多数是中低危或框架补丁日的 +PAT／+POC，只对与本窗口讨论相关或影响面大的条目展开。XFeed `data.json`（筛 kind=opensource）两次均为 **Cloudflare 403**，本窗口新开源条数记 **0**，未用首页未过滤推荐流充数。资源雷达 RSS 200：快照 **50** 条，时间跨度约 **220.9 分钟**（2026-12-02 18:56:45～22:37:40 UTC），不能视为已覆盖 24 小时；过筛后高信号 **0** 条。Latent Space 新闻订阅源 200：本窗口新简报 **1** 条。AI/TLDR 订阅源 200：本窗口新条目 **22**，其中 security 类 **1**。Agent Use Cases RSS 200：本窗口新条目 **17**。今日为周三，非周末版，不加阮一峰周刊节（最新第 421 期已在此前 seen_ids 中）。

## 今日摘要

- **NSA／CISA／ONCD 就「前沿 SI／AI 对现用密码学的影响」发表联合说明，并推动立即加速后量子密码（PQC）迁移。** CISA 联合声明的评估是：近期 SI 进展**不构成对现用密码学的立即、广泛威胁**，但要求政企尽快升级数字基础设施。X 上 Kim Zetter 等同时指出，NSA 面向国家安保系统（NSS）的口径更急，要求「立即」转向 PQC。NSA 还发布了《Immediate Actions to Push Toward Post-Quantum》咨询（盘点算法、先把 TLS 升到 1.3、建立 PQC CA 等）。AI/TLDR 将此条归为今日唯一 security 类更新。
- **Django 官方安全更新 6.1.4／6.0.11／5.2.20** 修复被称作 Django4Shell 的 **CVE-2026-124827**（GeoDjango `RasterField` 可被用来在服务器上写文件，并在特定驱动下可能导致 RCE；官方标 high），以及同日若干中危问题。X 上已有公开 PoC 讨论（报告只记事实，不链 PoC 仓库）。
- **Jira Software Data Center 未认证路径遍历读文件（CVE-2026-21606／CVE-2026-21607）**，讨论中的受影响版本为 10.3.26／11.3.12，修复版本 10.3.27／11.3.13。nday 显示已有公开 PoC；有 honeypot 运营方称观察到探测，属单方观察、尚未被厂商公告证实为大规模在野利用。
- **WordPress 插件 WP Rocket CVE-2026-125812（讨论中 CVSS 9.8）与 Movable Type CVE-2026-125615（讨论中 CVSS 9.8）** 均被描述为未认证 RCE，且有「已观察到攻击／活跃利用」的研究或厂商口径，应优先核对该类对外服务并升级。
- **HPE Networking Central On-Premises 两个 CVSS 10.0 硬编码凭据漏洞**、**Android 17 QPR2 安全补丁（含无需用户交互的远程代码执行类缺陷）**，以及 **富士康确认遭入侵、WhiteArmor 索要 1500 万美元**，是本日另外几条高可见度事件。
- **KEV 期限**：BerriAI LiteLLM **CVE-2026-40217** 的 CISA 截止日期为 **2026-12-02**（本报告日）；Rejetto HFS **CVE-2026-61500** 截止日期为 **2026-12-03**。目录较昨日无新条目。
- 昨日已报的 **USB2Shell（CVE-2026-98232）** 在 nday 上于 12-02 进入 **+POC**（已有公开 PoC）。加拿大 NEXCOL 事件仍在被转述，无实质性新官方细节则不重复展开。

## CVE / POC / 漏洞

### 1. NSA／CISA／ONCD：前沿 SI 发现影响部分现用密码学，评估为「非立即广泛威胁」，但要求加速 PQC

12 月 2 日前后，美国国家网络总监办公室（ONCD）、NSA 与 CISA 就「美国前沿 SI（superintelligence／AI）公司向政府披露的、影响部分现用密码系统的发现」发表联合说明。CISA 页面原文写明：近期美国 SI 公司披露了影响部分现用密码学的发现；**「Our current assessment … is that recent SI advances do not present an immediate and widespread threat to that cryptography.」** 但随着 SI 能力迅速演进，政企应尽快升级数字基础设施与网络安全能力。声明还提到 6 月签署的行政令 EO 14412（加速后量子准备）。X 上 Kim Zetter 指出，NSA 面向国家安保系统运营方与厂商的单独口径更突出「立即」转向 PQC，与 CISA 相对克制的评估形成对照。box 访问 nsa.gov 新闻稿为 **403**（换 UA 并带 Referer 后仍 403），故以已核验的 CISA 页面和 NSA 网络安全咨询 PDF 为准，并保留新闻稿 URL。该咨询标题为 *Immediate Actions to Push Toward Post-Quantum*（2026 年 12 月，Ver 1.0）：先完成密码算法盘点，将 TLS 服务升到 TLS 1.3 并按 CNSA 配置，再建立可处理 PQC 的 CA／信任根。这不是「RSA 已被公开攻破」的声明，也不应解读为某个具体算法已在野失效。

- 厂商／政府公告：https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- NSA 新闻稿（box 访问 403，请用浏览器打开）：https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- NSA 咨询 PDF：https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
- AI/TLDR（条目页 box 访问为 Cloudflare 挑战／403，订阅源可用）：https://ai-tldr.dev/releases/nsa-cisa-oncd-ai-cryptography-statement/
- X 原帖：https://x.com/KimZetter/status/2128175178379395433 、https://x.com/KimZetter/status/2128186762917007380 、https://x.com/KimZetter/status/2128187782631989424

### 2. Django4Shell（CVE-2026-124827）：GeoDjango RasterField 服务端写文件，官方高危

Django 团队于 2026-12-02 发布安全版本 **6.1.4、6.0.11、5.2.20**。官方说明：向 `django.contrib.gis.db.models.RasterField` 赋值时，若 `name` 参数受攻击者控制且使用非默认 GDAL 驱动，可能让 GDAL 把文件写到攻击者控制的位置，**视驱动而定可导致远程代码执行**。因 RasterField 会回退到 CharField 表单字段，默认情况下，把该字段注册进 admin、使用 ModelForm 或可写的 model serializer 即可触达。修复后 RasterField 默认 `editable=False`，并对指定非默认驱动的 dict／JSON 赋值抛出 `GDALException`。该问题只影响 PostGIS 上的 RasterField，几何字段不受影响；官方严重级为 **high**，报告者 Mohammed Fathy。社区称之为 Django4Shell。同日还修复了 CVE-2026-115868（`truncatechars_html` 潜在 XSS，moderate）、CVE-2026-125673（请求路径点分段导致的缓存投毒）等。X 上已出现公开 PoC 讨论；报告只记「已有公开 PoC」这一事实，不链 PoC 仓库、不写利用步骤。使用 GeoDjango／PostGIS 的应用应尽快升级。

- 厂商公告：https://www.djangoproject.com/weblog/2026/dec/02/security-releases/
- 文章：https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html
- nday：https://www.nday.land/vuln/CVE-2026-124827
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-124827
- X 原帖：https://x.com/Dinosn/status/2128152275583664426 、https://x.com/DarkWebInformer/status/2128190851285213667 、https://x.com/l0rdmalware/status/2128222967817753027

### 3. Jira Software Data Center：未认证路径遍历读文件（CVE-2026-21606／CVE-2026-21607）

X 与 nday 交叉：Atlassian Jira Software Data Center 被披露两条高危路径遍历／信息泄露，**未认证攻击者可读取声明目录之外的受保护资源**。公开讨论给出的受影响版本是 **10.3.26／11.3.12**，修复版本是 **10.3.27／11.3.13**，CVSS 讨论值为 8.7。nday 于本窗口标记已有公开 PoC（只记事实，不链仓库）。PrevidianCyber 称其 Jira 诱饵 honeypot 在披露后不久观察到两个源 IP 的探测，这是单方观测，不能单独当作已确认的大规模在野利用。对外暴露的 Data Center 实例应尽快升级，并检查管理接口是否对公网开放。

- 厂商公告汇总页：https://www.atlassian.com/trust/security/advisories
- nday：https://www.nday.land/vuln/CVE-2026-21606
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-21606 、https://nvd.nist.gov/vuln/detail/CVE-2026-21607
- X 原帖：https://x.com/Dinosn/status/2128011480599503207 、https://x.com/PrevidianCyber/status/2128060151307325734 、https://x.com/gorilla_hacker/status/2128238503439831290

### 4. WP Rocket CVE-2026-125812：未认证 RCE，研究称已有活跃攻击

Kudelski Security 与 X 讨论：WordPress 缓存／性能插件 WP Rocket 的 **CVE-2026-125812** 被描述为未认证远程代码执行（讨论中 CVSS 9.8）。公开条件是版本 **3.15 至 3.24.1**，且启用了「CSS 背景图 LazyLoad」或「将 Google Fonts 本地托管」等优化选项（默认关闭，但较常见）。修复版本讨论为 **3.24.2 及以上**。Kudelski 标题写明 “Under Active Attack”。运行该插件的站点应核对其版本与选项，并升级到修复版本。

- 文章：https://kudelskisecurity.com/research/critical-wp-rocket-plugin-flaw-allows-unauthenticated-remote-code-execution-under-active-attack
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-125812
- X 原帖：https://x.com/AndreGironda/status/2128142636636938505 、https://x.com/hinokisecurity/status/2128202540818841986

### 5. Movable Type CVE-2026-125615：安装向导未认证命令注入，称已有攻击观察

公开讨论：Six Apart Movable Type 自托管安装向导 `mt-wizard.cgi` 存在未认证操作系统命令注入（**CVE-2026-125615**，讨论中 CVSS 9.8）。有汇总账号转述 Six Apart 称已观察到攻击。缓解口径包括升级到讨论中的 **v9.3.2 及以上**，或删除／禁用已完成安装环境中的 `mt-wizard.cgi`。请以厂商公告为准核对待修补版本，不要保留可从公网访问的安装向导。

- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-125615
- nday：https://www.nday.land/vuln/CVE-2026-125615
- X 原帖：https://x.com/TheHackerWire/status/2128130817943626064 、https://x.com/BursaMatus/status/2128058429994389794 、https://x.com/exploitgrid/status/2128077394150142048

### 6. Android 17 QPR2：无需用户交互即可尝试的视频解码／IMS 等缺陷

The Hacker News 12-02 报道：Google 在 Android 17 QPR2 安全说明中披露 85 个漏洞，其中三条被描述为**无需用户采取操作**即可被利用；设备在 QPR2 且安全补丁级别为 **2026-12-01** 或之后即可受到保护。两条可远程利用：一条在 MPEG-2 视频解码组件（**CVE-2026-59024**），一条在运营商用于语音等业务的 IMS。第三条需要攻击者靠近。Google 表示**尚未收到这些新披露缺陷遭活跃客户利用的报告**。三条在安全说明中均列于 System、High。应尽快应用 12 月安全补丁。

- 文章：https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-59024
- X 原帖：https://x.com/Dinosn/status/2128186374851616984

### 7. HPE Networking Central On-Premises：两个 CVSS 10.0 硬编码凭据

The Hacker News 12-02 报道：HPE 为 Networking Central On-Premises（COP）发布更新。**CVE-2026-137285**（CVSS 10.0）为硬编码凭据，未认证攻击者若具备网络访问，可通过 SSH 登录并获得受影响设备的完整管理控制；**CVE-2026-137286**（CVSS 10.0）同为硬编码凭据，未认证远程攻击者可获取或修改敏感信息。同批还有 API 层提权 **CVE-2026-137287**（CVSS 9.9）等。运行 COP 的环境应按 HPE 公告升级，并轮换可能受硬编码凭据影响的访问方式。

- 文章：https://thehackernews.com/2026/12/hpe-patches-two-100-rated-flaws-that.html
- X 原帖：https://x.com/Dinosn/status/2128186487523135524

### 8. USB2Shell（CVE-2026-98232）阶段更新：12-02 进入已有公开 PoC

昨日晚报已记录 Linux USB 存储栈相关的 USB2Shell（CVE-2026-98232）。nday 显示该条目于 **2026-12-02** 进入 **+POC**（已有公开 PoC；只记事实与 nday 条目页，不链 PoC 仓库）。此前公开描述仍是需物理／USB 接入的演示向问题，**未见在野利用报道**。无法立即升级内核时应继续限制在不可信接口上加载 `usb-storage` 与 `uas`。

- nday：https://www.nday.land/vuln/CVE-2026-98232
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-98232
- 文章／项目页（昨日已核验）：https://usb2shell.com/ 、https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html

### 9. CISA KEV 期限提醒（目录无新条目）

CISA KEV 目录本期仍为 **1810** 条，dateReleased 仍为 2026-11-30，**12-01 以来无新加入项**。需要盯着截止日期的已有条目包括：

- **CVE-2026-40217**（BerriAI LiteLLM）：截止日期 **2026-12-02**（本报告日，America/Santiago）。
- **CVE-2026-61500**（Rejetto HTTP File Server／HFS）：截止日期 **2026-12-03**。
- **CVE-2026-125160**（TYPO3 CMS）：截止日期 **2026-12-14**；另有 Danfoss AK-SM 800A（CVE-2025-41450）与 Mitel MiCollab（CVE-2026-133311）截止日期为 12-09。

期限与「已有在野利用」均以 CISA 官方为准，ExploitGrid 仅作交叉核对。此外 nday 本窗口还出现 **LiteLLM 另一条** CVE-2026-59822（MCP 认证绕过，标记 +POC），不要与已在 KEV 的 CVE-2026-40217 混淆；应按官方发行说明分开升级。

- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD（LiteLLM／HFS）：https://nvd.nist.gov/vuln/detail/CVE-2026-40217 、https://nvd.nist.gov/vuln/detail/CVE-2026-61500
- nday（CVE-2026-59822）：https://www.nday.land/vuln/CVE-2026-59822

### 10. OpenClaw CVE-2026-22178 等本窗口补丁／阶段变化（节选）

nday「Just moved」本窗口新阶段变化 83 条，噪声大。除上面已合并的条目外，较高信号的还有： **CVE-2026-22178**（OpenClaw < 2026.2.19，飞书 mention 元数据相关的 ReDoS／正则注入，12-02 +PAT）。使用 OpenClaw 且接入飞书的环境应升到 2026.2.19 及以上。其余大量是框架或库的补丁日 +PAT（如 n8n 沙箱逃逸 CVE-2026-27495 等，披露已久、本日才被 nday 记入补丁阶段），只计数，不把每一条都当成新 0day。置顶的 CVE-2025-55182 在列表中出现「+KEV 12-05」字样，日期在未来，按窗口外置顶项处理，不作为今日新进 KEV。

- nday：https://www.nday.land/vuln/CVE-2026-22178
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-22178

### 11. 其他仅作观察的披露

- 研究者 @Jquiles821 称在 iOS 27.0.1 上确认 **CVE-2026-112465**（videocodecd 越界读）可触发崩溃，但认为 Apple 校验层挡住了利用路径，并转向 **CVE-2026-112477**（IOSurface UAF race）。此为研究者个人进度，不是厂商新公告，不当作已证实的可利用 0day。原帖：https://x.com/Jquiles821/status/2127905935121142260
- OffSec／社区仍在讨论较早披露的 Node2Shell（**CVE-2026-111497**，Brotli 解码错误处理，Node.js 安全更新在 2026-10-21）。不是本窗口新披露，仅作背景：https://www.offsec.com/blog/node2shell-the-brotli-decoder-flaw-cve2026111497/

## 工具与 GitHub 发布

### 1. PortSwigger：HyperText Mischief Language——对 15 个 HTML 清洗器的新攻击面

Gareth Heyes（PortSwigger Research）于 12-02 14:30 UTC 发表研究：针对 15 个常见 HTML sanitizer，涵盖 DOM 函数 clobber、HTML 实体溢出、注释／textarea 逃逸、Safari 解析特性，以及使用新 HTML 特性的 mutation XSS。结论是 HTML 清洗器整体好于 SVG 清洗器，但差距不大。这是防御与清洗器选型的参考，不是某一 CVE 的利用手册。

- 文章：https://portswigger.net/research/hypertext-mischief-language
- X 原帖：https://x.com/garethheyes/status/2128138367447564596 、https://x.com/garethheyes/status/2128138368504434886

### 2. voorivex：用 HTML `ping` 属性做一键跳转／URL 片段泄露（无需 JavaScript）

voorivex 博客（SecureFlow blog 分类本窗口唯一新文）讨论 HTML `ping`（超链接审计）如何在一次点击、无需执行 JavaScript 的情况下泄露 URL 片段等信息，并涉及跨源 `Ping-From` 的例外。适用于 OAuth 重定向、HTML 注入场景下的客户端防护评估。

- 文章：https://blog.voorivex.team/ping-me-to-take-you-over
- SecureFlow 原文即上链。

### 3. Seebug Paper：面向 LLM 智能体的内核层间接提示注入防御

先知／Seebug 信息流出现《面向 LLM 智能体抵御间接提示注入的内核层运行时防御》（paper.seebug.org/3540）。box 抓取该页返回 **HTTP 521**（源站不可用，不是 UA 问题），条目予以保留，请用浏览器打开。这是防御向论文／分析，不是攻击教程。

- 文章：https://paper.seebug.org/3540

### 4. 其他工具动态

- @jxy__s 预告 System Informer 将显示哪些进程受新的 Windows Anti-tamper 保护。https://x.com/jxy__s/status/2127903127370133815
- ProjectDiscovery 称 Securitycontext 现可标记仓库中的生命终结依赖，并可接到编码 agent 上查询。https://x.com/pdiscoveryio/status/2128120756873969971
- Claude-BugHunter 等昨日已报项目仍在传播，本期不重复展开。
- 本窗口 XFeed「新开源」因 data.json **403** 无法采集；资源雷达快照无高信号开源／安全条目。

## APT / Malware 分析

### 1. 富士康确认安全事件：WhiteArmor 声称窃取数据并索要 1500 万美元

BleepingComputer 12-02 报道：全球最大电子代工厂富士康（鸿海）向该媒体确认服务器曾被入侵。威胁组织 **WhiteArmor** 在 11 月 29 日于其泄露站点声称窃取约 55 GB／30,120 个文件（招聘与员工记录、中国身份证号、电话与住址、供应商与工厂门禁、投标数据等），索要 **1500 万美元比特币**，并威胁于 12 月 19 日公开。富士康表示已按流程处置、加固被入侵服务器并修补相关漏洞，**未发现主机被恶意加密**，IT 服务与经营「正常、无重大财务或业务影响」；公司**没有确认**威胁方所称的数据类型与体量。同一组织上月也曾声称入侵马士基。本期未见可核验的哈希或钱包地址，故不写入 IoC 节。

- 文章：https://www.bleepingcomputer.com/news/security/foxconn-confirms-security-breach-after-hackers-demand-15-million/
- X 原帖：https://x.com/Dinosn/status/2128214847783317797

### 2. 意大利间谍软件曾上架 App Store（UltraMob／MySupport／Robco）

SC Media 转述 Security Affairs：名不见经传的意大利公司 Robco 将名为 **MySupport** 的应用上架 Apple App Store，实际承载间谍软件 **UltraMob**，伪装成移动网络／通话质量诊断工具，存在约六个月后被 Apple 在研究者警告后下架。激活需特定代码与 iOS 快捷指令；能力包括录音、定位、拍照或录像，部分 iPhone 版本上还可访问 WhatsApp 数据库。与 Pegasus 等「零点击」不同，该工具依赖社会工程获取权限。Android 则通过站外安装，并滥用无障碍服务。报道还提到与 Makrovision 等实体的关联。这是供应链／应用商店审核问题，不是新的内核 0day 通告。

- 文章：https://www.scworld.com/brief/italian-spyware-found-on-apple-app-store
- X 原帖：https://x.com/Dinosn/status/2127974457993994695

### 3. Unprompted 会议：Eyal Sela 谈「TTP 之死」与野外自主网络攻击

Florian Roth（@cyb3rops）等转发 Eyal Sela 在 Unprompted 会议上的演讲 *The Death of TTPs – Fully Autonomous Cyber Attacks in the Wild*。演讲描述真实战役中，攻击者把公司域名与目标交给 AI agent，agent 在较少人工指导下找进入口，并在防守方处置时持续寻找新的进入方式，从而使传统 TTP 归因更困难。这是会议公开演讲，不是某一厂商事件通告。X 上另有账号声称「GTIG 已确认名为 exploit_agent 的端到端自主利用框架」；本期**未找到可核验的 Google Threat Intelligence 官方博文**，故不把该说法当作已证实事实。

- 演讲视频：https://youtu.be/7q7CSxntccw?si=if2JJU4d9KXfpX39
- X 原帖：https://x.com/cyb3rops/status/2127909417651949646 、https://x.com/fr0gger_/status/2127992288068723043 、https://x.com/eyalsela/status/2127878844698812652

### 4. @infosec_au：对「每个前沿漏洞都做成媒体事件」的批评

Sherry Li（@infosec_au／shubs）发文讨论近几个月前沿模型挖出的漏洞被过度传播造成的防御疲劳，认为真正值得「放下一切」的是像 log4shell、react2shell、wp2shell 这类前置条件少、可大规模利用的缺陷，并提醒 php2shell／nginx2shell／java4shell 等仍应修补，但不应同等警报。这是研究者评论，不是新漏洞通告。

- 文章：https://shubs.io/can-we-stop-with-the-vulnerability-fear-uncertainty-and-doubt-please/
- X 原帖：https://x.com/infosec_au/status/2127930787890974906

### 5. 数据泄露通报：Proliance／Omni、Osaic Wealth

SecurityWeek 12-02：华盛顿州 Proliance Surgeons 向俄勒冈州司法部通报，事件影响 **1,689,801** 人（患者、员工与承包商信息，部分含社保号）；公司称 9 月 2 日发现异常，监管材料显示未授权活动可追溯至 7 月 30 日，11 月已开始通知。勒索组织 Payouts King 曾声称负责。保险公司 Omni Insurance 通报影响约 **149 万人**。另文：Osaic Wealth 数据泄露影响约 **330 万人**。这些是监管通报与媒体报道，不是新的技术漏洞分析。

- 文章：https://www.securityweek.com/proliance-surgeons-omni-insurance-data-breaches-each-affect-over-1-million/ 、https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/
- X 原帖：https://x.com/Dinosn/status/2128118306410319988 、https://x.com/Dinosn/status/2128058461560947169

### 6. 其他

- 加拿大 NEXCOL 出口许可门户泄露（约 12.5 万份文件、4600 人／组织）昨日已报，今日仍有转述，未见必须新写的官方细节。
- Have I Been Pwned 今日条目还包括 BreachForums（2026）约 71 万账号；ARTE 条目昨日已出现。https://haveibeenpwned.com/Breach/BreachForums2026
- X 上流传 TransUnion「约 5.96 亿邮箱记录」的声称，**未经当事方确认**，本期不作为已核实事件展开。
- 欧盟「Chat Control 2.0」强制扫描私人消息的讨论再次升温，属政策向：https://cyberinsider.com/eu-chat-control-2-compromise-private-message-scanning/ 、https://x.com/Dinosn/status/2128185888987554074

## SecureFlow 信息流精选

X 上未充分展开、或主要来自 SecureFlow 的高信号条目如下（ZDI-26-1160～1167 与 Seebug Paper 3539 已在昨日晚报出现，仅因 all 接口带 id 而再次出现在 sf: 新键里，不重复写）。community 本窗口新 6 条、blog 新 1 条、all 接口新 24 条（去重昨日已报后，真正新的高信号主要是下列几项）。

### community

- **Seebug Paper**：面向 LLM 智能体抵御间接提示注入的内核层运行时防御。https://paper.seebug.org/3540 （box 访问 521，见上）
- **InfoSec Write-ups**：Apple HOF（2026 年 7 月）——iCloud 家庭共享中的逻辑缺陷。https://infosecwriteups.com/apple-hof-july-2026-a-logic-flaw-in-icloud-family-sharing-b2400549fe2c （box 访问为 Cloudflare 挑战／**403**，换 UA 后仍 403，链接保留）
- **InfoSec Write-ups**：Tally Ira 硬编码生产环境密钥。https://infosecwriteups.com/tally-iras-hardcoded-production-secrets-a64721f81c81
- 先知社区两条 PCTF2026 密码题解、以及「Bug Hunting #1: Coffee Shop App」信号偏低，不展开。https://xz.aliyun.com/news/93551 、https://xz.aliyun.com/news/93550

### blog

- **voorivex**：Ping Me to Take You Over（已并入工具节）。https://blog.voorivex.team/ping-me-to-take-you-over

### BugBounty（HackerOne 公开报告）

- curl：XOAUTH2 bearer 中的 CRLF 可导致 HTTP 头注入与 HTTP/1.1 请求拆分。https://hackerone.com/reports/4260460
- curl：FTP PASV 回复的二次方时间解析可拖住 curl。https://hackerone.com/reports/4260611
- 点分段请求规范化跨越缓存路由身份。https://hackerone.com/reports/4089063
- DNS rebinding 可让浏览器控制数据库管理工具。https://hackerone.com/reports/3883762
- 其他 SSRF／Cookie Domain／词表权限类报告信号较弱，只计入采集数。

## AI/TLDR 动态

今日 AI 圈的主线，几乎与安全新闻重合：美国 ONCD／NSA／CISA 就前沿 AI／SI 对密码学的影响发声，一边说「不是立即的广泛威胁」，一边把 PQC 迁移往前推；Fireship 等视频也在讨论「AI 是否破解了保护互联网的数学」，需要和官方声明对照，而不是把标题当结论。产品与模型侧，Google 推出更快的 Gemini 4 Live 并关闭 Gemini 2.5 Pro／Flash 的旧 API 路由，Anthropic 把 Claude 送进 AWS AI Factories（首次可在客户现场跑）并推出 Apple Watch 版，OpenAI 把 Dots 扩大到全球 Plus、与 Salesforce 打通，VS Code 1.149、Claude Code 与 Codex CLI 都有面向 agent 工作流的更新。Latent Space 本窗口有 1 篇新简报，介绍 Amazon Ergo 1.1T-A55B 等开源权重动向。

本窗口 AI/TLDR 新条目 **22**（security 1），另并入 Latent Space 简报 **1**，合计 **23**。video／纯 showcase 类低信号条目只计数不全部展开。

### 安全

- NSA、CISA 与 ONCD 就 AI／密码学发现发声：无立即广泛威胁，但应转向 PQC。https://ai-tldr.dev/releases/nsa-cisa-oncd-ai-cryptography-statement/ （条目页 box 403；官方声明见 CVE 第 1 条）

### 模型

- MolmoWeb 2：Ai2 的开源 Web agent，在真实网站上用强化学习训练。https://ai-tldr.dev/releases/ai2-molmoweb-2/
- Gemini 4 Live：Google 语音模型应答更快，并带 Live Translate。https://ai-tldr.dev/releases/google-gemini-4-live/

### 工具与开源仓库

- VS Code 1.149：容器中的 agent 会话可用 Git 凭据，并可在编辑器里做模型路由。https://ai-tldr.dev/releases/microsoft-vscode-1-149/
- OpenAI 与 Salesforce：ChatGPT 内的 Salesforce 插件与 Dots 协同，变更需人工确认。https://ai-tldr.dev/releases/openai-salesforce-chatgpt-dots-partnership/
- Draftmux：在编码 agent 与 PR 描述之间做实时预览润色。https://ai-tldr.dev/releases/raine-draftmux/
- ChatGPT Dots 对全球 Plus 开放，并支持 Wallet 结账。https://ai-tldr.dev/releases/openai-dots-plus-expansion/
- Mistral Content Authenticity：为 AI 输出加水印与 C2PA 标记。https://ai-tldr.dev/releases/mistral-content-authenticity/
- Claude 进入 AWS AI Factories，可在客户现场运行。https://ai-tldr.dev/releases/anthropic-claude-aws-ai-factories/
- Claude for Apple Watch：全计划可用的腕上语音对话。https://ai-tldr.dev/releases/anthropic-claude-apple-watch/
- Codex CLI 0.173.0：共享 MCP 连接，以及可拦截工具的 hooks。https://ai-tldr.dev/releases/openai-codex-cli-0-173/
- Claude Code 2.1.334：模型搜索、目录级 REVIEW.md，以及 400K 自动压缩。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-334/
- ChatGPT 礼品卡（美国设置页可买可送）。https://ai-tldr.dev/releases/openai-chatgpt-gift-cards/

### 论文与研究／行业动态

- Dwarkesh Patel 主张 Anthropic 与 OpenAI 应公开其内部模型。https://ai-tldr.dev/releases/dwarkesh-release-internal-models/
- Requesty 估算 Claude 5 分钟提示缓存约占编码 agent 账单的 23%。https://ai-tldr.dev/releases/requesty-claude-5-minute-prompt-cache-cost/
- 一家支持类创业公司称在最忙的一周被 Anthropic 暂停、失去 Claude Opus。https://ai-tldr.dev/releases/weli-anthropic-suspended-us-busiest-week/
- Gemini 2.5 Pro 与 Flash 关闭，API 调用被转到更新的模型。https://ai-tldr.dev/releases/google-gemini-2-5-pro-flash-shutdown-routing/
- Discovery Loop 种子轮 12 亿美元，Jeff Dean 的 AI-for-science 实验室。https://ai-tldr.dev/releases/discovery-loop-1-2b-seed-round/
- NVIDIA Kyber Galaxy：与 SpaceX 合作的轨道 Rubin GPU 机柜。https://ai-tldr.dev/releases/nvidia-kyber-galaxy-space-computing/
- **来源：Latent Space**：Amazon Ergo 1.1T-A55B 等开源权重动态（简报日期 12-01，订阅源 pubDate 为 12-02 00:02 GMT）。https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/ 、页面 https://latent.space/news/

### 仅计数

- video：Fireship 关于 AI 与互联网加密数学、Sam Witteveen 谈 Nemotron Labs Image、Two Minute Papers 谈 DeepMind WeatherNext 3，共 3 条，不展开。

## Agent 用例动态

今日新用例 **17** 条。主题仍集中在：用编码 agent 从设计稿或发票里「直接出产品／出数据」；用带收件箱或浏览器的 agent 改 CRM、发商品、抢预约；以及用 agent 跑股票研究与投资组合。和安全／权限更接近的是「让 agent 自己注册并试用产品」以及「代为扫描 GitHub 与赏金平台」——后者作者还写到许多赏金其实是骗局，最终没赚到钱。未发现专门讨论提示词注入利用步骤的条目。

### 安全与权限相关

- 用 Operator 让 agent 自己注册并走一遍产品流程，做产品审计。https://agentusecases.ai/use-case/audit-a-product-by-having-an-agent-sign-up-and-use-it
- 让 agent 扫描 GitHub 与赏金平台、评估并提交加密货币赏金（作者称跟进一周无收入，且遇到不少骗局）。https://agentusecases.ai/use-case/let-an-agent-hunt-and-complete-crypto-bounties-as-a-side-hus

### 编程与多 agent

- 用 Claude Code 在约 4 小时内从若干 Figma 设计做出完整电商站。https://agentusecases.ai/use-case/build-a-full-e-commerce-store-from-figma-designs
- Nightshift：用 Codex／Claude Code／Cursor 把编码任务写成可评审的磁盘回执。https://agentusecases.ai/use-case/plan-execute-and-review-coding-agent-work-as-files
- 用 11 个 OpenClaw agent 在 13 个平台上做内容运营。https://agentusecases.ai/use-case/run-content-across-13-platforms-with-11-agents
- DeepMind 描述用带形式化验证的 agent 寻找更快的量子算法。https://agentusecases.ai/use-case/find-faster-quantum-algorithms-with-agents-and-formal-verifi

### 业务助理与文件处理

- 带自己收件箱的 Grok Bot 根据邮件请求更新客户 CRM 与预约日历。https://agentusecases.ai/use-case/update-client-crm-and-booking-calendar-from-emailed-requests
- ChatGPT Agent 从海量 Excel 发票中抽取客户字段。https://agentusecases.ai/use-case/extract-client-data-from-thousands-of-invoice-files
- Codex 抽取发票中的供应商、日期、金额等会计字段。https://agentusecases.ai/use-case/extract-invoice-data-for-accounting-with-an-agent
- ChatGPT 根据网盘照片生成并发布二手商品信息。https://agentusecases.ai/use-case/build-and-post-resale-listings-from-photos

### 生活与差旅／投资研究

- 用 OpenClaw 做餐厅订位机器人（测试成功但目标槽位已满，账号被封）。https://agentusecases.ai/use-case/build-a-bot-to-snag-hard-to-get-restaurant-reservations
- 用 Perplexity Comet 在洛杉矶各租房平台找房并留言。https://agentusecases.ai/use-case/hunt-for-an-apartment-across-rental-platforms-and-message-li
- 用 Claude 做带实时行情的租赁／BRRRR 分析。https://agentusecases.ai/use-case/analyze-rental-deals-with-live-market-data
- 把多源金融数据交叉核对后写成股票研究 markdown。https://agentusecases.ai/use-case/automate-stock-research-into-markdown-reports
- 在模拟账户里用 Gemini／GPT 做选股。https://agentusecases.ai/use-case/screen-stocks-with-an-ai-agent-in-a-paper-trading-account
- 按芒格原则运行带实时经济数据的投资 agent。https://agentusecases.ai/use-case/run-a-munger-style-investing-agent-on-a-tracker-portfolio
- 用 Claude 读财报做研究，但仍需手工粘贴券商数据。https://agentusecases.ai/use-case/research-stocks-with-claude-copying-broker-data-by-hand

## 地址／IoC 汇总

未见可核验的公开 IoC（无需要原样抄录的样本哈希、C2 域名／IP 或钱包地址）。富士康／WhiteArmor 事件的勒索金额与威胁日期来自媒体转述，报道中未给出钱包地址；意大利 UltraMob／MySupport 以应用名称与厂商名为公开标识，不是可狩猎的网络 IoC。TransUnion 等地下论坛式数据售卖或泄露声称不予采信为 IoC。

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

- X Latest CVE／POC／exploit／0day：覆盖约 4 分钟，已用 relevancy 与定向补搜补到约 24 小时（见报告头）。
- X Latest 工具（url:github.com + C2／red team／nuclei 等）：14 条，约 22.6 小时。
- X Latest 威胁（malware analysis／threat report／threat actor）：Latest 约 2 小时，relevancy 约 22 小时。
- LWiS List https://x.com/i/lists/1239330068461244424 ：210 条，约 12-01 23:10～12-02 22:34 UTC。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200 条，窗口新 24，含昨日已报 ZDI／3539 的 sf:id 重复键）。
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （6 源×约 100 条，新 6；吾爱破解已跳过）。
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （11 源共 368 条，7 天窗口新 1；微信公众号已跳过）。覆盖区间：community／all 约 48 小时，blog 约 7 天。
- pwn.watch RSS：https://pwn.watch/feed.xml （JSON：https://pwn.watch/feed.json）；50 条，本窗口新 0，最后更新 2026-11-10 01:13:32 GMT。
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （100 条，48 小时新 3，均为老 CVE 自动 PoC，只计数）。
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land Just moved：https://www.nday.land/?since=48h （4 页，窗口新阶段变化 83，窗口外置顶 5 只计数）。
- XFeed data.json（筛 ?kind=opensource）：https://xfeed.ai/data.json （页面 https://xfeed.ai/?kind=opensource）；**Cloudflare 403**，新开源 0。
- 资源雷达 RSS：https://fuzhang.net/Radar/rss.xml （页面 https://fuzhang.net/Radar/）；快照 50 条、跨度约 220.9 分钟（12-02 18:56:45～22:37:40 UTC），高信号 0。**一次拉取不能当作已覆盖 24 小时。**
- Latent Space 新闻订阅源：https://latent.space/feeds/news.xml （页面 https://latent.space/news/）；本窗口新简报 1。
- AI/TLDR 订阅源：https://ai-tldr.dev/feed.xml ；本窗口新 22，其中 security 1。部分 releases 页 box 访问 403，已用订阅源摘要，官方链以 CISA／厂商页为准。
- Agent Use Cases RSS：https://agentusecases.ai/feed.xml ；本窗口新 17。
- 阮一峰周刊：今日非周末，未单列。订阅源 https://www.ruanyifeng.com/blog/atom.xml 已检查，最新第 421 期已在 seen_ids。
- CISA KEV：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （1810 条，无本窗口新增）。
