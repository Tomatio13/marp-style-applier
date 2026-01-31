---
marp: true
theme: default
paginate: true
---

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地

---


# INTRODUCTION

個人的に利用している **Agent Skills** を集めているリポジトリです。

再利用可能なスキル群を一元管理し、各スキルは `SKILL.md` を起点に手順・ルール・補助資料を参照します。依頼内容に応じて適切なスキルを選択し、最小限の参照で作業可能です。

---

# PURPOSE

リポジトリの目的は、再利用可能なスキル群を一元管理することです。依頼内容に応じて適切な `SKILL.md` を読み、最小限の参照で作業を進めます。スキルごとの責務を明確化し、保守性を高めます。

独自作成のスキルだけでなく、Codexなどが提供しているSkillも含む包括的なスキル集約を実現します。

04

主要な目的

---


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


# INSTALLATION

このリポジトリを配置し、各スキルの `SKILL.md` を参照できる状態にします。

```bash
# 各スキルは独立しているため、
# 必要なスキルだけを選択して使用可能
```

各スキルは独立しているため、必要なスキルだけを選択して使用可能です。

---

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


# LICENSE

**基本ライセンス**

MIT License

**提供元準拠**

他の方から提供されたSkillは提供元のライセンスに準拠します。

---

# TEMPLE OF SKILLS

## AGENT SKILLS の聖地へようこそ
