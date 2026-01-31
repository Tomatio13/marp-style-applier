---
name: marp-style-applier
description: Marpスライドデッキにプレゼンテーションデザインスタイルを選択して適用する際に使用するスキルです。
---

# Marp Style Applier

## 概要
ユーザが要望するスタイルを選択し、Marpファイルに適用するようにLLMに指示します。

## ワークフロー

1. スタイルを選択する
以下がサポートしているスタイル一覧です。

| ファイル名 | スタイル | コンセプト |
|-----------|---------|-----------|
| [design_minimal.md](./references/design_minimal.md) | 洗練されたミニマル・ポートフォリオ | プロフェッショナル、建築的、エッジの効いたミニマリズム |
| [design_pop.md](./references/design_pop.md) | ビタミン・ポップ / デジタル・ネオ | "Digital Pop & Academic (デジタル・ポップ × アカデミック) |
| [design_editorial.md](./references/design_editorial.md) | モダン・エディトリアル / ライフスタイル雑誌風 / 温かみと洗練 | Kinfolkスタイルの雑誌のような美学 |
| [design_sports_active.md](./references/design_sports_active.md) | スポーツ / アスレチック / エナジー | 情熱的、スピーディ、力強い、競争心 |
| [design_stone_glass.md](./references/design_stone_glass.md) | ストーン＆グラス・マテリアル / 建築的モダン / 重厚 | 静謐、堅牢、未来的、高級感 |
| [design_oneline_adult_chic.md](./references/design_oneline_adult_chic.md) | ワンライン・ドローイング / 大人シック / ダスティカラー | 知性的、流麗、落ち着き、アーティスティック、洗練 |
| [design_sculpture_pop.md](./references/design_sculpture_pop.md) | 彫刻ポップアート / ヴェイパーウェイヴ / シュルレアリスム・コラージュ | ヴェイパーウェイヴ ＆ ポップアート・シュルレアリスム |

- ユーザがスタイル名を指定した場合は、そのまま使用する。
- ユーザがイメージや雰囲気を説明した場合は、以下の決定キューを使用して最も近いスタイルにマッピングする。
- 2つのスタイルが近い場合は、上位2つを提案し、編集前に選択を求める。

決定キュー（キーワード -> スタイル）:
- Minimal, architectural, professional, grid, negative space -> design_minimal
- Pop, neon, digital, academic, energetic, techy -> design_pop
- Editorial, magazine, lifestyle, warm, refined -> design_editorial
- Sports, athletic, speed, power, competition -> design_sports_active
- Stone, glass, material, architectural modern, heavy, luxury -> design_stone_glass
- One-line drawing, adult chic, dusty colors, artistic, calm -> design_oneline_adult_chic
- Sculpture pop, vaporwave, surreal collage -> design_sculpture_pop

2. 選択した仕様を読み込む
- `references/*.md` 内の対応するファイルを開く。

3. LLMに選択したスタイルを適用するように指示する。

4. LLMに選択したスタイルを適用するように指示した結果を確認する。

## リソース

- `references/*.md`: 詳細なスタイル仕様。
