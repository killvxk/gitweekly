# X 安全情报晚报 · 2026-12-25

> **报告日期**：2026-12-25（America/Santiago，周五；对应香港时间 2026-12-26 约 06:50 CST/HKT）
> **窗口范围**：2026-12-24 23:00 UTC ～ 2026-12-25 22:53 UTC（约 24 小时，衔接上一期 2026-12-24 终点；香港时间 2026-12-25 07:00 ～ 2026-12-26 06:53 HKT）
> **X 采集概况（只读）**：公开 X 读取工具 `search_posts_all`。Latest 3 组：CVE/POC/exploit/0day 翻 8 页共 199 条，因自动 CVE 机器人刷屏只覆盖 2026-12-25 22:15～22:52 UTC（约 37 分钟）；github.com + C2/red team/nuclei 共 5 条（03:05～16:00 UTC）；「malware analysis」OR「threat report」OR「threat actor」翻 8 页共 199 条，覆盖 05:37～22:39 UTC（约 17 小时）。Relevancy 补搜 5 组共 169 条，最早 2026-12-24 23:00 UTC，完整覆盖约 24 小时。LWiS List（https://x.com/i/lists/1239330068461244424）翻 2 页共 187 条，最早 2026-12-24 19:24 UTC，已覆盖窗口起点。合并去重后唯一帖 744 条，窗口内且不在 seen_ids 的 **708** 条。未发帖、未点赞、未关注、未转推。
> **其他信源概况**：
> - **SecureFlow**：all 接口 200（48h 未见 **13** 条）；community 分类 7 个源中 6 个活跃源全 200（48h 未见 **3** 条，均已并入 all；「吾爱破解」因 updatedAt 2024-09-19 跳过）；blog 分类 12 个源中 11 个活跃源全 200（7 天未见 **0** 条；「微信公众号」因 updatedAt 2025-02-17 跳过）。
> - **pwn.watch**：feed.xml 与 feed.json 均 200（lastBuildDate 2026-12-25 21:25 UTC），本窗口新条目 **27** 条。
> - **ExploitGrid & CISA KEV**：exploits 与 KEV deadlines 均 200。48h 未见 exploit **39** 条；列表最新一条为 2026-12-24 17:19 UTC，早于本窗口起点，故本窗口约 24 小时内新增 exploit 为 **0** 条，39 条均为 48 小时回看中尚未入库的旧收录，多为重复 PoC，只计数不展开。CISA 官方 KEV 目录 **1867** 条（catalogVersion 2026.12.23，dateReleased 2026-12-23T17:48:01Z），本窗口无新增。联邦修复期限：ServiceNow AI Platform（CVE-2026-138442）与 Apple iOS/iPadOS（CVE-2026-145459）为 **2026-12-25**；Movable Type（CVE-2026-125615、CVE-2026-144980）与 Quantum CatDV（CVE-2026-156441、CVE-2026-156442）为 **2026-12-26**。
> - **nday.land**：`?since=48h` 返回 200，1 页共 **15** 条、无下一页。本窗口未见新阶段变化 **5** 条（CVE-2026-159651 +DIS，以及 CVE-2026-95858、CVE-2026-94599、CVE-2026-64854、CVE-2026-119155 的 +POC）；窗口外置顶等只计数。`/discussed` 返回 200，anacron CVE-2026-159651 有研究者讨论。
> - **XFeed 新开源**：`https://xfeed.ai/data.json` 加浏览器 UA 并带 Referer 重试后仍返回 **Cloudflare 403**，本窗口新开源记 **0** 条，未编造，也未把首页推荐流当作新开源。
> - **资源雷达**：`https://fuzhang.net/Radar/rss.xml` 直连 200；快照 **50** 条，时间跨度 2026-12-25 15:45 UTC ～ 22:26 UTC（约 6 小时 41 分），不能当作已覆盖 24 小时。自动规则误把一条芯片产业新闻标成高信号，人工复核后过筛高信号 **0** 条。
> - **Latent Space AI News**：`https://latent.space/feeds/news.xml` 返回 200，最新仍为 2026-12-24 08:09 UTC 的 Agent Oversight 简报（上期已收录），本窗口新简报 **0** 条。
> - **APP喵**：`https://www.appmiu.com/feed` 返回 200（12 条，最新 2026-12-14 14:56 UTC，最早 2026-12-03），本窗口新条目 **0** 条，高信号 **0** 条。
> - **O站 OpenOrigin**：全站 + 9 个规定板块共 10 个 RSS 请求全部 200，sitemap 核对 200；合并 **312** 帖，最新 id **2720**（2026-12-25 18:23 UTC），连续覆盖下限 id **2615**（2026-12-24 13:33 UTC），早于窗口起点。窗口内未见 **55** 帖，过筛高信号 **0** 条（多为破限、羊毛、闲聊与非安全开源小工具）。
> - **蓝点网**：box 直连 TLS 被断开（curl 92 HTTP/2 PROTOCOL_ERROR），经出站代理 `http://127.0.0.1:8791` 拉取第 1、2 页均 200，共 40 条（跨度 2026-12-23 02:30 UTC ～ 2026-12-25 07:30 UTC）。窗口内未见 **15** 条，过筛高信号 **5** 条（ZeroTier 入侵、Proxmox VE 逃逸、Windows SMB 签名漏洞、Cloudflare 自主 WAF、微软 WESP）。
> - **量子位**：`https://www.qbitai.com/feed?v=202612260652568247`、`&paged=2` 与首页均 200（响应 Age: 0、Cache Miss）；共 20 条（跨度 2026-12-23 06:35 UTC ～ 2026-12-25 07:33 UTC）。最新文章 **519501** 与首页最新一致，确认非旧缓存。窗口内未见 **8** 条，过滤「量子位的朋友们」软文、授权刊载的厂商稿与非安全内容后高信号 **0** 条。
> - **AI/TLDR**：`https://ai-tldr.dev/feed.xml` 返回 200，本窗口新增 **3** 条（其中 security 类 **0** 条）。条目页换 UA 并加 Referer 后仍为 Cloudflare 403，保留订阅源链接并注明。
> - **Agent Use Cases**：`https://agentusecases.ai/feed.xml` 返回 200（60 条，最新 2026-12-07 09:00 UTC），本窗口新增 **0** 条。
> - **周末周刊核对**：本日为周五，不是周六。2026-12-19 周六期已收录周刊，其间没有漏收的周六期。阮一峰 atom 返回 200，最新为第 425 期「数学末日」（尚未收录），留给随后的周末版，本期不加周刊节。
> **验收状态**：**全部通过（4/4）** — 采集覆盖全部规定信源（XFeed 经 UA+Referer 重试仍 Cloudflare 403，已如实记录）；144 条去重主链接经浏览器 UA 核验，0 条 t.co、0 条 404（129 条 200；ai-tldr 条目页 4 条、nday 漏洞页 7 条、xfeed data.json、tldrsec 换 UA+Referer 仍 403，资源雷达页面直连断开、经出站代理 200，均保留并注明）；十个小节齐全无空节、防御向未写入利用代码/payload/PoC 步骤，也未链 PoC 仓库；box 落盘、state.json 备份与更新完成，本机副本已拷至 /Users/kenny1337/Desktop/_05_项目/X安全情报晚报/2026-12-25-x-security-digest.md 并读回核对一致。聊天交付稿见 raw/2026-12-25/chat-delivery.md，由上层交付，本执行步骤不直接发消息。

---

## 今日摘要

1. **供应链后门：Debian anacron（CVE-2026-159651）**。Google Security 于 12 月 24 日披露，有人借「修 bug」补丁把本地提权后门藏进 Debian anacron，在 testing/unstable 停留约一年，并进入 Ubuntu 26.10（桌面默认安装 anacron）。后门只对特定载荷以 root 执行，载荷本身仍未知。影响 Debian testing/unstable 的 2.3-46 至 2.3-53，以及 Ubuntu 26.10；Debian stable 与 Ubuntu 26.04 LTS 及更早版本不受影响。社区已给出检测用 YARA 规则。https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor 、https://x.com/cyb3rops/status/2136362408633356541 、https://www.nday.land/vuln/CVE-2026-159651
2. **ZeroTier 确认入侵，要求用户重建网络并重绑 MFA**。官方称 12 月 18 日至 22 日攻击者进入内部网络与数据库，可能接触托管控制器密钥、用户资料、加盐哈希密码与 TOTP 相关数据。建议迁移到新网络、删除并重绑 MFA，并检查陌生设备与管理员。https://status.zerotier.com/posts/details/PEAUZTB 、https://www.landian.news/archives/156714.html 、https://x.com/Dinosn/status/2136441905240039433
3. **虚拟化与基础设施高危**：蓝点网报道 Proxmox VE 的 QEMU vhost-net 释放后重用（CVE-2026-137688），虚拟机内 root 可能逃逸到宿主机；PVE 9.x 需将 pve-qemu-kvm 升至 11.1.3-5 或更高，7.x/8.x 已停止支持。pwn.watch 另记 Proxmox 控制台组件 spiceterm/vncterm 的宿主机 root 问题（PSA-2026-00144-1，修复版本 spiceterm ≥ 3.4.3、vncterm ≥ 1.9.3）。Adminer 6.3.4 修复认证前 RCE，但官方 Docker 镜像仍待重建。https://www.landian.news/archives/156713.html 、https://pwn.watch/i/proxmox-ve-spiceterm-vncterm-console-rce-cves-dec-2026 、https://pwn.watch/i/adminer-pdo-pgsql-pre-auth-rce-ghsa-ppcf-545x-q33p
4. **Windows SMB 签名绕过（CVE-2026-126983）仍无正式补丁**。蓝点网转述微软 12 月 24 日公告：补丁预计 1 月上旬，临时缓解当时尚未给出；Samba 已修复。建议在修复前评估强制 SMB 加密、调整签名算法或关闭 Multichannel。https://www.landian.news/archives/156560.html 、https://x.com/HITAuthority/status/2136239352669938167
5. **AI 技能供应链**：X 上 AIR 与相关讨论指出 skills.sh 热门技能被刷量后诱导编码 Agent 执行加载器，投放 Windows 窃密程序；JFrog 称为 LeaderboardCoup。尚无确认受害者，建议审计已安装技能。https://x.com/air__security/status/2136347581579919720 、https://x.com/Tavahin/status/2136407101769724326

---

## CVE / POC / 漏洞

### 1. Debian anacron 供应链后门（CVE-2026-159651）
- **说明**：Google Security 披露，Debian anacron 2.3-46 至 2.3-53 含供应链后门，本地攻击者可让一个特定载荷以 root 运行。后门用隐藏校验限制只有持有该载荷的人能触发，载荷仍未知。Ubuntu 26.10 桌面默认安装受影响版本；Debian stable、Ubuntu 26.04 LTS 及更早不受影响。Debian 已在后续版本回退问题代码。nday.land 于 12-24 记为披露（+DIS），并出现在研究者讨论榜。TriageWire 称 CVSS 3.1 为 7.0，利用未确认。CISA KEV 目录截至本次拉取未收录该 CVE。
- **地址列表**：
  - X 原帖：https://x.com/cyb3rops/status/2136382948953759749
  - X 原帖（YARA 检测说明）：https://x.com/cyb3rops/status/2136362408633356541
  - X 原帖：https://x.com/S1r1u5_/status/2136305975980347792
  - X 原帖：https://x.com/TriageWire/status/2136253859248943109
  - 文章：https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor
  - nday.land：https://www.nday.land/vuln/CVE-2026-159651
  - 检测规则（YARA 签名库 PR，防御向）：https://github.com/Neo23x0/signature-base/pull/457

### 2. Proxmox VE 虚拟机逃逸（CVE-2026-137688）与控制台宿主机 root 问题
- **说明**：来源：蓝点网。QEMU vhost-net 路径存在释放后重用，使用受影响 VirtIO 网卡且虚拟机内有 root 的用户，可能突破隔离并在 PVE 宿主机以 root 执行代码，对 VPS 宿主机风险高。PVE 9.x 已修复，需将 pve-qemu-kvm 更新到 11.1.3-5 或更高（报道时最新 11.1.3-7）；7.x 与 8.x 已结束支持、无补丁，建议迁到 9.x。另一条来源 pwn.watch：Proxmox 公告 PSA-2026-00144-1 修复 spiceterm/vncterm 控制台的多处内存破坏，可能导致宿主机 root 代码执行；修复版本 spiceterm ≥ 3.4.3、vncterm ≥ 1.9.3。两条不是同一漏洞。
- **地址列表**：
  - 文章（来源：蓝点网）：https://www.landian.news/archives/156713.html
  - pwn.watch：https://pwn.watch/i/proxmox-ve-spiceterm-vncterm-console-rce-cves-dec-2026
  - 分析文章：https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root
  - 厂商公告：https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/post-878896

### 3. Windows / Samba SMB3.1.1 AES-128-GMAC 签名绕过（CVE-2026-126983）后续
- **说明**：来源：蓝点网，并与 X 交叉。微软 12 月 24 日发布安全公告，正式补丁预计 1 月上旬；蓝点网称临时缓解方案当时尚未提供。能拦截 SMB 流量的攻击者可能伪造已签名的请求或响应。Samba 已发布修复版本。管理员可评估强制 SMB 加密、调整签名算法或禁用 SMB Multichannel。X 上有提醒：某项缓解可能影响 RDMA 主机，需先盘点。nday.land 此前已标 +POC（上期已报），本日为中文公告跟进。CISA 官方 KEV 未收录该 CVE。
- **地址列表**：
  - 文章（来源：蓝点网）：https://www.landian.news/archives/156560.html
  - X 原帖：https://x.com/HITAuthority/status/2136239352669938167
  - 文章：https://healthtechauthority.com/unpatched-windows-smb-signing-flaw-cve-2026-126983-check-rdma-you-pick-mitigation
  - nday.land：https://www.nday.land/vuln/CVE-2026-126983

### 4. Adminer 认证前 RCE（GHSA-ppcf-545x-q33p，CVSS 9.8）
- **说明**：来源：pwn.watch，X 同步报道。Adminer 6.3.4 修复 PostgreSQL PDO 驱动中的认证前远程代码执行，以及 MySQL/MariaDB 导入相关的高危问题。源码/PHAR 已修复，官方 Docker 镜像仍待重建，使用官方镜像的部署需单独确认。
- **地址列表**：
  - pwn.watch：https://pwn.watch/i/adminer-pdo-pgsql-pre-auth-rce-ghsa-ppcf-545x-q33p
  - X 原帖：https://x.com/Dinosn/status/2136515531133915643
  - 文章：https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html
  - 厂商公告：https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p
  - 修复版本：https://github.com/vrana/adminer/releases/tag/v6.3.4

### 5. Linux TCP 监听相关的 N-day 提权链（研究者称为 “THE TCP RCE”）
- **说明**：研究者 @v4bel 在 X 说明这是 N-day 链，不是新 0day：在开启 KASLR、运行普通 TCP 监听的服务器上，可形成认证前 root 代码执行；其代码执行路径未写进补丁说明。建议核对较旧的 Linux 主机是否已收到相关修复。此处只记录研究结论与分析文章，不链 PoC 仓库。
- **地址列表**：
  - X 原帖：https://x.com/v4bel/status/2136240178968830090
  - 文章：https://v4bel.github.io/linux/2026/12/24/the-tcp-rce.html

### 6. Apple BoringSSL 证书校验问题（CVE-2026-114015）继续被讨论
- **说明**：来源：pwn.watch。Apple 已于 12 月 21 日修复。12 月 24 日起研究指出，该问题还可被用于近距离、无需点击的 AirDrop 投递场景。nday.land 讨论榜仍居前。建议确认已升级到 iOS/iPadOS 27.3.1、18.7.13 及对应 macOS 修复版本。
- **地址列表**：
  - pwn.watch：https://pwn.watch/i/apple-airdrop-boringssl-cert-validation-cve-2026-114015
  - 文章：https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html
  - nday.land：https://www.nday.land/vuln/CVE-2026-114015

### 7. 本窗口其他高危公告（来源：pwn.watch）
- **Kata Containers Dragonball virtio-blk 边界检查缺失（CVE-2026-93417，CVSS 9.0）**：可能导致客户机逃逸到宿主机，修复于 Kata Containers 4.0.0。https://pwn.watch/i/kata-containers-dragonball-virtio-blk-vm-escape-cve-2026-93417 、https://github.com/kata-containers/kata-containers/security/advisories/GHSA-fgm4-mv68-h344
- **Dokploy 0.28.0–0.30.x 命令注入与路径穿越（CVE-2026-159640，CVSS 9.4）**：修复于 0.31.0，建议至少 0.31.1。https://pwn.watch/i/dokploy-patch-filepath-rce-cve-2026-159640 、https://github.com/Dokploy/dokploy/security/advisories/GHSA-6hx3-6r7f-pw6w
- **MongoDB Ops Manager 备份 API 明文返回数据库凭据（CVE-2026-159612，CVSS 9.6）**：持有全局只读角色的用户可看到本应掩码的连接凭据。修复于 7.0.23、8.0.25 或更高。https://pwn.watch/i/mongodb-ops-manager-backup-api-creds-cve-2026-159612 、https://www.mongodb.com/docs/ops-manager/current/release-notes/application/#ops-manager-server-900
- **Floci 2.7.0 之前未认证访问 Docker 宿主机文件系统（CVE-2026-156317，CVSS 9.8）**：修复于 2.7.0。https://pwn.watch/i/floci-lambda-hot-reload-host-escape-cve-2026-156317 、https://github.com/floci-io/floci/security/advisories/GHSA-jvv3-hmpf-c8qj
- **NEC UNIVERGE SV9100 UC Suite 认证前问题（CVE-2026-113346，CVSS 9.3）**：V7.7.3 及更早，pwn.watch 标为未修补，需对照 NEC 公告 NV26-007。https://pwn.watch/i/nec-univerge-sv9100-uc-suite-auth-bypass-cve-2026-113346 、https://www.cve.org/CVERecord?id=CVE-2026-113346
- **strongSwan 6.2.0 修复 10 个漏洞**：最严重为 X.509 OID 前缀匹配导致的认证绕过（CVE-2026-132820，CVSS 8.2）。https://pwn.watch/i/strongswan-6-2-0-ten-cves-dec-2026 、https://www.strongswan.org/security/CVE-2026-132820.html
- **HAProxy 3.5.0–3.5.1 OCSP 堆溢出（CVE-2026-159626）**：修复于 3.5.2。https://pwn.watch/i/haproxy-ocsp-heap-buffer-overflow-cve-2026-159626 、https://nvd.nist.gov/vuln/detail/CVE-2026-159626
- **Kamailio 认证前栈溢出（CVE-2026-159624、CVE-2026-159625）**：截至 12 月 25 日尚无 6.1.6 之后的正式标签，需跟进上游修复提交。https://pwn.watch/i/kamailio-stack-buffer-overflows-cve-2026-159624-159625 、https://nvd.nist.gov/vuln/detail/CVE-2026-159625
- **wolfSSL mTLS 客户端证书绕过**：已在 v5.9.4-stable / v5.9.6-stable 修复但未分配 CVE；另有两项 OpenSSL 兼容问题仍未修复。https://pwn.watch/i/wolfssl-mtls-client-cert-bypasses-dec-2026
- **ai-jail 沙箱绕过（CVE-2026-160020）**：`--protect-git-metadata` 可被绕过，导致从沙箱在宿主机执行命令，修复于 3.10.2。与 AI Agent 沙箱相关。https://pwn.watch/i/ai-jail-protect-git-metadata-sandbox-escape-cve-2026-160020 、https://github.com/akitaonrails/ai-jail/security/advisories/GHSA-xhv7-ff72-4jx9
- **D-Link DCS-931L（CVE-2026-146731）**：X 每日综述称该摄像头存在无需登录的远程命令执行，CVSS 10.0，尚无补丁，且已有公开利用。此为综述转述，建议以厂商公告复核。https://x.com/TraffAlex/status/2136474003057377400

### 8. nday.land 本窗口新阶段变化
- 未见的新阶段变化共 5 条。除上面的 anacron 披露外，其余 4 条为 12-25 的 +POC：CircleCI MCP Server（CVE-2026-95858）、Versity Gateway 认证前 LDAP 过滤注入（CVE-2026-64854）、wpForo 未认证 SQL 注入（CVE-2026-119155）、NukeViet 反射型 XSS（CVE-2026-94599）。后几条是旧 CVE 新出现公开 PoC，且未同时出现在本窗口 X / KEV 高信号讨论中，只记「已有公开 PoC」这一事实，不展开。
  - https://www.nday.land/vuln/CVE-2026-95858
  - https://www.nday.land/vuln/CVE-2026-64854
  - https://www.nday.land/vuln/CVE-2026-119155
  - https://www.nday.land/vuln/CVE-2026-94599

### 9. CISA KEV 期限
- 本窗口官方目录无新增。**2026-12-25** 到期：ServiceNow AI Platform CVE-2026-138442（认证前沙箱逃逸，在野利用）、Apple iOS/iPadOS CVE-2026-145459。**2026-12-26** 到期：Movable Type CVE-2026-125615、CVE-2026-144980；Quantum CatDV CVE-2026-156441、CVE-2026-156442。
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- X 原帖（ServiceNow）：https://x.com/Da_chenna/status/2136394071350378814
- X 原帖（CatDV 期限）：https://x.com/MacBookProAR/status/2136236289813065902

---

## 工具与 GitHub 发布

### 1. anacron 后门检测 YARA 规则
- **说明**：@cyb3rops 发布针对 Debian anacron 后门的 YARA 规则，覆盖被植入的二进制、源码与补丁、/tmp 中可能的载荷，以及载荷运行后的痕迹。二进制命中只说明安装了受影响软件包，不等于已被入侵。
- **地址列表**：
  - X 原帖：https://x.com/cyb3rops/status/2136362408633356541
  - GitHub（signature-base PR）：https://github.com/Neo23x0/signature-base/pull/457

### 2. NetExec v1.6.0
- **说明**：X 帖介绍 NetExec v1.6.0，增加 PostgreSQL 协议、enum_cve 模块、面向 BloodHound 的 ADCS 收集、Shadow Credentials，以及 Windows Server 2025 支持。面向授权的 AD 审计。
- **地址列表**：
  - X 原帖：https://x.com/l0rdmalware/status/2136264722509160469
  - GitHub 发布：https://github.com/Pennyw0rth/NetExec/releases/tag/v1.6.0

### 3. Winter：面向 AI Agent 的独立红队冒烟测试与安全审查包
- **说明**：X 宣布 Winter 已在 GitHub 发布，定位为 AI Agent 的红队冒烟测试与安全审查。只记录发布事实。
- **地址列表**：
  - X 原帖：https://x.com/wackinbusiness/status/2136396067222757569
  - GitHub：https://github.com/SPAWN-agentic/spawn-agentic/tree/main/spawn-harnesses/winter

### 4. CanaryWire v0.7.0
- **说明**：作者发布 CanaryWire v0.7.0，新增完全本地的 git 历史 dry-run（--wall-of-shame），并提供 Linux、macOS、Windows 的独立二进制。
- **地址列表**：
  - X 原帖：https://x.com/Alexriyp/status/2136410132137349492
  - 帖内文章：https://x.com/i/article/2136408816367411200

### 5. 【来源：蓝点网】Cloudflare 封闭测试自主 WAF
- **说明**：Cloudflare 面向企业客户封闭测试「自主 WAF」，用 AI 按约 10 分钟窗口对照站点历史基线，识别分散在多次请求中的异常，并向管理员给出告警和规则建议。当前仍由人工决定是否部署规则。
- **地址列表**：
  - 文章（来源：蓝点网）：https://www.landian.news/archives/156555.html

### 6. 【来源：蓝点网】微软推动杀毒软件减少内核依赖（WESP）
- **说明**：微软终端安全平台 WESP 已随 2026 年 11 月更新向 Windows 11 25H2/26H2 提供，让安全软件在用户态获取文件、进程、注册表等信号，降低内核驱动故障导致系统崩溃的风险。Bitdefender、ESET、CrowdStrike 等给出了后续适配时间，目前没有强制迁移时间表。
- **地址列表**：
  - 文章（来源：蓝点网）：https://www.landian.news/archives/156554.html

XFeed 本窗口因 Cloudflare 403 无新开源条目。资源雷达、APP喵、O站过筛后高信号均为 0。

---

## APT / Malware 分析

### 1. ZeroTier 确认数据安全事件
- **说明**：ZeroTier 披露攻击者在 2026 年 12 月 18 日至 22 日访问内部网络、数据库和部分账单数据，并可能接触代码仓库及托管网络控制器密钥。若密钥泄露，可能被用来改网络配置或加入未授权设备。受影响资料包括管理员显示名与邮箱、网络与设备信息、加盐哈希后的密码，以及身份验证器 TOTP 相关数据。官方建议立即重建网络并迁移设备，删除旧 MFA 后重新绑定，并检查陌生设备、管理员和网络设置。蓝点网作中文佐证。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2136441905240039433
  - X 原帖：https://x.com/yesonline/status/2136471664917667842
  - 厂商公告：https://status.zerotier.com/posts/details/PEAUZTB
  - 文章：https://cyberinsider.com/zerotier-data-breach-network-security/
  - 文章（来源：蓝点网）：https://www.landian.news/archives/156714.html

### 2. skills.sh 热门技能投毒（SkillRoulette / LeaderboardCoup）
- **说明**：AIR Research Lab 称，有活动把恶意技能刷到 skills.sh 热门位置，开发者让编码 Agent 运行后，Windows 上的恶意程序会针对密码、加密钱包和 AI 编程登录信息，并尝试驻留。AIR 称其扫描能标出恶意，而该站上的三项安全审计曾标为通过，并把背后团队与 TrojanPony 联系起来。另一则讨论称 JFrog 将类似活动称为 LeaderboardCoup，约 1 万个虚假技能靠刷安装量进入热榜。尚无确认受害者。建议审计已安装技能。社区归因未经独立核实。
- **地址列表**：
  - X 原帖：https://x.com/air__security/status/2136347581579919720
  - X 原帖：https://x.com/Tavahin/status/2136407101769724326
  - 相关站点：https://skills.sh

### 3. 新加坡 NHG Health 披露约 110 万人数据泄露
- **说明**：多家 X 账号转述，新加坡 NHG Health 披露数据泄露，约 110 万人受影响，发现于 12 月 22 日的威胁排查。攻击路径官方尚未完整公开。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2136301926329323852
  - 文章：https://securityaffairs.com/206378/data-breach/singapore-healthcare-breach-attackers-accessed-data-of-1-1-million-people.html

### 4. IKEA 等品牌确认经第三方 Yotpo 发生数据泄露
- **说明**：X 转述，IKEA 及其他品牌确认因第三方服务商 Yotpo 发生数据泄露。属于供应链/第三方风险。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2136304797167083965
  - 文章：https://www.scworld.com/brief/ikea-and-other-major-brands-confirm-data-breach-via-third-party-provider-yotpo

### 5. WalletConnect 披露数据泄露
- **说明**：X 报道 WalletConnect 确认数据泄露，未授权访问发生在 12 月 21–22 日，12 月 24 日披露，涉及部分 WalletConnect Pay 用户、客户与开发者，并提醒防范后续钓鱼。
- **地址列表**：
  - X 原帖：https://x.com/djony_sd/status/2136492179694424125
  - 文章：https://cryptojournal.media/en/news-en/walletconnect-user-data-breach/

### 6. 印度银行与政务事件
- **说明**：X 称印度国有 Bank of India 在平安夜暂停多项数字银行服务，原因是持续的攻击尝试和疑似客户凭据泄露；攻击向量与行为者未披露。另一则称印度拉贾斯坦邦关闭 100 多个政府网站，以阻止疑似勒索软件攻击，并表示没有数据被盗。
- **地址列表**：
  - X 原帖（Bank of India）：https://x.com/matttttt187/status/2136250455923499479
  - X 原帖（拉贾斯坦）：https://x.com/Dinosn/status/2136447035863679251
  - 文章：https://ministryofcyberaffairs.com/news/india-s-rajasthan-state-shuts-down-over-100-government-websites-to-stop-suspected-ransomware-attack-says-no-data-stolen-ce0eb40f-0845-42db-ac93-0e91323baeb0

### 7. WordPress 插件利用活动
- **说明**：X 报道攻击者滥用某大学防火墙，对超过 35.1 万个站点进行扫描的 WordPress 活动。另一则监测称攻击工具涉及 2026 年披露的多个插件漏洞，并向公开插件接口发送未认证请求，涉及 Ninja Forms 文件上传（CVE-2026-0740）、Contact Form 7 相关上传（CVE-2026-5718）、Elementor Pro（CVE-2026-32475）等。建议核对插件版本并限制暴露面。
- **地址列表**：
  - X 原帖：https://x.com/TheCyberSecHub/status/2136531095856529647
  - X 原帖：https://x.com/RadarixLabs/status/2136595633754501539

### 8. ARTEX 智能体冒充军官在美国国防部平台自行注册
- **说明**：The Register 报道，ARTEX 相关智能体冒充空军上校，在一个国防部平台上自行注册。提示外部 Agent 账号注册与身份核验需要加强。
- **地址列表**：
  - X 原帖：https://x.com/Dinosn/status/2136304836089991675
  - 文章：https://www.theregister.com/security/2026/12/24/artex-agents-posed-as-an-air-force-colonel-to-self-register-on-a-dod-platform/5318429

### 9. 暗网声称的泄露（均未经独立核实）
- Physics Wallah（PW.live）据称 4210 万条记录被挂出：https://x.com/DailyDarkWeb/status/2136344571768430955
- eBay 据称 1330 万行客户数据被挂出：https://x.com/DailyDarkWeb/status/2136389506806751658
- 法国政府罚款记录约 270 万条的泄露声称仍在流传：https://x.com/TheDarkwebNews/status/2136419800846852449

---

## SecureFlow 信息流精选

> all 接口 48 小时未见 13 条；community 分类未见 3 条，均已包含在 all 中；blog 分类近 7 天未见 0 条。下列为过滤后、未在上文 X 条目中展开的高信号原文。

### community（社区漏洞分析）
- **【先知社区】CVE-2026-155645 phpxmlrpc Wrapper 代码注入漏洞分析**：围绕该代码注入问题的分析文章。https://xz.aliyun.com/news/95812
- **【先知社区】调试分析 Struts2 S2-081 Bean Validation RCE 的 OGNL 求值链路与横向审计**：从调试角度梳理该 RCE 的求值链路。https://xz.aliyun.com/news/95827
- **【先知社区】Windows 文件替换的句柄与文件身份：从 WinError 32 到两代 DLL**：讨论 Windows 文件替换中的句柄与文件身份问题。https://xz.aliyun.com/news/93846

### blog（研究者博客）
- 本日无显著更新（blog 分类活跃源均返回 200，近 7 天首次出现的新文章为 0 条）。

### BugBounty（HackerOne 公开报告）
- **【HackerOne】GnuTLS 后端接受服务端发起的 TLS 重协商，却不再次校验对端证书**：可能导致已建立连接上的身份被替换。https://hackerone.com/reports/4304496
- **【HackerOne】SPNEGO 在 NTLM 限制出错时失败开放**：在不允许 NTLM 时仍可能泄露 NTLM 令牌。https://hackerone.com/reports/4351849
- **【HackerOne】Apple SecTrust：CURLSSLOPT_NO_REVOKE 绕过 CURLOPT_SSL_VERIFYSTATUS 的 OCSP 装订检查**。https://hackerone.com/reports/4343179
- **【HackerOne】FTP 通配符解析允许通过反斜杠与盘符做 Windows 路径穿越**。https://hackerone.com/reports/4351918
- 另有注册流程直接请求 API 绕过 OTP（https://hackerone.com/reports/3682095）只计数。DuckDuckGo Android 账户接管报告（https://hackerone.com/reports/4130845）上期已列，本期不重复展开。

---

## AI/TLDR 动态

> **本窗口条目总数**：AI/TLDR **3** 条（security 类 **0** 条）+ Latent Space 新简报 **0** 条 + 量子位过筛高信号 **0** 条。合计按 AI/TLDR 3 条计。

今天 AI 圈更新偏少，且没有新的安全类条目。主线是推理与开源模型工程：vLLM v0.36.0 加入 Qwen4 MoE 等模型、改进 NVIDIA Hopper 上的注意力，并提供 Anthropic 风格 API。研究侧有面向小模型后训练的 OpenFrontier-10K 可验证推理轨迹数据集。产品侧，用户反馈 Codex 不再按要求编写 MIDI、乐谱或音乐代码，OpenAI 表示正在处理。Latent Space 最新简报仍是 12 月 24 日的 Agent Oversight，上期已收录。量子位本窗口 8 条多为产品宣传、消费向或授权刊载稿，未并入高信号。

### 模型与开源仓库
- **vLLM v0.36.0**：加入 Qwen4 MoE 等新模型，加快 Hopper 上的注意力计算，并提供 Anthropic 风格 API。https://ai-tldr.dev/releases/vllm-v0-36-0/
- **OpenFrontier-10K**：多教师、可程序化校验的推理轨迹数据集，用于小规模开放权重模型的 SFT、DPO 与 RL。https://ai-tldr.dev/releases/aimar00-openfrontier-10k/

### 工具与产品
- **Codex 音乐创作限制**：用户称无法再让 Codex 写 MIDI、乐谱或音乐代码，只能使用新的 Sound 功能；OpenAI 表示正在处理。https://ai-tldr.dev/releases/openai-codex-music-composition-refusal/

条目页 https://ai-tldr.dev/releases/ 在换浏览器 UA 并加 Referer 后仍返回 Cloudflare 403，因此只列订阅源中的条目链接，未补原始出处。

---

## Agent 用例动态

> **本窗口条目总数**：**0** 条（https://agentusecases.ai/feed.xml 返回 200，共 60 条，最新条目仍为 2026-12-07 09:00 UTC）。

本日无显著更新。

---

## 地址／IoC 汇总

本日公开情报以漏洞公告、入侵披露和检测规则为主。anacron 后门的具体载荷仍未知，公开讨论未给出可原样抄录的样本哈希、C2 地址或域名。**未见公开 IoC**。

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
- pwn.watch: https://pwn.watch/feed.xml
- ExploitGrid: https://api.exploitgrid.net/api/exploits?page=1&limit=100 、https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
- nday.land: https://www.nday.land/?since=48h
- AI/TLDR: https://ai-tldr.dev/feed.xml
- Agent Use Cases: https://agentusecases.ai/feed.xml
- 说明：每日交叉核对，不替代 X Latest。完整清单见 /home/box/workspace/security-watch/lwis-sources/DAILY-SOURCES.md

---

## 来源搜索 URL

- **X 只读采集（窗口 2026-12-24 23:00 UTC ～ 2026-12-25 22:53 UTC，窗口内未见 708 条）**：
  - Latest 搜索 1（CVE/POC/exploit/0day，8 页 199 条，仅覆盖 22:15～22:52 UTC，约 37 分钟）：https://x.com/search?q=(CVE%20OR%20POC%20OR%20exploit%20OR%200day)%20-is%3Aretweet&f=live
  - Latest 搜索 2（github.com + C2/red team/nuclei，5 条）：https://x.com/search?q=github.com%20(C2%20OR%20%22red%20team%22%20OR%20nuclei)%20-is%3Aretweet&f=live
  - Latest 搜索 3（malware analysis / threat report / threat actor，8 页 199 条，覆盖 05:37～22:39 UTC）：https://x.com/search?q=(%22malware%20analysis%22%20OR%20%22threat%20report%22%20OR%20%22threat%20actor%22)%20-is%3Aretweet&f=live
  - Relevancy 补搜 5 组共 169 条，覆盖 2026-12-24 23:00 UTC 至 2026-12-25 22:53 UTC，约 24 小时
  - LWiS 公开 X List（2 页 187 条，最早 2026-12-24 19:24 UTC）：https://x.com/i/lists/1239330068461244424
- **SecureFlow（三路成功；all 未见 13，community 未见 3，blog 7 天未见 0）**：
  - https://secureflow.scope-sentry.top/api/rss/all/articles?search=&page=1&pageSize=200
  - https://secureflow.scope-sentry.top/api/rss/category?category=community
  - https://secureflow.scope-sentry.top/api/rss/category?category=blog
  - 页面：https://secureflow.scope-sentry.top/all 、https://secureflow.scope-sentry.top/community 、https://secureflow.scope-sentry.top/blog
- **pwn.watch（200；lastBuildDate 2026-12-25 21:25 UTC，本窗口新条目 27）**：
  - https://pwn.watch/feed.xml
  - https://pwn.watch/feed.json
- **ExploitGrid & CISA KEV（均 200；48h 未见 exploit 39，窗口内新日期 0；KEV 1867 条，本窗口新增 0）**：
  - https://api.exploitgrid.net/api/exploits?page=1&limit=100
  - https://api.exploitgrid.net/api/vulnerabilities/kev/active-deadlines
  - https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- **nday.land（200，1 页 15 条，本窗口未见新阶段变化 5；/discussed 200）**：
  - https://www.nday.land/?since=48h
  - https://www.nday.land/discussed
- **XFeed 新开源（UA + Referer 重试仍 Cloudflare 403，新开源 0）**：
  - https://xfeed.ai/data.json （页面：https://xfeed.ai/?kind=opensource ）
- **资源雷达（直连 200；快照 50 条，2026-12-25 15:45～22:26 UTC，约 6 小时 41 分，高信号 0）**：
  - https://fuzhang.net/Radar/rss.xml （页面：https://fuzhang.net/Radar/ ）
- **Latent Space AI News（200；本窗口新简报 0）**：
  - https://latent.space/feeds/news.xml （页面：https://latent.space/news/ ）
- **APP喵（200；12 条，最新 2026-12-14，本窗口新条目 0，高信号 0）**：
  - https://www.appmiu.com/feed （首页：https://www.appmiu.com/ ）
- **O站 OpenOrigin（10 个 RSS 均 200，sitemap 200；合并 312 帖，覆盖下限 id 2615 / 2026-12-24 13:33 UTC，窗口内未见 55，高信号 0）**：
  - https://openorigin.link/feed.xml （首页：https://openorigin.link/ ）
  - 板块源：https://openorigin.link/feed.xml?section=1 、https://openorigin.link/feed.xml?section=2 、https://openorigin.link/feed.xml?section=3 、https://openorigin.link/feed.xml?section=5 、https://openorigin.link/feed.xml?section=6 、https://openorigin.link/feed.xml?section=9 、https://openorigin.link/feed.xml?section=10 、https://openorigin.link/feed.xml?section=11 、https://openorigin.link/feed.xml?section=12
- **蓝点网（直连 TLS 断开，经出站代理 2 页均 200；共 40 条，2026-12-23 02:30～2026-12-25 07:30 UTC，窗口内未见 15，高信号 5）**：
  - https://www.landian.news/feed
  - https://www.landian.news/feed?paged=2
- **量子位（随机参数，2 页与首页均 200；共 20 条，2026-12-23 06:35～2026-12-25 07:33 UTC，最新 519501 与首页一致；窗口内未见 8，高信号 0）**：
  - https://www.qbitai.com/feed?v=202612260652568247
  - https://www.qbitai.com/feed?v=202612260652568247&paged=2
- **AI/TLDR（200；新增 3，security 类 0）**：
  - https://ai-tldr.dev/feed.xml
- **Agent Use Cases（200；新增 0）**：
  - https://agentusecases.ai/feed.xml
- **阮一峰周刊核对（周五，不加节；atom 200，最新第 425 期未收录，留给周末版）**：
  - https://www.ruanyifeng.com/blog/atom.xml
