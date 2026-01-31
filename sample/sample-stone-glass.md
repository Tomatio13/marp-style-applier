---
marp: true
theme: default
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=League+Spartan:wght@600;700;800&family=Manrope:wght@300;400;500&display=swap');

  :root {
    --stone-black: #1a1a1a;
    --stone-gray: #e0e0e0;
    --matte-white: #f5f5f5;
    --matte-black: #0a0a0a;
    --copper: #b87333;
    --brass: #c2a23a;
    --glass-edge: rgba(255, 255, 255, 0.18);
    --glass-fill: rgba(255, 255, 255, 0.08);
  }

  section {
    background-color: var(--stone-black);
    color: var(--matte-white);
    font-family: 'Manrope', 'Hiragino Sans', 'Yu Gothic', 'Meiryo', sans-serif;
    padding: 80px 90px;
    letter-spacing: 0.03em;
    line-height: 1.9;
    position: relative;
    overflow: hidden;
    background-image:
      radial-gradient(900px 700px at 0% 0%, rgba(255, 255, 255, 0.14), transparent 60%),
      radial-gradient(700px 600px at 100% 100%, rgba(0, 0, 0, 0.5), transparent 65%),
      linear-gradient(135deg, rgba(255, 255, 255, 0.05) 0%, rgba(0, 0, 0, 0.25) 100%),
      repeating-linear-gradient(90deg, rgba(255, 255, 255, 0.015) 0 2px, rgba(0, 0, 0, 0.02) 2px 5px);
  }

  /* ナビゲーション */
  section::before {
    content: attr(data-nav);
    position: absolute;
    top: 36px;
    left: 90px;
    font-family: 'League Spartan', sans-serif;
    font-weight: 700;
    font-size: 11px;
    letter-spacing: 0.24em;
    color: rgba(255, 255, 255, 0.7);
    text-transform: uppercase;
  }

  /* 左上からの自然光 */
  section::after {
    content: '';
    position: absolute;
    inset: -20% -10% auto -10%;
    height: 65%;
    background: radial-gradient(circle at 0% 0%, rgba(255, 255, 255, 0.3), transparent 65%);
    opacity: 0.6;
    pointer-events: none;
  }

  h1, h2, h3 {
    font-family: 'League Spartan', 'Futura', 'Montserrat', sans-serif;
    font-weight: 800;
    letter-spacing: -0.02em;
    text-transform: uppercase;
    color: var(--matte-white);
    text-shadow: 1px 1px 0 rgba(0, 0, 0, 0.6), -1px -1px 0 rgba(255, 255, 255, 0.12);
  }

  h1 {
    font-size: 52px;
    margin-bottom: 30px;
  }

  h2 {
    font-size: 30px;
    margin-bottom: 24px;
  }

  h3 {
    font-size: 22px;
    margin-bottom: 20px;
  }

  p, li {
    font-size: 16px;
    color: rgba(255, 255, 255, 0.85);
    margin-bottom: 16px;
  }

  strong {
    color: var(--copper);
    font-weight: 700;
  }

  code {
    font-family: 'Manrope', monospace;
    font-size: 12px;
    background-color: rgba(0, 0, 0, 0.4);
    padding: 2px 6px;
    border: 1px solid rgba(255, 255, 255, 0.2);
  }

  pre {
    background-color: rgba(0, 0, 0, 0.5);
    border: 1px solid rgba(255, 255, 255, 0.25);
    padding: 20px;
    font-size: 11px;
    line-height: 1.6;
  }

  hr {
    border: none;
    border-top: 1px solid rgba(255, 255, 255, 0.25);
    margin: 32px 0;
  }

  .glass-card {
    background: var(--glass-fill);
    border: 1px solid var(--glass-edge);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.45);
    backdrop-filter: blur(14px) saturate(120%);
    -webkit-backdrop-filter: blur(14px) saturate(120%);
    padding: 40px 50px;
    border-radius: 12px;
  }

  /* グラス・カード用の背景 */
  section.glass-photo {
    background-image:
      radial-gradient(800px 600px at 30% 20%, rgba(255, 255, 255, 0.18), transparent 70%),
      radial-gradient(500px 400px at 80% 70%, rgba(120, 140, 150, 0.35), transparent 65%),
      linear-gradient(135deg, rgba(255, 255, 255, 0.04) 0%, rgba(0, 0, 0, 0.3) 100%),
      repeating-linear-gradient(120deg, rgba(255, 255, 255, 0.015) 0 3px, rgba(0, 0, 0, 0.03) 3px 6px);
  }

  /* モノリス・タイトル */
  section.monolith {
    display: flex;
    align-items: center;
    justify-content: center;
  }

  section.monolith::before {
    opacity: 0;
  }

  .monolith-block {
    width: 82%;
    min-height: 55%;
    background: linear-gradient(160deg, rgba(255, 255, 255, 0.08), rgba(0, 0, 0, 0.65));
    border: 1px solid rgba(255, 255, 255, 0.12);
    box-shadow: 0 30px 60px rgba(0, 0, 0, 0.6);
    padding: 60px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
  }

  .monolith-block::after {
    content: '';
    position: absolute;
    left: 12px;
    right: 12px;
    bottom: -12px;
    height: 12px;
    background: linear-gradient(180deg, rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.9));
    opacity: 0.8;
  }

  /* アーキテクチャ・グリッド */
  section.grid-architecture {
    background-image:
      linear-gradient(90deg, rgba(255, 255, 255, 0.08) 1px, transparent 1px),
      linear-gradient(180deg, rgba(255, 255, 255, 0.08) 1px, transparent 1px),
      radial-gradient(900px 700px at 0% 0%, rgba(255, 255, 255, 0.14), transparent 60%),
      radial-gradient(700px 600px at 100% 100%, rgba(0, 0, 0, 0.5), transparent 65%),
      linear-gradient(135deg, rgba(255, 255, 255, 0.05) 0%, rgba(0, 0, 0, 0.25) 100%);
    background-size: 120px 120px, 120px 120px, auto, auto, auto;
  }

  /* マテリアル・グラフ */
  section.material-graph ul {
    list-style: none;
    padding: 0;
    margin-top: 30px;
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 22px;
  }

  section.material-graph li {
    background: linear-gradient(165deg, rgba(255, 255, 255, 0.12), rgba(0, 0, 0, 0.6));
    border: 1px solid rgba(255, 255, 255, 0.15);
    padding: 22px 26px 28px;
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08), 0 18px 30px rgba(0, 0, 0, 0.4);
    position: relative;
    min-height: 130px;
  }

  section.material-graph li::after {
    content: '';
    position: absolute;
    left: 8px;
    right: 8px;
    bottom: -10px;
    height: 10px;
    background: linear-gradient(180deg, rgba(0, 0, 0, 0.65), rgba(0, 0, 0, 0.9));
  }

  section.material-graph li strong {
    display: block;
    font-family: 'League Spartan', sans-serif;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    margin-bottom: 8px;
    color: var(--brass);
  }

  /* ライティング・フォーカス */
  section.spotlight {
    background-image:
      radial-gradient(420px 320px at 50% 45%, rgba(255, 255, 255, 0.35), transparent 70%),
      linear-gradient(135deg, rgba(255, 255, 255, 0.05) 0%, rgba(0, 0, 0, 0.25) 100%);
  }

  section.spotlight::after {
    opacity: 0.3;
  }

  .tight-title {
    letter-spacing: -0.04em;
  }
---

<!-- data-nav: "00. TITLE" -->
<!-- class: monolith -->

<div class="monolith-block">

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地

</div>

---

<!-- data-nav: "01. INTRODUCTION" -->
<!-- class: glass-photo -->

<div class="glass-card">

# INTRODUCTION

個人的に利用している **Agent Skills** を集めているリポジトリです。

再利用可能なスキル群を一元管理し、各スキルは `SKILL.md` を起点に手順・ルール・補助資料を参照します。依頼内容に応じて適切なスキルを選択し、最小限の参照で作業可能です。

</div>

---

<!-- data-nav: "02. PURPOSE" -->
<!-- class: grid-architecture -->

# PURPOSE

リポジトリの目的は、再利用可能なスキル群を一元管理することです。依頼内容に応じて適切な `SKILL.md` を読み、最小限の参照で作業を進めます。スキルごとの責務を明確化し、保守性を高めます。

独自作成のスキルだけでなく、Codexなどが提供しているSkillも含む包括的なスキル集約を実現します。

04

主要な目的

---

<!-- data-nav: "03. STRUCTURE" -->
<!-- class: glass-photo -->

<div class="glass-card">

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

</div>

---

<!-- data-nav: "04. SKILLS" -->
<!-- class: material-graph -->

# SKILLS

<ul>
  <li><strong>CODE SIMPLIFIER</strong>機能を変えずにコードを簡素化・整備します。</li>
  <li><strong>DOCUMENT REVIEW</strong>README/ドキュメントの品質レビューを行います。</li>
  <li><strong>MARKDOWN READER</strong>Markdownを段階的に読む（見出しツリー表示・セクション抽出）。</li>
  <li><strong>GIT OPERATIONS</strong>コミット/プッシュ/PR作成、ブランチ整理、リリースノート生成。</li>
</ul>

---

<!-- data-nav: "05. SKILLS" -->
<!-- class: material-graph -->

# SKILLS

<ul>
  <li><strong>DAILY REPORT</strong>Claude CodeやCodexの会話履歴を分析し日報を作成します。</li>
  <li><strong>PDF CONVERTER</strong>Markdownを1枚の縦長PDFに変換し余白をトリムします。</li>
  <li><strong>PLAN</strong>実行計画の作成・保存・更新・削除を管理します。</li>
  <li><strong>AGENT MEMORY</strong>記憶の保存・想起・整理の依頼に対応します。</li>
</ul>

---

<!-- data-nav: "06. USAGE" -->
<!-- class: spotlight -->

<div class="glass-card">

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

</div>

---

<!-- data-nav: "07. FEATURES" -->
<!-- class: grid-architecture -->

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
<!-- class: glass-photo -->

<div class="glass-card">

# INSTALLATION

このリポジトリを配置し、各スキルの `SKILL.md` を参照できる状態にします。

```bash
# 各スキルは独立しているため、
# 必要なスキルだけを選択して使用可能
```

各スキルは独立しているため、必要なスキルだけを選択して使用可能です。

</div>

---

<!-- data-nav: "09. ROADMAP" -->
<!-- class: material-graph -->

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
<!-- class: spotlight -->

# LICENSE

**基本ライセンス**

MIT License

**提供元準拠**

他の方から提供されたSkillは提供元のライセンスに準拠します。

---

<!-- class: monolith -->

<div class="monolith-block">

# TEMPLE OF SKILLS

</div>

## AGENT SKILLS の聖地へようこそ
