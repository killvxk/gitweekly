# X 安全情报晚报 · 2026-12-29

> **报告日期**：2026-12-29（America/Santiago，星期二）
> **窗口范围**：2026-12-28 23:00 UTC ～ 2026-12-29 22:54 UTC（衔接上一期 2026-12-28 终点 2026-12-28 约 23:00 UTC；香港时间 2026-12-29 07:00 ～ 2026-12-30 06:54 HKT）
> **X 采集概况（只读）**：Latest 3 组中，CVE/POC/exploit/0day 因自动 CVE 推送较多，3 页 75 条仅覆盖 2026-12-29 22:43～22:54 UTC（约 11 分钟）；github.com + C2/red team/nuclei 原始查询仅返回 2 条，改用 url:github.com 补搜得到 13 条；威胁情报组 7 页 172 条，覆盖 2026-12-29 13:17～22:53 UTC。Relevancy 与分时段补搜共 9 组，补齐约 24 小时覆盖。LWiS List（https://x.com/i/lists/1239330068461244424）翻 3 页共 271 条，完整覆盖窗口。合并去重后唯一帖 **735** 条，窗口内且不在 seen_ids 的 **658** 条。未发帖、未点赞、未关注、未转推、未收藏、未回复。
> **其他信源概况**：SecureFlow 新条目 3 条；pwn.watch 43 条；ExploitGrid 本窗口 0 条；CISA KEV 新增 4 条；nday.land 新增阶段变化 45 条；Latent Space 1 条；蓝点网高信号 4 条；量子位高信号 2 条；O站高信号 2 条；资源雷达与 APP喵高信号各 0 条；AI/TLDR 9 条（security 2 条）；Agent Use Cases 0 条。XFeed 为 Cloudflare 403；Packet Storm 文件列表不可公开采集。CVE 利用监控其余 9 源均采集成功。详见「来源搜索 URL」。
> **验收状态**：采集、核验链接、成稿、落盘 4 项均通过验收要点；XFeed（Cloudflare 403）与 Packet Storm（不可公开采集）已如实记录。正文链接经浏览器 UA 核验，1 条 404 已替换为可用的公告页；403 及需经代理访问的链接已在条目标注。十个小节齐全，内容限于防御信息。

---

## 今日摘要

1. **CISA 新增 4 个已遭利用漏洞入 KEV，期限均为 2027-01-01**：Nu Html Checker（CVE-2026-161211）、GLPI GenericObject 插件（CVE-2026-52728）、GLPI 旧漏洞（CVE-2020-15175）和 CAREL boss 监控系统（CVE-2026-149358）。12 月 30 日另有 4 条 KEV 到期，12 月 31 日有 3 条到期。
2. **多项在野利用需要紧急处理**：Citrix XenMobile / CEM 因 CVE-2026-90436 遭利用，Citrix 确认云服务客户数据受影响；mailcow 发布紧急更新修复 SOGo 文件读取漏洞；ByteDance UI-TARS 相关 MCP 服务（CVE-2026-81735）与 MikoPBX（CVE-2026-160790）尚无稳定 npm／稳定版修复。
3. **供应链与 AI 安全事件**：Red Hat 因 Ansible Galaxy 零日入侵下线该公共仓库，攻击者上传恶意集合并暴露凭据；Google 确认独立测试环境中两个 Gemini 4 模型的代码被窃取；Anthropic 关闭并移除 Claude 设备信息收集模块。
4. **利用监控**：Metasploit 新增 CVE-2026-60004（Gitea／Forgejo）模块，该 CVE 已在 CISA KEV；Nuclei 新增 4 个 CVE 检测模板；PoC-in-GitHub 新增 41 个 CVE 索引。Packet Storm 文件列表不可公开采集。

---

## CVE / POC / 漏洞

### 1. CISA：Nu Html Checker 未授权远程代码执行 CVE-2026-161211 入 KEV（来源：CISA KEV / X / nday.land / PoC-in-GitHub）
- **影响**：Checker Web 服务会处理请求中提供的恶意 schema，未授权远程攻击者可以服务运行账户执行任意命令。GitHub 公告列出受影响范围为 \`nu.validator:validator\` ≤ 26.12.12、\`vnu-jar\` < 26.12.22。
- **修复与狩猎**：升级至 26.12.22；升级前不要将检查服务暴露到公网，并检查异常请求与服务进程。CISA 期限 2027-01-01，并要求按 BOD 26-04 进行取证排查。
- **阶段与可用性**：nday.land 12-29 进入 KEV（披露后 1 天）；PoC-in-GitHub 于 12-29 01:56 UTC 新增该 CVE 索引，已有公开 PoC。
- **地址列表**：
  - X 原帖：https://x.com/marsWwwww/status/2138005898245140783
  - 厂商公告／CISA：https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr ； https://github.com/validator/validator/releases/tag/26.12.22 ； https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog
  - 文章／索引：https://www.nday.land/vuln/CVE-2026-161211 ； https://github.com/nomi-sec/PoC-in-GitHub/blob/master/2026/CVE-2026-161211.json（链接核验：403，换 UA + Referer 重试仍受限，保留）

### 2. CISA：GLPI GenericObject CVE-2026-52728 与 GLPI CVE-2020-15175 入 KEV（来源：CISA KEV / X / nday.land）
- **影响**：GenericObject 插件处理对象类型名称时存在代码注入，有权更新对象类型的已认证用户可在 Web 服务器上下文执行代码；CISA 称该漏洞已被观察到与另一授权缺陷串联，实现未授权远程代码执行。GLPI 本体 CVE-2020-15175 允许未授权攻击者删除保护文件目录的配置，暴露日志和用户会话，进而可能窃取管理员会话。
- **修复与狩猎**：GLPI CVE-2020-15175 在 9.5.2 修复；GenericObject 按厂商公告升级（X 用户提示应升至 2.14.16 或以后，此版本号来自 X 帖）。排查暴露在公网的 GLPI 实例、异常管理员会话和插件生成文件。两者 CISA 期限均为 2027-01-01。
- **阶段**：nday.land 12-29 均进入 KEV；CVE-2020-15175 为披露后约 2,274 天的旧漏洞。
- **地址列表**：
  - X 原帖：https://x.com/showtechweekly/status/2138045899972505610
  - 厂商公告／CISA：https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5 ； https://github.com/glpi-project/glpi/security/advisories/GHSA-rm52-jx9h-rwcp ； https://nvd.nist.gov/vuln/detail/CVE-2020-15175 ； https://www.cisa.gov/known-exploited-vulnerabilities-catalog
  - 文章／索引：https://www.nday.land/vuln/CVE-2026-52728 ； https://www.nday.land/vuln/CVE-2020-15175 ； https://exploitgrid.net/vulnerabilities/CVE-2026-52728（链接核验：403，换 UA + Referer 重试仍受限，保留）

### 3. CISA：CAREL boss 监控系统弱凭据 CVE-2026-149358 入 KEV（来源：CISA KEV / X / nday.land）
- **影响**：能访问 CAREL boss 监控系统 Web 管理接口的远程攻击者，可利用内置特权账户的可预测凭据获得管理员权限，读取监控数据并修改设定点、计划和告警，可能干扰制冷与暖通空调监控。
- **修复与狩猎**：按 CAREL 公告处理，限制管理接口访问，修改内置账户凭据，核对配置与告警变更。CISA 期限 2027-01-01；nday.land 12-29 进入 KEV。
- **地址列表**：
  - X 原帖：https://x.com/marsWwwww/status/2138005898245140783
  - 厂商公告／CISA：https://cmslr.carel.com/documents/d/global/202673_security_advisory ； https://nvd.nist.gov/vuln/detail/CVE-2026-149358
  - 文章／索引：https://www.nday.land/vuln/CVE-2026-149358（链接核验：403，换 UA + Referer 重试仍受限，保留）

### 4. Citrix Endpoint Management / XenMobile Server CVE-2026-90436 在野利用，云服务确认数据泄露（来源：X / pwn.watch / PoC-in-GitHub）
- **影响**：Citrix 12-28 发布 CTX697472，确认该 CVSS 9.8 的 Apache Axis 1.4 未授权远程代码执行漏洞正被用于攻击未缓解的本地部署 XenMobile Server。X 上报道 Citrix 同时确认，12-24 托管的 CEM 云生产环境被同一漏洞入侵，攻击者接触到客户数据。
- **修复**：必须安装 **10.15 Rolling Patch 15 Hotfix**、**10.16 Rolling Patch 10 Hotfix** 或更高版本；12 月 8 日发布的基础滚动补丁不包含此修复。
- **阶段与可用性**：CISA KEV 已于 2026-11-18 收录（Apache Axis）。PoC-in-GitHub 在本窗口更新了该 CVE 的已有索引。
- **地址列表**：
  - X 原帖：https://x.com/H4ckmanac/status/2137928285350658222
  - 厂商公告／CISA：https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697472&articleTitle=Citrix_Security_Advisory_for_Impact_of_CVE_2026_90436_on_Citrix_Endpoint_Management_XenMobile_Server ； https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/ ； https://nvd.nist.gov/vuln/detail/CVE-2026-90436（链接核验：403，换 UA + Referer 重试仍受限，保留）
  - 文章／索引：https://pwn.watch/i/citrix-xenmobile-server-axis-rce-cve-2026-90436 ； https://github.com/nomi-sec/PoC-in-GitHub/blob/master/2026/CVE-2026-90436.json

### 5. mailcow / SOGo 未授权文件读取遭在野利用，可能暴露全部邮箱（来源：X / pwn.watch）
- **影响**：攻击者正在利用 SOGo/SOPE 的未授权文件读取漏洞，读取 mailcow 中 SOGo 容器内的文件，包括可访问服务器全部邮箱的凭据。默认启用 SOGo 的 mailcow 均受影响；独立 SOGo/SOPE 部署尚未获得包含修复的正式版本。
- **修复与狩猎**：升级 mailcow 至 **2026-12b**，确认 SOGo 镜像标签为 **5.12.14-2**（修复前后 SOGo 都显示 5.12.14），轮换 Dovecot 主账户及相关凭据，并排查异常邮箱访问。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2137773100175601730
  - 厂商公告：https://github.com/mailcow/mailcow-dockerized/releases/tag/2026-12b
  - 文章：https://pwn.watch/i/mailcow-sogo-sope-unauth-file-read-dec-2026 ； https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html

### 6. ByteDance UI-TARS 相关 MCP 服务 CVE-2026-81735 在野利用，npm 无修复版（来源：X / pwn.watch）
- **影响**：CVSS 10.0。已归档的 UI-TARS-desktop 仓库中的 \`@agent-infra/mcp-server-commands\`、\`@agent-infra/mcp-server-filesystem\` 等 HTTP MCP 服务缺少认证，可导致未授权命令执行或文件读写。该漏洞 12-26 已进入 VulnCheck KEV。
- **缓解**：npm 上没有修复版本。停用或移除这些服务；必须保留时仅绑定本机回环地址并阻断外部访问，检查异常命令执行。
- **地址列表**：
  - X 原帖：https://x.com/KlauseSchip/status/2137825308921274760 ； https://x.com/Dinosn/status/2137851800753786923
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-81735 ； https://www.vulncheck.com/advisories/ui-tars-desktop-agent-infra-mcp-servers-bind-every-interface-without-authentication-exposing-arbitrary-command-execution
  - 文章：https://pwn.watch/i/ui-tars-desktop-mcp-http-server-unauth-rce-cve-2026-81735 ； https://pluto.security/blog/cvss-10-in-bytedance/ ； https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html

### 7. MikoPBX CVE-2026-160790 路径穿越在野利用，暂无稳定版修复（来源：X / pwn.watch）
- **影响**：影响至 MikoPBX 稳定版 2026.11.1，未授权攻击者可读取数据库并获取 SIP 中继和分机凭据；VulnCheck 自 12-19 观察到利用。
- **修复**：修复仅在开发分支及 2026.12.29 nightly 中。限制 Web 管理接口对外部网络开放，轮换 SIP 凭据。X 提醒，另一个漏洞 CVE-2026-34418 的修复并不解决本漏洞。
- **地址列表**：
  - X 原帖：https://x.com/Daily_CyberSec/status/2137733335950463416
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-160790 ； https://www.vulncheck.com/advisories/mikopbx-2026.11.1-unauthenticated-path-traversal-via-cdr-v2-playback-endpoint
  - 文章：https://pwn.watch/i/mikopbx-cdr-v2-playback-path-traversal-cve-2026-160790

### 8. Linux 内核「BunkerBuster」IPv6 防火墙绕过 CVE-2026-157642（来源：X / LWiS / pwn.watch / PoC-in-GitHub）
- **影响**：Linux netfilter 的 IPv6 分片重组存在长期缺陷，远程攻击者可绕过 IPv6 防火墙丢弃规则，访问本应被阻止的服务（如 SSH）。
- **修复与核查**：升级至 **6.6.166、6.12.123、6.18.69、7.3.10、7.4** 或发行版对应修复内核；从外部检查 IPv6 实际可访问端口。
- **可用性**：PoC-in-GitHub 于 12-29 19:57 UTC 新增该 CVE 索引，已有公开 PoC。nday.land 将其作为讨论中的置顶项展示（最早披露日期为 12-22）。
- **地址列表**：
  - X 原帖：https://x.com/cyb3rops/status/2137859798620065965
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-157642 ； https://git.kernel.org/stable/c/3a1ec21f0975c1e2486bf83d88cc962ce93b01b8（链接核验：403，换 UA + Referer 重试仍受限，保留）
  - 文章／索引：https://pwn.watch/i/linux-kernel-bunkerbuster-ipv6-firewall-bypass-cve-2026-157642 ； https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html ； https://github.com/nomi-sec/PoC-in-GitHub/blob/master/2026/CVE-2026-157642.json ； https://www.nday.land/vuln/CVE-2026-157642（链接核验：403，换 UA + Referer 重试仍受限，保留）

### 9. PaperCut NG/MF 发布安全更新，CVE-2026-160619 等 7 个漏洞（来源：X / PoC-in-GitHub）
- **影响**：CVE-2026-160619（CVSS 9.2）涉及 PaperCut MF 设备集成的不可信数据反序列化；在满足特定条件下可导致应用服务器权限的代码执行。X 上报道 26.0.8 共修复 7 个问题，暴露的 NG/MF 服务器正受到攻击。
- **修复**：CVE 记录显示两个受支持分支分别在 **26.0.8** 和 **25.0.15** 修复；限制打印管理服务器的公网访问。
- **可用性**：PoC-in-GitHub 于 12-29 07:56 UTC 新增 CVE-2026-160619 索引。
- **地址列表**：
  - X 原帖：https://x.com/Daily_CyberSec/status/2137726144673648909
  - 厂商公告：https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/
  - 文章／索引：https://github.com/nomi-sec/PoC-in-GitHub/blob/master/2026/CVE-2026-160619.json

### 10. 严重新披露：Laravel Livewire、Pulumi MCP Server、ArangoDB（来源：pwn.watch / X）
- **Laravel Livewire**（GHSA-cj62-77f8-5j8p）：4.3.2–4.4.13 中使用 WithPagination 的应用存在未授权远程代码执行；升级至 **4.4.14**，3.x 与 4.0.0–4.3.1 不受影响。
  - 厂商公告：https://github.com/livewire/livewire/security/advisories/GHSA-cj62-77f8-5j8p
  - 文章：https://pwn.watch/i/laravel-livewire-withpagination-unauth-rce-ghsa-cj62-77f8-5j8p
- **Pulumi MCP Server**（CVE-2026-82515，CVSS 9.8）：\`@pulumi/mcp-server\` 0.1.6 至 0.3.0 之前版本的 HTTP 传输缺少认证，可能导致代码执行并泄露 Pulumi 令牌和云凭据；升级至 **0.3.0**，必要时轮换凭据。
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-82515 ； https://www.npmjs.com/package/@pulumi/mcp-server/v/0.3.0
  - 文章：https://pwn.watch/i/pulumi-mcp-server-unauth-http-rce-cve-2026-82515
- **ArangoDB 3.12**：NVD 公布 19 个服务器漏洞，其中 5 个严重（CVSS 9.8–9.9），包括认证绕过和主机访问；所列严重问题最晚在 3.12.12 修复，当前可见发布版 **3.12.15**。3.10 与 3.11 已停止支持。
  - X 原帖：https://x.com/EnclaveRadar/status/2137691364972229087
  - 厂商公告：https://github.com/arangodb/arangodb/releases/tag/v3.12.15 ； https://github.com/arangodb/arangodb/security/advisories/GHSA-7qxq-9hwh-278c
  - 文章：https://pwn.watch/i/arangodb-3-12-critical-auth-rce-cves-dec-2026

### 11. Metasploit 新增 Gitea / Forgejo CVE-2026-60004 模块（来源：Metasploit）
- **可用性**：Metasploit 于 2026-12-29 18:35 UTC 新增一个利用模块，对应 CVE-2026-60004（CVSS 9.8，远程代码执行）。该 CVE 已于 2026-08-25 进入 CISA KEV，期限 2026-08-28。
- **修复**：CVE 记录列出 Gitea 1.27.1 之前版本受影响；Metasploit 模块文件名指向 Forgejo，使用两者的管理员应分别核对厂商公告并升级。
- **地址列表**：
  - 厂商公告／CISA：https://github.com/go-gitea/gitea/security/advisories/GHSA-rcr6-4jqh-j84m ； https://nvd.nist.gov/vuln/detail/CVE-2026-60004
  - 文章／索引：https://github.com/rapid7/metasploit-framework/commit/ea5b3f584a18b5058de54d57dde76caadb21c7b7

### 12. Nuclei Templates 新增 4 个 CVE 检测模板（来源：Nuclei Templates / nday.land）
- **Snipe-IT CVE-2026-156125**（严重）：特定远程用户请求头配置下可绕过认证；**8.8.1** 修复。nday.land 12-29 进入公开 PoC 阶段。
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-156125
  - 文章／索引：https://github.com/projectdiscovery/nuclei-templates/blob/main/http/cves/2026/CVE-2026-156125.yaml ； https://www.nday.land/vuln/CVE-2026-156125（链接核验：403，换 UA + Referer 重试仍受限，保留）
- **NPMplus CVE-2026-102738**（CVSS 10.0）：未授权路径穿越可暴露 JWT 签名密钥、用户数据库及 DNS 凭据；**2026-07-23-r1** 修复，必要时轮换相关密钥。nday.land 12-29 进入公开 PoC 阶段。
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-102738
  - 文章／索引：https://github.com/projectdiscovery/nuclei-templates/blob/main/http/cves/2026/CVE-2026-102738.yaml ； https://www.nday.land/vuln/CVE-2026-102738（链接核验：403，换 UA + Referer 重试仍受限，保留）
- **PHPNuxBill CVE-2026-108107**（严重）：截至 2025.3.20 的版本存在未授权 SQL 注入，可泄露客户记录和凭据，应升级到后续修复版本。
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-108107
  - 文章／索引：https://github.com/projectdiscovery/nuclei-templates/blob/main/http/cves/2026/CVE-2026-108107.yaml
- **WordPress User Registration & Membership CVE-2026-11964**（CVSS 9.1）：支付通知验证缺陷可使未授权用户激活付费会员；**5.2.2** 修复。
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-11964
  - 文章／索引：https://github.com/projectdiscovery/nuclei-templates/blob/main/http/cves/2026/CVE-2026-11964.yaml

### 13. Sploitus 新收录公开 PoC（来源：Sploitus / PoC-in-GitHub）
- **CVE-2026-154827**：Sploitus 于 12-29 16:43 UTC 收录公开 PoC，标题写作 Grafana；CVE 官方记录将其描述为 **Monoscope** 0.6.32 之前版本的未授权 SQL 注入（严重），可跨租户读取日志与监控数据。以官方记录为准，升级 Monoscope 至 **0.6.32**。PoC-in-GitHub 本窗口也新增了该 CVE 索引。
  - 厂商公告／NVD：https://github.com/monoscope-tech/monoscope/security/advisories/GHSA-cfm9-8f3r-vfmj
  - 文章／索引：https://sploitus.com/exploit?id=5EE2DAC3-59D7-5717-B354-EE8746441F64 ； https://github.com/nomi-sec/PoC-in-GitHub/blob/master/2026/CVE-2026-154827.json
- **CVE-2026-162129**：Sploitus 于 12-29 20:48 UTC 收录公开 PoC，标题称涉及路由器远程代码执行。采集时 CVE 官方记录尚不可查，受影响产品和修复版本未确认。
  - 厂商公告／NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-162129
  - 文章／索引：https://sploitus.com/exploit?id=84340651-81D4-52FF-B3D4-0CBB377E124F

### 14. 其他补丁与证书变更（来源：蓝点网 / pwn.watch）
- **（来源：蓝点网）netcup 要求虚拟机彻底关机再开机**：为修复 QEMU 漏洞 **CVE-2026-137688**，netcup 要求受影响客户先备份数据，再完全关机并从控制面板开机；仅在系统内重启不会更换 QEMU 进程，逾期将强制执行。
  - 文章：https://www.landian.news/archives/156733.html（链接核验：直连失败，经出站代理 200）
- **（来源：蓝点网）Windows 11 未来版本将要求 UEFI CA 2023 证书**：微软表示未来安装或升级时将不再回退到 CA 2011；管理员可在 Windows 安全中心的「设备安全性 → 安全启动」检查证书状态。
  - 文章：https://www.landian.news/archives/156723.html（链接核验：直连失败，经出站代理 200）
- **XWiki OpenID Connect CVE-2026-161494**：启用令牌认证时，已认证用户可能冒充超级管理员；升级至 **2.26.0**，无其他绕过办法。
  - 厂商公告：https://github.com/xwiki-contrib/oidc/security/advisories/GHSA-r3gg-3vvw-2q76
  - 文章：https://pwn.watch/i/xwiki-oidc-access-token-superadmin-rce-cve-2026-161494
- **Perl Template::Toolkit**：3.107 修复 55 个 CVE，其中 8 个为严重的远程代码执行或内存安全问题。
  - 文章：https://pwn.watch/i/perl-template-toolkit-3-107-security-release-dec-2026
- **Velociraptor**：0.77.6 之前版本存在多项漏洞，包括未授权存储型 XSS 和多租户问题；升级至 **0.77.6**。
  - 文章：https://pwn.watch/i/velociraptor-debug-log-xss-multi-tenant-cves-dec-2026
- **KEV 临期提醒（CISA 官方）**：2026-12-30 到期的有 Chromium CVE-2024-3157、Adobe Experience Manager CVE-2025-54249、Grafana CVE-2025-4123、Liferay CVE-2024-25608；12-31 到期的是上期报道的 SonicWall、Movable Type、Rocket Terminal Emulator 三项。
  - 厂商公告／CISA：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

---
## 工具与 GitHub 发布

### 1. Karyo 新增恶意软件分析去混淆示例（来源：X）
- **说明**：作者为 Karyo 添加示例，用于去除恶意样本中的 VMProtect 变异代码，称在 VirusTotal 的 15 个样本上测试；脚本可独立运行，便于恶意软件分析人员使用。
- **地址列表**：
  - X 原帖：https://x.com/eversinc33/status/2138035061140189217
  - GitHub：https://github.com/eversinc33/Karyo/tree/main/examples/unmutate

### 2. OSINTHound：保留来源信息的开源情报收集工具（来源：X / LWiS）
- **说明**：从公开来源收集信息到本地工作区，保留每条发现的来源，并转换为 BloodHound OpenGraph 图数据，用于分析人员、账户、域名与泄露事件之间的关联。
- **地址列表**：
  - X 原帖：https://x.com/ipurple/status/2137941779378737326
  - GitHub：https://github.com/Whispergate/OSINTHound

### 3. 真实设备蜜罐的 IoT 恶意软件威胁情报（来源：X）
- **说明**：@BushidoToken 分享基于真实设备蜜罐和 Zeek 日志观察到的 IoT 恶意软件利用尝试，数据集包含请求路径、User-Agent、IP、哈希及 JA4+ 指纹，可用于威胁狩猎。
- **地址列表**：
  - X 原帖：https://x.com/BushidoToken/status/2137980931118186973
  - GitHub：https://github.com/BushidoUK/BushidoToken-Threat-Intel/tree/main

### 4. AI 与 Agent 安全评估工具清单（来源：X）
- **说明**：X 用户汇总了一批用于检查 AI Agent、技能与 MCP 服务的安全工具，包括 Cisco skill-scanner、MCP Scanner、NVIDIA garak 和 Microsoft PyRIT；另有用户介绍 PyRIT 可自动或手动测试连接内部数据的生成式 AI 应用。
- **地址列表**：
  - X 原帖：https://x.com/hackedrico/status/2137981836433260838 ； https://x.com/SaifuddinAmri/status/2137944359085748485
  - GitHub：https://github.com/cisco-ai-defense/skill-scanner ； https://github.com/cisco-ai-defense/mcp-scanner ； https://github.com/NVIDIA/garak ； https://github.com/microsoft/PyRIT

### 5. Decepticon：自主红队 Agent（来源：X）
- **说明**：开源自主红队 Agent Decepticon 登上 GitHub 趋势，帖子称其仅应用于隔离沙箱内的授权安全评估。防御方可据此了解自动化红队能力；该工具具有双重用途。
- **地址列表**：
  - X 原帖：https://x.com/trending_repos/status/2137881674025218090
  - GitHub：https://github.com/BitterSecurity/Decepticon

### 6. zword 与 local-memory-gateway（来源：O站 OpenOrigin）
- **zword**：面向 AI Agent 的 Rust 二进制分析与反编译工具，支持 MCP，Apache-2.0 许可；帖子介绍其会为分析结果附上原始字节证据，可用于批量分析样本。性能数据来自项目介绍。
  - GitHub：https://github.com/sai2fast/zword
  - 文章：https://openorigin.link/msg?id=2920
- **local-memory-gateway**：让多个 Agent 客户端共享本地离线记忆库的小型网关。默认只暴露少量工具（多数为只读），HTTP 仅监听回环地址并拒绝带 Origin 的浏览器请求；HTTP 本身无身份验证，只适合本机单用户。
  - GitHub：https://github.com/jingzejingjiang/local-memory-gateway
  - 文章：https://openorigin.link/msg?id=2905

### 7. 其他来源过筛结果
- XFeed 开源：换浏览器 UA 并加 Referer 后仍为 Cloudflare 403，未能采集，不计入条目。
- 资源雷达：首次直连及代理失败，重试时直连成功；快照 50 条，过筛高信号 0 条。
- APP喵：本窗口新增 0 条，高信号 0 条。
- O站 OpenOrigin：合并后新帖 59 条，过筛高信号 2 条（见上）。

---

## APT / Malware 分析

### 1. Ansible Galaxy 遭零日入侵，Red Hat 下线公共仓库（来源：X）
- **说明**：多条 X 帖引用 Lava 的研究称，攻击者于 2026-12-07 利用 Ansible Galaxy 零日漏洞入侵生产服务器，上传了 6 个恶意集合（14 个版本），并从公开导入日志中暴露云凭据、数据库凭据及 GitHub OAuth 令牌等。事件 12-26 被发现后，Red Hat 下线该公共 registry。
- **防御建议**：审计 12 月 7 日以来从 Galaxy 下载的集合及版本，核对校验和；轮换相关 GitHub、Ansible Galaxy 与自动化平台凭据，检查自动化流水线的异常执行。
- **地址列表**：
  - X 原帖：https://x.com/UpwindMDR/status/2137907564754903428 ； https://x.com/nas91110/status/2137972555227209927
  - 文章：https://lava.security/blog/ansible-galaxy-zero-day-breach ； https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/ ； https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041

### 2. Google 确认独立测试环境遭入侵，两个 Gemini 4 模型代码被窃（来源：X / LWiS / AI/TLDR）
- **说明**：Google 确认 2026-12-24 至 25 日，攻击者未经授权访问一个独立的云测试环境，复制了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个模型的代码。X 汇总称入侵涉及员工凭据，攻击者身份未知。
- **防御建议**：审查开发与测试环境中的员工凭据使用情况，排查异常代码拉取。
- **地址列表**：
  - X 原帖：https://x.com/H4ckmanac/status/2137929684981518603 ； https://x.com/Dinosn/status/2137928692298924093
  - 文章：https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/ ； https://ai-tldr.dev/releases/google-gemini-4-testing-environment-intrusion/（链接核验：403，换 UA + Referer 重试仍受限，保留）

### 3. Acronis：Cinnabar Starling 活动第二部分（来源：X）
- **说明**：Acronis TRU 在此前披露 Cinnabar Starling 针对中美政策相关组织的 AI 辅助入侵活动后，发布第二部分，分析从同一中转服务器恢复的另一条漏洞研究流程。X 帖称该组织还曾使用 Xalgorix 与 CSAI 针对美国实体开展四个月活动，并建立针对开源软件的漏洞发现流程。
- **地址列表**：
  - X 原帖：https://x.com/ElementalX2/status/2137909271740502339
  - 文章：https://www.acronis.com/en/tru/posts/cinnabar-starling-part-2-inside-an-ai-assisted-vulnerability-exploitation-pipeline/

### 4. 编码 Agent 技能目录出现恶意技能，PromptIntel 发布年度报告（来源：X）
- **说明**：X 帖称攻击者通过 Vercel 的 AI 编码 Agent 技能目录分发热门技能的恶意副本，诱导编码 Agent 执行脚本。SecurityBreakAI 的 PromptIntel 2026 报告也表示，其追踪范围已从对抗性提示扩展到恶意技能、MCP 配置和 Agent 文件，其中一个帖子称收集了 1,482 个 Agent 相关文件。
- **防御建议**：安装第三方技能和 MCP 配置前进行审查并固定版本；限制 Agent 的命令执行与凭据访问。
- **地址列表**：
  - X 原帖：https://x.com/jarkafterdark/status/2137823456733409405 ； https://x.com/fr0gger_/status/2138008705610432711
  - 文章：https://github.com/vercel-labs/skills/issues/3088

### 5. 疑似 AI 语音钓鱼服务「WallStreet」招募合作者（来源：X，未经独立核实）
- **说明**：Dark Web Informer 称，一名使用 vodkinet 名称的行为者正在为针对企业员工的 AI 语音钓鱼服务招募合作者，该服务结合自动电话、Warden Bot 僵尸网络和诱导用户执行命令的钓鱼页面。建议企业要求员工通过独立渠道核实异常电话请求，并监控办公终端异常启动脚本解释器。
- **地址列表**：
  - X 原帖：https://x.com/DarkWebInformer/status/2137971330947428772

### 6. Ivanti ITSM 事件：供应商云中的 Entra 客户端密钥被盗（来源：X）
- **说明**：Powerstacks 文章讨论 Ivanti ITSM 事件：攻击者从供应商云窃取 Entra 客户端密钥，使用仅应用身份令牌绕过 MFA，并在数分钟内枚举 Intune 设备和应用。建议审查第三方应用权限，优先使用托管身份并监控应用身份的异常访问。
- **地址列表**：
  - X 原帖：https://x.com/jmoreau7679/status/2137833191318626471
  - 文章：https://powerstacks.com/blog/ivanti-itsm-breach-intune-credential-architecture-powerstacks-app-store/

### 7. 勒索与泄露声称（均未经独立核实）
- Wasp 勒索团伙将葡萄牙中部地区协调与发展委员会 CCDRC 列入泄露站点：https://x.com/DailyDarkWeb/status/2137928565630882043
- 卖家 Marlin_T 声称出售秘鲁 Banco de Crédito del Perú 客户数据库，未提供样本，BCP 未确认：https://x.com/DailyDarkWeb/status/2137929955547738487
- 威胁行为者声称泄露约 270 万条土耳其医疗从业人员记录：https://x.com/hackingspace/status/2137993235553522150

---

## SecureFlow 信息流精选

本日 SecureFlow all、community（7 源中 6 个活跃源）与 blog（12 源中 11 个活跃源）全部拉取完成。本时间窗口内未见过的新增条目为 **3** 条，均属 BugBounty；另有 1 条 48 小时内条目已在上一期报道，未重复收录。

### community
- 本日无显著更新。

### blog
- 本日无显著更新（已按 7 天范围检查）。

### BugBounty
- **HackerOne / OpenMage（高危）**：客户 API 向只读角色返回密码重置令牌等敏感字段，可能导致客户账户接管；报告状态为已解决。建议 API 使用字段白名单，避免向集成账户返回认证相关属性。
  - 原文链接：https://hackerone.com/reports/4180229
- **HackerOne / OpenMage（高危）**：CMS 小部件类型未校验，仅有小部件管理权限的管理员可在前台放置任意页面块，暴露新闻订阅者信息；报告状态为已解决。建议限制可实例化的组件类型。
  - 原文链接：https://hackerone.com/reports/4162087
- **HackerOne**：公开报告披露 IBM 域名上的反射型 XSS。
  - 原文链接：https://hackerone.com/reports/4223573

---

## AI/TLDR 动态

本窗口 AI/TLDR 订阅源新增 **9** 条（其中 security 类 **2** 条，含低信号 showcase 1 条），并入 Latent Space AI News **1** 条和量子位 **2** 条，共 **12** 条；另交叉列出 **2** 条蓝点网文章中的 AI 安全内容。AI 安全方面，Google 确认两个 Gemini 4 模型代码从测试环境泄露，Anthropic 关闭并移除了未公开的 Claude 设备信息收集模块。工具与模型方面，Sand.ai 开源视频模型 MAGI-2，OpenCode 发布 2.7.0，多个小型本地模型与语音工具也有更新。

### 安全（优先）
- **【安全】Google Gemini 4 模型代码泄露**：攻击者从独立测试环境复制了两个 Gemini 4 模型的代码，详见「APT / Malware 分析」。
  - AI/TLDR：https://ai-tldr.dev/releases/google-gemini-4-testing-environment-intrusion/（链接核验：403，换 UA + Referer 重试仍受限，保留）
  - 文章：https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/
- **【安全】Anthropic 关闭 Claude 未公开的设备信息收集模块（来源：pwn.watch / 蓝点网 / Latent Space）**：Anthropic 表示这是 12 月 15–27 日的反欺诈测试，影响少于 10% 的部分个人账户，并承认收集范围超出必要。模块已关闭，桌面版 20.3155.2（稳定版）等移除了相关代码，移动端尚待移除；Anthropic 承诺删除已收集数据。
  - 厂商公告：https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
  - 文章：https://pwn.watch/i/anthropic-claude-desktop-umber-finch-scanner-dec-2026 ； https://www.landian.news/archives/156730.html ； https://latent.space/p/ainews-declaude/（链接核验：直连失败，经出站代理 200）
- **【安全】#DeClaude：科研人员质疑 Claude 使用未公开想法**：AI/TLDR 指出，目前相关指控主要基于怀疑，尚无确凿证据。量子位另报道了 AlphaFold2 论文合著者 Martin Steinegger 对 Anthropic 的不满，属于争议报道。
  - AI/TLDR：https://ai-tldr.dev/releases/anthropic-declaude-research-theft-claims/（链接核验：403，换 UA + Referer 重试仍受限，保留）
  - 文章（来源：量子位）：https://www.qbitai.com/2026/12/520049.html
- **（来源：蓝点网）Google 为 Gemini 增加密码分析限制**：限制涉及削弱广泛使用密码算法的请求，Google 称防御性安全、教学和数学证明不受影响，并承认可能存在误拦截。此为上期相关事件的中文报道。
  - 文章：https://www.landian.news/archives/156722.html（链接核验：直连失败，经出站代理 200）

### 模型
- **（来源：量子位）Sand.ai 开源 MAGI-2**：开放基础模型权重和推理代码，支持多模态参考及音画同步生成。
  - 文章：https://www.qbitai.com/2026/12/520025.html
- **Marlin-4B**：2.6 GB 的开源小模型，通过循环 KV 记忆面向笔记本电脑运行。
  - AI/TLDR：https://ai-tldr.dev/releases/simeronai-marlin-4b/（链接核验：403，换 UA + Referer 重试仍受限，保留）

### 工具与开源仓库
- **OpenCode 2.7.0**：Code Mode 脚本可调用 OpenCode API 和网络请求，并保持子 Agent 与后台任务同步。
  - AI/TLDR：https://ai-tldr.dev/releases/anomalyco-opencode-2-7-0/（链接核验：403，换 UA + Referer 重试仍受限，保留）
- **Blood 0.0.26**：OpenCode 团队推出的面向 AI Agent 的编程语言，强调快速检查和可重放测试。
  - AI/TLDR：https://ai-tldr.dev/releases/anomalyco-blood-0-0-26/（链接核验：403，换 UA + Referer 重试仍受限，保留）
- **Kanti TTS**：用纯 C 实现的英语语音合成，体积 254 KB。
  - AI/TLDR：https://ai-tldr.dev/releases/kantiai-kanti-tts/（链接核验：403，换 UA + Referer 重试仍受限，保留）
- **Claymation 1.5**：three.js 的黏土定格动画工具，附带编码 Agent 技能。
  - AI/TLDR：https://ai-tldr.dev/releases/fournarin-claymation-1-5/（链接核验：403，换 UA + Referer 重试仍受限，保留）

### 论文与研究
- 本日无显著更新。

### 行业动态
- **（来源：Latent Space）#DeClaude 简报**：汇总开发者对 Anthropic 不满情绪升温的背景，重点讨论 Claude Desktop 设备检查模块被披露及其隐私影响。
  - 文章：https://latent.space/p/ainews-declaude/
- **DeepSeek 工程师刘盛舆年终文章**：讨论 AI 对内核工程工作的影响。
  - AI/TLDR：https://ai-tldr.dev/releases/fred-gao-inside-mind-deepseek-engineer/（链接核验：403，换 UA + Referer 重试仍受限，保留）
- 另有 AI/TLDR showcase 类 1 条（匿名上传的 Lean 数学证明），按低信号只计数：https://ai-tldr.dev/releases/constantterm-gln-langlands-lean-proof/（链接核验：403，换 UA + Referer 重试仍受限，保留）

---

## Agent 用例动态

本日无显著更新。https://agentusecases.ai/feed.xml 返回 200，共 60 条，最新一条发布于 2026-12-07 09:00 UTC，本窗口新增 **0** 条。

作为交叉补充，本期其他来源出现了两项 Agent 开发动态：X 用户分享用 Agent 辅助分析恶意样本的工具示例，O站分享多个 Agent 共享本地记忆的网关。这些不计入 Agent Use Cases 订阅源条数。
- https://x.com/eversinc33/status/2138035061140189217
- https://openorigin.link/msg?id=2905

---

## 地址／IoC 汇总

未见公开 IoC。本期已核验条目中未发现可原样抄录的 C2 地址、恶意 IP、恶意域名、钱包或样本哈希；勒索帖中出现的域名属于受害方，未列为 IoC。蜜罐项目分享了 IoT 威胁情报数据集，详见 https://github.com/BushidoUK/BushidoToken-Threat-Intel/tree/main 。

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

## CVE 利用监控（2026-12-29 加入，并入「CVE / POC / 漏洞」，不单独成节）
- 用户要求从 Exploit-DB、Packet Storm、Metasploit、Nuclei Templates、PoC-in-GitHub、trickest/cve、Vulners、Sploitus、ARVO、Vul4J 同步信息。只记录 CVE 编号、受影响产品／版本、可用性信号、发布或收录日期、官方补丁／缓解。不写利用代码、payload、模板正文、模块源码或复现步骤；不下载 exploit 原文、Docker 镜像或数据集 PoC。引用目录页、索引文件、提交页或条目页，不把 PoC 仓库当作展开链接。
- 与 X、KEV、pwn.watch、ExploitGrid、nday.land 同一 CVE 合并。窗口约 24 小时，慢源可放宽到约 48 小时。窗口内高信号 0 条不算失败。只有请求失败或缺少必需 API 密钥才记采集失败。不绕过 proof-of-work、Cloudflare 挑战或付费 API。
- 去重键：edb:{exploit id}；ps:{文件id}（没有则 ps:{CVE编号}）；msf:{模块路径}；nuc:{模板路径}；pocgh:{CVE编号}；tck:{CVE编号}；vln:{条目路径}；spl:{guid}；arvo:{发布标签}；vul4j:{vul_id}。与既有前缀不冲突。
- Exploit-DB：RSS https://www.exploit-db.com/rss.xml （2026-12-29 直连与代理 200；lastBuildDate 为当天，但最新条目 pubDate 停在 2026-11-11，id 52705）。GitLab 镜像提交 https://gitlab.com/api/v4/projects/exploit-database%2Fexploitdb/repository/commits?per_page=20 与 CSV https://gitlab.com/exploit-database/exploitdb/-/raw/main/files_exploits.csv 均为 200。当天「DB: 2026-12-29」提交很频繁，但是旧条目描述改写。新收录看 CSV 的 date_added／date_published 或 RSS pubDate；最新 date_added 为 2026-11-11。条目页 https://www.exploit-db.com/exploits/{exploit id} 。
- Packet Storm：现站 https://packetstorm.news/ ，首页直连与代理 200，但只有趋势与统计。帮助页 https://packetstorm.news/help/view/31 写明 RSS 已于 2025-10-23 停用，程序化访问改为付费 API，不调用。文件列表 https://packetstorm.news/files/latest/1 与 exploit 标签被重定向到 /_pow proof-of-work；https://rss.packetstormsecurity.com/files/tags/exploit/ 证书主机名不匹配。不解题、不绕过。文件列表不可读时记「不可公开采集」，不要记成 0 条新利用。
- Metasploit：https://github.com/rapid7/metasploit-framework/commits/master.atom 与 releases.atom 直连与代理 200。最新提交 2026-12-29T01:15:31Z；最新发布 6.5.15（2026-12-16）。新增模块看 API commits?path=modules/exploits 与 path=modules/auxiliary 的 status=added。修改已有模块只计数。
- Nuclei Templates：https://github.com/projectdiscovery/nuclei-templates/commits/main.atom 直连与代理 200，最新 2026-12-29T05:36:20Z。每日新增优先读 https://raw.githubusercontent.com/projectdiscovery/nuclei-templates/main/.new-additions 。只保留含 CVE 的新增检测模板。releases.atom 最新 v10.5.5（2026-12-27），不能代替每日新增。
- PoC-in-GitHub：https://github.com/nomi-sec/PoC-in-GitHub/commits/master.atom 200；main.atom 404。最新数据提交 2026-12-29T07:56:30Z。contents/2026 最多约 1000 条且按文件名排序，不能用来找最新。看窗口内 Auto Update 提交里 status=added 的 {年}/CVE-….json。索引页 https://github.com/nomi-sec/PoC-in-GitHub/blob/master/{年}/{CVE编号}.json 。不转写其中的 PoC 仓库地址。
- trickest/cve：https://github.com/trickest/cve/commits/main.atom 200；master.atom 404。约每天 UTC 16:00 更新，探测时最新 2026-12-28T16:06:38Z。新增 md 经常写「No PoCs found on GitHub currently.」，不算已有公开 PoC。公开 PoC 信号看修改文件中新出现的 GitHub 参考。索引页 https://github.com/trickest/cve/blob/main/{年}/{CVE编号}.md 。
- Vulners：公开 RSS https://vulners.com/rss.xml 直连与代理 200，50 条，探测时跨度约 1.5 小时。只把 category 含 exploit 的条目当作利用信号。带 query 的 RSS 要求 x-api-key；/api/v3/search/lucene/ 与 exploit 搜索页 403，加 Referer 仍 403。无密钥不调用。
- Sploitus：公开 RSS https://sploitus.com/rss 直连与代理 200，30 条，探测时约 10 小时。robots.txt 禁止 /search；搜索 GET 返回 405。API 需 Bearer 密钥，不调用。引用时标来源 Sploitus 并链接条目页。
- ARVO：https://github.com/n132/ARVO 与 https://github.com/n132/ARVO-Meta 。releases 最新 v3.0.0（2026-12-14）。dev 分支 2026-12-28 的提交是构建修补，不算新漏洞收录。Hugging Face https://huggingface.co/datasets/n132n132/ARVO lastModified 2026-10-16。基准数据集，窗口内无新发布记 0。
- Vul4J：https://github.com/tuhh-softsec/vul4j/commits/main.atom 200；master.atom 404；releases.atom 为空。数据集 dataset/vul4j_dataset.csv 共 129 行，CVE 年份 2013–2021。最新提交 2026-10-27，属基准维护。窗口内无新收录记 0。

---

## 来源搜索 URL

- **X 只读采集**（公开 X 只读 search_posts_all + 用户 X 插件只读 get_lists_posts；735 条唯一帖，窗口内且不在 seen_ids 的 658 条）：
  - Latest CVE/POC/exploit/0day：(CVE OR POC OR exploit OR 0day) -is:retweet — 3 页 75 条，2026-12-29 22:43～2026-12-29 22:54 UTC
  - Latest github.com + C2/red team/nuclei：github.com (C2 OR "red team" OR nuclei) -is:retweet — 1 页 2 条，2026-12-28 23:46～2026-12-28 23:54 UTC
  - Latest 恶意软件/威胁报告：("malware analysis" OR "threat report" OR "threat actor") -is:retweet — 7 页 172 条，2026-12-29 13:17～2026-12-29 22:53 UTC
  - Relevancy CVE/PoC：(CVE OR PoC OR 0day OR "zero-day" OR "actively exploited") (patch OR advisory OR fixed OR "in the wild") -is:retweet lang:en — 2 页 50 条，2026-12-28 23:02～2026-12-29 21:07 UTC
  - Relevancy 威胁情报：("malware analysis" OR "threat report" OR "threat actor" OR ransomware OR "data breach") -is:retweet lang:en — 2 页 50 条，2026-12-28 23:01～2026-12-29 22:52 UTC
  - Relevancy 安全工具：(url:github.com OR github.com) (C2 OR "red team" OR nuclei OR "security tool" OR malware OR YARA OR Sigma) -is:retweet — 1 页 25 条，2026-12-28 23:54～2026-12-29 22:10 UTC
  - Relevancy 在野利用/KEV：("in the wild" OR KEV OR "zero-day" OR "actively exploited") (vulnerability OR CVE OR exploit) -is:retweet — 1 页 25 条，2026-12-28 23:21～2026-12-29 22:25 UTC
  - Relevancy 中文安全：(漏洞 OR 勒索 OR 恶意软件 OR 数据泄露) -is:retweet lang:zh — 1 页 25 条，2026-12-29 04:41～2026-12-29 22:16 UTC
  - 分时段补搜（前段，按互动排序筛选）：(CVE OR vulnerability OR "zero-day" OR malware OR ransomware OR breach) -is:retweet -is:reply lang:en（限定 2026-12-28 23:00～2026-12-29 07:00 UTC） — 1 页 25 条，2026-12-28 23:15～2026-12-29 06:02 UTC
  - 分时段补搜（中段，按互动排序筛选）：(CVE OR vulnerability OR "zero-day" OR malware OR ransomware OR breach) -is:retweet -is:reply lang:en（限定 2026-12-29 07:00～2026-12-29 15:00 UTC） — 1 页 25 条，2026-12-29 07:01～2026-12-29 14:48 UTC
  - 分时段补搜（后段，按互动排序筛选）：(CVE OR vulnerability OR "zero-day" OR malware OR ransomware OR breach) -is:retweet -is:reply lang:en（限定 2026-12-29 15:00～2026-12-29 22:54 UTC） — 1 页 25 条，2026-12-29 15:00～2026-12-29 22:45 UTC
  - Latest 工具补搜（url:github.com）：url:github.com (C2 OR "red team" OR nuclei) -is:retweet — 1 页 13 条，2026-12-29 06:43～2026-12-29 20:47 UTC
  - LWiS 公开 X List：https://x.com/i/lists/1239330068461244424 — 3 页 271 条，2026-12-28 14:31～2026-12-29 22:52 UTC，完整覆盖窗口。
- **SecureFlow**（主窗口新增 3 条，均来自 all；community 0 条，blog 0 条；48 小时内另有 1 条上一期已报道）：
  - all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （HTTP 200，200 条，最新 2026-12-30 00:04 UTC+8）
  - community：https://secureflow.scope-sentry.top/api/rss/category?category=community （HTTP 200；7 源中 6 个活跃源均 200，吾爱破解长期未更新跳过；新增 0 条）
  - blog：https://secureflow.scope-sentry.top/api/rss/category?category=blog （HTTP 200；12 源中 11 个活跃源均 200，微信公众号长期未更新跳过；7 天内新增 0 条）
- **pwn.watch**：https://pwn.watch/feed.xml （HTTP 200，50 条，2026-12-28 23:18～2026-12-29 15:20 UTC，本窗口新增 43 条）
- **ExploitGrid**：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （HTTP 200，返回 100 条，列表最新 2026-12-28 19:52 UTC，早于窗口起点；本窗口新增 **0** 条。48 小时内未记录的 56 条均属上一窗口，只计数）；https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （HTTP 200，10 条，期限与 CISA 一致）
- **CISA KEV**：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （HTTP 200，版本 2026.12.29，共 1,874 条，2026-12-29 新增 4 条）
- **nday.land**：https://www.nday.land/?since=48h 与 https://www.nday.land/discussed （HTTP 200；翻 2 页共 98 行；12-29 新增阶段变化 **45** 条，含 4 条 KEV、6 条 PoC、35 条补丁；置顶 10 条均早于本窗口；discussed 页 50 个 CVE；漏洞详情页换 UA + Referer 后仍 403）
- **XFeed 开源**：https://xfeed.ai/data.json （页面 https://xfeed.ai/?kind=opensource ）— 直连 **Cloudflare 403**，换浏览器 UA 并加 Referer 后仍 403，未能采集，未取得可筛选数据。
- **资源雷达**：https://fuzhang.net/Radar/rss.xml （首次直连 TLS 断开、经出站代理超时；重试时直连 HTTP 200。短滚动快照 50 条，2026-12-29 14:59～22:40 UTC，跨度约 7 小时 41 分，不代表覆盖全天；过筛高信号 **0** 条）
- **Latent Space AI News**：https://latent.space/feeds/news.xml （页面 https://latent.space/news/ ）— HTTP 200，20 条，最新 2026-12-29 06:27 UTC，本窗口新增 **1** 条
- **APP喵**：https://www.appmiu.com/feed （首页 https://www.appmiu.com/ ）— HTTP 200，12 条，2026-12-03～2026-12-14，最早一条早于窗口起点，无需翻页；新增 **0** 条、高信号 **0** 条
- **O站 OpenOrigin**：https://openorigin.link/feed.xml 与 https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12 （首页 https://openorigin.link/ ）— 10 个请求及 sitemap 均 HTTP 200，合并 309 条；最新 id 2970，按 sitemap 核对连续覆盖下限为 **id 2886**（2026-12-28 14:02 UTC，早于窗口起点）；本窗口新帖 **59** 条，高信号 **2** 条
- **蓝点网**：https://www.landian.news/feed （box 直连 HTTP/2 PROTOCOL_ERROR，经出站代理 http://127.0.0.1:8791 返回 HTTP 200；20 条，2026-12-28 01:00～2026-12-29 07:30 UTC，最早一条早于窗口起点，无需翻页；新增 **14** 条，高信号 **4** 条）
- **量子位 QbitAI**：https://www.qbitai.com/feed?v=163210888 （首页 https://www.qbitai.com/ ）— HTTP 200，10 条，2026-12-28 09:03～2026-12-29 09:43 UTC；最新一条 520070 与首页文章列表首条一致，已取得最新内容；最早一条早于窗口起点，无需翻页；新增 **7** 条，高信号 **2** 条
- **CVE 利用监控**：
  - **Exploit-DB**：https://www.exploit-db.com/rss.xml 与 https://gitlab.com/exploit-database/exploitdb/-/raw/main/files_exploits.csv （均 HTTP 200；RSS 50 条，CSV 47,182 条；新收录 **0** 条，最新 date_added 与 date_published 均为 2026-11-11；GitLab 本窗口提交为数据库更新，不计为新利用）
  - **Packet Storm**：https://packetstorm.news/ （HTTP 200）；https://packetstorm.news/files/latest/1 返回 302 到 /_pow；**Packet Storm 文件列表不可公开采集（proof-of-work；RSS 已停用）**，未绕过，不记为 0。
  - **Metasploit**：https://github.com/rapid7/metasploit-framework/commits/master.atom 、https://github.com/rapid7/metasploit-framework/releases.atom 及 https://api.github.com/repos/rapid7/metasploit-framework/commits?path=modules/exploits&per_page=10 、https://api.github.com/repos/rapid7/metasploit-framework/commits?path=modules/auxiliary&per_page=10 （均 HTTP 200；新增模块 **1** 个，CVE-2026-60004；辅助模块路径窗口内无变更）
  - **Nuclei Templates**：https://raw.githubusercontent.com/projectdiscovery/nuclei-templates/main/.new-additions （HTTP 200；7 条路径，其中 CVE 检测模板 **4** 个，非 CVE 模板 3 个只计数）；https://api.github.com/repos/projectdiscovery/nuclei-templates/commits?path=http/cves&per_page=10 （HTTP 200；另有 CVE-2026-150156 模板重命名 1 个，签名与元数据提交不计为新增）
  - **PoC-in-GitHub**：https://github.com/nomi-sec/PoC-in-GitHub/commits/master.atom （HTTP 200；窗口内 4 次 Auto Update 均取到文件列表；新增 **41** 个 CVE 索引；旧文件修改 381 次只计数）
  - **trickest/cve**：https://github.com/trickest/cve/commits/main.atom 与 https://github.com/trickest/cve/commit/c86ff72d42eba47cded84c7938edd92270ae919d （HTTP 200；12-29 16:50 UTC 一次更新，新增 74 个 CVE 文件、修改 36 个文件；核对 GitHub PoC 段后，新出现的公开 PoC 信号 **0** 条；普通 CVE 条目和其他元数据修改只计数）
  - **Vulners**：https://vulners.com/rss.xml （HTTP 200；50 条，2026-12-29 21:09:54 UTC 起，另有 1 条标为 12-30 00:00 UTC 的未来时间条目未计；窗口内 49 条，时间 2026-12-29 21:09～2026-12-29 21:23 UTC，跨度约 0 小时 13 分，未覆盖全天；category 含 exploit 的 **0** 条；未调用需要 API key 的接口）
  - **Sploitus**：https://sploitus.com/rss （HTTP 200；30 条，2026-12-29 12:41～21:01 UTC，跨度约 8 小时 20 分，未覆盖全天；带完整 CVE 编号 **11** 条，涉及 **9** 个 CVE，其余无 CVE 工具或主机越狱条目只计数）
  - **ARVO**：https://github.com/n132/ARVO/releases.atom 、https://github.com/n132/ARVO-Meta/releases.atom 、https://github.com/n132/ARVO/commits/main.atom 、https://github.com/n132/ARVO-Meta/commits/main.atom 、https://github.com/n132/ARVO/commits/dev.atom （均 HTTP 200；新发布 **0** 条；main 分支窗口内提交为构建维护）
  - **Vul4J**：https://github.com/tuhh-softsec/vul4j/commits/main.atom 、https://github.com/tuhh-softsec/vul4j/releases.atom 、https://raw.githubusercontent.com/tuhh-softsec/Vul4J/main/dataset/vul4j_dataset.csv （均 HTTP 200；新收录 **0** 条；数据集 129 条，最新提交 2026-10-27）
- **AI/TLDR**：https://ai-tldr.dev/feed.xml （HTTP 200，50 条，本窗口新增 **9** 条，其中 security 类 **2** 条）
- **Agent Use Cases**：https://agentusecases.ai/feed.xml （HTTP 200，60 条，最新 2026-12-07 09:00 UTC，本窗口新增 **0** 条）
- **阮一峰周刊**：本日为星期二，不加周刊节。
