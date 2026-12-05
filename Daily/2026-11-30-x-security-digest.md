# X 安全情报晚报 · 2026-11-30（周一）

> 报告时间：2026-11-30 约 20:00（America/Santiago），即 2026-12-01 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-11-29 23:00 UTC 到 11-30 约 22:59 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 11-30 22:56:41～22:59:33 UTC（约 3 分钟，关键词噪声刷屏），因此加了 CVE-2026 Latest／relevancy，以及主题补搜（WP Rocket、TYPO3、HFS、GeoServer、Puppet、AnsibleForms、Joomla 等）。relevancy 补搜覆盖约 11-30 01:17～21:48 UTC（约 20.5 小时）。
> - 工具组 Latest 25 条覆盖 11-30 13:09～21:58 UTC（约 8.8 小时）；relevancy 与定向补搜（Weight2Shell、VoidBox、SilentChrome）补了其余窗口。
> - 威胁组 Latest 24 条覆盖约 11-30 19:02～22:49 UTC（约 3.8 小时）；relevancy（约 11-30 00:45～22:10 UTC）与定向检索（UltraMob／404 Media、RSA／BSI、React2Keys 等）覆盖了其余窗口。
> - LWiS List（list:1239330068461244424 只读 Latest）共翻 5 屏、合计 **125** 条，整体 11-30 09:52:25～22:52:39 UTC（约 13 小时）。11-29 23:00～11-30 09:52 UTC 约 11 小时未继续翻页；该缺口由威胁组 relevancy、CVE relevancy 与定向检索补上。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条，本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **5**（其中 1 条为昨日已报的 WordPress core-updater HackerOne 3913508，SecureFlow 分配了新的 sf:id，本期不重复展开）。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **1**（与 all 中 InfoSec Write-ups 为同一篇）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 367 条，7 天窗口新条目 **0**。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），**本窗口无新条目**（订阅源最后更新于 2026-11-10 01:13:32 GMT）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **26**（列表最新 date 为 2026-11-29 19:20:19 UTC），绝大多数是老 CVE 或自动收录的 GitHub PoC，只对与本窗口讨论相关的条目展开，其余只计数。ExploitGrid KEV 期限接口返回 10 条，已列出期限为 11-30 的 GeoServer／Drupal，但尚未列出今日新入目录的 TYPO3／HFS；期限以 CISA 官方为准。CISA KEV 目录当前为 **1810** 条（dateReleased 2026-11-30T19:44:39.2733Z，catalogVersion 2026.11.30），较昨日的 1808 条新增 **2**。nday.land「Just moved」（https://www.nday.land/?since=48h ，默认最低阶段 patch）公开 HTML 已拉取，**HTTP 200**，翻 2 页可见阶段变化 **72** 条（第 2 页无 rel=next；其中 8 条为窗口外置顶，只计数不展开），本窗口新条目 **64**，噪声较大（大量中小项目补丁／重复 PoC），只展开高信号项。解析器仍会把「+PAT」误标成 POC（因相邻文本干扰），本文以页面变化标记（+KEV／+POC／+PAT 等）为准。AI/TLDR 订阅源 50 条，本窗口（约 36 小时，且不在 seen_ids）新条目 **20**，其中 security 类 **2**；订阅源本身 200，但部分 releases 详情页换 UA 加重试后仍 **403**（Cloudflare），报告保留 ai-tldr 链接并注明。Agent Use Cases RSS 60 条，本窗口新条目 **11**。本日为周一，不加阮一峰周刊节（第 421 期已在 seen_ids）。
> **验收**：采集、链接核验、成稿结构均通过。主链接抽查见各条；路透社 RSA 报道 URL 换 UA 后仍 **401**（保留并注明，改以已打开的 Schneier／Cyberinsider 交叉）；InfoSec Write-ups 与部分 AI/TLDR releases 页为 **403**（保留并注明）。落盘与本机拷贝结果见文末。

## 今日摘要

- **CISA KEV 今日新增 2 条**，目录由 1808 增至 **1810**（dateReleased 2026-11-30T19:44:39.2733Z）：TYPO3 CMS **CVE-2026-125160**（表单上传错误信息泄露路径，可导致 XSS，官方写明正在被利用，期限 **2026-12-14**）与 Rejetto HFS **CVE-2026-61500**（可预测签名密钥伪造管理员会话并可 RCE，期限 **2026-12-03**，CISA 要求取证分流）。
- **WP Rocket CVE-2026-125812**（CVSS 9.8）未认证 RCE 正在被大规模利用。受影响为 3.24.2 之前、且开启了「LazyLoad for CSS background images」或「Host Fonts Locally」的站点。请立即升级到 **3.24.2**，并检查是否已被植入 PHP 文件。未入 KEV；已有公开 exploit（只记事实，不链 PoC 仓库）。
- **GeoServer 与 Drupal 的 3 条 KEV 期限为今日（2026-11-30）**：CVE-2026-120705、CVE-2026-129243、CVE-2026-136716。nday 记录 GeoServer CVE-2026-120705 于 11-30 进入公开 PoC 阶段。Puppet Enterprise **CVE-2026-115731** 期限为明日 **12-01**。
- **意大利公司 Robco 的政府间谍软件 UltraMob** 曾以网络工具名义在 Apple App Store 上架约 **6 个月**，在研究人员通报后才被下架；可开麦克风、定位、读取相册，部分情况下可访问 WhatsApp 聊天。404 Media 与 @patrickwardle 等今日集中转发。
- CertiK 披露 **Weight2Shell**：利用不同硬件上的浮点实现差异，使「哈希相同的模型权重」在一台机器上触发后门式工具调用、在另一台保持正常。The Hacker News 与 LWiS 成员跟进。
- RSA-2048「已被某前沿 AI 实验室攻破」仍是**未证实传闻**（马斯克称「听几个人说过」）。德国 BSI 表示正在审视；Schneier 撰文讨论格基后量子算法更易成为目标；21 名密码学家组成 CIRG 以备披露流程。不要把传闻当成已发生的破译。
- 其他：CloudSEK 披露 **React2Keys** 活动利用 React2Shell（CVE-2025-55182）在约 10 天内从约 400 家组织窃取密钥；ThreatBook 因滥用关闭 CyberStrikeAI 开源版；College Board 与 Pacific Blue Cross 等出现安全事件通报。

## CVE / POC / 漏洞

### 1. CISA KEV 新增：TYPO3 CMS CVE-2026-125160（信息泄露／潜在 XSS，官方确认在野）

CISA 于 **2026-11-30** 将 TYPO3 CMS「Information Disclosure」CVE-2026-125160 列入 KEV（目录现为 1810 条）。CISA 摘要：未认证远程攻击者可披露上传存储路径，并确定攻击者自己上传文件的公开 URL，在受影响配置下可能导致 XSS（CWE-209）。期限 **2026-12-14**，已知勒索活动使用情况为 Unknown，不要求取证分流。

官方公告为 **TYPO3-CORE-SA-2026-029**。问题出在 FileUpload／ImageUpload：上传失败时（例如文件名超过文件系统长度限制），原始错误信息会把包含「不可猜测」子目录名以及服务器临时目录的存储路径显示给前端用户。攻击者可据此得到自己上传文件的公开 URL；若表单允许上传浏览器可执行的文件（如 HTML），且上传目录未按 TYPO3 建议配置 Content-Security-Policy，则可导致 XSS。公告写明 known to be actively exploited。修复版本：**10.4.63 ELTS、11.5.57 ELTS、12.4.52 ELTS、13.4.40 LTS、14.3.12 LTS**。建议确保表单上传目录以限制性 CSP 交付；随发行版提供的 fileadmin/.htaccess 会在 Apache 默认存储上生效，nginx 等需自行配置。nday 记为披露后约 13 天进入 KEV。未在本期 pwn.watch 窗口出现。

- 厂商公告：https://news.typo3.com/security/advisory/typo3-core-sa-2026-029
- 厂商公告（CISA KEV／NVD）：https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json 、https://nvd.nist.gov/vuln/detail/CVE-2026-125160
- nday：https://www.nday.land/vuln/CVE-2026-125160
- X 跟进：https://x.com/TheExploitHQ/status/2127527993958707304 、https://x.com/sec_radar_jp/status/2127538009684037918

### 2. CISA KEV 新增：Rejetto HFS CVE-2026-61500（弱伪随机数 → 伪造管理员会话并可 RCE，期限 12-03）

同日入 KEV 的还有 Rejetto HTTP File Server（HFS）**CVE-2026-61500**（CWE-338）。CISA 摘要：密码学意义上较弱的伪随机数生成器，使未认证远程攻击者可从登录响应中的可预测值恢复会话 cookie 签名密钥，伪造管理员会话 cookie，再通过 server_code 配置功能执行任意代码。期限仅到 **2026-12-03**，且 forensicTriage 为 Yes（需按 CISA 取证分流要求处理）。已知勒索活动使用情况为 Unknown。

官方修复在 **HFS v3.2.1**。GitHub 发布说明写明此前所有版本都存在多处安全漏洞，攻击者可能获得 HFS 的管理权限；致谢 Horizon3.ai 的 Zach Hanley（@hacks_zach），并注明与 Claude 及 Anthropic Research 合作。请立即升级到 **3.2.1** 并对暴露在公网的实例做入侵检查。nday 记为披露后约 140 天进入 KEV。未在本期 pwn.watch 窗口出现。

- 厂商公告：https://github.com/rejetto/hfs/releases/tag/v3.2.1
- CISA KEV／NVD：https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://nvd.nist.gov/vuln/detail/CVE-2026-61500
- nday：https://www.nday.land/vuln/CVE-2026-61500
- X 跟进：https://x.com/sec_radar_jp/status/2127538012288364608

### 3. WP Rocket CVE-2026-125812：未认证 RCE，已在自动化利用（未入 KEV）

这是今日 X 上讨论最集中的漏洞之一。CVE-2026-125812（CVSS 9.8）是 WP Media 的 WordPress 缓存插件 WP Rocket 中的问题：对公开端点的输入校验不足，未认证攻击者可写入并执行从外部来源下载的 PHP 代码。BleepingComputer（2026-11-30）引述开发商称该插件用于超过 **560 万** 个站点、约 **39.4 万** 名客户。受影响为 **3.24.2 之前** 的版本，且需开启「LazyLoad for CSS background images」或「Host Fonts Locally」（官方称二者默认关闭）。WP Media 于 **11-19** 发布修复，周末公布公告，敦促升级到 **3.24.2** 或更高。Patchstack 观察到首次小规模、手工利用尝试出现在 **11-25 15:27 UTC**，次日转为全自动；攻击者有时在同一请求里走两条功能路径，以便站点只需开启其中一项即可中招。无法立即升级时，官方建议先关闭上述两项功能，并检查站点上是否已被植入文件或异常账户。未入本期 KEV。ExploitGrid 窗口内有对应公开 exploit 条目（EGE-GH-iN4qCH8）。已有公开 exploit／PoC，本文不链 PoC 仓库、不写利用步骤。

- 厂商公告：https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/
- 文章：https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/ 、https://packet-pilot.net/column/wp-rocket-rce/ 、https://techhelp.ca/wp-rocket-vulnerability-active-exploitation/
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-125812
- ExploitGrid（佐证「已有公开 exploit」，不链 PoC 仓库）：https://exploitgrid.net/vulnerabilities/CVE-2026-125812 、https://exploitgrid.net/exploits/EGE-GH-iN4qCH8
- X 原帖：https://x.com/engniiokai/status/2127430524599742796 、https://x.com/fofabot/status/2127295495563559044 、https://x.com/PacketPilot_X/status/2127328172605939763 、https://x.com/BursaMatus/status/2127466469541765251

### 4. GeoServer／Drupal KEV 期限为今日；GeoServer CVE-2026-120705 今日进入公开 PoC 阶段

昨日已报的 3 条 KEV **期限为 2026-11-30**：

- OSGeo GeoServer **CVE-2026-120705**（未认证 WFS GetFeatureById XML 注入，可 SSRF／读本地文件）与 **CVE-2026-129243**（服务名前缀绕过权限检查），可与其他漏洞链式达到未认证 RCE。升级到 **3.0.2／2.28.6／2.27.7**。nday 今日将 CVE-2026-120705 标为 +POC（11-30），并置顶（约 2 名研究者近期讨论）。
- Drupal 核心 **CVE-2026-136716**（SA-CORE-2026-019，Highly critical，访问绕过／安装器残留状态导致站点接管）。升级到 **10.6.23／11.3.23／11.4.14**。

CISA 目录无新的 GeoServer／Drupal 条目，但联邦与受 BOD 约束的机构应在今日完成缓解。请核对应打补丁的实例是否已升级。Perforce Puppet Enterprise **CVE-2026-115731**（反序列化）期限为 **2026-12-01**；BerriAI LiteLLM **CVE-2026-40217** 期限为 **2026-12-02**。11-28 已到期但仍须核对是否已补的条目包括 HPE／Juniper Session Smart、Vates Xen Orchestra、Mitel MiCollab 与 Danfoss AK-SM 800A 等（详见昨日晚报）。

- 厂商公告：https://geoserver.org/vulnerability/2026/11/23/cve-update.html 、https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47 、https://www.drupal.org/sa-core-2026-019
- CISA KEV／JSON：https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- nday：https://www.nday.land/vuln/CVE-2026-120705 、https://www.nday.land/vuln/CVE-2026-129243 、https://www.nday.land/vuln/CVE-2026-136716
- ExploitGrid（期限交叉，以 CISA 为准）：https://exploitgrid.net/vulnerabilities/CVE-2026-120705 、https://exploitgrid.net/vulnerabilities/CVE-2026-136716

### 5. 其他高信号漏洞（窗口内有讨论或公开 PoC／补丁，不展开利用细节）

- **Joomla! CMS CVE-2026-123214**（[20261111] 安装器缺失认证，影响 4.0.0–5.4.10、6.0.0–6.2.0）：@ptdbugs 称已发现公开 PoC／exploit（21 赞）。只记「已有公开 exploit」这一事实，不链 PoC。X 原帖：https://x.com/ptdbugs/status/2127442221200744735
- **AnsibleForms CVE-2026-73969 + CVE-2026-73968**（CVSS 9.8）：硬编码 JWT 密钥与输入清理绕过可组合成未认证 RCE，X 上称 PoC 已公开，应打补丁并轮换 JWT 密钥。X 原帖：https://x.com/0xdarkbear/status/2127403801254748662
- **D-Link** 多条新 CVE 在 X 与 CERT-PY 出现：R18 A1 的 CVE-2026-138362／CVE-2026-138366（栈溢出／未认证 RCE 评级很高，但有研究者指出部分「exploit」仓库只是固件转储、并无可用 PoC），以及 DIR-620S CVE-2026-138102（需登录后的诊断接口问题）。请以厂商固件升级说明为准，不要把「GitHub 上出现仓库」直接当成可利用 PoC。CERT-PY：https://www.cert.gov.py/vulnerabilidades-en-productos-d-link-5/ ；X：https://x.com/CERTpy/status/2127410449914474986 、https://x.com/EnclaveRadar/status/2127397767878173085
- **RubyGems 注册表严重缺陷 GHSA-7h7w-m82c-x2xg**（CVSS 9.0，**尚未分配 CVE**）：YAML 元数据校验忽略 !ruby/regexp 标签，可在所有权检查之前把攻击者提供的正则交给 Psych 编译；只需一把可推送的 API 密钥、不必拥有该 gem 名。The Hacker News 有完整报道。文章：https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html ；X：https://x.com/Dinosn/status/2127388896891699595
- **FFmpeg 披露量异常**：@xingyuwang 指出 FFmpeg 去年全年公开 13 条 CVE，今年 11 月一个月公开 171 条，其中约 130 条能对上 AI 安全团队 AISLE 的发现者署名。这更像是发现能力变化，而不是软件一夜之间「多了这么多洞」。X 原帖：https://x.com/xingyuwang/status/2127537924187304320
- **nday 今日进入补丁阶段、与 AI／MCP 相关的条目**（只记「已出补丁」与条目页，不链 PoC）：Jupyter MCP Server **CVE-2026-137189**（Host 头欺骗绕过此前修复）、PowerShell MCP **CVE-2026-137184**（WinRM 凭据出现在命令行）、mcp-ssh-manager **CVE-2026-77383／CVE-2026-129995**（数据库辅助与备份子系统命令注入）。条目页：https://www.nday.land/vuln/CVE-2026-137189 、https://www.nday.land/vuln/CVE-2026-137184 、https://www.nday.land/vuln/CVE-2026-77383 、https://www.nday.land/vuln/CVE-2026-129995

## 工具与 GitHub 发布

### 1. VoidBox：把 Windows Sandbox 做成轻量行为分析环境

LWiS 成员 @ipurple 发布开源项目 **VoidBox**（GitHub: ParityLock/VoidBox）：受 Any.Run 启发，在内置 Windows Sandbox 上做动态行为分析，技术栈为纯 Win32 ctypes + PyQt5，定位为「AI-ready」的轻量恶意软件分析实验室。仓库页面 200 可打开。

- X 原帖：https://x.com/ipurple/status/2127473989400338464
- GitHub：https://github.com/ParityLock/VoidBox

### 2. SilentChrome：不驱动 Chrome UI 即可写入扩展／Native Messaging／IWA 配置（红队工具）

@ipurple 介绍 **SilentChrome**：可在不操作 Chrome 界面的情况下安装 Chromium 扩展、native messaging 以及 Isolated Web App 配置，并同时提供独立 EXE 与 Cobalt Strike BOF 封装。属红队／对抗工具发布，防御方可用它理解此类持久化与配置篡改手法。不展开使用步骤。

- X 原帖：https://x.com/ipurple/status/2127410398056030708
- GitHub：https://github.com/kingofthenops/silentchrome-bof

### 3. 其他

- Windows 11 **Administrator Protection** 在 LWiS 上被 @PyroTek3、@SwiftOnSecurity 讨论，属系统加固特性而非新漏洞。文档：https://learn.microsoft.com/en-us/windows/security/application-security/application-control/administrator-protection/?tabs=intune ；X：https://x.com/PyroTek3/status/2127517455753084964
- @LambdaMamba／Malmons Lab 上线基于浏览器的游戏化恶意软件分析训练平台（含沙箱模拟），偏教学。https://lab.malmons.world ；X：https://x.com/LambdaMamba/status/2127425741692534822

若无更多高信号工具发布，其余 GitHub 自动 PoC 仓库只计数、不展开。

## APT / Malware 分析

### 1. UltraMob：政府间谍软件曾在 Apple App Store 上架约六个月

404 Media（Lorenzo Franceschi-Bicchierai，11-30）根据意大利数字权利组织 **Osservatorio Nessuno** 的报告：一家不太知名的意大利监控公司 **Robco** 将其政府客户向的间谍软件（研究者称为 **UltraMob**）送上 Apple App Store，并以网络工具的面貌存在约 **六个月**，直到研究者向 Apple 通报后才被下架。能力包括打开麦克风、跟踪位置、读取全部照片和视频，在部分情况下还可访问 WhatsApp 聊天。报道强调这再次说明 App Store 审核无法保证挡住商业级政府间谍软件。@josephfcox 原帖获得约 746 赞；@patrickwardle 转发 404 Media；Techmeme 亦汇总。AppleInsider、Michael Tsai 有转述。未在本期采集中见到可核验的样本哈希，故不编造 IoC。

- 文章：https://www.404media.co/government-malware-was-just-sitting-on-the-apple-app-store-for-months/ 、https://appleinsider.com/articles/26/11/30/government-malware-app-was-on-app-store-for-six-months 、https://mjtsai.com/blog/2026/11/30/ultramob-government-malware-in-the-app-store/
- X 原帖：https://x.com/josephfcox/status/2127455734572929185 、https://x.com/patrickwardle/status/2127514811470868854 、https://x.com/Techmeme/status/2127464099995132139

### 2. Weight2Shell：相同权重、不同硬件，可能触发后门式行为

The Hacker News（Ravie Lakshmanan，11-30）报道 CertiK 披露的 **Weight2Shell** 技术：两台机器加载「相同」的 AI 模型权重后，因浮点实现差异而产生不同行为，从而打破「哈希一致即模型一致」的假设。演示使用阿里云 Qwen：同一提示在本地 MacBook 上触发了工具调用（打开计算器），在 NVIDIA A100 云服务器上则给出正常问候。LWiS 成员 @Dinosn 转发；@UpwindMDR 亦作了预警摘要。这是供应链／模型完整性方向的研究披露，不是已分配 CVE 的在野活动。防御向含义：对模型产物做哈希校验并不足以证明行为一致，还需考虑硬件与数值计算路径。不转载训练或触发细节。

- 文章：https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html
- 原研究：https://www.certik.com/blog/weight2shell-how-floating-point-differences-can-trigger-llm-backdoors
- X 原帖：https://x.com/Dinosn/status/2127468264770916424 、https://x.com/UpwindMDR/status/2127522688982020462

### 3. RSA-2048「已被 AI 攻破」仍是传闻；BSI 关注，CIRG 成立

马斯克称「听几个人说过」某前沿 AI 实验室攻破了 RSA-2048 后，该说法在社交网络放大。@KimZetter 指出：若有人在 Anthropic 出来澄清「这与加密学突破无关」，恐慌本可减轻；并链接路透社报道称德国联邦信息安全办公室（BSI）正在审视该说法。本采集用浏览器 UA 访问该路透社 URL 时仍返回 **401**，故不以路透正文为据，改以已打开的 Schneier 博文与 Cyberinsider 报道交叉。Bruce Schneier《Will AI Break Cryptography This Week?》提醒：后量子格基算法可能比使用数十年的 RSA／DH 更容易成为目标；同时新成立的 **Cryptography Incident Review Group（CIRG）** 会评估密码分析突破并讨论披露方式。AI/TLDR 亦将 CIRG（约 21 名密码学家）列为今日 security 条目。结论：**目前没有公开的技术证明**，组织不必据此做紧急算法切换，但迁移后量子与关注 CIRG 后续声明是合理的准备。

- 文章：https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html 、https://cyberinsider.com/rsa-2048-break-rumors-cryptographers-review-group/
- 路透社（换 UA 后仍 401，仅作交叉、正文未核验）：https://www.reuters.com/business/media-telecom/german-cybersecurity-agency-examines-claim-rsa-2048-encryption-was-cracked-2026-11-30/
- X 原帖：https://x.com/KimZetter/status/2127463097397027304 、https://x.com/KimZetter/status/2127467753548493042 、https://x.com/Dinosn/status/2127468292797550903 、https://x.com/Dinosn/status/2127388761491472511

### 4. React2Keys：利用 React2Shell 在约 400 家组织窃取密钥

BleepingComputer 报道 CloudSEK 的发现：名为 **React2Keys** 的活动利用 React2Shell（**CVE-2025-55182**，React Server Components／Next.js 未认证 RCE），在 **11 月 9 日至 19 日** 约十天内，从约 **400** 家组织窃取云凭据、AI 服务令牌、API 密钥与数据库访问凭据。研究者进入攻击者基础设施后，看到约 190 万行外泄日志以及规模很大的工具包。攻击者通过证书透明日志以约三分钟一轮的频率发现新目标。这是对 2025 年末披露漏洞的持续自动化利用，不是新 0day，但说明未修复的 React2Shell 暴露面仍在被规模化收割。LWiS 上 @Dinosn 转发。

- 文章：https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/
- X 原帖：https://x.com/Dinosn/status/2127388544784089208

### 5. ThreatBook 关闭 CyberStrikeAI 开源版：offensive AI 框架继续被滥用

The Hacker News 报道，ThreatBook（已于上月成为 ARTEX 版权方）决定将 **CyberStrikeAI** 开源版下线。此前 ARTEX 原作者已因滥用将仓库改为闭源并停止公开开发。ThreatBook 创始人 Feng Xue 称看到越来越多攻击框架与真实攻击误用这类工具；商业版将通过 RedAgents.ai 向通过验证的企业提供，并保留在滥用时立即撤销访问的权利。文章并引述 Palo Alto Networks Unit 42：2026 年 7–9 月已有十多起全球活动在通过 Web 应用漏洞植入 webshell 后，使用自主 AI agent 扩大攻击。LWiS 上 @Dinosn 转发。

- 文章：https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html
- X 原帖：https://x.com/Dinosn/status/2127388652309188934

### 6. 其他事件与勒索声称

- **College Board**：Malwarebytes 报道攻击者触发密码重置，College Board 确认数据安全事件。https://www.malwarebytes.com/blog/news/2026/11/hackers-trigger-password-resets-in-college-board-breach ；X：https://x.com/Dinosn/status/2127388682823057475
- **Pacific Blue Cross**：BleepingComputer 报道该保险机构正在调查网络攻击。https://www.bleepingcomputer.com/news/security/insurance-provider-pacific-blue-cross-investigates-cyberattack/ ；X：https://x.com/Dinosn/status/2127393093007614279
- 暗网勒索／数据泄露账户（多为声称，未独立核验）：新出现名为「takahashi」的勒索组织声称袭击 The Whiting-Turner Contracting Company；Aur0ra 声称 Atlas（美国航空航天与防务制造商）；Qilin 声称 Aimbridge Hospitality；Interlock 声称美国法律与正义中心（ACLJ，约 1.1 TB）。来源主要为监控账号，当作线索而非已确认入侵。X：https://x.com/FalconFeedsio/status/2127534388196081760 、https://x.com/FalconFeedsio/status/2127526849412800762 、https://x.com/FalconFeedsio/status/2127513554375049522 、https://x.com/DailyDarkWeb/status/2127512819222430070
- 另有帖文提到 TGR-STA-1128／CyberAv3ngers／Storm-0784 对关键基础设施的持续活动，本期未打开足够的原文页，不展开。

## SecureFlow 信息流精选

按 community／blog／BugBounty 分组。与 X 已合并的条目不重复展开。WordPress core-updater（HackerOne 3913508）昨日已报，尽管 SecureFlow 今日给出新的 sf:id，本期不重复成条。

### BugBounty

- **HackerOne 4237284**：标题为「CVE-2026-125702: failed redirect another protocol upload UAF」（2026-12-01 00:09 北京时间）。公开报告页可打开（站点需 JS 才能看全文），本期只记录该公开标题与链接，不转载利用细节。原文：https://hackerone.com/reports/4237284
- **HackerOne 4247943**：标题为「Schannel: CURLSSLOPT_AUTO_CLIENT_CERT authenticates after cross-origin redirect via session cache」（2026-11-30 18:23 北京时间）。原文：https://hackerone.com/reports/4247943
- HackerOne 3761455（Stord 联系表单 HTML 注入）信号较低，只计数不展开。

### community

- **InfoSec Write-ups**：「One Parameter, One Request: How I Bypassed Access Controls and Unlocked a Restricted AI Feature」（2026-11-30 15:09 北京时间）。与 all 接口为同一篇。本采集用浏览器 UA 抽查原文时换 UA 加重试后仍 **403**，链接保留并注明。https://infosecwriteups.com/one-parameter-one-request-how-i-bypassed-access-controls-and-unlocked-a-restricted-ai-feature-67bee6ef87d3

### blog

本日无显著更新。

## AI/TLDR 动态

本窗口（约 36 小时、不在 seen_ids）共 **20** 条，其中 security 类 **2** 条。订阅源 https://ai-tldr.dev/feed.xml 为 200；下列 releases 详情页换 UA 加重试后仍 **403**，故以订阅源标题／摘要为准，并保留 ai-tldr 链接。今日 AI 圈的两条主线：一是密码学传闻与应对机制（CIRG 成立、Anthropic／ML-KEM 谣言、BSI 关注 RSA 说法，见上节）；二是产品与平台变动（Cursor 被 SpaceXSI 改名为 Grok Build 的记录、Claude 部分型号下线或调整、Copilot／Siri／AWS 办公套件等）。只记事实，不对谣言作证实。

### 安全

- **CIRG**：约 21 名密码学家组成 Cryptography Incident Review Group，准备评估并指导密码分析突破的披露。https://ai-tldr.dev/releases/cirg-cryptography-incident-review-group/ （详情页 403）
- **Google 账户锁定**：有开发者账户被停用的帖子引发对 Google AI 工具的担忧；Google 表示并非 Antigravity 导致，并称将提供短信修复。https://ai-tldr.dev/releases/google-account-lockout-antigravity-sms-verification/ （详情页 403）

### 模型与行业传闻

- 传闻称 Anthropic 即将公布针对 ML-KEM 的量子攻击结果，且实际利用仍需要大型量子计算机。未证实。https://ai-tldr.dev/releases/rumor-anthropic-ml-kem-quantum-break/ （详情页 403）
- Mistral Multimodal Embed：开源 1.24B、用于图像／视频／文本检索的嵌入模型。https://ai-tldr.dev/releases/mistral-multimodal-embed/
- Claude Mythos 5.2 进入 AWS GovCloud，面向通过验证的美国公共部门网络安全团队。https://ai-tldr.dev/releases/anthropic-claude-mythos-5-2-govcloud/
- Dario Amodei 称 Anthropic 将下一个模型的预训练推迟到 1 月，并把「控制节奏」写成若干主张。https://ai-tldr.dev/releases/dario-amodei-pace-the-frontier-part-2/
- OpenAI 提出「人必须保持控制」，呼吁前沿实验室接受对超人工智能的共同限制。https://ai-tldr.dev/releases/openai-people-must-remain-in-control/

### 工具与开源仓库

- AI/TLDR 记录：Cursor 编辑器现以 **Grok Build** 名称随 SpaceXSI 的终端 agent 一起发布，编辑器本身仍可照常使用。https://ai-tldr.dev/releases/spacexsi-cursor-is-now-grok-build/
- Claude Projects beta：Team／Enterprise 可在一个项目里并行跑多个线程。https://ai-tldr.dev/releases/anthropic-claude-projects-beta/
- GitHub Copilot for JetBrains：定时 Automation 预览，并可使用更多模型。https://ai-tldr.dev/releases/github-copilot-jetbrains-automation-2026-11-30/
- Claude Opus 4.8 仍可用，但 fast mode 已移除，speed: fast 请求会失败。https://ai-tldr.dev/releases/anthropic-opus-4-8-fast-mode-removed/
- Claude Sonnet 4.5 已从 Claude API 下线，继续调用会报错。https://ai-tldr.dev/releases/anthropic-claude-sonnet-4-5-retired/
- Google Search 可保留搜索历史同时选择不用于生成式 AI 训练。https://ai-tldr.dev/releases/google-search-services-history-ai-training-control/
- Siri AI 与 AP、BBC、CNN 等 20 余家出版方合作提供带出处的时事回答。https://ai-tldr.dev/releases/apple-siri-ai-news-publisher-partnerships/
- AWS Quick Docs／Sheets／Slides：面向人与 agent 的 AI 原生办公套件。https://ai-tldr.dev/releases/aws-quick-docs-sheets-slides/
- nvdriver：用 Rust 写的洁净室 NVIDIA GPU Linux 内核驱动尝试。https://ai-tldr.dev/releases/quixiai-nvdriver/

### 论文、研究与其他

- 有作者在诉讼中称 NVIDIA 不仅下载、还曾上传并与 Adobe 分享盗版书籍（指控，非已决事实）。https://ai-tldr.dev/releases/nvidia-authors-allege-seeding-pirated-books/
- Dmitry Kudryavtsev 介绍一套自托管、全天候跑 coding agent 的工厂式布置。https://ai-tldr.dev/releases/kudmitry-self-hosted-software-development-factory/
- video／纯 showcase 类（如 Wes Roth 评论密码学传闻、weights-as-code 演示）低信号，只计数不展开。

## Agent 用例动态

本窗口 Agent Use Cases RSS 新条目 **11** 条（源共 60 条）。今天的用例主要仍是：**编程／沙箱编码 agent 的工单化管理**、**浏览器 agent 订票与旅行**，以及 **个人助理（邮件、日历、报销）** 和 **营销／内容自动化**。与安全更相关的是「本地模型驱动的浏览器 agent」和「在远程 Linux 上给 agent 完整环境」——权限与凭证暴露面值得注意，但条目本身是用法记录，不复制提示词或攻击步骤。

### 安全相关（标出）

- 用本地 LLM（Ollama、llama.cpp）驱动开源浏览器 agent WebBrain 完成浏览器任务。https://agentusecases.ai/use-case/automate-browser-tasks-with-a-local-llm-agent
- 把 Hermes Agent 放到远程 Ubuntu 虚拟机上，让它自行检查机器、建工作区并验证项目。https://agentusecases.ai/use-case/let-an-agent-build-and-verify-a-project-on-its

### 旅行与浏览器操作

- 有人尝试用 Claude Code + Claude in Chrome，从战区场景重订航班（条目标题如此）。https://agentusecases.ai/use-case/rebook-flights-from-a-war-zone-with-a-browser-
- 用 agent 按步骤审批预订美联航机票，但航司两天后取消了订单。https://agentusecases.ai/use-case/book-a-united-flight-through-an-agent-with-ste
- 用 Claude 为家庭旅行寻找并预订更便宜的机票和酒店。https://agentusecases.ai/use-case/find-and-book-cheaper-flights-and-hotels-for-a

### 编程与产品交付

- Symphony 让开发者把沙箱编码 agent 的工作当成工单来分派和跟踪。https://agentusecases.ai/use-case/manage-sandboxed-coding-agents-like-tickets
- 有评论者三个月用 Replit Agent 做了 24 个应用，包括客户反馈工具。https://agentusecases.ai/use-case/build-client-apps-and-saas-tools-with-an-agent
- 用 Replit Agent 经 Stripe Link／Visa 采购办公用品并投放 Google Ads。https://agentusecases.ai/use-case/buy-business-supplies-and-launch-ad-campaigns
- 用 Replit Agent + Make 把文章生成改造成经授权的 API 应用并自动发社交媒体。https://agentusecases.ai/use-case/automate-article-creation-and-social-posting

### 个人助理

- 用 Microsoft Scout（名为 Red）与 OpenClaw 处理邮件、日历、费用和预约。https://agentusecases.ai/use-case/run-a-personal-agent-for-email-calendar-expens
- 用 AI 把收据照片先分类再人工核对，为报税做准备。https://agentusecases.ai/use-case/sort-receipt-photos-for-tax-season-prep

## 地址／IoC 汇总

本期打开的厂商公告、KEV 条目、Weight2Shell／UltraMob／React2Keys 等报道中，**未见需要原样抄录的公开 IoC**（无稳定的 C2 域名、IP、样本哈希或钱包地址被核验抄出）。勒索组织泄露站点与受害者名称来自监控账号的声称，不作为已确认 IoC。若后续厂商或 CloudSEK 报告给出可核验指标，再行补充。

未见公开 IoC。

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

- X Latest CVE／POC／exploit／0day：query (CVE OR POC OR exploit OR 0day OR 0-day) -is:retweet，start_time=2026-11-29T23:00:00Z，end_time≈2026-11-30T22:59:36Z；Latest 25 条仅约 3 分钟，已加 CVE-2026 Latest／relevancy 与主题补搜。
- X Latest 工具：query 含 url:github.com 与 red team／nuclei／C2 等；Latest 约 8.8 小时，已加 relevancy。
- X Latest 威胁：query "malware analysis" OR "threat report" OR "threat actor"；Latest 约 3.8 小时，relevancy 约覆盖 21 小时以上。
- LWiS List：list:1239330068461244424 -is:retweet，5 屏 125 条，覆盖约 13 小时（11-30 09:52–22:52 UTC）。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200，200 条，48 小时窗口新 5）
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （200；6 个有效源合计 600 条，新 1；吾爱破解已跳过）
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （200；11 个有效源合计 367 条，7 天窗口新 0；微信公众号已跳过）
- pwn.watch RSS：https://pwn.watch/feed.xml （200，50 条；lastBuildDate 2026-11-10 01:13:32 GMT，本窗口无新条目）；JSON：https://pwn.watch/feed.json
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （200，100 条，48 小时窗口新 26）
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （200，10 条）
- nday.land Just moved：https://www.nday.land/?since=48h （200，2 页，窗口内新阶段变化 64，窗口外置顶 8）
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （200，1810 条，dateReleased 2026-11-30T19:44:39.2733Z，本窗口新增 2）
- AI/TLDR Atom：https://ai-tldr.dev/feed.xml （200，50 条，窗口新 20，其中 security 2；部分 releases 页 403）
- Agent Use Cases RSS：https://agentusecases.ai/feed.xml （200，60 条，窗口新 11）
- 阮一峰 Atom（仅核验，周一不出节）：https://www.ruanyifeng.com/blog/atom.xml （200；最新第 421 期已在 seen_ids）
