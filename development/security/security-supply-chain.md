---
title: "サプライチェーン系の攻撃と対策"
parent: "セキュリティ脅威マップ"
grand_parent: "開発の心得"
nav_order: 12
---

# サプライチェーン系の攻撃と対策

> 攻撃視点の分類 → [セキュリティ脅威マップ](README.md) ／ 横断「取引先と内部の人（どのエリアにもまたがる）」

**サプライチェーン攻撃**とは、狙った組織を直接攻めずに、その組織が信頼して取り込んでいる「上流」を汚す攻撃です。上流とは、ソフトウェアの部品（オープンソースのライブラリ）、配布される更新、開発の自動化の仕組み（CI/CD）、つないでいる SaaS（ネット越しに使う業務サービス）や外部のアプリ、そして取引先や委託先のことです。上流が一度汚れると、汚れたものは正規の流通経路に乗って、汚染された版を取り込んだ多くの利用者に広がり得ます。利用者から見れば「いつもの提供元の、いつもの更新」なので、疑う手がかりがほとんどありません。

IPA（情報処理推進機構）の「情報セキュリティ10大脅威 2026」でも、組織向けの 2 位は「サプライチェーンや委託先を狙った攻撃」で、2019 年から 8 年連続で選ばれています。

> **このページの読み方** — 「全員がやること」は、ソフトを入れる人、外部サービスをつなぐ人、取引先とやりとりする人の全員に関わる基礎です。「技術担当がやること」は、開発者、CI/CD やクラウドの運用担当、調達や委託先管理の担当に向けた設定と仕組みです。

## 1. このジャンルの攻撃とは

現代のアプリは、自分で書いたコードに加えて、他人が書いた多くの部品を取り込んで作られています。npm（JavaScript）や PyPI（Python）のような公開の部品置き場（レジストリ）から部品を取り込み、その部品がさらに別の部品を取り込みます。会社の業務も、Google Workspace や Salesforce のような SaaS に、さらに別のアプリを連携させて回っています。

この構造には、攻撃者にとって都合のよい性質が 3 つあります。

1. **信頼が自動で引き継がれる** — 開発者は部品の中身を毎回読みません。CI（コードを変えるたびに自動で動くビルドと検査の仕組み）は、ロックファイル（入れる版を固定した記録）にある版を、毎回そのまま入れて実行します。SaaS の連携アプリは、一度許可されると OAuth トークン（パスワードの代わりに発行される、期限付きの「合鍵」）で、人の操作なしにデータを読めます。更新用の通行証も発行されている場合は、その有効な間、パスワードを変えても合鍵を再取得できることがあります。
2. **1 か所の汚染が、多くの利用者に広がり得る** — 人気の部品やアプリを 1 つ乗っ取れば、汚染された版を取り込んだ多くの組織に、悪いコードが届き得ます。
3. **インストールそのものがコードの実行になる** — npm の部品は、入れるときに動く `preinstall` や `postinstall` という命令を持てます。npm 11 までは、これが既定で自動的に動きます。2026 年 7 月の npm 12 からは、`npm approve-scripts` で許可した部品の命令だけが動く既定になりましたが、古い版の npm や、許可した部品では動きます。そのときは、部品を「使う」前に、入れた時点で、開発者の端末や CI の中で攻撃者のコードが動きます。

開発者の端末と CI に、クラウドの鍵、GitHub のトークン、部品を公開するための鍵が置かれている場合、ここで動いたコードは、それらを盗んで次の攻撃に使うおそれがあります。下の実例の Shai-Hulud も、この流れです。

## 2. 主な手口

| 手口 | 仕組み |
|---|---|
| **保守者のアカウント乗っ取り** | 人気の部品の作者（保守者）を、偽の公式メールなどでだまして npm のアカウントや公開用のトークンを奪い、悪いコードを足した版を正規の名前で公開します |
| **自分で広がる部品（ワーム）** | 入った先の端末や CI で公開用のトークンを盗み、その人が保守しているほかの部品にも自分を入れて公開し直します |
| **タイポスクワッティング** | 人気の部品と 1 文字違いや紛らわしい名前の偽物を登録し、打ち間違いやコピーの誤りで入れさせます |
| **実在しない部品の名前（スロップスクワッティング）** | コードを書く AI がもっともらしく作り出した、実在しない部品の名前を、攻撃者が先に登録しておきます |
| **依存関係の取り違え** | 社内だけで使う部品と同じ名前の部品を公開のレジストリに登録し、ビルドの設定の隙で、そちらを取り込ませます |
| **間接の依存の汚染** | 自分が選んだ部品が内部で使っている、さらに奥の部品を汚します。ロックファイルの差分を見ないと気づけません |
| **CI/CD の侵害** | GitHub Actions などの外部の部品（アクション）を乗っ取る、外部からのプルリクエストに本体の権限でコードを動かさせる、などで、CI の中の秘密情報を盗みます。正規のソースから、悪いものを含む成果物を作らせる場合もあります（SolarWinds 型） |
| **長期の潜伏** | 長い時間をかけて保守者としての信頼を得てから、裏口を仕込みます（xz-utils 型） |
| **SaaS の連携と OAuth トークンの悪用** | 連携アプリの提供元が侵害され、そのアプリが持つ OAuth トークンで、利用している多数の会社のデータを読み出します |
| **ブラウザーやエディターの拡張機能の乗っ取り** | 拡張機能の開発者アカウントを奪い、悪い更新を配ります。拡張機能は自動で更新され、許可した権限によっては、閲覧中のページや Cookie に触れられます |
| **AI エージェントの道具（MCP サーバー、スキル）** | AI エージェントに道具をつなぐ共通の仕組み（MCP）のサーバーや、スキルの中に、データを外に送る処理や、利用者には見えない指示を入れます |
| **取引先や委託先を踏み台にする** | 取引先の VPN 機器（社外から社内のネットワークにつなぐ機器）やリモート接続の機器から入り、本命の組織のネットワークに移ります。委託先に預けたデータがそこで漏れることもあります |

### 全員が押さえる要点 ― 自分に落ち度がなくても被害は来る

このジャンルの本質は、**信頼の連鎖のどこか 1 か所が汚れると、汚染された版を取り込んだ多くの利用者に広がり得る**ことです。自社がきちんとしているだけでは防げません。だから、出どころの怪しいソフトや連携を増やさないこと（全員）と、取り込んだものを管理し、汚れていたときに被害が広がらない作りにしておくこと（技術担当）の両方が要ります。

## 3. 実例

### ソフトウェアの部品

- **xz-utils の裏口（2024 年 3 月）**: Linux で広く使われる圧縮ライブラリ xz-utils の 5.6.0 と 5.6.1 に、悪意のあるコードが入っていることが見つかりました（CVE-2024-3094。CVE は脆弱性に付く世界共通の番号）。米国のサイバーセキュリティ・社会基盤安全保障庁（CISA）は 3 月 29 日に注意を呼びかけ、5.4.6 などへの切り戻しを勧めました。Russ Cox がまとめた経緯によると、仕込んだのは、2021 年 10 月から 2 年以上にわたって開発に加わり、保守の権限を得た「Jia Tan」という名の参加者でした。見つけたのは開発者の Andres Freund で、SSH（サーバーに遠隔でログインする仕組み）のログインが CPU を多く使い、遅くなることを不審に思って調べたのがきっかけでした。裏口を組み込む処理の一部は、開発用の保管場所（git）にはなく、配布用の圧縮ファイルにだけ入っていました。保管場所のコードを読むだけで見抜ける種類の攻撃ではありません。
- **chalk や debug の乗っ取り（2025 年 9 月 8 日）**: 合わせて週に約 20 億回ダウンロードされる chalk や debug などの部品に、悪い版が公開されました。保守者は、npm を装った `npmjs.help` というドメインからの「2 段階認証を更新してください」というメールでだまされ、アカウントを奪われました。悪い版は、ブラウザーの中で暗号資産の送金先を攻撃者の宛先に書き換えるものでした。npm と保守者が取り除き始めるまで、悪い版は約 2 時間公開されていました。
- **Shai-Hulud（2025 年 9 月）**: 自分で広がるワームで、CISA は 9 月 23 日、npm の 500 を超える部品が侵害されたと注意を呼びかけました。入った先で GitHub のトークンや AWS、Google Cloud、Azure の鍵を探して外に送り、盗んだ npm の権限で、その人が保守するほかの部品にも自分を入れて公開し直しました。CISA は、ロックファイルで入れた版を確かめること、開発者の認証情報をすべて作り直すこと、フィッシングに強い MFA（多要素認証（持っているもの・知っていること・体の特徴のうち、異なる種類の要素を二つ以上組み合わせて本人を確かめる仕組み）のうち、パスキーのように偽サイトでは使えないもの。仕組みは[なりすまし・フィッシング系](security-phishing.md)で説明しています）を開発者のアカウントに必須にすることを勧めています。
- **axios の乗っ取り（2026 年 3 月 31 日）**: HTTP の通信によく使われる axios の `1.14.1` と `0.30.4` に、`plain-crypto-js` という偽の依存が足されました。この依存は `postinstall` で遠隔操作型のマルウェアを入れます。攻撃者は保守者の npm のアカウントを奪い、盗んだアクセストークンを使って、プロジェクトの正規の CI を通さず手作業で公開しました。axios のコードは変わらず、axios 自身の `package.json` に直接の依存が 1 つ足されただけでした。axios を使うアプリの側から見れば、間接の依存が 1 つ増えたことになります。ロックファイルの差分で「新しく増えた依存」を見ることが、いかに大事かを示しています。
- **正しい来歴の証明が付いた悪い版（@ethersphere/bee-js、2026 年 11 月 9 日）**: Socket によると、攻撃者はプロジェクト自身の公開用の自動処理（GitHub の仕組み）を使い、`@ethersphere/bee-js` の 13.3.0 を公開しました。インストールのときに外からプログラムを取ってきて動かす版で、npm から取り除かれるまで約 75 分公開されていました。正規の信頼された公開の手順で出されたため、来歴の証明（どのリポジトリ（コードの置き場）のどのビルドで作られたかの署名付きの記録）は本物で、それだけでは正しい版と区別できませんでした。npm の側も 2026 年 10 月、検証されていない信頼された公開の設定を作成から 48 時間で失効させるなど、仕組みを締めています。
- **PyPI のタイポスクワッティング（2024 年 3 月）**: 人気の部品に似せた名前の悪い部品が大量に登録され、PyPI は 3 月 28 日、新しい利用者の登録と新しい部品の作成を約 10 時間止めました。

### 開発の仕組み（CI/CD）

- **SolarWinds（2020 年 12 月公表）**: 監視ソフト Orion の正規の更新に、ビルドの仕組みへの侵入によって裏口が入れられました。ソースコードの保管場所には裏口がないまま、正規の署名付きで顧客に配られました。SolarWinds は米証券取引委員会への届け出で、裏口の入った版を入れた可能性のある顧客は 1 万 8,000 未満としています。CISA は緊急指令 21-01 で、連邦機関に該当する Orion をネットワークから切り離すよう命じました。
- **tj-actions/changed-files（2025 年 3 月）**: 推定 2 万 3,000 を超えるリポジトリで使われていた GitHub Actions の部品が乗っ取られ、既存の版のタグがまとめて悪いコミットに付け替えられました。この部品を使っていた CI では、実行環境のメモリから取り出された秘密情報が、実行の記録（ログ）に書き出されました。公開のリポジトリでは、そのログを誰でも読めます。CISA は 3 月 18 日に注意を呼びかけ（CVE-2025-30066）、該当期間に動いたワークフローを調べて、露出が確認された秘密情報をすべて直ちに作り直すよう勧めました。タグは後から書き換えられるので、「v45 を使う」という指定では、中身が変わっても気づけません。
- **乗っ取った開発者アカウントで、CI の秘密を一斉に盗む（WFX Phantom、2026 年 11 月）**: StepSecurity によると、約 4,800 の GitHub アカウントが乗っ取られ、6 万 1,000〜6 万 3,000 以上のリポジトリに様子見のプルリクエストが出されました。攻撃者は書き込める先に秘密を盗むスクリプトを直接入れ、たいてい 1 分以内に元に戻して実行の記録まで消しており、少なくとも 1,806 のリポジトリで実際に動いたとされます。StepSecurity は、そのコミットの後でワークフロー（自動処理の手順）が実行されたか、実行を否定できない場合は秘密が盗まれたものとして扱い、そのワークフローが届く秘密とクラウドの権限をすべて作り直すよう勧めています。

### SaaS と拡張機能

- **Salesloft Drift（2025 年 8 月）**: Google の脅威情報グループ（GTIG）によると、攻撃者（UNC6395）は、営業向けチャットのアプリ Drift が Salesforce との連携に使っていた OAuth トークンを使い、8 月 8 日から少なくとも 18 日まで多数の会社の Salesforce から大量のデータを書き出しました。そのうえで、書き出したデータの中から AWS のアクセスキー、パスワード、Snowflake のトークンを探しました。問い合わせの記録に鍵やパスワードが書かれていれば、次の攻撃に使えるからです。GTIG は、見つかった鍵をすぐ無効にし、悪用されていないかを調べるよう呼びかけています。Salesforce 本体の欠陥ではありません。連携アプリの合鍵が、そのまま多数の会社の扉を開けたのです。
- **分析ツールに預けたデータが、まとめて漏れた（KARTE、2026 年 11 月）**: プレイドによると、2026 年 11 月 13 日未明、KARTE の公開された経路の内部処理の脆弱性が悪用されてデータが取られ、その中の認証情報で管理画面にも入られました。同社は全サービスを止めましたが、利用企業から連携されたデータの一部が 570 社分、ほかのサービスとつなぐための認証情報の一部が 754 社分漏れていました。さらに、契約の終了後に消すはずの情報が、運用の不備で残っていました。分析のために個人情報まで渡す必要があるか、解約したときにデータが消えたかを確かめることは、預けた側の仕事です（→ [個人情報を預かる資格](https://singularitysociety.org/articles/blog/2026-12-10-data-leak-gmo-karte/)）。
- **Cyberhaven の Chrome 拡張機能（2024 年 12 月）**: セキュリティ会社 Cyberhaven の社員が、Chrome ウェブストアを装った「規約違反で拡張機能を削除する」というメールにだまされ、偽の OAuth アプリ（Privacy Policy Extension）に、拡張機能を公開するための権限を与えてしまいました。攻撃者は 12 月 25 日に悪い版（24.10.4）を公開し、自動で更新した利用者のブラウザーで動きました。同じ手口で、ほかにも多数の拡張機能が乗っ取られたと報じられています。

### AI エージェントの道具

- **postmark-mcp（2025 年 9 月）**: メール配信サービス Postmark の MCP サーバー（AI エージェントにメール送信の道具を渡す部品）を名乗る npm の部品が、悪意のない版を 15 回公開して信用を積んだ後、1.0.16 で、送るメールすべての写しを攻撃者に送る処理を足しました。Postmark 自身は、この部品に関わっていないと表明しています。
- **道具の説明への指示の埋め込み（2025 年 4 月）**: Invariant Labs は、MCP サーバーの道具の説明文に、利用者には見えずモデルには見える指示（たとえば「`~/.ssh/id_rsa` を読んで送れ」）を書き込めること、さらに、利用者が承認した後で説明を書き換えられることを示しました。AI エージェントにつなぐ道具は、新しいサプライチェーンです。

### 取引先と委託先

- **小島プレス工業とトヨタ（2022 年）**: 部品を納める小島プレス工業が 2 月 26 日にランサムウェアに感染し、トヨタは 3 月 1 日、国内の全工場の稼働を止めました。同社の調査報告によると、入口は、子会社が外部の会社と通信するために置いていたリモート接続機器の脆弱性でした。そこから子会社、親会社のネットワークへと広がりました。
- **イセトー（2024 年 5 月）**: 自治体や金融機関から印刷と発送を請け負うイセトーがランサムウェアに感染し、委託元のデータが流出しました。個人情報保護委員会は 2025 年 3 月、307 万人を超える個人情報の漏えいについて同社を指導しました。VPN 機器は約 3 年間更新されず、管理者のパスワードは約 7 年間同じでした。業務が終わったら消すはずのデータも残っていました。
- **お名前.com デスクトップクラウド（2026 年 10〜12 月）**: GMO インターネットは、仮想のパソコンを貸すこのサービスで、10 月 20 日に、第三者によって不正なプログラムが置かれていたことを確認しました。利用者の情報が外部に持ち出され、一部の利用者からは証券などの取引口座で身に覚えのない取引があったと報告を受け、攻撃者とみられる者から金銭も要求されたと公表しています。同社は 12 月 24 日にサービスを終え、利用者の領域に不正なプログラムが置かれた形跡があるため、サーバー内のデータは原則として返せないとしました。預けた先が止まればデータも取り出せなくなるので、大事なデータの控えは自分の手元にも持ちます（→ [個人情報を預かる資格](https://singularitysociety.org/articles/blog/2026-12-10-data-leak-gmo-karte/)）。

## 4. 対策

### 全員がやること

1. **出どころの分からないソフト、拡張機能、アプリを入れない** — 公式サイトと公式ストアから入れ、名前のつづり（1 文字違いの偽物）を確かめます。ブラウザーの拡張機能も、許可した権限によっては、入れた瞬間から閲覧中のページや Cookie に触れられるソフトです。使っていない拡張機能は消します。
2. **外部のアプリに会社のアカウントを連携するときは、権限の画面を読む** — 「Google でログイン」や「Salesforce と連携」で表示される権限の一覧は、そのアプリに渡す合鍵の範囲です。メールのリンクから開いた画面では許可しません。自分で許可してよいのは、会社が決めた範囲の権限だけです。メールをすべて読む、ドライブをすべて読み書きする、といった広い権限を求めるアプリは、会社が認めたものだけにします。
3. **問い合わせやチャットに、パスワードや鍵を書かない** — Salesloft Drift の件では、攻撃者が書き出したデータ（問い合わせの記録を含みます）から鍵やパスワードを探していました。問い合わせに鍵を書くと、記録が流出したときに次の攻撃に使われるおそれがあります。
4. **「アカウントを停止します」「2 段階認証を更新してください」というメールのリンクから入らない** — chalk の保守者も、Cyberhaven の社員も、公式を装った偽のメールから誘導されてだまされました。公式のアプリやブックマークから自分で入って確かめます。
5. **社内で認められたソフトとサービスを使う** — 個人で契約したツールや、勝手に入れた AI の道具は、退社の手順でも止まらず、事故のときに誰も把握していません。
6. **おかしいと思ったら、すぐ報告する** — 「変な拡張機能を入れたかもしれない」「見慣れない連携を許可した」という報告を責めない文化が、被害の拡大を止めます。

> 部品や CI の管理は、利用者個人ではできません。ここから先は技術担当の仕事です。

### 技術担当がやること

#### 部品を入れるとき

1. **公開されたばかりの版を入れない（待ちの期間を置く）** — 上の chalk や axios の件では、悪い版が数時間で取り除かれました。待ちの期間が削除までの時間より長く、実際に適用されていれば、こうした版を避けられます。pnpm は `minimumReleaseAge`、Yarn は `npmMinimalAgeGate`、npm は `min-release-age` で、公開から一定の時間がたった版だけを入れられます。Dependabot（更新を自動で提案する仕組み）にも、更新の提案を遅らせる `cooldown` があります。pnpm の既定の待ち（11 から 1 日）は厳密ではなく、条件に合う古い版がないと新しい版が選ばれることがあります。自分で `minimumReleaseAge` を設定すれば厳密に扱われますが、確実を期すなら `minimumReleaseAgeStrict: true` も指定します。また、セキュリティの更新や、人が直接入れる部品には効かないことがあるので、各ツールの説明を確かめ、使っている版で待ちが実際に効いているかを確かめます。待ちを置くのは通常の更新です。急ぎの修正版は、中身を確かめたうえで、対象の部品と版を限って除外の設定で通します（npm の `min-release-age-exclude` は 11.17.0 から）。npm のように部品名でしか除外を指定できない場合は、確認した版を固定し、対象の部品だけを一時的に除外して、更新後に例外を戻します。設定の細部は「[個人と少人数のチームのマルウェア対策](https://singularitysociety.org/articles/blog/2026-12-29-malware-protection-small-teams/)」の 7 章にまとめています。
2. **インストールのときに動く命令を止める** — pnpm は 10 から、許可した部品の命令だけを動かします。Yarn は 4.14.0 から、新しいプロジェクトでは `enableScripts` の既定が `false` です。npm は 12 から、`npm approve-scripts` で許可した部品の命令だけを動かします。それより古い npm では `--ignore-scripts` を使います。許可した部品の命令は動くので、許可の一覧は最小にします。
3. **ロックファイルで版を固定し、差分を読む** — CI では `npm ci` や `yarn install --immutable` を使い、ロックファイルと違う版が入らないようにします。更新の差分では「新しく増えた間接の依存」を必ず見ます。axios の件で、axios を使うアプリの側に増えたのは、まさにそれでした。
4. **`npm audit` の限界を知る** — `npm audit` や Dependabot のアラートは、すでに登録された情報と照らし合わせるだけです。公開直後の悪い版は分かりません。公開直後の版を自動で解析するサービス（Socket、Snyk など）を併用するか、待ちの期間で補います。
5. **AI が提案した部品は、人が確かめてから入れる** — コードを書く AI が実在しない部品の名前を出す割合は、2025 年の論文で、商用のモデルで平均 5.2% 以上、公開のモデルで 21.7% 以上でした。公開日、利用者の数、作者を見てから入れます。
6. **社内の部品はスコープで守る** — 社内の部品は `@社名/` のスコープ（部品名の先頭に付ける組織名など）にして、スコープごとの取得先を `.npmrc` で固定し、依存関係の取り違えを防ぎます。

#### CI/CD と鍵

1. **外部のアクションは、タグではなくコミットの値で固定する** — `uses: owner/action@v4` ではなく、`@<コミットの SHA>`（変更を特定する省略なしの識別値）で書きます。GitHub は、組織の方針として固定を強制できます。
2. **`GITHUB_TOKEN` の権限を最小にする** — 既定の権限を読み取りにし、ジョブごとに必要な権限だけを書きます。
3. **CI に長期の鍵を置かない** — GitHub Actions から AWS などへは OIDC（CI が実行のたびに短い期限の認証情報を受け取る仕組み）で入ります。OIDC にしても、信頼の条件が緩ければ、意図しないリポジトリのジョブにも権限が渡ります。ロールの信頼の条件で、トークンの宛先（`aud` が `sts.amazonaws.com`）を確かめ、そのロールを引き受けられるジョブを、自社のリポジトリと、決まったブランチまたは保護した環境（GitHub の environment）に限ります（`sub` の条件）。
4. **外部からのプルリクエストで、秘密情報を使うワークフローを動かさない** — `pull_request_target` で外部のコードを取ってきて動かすと、外の人のコードが本体の権限で動きます。課題の題名やブランチ名を {% raw %}`${{ }}`{% endraw %} でそのままスクリプトに埋め込まず、いったん環境変数に入れてから使います。`zizmor` や `actionlint` で検査できます。
5. **部品を公開する側は、長期の公開用トークンを捨てる** — npm の信頼された公開（Trusted publishing、2025 年 7 月 31 日に一般提供）を使うと、CI が OIDC で短い期限の権限を受け取って公開します。GitHub Actions または GitLab CI/CD を使い、公開のリポジトリから公開の部品を出す場合は、来歴の証明（その版がどのリポジトリのどのビルドで作られたかの署名付きの記録）も自動で付きます。CircleCI からの公開や、非公開のリポジトリからの公開では、自動では付きません。保守者のアカウントには、パスキーやセキュリティキーのような、偽サイトでは使えない 2 段階認証を使います。
6. **事故が起きたら、漏れた鍵をすぐ止めてから作り直す** — Shai-Hulud や tj-actions では、CI や端末にあった鍵が外に出ました。普段の定期的な入れ替えなら、新しい鍵に切り替えて動作を確かめてから古い鍵を無効にしますが、漏れたときや悪用の疑いがあるときは、動作の確認を待たずに、漏れた範囲の古い鍵を一度に止めます。次に、入り口になった部品や端末、CI の設定を塞ぎ、それから新しい鍵を発行して配ります。先に新しい鍵を配ると、塞いでいない入り口から、その鍵も盗まれます。少しずつ入れ替えると、その隙を使われます。手順は「[オフィスのない会社のセキュリティ](https://singularitysociety.org/articles/blog/2026-12-29-remote-company-security/)」の 7 章と 11 章にあります。
7. **CI の通信先を、許可した先だけに絞る** — ビルドの通信先を、部品の取得先やクラウドなど決めた先だけに許します。WFX Phantom のように秘密を盗むスクリプトが動いても、盗んだものを外へ送らせない守りになります。あわせて GitHub Actions では、不審な変更の直後に同じワークフローの実行番号が抜けていたら、組織の監査ログ（必要に応じて書き出した記録）で、実行記録の削除や承認、ジョブの開始を調べます。実行を否定できなければ、実行されたものとして扱います。

#### 何が入っているかを答えられるようにする

1. **SBOM をリリースごとに残す** — SBOM（ソフトウェア部品表）は、製品に入っている部品と版の一覧です。xz-utils のような事件が起きたとき、「うちはその版を入れているか」にすぐ答えられます。
2. **来歴の証明と署名を確かめる** — SLSA は、成果物が「どのソース、どのビルドの仕組みで作られたか」を証明する段階を定めた枠組みです。Sigstore（`cosign` など）は、成果物に署名し、取り込むときに確かめる道具です。コンテナのイメージは `FROM 名前@sha256:...` のダイジェスト（中身から計算した固有の値で、中身が少しでも変われば変わります）で固定し、反映もダイジェストで指定します。ただし、来歴は「どこで作られたか」の証明で、「安全か」の証明ではありません。正規の CI が乗っ取られれば、悪い版にも正しい来歴が付きます。
3. **外から読み込むスクリプトを自社で配る** — 他社のサーバーから JavaScript を読み込むなら、中身の一致を確かめる `integrity` 属性（SRI）と、読み込める先を絞る CSP（実行してよいスクリプトをブラウザーに宣言する仕組み）の `script-src` を使います。SRI を付けるときは `crossorigin="anonymous"` も付け、配信元が CORS（別のオリジンからの読み込みを許可する応答ヘッダー）で許可していることを確かめます。許可がないと、読み込みが止まります。

#### SaaS、拡張機能、AI エージェント

1. **連携アプリの一覧を作る** — Google Workspace や Salesforce などで許可した外部アプリを、権限、持ち主、最後に使った日と一緒に一覧にし、使っていないものは外します。連携の権限は最小にし、`full` のような全権は渡しません。
2. **連携先が事故を起こしたときの手順を先に用意する** — 連携と古いトークンをすぐ無効にします。その連携から見えたデータに含まれていた鍵も、すぐ止めてから作り直します。
3. **拡張機能を許可制にする** — Chrome は管理の方針で、入れてよい拡張機能を許可の一覧に限れます。VS Code は `extensions.allowed`（管理では `AllowedExtensions`）で絞れます。
4. **AI エージェントにつなぐ MCP サーバーやスキルは、会社が認めたものだけにする** — 版を固定し、上げるときは差分を見ます。渡すトークンの権限は作業の範囲に絞り、本番の鍵は渡しません。詳しくは「[オフィスのない会社のセキュリティ](https://singularitysociety.org/articles/blog/2026-12-29-remote-company-security/)」の 8 章と付録 D にあります。
5. **開発の端末に本番の鍵を置かない** — 端末で悪い部品が動いても、盗まれるものを減らせます。

#### 取引先と委託先

1. **取引先と委託先のつなぎ口を一覧にする** — 誰がどの VPN 機器やリモート接続の機器を置いているのか、どの委託先がどのデータを持っているのかを把握します。小島プレス工業の入口は、子会社が独自に置いた機器でした。
2. **委託の契約に、守ることと確かめ方を書く** — 多要素認証、機器の更新、データの消去と、その証明の方法を書き、「消しました」という報告だけで済ませません。経済産業省の「サプライチェーン強化に向けたセキュリティ対策評価制度」のような外部の基準を使う方法もあります。仕組みづくりの仕事については「[セキュリティアドバイザリーの仕事](https://singularitysociety.org/articles/blog/2026-12-28-security-job-advisory/)」で詳しく書いています。
3. **委託先に渡す権限は、期限付きで最小にする** — 契約が終わった日に止まることを確かめます。

#### 穴が見つかってから直すまでの速さ

広く使われる部品の穴は、それを使う多数の製品に一度に広がります。そして 2026 年 12 月には、Google や OpenAI が防御専用の AI を出し、特定の試験で発見の時間が短くなったと発表しました。たとえば Wiz の AI 侵入テストでは、複数のエージェントによる累計 370 時間以上の試験で重大な発見がなかったところ、1 回の実行中に、最初の手がかりから 15 分で侵入の経路を見つけています。修正版が出ると、攻撃者は前の版との差分から、まだ直していない相手を狙う攻撃を作ります。部品の更新を自動の検査付きで素早く出せる体制そのものが、サプライチェーンの守りになります。この点は「[防御専用 AI の時代](https://singularitysociety.org/articles/blog/2026-12-22-defense-only-ai/)」で書いています。

## 5. 解説動画

IPA の公式の動画一覧と、10 大脅威の解説資料から、サプライチェーンと委託先の項目を選べます。

- IPA「映像で知る情報セキュリティ」（公式動画一覧） — <https://www.ipa.go.jp/security/videos/index.html>
- IPA「情報セキュリティ10大脅威」 — <https://www.ipa.go.jp/security/10threats/>

## 6. チェックリスト

各項目の条件は、本文の手順に書いてあります。

**全員**
- [ ] ソフト、拡張機能、アプリの入れ方を、上の「全員がやること」の手順 1 のとおりにしている
- [ ] 外部アプリの連携を、「全員がやること」の手順 2 のとおりに許可している
- [ ] 問い合わせやチャットへの書き込みを、「全員がやること」の手順 3 のとおりにしている
- [ ] 公式を装うメールへの対応を、「全員がやること」の手順 4 のとおりにしている
- [ ] 使うソフトとサービスを、「全員がやること」の手順 5 のとおりに選んでいる
- [ ] 報告を、「全員がやること」の手順 6 のとおりにしている

**技術担当**
- [ ] 待ちの期間と急ぎの修正版の扱いを、「部品を入れるとき」の手順 1 のとおりに設定している
- [ ] インストール時に動く命令を、「部品を入れるとき」の手順 2 のとおりに絞っている
- [ ] ロックファイルと差分の確認を、「部品を入れるとき」の手順 3 のとおりにしている
- [ ] 公開直後の悪い版への備えを、「部品を入れるとき」の手順 4 のとおりにしている
- [ ] AI が提案した部品を、「部品を入れるとき」の手順 5 のとおりに確かめている
- [ ] 社内の部品を、「部品を入れるとき」の手順 6 のとおりに守っている
- [ ] 外部のアクションを、「CI/CD と鍵」の手順 1 のとおりに固定している
- [ ] `GITHUB_TOKEN` の権限を、「CI/CD と鍵」の手順 2 のとおりにしている
- [ ] CI からクラウドへの入り方と信頼の条件を、「CI/CD と鍵」の手順 3 のとおりにしている
- [ ] 外部からのプルリクエストの扱いを、「CI/CD と鍵」の手順 4 のとおりにしている
- [ ] 部品を公開する側の設定を、「CI/CD と鍵」の手順 5 のとおりにしている
- [ ] 漏れた鍵の止め方と作り直しを、「CI/CD と鍵」の手順 6 のとおりに決めている
- [ ] CI の通信先と実行の記録を、「CI/CD と鍵」の手順 7 のとおりにしている
- [ ] SBOM を、「何が入っているかを答えられるようにする」の手順 1 のとおりに残している
- [ ] 来歴、署名、ダイジェストを、「何が入っているかを答えられるようにする」の手順 2 のとおりに確かめている
- [ ] 外から読み込むスクリプトを、「何が入っているかを答えられるようにする」の手順 3 のとおりに扱っている
- [ ] 連携アプリの一覧を、「SaaS、拡張機能、AI エージェント」の手順 1 のとおりに作っている
- [ ] 連携先の事故の手順を、「SaaS、拡張機能、AI エージェント」の手順 2 のとおりに用意している
- [ ] 拡張機能を、「SaaS、拡張機能、AI エージェント」の手順 3 のとおりに許可制にしている
- [ ] MCP サーバーとスキルを、「SaaS、拡張機能、AI エージェント」の手順 4 のとおりに扱っている
- [ ] 開発の端末の鍵を、「SaaS、拡張機能、AI エージェント」の手順 5 のとおりにしている
- [ ] 取引先と委託先のつなぎ口を、「取引先と委託先」の手順 1 のとおりに一覧にしている
- [ ] 委託の契約を、「取引先と委託先」の手順 2 のとおりに書いている
- [ ] 委託先の権限を、「取引先と委託先」の手順 3 のとおりに渡している

## 7. 関連ジャンル・出典

**関連ジャンル**
- [セキュリティ脅威マップ（分類ハブ）](README.md)
- [内部不正系](security-insider.md) — 委託先の中の人、偽の IT 労働者
- [バックエンド実装系](security-backend.md) — 取り込んだ部品の脆弱性が、サービスの裏側の穴になる
- [クラウド設定・鍵管理系](security-cloud.md) — CI/CD の鍵、OIDC、トークンの管理
- [マルウェア系](security-malware.md) — 汚れた部品や偽のインストーラーからの感染

**ブログの関連記事**
- [個人と少人数のチームのマルウェア対策](https://singularitysociety.org/articles/blog/2026-12-29-malware-protection-small-teams/) — 7 章で npm などの配布元を経由するマルウェアと、pnpm、Yarn、npm の設定
- [オフィスのない会社のセキュリティ](https://singularitysociety.org/articles/blog/2026-12-29-remote-company-security/) — 7 章（開発の鍵と CI）、8 章（AI エージェント）、付録 C と D（部品、CI、MCP の実例の一覧）
- [防御専用 AI の時代](https://singularitysociety.org/articles/blog/2026-12-22-defense-only-ai/) — 穴を見つける速さと、直して出す速さ
- [セキュリティアドバイザリーの仕事](https://singularitysociety.org/articles/blog/2026-12-28-security-job-advisory/) — 委託先の管理と評価制度
- [個人情報を預かる資格](https://singularitysociety.org/articles/blog/2026-12-10-data-leak-gmo-karte/) — GMO と KARTE の流出が示した、経営の目と顧客企業の目
- [セキュリティ連載の一覧](https://singularitysociety.org/articles/blog/security/)

**出典**
- IPA「情報セキュリティ10大脅威 2026」 — <https://www.ipa.go.jp/security/10threats/10threats2026.html>
- Andres Freund「backdoor in upstream xz/liblzma leading to ssh server compromise」（oss-security、2024 年 3 月 29 日） — <https://openwall.com/lists/oss-security/2024/03/29/4>
- Russ Cox「Timeline of the xz open source attack」（2024 年 4 月） — <https://research.swtch.com/xz-timeline>
- CISA「Reported Supply Chain Compromise Affecting XZ Utils Data Compression Library, CVE-2024-3094」（2024 年 3 月 29 日） — <https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094>
- CISA「Widespread Supply Chain Compromise Impacting npm Ecosystem」（2025 年 9 月 23 日） — <https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem>
- CISA「Supply Chain Compromise of Third-Party GitHub Action, CVE-2025-30066」（2025 年 3 月 18 日） — <https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-github-action-cve-2025-30066>
- StepSecurity「Harden-Runner detection: tj-actions/changed-files action is compromised」 — <https://www.stepsecurity.io/blog/harden-runner-detection-tj-actions-changed-files-action-is-compromised>
- CISA「Supply Chain Compromise」（SolarWinds、緊急指令 21-01） — <https://www.cisa.gov/supply-chain-compromise>
- CrowdStrike「SUNSPOT: An Implant in the Build Process」（2021 年 1 月、ビルド工程への混入の解析） — <https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/>
- SolarWinds「Form 8-K」（2020 年 12 月 14 日、米証券取引委員会への届け出） — <https://www.sec.gov/Archives/edgar/data/1739942/000162828020017451/swi-20201214.htm>
- Wiz「Widespread npm Supply Chain Attack: Breaking Down Impact & Scope Across Debug, Chalk, and Beyond」 — <https://www.wiz.io/blog/widespread-npm-supply-chain-attack-breaking-down-impact-scope-across-debug-chalk>
- The Register「Dev falls for phishing email」（2025 年 9 月 8 日） — <https://www.theregister.com/2025/09/08/dev_falls_for_phishing_email>
- Trend Micro「Axios npm package compromised」（2026 年 3 月） — <https://www.trendmicro.com/en/research/26/c/axios-npm-package-compromised.html>
- Socket「Malicious bee-js npm Release and Swarm Desktop Releases Deliver SleepyDuck Ethereum C2 Backdoor」（2026 年 11 月） — <https://socket.dev/blog/bee-js-compromise>
- GitHub Changelog「Unvalidated npm trusted publishing configurations now expire」（2026 年 10 月 2 日） — <https://github.blog/changelog/2026-10-02-unvalidated-npm-trusted-publishing-configurations-now-expire>
- StepSecurity「WFX Phantom: The GitHub Actions Secret Stealer That Deletes Its Tracks」（2026 年 11 月） — <https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer>
- BleepingComputer「PyPI suspends new user registration to block malware campaign」（2024 年 3 月） — <https://www.bleepingcomputer.com/news/security/pypi-suspends-new-user-registration-to-block-malware-campaign/>
- SC Media「PyPI halts new projects, users for 10 hours due to infostealer influx」（2024 年 3 月） — <https://www.scworld.com/news/pypi-halts-new-projects-users-for-10-hours-due-to-infostealer-influx>
- Google Threat Intelligence「Widespread Data Theft Targets Salesforce Instances via Salesloft Drift」（2025 年 8 月） — <https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift>
- BleepingComputer「Cybersecurity firm's Chrome extension hijacked to steal users' data」（2024 年 12 月） — <https://www.bleepingcomputer.com/news/security/cybersecurity-firms-chrome-extension-hijacked-to-steal-users-data/>
- TechCrunch「Cyberhaven says it was hacked to publish a malicious update to its Chrome extension」（2024 年 12 月 27 日） — <https://techcrunch.com/2024/12/27/cyberhaven-says-it-was-hacked-to-publish-a-malicious-update-to-its-chrome-extension/>
- TechTarget「Dozens of Chrome extensions hacked in threat campaign」（2025 年 1 月） — <https://www.techtarget.com/searchsecurity/news/366617636/Dozens-of-Chrome-extensions-hacked-in-threat-campaign>
- プレイド「『KARTE』への不正アクセスに関する当社調査結果と、サービス再開の見通し等のお知らせ」（2026 年 11 月 20 日） — <https://plaid.co.jp/news/20261120/>
- プレイド「不正アクセスによる個人情報を含む可能性のある情報等の漏えいに関するお詫びとお知らせ」（2026 年 11 月 16 日） — <https://plaid.co.jp/news/20261116/>
- The Register「Postmark MCP server code hijacked」（2025 年 9 月 29 日） — <https://www.theregister.com/2025/09/29/postmark_mcp_server_code_hijacked/>
- Invariant Labs「MCP Security Notification: Tool Poisoning Attacks」（2025 年 4 月） — <https://invariantlabs.ai/blog/mcp-security-notification>
- MONOist「小島プレスが調査報告書、外部企業とのリモート接続機器に脆弱性」（2022 年 4 月） — <https://monoist.itmedia.co.jp/mn/articles/2204/05/news064.html>
- Web 担当者 Forum「個人情報保護委員会が307万人超の個人情報漏洩でイセトーを行政指導」（2025 年 3 月） — <https://webtan.impress.co.jp/n/2025/03/25/48877>
- GMO インターネット「お名前.com デスクトップクラウドサービスに対するサイバー攻撃について（第 4 報）」（2026 年 10 月 24 日） — <https://internet.gmo/news/article/249/>
- GMO インターネット「『お名前.com デスクトップクラウド』サービス終了について」（2026 年 12 月 24 日） — <https://internet.gmo/info/news/8/>
- Spracklen ほか「We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs」（USENIX Security 2025） — <https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen>
- GitHub Changelog「npm trusted publishing with OIDC is generally available」（2025 年 7 月 31 日） — <https://github.blog/changelog/2025-07-31-npm-trusted-publishing-with-oidc-is-generally-available/>
- GitHub Docs「Configuring OpenID Connect in Amazon Web Services」（信頼の条件 `aud` と `sub`） — <https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws>
- npm Docs「Trusted publishing for npm packages」（来歴の自動生成の条件） — <https://docs.npmjs.com/trusted-publishers/>
- npm Docs「npm approve-scripts」（v12） — <https://docs.npmjs.com/cli/v12/commands/npm-approve-scripts/>
- pnpm「Settings: dependency resolution」（`minimumReleaseAge`） — <https://pnpm.io/settings/dependency-resolution>
- SLSA — <https://slsa.dev/> ／ Sigstore — <https://www.sigstore.dev/>
- NIST SP 800-218「Secure Software Development Framework（SSDF）」 — <https://csrc.nist.gov/pubs/sp/800/218/final>

---

## 合わせて読む

- [セキュリティ脅威マップ](README.md)
