---
marp: true
theme: default
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
  
  section {
    background-color: #E9E9E9;
    color: #000000;
    font-family: 'Inter', 'Hiragino Sans', 'Yu Gothic', 'Meiryo', sans-serif;
    padding: 80px 100px;
    letter-spacing: 0.05em;
    line-height: 1.8;
  }
  
  /* ナビゲーション */
  section::before {
    content: attr(data-nav);
    position: absolute;
    top: 40px;
    left: 100px;
    font-family: 'Inter', sans-serif;
    font-weight: 700;
    font-size: 11px;
    letter-spacing: 0.15em;
    color: #000000;
    text-transform: uppercase;
  }
  
  h1 {
    font-family: 'Inter', sans-serif;
    font-weight: 900;
    font-size: 48px;
    letter-spacing: -0.02em;
    color: #000000;
    margin-bottom: 40px;
  }
  
  h2 {
    font-family: 'Inter', sans-serif;
    font-weight: 700;
    font-size: 24px;
    letter-spacing: 0.05em;
    color: #000000;
    margin-bottom: 30px;
  }
  
  h3 {
    font-family: 'Inter', sans-serif;
    font-weight: 700;
    font-size: 18px;
    letter-spacing: 0.05em;
    color: #000000;
    margin-bottom: 20px;
  }
  
  p, li {
    font-family: 'Hiragino Sans', 'Yu Gothic', 'Meiryo', sans-serif;
    font-size: 14px;
    line-height: 2.0;
    color: #333333;
    margin-bottom: 15px;
  }
  
  strong {
    font-weight: 700;
    color: #000000;
  }
  
  code {
    font-family: 'Inter', monospace;
    font-size: 12px;
    background-color: #FFFFFF;
    padding: 2px 6px;
    border: 1px solid #000000;
  }
  
  pre {
    background-color: #FFFFFF;
    border: 2px solid #000000;
    padding: 20px;
    font-size: 11px;
    line-height: 1.6;
  }
  
  hr {
    border: none;
    border-top: 2px solid #000000;
    margin: 40px 0;
  }
  
  /* グリッドレイアウト */
  .grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 40px;
    margin-top: 60px;
  }
  
  /* カードスタイル */
  .card {
    background-color: #FFFFFF;
    border: 1px solid #000000;
    padding: 30px;
    min-height: 200px;
  }
  
  /* 大きな数字 */
  .big-number {
    font-family: 'Inter', sans-serif;
    font-weight: 900;
    font-size: 120px;
    line-height: 1;
    color: #000000;
    letter-spacing: -0.05em;
  }
  
  /* 分割レイアウト */
  .split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
  }
  
  /* リストスタイル */
  ul, ol {
    margin-left: 0;
    padding-left: 0;
    list-style: none;
  }
  
  li {
    margin-bottom: 25px;
    padding-left: 0;
  }
  
  li::before {
    content: "—";
    margin-right: 15px;
    color: #000000;
    font-weight: 700;
  }
---

<!-- _class: invert -->
<!-- data-nav: "00. TITLE" -->
<style scoped>
section {
  background-color: #000000;
  color: #FFFFFF;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

h1 {
  font-size: 72px;
  font-weight: 900;
  letter-spacing: -0.03em;
  margin-bottom: 20px;
  color: #FFFFFF;
}

h2 {
  font-size: 18px;
  font-weight: 400;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #FFFFFF;
  opacity: 0.8;
}
</style>

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地

---

<!-- data-nav: "01. INTRODUCTION" -->
<style scoped>
section {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

h1 {
  font-size: 36px;
  margin-bottom: 60px;
}

p {
  font-size: 16px;
  line-height: 2.2;
  max-width: 700px;
}
</style>

# INTRODUCTION

個人的に利用している **Agent Skills** を集めているリポジトリです。

再利用可能なスキル群を一元管理し、各スキルは `SKILL.md` を起点に手順・ルール・補助資料を参照します。依頼内容に応じて適切なスキルを選択し、最小限の参照で作業可能です。

---

<!-- data-nav: "02. PURPOSE" -->
<style scoped>
.split {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 80px;
  align-items: start;
}

.split-left p {
  font-size: 15px;
  line-height: 2.4;
  margin-bottom: 30px;
}

.split-right {
  border-left: 2px solid #000000;
  padding-left: 40px;
}

.big-number {
  font-size: 96px;
  margin-bottom: 20px;
}

.number-label {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #000000;
}
</style>

<div class="split">

<div class="split-left">

# PURPOSE

リポジトリの目的は、再利用可能なスキル群を一元管理することです。依頼内容に応じて適切な `SKILL.md` を読み、最小限の参照で作業を進めます。スキルごとの責務を明確化し、保守性を高めます。

独自作成のスキルだけでなく、Codexなどが提供しているSkillも含む包括的なスキル集約を実現します。

</div>

<div class="split-right">

<div class="big-number">04</div>
<div class="number-label">主要な目的</div>

</div>

</div>

---

<!-- data-nav: "03. STRUCTURE" -->
<style scoped>
pre {
  background-color: #FFFFFF;
  border: 2px solid #000000;
  padding: 40px;
  font-size: 12px;
  line-height: 1.8;
  margin-top: 40px;
  font-family: 'Inter', monospace;
}
</style>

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
<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
  margin-top: 50px;
}

.card {
  background-color: #FFFFFF;
  border: 1px solid #000000;
  padding: 35px;
  min-height: 180px;
}

.card h3 {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 16px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 15px;
  color: #000000;
}

.card p {
  font-size: 13px;
  line-height: 1.9;
  color: #333333;
}
</style>

# SKILLS

<div class="grid">

<div class="card">

### CODE SIMPLIFIER

機能を変えずにコードを簡素化・整備します。

</div>

<div class="card">

### DOCUMENT REVIEW

README/ドキュメントの品質レビューを行います。

</div>

<div class="card">

### MARKDOWN READER

Markdownを段階的に読む（見出しツリー表示・セクション抽出）。

</div>

<div class="card">

### GIT OPERATIONS

コミット/プッシュ/PR作成、ブランチ整理、リリースノート生成。

</div>

</div>

---

<!-- data-nav: "05. SKILLS" -->
<style scoped>
.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
  margin-top: 50px;
}

.card {
  background-color: #FFFFFF;
  border: 1px solid #000000;
  padding: 35px;
  min-height: 180px;
}

.card h3 {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 16px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 15px;
  color: #000000;
}

.card p {
  font-size: 13px;
  line-height: 1.9;
  color: #333333;
}
</style>

# SKILLS

<div class="grid">

<div class="card">

### DAILY REPORT

Claude CodeやCodexの会話履歴を分析し日報を作成します。

</div>

<div class="card">

### PDF CONVERTER

Markdownを1枚の縦長PDFに変換し余白をトリムします。

</div>

<div class="card">

### PLAN

実行計画の作成・保存・更新・削除を管理します。

</div>

<div class="card">

### AGENT MEMORY

記憶の保存・想起・整理の依頼に対応します。

</div>

</div>

---

<!-- data-nav: "06. USAGE" -->
<style scoped>
.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
}

.step-number {
  font-family: 'Inter', sans-serif;
  font-weight: 900;
  font-size: 64px;
  line-height: 1;
  color: #000000;
  margin-bottom: 15px;
}

.step-title {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #000000;
  margin-bottom: 20px;
}

.step-description {
  font-size: 14px;
  line-height: 2.0;
  color: #333333;
}
</style>

# USAGE

<div class="split">

<div>

<div class="step-number">01</div>
<div class="step-title">スキルを選ぶ</div>
<div class="step-description">依頼内容に合うスキルを選択します。</div>

</div>

<div>

<div class="step-number">02</div>
<div class="step-title">SKILL.mdを読む</div>
<div class="step-description">対象スキルの `SKILL.md` を読み、必要最小限の情報だけ参照します。</div>

</div>

</div>

<div style="margin-top: 60px;">

<div class="step-number">03</div>
<div class="step-title">実行する</div>
<div class="step-description">指示に従って作業を実行します。</div>

</div>

---

<!-- data-nav: "07. FEATURES" -->
<style scoped>
.split {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 80px;
  align-items: start;
}

.feature-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.feature-list li {
  margin-bottom: 35px;
  padding-left: 0;
  border-bottom: 1px solid #000000;
  padding-bottom: 25px;
}

.feature-list li::before {
  content: none;
}

.feature-title {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #000000;
  margin-bottom: 10px;
}

.feature-description {
  font-size: 13px;
  line-height: 2.0;
  color: #333333;
}
</style>

# FEATURES

<div class="split">

<div>

<ul class="feature-list">

<li>
<div class="feature-title">MODULAR DESIGN</div>
<div class="feature-description">各スキルが独立しており、必要なものだけを使用可能です。</div>
</li>

<li>
<div class="feature-title">REUSABILITY</div>
<div class="feature-description">一度作成したスキルを様々なプロジェクトで活用できます。</div>
</li>

<li>
<div class="feature-title">CLEAR DOCUMENTATION</div>
<div class="feature-description">`SKILL.md` に目的・適用条件・手順・制約を明記しています。</div>
</li>

<li>
<div class="feature-title">PRACTICALITY</div>
<div class="feature-description">実際の作業で使えるスキルを厳選しています。</div>
</li>

</ul>

</div>

<div style="border-left: 2px solid #000000; padding-left: 40px; padding-top: 20px;">

<p style="font-size: 13px; line-height: 2.2; color: #333333;">
このリポジトリの強みは、モジュラー設計と明確なドキュメントにあります。各スキルは独立しており、必要なものだけを選択して使用できます。
</p>

</div>

</div>

---

<!-- data-nav: "08. INSTALLATION" -->
<style scoped>
pre {
  background-color: #FFFFFF;
  border: 2px solid #000000;
  padding: 40px;
  font-size: 12px;
  line-height: 1.8;
  margin-top: 40px;
  font-family: 'Inter', monospace;
}

p {
  font-size: 15px;
  line-height: 2.2;
  margin-top: 30px;
  max-width: 600px;
}
</style>

# INSTALLATION

このリポジトリを配置し、各スキルの `SKILL.md` を参照できる状態にします。

```bash
# 各スキルは独立しているため、
# 必要なスキルだけを選択して使用可能
```

各スキルは独立しているため、必要なスキルだけを選択して使用可能です。

---

<!-- data-nav: "09. ROADMAP" -->
<style scoped>
.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
}

.split-left p {
  font-size: 15px;
  line-height: 2.4;
  margin-bottom: 30px;
}

.split-right ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.split-right li {
  margin-bottom: 20px;
  padding-left: 0;
  border-bottom: 1px solid #000000;
  padding-bottom: 15px;
}

.split-right li::before {
  content: none;
}

.split-right li strong {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 5px;
}
</style>

# ROADMAP

<div class="split">

<div class="split-left">

新しいスキルは専用ディレクトリを作成し、`SKILL.md` に目的・適用条件・手順・制約を明記します。補助資料やスクリプトは必要最小限に限定します。

継続的にスキルを追加・改善していきます。

</div>

<div class="split-right">

<ul>

<li>
<strong>新規スキル追加</strong>
専用ディレクトリを作成

</li>

<li>
<strong>ドキュメント整備</strong>
`SKILL.md` に詳細を明記

</li>

<li>
<strong>継続的改善</strong>
スキルの追加・更新を継続

</li>

</ul>

</div>

</div>

---

<!-- data-nav: "10. LICENSE" -->
<style scoped>
section {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
  margin-top: 40px;
}

.license-item {
  border-left: 2px solid #000000;
  padding-left: 30px;
}

.license-item strong {
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 10px;
}

.license-item p {
  font-size: 14px;
  line-height: 2.0;
  color: #333333;
}
</style>

# LICENSE

<div class="split">

<div class="license-item">

<strong>基本ライセンス</strong>
<p>MIT License</p>

</div>

<div class="license-item">

<strong>提供元準拠</strong>
<p>他の方から提供されたSkillは提供元のライセンスに準拠します。</p>

</div>

</div>

---

<!-- _class: invert -->
<!-- data-nav: "11. THANK YOU" -->
<style scoped>
section {
  background-color: #000000;
  color: #FFFFFF;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

h1 {
  font-size: 64px;
  font-weight: 900;
  letter-spacing: -0.03em;
  margin-bottom: 30px;
  color: #FFFFFF;
}

h2 {
  font-size: 16px;
  font-weight: 400;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #FFFFFF;
  opacity: 0.8;
  margin-top: 40px;
}
</style>

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地へようこそ
