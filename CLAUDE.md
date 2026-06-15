# CLAUDE.md

このリポジトリで Claude Code を使う際の運用ガイダンス。

## デザイン制作物のルール（重要）

デザインシステムをもとにしたデザイン制作物を生成・レビューするときは、
**必ず** `.claude/skills/` 配下のデザイン系スキルを参照し、その規律を反映すること。
対象となる成果物の例: ブランド/アイデンティティ、エディトリアル/レイアウト、
ポスター、サイネージ/ウェイファインディング、Web ページ、データビジュアライゼーション、
スタイルガイド、キャンペーンクリエイティブなど。

### 成果物の種類とデフォルトで使うスキル

| 成果物 | 優先して読むスキル |
| --- | --- |
| 識別子・ブランドブック・スタイルガイド | `brand-book-generator`, `vignelli-canon-design-system` |
| グリッド/レイアウトの設計・検証 | `muller-brockmann-grid-systems`, `vignelli-canon-design-system` |
| サイネージ・ウェイファインディング・交通系 | `vignelli-canon-design-system`, `nyc-subway-campaign` |
| キャンペーン/広告・ランディング | `nyc-subway-campaign`, `vignelli-canon-design-system` |
| チャート・ダッシュボード・データ可視化 | `nyt-data-viz` |

### 運用方針

1. デザインタスクを受けたら、まず該当スキルの `SKILL.md` を読み、
   その原則・トークン生成スクリプト・検証スクリプトを使う。
2. スキルに同梱のスクリプト（例: `grid_tokens.py`, `verify_grid.js`,
   `vignelli_system.py`, `palette.py` ほか）でトークンを生成し、
   レイアウトやカラー/タイポを検証してから成果物を確定する。
3. 既存のデザインシステム（トークン・コンポーネント・ガイドライン）が
   プロジェクトに存在する場合は、それを正とし、スキルは原則・検証の枠組みとして適用する。
4. 複数スキルが該当する場合は組み合わせて使ってよい。

## インストール済みスキル一覧

`.claude/skills/` 配下（[alexmcdonnell-airtable/hyperagent-public-skills](https://github.com/alexmcdonnell-airtable/hyperagent-public-skills) から導入）:

- `vignelli-canon-design-system` — Vignelli Canon に基づくデザイン規律
- `muller-brockmann-grid-systems` — スイス・グリッドシステム
- `brand-book-generator` — ブランドブック生成
- `nyc-subway-campaign` — 交通系キャンペーン/サイネージ
- `nyt-data-viz` — NYT/Upshot 水準のデータ可視化
- `landscaping-design-and-quote` — 造園デザインと見積
- `briefing-trailer` — ブリーフィング動画
- `claymation-explainer` — クレイメーション解説動画
- `claymation-podcast-clips` — クレイメーション ポッドキャストクリップ
- `veo-hyperframes` — Veo + Hyperframes 動画生成
- `business-simulation-operator-method` — ビジネスシミュレーション
- `airtable-kanban-work-tracker` — Airtable カンバン作業トラッカー

## 別環境での再現

スキルはリポジトリの `.claude/skills/` にバージョン管理されているため、
このリポジトリをルートとして Claude Code を起動すれば自動で利用可能。
