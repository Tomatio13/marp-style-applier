---
marp: true
theme: default
paginate: true
style: |
  /* ========================================
     スポーツ / アスレチック / エナジー
     コンセプト: 疾走感と鼓動
  ======================================== */
  
  @import url('https://fonts.googleapis.com/css2?family=Oswald:wght@700&family=Bebas+Neue&family=Roboto+Condensed:ital,wght@0,700;1,700&display=swap');
  
  section {
    background: linear-gradient(135deg, #111111 0%, #1a1a1a 100%);
    color: #FFFFFF;
    font-family: 'Roboto Condensed', 'Arial Narrow', sans-serif;
    padding: 60px 80px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
    overflow: hidden;
  }
  
  /* 背景の動的ストライプ */
  section::before {
    content: '';
    position: absolute;
    top: -50%;
    right: -10%;
    width: 120%;
    height: 200%;
    background: repeating-linear-gradient(
      45deg,
      transparent,
      transparent 40px,
      rgba(204, 255, 0, 0.03) 40px,
      rgba(204, 255, 0, 0.03) 80px
    );
    transform: skewY(-5deg);
    pointer-events: none;
    z-index: 0;
  }
  
  /* コンテンツを前面に */
  section > * {
    position: relative;
    z-index: 1;
  }
  
  /* 見出しスタイル */
  h1 {
    font-family: 'Bebas Neue', 'Impact', sans-serif;
    font-size: 4.5em;
    font-weight: 700;
    font-style: italic;
    color: #CCFF00;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin: 0;
    line-height: 1;
    text-shadow: 
      4px 4px 0 rgba(0, 0, 0, 0.8),
      -2px -2px 8px rgba(204, 255, 0, 0.3);
    transform: skewX(-8deg);
  }
  
  h2 {
    font-family: 'Oswald', sans-serif;
    font-size: 2em;
    font-weight: 700;
    font-style: italic;
    color: #FFFFFF;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    margin: 20px 0 0 0;
    transform: skewX(-5deg);
    border-bottom: 4px solid #FF4500;
    padding-bottom: 10px;
    display: inline-block;
  }
  
  h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 1.8em;
    font-weight: 700;
    font-style: italic;
    color: #CCFF00;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin: 30px 0 15px 0;
    padding-left: 20px;
    border-left: 6px solid #FF4500;
    transform: skewX(-3deg);
  }
  
  /* 本文スタイル */
  p, li {
    font-family: 'Roboto Condensed', sans-serif;
    font-size: 1.1em;
    font-style: italic;
    line-height: 1.8;
    color: #FFFFFF;
    margin: 15px 0;
  }
  
  strong {
    color: #CCFF00;
    font-weight: 700;
    text-shadow: 0 0 10px rgba(204, 255, 0, 0.5);
  }
  
  /* リストスタイル */
  ul, ol {
    padding-left: 30px;
  }
  
  li {
    margin: 12px 0;
    position: relative;
  }
  
  li::marker {
    color: #FF4500;
    font-weight: 700;
  }
  
  /* コードブロック */
  code {
    background: rgba(0, 0, 0, 0.5);
    color: #CCFF00;
    padding: 2px 8px;
    border-radius: 3px;
    font-family: 'Courier New', monospace;
    border: 1px solid rgba(204, 255, 0, 0.3);
  }
  
  pre {
    background: rgba(0, 0, 0, 0.7);
    border-left: 5px solid #FF4500;
    padding: 25px;
    border-radius: 5px;
    overflow-x: auto;
    transform: skewX(-2deg);
  }
  
  pre code {
    background: transparent;
    border: none;
    font-size: 0.95em;
  }
  
  /* ページネーション（背番号風） */
  section::after {
    content: attr(data-marpit-pagination);
    position: absolute;
    bottom: 30px;
    right: 30px;
    font-family: 'Bebas Neue', 'Impact', sans-serif;
    font-size: 3em;
    font-weight: 700;
    font-style: italic;
    color: #CCFF00;
    background: linear-gradient(135deg, #FF4500 0%, #CC3300 100%);
    padding: 10px 25px;
    clip-path: polygon(10% 0%, 100% 0%, 90% 100%, 0% 100%);
    box-shadow: 
      0 4px 10px rgba(0, 0, 0, 0.5),
      inset 0 2px 0 rgba(255, 255, 255, 0.2);
    z-index: 10;
  }
  
  /* ナビゲーション表示 */
  section[data-nav]::before {
    content: attr(data-nav);
    position: absolute;
    top: 25px;
    left: 50px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 0.9em;
    font-style: italic;
    color: #666666;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    z-index: 10;
  }
  
  /* タイトルスライド専用 */
  section:has(h1:first-child):has(h2:nth-child(2)) {
    text-align: center;
    justify-content: center;
    background: 
      linear-gradient(135deg, rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.6)),
      url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><rect fill="%23111111" width="100" height="100"/><path d="M0,50 L100,50 M50,0 L50,100" stroke="%23CCFF00" stroke-width="0.5" opacity="0.1"/></svg>');
    background-size: cover;
  }
  
  /* ハイライトストライプ（マーカー風） */
  section:has([data-nav*="FEATURES"]) li::before,
  section:has([data-nav*="ROADMAP"]) li::before {
    content: '';
    position: absolute;
    left: -15px;
    top: 50%;
    transform: translateY(-50%) skewX(-15deg);
    width: 5px;
    height: 100%;
    background: linear-gradient(135deg, #FF4500 0%, #CCFF00 100%);
    z-index: -1;
  }
  
  /* VS対決レイアウト（FEATURES用） */
  section:has([data-nav*="FEATURES"]) {
    background: 
      linear-gradient(to right, 
        #0a0a0a 0%, 
        #0a0a0a 49%, 
        #FF4500 49%, 
        #FF4500 51%, 
        #1a1a1a 51%, 
        #1a1a1a 100%
      );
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
