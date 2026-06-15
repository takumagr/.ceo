# .ceo

Claude for Financial Services プラグインを導入した設定リポジトリ。

## 導入済みプラグイン

[anthropics/financial-services](https://github.com/anthropics/financial-services) マーケットプレイス
（`claude-for-financial-services`）から以下を有効化しています。設定は
[`.claude/settings.json`](.claude/settings.json) にバージョン管理されています。

### コア
- `financial-analysis` — DCF / comps / LBO / 3-statement モデル + データコネクタ群
  （`/comps`, `/dcf`, `/lbo`, `/3-statement-model`, `/debug-model` など）

### 業種バンドル
- `investment-banking` — CIM・ティーザー・マージャーモデル・ディール管理
- `equity-research` — 決算ノート・カバレッジ開始・テーゼ管理
- `private-equity` — ソーシング・スクリーニング・IC メモ・ポートフォリオ監視
- `wealth-management` — クライアントレビュー・FP・リバランス
- `fund-admin` — GL 照合・アクルーアル・NAV 突合
- `operations` — KYC 文書パース・ルールグリッド評価

### 個別エージェント
- `pitch-agent` — comps/precedents/LBO からブランド付きピッチデッキまで
- `market-researcher` — セクター/テーマの業界概観・競合分析
- `earnings-reviewer` — 決算コール/開示からモデル更新・ノートドラフト
- `meeting-prep-agent` — クライアント面談前のブリーフィングパック
- `model-builder` — DCF/LBO/3-statement/comps を Excel 上で構築
- `gl-reconciler` — 差異検出・根本原因トレース・承認ルーティング
- `kyc-screener` — オンボーディング文書パース・ルールエンジン
- `valuation-reviewer` — GP パッケージ取込・バリュエーション・LP レポート
- `month-end-closer` — アクルーアル・ロールフォワード・差異コメント
- `statement-auditor` — 配布前の LP ステートメント監査

> パートナー製（lseg, sp-global）および Microsoft 365 インストーラーは未導入です。

## 別環境での再現

```bash
claude plugin marketplace add anthropics/financial-services
claude plugin install financial-analysis@claude-for-financial-services
# 以降、上記の各プラグインを同様に install
```

`.claude/settings.json` がリポジトリに含まれているため、このリポジトリをルートとして
Claude Code を利用すれば上記プラグインが自動的に既知・有効化されます。

## 免責

本リポジトリおよび各プラグインは投資・法務・税務・会計の助言を構成しません。生成物は
有資格の専門家によるレビューを前提としたドラフトです。
