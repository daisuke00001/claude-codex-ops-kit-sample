# 無料サンプル：Claude Code＋Codex 実務運用キット

『Claude Code＋Codex 実務運用キット』（BOOTH / Gumroad で販売）の一部を抜粋した無料サンプルです。

本製品の販売ページはこちらです: https://aidea-lab.booth.pm/items/9295676

## 中身

| パス | 内容 |
|---|---|
| `skills/pre-commit-review/` | Skill の実物1種：コミット前レビュー |
| `skills/run-tests-summarize/` | Skill の実物1種：テスト実行と失敗要約 |
| `troubleshooting/troubleshooting-sample.md` | 失敗診断表（全66項目）から15項目を抜粋（Markdown） |
| `troubleshooting/troubleshooting-sample.csv` | 同じ15項目の CSV 版 |

## 使い方
- Skills は、フォルダごとプロジェクトの `.claude/skills/` にコピーすると使えます
- 診断表は、症状から引くための表です。「症状→確認コマンド→対処」の順で使います

## 本製品について
本製品は、このサンプルに加えて次の内容を含むパックです。

- CLAUDE.md / AGENTS.md テンプレート（Python/FastAPI向け・汎用）＋記入済み見本4点
- Skills 全10種（上記2種に、仕様書ドラフト、リファクタ計画、エラーログ解析、PR説明文生成、ドキュメント更新、依存関係チェック、テスト不足の洗い出し、秘密情報の簡易チェック）
- hooks 3系統（危険コマンド遮断、自動フォーマット、型チェック連携）のスクリプト実物と設定
- サブエージェント定義5種、settings.json 3種（個人用 / チーム用 / CI用）
- 失敗診断表 全66項目
- スキル発動テスト集（全10スキル×4ケース＝40ケース）
- 解説ガイド（日本語・英語）

販売ページ: BOOTH のショップ「aidea-lab」（https://aidea-lab.booth.pm/）にて『Claude Code＋Codex 実務運用キット』として販売しています。購入から90日間は、仕様変更に追従した更新版を配布します。

## 利用条件
- ご自身の業務・開発に、個人利用・商用利用を問わず使えます
- 公式の配布ページへのリンクを共有いただくのは問題ありません。ファイルそのものの再アップロード・転売はしないでください
