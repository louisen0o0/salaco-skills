# SALACO Skills

Four Agent Skills for Claude Code and other tools that read `SKILL.md`: long-form writing, long-form to Xiaohongshu, App Store naming, and App Store review checks.

**How to use:** copy a skill folder (for example `longform-writing/`) into your Claude Code skills directory, then ask for the task in plain words. Each folder holds one `SKILL.md`.

---

## Long-form Writing: Zero-Fiction Craft
`longform-writing/`

Write long-form posts that hold up under scrutiny: pick one of four genres, cut every invented line, degrade cleanly on thin notes, and run a 16-point edit.

Drop raw field notes in, and get a long-form draft a skeptical editor would actually sign off on. Before a single sentence is written, this skill locks one of four genres, walls off evidence from hype, lists every missing fact instead of guessing, strips 13 AI tells, and audits 16 checks.

## Long-form to XHS: Slide-Split Engine
`longform-to-xhs/`

Turn a long-form article into a Xiaohongshu photo note without gutting the facts: formula-paced 3:4 image pages, a 100–140 char caption, and exact cover specs.

Xiaohongshu flips the long-form rule upside down: the caption box is not where the article lives. Drop your finished piece in, and this skill gates it by A/B/C type, computes exact 3:4 page counts via ceil(chars/180), splits cleanly past 12 pages, and locks a 100–140 char hook—zero fluff added.

## App Store Naming: 30-Char Search Budget
`app-store-naming/`

Treat your 30-char App Store name like scarce memory: verify search intent and top-50 reachability, split 30/30/100 fields with zero repeats, pick 1 of 3 plays.

Those 30 characters in your App Store title are costly real estate for a zero-ad app—yet many builders burn them on brand names nobody types. This skill runs five keyword gates first, budgets 30/30/100 chars per locale with zero overlap, and ships three distinct naming strategies.

Built for App Store storefronts outside mainland China. Mainland filing and local regulatory requirements are out of scope.

## App Store Review Guard: 15-Clause Audit
`app-store-review-guard/`

Audit your iOS build before hitting Submit: 15 checks ordered by rework cost—4.3 duplicates, 4.2 thinness, 5.1.1(ix), IAP, privacy—plus 6-slot Review Notes.

Every line in this checklist exists because an iOS build hit a real App Review wall. Before you click Submit, it runs 15 checks ordered by rework cost—positioning (4.3, 4.2, 4.1, 5.1.1ix), binary (5.1.1i/viii, IAP, export flag), and metadata (2.3.7, 5.2.1)—then drafts 6-slot Review Notes.

Covers Apple App Review only. Mainland-China filing and other local regulatory requirements are out of scope.

---

## 中文

**用法：**把技能文件夹（比如 `longform-writing/`）复制到 Claude Code 的 skills 目录，然后直接用大白话说要做什么。每个文件夹里只有一个 `SKILL.md`。

### 长文写作·真事不编，材料少也能交稿
把真事写成能发的公众号长文：先定复盘、报道、观点或卖货，材料不够就降级交稿不硬编，洗掉 AI 腔再对齐标题首屏。

你把零散笔记和实测记录扔进对话框，它不急着动笔，先花 30 秒把稿子定进复盘、报道、观点或卖货四套结构之一。材料缺哪块就不进正文，文末单独列一行「这篇没有的」，过完 13 条去 AI 腔和 16 项自查，直接交出能发的公众号长文。

### 长文转小红书·全文进图，正文留引子
长文一稿多投小红书：先判分型，全文按算式拆进 3:4 图页，正文框只留 100–140 字引子与 3–5 个标签。

把刚发完的公众号长文贴进来，先拿原文三问判分型：纯教程直接给拆篇或单图金句，能转的立刻用「字数÷180」算出页数。全文按语义块装进图片页，正文框只留 100–140 字引子，连 1080×1440 封面参数一并给齐。

### App Store 命名·先验词再占位
零推广上架起名改名：先验搜索意图与店面前50，再按语种算30/30/100字符预算，出三策略候选与工具词表。

应用写好准备填商店后台，名字栏只有30字符，填品牌怕没人搜，填大词又排在50名外。这个命名技能先跑五道验词与排名核查，再按语种拆主词与品牌占位，交出保品牌、弃品牌、长尾三套候选、零重复关键词表与上架观测线。

本技能针对海外 App Store 上架；中国大陆区另有备案等属地要求，不在本技能范围内。

### 送审避坑·上架前 15 项条款分层自查
上架前15项合规自查：按定位、二进制、元数据三层排雷，核4.3/4.2/4.1/5.1.1ix条款，附六槽英文备注。

打包上传前贴上产品一句话、截图字样和账号已有清单，它按定位→二进制→元数据改动代价逐项核15条：先查4.3b账号风险与5.1.1ix禁用词，判不了的标未知并写明去哪查、要几分钟，并生成六槽位英文送审备注。

本技能只核 Apple 审核 15 条；中国大陆区的备案等属地要求不在其内。

---

Made by SALACO · https://salaco.dev · MIT License

<a href="https://indielaunch.dev/?ref=badge" target="_blank" rel="noopener"><img src="https://indielaunch.dev/badges/indielaunch-light.svg" alt="Featured on IndieLaunch" width="200" height="54" /></a>
