---
marp: true
theme: default
paginate: true
---

<style>
@import url("https://fonts.googleapis.com/css2?family=Zen+Old+Mincho:wght@400;600&family=Zen+Kaku+Gothic+New:wght@300;400;500&family=Quicksand:wght@400;500&display=swap");

:root {
  --base: #f4f5f7;
  --base-2: #f0f2f0;
  --ink: #2c3e50;
  --ink-soft: #4f5d54;
  --sage: #8da399;
  --dusty: #9cadce;
  --mist: #e6e6fa;
  --charcoal: #2b3136;
}

section {
  background: linear-gradient(160deg, var(--base), var(--base-2));
  color: var(--charcoal);
  font-family: "Zen Kaku Gothic New", "Quicksand", sans-serif;
  line-height: 2.0;
  letter-spacing: 0.02em;
  padding: 64px 72px;
  position: relative;
  overflow: hidden;
}

section::before {
  content: "";
  position: absolute;
  inset: -10% -10% auto auto;
  width: 70%;
  height: 60%;
  background:
    radial-gradient(40% 40% at 20% 20%, rgba(141, 163, 153, 0.18), transparent 70%),
    radial-gradient(50% 45% at 70% 35%, rgba(156, 173, 206, 0.16), transparent 72%),
    radial-gradient(35% 35% at 55% 75%, rgba(230, 230, 250, 0.25), transparent 70%);
  filter: blur(2px);
  pointer-events: none;
}

h1,
h2,
h3 {
  font-family: "Zen Old Mincho", serif;
  color: var(--ink);
  font-weight: 600;
  letter-spacing: 0.06em;
}

h1 {
  font-size: 56px;
  margin-bottom: 12px;
  position: relative;
}

h1::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -10px;
  width: 55%;
  height: 12px;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='420' height='18' viewBox='0 0 420 18' fill='none'><path d='M2 12 C40 2, 90 18, 140 10 C210 -2, 280 20, 360 8 C390 2, 408 6, 418 12' stroke='%232c3e50' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round'/></svg>");
  background-repeat: no-repeat;
  background-size: contain;
  opacity: 0.9;
}

strong {
  color: var(--ink-soft);
}

code {
  background: rgba(156, 173, 206, 0.18);
  color: var(--ink);
  padding: 0 6px;
  border-radius: 6px;
}

pre code {
  background: rgba(156, 173, 206, 0.12);
  color: var(--ink);
  line-height: 1.7;
  border-radius: 12px;
}

ul {
  margin-top: 8px;
}

ul li {
  list-style: none;
  position: relative;
  padding-left: 28px;
  margin-bottom: 8px;
}

ul li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 6px;
  width: 18px;
  height: 18px;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='20' height='20' viewBox='0 0 20 20' fill='none'><path d='M3 12 C6 3, 14 3, 17 12 C15 16, 10 18, 7 15' stroke='%234f5d54' stroke-width='1.6' stroke-linecap='round' stroke-linejoin='round'/></svg>");
  background-repeat: no-repeat;
  background-size: contain;
}

section.hero::after {
  content: "";
  position: absolute;
  right: -6%;
  bottom: -8%;
  width: 70%;
  height: 70%;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='900' height='700' viewBox='0 0 900 700' fill='none'><path d='M80 520 C120 360, 220 260, 360 230 C470 208, 520 150, 560 120 C640 60, 730 80, 780 150 C820 206, 792 270, 720 300 C640 332, 560 322, 480 350 C390 382, 320 450, 260 520 C210 580, 150 620, 120 640' stroke='%232c3e50' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round'/><path d='M520 170 C560 150, 610 155, 640 188 C664 215, 656 250, 620 264 C584 278, 548 260, 520 235' stroke='%232c3e50' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round'/></svg>");
  background-repeat: no-repeat;
  background-size: contain;
  opacity: 0.35;
  pointer-events: none;
}

section.flow::after {
  content: "";
  position: absolute;
  right: 6%;
  top: 18%;
  width: 45%;
  height: 60%;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='520' height='520' viewBox='0 0 520 520' fill='none'><path d='M50 70 C120 40, 180 60, 210 120 C240 180, 200 230, 140 250 C90 268, 70 300, 90 340 C112 385, 180 388, 235 350 C290 312, 340 320, 380 360 C420 400, 440 460, 470 490' stroke='%239cadce' stroke-width='2.4' stroke-linecap='round' stroke-linejoin='round'/><circle cx='210' cy='120' r='8' fill='none' stroke='%238da399' stroke-width='2'/><circle cx='140' cy='250' r='8' fill='none' stroke='%238da399' stroke-width='2'/><circle cx='235' cy='350' r='8' fill='none' stroke='%238da399' stroke-width='2'/></svg>");
  background-repeat: no-repeat;
  background-size: contain;
  opacity: 0.5;
  pointer-events: none;
}

section.botanical::after {
  content: "";
  position: absolute;
  left: -4%;
  bottom: -8%;
  width: 50%;
  height: 60%;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='520' height='520' viewBox='0 0 520 520' fill='none'><path d='M60 420 C120 360, 180 330, 240 300 C300 270, 360 250, 410 200 C450 160, 470 120, 470 80' stroke='%238da399' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round'/><path d='M190 330 C160 310, 140 280, 130 250' stroke='%238da399' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/><path d='M300 280 C330 250, 360 230, 400 220' stroke='%238da399' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/><path d='M250 300 C260 260, 260 220, 240 180' stroke='%238da399' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/></svg>");
  background-repeat: no-repeat;
  background-size: contain;
  opacity: 0.45;
  pointer-events: none;
}

section.triad::after {
  content: "";
  position: absolute;
  right: 4%;
  bottom: 10%;
  width: 42%;
  height: 45%;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='420' height='360' viewBox='0 0 420 360' fill='none'><path d='M60 260 C120 200, 180 200, 240 240 C300 280, 340 260, 380 220' stroke='%232c3e50' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round'/><circle cx='90' cy='250' r='10' fill='none' stroke='%239cadce' stroke-width='2'/><circle cx='210' cy='230' r='10' fill='none' stroke='%238da399' stroke-width='2'/><circle cx='330' cy='230' r='10' fill='none' stroke='%239cadce' stroke-width='2'/></svg>");
  background-repeat: no-repeat;
  background-size: contain;
  opacity: 0.5;
  pointer-events: none;
}

section.concept::after {
  content: "";
  position: absolute;
  left: 6%;
  top: 18%;
  width: 35%;
  height: 55%;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='360' height='520' viewBox='0 0 360 520' fill='none'><path d='M70 470 C90 380, 110 320, 150 260 C190 200, 240 180, 290 160' stroke='%234f5d54' stroke-width='2.2' stroke-linecap='round' stroke-linejoin='round'/><path d='M140 300 C120 280, 110 250, 110 230' stroke='%234f5d54' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/><path d='M200 240 C230 220, 260 200, 290 190' stroke='%234f5d54' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/></svg>");
  background-repeat: no-repeat;
  background-size: contain;
  opacity: 0.5;
  pointer-events: none;
}

section.hero h2,
section.hero p {
  color: var(--ink-soft);
}

section.hero {
  justify-content: center;
}

section.hero h1 {
  font-size: 64px;
}

section.hero h2 {
  font-size: 28px;
  margin-top: 18px;
}

section .accent {
  color: var(--dusty);
  font-family: "Quicksand", sans-serif;
  letter-spacing: 0.2em;
}
</style>

<!-- data-nav: "00. TITLE" -->

<!-- _class: hero -->

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地

---

<!-- data-nav: "01. INTRODUCTION" -->

<!-- _class: concept -->

# INTRODUCTION

個人的に利用している **Agent Skills** を集めているリポジトリです。

再利用可能なスキル群を一元管理し、各スキルは `SKILL.md` を起点に手順・ルール・補助資料を参照します。依頼内容に応じて適切なスキルを選択し、最小限の参照で作業可能です。

---

<!-- data-nav: "02. PURPOSE" -->

# PURPOSE

リポジトリの目的は、再利用可能なスキル群を一元管理することです。依頼内容に応じて適切な `SKILL.md` を読み、最小限の参照で作業を進めます。スキルごとの責務を明確化し、保守性を高めます。

独自作成のスキルだけでなく、Codexなどが提供しているSkillも含む包括的なスキル集約を実現します。

04

主要な目的

---

<!-- data-nav: "03. STRUCTURE" -->

<!-- _class: flow -->

# STRUCTURE

各スキルは `<skill-name>/` 配下に配置され、必須ファイルとして `SKILL.md` を持ちます。任意で `README.md`、`references/`、`scripts/`、`assets/` を含めることができます。

```
<skill-name>/
├── SKILL.md      # 必須
├── README.md     # 任意
├── references/   # 任意
├── scripts/      # 任意
└── assets/       # 任意
```

---

<!-- data-nav: "04. SKILLS" -->

# SKILLS

### CODE SIMPLIFIER

機能を変えずにコードを簡素化・整備します。

### DOCUMENT REVIEW

README/ドキュメントの品質レビューを行います。

### MARKDOWN READER

Markdownを段階的に読む（見出しツリー表示・セクション抽出）。

### GIT OPERATIONS

コミット/プッシュ/PR作成、ブランチ整理、リリースノート生成。

---

<!-- data-nav: "05. SKILLS" -->

# SKILLS

### DAILY REPORT

Claude CodeやCodexの会話履歴を分析し日報を作成します。

### PDF CONVERTER

Markdownを1枚の縦長PDFに変換し余白をトリムします。

### PLAN

実行計画の作成・保存・更新・削除を管理します。

### AGENT MEMORY

記憶の保存・想起・整理の依頼に対応します。

---

<!-- data-nav: "06. USAGE" -->

# USAGE

01

スキルを選ぶ

依頼内容に合うスキルを選択します。

02

SKILL.mdを読む

対象スキルの `SKILL.md` を読み、必要最小限の情報だけ参照します。

03

実行する

指示に従って作業を実行します。

---

<!-- data-nav: "07. FEATURES" -->

<!-- _class: botanical -->

# FEATURES

- MODULAR DESIGN

  各スキルが独立しており、必要なものだけを使用可能です。

- REUSABILITY

  一度作成したスキルを様々なプロジェクトで活用できます。

- CLEAR DOCUMENTATION

  `SKILL.md` に目的・適用条件・手順・制約を明記しています。

- PRACTICALITY

  実際の作業で使えるスキルを厳選しています。

このリポジトリの強みは、モジュラー設計と明確なドキュメントにあります。各スキルは独立しており、必要なものだけを選択して使用できます。

---

<!-- data-nav: "08. INSTALLATION" -->

# INSTALLATION

このリポジトリを配置し、各スキルの `SKILL.md` を参照できる状態にします。

```bash
# 各スキルは独立しているため、
# 必要なスキルだけを選択して使用可能
```

各スキルは独立しているため、必要なスキルだけを選択して使用可能です。

---

<!-- data-nav: "09. ROADMAP" -->

<!-- _class: triad -->

# ROADMAP

新しいスキルは専用ディレクトリを作成し、`SKILL.md` に目的・適用条件・手順・制約を明記します。補助資料やスクリプトは必要最小限に限定します。

継続的にスキルを追加・改善していきます。

- **新規スキル追加**

  専用ディレクトリを作成

- **ドキュメント整備**

  `SKILL.md` に詳細を明記

- **継続的改善**

  スキルの追加・更新を継続

---

<!-- data-nav: "10. LICENSE" -->

<!-- _class: concept -->

# LICENSE

**基本ライセンス**

MIT License

**提供元準拠**

他の方から提供されたSkillは提供元のライセンスに準拠します。

---

<!-- _class: hero -->

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地へようこそ
