---
title: "開発の心得"
nav_order: 9
has_children: true
---

# 　開発の心得

- [Gitを使った開発について](./git.md)
  - [Git/GitHub 入門（非エンジニア向け）](./git_basics.md) — git init〜commit/push/pull と「ブランチ→PR→マージ」の流れを、非エンジニア向けにイラストと実行結果の例つきで。チーム開発とコンフリクトの解消まで
- [Vibe Coding について](./vibe_coding.md)
  - [Vibe Coding 入門（非エンジニア向け）](./vibe_coding_simple.md)
- [リファクタリング & プロダクト化（Vibe Coding時代の心得）](./refactoring.md) — きれいなコードの原則（テスト可能性/DRY/小ささ/疎結合/条件整理）＋AI時代の追加＋いつやるか、そして「ブラウザだけの試作→プロダクト対応」の実践ロードマップ（テスト→整理→UI/ロジック分離→サーバー移設→TS化→per-userデータ→分離・課金）
- [テストの層とリファクタリング](./testing.md) — 単体／結合（ゴールデンテスト）／E2E（API をまねる・本物につなぐ）／起動して確かめる、の使い分けと「判断は単体で、つながりは E2E で」。絡まったコードを外側から E2E で固定してから切り出す手順、AI への指示文とチェックリストつき（MulmoClaude の Playwright 二本立てが実例）
- [Twitterクローンで学ぶWeb開発入門（Supabase）](./twitter_supabase/README.md) — 認証・データ分離・タイムライン・フォロー・スケールを「Twitterの挙動」から実装まで（完全未経験〜初心者向け、全13章＋付録7）
- [ChatGPTクローンで学ぶ LLMアプリ開発入門](./chatgpt_clone/README.md) — APIキーの守り方・会話の記憶（ステートレス→ログ→要約→メモリ）・REST/SSE・ツール・使用量制限を「ChatGPTの挙動」から実装まで（完全未経験〜初心者向け、全14章＋付録A〜J）
- [自作CLIエージェントで学ぶ AIエージェント開発入門](./cli_agent/README.md) — ツール（道具）・エージェントループ・許可と安全（human-in-the-loop／最小権限）・スキル・コンテキスト／コストを「Claude Codeの挙動」から実装まで。TypeScript＋Anthropic SDKでCLIエージェントを自作（完全未経験〜初心者向け、全15章＋付録A〜G）
- [コンピューティングの選択肢 — オンプレ/IaaS/コンテナ/PaaS/サーバーレス](./compute_options/README.md) — 「アプリをどこで動かすか」を AWS・Firebase・Vercel・Supabase など具体例で総合比較。用途・コスト・セキュリティ・長期メンテ・ベンダーロックイン・ペルソナ別（大企業/中堅/スタートアップ/個人）まで（初心者向け、全12ページ＋早見表/フローチャート/用語辞典）
- [データの置き場所ガイド — RDB/NoSQL/キャッシュ/ストレージ](./data_stores/README.md) — 「データをどこに置くか」を RDB（SQLite/自前/RDS/Aurora）・NoSQL（DynamoDB/MongoDB/Firestore）・キャッシュ（Redis）・オブジェクトストレージ（S3系）で総合比較。データの形×運用の任せ方の2軸、ペルソナ別、選び方フローチャート・早見表・用語辞典つき（初心者向け、全12ページ＋ハブ。compute_options の姉妹編）
- [フロントエンドの作り方 — 素のJS/React/Vue と SPA/SSR/SSG](./frontend/README.md) — 「UIをどう作り・どこで描画するか」を 素のTS/JS・React・Vue・SPA・SSR・SSG・Next.js/Astro（RSC=Reactの一部がバックエンド）まで総合比較。jQueryの歴史、ビルド（Vite）/ホスティング、ペルソナ/用途別、フローチャート・早見表・用語辞典つき（初心者向け、全12ページ＋ハブ。compute_options/data_stores の姉妹編）
- [GitHub ActionsではじめるCI/CD](./github_actions/README.md) — 「安全に・自動で“届ける”」。CI/CDで何が嬉しいか、GitHub Actionsのしくみ（on→jobs→steps/YAML）、実例カタログ（テスト・CodeQL・レビューBot・Dependabot・デプロイ・リリース・cron・通知）、シークレットと安全、マトリクス/キャッシュ/コスト、選び方早見表・用語辞典つき（初心者向け、全8ページ＋ハブ。シリーズ姉妹編）
- [AIハーネス入門 — AIに安全に良い仕事をさせる環境づくり](./harness/README.md) — 「口頭の注意」を「毎回自動で効く環境」に変える。CLAUDE.md の書き方（置き場所の使い分け・網羅的テンプレートつき）、lint とは何かから始める AI 向けガチガチ ESLint 設定（Vue/React + Express、MulmoClaude の実設定ベース、インストール手順つき）、subagent と CI 上の別AIによる cross review（判定マーカー・レビューループ運用）、フックと権限（破りようがない強制力）、Dependabot / CodeQL / CodeRabbit・CI codex レビュー実物解剖・レビュースキル2本の付録まで（実例つき、全4章＋付録3＋ハブ）
- [MCPサーバーを作って学ぶ AIに道具を持たせる入門](./mcp_server/README.md) — 「AIに道具を後付けする共通規格」MCP のサーバーとクライアントを自作。stdio と Streamable HTTP、`console.log` でサーバーが壊れる理由、MCP Inspector とログでの切り分け、パスの封じ込めと DNS リバインディング対策まで。TypeScript で「自分のメモを読める Claude」を作り、第2弾の ChatGPTクローンにも繋ぐ（完全未経験〜初心者向け、全14章＋付録A〜D）
- [エンジニアの法則・名言集（出典つき）](./laws.md) — ソフトウェアエンジニアなら一度は聞いたことがあるはずの法則と言葉を、**一次資料へのリンクつき**で。三大美徳・DRY・Brooks・Conway・Knuth・Postel・Dijkstra・Worse is Better・MINSWAN から、Alan Kay「未来を発明する」・Paul Graham「普通のやつらの上を行け」「スケールしないことをやれ」・Musk の5ステップ・Less is more・Demo or Die・ピクサーやコーチの言葉まで。出典の確かさを ◎○△ で明示し、足りないものは X で募集中
- [UI設計の基礎 — 読まなくても分かる画面の作り方](./ui_design/README.md) — 一貫性・読まなくても分かる・肯定形にそろえる、から、迷わせない・操作させない・失わせないまで、九つの原則を出典つきで。AI に画面を作らせるときの指示文とチェックリストまで。初めての非エンジニア向け、全9章＋付録2＋ハブ、各章に図つき
- [データ設計の基礎 — 何を記録するかを決める](./data_design/README.md) — 画面と質問から逆算して、もの・出来事・ID・つながり・状態・履歴を決める。手元の JSON で始める前提で、値の書き方、保存の関門、図と表で見る方法、点検、移行、消し方、壊れない保存、同時の書き込み、個人情報とバックアップまで。JSON・SQLite・Firestore に共通の考え方を、美容院の予約を題材に。AI に扱わせるときの指示文とチェックリストつき。初めての非エンジニア向け、全21章＋付録3＋ハブ、各章に図つき
- [Product Manageについて](./pm.md)
- [Productについて](./Product.md)
- [セキュリティ（攻撃の入口を知る教育ドキュメント）](./security/README.md)
  - [Webの表側（フロントエンド）のセキュリティを丁寧に](./security/frontend/README.md) — 画面の改ざん（掲示板・レビュー・カード入力画面での具体的な被害つき）・表側に置いた秘密・ソースマップ・XSS・CSRF・クリックジャッキング・ヘッダー（CSP ほか）・外から読み込む部品・Cookie を、非エンジニア向けに図つきで一つずつ
  - [Webの裏側（バックエンド）のセキュリティを丁寧に](./security/backend/README.md) — 認証・認可・余計なデータの受け渡し・窓口ごとの制限・組み合わせのいたずら・インジェクション・ファイル・SSRF・エラーと記録を、非エンジニア向けに図つきで一つずつ
  - [セキュリティはゼロベースで考える](./security/security-zero-base.md) — 持たない・自前で作らない・認証や業者を過信しない・一度きりで終わらせない・システムだけでは守れない。守るものを減らすことから始める考え方

