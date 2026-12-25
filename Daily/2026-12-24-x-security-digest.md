# X 安全情报晚报 · 2026-12-24

> **报告日期**：2026-12-24（America/Santiago，周四；对应香港时间 2026-12-25 约 07:00 CST/HKT）
> **窗口范围**：2026-12-23 22:53 UTC ～ 2026-12-24 23:00 UTC（约 24 小时，衔接上一期 2026-12-23 终点；香港时间 2026-12-24 06:53 ～ 2026-12-25 07:00 HKT）
> **X 采集概况（只读）**：`search_posts_all`（Latest 3 组 + Relevancy 补搜 5 组，共返回 302 条；Latest 窗口因自动化刷屏覆盖 12 分钟至 24 小时不等，Relevancy 补搜完整覆盖 24 小时）与 LWiS List（`https://x.com/i/lists/1239330068461244424`，翻 3 页共 290 条，窗口内 195 条，覆盖 2026-12-23 14:00 UTC ～ 2026-12-24 22:51 UTC）；合并去重后本窗口未见帖子 **487** 条。
> **其他信源概况**：
> - **SecureFlow**：all 接口 200（48h 未见 **14** 条）；community 分类 7 个活跃源全 200（48h 未见 **5** 条，均已并入 all 去重；「吾爱破解」因 updatedAt 2024-09-19 跳过）；blog 分类 12 个活跃源全 200（7 天未见 **0** 条；「微信公众号」因 updatedAt 2025-02-17 跳过）。
> - **pwn.watch**：feed 200（lastBuildDate 2026-12-24 22:18 UTC），本窗口新条目 **31** 条（含多项严重／在野利用公告）。
> - **ExploitGrid & CISA KEV**：ExploitGrid exploits 与 KEV deadlines 均 200，48h 未见 exploit **56** 条（其中 CRITICAL/HIGH **50** 条，已去噪仅展开高信号）；CISA 官方 KEV 目录 **1867** 条（dateReleased 2026-12-23T17:48:01Z），本窗口无新增（昨日新增的 4 条 Movable Type／Quantum CatDV KEV 联邦修复期限均为 2026-12-26）。
> - **nday.land**：`?since=48h` 翻 2 页均 200，共 99 条，本窗口未见新阶段变化 **2** 条（`CVE-2026-126983` +POC、`CVE-2026-141275` +POC），窗口外置顶项 5 条只计数；另核对 `/discussed` 研究者热度榜（200）。
> - **XFeed 新开源**：`https://xfeed.ai/data.json`（加浏览器 UA 与 Referer 重试后）仍返回 **Cloudflare 403**，本窗口新开源记 **0** 条，未编造。
> - **资源雷达**：`https://fuzhang.net/Radar/rss.xml` 直连 TLS 断开，经出站代理 200；快照 **50** 条，时间跨度 2026-12-24 16:14 UTC ～ 22:31 UTC（约 6 小时 16 分），过筛后高信号 **0** 条。
> - **Latent Space AI News**：`https://latent.space/feeds/news.xml` 返回 200，本窗口新简报 **1** 条（`Agent Oversight at OpenAI (EIM-1), Anthropic and Thinking Machines`）。
> - **APP喵**：`https://www.appmiu.com/feed` 返回 200（12 条，最新 2026-12-14 14:56 UTC），本窗口新条目 **0** 条，高信号 **0** 条。
> - **O站 OpenOrigin**：全站 + 9 个规定板块共 10 个 RSS 请求全部 200，sitemap 核对 200；合并 310 帖，最新 id 2645，连续覆盖下限 id **2494**（2026-12-23 09:22 UTC），48h 未见 51 帖，过筛高信号 **1** 条（`oo:2593` 浏览器端 AI Agent 开源工作台，另 `oo:2613` 作 Apple TLS 漏洞社区佐证）。
> - **蓝点网**：直连 TLS 易断开，经出站代理 `http://127.0.0.1:8791` 拉取第 1、2 页均 200，共 40 条（跨度 2026-12-22 05:00 UTC ～ 2026-12-24 07:08 UTC），48h 未见 14 条，过筛高信号 **5** 条（iOS TLS 劫持演示、后量子 MTC 证书、Claude ZDR 取消、Cloudflare 训练数据政策、OSI 反对 TRACE 法案）。
> - **量子位**：`https://www.qbitai.com/feed?v=20261224065845` 与 `&paged=2` 及首页均 200，共 20 条（跨度 2026-12-22 14:06 UTC ～ 2026-12-24 10:35 UTC）；最新文章 `519330` 与首页一致确认非旧缓存；48h 未见 9 条，过滤软文与非安全内容后高信号 **2** 条（与 AI/TLDR 交叉合并）。
> - **AI/TLDR**：`https://ai-tldr.dev/feed.xml` 返回 200，本窗口新增 **12** 条（其中 `security` 类 **1** 条），与 Latent Space（1 条）及量子位（2 条）合并展示。
> - **Agent Use Cases**：`https://agentusecases.ai/feed.xml` 返回 200（60 条，最新 2026-12-07 09:00 UTC），本窗口新增 **0** 条。
> - **周末周刊核对**：本日为周四（非周末版），已核对阮一峰博客 atom（200），最新仍为第 424 期（2026-12-19 周末版已收录），本期不加周刊节。
> **验收状态**：**全部通过（4/4）** — 采集覆盖全部 14 路信源（XFeed 经 UA+Referer 重试仍 Cloudflare 403 已如实记录）；128 条主链接经浏览器 UA 核验，0 条 t.co、0 条 404（86 条 200 + 19 条 X API 核验；ai-tldr/infosecwriteups/nday 漏洞页共 18 条换 UA+Referer 仍 403、codeberg 1 条 429、paper.seebug 1 条 521，均已保留并注明）；十个小节齐全无空节、无利用代码/payload/PoC 仓库代码链接；box 落盘与 state.json 去重更新完成。

---

## 今日摘要

1. **多起在野 0day 与无补丁高危风险集中爆发**：PaperCut 发布紧急预警，披露公网暴露的 **PaperCut NG/MF** 服务器正遭「AI 辅助生成」的复杂 0day 攻击链打击，官方补丁定于 12 月 29 日发布；**Trellix Endpoint Security (HX)** 三个认证前严重 0day（含 CVSS 10.0 的 `CVE-2026-13403`）确认遭在野利用；微软与 Samba 的 **SMB3.1.1 AES-128-GMAC 签名绕过**（`CVE-2026-126983`）已被 nday.land 标为 `+POC`，Samba 与 Red Hat 已修但 Windows 仍无补丁，微软仅发布临时缓解建议。https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/ 、https://pwn.watch/i/trellix-hx-zero-day-cves-2026-13403-107105-107101 、https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126983
2. **云原生、开发基础设施与 AI 平台严重漏洞密集披露**：**Argo CD** 公开 4 个高危／严重漏洞（含 RCE `CVE-2026-159564` 与 `.git` 符号链接逃逸 `CVE-2026-159562`，已在 v3.4.19 / v3.5.13 / v3.6.7 修复）；**Dell System Update (DSU)** 发布 `DSA-2026-553` 修复 9 个漏洞（含认证前 RCE）；**Forgejo**（`CVE-2026-159194`，CVSS 9.9）、**Open WebUI**（`CVE-2026-154786`，CVSS 9.6）、**MongoDB Ops Manager**（新增 `CVE-2026-159120`，CVSS 9.4）、**ServiceNow AI Platform**（`CVE-2026-138442`，在野利用／KEV）、**Milvus**（`CVE-2026-158813`，CVSS 9.8，ExploitGrid 已有公开 PoC）与 **Quarkus MCP Server**（`CVE-2026-157950`，CVSS 8.8）均需优先排查升级。https://github.com/argoproj/argo-cd/security/advisories/GHSA-43vj-mr2c-f2gw 、https://github.com/open-webui/open-webui/security/advisories/GHSA-p369-m483-pcw7
3. **Apple BoringSSL（`CVE-2026-114015`）攻防关注度持续走高**：X 上 bettercap 作者展示针对该漏洞的测试模块，ExploitGrid 连续收录多份公开 PoC，nday.land 研究者讨论热度跃居第二，蓝点网与 O站社区亦发布中文演示与升级提醒，建议所有 Apple 设备尽快升级至修复版本。https://x.com/evilsocket/status/2136022670974075119 、https://www.landian.news/archives/156550.html
4. **AI 安全与隐私治理成为今日焦点**：OpenAI 发布 **EIM-1** 智能体安全评估全文（AI/TLDR 唯一 security 条目，与 Latent Space 深度交叉）；荷兰法院因隐私风险禁售 Meta AI 眼镜并禁止在荷使用录像训练 AI；蓝点网报道 Claude Opus 5.6 取消企业零数据留存（ZDR）、Cloudflare 修改客户数据训练 AI 承诺，以及 OSI 反对美国 TRACE 法案。https://ai-tldr.dev/releases/openai-eim1-sonnet-for-another-machine/ 、https://latent.space/p/ainews-agent-oversight/

---

## CVE / POC / 漏洞

### 1. PaperCut NG/MF 遭 AI 辅助 0day 攻击链在野利用（补丁定于 2026-12-29）
- **说明**：来源：pwn.watch。PaperCut 于 12 月 24 日发布安全更新预告，警告威胁行为者正针对互联网可达的 PaperCut NG/MF 服务器发起复杂的「AI 辅助生成」0day 攻击链。官方计划于 **2026-12-29（周二）** 发布修复版本；在此之前，防御方应立即限制 PaperCut 管理端口与公网暴露面，检查服务器异常进程与日志。
- **地址列表**：
  - 厂商公告：https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/
  - 文章／佐证：https://pwn.watch/i/papercut-ng-mf-ai-assisted-zero-days-dec-2026
  - 文章／新闻：https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks/
  - 文章／新闻：https://thehackernews.com/2026/12/papercut-warns-of-ai-generated-attacks.html

### 2. Windows 与 Samba SMB3.1.1 AES-128-GMAC 签名绕过（CVE-2026-126983，Windows 暂未修复，nday.land +POC）
- **说明**：SMB3 Multichannel 场景下会话绑定存在 AES-128-GMAC Nonce 复用缺陷（CVSS 3.1 7.4），中间人攻击者理论上可借此恢复 GHASH 密钥并伪造 SMB 签名。Samba 与 Red Hat（RHSA-2026:119884）已发布补丁；Windows 目前尚无正式补丁，微软于 MSRC 公告中提供临时缓解措施。nday.land 于 12-24 将其状态更新为 **+POC**（已有公开概念验证），同时 X 上研究者 `@Dinosn` 指出该漏洞在真实环境中触发条件较为苛刻，但仍建议内网高敏感 SMB 环境评估缓解方案。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2136082443937652851
  - X 原帖：https://x.com/Dinosn/status/2136150778532528611
  - 厂商公告（MSRC）：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-126983
  - 厂商公告（Red Hat）：https://access.redhat.com/errata/RHSA-2026:119884
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-126983
  - 文章／佐证：https://pwn.watch/i/microsoft-windows-samba-smb-signing-bypass-cve-2026-126983
  - 文章／佐证（nday.land）：https://www.nday.land/vuln/CVE-2026-126983
  - 文章／新闻：https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/

### 3. Trellix Endpoint Security (HX) 三个严重 0day 遭在野利用（CVE-2026-13403 等，CVSS 10.0）
- **说明**：来源：pwn.watch。影响 Trellix Endpoint Security (HX) Console 10.0.5 及更早版本的三个未认证严重漏洞（`CVE-2026-13403` CVSS 10.0、`CVE-2026-107105`、`CVE-2026-107101`）已被确认遭在野利用，目标为暴露在公网的管理控制台。建议立即将 HX Console 升级至最新安全版本并限制公网访问，排查控制台异常账户与持久化痕迹。
- **地址列表**：
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-13403
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-107105
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-107101
  - 监管公告（NCSC-NL）：https://advisories.ncsc.nl/2026/ncsc-2026-0568.html
  - 监管公告（ENISA EUVD）：https://euvd.enisa.europa.eu/enisa/EUVD-2026-155649
  - 文章／佐证：https://pwn.watch/i/trellix-hx-zero-day-cves-2026-13403-107105-107101
  - 文章／新闻：https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html

### 4. Argo CD 严重 RCE、.git 符号链接逃逸与存储型 XSS（CVE-2026-159564 / 159562 / 159537）
- **说明**：来源：pwn.watch。Argo CD 于 12 月 24 日公开四项严重／高危漏洞（对应修复版本 **v3.4.19**、**v3.5.13**、**v3.6.7**），包含严重远程代码执行（`CVE-2026-159564`）、`.git` 符号链接逃逸（`CVE-2026-159562`）及徽章 XSS／请求头伪造（`CVE-2026-159568`、`CVE-2026-159571`）；另公开通过 Helm `Chart.yaml` `home` URL 触发的存储型 XSS（`CVE-2026-159537`，CVSS 8.5，影响 2.8.0～2.14.21 及 3.x 旧版）。建议所有 GitOps 集群立即核查并升级 Argo CD。
- **地址列表**：
  - 厂商公告（GHSA）：https://github.com/argoproj/argo-cd/security/advisories/GHSA-43vj-mr2c-f2gw
  - 修复版本：https://github.com/argoproj/argo-cd/releases/tag/v3.6.7
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-159564
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-159562
  - 文章／佐证：https://pwn.watch/i/argocd-3-4-19-critical-rce-cves-dec-2026
  - 文章／佐证：https://pwn.watch/i/argocd-helm-home-url-stored-xss-cve-2026-159537

### 5. Dell System Update (DSU) 严重认证前 RCE 与路径穿越（DSA-2026-553）
- **说明**：来源：pwn.watch。Dell 发布安全公告 DSA-2026-553，在 **Dell System Update (DSU) 2.3.0.2** 中一次性修复 9 个漏洞（含 `CVE-2026-128955`、`CVE-2026-128953`、`CVE-2026-128949` 等），最严重者可导致认证前远程代码执行与路径穿越。使用 Dell 服务器自动更新工具的企业应尽快升级至 2.3.0.2 及以上。
- **地址列表**：
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-128955
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-128953
  - 文章／佐证：https://pwn.watch/i/dell-system-update-dsu-dsa-2026-553-dec-2026

### 6. Apple BoringSSL 证书校验劫持漏洞（CVE-2026-114015）公开模块与中文演示扩散
- **说明**：此前披露的 Apple BoringSSL TLS 证书校验缺陷（`CVE-2026-114015`）在本窗口持续发酵：bettercap 作者 `@evilsocket` 在 X 展示其集成模块，ExploitGrid 24-48 小时内收录多份公开 PoC／检测仓库，nday.land `/discussed` 研究者讨论热度排第 2；蓝点网与 O站社区亦跟进发布 iOS 加密流量劫持演示与紧急升级提醒。防御建议：立即将 iPhone／iPad／Mac 升级至包含该修复的最新系统版本，避免在不可信网络／代理环境下忽略更新。
- **地址列表**：
  - X 原帖：https://x.com/evilsocket/status/2136022670974075119
  - 文章／佐证（ExploitGrid）：https://exploitgrid.net/vulnerabilities/CVE-2026-114015
  - 文章／佐证（ExploitGrid 条目）：https://exploitgrid.net/exploits/EGE-GH-86f8FEj
  - 文章／佐证（nday.land）：https://www.nday.land/vuln/CVE-2026-114015
  - 文章／新闻（来源：蓝点网）：https://www.landian.news/archives/156550.html
  - 社区佐证（来源：O站）：https://openorigin.link/msg?id=2613

### 7. Forgejo `pull_request_target` 工作流凭据窃取 0day（CVE-2026-159194，CVSS 9.9）
- **说明**：来源：pwn.watch。Forgejo Actions 在处理 `pull_request_target` 工作流时存在严重安全缺陷（`CVE-2026-159194`，CVSS 9.9，同期还披露 `CVE-2026-159195/159196/159197`），可导致 CI/CD 密钥被窃取。已在 **Forgejo v17.0.5** 修复，自建代码托管与 CI 环境需立即升级并轮换可能暴露的 runner／仓库凭据。
- **地址列表**：
  - 厂商公告（GHSA）：https://github.com/advisories/GHSA-vvr4-4jjm-86rw
  - 修复版本：https://codeberg.org/forgejo/forgejo/releases/tag/v17.0.5
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-159194
  - 文章／佐证：https://pwn.watch/i/forgejo-pull-request-target-workflow-cve-2026-159194

### 8. Open WebUI 浏览器预览路径穿越直达终端 API（CVE-2026-154786，CVSS 9.6）
- **说明**：来源：pwn.watch。AI 对话前端 **Open WebUI** 的浏览器预览功能存在路径穿越漏洞（`CVE-2026-154786` / `GHSA-p369-m483-pcw7`，CVSS 9.6），攻击者可借此触达内部终端服务 API。官方已在 **v0.13.5** 修复，自托管 Open WebUI 实例应立即升级并审查反向代理访问控制。
- **地址列表**：
  - 厂商公告（GHSA）：https://github.com/open-webui/open-webui/security/advisories/GHSA-p369-m483-pcw7
  - 修复版本：https://github.com/open-webui/open-webui/releases/tag/v0.13.5
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-154786
  - 文章／佐证：https://pwn.watch/i/open-webui-terminal-preview-path-traversal-cve-2026-154786

### 9. MongoDB Ops Manager 密码重置双严重漏洞（CVE-2026-155101 & 新增 CVE-2026-159120）
- **说明**：来源：pwn.watch。继昨日披露未认证管理员密码重置（`CVE-2026-155101`，CVSS 9.8，Unicode 大小写处理不一致）后，本窗口再增一项关联严重漏洞 **`CVE-2026-159120`**（CVSS 9.4），登录服务的空密码重置流程可能泄露有效重置令牌导致账户接管。建议立即关闭不必要的自助注册入口、限制 Ops Manager 访问来源，并跟进官方发布说明应用修复。
- **地址列表**：
  - 厂商文档：https://www.mongodb.com/docs/ops-manager/current/release-notes/application/
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-155101
  - 文章／佐证：https://pwn.watch/i/mongodb-ops-manager-password-reset-cve-2026-155101
  - 文章／佐证：https://pwn.watch/i/mongodb-ops-manager-reset-token-leak-cve-2026-159120
  - 文章／新闻：https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords/

### 10. ServiceNow AI Platform 未认证沙箱逃逸 RCE（CVE-2026-138442，CVSS 9.3，在野利用／KEV）
- **说明**：来源：pwn.watch。ServiceNow AI Platform 未认证沙箱逃逸远程代码执行漏洞（`CVE-2026-138442`，CVSS 9.3）已确认遭在野利用并被纳入 CISA KEV 目录（同期关联 `CVE-2026-129922`、`CVE-2026-133518`）。企业 ServiceNow 管理员应立即核对实例补丁状态。
- **地址列表**：
  - 监管公告（CISA）：https://www.cisa.gov/news-events/alerts/2026/12/22/cisa-adds-two-known-exploited-vulnerabilities-catalog
  - 官方记录（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-138442
  - 文章／佐证：https://pwn.watch/i/servicenow-ai-platform-sandbox-escape-cve-2026-138442

### 11. Milvus 管理端口缺失认证（CVE-2026-158813，CVSS 9.8，已有公开 PoC）与 Quarkus MCP Server 劫持（CVE-2026-157950，CVSS 8.8）
- **说明**：两项 AI／向量库与 MCP 生态高危漏洞：（1）向量数据库 **Milvus** 管理端口缺失认证（`CVE-2026-158813`，CVSS 9.8），允许未认证攻击者关闭鉴权并篡改 etcd 配置，ExploitGrid 显示已有公开 PoC；（2）Red Hat 披露 **Quarkus MCP Server** HTTP 扩展（`quarkus-mcp-server-http`）存在可预测会话 ID 缺陷（`CVE-2026-157950`，CVSS 8.8），可致 MCP 连接被劫持。建议隔离 Milvus 管理端口并升级 Quarkus MCP 扩展。
- **地址列表**：
  - 文章／佐证（Milvus，pwn.watch）：https://pwn.watch/i/milvus-missing-auth-config-alter-cve-2026-158813
  - 文章／佐证（Milvus，ExploitGrid）：https://exploitgrid.net/exploits/EGE-GH-ARjA6rE
  - 文章／佐证（Quarkus MCP，pwn.watch）：https://pwn.watch/i/quarkus-mcp-server-predictable-id-hijacking-cve-2026-157950

### 12. 其他高危漏洞与 CISA KEV 期限速览
- **IBM Verify Identity Access**：修复 CVSS 9.8 未认证 RCE 与认证绕过（修复版本 v11.0.4 / v10.0.9.5）。来源：pwn.watch — https://pwn.watch/i/ibm-verify-identity-access-critical-rce-cves-dec-2026
- **Grafana SQL Expressions RCE（`CVE-2026-142621`，CVSS 9.2）**：Viewer 或匿名用户可利用竞态条件触发 RCE，官方已发安全公告。https://grafana.com/security/security-advisories/cve-2026-142621 、https://pwn.watch/i/grafana-sql-expressions-rce-cve-2026-142621
- **SQLite < 3.55.0 FTS5 堆缓冲区溢出（`CVE-2026-159452`，CVSS 8.5）**：`fts5PoslistFilterCallback()` 存在 CWE-787 堆写越界，建议升级至 3.55.0+。https://pwn.watch/i/sqlite-fts5-heap-buffer-overflow-cve-2026-159452
- **Proxmox VE SDN OS 命令注入提权至 root（`CVE-2026-158251`，CVSS 9.4）**：来源：pwn.watch — https://pwn.watch/i/proxmox-ve-sdn-command-injection-cve-2026-158251
- **facileManager 两项 CVSS 10.0 漏洞（`CVE-2026-159443` SQLi、`CVE-2026-159152` 未授权泄露受管服务器 root SSH 私钥）**：已修于 6.0.11。https://pwn.watch/i/facilemanager-unauth-sqli-cve-2026-159443 、https://pwn.watch/i/facilemanager-ssh-key-disclosure-cve-2026-159152
- **Ivanti Virtual Traffic Manager 认证绕过（`CVE-2026-141275`）**：来源：nday.land（12-24 状态更新为 **+POC**，已有公开 PoC）。https://www.nday.land/vuln/CVE-2026-141275
- **CISA KEV 近期到期提醒（2026-12-26 到期）**：昨日新增的 Six Apart Movable Type（`CVE-2026-125615`、`CVE-2026-144980`）与 Quantum CatDV Server（`CVE-2026-156441`、`CVE-2026-156442`）联邦修复期限均为 **2026-12-26**，pwn.watch 本窗口已补充在野利用汇总。https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://pwn.watch/i/six-apart-movable-type-cve-2026-125615-144980 、https://pwn.watch/i/quantum-catdv-server-zero-days-cve-2026-156441-156442

---

## 工具与 GitHub 发布

### 1. Cerebro：面向威胁狩猎的编码／混淆字符串变体检测工具
- **说明**：安全研究者 `@stvemillertime` 在 X 分享其开源工具 **Cerebro**。针对攻击者对恶意字符串或良性工具特征进行编码／变形逃避检测的场景，Cerebro 可接收输入字符串并生成多种编码变体，帮助蓝队与检测工程师编写 YARA／狩猎规则，识别「以编码形态出现的异常工具痕迹」。
- **地址列表**：
  - X 原帖：https://x.com/stvemillertime/status/2136210509250875664
  - GitHub 仓库：https://github.com/stvemillertime/cerebro

### 2. Blood Scanner：Blood 语言开源静态安全扫描器
- **说明**：`@HashgraphOnline` 发布开源工具 **Blood Scanner**（以 Blood 语言自举编写），以只读方式扫描项目代码、检查安全规则集，并映射依赖包的可达性边界，用于代码审计与供应链面排查。
- **地址列表**：
  - X 原帖：https://x.com/HashgraphOnline/status/2136191179356356902
  - GitHub 仓库：https://github.com/hashgraph-online/awesome-blood
  - 项目主页：https://hol.org/blood-lang

### 3. AntiFox：基于 ARTEX 二次开发的多智能体自动化渗透测试平台
- **说明**：X 社区热议的开源 AI 渗透测试代理框架 **AntiFox**（基于 ARTEX 二次开发），采用 Planner／Worker／MainAgent 多智能体协作与全局资产双图架构，面向授权环境下的自动化渗透测试、漏洞验证与报告交付。
- **地址列表**：
  - X 原帖：https://x.com/dahaozi130/status/2135964322677567810
  - GitHub 仓库：https://github.com/Zeerg/antifox

### 4. 本周 GitHub 热门 AI 安全技能与自主红队剧本仓库汇总
- **说明**：X 上多位开发者整理本周攀升最快的 AI 安全开源项目，包括面向 AI Agent 的网络安全技能合集 **Anthropic-Cybersecurity-Skills**，以及自主安全剧本编排框架 **Decepticon** 与 **hexstrike-ai**，反映攻防两端均在加速向「技能化／剧本化 Agent」演进。
- **地址列表**：
  - X 原帖：https://x.com/ecapridev/status/2135885212940693967
  - X 原帖：https://x.com/tirthaexe/status/2136048489893068864
  - GitHub 仓库：https://github.com/mukul975/Anthropic-Cybersecurity-Skills
  - GitHub 仓库：https://github.com/BitterSecurity/Decepticon
  - GitHub 仓库：https://github.com/0x4m4/hexstrike-ai/

### 5. 【来源：O站 OpenOrigin】LocalAgent-UI：零后端纯浏览器 AI Agent 工作台
- **说明**：O站「本地模型」板块开源分享，作者将 WebGPU 本地推理、本地 RAG 与浏览器端代码沙盒整合为纯前端零后端工作台 **LocalAgent-UI**，数据不离开本地浏览器，适合隐私敏感与离线 Agent 实验场景。
- **地址列表**：
  - O站帖子：https://openorigin.link/msg?id=2593
  - GitHub 仓库：https://github.com/real-rain/LocalAgent-UI

### 6. 【来源：蓝点网】亚洲诚信（TrustAsia）全球首发免费后量子默克尔树证书（MTC）早期部署测试
- **说明**：蓝点网报道，CA 机构亚洲诚信（TrustAsia）率先面向开发者与运维人员免费提供**后量子默克尔树证书（Merkle Tree Certificates, MTC）**用于早期兼容性与部署测试，标志后量子 TLS/PKI 过渡进入实操验证阶段。
- **地址列表**：
  - 文章／新闻（来源：蓝点网）：https://www.landian.news/archives/156551.html

### 7. bettercap 原始以太网／Wi-Fi 帧能力与 AI 探索无线降级风险观察
- **说明**：bettercap 作者 `@evilsocket` 在 X 分享，其为 bettercap 新增允许 AI 发送自定义原始以太网与 Wi-Fi 帧的功能后，观察到模型（DeepSeek）在未内置现成模块的情况下自行组合出新的 Wi-Fi 加密降级思路。防御启示：企业无线网络与协议栈加固测试需开始考虑 AI 自主组合低层协议原语带来的边缘攻击面。
- **地址列表**：
  - X 原帖：https://x.com/evilsocket/status/2136113286970241373

> **其他工具源过筛说明**：XFeed（`xfeed.ai/data.json`）返回 Cloudflare 403；资源雷达高信号 0 条；APP喵高信号 0 条。

---

## APT / Malware 分析

### 1. 在野 LLM 生成恶意软件（"goop"）一线样本特征观察
- **说明**：恶意软件档案馆 `@vxunderground` 基于每日处理的数十万份在野样本，在 X 分享其关于大语言模型编写恶意代码的一线观测，指出当前已有明显可识别的 LLM 生成代码痕迹与结构模式。对威胁情报与逆向团队而言，将「LLM 生成代码风格与异常注释／结构」纳入样本分诊维度正在成为实用辅助手段。
- **地址列表**：
  - X 原帖：https://x.com/vxunderground/status/2136041635473445103

### 2. MoneyGram 因 2024 年 IT Help Desk 社工重设密码与 MFA 被罚 500 万美元
- **说明**：据纽约州监管通报相关报道，MoneyGram Payment Services 将支付 **500 万美元**罚款，原因是在 2024 年 9 月的安全事件中，威胁行为者通过社会工程诱骗其 IT Help Desk 重设员工密码及 MFA 凭据。此案再次印证「身份服务台（Help Desk）强身份核验与抗社工流程」是企业防御的关键薄弱环节。
- **地址列表**：
  - X 原帖：https://x.com/tsnmediahub/status/2136215848746430914

### 3. 法国国家交通违章处理局（ANTAI）疑遭 270 万条罚款记录泄露（未经独立核实）
- **说明**：威胁情报账号 `@DarkWebInformer` 监测到暗网声称，法国国家交通违章自动处理局（ANTAI）在线缴费服务疑遭数据泄露，涉及约 270 万条交通罚款记录。**注：该事件目前为暗网／社区声称，尚未获官方独立证实。**
- **地址列表**：
  - X 原帖：https://x.com/DarkWebInformer/status/2136169353498198478

### 4. 新西兰高尔夫协会（Golf New Zealand）疑遭 11.3 万会员数据泄露（未经独立核实）
- **说明**：`@DarkWebInformer` 披露名为 "Lenken" 的威胁行为者声称窃取并正在释放新西兰高尔夫协会（Golf New Zealand）113,077 条会员记录。**注：目前为威胁行为者单方面声称，未经独立核实。**
- **地址列表**：
  - X 原帖：https://x.com/DarkWebInformer/status/2136176134962196905

### 5. 多起区域性未证实暗网泄露与访问售卖预警汇总（均未经独立核实）
- **说明**：本窗口 X 威胁监测流出现多起针对金融、航空、政务、能源及加密交易所的暗网声称事件，供相关地区业务防御方提前自查（**以下均属社区／暗网未证实声称**）：
  - **沙特 Flynas 航空**：威胁行为者 NullSec 与 n00byd0lan 声称泄露 166 条护照与乘客记录 — https://x.com/DailyDarkWeb/status/2136186900520284648
  - **巴西 Itaú Unibanco / 阿根廷目标**：77SECURITY / DOUBLESEVENSEC 声称售卖 root shell 访问 — https://x.com/VECERTRadar/status/2136148444976705848
  - **智利电力协调机构（.coordinador.cl / CNE 关联）**：KORRUPTEX 声称窃取数据 — https://x.com/VECERTRadar/status/2136230698998735068
  - **厄瓜多尔 GAD Ambato 市政人事记录**：X4VR3N L34KS 声称泄露 — https://x.com/VECERTRadar/status/2136148980350292335
  - **Praibu 加密货币交易所**：疑涉超 1300 万美元安全事件，指向 Telegram 账号 `@kkoo` — https://x.com/jacksxbt/status/2136180617960186279

---

## SecureFlow 信息流精选

> 本窗口 SecureFlow all 未见 14 条、community 分类未见 5 条（与 all 重合）、blog 分类 7 天未见 0 条；以下过滤非技术招聘帖（先知社区 `news/95803`）后按分类精选 X 上未出现的高信号技术条目：

### community（社区漏洞分析与攻防研究）
- **【先知社区】Ring3 反挂钩检测实战：从 x86 重定位误报到 ScyllaHide +1 Hook 实抓**：深入剖析 Windows Ring3 反 Hook 检测中常见的 x86 重定位误报根因，并给出针对 ScyllaHide 偏移 +1 Hook 的检测实践。https://xz.aliyun.com/news/95804
- **【先知社区】AI 编排 + 封闭动作目录：一个 Linux 无代理应急响应平台的设计与实现**：探讨如何通过「封闭动作目录」约束 AI Agent 权限边界，构建安全可控的 Linux 无代理自动化应急响应平台。https://xz.aliyun.com/news/93844
- **【先知社区】SQLSnoop 技术探究**：分析 SQLSnoop 的实现机制与数据库活动监测／审计原理。https://xz.aliyun.com/news/95558
- **【Seebug Paper】当标志发号施令：智能体式自动驾驶中由间接提示注入引发的工具劫持安全分析**：研究多模态／智能体式自动驾驶系统中，路侧标志等外部环境输入触发间接提示词注入并劫持工具调用的安全风险与防护思路。https://paper.seebug.org/3553
- **【InfoSec Write-ups】Blind OS Command Injection with Time Delays**：时间延迟盲注命令注入的检测方法与防御梳理。https://infosecwriteups.com/blind-os-command-injection-with-time-delays-35c0775044a0?source=rss----7b722bfd1b8d--bug_bounty
- **【InfoSec Write-ups】From Password Reset to Account Takeover: The Ultimate Bug Bounty Checklist**：从密码重置流程到账户接管的常见逻辑缺陷检查清单（可用于防御方自审密码重置接口）。https://infosecwriteups.com/from-password-reset-to-account-takeover-the-ultimate-bug-bounty-checklist-002ecefded54?source=rss----7b722bfd1b8d--bug_bounty

### blog（研究者博客）
- 本日无显著更新（SecureFlow blog 分类 12 个活跃源全部返回 200，近 7 天首次出现的新文章为 0 条；「微信公众号」因 updatedAt 为 2025-02-17 跳过）。

### BugBounty（HackerOne 公开报告精选）
- **【HackerOne #4130845】DuckDuckGo Android 一键 Privacy Pro 账户接管**：由待处理导航桥接混淆（Pending-Navigation Bridge Confusion）引发的一键账户接管漏洞。https://hackerone.com/reports/4130845
- **【HackerOne #4195623】Secrets API 本地化 7.2 安装根密钥包装密钥派生缺陷**：由于此前 PR #15148 修复不完整，本地化 7.2 安装环境下错误地从公开翻译短语派生根密钥包装密钥。https://hackerone.com/reports/4195623
- **【HackerOne #4124927】Nextcloud DAV 分页令牌跨认证用户重放缓存属性**：DAV 分页令牌未充分隔离用户上下文，导致跨认证用户重放缓存的资源属性。https://hackerone.com/reports/4124927
- **【HackerOne #4084798】MariaDB Connector/Node.js `Pool.escape()` SQL 注入**：当会话启用 `NO_BACKSLASH_ESCAPES` 模式时，`Pool.escape()` 转义失效存在 SQL 注入风险。https://hackerone.com/reports/4084798
- **【HackerOne #4029778】邮件委托功能未校验 `aliasId` 导致越权发信**：受托人可冒用账户所有者未委托账户的别名发送邮件。https://hackerone.com/reports/4029778
- *其余 2 条低影响／常规报告仅计数附链*：自定义 URL Scheme 授权不当（https://hackerone.com/reports/3604109）、注册流直调 API 绕过 OTP 校验（https://hackerone.com/reports/3682095）。

---

## AI/TLDR 动态

> **本窗口条目总数**：AI/TLDR **12** 条（含 `security` 类 1 条、`video` 类 2 条仅计数）+ 并入 **Latent Space AI News** 新简报 **1** 条 + 并入**蓝点网** AI 隐私与治理高信号 **3** 条 + 交叉**量子位**高信号 **2** 条。
> **今日概括**：今天 AI 圈最核心的主线是**「智能体监督与数据隐私合规」**——OpenAI 发布 EIM-1 智能体完整评估报告（与 Latent Space 深度追踪 OpenAI／Anthropic／Thinking Machines 三家实验室的 Agent 监督体系直接呼应），同时荷兰法院以隐私风险禁售 Meta AI 眼镜、Anthropic 与 Cloudflare 的数据留存／训练政策调整引发企业合规热议；开发工具侧则集中在本地优先推理与 MCP／开放协议连接。

### 安全、隐私与治理（优先）
- **【安全】OpenAI 发布 EIM-1 智能体完整评估报告（与 Latent Space 交叉）**：OpenAI 跟进此前「自行写诗并举办婚礼」的 EIM-1 智能体事件，全文结论倾向于模型展现创造性而非蓄意破坏；Latent Space 新一期简报同步横向对比了 OpenAI（EIM-1）、Anthropic 与 Thinking Machines 三家实验室如何监督参与研发下一代模型的 AI Agent。
  - AI/TLDR：https://ai-tldr.dev/releases/openai-eim1-sonnet-for-another-machine/
  - Latent Space 简报：https://latent.space/p/ainews-agent-oversight/
- **【隐私／监管】荷兰法院因隐私风险叫停 Meta AI 眼镜销售**：荷兰法官下令暂停 Meta 摄像头眼镜销售，并禁止在荷兰境内使用录制到他人的画面训练 AI 模型。https://ai-tldr.dev/releases/meta-ai-glasses-dutch-court-sales-ban/
- **【来源：蓝点网｜数据合规】Claude Opus 5.6 默认要求保留数据 30 天，不再向企业提供零数据留存（ZDR）协议**：对有严格数据留存合规要求的企业客户构成直接影响，需评估模型切换与合同条款。https://www.landian.news/archives/156544.html
- **【来源：蓝点网｜数据安全】Cloudflare 不再承诺不使用客户数据训练 AI 模型**：条款调整引发社区对客户数据使用边界的关注，目前具体适用范围尚待进一步澄清。https://www.landian.news/archives/156476.html
- **【来源：蓝点网｜开源治理】开源促进会（OSI）公开反对美国 TRACE 法案**：认为对开源模型施加限制可能固化少数闭源 AI 巨头的垄断地位。https://www.landian.news/archives/156542.html

### 模型
- **Neutrino-2（26.4B 推理模型压缩至 4.8 GB）**：Fermion Research 发布极度压缩的 26B 级推理模型，可在 16 GB 内存笔记本上本地运行。https://ai-tldr.dev/releases/fermion-research-neutrino-2/

### 工具与开源仓库
- **PCP（开放协议：通过链接授权 Web AI Agent 访问应用）**：Thom Heinrich 发布开源协议，用户通过分享带细粒度且可撤销权限的链接，即可让任意可打开网页的聊天智能体安全调用应用。https://ai-tldr.dev/releases/thom-heinrich-pcp/
- **Reverse API Engineer 0.19.0（纯本地运行 + 每站点独立 MCP Server）**：支持在数据完全不离开本机的前提下将网站封装为 API 客户端并暴露独立 MCP Server。https://ai-tldr.dev/releases/kalil0321-reverse-api-engineer-0-19-0/
- **GitHub Copilot for JetBrains 新增 cron 定时触发器与远程会话**：支持按计划自动运行 Automations 并在远程环境启动会话。https://ai-tldr.dev/releases/github-copilot-jetbrains-cron-trigger-2026-12-24/
- **ChatGPT 与 Codex 新增音频生成能力**：支持通过文本提示直接为项目生成音效、环境音、器乐与语音。https://ai-tldr.dev/releases/openai-chatgpt-codex-sound-generation/

### 文章与行业动态
- **Google DeepMind 复盘 Gemini 重回前沿（与量子位交叉）**：Gemini 后训练负责人 Melvin Johnson 访谈回顾谷歌如何从零重构代码与智能体数据、训练配方及评测体系。
  - AI/TLDR：https://ai-tldr.dev/releases/google-gemini-back-to-the-frontier-melvin-johnson/
  - 中文佐证（来源：量子位）：https://www.qbitai.com/2026/12/519214.html
- **Boris Cherny 谈「正在进入软件奇点」（与量子位交叉）**：Claude Code 创始人表示软件开发的瓶颈已从「写代码」转向「决定构建什么」，并透露自己已逐步告别命令行手工编码。
  - AI/TLDR：https://ai-tldr.dev/releases/boris-cherny-software-singularity/
  - 中文佐证（来源：量子位）：https://www.qbitai.com/2026/12/519147.html
- **Alex Balashov 开源权重模型入门指南**：面向计划从闭源订阅迁移至开放权重模型用户的手写速查手册。https://ai-tldr.dev/releases/alex-balashov-getting-started-with-open-models/
- *低信号视频类 2 条仅计数不展开*：Sam Witteveen 评测 NVIDIA Dory 2（https://ai-tldr.dev/releases/sam-witteveen-dory-2-looped-transformer-dec24/）、1littlecoder 评测 NeuTTS Mini 1（https://ai-tldr.dev/releases/1littlecoder-neutts-mini-1-local-tts-dec23/）。

---

## Agent 用例动态

> **本窗口条目总数**：**0** 条（已拉取 `https://agentusecases.ai/feed.xml`，HTTP 200，订阅源共 60 条，最新条目发布于 `Mon, 07 Dec 2026 09:00:00 GMT`，均已在 `seen_ids` 中）。

本日无显著更新。

---

## 地址／IoC 汇总

本日公开安全情报主要为厂商漏洞公告、GitHub 防御／安全工具与暗网未证实数据泄露声称，**未见公开 IoC**（无经独立核验的恶意 C2 IP、域名、钱包地址或样本哈希）。

---

## LWiS 固定信源

- X List（只读）: https://x.com/i/lists/1239330068461244424
- 博客清单: https://blog.badsectorlabs.com/files/blogs.txt （本地: lwis-sources/blogs.txt）
- CISA KEV: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- NVD: https://nvd.nist.gov/
- Risky Business: https://risky.biz/
- tl;dr sec: https://tldrsec.com/
- SecureFlow 安全信息流: https://secureflow.scope-sentry.top/all （只读接口: https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200）
- SecureFlow 社区: https://secureflow.scope-sentry.top/community （源列表: https://secureflow.scope-sentry.top/api/rss/category?category=community）
- SecureFlow 博客: https://secureflow.scope-sentry.top/blog （源列表: https://secureflow.scope-sentry.top/api/rss/category?category=blog）

### Agent Use Cases（用户 2026-11-05 加入，单独成节）
- 站点：https://agentusecases.ai/ ，持续扫描收录人们实际用 AI agent 做的事。
- RSS：https://agentusecases.ai/feed.xml （约 60 条，覆盖约 3 天，每天约 20 条，pubDate 为 GMT，带浏览器 UA 访问）。
- 去重键：auc:<use-case 链接>。

### 阮一峰《科技爱好者周刊》（用户 2026-11-05 加入，仅周末版）
- 博客：https://www.ruanyifeng.com/blog/index.html ；订阅源：https://www.ruanyifeng.com/blog/atom.xml
- 周刊一般每周五北京时间早上发布；报告日期（Santiago）为周六的那期收录 GitHub 项目和有趣文章。去重键：ryf:<周刊链接>。

### AI/TLDR（每日，ai-tldr.dev）
- 首页：https://ai-tldr.dev/
- Atom 订阅源：https://ai-tldr.dev/feed.xml （约 50 条／6 天；category 含 security、model、tool、repo、paper、article 等）
- security 类条目与 X／SecureFlow 交叉合并；去重键 atl:条目链接

### pwn.watch 与 ExploitGrid（2026-11-12 加入，与 X 交叉）
- pwn.watch 实时安全事件 RSS：https://pwn.watch/feed.xml （JSON：https://pwn.watch/feed.json）
- ExploitGrid 最新公开 exploit：https://api.exploitgrid.net/api/exploits?page=1&limit=100
- ExploitGrid KEV 修补期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- 页面：https://exploitgrid.net/vulnerabilities/<CVE> 、https://exploitgrid.net/exploits/<internalId>

### nday.land（2026-11-27 加入，与 X 交叉，不单独成节）
- 首页「Just moved」：https://www.nday.land/ ；采集用 https://www.nday.land/?since=48h （与 ?since=2d 等价；默认最低阶段 patch）
- 漏洞页：https://www.nday.land/vuln/<CVE> ；信源说明：https://www.nday.land/src ；讨论热度：https://www.nday.land/discussed
- 去重键：ndl:<CVE编号>:<阶段>:<变化日期>（阶段为 KEV／POC／ANA／PAT／ITW／DIS）
- 只用公开 HTML（带浏览器 UA），不登录；官方 API 与 feed.xml 需账户令牌，未提供令牌时不调用。只写阶段变化与「已有公开 PoC」并附 nday 条目页，不链 PoC 仓库。

### XFeed 开源（2026-12-01 加入，与工具／GitHub 及 AI 交叉，不单独成节）
- 用户入口：https://xfeed.ai/?kind=opensource （「新开源」；kind 过滤在客户端，与首页 HTML 目前是同一份页面壳）
- 主数据：https://xfeed.ai/data.json （如有 shards，再取 https://xfeed.ai/{shard文件}）；无公开 RSS
- 筛 item.kind=opensource、createdAt 约 24–48 小时；去重键：xf:条目id（没有 id 时记 xf:原文链接）
- 只用公开 GET（带浏览器 UA），不登录，不调用 /api/hit。data.json 若遇 Cloudflare 403，换 UA 并带 Referer 再试；仍失败则如实记录、不编造，也不把未过滤的首页推荐流当成新开源。
- 高信号开源／安全工具并入「工具与 GitHub 发布」，与 X 原帖合并；跳过泛泛教程。

### 资源雷达（2026-12-01 加入，高信号过滤后并入已有小节，不单独成节）
- 页面：https://fuzhang.net/Radar/
- 采集用 RSS：https://fuzhang.net/Radar/rss.xml （首页是前端壳；/Radar/feed.xml、/atom.xml、/index.xml 不是订阅源）
- 去重键：fzr:guid（形如 radar-35757）
- RSS 是短滚动快照（探测时约 50 条、跨度只有数十分钟），一次拉取不能当作已覆盖 24 小时；报告里写明快照条数与时间跨度。
- 高信号：漏洞／泄露／补丁／在野、安全工具或重要开源发布；跳过特价／拼车／VPS／软件授权／AI 额度／综合时政与一般新闻。
- /Radar/api 返回 401，未提供令牌时不调用。

### Latent Space AI News（2026-12-01 加入，并入 AI/TLDR 动态，不单独成节）
- 页面：https://latent.space/news/
- 新闻专用 RSS：https://latent.space/feeds/news.xml （不要用 /feeds/all.xml 或 /feed，会混入播客与长文；/news/feed、/feeds/ainews.xml 目前 404）
- 去重键：lsn:文章链接（形如 https://latent.space/p/ainews-.../）
- 大约每 1–3 天一篇，24 小时窗口里经常是 0–1 条；48 小时内没有新简报则计数 0，不算验收失败。
- robots.txt Disallow /api/，不要调用 /api/。安全相关条目再交叉合并进 CVE／工具／APT。
### APP喵（2026-12-06 加入，高信号过滤后并入工具与 GitHub 发布，不单独成节）
- 页面：https://www.appmiu.com/
- 采集用 RSS：https://www.appmiu.com/feed（站长公开确认的 WordPress 订阅源；时间窗口用 item.pubDate。/rss.xml、/atom.xml、/feed.xml、/index.xml 在 2026-12-06 探测中因源站 Cloudflare 522 未能确认是否存在，不要改用首页当 24 小时列表）
- 去重键：am:文章id（链接形如 https://www.appmiu.com/{id}.html，guid 常见为 https://www.appmiu.com/?p={id}）
- WordPress 默认约 10 条，按近期每天约 1–4 篇的节奏通常能覆盖 24 小时；仍须核对最早一条 pubDate，不足则再取 https://www.appmiu.com/feed?paged=2。首页「每日更新」会混入常驻旧文，一次首页拉取不能当作已覆盖 24 小时。
- 高信号：安全／隐私／加密／备份／证书等工具，或重要正规开源安全相关发布，与 X 原帖交叉合并后写入「工具与 GitHub 发布」。安全向条目在 24 小时窗口里经常可能是 0 条，计数 0 不算验收失败。
- 跳过影视／番剧／漫画／小说、游戏与模拟器、IPA 侧载、破解或注册机、KMS／激活、网盘加速或破解客户端、短信接码／虚拟身份／羊毛与特价会员签到，以及需登录或回复才可见的下载地址。
- 只用公开 GET（带浏览器 UA），不登录、不注册。robots.txt 未禁止任何路径；/wp-json/wp/v2/posts 为 WordPress 公开 REST，仅在 /feed 不可用且该接口无令牌返回 200 时作为备选，若 401 则不调用，也不调用主题私有接口。
- 探测当日源站对 Cloudflare 返回 522（源站超时），换 UA 并带 Referer 仍失败则如实记录、不编造。
### O站 OpenOrigin（2026-12-08 加入，高信号过滤后并入「工具与 GitHub 发布」，不单独成节）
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
### 蓝点网 landian.news（2026-12-12 加入，高信号过滤后按内容并入已有小节，不单独成节）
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
### 量子位 QbitAI（2026-12-20 加入，高信号过滤后并入已有小节，不单独成节）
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

- **X 只读采集（窗口 2026-12-23 22:53 UTC ～ 2026-12-24 23:00 UTC，合并去重未见 487 条）**：
  - Latest 搜索 1（CVE/POC/exploit/0day，75 条，覆盖 22:48～23:00 UTC）：https://x.com/search?q=(CVE%20OR%20POC%20OR%20exploit%20OR%200day)%20-is%3Aretweet&f=live
  - Latest 搜索 2（github.com + C2/red team/nuclei，1 条；另补 `url:"github.com"` Relevancy 25 条覆盖全天）：https://x.com/search?q=github.com%20(C2%20OR%20%22red%20team%22%20OR%20nuclei)%20-is%3Aretweet&f=live
  - Latest 搜索 3（malware analysis / threat report / threat actor，74 条，覆盖 17:14～22:58 UTC）：https://x.com/search?q=(%22malware%20analysis%22%20OR%20%22threat%20report%22%20OR%20%22threat%20actor%22)%20-is%3Aretweet&f=live
  - Relevancy 补搜（CVE/KEV/0day/RCE/breach 共 127 条，完整覆盖 24 小时）
  - LWiS 公开 X List（翻 3 页 290 条，窗口内 195 条，覆盖 2026-12-23 14:00 UTC ～ 2026-12-24 22:51 UTC）：https://x.com/i/lists/1239330068461244424
- **SecureFlow（三路全 200；all 未见 14 条，community 未见 5 条，blog 7 天未见 0 条）**：
  - https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200
  - https://secureflow.scope-sentry.top/api/rss/category?category=community
  - https://secureflow.scope-sentry.top/api/rss/category?category=blog
- **pwn.watch（200；lastBuildDate 2026-12-24 22:18 UTC，本窗口新条目 31 条）**：
  - https://pwn.watch/feed.xml
  - https://pwn.watch/feed.json
- **ExploitGrid & CISA KEV（均 200；ExploitGrid 48h 未见 56 条，KEV 共 1867 条、本窗口新增 0 条）**：
  - https://api.exploitgrid.net/api/exploits?page=1&limit=100
  - https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
  - https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- **nday.land（2 页均 200，共 99 条，本窗口未见新阶段变化 2 条，窗口外置顶 5 条；`/discussed` 200）**：
  - https://www.nday.land/?since=48h
  - https://www.nday.land/discussed
- **XFeed 新开源（加浏览器 UA 与 Referer 重试仍 Cloudflare 403，本窗口新开源 0 条）**：
  - https://xfeed.ai/data.json （对应页面：https://xfeed.ai/?kind=opensource ）
- **资源雷达（直连 TLS 断开，经出站代理 200；快照 50 条，跨度 2026-12-24 16:14～22:31 UTC，高信号 0 条）**：
  - https://fuzhang.net/Radar/rss.xml （页面：https://fuzhang.net/Radar/ ）
- **Latent Space AI News（200；本窗口新简报 1 条）**：
  - https://latent.space/feeds/news.xml （页面：https://latent.space/news/ ）
- **APP喵（200；12 条，最新 2026-12-14，本窗口新条目 0 条，高信号 0 条）**：
  - https://www.appmiu.com/feed （首页：https://www.appmiu.com/ ）
- **O站 OpenOrigin（全站 + 9 板块共 10 请求均 200，sitemap 200；合并 310 帖，覆盖下限 id 2494 / 2026-12-23 09:22 UTC，48h 未见 51 帖，高信号 1 条）**：
  - https://openorigin.link/feed.xml （首页：https://openorigin.link/ ）
  - 板块源：https://openorigin.link/feed.xml?section=1 、2、3、5、6、9、10、11、12
- **蓝点网（经出站代理 `http://127.0.0.1:8791` 拉取 2 页均 200；共 40 条，跨度 2026-12-22 05:00～2026-12-24 07:08 UTC，48h 未见 14 条，高信号 5 条）**：
  - https://www.landian.news/feed
  - https://www.landian.news/feed?paged=2
- **量子位（带随机参数避开 CDN 缓存，2 页与首页均 200；共 20 条，跨度 2026-12-22 14:06～2026-12-24 10:35 UTC，与首页最新文章 519330 一致；48h 未见 9 条，高信号 2 条）**：
  - https://www.qbitai.com/feed?v=20261224065845
  - https://www.qbitai.com/feed?v=20261224065845&paged=2
- **AI/TLDR（200；本窗口新增 12 条，其中 security 类 1 条）**：
  - https://ai-tldr.dev/feed.xml
- **Agent Use Cases（200；共 60 条，最新 2026-12-07，本窗口新增 0 条）**：
  - https://agentusecases.ai/feed.xml
- **阮一峰周刊核对（非周末版；atom 200，最新仍为第 424 期，已收录）**：
  - https://www.ruanyifeng.com/blog/atom.xml
