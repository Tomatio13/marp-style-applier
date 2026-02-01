<h1 align="center">marp-style-applier</h1>

<p align="center">
<img src="https://img.shields.io/badge/agent-skill-orange" alt="agent skill"/>
<img src="https://img.shields.io/badge/Agent%20Skills-lightgrey" alt="Agent Skills"/>
</p>

Marp スライドデッキにプレゼンテーションデザインスタイルを選択して適用する際に使用するスキルです。

## 収録スタイル
以下の10のスタイルが収録されています。
Marp Style Applier では、ユーザが要望するスタイルを選択し、Marpファイルに適用するようにLLMに指示します。

| スタイル | コンセプト | サンプル | プレビュー |
|---|---|---|---|
| Minimal | 洗練ミニマル / 建築的 | `sample/sample-minimal.md` | `assets/minimal.png` |
| Pop | ビタミン・ポップ / デジタル・ネオ | `sample/sample-pop.md` | `assets/pop.png` |
| Editorial | モダン・エディトリアル | `sample/sample-editorial.md` | `assets/editorial.png` |
| Sports Active | スポーツ / エナジー | `sample/sample-sports-active.md` | `assets/sports-active.png` |
| Stone Glass | ストーン＆グラス / 重厚 | `sample/sample-stone-glass.md` | `assets/stone-glass.png` |
| Oneline Adult Chic | ワンライン / 大人シック | `sample/sample-oneline_adult_chic.md` | `assets/oneline-adult-chic.png` |
| Sculpture Pop | 彫刻ポップ / ヴェイパーウェイヴ | `sample/sample-sculpture-pop.md` | `assets/sculpture-pop.png` |
| Neo Brutalism | ネオ・ブルータリズム / デジタル・ブルータリティ | `sample/sample-neo-brutalism.md` | `assets/neo-brutalism.png` |
| Y2K | Y2K / 2000s / ノスタルジック・フューチャー | `sample/sample-y2k.md` | `assets/y2k.png` |
| Paper Collage | ペーパー / コラージュ / アナログ・ハンドメイド | `sample/sample-paper-collage.md` | `assets/paper-collage.png` |


## インストール
GitHubからCloneした後、利用するコーディングエージェント(Claude, Codex, Cursorなど)のSkillsディレクトリにコピーしてください。

例. Codexの場合
```bash
git clone http://github.com/Tomatio13/marp-style-applier.git
cd marp-style-applier
cp -pr marp-style-applier ~/.codex/skills/marp-style-applier
```

## 使い方
コーディングエージェント内で、MarpスライドのMarkdownファイルに対して、
デザインを適用するように指示してください。

例. Codexの場合
```text
$marp-style-applier @sample.mdに対して、ミニマルスタイルを適用してください。
```

> 注意事項： LLMにデザインを決定させるため、毎回同じデザインが出力されるとは限りません。
> 必要に応じて、プロンプトでデザインを調整してください。

## スタイル仕様
スタイルの詳細仕様は `marp-style-applier/references/` にあります。
用途に合わせて調整してください。

| スタイル                | プレビュー画像                                         | スタイル                | プレビュー画像                                         |
|------------------------|------------------------------------------------------|------------------------|------------------------------------------------------|
| Minimal                | <img src="assets/minimal.png" width=200>             | Sports Active          | <img src="assets/sports-active.png" width=200>       |
| Pop                    | <img src="assets/pop.png" width=200>                 | Stone Glass            | <img src="assets/stone-glass.png" width=200>         |
| Editorial              | <img src="assets/editorial.png" width=200>           | Oneline Adult Chic     | <img src="assets/oneline-adult-chic.png" width=200>  |
| Sculpture Pop          | <img src="assets/sculpture-pop.png" width=200>       | Neo Brutalism         | <img src="assets/neo-brutalism.png" width=200>        |
| Y2K                    | <img src="assets/y2k.png" width=200>                 | Paper Collage         | <img src="assets/paper-collage.png" width=200>       |

## デザインスタイル対応表
各デザインガイドとトレンドスタイルの対応関係は `design_style_mapping.md` を参照してください。

## ライセンス
MITライセンス
