---
marp: true
theme: editorial
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400;600&family=Noto+Sans+JP:wght@300;400&display=swap');
  
  section {
    background: #F3F0EB;
    color: #333333;
    font-family: 'Noto Sans JP', sans-serif;
    font-weight: 300;
    padding: 80px 100px;
  }
  
  h1 {
    font-family: 'Noto Serif JP', serif;
    font-weight: 600;
    font-size: 3.5em;
    line-height: 1.3;
    color: #333333;
    margin-bottom: 0.3em;
    letter-spacing: 0.02em;
  }
  
  h2 {
    font-family: 'Noto Serif JP', serif;
    font-weight: 400;
    font-size: 1.8em;
    color: #708D81;
    margin-top: 0.5em;
    letter-spacing: 0.03em;
  }
  
  h3 {
    font-family: 'Noto Serif JP', serif;
    font-weight: 600;
    font-size: 1.4em;
    color: #E07A5F;
    margin-top: 1.5em;
    margin-bottom: 0.5em;
  }
  
  p, li {
    font-size: 1.1em;
    line-height: 1.8;
    color: #333333;
  }
  
  strong {
    font-weight: 400;
    color: #E07A5F;
  }
  
  code {
    background: #EBEBEB;
    color: #333333;
    padding: 0.2em 0.5em;
    border-radius: 3px;
    font-family: 'Monaco', monospace;
  }
  
  pre {
    background: #EBEBEB;
    padding: 1.5em;
    border-radius: 8px;
    border: none;
  }
  
  section::after {
    font-family: 'Noto Sans JP', sans-serif;
    font-size: 0.8em;
    color: #708D81;
  }
  
  /* 表紙スタイル */
  section[data-nav="00. TITLE"] {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding-left: 100px;
  }
  
  section[data-nav="00. TITLE"] h1 {
    font-size: 5em;
    line-height: 1.1;
    margin-bottom: 0.2em;
  }
  
  section[data-nav="00. TITLE"] h2 {
    position: relative;
    padding-top: 1em;
    font-size: 1.5em;
  }
  
  section[data-nav="00. TITLE"] h2::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 80px;
    height: 1px;
    background: #708D81;
  }
  
  /* リスト装飾 */
  ul {
    list-style: none;
    padding-left: 0;
  }
  
  li {
    position: relative;
    padding-left: 1.5em;
    margin-bottom: 0.8em;
  }
  
  li::before {
    content: '—';
    position: absolute;
    left: 0;
    color: #E07A5F;
  }
---

<!-- data-nav: "00. TITLE" -->

# TEMPLE OF  
SKILLS

## AGENT SKILLS の聖地

---

<!-- data-nav: "01. INTRODUCTION" -->

# Introduction

個人的に利用している **Agent Skills** を集めているリポジトリです。

再利用可能なスキル群を一元管理し、各スキルは `SKILL.md` を起点に手順・ルール・補助資料を参照します。

依頼内容に応じて適切なスキルを選択し、最小限の参照で作業可能です。

---

<!-- data-nav: "02. PURPOSE" -->

# Purpose

リポジトリの目的は、再利用可能なスキル群を一元管理することです。

依頼内容に応じて適切な `SKILL.md` を読み、最小限の参照で作業を進めます。スキルごとの責務を明確化し、保守性を高めます。

独自作成のスキルだけでなく、Codexなどが提供しているSkillも含む包括的なスキル集約を実現します。

<div style="text-align: center; margin-top: 3em; color: #708D81; font-size: 0.9em;">

主要な目的

</div>

---

<!-- data-nav: "03. STRUCTURE" -->

# Structure

各スキルは `<skill-name>/` 配下に配置され、必須ファイルとして `SKILL.md` を持ちます。

任意で `README.md`、`references/`、`scripts/`、`assets/` を含めることができます。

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

# Skills

### Code Simplifier

機能を変えずにコードを簡素化・整備します。

### Document Review

README/ドキュメントの品質レビューを行います。

### Markdown Reader

Markdownを段階的に読む（見出しツリー表示・セクション抽出）。

### Git Operations

コミット/プッシュ/PR作成、ブランチ整理、リリースノート生成。

---

<!-- data-nav: "05. SKILLS" -->

# Skills

### Daily Report

Claude CodeやCodexの会話履歴を分析し日報を作成します。

### PDF Converter

Markdownを1枚の縦長PDFに変換し余白をトリムします。

### Plan

実行計画の作成・保存・更新・削除を管理します。

### Agent Memory

記憶の保存・想起・整理の依頼に対応します。

---

<!-- data-nav: "06. USAGE" -->

# Usage

<div style="display: flex; flex-direction: column; gap: 2em; margin-top: 2em;">

<div style="display: flex; align-items: start;">
  <div style="min-width: 60px; color: #E07A5F; font-size: 2.5em; font-family: 'Noto Serif JP', serif; margin-right: 1.5em;">①</div>
  <div>
    <h3 style="margin-top: 0;">スキルを選ぶ</h3>
    <p>依頼内容に合うスキルを選択します。</p>
  </div>
</div>

<div style="border-left: 1px dotted #708D81; height: 40px; margin-left: 30px;"></div>

<div style="display: flex; align-items: start;">
  <div style="min-width: 60px; color: #E07A5F; font-size: 2.5em; font-family: 'Noto Serif JP', serif; margin-right: 1.5em;">②</div>
  <div>
    <h3 style="margin-top: 0;">SKILL.mdを読む</h3>
    <p>対象スキルの <code>SKILL.md</code> を読み、必要最小限の情報だけ参照します。</p>
  </div>
</div>

<div style="border-left: 1px dotted #708D81; height: 40px; margin-left: 30px;"></div>

<div style="display: flex; align-items: start;">
  <div style="min-width: 60px; color: #E07A5F; font-size: 2.5em; font-family: 'Noto Serif JP', serif; margin-right: 1.5em;">③</div>
  <div>
    <h3 style="margin-top: 0;">実行する</h3>
    <p>指示に従って作業を実行します。</p>
  </div>
</div>

</div>

---

<!-- data-nav: "07. FEATURES" -->

# Features

<div style="margin-top: 2em;">

**Modular Design**  
各スキルが独立しており、必要なものだけを使用可能です。

**Reusability**  
一度作成したスキルを様々なプロジェクトで活用できます。

**Clear Documentation**  
`SKILL.md` に目的・適用条件・手順・制約を明記しています。

**Practicality**  
実際の作業で使えるスキルを厳選しています。

</div>

<div style="margin-top: 3em; padding: 2em; background: #EBEBEB; border-radius: 8px; font-style: italic; color: #708D81;">

このリポジトリの強みは、モジュラー設計と明確なドキュメントにあります。各スキルは独立しており、必要なものだけを選択して使用できます。

</div>

---

<!-- data-nav: "08. INSTALLATION" -->

# Installation

このリポジトリを配置し、各スキルの `SKILL.md` を参照できる状態にします。

```bash
# 各スキルは独立しているため、
# 必要なスキルだけを選択して使用可能
```

<div style="margin-top: 2em; color: #708D81; font-size: 0.95em; line-height: 1.8;">

各スキルは独立しているため、必要なスキルだけを選択して使用可能です。

</div>

---

<!-- data-nav: "09. ROADMAP" -->

# Roadmap

新しいスキルは専用ディレクトリを作成し、`SKILL.md` に目的・適用条件・手順・制約を明記します。

補助資料やスクリプトは必要最小限に限定します。継続的にスキルを追加・改善していきます。

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 2em; margin-top: 3em;">

<div>
  <div style="color: #E07A5F; font-size: 1.2em; margin-bottom: 0.5em;">●</div>
  <h3 style="margin-top: 0;">新規スキル追加</h3>
  <p style="font-size: 0.95em;">専用ディレクトリを作成</p>
</div>

<div>
  <div style="color: #708D81; font-size: 1.2em; margin-bottom: 0.5em;">●</div>
  <h3 style="margin-top: 0;">ドキュメント整備</h3>
  <p style="font-size: 0.95em;"><code>SKILL.md</code> に詳細を明記</p>
</div>

<div>
  <div style="color: #E07A5F; font-size: 1.2em; margin-bottom: 0.5em;">●</div>
  <h3 style="margin-top: 0;">継続的改善</h3>
  <p style="font-size: 0.95em;">スキルの追加・更新を継続</p>
</div>

</div>

---

<!-- data-nav: "10. LICENSE" -->

# License

<div style="margin-top: 2em;">

<div style="margin-bottom: 2em;">
  <h3 style="color: #708D81;">基本ライセンス</h3>
  <p style="font-size: 1.3em; font-family: 'Noto Serif JP', serif;">MIT License</p>
</div>

<div style="margin-top: 3em; padding-top: 2em; border-top: 1px solid #EBEBEB;">
  <h3 style="color: #708D81;">提供元準拠</h3>
  <p>他の方から提供されたSkillは提供元のライセンスに準拠します。</p>
</div>

</div>

---

<div style="display: flex; flex-direction: column; justify-content: center; align-items: center; height: 100%; text-align: center;">

# TEMPLE OF  
SKILLS

<div style="margin-top: 2em; color: #708D81; font-size: 1.3em; font-family: 'Noto Serif JP', serif; font-style: italic;">

AGENT SKILLS の聖地へようこそ

</div>

</div>
