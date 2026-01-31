---
marp: true
theme: default
paginate: true
style: |
  /* ========================================
     彫刻ポップアート・ヴェイパーウェイヴスタイル
     ======================================== */
  
  section {
    font-family: 'Helvetica Neue', Arial, sans-serif;
    color: #ffffff;
    padding: 80px 100px;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  
  /* タイトルスライド：センター・ヒーロー */
  section:nth-of-type(1) {
    background: linear-gradient(135deg, #F1C40F 0%, #FF69B4 100%);
    text-align: center;
    padding: 100px 80px;
  }
  
  section:nth-of-type(1) h1 {
    font-size: 120px;
    font-weight: 900;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 8px;
    margin: 0;
    text-shadow: 8px 8px 0px rgba(0,0,0,0.3);
    line-height: 1.1;
  }
  
  section:nth-of-type(1) h2 {
    font-size: 42px;
    font-weight: 300;
    color: #ffffff;
    margin-top: 40px;
    letter-spacing: 4px;
    text-shadow: 4px 4px 0px rgba(0,0,0,0.2);
  }
  
  section:nth-of-type(1)::before {
    content: '🗿';
    font-size: 200px;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    opacity: 0.15;
    z-index: 0;
  }
  
  section:nth-of-type(1) h1,
  section:nth-of-type(1) h2 {
    position: relative;
    z-index: 1;
  }
  
  /* INTRODUCTIONスライド：スプリットスクリーン */
  section:nth-of-type(2) {
    background: #9B59B6;
  }
  
  section:nth-of-type(2) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #F1C40F;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 50px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(2) p,
  section:nth-of-type(2) strong {
    font-size: 32px;
    line-height: 1.6;
    color: #ffffff;
    background: rgba(255,255,255,0.1);
    padding: 30px;
    border-radius: 20px;
    backdrop-filter: blur(10px);
  }
  
  /* PURPOSEスライド：アクセサリー・フォーカス */
  section:nth-of-type(3) {
    background: #FF69B4;
  }
  
  section:nth-of-type(3) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 40px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(3) p {
    font-size: 28px;
    line-height: 1.7;
    color: #ffffff;
    background: rgba(0,0,0,0.2);
    padding: 25px;
    border-radius: 15px;
    margin-bottom: 20px;
  }
  
  /* STRUCTUREスライド：モダン・インテグレーション */
  section:nth-of-type(4) {
    background: linear-gradient(135deg, #FF5F1F 0%, #F1C40F 100%);
  }
  
  section:nth-of-type(4) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 40px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(4) pre {
    background: rgba(0,0,0,0.5);
    padding: 40px;
    border-radius: 20px;
    font-size: 24px;
    color: #39FF14;
    border: 4px solid #ffffff;
    box-shadow: 12px 12px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(4) code {
    color: #39FF14;
    font-family: 'Courier New', monospace;
  }
  
  /* SKILLSスライド(5)：ポップ・ギャラリー */
  section:nth-of-type(5) {
    background: #00CED1;
  }
  
  section:nth-of-type(5) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #FF69B4;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 50px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(5) h3 {
    font-size: 42px;
    font-weight: 800;
    color: #F1C40F;
    margin: 35px 0 15px 0;
    text-transform: uppercase;
    letter-spacing: 3px;
    background: rgba(0,0,0,0.3);
    padding: 15px 25px;
    display: inline-block;
    border-radius: 10px;
  }
  
  section:nth-of-type(5) p {
    font-size: 26px;
    color: #ffffff;
    margin-bottom: 20px;
    line-height: 1.5;
  }
  
  /* SKILLSスライド(6)：デュアル・スタチュー */
  section:nth-of-type(6) {
    background: linear-gradient(90deg, #00CED1 0%, #00CED1 50%, #FF1493 50%, #FF1493 100%);
  }
  
  section:nth-of-type(6) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 50px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.5);
    text-align: center;
  }
  
  section:nth-of-type(6) h3 {
    font-size: 42px;
    font-weight: 800;
    color: #FFFF00;
    margin: 35px 0 15px 0;
    text-transform: uppercase;
    letter-spacing: 3px;
    background: rgba(0,0,0,0.4);
    padding: 15px 25px;
    display: inline-block;
    border-radius: 10px;
  }
  
  section:nth-of-type(6) p {
    font-size: 26px;
    color: #ffffff;
    margin-bottom: 20px;
    line-height: 1.5;
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
  }
  
  /* USAGEスライド：VR・ディメンション */
  section:nth-of-type(7) {
    background: 
      linear-gradient(90deg, transparent 0%, transparent 48%, #39FF14 48%, #39FF14 52%, transparent 52%, transparent 100%),
      linear-gradient(0deg, transparent 0%, transparent 48%, #39FF14 48%, #39FF14 52%, transparent 52%, transparent 100%),
      #1a0033;
    background-size: 100px 100px, 100px 100px, 100%;
  }
  
  section:nth-of-type(7) h1 {
    font-size: 100px;
    font-weight: 900;
    color: #39FF14;
    text-transform: uppercase;
    letter-spacing: 8px;
    margin-bottom: 60px;
    text-shadow: 0 0 20px #39FF14, 6px 6px 0px rgba(0,0,0,0.5);
    animation: glitch 2s infinite;
  }
  
  section:nth-of-type(7) p {
    font-size: 38px;
    color: #39FF14;
    margin: 30px 0;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 3px;
    text-shadow: 0 0 10px #39FF14;
  }
  
  section:nth-of-type(7) strong {
    color: #FF00FF;
    text-shadow: 0 0 10px #FF00FF;
  }
  
  @keyframes glitch {
    0%, 90%, 100% { transform: translate(0); }
    92% { transform: translate(-3px, 2px); }
    94% { transform: translate(2px, -2px); }
    96% { transform: translate(-2px, 2px); }
  }
  
  /* FEATURESスライド：ポップ・チャート */
  section:nth-of-type(8) {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  }
  
  section:nth-of-type(8) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #F1C40F;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 50px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(8) ul {
    list-style: none;
    padding: 0;
  }
  
  section:nth-of-type(8) li {
    font-size: 32px;
    color: #ffffff;
    margin: 30px 0;
    padding-left: 60px;
    position: relative;
    line-height: 1.6;
  }
  
  section:nth-of-type(8) li::before {
    content: '●';
    position: absolute;
    left: 0;
    font-size: 50px;
    color: #FF69B4;
  }
  
  section:nth-of-type(8) strong {
    color: #F1C40F;
    font-weight: 800;
  }
  
  section:nth-of-type(8) p {
    font-size: 28px;
    color: #ffffff;
    line-height: 1.7;
    margin-top: 40px;
    background: rgba(0,0,0,0.3);
    padding: 25px;
    border-radius: 15px;
  }
  
  /* INSTALLATIONスライド */
  section:nth-of-type(9) {
    background: #FF1493;
  }
  
  section:nth-of-type(9) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 40px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(9) pre {
    background: rgba(0,0,0,0.5);
    padding: 40px;
    border-radius: 20px;
    font-size: 24px;
    color: #00FF00;
    border: 4px solid #ffffff;
    box-shadow: 12px 12px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(9) p {
    font-size: 28px;
    color: #ffffff;
    line-height: 1.7;
    margin-top: 30px;
  }
  
  /* ROADMAPスライド */
  section:nth-of-type(10) {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  }
  
  section:nth-of-type(10) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 50px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(10) p {
    font-size: 28px;
    color: #ffffff;
    line-height: 1.7;
    margin-bottom: 30px;
  }
  
  section:nth-of-type(10) ul {
    list-style: none;
    padding: 0;
  }
  
  section:nth-of-type(10) li {
    font-size: 32px;
    color: #ffffff;
    margin: 25px 0;
    padding-left: 50px;
    position: relative;
  }
  
  section:nth-of-type(10) li::before {
    content: '▶';
    position: absolute;
    left: 0;
    font-size: 40px;
    color: #FFFF00;
  }
  
  section:nth-of-type(10) strong {
    color: #FFFF00;
    font-weight: 800;
  }
  
  /* LICENSEスライド */
  section:nth-of-type(11) {
    background: #9B59B6;
  }
  
  section:nth-of-type(11) h1 {
    font-size: 80px;
    font-weight: 900;
    color: #F1C40F;
    text-transform: uppercase;
    letter-spacing: 6px;
    margin-bottom: 50px;
    text-shadow: 6px 6px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(11) p,
  section:nth-of-type(11) strong {
    font-size: 32px;
    color: #ffffff;
    line-height: 1.8;
    margin: 25px 0;
  }
  
  section:nth-of-type(11) strong {
    color: #FF69B4;
    font-weight: 800;
  }
  
  /* 最終スライド：セルフィー・フィナーレ */
  section:nth-of-type(12) {
    background: #FF5F1F;
    text-align: center;
  }
  
  section:nth-of-type(12) h1 {
    font-size: 100px;
    font-weight: 900;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: 8px;
    margin-bottom: 40px;
    text-shadow: 8px 8px 0px rgba(0,0,0,0.3);
  }
  
  section:nth-of-type(12) h2 {
    font-size: 48px;
    font-weight: 300;
    color: #ffffff;
    letter-spacing: 4px;
    text-shadow: 4px 4px 0px rgba(0,0,0,0.2);
  }
  
  section:nth-of-type(12)::after {
    content: '📱🗿';
    font-size: 150px;
    position: absolute;
    bottom: 80px;
    left: 50%;
    transform: translateX(-50%);
    opacity: 0.3;
  }
  
  /* 共通要素 */
  h1, h2, h3 {
    font-weight: 900;
  }
  
  strong {
    font-weight: 800;
  }
  
  code {
    background: rgba(255,255,255,0.2);
    padding: 5px 10px;
    border-radius: 5px;
    font-weight: 700;
  }
  
  /* ページネーション */
  section::after {
    font-size: 24px;
    font-weight: 700;
    color: rgba(255,255,255,0.8);
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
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
