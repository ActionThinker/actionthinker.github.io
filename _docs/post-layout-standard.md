# ActionThinker 观点文章 · 杂志阅读版式标准 v1.0

> 生效：2026-12-31 ｜ 适用范围：`_posts/` 下全部观点文章（自动生效，无需逐篇改）
> 实现文件：`_layouts/post.html`（含内嵌 CSS）、`_includes/post-cta.html`
> 本文件在 `_docs/` 下，Jekyll 不构建、不公开，仅供写稿与改版时对照。

## 1. 设计目标

让每一篇观点文章都像翻一本杂志：

1. **封面（Masthead）**：深墨蓝底，金色 overline、衬线大标题、导语、日期 / 作者 / 阅读时长。
2. **纸面（Paper）**：米色纸张 + 细颗粒纹理，深墨色正文，衬线字体，约 18px / 行高 2.05，一屏约 30–34 个汉字，长文不累。
3. **节奏**：首段结论（加粗整段作「导语」时不加高亮底）、首字下沉（首段以正文起笔时）、`##` 自动编号、金句引用块、`###` 左金线、文末 ✦ 与标签。
4. **延续 H5 信件的排版语言**：深色幕布 + 米色纸张 + 金色点缀 + 楷体引文 + 极细金线，和 `/letters/` 的公开信是同一套视觉家族。

## 2. 视觉 Token

| 项目 | 值 | 用途 |
|---|---|---|
| 墨蓝 | `#1a2a3a` → `#131d2b`（渐变） | 封面、CTA 卡片底、表头 |
| 画布 | `#0d1320` → `#0a0e16` | 文章页页面底色（纸面之外） |
| 纸 | `#f8f2e4` → `#efe5cf` + SVG 颗粒 | 正文纸面 |
| 墨 | `#332a21` | 正文 |
| 强调金 | `#c9a96e` / `#e6c58c` / `#b07a2a` | overline、序号、按钮、链接下划线 |
| 朱砂 | `#9b3a2a` | 首字下沉 |
| 正文衬线 | `"Noto Serif SC","Source Han Serif SC","Songti SC","STSong","SimSun",serif` | 标题、正文、导语、引用之外 |
| 楷体 | `"Kaiti SC","STKaiti","KaiTi","楷体", serif` | `blockquote` 引用块 |
| 界面字 | `'DM Sans', 'PingFang SC', 'Microsoft YaHei', sans-serif` | kicker、meta、按钮、标签 |

## 3. 结构（`_layouts/post.html` 输出）

```
.mag-progress                 顶部 2px 阅读进度条（金色渐变，随滚动）
.mag-page
  header.mag-cover            深色封面：kicker / h1.mag-title / p.mag-deck（有 subtitle 才显示）/ 菱形分隔 / meta（日期 · 作者 · 约 N 分钟）
  .mag-wrap                   width min(780px, 100%-24px)，上移 -38px 叠住封面下沿
    article.mag-paper         米色纸面
      .mag-body               {{ content }}
      .mag-end                ✦ + 标签 pills
    include post-cta.html     CTA 卡片（延伸一步 / 这篇文章对你有启发？）
    nav.mag-pager             上一篇 / 下一篇（左右卡片）
    .mag-back                 回到全部观点文章 + 分享按钮（如启用）
    .disqus-comments          评论（如启用）
```

### 正文元素规则（全部由 CSS 自动生效，无需手写 class）

| 元素 | 呈现 |
|---|---|
| 首段（非加粗起笔） | 首字下沉：朱砂色大字，2.85em（移动端 2.4em） |
| 首段整段加粗 `**…**` | 视为「导语」：加粗但不加黄色高亮底 |
| `**重点**` | 深墨加粗 + 淡金荧光笔下划线 |
| `##` | 章节标题，顶部细金线 + 自动编号 `01 / 02 / 03…`（CSS counter，无需手写序号） |
| `###` | 左金线小标题（FAQ 问题、子标题） |
| `>` 引用 | 米白底 + 左金线 + 楷体 |
| 列表 | 金色圆点 / 金色序号 |
| 表格 | 墨蓝表头金字，斑马纹，移动端可横向滑动 |
| 图片 | 圆角 + 轻阴影，居中 |
| 行内代码 / 代码块 | 米金底 / 深蓝底 |
| `---` | 显示为金色 `· · ·` 分隔 |
| 链接 | 赭金下划线 |
| 正文 `# H1` | 自动隐藏（标题只保留封面一处） |

### 文末组件

- **CTA**（`_includes/post-cta.html`）：有 `cta_type`（如 `course`）走自定义文案 + 主按钮 + 「联合精选 · 含推广链接」注记；未配置则显示默认「预约 30 分钟沟通 / 查看所有服务」。
- **上下篇**：`page.previous`（← 上一篇）/ `page.next`（下一篇 →）。
- **阅读时长**：Liquid 按 `content | strip_html | size / 400 + 1` 分钟自动计算。
- **作者显示**：`author: ActionThinker`（或省略）→「陈露 · ActionThinker」；`agent` →「智能体独立创作」；`collab` →「人机共创」。

## 4. 写稿规范（Front matter + 正文）

```yaml
---
layout: post              # _config.yml 默认已指定，可省略
title: '问句或关键词：副题'  # ≤ 40 字；含用户会搜的词
subtitle: '一段导语'        # 可选；90–150 字；同时用于 meta description 与 JSON-LD description；不写则封面不显示导语
excerpt: '列表摘要'         # 可选；/posts/ 列表与 RSS 使用
date: 2026-12-31 12:00:00 +0800
author: ActionThinker
tags: [年度复盘, 一人公司]
schema: article
# 可选 CTA：
# cta_type: course
# cta_title / cta_desc / cta_label / cta_url
---
```

**日期提示**：GitHub Pages 以 UTC 构建，`date: YYYY-MM-DD 00:00:00 +0800` 的 URL 日期会落到**前一天**（`/2026-12-30-…/`）。要让 URL 日期与发布日一致，把时间写成 `12:00:00 +0800`（或其它不跨 UTC 零点的时刻）。

**正文写作约定**

1. **首段 100 字内给结论**（GEO 规则）：可以是整段加粗的导语，也可以是普通首段（会自动首字下沉）。
2. **用一个 `##` 分节**，每节回答一个问题；不要手写「一、二、三」序号（样式自动编号）。
3. **`###` 留给 FAQ 小问或子标题**；每篇至少 2 个 `### 问题？`。
4. **`**重点**` 只标关键句**，一段最多一处，避免满屏高亮。
5. **金句/引用用 `>`**；分隔用 `---`。
6. **不写正文 H1**（写了也会隐藏）。
7. 文末「相关阅读」自然引用 1 篇站内文章 + 1 个服务页，链接用描述性锚文本。

## 5. 发布前检查清单（与 CLAUDE.md GEO 规则一致）

- [ ] `title` 含关键词/问句，≤ 40 字
- [ ] `subtitle` 90–150 字（meta description）
- [ ] 至少 1 个 JSON-LD（`schema: article` 自动输出 Article）
- [ ] 首段结论在 100 字内
- [ ] ≥ 2 个 `###` FAQ 式问答
- [ ] 文中引用 1 篇文章 + 1 个服务页
- [ ] 关键句 `**加粗**`；列表 / 表格代替大段罗列
- [ ] 不新增内联样式（版式由 `_layouts/post.html` 统一负责）

## 6. 变更记录

- **v1.0（2026-12-31）**：首版。替代 Beautiful Jekyll 默认 `post` 布局（brand hero + bootstrap 容器 + 默认 `blog-post` 样式）；新增封面 / 纸面 / 自动编号 / 首字下沉 / 进度条 / 上下篇卡片 / 新 CTA；`post-cta.html` 同步改为 `.mag-cta` 结构。全站 84 篇观点文章自动生效。
