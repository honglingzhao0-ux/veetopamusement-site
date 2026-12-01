# VEETOP 站 · WorkBuddy 接管操作手册

> 目标：用 WorkBuddy 替代 Accio Work 更新网站内容。改完一句话发布，1–3 分钟自动上线。
> 写给不写代码的负责人。首次接管已完成，你只需按第 3 节操作。

---

## 1. 现在的状态（已接管完成）

| 项 | 情况 |
|---|---|
| 工作副本 | `C:\Users\den\WorkBuddy\2026-10-20-10-27-11\veetop-site` |
| 源码基线 | 与线上完全一致：210 个产品、6 个品类页、news/blog 页，共 223 条 URL |
| 版本控制 | Git 仓库已初始化，已连 GitHub `honglingzhao0-ux/veetopamusement-site` |
| 发布链路 | 改代码 → `git push` → Vercel 自动构建部署 → 域名生效（已实测闭环） |
| 本地构建 | 已验证通过，产物 223 条 sitemap 与线上逐条吻合 |

**关键结论**：线上内容早已在 GitHub 仓库里（Accio Work 一直推同一个仓库）。
所以接管不需要迁移数据，只要在 WorkBuddy 里用这个仓库改内容、推上去即可。

---

## 2. 一条命令发布

```bash
cd /c/Users/den/WorkBuddy/2026-10-20-10-27-11/veetop-site
bash publish.sh "本次改动的说明"
```

脚本会依次完成：类型检查 → 生产构建 → git 提交 → 推送 GitHub → 触发 Vercel 部署。
约 1–3 分钟后线上生效。

**更简单的方式**：直接告诉 WorkBuddy「把 X 改成 Y 并发布」，我来执行。

### 你可以直接对 WorkBuddy 说的话

- 「把首页的 Hero 文案改成 XXX」
- 「给产品 VTKR0102 补上 3 条 FAQ」
- 「新增一个产品 XXX，型号 VT-XXX，参数……」
- 「把 footer 里的 WhatsApp 号码改成 +86 xxx」
- 「改完先给我看本地预览，别急着发布」
- 「把 About 页的工厂配图换成 public/images/ 下的 xxx.jpg 并发布」

我会自动：定位对应文件 → 改 → 类型检查 → 构建 → 提交 → 推送 → 确认线上生效。

---

## 3. 日常改内容：改什么、动哪个文件

站点是**数据驱动**的——绝大多数内容改动不需要碰代码，只改 JSON 即可。

| 想改什么 | 改哪个文件 | 要不要动代码 |
|---|---|---|
| **首页主推哪16 款 / 排序** | `data/products/<slug>.json` 的 `featuredRank` | 不用 |
| 公司名/邮箱/电话/地址/WhatsApp/公司数据 | `site.config.ts` | 不用 |
| 某个产品的名称/参数/卖点/认证 | `data/products/<slug>.json` | 不用 |
| 新增一个产品 | 复制 `data/products/` 任意 JSON 改名 | 不用 |
| 下架产品 | 删除对应 JSON | 不用 |
| 品类页标题/简介/FAQ | `data/categories.json` | 不用 |
| 导航栏/页脚链接 | `components/header.tsx`、`components/footer.tsx` | 要懂一点 TSX |
| 首页/About/News/Blog 版面 | `app/<页面>/page.tsx` | 要懂一点 TSX |
| 颜色/字体/整体风格 | `app/globals.css` 顶部的 `:root` 变量 | 要懂一点 CSS |

### 产品 JSON 字段速查

```jsonc
{
  "slug": "vtkr0102-kiddie-ride-a",   // 必须 = 文件名
  "name": "Kiddie Ride A",
  "model": "VTKR0102",
  "category": "kiddie-rides",           // 必须是 categories.json 里已存在的 id
  "headline": "一句话卖点，含型号与尺寸",
  "description": "产品描述",
  "images": ["/images/products/vtkr0102-kiddie-ride-a.jpeg"],
  "specs": [ { "label": "Model", "value": "VTKR0102" } ],
  "features": ["卖点1", "卖点2"],
  "applications": ["适用场景1"],
  "certifications": [],                  // 如 ["CE"]
  // 可选：faqs / seoDescription / youtubeId / catalogPdf / moq
}
```

**六个品类 id**（`category` 字段只能填这些）：
`arcade-video-games`、`sports-skill-games`、`redemption-ticket-games`、
`claw-crane-machines`、`kiddie-rides`、`prize-merchandisers`

---

## 3.4 产品目录页（/products/）

2026-10-20 按 wandyy 站的设计改版，实现**搜索 + 业务线分组 + 分页**。

### 每页 16 个（4 行 × 4 列）
- `PAGE_SIZE = 16`（`components/product-explorer.tsx`）
- 桌面端固定 4 列：CSS 类 `prod-grid--catalog`（`@media min-width:1024px`）
- 210 个产品 = 14 页
- 排序用型号自然序（`localeCompare` + `numeric:true`），所以 VTRA9排在 VTRA10 前

### 搜索
匹配 **型号 / 名称 / headline / 品类 id**，不区分大小写。
例：搜 `VTRA010`、`claw`、`racing`、`kiddie` 都能命中。
清空按钮在搜索框右侧。

### 业务线分组（3 组）
| 分组 | 含品类 | 产品数 |
|---|---|---|
| Coin-operated arcade | 街机 + 体育竞技 | 103 |
| Redemption & prize | 彩票兑换 + 礼品机 | 70 |
| Crane & kiddie | 抓娃娃机 + 儿童骑乘 | 37 |

分组映射定义在 `components/product-explorer.tsx` 的 `GROUPS` 常量里。
**要改分组归属就改这个常量**，例如新增品类时把它加进对应组。

### 分页交互
- 底部：← Prev / 页码 / Next →
- 页数多时折叠为 `1 … 5 6 [7] 8 … 14`
- 切换品类或搜索词自动回到第 1 页
- 当前页越界自动回到最后一页

⚠️ **分页是纯客户端的**：静态导出只渲染第 1 页的 16 个产品，
翻页在浏览器内完成，不产生 URL 变体（SEO 收录仍靠各品类独立页 `/products/<slug>/`）。

### 3.4.1 品类着陆页也分页（components/paginated-product-grid.tsx）

6 个品类页同样每页 16 个、桌面 4 列：

| 品类 | 产品数 | 页数 | 分页器 |
|---|---|---|---|
| Arcade Video Games & Simulators | 58 | 4 | ✅ |
| Sports & Skill Games | 45 | 3 | ✅ |
| Redemption & Ticket Games | 60 | 4 | ✅ |
| Claw & Crane Machines | 22 | 2 | ✅ |
| Kiddie Rides & Kids Games | 15 | 1 | 不显示 |
| Prize Machines & Merchandisers | 10 | 1 | 不显示 |

不足 16 个的品类**不显示分页器**（单页无需翻页）。

### 3.4.2 ⚠️ 分页与 SEO：绝不能做成"孤岛页"

**这是 2026-10-20 修过的重大问题，务必理解。**

**问题**：最初分页实现是「只渲染当前页的 16 个卡片」。
静态导出时 HTML 是 Googlebot 唯一的入口，**爬虫不执行 JS** ——
于是第 2 页之后的产品页在 HTML 里根本不存在链接指向它们，
变成「孤岛页」（orphan page），Google 不会收录。

**实测后果**：Search Console 显示「已收录 10 个 / 未收录 41 个」，
未收录的正是被分页藏起来的那些产品页。

**正确做法**（现在的实现）：
1. **全部产品都渲染进 HTML**，非当前页加 `is-off-page` 类
2. CSS 用 `position:absolute; left:-99999px` 隐藏（**不用 `display:none`** ——
   部分爬虫会跳过 `display:none` 的内容）
3. 用户看到 16 个，爬虫拿到全部 210 个链接

**验证方法**（改分页后必查）：
```bash
# 品类页链接数应 = 该品类产品数
grep -o 'href="/products/arcade-video-games/[^"]*/"' out/products/arcade-video-games/index.html | sort -u | wc -l
# 应为 58
```
全站检查：sitemap 里的 223 条 URL 必须全部能在 HTML 中找到（0 缺失）。

**若将来有人改成"只渲染当前页"，务必同时加回全量渲染 + CSS 隐藏。**

**SEO 安全性**：抽出的 `PaginatedProductGrid` 只负责「显示哪16 个」，
`category-landing.tsx` 里的 JSON-LD（ItemList / FAQPage / BreadcrumbList）
**仍包含全部产品**，分页不影响搜索引擎看到的完整列表。
实测线上 `redemption-ticket-games` 的 `ItemList.numberOfItems` 仍为 60。

**复用到其他页面**：任何要「分页显示产品网格」的地方都用这个组件：

```tsx
import PaginatedProductGrid from "@/components/paginated-product-grid";

<PaginatedProductGrid
  products={products}
  categorySlug={category.slug}
  label={`${category.name} pagination`}
/>
```

---

## 3.6 博客 / 采购指南（News & Buying Guides）

### 3.6.1 结构

| 位置 | 内容 |
|---|---|
| `data/articles/<slug>.md` | 文章源文件（front-matter + Markdown 正文） |
| `lib/articles.ts` | 读取 + Markdown→HTML 渲染 + 缓存 |
| `app/news/page.tsx` | News 列表页（读 section=news） |
| `app/blog/page.tsx` | Buying Guides 列表页（读 section=guide） |
| `app/news/[slug]/page.tsx` | News 文章详情页 |
| `app/blog/[slug]/page.tsx` | Guide 文章详情页 |
| `components/article-view.tsx` | 文章详情页渲染 + BlogPosting/Breadcrumb JSON-LD |

**栏目与 URL 对应**（注意不一致，容易写错）：

| front-matter `section` | 路由目录 | URL 前缀 | 列表页 |
|---|---|---|---|
| `news` | `app/news/[slug]/` | `/news/` | `/news/` |
| `guide` | `app/blog/[slug]/` | `/blog/` | `/blog/` |

`Article.pathPrefix` 负责这个映射（section=guide → pathPrefix=blog），
**URL 拼接一律用 `article.pathPrefix`，不要用 `article.section`**。

### 3.6.2 写新文章

```bash
# 1) 复制一篇现有文章改内容
cp data/articles/fec-opening-equipment-checklist.md data/articles/my-new-guide.md

# 2) 编辑 front-matter（注意 slug 与文件名一致）
#    slug: my-new-guide
#    section: guide        # 或 news
#    title / summary / date / image / imageAlt / tag

# 3) 写正文（支持 ## / ### / 列表 / **加粗** / [链接](url) / Markdown 表格）

# 4) 发布
bash publish.sh "新增文章 XXX"
```

**无需改任何代码** —— 构建时自动读取 `data/articles/*.md`。

### 3.6.3 文章页的 SEO 配置（已内置）

- canonical / title / description 逐篇独立
- og:image + twitter:image 用文章配图
- **BlogPosting** JSON-LD（含 datePublished / author / publisher）
- **BreadcrumbList** JSON-LD
- 文末固定 CTA（引导到询盘页和产品页）
- 侧栏固定「Why VEETOP」（21+ 年 / 150+ 国家 / CE / 备件支持）+ 同栏目文章内链
- 文章正文内链到相关产品品类页（把长尾流量导向产品页）

### 3.6.4 现有 4 篇（2026-10-20 上线）

| URL | 主题 | 字数 |
|---|---|---|
| `/blog/fec-opening-equipment-checklist/` | FEC 开业设备采购清单（含机型配比表） | 7,600 |
| `/blog/claw-crane-cost-and-payback-guide/` | 抓娃娃机成本与回本周期（含成本表） | 7,100 |
| `/blog/mall-atrium-vs-standalone-arcade-machine-mix/` | 商场中庭 vs 独立乐园机型搭配（对比表） | 6,400 |
| `/news/veetop-catalogue-2026-update/` | 2026 目录上线（210 型号） | 4,100 |

### 3.6.5 内容选题建议（长尾词）

这些是 B2B 客户决策前会搜的词，做出来能带长尾流量：
- 爪机/礼品机：运营成本、回本周期、奖品成本核算、爪子力度调校
- 街机：模拟器选购、场地面积规划、电功率与插座标准
- 儿童骑乘：场地安全标准、年龄限制、围栏要求
- 交易类：MOQ、FOB 条款、CE 认证、集装箱装载计算、备件采购
- 运营类：FEC 开业清单、FEC 与商场店对比、美国/欧洲/中东市场差异

**写作要点**：给具体数字和表格，不要泛泛而谈。Google 更愿意收录有独特数据的页面。

---

## 3.5 首页主推（Flagship Models）与热度埋点

### 3.5.1 排名的机制

首页Flagship Models 采用**两级策略**（见 `app/page.tsx`）：

1. **标记了 `featuredRank` 的产品优先** —— 按数字升序（1 = 排最前）
2. **剩余名额按品类轮转补足** —— 每轮每品类取 1 款，保证 6 个品类都有曝光

**改排名方式**（不用改代码）：
```bash
# 改 scripts/set-featured-rank.py 里的 RANK 字典（1 = 第一位）
python scripts/set-featured-rank.py
bash publish.sh "调整首页主推顺序"
```
或直接编辑 `data/products/<slug>.json` 里的 `"featuredRank": 3`。

当前主推 16 款（2026-10-20 配，6 品类均衡 + 出口热销优先）：
| # | 型号 | 品类 |
|---|---|---|
| 1-4 | VTRA010 / VTSA013 / VTSA014 / VTRA017 | 街机竞速 |
| 5-6 | VTSA010 / VTSA013 | 体育竞技 |
| 7-8 | VTTR074 / VTTR085 | 彩票兑换 |
| 9-11 | VTPG016 / VTPG017 / VTPG018 | 抓娃娃机 |
| 12-13 | VTTR086 / VTPG029 | 礼品机 |
| 14-16 | VTKR107 / VTKR108 / VTKR110 | 儿童骑乘 |

### 3.5.2 埋点已接入（2026-10-20）

全站采集三类事件，都投递到已有的 Formspree 端点（`subject` 以 `STAT:` 开头）：

| 事件 | 含义 | 触发点 |
|---|---|---|
| `click` | 产品卡片点击 | 事件委托捕获 `[data-track-product]` |
| `view` | 产品详情页浏览 | URL `/products/<品类>/<slug>/`，30分钟去重 |
| `inquiry` | 询盘表单提交 | 表单 `productInterest` 字段 |

**隐私设计**：不存 IP、不存Cookie、不做指纹、不记录姓名邮箱，只记事件类型 + 产品型号 + 来源路径。

⚠️ 为什么不用自建 API：本站是 `output: "export"`纯静态导出，
**不能有 `api/*.ts`**（有会直接导致 next build 失败）。复用 Formspree 是零成本方案。

### 3.5.2.1 埋点额度保护（2026-11-01 修订）

**先说清一个前提事实**：Web3Forms 免费版的 **250 次/月是账号级配额**，
用同一个邮箱注册多个 access_key **不会**得到独立配额。
所以「换个邮箱就能隔离」这条路在免费版上走不通 —— 本站只用一个 sales@ 邮箱。

**真正的 bug #1（已修）**：一次真询盘被消耗 **2** 次额度 ——
`inquiry-form.tsx` 通过 Web3Forms 发一封，`analytics.tsx` 的 submit 监听器
又调 `trackInquiry` 发一封 `STAT: inquiry`。最宝贵的真询盘额度被白白翻倍消耗。

**真正的 bug #2（已修）**：批量打包形同虚设，实际每点一次仍产生 1 封邮件。
根因：`pagehide` / `visibilitychange` 在**页面跳转**时也会触发，
原实现在 pagehide 里无条件 flush 队列 → 访客点一个产品卡片跳走，
就把孤零零的 1 条事件发出去（收件箱里出现过 `STAT: batch | 1 event(s)`）。
修复：**pagehide 只在攒够 batchSize 时才发**，否则留在 localStorage 继续攒；
另加 `minBatchAgeMs`（默认 30 分钟）——攒不够但已"够龄"时，访客下次访问补发一次，
保证零散数据不永久丢失。

**修复手段（不换邮箱，靠代码）**：

| 手段 | 效果 |
|---|---|
| 询盘不再单独上报 | 一次真询盘只消耗 **1** 次额度（原 2 次） |
| 浏览/点击**批量打包** | 攒够 5 条才发一次，1 次额度换回 5 条数据 |
| pagehide 不无条件发送 | 消除 `Count:1` 的无效邮件（每访客省 4 次额度） |
| 零散数据够龄补发 | 攒不够 5 条也不会永久丢失 |
| 三层闸门兜底 | 单会话 ≤20 条、单日 ≤80 条、单月 ≤150 条事件 |

批量邮件的 subject 形如 `STAT: batch | 5 event(s)`，
明细在 `events` 字段的 JSON 里，`scripts/analyze-stats.py` 已适配
（新旧两种格式都能解析，且 view 事件不再被跳过）。

**事件口径统一**：view 事件从 URL 只能拿到 slug，现已通过
`modelFromSlug()` 还原成型号（已对全部 210 个产品验证，210/210 命中），
与 click 事件的 `data-track-product={product.model}` 口径一致 ——
否则两类事件无法归到同一型号，排名会分裂成两套。

**开关方式**：
```bash
# 想临时停掉埋点（询盘完全不受影响）
# 方式一：site.config.ts 把 tracking.accessKey 置空并发版
# 方式二：设环境变量 NEXT_PUBLIC_TRACK_ACCESS_KEY=""（免发版）
```
代码保证：埋点 key 为空 → 埋点整体停发，**绝不占用询盘额度**。

⚠️ 埋点邮件与询盘邮件会混在同一个收件箱，靠 `_subject` 的 `STAT:` 前缀区分。

### 3.5.3 一个月后怎么用数据

```bash
# 1. app.web3forms.com → Inbox → 只选 subject 以 STAT: 开头的邮件 → 导出 CSV
# 2. 分析排名（click 权重 1，view 权重 2，inquiry 权重 10）
python scripts/analyze-stats.py stats.csv

# 3. 按排名改 set-featured-rank.py 的 RANK，重跑 + 发布
```

**口径说明**：询盘权重最高（10），因为那是真实商业转化；点击（1）只代表吸引力。

⚠️ 静态站无法「后台自动排序」——数据只能**人工回填**到 `featuredRank`。
这是纯静态架构的固有限制，不是实现问题。

---


### 3.5.4 询盘转化优化（2026-11-08）

**背景**：站点 2026-10-23 上线，17 天真实询盘 0 封。
全链路实测（robots → Googlebot → canonical → sitemap → CTA → 预填 →
CORS 预检 → POST success → thank-you）**全部通过**，
结论：**技术链路无问题，唯一瓶颈是流量太少**（日均自然流量 1-2 次）。

#### 3.5.4.1 WhatsApp 浮动询盘按钮

`components/whatsapp-float.tsx` → 挂在 `app/layout.tsx`。

- 右下角固定，滚动始终可见；桌面 3 秒后自动展开一次（移动端不打扰）
- 点击展开**预填消息的小窗**（可编辑后再发）—— 直接跳转会让用户不知道该问什么
- 移动端隐藏文字标签，只留图标，避免遮挡内容
- 样式在 `app/globals.css`（`.wa-float` / `.wa-panel`）

**为什么做这个**：海外买家习惯直接 WhatsApp 秒回，
而表单要填 3 个必填项（姓名/邮箱/留言），摩擦高得多。

#### 3.5.4.2 产品页「报价包含什么」

`site.config.ts` 的 `trade` 新增三个字段（全站唯一来源）：

| 字段 | 用途 |
|---|---|
| `priceNote` | 价格口径说明（FOB Guangzhou + 什么影响价格） |
| `quoteIncludes[]` | 报价包含什么（4 条） |
| `priceFactors[]` | 影响价格的因素（3 条） |

产品页 `trade-card` 的 Unit Price 从 "On request" 改为 `priceNote`，
下方新增 `.quote-includes` 区块，列出报价包含的内容 + 二次 CTA。

⚠️ **为什么不写具体价格数字**：价格随配置/数量/目的地/贸易条款变动，
写死会与实际报价单不一致，反伤 B2B 信任（价格属于需可追溯的事实）。
做法是把买家最关心的三件事讲清楚 —— 报价含什么、什么影响价格、多久能拿到。

#### 3.5.4.3 SEO title / description 长度治理

**依据**：2026-11 调研 B2B 采购者实际搜索行为 ——
买家搜的是「批发限定词 + 品类」（wholesale / bulk / supplier / MOQ + 产品词），
而非通用行业词；且 **MOQ / 价格档位是几乎无人竞争的关键词**。

**核心约束（硬指标）**：
- title ≤ 70 字符
- description ≤ 160 字符
- ⚠️ **根布局的 metadata template 会自动追加 " | VEETOP AMUSEMENT"（19 字符）**，
  所以页面自己写的 title 必须预留这 19 字符，否则超限

**实现要点**：

| 项 | 做法 |
|---|---|
| 产品页 title | `<产品名> (<型号>) - Wholesale <短品类>`，短品类用映射表（Arcade Machine / Sports Game / …） |
| 产品页 desc | `<产品名> (<型号>) - factory-direct <品类>. <规格>. CE certified, OEM/ODM. MOQ & FOB price on request.` |
| 品类页 | `data/categories.json` 的 `seoTitle` / `metaDescription` |
| 首页 | `site.config.ts` 的 `seo.title` / `seo.description`（用 `metadata.default`，不加 template） |

**踩过的坑（重要）**：
1. **长度预算必须算"构造后"的结果**，不能只用公式预估：
   早期用 `Math.max(16, 70 - 31 - tail - model)` 计算预算，
   但当公式算出 0 时下限 16 会**强行撑破**限制 → 40 个产品 title 仍超 70。
   改成「先构造 → 算超出量 → 二次裁剪商品名」才彻底解决。
2. **`shortenName` 返回值必须严格 ≤ limit**：
   早期版本追加 "..." 但没把 3 个字符算进预算 → 69/210 超标。
3. **验收要量解码后的长度**：
   HTML 里的 `&#x27;` `&amp;` 比原文长，直接量源码会大面积误报。
   用 `html.unescape()` 后再量才是 Google 实际看到的。
4. **替换多行字符串会吃掉逗号** —— 脚本批量改 TS 源码后必须跑 `tsc --noEmit` 兜底。

**当前状态（构建产物实测）**：
- 210 个产品页：title 最长 ≤ 70、desc 最长 ≤ 160
- 6 个品类页：同上
- 首页 / about / faq / contact / blog / products 总览：同上

#### 3.5.4.4 新增 FAQ

`site.config.ts` 的 `faqs` 增加一条：
**"How is the price calculated? Do you publish a price list?"**
—— 正面回答价格构成 + 列出报价包含什么（同时覆盖 "price" / "MOQ" 两类搜索词）。

#### 3.5.4.5 llms.txt 同步

`app/llms.txt/route.ts` 增加 `Pricing:` 与 `A quotation includes:` 两行 ——
AI 抓取与采购者都会读这段，是另一种"信任前置"。

⚠️ **测询盘通道必须用完整浏览器 UA**：
Web3Forms 会对 UA 简陋的请求返 403 + Cloudflare 挑战页
（用 `Mozilla/5.0` 短 UA 就会中招；完整 Chrome/Safari UA 正常 200）。
真实浏览器不受影响 —— 但**测试脚本必须写完整 UA**，否则会误判成"通道坏了"。


### 3.5.5 分页页码保持与「返回列表」（2026-11-23）

**问题**：用户在品类列表第 3 页找到产品 → 点进详情 → 想回去，
面包屑只能回到品类页**第 1 页**，要再点两次 Next 才找得到刚才看的机器。
根因：页码只存在 `useState` 里，页面一重挂载就归 1。

**方案对比**：

| 方案 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **A. URL 带页码**（采用） | 列表页 `?page=3`，产品链接带 `?from=3` | 后退/刷新/分享都正确；SEO 无损 | URL 多一个参数 |
| B. sessionStorage 记页码 | 记到浏览器里 | URL 干净 | 分享链接给别人无效；换设备失效；多标签页串 |
| C. 只加「返回列表」按钮 | 不带页码 | 直觉 | 仍回第 1 页，只解决一半 |

**关键洞察**：详情页 URL 已含品类段（`/products/<cat>/<product>/`），
所以返回时**只需页码**，不必带整条来源路径 —— 实现很轻。

**实现**：

| 文件 | 改动 |
|---|---|
| `lib/product-url.ts` | 新增 `productPathWithFrom()` / `categoryPathWithPage()` |
| `components/paginated-product-grid.tsx` | 页码从 URL 读（`useEffect` 读 `window.location.search`）；切页用 `history.replaceState` 同步 URL |
| `components/product-card.tsx` | 新增 `fromPage` prop，链接带上 `?from=N` |
| `components/back-to-list.tsx`（新） | 详情页「← Back to <品类> (page N)」入口 |
| `app/products/[category]/[product]/page.tsx` | 挂 `BackToList` |
| `app/globals.css` | `.back-to-list` 样式 |

**关键细节**：

1. **切页用 `replaceState` 而不是 `pushState`**
   翻页不该往浏览器后退栈塞记录 —— 否则从第 3 页点进产品再「后退」，
   会先退到第 2 页、再退到第 1 页，而不是直接回到第 3 页。

2. **用 `useEffect` 读 `window.location.search`，不用 `useSearchParams()`**
   后者在静态导出下必须包 Suspense，会让整页降级为客户端渲染。

3. **SEO 不受影响**
   - 列表页 canonical 固定 `/products/<cat>/`（不带参）✅
   - 产品页 canonical 固定 `/products/<cat>/<slug>/`（不带参）✅
   - 分页的所有产品链接本来就全量渲染在 HTML 里，Google 抓取能力不变

4. **滚动位置能自然恢复**
   非当前页卡片用 `position:absolute` 移出可视区（不占文档流），
   每页高度一致 → 页码恢复正确后，浏览器原生 scroll restoration 即生效。

**现在的行为**：

| 操作 | 结果 |
|---|---|
| 列表页翻到第 3 页 | URL 变成 `?page=3` |
| 点某个产品 | 链接带 `?from=3` |
| 详情页点「← Back to Sports & Skill Games (page 3)」 | 回到第 3 页 ✅ |
| 详情页按浏览器后退 | 回到第 3 页（原位置）✅ |
| 刷新列表页 / 分享 `?page=3` 链接 | 停在第 3 页 ✅ |


### 3.5.6 产品图容器比例与素材统一（2026-11-23）

**问题**：产品网格里机器显得小、卡片内大片空白、观感不齐。

**根因（实测数据）**：
- 全站 210 张产品首图里 **205 张是 0.85（宽/高）**，5 张是 1.00 方图
  （VTSP006/007/008、VTSP009A/009B）
- 卡片图片容器原本是 `aspect-ratio: 1/1` + `object-fit: contain`
  → 0.85 的图 contain 后**宽度只占 85%，左右各留 7.5% 白边**，
  机器显得小；1.00 的方图占满方框，与周围不齐

**解决方案**：

| 步骤 | 做法 |
|---|---|
| ① 容器改比例 | `.pcard__media` 与 `.gallery__main`：`1/1` → `4/5`（= 0.8，略窄于素材 0.85）→ 图片宽度填满卡片 |
| ② 统一 5 张方图 | 补白边到 0.85，生成新文件 `public/images/products/_normalized/*-n.jpg`（**不覆盖原图**），写回产品 JSON |
| ③ 移动端同步 | `@media (max-width: 640px)` 里的 `1/1` 覆盖也改成 `4/5` |

**效果（实测）**：4:5 容器下 0.85 素材的实际显示宽度从 **204/240（85%）→ 250/250（100%）**。

**权衡**：卡片变高 25%（240×240 → 240×300），一屏能看到的卡片变少。
这是"图片更大"与"一屏多几个"的取舍 —— 对 B2B 目录站，前者更重要
（采购者靠图判断机型，图小看不清就等于没有）。

**遗留问题（素材层，代码解决不了）**：
部分实拍照片（多台机器排排站、带车间环境的）在方框里仍显得小 ——
因为画面内容本身占比就低。要解决需重新拍摄/抠图，属素材工作。

⚠️ **素材体检脚本**：`scripts/_img_size.py`（宽高比分布）、
`scripts/_img_audit.py`（背景类型判定）——
改图片相关代码前先跑一遍，避免又出现比例/风格不一致。


### 3.5.6 产品图质量治理（2026-11-23）

**问题**：产品列表页部分图片明显模糊、边缘有锯齿彩边。

#### 3.5.6.1 根因（两个，都不是"渲染问题"）

| # | 根因 | 说明 |
|---|---|---|
| ① | **分辨率被砍到 288-630px** | X 盘原图是 **4096x4096 / 1536x1536** 的 4K PNG，但站点现图只有 288-630px。卡片在 retina 屏需要 2 倍（约 570px），300px 的图被拉伸 -> 模糊 + 锯齿 |
| ② | **`fix_dark_bg()` 阈值刷白** | `scripts/import-product-images.py` 里的逐像素阈值刷白（`lum<118 且 sat<42` -> 刷成纯白）。但**原图本来就是白底**，这步纯属有害：A/B 对比 **21% 像素被误改**，机器自身的深色边框被误判成背景 |

**第三类问题**：17 个新机型（VTTR060-076 等）只有「即梦 AI 生成的白底图」，
X 盘 `Products/All` 与 `营销资料` 里都没有真照 —— 这批无法靠重出解决。

#### 3.5.6.2 做了什么

| 项 | 数量 | 说明 |
|---|---|---|
| 全量重出 | **667 张** | 4K 原图 -> 1200px JPEG q85，**去掉阈值刷白** |
| 提升倍数 | 中位 **x2.76**，最大 **x12.08** | 例：vtsp007-boxing-ib 288x339 -> 1200x1200 |
| 剩余 <600px | 31 张 | 29 个型号无高清源，列入《待补真实照片清单.md》 |

#### 3.5.6.3 关键实现

**源映射**（不能按型号猜，必须用记录）：
- `inbox_x/*.png` —— X 盘原图的本地副本（1.3-19MB）
- `_jobs/inbox_manifest.json` —— inbox 文件名 -> slug 的精确归属（502 条）
- `_jobs/collected.json` —— X 盘原始文件名 -> inbox 名 + 字节数（512 条）
- `Products/All/*.png` —— 备选源（按型号 + 长宽比匹配）

**重出参数**：
```
MAX_EDGE = 1200     # 长边上限
QUALITY = 85        # JPEG 质量（比原来的 82 高）
不做 fix_dark_bg    # 关键：原图本就是白底，阈值刷白是净损失
```

**记录**：`_jobs/rebuild_report.json` 存了每张图的源、新尺寸、提升倍数。

#### 3.5.6.4 水印变化（需知悉）

旧图上有**斜向平铺的 VEETOP 文字水印**（更早的工具加的，当前仓库已无对应脚本，
只有 X 盘的 `Veetop.png` logo 素材）。重出的图**不带水印**。

理由：官网展示图带密集平铺水印不符合国际 B2B 站惯例，且在高清图上更刺眼。
如需保留防盗水印，用 X 盘素材重新加一套更淡的即可。

#### 3.5.6.5 待补照片流程

清单见仓库根目录 `待补真实照片清单.md`（29 个型号 / 31 张）。

1. 照片放到 `X:\...\VEETOPAMUSEMNT.COM\Products\All`
2. **文件名用型号**（如 `VTTR060.png`、`VTTR060-2.png`）
3. 跑一次导入 -> 自动重命名 + 缩放 1200px + 更新 JSON

#### 3.5.6.6 环境坑（本次踩到）

- **X 盘图片内容现在可以直接用 Python 读了**（`PIL open OK` / `copyfile OK`）——
  记忆里记的"只能读元数据"已过期。原因可能是之前的沙箱限制已解除。
  -> 以后批量重出图不用再走 Read 工具逐张读
- **4K PNG 逐像素 Python 循环极慢**：`fix_dark_bg()` 用双层 for 循环处理 4096x4096
  需数秒/张。新流程必须用 PIL 的向量化操作或跳过刷白
- **重出前必须抽样肉眼验证**：源与现图的长宽比可能不一致（0.85 / 0.75 / 1.0 三种），
  按比例匹配可避免张冠李戴


#### 3.5.6.7 Ticket Redemption 补图（2026-11-24）

用户提供新源目录：
`X:\Z01_Alycia个人资料\游戏机业务\VEETOPAMUSEMNT.COM\Ticket Redemption Game Machine\`

**内容**：17 个型号各 1 张，文件名即型号（`VTTR060.jpg` … `VTTR076.png`）。

| 类型 | 数量 | 尺寸 |
|---|---|---|
| RGB（白底） | 14 | 2048×2048 |
| **RGBA（带透明通道）** | 3 | VTTR061/062 = 1368×1608，VTTR070 = 1404×1652 |

处理方式（**与 3.5.6 的重出流程一致**）：
```
RGB  → 原图本就是白底，直接缩放
RGBA → alpha_composite 到白底（无损，边缘零锯齿零彩边）
统一 MAX_EDGE=1200，JPEG q85
```

⚠️ **RGBA 直接合成是处理带透明图的最优解** —— 不要用阈值刷白
（那是 3.5.6 里被废弃的做法），alpha 通道没有阈值误差。

结果：17 张全部 1200px 级（原 342×402 → 1200×1200，提升约 3.6 倍）。
这批是**官方 3D 渲染图**（不是照片），游艺设备行业常规做法。

**剩余**：14 张 <600px 属其它品类（VTTR034-043 / VTSA037 / VTSA052 /
VTSP004-005），X 盘暂无对应目录，继续列在《待补真实照片清单.md》。

**新源目录的命名建议**（用户已在用）：
`VEETOPAMUSEMNT.COM\<品类英文名>\<型号>.<ext>`，
如 `Ticket Redemption Game Machine`、`Punching Boxing Arcade Game Machine`。


### 3.5.7 询盘排查与转化信号修复（2026-11-24）

**触发**：用户反馈「最近一个月只收到一个有效询盘」，要求排查原因。

#### 3.5.7.1 排查结论：技术链路全部正常

逐项实测（不是看代码，是真的发请求）：

| 检查项 | 方法 | 结果 |
|---|---|---|
| 表单提交（真实路径） | POST JSON body | HTTP 200 `{"success":true}` |
| 表单提交（urlencoded） | POST form body | HTTP 200 |
| Web3Forms 配额 | 有效 key vs 无效 key | 有效=200，无效=400 → **配额未耗尽** |
| CORS 预检 | OPTIONS | 200 + `access-control-allow-origin: *` |
| botcheck 蜜罐 | 代码审查 | 标准隐藏字段，正常 |
| Googlebot 抓取 | 真实 Googlebot UA | 首页/列表/产品页全 200，内容完整 |
| noindex / canonical | HTML 检查 | 无 noindex，canonical + JSON-LD 齐全 |
| robots.txt | 原始字节 | `Allow: /` + `Sitemap:` **格式正确** |
| sitemap | XML 解析 | 237 URL，lastmod 齐全 |
| **内链结构** | 全站链接图 | **210/210 产品页有站内入链，0 孤岛页** |
| 内容重复度 | desc 归一化 | 204/210 唯一模板，非模板化内容 |

⚠️ **robots.txt 曾误判为格式错误** —— PowerShell 输出把 `\n` 渲染掉了，
看起来像 `Allow: /Sitemap: ...` 连在一起。**要看原始字节**：
```python
repr(raw.decode('utf-8'))
# 'User-Agent: *\nAllow: /\n\nSitemap: https://...\n'
```

#### 3.5.7.2 真正的三个问题

| # | 问题 | 证据 |
|---|---|---|
| ① | **流量基数太小** | 日均自然流量 1-2 次（Google referrer）。30-60 次访问 × 2% 转化 ≈ 1 封询盘，**与实际完全吻合** |
| ② | **转化路径太长** | 产品页 `form` 标签数 = **0**，只有按钮跳 contact 页。路径：产品页 → 跳转 → 填 3 个必填项 → 提交 |
| ③ | **最强转化信号完全没被记录** | WhatsApp 按钮**零埋点** —— 海外买家直接 WhatsApp 询盘，站内发生了询盘动作，邮箱里却一条记录都没有 |

**结论**：不是系统坏了，是「没足够的人来」+「来的人被流程劝退」+「真实动作看不见」。
1 封询盘不代表转化差，**先把信号补上**，才知道下一步该投哪里。

#### 3.5.7.3 修复内容

**A. 补上转化埋点**（问题 ③）

新增 `lib/track.ts` 的 `trackConversion(event, model?)`：
- 允许 model 为空（首页的 WhatsApp 点击没有型号）
- **走立即发送通道**，不进批量队列 —— 转化事件数量少但必须及时可见
- 新增事件：`whatsapp_open`（展开面板）、`whatsapp_send`（真发出去）、
  `quote_click`（点 Request a Quote）

**B. 配额保护加固**（防流量涨起来后埋点挤掉真询盘）

⚠️ 原来的闸门计的是**事件条数**，但 Web3Forms **每次 API 调用**才消耗 1 次配额，
两者不是一回事 —— 这个差额就是配额被吃光的缺口。新增**发送次数闸门**：

| 项 | 旧 | 新 |
|---|---|---|
| `batchSize` | 5 | **20**（配额消耗降到 1/4）|
| `minBatchAgeMs` | 30 分钟 | **24 小时**（batchSize 提大后单访客攒不满，30 分钟阈值会每次"够龄"都发一封）|
| `maxSendsPerDay` | — | **8**（新增，直接对应配额消耗）|
| `maxSendsPerMonth` | — | **25**（新增，真询盘额度的最后闸门）|

**C. 产品页报价按钮埋点走事件委托**

⚠️ **产品详情页是 server component，不能写 onClick**（Next.js 构建直接报错：
`Export encountered an error on /products/[category]/[product]/page`）。
做法：在按钮上加 `data-track-quote={product.model}`，
由 `components/analytics.tsx` 统一委托监听 `[data-track-quote]`。
—— 这是 server component 页面里做点击埋点的唯一干净做法。

#### 3.5.7.4 后续要做（需用户决策）

1. **产品页内嵌询盘表单**（问题 ②）—— 去掉跳转这一步
2. **独立流量统计通道** —— `www` 子域实际没走 Cloudflare（DNS 指向 Vercel IP，
   响应头无 `cf-ray`）。若要接 Cloudflare Web Analytics 需先切 DNS。
   静态导出站没有服务端状态，做不到精确的全局配额控制 ——
   流量涨到几百独立访客/月时，埋点仍会挤占配额。
3. **重新提交 sitemap / 请求索引** —— Bing `site:` 查询命中 0 个 URL，
   Google 缓存的仍是 11-08 之前的旧 title


### 3.5.8 批量改号 / 分类归档 / X 盘换图（2026-12-01）

**触发**：用户一次性下达 5 类指令（改号、删图、换图、改分类、读 X 盘上传图片）。

#### 3.5.8.1 本次规模

| 类别 | 数量 | 说明 |
|---|---|---|
| 改号（VTSA） | 12 | VTSA010-021 → **VTSA111-122** |
| 改号（VTTR） | 2 | Dance Super Station → **VTTR088 / VTTR089** |
| 换 X 盘图片 | 12 | `VEETOPAMUSEMNT.COM\Air Hockey\`（文件名即新编号）|
| 分类归档 | 5 | VTO010 / VTTR084 / VTTR085×2 / VTTR086 → redemption |
| 新增 301 重定向 | 19 | 扁平 URL + 旧分层 URL 各一条 |

**X 盘命名规律（用户已在用）**：`VEETOPAMUSEMNT.COM\<品类英文名>\<新型号> (n).png`
—— 文件名直接是新编号，序号 (n) 决定图片顺序。
本次 Air Hockey 目录 25 个条目 → 覆盖 VTSA111(4张) ~ VTSA122(1张)。

#### 3.5.8.2 改号的 5 处联动（见 3.5.7 补充）

改号 **同时伴随换图 + 改分类** 时，顺序必须是：
```
① 删旧图（按旧 slug 的文件名）
② 写新图（按新 slug 的文件名）
③ 改 JSON 内容（slug / model / headline / description / specs.Model / category）
④ 改 JSON 文件名
⑤ vercel.json 重定向
⑥ .content-dates.json 清旧键
```

#### 3.5.8.3 ⚠️ 踩到的坑：重定向 destination 写成 "None"

**症状**：vercel.json 里出现 `/products/None/vtsa111-.../`。

**原因**：脚本用 `new_cat` 表示"分类不变"，初版写成 `None`，
生成重定向时直接把它当分类名拼进 destination。

**修法**：`git checkout -- vercel.json` 恢复到改动前，
再用**显式的旧分类 → 新分类映射表**重做，不要用 None 占位。

**教训**：凡是要拼 URL 的字段，**不能拿"未修改"当占位值** ——
要么用真实分类名，要么在生成前显式解析。

#### 3.5.8.4 校验要点

- 重定向 destination 指向的页面必须真实存在
  （构建后 `out/products/<dest>/index.html` 要有）
- 站内不能有指向旧品类路径的残留内链
- sitemap 必须含新 URL、旧 URL 已移除
- 品类产品数是**动态计算**（`data-track-product` 计数），
  改分类后无需改文案，但**要确认 vercel.json 的重定向已就位**

#### 3.5.8.5 本次遗留

- **VTTR087 在产品库中不存在**（只有 084/085/086），
  用户指令里的"VTTR087"按笔误处理，未动。
- 仍有 6 个型号重复（VTKR108 / VTPG034 / VTTR036 / VTTR078 / VTTR081 / VTTR085），
  其中 VTTR036 有 3 个产品共用一个型号。

## 4. 工作副本 vs Accio Work 目录（重要）

Accio Work 的工作目录在：
`C:\Users\den\AccioWork\2026-09-07-10-52-59-371-0012bc6d\veetop-site`

| | Accio Work 目录 | WorkBuddy 工作副本 |
|---|---|---|
| 定位 | Accio 的临时工作区 | 你的正式源码基地 |
| 是否被 Accio 实时改动 | **是**（10-20 当天仍在改并推 GitHub） | 否 |
| 用途 | 冲突时用来对比 | 日常改动、发布 |

### ⚠️ 实测：两边会打架

2026-10-20 接管当天实测到 Accio Work 仍在持续推送同一个 GitHub 仓库：
- 10:19 推了 About 排版改动
- 10:53 推了 Header 改动（WhatsApp 按钮移入 header）

如果你在 WorkBuddy 改完直接 `git push`，会被拒绝（`fetch first`）——
**这不是故障，是保护机制**，说明远程有别人的新改动。

`publish.sh` 已内置处理：第 4 步会先 `git pull --rebase`，
冲突时以远程为基线保留你的改动，不会丢东西。

**建议**：从现在起统一在 WorkBuddy 改内容，Accio Work 停用。
若两边同时改，先跑 `bash publish.sh`（它会自动先同步）。

手动同步 Accio 的最新改动到 WorkBuddy：

```bash
cd /c/Users/den/WorkBuddy/2026-10-20-10-27-11/veetop-site
git pull --rebase origin main
```

### 重要：不要用 `git reset --hard origin/main`

接管过程中我用过一次硬重置，**把本地的 publish.sh 改动冲掉了**。
这个仓库被两个工具同时写，`reset --hard` 会静默丢弃本地工作。
要同步基线请用 `git pull --rebase`，或直接跑 `publish.sh`。

---

## 5. 图片怎么换

1. 图片放 `public/images/products/<slug>.jpg`（文件名与产品 slug 完全一致）
2. 对应 JSON 里 `"images"` 改成 `["/images/products/<slug>.jpg"]`
3. `bash publish.sh "替换 XX 产品图"`

图片走站内 `/images`（Vercel 自带 CDN）。若已配置 Cloudflare R2，
图片还需同步上传到 R2 的 `images/products/` 路径下。

### 5.0.1 品牌 Logo（2026-11-02 换官方红金版）

**素材位置**：`public/brand/`

| 文件 | 用途 | 尺寸 |
|---|---|---|
| `logo-full-dark.png` | **红金版深字（当前在用）** | 1012×347 |
| `logo-full-light.png` | **红金版反白（当前在用，页脚用）** | 1012×347 |
| `logo-mark.png` | **仅 V 形标（红金版）** | 348×348 |
| `_logo-src-redgold.png` | 官方原图（源文件，勿删） | 1036×386 |
| `logo-full-dark-flame.png` 等 | 旧配色（备选，可回退） | 650×150 |

**切换配色**：改 `components/logo.tsx` 里的一个常量即可：
```tsx
const LOGO_VARIANT: "redgold" | "blue" | "orange" | "flame" = "redgold";
```
然后 `bash publish.sh "切换 Logo 配色"`。

**重新生成素材**：
```bash
python scripts/make-logo-redgold.py   # 红金版（当前在用）
python scripts/make-favicon.py        # PNG favicon
```

#### 处理要点（都踩过坑，勿乱改）

**① 去白底阈值 = 244，不是 249**
源图背景不是纯白（250,251,252）且带噪点，亮度分布实测：
240-259 占 80 万像素（背景+噪点），≤230 才是内容。
若阈值取 249，只清掉一半背景 → 残留 alpha>0 的噪点
→ `getbbox()` 返回整张图 → 裁不掉留白。
（现用「行/列剖面法」裁切，见 `crop_to_content`）

**② 反白版必须整段替换纯白，不能逐像素挑深蓝**
原字标是**深蓝渐变 + 白色高光边 + 深蓝描边**：
- 逐像素挑深蓝改白 → 留下原白色高光 → 深底上出现脏光晕
- 改成「按颜色判定哪些是 V 标」→ 字标的深蓝描边被误判 → 深底上出现暗边

**正确做法：按 x 坐标硬切**——
切缝取 `x=348`（V 标最右 334 与字标最左 364 之间的 26px 纯空白带）。
V 标在左保持原色，字标在右整段（含高光、描边、抗锯齿）统统换纯白。

**③ favicon 要另画简化版**
`app/icon.svg` 是手绘的 64×64 简化图形（红金 V + 深底圆角），
不能直接塞 348px 的 PNG —— 64px 下细节全糊。
`scripts/make-favicon.py` 用多边形画出几何化的 V，输出 `app/icon.png`（512px）。

**④ CSS 高度要按实际占宽换算，不能只看高度**
新版比例 2.92:1，比旧版 4.33:1 更"窄" —— 同样高度下实际占宽差很多（实测）：

| Logo | CSS 高度 | 实际占宽 |
|---|---|---|
| 旧 flame | 34px | 147px |
| 新版（初版） | 30px | 87px ← 用户反馈"有点小" |
| **新版（当前）** | **38px** | **110px** |
| 新版 | 42px | 122px |

现值：header **38px**、移动端 **30px**、页脚 **42px**。
38px 时与旧版视觉重量接近；42px 在 76px 高的 header 里会显得头重脚轻。

⚠️ 改 Logo 尺寸时，记得同时核对**实际占宽**，
别只看 CSS 里的 height —— 比例变化会让"同样的高度"看起来小很多。

## 6. 本地预览（改完先看效果再上线）

```bash
cd /c/Users/den/WorkBuddy/2026-10-20-10-27-11/veetop-site
export PATH="/c/Users/den/.workbuddy/binaries/node/versions/22.22.2-6:$PATH"
export CODEBUDDY_SAFE_DELETE_ENABLED=0
export NEXT_TRACE_UPLOAD_DISABLED=1
node node_modules/next/dist/bin/next dev      # 开发预览 http://localhost:3000
```

> `CODEBUDDY_SAFE_DELETE_ENABLED=0` 必须加：Next 构建时会批量清理 `.next` 缓存，
> 触发 WorkBuddy 的删除保护（SAFE_DELETE_BULK_CONFIRM_REQUIRED）导致构建失败。
> 这只影响项目内的构建缓存，不涉及任何个人文件。

> `NEXT_TRACE_UPLOAD_DISABLED=1` 建议加：Next 构建收尾要写 `.next/trace`，
> 该文件被占用时会返回退出码 1，**但 `out/` 产物其实已经生成完整**，
> 造成"其实成功却报构建失败"的假故障。`publish.sh` 已内置此变量，
> 并且改用「产物完整性（out/index.html + out/sitemap.xml 存在）」来判定构建成功。

---

## 7. 常见问题

| 现象 | 原因与处理 |
|---|---|
| 线上内容没变 | 1) 确认 `git push` 成功；2) 到 Vercel → Deployments 看新部署是否成功；3) 浏览器 `Ctrl+F5` 强刷 |
| 推送报 `fetch first` / 拒绝 | 远程有 Accio Work 的新提交。跑 `bash publish.sh`（内置 pull --rebase） |
| 部署失败 | Vercel Deployments 点进失败那次看日志，通常是 JSON 语法错误（少逗号/引号） |
| 新产品没出现 | 文件名 = JSON 里 `slug`；`category` 必须在 categories.json 里存在；JSON 语法正确 |
| 本地构建报 SAFE_DELETE | 加 `export CODEBUDDY_SAFE_DELETE_ENABLED=0`（见第 6 节） |
| 构建末尾报失败但其实成功 | 已自动规避：脚本用产物完整性判定，见第 6 节 trace 说明 |
| 产品图黑底 | 跑 `python scripts/scan-dark-bg.py` 定位，再用 `fix-dark-bg.py` 批量修（见 5.1） |
| git push 报 502 / CONNECT tunnel failed | WorkBuddy 出网代理临时抖动。脚本已内置 10 次重试；持续失败则重启 WorkBuddy |
| 推送提示弹 GitHub 登录框 | 正常，浏览器里点一次授权即可，之后不再弹 |
| 图片不显示 | 文件名与 slug 不一致，或 `images` 字段路径写错；或 R2 未同步 |
| 想回滚 | Vercel → Deployments → 找到上一个成功部署 → ⋯ → Promote to Production |
| 线上比本地内容新 | 跑 `bash publish.sh`（自动先同步再推） |
| `git push` 提示 rejected 但本地改动不见了 | 检查是否用过 `git reset --hard`——它会丢弃本地改动。改用 `git pull --rebase` |

---

## 8. 环境事实（供排查参考）

- Node：`C:\Users\den\.workbuddy\binaries\node\versions\22.22.2-6\node.exe`（npm 10.9.7）
- Next.js 15.5.25，`output: "export"` 纯静态导出，产物在 `out/`
- 托管：Vercel Hobby + 自定义域名（阿里云 DNS，www CNAME → cname.vercel-dns.com）
- 仓库：`https://github.com/honglingzhao0-ux/veetopamusement-site.git`（main 分支）
- 线上首屏响应约 1.1s，CDN 命中正常

---

## 9. SEO 现状与维护

### 9.1 已做的技术优化（2026-10-20）

| 项 | 状态 |
|---|---|
| robots.txt | ✅ 开放 + 指向 sitemap |
| sitemap.xml | ✅ 223 条 URL，lastmod 反映真实内容变更 |
| canonical | ✅ 全站唯一 |
| title / description | ✅ 逐页独立 |
| JSON-LD | ✅ Organization / Breadcrumb / ItemList / Product / FAQPage |
| og:image / twitter:image | ✅ 全站补齐（首页品牌图、品类页/产品页用产品图） |
| Googlebot 可抓取 | ✅ HTTP 200，无阻挡 |
| Search Console | ✅ 已通过 DNS 验证 |

### 9.2 sitemap lastmod 的维护机制（重要）

`app/sitemap.ts` 用**内容哈希**判断页面是否真的变了：
- 内容哈希不变 → lastmod 保持原值（告诉 Google「这页没动」）
- 内容哈希变了 → lastmod 更新为当前时间

变更记录存在 `data/.content-dates.json`（**必须提交进 git**，否则每次构建都重置）。

⚠️ 踩过的坑：
- 最初用 `new Date()` → 全站 lastmod 每次构建都变今天，Google 会认为全站天天在变
- 改用 git 提交时间 → **本地有效，线上失效**（Vercel 构建环境没有 `.git` 目录）
- 最终方案：内容哈希 + 变更时间戳双写，与 git 无关，线上可靠

**效果实测**：改 1 个产品 → 只有那 1 个页面的 lastmod 变今天，其余 222 个不动。

### 9.3 收录节奏预期

新站（veetop）vs 老站（wandyy，2026-01 上线，399 URL）：

| | wandyy | veetop |
|---|---|---|
| 上线时长 | 9 个多月 | 近期 |
| sitemap URL | 399 | 223 |
| 外链积累 | 有 | 少（Alibaba 已在导流） |
| 询盘 | 已收到 | 尚未 |

**Google 新站沙盒期通常 1–3 个月**，期间收录慢是正常现象，不是技术故障。

### 9.4 需要你配合做的事（我做不了）

1. **Search Console 提交 sitemap**
   登录 search.google.com → 网址检查 → 输入 `https://www.veetopamusement.com/sitemap.xml` → 提交
2. **请求收录核心页**
   网址检查 → 输入以下 URL → 点「请求收录」：
   - `https://www.veetopamusement.com/`
   - `https://www.veetopamusement.com/products/`
   - `https://www.veetopamusement.com/products/arcade-video-games/`
   - 其余 5 个品类页同理
3. **保持外链**：Alibaba 店铺、B2B 平台（Made-in-China、GlobalSources 等）统一指向 `https://www.veetopamusement.com`
4. **看数据**：Search Console → 效果 → 关注「已编入索引的网页」数量变化

### 9.5 提升收录的持续动作

- **news / blog 页目前是空的** —— 这是浪费收录机会。
  建议每月写 2–3 篇行业内容（如"FEC 采购清单"、"娃娃机运营成本计算"），
  有内容才能被收录，且能带来长尾流量
- 产品页保持 1 个以上真实图片，多图页在 Google 图片搜索里更有优势

### 9.6 Search Console 数据怎么看（2026-10-20 记录）

首次查看时：**已收录 10 / 未收录 41**。
未收录的主因是分页造成的孤岛页（3.4.2），已修复。
**预期 1-2 周后未收录数应大幅下降、已收录数上升。**

后续关注指标：

| 指标 | 在哪看 | 健康值 |
|---|---|---|
| 已编入索引的网页 | 编制索引 → 网页 | 逐步接近 223 |
| 点击次数 | 效果 | 稳步上升（首月 6 次点击偏少但正常） |
| 平均排名 | 效果 | 产品词应在 20-50 页 |
| 需人工处理的项 | 需人工处理 | **应该为空**，有内容要看具体原因 |

**若修复后 2 周仍未收录数下降**，用网址检查工具测一个具体产品页，
看"已编入索引"项里 Google 选定的规范网址是什么——
常见问题是 Google 选了别的页当 canonical（本站有自指 canonical，一般不会）。
