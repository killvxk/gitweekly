# X 安全情报晚报 · 2026-12-27

> **报告日期**：2026-12-27（America/Santiago，周日；对应香港时间 2026-12-28 约 07:00 CST/HKT）
> **窗口范围**：2026-12-26 23:01 UTC ～ 2026-12-27 23:01 UTC（约 24 小时，衔接上一期 2026-12-26 终点；香港时间 2026-12-27 07:01 ～ 2026-12-28 07:01 HKT）
> **X 采集概况（只读）**：公开 X 读取工具 `search_posts_all` + 用户 X 插件只读 `get_lists_posts`。Latest 3 组：CVE/POC/exploit/0day 翻 4 页共 100 条，因自动 CVE 机器人刷屏覆盖 2026-12-27 22:44～23:01 UTC（约 17 分钟）；github.com + C2/red team/nuclei 翻 2 页共 3 条（2026-12-27 15:38～19:09 UTC，约 3.5 小时）；「malware analysis」OR「threat report」OR「threat actor」翻 4 页共 97 条（2026-12-27 16:34～22:58 UTC，约 6.4 小时）。Relevancy 补搜 5 组共 125 条（2026-12-26 23:11～2026-12-27 22:44 UTC），完整覆盖约 24 小时。LWiS List（https://x.com/i/lists/1239330068461244424）翻 2 页共 191 条（2026-12-26 07:51～2026-12-27 22:12 UTC），完整覆盖窗口。合并去重后唯一帖 492 条，窗口内且不在 `seen_ids` 的 **402** 条。未发帖、未点赞、未关注、未转推。
> **其他信源概况**：
> - **SecureFlow**：`all`（200 条，最新 2026-12-27 23:26 UTC+8）、`community`（7 源中 6 活跃源均 200，吾爱破解因 2024 年停更跳过）、`blog`（12 源中 11 活跃源均 200，微信公众号因 2025 年停更跳过）全部拉取完成，本窗口新增 **1** 条（BugBounty / HackerOne）。
> - **pwn.watch**：`https://pwn.watch/feed.xml` 返回 200，50 条（2026-12-26 20:18～2026-12-27 19:20 UTC），本窗口新增 **47** 条（含多项 critical/high 漏洞）。
> - **ExploitGrid**：`exploits` 与 `kev/active-deadlines` 经浏览器 UA + Referer 均返回 200；本窗口（48h）新增 exploit **38** 条（仅交叉计数并列 ExploitGrid 条目页，不链 PoC 仓库），KEV 活跃期限 10 条。
> - **CISA KEV**：官方 JSON 返回 200，目录版本 2026.12.23，总计 **1,867** 条，本窗口新增 **0** 条；**2026-12-30** 将有 **4** 条到期。
> - **nday.land**：`https://www.nday.land/?since=48h` 与 `/discussed` 返回 200，共 10 行（均为 12-09～12-24 期间的 Pinned 置顶项），本窗口新增阶段变化 **0** 条。
> - **XFeed 开源**：`https://xfeed.ai/data.json` 直连与经出站代理换浏览器 UA + Referer 均返回 **Cloudflare 403**，如实记录，本窗口计 0 条。
> - **资源雷达**：`https://fuzhang.net/Radar/rss.xml` 返回 200，短滚动快照 50 条（2026-12-27 15:27～22:40 UTC，跨度约 7.2 小时），过筛后防御向高信号 **0** 条。
> - **Latent Space AI News**：`https://latent.space/feeds/news.xml` 返回 200（20 条，最新 2026-12-24 08:09 UTC），本窗口新增 **0** 条（本日无新 AI News 简报）。
> - **APP喵**：`https://www.appmiu.com/feed` 返回 200（12 条，2026-12-03～2026-12-14），本窗口新增 **0** 条、高信号 **0** 条。
> - **O站 OpenOrigin**：全站与 9 个规定板块共 10 个 RSS 请求及 sitemap 均返回 200，合并 314 条（最新 id 2848，连续覆盖下限 id 2842），48h 未见新帖 46 条，过筛后防御向高信号 **1** 条（SolScope v2.3.2 Solana 签前防火墙 MCP）。
> - **蓝点网**：经出站代理 `http://127.0.0.1:8791` 拉取 `https://www.landian.news/feed` 返回 200（20 条，2026-12-24 05:00～2026-12-25 07:30 UTC），本窗口不在 `seen_ids` 的新条目 **0** 条、高信号 **0** 条。
> - **量子位 QbitAI**：带随机参数 `https://www.qbitai.com/feed?v=742090136` 返回 200（10 条，2026-12-26 11:41～2026-12-27 11:16 UTC，已核对最新文章 id 519851 在首页最新列表内，非旧缓存），过筛高信号 **3** 条（并入 AI/TLDR 动态）。
> - **AI/TLDR**：`https://ai-tldr.dev/feed.xml` 返回 200，本窗口新增 **6** 条（其中 `security` 类 **1** 条）。条目页换 UA + Referer 仍为 Cloudflare 403，保留订阅源链接并注明。
> - **Agent Use Cases**：`https://agentusecases.ai/feed.xml` 返回 200（60 条，最新 2026-12-07 09:00 UTC），本窗口新增 **0** 条。
> - **周末周刊（阮一峰）**：周六（2026-12-26）期已完整收录第 425 期，本日（周日）按每日十小节结构出报，不重复加周刊节。
> **验收状态**：**全部通过（4/4）** — 全部规定信源均已按要求采集并如实记录（XFeed 经直连与代理 + UA/Referer 重试仍 Cloudflare 403）；79 条主链接经浏览器 UA 核验，0 条 `t.co`、0 条 404（72 条 200、1 条 202、6 条 `ai-tldr.dev/releases/...` 换 UA + Referer 仍 Cloudflare 403，已保留并注明）；全部十个每日小节齐全无空节、防御向未写入利用代码/payload/PoC 步骤且未链 PoC 仓库；box 落盘与 `state.json` 备份更新已完成。

---

## 今日摘要

1. **核心中间件与身份基础设施集中修复高危漏洞（pwn.watch / X）**：Apache ActiveMQ Classic 发布 6.4.1 与 5.19.13 安全版本，一次性修复 14 个 CVE（含严重级预认证 WebSocket RCE `CVE-2026-149118`）；Keycloak < 26.8.3 曝身份代理完全接管与 MFA 绕过漏洞（`CVE-2026-127227`）；Apache MINA SSHD 2.21.0/3.0.0-M8 修复 5 个认证绕过与预认证 DoS 漏洞；HestiaCP <= 1.10.5 修复两处 root 命令注入（`CVE-2026-160184`/`160185`）；NASA CryptoLib <= 1.5.2 披露 AES-GCM nonce 重用（`CVE-2026-160579`）；Linksys E5600 曝 CVSS 10.0 认证绕过（`CVE-2026-160180`）。
2. **移动端与 AI Agent / MCP 生态安全告警**：针对 iOS 27.0–27.2.1 的 Apple Neural Engine 内核读写原语（Terminus）已出现公开 PoC，建议尽快升级至 iOS 27.3.1；AI 生态方面，ECC（`ecc-universal`）MCP 健康检查 Hook 命令注入（`CVE-2026-160584`，已于 v2.2.2 修复）、Agent Orchestrator `/mux` 终端 WebSocket 越权（`CVE-2026-160196`，已于 v0.14.6 修复），以及研究者披露 `oh-my-pi` AI PR 评审机器人可从未合并 PR 提权至主分支提交的 CI/CD 供应链攻击链。
3. **多家电信、医疗与 AI 机构披露数据泄露与网络事件**：Vodafone UK 确认数据泄露波及部分英国客户银行账户信息；加拿大电信运营商 Rogers 警告宽带与电视客户数据遭未授权访问；Mistral AI 确认第三方曾访问 11 月 3–4 日创建的部分 Vibe 沙箱；Orlando Health 确认涉及 ARTEX AI 框架的网络攻击；亚利桑那大学因网络安全事件临时下线邮件等校内系统。
4. **开源安全工具与 AI 圈动态**：逆向研究者开源 Windows PE 反混淆/反虚拟化研究项目 `ent8`；Yamato Security 发布 Windows 事件日志取证工具 Hayabusa 与 Suzaku 新版本；O站高信号过筛收录开源 Solana 签前防火墙 MCP `SolScope v2.3.2`。AI/TLDR 方面，Google DeepMind 为 Gemini 启用密码分析防护（拦截针对主流加密算法的攻击请求），蚂蚁集团（Ling-3.3-flash）与腾讯（Hunyuan Hy4.1 Flash）相继开源大规模 MoE 模型。

---

## CVE / POC / 漏洞

### 1. Apache ActiveMQ Classic 集中修复 14 个 CVE，含严重级预认证 WebSocket RCE（CVE-2026-149118）（来源：pwn.watch）
- **影响与风险**：Apache ActiveMQ Classic 发布 6.4.1 与 5.19.13 安全更新，修复 14 个安全漏洞，其中包含严重级预认证 WebSocket 远程代码执行漏洞 `CVE-2026-149118`。
- **修复与狩猎建议**：受影响实例应立即升级至 6.4.1 或 5.19.13，限制管理控制台与 WebSocket 传输端口对公网暴露，并审计近期异常连接日志。
- **地址列表**：
  - 厂商公告与发布：https://lists.apache.org/thread.html/18d5jmwo6ghh68pwclvxvdh7hn3ts6mp 、https://github.com/apache/activemq/releases/tag/activemq-6.4.1 、https://github.com/apache/activemq/releases/tag/activemq-5.19.13
  - 情报条目页：https://pwn.watch/i/apache-activemq-classic-6-4-1-5-19-13-security-release-dec-2026

### 2. Keycloak < 26.8.3 身份代理漏洞可致完全账户接管与 MFA 绕过（CVE-2026-127227）（来源：pwn.watch）
- **影响与风险**：Keycloak 26.8.3 之前版本在身份代理（identity brokering）登录后处理流程中存在严重缺陷，可被利用绕过多因素认证（MFA）并接管目标账户。
- **修复与狩猎建议**：立即升级至 Keycloak 26.8.3 及以上版本，重点核查近期外部 IdP 联合登录及异常会话签发记录。
- **地址列表**：
  - 厂商公告与修复提交：https://access.redhat.com/security/cve/CVE-2026-127227 、https://github.com/keycloak/keycloak/commit/af9472e700d3d63fef7aa6cbebf183c7a19e2890
  - 情报条目页：https://pwn.watch/i/keycloak-broker-post-login-takeover-cve-2026-127227

### 3. Apple iOS 27.0–27.2.1 Neural Engine 内核读写原语（Terminus）已有公开 PoC（来源：X）
- **影响与风险**：安全社区于 12 月 26 日起广泛讨论名为 Terminus 的 Apple Neural Engine 内核读写原语公开 PoC，影响 iOS 27.0 至 27.2.1 设备（防御向仅记录「已有公开 PoC」事实，不链 PoC 仓库）。
- **修复与狩猎建议**：终端用户与企业 MDM 管理员应尽快将受影响 iPhone/iPad 设备升级至 iOS 27.3.1 或最新安全版本。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2137066343476380007 、https://x.com/snakeyesV1/status/2137023411046248861

### 4. Apache MINA SSHD 2.21.0 / 3.0.0-M8 修复 5 个认证绕过与预认证 DoS 漏洞（来源：pwn.watch）
- **影响与风险**：Apache MINA SSHD 发布 2.21.0 与 3.0.0-M8，修复包括 `gssapi-with-mic` 认证绕过、SSH 用户冒充及预认证 OOM 拒绝服务在内的 5 个 CVE（含 `CVE-2026-113878` 等）。
- **修复与狩猎建议**：依赖 MINA SSHD 的 Java 服务端与 Git/SFTP 网关应尽快升级至修复版本。
- **地址列表**：
  - 厂商发布：https://github.com/apache/mina-sshd/releases/tag/sshd-2.21.0 、https://github.com/apache/mina-sshd/releases/tag/sshd-3.0.0-M8
  - 情报条目页：https://pwn.watch/i/apache-mina-sshd-2-21-0-auth-bypass-dos-dec-2026

### 5. HestiaCP <= 1.10.5 两处 root 命令注入（CVE-2026-160184、CVE-2026-160185）（来源：pwn.watch）
- **影响与风险**：开源 Linux 主机控制面板 HestiaCP <= 1.10.5 在 `v-delete-user-ssh-key` 与 `v-change-web-domain-ftp-path` 脚本中存在已认证 OS 命令注入，低权限面板用户可提权至 root。
- **修复与狩猎建议**：立即升级至 HestiaCP 1.10.6，并排查控制面板用户操作日志与 `/root/.ssh/authorized_keys` 异常变更。
- **地址列表**：
  - 厂商公告与发布：https://github.com/hestiacp/hestiacp/releases/tag/1.10.6 、https://github.com/hestiacp/hestiacp/security/advisories/GHSA-54r9-vp89-25w2
  - 情报条目页：https://pwn.watch/i/hestiacp-v-delete-user-ssh-key-rce-cve-2026-160184 、https://pwn.watch/i/hestiacp-v-change-web-domain-ftp-path-rce-cve-2026-160185

### 6. NASA CryptoLib <= 1.5.2 AES-GCM Nonce 重用与越界读（CVE-2026-160579、CVE-2026-160578）（来源：pwn.watch）
- **影响与风险**：NASA 开源空间数据链路安全协议库 CryptoLib <= 1.5.2 披露严重级 AES-GCM nonce 重用（`CVE-2026-160579`）与遥控帧越界读（`CVE-2026-160578`）。
- **修复与狩猎建议**：跟踪上游修复提交并安排升级，核查相关协议实现中密钥与 IV/nonce 管理逻辑。
- **地址列表**：
  - 上游议题：https://github.com/nasa/CryptoLib/issues/582 、https://github.com/nasa/CryptoLib/issues/583
  - 情报条目页：https://pwn.watch/i/nasa-cryptolib-nonce-reuse-oob-read-cve-2026-160579

### 7. AI Agent / MCP 生态两项高危漏洞：ECC MCP Hook 命令注入（CVE-2026-160584）与 Agent Orchestrator 终端劫持（CVE-2026-160196）（来源：pwn.watch）
- **影响与风险**：npm 包 `ecc-universal`（`affaan-m/ECC`）1.10.0 至 2.2.2 之前版本在 `mcp-health-check.js` 存在经服务名触发的 OS 命令注入（`CVE-2026-160584`）；OrchestratorInc Agent Orchestrator <= 0.14.5 的 `/mux` 终端 WebSocket 缺少鉴权，可致 PTY 会话劫持（`CVE-2026-160196`）。
- **修复与狩猎建议**：分别升级至 `ECC v2.2.2` 与 `Agent Orchestrator v0.14.6`，严禁将 Agent 控制面与本地终端多路复用接口直接暴露至非信任网络。
- **地址列表**：
  - 官方修复发布：https://github.com/affaan-m/ECC/releases/tag/v2.2.2 、https://github.com/OrchestratorInc/agent-orchestrator/releases/tag/v0.14.6
  - 情报条目页：https://pwn.watch/i/ecc-mcp-health-check-command-injection-cve-2026-160584 、https://pwn.watch/i/agent-orchestrator-terminal-mux-auth-bypass-cve-2026-160196

### 8. Linksys E5600 严重认证绕过（CVE-2026-160180，CVSS 10.0）与 Easypanel 越权（CVE-2026-160307/160308，已有公开 exploit）（来源：X / pwn.watch）
- **影响与风险**：Linksys E5600 路由器 `mod_session` 曝 CVSS 10.0 认证绕过（`CVE-2026-160180`）；容器面板 Easypanel 的 `/ws/containerShell` 与 tRPC `projects.getDockerContainers` 缺少鉴权（`CVE-2026-160307`/`160308`），且已有公开 exploit（不链 PoC 仓库）。
- **修复与狩猎建议**：关闭路由器广域网管理入口并关注厂商固件更新；Easypanel 用户应限制管理端口访问来源并尽快应用补丁。
- **地址列表**：
  - X 原帖：https://x.com/cvedotnow/status/2137193123868549586
  - 漏洞数据库与条目页：https://cve.now/CVE-2026-160180 、https://nvd.nist.gov/vuln/detail/CVE-2026-160307 、https://nvd.nist.gov/vuln/detail/CVE-2026-160308 、https://pwn.watch/i/easypanel-containershell-trpc-missing-auth-cve-2026-160307-160308

### 9. Portabase、Lektor、Solon、OpenProject、SiYuan 及 ExploitGrid / CISA KEV 期限汇总
- **pwn.watch 其他重点漏洞**：
  - **Portabase 1.38.0–1.39.2**（`CVE-2026-160449`，critical）：旧版备份恢复流程暴露实例主密钥，已于 1.39.3 修复。
  - **Lektor <= 3.3.14 / 3.4.0b15**（`CVE-2026-160577`，high）：子 slug 路径遍历可写模板致 RCE。
  - **Solon < 3.10.4**（`CVE-2026-160573`，high）：Redis javabin 缓存/会话模块不安全 Java 反序列化。
  - **OpenProject < 17.9.7**（`CVE-2026-160568`，high）：Git Smart HTTP 查询串鉴权绕过，只读成员可推送代码。
  - **SiYuan <= 3.9.1**（`CVE-2026-160562`，high）：数据库汇总视图存储型 XSS 可触达本地桌面资源。
- **ExploitGrid 交叉**：本窗口（48h）新增 38 条公开 exploit 记录，其中 CRITICAL/HIGH 涉及 OpenSignLabs（`CVE-2026-160093`）、teableio（`CVE-2026-160088`）、Proxmox（`CVE-2026-157312`）等（仅列 ExploitGrid 页面作「已有公开 exploit」核对，不链 PoC 仓库）。
- **CISA KEV 期限提醒**：官方目录版本 `2026.12.23`（共 1,867 条，本窗口新增 0 条；X 侧 @Dinosn 早报亦确认无新增在野利用）；**2026-12-30** 将有 4 条到期：`CVE-2024-3157`（Google Chromium）、`CVE-2025-54249`（Adobe Experience Manager）、`CVE-2025-4123`（Grafana）、`CVE-2024-25608`（Liferay Portal/DXP）。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2137081157904937050
  - 厂商发布与官方目录：https://github.com/Portabase/portabase/releases/tag/1.39.3 、https://github.com/Portabase/portabase/security/advisories/GHSA-gw5v-25xf-j659 、https://www.cisa.gov/known-exploited-vulnerabilities-catalog
  - 条目页：https://pwn.watch/i/portabase-legacy-backup-master-key-cve-2026-160449 、https://pwn.watch/i/lektor-admin-api-path-traversal-rce-cve-2026-160577 、https://pwn.watch/i/solon-redis-javabin-deserialization-cve-2026-160573 、https://pwn.watch/i/openproject-git-smart-http-auth-bypass-cve-2026-160568 、https://pwn.watch/i/siyuan-database-rollup-stored-xss-cve-2026-160562 、https://exploitgrid.net/vulnerabilities/CVE-2026-160093 、https://exploitgrid.net/vulnerabilities/CVE-2026-160088 、https://exploitgrid.net/vulnerabilities/CVE-2026-157312

---

## 工具与 GitHub 发布

### 1. ent8：Windows PE 混淆分析、反混淆与 LLVM IR 反虚拟化开源研究项目（来源：X）
- **说明**：逆向研究者 @x86byte 公开 `ent8` 文章与仓库，系统拆解 143 指令主 VM + 29 指令 OEP VM 的 Windows PE 保护机制，并展示基于 Rust、Z3 与 LLVM IR 提升的反虚拟化与还原方法，对恶意软件分析与二进制逆向防线极具参考价值。
- **地址列表**：
  - X 原帖：https://x.com/x86byte/status/2137031786316108101
  - GitHub 仓库：https://github.com/x86byte/ent8
  - 技术文章：https://x86byte.github.io/articles/ent8-deobfuscation/

### 2. Yamato Security 发布 Hayabusa 与 Suzaku 新版本（Windows 事件日志取证与威胁狩猎）（来源：X）
- **说明**：蓝队开源项目 Yamato Security 推出 Windows 事件日志快速时间线与告警工具 Hayabusa 及配套工具 Suzaku 的年末更新，带来性能提升与缺陷修复，适合应急响应与主机威胁狩猎团队更新部署。
- **地址列表**：
  - X 原帖（LWiS List 转推）：https://x.com/jessefmoore/status/2137052200199442921
  - GitHub 仓库：https://github.com/Yamato-Security/hayabusa 、https://github.com/Yamato-Security/suzaku

### 3. SolScope v2.3.2：零依赖开源 Solana 签前防火墙与 Token-2022 二进制解析 MCP（来源：O站 OpenOrigin）
- **说明**：O站「开源作品」板块发布的防御向开源工具，面向 AI Agent 与链上钱包交互场景，提供签前交易安全检查与 Token-2022 二进制结构解析，已上架 npm 与 MCP Registry。
- **地址列表**：
  - GitHub 仓库：https://github.com/newgodev/solscope
  - O站帖子页：https://openorigin.link/msg?id=2843

### 4. oh-my-pi AI PR 评审机器人供应链安全复盘（从外部未合并 PR 到主分支提交）（来源：X）
- **说明**：安全研究者 @rad9800 发布完整防御复盘，揭示自动化 PR 评审机器人（roboomp）在权限隔离与执行边界上的薄弱点如何被串联至主分支写入权限；维护团队在 12 分钟内完成回滚与加固，是 AI 赋能 CI/CD 流水线权限最小化的典型警示案例。
- **地址列表**：
  - X 原帖：https://x.com/rad9800/status/2137186427339489783
  - 技术复盘文章：https://threat.exposed/pushing-to-main-from-an-unmerged-pr-in-oh-my-pi

---

## APT / Malware 分析

### 1. Vodafone UK 与加拿大运营商 Rogers 同日披露客户数据泄露（来源：X）
- **说明**：英国电信商 Vodafone 确认一起数据泄露事件导致部分英国客户银行账户明细等敏感数据暴露；同日，加拿大电信巨头 Rogers 警告网络与电视客户数据（含姓名、地址、邮箱等）遭未授权访问。建议受影响用户警惕定向钓鱼与 SIM 换卡/账户接管风险。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2137232836411248910 、https://x.com/Dinosn/status/2137232996440928576
  - 媒体报道：https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/ 、https://www.bleepingcomputer.com/news/security/rogers-warns-of-data-breach-impacting-internet-and-tv-customers/

### 2. Mistral AI 确认第三方未授权访问部分 Vibe 沙箱；Orlando Health 确认涉 ARTEX AI 框架网络攻击（来源：X）
- **说明**：法国大模型厂商 Mistral AI 披露，一名身份不明的第三方曾访问 11 月 3 日与 4 日创建的有限数量 Vibe 沙箱环境；另据 SC World 报道，美国医疗机构 Orlando Health 确认一起涉及 ARTEX AI 框架的网络攻击事件。两起事件凸显企业级 AI 运行沙箱与行业 AI 框架的隔离与监控风险。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2137192578152042509 、https://x.com/Dinosn/status/2137018788646416436
  - 媒体报道：https://ministryofcyberaffairs.com/news/france-mistral-ai-says-unidentified-third-party-accessed-limited-number-of-vibe-sandboxes-created-on-3-and-4-november-2285977b-744f-41f2-a538-bf510d3a444a 、https://www.scworld.com/brief/orlando-health-confirms-cyberattack-involving-artex-ai-framework

### 3. 亚利桑那大学因网络安全事件临时下线系统；土耳其 MIT 摧毁 AlfaSystems 非法支付网络（来源：X）
- **说明**：美国亚利桑那大学（University of Arizona）通告正在应对一起网络安全事件，作为预防措施已临时下线包括电子邮件在内的多项校内系统；另据报道，土耳其国家情报组织（MIT）摧毁服务 100 余家非法博彩网站的 AlfaSystems 非法支付网络并关停 18 个站点。
- **地址列表**：
  - X 原帖：https://x.com/jessefmoore/status/2137291103607177605 、https://x.com/Dinosn/status/2137193076653174791
  - 媒体报道：https://ministryofcyberaffairs.com/news/t-rkiye-mit-dismantles-alfasystems-illegal-payment-network-serving-100-betting-sites-shuts-18-websites-7867bfb9-6eaf-4e27-81a1-48de5f5a94dd

### 4. Meta 2026 年对抗性威胁报告引发社区对巴基斯坦关联虚假账号网络的指标核查（来源：X）
- **说明**：X 平台当日多方援引 Meta 2026 年对抗性威胁报告（Adversarial Threat Report），聚焦其披露并清理的巴基斯坦关联协调性非真实行为（CIB）网络及配套公开指标清单，供威胁情报与反欺诈团队交叉比对。
- **地址列表**：
  - X 原帖：https://x.com/AsifBaluch__/status/2137261549592936824
  - 官方指标仓库：https://github.com/meta/threat-research/blob/main/indicators/meta-h1-2026-pakistan-based-cib-network.md

### 5. 暗网声称的泄露与勒索动态（以下均未经独立核实）
- **复活版 RaidForums 疑似遭脱库**：威胁行为者「DADNOX」声称于 2026-12-27 窃取复活版 RaidForums 完整用户库（声称含 345,004 名用户、私信及会话数据）。
- **法国房产软件商 Twimmo 与 AI SaaS 商 Limova 疑似数据兜售**：「Chimera」声称兜售 Twimmo 约 123 万条记录（5.4 GB）；另有卖家声称兜售法国 AI 厂商 Limova（`limova[.]ai`）客户数据与内部文档。
- **美国半导体商 Aeonsemi 与俄罗斯企业 R-EST/APLO**：勒索组织 M3RX 声称窃取 Aeonsemi 738 GB 数据；地下论坛 `bf[.]st` 出现声称来自俄罗斯企业 R-EST/APLO 的 50.7 GB 1C ERP 数据库。
- **地址列表**：
  - X 原帖：https://x.com/DarkWebInformer/status/2137265152693313881 、https://x.com/DarkWebInformer/status/2137262843598958844 、https://x.com/DailyDarkWeb/status/2137289987364397476 、https://x.com/DailyDarkWeb/status/2137297663964164102 、https://x.com/FalconFeedsio/status/2137187907635224934

---

## SecureFlow 信息流精选

本日 SecureFlow `all`、`community`（6 活跃源）与 `blog`（11 活跃源）全部拉取完成，本窗口新增高信号条目 **1** 条：

### BugBounty
- **HackerOne**：`PII and Session Key Exfiltration via Bridge Hijack in duckduckgo-privacy-extension`（2026-12-27 23:26 UTC+8）— 披露 DuckDuckGo 隐私浏览器扩展中因消息桥接劫持导致的个人身份信息（PII）与会话密钥泄露漏洞，提醒浏览器扩展开发者严格校验跨上下文消息来源与权限边界。
  - 原文链接：https://hackerone.com/reports/3639538

---

## AI/TLDR 动态

本窗口合计收录 **9** 条（AI/TLDR 订阅源新增 **6** 条，含 `security` 类 **1** 条；Latent Space AI News 新增 **0** 条，本日无新 AI News 简报；并入量子位高信号 **3** 条）。今日 AI 圈重点聚焦大模型安全护栏升级与开源大模型加速演进：Google DeepMind 宣布为 Gemini 启用密码分析防护机制以拦截针对主流加密算法的攻击请求（同时在 X 社区引发对前沿模型密码学限制边界的讨论）；蚂蚁集团与腾讯相继发布大规模开源 MoE 模型，面向 Agent 与端侧场景持续降本提效；中文社区热议 Claude Code 作者关于「精简 Harness、审慎看待多 Agent 涌现」的架构观点。

### 安全（优先）
- **【安全】Google DeepMind 为 Gemini 启用密码分析防护（Gemini cryptanalysis safeguards）**：Google 宣布 Gemini 将拒绝旨在攻破广泛使用加密算法的请求，同时保留防御性与教学向密码学支持；X 安全圈亦就前沿实验室对密码学请求的拦截尺度展开热议。（注：ai-tldr 条目页换浏览器 UA + Referer 仍为 Cloudflare 403，保留订阅源链接并附 X 讨论帖）
  - AI/TLDR 条目页（Cloudflare 403）：https://ai-tldr.dev/releases/google-deepmind-gemini-cryptanalysis-safeguards/
  - X 社区讨论：https://x.com/deadvolvo/status/2137268560225612211

### 模型发布
- **蚂蚁集团（inclusionAI）开源 Ling-3.3-flash**：560B 参数开源多模态 MoE 模型，保持与 Ling-3.2-flash 相同规模但在 Agent 与科学基准测试上得分显著提升（Artificial Analysis 41 分）。
  - AI/TLDR 条目页（Cloudflare 403）：https://ai-tldr.dev/releases/inclusionai-ling-3-3-flash/
- **腾讯开源 Hunyuan Hy4.1 Flash**：总参 220B、激活 12B、支持 1M 上下文的开源权重模型，主打低成本推理与办公、前端及电脑操控（computer-use）能力。
  - AI/TLDR 条目页（Cloudflare 403）：https://ai-tldr.dev/releases/tencent-hy4-1-flash/
- **CyberTofue 发布 Superintelligence 1**：仅 72.9M 参数的开源小规模推理模型，采用推理强化学习训练并同步公开代码与权重。
  - AI/TLDR 条目页（Cloudflare 403）：https://ai-tldr.dev/releases/cybertofue-superintelligence-1/

### 行业动态与研究（含量子位交叉）
- **Epoch AI 测算 Nvidia AI 芯片占全球 EUV 光刻机产能 6%–9%**：量化分析全球极紫外光刻机机时在 AI 算力芯片上的占比。
  - AI/TLDR 条目页（Cloudflare 403）：https://ai-tldr.dev/releases/epoch-nvidia-euv-capacity-share/
- **（来源：量子位）Claude Code 之父谈 Agent 架构演进**：指出当前多 Agent 尚未出现普遍涌现，许多场景下纯文本检索优于复杂 RAG，优秀 Agent 框架正持续删减冗余 Harness。
  - 量子位文章页：https://www.qbitai.com/2026/12/519770.html
- **（来源：量子位）OpenAI 研究者 237 行纯代码实现对比神经网络 & AI 数学猜想探索**：两篇技术解读聚焦 OpenAI 在轻量化算法实现与 AI 辅助数学猜想证明上的最新进展。
  - 量子位文章页：https://www.qbitai.com/2026/12/519778.html 、https://www.qbitai.com/2026/12/519757.html
- **视频类（仅计数）**：AI/TLDR 本窗口含 1 条视频解读（Sam Witteveen 解读 Inco AI 推测解码草稿模型 DFlash2，https://ai-tldr.dev/releases/sam-witteveen-understanding-dflash2-dec27/ ，Cloudflare 403）。

---

## Agent 用例动态

本日无显著更新。`https://agentusecases.ai/feed.xml` 返回 200（共 60 条，最新一条发布于 2026-12-07 09:00 UTC），本窗口（24–48 小时内）新增条目数为 **0**。

---

## 地址／IoC 汇总

本日已核验的公开安全情报中**未见公开 IoC**（无经核验的 C2 地址、恶意 IP、钱包地址或样本哈希）。

- 另附威胁情报参考指标（非恶意样本 IoC）：Meta H1 2026 巴基斯坦关联协调性虚假账号网络（CIB）官方指标清单：https://github.com/meta/threat-research/blob/main/indicators/meta-h1-2026-pakistan-based-cib-network.md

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

- **X 只读采集**（`search_posts_all` + `get_lists_posts`，492 条唯一帖，窗口内未见 402 条）：
  - Latest CVE/POC/exploit/0day：`(CVE OR 0day OR "zero-day" OR exploit OR PoC) -is:retweet`（4 页 100 条，2026-12-27 22:44～23:01 UTC）
  - Latest github.com + 工具：`github.com (C2 OR "red team" OR redteam OR nuclei OR pentest OR "security tool") -is:retweet`（2 页 3 条，2026-12-27 15:38～19:09 UTC）
  - Latest 恶意软件/威胁报告：`("malware analysis" OR "threat report" OR "threat actor") -is:retweet`（4 页 97 条，2026-12-27 16:34～22:58 UTC）
  - Relevancy 补搜 5 组（CVE-2026/0day/KEV/RCE、malware/ransomware/infostealer、github.com security、KEV/CISA/actively exploited、advisory/patch/RCE）：共 125 条（2026-12-26 23:11～2026-12-27 22:44 UTC）
  - LWiS 公开 X List：https://x.com/i/lists/1239330068461244424 （2 页 191 条，2026-12-26 07:51～2026-12-27 22:12 UTC）
- **SecureFlow**（本窗口新增 1 条）：
  - all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （HTTP 200，200 条，最新 2026-12-27 23:26 UTC+8）
  - community：https://secureflow.scope-sentry.top/api/rss/category?category=community （HTTP 200，7 源中 6 活跃源均 200）
  - blog：https://secureflow.scope-sentry.top/api/rss/category?category=blog （HTTP 200，12 源中 11 活跃源均 200）
- **pwn.watch**：https://pwn.watch/feed.xml （HTTP 200，50 条，2026-12-26 20:18～2026-12-27 19:20 UTC，本窗口新增 47 条）
- **ExploitGrid**：
  - exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （HTTP 200，本窗口 48h 新增 38 条）
  - KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （HTTP 200，10 条）
- **CISA KEV**：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （HTTP 200，版本 2026.12.23，1,867 条，本窗口新增 0 条，12-30 到期 4 条）
- **nday.land**：https://www.nday.land/?since=48h 与 https://www.nday.land/discussed （HTTP 200，10 行均为窗口外 12-09～12-24 置顶项，本窗口新增阶段变化 0 条）
- **XFeed 开源**：https://xfeed.ai/data.json （对应页面 https://xfeed.ai/?kind=opensource ）— 直连与经出站代理换浏览器 UA + Referer 均返回 **Cloudflare 403**，本窗口计 0 条
- **资源雷达**：https://fuzhang.net/Radar/rss.xml （HTTP 200，短滚动快照 50 条，2026-12-27 15:27～22:40 UTC，高信号 0 条）
- **Latent Space AI News**：https://latent.space/feeds/news.xml （对应页面 https://latent.space/news/ ）— HTTP 200，20 条，最新 2026-12-24 08:09 UTC，本窗口新增 0 条
- **APP喵**：https://www.appmiu.com/feed （首页 https://www.appmiu.com/ ）— HTTP 200，12 条，2026-12-03～2026-12-14，本窗口新增 0 条、高信号 0 条
- **O站 OpenOrigin**：https://openorigin.link/feed.xml 与板块源 `?section={1,2,3,5,6,9,10,11,12}`（首页 https://openorigin.link/ ）— 10 请求及 sitemap 均 HTTP 200，合并 314 条（最新 id 2848，连续覆盖下限 id 2842），48h 新帖 46 条，高信号 1 条
- **蓝点网**：https://www.landian.news/feed （box 直连 TLS 断开，经出站代理 `http://127.0.0.1:8791` 返回 HTTP 200，20 条，2026-12-24 05:00～2026-12-25 07:30 UTC，本窗口新条目 0 条、高信号 0 条）
- **量子位 QbitAI**：https://www.qbitai.com/feed?v=742090136 （首页 https://www.qbitai.com/ ）— HTTP 200，10 条，2026-12-26 11:41～2026-12-27 11:16 UTC，已核对与首页最新文章一致，高信号 3 条
- **AI/TLDR**：https://ai-tldr.dev/feed.xml （HTTP 200，50 条，本窗口新增 6 条，其中 security 类 1 条）
- **Agent Use Cases**：https://agentusecases.ai/feed.xml （HTTP 200，60 条，最新 2026-12-07 09:00 UTC，本窗口新增 0 条）
