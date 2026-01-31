---
marp: true
theme: default
paginate: true
style: |
  /* ===========================
     Digital Pop & Academic
     デザインテーマ: デジタル・ポップ × アカデミック
     ========================== */
  
  /* 全体背景: ドットパターン */
  section {
    background: 
      radial-gradient(circle at 20% 80%, rgba(255, 0, 255, 0.15) 0%, transparent 50%),
      radial-gradient(circle at 80% 20%, rgba(0, 255, 255, 0.15) 0%, transparent 50%),
      radial-gradient(circle at 50% 50%, rgba(150, 0, 255, 0.1) 0%, transparent 60%),
      repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.03) 2px, rgba(0,0,0,0.03) 4px),
      repeating-linear-gradient(90deg, transparent, transparent 2px, rgba(0,0,0,0.03) 2px, rgba(0,0,0,0.03) 4px),
      #FFFFFF;
    color: #1a1a1a;
    font-family: 'Hiragino Kaku Gothic ProN', 'Noto Sans JP', sans-serif;
    padding: 60px 80px;
    position: relative;
    overflow: hidden;
  }
  
  /* アメーバ形状の装飾（四隅） */
  section::before {
    content: '';
    position: absolute;
    width: 400px;
    height: 400px;
    background: linear-gradient(135deg, #FF1493 0%, #FF00FF 50%, #9400D3 100%);
    opacity: 0.25;
    border-radius: 63% 37% 54% 46% / 55% 48% 52% 45%;
    top: -200px;
    left: -200px;
    animation: morph 15s ease-in-out infinite;
    z-index: 0;
  }
  
  section::after {
    content: '';
    position: absolute;
    width: 350px;
    height: 350px;
    background: linear-gradient(225deg, #00FFFF 0%, #00CED1 50%, #1E90FF 100%);
    opacity: 0.2;
    border-radius: 38% 62% 49% 51% / 41% 44% 56% 59%;
    bottom: -180px;
    right: -180px;
    animation: morph 20s ease-in-out infinite reverse;
    z-index: 0;
  }
  
  @keyframes morph {
    0%, 100% { border-radius: 63% 37% 54% 46% / 55% 48% 52% 45%; }
    25% { border-radius: 48% 52% 35% 65% / 59% 38% 62% 41%; }
    50% { border-radius: 39% 61% 58% 42% / 48% 67% 33% 52%; }
    75% { border-radius: 55% 45% 47% 53% / 38% 59% 41% 62%; }
  }
  
  /* 全てのコンテンツを前面に */
  section > * {
    position: relative;
    z-index: 1;
  }
  
  /* 見出しスタイル: 袋文字（白抜き＋黒縁） */
  h1 {
    font-size: 3.5em;
    font-weight: 900;
    color: #FFFFFF;
    text-shadow: 
      -3px -3px 0 #000,
      3px -3px 0 #000,
      -3px 3px 0 #000,
      3px 3px 0 #000,
      -4px 0 0 #000,
      4px 0 0 #000,
      0 -4px 0 #000,
      0 4px 0 #000,
      0 0 20px rgba(255, 0, 255, 0.6);
    margin: 0.3em 0;
    line-height: 1.2;
    letter-spacing: 0.05em;
    animation: glowPulse 3s ease-in-out infinite;
  }
  
  @keyframes glowPulse {
    0%, 100% { text-shadow: 
      -3px -3px 0 #000, 3px -3px 0 #000, -3px 3px 0 #000, 3px 3px 0 #000,
      -4px 0 0 #000, 4px 0 0 #000, 0 -4px 0 #000, 0 4px 0 #000,
      0 0 20px rgba(255, 0, 255, 0.6); }
    50% { text-shadow: 
      -3px -3px 0 #000, 3px -3px 0 #000, -3px 3px 0 #000, 3px 3px 0 #000,
      -4px 0 0 #000, 4px 0 0 #000, 0 -4px 0 #000, 0 4px 0 #000,
      0 0 30px rgba(0, 255, 255, 0.8); }
  }
  
  h2 {
    font-size: 1.8em;
    font-weight: 700;
    color: #FF1493;
    margin: 0.5em 0;
    border-left: 8px solid #00FFFF;
    padding-left: 20px;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
  }
  
  h3 {
    font-size: 1.4em;
    font-weight: 700;
    color: #9400D3;
    margin: 0.8em 0 0.4em;
    display: inline-block;
    padding: 8px 20px;
    background: linear-gradient(90deg, #FFD700 0%, #FF69B4 100%);
    border-radius: 25px;
    box-shadow: 3px 3px 0 rgba(0, 0, 0, 0.2);
  }
  
  /* 本文 */
  p, li {
    font-size: 1.1em;
    line-height: 1.8;
    color: #2a2a2a;
  }
  
  /* リスト装飾 */
  ul, ol {
    margin: 1em 0;
  }
  
  li {
    margin: 0.5em 0;
    position: relative;
    padding-left: 1.5em;
  }
  
  ul li::before {
    content: '●';
    position: absolute;
    left: 0;
    color: #FF1493;
    font-size: 1.2em;
  }
  
  /* コードブロック */
  pre {
    background: rgba(255, 255, 255, 0.9);
    border: 3px solid #000;
    border-radius: 15px;
    padding: 25px;
    box-shadow: 5px 5px 0 rgba(255, 0, 255, 0.3);
    font-size: 0.9em;
  }
  
  code {
    font-family: 'Courier New', monospace;
    background: rgba(255, 20, 147, 0.15);
    padding: 2px 8px;
    border-radius: 4px;
  }
  
  /* 強調 */
  strong {
    color: #FF1493;
    font-weight: 900;
    background: linear-gradient(transparent 60%, rgba(255, 20, 147, 0.3) 60%);
  }
  
  /* ページ番号装飾 */
  section::after {
    content: attr(data-marpit-pagination);
    position: absolute;
    bottom: 30px;
    right: 40px;
    font-size: 1.5em;
    font-weight: 900;
    color: #FFFFFF;
    text-shadow: 
      -2px -2px 0 #000,
      2px -2px 0 #000,
      -2px 2px 0 #000,
      2px 2px 0 #000;
    z-index: 10;
  }
  
  /* キラキラ装飾（疑似要素） */
  section h1::before,
  section h1::after {
    content: '✨';
    font-size: 0.4em;
    position: absolute;
    animation: sparkle 2s ease-in-out infinite;
  }
  
  section h1::before {
    left: -40px;
    top: -10px;
  }
  
  section h1::after {
    right: -40px;
    top: -10px;
    animation-delay: 1s;
  }
  
  @keyframes sparkle {
    0%, 100% { opacity: 1; transform: scale(1) rotate(0deg); }
    50% { opacity: 0.5; transform: scale(1.2) rotate(180deg); }
  }
  
  /* 数字強調（データ表示用） */
  .data-number {
    font-size: 4em;
    font-weight: 900;
    color: #FF1493;
    text-shadow: 3px 3px 0 #00FFFF;
    display: inline-block;
    margin: 0.2em;
  }
  
  /* ポップな吹き出し風ボックス */
  .pop-box {
    background: #FFFFFF;
    border: 4px solid #000;
    border-radius: 30px;
    padding: 25px 35px;
    box-shadow: 8px 8px 0 rgba(148, 0, 211, 0.3);
    margin: 1.5em 0;
    position: relative;
  }
  
  .pop-box::before {
    content: '⚡';
    position: absolute;
    top: -15px;
    left: 30px;
    font-size: 2em;
  }
---

<!-- data-nav: "00. TITLE" -->

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地

---

<!-- data-nav: "01. INTRODUCTION" -->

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

# LICENSE

**基本ライセンス**

MIT License

**提供元準拠**

他の方から提供されたSkillは提供元のライセンスに準拠します。

---

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地へようこそ
