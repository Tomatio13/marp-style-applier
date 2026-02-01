---
marp: true
theme: default
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;700;900&family=Space+Mono:wght@400;700&family=Inter:wght@400;700;900&display=swap');

  section {
    background-color: #B4F846;
    color: #000000;
    font-family: 'Inter', 'Noto Sans JP', sans-serif;
    padding: 60px 48px;
    position: relative;
  }

  /* ナビゲーション */
  section::before {
    content: attr(data-nav);
    position: absolute;
    top: 24px;
    left: 24px;
    font-family: 'Space Mono', monospace;
    font-weight: 700;
    font-size: 14px;
    letter-spacing: 0.15em;
    color: #000000;
    text-transform: uppercase;
  }

  h1 {
    font-family: 'Space Grotesk', sans-serif;
    font-weight: 900;
    font-size: 72px;
    letter-spacing: -0.04em;
    color: #000000;
    margin-bottom: 24px;
    line-height: 0.95;
  }

  h2 {
    font-family: 'Space Grotesk', sans-serif;
    font-weight: 700;
    font-size: 36px;
    letter-spacing: -0.02em;
    color: #000000;
    margin-bottom: 20px;
  }

  h3 {
    font-family: 'Space Grotesk', sans-serif;
    font-weight: 700;
    font-size: 20px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #000000;
    margin-bottom: 12px;
  }

  p, li {
    font-family: 'Inter', 'Noto Sans JP', sans-serif;
    font-weight: 400;
    font-size: 15px;
    line-height: 1.7;
    color: #000000;
    margin-bottom: 14px;
  }

  strong {
    font-weight: 900;
    color: #000000;
  }

  code {
    font-family: 'Space Mono', monospace;
    font-size: 13px;
    background-color: #000000;
    color: #B4F846;
    padding: 6px 12px;
    border: 4px solid #000000;
  }

  pre {
    background-color: #000000;
    color: #B4F846;
    border: 4px solid #000000;
    padding: 32px;
    font-size: 12px;
    line-height: 1.6;
    font-family: 'Space Mono', monospace;
    box-shadow: 12px 12px 0px #000000;
  }

  hr {
    border: none;
    border-top: 4px solid #000000;
    margin: 40px 0;
  }

  /* グリッドレイアウト */
  .grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
    margin-top: 40px;
  }

  /* カードスタイル */
  .card {
    background-color: #FFFFFF;
    border: 4px solid #000000;
    padding: 40px;
    min-height: 180px;
    box-shadow: 10px 10px 0px #000000;
  }

  /* 大きな数字 */
  .big-number {
    font-family: 'Space Grotesk', sans-serif;
    font-weight: 900;
    font-size: 160px;
    line-height: 0.85;
    color: #FF006E;
    letter-spacing: -0.05em;
  }

  /* 分割レイアウト */
  .split {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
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
    margin-bottom: 14px;
    padding-left: 0;
  }

  li::before {
    content: "⊞";
    margin-right: 12px;
    color: #000000;
    font-weight: 700;
    font-size: 18px;
  }

  /* ボタン風 */
  .btn {
    display: inline-block;
    background-color: #FFEB3B;
    border: 4px solid #000000;
    padding: 12px 24px;
    font-family: 'Space Mono', monospace;
    font-weight: 700;
    font-size: 14px;
    color: #000000;
    box-shadow: 6px 6px 0px #000000;
    text-transform: uppercase;
    letter-spacing: 0.1em;
  }
---

<!-- data-nav: "00. TITLE" -->
<style scoped>
section {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background-color: #FFEB3B;
}

h1 {
  font-size: 88px;
  font-weight: 900;
  letter-spacing: -0.05em;
  margin-bottom: 20px;
  color: #000000;
  border: 6px solid #000000;
  padding: 40px 80px;
  box-shadow: 16px 16px 0px #000000;
}

h2 {
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #000000;
}
</style>

<h1>TEMPLE OF SKILLS</h1>

<h2>AGENT SKILLS の聖地</h2>

---

<!-- data-nav: "01. INTRODUCTION" -->
<style scoped>
section {
  background-color: #BAE6FD;
}

.content-box {
  background-color: #FFFFFF;
  border: 4px solid #000000;
  padding: 48px;
  box-shadow: 10px 10px 0px #000000;
}

h1 {
  font-size: 56px;
  margin-bottom: 40px;
}

p {
  font-size: 16px;
  line-height: 1.9;
}
</style>

<h1>INTRODUCTION</h1>

<div class="content-box">

個人的に利用している **Agent Skills** を集めているリポジトリです。

再利用可能なスキル群を一元管理し、各スキルは `SKILL.md` を起点に手順・ルール・補助資料を参照します。依頼内容に応じて適切なスキルを選択し、最小限の参照で作業可能です。

</div>

---

<!-- data-nav: "02. PURPOSE" -->
<style scoped>
section {
  background-color: #FFD23F;
}

.number-box {
  background-color: #000000;
  color: #FF006E;
  padding: 60px 40px;
  border: 4px solid #000000;
  box-shadow: 12px 12px 0px #000000;
  text-align: center;
}

.big-number {
  font-size: 140px;
  color: #FF006E;
  margin-bottom: 10px;
}

.number-label {
  font-family: 'Space Mono', monospace;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #FFFFFF;
}

h1 {
  font-size: 52px;
  margin-bottom: 30px;
}

p {
  font-size: 16px;
  line-height: 1.9;
  margin-bottom: 20px;
}
</style>

<div class="split">

<div>

<h1>PURPOSE</h1>

リポジトリの目的は、再利用可能なスキル群を一元管理することです。依頼内容に応じて適切な `SKILL.md` を読み、最小限の参照で作業を進めます。スキルごとの責務を明確化し、保守性を高めます。

独自作成のスキルだけでなく、Codexなどが提供しているSkillも含む包括的なスキル集約を実現します。

</div>

<div class="number-box">

<div class="big-number">04</div>
<div class="number-label">主要な目的</div>

</div>

</div>

---

<!-- data-nav: "03. STRUCTURE" -->
<style scoped>
section {
  background-color: #FFFFFF;
}

h1 {
  font-size: 52px;
  margin-bottom: 30px;
}

pre {
  background-color: #FFD23F;
  color: #000000;
  margin-top: 30px;
}
</style>

<h1>STRUCTURE</h1>

各スキルは `<skill-name>/` 配下に配置され、必須ファイルとして `SKILL.md` を持ちます。任意で `README.md`、`references/`、`scripts/`、`assets/` を含めることができます。

<pre><code>&lt;skill-name&gt;/
├── SKILL.md      # 必須
├── README.md     # 任意
├── references/   # 任意
├── scripts/      # 任意
└── assets/       # 任意</code></pre>

---

<!-- data-nav: "04. SKILLS" -->
<style scoped>
section {
  background-color: #B4F846;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  margin-top: 40px;
}

.card {
  background-color: #FFFFFF;
  border: 4px solid #000000;
  padding: 40px;
  min-height: 180px;
  box-shadow: 10px 10px 0px #000000;
}

.card h3 {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 900;
  font-size: 16px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 14px;
  color: #000000;
}

.card p {
  font-size: 14px;
  line-height: 1.8;
}

h1 {
  font-size: 64px;
  margin-bottom: 24px;
}
</style>

<h1>SKILLS</h1>

<div class="grid">

<div class="card">

<h3>CODE SIMPLIFIER</h3>

機能を変えずにコードを簡素化・整備します。

</div>

<div class="card">

<h3>DOCUMENT REVIEW</h3>

README/ドキュメントの品質レビューを行います。

</div>

<div class="card">

<h3>MARKDOWN READER</h3>

Markdownを段階的に読む（見出しツリー表示・セクション抽出）。

</div>

<div class="card">

<h3>GIT OPERATIONS</h3>

コミット/プッシュ/PR作成、ブランチ整理、リリースノート生成。

</div>

</div>

---

<!-- data-nav: "05. SKILLS" -->
<style scoped>
section {
  background-color: #FF006E;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  margin-top: 40px;
}

.card {
  background-color: #FFFFFF;
  border: 4px solid #000000;
  padding: 40px;
  min-height: 180px;
  box-shadow: 10px 10px 0px #000000;
}

.card h3 {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 900;
  font-size: 16px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 14px;
  color: #000000;
}

.card p {
  font-size: 14px;
  line-height: 1.8;
}

h1 {
  font-size: 64px;
  margin-bottom: 24px;
}
</style>

<h1>SKILLS</h1>

<div class="grid">

<div class="card">

<h3>DAILY REPORT</h3>

Claude CodeやCodexの会話履歴を分析し日報を作成します。

</div>

<div class="card">

<h3>PDF CONVERTER</h3>

Markdownを1枚の縦長PDFに変換し余白をトリムします。

</div>

<div class="card">

<h3>PLAN</h3>

実行計画の作成・保存・更新・削除を管理します。

</div>

<div class="card">

<h3>AGENT MEMORY</h3>

記憶の保存・想起・整理の依頼に対応します。

</div>

</div>

---

<!-- data-nav: "06. USAGE" -->
<style scoped>
section {
  background-color: #00D9FF;
}

.step-box {
  background-color: #FFFFFF;
  border: 4px solid #000000;
  padding: 48px;
  box-shadow: 10px 10px 0px #000000;
}

.step-number {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 900;
  font-size: 80px;
  line-height: 0.9;
  color: #000000;
  margin-bottom: 12px;
}

.step-title {
  font-family: 'Space Mono', monospace;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #000000;
  margin-bottom: 14px;
}

.step-description {
  font-size: 15px;
  line-height: 1.9;
}

h1 {
  font-size: 64px;
  margin-bottom: 40px;
}
</style>

<h1>USAGE</h1>

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 40px;">

<div class="step-box">

<div class="step-number">01</div>
<div class="step-title">スキルを選ぶ</div>
<div class="step-description">依頼内容に合うスキルを選択します。</div>

</div>

<div class="step-box">

<div class="step-number">02</div>
<div class="step-title">SKILL.mdを読む</div>
<div class="step-description">対象スキルの `SKILL.md` を読み、必要最小限の情報だけ参照します。</div>

</div>

</div>

<div class="step-box" style="margin-top: 30px; max-width: 48%;">

<div class="step-number">03</div>
<div class="step-title">実行する</div>
<div class="step-description">指示に従って作業を実行します。</div>

</div>

---

<!-- data-nav: "07. FEATURES" -->
<style scoped>
section {
  background-color: #9333EA;
}

.feature-list li {
  background-color: #FFFFFF;
  border: 4px solid #000000;
  padding: 24px;
  margin-bottom: 20px;
  box-shadow: 8px 8px 0px #000000;
}

.feature-title {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 900;
  font-size: 15px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #000000;
  margin-bottom: 10px;
}

.feature-description {
  font-size: 14px;
  line-height: 1.9;
}

.info-box {
  background-color: #FFFFFF;
  border: 4px solid #000000;
  padding: 48px;
  box-shadow: 10px 10px 0px #000000;
}

h1 {
  font-size: 64px;
  margin-bottom: 40px;
}
</style>

<h1>FEATURES</h1>

<div style="display: grid; grid-template-columns: 1.3fr 0.7fr; gap: 60px;">

<div>

<ul class="feature-list" style="list-style: none; padding: 0; margin: 0;">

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

<div class="info-box">

<p style="font-size: 15px; line-height: 2.0;">
このリポジトリの強みは、モジュラー設計と明確なドキュメントにあります。各スキルは独立しており、必要なものだけを選択して使用できます。
</p>

</div>

</div>

---

<!-- data-nav: "08. INSTALLATION" -->
<style scoped>
section {
  background-color: #FFFFFF;
}

h1 {
  font-size: 64px;
  margin-bottom: 30px;
}

pre {
  background-color: #FF006E;
  color: #FFFFFF;
  margin-top: 30px;
}

p {
  font-size: 16px;
  line-height: 2.0;
  margin-top: 25px;
}
</style>

<h1>INSTALLATION</h1>

このリポジトリを配置し、各スキルの `SKILL.md` を参照できる状態にします。

<pre><code># 各スキルは独立しているため、
# 必要なスキルだけを選択して使用可能</code></pre>

各スキルは独立しているため、必要なスキルだけを選択して使用可能です。

---

<!-- data-nav: "09. ROADMAP" -->
<style scoped>
section {
  background-color: #CCFF00;
}

.roadmap-list li {
  background-color: #FFFFFF;
  border: 4px solid #000000;
  padding: 24px;
  margin-bottom: 20px;
  box-shadow: 8px 8px 0px #000000;
}

.roadmap-list li strong {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 900;
  font-size: 14px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 8px;
  color: #FF006E;
}

h1 {
  font-size: 64px;
  margin-bottom: 30px;
}
</style>

<h1>ROADMAP</h1>

新しいスキルは専用ディレクトリを作成し、`SKILL.md` に目的・適用条件・手順・制約を明記します。補助資料やスクリプトは必要最小限に限定します。

継続的にスキルを追加・改善していきます。

<ul class="roadmap-list" style="list-style: none; padding: 0; margin: 30px 0 0 0;">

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

---

<!-- data-nav: "10. LICENSE" -->
<style scoped>
section {
  display: flex;
  flex-direction: column;
  justify-content: center;
  background-color: #000000;
}

section::before {
  color: #FFFFFF;
}

.license-item {
  background-color: #FFFFFF;
  border: 4px solid #FFFFFF;
  padding: 48px;
}

.license-item strong {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 900;
  font-size: 15px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 14px;
  color: #000000;
}

.license-item p {
  font-size: 15px;
  line-height: 2.0;
  color: #000000;
  margin: 0;
}

h1 {
  font-size: 64px;
  margin-bottom: 30px;
  color: #FFFFFF;
}
</style>

<h1>LICENSE</h1>

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 48px; margin-top: 30px;">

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

<!-- data-nav: "11. THANK YOU" -->
<style scoped>
section {
  background-color: #FF006E;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

section::before {
  color: #FFFFFF;
}

h1 {
  font-size: 88px;
  font-weight: 900;
  letter-spacing: -0.05em;
  margin-bottom: 24px;
  color: #FFFFFF;
  text-shadow: 4px 4px 0px #000000;
}

h2 {
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #FFFFFF;
}

.btn {
  background-color: #FFEB3B;
  border: 4px solid #000000;
  padding: 16px 40px;
  font-family: 'Space Mono', monospace;
  font-weight: 900;
  font-size: 16px;
  color: #000000;
  box-shadow: 8px 8px 0px #000000;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  margin-top: 30px;
}
</style>

<h1>TEMPLE OF SKILLS</h1>

<h2>AGENT SKILLS の聖地へようこそ</h2>

<div class="btn">LET'S BEGIN</div>
