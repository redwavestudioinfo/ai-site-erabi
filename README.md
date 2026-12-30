# AIサイト選び v3 — 0円アフィリエイト比較メディア

2026-11-22 時点で確認できた公式情報から作った静的な比較サイトです。
ロリポップ！AIホームページ、Wix、Jimdoの条件を紹介します。
**実際の広告成果、アクセス、収益はまだありません。**

## 運用状況（2026-11-22 確認）

- 公開URL: https://ai-site-erabi.com/ （Cloudflare Pages、独自ドメイン。2026-12-30取得・接続。旧URL https://ai-site-erabi.pages.dev/ も表示可）
- サイトのトップページは Google Search Console でインデックス登録済み（ユーザー画面で確認）。サイトマップのGoogleによる読込成功は未確認。
- A8.net「ロリポップ！AIホームページ」素材001を公式発行コードでトップ・比較ページに掲載。PR表記あり。実売上は未確認。
- GitHub Actions: Test static site の最新実行成功。
- Weekly official-source monitor: 初回実行成功。公式5ページをすべてHTTP 200で取得し、比較用の初期フィンガープリントを保存。以後の変化はGitHub Issuesでレビュー対象化。
- Optional weekly AI editorial draft: ワークフローの初回テストは成功。無料Gemini APIキー未設定のため、生成は安全にスキップ（記事は自動公開されない）。
- サイトの運営者問い合わせ窓口は現在準備中。
- GitHub上の監視データをチェックし、異常時のみChatGPT通知する週次タスクも別途設定済み（サイトの自動監視とは独立）。


## 現在の公開状態（2026-11-22）
- 公開サイト： https://ai-site-erabi.pages.dev/
- デザイン：雑誌風・編集メディア型のv3（`docs/design-v3.md`）。グラデーションや架空プレビューを廃止し、比較情報を主役にした。
- A8.net：ロリポップ！AIホームページの承認済みテキスト広告素材001をトップ・比較ページに設置（「PR・広告」明示）。
- 検索：Google Search Consoleの認証タグ・サイトマップを設置。
- 自動化：週次の公式情報監視は初回実行成功。AIによる記事下書きは無料APIキーを登録した場合のみ作成、**自動公開しない**。
- 現状は公開済み。ただし連絡窓口は準備中で、デザイン変更による収益改善は未検証。
- 編集するトップ本文：`data/home-v3.html` → `python scripts/render_pages.py` → `site/index.html`。
- Google/GitHub/A8のアカウント認証情報をリポジトリへコミットしない。

## コンテンツ更新（2026-11-22）
- 「独自ドメインは本当に無料？2年目の更新費用まで考える」：`site/articles/domain-renewal.html`
- 「AIで作ったホームページ、公開後はどう直す？」：`site/articles/edit-after-publish.html`
- 公式サイト掲載のロリポップ！AIホームページ3種デモと、Wix・Jimdoの公式操作/事例ページへトップから誘導。外部画像の無断コピーは行わない。
- 各記事に公式情報への出典リンク、確認日、比較ページへの内部リンクを記載。旧ガイド2ページにも関連リンクを追加。
- `sitemap.xml` は404を除く8ページが対象。`robots.txt` のサイトマップ指定を維持。
- 公式情報の監視対象は5→8ページに拡大。新しい2テーマは `data/editorial-topics.json` の下書きキューに追加。未検証のAI文章は自動公開しない。
- Google Search Consoleで新記事のインデックス状況とサイトマップの取得状況を確認すること。サイトマップを設置しただけで検索登録やアクセスが保証されるわけではない。

## この配布版でできること
- 9つの日本語HTMLページ（トップ／比較／ガイド／無料と有料の違い／ドメイン更新／公開後の編集／運営／個人情報／404）
- 30秒の用途別ツール候補表示（JavaScript、追跡なし）
- 8つの公式情報ページの週1回の変更監視（GitHub Actions）
- 必要ならGemini APIの無料枠で記事の「未検証の下書き」を週1回だけ作成（GitHub Actions artifact保存）
- Cloudflare Pagesの無料プランで公開可能な静的サイト一式
- 内部リンクや未承認の広告URLをチェックするテスト
- `SITE_URL`は本番URLを既定値として使用し、サイトマップ・canonical・robots.txtを生成（他の公開先では環境変数で上書き）

## 0円のための重要ルール
- 有料API・有料プランは**契約しない**。（独自ドメイン ai-site-erabi.com のみ、2026-12-30にユーザー判断で取得済み：Cloudflare Registrar $11.17/年、自動更新オン）
- Geminiを使う場合、**有料課金を紐付けない無料枠のAI Studio APIキー**のみを使う。キー未設定なら処理を停止。
- AI記事は未検証のまま**自動公開しない**。新記事の生成は公開の保証ではない。
- 未承認広告の計測URLを勝手に作らない。利用中の広告リンクはA8.net発行済みの素材ID001のみ。
- サイト上の一部にA8.netの提携済み広告リンクを掲載。広告リンクは「PR・広告」を明示し、通常の公式リンクと区別している。
- サイトは公開済み。記事内容の継続検証と正式な問い合わせ窓口の整備は未完了。

## GitHub／Cloudflare Pagesで公開する手順

### 1. GitHubで新しい空の「Public」リポジトリを作る
1. （実施済み）https://github.com/new にアクセス。
2. Repository name に `ai-site-erabi`、Visibility を `Public` にする。
3. （実施済み）新しいリポジトリを作成。
4. **このフォルダの中身**をGitHubにアップロード。`index.html`ではなく、ルートの`site/`, `scripts/`, `data/`, `.github/`などを含める。
5. Actionsを有効化。リポジトリの`Settings > Actions > General`で必要な権限を確認。

※ChatGPT上でこのリポジトリが作成・アクセス可能になれば、以降のファイル登録はGitHub連携で実行できる場合があります。

### 2. Cloudflare Pagesの無料公開先を作る
1. https://dash.cloudflare.com/ で無料アカウントにログイン。
2. Workers & Pages から Pages を作成し、GitHub連携で `ai-site-erabi` を選ぶ。
3. Framework preset は `None`。
4. Build command は `python scripts/build_site.py`。
5. Build output directory は `dist`。
6. 初回デプロイで `https://＜プロジェクト名＞.pages.dev` の公開URLが発行される。
7. `SITE_URL` の既定値は `https://ai-site-erabi.com`（2026-12-30に独自ドメインへ移行）。別ドメインへ移す場合だけ環境変数で変更する。
8. 問い合わせ窓口は未設定。正式な連絡先（個人情報を不用意に公開しない窓口）を決めたら `CONTACT_URL` で設定する。
9. 実際のサイトを開き、スマートフォン表示とすべてのリンクを確認。

Cloudflare Pagesは無料枠・ビルド上限の範囲で運用。枠を超えそうなら無料運用を停止して見直す。

### 3. GitHub Actionsを有効にする
- `Test static site` はpush時に自動でHTML・リンクを検査する。
- `Weekly official-source monitor` は毎週月曜06:41（日本時間）に公式ページ変更を確認し、`data/last-check.md` と `data/source-state.json` を更新する。
- `Optional weekly AI editorial draft` は毎週水曜07:31（日本時間）に記事の**下書き**を作る（キー未設定の場合は自動スキップ）。
- GitHubの仕様上、公開リポジトリで活動が60日間ないとスケジュールワークフローが無効化される場合がある。

### 4. Geminiの無料APIキーを使う場合（任意）
1. https://aistudio.google.com/ で無料利用可能なプロジェクト・モデルを確認。
2. 課金先を有効にしない。`gemini-3.5-flash-lite` の無料枠が利用可能なことを確認。
3. GitHub repo `Settings > Secrets and variables > Actions` に `GEMINI_API_KEY` を新規登録。
4. 毎週1件の下書きだけ生成。本文はGitHub ActionsのArtifactとして**14日間**保存する。
5. 自動で公開はされず、公式情報で事実を確認してからページへ反映する。

**ChatGPTにAPIキーを貼り付けない。** Geminiの無料枠・対応モデルは変わることがある。

### 5. ASP広告を設置する場合
1. 無料のA8.net（https://www.a8.net/）に本人名義で登録。
2. ロリポップ！AIホームページの案件を探して提携を申請。
3. （実施済み）A8.netが正式に発行する素材001を、通常の公式リンクと**区別して**掲載した。
4. （実施済み）広告ブロックに **PR・広告** を明示し、A8.net発行の `rel="nofollow"` と計測用1×1画像を原文のまま保持する。
5. ASPの広告主条件、自己申込の禁止事項、商標への広告出稿禁止を確認する。
6. ASPの管理画面で成果を確認。APIなどで確実に取得できない売上をシステムが推計して実績扱いしない。

### 6. 継続運用で確認する項目
- 問い合わせ窓口ができたら `CONTACT_URL` に設定すること。
- 運営方針・プライバシー・広告表示を、自分の公開・計測実態に合わせて更新すること。
- 料金・特典を各サービスの公式ページで再確認すること。
- 正式に提携した案件以外の広告URLを載せないこと。

## ローカルでのテスト
```
python scripts/render_pages.py
python -m unittest discover -s tests -v
python scripts/build_site.py
python -m http.server 8000 --directory dist
```
開いたら http://localhost:8000/ で確認できます。

## 仕組みの制約
- GitHubのリポジトリ新規作成／Cloudflareへのログインと連携／ASP本人確認は、外部アカウント側の操作が必要。
- source monitorはHTML文字列の変化を検出するだけ。変化が料金変更かどうかは**人間の判断**が必要。
- 提携審査や収益発生は保証されない。アクセス0・報酬0の可能性もある。
- すべてのサイト運用・AI生成を無人で行いながら、情報の正確性も保証することはできない。

## 参考リンク
- https://lolipop.jp/ai/homepage/
- https://lolipop.jp/ai/homepage/affiliate/
- https://ja.wix.com/blog/2026/09/how-to-use-wix-ai-website-builder
- https://www.jimdo.com/jp/
- https://developers.cloudflare.com/pages/get-started/git-integration/
- https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows
- https://ai.google.dev/gemini-api/docs/pricing