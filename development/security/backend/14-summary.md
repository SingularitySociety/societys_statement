---
title: "まとめと出典 — Webの裏側（バックエンド）のセキュリティ"
parent: "Webの裏側（バックエンド）のセキュリティを丁寧に"
grand_parent: "開発の心得"
nav_order: 15
---

# まとめと出典

> Webの裏側（バックエンド）のセキュリティを丁寧に ／ [目次](README.md)

## 全部の章は、二つの原則の言い換え

| 章 | 届いたものを疑う | 判断は裏側で毎回 |
|---|---|---|
| 第1章 認証 | 名乗った名前と合言葉を、そのまま信じない | 頼みごとのたびに入館証を確かめる |
| 第2章 認可 | 「1002 を見せて」を、そのまま信じない | 持ち主かどうかを、窓口ごとに確かめる |
| 第3章 返す・受け取る | 届いた `role` や `price` を信じない | 返す項目・受け取る項目を裏側が決める |
| 第4章 作り置き | 「同じ住所なら同じ答え」を信じない | 人によって変わる答えは作り置きさせない |
| 第5章 上限 | 「何回でも・何件でも」の頼みを信じない | 回数・量・お金の上限を裏側が決める |
| 第6章 組み合わせ | 「支払いは済んだ」「数量は-1」を信じない | 状態と順番と値の範囲を裏側が確かめる |
| 第7章 インジェクション | 入力の文字を命令として読まない | 命令文と値を分けて渡す |
| 第8章 ファイル | 受け取ったファイル名を場所として使わない | 名前を裏側が付け直す |
| 第9章 外を取りに行く | 指定された住所をそのまま信じない | 行き先を許可リストで決める |
| 第10章 エラーと記録 | （攻撃する人も画面を読む） | 中身は裏側の記録に、伏せて残す |
| 第11章 AIへの指示 | 記録やメールの中の文を、AIへの指示として信じない | AIに持たせる力を絞り、重要な操作は人が確かめる |
| 第12章 門番（WAF） | 典型的な攻撃の形を、入口で止める | 門番は保険。判断は中の守りで |
| 第13章 部品（サプライチェーン） | 出たばかりの版や、AIが挙げた部品の名前を信じない | 部品を絞り、版を固定し、入れるときに動かさない |

## チェックリスト

### 認証

- [ ] パスワードはパスワード専用の方式（`bcrypt` / `scrypt` / `Argon2` など）で、元に戻せない形でしまっている
- [ ] ログインの失敗が続くと、遅くなる・止まる
- [ ] 管理者には多要素認証を必須にしている
- [ ] パスキーを選べるようにし、SMS の数字は最後の手段にしている
- [ ] 通知で承認する方式は、数字の入力や回数の制限で、連打による誤承認を防いでいる
- [ ] 多要素認証の予備のコードやサポートでの解除が、正面と同じくらい固い
- [ ] 送金・連絡先の変更・多要素認証の解除の前に、もう一度本人に確かめている
- [ ] Cookie に利用者の番号をそのまま書いて、それで誰かを決めていない
- [ ] 入館証は推測できない長さで、期限があり、ログアウトとパスワードの変更で無効になる
- [ ] ログインと再設定で、会員かどうかが分からない言い方にしている
- [ ] 再設定のリンクは一度きりで、期限が短い

### 認可

- [ ] 全部の窓口（見る・作る・書き換える・消す）で、「この人がこのデータを扱ってよいか」を裏側で確かめている
- [ ] 確かめを一か所にまとめ、書き忘れた窓口は通らない形にしている
- [ ] 管理者の機能の窓口で、管理者かどうかを確かめている
- [ ] アカウントを二つ作って、相手のデータの番号で試した

### 返す・受け取る

- [ ] 窓口が返す項目を、窓口ごとに書き出している（全部返して画面で隠していない）
- [ ] 窓口が受け取る項目を決め、`role` や `price` のような項目を利用者から受け取らない
- [ ] 値段や合計は裏側が計算している

### 作り置き

- [ ] 人によって変わる答え（マイページなど）に `Cache-Control: private` か `no-store` を付けている
- [ ] 途中の配達所の作り置きは、公開してよい住所だけの許可リストにしている
- [ ] 裏側の作り置きの名前に、利用者を含めている
- [ ] 二人で順にログインして同じ住所を開き、前の人の情報が出ないことを確かめた

### 上限

- [ ] 窓口ごとに回数の上限がある（ログイン・確認の数字・再設定は特にきびしく）
- [ ] 一覧の件数と、受け取るファイルの大きさに上限がある
- [ ] SMS・メール・AI など、お金のかかる外のサービスに、使える額の上限と通知を設定している

### 組み合わせ

- [ ] 注文などの状態を裏側が持ち、順番を飛ばせない
- [ ] 数量や額のありえない値（マイナス・0・小数）を断る
- [ ] 「確かめて引く」を一度に行い、同時に押しても二重に引けない
- [ ] 「1回だけ」の決まりを、裏側の記録で守っている

### インジェクション・ファイル・外へのアクセス

- [ ] 倉庫への命令は、命令文と値を分けて渡している（文字としてつないでいない）
- [ ] サーバーへの命令に、利用者の入力をつないでいない
- [ ] 受け取ったファイルの名前を、裏側が付け直している
- [ ] 外を取りに行く機能は、行き先を許可リストで決めている

### エラーと記録

- [ ] 画面には短いお詫びと問い合わせ番号だけを出している
- [ ] 記録にパスワード・カードの番号・入館証・鍵を書いていない
- [ ] ふだんと違う動き（大量の失敗、大量の送信）に気づく仕組みがある

### AIへの指示（プロンプトインジェクション）

- [ ] AIに読ませているもののうち、外の人が書ける欄（問い合わせ、メール、記録の `User-Agent` など）を一覧にしている
- [ ] 外の人が書いた文字を読むAIに、「社内の秘密に触れる」と「外へ送る」を同時に持たせていない
- [ ] AIに渡す道具と権限は、その仕事に要るものだけにしている
- [ ] 返金・権限の変更・外へのメールなどは、人が確かめてから実行している
- [ ] AIの答えを、そのまま倉庫への命令・サーバーへの命令・画面の部品にしていない

### 門番（WAF）

- [ ] 公開しているサービスの手前に WAF を置き、提供元のルールの一覧を使っている
- [ ] 最初は記録だけで動かして誤検知を確かめてから、止める設定にした
- [ ] サーバーには、門番を通った頼みごとしか届かない

### 部品（サプライチェーン）

- [ ] 数行で書ける処理のために、部品を入れていない
- [ ] AIが挙げた部品の名前は、実在と評判を確かめてから入れている
- [ ] 出たばかりの版をすぐ入れない設定（クールダウン）がある。弱点の修正は、注意報で確かめて早めに入れる決まりがある
- [ ] ロックファイルを保存し、CI と本番は一覧どおりにだけ入れている
- [ ] 部品を入れたときの処理を、既定では動かさない設定にしている
- [ ] 作る人の手元と CI に、強い鍵を置きっぱなしにしていない

## AI に作らせるときに頼む指示文の例

AI に裏側を作らせるときは、最初にこう伝えておくと、この文章の穴の多くを避けられます。作った後の点検にも使えます。

```text
このサービスの裏側（サーバー側）を作るときは、次を守ってください。

- 画面から届いた値はすべて信用せず、サーバー側で確かめてください。
- すべての API で、ログインしているかに加えて、「この人がこのデータを読み書きしてよいか」を
  サーバー側で確かめてください。確かめは一か所の関数にまとめ、すべての API がそこを通るようにしてください。
- API が返す項目と受け取る項目は、API ごとに許可リストで決めてください。
  role・price・points・owner_id のような項目は利用者から受け取らないでください。
- 値段や合計はサーバー側で計算してください。
- データベースへの命令は、必ずプレースホルダ（値を分けて渡す書き方）か ORM で書き、
  文字列の連結で組み立てないでください。
- パスワードは bcrypt か Argon2 で保存してください。
- ログインには多要素認証を用意し、パスキー（WebAuthn）を選べるようにしてください。SMS の OTP は最後の手段にしてください。
  送金・連絡先変更・MFA 解除などの重要操作の前には再認証を求めてください。
- ログイン状態は、推測できないセッションIDを Cookie（HttpOnly・Secure・SameSite 付き）に入れて
  サーバー側で引いてください。Cookie に uid などの利用者の番号をそのまま入れて、それで利用者を判定しないでください。
- ログイン・パスワード再設定・SMS 送信・メール送信・AI 呼び出しの API には回数の上限を付けてください。
  一覧の API には件数の上限を付けてください。
- ポイントや在庫を減らす処理は、同時に呼ばれても二重に減らないように、トランザクションか
  一つの更新文で行ってください。
- ログインが必要な API の答えには Cache-Control: no-store（少なくとも private）を付け、
  CDN や共有のキャッシュに入れないでください。
- エラーの画面には詳しい内容を出さず、ログにはパスワード・カード番号・トークンを書かないでください。
- AI を組み込む場合、ユーザーの入力・メール・ログ・外部の文書など外から来た文字はすべて信用できない材料として扱い、
  その AI に「社内の秘密へのアクセス」と「外部への送信」を同時に持たせないでください。
  AI に渡すツールと権限は最小にし、返金・権限変更・外部へのメール送信などは人の承認を挟んでください。
  AI の出力をそのまま SQL・シェルコマンド・HTML に使わないでください。
- 数行で書ける処理のためにパッケージを追加せず、自分で書いてください。パッケージを追加するときは、
  実在するか・メンテされているか・依存がいくつ増えるかを確認し、理由を報告してください。
- ロックファイルをコミットし、CI と本番では npm ci / yarn install --immutable などロックファイルどおりにだけ入れてください。
  パッケージのインストールスクリプトは既定で動かさない設定にし、公開から数日たった版だけを入れる設定（クールダウン）を入れてください。

作り終えたら、上の項目ごとに、守れているか・どのファイルのどこで守っているかを一覧にして報告してください。
また、ユーザーを二人作り、片方がもう片方のデータを読む・書き換える・消すことができないことを確かめるテストを書いてください。
```

## 出典

- OWASP（Web の安全を研究する国際的な非営利の団体）「API Security Top 10 2023」 — 窓口（API）に多い穴の上位10。他人のデータの番号を変える穴（[第2章](02-authorization.md)）、返しすぎ・受け取りすぎ（[第3章](03-overexposure.md)）、上限のなさ（[第5章](05-limits.md)）、決まりごとの穴（[第6章](06-business-logic.md)）、外を取りに行かせる攻撃（[第9章](09-ssrf.md)）が並ぶ。<https://owasp.org/API-Security/editions/2023/en/0x11-t10/>
- OWASP「Top 10」 — Webのアプリに多い穴の上位10。権限の確かめの抜け、インジェクションなど。<https://owasp.org/www-project-top-ten/>、2025年版 <https://owasp.org/Top10/2025/>
- 情報処理推進機構（IPA）「安全なウェブサイトの作り方」 — 日本語で読める、Webのアプリの作り方の手引き。SQL インジェクション、コマンドの実行、ファイルの場所、認証や権限の確かめなどを扱う。<https://www.ipa.go.jp/security/vuln/websecurity/about.html>
- OWASP Cheat Sheet Series（英語。作る人向けの手引き集）
  - 認証 — 失敗の言い方をそろえる、失敗が続いたら止める、多要素認証。<https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html>
  - パスワードの保存 — パスワード専用の、わざと時間のかかる方式（`Argon2`、`scrypt`、`bcrypt` など）を使う。<https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
  - 多要素認証 — 確かめ方ごとの強さと弱さ、戻り道の固め方。<https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html>
  - 入館証（セッション）の管理 — 推測できない長さ、期限、ログアウトでの無効化。<https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html>
  - 認可 — 最初は全部だめから始める、頼みごとのたびに確かめる。<https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html>
  - 一括代入 — 受け取る項目を許可リストで決める。<https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html>
  - 決まりごとの穴 — 手順の飛ばし、同時押し、ありえない値。<https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html>
  - SQL インジェクションの防ぎ方 — 命令文と値を分けて渡すのが第一の守り。<https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>
  - コマンドインジェクションの防ぎ方 — サーバーへの命令を使わずに済ませる、使うなら値を分けて渡す。<https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html>
  - ファイルの受け取り — 種類と大きさの確かめ、名前の付け直し、置き場の分離。<https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html>
  - 外を取りに行かせる攻撃の防ぎ方 — 行き先の許可リスト、内側の住所の拒否。<https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html>
  - エラーの扱い — 利用者には詳しい中身を見せない。<https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html>
  - 記録（ログ） — 残すもの・書いてはいけないもの。<https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html>
- 米国国立標準技術研究所（NIST）「SP 800-63B-4」 — 認証の手引き。SMS や電話を使う確かめ方を「制限付き」とし、偽のサイトに強い確かめ方を選べるようにすることを求める（[第1章](01-authentication.md)）。<https://pages.nist.gov/800-63-4/sp800-63b.html>
- MDN Web Docs「パスキー」 — 鍵がサイトの住所と結び付く仕組み（[第1章](01-authentication.md)）。<https://developer.mozilla.org/ja/docs/Web/Security/Authentication/Passkeys>
- MDN Web Docs（ブラウザを作る団体などが書く、Web の技術の解説サイト）「Cache-Control」 — 作り置きの扱いの指示。`private` は利用者のブラウザだけに作り置きを許し、`no-store` はどこにも作り置きさせない。<https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Cache-Control>、作り置きの全体像は「HTTP キャッシュ」<https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/Caching>
- OWASP「Top 10 for LLM Applications」の LLM01「Prompt Injection」 — AIへの指示の紛れ込みの説明と守り方（[第11章](11-prompt-injection.md)）。<https://genai.owasp.org/llmrisk/llm01-prompt-injection/>、作る人向けの手引き <https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html>
- LevelBlue（Trustwave SpiderLabs）「Rogue AI Agents In Your SOCs and SIEMs – Indirect Prompt Injection via Log Files」（2025年） — 記録の `User-Agent` 欄に書いた指示で、記録を分析するAIの報告を変えた実験（[第11章](11-prompt-injection.md)）。<https://www.levelblue.com/blogs/spiderlabs-blog/rogue-ai-agents-in-your-socs-and-siems-indirect-prompt-injection-via-log-files>
- 「EchoLeak: The First Real-World Zero-Click Prompt Injection Exploit in a Production LLM System」（2025年） — メール一通で Microsoft 365 Copilot から情報を持ち出せた穴（CVE-2025-32711）の論文（[第11章](11-prompt-injection.md)）。<https://arxiv.org/abs/2509.10540>
- Invariant Labs「GitHub MCP Exploited: Accessing private repositories via MCP」（2025年） — 公開の作業依頼に仕込んだ指示で、非公開の置き場の中身が漏れた例（[第11章](11-prompt-injection.md)）。<https://invariantlabs.ai/blog/mcp-github-vulnerability>
- Simon Willison「The lethal trifecta for AI agents」（2025年） — 秘密に触れる・外の文字を読む・外へ送る、の三つがそろう危険（[第11章](11-prompt-injection.md)）。<https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/>
- 部品（サプライチェーン）（[第13章](13-supply-chain.md)）
  - CISA「Widespread Supply Chain Compromise Impacting npm Ecosystem」（2025年9月） — 自分で広がる仕掛け（Shai-Hulud）の注意喚起。<https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem>
  - Elastic Security Labs「Shai-Hulud strikes again: CHAINDROP worm hits 400+ npm packages」（2026年8月）。<https://www.elastic.co/security-labs/threat-command/shai-hulud-chaindrop-npm-supply-chain>
  - Socket「Slopsquatting」 — AIが挙げる架空の部品名を悪用する手口。<https://socket.dev/blog/slopsquatting-how-ai-hallucinations-are-fueling-a-new-class-of-supply-chain-attacks>
  - クールダウンの設定：npm `min-release-age` <https://docs.npmjs.com/cli/v11/using-npm/config>、pnpm `minimumReleaseAge` <https://pnpm.io/settings>、Yarn `npmMinimalAgeGate`・`enableScripts` <https://yarnpkg.com/configuration/yarnrc>、Dependabot `cooldown`（ふだんの更新だけに効き、弱点の修正には効かない） <https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference>
- WAF（[第12章](12-waf.md)）
  - OWASP「Virtual Patching Cheat Sheet」 — 弱点を直すまでの間、入口で止めて時間を稼ぐ考え方。<https://cheatsheetseries.owasp.org/cheatsheets/Virtual_Patching_Cheat_Sheet.html>
  - OWASP Core Rule Set — 多くの WAF で使える、攻撃の形の一覧。<https://coreruleset.org/>
  - AWS WAF「AWS Managed Rules」と「ルールのアクション」（`Count` で止めずに記録する）。<https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups.html>、<https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-action.html>
  - Cloudflare「WAF Managed Rules」。<https://developers.cloudflare.com/waf/managed-rules/>
- OWASP「Path Traversal」 — `../` で置き場の外のファイルに届く攻撃の説明。<https://owasp.org/www-community/attacks/Path_Traversal>

この文章の実行結果（[第6章](06-business-logic.md)・[第7章](07-injection.md)・[第8章](08-files.md)）は、Node.js 26 で手元で動かして得たものです。

---

← 前の章：[第13章 使っている部品が汚染される（サプライチェーン）](13-supply-chain.md) ／ [目次へ](README.md)
