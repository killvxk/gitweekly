# X 安全情报晚报 · 2026-12-28

> **报告日期**：2026-12-28（America/Santiago，星期一；对应香港时间 2026-12-29 约 07:00 CST/HKT）
> **窗口范围**：2026-12-27 23:01 UTC ～ 2026-12-28 约 23:00 UTC（约 24 小时，衔接上一期 2026-12-27 终点；香港时间 2026-12-28 07:01 ～ 2026-12-29 约 07:00 HKT）
> **X 采集概况（只读）**：公开 X 读取工具 `search_posts_all` + 用户 X 插件只读 `get_lists_posts`（单次最多 25 条，按 next_token 翻页）。Latest 3 组：CVE/POC/exploit/0day 翻 5 页共 125 条，因自动 CVE 机器人刷屏仅覆盖 2026-12-28 22:37～22:55 UTC（约 18 分钟）；github.com + C2/red team/nuclei 翻 2 页共 4 条（2026-12-28 06:01～14:56 UTC）；「malware analysis」OR「threat report」OR「threat actor」翻 15 页共 327 条（2026-12-27 23:10～2026-12-28 22:53 UTC，基本覆盖全窗口）。Relevancy 补搜 5 组共 158 条（2026-12-27 23:02～2026-12-28 22:13 UTC），补满约 24 小时。LWiS List（https://x.com/i/lists/1239330068461244424）翻 2 页共 187 条（2026-12-27 19:26～2026-12-28 22:52 UTC），完整覆盖窗口。合并去重后唯一帖 777 条，窗口内且不在 `seen_ids` 的 **766** 条。未发帖、未点赞、未关注、未转推、未收藏、未回复。
> **其他信源概况**：
> - **SecureFlow**：`all`（200 条，最新 2026-12-29 06:48 UTC+8）、`community`（7 源中 6 活跃源均 200，吾爱破解因 2024 年停更跳过）、`blog`（12 源中 11 活跃源均 200，微信公众号因 2025 年停更跳过）全部拉取完成，本窗口新增 **1** 条（BugBounty / HackerOne）。
> - **pwn.watch**：`https://pwn.watch/feed.xml` 返回 200，50 条（2026-12-28 07:15～22:15 UTC），本窗口不在 `seen_ids` 的新增 **47** 条。
> - **ExploitGrid**：`exploits` 与 `kev/active-deadlines` 均返回 200；exploits 列表最新一条为 2026-12-27 19:41 UTC（早于窗口起点），本窗口内新增 exploit **0** 条（48 小时内不在 `seen_ids` 的 32 条均属上一窗口，只计数不展开）；KEV 活跃期限 10 条。
> - **CISA KEV**：官方 JSON 返回 200，目录版本 2026.12.28，总计 **1,870** 条，本窗口新增 **3** 条（CVE-2026-152654、CVE-2026-139968、CVE-2026-155261，期限均为 2026-12-31）；**2026-12-30** 另有 4 条到期。
> - **nday.land**：`https://www.nday.land/?since=48h` 与 `/discussed` 返回 200，共 55 行；本窗口新增阶段变化 **48** 条（3 条 added to KEV、45 条 patch released），另有 7 条窗口外置顶项只计数；漏洞详情页 `/vuln/CVE-…` 换 UA + Referer 仍返回 403，改引列表页。
> - **XFeed 开源**：`https://xfeed.ai/data.json` 直连 403；换 UA + Referer 后直连与经出站代理仍为 **Cloudflare 403**，如实记录，本窗口计 0 条。
> - **资源雷达**：`https://fuzhang.net/Radar/rss.xml` box 直连 TLS 断开（curl 35 Broken pipe），经出站代理 `http://127.0.0.1:8791` 返回 200，短滚动快照 50 条（2026-12-28 14:36～22:35 UTC，跨度约 8 小时），过筛后防御向高信号 **0** 条。
> - **Latent Space AI News**：`https://latent.space/feeds/news.xml` 返回 200（20 条，最新 2026-12-24 08:09 UTC），本窗口新增 **0** 条（本日无新 AI News 简报）。
> - **APP喵**：`https://www.appmiu.com/feed` 返回 200（12 条，2026-12-03～2026-12-14），本窗口新增 **0** 条、高信号 **0** 条。
> - **O站 OpenOrigin**：全站与 9 个规定板块共 10 个 RSS 请求及 sitemap 均返回 200，合并 311 条（最新 id 2900；按 sitemap 核对，从最新 id 往下连续覆盖到的最小 id 为 2839），48 小时内不在 `seen_ids` 的新帖 41 条，过筛后防御向高信号 **0** 条。
> - **蓝点网**：经出站代理 `http://127.0.0.1:8791` 拉取 `https://www.landian.news/feed` 返回 200（20 条，2026-12-25 01:00～2026-12-28 03:30 UTC，最早一条早于窗口起点，无需翻页），本窗口不在 `seen_ids` 的新条目 **6** 条、高信号 **2** 条。
> - **量子位 QbitAI**：带随机参数 `https://www.qbitai.com/feed?v=417158869` 返回 200（10 条，2026-12-27 11:16～2026-12-28 11:49 UTC，已核对最新文章 519965 与首页最新一致，非旧缓存；最早一条早于窗口起点），过筛高信号 **3** 条。
> - **AI/TLDR**：`https://ai-tldr.dev/feed.xml` 返回 200，本窗口新增 **9** 条（其中 `security` 类 **2** 条）。
> - **Agent Use Cases**：`https://agentusecases.ai/feed.xml` 返回 200（60 条，最新 2026-12-07 09:00 UTC），本窗口新增 **0** 条。
> - **周末周刊（阮一峰）**：周六（2026-12-26）期已完整收录第 425 期，本日（周一）按每日十小节结构出报，不加周刊节。
> **验收状态**：**全部通过（4/4）** — 全部规定信源均已按要求采集并如实记录（XFeed 换 UA + Referer 后直连与代理仍 Cloudflare 403；资源雷达直连 TLS 断开，经出站代理 200）；报告内链接经浏览器 UA 核验，0 条 t.co、正文主链接 0 条 404（ai-tldr.dev 条目页、Huntress 与 NST 报道页换 UA + Referer 仍 403，CERT-In 公告页超时，蓝点网文章页直连 TLS 断开、经出站代理 200，均保留并注明；404 仅为 LWiS 信源说明中的占位示例链接）；每日十个小节齐全无空节，防御向未写入利用代码/payload/PoC 步骤且未链 PoC 仓库；box 报告落盘与 state.json 备份更新已完成。本机副本随后拷贝到 /Users/kenny1337/Desktop/_05_项目/X安全情报晚报/ 并读回确认。

---

## 今日摘要

1. **CISA 同日新增 3 个已遭利用漏洞入 KEV，期限均为 2026-12-31（CISA / X / pwn.watch / nday.land）**：SonicWall SMA1000 管理控制台 REST API 认证绕过 `CVE-2026-152654`（12.4.x，升级至 12.4.3-04052 或以后）；Six Apart Movable Type Listing Framework 未授权代码注入 `CVE-2026-139968`（修复版本 9.3.3 / 9.0.13 / 8.8.9）；Rocket Terminal Emulator Web Edition 缺失认证可被当作 WebSocket 代理 `CVE-2026-155261`（修复于 10.3.1.5）。nday.land 同步记录三者 12-28「added to KEV」。
2. **MSP 平台 HaloPSA 零日「Halo2Shell」公开后遭利用，托管平台整体下线（X / pwn.watch）**：研究者 12-27 公开未授权 RCE 链（暂无 CVE），Halo 将全部托管 PSA 平台下线，并敦促自托管用户离线排查；厂商已发布修复与排查指引。
3. **在野利用与高危修复密集发布**：Systancia CyberElements Gate/Cleanroom 预认证 RCE 链（`CVE-2026-145722`/`145723`）标记为在野利用；CERT-In 再次警告 Apple `CVE-2026-145459` 在野利用，建议升级至 iOS/iPadOS 27.3.1；OpenSSH 10.7 一次修复 50 个 CVE（含 Kerberos 票据替换 `CVE-2026-161184`）；Hitachi Content Platform 未授权 RCE `CVE-2026-160357` 暂无修复版本；XWiki 平台与 OIDC 扩展、Evidian WAM、node-forge 等发布高危修复。
4. **数据泄露、勒索声称与 AI 安全事件**：槟城州政府确认测试服务器遭入侵、逾 10 万条 MyKad 记录被声称获取；zachxbt 公开指认数据勒索团伙 Redact 与 Falcon 相关威胁行为者；Coinbase 确认圣诞节存款处理漏洞被利用、公司自有资金被盗（链上估算超 8,000 万美元）；Claude Desktop 内置加密设备检查模块（Umber Finch）被逆向披露；量子位报道 360 披露针对 50 余家第三方支付机构银企直连系统的 AI「打金」攻击。

---

## CVE / POC / 漏洞

### 1. CISA 将 SonicWall SMA1000 认证绕过 CVE-2026-152654 列入 KEV（来源：CISA KEV / X / pwn.watch / nday.land）
- **影响与风险**：SMA 1000 系列（6210、7210、8200v）固件 12.4.x 的管理控制台 REST API 存在认证绕过，能访问管理接口的远程未授权攻击者可读取设备配置并修改安全相关设置；若 SSH 可达，可能进一步接管底层操作系统。SonicWall 12 月 17–18 日曾警告疑似利用尝试。
- **修复与狩猎建议**：12.4.x 升级至 12.4.3-04052 或以后版本（12.5.x 与 SMA 100 不受影响）；限制管理接口与 SSH 的可达范围，核查配置变更与异常登录。CISA 期限 2026-12-31。
- **地址列表**：
  - X 原帖：https://x.com/showtechweekly/status/2137683072451514570 、https://x.com/__kokumoto/status/2137683788578885704
  - 厂商公告：https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024
  - CISA KEV / NVD：https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://nvd.nist.gov/vuln/detail/CVE-2026-152654
  - 情报条目页：https://pwn.watch/i/sonicwall-sma1000-rest-api-auth-bypass-cve-2026-152654 、https://www.nday.land/?since=48h

### 2. CISA 将 Six Apart Movable Type 代码注入 CVE-2026-139968 列入 KEV（来源：CISA KEV / X / nday.land）
- **影响与风险**：Movable Type Listing Framework 存在代码注入，远程未授权攻击者可执行任意 Perl 代码。Six Apart 12 月 24 日已表示观察到利用攻击；CISA 12 月 28 日将其加入 KEV。
- **修复与狩猎建议**：升级至 9.3.3、9.0.13 或 8.8.9（Premium MT8 系列为 2.21）；已停止维护的版本无修复，应升级到受支持版本；检查站点文件与发布凭据是否被篡改。CISA 期限 2026-12-31。
- **地址列表**：
  - X 原帖：https://x.com/threatpodium/status/2137650138118234591 、https://x.com/auntieinc888/status/2137682548998443487
  - 厂商公告：https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html 、https://movabletype.org/news/2026/12/mt-933-released.html
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-139968
  - 情报列表页：https://www.nday.land/?since=48h

### 3. CISA 将 Rocket Terminal Emulator Web Edition 缺失认证 CVE-2026-155261 列入 KEV（来源：CISA KEV / pwn.watch / nday.land）
- **影响与风险**：RTE Web 10.x 在 10.3.1.5 之前缺失关键功能认证，远程未授权攻击者可把应用当作 WebSocket 到 TCP 的代理，连接 RTE Web 服务器可达的任意主机或内部网络。Rocket Software 确认已有在野利用报告。
- **修复与狩猎建议**：升级至 RTE Web 10.3.1.5 与 Rocket Web Deployment Manager（WDM）10.3.1.5；排查经该服务发起的异常内网连接。CISA 期限 2026-12-31。
- **地址列表**：
  - X 原帖：https://x.com/EnclaveRadar/status/2137631055175684228
  - 厂商公告：https://community.rocketsoftware.com/rocket-host-access-24/rocket-te-web-rte-web-and-rocket-web-deployment-manager-wdm-security-vulnerability-36712
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-155261
  - 情报条目页：https://pwn.watch/i/rocket-terminal-emulator-web-websocket-proxy-cve-2026-155261

### 4. HaloPSA 零日「Halo2Shell」未授权 RCE 链公开后遭利用，托管平台整体下线（来源：X / pwn.watch）
- **影响与风险**：研究者 12 月 27 日约 20:35 UTC 公开针对 MSP 平台 HaloPSA 的未授权远程代码执行链（暂无 CVE），可获得服务器 SYSTEM 权限。Halo 随后将全部托管 PSA 平台下线，并敦促自托管用户离线。防御向仅记录「已有公开利用链」这一事实，不链利用代码仓库。
- **修复与狩猎建议**：自托管用户按厂商排查指引检查是否被入侵，应用厂商修复后再恢复服务；审计工单 API、API 密钥与邮件模板相关日志。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2137449866313744603 、https://x.com/auntieinc888/status/2137680882509218010
  - 厂商状态与排查指引：https://status.haloservicesolutions.com/ 、https://www.usehalo.com/checking-for-a-halo2shell-exploit
  - 报道与分析：https://thehackernews.com/2026/12/halo-takes-its-entire-hosted-psa.html 、https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/ 、https://www.huntress.com/blog/halo2shell-halopsa （Huntress 换 UA + Referer 仍 403，保留）
  - 情报条目页：https://pwn.watch/i/halopsa-halo2shell-unauth-rce-zero-day-dec-2026

### 5. Systancia CyberElements Gate / Cleanroom 预认证 RCE 提权链遭在野利用（CVE-2026-145722、CVE-2026-145723）（来源：X / pwn.watch）
- **影响与风险**：CyberElements Gate（原 IPdiva）8.9.1 及以前、Cleanroom 4.6.1 及以前存在预认证漏洞链，远程攻击者可执行命令并提权至 root；CVE 记录标记为在野利用。有研究者指出修复后版本号仍显示 8.9.1，已修复与未修复网关外观相同。
- **修复与狩猎建议**：通过 Systancia 客户门户获取并应用修复，不要仅凭版本号判断；核查网关日志与异常文件。
- **地址列表**：
  - X 原帖：https://x.com/Rachidmarcil/status/2137571042440954204 、https://x.com/severitydaily/status/2137599019052335475
  - 厂商公告：https://www.systancia.com/cstd-rce-pre-authentifiee-avec-elevation-de-privilege-pour-les-produits-cyberelements-gate-et-cyberelements-cleanroom/
  - 第三方公告：https://advisories.orangecyberdefense.com/advisories/171
  - 情报条目页：https://pwn.watch/i/systancia-cyberelements-gate-cleanroom-rce-chain-cve-2026-145722

### 6. CERT-In 再次警告 Apple CVE-2026-145459 遭在野利用（来源：X / CISA KEV）
- **影响与风险**：CERT-In 于 12 月 28 日发布公告 CIAD-2026-0068，称 Apple 漏洞 CVE-2026-145459 正被在野利用，涉及 iPhone、iPad 与 Mac；该漏洞已于 12 月 22 日进入 CISA KEV。影响 iOS/iPadOS 27.3.1 之前的设备。
- **修复与狩猎建议**：将 iPhone/iPad 升级至 27.3.1 或更新版本；仅升级到 27.3 的设备仍需再更新。
- **地址列表**：
  - X 原帖：https://x.com/CXOPlaybookHQ/status/2137511447399682205 、https://x.com/RisingIndiaHQ/status/2137477973137662316
  - CERT-In 公告（box 访问超时，保留）：https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES02&VLCODE=CIAD-2026-0068
  - Apple 公告：https://support.apple.com/en-us/150281

### 7. OpenSSH 10.7 修复 50 个 CVE，含 sshd Kerberos 票据替换（CVE-2026-161184）（来源：pwn.watch）
- **影响与风险**：OpenSSH 于 12 月 28 日发布 10.7/10.7p1，修复 50 个新分配 CVE。重点包括 sshd 中的 Kerberos 5 票据替换问题（CVE-2026-161184，CVSS 8.2），以及客户端在代理复用模式下面对恶意服务器可触发的释放后使用（CVE-2026-161179）。
- **修复与狩猎建议**：服务器与客户端升级至 10.7p1；使用 Kerberos 认证的 sshd 优先处理。
- **地址列表**：
  - 厂商发布说明：https://www.openssh.org/releasenotes.html#10.7 、https://www.openssh.org/txt/release-10.7
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-161184 、https://nvd.nist.gov/vuln/detail/CVE-2026-161179
  - 情报条目页：https://pwn.watch/i/openssh-10-7-security-release-cve-2026-161184

### 8. Hitachi Content Platform 未授权 RCE（CVE-2026-160357），暂无修复版本（来源：pwn.watch / X）
- **影响与风险**：HCP 9.7.x 至 10.1.1.14 的元数据查询（MQE Search）接口认证绕过结合 Apache Solr CoreAdmin 功能，远程未授权攻击者可放置并执行恶意文件（CVSS 4.0 9.3）。
- **修复与狩猎建议**：Hitachi 建议立即禁用元数据查询 API，并限制网关转发头与外部 XML 访问；关注厂商后续修复版本。
- **地址列表**：
  - X 原帖：https://x.com/cvedotnow/status/2137652817716261272 、https://x.com/CVERecord/status/2137673348809216287
  - 厂商公告：https://knowledge.hitachivantara.com/portal/app/portlets/results/viewsolution.jsp?solutionid=261228141630363&page=1&position=1&q=CVE-2026-160357&isfavorite=false
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-160357
  - 情报条目页：https://pwn.watch/i/hitachi-content-platform-mqe-search-rce-cve-2026-160357

### 9. XWiki 平台与 OpenID Connect 扩展披露多项严重漏洞（CVE-2026-160819、CVE-2026-160938 等）（来源：pwn.watch / X）
- **影响与风险**：XWiki Platform 的 WikiManager.CreateWiki 默认对未授权访客开放查看权限，可导致未授权代码执行（CVE-2026-160819，CVSS 4.0 9.3）；可选 OIDC 认证扩展 2.26.0 之前可能接受未验证签名的 ID token，导致以任意用户（含管理员）登录（CVE-2026-160938）。
- **修复与狩猎建议**：应用 XWiki 平台修复提交；OIDC 扩展升级至 2.26.0（2.25.3 仅为部分修复，无缓解措施）。
- **地址列表**：
  - X 原帖：https://x.com/EnclaveRadar/status/2137559213672947744
  - 厂商安全公告：https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-4q5f-cqm8-gc83 、https://github.com/xwiki-contrib/oidc/security/advisories/GHSA-89rh-j7g3-3hrm
  - 情报条目页：https://pwn.watch/i/xwiki-platform-rce-ssrf-xxe-cve-2026-160819-160766 、https://pwn.watch/i/xwiki-oidc-auth-bypass-rce-cve-2026-160938-160920

### 10. 其他高危修复与在野动态汇总（来源：pwn.watch / X / nday.land）
- **Evidian Web Access Manager** WebAuthn API 缺失认证可致任意账户接管（CVE-2026-146670，标记在野利用），修复版本见厂商公告：https://customercare.evidian.com/page/q009697 、https://pwn.watch/i/evidian-wam-webauthn-api-auth-bypass-cve-2026-146670
- **node-forge** 1.4.6 与 1.5.0 修复 14 个 TLS、X.509 与 PEM 安全问题；nday.land 记录多项 Forge 补丁阶段变化：https://github.com/digitalbazaar/forge/releases/tag/v1.5.0 、https://pwn.watch/i/node-forge-1-4-6-1-5-0-tls-x509-security-fixes-dec-2026
- **备份软件参数注入**：Arkeep < 0.6.0（CVE-2026-161178）与 Borg Backup Server <= 2.94.0（CVE-2026-161180）可被非管理员用户在备份代理上执行命令，分别修复于 0.6.0 与 2.94.1：https://pwn.watch/i/arkeep-restic-backup-policy-arg-injection-cve-2026-161178 、https://pwn.watch/i/borg-backup-server-arg-injection-root-rce-cve-2026-161180
- **Vite 开发服务器 CVE-2026-140097**：X 上提醒不要用 `--host` 暴露开发服务器，有帖称已确认在野利用；保持仅监听 localhost 并轮换可达密钥：https://x.com/obie22221/status/2137683092152152183 、https://x.com/BytesNora/status/2137509197549801905
- **Cacti 登录绕过**：X 上讨论 Cacti 在特定 nginx PHP 配置下可未登录创建管理员账户：https://x.com/aaPanel_TV/status/2137482068351394173
- **Forgejo CVE-2026-159194**：已修复于 15.0.15、17.0.5，CVE 记录称 12 月遭在野利用：https://x.com/7H3CYF4RX/status/2137333422515445998
- **ExploitGrid**：本窗口内无新增 exploit 记录（列表最新为 2026-12-27 19:41 UTC）。**KEV 期限**：新增 3 条期限 2026-12-31；2026-12-30 到期的有 CVE-2024-3157、CVE-2025-54249、CVE-2025-4123、CVE-2024-25608。

---

## 工具与 GitHub 发布

### 1. LOLBAS 新增多个可用于间接执行的 Windows 签名程序条目（来源：X）
- **说明**：LOLBAS 项目维护者 Wietze 发布近期新增条目，包括 scp/sftp/ssh.exe 间接命令执行、ssh-keygen.exe DLL 执行、wslc.exe、code-tunnel.exe 代理执行、MpCmdRun.exe 文件读取、winget.exe 执行 PowerShell 等。防御方可据此补充检测规则与狩猎查询。
- **地址列表**：
  - X 原帖：https://x.com/Wietze/status/2137549702623072302
  - 项目页：https://lolbas-project.github.io/

### 2. NoctisTrace v1.0.0：面向恶意软件分析与威胁狩猎的开源 Linux 工具集（来源：X）
- **说明**：作者发布 NoctisTrace v1.0.0，提供 PE 与 .NET 分析、IMPHASH、IoC 提取、YARA 与样本比对等功能。
- **地址列表**：
  - X 原帖：https://x.com/R3d_S0n_777/status/2137522420387029259
  - GitHub：https://github.com/Kr4k0w/NoctisTrace

### 3. 其他来源过筛结果
- XFeed 开源：Cloudflare 403，未能采集，计 0 条。
- 资源雷达：快照 50 条，过筛高信号 0 条。
- APP喵：本窗口新增 0 条，高信号 0 条。
- O站 OpenOrigin：48 小时内新帖 41 条，多为破限、羊毛、账号与闲聊，过筛高信号 0 条。

---

## APT / Malware 分析

### 1. zachxbt 公开指认与数据勒索团伙 Redact、Falcon 相关的威胁行为者（来源：X）
- **说明**：链上调查者 zachxbt 发布长帖，指认一名美国缅因州相关人员（化名 HZ）参与数据勒索团伙 Redact 与 Falcon，称两团伙自 2026 年 8 月以来从上市及私营企业勒索约 1 亿美元，并公布其追踪到的勒索付款流向。相关指控尚未经司法程序确认。
- **地址列表**：
  - X 原帖：https://x.com/zachxbt/status/2137558242989674856 、https://x.com/zachxbt/status/2137558252166815935

### 2. 马来西亚槟城州政府确认测试服务器遭入侵（来源：X）
- **说明**：槟城州政府确认一台测试服务器遭入侵，威胁行为者声称获取逾 10 万条 MyKad 记录；据报道泄露还涉及邮箱、电话与 GPS 数据，疑与州政府 e2psm 平台相关。
- **地址列表**：
  - X 原帖：https://x.com/NewsBFM/status/2137512646610190557
  - 报道（换 UA + Referer 仍 403，保留）：https://www.nst.com.my/news/regional/2026/12/1607887/penang-confirms-testing-server-breach-after-100000-mykad-data-leak

### 3. Coinbase 确认圣诞节存款处理漏洞被利用，公司自有资金被盗（来源：蓝点网 / X）
- **说明**：Coinbase 发布安全公告确认，攻击者在圣诞节当天利用平台存款处理漏洞窃取部分公司自有资金，称漏洞已修复、客户资金不受影响。链上分析师估算被盗资产超过 8,000 万美元，主要为 USDC 与部分 cbBTC；Coinbase 未公布具体金额与受影响子系统。
- **地址列表**：
  - 蓝点网文章页（直连 TLS 断开，经出站代理 200）：https://www.landian.news/archives/156718.html
  - X 原帖：https://x.com/LeoMarketsHQ/status/2137344973687402839

### 4. 勒索与泄露声称（均未经独立核实）
- The Gentlemen 勒索团伙声称入侵西班牙圣家堂（Sagrada Família）：https://x.com/H4ckmanac/status/2137471307214180738
- 暗网论坛声称哥伦比亚税务局 DIAN 约 2,080 万条公民记录遭窃：https://x.com/MonThreat/status/2137622925918327228

---

## SecureFlow 信息流精选

本日 SecureFlow `all`、`community`（6 活跃源）与 `blog`（11 活跃源）全部拉取完成，本窗口新增高信号条目 **1** 条：

### BugBounty
- **HackerOne**：`[$973]CSRF on Launchpad /identity/replace yields OAuth access to a victim's Basecamp account`（2026-12-29 06:48 UTC+8）— 披露 Launchpad 身份替换接口的 CSRF 问题，可导致攻击者获得受害者 Basecamp 账户的 OAuth 访问权限，提醒账户绑定与身份替换流程校验请求来源与 CSRF 令牌。
  - 原文链接：https://hackerone.com/reports/4378032

---

## AI/TLDR 动态

本窗口合计收录 **12** 条（AI/TLDR 订阅源新增 **9** 条，含 `security` 类 **2** 条；Latent Space AI News 新增 **0** 条，本日无新 AI News 简报；并入量子位高信号 **3** 条）。今日 AI 圈重点集中在 AI 产品的隐私与安全事件：Claude Desktop 内置的加密设备检查模块被逆向披露，收集大量设备与环境信息；Mistral Vibe 沙箱入侵事件在 AI/TLDR 再次被汇总，用户被建议更换存储的密钥；360 披露针对支付机构银企直连系统的 AI 自动化「打金」攻击。工具侧，FastAPI 0.169 内置 MCP 服务支持，Lusor 让 AI agent 操作真实手机应用。

### 安全（优先）
- **【安全】Claude Desktop 内置加密设备检查模块（Umber Finch）被逆向披露（来源：AI/TLDR / 蓝点网 / X）**：开发者逆向发现 Claude Desktop 内置加密的设备检查模块，服务端启用后会收集设备、硬件、进程、虚拟化、网络端口等大量信息；蓝点网称报告含 136 个字段。AI/TLDR 标题称该模块已被关闭，此说法以原始披露为准。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/anthropic-claude-desktop-umber-finch-device-check/
  - 蓝点网文章页（直连 TLS 断开，经出站代理 200）：https://www.landian.news/archives/156719.html
  - X 原帖：https://x.com/Dinosn/status/2137499985256018258
- **【安全】Mistral Vibe 沙箱入侵：用户被建议更换存储的密钥（来源：AI/TLDR）**：入侵者 11 月进入 Mistral 部分云端编码沙箱，用户约七周后才获知。上一期已报道该事件，本条为 AI/TLDR 本窗口更新条目。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/mistral-vibe-sandbox-intrusion/
- **【安全】（来源：量子位）360 首次起底 AI「打金」攻击并发布金融行业专项 AI 安全防护方案**：报道称 50 余家第三方支付机构的银企直连系统遭遇借助 AI 工具的攻击，个别企业账户被盗划数百万元；360 称追踪到攻击者使用的 AI 自动化渗透平台。厂商口径，未经独立核实。
  - 量子位文章页：https://www.qbitai.com/2026/12/519893.html

### 模型与安全护栏
- **（来源：量子位）谷歌为 Gemini 增加密码分析相关拒答限制**：量子位报道谷歌给 Gemini 的相关能力设限，触及特定红线时拒答；与上一期 AI/TLDR 报道的 Gemini 密码分析防护为同一事件的中文跟进。
  - 量子位文章页：https://www.qbitai.com/2026/12/519945.html
  - 原始来源：https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/

### 工具与开源
- **FastAPI 0.169 通过 FastMCP 内置 MCP 服务支持**：同一应用可同时提供 HTTP API 与 MCP 工具。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/fastapi-0-169-mcp-support/
- **Lusor：让 AI agent 与脚本操作真实 iPhone 与 Android 应用的开源工具**。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/lusor-ai-lusor/
- **Codex Cloud 应用预览：在 ChatGPT 中构建并测试 iPhone 应用**。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/openai-codex-cloud-iphone-ipad-app-previews/
- **MinerU 4.5：面向照片与扫描页的文档解析**。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/opendatalab-mineru-4-5/
- **Agent WeChat v4.18：面向 AI agent 的开源微信客户端新增 ClawBot 聊天**（蓝点网亦有报道，提及封号风险）。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/thisnick-agent-wechat-v4-18/
  - 蓝点网文章页：https://www.landian.news/archives/156720.html

### Agent 与行业观点
- **（来源：量子位）MiniMax 公开 AI 管家 Bunny 底层架构，一个窗口统筹 20 项并行任务**。
  - 量子位文章页：https://www.qbitai.com/2026/12/519897.html
- **Josh Strange：前沿实验室正在「收起梯子」**，文章讨论开放模型的出路。
  - AI/TLDR 条目页（Cloudflare 403，保留订阅源链接）：https://ai-tldr.dev/releases/josh-strange-pulling-up-the-ladder/
- **视频（低信号，仅计数）**：Wes Roth 解读 METR 关于 Anthropic 监控内部 agent 的报告：https://ai-tldr.dev/releases/wes-roth-metr-anthropic-monitoring-dec28/

---

## Agent 用例动态

本日无显著更新。`https://agentusecases.ai/feed.xml` 返回 200（共 60 条，最新一条发布于 2026-12-07 09:00 UTC），本窗口（24–48 小时内）新增条目数为 **0**。

---

## 地址／IoC 汇总

- zachxbt 帖子中列出的勒索付款相关比特币地址（调查者公开追踪，原样抄录）：`bc1qd5s3sanaf8zs337pqx0hp6xcue7qll7vaclr0n`
  - 来源：https://x.com/zachxbt/status/2137558252166815935
- 除上述外，本日已核验条目中未见其他公开 IoC（无经核验的 C2 地址、恶意 IP、样本哈希）。

---

## LWiS 固定信源

# LWiS 固定信源（每日交叉，不替代 X Latest）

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
## 蓝点网 landian.news（2026-12-12 加入，高信号过滤后按内容并入已有小节，不单独成节）
- 页面：https://www.landian.news/ （中文科技新闻站，偏消费科技、Windows／系统更新、软件与 AI 产品资讯；有「安全资讯」分类 https://www.landian.news/tech/security ）
- 采集用 RSS：https://www.landian.news/feed （WordPress RSS 2.0，application/rss+xml，每页 20 条；分页 https://www.landian.news/feed?paged=2 有效）。第 1 页最早一条 pubDate 晚于窗口起点时再取 ?paged=2。
- 可选补充：安全资讯分类源 https://www.landian.news/tech/security/feed （20 条，2026-12-12 探测时回溯约 10 天），仅在全站源覆盖不足或需回看安全资讯时用，按同一去重键合并。/category/security/feed 跳到空评论源，不要用；/feed/atom 是同一批 20 条，不必另取。
- 时间窗口字段：item.pubDate，时区 +0000（UTC），换算香港时间 +8。
- 2026-12-12 21:42 HKT 探测：公开 HTTP 读取返回 200、application/rss+xml；第 1 页 20 条，最新 12-12 13:30 HKT、最早 12-11 10:00 HKT，跨度约 27.5 小时，可覆盖 24 小时；?paged=2 为 12-11 09:30 HKT 至 12-10 08:30 HKT。box 上 curl／wget／Python urllib／node 直连 www.landian.news 时 TLS 被对端断开（HTTP/2 PROTOCOL_ERROR／SSL unexpected eof，不是 403），经 box 出站代理 curl -x http://127.0.0.1:8791 返回 200 且内容一致；直连失败先经出站代理重试，仍失败如实记录、不编造。
- 去重键：ldn:{文章id}（文章 id 取自 guid https://www.landian.news/?p={文章id} 或 link https://www.landian.news/archives/{文章id}.html；报告引用用 archives 链接）。下载／推广型条目 link 与 guid 为 https://www.landian.news/download/{id}.html，记 ldn:{链接}，一律跳过。
- 高信号（保留）：漏洞披露、紧急安全更新与修复版本、在野利用、数据泄露／入侵、恶意软件与供应链投毒／下载被篡改、提示词注入等 AI 安全事件、重要隐私／证书／密码学变更、有价值的开源安全工具。「安全资讯」分类是强提示但不是唯一依据，其他分类里的安全事件也保留。
- 跳过：纯消费科技与产品发布、硬件跑分、非安全的系统更新故障、VPS／服务器促销与 /download/ 推广、旧 id 重新推送的活动帖、网盘与会员规则、加密货币行情、软件破解／激活、与安全无关的一般行业／人物新闻与 AI 产品动态。
- 并入规则：新闻简报型来源，按内容并入对应已有小节——漏洞／补丁／紧急更新进「CVE / POC / 漏洞」，入侵／泄露／恶意软件进「APT / Malware 分析」，开源安全工具进「工具与 GitHub 发布」，AI 安全事件可在「AI/TLDR 动态」交叉。与 X／KEV／SecureFlow／pwn.watch 同一事件合并，列蓝点网文章页作佐证并标「来源：蓝点网」。需要原始来源时可只读文章页或 https://www.landian.news/archives/{文章id}.md（文末「消息源」）。不单独成节。
- 0 条口径：源拉取成功、过滤后没有高信号条目，记「蓝点网 高信号 0 条」，不算失败；只有源请求失败（非 200、非 RSS）才记采集失败并如实说明。
- 只用公开 GET（带浏览器 UA 与 Accept／Accept-Language），遇 403 加 Referer: https://www.landian.news/ 重试一次；不登录。robots.txt 未禁止 /feed 与 /archives/，但禁止 /?p=*，不要用 /?p= 形式抓取。
## 量子位 QbitAI（2026-12-20 加入，高信号过滤后并入已有小节，不单独成节）
- 页面：https://www.qbitai.com/ （中文 AI 与前沿科技媒体，站点描述「追踪人工智能新趋势，报道科技行业新突破」；大模型、Agent、具身智能、智能车、AI 产业与人物为主，AI 安全类报道是少数）
- 采集用 RSS：https://www.qbitai.com/feed （WordPress RSS 2.0，application/rss+xml，每页 10 条；首页 alternate 链接也指向它）。/rss、/feed/rss2 301 到 /feed；/rss.xml、/atom.xml 404；/feed/atom 为同批 10 条的 Atom 版，不必另取。
- CDN 旧缓存：不带查询参数的 /feed 与 /feed/atom 会由 CDN 边缘节点返回旧副本（2026-12-20 01:35–01:42 HKT 探测时 /feed 最新一条停在 12-18 22:40 HKT，实际最新为 12-19 23:59 HKT，落后约 25 小时；Cache-Control: no-cache 无效）。采集必须带随机查询参数：https://www.qbitai.com/feed?v={随机数} ，并核对最新一条 pubDate 与首页最新文章一致；落后则换随机参数重取，仍落后在报告写明。
- 分页：https://www.qbitai.com/feed?v={随机数}&paged=2 （每页 10 条，顺序翻页；?paged=2&v=… 会 301 到 ?v=…&paged=2，curl 加 -L 或把 v 放前面；不带随机参数的 ?paged=2 也可能是旧缓存）。第 1 页探测时跨度约 30.3 小时（12-19 23:59 HKT 至 12-18 17:38 HKT），通常覆盖 24 小时；最早一条晚于窗口起点再取第 2 页。不要用首页当 24 小时清单（首页是相对时间）。
- 时间窗口字段：item.pubDate，时区 +0000（UTC），换算香港时间 +8。
- box 网络：2026-12-20 探测 box 直连首页、robots.txt、/feed、/feed?paged=2、/feed/atom 均 200；经出站代理 curl -x http://127.0.0.1:8791 也 200，条目一致。日后直连失败先改 HTTP/1.1、加 Referer，再经出站代理重试，仍失败如实记录、不编造。
- 去重键：qba:{文章id}（文章 id 取自 guid https://www.qbitai.com/?p={文章id} 或 link https://www.qbitai.com/YYYY/MM/{文章id}.html；报告引用用 link）。不要请求 /?p= 形式（探测时该形式请求在 TLS 读取阶段被对端断开）。
- 高信号（保留）：AI 安全事件（AI 系统被攻击／被利用、AI 驱动的攻击、模型或 AI 产品漏洞、提示注入、越狱与防护、模型安全研究与评测）、AI 相关数据泄露与隐私事件、重要隐私／数据合规变化、涉及安全／隐私／内容安全／出口管制的重要 AI 监管动态、重要大模型／开源模型／开源 AI 工具发布、重要 Agent 产品与框架动态（含 Agent 安全）。「AI安全」分类是强提示但不是唯一依据。
- 跳过：dc:creator 为「量子位的朋友们」的厂商软文／推广稿（除非含可核验的重大安全事件并另找原始来源核实）、广告、大会与活动预告、普通融资与创业快讯、智能车新车发布与价格、消费数码、娱乐化或八卦式 AI 新闻、与安全无关的一般产业／人物新闻、纯榜单刷分稿。
- 并入规则：默认并入「AI/TLDR 动态」并标「来源：量子位」，与 AI/TLDR、Latent Space 同一事件合并；明确漏洞进「CVE / POC / 漏洞」，入侵／泄露／恶意软件进「APT / Malware 分析」，开源安全工具进「工具与 GitHub 发布」，Agent 用法类可在「Agent 用例动态」交叉。不单独成节。
- 0 条口径：源拉取成功、过滤后没有高信号条目，记「量子位 高信号 0 条」，不算失败；只有源请求失败（非 200、非 RSS）才记采集失败并如实说明。
- 只用公开 GET（带浏览器 UA 与 Accept／Accept-Language），遇 403 加 Referer: https://www.qbitai.com/ 重试一次；不登录，不调用 /wp-json/。robots.txt 只禁止 /wp-admin/（允许 admin-ajax.php），未禁止 /feed 与文章页。

---


## 来源搜索 URL

- **X 只读采集**（`search_posts_all` + `get_lists_posts`，777 条唯一帖，窗口内未见 766 条）：
  - Latest CVE/POC/exploit/0day：`(CVE OR POC OR exploit OR 0day) -is:retweet`（5 页 125 条，2026-12-28 22:37～22:55 UTC，约 18 分钟）
  - Latest github.com + C2/red team/nuclei：`github.com (C2 OR "red team" OR nuclei) -is:retweet`（2 页 4 条，2026-12-28 06:01～14:56 UTC）
  - Latest 恶意软件/威胁报告：`("malware analysis" OR "threat report" OR "threat actor") -is:retweet`（15 页 327 条，2026-12-27 23:10～2026-12-28 22:53 UTC）
  - Relevancy 补搜 5 组（CVE-2026/PoC/advisory/0day/actively exploited；malware analysis/threat report/threat actor/ransomware/data breach；github.com + C2/red team/nuclei/security tool/malware；in the wild/KEV/zero-day；security update/advisory/RCE）：共 158 条（2026-12-27 23:02～2026-12-28 22:13 UTC）
  - LWiS 公开 X List：https://x.com/i/lists/1239330068461244424 （2 页 187 条，2026-12-27 19:26～2026-12-28 22:52 UTC）
- **SecureFlow**（本窗口新增 1 条，BugBounty）：
  - all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （HTTP 200，200 条，最新 2026-12-29 06:48 UTC+8）
  - community：https://secureflow.scope-sentry.top/api/rss/category?category=community （HTTP 200，7 源中 6 活跃源均 200）
  - blog：https://secureflow.scope-sentry.top/api/rss/category?category=blog （HTTP 200，12 源中 11 活跃源均 200）
- **pwn.watch**：https://pwn.watch/feed.xml （HTTP 200，50 条，2026-12-28 07:15～22:15 UTC，本窗口新增 47 条）
- **ExploitGrid**：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （HTTP 200，列表最新 2026-12-27 19:41 UTC，本窗口内新增 0 条）；https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （HTTP 200，10 条）
- **CISA KEV**：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （HTTP 200，版本 2026.12.28，1,870 条，本窗口新增 3 条）
- **nday.land**：https://www.nday.land/?since=48h 与 https://www.nday.land/discussed （HTTP 200，55 行，本窗口新增阶段变化 48 条，窗口外置顶 7 条；/vuln/ 详情页 403）
- **XFeed 开源**：https://xfeed.ai/data.json （对应页面 https://xfeed.ai/?kind=opensource ）— 直连 403，换 UA + Referer 后直连与经出站代理仍为 **Cloudflare 403**，本窗口计 0 条
- **资源雷达**：https://fuzhang.net/Radar/rss.xml （box 直连 TLS 断开，经出站代理 HTTP 200，短滚动快照 50 条，2026-12-28 14:36～22:35 UTC，高信号 0 条）
- **Latent Space AI News**：https://latent.space/feeds/news.xml （对应页面 https://latent.space/news/ ）— HTTP 200，20 条，最新 2026-12-24 08:09 UTC，本窗口新增 0 条
- **APP喵**：https://www.appmiu.com/feed （首页 https://www.appmiu.com/ ）— HTTP 200，12 条，2026-12-03～2026-12-14，本窗口新增 0 条、高信号 0 条
- **O站 OpenOrigin**：https://openorigin.link/feed.xml 与板块源 `?section={1,2,3,5,6,9,10,11,12}`（首页 https://openorigin.link/ ）— 10 请求及 sitemap 均 HTTP 200，合并 311 条（最新 id 2900，按 sitemap 核对连续覆盖下限 id 2839），48h 新帖 41 条，高信号 0 条
- **蓝点网**：https://www.landian.news/feed （经出站代理 `http://127.0.0.1:8791` 返回 HTTP 200，20 条，2026-12-25 01:00～2026-12-28 03:30 UTC，本窗口新条目 6 条、高信号 2 条）
- **量子位 QbitAI**：https://www.qbitai.com/feed?v=417158869 （首页 https://www.qbitai.com/ ）— HTTP 200，10 条，2026-12-27 11:16～2026-12-28 11:49 UTC，已核对与首页最新文章一致，高信号 3 条
- **AI/TLDR**：https://ai-tldr.dev/feed.xml （HTTP 200，50 条，本窗口新增 9 条，其中 security 类 2 条）
- **Agent Use Cases**：https://agentusecases.ai/feed.xml （HTTP 200，60 条，最新 2026-12-07 09:00 UTC，本窗口新增 0 条）
- **阮一峰周刊**：仅周末版；周六 2026-12-26 期已收录第 425 期，本日不收录。
