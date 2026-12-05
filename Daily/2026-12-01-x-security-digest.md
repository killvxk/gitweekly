# X 安全情报晚报 · 2026-12-01（周二）

> 报告时间：2026-12-01 约 20:00（America/Santiago），即 2026-12-02 约 07:00（香港时间）。
> **覆盖时长**：X 只读窗口为 2026-11-30 23:00 UTC 到 12-01 约 23:05 UTC（约 24 小时）。各组覆盖情况：
> - CVE 组 Latest（CVE/POC/exploit/0day）25 条只覆盖 12-01 23:00:10～23:02:02 UTC（约 2 分钟，关键词噪声刷屏），因此加了 CVE-2026 Latest（12-01 22:46～23:00 UTC，仍偏短）以及 CVE-2026／主题 relevancy 补搜。relevancy 覆盖约 11-30 23:00～12-01 22:27 UTC（约 24 小时）。另做了 UEFI／USB2Shell／Gemini CLI／Vite／FreeIPA／OutsideIn／加拿大事件等定向检索。
> - 工具组 Latest 15 条覆盖 11-30 23:01～12-01 23:01 UTC（约 24 小时）；relevancy 17 条覆盖同一窗口。
> - 威胁组 Latest 24 条覆盖约 12-01 20:36～22:57 UTC（约 2.3 小时）；relevancy 覆盖约 11-30 23:07～12-01 21:31 UTC（约 22.4 小时），并以加拿大公务网入侵、CrowdStrike 报告等定向检索补窗口。
> - LWiS List（list:1239330068461244424 只读 Latest）连续翻 3 屏后，再用 end_time 切片与缺口补页，合计约 **200+** 条（含切片重叠），整体约 11-30 23:39～12-01 22:38 UTC（约 23 小时）。11-30 23:00～23:39 UTC 约 39 分钟未再出现 List 新帖。成员备份已存在，本期未改写。
> **其他信源**：SecureFlow 的 all／community／blog 三路接口今日均返回 **HTTP 200**。all 拉取 200 条，本窗口（约 48 小时且不在 seen_ids 的 sf:id）新条目 **22**。community 分类 7 个源中「吾爱破解」因 updatedAt 为 2024-09-19 已跳过，其余 6 个源均 200，合计 600 条，本窗口新条目 **7**（与 all 中对应条目为同一批原文，community 源接口无 id，记 sfl:链接）。blog 分类 12 个源中「微信公众号」因 updatedAt 为 2025-02-17 已跳过，其余 11 个源均 200，合计 367 条，7 天窗口新条目 **8**（全部为 12-01 发布的 ZDI 公告）。pwn.watch 订阅源已拉取（XML／JSON 均为 200；XML 50 条），**本窗口无新条目**（订阅源最后更新于 2026-11-10 01:13:32 GMT）。ExploitGrid exploits 与 KEV 期限均为 200：exploits 列表 100 条，48 小时窗口内新条目 **36**（列表最新 date 为 2026-11-30 17:16:24 UTC），绝大多数是老 CVE 或自动收录的 GitHub PoC，只对与本窗口讨论相关的条目展开，其余只计数。ExploitGrid KEV 期限接口第一页返回 10 条（共 26 条、3 页），已列出 TYPO3／HFS 等，但未在第一页列出今日到期的 Puppet 与明日到期的 LiteLLM；期限以 CISA 官方为准。CISA KEV 目录当前仍为 **1810** 条（dateReleased 2026-11-30T19:44:39.2733Z，catalogVersion 2026.11.30），较昨日**无新增**。nday.land「Just moved」（https://www.nday.land/?since=48h ，默认最低阶段 patch）公开 HTML 已拉取，**HTTP 200**，翻 4 页可见阶段变化 **160** 条（其中 8 条为窗口外置顶，只计数不展开），本窗口新条目 **92**（+PAT 72、+POC 16、+ANA 3、+DIS 1，本窗口未见新的 +KEV／+ITW），噪声较大，只展开高信号项。解析器仍可能把「+PAT」误标成 POC，本文以页面变化标记为准。XFeed data.json 换 UA 并带 Referer: https://xfeed.ai/?kind=opensource 后仍 **HTTP 403**，本窗口新开源条数记 **0**，不编造条目，也未把未过滤的首页推荐流当作新开源。资源雷达 RSS（https://fuzhang.net/Radar/rss.xml）**200**，快照 **50** 条，时间跨度约 **183.9 分钟**（2026-12-01 19:49:55～22:53:49 UTC），一次拉取不能当作已覆盖 24 小时；快照内 48 小时且未见过的 50 条，过筛后高信号 **2**（均为开源／AI 模型发布，已并入 AI/TLDR，不是漏洞情报）。Latent Space 新闻订阅源（https://latent.space/feeds/news.xml）**200**，本窗口新简报 **1**。AI/TLDR 订阅源 50 条，本窗口（约 36 小时，且不在 seen_ids）新条目 **28**，其中 security 类 **1**；订阅源本身 200，但部分 releases 详情页换 UA 加重试后仍 **403**（Cloudflare），报告保留 ai-tldr 链接并注明。Agent Use Cases RSS 60 条，本窗口新条目 **18**。本日为周二，不加阮一峰周刊节（最新第 421 期已在 seen_ids）。
> **验收**：采集、链接核验、成稿结构均通过。主链接抽查见各条；Anthropic 固件研究页本期抓取时出现 SSL 读取中断（保留官方 URL 并注明）；NVD 详情页返回 200 但为前端壳（标题仅 “NVD - Home”），仍列出链接并以厂商／原帖／nday 交叉；ai-tldr releases 详情与 XFeed data.json 为 **403**；Seebug Paper 页为 **521**；securityonline.info 为 SSL 中断。落盘与本机拷贝结果见文末。

## 今日摘要

- **CISA KEV 今日无新增**，目录仍为 **1810** 条。但 **Puppet Enterprise CVE-2026-115731** 的 KEV 期限就是今天（2026-12-01），**LiteLLM CVE-2026-40217** 期限为明天（2026-12-02），昨日新入目录的 Rejetto HFS **CVE-2026-61500** 期限为 **2026-12-03**。这三条都应优先完成修补与（如适用）取证分流。
- **Google 与 Anthropic 的研究模型各自独立发现** 存在约 18 年的 EDK II 网络启动漏洞 **CVE-2026-97631**（CVSS 约 9.5）：在 PXE／网络启动过程中可于 Secure Boot 检查之前执行代码。补丁已于 10 月合入开源树，但厂商固件更新可能还要数月；在完成更新前应限制不可信网络启动。
- **USB2Shell（CVE-2026-98232）**：Drivesec 演示恶意 USB 存储设备可在 Linux 6.5+ 自动扫描阶段以 root 执行命令，无需登录、挂载或点击，锁屏也不挡。内核已于 9 月修复，修复版本包括 **6.6.158、6.12.112、6.18.54、7.2.8 和 7.3**。研究人员称未发现在野利用。已有公开 exploit／演示（只记事实，不链 PoC）。
- **Gemini CLI／run-gemini-cli GitHub Action CVE-2026-85259**（CVSS 4.0 **10.0**）于 12 月 1 日公开：公开仓库的 Issue 自动分类工作流可被未认证攻击者注入，从而在运行器上执行命令或读取凭据。受影响为 **2026-05-12** 之前的版本，请升级到该日及以后的版本，并关闭不必要的 `persist-credentials`。
- 其他高优先级修补：**Vite 开发服务器 RCE CVE-2026-140097**（勿把 dev server 暴露到公网）、Red Hat **FreeIPA CVE-2026-108122** 等认证绕过、以及仍在传播的 IPA 告警——VMware vCenter **CVE-2026-123890**（Google TAG 称已有利用，11-20 已入 KEV）。
- **加拿大外交部**确认军用／战略物资出口许可系统 NEXCOL 遭入侵（上周三发现，官方怀疑使用了 AI 辅助工具），系统周末恢复；联邦网络近几周还有其他未授权活动，部分对外页面可能暂时下线以打补丁。英国、欧委会近期也公开过类似口径。攻击者身份与是否失窃数据均未公布。
- 密码学方面：RSA-2048「已被 AI 攻破」仍是**未证实传闻**。Cloudflare 与多位研究者强调 Anthropic 披露的格基量子攻击**并不打破**目前部署的后量子加密；LWiS 成员继续批评信息披露方式。不要把传闻当成已发生的破译。

## CVE / POC / 漏洞

### 1. KEV 期限今日到期：Puppet Enterprise CVE-2026-115731（反序列化 RCE）

CISA 于 2026-11-17 将 Perforce Puppet Enterprise「Deserialization of Untrusted Data」列入 KEV，**修补期限为 2026-12-01（今日）**。CISA 摘要：报告处理代码中的反序列化问题，使持有任意 CA 签发 agent 证书的客户端可通过 PUT 提交带特制 rich-data 类型的报告，在 Puppet Server 上以服务账户执行任意代码。若证书机构在缺少强校验的情况下自动签发请求，则网络攻击者也可先拿到有效证书再加以利用。已知勒索活动使用情况以目录为准。本期目录未新增条目，但到期日本身是操作优先级。未在本期 pwn.watch 窗口出现。

- 厂商公告（CISA KEV／NVD）：https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json 、https://nvd.nist.gov/vuln/detail/CVE-2026-115731
- nday：https://www.nday.land/vuln/CVE-2026-115731

### 2. KEV 期限明日到期：LiteLLM CVE-2026-40217（未保护通道导致 RCE）

BerriAI LiteLLM 的 CVE-2026-40217 于 2026-11-18 入 KEV，**期限 2026-12-02**。CISA 摘要：未保护的备用通道可使远程攻击者通过 `/guardrails/test_custom_code` 上的字节码改写执行任意代码。另有帖子提到另一条 LiteLLM 授权问题 CVE-2026-136537（key_management_endpoints 缺少授权），与 KEV 条目不是同一编号，应分开跟踪。

- 厂商公告（CISA KEV／NVD）：https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://nvd.nist.gov/vuln/detail/CVE-2026-40217
- 相关讨论（另一编号）：https://x.com/VibeIncidents/status/2127900612071219638
- nday：https://www.nday.land/vuln/CVE-2026-40217

### 3. 仍处 KEV 短期限：Rejetto HFS CVE-2026-61500（期限 12-03）与 TYPO3 CVE-2026-125160（期限 12-14）

这两条已在昨日晚报展开：HFS 可预测签名密钥伪造管理员会话并可 RCE，修复为 **HFS v3.2.1**，CISA 期限 **2026-12-03** 且要求取证分流；TYPO3 表单上传错误信息泄露路径，官方写明正在被利用，修复版本见 TYPO3-CORE-SA-2026-029，期限 **2026-12-14**。今日仍有 FOFA／威胁聚合账号在传播 HFS 的暴露面统计。请尚未完成升级的实例立即处理。

- 厂商公告：https://github.com/rejetto/hfs/releases/tag/v3.2.1 、https://news.typo3.com/security/advisory/typo3-core-sa-2026-029
- CISA KEV：https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- X 跟进：https://x.com/fofabot/status/2127649302264869244 、https://x.com/threatroundup/status/2127900689359573168
- ExploitGrid 交叉：https://exploitgrid.net/vulnerabilities/CVE-2026-61500 、https://exploitgrid.net/vulnerabilities/CVE-2026-125160

### 4. EDK II／UEFI 网络启动漏洞 CVE-2026-97631（Google 与 Anthropic 研究模型独立发现）

X 上今日大量转发：Google 与 Anthropic 的 AI 研究模型各自独立在 TianoCore EDK II 的 PXE／网络启动驱动中发现一处存在约 18 年（约 2008 年起）的漏洞 **CVE-2026-97631**（转述 CVSS 约 9.5）。攻击者在机器通过网络启动时发送特制 ICMP 错误消息，可在预启动环境中破坏固件内存并执行代码，发生在 Secure Boot 检查之前。公开转述称补丁已于 10 月合入，但设备厂商的固件构建与更新周期可能还要数月。缓解措施包括在完成厂商更新前禁用或限制不可信网络启动。Anthropic 官方研究页为下面的链接；本期用浏览器 UA 抓取时出现 **SSL 读取中断**，未读到全文，事实以多方一致转述为准，请打开原文核对。

- 厂商／研究公告：https://www.anthropic.com/research/server-firmware-vulnerability （本期抓取 SSL 中断，保留）
- 厂商公告（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-97631 （200，但页面为前端壳）
- X 原帖：https://x.com/KuniSuzaki/status/2127610234525077584 、https://x.com/itsMikeKipruto/status/2127812472690069627 、https://x.com/Dinosn/status/2127811233474580956

### 5. USB2Shell：CVE-2026-98232（恶意 USB 在 Linux 自动扫描阶段拿 root）

Drivesec（Z3r0n37、Alberto247）于 11-30 发布 USB2Shell。CVE-2026-98232 是 Linux SCSI 核心 `scsi_cdl_enable()` 中的栈越界：内核在自动扫描新接入的 USB 存储设备时，若设备声称支持 ATA Command Duration Limits，会按设备提供的长度把数据拷到栈上的小缓冲区且未校验长度。因此锁屏、未登录、禁止挂载未知磁盘都挡不住——这些检查发生在自动扫描之后。官方页面写明：Linux **6.5 及以后**受影响；已修复于 **6.6.158、6.12.112、6.18.54、7.2.8 和 7.3**。攻击需要短暂接触 USB 口。The Hacker News 称该问题 9 月已在内核中修复、10 月公开为 CVE，研究人员只在一台测试机上演示且并不总是成功，**未见在野利用**。无法立即升级时应阻止在不可信接口上加载 `usb-storage` 与 `uas`。已有公开演示／exploit（只记事实，不链 PoC、不写步骤）。

- 文章／项目页：https://usb2shell.com/ 、https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html
- 厂商公告（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-98232
- X 原帖：https://x.com/nono2357/status/2127566735104434251 、https://x.com/l0rdmalware/status/2127854888075862167 、https://x.com/Daily_CyberSec/status/2127666503721828514

### 6. Gemini CLI／GitHub Action CVE-2026-85259（未认证代码注入，CVSS 10.0）

12 月 1 日公开的 **CVE-2026-85259** 影响 Google Gemini CLI 与配套的 run-gemini-cli GitHub Action。漏洞出在自动分类 GitHub Issue 的工作流：公开仓库的 Issue 任何人可提交，构造的 Issue 文本会被自动化流程送进 Gemini CLI，未认证攻击者可在运行器上执行命令或读取敏感文件／凭据。公开描述称 **2026-05-12 之前的版本**受影响，修复起点是该日及以后的版本；讨论中还建议将工作流的 `persist-credentials` 设为 false。这是旧修复的公开披露，但仍应清点仓库里是否还在用受影响的 Action 版本。

- 厂商公告（NVD）：https://nvd.nist.gov/vuln/detail/CVE-2026-85259
- 项目：https://github.com/google-gemini/gemini-cli
- X 原帖：https://x.com/cvedotnew/status/2127867401186201851 、https://x.com/cvedotnow/status/2127881024054960476 、https://x.com/ll685998568638/status/2127900003868037517 、https://x.com/agentprime_io/status/2127865943292268846

### 7. Vite 开发服务器 RCE CVE-2026-140097，以及相关前端生态补丁

公开描述：若把 Vite 开发服务器暴露到 localhost 以外，未认证攻击者可读取本地文件并在 dev server 进程中执行代码（转述 CVSS 9.1）。X 上的漏洞聚合账号提到修复版本包括 **6.4.6、7.3.8** 等，请以 Vite 安全公告为准。nday 同时记录 **CVE-2026-140098**（仅 beta：通过 `?worker` 两次请求可取出 `server.fs.allow` 之外的文件）于 12-01 进入 +PAT。同日 nday 还出现一批 **React Router**（CSRF、开放重定向、DoS、原型污染、XSS 等，CVE-2026-139994～139999）以及 **Symfony** 十余项补丁（认证绕过、SSRF／DNS 重绑定、Host 头、HtmlSanitizer 绕过等，集中在 12-01 22:00Z 的 +PAT）。这些多为框架补丁日，应按官方发行说明升级，不必把每一条都当成在野 0day。

- 厂商公告：https://github.com/vitejs/vite/security/advisories 、https://nvd.nist.gov/vuln/detail/CVE-2026-140097
- nday：https://www.nday.land/vuln/CVE-2026-140097 、https://www.nday.land/vuln/CVE-2026-140098
- X 原帖：https://x.com/cvedotnow/status/2127541281035317707 、https://x.com/JeffLiford/status/2127541227914514909

### 8. FreeIPA／389 DS 认证问题：CVE-2026-108122 等

Red Hat 披露 FreeIPA 相关高危问题。公开转述：在禁用 NT hash 生成且配置了 AD trust 的情况下，下一次改密写入的 `ipaNTHash` 可能是可预测的全零值，攻击者若只知道用户名即可通过 NTLM pass-the-hash 认证（CVE-2026-108122，转述 CVSS 9.8）。另有 CVE-2026-107934（转述 9.1，已注册主机可构造空白填充的 Kerberos 主体并解析为管理员）和 CVE-2026-109159（转述 8.2，与非约束委派有关）。Red Hat 公告页本期核验为 **HTTP 200**。缓解讨论包括限制 SMB 访问、按官方指引处理密码重置。未见本期将其列入新的 KEV 条目。

- 厂商公告：https://access.redhat.com/security/cve/CVE-2026-108122 、https://access.redhat.com/security/cve/CVE-2026-107934
- NVD：https://nvd.nist.gov/vuln/detail/CVE-2026-108122
- X 原帖：https://x.com/cvedotnow/status/2127548839120765247 、https://x.com/Rachidmarcil/status/2127545689983062219 、https://x.com/sec_feed_jp/status/2127546085761761768

### 9. VMware vCenter 认证绕过 CVE-2026-123890（已入 KEV，IPA 告警继续传播）

日本 IPA 于 11 月 24 日发布注意呼吁，今日仍在 X 上被转发。CVE-2026-123890 可使能访问 vCenter Server 网络的攻击者绕过认证。IPA 写明 Google Threat Intelligence Group 称已观察到利用，且该 CVE 已于 **2026-11-20** 列入 CISA KEV。受影响包括 vCenter Server **9.1.1.0200 之前的 9.1.x**、**9.0.2.0200 之前的 9.0.x**、**8.0 U3m 之前的 8.0**、**5.2.5 之前的 5.x**；厂商还提到 7.0 以及 Telco Cloud 相关组件。修复版本：**9.1.1.0200、9.0.2.0200、8.0 U3m、5.2.5**。厂商公告代号 **VMSA-2026-0009**（同时覆盖 CVE-2026-123891 等）。这不是今天新入 KEV 的条目，但是仍应核对该不该补的实例。

- 厂商公告：https://www.ipa.go.jp/security/security-alert/2026/alert20261124.html
- CISA KEV／NVD：https://www.cisa.gov/known-exploited-vulnerabilities-catalog 、https://nvd.nist.gov/vuln/detail/CVE-2026-123890
- X 原帖：https://x.com/solacom_info/status/2127900550641639900

### 10. ZDI 12-01 公告（含 Pwn2Own 的 win32kfull LPE）

SecureFlow blog 分类给出 8 条 12-01 的 ZDI 公告，已抽查多条页面为 **HTTP 200**。其中 **ZDI-26-1165**（Pwn2Own）是 Microsoft Windows win32kfull 堆溢出本地提权，CVE-2026-50489，CVSS 8.8，需先有低权限代码执行，Microsoft 已发更新，致谢 Marcin Wiazowski。**ZDI-26-1167** 为 Apache Pinot `ingestFromURI`／`copyToLocalFile` 危险方法导致信息泄露，CVE-2026-134858，CVSS 6.5，需认证，Apache 已有更新。其余为本地文件解析类 RCE／内存破坏（Autodesk Fusion F3D CVE-2026-88911、AutomationDirect C-More CVE-2026-127280、Foxit PDF CVE-2026-130472、GIMP XPM 等）以及 Oracle APEX 缺授权信息泄露 CVE-2026-114849。均为需要打开恶意文件或已有权限的场景居多，按厂商补丁处理。

- 文章／公告：https://www.zerodayinitiative.com/advisories/ZDI-26-1165/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1167/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1160/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1164/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1162/ 、https://www.zerodayinitiative.com/advisories/ZDI-26-1166/
- 厂商公告：https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-50489 、https://lists.apache.org/thread/wy2qgxxvzgb90c1z1c0704zf2py72zdz

### 11. 其他值得跟踪的漏洞信号

- **Ubiquiti UniFi OS CVE-2026-34909**（未认证路径遍历）：nday 记 12-01 进入公开 PoC 阶段。只记事实与 nday 条目页，不链 PoC。https://www.nday.land/vuln/CVE-2026-34909
- **GitLab CVE-2026-110264**（Onigmo 正则整数问题导致 RCE）：LWiS 成员 @Dinosn 转发，本期未独立打开分析文章，保留原帖供跟进。https://x.com/Dinosn/status/2127743116836814966
- **Project Zero** 公开 Samsung／SMKV PCM 转换中的堆溢出（OOB Write）：https://x.com/ProjectZeroBugs/status/2127715958823551465 、https://project-zero.issues.chromium.org/issues/542105051
- nday 窗口内还有 WordPress LearnPress 访问控制、Adobe AEM 旧 CVE 的 +POC、GeoServer 旧 XSS 的 +POC 等，信号一般或为旧洞重复 PoC，只计数不展开。ExploitGrid 48 小时新 36 条同样以自动 PoC 仓库为主，不链仓库。

## 工具与 GitHub 发布

### 1. OutsideIn：Windows 11 未文档化的进程防篡改能力，以及绕过演示

@ipurple（Samuel Vespalec）撰文并发布仓库：约 2026 年 9 月起，更新后的 Windows 11 24H2+ 允许普通进程在**无需驱动、管理员或代码签名**的情况下，阻止其他用户态软件（包括管理员进程）打开自己的内存，内核在每次 Open 时查表。作者同时给出调试器附加等方式的绕过，并讨论恶意软件也可能滥用该能力，以及如何检测。防御向只记录机制与链接，不抄绕过步骤。GitHub 仓库标明为 PoC，本文只给项目页，不展开利用。

- 文章：https://vespalec.com/blog/outside-in/
- GitHub：https://github.com/svespalec/OutsideIn
- X 原帖：https://x.com/ipurple/status/2127865836098478387 、https://x.com/ipurple/status/2127809514866905104 、https://x.com/_r_netsec/status/2127783681289031775

### 2. Claude-BugHunter：面向漏洞狩猎／红队的 Claude Code skill 包

GitHub 仓库 elementalsouls/Claude-BugHunter 今日在工具检索与 Trending 转发中出现，介绍为包含 85 个 skills、16 条斜杠命令、681 条已披露报告模式，用于外部红队与漏洞狩猎。只记录项目用途，不转载攻击步骤。XFeed 开源接口本期 403，未能交叉到 xfeed 条目。

- GitHub：https://github.com/elementalsouls/Claude-BugHunter
- X 原帖：https://x.com/trending_repos/status/2127751568237998126 、https://x.com/yaro360/status/2127900803922882862 、https://x.com/Hurryoqix/status/2127781437143462010

### 3. 其他工具与研究原型

- **NomadX**：@l0rdmalware 介绍用 Zig 编写的 Mythic Windows x64 agent（HTTP C2、BOF／COFF 加载等），用于对抗仿真与检测。https://x.com/l0rdmalware/status/2127784182957134118
- **PentestAI-Cage**：用 Docker 子网与 nftables 默认拒绝出站，隔离带 AI 的渗透代理，新目标需人工批准。https://x.com/l0rdmalware/status/2127880106706112881
- 先知社区 **xedr**：基于 ETW 与行为序列的轻量级 EDR 设计与实现。https://xz.aliyun.com/news/93454
- AWS **Greenlight**（见 AI/TLDR）：用形式化规则约束 agent 行为。https://ai-tldr.dev/releases/aws-greenlight-agents-preview/
- Anthropic **Claude Security** 插件可在 GitHub Actions 里审 PR 并阻止合并。https://ai-tldr.dev/releases/anthropic-claude-security-plugin-github-action/

## APT / Malware 分析

### 1. 加拿大军用出口许可系统 NEXCOL 遭入侵，官方怀疑 AI 辅助

The Hacker News（12-01）根据加国外长 Anita Anand 与联邦 CIO 办公室的通报：上周三在联邦网络持续数周的未授权活动中，发现军用／战略出口许可在线系统 **New Export Controls Online（NEXCOL）** 被入侵。Global Affairs Canada 已将系统下线，并在周六恢复，正在联系受影响用户。官方**未说明**是否有数据被访问或窃取，也未点名攻击者或其他受影响系统。CIO 办公室称近几周在网络上检测到未授权活动，并表示在打补丁期间「可能暂时让部分对外网页与服务下线」。报道同时提到英国、欧委会等近日也承认遭遇疑似 AI 辅助的攻击；攻击者仍未具名。LWiS 成员 @Dinosn 等今日转发。这是政务面的防御优先级事件，不是已证实的具名 APT 报告。

- 文章：https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html
- X 原帖：https://x.com/Dinosn/status/2127820670751171026 、https://x.com/Dinosn/status/2127678450031038967 、https://x.com/TheCyberSecHub/status/2127816074351780248

### 2. CrowdStrike 2026 Global Threat Report 数字在传播

日文安全账号引用 CrowdStrike 2026 全球威胁报告：2025 年金钱动机攻击者的平均 breakout time 为 **29 分钟**，最快 **27 秒**。报告页核验为 **HTTP 200**。这是年度报告中的统计，不是单场事件的 IoC。

- 文章：https://www.crowdstrike.com/en-us/global-threat-report/
- X 原帖：https://x.com/securiy_jp/status/2127889058063847676

### 3. 事件与泄露通报（交叉，非均已证实入侵）

- **SAP** 正在调查有关 GitHub 源代码被篡改的报道。Hackread 引述：德国媒体称攻击者使用被盗员工凭据复制并改动代码；SAP 于 11-27 对路透表示已采取措施保护客户与服务，并称**未发现**未经授权访问客户业务数据的证据。https://hackread.com/sap-security-incident-github-code-tampering/ 、https://x.com/Dinosn/status/2127589951051309216
- **德国零售商 dm** 通知客户：第三方评论服务商 Bazaarvoice 在 10 月 15–22 日被未授权访问，可能涉及姓名、邮箱、订单号与金额，**不含**密码与支付信息；dm 自身系统称仍安全。新西兰 Noel Leeming 也披露相关影响。https://www.scworld.com/brief/german-retailer-dm-reports-data-breach-at-third-party-service-provider-bazaarvoice
- **Xerox** 正在更换英国部分打印机上的服务二维码标签：标签指向的旧域名过期后不再属于该公司，有读者反映扫码会进入成人网站。https://www.bleepingcomputer.com/news/security/xerox-replacing-uk-printer-qr-labels-after-old-domain-serves-porn/ 、https://x.com/Dinosn/status/2127678403038023856
- 地下论坛**声称**的印度国防／洪都拉斯武装部队等数据库售卖或泄漏，目前只是 actor 宣称，未在本期看到可核验的官方确认，不当作既成事实，也不抄所谓样本。
- **pCloud** 密码管理器相关入侵传闻由 LWiS 成员转发（https://x.com/Dinosn/status/2127592945469604104），本期未打开独立稿件核对细节，仅作待跟进。

### 4. 密码学传闻的后续（仍未证实破译）

RSA-2048「已被某前沿实验室攻破」的说法今日继续被 LWiS 成员批评为炒作（如 @NinjaParanoid、@KimZetter 引用对信息披露方式的批评）。AI/TLDR 收录了 Ben Recht 的 *Cryptopocalypse* 以及 Cloudflare「后量子加密仍然安全」的说明（见下节）。Anthropic 格基相关论文被描述为弱化了部分结构化格理论，但**并不使今天已部署的后量子密钥失效**。不要把传闻写成已发生的破译。

- X 原帖：https://x.com/NinjaParanoid/status/2127612016160637438 、https://x.com/KimZetter/status/2127791893215904037 、https://x.com/SwiftOnSecurity/status/2127548136029663381
- 文章：https://ai-tldr.dev/releases/ben-recht-cryptopocalypse/ 、https://ai-tldr.dev/releases/cloudflare-post-quantum-still-safe/ 、https://ai-tldr.dev/releases/anthropic-lattice-cryptography-papers/

## SecureFlow 信息流精选

本期 all 窗口新 22 条、community 新 7 条、blog 新 8 条。ZDI 公告已并入 CVE 节。以下为 X 上未充分展开的高信号社区／BugBounty 条目。CTF／靶场 writeup（高校热身赛、borrowstack、xben 系列）只计数不展开。Seebug《通过沉浸式训练构建不成熟组织抵御网络危机的韧性》（https://paper.seebug.org/3539）偏组织韧性，且页面核验为 **HTTP 521**，不展开。

### community

- **契约锁电子签章系统**（先知，2026-11-30）：逆向 1.4.12 安全补丁，分析 QVD-232（HTML 转换导致任意文件写入）与 QVD-233（任意用户登录）。官方影响范围为私有化系统 V4.0.x 及以上。文章还讨论补丁残留风险。防御向只记补丁版本与问题类型，不复制绕过或复现步骤。https://xz.aliyun.com/news/93401
- **Qwen3 思维链伪造注入**（先知，2026-11-30）：在本地 Qwen3-1.7B 上实测通过伪造思考轨迹提升越权成功率，并评估标签剥离等防御。属 AI 安全交叉，不复制提示词或攻击步骤。https://xz.aliyun.com/news/93535
- **xedr** 轻量 EDR 设计（先知）：见工具节。https://xz.aliyun.com/news/93454

### BugBounty（HackerOne 公开报告，SecureFlow all）

公开报告包括：服务配置 SSRF（https://hackerone.com/reports/3943272）、DNS rebinding 控制数据库管理工具（https://hackerone.com/reports/3883762）、IPv4-compatible IPv6 绕过私网地址检查（https://hackerone.com/reports/4133874）、CVE-2026-125702 相关 UAF（https://hackerone.com/reports/4237284）、Schannel／curl 跨源重定向后仍用会话缓存客户端证书（https://hackerone.com/reports/4247943）等。只列公开报告链接，不抄利用细节。

## AI/TLDR 动态

今日 AI 圈的主线是「模型与 agent 产品密集发布」叠加「密码学恐慌降温」。安全侧最直接的一条是 Cloudflare 解释 Anthropic 格基量子攻击**不足以打破**当前后量子加密；同时有传闻称 OpenAI 限制将自家模型用于破译密码的数学研究（AI/TLDR 标为 rumor）。产品侧，Amazon 放出开放权重编码模型 Ergo（约 1.1T）、Bedrock 上线 Claude Managed Agents，AWS 还预览用形式化规则约束 agent 的 Greenlight。NVIDIA 在 GTC DC 谈开放模型与出口合规，百度、Mistral、StepFun、Ai2、IBM 等也有新模型。本窗口 AI/TLDR 新条目 **28**（其中 security **1**），另并入 Latent Space 新简报 **1**，合计 **29**。部分 ai-tldr releases 详情页 **403**，下列保留订阅源链接。

### 安全

- Cloudflare：后量子加密仍然安全——如何看待 Anthropic 的格基攻击。https://ai-tldr.dev/releases/cloudflare-post-quantum-still-safe/ （详情页 403，保留链接）
- Anthropic 格基论文：Claude 找到的量子攻击弱化部分 Module-LWE 理论，但今天的后量子密钥仍安全。https://ai-tldr.dev/releases/anthropic-lattice-cryptography-papers/
- Ben Recht《Cryptopocalypse》：认为本周的「AI 破解加密」更多是自造恐慌。https://ai-tldr.dev/releases/ben-recht-cryptopocalypse/
- 传闻：OpenAI 不让研究人员用其模型做破译密码的数学（The Information，AI/TLDR 标 rumor）。https://ai-tldr.dev/releases/rumor-openai-cryptography-research-walled-off/
- Claude Security 插件可在 GitHub Actions 审 PR 并阻止合并。https://ai-tldr.dev/releases/anthropic-claude-security-plugin-github-action/

### 模型

- Amazon Ergo：首个开放权重、约 1.1T 参数、面向编码 agent。https://ai-tldr.dev/releases/amazon-ergo/
- Transformers v5.25.0 加入 Ergo 支持。https://ai-tldr.dev/releases/huggingface-transformers-5-25-0/
- 百度 Unlimited-SVG：把图片重绘为可编辑 SVG。https://ai-tldr.dev/releases/baidu-unlimited-svg/
- Mistral Voxtral Transcribe 3：53 种语言的语音转写。https://ai-tldr.dev/releases/mistral-voxtral-transcribe-3/
- StepFun Step 5：600B agent 模型结束预览，暂仅 API。https://ai-tldr.dev/releases/stepfun-step-5/
- NVIDIA GTC DC 开放模型：CodonFM 5B 发布，Nemotron 4 Super 计划 2027。https://ai-tldr.dev/releases/nvidia-gtc-dc-2026-open-models/
- Ai2 Olmicro：2.75 亿到 27 亿的完全开放小模型。https://ai-tldr.dev/releases/ai2-olmicro/
- IBM Granite Docling V2：文档结构还原。https://ai-tldr.dev/releases/ibm-granite-docling-v2/
- 资源雷达快照中亦出现 Nemotron 4 与 Ergo 的中文转载（非独立新闻）：https://linux.do/t/topic/3284021 、https://wallstreetcn.com/articles/3787120

### 工具与开源仓库

- AWS Greenlight：用可验证规则阻止 agent 越权行动。https://ai-tldr.dev/releases/aws-greenlight-agents-preview/
- Claude Managed Agents 在 Amazon Bedrock 进入 beta。https://ai-tldr.dev/releases/anthropic-claude-managed-agents-bedrock/
- Claude Code 2.1.333：增加 REVIEW.md 等。https://ai-tldr.dev/releases/anthropic-claude-code-2-1-333/
- Hetzner Inference API：在欧洲自有机房按 token 卖开放权重推理。https://ai-tldr.dev/releases/hetzner-inference-api/
- Belfort Bel-0：在加密数据上跑 Llama 3.1 8B 对话。https://ai-tldr.dev/releases/belfort-bel-0/
- Meta Muse Charm 开售（$299 口袋设备）。https://ai-tldr.dev/releases/meta-muse-charm-on-sale/
- ChatGPT 增加按城市搜索现场活动。https://ai-tldr.dev/releases/openai-chatgpt-live-events-search/

### 论文、行业与简报

- Maarten Grootendorst：Agent Harness 图解比较。https://ai-tldr.dev/releases/maarten-grootendorst-visual-guide-agent-harnesses/
- George Hotz 称前沿模型已在他在意的任务上超过自己。https://ai-tldr.dev/releases/geohot-ai-is-smarter-than-me/
- NVIDIA 要求非美 neocloud 运行 Fleet Intelligence 做出口合规位置检查。https://ai-tldr.dev/releases/nvidia-export-compliance-fleet-intelligence-neoclouds/
- **来源：Latent Space**（11-30 22:02 GMT，本窗口新简报）：《Situational Awareness: 2 years in to "The Decade Ahead"》，回顾 Leopold Aschenbrenner 文本发布两年后哪些判断被言中、为何预期 2027 更快、以及投资者分歧。https://latent.space/p/ainews-situational-awareness-2-years-in-to-the-decade-ahead/ 、页面：https://latent.space/news/

## Agent 用例动态

本窗口 Agent Use Cases 新条目 **18** 条（RSS 共 60 条）。今天的主题很集中：一是销售／获客自动化（n8n + Claude 做线索评分与外展，有团队称因此拿到新的企业客户），二是差旅与酒店预订（Google AI Mode、ChatGPT Agent、对接 Claude／ChatGPT 的商务差旅代理 Otto），三是用 Claude Code 或自建 agent 做工程（开源重制游戏、GPU 甘特图组件、给代码库生成说明网站）。另外还有约会匹配、移民表格、房产中介多 agent、以及用 Zapier Agents 做运维值班。与安全更相关的是：**生产环境里用 agent 做事件响应时需要大量护栏**；浏览器／预订类 agent 会登录第三方网站，权限与确认环节值得单独看。

### 安全与运维（相关）

- 用 Zapier Agents 做 DevOps 事件响应、主动监控，以及每天 8 点向频道发送摘要；文中写明事件响应需要很多护栏。https://agentusecases.ai/use-case/run-devops-incident-response-and-monitoring-with-zapier-agen
- 用 Make 从每日约 500 封投诉邮件提取类型与情绪，并可开 GitHub 工单和 Slack 通知。https://agentusecases.ai/use-case/triage-customer-complaint-emails-and-log-sentiment-automatic

### 销售与运营

- n8n + Claude 做企业获客与外展，监控目标公司招聘看板。https://agentusecases.ai/use-case/automate-enterprise-prospecting-and-outreach
- 线索生成与资格评分。https://agentusecases.ai/use-case/automate-lead-generation-and-qualification
- n8n + Claude 对表单线索打 0–100 分并路由到销售或培育，延迟从约 48 小时降到约 2 分钟。https://agentusecases.ai/use-case/score-and-route-inbound-sales-leads-automatically
- 用并行浏览器 agent 为创始人找买家并起草外展邮件（需人工确认再发送）。https://agentusecases.ai/use-case/find-buyers-and-draft-outreach-emails-for-founders

### 差旅与生活

- Google AI Mode 在美国用对话订酒店并用 Google Pay 完成。https://agentusecases.ai/use-case/book-hotels-through-conversation-in-google-ai-mode
- Otto：从 Claude 或 ChatGPT 预订商务机票、酒店和租车（厂商描述）。https://agentusecases.ai/use-case/book-business-flights-hotels-and-cars-from-claude-or-chatgpt
- ChatGPT Agent 登录预订网站比价并下单（发布介绍，非单笔完整案例）。https://agentusecases.ai/use-case/browse-and-book-hotels-flights-and-tours-with-chatgpt-agent
- 约会应用里让双方的 agent 先代为探索匹配度。https://agentusecases.ai/use-case/let-ai-agents-explore-dating-compatibility-for-you
- 用 ChatGPT 填写 USCIS I-751，以及起草向议员求助的材料。https://agentusecases.ai/use-case/fill-out-a-uscis-i-751-form-with-chatgpt 、https://agentusecases.ai/use-case/request-congressional-help-with-uscis-case-using-chatgpt

### 工程与内容

- 用 Claude Code 重制开源版 Dune 2000（OpenD2K）。https://agentusecases.ai/use-case/rebuild-dune-2000-as-an-open-source-game-with-claude-code
- 用自建 agent 平台做 Rust／WASM GPU 甘特图组件。https://agentusecases.ai/use-case/build-a-gpu-gantt-chart-component-with-ai-agents
- 让编码 agent 生成面向人的项目说明网站。https://agentusecases.ai/use-case/generate-a-project-explainer-website-with-an-agent
- 从爬站到 CMS 发布的 SEO 工作流；以及准备并排期已批准的社媒内容。https://agentusecases.ai/use-case/automate-the-full-seo-workflow-from-crawl-to-cms-publish 、https://agentusecases.ai/use-case/prepare-and-schedule-approved-social-media-posts-with-an-age
- 用 Relevance AI／Make／Airtable 五个无代码 agent 运转房产中介流程。https://agentusecases.ai/use-case/run-a-real-estate-agency-with-five-no-code-ai-agents

## 地址／IoC 汇总

未见可核验的公开 IoC（无需要原样抄录的样本哈希、C2 域名／IP 或钱包地址）。加拿大 NEXCOL、SAP、Bazaarvoice／dm、Xerox 过期域名等事件均以官方或新闻报道为准，本期未从可靠来源抄到具体 IoC。地下论坛的数据库售卖宣称不予采信为 IoC。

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

- X Latest CVE／POC／exploit／0day：query (CVE OR POC OR exploit OR 0day OR 0-day) -is:retweet，start_time=2026-11-30T23:00:00Z，end_time≈2026-12-01T23:05:00Z；Latest 25 条仅约 2 分钟，已加 CVE-2026 Latest／relevancy 与 UEFI、USB2Shell、Gemini CLI、Vite、FreeIPA、vCenter 等主题补搜。
- X Latest 工具：query 含 url:github.com 与 red team／nuclei／C2 等；Latest 约 24 小时（15 条），已加 relevancy（17 条）。
- X Latest 威胁：query "malware analysis" OR "threat report" OR "threat actor"；Latest 约 2.3 小时，relevancy 约覆盖 22 小时以上，并定向检索加拿大事件与 CrowdStrike 报告。
- LWiS List：list:1239330068461244424 -is:retweet，连续翻页加 end_time 切片，覆盖约 11-30 23:39–12-01 22:38 UTC（约 23 小时）。
- SecureFlow all：https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200 （200，200 条，48 小时窗口新 22）
- SecureFlow community 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=community （200；6 个有效源合计 600 条，新 7；吾爱破解已跳过）
- SecureFlow blog 源列表：https://secureflow.scope-sentry.top/api/rss/category?category=blog （200；11 个有效源合计 367 条，7 天窗口新 8，均为 ZDI；微信公众号已跳过）
- pwn.watch RSS：https://pwn.watch/feed.xml （200，50 条；lastBuildDate 2026-11-10 01:13:32 GMT，本窗口无新条目）；JSON：https://pwn.watch/feed.json
- ExploitGrid exploits：https://api.exploitgrid.net/api/exploits?page=1&limit=100 （200，100 条，48 小时窗口新 36）
- ExploitGrid KEV 期限：https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines （200，第一页 10 条，共 26）
- nday.land Just moved：https://www.nday.land/?since=48h （200，4 页，窗口内新阶段变化 92，窗口外置顶 8）
- XFeed data.json：https://xfeed.ai/data.json （筛 kind=opensource；换 UA + Referer 后仍 403，新开源 0）；页面：https://xfeed.ai/?kind=opensource
- 资源雷达 RSS：https://fuzhang.net/Radar/rss.xml （200，快照 50 条，跨度约 183.9 分钟，过筛高信号 2）；页面：https://fuzhang.net/Radar/
- Latent Space 新闻订阅源：https://latent.space/feeds/news.xml （200，窗口新简报 1）；页面：https://latent.space/news/
- CISA KEV JSON：https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json （200，1810 条，dateReleased 2026-11-30T19:44:39.2733Z，本窗口新增 0）
- AI/TLDR Atom：https://ai-tldr.dev/feed.xml （200，50 条，窗口新 28，其中 security 1；部分 releases 页 403）
- Agent Use Cases RSS：https://agentusecases.ai/feed.xml （200，60 条，窗口新 18）
- 阮一峰 Atom（仅核验，周二不出节）：https://www.ruanyifeng.com/blog/atom.xml （200；最新第 421 期已在 seen_ids）

---

落盘：box /home/box/workspace/security-watch/reports/2026-12-01-x-security-digest.md（非空）；本机副本已拷贝到 /Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-01-x-security-digest.md，读回字节数与 SHA-256 与 box 一致。验收：采集、链接核验、成稿结构、落盘与交付全部通过。
