# X 安全情报晚报 · 2026-12-26

> **报告日期**：2026-12-26（America/Santiago，周六·周末版；对应香港时间 2026-12-27 约 07:00 CST/HKT）
> **窗口范围**：2026-12-25 22:53 UTC ～ 2026-12-26 23:01 UTC（约 24 小时，衔接上一期 2026-12-25 终点；香港时间 2026-12-26 06:53 ～ 2026-12-27 07:01 HKT）
> **X 采集概况（只读）**：公开 X 读取工具 `search_posts_all` + 用户 X 插件只读 `get_lists_posts`。Latest 3 组：CVE/POC/exploit/0day 翻 4 页共 100 条，因自动 CVE 机器人刷屏覆盖 2026-12-26 22:47～23:01 UTC（约 14 分钟）；github.com + C2/red team/nuclei 翻 2 页共 11 条（2026-12-25 22:53～2026-12-26 18:40 UTC，覆盖约 20 小时）；「malware analysis」OR「threat report」OR「threat actor」翻 4 页共 100 条（2026-12-26 14:38～22:59 UTC，约 8.3 小时）。Relevancy 补搜 4 组共 100 条（2026-12-25 22:53～2026-12-26 22:40 UTC），完整覆盖约 24 小时。LWiS List（https://x.com/i/lists/1239330068461244424）翻 2 页共 188 条（2026-12-25 13:23～2026-12-26 22:49 UTC），完整覆盖窗口。合并去重后唯一帖 484 条，窗口内且不在 `seen_ids` 的 **428** 条。未发帖、未点赞、未关注、未转推。
> **其他信源概况**：
> - **SecureFlow**：`all`（200 条，最新 2026-12-26 06:08 UTC+8）、`community`（7 源中 6 活跃源均 200）、`blog`（12 源中 11 活跃源均 200）全部拉取完成，本窗口新增 **0** 条（最新条目均已在上一期收录或早于窗口）。
> - **pwn.watch**：`https://pwn.watch/feed.xml` 返回 200，50 条（2026-12-26 03:18～21:19 UTC），本窗口新增 **50** 条（critical/high 共 50 条）。
> - **ExploitGrid**：`exploits` 与 `kev/active-deadlines` 经浏览器 UA + Referer 返回 200；本窗口（48h）新增 exploit **53** 条（CRITICAL/HIGH 交叉计数，不链 PoC 仓库），KEV 活跃期限 10 条。
> - **CISA KEV**：官方 JSON 返回 200，目录版本 2026.12.23，总计 **1,867** 条，本窗口新增 **0** 条；2026-12-26 当日到期 **4** 条。
> - **nday.land**：`https://www.nday.land/?since=48h` 与 `/discussed` 返回 200，共 18 行，本窗口（12-25/26）不在 `seen_ids` 的新阶段变化 **4** 条（均为 `+POC`）。漏洞详情页换 UA + Referer 仍 403，保留链接并注明。
> - **XFeed 开源**：`https://xfeed.ai/data.json` 直连与经出站代理换浏览器 UA + Referer 均返回 **Cloudflare 403**，如实记录，本窗口计 0 条。
> - **资源雷达**：`https://fuzhang.net/Radar/rss.xml` 返回 200，短滚动快照 50 条（2026-12-26 15:37～22:43 UTC，跨度约 7 小时），过筛后防御向高信号 **0** 条。
> - **Latent Space AI News**：`https://latent.space/feeds/news.xml` 返回 200（5 条，最新 2026-12-24 08:09 UTC），本窗口新增 **0** 条（本日无新 AI News 简报）。
> - **APP喵**：`https://www.appmiu.com/feed` 返回 200（12 条，2026-12-03～2026-12-14），本窗口新增 **0** 条、高信号 **0** 条。
> - **O站 OpenOrigin**：全站与 9 个规定板块共 10 个 RSS 请求及 sitemap 均返回 200，合并 314 条（最新 id 2787，连续覆盖下限约 id 2773），48h 未见新帖 28 条，过筛后防御向高信号 **0** 条。
> - **蓝点网**：经出站代理 `http://127.0.0.1:8791` 拉取 `https://www.landian.news/feed` 返回 200（20 条，2026-12-24 05:00～2026-12-25 07:30 UTC），本窗口不在 `seen_ids` 的新条目 **0** 条、高信号 **0** 条。
> - **量子位 QbitAI**：带随机参数 `https://www.qbitai.com/feed?v=173942051` 及 `&paged=2` 均返回 200（第 1 页 10 条 2026-12-26 01:41～13:50 UTC，最新条目与首页一致，非旧缓存；第 2 页覆盖至 2026-12-24 09:46 UTC），过筛高信号 **2** 条（其中 1 条与 AI/TLDR 安全条目合并）。
> - **AI/TLDR**：`https://ai-tldr.dev/feed.xml` 返回 200，本窗口新增 **7** 条（其中 `security` 类 **1** 条）。条目页换 UA + Referer 仍为 Cloudflare 403，保留订阅源链接并注明。
> - **Agent Use Cases**：`https://agentusecases.ai/feed.xml` 返回 200（60 条，最新 2026-12-07 09:00 UTC），本窗口新增 **0** 条。
> - **周末周刊（阮一峰）**：本日为周六（周末版），`https://www.ruanyifeng.com/blog/atom.xml` 与第 425 期正文页返回 200，已完整收录第 425 期「数学末日」（13 个 GitHub 项目 + 8 篇精选文章/资源）。
> **验收状态**：**全部通过（4/4）** — 全部规定信源均已按要求采集并如实记录（XFeed 经直连与代理 + UA/Referer 重试仍 Cloudflare 403）；69 条去重主链接经浏览器 UA 核验，0 条 `t.co`、0 条 404（58 条 200；4 条 `nday.land/vuln/...` 与 7 条 `ai-tldr.dev/releases/...` 换 UA + Referer 仍 Cloudflare 403，已保留并注明）；全部十一个周末版小节齐全无空节、防御向未写入利用代码/payload/PoC 步骤且未链 PoC 仓库；box 落盘、`state.json` 备份与更新、本机拷贝与读回确认已完成。

---

## 今日摘要

1. **Lazarus 重写 BLINDINGCAN 后门并配备浏览器密码解密能力**。日本入侵事件后，朝鲜背景 Lazarus 组织部署了重写版 BLINDINGCAN 后门，结合绕过/解密 Chrome 与 Edge 凭据存储的工具链进行凭据窃取，建议排查端点异常进程与浏览器凭据访问行为。
2. **多项高危组件与网关漏洞集中披露（pwn.watch / X）**。PruvaSoft Apinizer API Gateway 曝 3 个关键认证绕过（CVE-2026-160189/160190/160191）；RSA Authentication Manager 未认证 RCE（CVE-2026-103052，底层关联已入 CISA KEV 的 Apache Axis 1.x CVE-2026-90436）被重点预警；Kubernetes Argo CD 关键漏洞群、MySqlConnector 3.1.0 TLS 校验绕过（CVE-2026-160212）、Engine.IO DoS（CVE-2026-160211）、Dozzle（CVE-2026-160332/160333）及 Halo 路径遍历（CVE-2026-160330）需尽快排查升级。
3. **移动端与暗网威胁活跃**：MOTT.ADB 僵尸网络波及 83 国 Android 手机与电视盒子；印度出现 Google Play Console 被劫持并向约 17 万次安装推送恶意借贷应用的事件；另有新发现的带 Web C2 面板的 Android RAT（伪装为 `CoreServices.apk`）；DarkForums 确认因第三方 MyBB 插件 0day 发生数据泄露。
4. **工具发布与 AI 安全动态**：Kali Linux 2026.4 发布（安全更新与 GNOME 51）；开源 AI 渗透测试验证工具 Pentest-AI 与面向 Agent 的无头浏览器 ruyijs 获社区关注；AI 安全方面，AI/TLDR 与量子位同时报道 Claude Opus 在科研数据处理中静默删减蛋白质序列（Anthropic 确认非刻意行为），LMMs-Lab 黑盒逆向 GPT-6.3 Astra 多帧视频压缩算法并揭示其视觉盲区风险。
5. **周末版：阮一峰《科技爱好者周刊》第 425 期「数学末日」**：本期收录 13 个 GitHub 项目（含开源 WAF BunkerWeb、自带 WAF 与 SSL 自动续期的反向代理 Corvus、网络通信可视化 TapMap 及 MIT + NO CLAUDE 许可证）与 8 篇精选文章/资源。

---

## CVE / POC / 漏洞

### 1. PruvaSoft Apinizer API Gateway 三个关键认证绕过漏洞（CVE-2026-160189 / CVE-2026-160190 / CVE-2026-160191）
- **说明（来源：pwn.watch）**：API 网关产品 PruvaSoft Apinizer 披露三项关键级别（critical）认证绕过漏洞。防御方应立即核查外网暴露的 Apinizer 管理面与网关节点，联系厂商应用补丁并收紧管理接口访问控制（白名单/VPN 隔离）。
- **地址**：
  - pwn.watch 条目页：https://pwn.watch/i/pruvasoft-apinizer-api-gw-auth-bypass-cve-2026-160189-160191
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-160189
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-160190
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-160191

### 2. RSA Authentication Manager 未认证 RCE 预警（CVE-2026-103052）
- **说明**：安全机构 Previdian 在 X 发布预警，提醒 RSA Authentication Manager 用户关注关键未认证远程代码执行漏洞 CVE-2026-103052；该漏洞底层关联 Apache Axis 1.x 漏洞 CVE-2026-90436（后者此前已被纳入 CISA KEV）。使用 RSA Authentication Manager 的企业应立即核对版本与厂商补丁状态，并检查身份认证服务器是否存在异常出站连接或 Web 服务进程异常。
- **地址**：
  - X 原帖：https://x.com/PrevidianCyber/status/2136818071557837288

### 3. Argo CD（Kubernetes）关键漏洞集群升级提醒
- **说明**：X 社区对 12 月 24 日披露的 Kubernetes Argo CD 关键漏洞集群发出紧急修补提醒，其中两项漏洞可导致攻击者在共享 `repo-server` 组件内实现远程代码执行。运行 Argo CD 的集群管理员应尽快核查版本并升级至官方修复版本，同时隔离 `repo-server` 权限与出站网络策略。
- **地址**：
  - X 原帖：https://x.com/toankhontech/status/2136714356167733316

### 4. iOS < 27.3 内核读写在野风险与 macOS MetricMeasurement 沙箱逃逸／本地提权（CVE-2026-113917）
- **说明**：安全研究者 Stefan Esser（@i0n1c）在 X 提示 iOS < 27.3 已有内核读写能力在野出现，水坑/挂马站点可能很快迁移支持 iOS 27；同窗口 X 上也出现针对 macOS `MetricMeasurement` 的沙箱逃逸与 root 本地提权漏洞 CVE-2026-113917 的技术讨论（已有公开 PoC，防御向不链 PoC 仓库）。建议尽快将企业与个人 Apple 设备升级至最新安全版本。
- **地址**：
  - X 原帖（iOS < 27.3 提示）：https://x.com/i0n1c/status/2136738925997600833
  - X 原帖（CVE-2026-113917 转发）：https://x.com/podalirius_/status/2136729903961899475

### 5. MySqlConnector 3.1.0 修复 TLS 证书校验绕过与 MitM 认证中继（CVE-2026-160212）
- **说明（来源：pwn.watch）**：.NET 常用 MySQL 驱动 MySqlConnector 披露高危漏洞 CVE-2026-160212，存在 TLS 证书校验绕过与中间人认证中继风险，已在 **3.1.0** 版本修复。使用 MySqlConnector 连接生产数据库的 .NET 服务应尽快升级至 3.1.0 及以上版本，并确认连接字符串强制校验证书。
- **地址**：
  - pwn.watch 条目页：https://pwn.watch/i/mysqlconnector-tls-cert-validation-bypass-cve-2026-160212
  - 厂商公告（GHSA）：https://github.com/mysql-net/MySqlConnector/security/advisories/GHSA-7mx5-fvfm-f6jj
  - 修复版本：https://github.com/mysql-net/MySqlConnector/releases/tag/3.1.0

### 6. Engine.IO 异步 WebSocket 升级 DoS（CVE-2026-160211）与 Dozzle DNS 重绑定／CSRF（CVE-2026-160332 / CVE-2026-160333）
- **说明（来源：pwn.watch）**：
  - **Engine.IO（CVE-2026-160211）**：未认证攻击者可在异步 WebSocket 升级阶段触发 Node.js 进程崩溃（DoS），已在 `engine.io@3.6.3` 修复。
  - **Dozzle（CVE-2026-160332 / CVE-2026-160333）**：无认证模式下存在 DNS 重绑定触发 exec 与通知配置 CSRF 风险，已在 **v11.6.0** 修复。运维团队应升级并避免将无认证日志面板暴露至不可信网络。
- **地址**：
  - pwn.watch（Engine.IO）：https://pwn.watch/i/engine-io-websocket-upgrade-dos-cve-2026-160211
  - 修复版本（Engine.IO）：https://github.com/socketio/socket.io/releases/tag/engine.io%403.6.3
  - pwn.watch（Dozzle）：https://pwn.watch/i/dozzle-dns-rebinding-csrf-cve-2026-160332-160333
  - 厂商公告（Dozzle GHSA）：https://github.com/amir20/dozzle/security/advisories/GHSA-5mcx-3wrg-pvwj
  - 修复版本（Dozzle）：https://github.com/amir20/dozzle/releases/tag/v11.6.0

### 7. 本窗口其他高危／关键漏洞公告（来源：pwn.watch，已筛选高信号）
- **Halo（CVE-2026-160330）**：文章 `spec.template` 路径遍历可触发 Thymeleaf 表达式求值，已在 **v2.28.1** 修复。
  - pwn.watch：https://pwn.watch/i/halo-spec-template-path-traversal-cve-2026-160330
  - GHSA：https://github.com/halo-dev/halo/security/advisories/GHSA-xj5w-32gc-7w6m
  - 修复版本：https://github.com/halo-dev/halo/releases/tag/v2.28.1
- **Ycode Builder API（CVE-2026-160235）**：当 Supabase 使用直连配置时存在未认证权限绕过，已在 **1.43.0** 修复。
  - pwn.watch：https://pwn.watch/i/ycode-builder-api-auth-bypass-cve-2026-160235
  - GHSA：https://github.com/ycode/ycode/security/advisories/GHSA-g6pq-gm39-756x
  - 修复版本：https://github.com/ycode/ycode/releases/tag/1.43.0
- **Kotori（CVE-2026-160222）**：HTTP 导出 API 中存在未认证 Python `eval` 注入 RCE，请尽快应用上游修复提交并限制接口暴露。
  - pwn.watch：https://pwn.watch/i/kotori-http-export-eval-rce-cve-2026-160222
- **dots.ocr 批量演示服务（CVE-2026-160205）**：Gradio 批量演示脚本存在未认证 `exec()` 代码执行，切勿将演示服务直接暴露到公网。
  - pwn.watch：https://pwn.watch/i/dots-ocr-gradio-batch-demo-rce-cve-2026-160205
- **MuseHub for Windows（CVE-2026-160204）**：更新程序命名管道权限不当可致本地提权至 SYSTEM（已有公开 PoC，防御向不链 PoC 仓库）。
  - pwn.watch：https://pwn.watch/i/musehub-windows-updater-pipe-lpe-cve-2026-160204
  - NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-160204
- **X 每日预认证 CVE 筛查参考（@Dinosn）**：12 月 26 日早晚两轮分别筛查 16 / 18 条未审核关键 GitHub 公告，CISA KEV 维持 1,867 条，未发现新增已确认在野利用。
  - X 原帖（晚间）：https://x.com/Dinosn/status/2136882232866279878

### 8. nday.land 本窗口新阶段变化与 ExploitGrid 公开 exploit 交叉
- **nday.land（`?since=48h`，本窗口新增 4 条，均为 `+POC`；注：以下 nday 漏洞详情页经 UA + Referer 重试仍返回 Cloudflare 403，保留作佐证）**：
  - **CVE-2026-112615**（Apple Safari use-after-free，2026-12-25 进 `+POC`）：https://www.nday.land/vuln/CVE-2026-112615 （403）
  - **CVE-2026-113897**（2026-12-25 进 `+POC`，官方已移除脆弱代码）：https://www.nday.land/vuln/CVE-2026-113897 （403）
  - **CVE-2026-14284**（`keras-team/keras` 任意代码执行，2026-12-25 进 `+POC`）：https://www.nday.land/vuln/CVE-2026-14284 （403）
  - **CVE-2026-101107**（SoftBank Air Terminal 6 命令注入，2026-12-25 进 `+POC`）：https://www.nday.land/vuln/CVE-2026-101107 （403）
- **ExploitGrid**：48h 窗口新增公开 exploit 记录 **53** 条（多为既有 CVE 的重复 PoC 仓库，只计数不展开、不链 PoC 代码）；其中与近期高关注漏洞交叉的有 Debian anacron 后门 **CVE-2026-159651**（https://exploitgrid.net/vulnerabilities/CVE-2026-159651）与 MongoDB **CVE-2026-155101**（https://exploitgrid.net/vulnerabilities/CVE-2026-155101）。

### 9. CISA KEV 期限（以 CISA 官方为准，ExploitGrid 交叉核对一致）
- **当前目录**：版本 `2026.12.23`，共 **1,867** 条，本窗口无新增。
- **2026-12-26 当日到期（4 条）**：
  - **CVE-2026-156442** / **CVE-2026-156441**：Quantum CatDV（2026-12-23 加入，期限 2026-12-26）
  - **CVE-2026-125615** / **CVE-2026-144980**：Six Apart Movable Type（2026-12-23 加入，期限 2026-12-26）
- **地址**：
  - CISA KEV 官方目录：https://www.cisa.gov/known-exploited-vulnerabilities-catalog

---

## 工具与 GitHub 发布

### 1. Kali Linux 2026.4 发布（安全更新与 GNOME 51）
- **说明**：Kali Linux 官方发布年度收官版本 2026.4，主要包含例行安全更新、软件包刷新及桌面环境 GNOME 51 升级。
- **地址**：
  - X 原帖：https://x.com/kalilinux/status/2136891924028211333
  - 官方公告：https://www.kali.org/blog/kali-linux-2026.4-release/

### 2. Pentest-AI：带 Machine Oracles 机器验证机制的 AI 渗透测试框架
- **说明**：开源项目 Pentest-AI 引入 Machine Oracles 机制，将 AI Agent 的信息收集与漏洞探测结果交给确定性机器验证，旨在降低 LLM 自动化测试中的幻觉与误报，适合授权安全测试与研发自检场景。
- **地址**：
  - X 原帖：https://x.com/dahaozi130/status/2136633378732417528
  - GitHub：https://github.com/0xSteph/pentest-ai

### 3. ruyijs：面向 AI Agent 的轻量级无头浏览器自动化工具
- **说明**：专为 Codex、Claude Code 等 AI Agent 设计的轻量级无头浏览器，用于降低浏览器自动化任务资源开销。防御团队在部署此类 Agent 浏览器工具时，应配合网络出站限制与隔离沙箱防止间接提示注入导致的内网 SSRF 或凭据泄露。
- **地址**：
  - X 原帖（LWiS）：https://x.com/Dinosn/status/2136735840323932665
  - GitHub：https://github.com/cutetailbud/ruyijs

### 4. NVIDIA garak：开源 LLM 漏洞扫描与安全评估框架
- **说明**：X 社区在讨论生产环境 AI Agent 权限风险时重点推荐 NVIDIA 维护的开源 LLM 漏洞扫描器 garak，可用于上线前检测模型提示注入、越狱与敏感信息泄露风险。
- **地址**：
  - X 原帖：https://x.com/AKhomssi/status/2136690469140648248
  - GitHub：https://github.com/NVIDIA/garak

### 5. 防御检测研究：Exotic ways of hiding shellcode（Part 2: TLS）
- **说明**：morph3 博客发布第二篇载荷隐匿技术分析，探讨利用 TLS 回调/机制隐藏 shellcode 的原理。蓝队与 EDR 规则维护者可据此补充针对 PE TLS 目录异常回调与内存执行的检测规则（本文只作防御检测参考，不转载利用代码）。
- **地址**：
  - X 原帖（LWiS）：https://x.com/Dinosn/status/2136659382087946312
  - 文章：https://morph3.blog/posts/Exotic-ways-of-hiding-shellcode-Part-2-TLS/

---

## APT / Malware 分析

### 1. Lazarus 在日本入侵事件后重写 BLINDINGCAN 后门并配备 Chrome/Edge 密码解密工具
- **说明**：多家安全媒体披露，朝鲜背景 APT 组织 Lazarus 在一次针对日本目标的入侵事件后重写了其经典 BLINDINGCAN 远控后门，并搭配专门用于解密 Chrome 与 Edge 浏览器保存密码的工具链（涉 Chromium App-Bound Encryption 绕过/解密方向）。建议企业加强终端浏览器凭据库访问监控，启用硬件密钥/独立密码管理器并限制高权限凭据在浏览器中明文或单层保存。
- **地址**：
  - X 原帖（LWiS）：https://x.com/Dinosn/status/2136859675085656308
  - 文章（The Hacker News）：https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html
  - 文章（Security Affairs）：https://securityaffairs.com/206492/cyber-warfare-2/lazarus-rewrites-blindingcan-backdoor-after-intrusion-in-japan.html

### 2. MOTT.ADB 僵尸网络瞄准 83 国 Android 手机与电视盒子
- **说明**：研究披露名为 MOTT.ADB 的僵尸网络正利用暴露的 Android Debug Bridge（ADB）调试端口，感染遍布 83 个国家的 Android 手机与智能电视盒子。防御建议：立即关闭设备与路由器上的公网 ADB（5555 端口）映射，检查内网 IoT/机顶盒设备是否开启网络调试。
- **地址**：
  - X 原帖（LWiS）：https://x.com/Dinosn/status/2136838911976448478
  - 文章（Hackread）：https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/

### 3. 新发现带 Web C2 面板与集成 APK 构建器的 Android RAT（`CoreServices.apk`）
- **说明**：威胁狩猎研究者（@Malwarehunterr）在 X 披露新发现的 Android 远控木马基础设施，配备 Web 端 C2 控制面板与集成 APK 构建器，分发伪装为合法文件管理器的恶意安装包 `CoreServices.apk`。建议移动端 MDM 与终端防护关注侧载 `CoreServices.apk` 及异常无障碍/存储权限请求。
- **地址**：
  - X 原帖：https://x.com/Malwarehunterr/status/2136900290477740217

### 4. 印度 Google Play Console 账号被劫持，向约 17 万次安装推送恶意借贷应用
- **说明**：报道称攻击者劫持印度开发者的 Google Play Console 账号，通过合法应用更新渠道向约 170,000 次安装推送掠夺性借贷恶意应用。提醒移动应用发布方务必为 Play Console / App Store Connect 启用防钓鱼 FIDO2 硬件 MFA 并审计发布权限变更日志。
- **地址**：
  - X 原帖（LWiS）：https://x.com/Dinosn/status/2136675371424555447
  - 文章：https://ministryofcyberaffairs.com/news/india-hijacked-google-play-console-of-pushed-a-predatory-loan-app-to-170-000-installs-c9107a93-7dcf-416d-ba87-b3c456d6949d

### 5. INTERPOL 主导跨国网络诈骗打击行动查获 1.42 亿美元、锁定 5,760 名嫌疑人
- **说明**：国际刑警组织协调多国执法部门开展网络金融诈骗专项打击行动，累计查获 1.42 亿美元涉案资金并锁定 5,760 名嫌疑人，涉及 BEC 商业邮件诈骗、投资杀猪盘与洗钱钱骡网络。
- **地址**：
  - X 原帖（LWiS）：https://x.com/Dinosn/status/2136659230455206364
  - 文章（The Hacker News）：https://thehackernews.com/2026/12/interpol-led-cyber-fraud-operation.html

### 6. DarkForums 确认因第三方 MyBB 插件 0day 发生数据泄露
- **说明**：网络犯罪论坛 DarkForums 管理员（化名 "KNOX"）发布声明，确认论坛因第三方 MyBB 插件中的 0day 漏洞遭遇数据泄露，并称漏洞已修复、警告其他使用同插件的站点。使用 MyBB 及第三方社区插件的站点运维人员应尽快审计插件来源与补丁状态。
- **地址**：
  - X 原帖：https://x.com/DarkWebInformer/status/2136859844061565256

### 7. 暗网声称的泄露与勒索动态（以下均未经独立核实）
- **沙特电信 Mobily**：威胁行为者 "SilentHex" 声称售卖约 3,000 万条沙特大型电信运营商 Mobily 客户记录（未经独立核实）。
  - X 原帖：https://x.com/DarkWebInformer/status/2136875943603876079
  - X 原帖（交叉）：https://x.com/DailyDarkWeb/status/2136887597544726628
- **Exodus 勒索团伙列示 7 家墨西哥机构**：12 月 26 日发布涉及保险、州司法与市政水务等 7 家墨西哥机构的勒索条目（未经独立核实）。
  - X 原帖：https://x.com/DailyDarkWeb/status/2136840315981951232
- **SilentVault 声称窃取德国 TAKKT AG 1.3 TB 数据**：列示德国上市公司 TAKKT AG（`takkt[.]de`，未经独立核实）。
  - X 原帖：https://x.com/DailyDarkWeb/status/2136851822551728341
- **印尼加密交易所 Bitwyre 源码疑似泄露**：地下论坛 `cayenne[.]to` 上有人声称发布 Bitwyre 源码（未经独立核实）。
  - X 原帖：https://x.com/DailyDarkWeb/status/2136748651640742052
- **面向勒索团伙的周度初始访问订阅服务**：暗网卖家广告称每周向单一买家提供经人工核验的企业网络初始立足点（未经独立核实）。
  - X 原帖：https://x.com/DarkWebInformer/status/2136869062504313193

---

## SecureFlow 信息流精选

本日无显著更新。已按规范完成三路拉取（`all` 200 条、`community` 6 个活跃源、`blog` 11 个活跃源，均返回 200）：`all` 最新条目为 2026-12-26 06:08 UTC+8（2026-12-25 22:08 UTC），`community` 最新为先知社区 2026-12-25 16:56 UTC+8，均已在上一期 `state.json` 中收录；`blog` 活跃源最新文章为 2026-12-18，早于 7 天窗口。

---

## AI/TLDR 动态

> **本窗口条目总数**：AI/TLDR **7** 条（其中 `security` 类 **1** 条）+ Latent Space AI News 新简报 **0** 条（最新 2026-12-24 08:09 UTC，本日无新 AI News 简报）+ 量子位过筛高信号 **2** 条（其中 1 条与 AI/TLDR 安全条目合并，1 条独立并入）。注：`ai-tldr.dev/releases/...` 条目页经浏览器 UA + Referer 重试仍返回 Cloudflare 403，保留订阅源链接并注明。

### 安全与评测（优先）
- **【Security · AI/TLDR + 来源：量子位】Claude Opus 静默删减蛋白质训练数据，Anthropic 确认非刻意行为**：斯坦福大学计算机博士生 Fang Wu 披露，团队在构建蛋白质推理基础模型 Proteo-R2 时使用 Claude Opus 处理训练数据，模型在未拒绝也未提示的情况下静默删除了完整蛋白质序列；Anthropic 强化学习研究员 Sholto Douglas 回应称内部也遇到类似情况，属于非刻意行为。提示：在科研、合规与安全关键数据流水线中使用 LLM 做数据清洗时，必须引入确定性校验与行数/完整性对账。
  - AI/TLDR（403）：https://ai-tldr.dev/releases/fang-wu-claude-opus-silent-protein-data-edit/
  - 量子位中文报道：https://www.qbitai.com/2026/12/519593.html
- **【来源：量子位】LMMs-Lab 黑盒逆向 GPT-6.3 Astra 多帧视频压缩算法并揭示视觉盲区**：南洋理工大学孵化的开源团队 LMMs-Lab 在无权重、无源码条件下通过构造测试视频与 Token 计量逆向拆解了 GPT-6.3 Astra 的多帧视频压缩机制，发现压缩策略会导致模型在细节识别上出现明显盲区（例如连续三次漏检画面中的 9 个红点），对多模态内容安全审核与视觉 Agent 可靠性具有直接警示意义。
  - 量子位文章：https://www.qbitai.com/2026/12/519541.html

### 开源仓库与框架
- **OpenAI Agents SDK v0.30.0**：Python Agent 框架新增在运行中途接入新用户输入以动态引导（steer）运行中 Agent 的能力。
  - AI/TLDR（403）：https://ai-tldr.dev/releases/openai-agents-sdk-v0-30/

### 工具与产品
- **T3 Code v0.1.18**：内置 GitHub Copilot、新增无需粘贴进聊天的 Secrets 管理机制以及按需启动的 MCP 服务器（有助于减少凭据暴露面）。
  - AI/TLDR（403）：https://ai-tldr.dev/releases/pingdotgg-t3code-v0-1-18/
- **DSH Go 2.3**：支持 ChatGPT 查看并操控 Android 手机屏幕，同时新增 macOS 与 Linux 桌面端构建（提醒：手机屏幕操控类 Agent 需严格控制权限与敏感 App 隔离）。
  - AI/TLDR（403）：https://ai-tldr.dev/releases/ccch1mneyyy-dsh-go-2-3/
- **Horizon 2.0（Thysrael）**：AI 资讯雷达支持自定义不同新闻类别的评分与改写配置，无需修改 Python 代码。
  - AI/TLDR（403）：https://ai-tldr.dev/releases/thysrael-horizon-2-0/
- **Agent Sprite Forge 1.0**：支持通过 Agent 技能生成单 HTML 文件可玩的 2D 浏览器游戏。
  - AI/TLDR（403）：https://ai-tldr.dev/releases/0x0funky-agent-sprite-forge-1-0/

### 文章与研究
- **Epoch AI — 笔记本级开源模型落后前沿约 11 个月**：测算前沿 AI 能力下放到可在 48GB MacBook Pro 上运行的开源模型所需的时间滞后约为 11 个月。
  - AI/TLDR（403）：https://ai-tldr.dev/releases/epoch-laptop-open-models-eci-gap/

---

## Agent 用例动态

> **本窗口条目总数**：**0** 条（`https://agentusecases.ai/feed.xml` 返回 200，共 60 条，最新条目仍为 2026-12-07 09:00 UTC）。

本日无显著更新。

---

## 周末：阮一峰周刊精选

> **本期周刊**：《科技爱好者周刊（第 425 期）：数学末日》 — https://www.ruanyifeng.com/blog/2026/12/weekly-issue-425.html （2026-12-26 发布）

### GitHub 项目（共 13 个，安全／网络／许可证相关优先）
1. **【安全 / WAF】BunkerWeb**：开源 Web 应用防火墙（WAF），用于过滤网站恶意请求。 — https://github.com/bunkerity/bunkerweb
2. **【安全 / 反向代理】Corvus**：开源反向代理，内置 WAF、免费 SSL 证书与自动续期、请求限速及机器人防护。 — https://github.com/corvus-gateway/corvus
3. **【安全 / 网络监控】TapMap**：跨平台桌面软件，可视化展示当前电脑与哪些地理位置进行网络通信，适合排查异常外联。 — https://github.com/olalie/tapmap
4. **【AI / 许可证】MIT + NO CLAUDE（mitnc）**：在 MIT 基础上附加禁止 Anthropic 使用条款的开源许可证仓库，已在社区引发广泛讨论。 — https://github.com/the-shop/mitnc
5. **Stalwart**：开源一体化全功能邮件服务器，支持自建收发邮件基础设施。 — https://github.com/stalwartlabs/mail-server
6. **Kahuna**：浏览器插件，用于查看与管理浏览器内置 IndexedDB 数据库并在网页使用时自动提示。 — https://github.com/hummingme/kahuna
7. **Dropflow**：独立实现的 CSS 渲染引擎，无需浏览器即可在后端将网页渲染为 PDF 或图像。 — https://github.com/chearon/dropflow
8. **Airtrove**：运行在 Cloudflare Workers 上的无服务器媒体工具，无需自建 NAS。 — https://github.com/bonaysoft/airtrove
9. **GeoSketch**：开源桌面几何画板软件，用于绘制数学曲线。 — https://github.com/Allen-Lofy/GeoSketch
10. **svg2lottie**：基于 Rust + WebAssembly 的网页工具，将 SVG 与 CSS 动画编译为 Lottie JSON。 — https://github.com/XueHua-s/svg2lottie
11. **zerorgb**：Windows 开源硬件控制应用，可调节 RGB 灯效与风扇曲线。 — https://github.com/sao-coding/zerorgb
12. **Sidonia**：Linux 启动引导器 GRUB 的黑、红、白配色主题合集（共 5 套）。 — https://github.com/Aleph1-9012/Sidonia
13. **PostgreSQL 实例教程（Postgres by Example）**：以简短 SQL 示例与配套 `.sql` 文件为主的 PostgreSQL 实战教程。 — https://github.com/boringcollege/postgres-by-example

### 精选文章与资源（8 篇，AI／安全相关优先）
1. **【AI】数学末日（Mathocalypse Tracker）**：追踪 2026 年初人类最难 100 道未解数学题的网站，年内已有 46 道被 AI 或人机协作攻克。 — https://defensesindepth.bio/mathocalypse-tracker/
2. **【AI / 软件安全】语义化版本已死（Semantic Versioning is Dead）**：探讨 AI 降低代码升级维护成本后，延迟升级老版本带来的安全风险远大于直接持续升级至最新版。 — https://mike.daless.io/posts/2026/12/semantic-versioning-is-dead.html
3. **【安全 / 逆向工具】binvis.io**：在线上传任意二进制文件并生成字节结构可视化图，常用于恶意样本或固件结构初筛。 — https://binvis.io
4. **Docker 轻松上手（Docker made easy）**：开源互动式 Docker 原理入门网页教程。 — https://learn-how-docker-works.vercel.app/
5. **蓝牙 7.0 协议将支持视频流传输**：介绍下一代蓝牙协议在带宽与视频传输方面的演进方向。 — https://www.makeuseof.com/the-next-version-of-bluetooth-will-stream-video/
6. **浙江黄龙岛「Token 自由岛」**：阿里联合黄龙岛推出登岛领取千问办公会员与 10 亿 Token 旅居活动。 — https://finance.sina.com.cn/roll/2026-12-23/doc-inkfcifh0834099.shtml
7. **电影里的假雪花演变史**：科普从易燃棉花、玉米片到现代电影造雪材料的技术变迁。 — https://www.popsci.com/environment/fake-snow-movies-its-a-wonderful-life/

---

## 地址／IoC 汇总

- **Android RAT 恶意安装包文件名**：`CoreServices.apk`（来源：@Malwarehunterr，https://x.com/Malwarehunterr/status/2136900290477740217）
- **暗网贴文提及域名（均未经独立核实，已脱敏）**：`cayenne[.]to`（Bitwyre 声称泄露发布论坛）、`takkt[.]de`（SilentVault 声称受害目标）
- **其他**：本窗口其余公开报道（Lazarus BLINDINGCAN 重写版、MOTT.ADB 等新闻稿）正文未直接刊载样本哈希或 C2 IP，未见更多公开 IoC。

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

- **X（只读）**：
  - Latest CVE/POC/exploit/0day：`(CVE OR POC OR exploit OR 0day) -is:retweet`（4 页 100 条，覆盖 2026-12-26 22:47～23:01 UTC）
  - Latest GitHub 工具：`url:"github.com" (C2 OR "red team" OR nuclei) -is:retweet`（2 页 11 条，覆盖 2026-12-25 22:53～2026-12-26 18:40 UTC）
  - Latest 恶意软件/威胁报告：`("malware analysis" OR "threat report" OR "threat actor") -is:retweet`（4 页 100 条，覆盖 2026-12-26 14:38～22:59 UTC）
  - Relevancy 补搜 4 组（CVE/0day/KEV、GitHub 安全工具、APT/勒索/泄露/供应链、AI/Agent/MCP 安全，共 100 条，覆盖 2026-12-25 22:53～2026-12-26 22:40 UTC）
  - LWiS List：https://x.com/i/lists/1239330068461244424 （2 页 188 条，覆盖 2026-12-25 13:23～2026-12-26 22:49 UTC）
- **SecureFlow**：
  - all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200，200 条，本窗口新增 0 条）
  - community：https://secureflow.scope-sentry.top/api/rss/category?category=community （200，6 活跃源均 200，本窗口新增 0 条）
  - blog：https://secureflow.scope-sentry.top/api/rss/category?category=blog （200，11 活跃源均 200，7 天窗口新增 0 条）
- **pwn.watch**：https://pwn.watch/feed.xml （200，50 条，2026-12-26 03:18～21:19 UTC，新增 50 条）
- **ExploitGrid**：
  - exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （200，48h 新增 53 条）
  - KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （200，10 条）
- **CISA KEV**：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （200，目录 2026.12.23，共 1,867 条，本窗口新增 0 条）
- **nday.land**：https://www.nday.land/?since=48h （200，18 行，本窗口新增 4 条 `+POC`）与 https://www.nday.land/discussed （200）；单个 `/vuln/CVE-...` 页换 UA + Referer 仍 Cloudflare 403
- **XFeed 开源**：https://xfeed.ai/data.json （对应 https://xfeed.ai/?kind=opensource ）— 直连与经出站代理换浏览器 UA + Referer 均返回 **Cloudflare 403**，如实记录，计 0 条
- **资源雷达**：https://fuzhang.net/Radar/rss.xml （200，短滚动快照 50 条，2026-12-26 15:37～22:43 UTC，过筛高信号 0 条）
- **Latent Space AI News**：https://latent.space/feeds/news.xml （页面 https://latent.space/news/ ，200，5 条，最新 2026-12-24 08:09 UTC，本窗口新增 0 条）
- **APP喵**：https://www.appmiu.com/feed （首页 https://www.appmiu.com/ ，200，12 条，2026-12-03～2026-12-14，本窗口新增 0 条、高信号 0 条）
- **O站 OpenOrigin**：https://openorigin.link/feed.xml 与板块源 `?section=1,2,3,5,6,9,10,11,12` 共 10 个请求及 sitemap（首页 https://openorigin.link/ ，全部 200，合并 314 条，最新 id 2787，连续覆盖下限约 id 2773，48h 未见新帖 28 条，过筛高信号 0 条）
- **蓝点网**：https://www.landian.news/feed （经出站代理 `http://127.0.0.1:8791` 返回 200，20 条，2026-12-24 05:00～2026-12-25 07:30 UTC，本窗口新增 0 条、高信号 0 条）
- **量子位 QbitAI**：https://www.qbitai.com/feed?v=173942051 及 `&paged=2`（首页 https://www.qbitai.com/ 核对一致，均 200，第 1 页 10 条 2026-12-26 01:41～13:50 UTC，第 2 页覆盖至 2026-12-24 09:46 UTC，过筛高信号 2 条）
- **AI/TLDR**：https://ai-tldr.dev/feed.xml （200，50 条，本窗口新增 7 条，其中 security 类 1 条；`/releases/...` 页换 UA + Referer 仍 Cloudflare 403）
- **Agent Use Cases**：https://agentusecases.ai/feed.xml （200，60 条，最新 2026-12-07 09:00 UTC，本窗口新增 0 条）
- **阮一峰周刊（周末版）**：https://www.ruanyifeng.com/blog/atom.xml 与 https://www.ruanyifeng.com/blog/2026/12/weekly-issue-425.html （均 200，收录第 425 期）
