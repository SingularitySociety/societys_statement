---
title: "リスク一覧 C ― 開発、供給網、CI、AWS、本番の運用、自社の製品"
parent: "オフィスのない会社のセキュリティ ― 数人から 100 人まで、ゼロから固める"
grand_parent: "開発の心得"
nav_order: 14
---

# リスク一覧 C ― 開発、供給網、CI、AWS、本番の運用、自社の製品

> 全体 → [オフィスのない会社のセキュリティ](README.md) ／ 攻撃の側から見た分類 → [セキュリティ脅威マップ](../README.md)

このページは、コードを書き、部品を取り込み、CI（検査や組み立てを自動で行う仕組み）で作り、AWS で動かし、顧客に届けるまでの道筋にあるリスクを並べます。[開発](05-development.md)の章で扱ったものは短くし、章にない実例と対策を足しています。

表の読み方（各列の意味と、時期の目安の考え方）は、[リスク一覧 A](11-risks-people.md) の前書きを見てください。

## このページの言葉

- **CI**: コードの変更のたびに、検査や組み立て、反映を自動で行う仕組みです。GitHub Actions はその一つです。
- **OIDC**: 長く使える鍵を預けずに、その場限りの認証情報を発行してもらう仕組みです。
- **IAM**: AWS で、誰が何をしてよいかを決める仕組みです。
- **IAM ユーザー**: AWS の中に作る、人や道具のための個別のアカウントです。
- **セキュリティキー**: USB などで差す、本人確認用の小さな機器です。
- **情報窃取型マルウェア**: 端末に入り込み、保存されたパスワードやログイン状態を盗み出す悪いソフトです。
- **SCP**: AWS Organizations で、適用先のメンバーアカウントで使える権限の上限を決める方針です。「この操作は禁止」と上からかけるのに使います。管理用のアカウントには効きません。
- **SBOM**: ソフトウェアに入っている部品の一覧です。
- **ダイジェスト**: ファイルの中身から計算した値です。中身が 1 文字でも変わると値が変わるので、版を正確に指せます。
- **来歴の証明**: 成果物が「どこで、どの手順で作られたか」を示す署名付きの記録です。
- **SSRF**: アプリの欠陥を突き、サーバーに内部の宛先へ要求を出させる攻撃です。
- **テナント**: 一つのサービスを共用する顧客ごとの区画です。
- **push protection**: 鍵を含むコードの送信（push）を、GitHub が受け取る時点で止める機能です。
- **EDR**: 端末の動きを記録し、怪しい動きを知らせる仕組みです。
- **RDP**: Windows の画面を遠隔で操作するための仕組みです。
- **ドメイン**: `example.com` のような、インターネット上の会社の名前です。
- **DNS**: ドメインの名前と、接続先を結び付ける仕組みです。
- **npm**: JavaScript の部品を配る仕組みです。
- **脆弱性**: ソフトウェアの弱点で、攻撃に使えるものです。
- **パスキー**: 端末などに保存した鍵でログインする方式です。鍵は、端末の指紋や顔、暗証番号などで使います。パスワードの代わりにも、追加の確認にも使えます。登録したサイトでしか働きません。

## C-1 鍵と秘密情報

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 鍵がコードや git の履歴に入る | Sysdig は 2024 年 10 月、同年 8〜9 月に公開されたままの `/.git/config` を大規模に探し回り、1 万 5,000 件を超えるクラウドの認証情報を盗んだ集団を報告しました（EMERALDWHALE） | 鍵をファイルに書かず、push protection（鍵を含む送信を止める機能）で止めます。公開のリポジトリ（コードと変更の履歴を置く場所）では無料の push protection を最初から使います。非公開なら、Secret Protection が要り、入れてから使います（入れるかの判断は 1 年が目安）。漏れたらまず無効にします（[開発](05-development.md)）。公開のサーバーに `.git` を置きません | 一度送信したものは写しが残ります。形式の決まっていない自社の鍵は見つけにくいです | 全期間 |
| AWS の長期のアクセスキーが漏れる | 2025 年 11 月、盗まれた管理者に近い権限の IAM の認証情報で、EC2 と ECS（Fargate）に採掘の仕組みが数分のうちに立てられ、インスタンス（仮想サーバー）の削除も止められました（AWS が GuardDuty で検知） | IAM ユーザーの長期の鍵を作らず、人は Identity Center、CI は OIDC で入ります（[開発](05-development.md)）。SCP で、アクセスキーの作成を、決めた役割以外には拒否します | 端末から盗まれた一時的な認証情報は、別に止めなければ、セッション（ログイン中の状態）の期限まで使えることがあります | 創業期（〜10 人） |
| CI の成果物に鍵が入る | 2024 年 8 月、`actions/checkout` が既定で作業フォルダーの git の設定にトークン（ログインの代わりに使う鍵）を残し、そのフォルダーごと成果物として上げられて読める状態になっていた例が報告されました（ArtiPACKED） | `actions/checkout` に `persist-credentials: false` を指定します。成果物に上げるフォルダーを絞ります。成果物の保存期間を短くします | ジョブ（CI の自動の処理の中の、まとまった単位）の実行中に使える別のトークンもあり、すきまは残ります | 創業期（〜10 人） |
| コンテナ（アプリを、動く環境ごと包んだもの）のイメージに鍵が焼き込まれる | ビルドの途中で `.env`（設定や鍵を書いておくファイル）を写すと、後の段で消しても前の層に残ります | ビルドのときの秘密情報は BuildKit の `RUN --mount=type=secret` で渡します（[Docker のドキュメント](https://docs.docker.com/build/building/secrets/)）。`.dockerignore` を書きます。イメージは非公開の場所（ECR など）に置きます | 古いタグや別の場所への写しに残ります | 半年（〜30 人） |
| 鍵が散らばり、入れ替えられない | 同じ鍵が CI、手元の `.env`、チャットに散らばり、漏れたときに全部を数時間で替えられません | 正本を 1 か所に決め、鍵の一覧と自動の入れ替えを用意します（[開発](05-development.md)） | 人が手元に写したものは追えません。入れ替えの仕組みがない外部サービスも残ります | 半年（〜30 人） |
| CI の業者そのものが破られる | 2022 年 12 月、CircleCI の社員の端末のマルウェアが、2 段階認証（種類の違う 2 つ以上の方法で本人を確かめる仕組み）済みのログイン状態を盗み、顧客が預けた環境変数（実行中のプログラムに外から渡す設定の値）や鍵に届きました。顧客は、預けた鍵をすべて替えるよう求められました | 業者には長期の鍵を預けず、OIDC を使います。預けた鍵の一覧と、まとめて替える手順を持ちます | 替え終わるまでの時間 | 半年（〜30 人） |

## C-2 部品と供給網

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 自分を広げる悪い部品（ワーム） | 2025 年 9 月の Shai-Hulud は、500 を超える npm の部品に入り込みました。2025 年 11 月の 2.0 はインストール前の命令（`preinstall`）で動き、鍵をさらすリポジトリが 2 万 5,000 を超えました | 公開直後の版を入れず、インストールのときの命令を絞ります（[開発](05-development.md)）。npm v12（2026 年 7 月）では、依存先のインストールの命令が既定で止まり、`npm install-scripts approve` で許可したものだけが動きます | 許可した部品が乗っ取られれば動きます。部品を実際に使うコードの中の悪いコードは動きます | 全期間 |
| 保守者の端末やアカウントが乗っ取られる | 2026 年 3 月 31 日、`axios@1.14.1` と `0.30.4` に、遠隔操作の仕組みを入れる偽の依存 `plain-crypto-js` が足されました。保守者の npm アカウントが乗っ取られ、盗んだトークンで手作業で公開され、実行後は自分の痕跡を消しました | 版を固定するファイル（`yarn.lock` など）の差分で、新しく増えた間接の依存を必ず見ます。待ちの期間を置きます（[開発](05-development.md)）。EDR を入れる時期には、開発の端末にも入れます（[端末](04-devices.md)） | 正規のアカウントから出た版は、見た目では見分けにくいです | 全期間 |
| 何年もかけて信頼を得た人の裏口 | 2024 年 3 月、`xz-utils` 5.6.0 と 5.6.1 の配布物に裏口が見つかりました。SSH（サーバーに遠隔で入るための仕組み）のログインが遅いことに気づいた人が、偶然見つけました | 部品の一覧（SBOM）をリリースごとに残し、「その版を入れているか」にすぐ答えられるようにします。基本のイメージは、安定版をダイジェストで固定します | 読んで見抜ける種類の攻撃ではありません。見つかるかどうかは運もあります | 半年（〜30 人） |
| 正しい来歴の付いた悪い版 | 2026 年 5 月 11 日、TanStack の 42 の部品の 84 の版が、正規の公開の仕組みを通り、正しい来歴の証明付きで出されました。外部のプルリクエスト（変更を取り込んでもらう依頼）のコードで CI のキャッシュ（次の実行を速くするために取っておく中間のファイル）を汚し、公開のジョブのメモリから OIDC のトークンを抜いていました | 来歴は「どこで作られたか」の証明で、「安全か」の証明ではないと理解します。公開の信頼の条件を、リポジトリ全体ではなく、特定のワークフロー（自動で動く処理）と環境に絞ります。npm の段階公開を使い、2 段階認証付きの人の承認を経ないと公開されないようにします。段階公開を入れても、前からあるトークンの直接の公開の権限はそのまま残るので、古いトークンと直接の公開の道も止めます | 承認する人が中身を見なければ通ります。段階公開だけのトークンでも、タグの付け替えなどはできます | 半年（〜30 人） |
| 社内の名前の部品が外から入る | 社内だけの部品の名前が公開の登録先にも登録され、そちらが入ります（依存関係の取り違え） | 社内の部品は自社のスコープ（`@社名/`）にし、スコープごとに取りに行く先を `.npmrc` で固定します。公開の npm で、同じスコープを先に取っておきます | 1 つのリポジトリの設定の漏れ | 半年（〜30 人） |
| 実在しない部品の名前 | コードを書く AI は、商用のモデルで平均 5.2% 以上、公開のモデルで 21.7% 以上の割合で、実在しない部品の名前を出しました（2025 年の論文） | 新しい部品の追加は人が確かめます。公開日、利用者の数、作者を見てから入れます | 正規の名前で出された、新しい悪い部品 | 創業期（〜10 人） |
| 外から読み込むスクリプトの持ち主が変わる | 2024 年 2 月に `polyfill.io` の名前と配布が売られ、6 月に、埋め込んでいた 10 万を超えるサイトの利用者を悪いサイトへ飛ばしていたことが報告されました | 外の JS（JavaScript。ブラウザーで動くプログラム）は自社で配ります。読み込むなら、中身の一致を確かめる指定（SRI、`integrity` 属性）と、読み込める先の制限（CSP の `script-src`）を使います | 動的に作られるスクリプトには、中身の一致の確かめが使えません | 半年（〜30 人） |
| エディターの拡張機能が乗っ取られる | 2026 年 5 月、GitHub は、社員の端末に入った悪い VS Code の拡張機能を通じて、約 3,800 の社内のリポジトリが持ち出されたと認めました。2025 年 7 月には、Amazon Q Developer の VS Code 拡張 1.84.0 に悪いコードが混入しました（文法の誤りで動きませんでした） | VS Code の `extensions.allowed`（端末の管理では `AllowedExtensions` の方針、1.96 以降）で、入れてよい拡張機能を絞ります。開発の端末に本番の鍵を置きません（[開発](05-development.md)） | 許可した拡張機能の更新が乗っ取られた場合 | 半年（〜30 人） |
| 公開されたイメージや道具そのものが乗っ取られる | 2026 年 3 月、脆弱性の検査の道具 Trivy の本体 v0.69.4 と、Docker Hub のイメージ v0.69.5 と v0.69.6 が、悪い版として出されました。前の事故の後の鍵の入れ替えが一度に行われず、そのすきまを使われた可能性があると、開発元は説明しました | イメージは `FROM 名前@sha256:...` のダイジェストで固定します。事故の後は、漏れた範囲の古い鍵を一斉に無効にし、入り込まれた道を閉じてから、新しい鍵を作って配ります（[事故のとき](09-incident.md)） | ダイジェストを更新する作業そのもの | 半年（〜30 人） |
| コンテナから外へ抜けられる | 2024 年 1 月、`runc` の欠陥（CVE-2024-21626）で、悪いイメージを動かしたときにも、悪い Dockerfile から作ったときにも、ホストへ抜けられました。1.1.12 で直りました | `runc` と BuildKit を更新します。信頼できない Dockerfile は、使い捨ての隔離した場所で作ります。作業ごとに仮想化で隔てて動かす基盤（Fargate など）を使います | まだ公表されていない欠陥 | 1 年（〜100 人） |
| すでに悪用されている脆弱性が残る | 2025 年 12 月 3 日に公表された React Server Components の欠陥（CVE-2025-55182、深刻度 10.0）は Next.js にも及び、2 日後の 5 日に CISA の悪用確認済みの一覧に載りました | 修正の期限を決めます（外から触れる場所で悪用が確認されたものは数日以内など）。Dependabot のセキュリティ更新を使います。SBOM で、影響する場所にすぐ答えます | 公表から悪用まで日の単位なので、修正が間に合わない時間があります | 全期間 |

## C-3 GitHub Actions と CI

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 外部のアクションのタグを書き換えられる | 2025 年 3 月の tj-actions に続き、2026 年 3 月 19 日には `trivy-action` の 77 のタグのうち 76 が、悪いコミット（変更を履歴に記録すること。ここではその記録）に付け替えられました | コミットの値で固定し、組織の方針で固定を強制します（[開発](05-development.md)）。自社のリリースは、タグと成果物を書き換えられないリリース（2025 年 10 月 28 日に一般提供）にします | 固定したアクションが、中で固定していない別のものを取りに行く場合 | 創業期（〜10 人） |
| 外部のプルリクエストのコードが、本体の権限で動く | `pull_request_target` で外部のコードを取ってきて動かします（2026 年の TanStack） | 原則使いません（[開発](05-development.md)）。`actions/checkout` v7（2026 年 6 月 18 日）は、この場合に外部のコードを取ってくることを既定で拒みます。公開リポジトリでは、2026 年 12 月 2 日から `pull_request_target` が既定で止まります | 非公開と社内のリポジトリは、既定の停止の対象外です。`run:` の中の `git` や `gh` での取得、`issue_comment` などの別のきっかけは残ります | 全期間 |
| 外の人が書いた文字が命令に化ける | 課題の題名やブランチ（本流から分けて変更を進める、作業の枝）の名前を、そのままスクリプトや AI への指示に埋め込みます（2024 年 12 月の Ultralytics はブランチの名前から、2026 年 2 月の Clinejection は課題の題名から） | 外から来た値は {% raw %}`${{ }}`{% endraw %} で直接埋めず、いったん環境変数に入れてから使います（GitHub の公式の勧め）。`zizmor` や `actionlint` で検査します。AI のジョブは [AI コーディングエージェント](06-ai-agents.md)の章を見てください | 新しい種類の埋め込み | 創業期（〜10 人） |
| CI のキャッシュを汚される | 権限の低いジョブが書いたキャッシュを、公開のジョブが読みます。キャッシュの書き込みは `contents: read` でもできました（TanStack） | 公開や反映のジョブではキャッシュを戻さず、まっさらな状態から作ります。信頼の度合いの違うワークフローで、キャッシュのキーを分けます | 既定のブランチのキャッシュは、ほかのブランチからも読めます | 半年（〜30 人） |
| トークンの権限が広すぎる | 2025 年 8 月に報告された AWS CodeBuild の件（CodeBreach、2026 年 1 月公表）では、実行を許す利用者の指定が正規表現の前後を固定しておらず、なりすましたアカウントから、管理者の権限を持つトークンを奪えました | 既定の権限を読み取りにし、ジョブごとに `permissions:` を書きます（[開発](05-development.md)）。自動の処理は、個人のトークンではなく GitHub App で行います。CodeBuild は正規表現を `^` と `$` で固定し、プルリクエストの承認の関門を使います | 権限は少しずつ広がる方へ戻ります | 創業期（〜10 人） |
| 乗っ取ったアカウントで悪いワークフローを足される | 2025 年 9 月、327 人のアカウントで 817 のリポジトリに「Github Actions Security」という偽のワークフローが足され、3,325 件の秘密情報が盗まれました（GhostAction） | `.github/workflows/` に CODEOWNERS を付け、ブランチの規則で「コードの持ち主のレビューを求める」を有効にします（置くだけでは承認は必須になりません）。本番の秘密情報は、承認者付きの環境に置きます（非公開のリポジトリでは Enterprise が要ります。それまでは [AI コーディングエージェント](06-ai-agents.md)の章の代案を使います。[開発](05-development.md)も参照） | 管理者の権限ごと乗っ取られた場合 | 半年（〜30 人） |
| 共用のセルフホストのランナー（自社で用意し、CI の処理を動かす機械） | 外部の人のプルリクエストが常駐のランナーで動き、そこに残った鍵を読まれ、居座られます | 公開のリポジトリでは、セルフホストを使いません（GitHub の公式の勧め）。使うなら 1 回ごとに使い捨てにし、ランナーの組を特定のリポジトリに限ります | ランナーから、その下の基盤や社内の網への移動 | 1 年（〜100 人） |
| 公開用の鍵が盗まれる（npm、PyPI） | 盗んだ長期のトークンで直接公開します（Shai-Hulud、Cline）。Ultralytics では、無効にしていない PyPI のトークンが残っていて、2 回目の公開に使われました | npm と PyPI の信頼された公開（OIDC）にし、古いトークンを消します。npm の「段階公開だけ」の権限のトークン（2026 年 9 月 18 日）なら直接の公開はできず、人の 2 段階認証付きの承認が要ります。前からあるトークンの直接の公開の権限は残るので、それも止めます | 実行中のメモリから OIDC のトークンを抜かれること（TanStack） | 半年（〜30 人） |
| 作った物を、反映までの間に差し替えられる | ECR のタグや S3 の成果物を、後から上書きされます | ECR のタグを変更できない設定（[AWS のドキュメント](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html)）にし、反映はダイジェストで指定します。来歴の証明（`actions/attest-build-provenance`。非公開のリポジトリでは Enterprise Cloud が要ります）を付け、`gh attestation verify` で確かめます | 来歴は、元のソースの安全を保証しません | 1 年（〜100 人） |
| 事故のとき、影響の範囲を答えられない | 「どの版を、いつ、どこで入れたか」が分からず、全部を作り直すことになります | SBOM をリリースごとに残します。版を固定するファイルの履歴と CI の記録を長めに残します | 開発者の端末でその場で動かした `npx` などは残りません | 半年（〜30 人） |

## C-4 AWS の基盤

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| ルートユーザー（AWS のアカウントを作ったときの、特に強い権限を持つ最初の利用者）の悪用 | ルートのメールを乗っ取られ、パスワードを再設定されます。ルートのアクセスキーが残っています | ルートは使いません（[開発](05-development.md)）。Organizations のルートの一元管理で、メンバーのアカウントのルートの認証情報を消します（新しく作るアカウントは最初から持ちません）。管理アカウントのルートにはセキュリティキーを付け、使われたら通知します | 管理アカウントのルートは残ります。ルートのメールを受ける箱の守りも要ります | 創業期（〜10 人） |
| アカウントの分け方が粗い | 開発の権限で本番も触れます | 用途ごとにアカウントを分けます（[開発](05-development.md)） | アカウントをまたいで共有する資源 | 創業期（〜10 人） |
| 権限が広すぎる | 全員が管理者の権限を持つのが当たり前になります | 役割ごとの許可セット（Identity Center で、役割ごとに決めた権限の組み合わせ）を使います（[人と ID](02-identity.md)、[開発](05-development.md)）。IAM Access Analyzer の、使われていないアクセスの検出で削ります | 例外が少しずつ増えます | 半年（〜30 人） |
| データが公開される | S3 のバケット（ファイルを入れておく入れ物）、EBS のスナップショット（ある時点のデータを丸ごと写したもの）、AMI（サーバーを立てるための、OS（Windows や Linux のような、機械を動かす土台のソフト）などをまとめた型）を、間違って公開します | アカウント単位で S3 の公開を止める設定と、スナップショットと AMI の公開を止める設定を入れます。本番のバケットで組織の外からの読み取りを拒否するのは、1 年の時期に、必要な読み取りの経路を試してから行います（[開発](05-development.md)） | 署名付きの URL（有効な間、持っている人が指定の操作をできるリンク）、CloudFront の設定の誤り | 創業期（〜10 人） |
| 名前を当てられる資源の先取り | 2024 年 8 月、AWS のサービスが自動で作るバケットの名前を当て、まだ使っていないリージョン（AWS がデータセンターを置く地域ごとの区分）で先に作っておくと、テンプレートの書き換えなどから、アカウントの乗っ取りにまでつながりうると報告されました（Bucket Monopoly。AWS は対象のサービスを直しました） | サービスのロール（AWS のサービスが借りて使う権限のまとまり）の方針に `aws:ResourceAccount` の条件を付け、自社のバケットにしか触れないようにします。他社や AWS の持つ資源を使う処理もあるので、先に試してから入れます。バケットの持ち主を確かめる指定（`--expected-bucket-owner`）を使います | 自作の道具やオープンソースの部品に、同じ癖が残ります | 1 年（〜100 人） |
| メタデータから認証情報を抜かれる | アプリの欠陥（SSRF）で、EC2 のメタデータからロールの認証情報を取られます。OWASP Top 10:2025 では、SSRF はアクセス制御の不備（A01）にまとめられました | 古い方式（IMDSv1）を止め、トークンの要る IMDSv2 を必須にします（`HttpTokens` を `required`）。必須にする前に、実際に動いている処理で動くことを確かめます（コンテナでは、ホップの上限を上げる必要がある場合もあります） | ほかの社内の API（プログラムからサービスを使うための窓口）への SSRF | 半年（〜30 人） |
| 管理の入口が開いている | SSH や RDP、データベースのポートを全世界に開けます | SSH を使わず、Session Manager で入ります（[開発](05-development.md)）。AWS Config の [`restricted-ssh`](https://docs.aws.amazon.com/config/latest/developerguide/restricted-ssh.html) などの規則で、開いたものを見つけます | 外に公開が必要な入口そのもの | 創業期（〜10 人） |
| 暗号の鍵を消されて読めなくなる | KMS（AWS で暗号の鍵を管理するサービス）の鍵の削除を予約され、待ちの期間が過ぎると、データを二度と読めなくなります | SCP で、`kms:ScheduleKeyDeletion` を決めた役割以外には拒否します。削除待ちに入った時点で、その鍵は暗号の処理に使えなくなります。待ちの期間（7〜30 日、既定 30 日）は長くし、削除待ちの鍵が使われようとしたら警報を出します | AWS の外で持つ鍵の素材 | 半年（〜30 人） |
| 使っていないリージョンを隠れ場所にされる | 見ていないリージョンで、採掘のためのインスタンスを立てられます | SCP の `aws:RequestedRegion` で、使わないリージョンを拒否します（全体で使うサービスは除きます）。GuardDuty は、創業の日から全リージョンで動かします（[開発](05-development.md)の手順 3）。半年の時期に行うのは、使わないリージョンの拒否と、GuardDuty が全リージョンで動いていることの点検です | IAM や CloudFront など、リージョンのないサービス | 半年（〜30 人） |
| 請求を膨らまされる | 採掘（C-1 の実例）や、外からの大量の要求で膨らみます。S3 は 2024 年 8 月から、組織の外からの拒否された要求（403）を課金しなくなりました | コストの異常検知と予算の通知を入れます。AWS Budgets の予算の動作で SCP や IAM の方針を自動で当てるのは、開発の環境の新しい資源の作成など、試した操作に限ります（本番の復旧や増設を止めないためです）。本番は、通知と承認から始めます。使わない GPU などの上限（サービスクォータ）は、下げられることを確かめたものだけ下げます | 請求に反映されるまでの遅れ。利用額の上限で自動に止まる仕組みはありません | 創業期（〜10 人） |
| 記録が足りない、消される | 記録の保存期間が切れていて、原因が分かりません。同じアカウントの中の記録を消されます | 組織全体の CloudTrail を、ログの保管用のアカウントの、消せない場所に集めます（[開発](05-development.md)）。機密のバケットでは、データイベントも取ります | データイベントの費用 | 創業期（〜10 人） |
| 警報が誰にも届かない | GuardDuty は動いているが、通知の先がない状態です | GuardDuty と Security Hub の結果を、EventBridge で当番に届けます。少人数のうちは、外部の監視の会社に任せます | 誤った警報に慣れること。夜と休日 | 半年（〜30 人） |
| インフラのコードの設定の誤り | Terraform や CDK で開けたものが、そのまま本番に出ます | `checkov` や `trivy config` を必須の検査にし、`terraform plan` の差分をレビューします | 規則にない種類の誤り | 半年（〜30 人） |
| 管理画面での手作業の変更 | 本番を手で変え、コードと実際がずれます | 人の本番の権限は読み取りにし、変更は CI の反映だけで行います（[開発](05-development.md)）。AWS Config で、変更とずれを見つけます | 緊急のときの例外 | 半年（〜30 人） |

## C-5 本番の運用と復旧

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 本番にいつでも入れる人が多い | 常に持っている管理の権限が、乗っ取りの入口になります | 段階ごとに本番に触れる人を絞り、1 年で一時的な権限に移します（[開発](05-development.md)） | 中身を見ない承認 | 全期間 |
| 緊急用の入口がない、試していない | 認証の基盤が落ちたときに、誰も入れません | 想定する障害を決めて緊急用の入口を用意し、使われたら通知し、定期的に試します（[開発](05-development.md)） | 緊急用の認証情報そのものの盗難 | 半年（〜30 人） |
| 人や AI が本番の資源を消す | 片付けのつもりの操作や、指示の取り違えで消します | RDS と DynamoDB の削除保護、CloudFormation の `DeletionPolicy: Retain` と、置き換えのときも残す `UpdateReplacePolicy: Retain`、Terraform の `prevent_destroy`（定義ごと消す変更には効かないので、その差分はレビューで止めます）、S3 のバージョニング（ファイルの古い版を残す設定）を入れます。データベースは時点の復元を先に有効にし、保持の期間と、実際に戻せることを試します。AI には本番の鍵を渡しません（[AI コーディングエージェント](06-ai-agents.md)） | アプリの中のデータの削除や上書きは止まりません（データベースは時点の復元、S3 は古い版から戻します） | 創業期（〜10 人） |
| 身代金の攻撃で、先にバックアップを消される | 攻撃者は、まずバックアップを探して消します | AWS Backup のバックアップを別のアカウントに置きます。論理的に隔てた保管庫は、削除を禁じる設定（Vault Lock の、後から誰も外せない方式）が最初から付き、ほかのアカウントと共有して戻せます。別のリージョンにも写します | 期間が過ぎるまで、自分でも消せません。費用もかかります | 半年（〜30 人） |
| 戻せることを試していない | 2024 年 5 月、Google Cloud の内部の設定の誤りで、豪州の年金基金 UniSuper の私設のクラウドが丸ごと消えました。同じリージョンの別のストレージにあったバックアップと、他社のバックアップのソフトが、復旧を助けました | 戻すまでの時間と、失ってよいデータの幅を決め、四半期ごとに実際に戻して試します。AWS Backup の復元の試験の機能を使います | 試していない種類の障害 | 半年（〜30 人） |
| リージョンの障害 | 2025 年 10 月 19〜20 日、us-east-1 で DynamoDB の DNS の管理の競合から空の記録ができ、EC2、Lambda、IAM の管理画面へのログインなどに、約 14 時間半にわたって影響が広がりました | 複数のゾーンを基本にし、重要な道筋だけ別のリージョンに待機を置きます。障害を知らせるページは AWS の外に置きます | 費用。us-east-1 にある管理の仕組みへの依存 | 1 年（〜100 人） |
| 設定の配布で全体が落ちる | 2025 年 11 月 18 日、Cloudflare でデータベースの権限の変更から機能のファイルがほぼ 2 倍になり、上限を超えて中継の仕組みが落ちました。攻撃ではありませんでした | 設定もコードと同じく検査し、少しずつ配ります。AWS AppConfig の配布の段階と警報による自動の巻き戻し、CodeDeploy のカナリア（新しい版を、まず一部にだけ出して様子を見る方法）を使います | 想定外の入力 | 1 年（〜100 人） |
| 本番のデータを持ち出す | 調査のために、本番のデータを手元に落とします | 端末に落とさず、本番の中で読み取りで調べます（半年）。スナップショットの共有と書き出しを SCP で止めるのは、1 年の時期です（[開発](05-development.md)） | 画面の写し | 半年（〜30 人） |
| 障害の調査で個人情報が見える | ログの中のメールアドレスやカード番号が見えます | ログに書きません。CloudWatch Logs のデータ保護で隠し、`logs:Unmask` は別の役割にします（[開発](05-development.md)） | 形の決まっていない個人情報 | 半年（〜30 人） |
| 開発の環境に本物のデータが写る | マスクしていない写しが漏れます | マスクした写しか、作り物のデータを使います（[開発](05-development.md)） | 組み合わせで個人が分かること | 1 年（〜100 人） |
| 退社や契約の終わりで権限が残る | GitHub、AWS、外部のサービスの権限が消えません | 退社の手順で、当日に入口と鍵を止めます（[人の管理](03-people.md)）。ID の元で止めると、連携先も止まる形にします。アカウントの削除は、データを引き継ぎ、保存の義務がないことを確かめてから行います（[リスク一覧 E](15-risks-data.md) の E-6） | 個人の端末に残った写し | 全期間 |

## C-6 自社の製品

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 認可（その人がそのデータや操作を使ってよいかの判断）の不備、テナントの混ざり | 要求の中のデータの ID（データを指す番号）を書き換えると、他社のデータが見えます。OWASP Top 10:2025 の 1 位は、アクセス制御の不備です | 認可を画面や中継の層だけでなく、データを取る層でも確かめます（PostgreSQL の Row Level Security など）。キャッシュのキーにテナントを含めます。入口ごとの認可の自動テストを用意します | 新しく足した入口 | 全期間 |
| 顧客のアカウントの乗っ取り | 2024 年、Snowflake の顧客の環境に入るのに使われたアカウントの 79.7% 以上で、認証情報が以前に漏れていました。主な流出経路は情報窃取型マルウェアでした。2 段階認証がなく、4 年間替えていない認証情報もありました | 顧客にパスキーか 2 段階認証を用意し、管理者には必須にします。漏れたパスワードと照合します。ログインの試行の回数を制限します | 盗まれたログイン状態（クッキー）での入り込み | 半年（〜30 人） |
| ログイン状態を盗まれる | 盗まれたクッキーがまだ有効で再利用できれば、そのまま入られることがあります | セッションを短くし、重要な操作の前にもう一度認証を求めます | 利用者の端末そのものの乗っ取り | 半年（〜30 人） |
| 設定の誤りと、失敗したときに開いたまま | OWASP Top 10:2025 で、設定の誤りが 2 位に上がりました。例外の扱いの誤り（失敗したときに開いたままになるなど）が、10 位に新しく入りました | 失敗したら閉じる側に倒します。デバッグ用の入口を本番で止めます | 想定していない例外 | 全期間 |
| 部品の供給網そのもの | OWASP Top 10:2025 は、3 位に「ソフトウェアの供給網の失敗」を置きました | C-2、C-3 の対策 | C-2、C-3 の残り | 全期間 |
| 大量の要求、使いすぎ | 1 つの顧客や攻撃者が、資源を使い切ります | テナントごとの回数の制限、一覧の取得の上限、API Gateway の流量の制限、AWS WAF の回数の制限を入れます | 正規の大口の利用との見分け | 1 年（〜100 人） |
| 大量の要求で止められる（DDoS） | 帯域や処理を埋められ、費用も膨らみます | CloudFront の後ろに置き、元のサーバーを直接見せません。規模が大きくなれば、Shield Advanced を検討します | 帯域と費用 | 1 年（〜100 人） |

## C-7 手続き

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 修正の期限がない | 脆弱性の修正が後回しになります | 悪用の確認（CISA の一覧）、深刻度、外から触れるかで期限を決めた表を作ります（悪用されているものは最初から直します。C-2 の行）。Amazon Inspector と Dependabot で見つけます | 公表から悪用までが短いもの（C-2） | 半年（〜30 人） |
| 脆弱性の報告の窓口がない | 見つけた人が、知らせる先がありません | `/.well-known/security.txt`（[RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)）を置きます。公開のリポジトリでは、GitHub の非公開の脆弱性の報告を有効にします。非公開のリポジトリや製品には、別の窓口（専用のメールアドレスなど）を書きます | 質の低い報告の増加 | 半年（〜30 人） |
| 侵入の試験が一時点だけ | 試験の後の変更は見ていません | 年に一度の外部の試験に加え、大きな変更のときに範囲を決めて試します | 試験の後の変更 | 1 年（〜100 人） |
| 全体の基準がない | 何が足りないかが分かりません | CIS AWS Foundations Benchmark や AWS Security Hub の基本の基準、OpenSSF Scorecard、NIST の安全な開発の枠組み（[SSDF、SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)）で点検します | 基準を満たすことと、安全であることは別です | 1 年（〜100 人） |

## 関連ページ・出典

このサイトの関連ページ:

- [開発 ― 鍵を端末と CI に置かない](05-development.md)
- [AI コーディングエージェント](06-ai-agents.md)
- [事故のとき](09-incident.md)
- [リスク一覧 D: AI とエージェント](14-risks-ai.md)
- 脅威マップ: [サプライチェーン系の攻撃と対策](../security-supply-chain.md)、[クラウド](../security-cloud.md)、[バックエンド](../security-backend.md)、[フロントエンド](../security-frontend.md)
- [個人と少人数のチームのマルウェア対策](https://singularitysociety.org/articles/blog/2026-12-29-malware-protection-small-teams/) ― npm などを経由するマルウェア、感染したときの手順。
- [AWS で実践する脆弱性診断](https://singularitysociety.org/articles/blog/2026-12-28-aws-security-vulnerability-assessment/)と[AWS で実践するペネトレーションテスト](https://singularitysociety.org/articles/blog/2026-12-28-aws-security-penetration-test/) ― 漏れたアクセスキー 1 本からどこまで届くかを試す。
- [AWS で実践する NW・WAF・EDR の設計構築](https://singularitysociety.org/articles/blog/2026-12-28-aws-security-infrastructure/)
- [AWS で実践するセキュリティアドバイザリー](https://singularitysociety.org/articles/blog/2026-12-28-aws-security-governance/) ― 規程を紙ではなく設定で守らせる。
- 元の記事: [オフィスのない会社のセキュリティ](https://singularitysociety.org/articles/blog/2026-12-29-remote-company-security/)

外部の出典:

- [EMERALDWHALE（Sysdig）](https://www.sysdig.com/blog/emeraldwhale)
- [AWS の採掘の件（TechRadar）](https://www.techradar.com/pro/security/aws-systems-targeted-by-crypto-mining-scam-using-hijacked-iam-credentials)
- [ArtiPACKED（Unit 42）](https://unit42.paloaltonetworks.com/github-repo-artifacts-leak-tokens/)
- [CircleCI 事故報告](https://circleci.com/blog/jan-4-2023-incident-report/)
- [npm の広域侵害（CISA）](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem)
- [Shai-Hulud 2.0（Wiz）](https://www.wiz.io/blog/shai-hulud-2-0-ongoing-supply-chain-attack)
- [npm v12 の変更（GitHub）](https://github.blog/changelog/2026-06-24-upcoming-breaking-changes-for-npm-v12/)
- [npm install-scripts](https://docs.npmjs.com/cli/v12/commands/npm-install-scripts)
- [axios の侵害（Trend Micro）](https://www.trendmicro.com/en/research/26/c/axios-npm-package-compromised.html)
- [xz の裏口（oss-security）](https://www.openwall.com/lists/oss-security/2024/03/29/4)
- [TanStack の侵害（Snyk）](https://snyk.io/blog/tanstack-npm-packages-compromised)
- [npm の段階公開（GitHub）](https://github.blog/changelog/2026-05-29-staged-publishing-and-new-install-time-controls-for-npm/)
- [部品名の幻覚（USENIX Security 2025）](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen)
- [polyfill.io（Sansec）](https://sansec.io/research/polyfill-supply-chain-attack)
- [GitHub 社内リポジトリの侵害（ITPro）](https://www.itpro.com/security/github-internal-repositories-exfiltrated-via-malicious-vs-code-extension)
- [AWS-2025-015](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/)
- [VS Code の拡張機能の管理](https://code.visualstudio.com/docs/enterprise/extensions)
- [Trivy の侵害（GHSA-69fq-xp46-6x23）](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)
- [Leaky Vessels（Snyk）](https://labs.snyk.io/resources/leaky-vessels-docker-runc-container-breakout-vulnerabilities/)
- [React2Shell（Rapid7）](https://www.rapid7.com/blog/post/etr-react2shell-cve-2025-55182-critical-unauthenticated-rce-affecting-react-server-components/)
- [immutable releases（GitHub）](https://github.blog/changelog/2025-10-28-immutable-releases-are-now-generally-available/)
- [SHA 固定の方針（GitHub）](https://github.blog/changelog/2025-08-15-github-actions-policy-now-supports-blocking-and-sha-pinning-actions/)
- [actions/checkout v7（GitHub）](https://github.blog/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout)
- [pull_request_target の既定の停止（GitHub）](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2)
- [Ultralytics の分析（PyPI）](https://blog.pypi.org/posts/2024-12-11-ultralytics-attack-analysis/)
- [Actions の安全な使い方（GitHub Docs）](https://docs.github.com/en/actions/reference/security/secure-use)
- [CodeBreach（Wiz）](https://www.wiz.io/blog/wiz-research-codebreach-vulnerability-aws-codebuild)
- [GhostAction（GitGuardian）](https://blog.gitguardian.com/ghostaction-campaign-3-325-secrets-stolen/)
- [段階公開だけのトークン（GitHub）](https://github.blog/changelog/2026-09-18-stage-only-npm-tokens-for-safer-automation)
- [ルートユーザーの一元管理（AWS）](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html)
- [Bucket Monopoly（Aqua）](https://www.aquasec.com/blog/bucket-monopoly-breaching-aws-accounts-through-shadow-resources/)
- [OWASP Top 10:2025](https://top10.owasp.org/2025/0x00_2025-Introduction)
- [IMDS（AWS）](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [KMS の鍵の削除（AWS）](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html)
- [S3 のエラーの課金の変更（AWS）](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-no-charges-several-http-error-codes)
- [Budgets の予算の動作（AWS）](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)
- [論理的に隔てた保管庫（AWS）](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html)
- [GCVE の事故（Google Cloud）](https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident)
- [us-east-1 の障害（AWS）](https://aws.amazon.com/message/101925/)
- [2025 年 11 月 18 日の障害（Cloudflare）](https://blog.cloudflare.com/18-november-2025-outage/)
- [Snowflake の件（Google Threat Intelligence）](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion)
- [SCP の説明（AWS）](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
