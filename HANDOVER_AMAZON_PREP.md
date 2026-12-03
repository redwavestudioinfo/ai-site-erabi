# 引き継ぎ書：Amazonアソシエイト申請に向けた記事追加（2026-12-03）

## 目的

Amazonアソシエイトの審査目安（所有サイト・記事10件以上・直近60日以内の更新）を満たすため、既存記事3本に新規記事10本を追加し、公開ページを合計18ページにした。**Amazonアフィリエイトリンクは未申請のため一切入れていない。** 申請は記事が本番公開された後に行うこと。

- 作業ブランチ: `add-articles-amazon-prep`（main から分岐）
- パッチ: `~/workspace/earn_money/affiliate/ai-site-erabi_articles_patch.diff`（`git diff main...HEAD`）
- 検証済み: render → 全12テスト通過 → build で公開18ページ・sitemap に新規13記事URL（既存3＋新規10）を確認

## 追加した記事（10本）

いずれも `data/articles/<slug>.html` のフラグメント形式。公式情報に基づく整理メディアの文体を維持し、実使用レビュー風の表現・順位付け・価格の断定はしていない。各記事末尾に「参照した公式情報」と確認日（2026年12月3日）を記載。参照URLは実在を確認済み（Jimdoサポートのみボット対策で403のため、既存サイトで使用実績のあるJimdo公式URLで代替）。

| slug | タイトル | 狙い |
|---|---|---|
| launch-checklist | AIホームページ、公開ボタンを押す前に確認したいこと | 公開直前の検索需要。editorial-topics の launch_checklist を記事化 |
| first-month | 小さな店舗ホームページ公開後の最初の30日で確認すること | 公開後運用の入口。website_first_month を記事化 |
| work-environment | ホームページの作成・更新が続く作業環境の整え方 | 厚労省ガイドラインに基づく一般論。将来の作業用品カテゴリへの接続点 |
| photo-basics | お店・事務所の写真をスマートフォンで撮る基本 | Apple公式ガイド参照。店舗運営者の実務需要 |
| inquiry-flow | 問い合わせフォームの設置と返信の基本フロー | 個人情報保護委員会の案内を参照した実務記事 |
| seo-basics | 作ったホームページを検索で見つけてもらうための基本設定 | Google公式SEOスターターガイドに基づく |
| analytics-basics | 無料で使えるアクセス解析の見方 | GA4とSearch Consoleの違いを整理 |
| backup-handover | サイトデータのバックアップと担当者への引き継ぎ | ドメイン管理（ムームードメイン）を含む引き継ぎ論点 |
| security-basics | ホームページ運営の安全対策 パスワード管理と二段階認証の基本 | IPA・総務省の公的案内に基づく |
| learning-resources | もっと学びたい人のための情報源の探し方 | 公式ヘルプと書籍の選び方。将来の書籍紹介への接続点 |

## 変更ファイル一覧

- 追加: `data/articles/` に上記10フラグメント、`site/articles/` に生成済み10ページ
- 変更: `scripts/render_pages.py`（既存パターンで生成ブロック10件を追加）
- 変更: `data/editorial-topics.json`（launch_checklist / website_first_month を published＋page設定に変更、新規8件を published で追加。source_ids は data/sources.json の実在IDのみ使用し、対応する登録情報源がない記事は空にした）
- 変更: `data/home-v3.html`（読みものセクションに第2グリッド LAUNCH/06〜STUDY/15 を追加。既存グリッドと必須マーカー、A8リンクには触れていない）
- 変更: `site/index.html`（home-v3 の反映）
- 変更: `tests/test_project.py`（sitemap.txt の期待件数を 8 → 18 に更新。ページ追加に伴う必然の変更で、検証内容自体は変えていない）
- 再生成に伴う差分: `site/` の既存ページ（about/compare/guide/privacy/既存記事）は、コミット済み出力が現行 render_pages.py より古かったため、head 内の theme-color（#123044→#ffffff）と所有権確認タグ、改行位置のみが現行スクリプト出力に同期された。**本文の変更はない。**

変更していないもの: A8.net承認リンク（index/compare に各1つのまま、PR・広告表記も維持）、既存ページ本文、デザイン（CSS/JS）、GitHub Actions ワークフロー、`data/sources.json`。

## 反映手順

### 方法A：ブランチをpushする（推奨）

```bash
git push -u origin add-articles-amazon-prep
# GitHubで main へマージ（PRでも直接マージでも可）
```

### 方法B：パッチを当てる

```bash
git checkout main
git apply ~/workspace/earn_money/affiliate/ai-site-erabi_articles_patch.diff
git add -A && git commit -F - <<'MSG'
記事10本を追加（公開前チェック〜学習リソース）: Amazonアソシエイト申請準備
MSG
git push origin main
```

### 反映後の確認コマンド

```bash
python3 scripts/render_pages.py
python3 -m unittest discover -s tests -v   # 12件すべて ok になること
python3 scripts/build_site.py              # "Built 18 public pages" と表示されること
```

## 注意事項

- **push すると Cloudflare Pages が自動デプロイする。** 公開後は https://ai-site-erabi.pages.dev/articles/launch-checklist など新規URLが開けること、トップの読みもの欄に新規リンクが出ることを目視確認すること。
- **Amazonアソシエイトの申請は、記事が本番公開された後に行う。** 申請時の登録媒体は https://ai-site-erabi.pages.dev/ 。申請前に Search Console で新規ページのインデックス状況を確認しておくとよい。
- 申請が承認されたら、Amazonリンクの差し込み候補は次の場所。各記事の「次に読む」付近か、本文中の一般論に触れた箇所（work-environment の作業環境、learning-resources の書籍の選び方、photo-basics の撮影補助用品など）。差し込む際は運営規約の定型文と景表法のPR明示を必ず併記し、価格はAmazon提供リンク経由の表示に限定すること（手書きの価格断定は禁止）。
- A8.netの承認済み素材（ロリポップ！AIホームページ）は従来どおり index/compare の各1か所のみ。新規記事には広告リンクを入れていない。
- サイトの監視対象（data/sources.json）は変更していないため、週次モニターの対象は従来の8ページのまま。新規記事が参照した Google・IPA 等を監視に加えるかは別途判断すること。
- 完全無料運用の方針は維持。有料サービスは追加していない。
