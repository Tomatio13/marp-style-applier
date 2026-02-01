---
marp: true
theme: default
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Verdana:wght@400;700&family=Comic+Neue:wght@400;700&family=Caveat:wght@400;700&family=Noto+Sans+JP:wght@400;700&display=swap');

  section {
    background-color: #E0F2FE;
    color: #000000;
    font-family: 'Noto Sans JP', 'Hiragino Sans', sans-serif;
    padding: 70px 90px;
    position: relative;
  }

  /* 球体装飾 */
  .sphere {
    position: absolute;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.9) 0%, rgba(255,182,193,0.6) 50%, rgba(255,105,180,0.3) 100%);
    box-shadow: 0 8px 20px rgba(0,0,0,0.15);
    pointer-events: none;
  }

  /* ナビゲーション */
  section::before {
    content: attr(data-nav);
    position: absolute;
    top: 28px;
    left: 28px;
    font-family: 'Verdana', sans-serif;
    font-weight: 700;
    font-size: 13px;
    letter-spacing: 0.2em;
    color: #1E40AF;
    text-transform: uppercase;
    z-index: 10;
  }

  h1 {
    font-family: 'Verdana', 'Noto Sans JP', sans-serif;
    font-weight: 700;
    font-size: 64px;
    letter-spacing: -0.02em;
    color: #000000;
    margin-bottom: 28px;
    line-height: 1.1;
  }

  h2 {
    font-family: 'Verdana', 'Noto Sans JP', sans-serif;
    font-weight: 700;
    font-size: 30px;
    letter-spacing: 0.05em;
    color: #1E40AF;
    margin-bottom: 20px;
  }

  h3 {
    font-family: 'Verdana', 'Noto Sans JP', sans-serif;
    font-weight: 700;
    font-size: 22px;
    letter-spacing: 0.05em;
    color: #000000;
    margin-bottom: 12px;
  }

  p, li {
    font-family: 'Noto Sans JP', sans-serif;
    font-weight: 400;
    font-size: 15px;
    line-height: 1.9;
    color: #333333;
    margin-bottom: 14px;
  }

  strong {
    font-weight: 700;
    color: #FF006E;
  }

  code {
    font-family: 'Comic Neue', monospace;
    font-size: 13px;
    background-color: #FFFFFF;
    color: #1E40AF;
    padding: 6px 14px;
    border-radius: 16px;
    border: 2px solid rgba(255,182,193,0.5);
  }

  pre {
    background: linear-gradient(135deg, #E0F2FE, #BAE6FD);
    border: 3px solid #00D9FF;
    border-radius: 20px;
    padding: 36px;
    font-size: 12px;
    line-height: 1.8;
    font-family: 'Comic Neue', monospace;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1), inset 0 2px 10px rgba(255,255,255,0.5);
  }

  hr {
    border: none;
    border-top: 3px solid;
    border-image: linear-gradient(to right, #FF006E, #00D9FF, #FFD700) 1;
    margin: 45px 0;
  }

  /* グリッドレイアウト */
  .grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 32px;
    margin-top: 45px;
  }

  /* カードスタイル - 球体型 */
  .card {
    background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,240,138,0.4) 50%, rgba(254,200,90,0.2) 100%);
    border: 3px solid rgba(0,217,255,0.3);
    border-radius: 100px;
    padding: 45px;
    min-height: 200px;
    box-shadow: 0 12px 30px rgba(0,0,0,0.15), inset 0 2px 10px rgba(255,255,255,0.7);
  }

  /* 大きな数字 */
  .big-number {
    font-family: 'Verdana', sans-serif;
    font-weight: 900;
    font-size: 160px;
    line-height: 0.9;
    background: linear-gradient(135deg, #FF006E, #FFD700, #00D9FF);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-shadow: 0 0 30px rgba(255,0,110,0.3);
  }

  /* 分割レイアウト */
  .split {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    gap: 70px;
    align-items: center;
  }

  /* リストスタイル */
  ul, ol {
    margin-left: 0;
    padding-left: 0;
    list-style: none;
  }

  li {
    margin-bottom: 18px;
    padding-left: 0;
  }

  li::before {
    content: "✦";
    margin-right: 14px;
    color: #FFD700;
    font-weight: 700;
    font-size: 18px;
  }

  /* キラキラ装飾 */
  .sparkle {
    position: absolute;
    font-size: 24px;
    animation: sparkle 2s ease-in-out infinite;
    pointer-events: none;
  }

  @keyframes sparkle {
    0%, 100% { opacity: 0.3; transform: scale(0.8) rotate(0deg); }
    50% { opacity: 1; transform: scale(1.2) rotate(180deg); }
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
  background: linear-gradient(135deg, #E0F2FE, #F3E8FF, #D1FAE5);
}

.sphere {
  width: 300px;
  height: 300px;
  top: 10%;
  right: 10%;
  opacity: 0.6;
}

.sphere-small {
  width: 150px;
  height: 150px;
  bottom: 15%;
  left: 8%;
  opacity: 0.5;
}

h1 {
  font-size: 88px;
  font-weight: 900;
  letter-spacing: -0.03em;
  margin-bottom: 24px;
  background: linear-gradient(135deg, #FF006E, #9333EA, #00D9FF);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  filter: drop-shadow(0 4px 10px rgba(255,0,110,0.3));
}

h2 {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  background: linear-gradient(135deg, #1E40AF, #9333EA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
</style>

<div class="sphere"></div>
<div class="sphere sphere-small"></div>

<h1>TEMPLE OF SKILLS</h1>

<h2>AGENT SKILLS の聖地</h2>

---

<!-- data-nav: "01. INTRODUCTION" -->
<style scoped>
section {
  background: linear-gradient(135deg, #F3E8FF, #E0F2FE);
}

h1 {
  font-size: 56px;
  margin-bottom: 40px;
  background: linear-gradient(135deg, #9333EA, #00D9FF);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.content {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,240,138,0.3) 100%);
  border: 3px solid rgba(147,51,234,0.3);
  border-radius: 30px;
  padding: 50px;
  box-shadow: 0 12px 35px rgba(0,0,0,0.1), inset 0 2px 10px rgba(255,255,255,0.8);
  max-width: 700px;
}

p {
  font-size: 16px;
  line-height: 2.0;
}
</style>

<h1>INTRODUCTION</h1>

<div class="content">

個人的に利用している **Agent Skills** を集めているリポジトリです。

再利用可能なスキル群を一元管理し、各スキルは `SKILL.md` を起点に手順・ルール・補助資料を参照します。依頼内容に応じて適切なスキルを選択し、最小限の参照で作業可能です。

</div>

---

<!-- data-nav: "02. PURPOSE" -->
<style scoped>
section {
  background: linear-gradient(135deg, #D1FAE5, #BAE6FD);
}

.split-left p {
  font-size: 16px;
  line-height: 2.1;
  margin-bottom: 24px;
}

.number-display {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,240,138,0.4) 100%);
  border: 4px solid;
  border-image: linear-gradient(135deg, #FF006E, #FFD700, #00D9FF) 1;
  border-radius: 100px;
  padding: 70px 50px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.2), inset 0 2px 10px rgba(255,255,255,0.8);
  text-align: center;
}

.big-number {
  font-size: 140px;
  margin-bottom: 15px;
}

.number-label {
  font-family: 'Verdana', sans-serif;
  font-weight: 700;
  font-size: 12px;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  background: linear-gradient(135deg, #1E40AF, #9333EA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

h1 {
  font-size: 52px;
  margin-bottom: 30px;
  background: linear-gradient(135deg, #059669, #0EA5E9);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
</style>

<div class="split">

<div class="split-left">

<h1>PURPOSE</h1>

リポジトリの目的は、再利用可能なスキル群を一元管理することです。依頼内容に応じて適切な `SKILL.md` を読み、最小限の参照で作業を進めます。スキルごとの責務を明確化し、保守性を高めます。

独自作成のスキルだけでなく、Codexなどが提供しているSkillも含む包括的なスキル集約を実現します。

</div>

<div class="number-display">

<div class="big-number">04</div>
<div class="number-label">主要な目的</div>

</div>

</div>

---

<!-- data-nav: "03. STRUCTURE" -->
<style scoped>
section {
  background: linear-gradient(135deg, #BAE6FD, #FCE7F3);
}

h1 {
  font-size: 52px;
  margin-bottom: 30px;
  background: linear-gradient(135deg, #0EA5E9, #FF006E);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

pre {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.9) 0%, rgba(254,240,138,0.3) 100%);
  border: 3px solid #FFD700;
  margin-top: 30px;
}
</style>

<h1>STRUCTURE</h1>

各スキルは `<skill-name>/` 配下に配置され、必須ファイルとして `SKILL.md` を持ちます。任意で `README.md`、`references/`、`scripts/`、`assets/` を含めることができます。

<pre><code>&lt;skill-name&gt;/
├── SKILL.md      # 必須 ✦
├── README.md     # 任意
├── references/   # 任意
├── scripts/      # 任意
└── assets/       # 任意</code></pre>

---

<!-- data-nav: "04. SKILLS" -->
<style scoped>
section {
  background: linear-gradient(135deg, #E0F2FE, #D1FAE5);
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  margin-top: 45px;
}

.card {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,240,138,0.4) 50%, rgba(254,200,90,0.2) 100%);
  border: 3px solid rgba(0,217,255,0.4);
  border-radius: 100px;
  padding: 45px;
  min-height: 190px;
  box-shadow: 0 12px 30px rgba(0,0,0,0.15), inset 0 2px 10px rgba(255,255,255,0.7);
}

.card h3 {
  font-family: 'Verdana', sans-serif;
  font-weight: 700;
  font-size: 15px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 14px;
  background: linear-gradient(135deg, #FF006E, #9333EA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.card p {
  font-size: 14px;
  line-height: 1.9;
}

h1 {
  font-size: 60px;
  margin-bottom: 25px;
  background: linear-gradient(135deg, #0EA5E9, #059669);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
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
  background: linear-gradient(135deg, #F3E8FF, #FCE7F3);
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  margin-top: 45px;
}

.card {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,200,138,0.4) 50%, rgba(254,150,90,0.2) 100%);
  border: 3px solid rgba(255,0,110,0.3);
  border-radius: 100px;
  padding: 45px;
  min-height: 190px;
  box-shadow: 0 12px 30px rgba(0,0,0,0.15), inset 0 2px 10px rgba(255,255,255,0.7);
}

.card h3 {
  font-family: 'Verdana', sans-serif;
  font-weight: 700;
  font-size: 15px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 14px;
  background: linear-gradient(135deg, #9333EA, #FF006E);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.card p {
  font-size: 14px;
  line-height: 1.9;
}

h1 {
  font-size: 60px;
  margin-bottom: 25px;
  background: linear-gradient(135deg, #9333EA, #FF006E);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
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
  background: linear-gradient(135deg, #D1FAE5, #E0F2FE);
}

.step-bubble {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,240,138,0.4) 100%);
  border: 3px solid;
  border-image: linear-gradient(135deg, #FFD700, #00D9FF) 1;
  border-radius: 100px;
  padding: 55px;
  box-shadow: 0 12px 30px rgba(0,0,0,0.15), inset 0 2px 10px rgba(255,255,255,0.8);
}

.step-number {
  font-family: 'Verdana', sans-serif;
  font-weight: 900;
  font-size: 80px;
  line-height: 0.9;
  background: linear-gradient(135deg, #FF006E, #FFD700);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 15px;
}

.step-title {
  font-family: 'Verdana', sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #1E40AF;
  margin-bottom: 15px;
}

.step-description {
  font-size: 15px;
  line-height: 2.0;
}

h1 {
  font-size: 60px;
  margin-bottom: 45px;
  background: linear-gradient(135deg, #059669, #0EA5E9);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
</style>

<h1>USAGE</h1>

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 50px;">

<div class="step-bubble">

<div class="step-number">01</div>
<div class="step-title">スキルを選ぶ</div>
<div class="step-description">依頼内容に合うスキルを選択します。</div>

</div>

<div class="step-bubble">

<div class="step-number">02</div>
<div class="step-title">SKILL.mdを読む</div>
<div class="step-description">対象スキルの `SKILL.md` を読み、必要最小限の情報だけ参照します。</div>

</div>

</div>

<div class="step-bubble" style="margin-top: 35px; max-width: 48%;">

<div class="step-number">03</div>
<div class="step-title">実行する</div>
<div class="step-description">指示に従って作業を実行します。</div>

</div>

---

<!-- data-nav: "07. FEATURES" -->
<style scoped>
section {
  background: linear-gradient(135deg, #FCE7F3, #E0F2FE);
}

.feature-list li {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.9) 0%, rgba(254,240,138,0.3) 100%);
  border: 3px solid rgba(255,0,110,0.2);
  border-radius: 50px;
  padding: 28px;
  margin-bottom: 24px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.12), inset 0 2px 10px rgba(255,255,255,0.7);
}

.feature-title {
  font-family: 'Verdana', sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  background: linear-gradient(135deg, #FF006E, #9333EA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 10px;
}

.feature-description {
  font-size: 14px;
  line-height: 2.0;
}

.info-box {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,240,138,0.4) 100%);
  border: 3px solid #00D9FF;
  border-radius: 50px;
  padding: 55px;
  box-shadow: 0 12px 30px rgba(0,0,0,0.15), inset 0 2px 10px rgba(255,255,255,0.8);
}

h1 {
  font-size: 60px;
  margin-bottom: 40px;
  background: linear-gradient(135deg, #FF006E, #9333EA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
</style>

<h1>FEATURES</h1>

<div style="display: grid; grid-template-columns: 1.3fr 0.7fr; gap: 65px;">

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

<p style="font-size: 14px; line-height: 2.1;">
このリポジトリの強みは、モジュラー設計と明確なドキュメントにあります。各スキルは独立しており、必要なものだけを選択して使用できます。
</p>

</div>

</div>

---

<!-- data-nav: "08. INSTALLATION" -->
<style scoped>
section {
  background: linear-gradient(135deg, #BAE6FD, #D1FAE5);
}

h1 {
  font-size: 60px;
  margin-bottom: 30px;
  background: linear-gradient(135deg, #0EA5E9, #059669);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

pre {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.9) 0%, rgba(254,240,138,0.3) 100%);
  border: 3px solid #FFD700;
  margin-top: 30px;
}

p {
  font-size: 16px;
  line-height: 2.1;
  margin-top: 25px;
}
</style>

<h1>INSTALLATION</h1>

このリポジトリを配置し、各スキルの `SKILL.md` を参照できる状態にします。

<pre><code># 各スキルは独立しているため、
# 必要なスキルだけを選択して使用可能 ✦</code></pre>

各スキルは独立しているため、必要なスキルだけを選択して使用可能です。

---

<!-- data-nav: "09. ROADMAP" -->
<style scoped>
section {
  background: linear-gradient(135deg, #E0F2FE, #F3E8FF);
}

.roadmap-list li {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.9) 0%, rgba(254,240,138,0.3) 100%);
  border: 3px solid rgba(147,51,234,0.3);
  border-radius: 50px;
  padding: 28px;
  margin-bottom: 22px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.12), inset 0 2px 10px rgba(255,255,255,0.7);
}

.roadmap-list li strong {
  font-family: 'Verdana', sans-serif;
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 10px;
  background: linear-gradient(135deg, #9333EA, #FF006E);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

h1 {
  font-size: 60px;
  margin-bottom: 30px;
  background: linear-gradient(135deg, #0EA5E9, #9333EA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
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
  background: radial-gradient(circle at 50% 50%, #9333EA 0%, #1E1B4B 100%);
}

section::before {
  color: rgba(255,255,255,0.8);
}

.license-item {
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.95) 0%, rgba(254,240,138,0.4) 100%);
  border: 4px solid #FFD700;
  border-radius: 50px;
  padding: 55px;
  box-shadow: 0 15px 40px rgba(0,0,0,0.3), inset 0 2px 10px rgba(255,255,255,0.9);
}

.license-item strong {
  font-family: 'Verdana', sans-serif;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 14px;
  background: linear-gradient(135deg, #1E40AF, #9333EA);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.license-item p {
  font-size: 15px;
  line-height: 2.0;
  color: #333333;
  margin: 0;
}

h1 {
  font-size: 64px;
  margin-bottom: 30px;
  color: #FFFFFF;
  text-shadow: 0 0 30px rgba(255,0,110,0.5);
}
</style>

<h1>LICENSE</h1>

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 50px; margin-top: 30px;">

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
  background: radial-gradient(circle at 50% 50%, #FF006E 0%, #9333EA 50%, #1E1B4B 100%);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

section::before {
  color: rgba(255,255,255,0.9);
}

.sphere-large {
  position: absolute;
  width: 400px;
  height: 400px;
  top: 10%;
  left: 10%;
  opacity: 0.4;
}

.sphere-medium {
  position: absolute;
  width: 250px;
  height: 250px;
  bottom: 20%;
  right: 15%;
  opacity: 0.5;
}

h1 {
  font-size: 88px;
  font-weight: 900;
  letter-spacing: -0.03em;
  margin-bottom: 24px;
  color: #FFFFFF;
  text-shadow: 0 0 40px rgba(255,215,0,0.6);
}

h2 {
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.9);
}
</style>

<div class="sphere sphere-large"></div>
<div class="sphere sphere-medium"></div>

<h1>TEMPLE OF SKILLS</h1>

<h2>AGENT SKILLS の聖地へようこそ</h2>
