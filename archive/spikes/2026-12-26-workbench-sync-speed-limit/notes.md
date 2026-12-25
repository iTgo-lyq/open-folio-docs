# 工作台单次同步极限提速探索（Spike）

## 探索目标与场景设定

- **问题**：独立文档仓存 Git 协作方便，但 OpenFolio 工作台同步体感很慢，且当前服务端几乎没有同步链路日志（仅 `background-refresh.ts` 失败时打印错误码）。
- **极限问题**：「假设用户进入工作台时，后台尚未更新（比远端落后 1 个文档提交），直到前端响应并展示最新内容，单次同步极限能快多少？能否达到 **100 倍**？」
- **测试对象**：真实仓库 `iTgo-lyq/open-folio`（代码仓 `develop`）+ `iTgo-lyq/open-folio-docs`（文档仓 `main`，236–237 个文档、35 个 Change、165 篇 Markdown、快照 JSON ~302 KB）。
- **实验脚本**（均位于探索分支 `spike/workbench-sync-speed-limit` 的 `apps/web/bench/`）：
  - `baseline.ts`：基于现网真实代码 `SnapshotStore` / `GitReader` / `GitHubProvider` 逐段拆解耗时
  - `probe-network-and-cpu.ts`：探针测试 Git Protocol v2 Keep-Alive、ETag 304 与本地 CPU 热点
  - `test-transports.ts`：在最近 5 个真实提交（新增、修改、归档重命名）上验证 1-RTT GitHub Compare API + 本地 patch 重建与 Git SHA-1 密码学校验
  - `extreme-engine.ts` + `e2e-benchmark.ts` + `verify-h2-and-fair-baseline.ts`：端到端 HTTP 压测原型（对比现网全量流程 vs 1-RTT 增量 Delta + 单遍轻量 Markdown 解析 + HTTP/2 多路复用）

---

## 一、现网基线实测：到底慢在哪里？

### 1. 现网端到端基线（真实 GitHub，落后 1 个文档提交）

| 场景 | 端到端耗时 | 网络流量 | 主要耗时拆解 |
|---|---:|---:|---|
| **场景 A：权限缓存命中（5 分钟内），文档仓 +1 提交** | **3,937 – 4,478 ms** | **~492 KB** | 代码仓 `git fetch` **1,329 ms** + 文档仓 `git fetch` **1,373 ms** + `docScan` **661 ms** + `index+hydrate+publish` **558 ms** + 前端 2 次 `GET /workbench` + `GET /documents` |
| **场景 B：无新提交（热校验 / 60s 轮询）** | **2,357 ms** | **~490 KB** | 代码仓 `git fetch` **1,322 ms** + 文档仓 `git fetch` **1,018 ms**（无变更仍串行跑 2 次完整 `git fetch`） |
| **场景 D：闲置 >5 分钟回来（权限缓存过期），文档仓 +1 提交** | **6,150 – 6,693 ms** | **~492 KB** | 4 次串行权限 REST（`codePerm` **1,125 ms** + `docPerm` **1,114 ms**）+ 代码仓 fetch **1,312 ms** + 文档仓 fetch **1,357 ms** + 本地扫描索引 **~1,230 ms** |
| **叠加活跃 Open PR（含 GraphQL）** | **+600 – 1,100 ms** | — | 串行 GraphQL `/graphql` 查询 |
| **本地网络/代理偶发抖动（`docFetch` 失败降级）** | **11,460 ms** | — | 耗时 11.5 秒后还静默降级 `preserved-denied`（未拿到新提交） |

### 2. 拆出的 5 个核心瓶颈

1. **权限校验 4 次串行 REST（占冷进入 2.24 秒）**：`PERMISSION_CHECK_MS = 5 分钟` 过期后，先串行跑 `GET /repos/code` -> `matching-refs/code` -> `codeFetch` -> `GET /repos/docs` -> `matching-refs/docs` -> `docFetch`。
2. **两个仓库串行子进程 `git fetch`（占 2.34 – 2.70 秒）**：每次刷新都新建 `mkdtemp` + spawn `git` 进程，**零 TCP/TLS 复用**（每次都要 Proxy CONNECT + TCP + TLS + `info/refs` + `git-upload-pack`），且先拉代码仓再拉文档仓，无法并行。
3. **纯本地 CPU 惊人地吃掉 1.22 – 1.50 秒（仅 1 个文件变动！）**：
   - 文档仓只要变化 1 个提交，`scanTree()` 就全量 `ls-tree` + `cat-file --batch` 读出全部 210+ blob，对全部 165 篇 Markdown 调用 `inspectMarkdown()`（每次都 `new unified().use(remarkParse).use(remarkGfm)`，耗 **622 – 904 ms**）。
   - 紧接着 `indexTrails()` 里的 `extractSpecLinks()` 又对全部文档**第二次**调用 `inspectMarkdown()`（再耗 **558 – 590 ms**）！
   - 仅 `spike.json` 新增 1 个文件，却把 165 篇未改动 Markdown 完整做两遍 GFM AST 解析。
4. **前端多轮串行往返与全量载荷（~492 KB）**：进入页面先 `GET /workbench` -> 再 `POST /refresh`（只返回 `{snapshotId}`）-> 再 `GET /workbench` 重传整份 302 KB 快照 -> 再 `GET /documents/:id` 拉正文。
5. **物理网络底噪（本机到 GitHub 跨洋 RTT）**：实测本机直连 `api.github.com` 仅 TCP 握手即 **105.9 ms**、TLS +110.8 ms，单次动态 API 请求（`/compare`）约 **500 – 650 ms**；`github.com` 直连不通、经代理后热连接 Keep-Alive Git v2 仍需 **860 ms**（`ls-refs` 549 ms + `fetch` 311 ms）。

---

## 二、极限优化原型设计（`ExtremeSyncEngine`）

不改变 Git 作为数据真源，把 5 层全部推到极限：

1. **权限校验零额外 RTT（2,239 ms -> 0 ms）**：拉取请求本身携带当前工作台 Token，GitHub 返回 `200/304` 即直接证明读权，`401/403/404` 立即拒绝（身份绑定仅在新增仓库时校验一次）。
2. **1-RTT 并发增量拉取 + 密码学 SHA-1 守卫（2,702 ms -> 1 RTT）**：
   - 使用常驻 HTTP/2 多路复用连接并发发出：
     - 文档仓 `GET /repos/{o}/{docs}/compare/{prevCommit}...main`（1 RTT 同时拿回新 commit SHA、提交作者历史 `commits[]`、变更文件 `files[]` 与 `patch`）
     - 代码仓 `GET /repos/{o}/{code}/commits/{branch}` 带 `If-None-Match: "<prevSha>"`（无变更返回 `304 Not Modified`，**0 GitHub Rate Limit 消耗**）
     - 活跃 PR GraphQL 走独立异步流（**绝不阻塞文档/Trail 渲染**，变更后再增量推给前端）
   - 在内存将 `patch` 应用到缓存旧 blob，并用 `sha1("blob " + len + "\0" + buf) === file.sha` 做 **100% 字节级密码学校验**（实测最近 5 个真实提交涵盖新增/修改/归档重命名，**8/8 文件全部 SHA-1 精确一致**）；若遇大文件/二进制无 `patch` 或 force-push 则无缝回退热连接 Git v2 `fetch`。
   - 返回响应后在**后台异步**补齐 `docs.git`（保证 HTML 原型 / `trail-files` 代理一致）和磁盘快照持久化。
3. **本地 O(变更文件数) 增量索引 + 单遍轻量 Markdown 解析（1,392 ms -> 1.25 ms）**：
   - `fastInspectMarkdown()` 单遍线性扫描（支持 frontmatter、代码块围栏、ATX 标题、行内/引用链接），实测全量 165 篇文档 **622.4 ms -> 7.99 ms（77.9x）**，标题与标题数量 **165/165（100%）** 与 `remark` 一致。
   - 仅处理 `compare.files` 中实际变更的 1–N 个文件与所属 Trail bucket，其余 Trail 直接复用引用；`trailHistory` 直接由 `compare.commits` 增量合并，零 `git log` 子进程。
4. **单往返增量 Delta 协议 + 活跃正文内联（492 KB -> 1.45–3.00 KB，减少 164x–338x）**：
   - `POST /sync-delta?sinceSnapshot=<id>&activeDocId=<docId>` 一次返回变更的 `DocumentRef` / Trail 记录 + 正在阅读的活跃文档正文，前端 `applySnapshotDelta()` 在 **< 0.5 ms** 内 O(1) 合并。

---

## 三、端到端实测对比汇总（核心结论）

| 实验维度 / 部署形态 | 现网基线 E2E | 极限原型 E2E | 提速倍数 | 说明 |
|---|---:|---:|---:|---|
| **1. 纯本地计算 + 协议传输 + 前端合并**（剥离跨网 RTT，修改 `acceptance.md` 含正文内联） | **1,392.00 ms** (491.6 KB) | **2.23 ms** (3.00 KB，服务端仅 1.20 ms) | **624.7x** | 100% 工程可控部分已突破 600 倍；载荷缩小 164x–338x |
| **2. 本机直连真实 GitHub — 纯按需拉取（冷进入 >5m 闲置，+1 提交）** | **6,693.05 ms** | **~550 – 709 ms**（本地仅 0.90 ms） | **9.4x – 12.2x** | **99.8% 耗时卡在跨洋 1 RTT**（物理光速+GitHub API 计算墙） |
| **3. 本机直连真实 GitHub — 纯按需拉取（热权限，+1 提交）** | **4,478.40 ms** | **~550 – 709 ms**（本地仅 1.25 ms） | **6.3x – 8.1x** | 若叠加同步等待 PR GraphQL 会被拖到 ~1,110 ms，必须流式解耦 |
| **4. 本机直连真实 GitHub — 无新提交热校验** | **2,357.20 ms** | **411.40 ms**（H2 双 `304`，0 配额消耗） | **5.7x** | 0 Rate Limit 消耗，可支持高频后台保鲜 |
| **5. 低 RTT 环境（20 ms 同地域云 / 美东直连 GitHub / 区域 R2 增量镜像）** | 1,472–1,552 ms（同 RTT 基线） / 6,693 ms（现网） | **21.79 ms**（本地 0.60 ms） | **71x**（同 RTT） / **307x**（对比现网） | 仍是「进入时后台未更新」的纯按需拉取 |
| **6. 极低 RTT 环境（5 ms 机房内网 Git / 本地镜像）** | 1,412–1,432 ms（同 RTT 基线） / 6,693 ms（现网） | **6.72 ms**（本地 0.60 ms） | **213x**（同 RTT） / **996x**（对比现网） | 仍是「进入时后台未更新」的纯按需拉取 |

---

## 四、回答「极致能提多少？怎样才能真正跨过 100 倍？」

1. **如果坚持「工作台部署在国内开发机 + 进入时后台完全未更新 + 纯按需直连美国 GitHub」**：
   - 端到端理论物理极限就是 **1 个跨洋 GitHub RTT（~450 – 650 ms）**，相对现网（4.5s – 6.7s）极限提速约 **7x – 12x**，**不可能突破 100x**——因为我们在实验里已经把 OpenFolio 自身全部开销压到了 **2.23 ms（625x）**，剩下的 **99.7%** 全是跨洋物理 RTT 与 GitHub API 处理时间。
2. **要真正实现用户视角 ≥ 100 倍（6 – 60 ms 级）的「点击即见最新」，必须在上述 625x 本地+增量引擎之上，打破 550 ms 跨洋 RTT 墙，有 3 条务实架构路径**：
   - **路径 A（推荐，不改「进入时未更新」前提）：区域增量 Sidecar 缓存（Git 仍是唯一真源）**
     - `cli doc publish`（或 GitHub Action）推送文档仓的同时，顺手把 ~2 KB 的 `<commit>.delta.json` + `head.json` 写入就近对象存储/KV（仓库已有 R2 能力或机房就近存储，RTT ~15–30 ms）。
     - 即使后台进入时未更新，从就近缓存 1-RTT 拉增量包 + 1.2 ms 本地增量合并 = **~20 – 35 ms（约 190x – 330x）**；缓存未命中或失效时自动降级 GitHub Compare / Git fetch。
   - **路径 B（同地域部署 / 内网 Git 镜像）**：
     - 将 OpenFolio 部署在距 GitHub <20 ms 区域，或对接企业内网 GitLab / 本地同步镜像：纯按需拉取即可达到 **6.7 – 22 ms（210x – 996x 对比现网）**。
   - **路径 C（事件驱动预热 + SSE 推送，从根上消除「进入时后台未更新」）**：
     - 组合「GitHub Push Webhook / `cli doc publish` 轻量异步通知」+「后台 3–5 秒 `If-None-Match 304` 零配额轮询」+「前端 SSE 增量推送（1.5 KB）」。
     - 99% 场景下用户切到浏览器时快照已在内存中热更新完成，端到端 **< 10 ms（600x+）**；即便偶发未预热命中冷拉，也走 1-RTT Compare + 增量引擎兜底（~550 ms）。

## 五、立即可落地的分阶段路线建议

若后续转为正式 Change，建议按投入产出比拆成两期：
- **Phase 1（零基建改动，收益立竿见影：本地 625x + 全链路 7x–12x + 可观测性）**：
  1. 同步全链路结构化耗时日志（按阶段输出毫秒数与错误详情，解决当前黑盒问题）；
  2. 本地增量 Diff 索引 + 单遍 `fastInspectMarkdown` + 异步磁盘落盘（1,392 ms -> 2 ms）；
  3. 1-RTT HTTP/2 并发 Compare + SHA-1 校验（失败回退 Git v2）+ 权限校验融合 + 后台异步 `git fetch` + 流式 PR 更新；
  4. `POST /refresh` 增量 Delta 响应 + 活跃正文内联（492 KB -> 1.5 KB）；
  5. 定期轻量 `git gc --auto` 清理 bare repo 松散对象堆积。
- **Phase 2（跨过跨洋 RTT 墙，冲击 100x – 500x）**：
  - 增加 Webhook / `cli doc publish` 异步唤醒 + 304 零配额高频保鲜 + 前端 SSE 推送（及按需接入区域 R2/KV Delta Sidecar）。
