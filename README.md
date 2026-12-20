# Anime Video Direction Skill

AI動画生成（text-to-video / image-to-video）でアニメ風の映像を作るための、演出スキル集です。
スキルとして読み込むだけで、カメラワーク・表情・カット割り・演出・キャラクター再現性の判断基準が揃い、生成のクオリティと安定感が上がります。

A directing skill for AI-generated anime-style video. Load it as a skill and your camera work, expressions, cuts, directing, and character consistency all follow the same professional grammar — regardless of which video model you use.

## Contents

| File | 内容 |
|---|---|
| `SKILL.md` | 本体。10の基本ルール、標準ワークフロー、コピペ用プロンプトブロック、レビューチェックリスト |
| `references/camera-and-battle.md` | カメラ技法（インパクトフレーム、ヒットストップ、金田式タイミング等）、戦闘のビート構成、可読性の原則、失敗モードと対策 |
| `references/expressions.md` | 表情のタイミングとフレーミング、ハイライトの有無が持つ意味、眉と瞼の指定方法 |
| `references/transitions-and-directing.md` | カットとトランジションの「プロンプト向き／編集向き」仕分け、ワンカット内部の遷移、照明・音の視覚化・レイヤー構成 |
| `references/character-consistency.md` | キャラシートの作り方、固定文ブロック、参照機能の仕組みのパターン、同一性を壊す要因ランキング、延長と表情変化の扱い |

## Usage

1. このフォルダごと、使っているエージェントのスキル置き場にコピーする（`SKILL.md` がエントリポイント）。
2. 動画の企画・プロンプト作成・生成結果のレビューの前に読み込ませる。
3. 詳細が必要な場面では、対応する `references/` の章を参照させる。

## Design principles

- **汎用性優先**：特定の作品・キャラクター・ツールに依存しないルールだけを収録。
- **プロンプトでやることと編集でやることを分ける**：モデルが苦手なもの（インパクトフレーム、ディゾルブ、ヒットストップ等）は編集工程に回す。
- **再現性は「覚えさせる」のではなく「毎回渡す」**：参照画像と固定文を全クリップに渡す運用を前提に設計。

## License / 利用条件

使うことは自由です。改変と再配布は禁止しています。詳しくは `LICENSE` を参照してください。
Free to use. Modification and redistribution are not permitted. See `LICENSE` for details.

## Notes

- 参照機能の上限などは使う環境で変わるため、本番前に最新ドキュメントで再確認すること。
- フレーム数や保持時間などの数値は、現場の経験則としての目安であり、業界標準ではない。
