---
marp: true
theme: default
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Caveat:wght@400;700&family=Patrick+Hand:wght@400;700&family=Amatic+SC:wght@400;700&family=Noto+Serif+JP:wght@300;400;700&family=Shippori+Mincho:wght@400;700&display=swap');

  section {
    background-color: #FDFBF7;
    color: #2C2C2C;
    font-family: 'Noto Serif JP', 'Shippori Mincho', serif;
    padding: 80px 96px;
    position: relative;
    overflow: hidden;
  }

  /* 紙の質感 - 和紙風 */
  section {
    background-image:
      repeating-linear-gradient(
        0deg,
        transparent,
        transparent 2px,
        rgba(0, 0, 0, 0.015) 2px,
        rgba(0, 0, 0, 0.015) 4px
      ),
      repeating-linear-gradient(
        90deg,
        transparent,
        transparent 2px,
        rgba(0, 0, 0, 0.01) 2px,
        rgba(0, 0, 0, 0.01) 4px
      );
  }

  /* ナビゲーション（セクション番号） */
  section::before {
    content: attr(data-nav);
    position: absolute;
    top: 24px;
    left: 24px;
    font-family: 'Patrick Hand', cursive;
    font-weight: 400;
    font-size: 16px;
    letter-spacing: 0.1em;
    color: #8B7355;
    text-transform: uppercase;
    transform: rotate(-2deg);
  }

  h1 {
    font-family: 'Patrick Hand', 'Amatic SC', 'Noto Serif JP', cursive;
    font-weight: 700;
    font-size: 64px;
    letter-spacing: 0.03em;
    color: #2C2C2C;
    margin-bottom: 24px;
    line-height: 1.2;
    text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.1);
    transform: rotate(-1deg);
  }

  h2 {
    font-family: 'Patrick Hand', 'Noto Serif JP', cursive;
    font-weight: 700;
    font-size: 40px;
    letter-spacing: 0.02em;
    color: #4A4A4A;
    margin-bottom: 20px;
    text-shadow: 1px 1px 1px rgba(0, 0, 0, 0.08);
  }

  h3 {
    font-family: 'Patrick Hand', 'Noto Serif JP', cursive;
    font-weight: 700;
    font-size: 28px;
    letter-spacing: 0.02em;
    color: #5C4033;
    margin-bottom: 12px;
  }

  p, li {
    font-family: 'Noto Serif JP', 'Shippori Mincho', serif;
    font-weight: 400;
    font-size: 16px;
    line-height: 2.0;
    color: #4A4A4A;
    margin-bottom: 16px;
  }

  strong {
    font-weight: 700;
    color: #A0522D;
    background: linear-gradient(transparent 60%, rgba(254, 240, 138, 0.5) 60%);
    padding: 0 2px;
  }

  code {
    font-family: 'Patrick Hand', monospace;
    font-size: 14px;
    background-color: #F5F1E8;
    color: #5C4033;
    padding: 6px 12px;
    border-radius: 2px;
    border: 1px dashed #8B7355;
    box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
  }

  pre {
    background-color: #F5F1E8;
    border: 1px solid #D4C4B0;
    border-radius: 4px;
    padding: 32px;
    font-size: 13px;
    line-height: 1.8;
    font-family: 'Patrick Hand', monospace;
    font-weight: 400;
    box-shadow: 4px 4px 8px rgba(0, 0, 0, 0.15);
    transform: rotate(0.5deg);
  }

  hr {
    border: none;
    border-top: 2px dashed #8B7355;
    margin: 48px 0;
    opacity: 0.4;
  }

  /* グリッドレイアウト */
  .grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 32px;
    margin-top: 48px;
  }

  /* カードスタイル - 紙片風 */
  .card {
    background-color: #FFFFFF;
    border: none;
    border-radius: 2px;
    padding: 40px;
    min-height: 180px;
    box-shadow: 6px 6px 12px rgba(0, 0, 0, 0.2);
    position: relative;
    transform: rotate(calc(var(--rotation, 0) * 1deg));
    transition: transform 0.3s ease;
  }

  .card::before {
    content: "";
    position: absolute;
    top: -8px;
    left: 50%;
    transform: translateX(-50%) rotate(2deg);
    width: 80px;
    height: 24px;
    background-color: rgba(168, 132, 98, 0.5);
    opacity: 0.7;
  }

  /* 大きな数字 */
  .big-number {
    font-family: 'Amatic SC', 'Patrick Hand', cursive;
    font-weight: 700;
    font-size: 144px;
    line-height: 1;
    color: #2C2C2C;
    letter-spacing: 0.05em;
    text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.15);
  }

  /* 分割レイアウト */
  .split {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    gap: 80px;
    align-items: center;
  }

  /* リストスタイル */
  ul, ol {
    margin-left: 0;
    padding-left: 0;
    list-style: none;
  }

  li {
    margin-bottom: 16px;
    padding-left: 0;
  }

  li::before {
    content: "•";
    display: inline-block;
    margin-right: 16px;
    color: #8B7355;
    font-size: 20px;
  }

  /* 垂直区切り線 */
  .divider {
    border-left: 2px dashed #8B7355;
    padding-left: 64px;
    opacity: 0.5;
  }

  /* ダークモード - セピア風 */
  section.dark {
    background-color: #4A4A4A;
    background-image: none;
  }

  section.dark h1,
  section.dark h2,
  section.dark h3,
  section.dark p {
    color: #FDFBF7;
  }

  section.dark::before {
    color: #D4C4B0;
  }

  /* マスキングテープ */
  .tape {
    position: absolute;
    width: 100px;
    height: 28px;
    background-color: rgba(168, 132, 98, 0.5);
    opacity: 0.7;
    transform: rotate(-3deg);
  }

  .tape-top-left {
    top: -10px;
    left: 20px;
    transform: rotate(-5deg);
  }

  .tape-bottom-right {
    bottom: -10px;
    right: 20px;
    transform: rotate(3deg);
  }

  /* ステープラー */
  .staple {
    position: absolute;
    width: 8px;
    height: 20px;
    border: 2px solid #C0C0C0;
    border-radius: 1px;
  }

  /* 手描き下線 */
  .hand-underline {
    position: relative;
    display: inline-block;
  }

  .hand-underline::after {
    content: "";
    position: absolute;
    bottom: -4px;
    left: 0;
    width: 100%;
    height: 3px;
    background: none;
    border-bottom: 2px solid #A0522D;
    border-radius: 50% 50% 0 0;
    transform: scaleY(0.5);
  }

  /* 付箋スタイル */
  .sticky-note {
    background-color: #FEF08A;
    padding: 24px;
    box-shadow: 4px 4px 10px rgba(0, 0, 0, 0.2);
    transform: rotate(calc(var(--rotation, 0) * 1deg));
    position: relative;
  }

  .sticky-note.pink {
    background-color: #FCE7F3;
  }

  .sticky-note.blue {
    background-color: #BAE6FD;
  }

  .sticky-note.green {
    background-color: #D1FAE5;
  }

  /* 紙の端の効果 */
  .paper-edge {
    position: relative;
  }

  .paper-edge::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(
      135deg,
      rgba(0, 0, 0, 0.05) 0%,
      transparent 50%,
      rgba(0, 0, 0, 0.03) 100%
    );
    pointer-events: none;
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
  background-color: #FDFBF7;
}

section::before {
  color: #8B7355;
  transform: rotate(-3deg);
}

h1 {
  font-size: 80px;
  font-weight: 700;
  letter-spacing: 0.03em;
  margin-bottom: 24px;
  color: #2C2C2C;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.15);
  transform: rotate(-2deg);
  font-family: 'Amatic SC', 'Patrick Hand', cursive;
}

h1::after {
  content: "";
  display: block;
  width: 200px;
  height: 4px;
  background: #8B7355;
  margin: 16px auto 0;
  border-radius: 2px;
  opacity: 0.5;
}

h2 {
  font-size: 22px;
  font-weight: 400;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #8B7355;
  background-color: rgba(245, 241, 232, 0.8);
  padding: 12px 32px;
  border-radius: 2px;
  border: 1px dashed #D4C4B0;
  transform: rotate(1deg);
  font-family: 'Patrick Hand', cursive;
  box-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}

/* 装飾テープ */
.decorative-tape {
  position: absolute;
  width: 120px;
  height: 32px;
  background-color: rgba(216, 160, 144, 0.6);
  opacity: 0.7;
}

.tape-1 { top: 40px; left: 60px; transform: rotate(-15deg); }
.tape-2 { bottom: 40px; right: 60px; transform: rotate(12deg); }
.tape-3 { top: 100px; right: 80px; transform: rotate(8deg); background-color: rgba(107, 142, 35, 0.5); }
</style>

<div class="decorative-tape tape-1"></div>
<div class="decorative-tape tape-2"></div>
<div class="decorative-tape tape-3"></div>

<h1>TEMPLE OF SKILLS</h1>

<h2>AGENT SKILLS の聖地</h2>

---

<!-- data-nav: "01. INTRODUCTION" -->
<style scoped>
section {
  display: flex;
  flex-direction: column;
  justify-content: center;
  background-color: #F5F1E8;
}

h1 {
  font-size: 56px;
  margin-bottom: 48px;
  color: #2C2C2C;
  transform: rotate(-1deg);
}

.content {
  max-width: 680px;
  background-color: #FFFFFF;
  padding: 48px;
  box-shadow: 6px 6px 16px rgba(0, 0, 0, 0.2);
  transform: rotate(0.5deg);
  position: relative;
}

.content::before {
  content: "";
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%) rotate(1deg);
  width: 100px;
  height: 28px;
  background-color: rgba(168, 132, 98, 0.5);
  opacity: 0.7;
}

p {
  font-size: 17px;
  line-height: 2.2;
  color: #4A4A4A;
}

strong {
  color: #A0522D;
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
  background-color: #EDE8DC;
}

.split {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 80px;
  align-items: center;
}

.split-left p {
  font-size: 16px;
  line-height: 2.2;
  margin-bottom: 24px;
  color: #4A4A4A;
}

.split-right {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.big-number {
  font-size: 140px;
  margin-bottom: 20px;
  color: #2C2C2C;
}

.number-label {
  font-family: 'Patrick Hand', cursive;
  font-weight: 400;
  font-size: 16px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #8B7355;
  background-color: rgba(245, 241, 232, 0.8);
  padding: 12px 24px;
  border: 1px dashed #D4C4B0;
  transform: rotate(-1deg);
}

h1 {
  font-size: 56px;
  margin-bottom: 32px;
  color: #2C2C2C;
}
</style>

<div class="split">

<div class="split-left">

<h1>PURPOSE</h1>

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
section {
  background-color: #EDE8DC;
}

h1 {
  font-size: 56px;
  margin-bottom: 32px;
  color: #2C2C2C;
}

pre {
  background-color: #FFFFFF;
  border: 1px solid #D4C4B0;
  border-radius: 2px;
  margin-top: 32px;
  padding: 40px;
  box-shadow: 4px 4px 12px rgba(0, 0, 0, 0.15);
  font-size: 14px;
  color: #2C2C2C;
  transform: rotate(-0.5deg);
}

code {
  background: transparent;
  border: none;
  box-shadow: none;
  padding: 0;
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
  background-color: #FDFBF7;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  margin-top: 48px;
}

.card {
  background-color: #FFFFFF;
  border: none;
  border-radius: 2px;
  padding: 40px;
  min-height: 180px;
  box-shadow: 6px 6px 12px rgba(0, 0, 0, 0.2);
  position: relative;
  transform: rotate(var(--rotation));
}

.card::before {
  content: "";
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%) rotate(2deg);
  width: 90px;
  height: 26px;
  background-color: rgba(168, 132, 98, 0.5);
  opacity: 0.7;
}

.card h3 {
  font-family: 'Patrick Hand', cursive;
  font-weight: 700;
  font-size: 18px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 16px;
  color: #2C2C2C;
}

.card p {
  font-size: 15px;
  line-height: 1.9;
  color: #4A4A4A;
}

h1 {
  font-size: 64px;
  margin-bottom: 32px;
  color: #2C2C2C;
}
</style>

<h1>SKILLS</h1>

<div class="grid">

<div class="card" style="--rotation: -1.5deg;">

<h3>CODE SIMPLIFIER</h3>

機能を変えずにコードを簡素化・整備します。

</div>

<div class="card" style="--rotation: 2deg;">

<h3>DOCUMENT REVIEW</h3>

README/ドキュメントの品質レビューを行います。

</div>

<div class="card" style="--rotation: -2deg;">

<h3>MARKDOWN READER</h3>

Markdownを段階的に読む（見出しツリー表示・セクション抽出）。

</div>

<div class="card" style="--rotation: 1deg;">

<h3>GIT OPERATIONS</h3>

コミット/プッシュ/PR作成、ブランチ整理、リリースノート生成。

</div>

</div>

---

<!-- data-nav: "05. SKILLS" -->
<style scoped>
section {
  background-color: #F5F1E8;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 32px;
  margin-top: 48px;
}

.card {
  background-color: #FFFFFF;
  border: none;
  border-radius: 2px;
  padding: 40px;
  min-height: 180px;
  box-shadow: 6px 6px 12px rgba(0, 0, 0, 0.2);
  position: relative;
  transform: rotate(var(--rotation));
}

.card::before {
  content: "";
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%) rotate(-2deg);
  width: 90px;
  height: 26px;
  background-color: rgba(204, 119, 34, 0.4);
  opacity: 0.7;
}

.card::after {
  content: "";
  position: absolute;
  bottom: 8px;
  right: 8px;
  width: 12px;
  height: 12px;
  border: 2px solid #C0C0C0;
  border-radius: 2px;
  transform: rotate(45deg);
}

.card h3 {
  font-family: 'Patrick Hand', cursive;
  font-weight: 700;
  font-size: 18px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 16px;
  color: #2C2C2C;
}

.card p {
  font-size: 15px;
  line-height: 1.9;
  color: #4A4A4A;
}

h1 {
  font-size: 64px;
  margin-bottom: 32px;
  color: #2C2C2C;
}
</style>

<h1>SKILLS</h1>

<div class="grid">

<div class="card" style="--rotation: 1.5deg;">

<h3>DAILY REPORT</h3>

Claude CodeやCodexの会話履歴を分析し日報を作成します。

</div>

<div class="card" style="--rotation: -1deg;">

<h3>PDF CONVERTER</h3>

Markdownを1枚の縦長PDFに変換し余白をトリムします。

</div>

<div class="card" style="--rotation: 2deg;">

<h3>PLAN</h3>

実行計画の作成・保存・更新・削除を管理します。

</div>

<div class="card" style="--rotation: -2deg;">

<h3>AGENT MEMORY</h3>

記憶の保存・想起・整理の依頼に対応します。

</div>

</div>

---

<!-- data-nav: "06. USAGE" -->
<style scoped>
section {
  background-color: #EDE8DC;
}

.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: start;
}

.step-box {
  background-color: #FFFFFF;
  border: none;
  border-radius: 2px;
  padding: 48px;
  box-shadow: 6px 6px 12px rgba(0, 0, 0, 0.2);
  position: relative;
  transform: rotate(var(--rotation));
}

.step-box::before {
  content: "";
  position: absolute;
  top: -10px;
  left: 20px;
  width: 80px;
  height: 24px;
  background-color: rgba(107, 142, 35, 0.5);
  opacity: 0.7;
  transform: rotate(-8deg);
}

.step-number {
  font-family: 'Amatic SC', 'Patrick Hand', cursive;
  font-weight: 700;
  font-size: 72px;
  line-height: 1;
  color: #2C2C2C;
  letter-spacing: 0.05em;
  margin-bottom: 16px;
}

.step-title {
  font-family: 'Patrick Hand', cursive;
  font-weight: 700;
  font-size: 18px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #5C4033;
  margin-bottom: 16px;
}

.step-description {
  font-size: 15px;
  line-height: 2.0;
  color: #4A4A4A;
}

h1 {
  font-size: 64px;
  margin-bottom: 48px;
  color: #2C2C2C;
}
</style>

<h1>USAGE</h1>

<div class="split">

<div class="step-box" style="--rotation: -1deg;">

<div class="step-number">01</div>
<div class="step-title">スキルを選ぶ</div>
<div class="step-description">依頼内容に合うスキルを選択します。</div>

</div>

<div class="step-box" style="--rotation: 1.5deg;">

<div class="step-number">02</div>
<div class="step-title">SKILL.mdを読む</div>
<div class="step-description">対象スキルの `SKILL.md` を読み、必要最小限の情報だけ参照します。</div>

</div>

</div>

<div class="step-box" style="margin-top: 40px; max-width: 48%; margin-left: auto; margin-right: auto; --rotation: -0.5deg;">

<div class="step-number">03</div>
<div class="step-title">実行する</div>
<div class="step-description">指示に従って作業を実行します。</div>

</div>

---

<!-- data-nav: "07. FEATURES" -->
<style scoped>
section {
  background-color: #FDFBF7;
}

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
  margin-bottom: 32px;
  padding: 24px;
  background-color: #FFFFFF;
  border: none;
  border-radius: 2px;
  box-shadow: 4px 4px 10px rgba(0, 0, 0, 0.15);
  transform: rotate(var(--rotation));
  position: relative;
}

.feature-list li::before {
  content: "";
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%) rotate(1deg);
  width: 60px;
  height: 20px;
  background-color: rgba(168, 132, 98, 0.5);
  opacity: 0.7;
}

.feature-list li::after {
  content: "•";
  font-size: 16px;
  color: #8B7355;
  margin-right: 0;
}

.feature-title {
  font-family: 'Patrick Hand', cursive;
  font-weight: 700;
  font-size: 16px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #5C4033;
  margin-bottom: 10px;
}

.feature-description {
  font-size: 15px;
  line-height: 2.0;
  color: #4A4A4A;
}

.info-box {
  background-color: #FFFFFF;
  border: none;
  border-radius: 2px;
  padding: 48px;
  box-shadow: 6px 6px 12px rgba(0, 0, 0, 0.2);
  transform: rotate(1deg);
  position: relative;
}

.info-box::before {
  content: "";
  position: absolute;
  top: 50%;
  left: -12px;
  transform: translateY(-50%);
  width: 24px;
  height: 40px;
  border: 3px solid #C0C0C0;
  border-radius: 3px;
}

.info-box p {
  font-size: 15px;
  line-height: 2.2;
  color: #4A4A4A;
}

h1 {
  font-size: 64px;
  margin-bottom: 40px;
  color: #2C2C2C;
}
</style>

<h1>FEATURES</h1>

<div class="split">

<div>

<ul class="feature-list">

<li style="--rotation: -1deg;">
<div class="feature-title">MODULAR DESIGN</div>
<div class="feature-description">各スキルが独立しており、必要なものだけを使用可能です。</div>
</li>

<li style="--rotation: 1.5deg;">
<div class="feature-title">REUSABILITY</div>
<div class="feature-description">一度作成したスキルを様々なプロジェクトで活用できます。</div>
</li>

<li style="--rotation: -0.5deg;">
<div class="feature-title">CLEAR DOCUMENTATION</div>
<div class="feature-description">`SKILL.md` に目的・適用条件・手順・制約を明記しています。</div>
</li>

<li style="--rotation: 2deg;">
<div class="feature-title">PRACTICALITY</div>
<div class="feature-description">実際の作業で使えるスキルを厳選しています。</div>
</li>

</ul>

</div>

<div class="info-box">

<p>
このリポジトリの強みは、モジュラー設計と明確なドキュメントにあります。各スキルは独立しており、必要なものだけを選択して使用できます。
</p>

</div>

</div>

---

<!-- data-nav: "08. INSTALLATION" -->
<style scoped>
section {
  background-color: #F5F1E8;
}

h1 {
  font-size: 64px;
  margin-bottom: 32px;
  color: #2C2C2C;
}

pre {
  background-color: #FFFFFF;
  border: 1px solid #D4C4B0;
  border-radius: 2px;
  margin-top: 32px;
  padding: 40px;
  box-shadow: 4px 4px 12px rgba(0, 0, 0, 0.15);
  font-size: 14px;
  color: #2C2C2C;
  transform: rotate(0.5deg);
}

code {
  background: transparent;
  border: none;
  box-shadow: none;
  padding: 0;
}

p {
  font-size: 16px;
  line-height: 2.2;
  margin-top: 24px;
  max-width: 650px;
  color: #4A4A4A;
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
  background-color: #EDE8DC;
}

.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: start;
}

.split-left p {
  font-size: 16px;
  line-height: 2.2;
  margin-bottom: 24px;
  color: #4A4A4A;
}

.split-right ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.split-right li {
  margin-bottom: 24px;
  padding: 24px;
  background-color: #FFFFFF;
  border-radius: 2px;
  box-shadow: 4px 4px 10px rgba(0, 0, 0, 0.15);
  transform: rotate(var(--rotation));
  position: relative;
}

.split-right li::before {
  content: "";
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%) rotate(1deg);
  width: 60px;
  height: 20px;
  background-color: rgba(95, 158, 160, 0.4);
  opacity: 0.7;
}

.split-right li::after {
  content: "•";
  font-size: 16px;
  color: #8B7355;
  margin-right: 0;
}

.split-right li strong {
  font-family: 'Patrick Hand', cursive;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 8px;
  color: #A0522D;
}

h1 {
  font-size: 64px;
  margin-bottom: 32px;
  color: #2C2C2C;
}
</style>

<h1>ROADMAP</h1>

<div class="split">

<div class="split-left">

新しいスキルは専用ディレクトリを作成し、`SKILL.md` に目的・適用条件・手順・制約を明記します。補助資料やスクリプトは必要最小限に限定します。

継続的にスキルを追加・改善していきます。

</div>

<div class="split-right">

<ul>

<li style="--rotation: -1.5deg;">
<strong>新規スキル追加</strong>
専用ディレクトリを作成

</li>

<li style="--rotation: 1deg;">
<strong>ドキュメント整備</strong>
`SKILL.md` に詳細を明記

</li>

<li style="--rotation: -0.5deg;">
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
  background-color: #FDFBF7;
}

.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 64px;
  align-items: start;
  margin-top: 40px;
}

.license-item {
  background-color: #FFFFFF;
  border: none;
  border-radius: 2px;
  padding: 48px;
  box-shadow: 6px 6px 12px rgba(0, 0, 0, 0.2);
  position: relative;
  transform: rotate(var(--rotation));
}

.license-item::before {
  content: "";
  position: absolute;
  top: -10px;
  left: 50%;
  transform: translateX(-50%) rotate(2deg);
  width: 80px;
  height: 24px;
  background-color: rgba(216, 160, 144, 0.6);
  opacity: 0.7;
}

.license-item::after {
  content: "";
  position: absolute;
  top: 50%;
  left: -12px;
  transform: translateY(-50%);
  width: 24px;
  height: 40px;
  border: 3px solid #C0C0C0;
  border-radius: 3px;
}

.license-item strong {
  font-family: 'Patrick Hand', cursive;
  font-weight: 700;
  font-size: 14px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  display: block;
  margin-bottom: 16px;
  color: #5C4033;
}

.license-item p {
  font-size: 15px;
  line-height: 2.0;
  color: #4A4A4A;
  margin: 0;
}

h1 {
  font-size: 64px;
  margin-bottom: 24px;
  color: #2C2C2C;
}
</style>

<h1>LICENSE</h1>

<div class="split">

<div class="license-item" style="--rotation: -1deg;">

<strong>基本ライセンス</strong>
<p>MIT License</p>

</div>

<div class="license-item" style="--rotation: 1.5deg;">

<strong>提供元準拠</strong>
<p>他の方から提供されたSkillは提供元のライセンスに準拠します。</p>

</div>

</div>

---

<!-- data-nav: "11. THANK YOU" -->
<style scoped>
section {
  background-color: #F5F1E8;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

section::before {
  color: #8B7355;
  transform: rotate(-2deg);
}

h1 {
  font-size: 80px;
  font-weight: 700;
  letter-spacing: 0.03em;
  margin-bottom: 24px;
  color: #2C2C2C;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.15);
  transform: rotate(-1deg);
  font-family: 'Amatic SC', 'Patrick Hand', cursive;
}

h1::after {
  content: "";
  display: block;
  width: 200px;
  height: 4px;
  background: #8B7355;
  margin: 16px auto 0;
  border-radius: 2px;
  opacity: 0.5;
}

h2 {
  font-size: 20px;
  font-weight: 400;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #8B7355;
  background-color: rgba(255, 255, 255, 0.8);
  padding: 16px 40px;
  border-radius: 2px;
  border: 1px dashed #D4C4B0;
  transform: rotate(1deg);
  font-family: 'Patrick Hand', cursive;
  box-shadow: 2px 2px 6px rgba(0, 0, 0, 0.1);
}

/* 装飾テープ */
.decorative-tape {
  position: absolute;
  width: 100px;
  height: 28px;
  background-color: rgba(168, 132, 98, 0.5);
  opacity: 0.7;
}

.tape-corner-1 { top: 40px; left: 40px; transform: rotate(-20deg); }
.tape-corner-2 { top: 40px; right: 40px; transform: rotate(15deg); background-color: rgba(107, 142, 35, 0.5); }
.tape-corner-3 { bottom: 40px; left: 40px; transform: rotate(10deg); }
.tape-corner-4 { bottom: 40px; right: 40px; transform: rotate(-15deg); background-color: rgba(95, 158, 160, 0.4); }
</style>

<div class="decorative-tape tape-corner-1"></div>
<div class="decorative-tape tape-corner-2"></div>
<div class="decorative-tape tape-corner-3"></div>
<div class="decorative-tape tape-corner-4"></div>

<h1>TEMPLE OF SKILLS</h1>

<h2>AGENT SKILLS の聖地へようこそ</h2>
