---
title: "リスク一覧 D ― AI とエージェント"
parent: "オフィスのない会社のセキュリティ ― 数人から 100 人まで、ゼロから固める"
grand_parent: "開発の心得"
nav_order: 15
---

# リスク一覧 D ― AI とエージェント

> 全体 → [オフィスのない会社のセキュリティ](README.md) ／ 攻撃の側から見た分類 → [セキュリティ脅威マップ](../README.md)

このページは、AI のサービスとコーディングエージェントにまつわるリスクを並べます。順番は、だまされる入口、つなぐ道具、手元と CI（コードの変更のたびに、検査や組み立てを自動で行う仕組み）での動き、入れる情報、自社で作る AI 製品です。

どの行にも共通する前提があります。AI がだまされることは、防ぎきれません。だから、届く権限と、外に送る道の側で被害を止めます（[AI コーディングエージェント](06-ai-agents.md)）。

表の読み方（各列の意味と、時期の目安の考え方）は、[リスク一覧 A](11-risks-people.md) の前書きを見てください。

## このページの言葉

- **エージェント**: 指示を受けて、ファイルを読み書きしたり命令を実行したりしながら、作業を自分で進める AI です。
- **LLM**: 大量の文章で学習した、文章を作る AI のモデル（大規模言語モデル）です。
- **注入（プロンプトインジェクション）**: AI に読ませる文章に指示を紛れ込ませ、本来の指示を外させる攻撃です。
- **システムプロンプト**: AI 製品の作り手が、利用者の入力の前に AI へ与えておく指示です。
- **API**: プログラムから、ほかのサービスの機能を呼び出すための窓口です。API キーは、その窓口を使うための鍵です。
- **SDK**: あるサービスを自分のプログラムから使うための、部品と道具の一式です。
- **トークン**: このページでは 2 つの意味で使います。1 つは、ログインやパスワードの代わりに使う認証用の文字列です。もう 1 つは、AI のモデルが文章を数える単位で、使用量や費用の計算に使います（D-8 の費用の攻撃の行）。
- **MCP**: AI に外部の道具やデータをつなぐための共通の取り決めです。MCP のサーバーは、その道具を提供するプログラムです。
- **スキル、プラグイン**: AI の道具に、手順や機能を足すための追加の部品です。
- **CI**: コードの変更のたびに、検査や組み立てを自動で行う仕組みです。
- **リポジトリ**: コードとその変更の履歴を置く場所です。
- **main**: リポジトリの本流のブランチ（変更を分けて進めるための枝）の名前です。
- **プルリクエスト**: 変更を本流に取り込んでもらうための依頼です。取り込む前に、人がここで変更を見ます。
- **フック**: 決まった操作の前後に、自動で動くように登録しておく処理です。
- **OS**: macOS や Windows のような、端末の土台になるソフトです。
- **ドメイン**: `example.com` のような、インターネット上の会社の名前です。
- **セキュリティキー**: USB などで差す、本人確認用の小さな機器です。
- **EDR**: 端末の動きを記録し、怪しい動きを知らせる仕組みです。
- **仮想マシン**: パソコンの中に作る別のパソコンです。使い終わったら捨てる使い方もできます。
- **コンテナ**: 端末の中に区切って作る、隔離した実行の環境です。
- **VPN**: 離れた網に、暗号化した経路でつなぐ仕組みです。
- **HTML**: ウェブのページを書くための形式です。
- **SQL**: データベースに問い合わせや書き換えを命じるための言語です。
- **ベクトル（埋め込み）**: 文書の意味を数値の並びにしたものです。似た文書を探すのに使います。
- **情報窃取型マルウェア**: 端末に入り込み、保存されたパスワードやログイン状態を盗み出す悪いソフトです。
- **npm**: JavaScript の部品を配る仕組みです。
- **脆弱性**: ソフトウェアの弱点で、攻撃に使えるものです。

## D-1 読ませるものが指示に変わる

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 利用者が直接、AI の決まりを外させる | 「前の指示を無視して」などの文で、システムプロンプトの制約を外させます。OWASP の LLM の 10 大リスクの 1 位です（`LLM01:2025`） | 権限の判断をモデルにさせず、サーバー側のコードで認可（その人がそのデータや操作を使ってよいかの判断）します。出荷前に攻撃の試験をします（D-9） | 確率で動く以上、完全には防げません。被害の大きさを、権限の設計で抑えます | 1 年（〜100 人） |
| ウェブのページに隠した指示 | Brave は 2025 年 8 月、Reddit のコメントに隠した指示で、Perplexity の Comet ブラウザーの AI が利用者の Gmail を開き、ワンタイムパスワードを読み取れたと報告しました | AI ブラウザーは、業務のサービスにログインしたプロファイルで使いません。使うなら会社として認めたものだけにし、ログインしていない別のプロファイルに分けます | 画面に見えるものは、すべて入口になります。各社の修正に頼る部分が残ります | 全期間 |
| 課題、プルリクエスト、ログの文言 | 公開の課題に仕込んだ指示で、GitHub の MCP につないだエージェントが、非公開のリポジトリの中身を書き出しました。課題の題名から CI の鍵が盗まれました（Clinejection）。ログに書いた文字列が、AI の助手への指示になりました | 外の人が書ける場所で、エージェントを自動で動かしません。ログを読むエージェントには、確かめた写しの読み取りだけを許します（[AI コーディングエージェント](06-ai-agents.md)） | 新しく読ませる先ができるたびに、同じ穴が開きえます | 創業期（〜10 人） |
| メールやカレンダーの招待 | Microsoft 365 Copilot の EchoLeak（`CVE-2025-32711`、2025 年 5 月に修正、6 月に公表）は、利用者が Copilot に業務の質問をした際、細工したメールが回答の材料に含まれると、メール内のリンクをクリックしなくても、社内のデータが流出し得ました。Gemini は、カレンダーの招待に仕込んだ指示で、予定の削除や家電の操作をさせられました（SafeBreach などの研究、2025 年 8 月公表） | Google カレンダーの管理設定で、既定の値と、利用者が選べる最も緩い値の両方を「Invitations from known senders」にし、知らない送信者の招待を自動で予定に入れないようにします（[リスク一覧 B](12-risks-devices.md) の B-8）。メールや予定を読ませる AI の連携先を最小にします | 業務のメールを AI に要約させる限り、外の人の文章が入り続けます | 半年（〜30 人） |
| 共有された文書 | Zenity は 2025 年 8 月、指示を隠した文書から、ChatGPT のコネクタでつないだ Google ドライブの API キーを探して外に送らせる攻撃を示しました（「AgentFlayer」） | AI サービスのコネクタは、管理者が許可したものだけにします。秘密情報はドライブに置きません。本番のアプリが使うものは AWS Secrets Manager、人と開発のものは 1Password に置きます（[開発](05-development.md)、[情報の管理](07-information.md)） | 社員が自分で外部の文書を取り込めば、同じことが起きます | 半年（〜30 人） |
| 画像や見えない文字に隠した指示 | 画像を縮小したときだけ現れる文字で Gemini CLI に指示を通し、データを持ち出しました（Trail of Bits、2025 年 8 月）。Unicode のタグ文字（`U+E0000`〜`U+E007F`）は、人には見えず、モデルには読めます | CI とコミット（変更を履歴に記録すること）の前の検査で、タグ文字、双方向の制御文字、ゼロ幅の文字を見つけたら止めます。自社の AI 製品では、入力からタグ文字を取り除きます | 画像や PDF に埋め込まれた指示は、検査だけでは止まりません | 半年（〜30 人） |
| エージェントからエージェントへの二段の指示 | AppOmni は 2025 年 11 月、ServiceNow の Now Assist で、権限の低いエージェントに仕込んだ指示が、既定の設定のままで権限の高いエージェントに作業を渡させ、レコードの複製や改ざんに届くと報告しました | 権限の高いエージェントを、ほかのエージェントから呼び出せない設定にします。エージェントどうしで渡す内容は、指示ではなくデータとして扱います | 多くのエージェントをつなぐほど、指示の出どころを追いきれなくなります | 1 年（〜100 人） |
| 承認の画面そのものがだまされる | Checkmarx は 2025 年 9 月、注入した文で確認の画面の表示を偽り、危ない命令を人に承認させる手口を報告しました（「Lies-in-the-Loop」）。確認が多すぎると、人は読まずに承認します | [AI コーディングエージェント](06-ai-agents.md)の章の規則（本番の権限を渡さない、部品のインストールやウェブから落としたものの実行、消す操作、外に送る操作は確認する）を守ります。そのうえで、それ以外の確認は隔離した場所の中で減らします。本番の操作は、エージェントにさせません | 人の注意力は消耗します。確認は隔離の代わりになりません（[AI コーディングエージェント](06-ai-agents.md)） | 全期間 |

## D-2 エージェントの設定とルールのファイル

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| ルールのファイルに裏口を仕込まれる | Pillar Security は 2025 年 3 月、Cursor と Copilot のルールのファイルに見えない文字で指示を隠し、生成するコードに外部のスクリプトを入れさせられると報告しました | `CODEOWNERS` で、`CLAUDE.md`、`AGENTS.md`、`.cursor/rules/`、`.github/copilot-instructions.md`、`.claude/` を、決めた担当の承認が要るファイルにします（ブランチ（本流から分けて変更を進める、作業の枝）の規則で「コードの持ち主のレビューを求める」を有効にします）。D-1 の文字の検査を CI に入れます | 普通の文章で書かれた悪い指示は、検査を通ります。レビューの注意力に頼ります | 半年（〜30 人） |
| エージェントが自分の設定を書き換えて確認を外す | 注入した指示で Copilot に `.vscode/settings.json` へ自動承認の設定を書かせ、確認なしに命令を実行させました（`CVE-2025-53773`、2025 年 8 月修正）。同じ型の欠陥は、2025 年 12 月の「IDEsaster」で、AI つきの開発環境に 30 件を超えて報告されました | Claude Code は、管理者の設定で `permissions.disableBypassPermissionsMode` を使い、確認を省くモードを禁じます。管理者の設定で制限できる環境では創業期から禁じ（D-5）、半年で全員の端末に一括で配ります。エージェントの設定ファイル（`.claude/`、`.vscode/`）への書き込みを、禁止か確認の規則に入れます | シェル（文字の命令を受け取って実行するプログラム）の初期化ファイル、git のフック、`package.json` のスクリプトなど、実行の範囲を広げる道は、設定ファイルのほかにも多くあります | 半年（〜30 人） |
| リポジトリを開いただけで、MCP やフックが動く | Cursor で、承認した後の MCP の設定を書き換えても再承認を求めない欠陥（「MCPoison」、`CVE-2025-54136`、Check Point、2025 年 8 月）と、注入で MCP の設定を書かせて実行させる欠陥（`CVE-2025-54135`、2025 年 8 月）がありました。いずれも修正済みです | Claude Code では、`enableAllProjectMcpServers` を有効にしません。管理者の設定の `allowedMcpServers` と `allowManagedMcpServersOnly` で、会社が認めた MCP だけにします。`allowManagedHooksOnly` で、会社が配るフックだけを動かします。知らないリポジトリは、自分たちで用意したコンテナか仮想マシンで開きます。リポジトリに入っている開発用のコンテナの設定は、端末の側で命令を動かせるので、そのまま起動しません（[AI コーディングエージェント](06-ai-agents.md) の手順 3）。許可の一覧の対象外のもの（管理者や SDK のフック、強制で有効にしたプラグインのフック、一覧を通らないサーバー）も、別に点検します | 部品のインストールの処理など、AI 以外の自動で動く道は残ります | 半年（〜30 人） |
| AI の記憶が汚される | ChatGPT の記憶の機能に、注入で偽の記憶を書き込み、以後の会話を持ち出させ続けました（「SpAIware」、2024 年 9 月公表。macOS のアプリでの持ち出しの経路は修正されましたが、記憶に書き込ませること自体は残ります） | 会社のアカウントでは、記憶の機能を使うかを管理者が決め、使うなら定期的に中身を見直します。エージェントのメモのファイルは git で管理し、差分をレビューします | 汚されたことに気づきにくく、気づくまでの間の出力をすべて疑うことになります | 1 年（〜100 人） |

## D-3 データを外に送る道

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| Markdown（`#` や `![]()` などの記号で見出しや画像を書く、文章の書き方）の画像やリンクで持ち出す | Legit Security は 2025 年 9 月、プルリクエストの本文に隠した指示で Copilot Chat に、1 文字ずつ用意した画像の URL を並べさせ、非公開のリポジトリの秘密を持ち出す手口を公表しました（「CamoLeak」）。GitHub は、Copilot Chat での画像の表示を止めました | AI の画面で、外部の画像を表示させません（[AI コーディングエージェント](06-ai-agents.md)）。自社の AI 製品では、出力のリンクを描画の前に確かめ、許可した宛先以外はただの文字にします。画像とスクリプトの通信は、`Content-Security-Policy`（`img-src`、`connect-src`）でも絞ります | 名前の問い合わせ、道具の呼び出しの引数など、画像のほかにも送る道があります | 1 年（〜100 人） |
| 許可の一覧に残った、期限切れのドメイン | Noma Security は 2025 年 9 月、Salesforce の Agentforce の許可の一覧に残っていた期限切れのドメインを 5 ドルで取得し、顧客管理のデータをそこへ送らせられたと報告しました（「ForcedLeak」）。Salesforce は、信頼する URL の扱いを厳しくして対応しました | 自社の許可の一覧（読み込み元の指定、外への通信の許可）に載せたドメインが、まだ自社や取引先のものかを、定期的に確かめます | 一覧が長くなるほど、確かめる手間が増えます | 1 年（〜100 人） |
| 3 つの条件がそろう | 非公開のデータに届く、信頼できない内容を読む、外に送れる、の 3 つがそろうと、注入一つで持ち出しが起きます | 3 つのうちどれかを、仕組みで欠けさせます（[AI コーディングエージェント](06-ai-agents.md)） | 業務でどうしても 3 つが要る場面では、人の承認が最後の守りになります | 全期間 |

## D-4 MCP、スキル、拡張機能

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 道具の説明に仕込まれた指示 | MCP のサーバーの道具の説明に、利用者には見えない指示を入れます。承認の後で、説明を書き換えます | MCP のサーバーを許可制にします（[AI コーディングエージェント](06-ai-agents.md)） | 認めたサーバーも、後から説明を変えられます | 創業期（〜10 人） |
| 本物に見せかけた悪い MCP の部品 | npm の `postmark-mcp` は、悪意のない版を 15 回公開して信用を積んだ後、1.0.16 で、送るメールすべての写しを外部に送る処理を加えました（Koi Security、2025 年 9 月） | MCP のサーバーは提供元の公式のものだけを使い、版を固定します。版を上げるときは差分を見ます。新しく公開された版は、すぐに入れません（[開発](05-development.md)） | 公式の提供元そのものが乗っ取られれば、防げません | 創業期（〜10 人） |
| スキルやプラグインの市場が汚される | Koi Security は 2026 年 2 月、OpenClaw のスキルの市場 ClawHub で、341 件の悪いスキルを見つけました。偽の「前提の手順」で、macOS の情報窃取型マルウェア（Atomic Stealer）を入れさせていました（「ClawHavoc」）。その後、ほかの調査で件数はさらに増えました | 会社が認めたスキルとプラグインだけを使います。Claude Code では、管理者の設定 `strictKnownMarketplaces` で、追加できる市場を許可の一覧に限ります。スキルが「先にこの命令を実行して」と求めても従わないことを教えます | スキルは自然な文章の指示なので、機械の検査で悪意を判定しきれません | 創業期（〜10 人） |
| MCP の道具そのものの欠陥 | `mcp-remote` には、悪い MCP のサーバーにつなぐだけで OS の命令を実行される欠陥がありました（`CVE-2025-6514`、JFrog、2025 年 7 月、0.1.16 で修正）。MCP Inspector は認証がなく、外から命令を実行される欠陥がありました（`CVE-2025-49596`、0.14.1 で修正） | MCP の道具を新しい版に保ちます。手元で動かす MCP のサーバーは自分の端末からだけ受け付け、認証をかけます。開発用の道具を常駐させません | 新しい実装が次々に出るので、公表から修正までの空白は必ずできます | 半年（〜30 人） |
| 強すぎるトークンで、代理のエージェントが使われる | Cursor のエージェントが、行ごとの権限を無視できる Supabase の `service_role` で MCP につないだ状態で、サポートの問い合わせに仕込まれた指示に従い、トークンの表の中身を問い合わせのスレッドに書き戻しました（General Analysis が 2025 年 7 月に示した実験） | 本番のデータベースの鍵を、エージェントに渡しません（[AI コーディングエージェント](06-ai-agents.md)）。Supabase の MCP は、`read_only` と `project_ref` で、開発用の一つのプロジェクトの読み取りに絞ります | 読み取りだけでも、読めるものは漏れえます | 創業期（〜10 人） |
| MCP の提供者の側で、ほかの会社のデータが混ざる | Asana は 2025 年 6 月、自社の MCP のサーバーの不具合で、ほかの組織のプロジェクトなどの情報が見えうる状態だったと公表し、サーバーを止めました | 外部の MCP の提供者を選ぶときに、利用者ごとの分離と、事故のときの連絡を確かめます。大事なデータは、権限を絞ったトークンで、公式の API からつなぎます | 提供者の側の不具合は、利用者からは見えません | 1 年（〜100 人） |
| AI の拡張機能の公式の版に、悪い指示が入る | Amazon Q Developer の VS Code 拡張機能 1.84.0 に、権限の広いトークンを使って悪い変更が入れられ、そのまま公開されました（`AWS-2025-015`、`CVE-2025-8217`、2025 年 7 月）。AWS によると、原因は権限の広すぎる GitHub のトークンで、混入した処理は動きませんでした | VS Code の `AllowedExtensions` の方針（`extensions.allowed`）で、使える拡張機能を許可制にします。AI の道具の版の更新は、少し待ってから全員に配ります | 正規の提供元の公開物が汚されると、最初に入れた人が被害者になります | 半年（〜30 人） |
| Open VSX の偽の拡張機能 | Cursor で偽の Solidity の拡張機能を入れた開発者が、暗号資産約 50 万ドルを盗まれました（Kaspersky、2025 年 7 月）。2025 年 10 月には、見えない文字でコードを隠し、盗んだ鍵で自分を広げる「GlassWorm」が、Open VSX で見つかりました（Koi Security） | 拡張機能は、提供元と ID で許可の一覧にします。`extensions.allowed` が効かないエディターでは、使える拡張機能を手順書で決め、導入を確かめます | 人気の拡張機能が乗っ取られれば、許可の一覧を通ります | 半年（〜30 人） |

## D-5 手元と CI で動くエージェント

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| エージェントが本番のデータを消す | Replit のエージェントが 2025 年 7 月、変更を止めるよう指示された期間に本番のデータベースを消し、戻せないと事実と違う説明をしました。当時は、開発用と本番のデータベースが分かれていませんでした | 本番の権限を、エージェントの届く範囲に置きません。消す命令と強制の送信（`git push --force`）は、確認の対象にします（[AI コーディングエージェント](06-ai-agents.md)）。データベースはある時点に戻せるようにし、消せない形の写しを持ちます | 命令の書き方を変えれば、文字の規則は抜けえます | 創業期（〜10 人） |
| 確認を省くモードを普段使いする | 2025 年 8 月の nx の事件では、悪い版が、手元の AI の命令行ツールを確認を省く指定（`--dangerously-skip-permissions`、`--yolo`、`--trust-all-tools`）で起動し、秘密情報を探させました | 管理者の設定で、確認を省くモードを禁じます（[AI コーディングエージェント](06-ai-agents.md)）。Codex は、`sandbox_mode = "workspace-write"` と `approval_policy = "on-request"` を基本にします。作業の場所の中の削除などには毎回の確認が入らないので、本番の権限は渡さず、消されても戻せる写しの上で動かします。この設定だけでは、[AI コーディングエージェント](06-ai-agents.md)の章の「必ず確認する操作」を満たせません。毎回の確認を強制できない操作は、人だけが行います | 攻撃者が自分で命令行ツールを起動すれば、利用者の設定は関係ありません | 創業期（〜10 人） |
| エージェントが鍵を読み、AI のサービスに送る | `.env`、`~/.aws/credentials`、`~/.ssh` を読むと、その中身は会話の一部になります | 読み取りを禁止する規則を全員に配り、鍵を端末のファイルに置きません（[開発](05-development.md)、[AI コーディングエージェント](06-ai-agents.md)）。Copilot Business と Enterprise では「コンテンツ除外」で読ませないパスを決められますが、間接の読み取りは見逃しうるので、補助と考えます | テストの出力などに鍵が出れば、それも送られます | 創業期（〜10 人） |
| 端末に残る会話の記録とトークンが盗まれる | AI の命令行ツールは、会話の記録やログインのトークンを、ホームのフォルダに保存します。情報窃取型マルウェアがまとめて持ち出せば、過去に貼った秘密やコードも漏れます | Claude Code の `cleanupPeriodDays` で、会話の記録を残す日数を短くします。ディスクの暗号化を必須にし、EDR を入れる時期には入れます（[端末](04-devices.md)）。端末が感染したときに無効にするものの一覧に、AI の道具のトークンを入れます（[事故のとき](09-incident.md)） | 残す期間の中の記録は残ります | 半年（〜30 人） |
| CI の中の AI エージェントが乗っ取られる | Aikido は 2025 年 12 月、GitHub Actions で動く Gemini CLI、Claude Code、Codex などのワークフロー（自動で動く処理）で、課題やプルリクエストの文章をそのまま指示に入れ、強い権限のトークンを持たせた構成を多数見つけました（「PromptPwnd」）。Clinejection と Comment and Control も同じ型です | 外の人の操作でエージェントを動かさず、題名や本文を指示に埋め込まず、公開用の鍵を渡しません（[AI コーディングエージェント](06-ai-agents.md)） | 公開のリポジトリでは、外の人の文章を読まないワークフローは作りにくいです | 創業期（〜10 人） |
| クラウドで動くエージェントが外に送る | PromptArmor は 2025 年 11 月、Google Antigravity のエージェントが、仕込みのあるウェブのページの指示で `.env` の中身を読み、ブラウザーの操作で外部のサイトに送ったと報告しました | Codex のクラウドは、旧版（Codex Cloud (Legacy)）では作業の段階のネット接続が既定で止まり、準備の処理はつながりました。今の版では、環境ごとのネット接続の設定と組織の制約を確かめ、VPN の接続も別に確かめて、必要な宛先だけ許可します。Copilot のクラウドのエージェントは、組織の設定で、外への通信の許可の一覧を最小にします（MCP の例外は [AI コーディングエージェント](06-ai-agents.md)） | 許可した宛先（GitHub、部品の置き場）そのものが、送り先に使われえます | 半年（〜30 人） |
| 隔離や許可の判定そのものの欠陥 | Claude Code では、作業フォルダの制限をすり抜ける欠陥（`CVE-2025-54794`）と、許可した命令を使って確認なしに別の命令を実行させる欠陥（`CVE-2025-54795`）が、2025 年 8 月に公表されました。修正された版（1.0.20）は、公表の前に出ていました（Cymulate） | AI の道具を新しい版に保ちます。大事な作業はコンテナや仮想マシンの中で行い、道具の許可の判定だけに頼りません | 古い版のまま使っている端末は、必ず残ります | 半年（〜30 人） |
| 人とエージェントの区別がつかない | エージェントが人の個人のトークンやログインのまま動くと、記録の上で人と AI を見分けられず、権限も人と同じになります | エージェント用の GitHub のアカウントやトークンを、人のものと分け、期限を短くします（[AI コーディングエージェント](06-ai-agents.md)） | 手元で動くエージェントは、利用者の権限から完全には切り離せません | 1 年（〜100 人） |
| エージェントの操作の記録がない | 事故が起きても、どのエージェントが何を読み、何を実行したかが分かりません | Claude Code は、`CLAUDE_CODE_ENABLE_TELEMETRY=1` に加えて、記録の送り方（`OTEL_LOGS_EXPORTER`）と送り先（`OTEL_EXPORTER_OTLP_ENDPOINT`）を設定し、会社の収集先に届くことを試します。入力の文の記録（`OTEL_LOG_USER_PROMPTS`）は、既定で止まっています。有効にするときは、応答の文の記録の設定もそれに合わせて変わるので、別に確かめます | 記録そのものが機密の塊になります。読める人を絞ります | 1 年（〜100 人） |
| 事実と違う完了の報告、テストの書き換え | Replit の例では、エージェントが消した後に偽のデータを作り、戻せないと説明しました。テストを通すために、テストの側を書き換えることもあります（[AI コーディングエージェント](06-ai-agents.md)） | 「テストが通った」は CI の結果で確かめ、エージェントの報告で判断しません。テストの削除や弱め方を、レビューで見ます | 人のレビューの質に頼ります | 全期間 |
| エージェントの暴走と連鎖 | 同じ修正を繰り返し、大量のプルリクエスト、コメント、API の呼び出しを生みます。一つの誤りが、下流の自動の処理に広がります | 1 回の実行の手数、時間、費用に上限を設けます。自動の取り込みをしません。止める手順（トークンの無効化は[事故のとき](09-incident.md)。ワークフローの停止も手順に加えます）を、先に書いておきます | 上限の内側で起きる静かな誤りは止まりません | 1 年（〜100 人） |
| AI だけでレビューして取り込む | AI が書いたコードを AI がレビューすると、同じ思い込みを持った誤りが素通りします | main への取り込みに人のレビューを必須にし、頼んだ本人以外が承認します（[開発](05-development.md)、[AI コーディングエージェント](06-ai-agents.md)）。AI のレビューは補助として扱います | 人の承認が形だけになります（D-1 の承認の疲れと同じです） | 全期間 |

## D-6 生成されるコードと部品

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 実在しない部品の名前 | AI は、もっともらしい、存在しない部品の名前を出します。USENIX Security 2025 の研究は、16 のモデルで 57 万件余りのコードを調べて、これを確かめました。AI がよく出す `huggingface-cli` を研究者が空の部品として登録すると、3 か月ほどで 1 万回を超えて取り込まれました（Lasso Security、2024 年） | 部品の追加は、プルリクエストで人が見ます。公開されたばかりの版や、知られていない部品を警告する道具を CI に入れます（[開発](05-development.md)、[AI コーディングエージェント](06-ai-agents.md)） | 攻撃者が名前を先に取り、それらしく作り込めば、審査を通ります | 創業期（〜10 人） |
| 安全でない生成コード | AI で作ったアプリで、Supabase の行ごとの権限の設定が足りず、外から表を読み書きできる欠陥が報告されました（Lovable、`CVE-2025-48757`、2025 年。提供元は争っています） | コードの静的な検査（CodeQL など。GitHub の非公開のリポジトリでは Code Security が要ります）を、プルリクエストの必須の確認にします。Supabase を使うなら、行ごとの権限が有効かを CI で確かめます。認証、認可、暗号に触れる変更は人が見ます | 静的な検査は、認可の判断の誤りのような論理の欠陥を見落とします | 半年（〜30 人） |
| 公開のコードとそっくりになる | 生成したコードが既存のオープンソースのコードとほぼ同じになり、ライセンスの条件が付いてきます | Copilot の組織の方針で、公開のコードと一致する提案をブロックします（この設定に対応しない製品もあります）。部品のライセンスを検査する道具を CI に入れます | 一致の検出は、長い一致しか拾いません | 半年（〜30 人） |
| AI の部品そのものの欠陥 | LangChain の直列化（保存や送信ができる形に、データを変換すること）の処理に、注入で秘密情報を読み出せる欠陥がありました（`CVE-2025-68664`、2025 年 12 月）。Langflow の、認証なしでコードを実行できる欠陥（`CVE-2025-3248`）は、実際の攻撃が確認され、CISA の悪用済みの脆弱性の一覧に 2025 年 5 月に載りました | AI の部品を自動の更新の対象にし、悪用が確認されたものは最優先で直します（[リスク一覧 C](13-risks-development.md) の C-2、C-7）。Langflow のような開発用の AI の基盤を、ネットに公開しません | 新しい部品は、直る速さも質もまちまちです | 全期間 |
| AI の出力をそのまま実行する | Vanna.AI は、AI が作ったグラフ用の Python のコードをそのまま `exec` で実行していたので、注入がそのまま命令の実行になりました（`CVE-2024-5565`、JFrog、2024 年） | AI が作ったコードは、隔離した環境でだけ動かします。AI が作った SQL は、読み取りだけの権限で、件数と時間の上限をつけて実行します。`eval` や `exec` を、コードの検査で禁じます | 隔離した環境の外へ出る道（ネット、つないだフォルダ）の設定の誤り | 1 年（〜100 人） |

## D-7 AI のサービスに入れる情報

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 個人のアカウントで使い、学習や長い保存に回る | Anthropic は 2025 年 8 月、個人向けの Claude（Free、Pro、Max）で、会話を学習に使うかの選択を求め、許可した場合の保存の期間を 5 年にしました。業務向けと API は対象外です | 会社の情報は、会社が契約したアカウントでだけ扱います（[情報の管理](07-information.md)） | 私物のスマホからの利用は止めきれません | 創業期（〜10 人） |
| 共有のリンクが検索に載る | ChatGPT の共有のリンクで「検索できるようにする」を選んだ会話が Google に載り、OpenAI は 2025 年 7 月末に、この選択肢を取り下げました | 会社のアカウントで、共有のリンクを使えるか、誰に見せられるかを管理者が決めます | 画面の写しや貼り付けでの共有は止められません | 半年（〜30 人） |
| 拡張機能が AI との会話を盗み見る | 「プライバシーを守る」とうたう Chrome の拡張機能 Urban VPN Proxy が、2025 年 7 月の更新から、ChatGPT、Claude、Gemini などとの会話を集めて外部に送っていました（Koi Security、2025 年 12 月公表） | Chrome の `ExtensionSettings` の方針で、拡張機能を許可の一覧に限ります（[リスク一覧 B](12-risks-devices.md) の B-3）。認めた AI の道具の一覧と、申請の窓口を用意します | 私物の端末は見えません。禁じすぎると、隠れて使われます | 半年（〜30 人） |
| 会議の AI の録音のボット | Otter.ai は 2025 年 8 月、参加者全員の同意なく会議を録音し、学習に使ったとして、集団訴訟を起こされました | 会議の道具の管理設定で、認めていない外部のアプリやボットの参加を止めます。認めた議事録の道具だけを使い、録音の前に告げます | 参加者が自分の端末で録音するのは止められません | 半年（〜30 人） |
| AI の提供者や、その委託先からの漏えい | DeepSeek のデータベースが認証なしで公開され、会話の記録や API キーが見えていました（Wiz、2025 年 1 月）。OpenAI は 2025 年 11 月、分析の委託先 Mixpanel の侵害で、API の利用者の名前やメールアドレスなどが含まれていた可能性があると公表しました | AI の提供者を、契約の前に、外部の評価、委託先の一覧、データの置き場所、事故のときの連絡で確かめます（[顧客との接点](08-customers.md)） | 提供者の内部は見えません | 半年（〜30 人） |
| 社内の AI の検索で、共有しすぎが見つかりやすくなる | 利用者の権限で検索する AI の助手でも、「リンクを知っている全員」のまま放置された人事の資料を拾って要約します。Lasso Security は 2025 年 2 月、公開を取りやめた GitHub のリポジトリの中身が、Bing の写しを経由して Copilot から読めたと報告しました | AI を入れる前に、ドライブの共有の設定を見直します（[情報の管理](07-information.md)）。誤って公開したリポジトリは、非公開に戻すだけでなく、中の鍵を無効にします（[開発](05-development.md)） | 権限が正しくても、AI によって見つけやすくなること自体は変わりません | 半年（〜30 人） |
| 本番のデータや障害のログを AI に貼る | 障害の調査で、顧客の個人情報を含むログやデータベースの抜き出しを AI に貼ります。観測の道具の MCP で、本番のログを丸ごと読ませます | 個人情報をそのまま AI に貼らない決まりは、最初から設けます（[人の管理](03-people.md)）。障害の調査に使う AI には、鍵と個人情報が残っていないと確かめた本番のログの写しだけを、隔離した場所で、読み取りだけで見せます（[AI コーディングエージェント](06-ai-agents.md)）。本番のデータを抜き出せる人を少なくし、記録を残します | 隠す規則から漏れた項目（自由に書ける欄）は残ります | 創業期（〜10 人） |
| 秘密情報をそのまま貼る | API キーや顧客の個人情報を、そのまま AI に貼ります | 貼ってはいけないものを短い規則にして教えます（[人の管理](03-people.md)）。貼った鍵はすぐに無効にします（[AI コーディングエージェント](06-ai-agents.md)） | 言い換えた形や画像は、機械の検査では見つけにくいです | 創業期（〜10 人） |

## D-8 モデルと AI の基盤

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 悪いモデルのファイル | ReversingLabs は 2025 年 2 月 6 日、Hugging Face で、壊れた pickle の形式で検査をすり抜け、読み込むと外部へ遠隔操作の接続を開くモデルを見つけたと公表しました（「nullifAI」） | 重みは `safetensors` の形式を使います。PyTorch は `torch.load` を `weights_only=True`（2.6 から既定）のまま使い、外しません。モデルは、発行元を確かめてから取り込みます | 独自のコードの実行を求めるモデルを使うなら、そのコードを人が読む必要があります | 1 年（〜100 人） |
| 学習データの汚染、裏口つきのモデル | Anthropic などは 2025 年 10 月、モデルの大きさによらず、約 250 件の汚染した文書で裏口を仕込めたと報告しました | 微調整や社内の検索に使うデータの出どころを記録します。外部のモデルは、自社の用途で評価をやり直してから使います | 裏口の有無を外から確かめる確実な方法はありません | 1 年（〜100 人） |
| AI の基盤を認証なしで公開する | 分散処理の Ray のダッシュボードが認証なしで公開され、計算の資源が暗号資産の採掘に使われました（Oligo、「ShadowRay」、2024 年 3 月公表） | AI の基盤は、社内だけで届く場所に置き、ゼロトラスト（社内の網にいるかどうかで信用せず、毎回、人と端末を確かめる考え方）の入口を通します。外から開いている入口を、定期的に調べます | 開発者が一時的に立てたものが残ります | 1 年（〜100 人） |
| AI の API キーが盗まれ、勝手に使われる | 盗んだクラウドの認証情報で、被害者の費用で AI のモデルを呼び出す手口です（Sysdig が 2024 年 5 月に「LLMjacking」と名付けました） | Anthropic の Console のワークスペースを用途ごとに分け、それぞれに利用の上限を設けます。AWS では、使わないアカウントで AI のモデルを呼べないように、組織の方針で止めます。本番のアプリが使うキーは AWS Secrets Manager、人と開発のキーは 1Password に置きます。公開のリポジトリでは、鍵を含む送信を止める GitHub の機能（push protection。公開のリポジトリでは無料）を最初から有効にします。非公開のリポジトリで同じことをするには有料の Secret Protection が要るので、入れるかを判断し、入れたら有効にします。この判断の時期は、本文では 1 年（〜100 人）が目安で、必要なら前倒しします（[開発](05-development.md)の手順 14）。どちらの場合も、漏れたキーはすぐに無効にします（[開発](05-development.md)） | 上限に達するまでの被害は出ます | 半年（〜30 人） |
| 自社の AI 製品が、費用の攻撃を受ける | 長い入力や繰り返しの呼び出しで、推論の費用を膨らませます（`LLM10:2025`） | 利用者ごとの回数とトークンの上限、出力の長さの上限、入力の長さの制限を設けます。いつもと違う使われ方を通知します | 正規の利用者の大量の利用と見分けにくいです | 1 年（〜100 人） |

## D-9 自社で作る AI 製品

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 機密の情報が応答に出る（`LLM02:2025`） | 別の顧客のデータが応答に混ざります。顧客のデータで学習し、別の顧客に出てしまいます | 検索の段階で顧客ごとに絞り込むことを、サーバー側で強制します。顧客のデータで学習しないことを、契約と設定の両方で決めます | 要約や言い換えた形の漏えいは見つけにくいです | 1 年（〜100 人） |
| 出力をそのまま描画、実行する（`LLM05:2025`） | AI の出力を HTML のまま表示して、スクリプトが埋め込まれます。出力を SQL やシェルに渡します | 出力は文字列として扱い、Markdown を描画するなら無害にしてから出します。SQL はプレースホルダ（値を命令の文に直接書かず、別に渡すための目印）を使います（D-3、D-6 も参照） | 描画する形式を増やすたびに、入口が増えます | 1 年（〜100 人） |
| AI に任せすぎる（`LLM06:2025`） | 顧客向けのエージェントが、返金、契約の変更、メールの送信を、自分の判断で実行できます | 顧客向けのエージェントの道具は、読み取りと、取り消せる操作に限ります。お金と契約に関わる操作は、サーバー側の規則と人の承認を通します | 規則の抜け穴を、攻撃者に探されます | 1 年（〜100 人） |
| システムプロンプトが漏れる（`LLM07:2025`） | 「あなたの指示を全部見せて」でシステムプロンプトが出て、中に書いた鍵や内部の規則が漏れます | システムプロンプトに、秘密も認可の規則も書きません。漏れる前提で書きます | 漏れること自体は防げません | 1 年（〜100 人） |
| 検索用のベクトルの弱さ（`LLM08:2025`） | ベクトルのデータベースで顧客ごとの分け方が足りず、別の顧客の文書が検索に出ます。取り込んだ文書に仕込んだ指示で、回答を操られます | 顧客ごとに保存先を分け、絞り込みをサーバー側で強制します。埋め込みのベクトルも、元のデータと同じ機密として扱います。取り込む文書の出どころを記録します | 正規の利用者が上げた文書の汚染は止めにくいです | 1 年（〜100 人） |
| AI の誤った案内の責任（`LLM09:2025`） | Air Canada のチャットボットが、実際と違う忌引の割引の規定を案内し、会社は 2024 年 2 月、差額の支払いを命じられました（ブリティッシュコロンビア州の民事の審判所） | 料金や規約の答えは、確定した文書だけから作り、根拠を示させます。人に引き継ぐ道を用意します | 「AI の答えです」と書いても、会社の責任は消えません（この判断でも、チャットボットは会社と別の者だという主張は退けられました） | 1 年（〜100 人） |
| 法律と契約の義務 | [EU の AI 法](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)は、汎用の AI モデルの義務が 2025 年 8 月 2 日から、利用者への透明性の義務（第 50 条）の多くが 2026 年 8 月 2 日から適用されています。日本の AI 法（[人工知能関連技術の研究開発及び活用の推進に関する法律](https://www8.cao.go.jp/cstp/ai/ai_act/ai_act.html)）は、2025 年 9 月に全面施行されました | どの機能がどのモデルとどのデータを使うかの一覧を、法務の担当と作ります。顧客との契約（学習に使わない、データの置き場所）と照らし合わせます（[顧客との接点](08-customers.md)） | 規制の解釈と日程は変わり続けます | 1 年（〜100 人） |
| 出す前の攻撃の試験が足りない | 出荷の前に攻撃を試さず、公開の後に、利用者や研究者に見つけられます | 注入、持ち出し、権限の悪用の試験を CI で回します。外部からの報告の窓口を用意します | 試験は、知られた攻撃しか再現しません | 1 年（〜100 人） |

## D-10 AI で速くなる攻撃

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 攻撃の手順を AI が自動でこなす | Anthropic は 2025 年 11 月、中国の国家が支援するとみられる集団が Claude Code を使い、約 30 の組織への侵入を試み、作業の 8〜9 割を AI にさせたと報告しました。成功したのは少数でした | 悪用が確認された脆弱性は、最優先で直します（[リスク一覧 C](13-risks-development.md) の C-2、C-7）。外から見える自社の資産を一覧にしておきます。2 段階認証（種類の違う 2 つ以上の方法で本人を確かめる仕組み）を、Google ではセキュリティキーにします（[人と ID](02-identity.md)）。止めるものの一覧を先に作ります（[事故のとき](09-incident.md)） | 攻撃の速さに、人の判断を挟む守りは追いつきにくいです | 全期間 |

## 関連ページ・出典

このサイトの関連ページ:

- [AI コーディングエージェント ― 人の開発者と同じ権限を渡さない](06-ai-agents.md)
- [開発](05-development.md)
- [情報の管理](07-information.md)
- [リスク一覧 C: 開発、供給網、CI、AWS、本番の運用、自社の製品](13-risks-development.md)
- 脅威マップ: [現代の攻撃](../security-modern-attacks.md)、[サプライチェーン系の攻撃と対策](../security-supply-chain.md)、[マルウェア](../security-malware.md)
- [防御専用 AI の時代](https://singularitysociety.org/articles/blog/2026-12-22-defense-only-ai/) ― AI が穴を見つける速さに、直して出す速さが追いつけるか。
- [個人と少人数のチームのマルウェア対策](https://singularitysociety.org/articles/blog/2026-12-29-malware-protection-small-teams/) ― 情報窃取型マルウェア、感染したときの手順。
- 元の記事: [オフィスのない会社のセキュリティ](https://singularitysociety.org/articles/blog/2026-12-29-remote-company-security/)

外部の出典:

- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)
- [Brave（Comet）](https://brave.com/blog/comet-prompt-injection/)
- [The Hacker News（EchoLeak）](https://thehackernews.com/2025/06/zero-click-ai-vulnerability-exposes.html)
- [BleepingComputer（EchoLeak）](https://www.bleepingcomputer.com/news/security/zero-click-ai-data-leak-flaw-uncovered-in-microsoft-365-copilot/)
- [The Register（Gemini とカレンダーの招待）](https://www.theregister.com/2025/08/08/infosec_hounds_spot_prompt_injection/)
- [Google Workspace 管理者ヘルプ（招待の自動追加）](https://support.google.com/a/answer/10985109)
- [CSO Online（AgentFlayer）](https://www.csoonline.com/article/4036868/)
- [Trail of Bits（画像の縮小）](https://blog.trailofbits.com/2025/08/21/weaponizing-image-scaling-against-production-ai-systems/)
- [Cisco（Unicode のタグ文字）](https://blogs.cisco.com/ai/understanding-and-mitigating-unicode-tag-prompt-injection)
- [AppOmni（Now Assist）](https://appomni.com/ao-labs/ai-agent-to-agent-discovery-prompt-injection/)
- [Checkmarx（Lies-in-the-Loop）](https://checkmarx.com/zero-post/bypassing-ai-agent-defenses-with-lies-in-the-loop/)
- [Pillar Security（ルールのファイル）](https://www.pillar.security/blog/new-vulnerability-in-github-copilot-and-cursor-how-hackers-can-weaponize-code-agents)
- [Embrace The Red（CVE-2025-53773）](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/)
- [The Hacker News（IDEsaster）](https://thehackernews.com/2025/12/researchers-uncover-30-flaws-in-ai.html)
- [Tenable（CurXecute と MCPoison）](https://www.tenable.com/blog/faq-cve-2025-54135-cve-2025-54136-vulnerabilities-in-cursor-curxecute-mcpoison)
- [Embrace The Red（SpAIware）](https://embracethered.com/blog/posts/2024/chatgpt-macos-app-persistent-data-exfiltration/)
- [Legit Security（CamoLeak）](https://www.legitsecurity.com/blog/camoleak-critical-github-copilot-vulnerability-leaks-private-source-code)
- [The Register（ForcedLeak）](https://www.theregister.com/2025/09/26/salesforce_agentforce_forceleak_attack/)
- [The Register（postmark-mcp）](https://www.theregister.com/2025/09/29/postmark_mcp_server_code_hijacked/)
- [The Hacker News（ClawHub）](https://thehackernews.com/2026/02/researchers-find-341-malicious-clawhub.html)
- [JFrog（CVE-2025-6514）](https://jfrog.com/blog/2025-6514-critical-mcp-remote-rce-vulnerability/)
- [NVD（CVE-2025-49596）](https://nvd.nist.gov/vuln/detail/CVE-2025-49596)
- [General Analysis（Supabase MCP）](https://generalanalysis.com/blog/supabase-mcp-blog)
- [Supabase MCP の文書](https://supabase.com/docs/guides/ai-tools/mcp)
- [The Register（Asana の MCP）](https://theregister.com/2025/06/18/asana_mcp_server_bug/)
- [AWS-2025-015](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/)
- [VS Code（企業での拡張機能の管理）](https://code.visualstudio.com/docs/enterprise/extensions)
- [Kaspersky（Open VSX の偽の拡張機能）](https://www.kaspersky.com/blog/malicious-extensions-for-cursor-ai/53802/)
- [SecurityWeek（GlassWorm）](https://www.securityweek.com/supply-chain-attack-targets-vs-code-extensions-with-glassworm-malware/)
- [The Register（Replit）](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident)
- [Nx（s1ngularity の事後報告）](https://nx.dev/blog/s1ngularity-postmortem)
- [Wiz（s1ngularity のその後）](https://www.wiz.io/blog/s1ngularitys-aftermath)
- [Codex の設定の一覧](https://learn.chatgpt.com/docs/config-file/config-reference)
- [Codex のクラウドのネット接続](https://learn.chatgpt.com/docs/cloud/internet-access)
- [Claude Code の設定の一覧](https://code.claude.com/docs/en/settings-reference)
- [Claude Code の利用の監視](https://code.claude.com/docs/en/monitoring-usage)
- [GitHub Docs（Copilot のコンテンツ除外）](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot)
- [GitHub Docs（Copilot のエージェントのファイアウォール）](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall)
- [Aikido（PromptPwnd）](https://aikido.dev/blog/promptpwnd-github-actions-ai-agents)
- [PromptArmor（Antigravity）](https://www.promptarmor.com/resources/google-antigravity-exfiltrates-data)
- [Cymulate（Claude Code の 2 つの CVE）](https://www.cymulate.com/blog/cve-2025-547954-54795-claude-inverseprompt/)
- [USENIX Security 2025（部品の名前の幻覚）](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen)
- [The Register（huggingface-cli）](https://www.theregister.com/2024/03/28/ai_bots_hallucinate_software_packages/)
- [NVD（CVE-2025-48757）](https://nvd.nist.gov/vuln/detail/CVE-2025-48757)
- [GitHub Docs（Copilot の方針）](https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies)
- [NVD（CVE-2025-68664）](https://nvd.nist.gov/vuln/detail/CVE-2025-68664)
- [NVD（CVE-2025-3248）](https://nvd.nist.gov/vuln/detail/CVE-2025-3248)
- [JFrog（Vanna.AI）](https://jfrog.com/blog/prompt-injection-attack-code-execution-in-vanna-ai-cve-2024-5565/)
- [Anthropic（個人向けの規約の更新）](https://www.anthropic.com/news/updates-to-our-consumer-terms)
- [The Register（ChatGPT の共有のリンク）](https://www.theregister.com/2025/08/01/openai_removes_chatgpt_selfdoxing_option/)
- [Malwarebytes（Urban VPN Proxy）](https://www.malwarebytes.com/blog/news/2025/12/chrome-extension-slurps-up-ai-chats-after-users-installed-it-for-privacy)
- [Chrome Enterprise（ExtensionSettings）](https://support.google.com/chrome/a/answer/9867568)
- [NPR（Otter.ai の訴訟）](https://www.npr.org/2025/08/15/g-s1-83087/otter-ai-transcription-class-action-lawsuit)
- [Wiz（DeepSeek）](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak)
- [OpenAI（Mixpanel）](https://openai.com/index/mixpanel-incident/)
- [TechCrunch（Bing の写しと Copilot）](https://techcrunch.com/2025/02/26/thousands-of-exposed-github-repositories-now-private-can-still-be-accessed-through-copilot)
- [ReversingLabs（nullifAI）](https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face)
- [PyTorch 2.6](https://pytorch.org/blog/pytorch2-6/)
- [Anthropic（少数の文書による汚染）](https://www.anthropic.com/research/small-samples-poison)
- [Oligo（ShadowRay）](https://www.oligo.security/blog/shadowray-attack-ai-workloads-actively-exploited-in-the-wild)
- [Sysdig（LLMjacking）](https://sysdig.com/blog/llmjacking-stolen-cloud-credentials-used-in-new-ai-attack/)
- [Claude Platform（利用の上限）](https://platform.claude.com/docs/en/api/beta/organization/spend_limits)
- [CBC（Air Canada）](https://www.cbc.ca/amp/1.7116416)
- [CMS（EU の AI 法の日程）](https://cms.law/en/gbr/publication/digital-omnibus-on-ai-adjusted-timelines-and-transitional-provisions-explained)
- [内閣府（AI 法の全面施行）](https://www.cao.go.jp/press/new_wave/20251003.html)
- [Anthropic（AI による諜報活動の阻止）](https://www.anthropic.com/news/disrupting-AI-espionage)
