---
title: "リスク一覧 B ― 端末、ブラウザー、ネットワーク、メールとドメイン"
parent: "オフィスのない会社のセキュリティ ― 数人から 100 人まで、ゼロから固める"
grand_parent: "開発の心得"
nav_order: 13
---

# リスク一覧 B ― 端末、ブラウザー、ネットワーク、メールとドメイン

> 全体 → [オフィスのない会社のセキュリティ](README.md) ／ 攻撃の側から見た分類 → [セキュリティ脅威マップ](../README.md)

オフィスのない会社では、社員の端末とブラウザー、自宅の回線、会社のドメイン（`example.com` のような、インターネット上の会社の名前）とメールが、そのまま会社の入口になります。このページでは、その入口ごとのリスクを並べます。

表の読み方（各列の意味と、時期の目安の考え方）は、[リスク一覧 A](11-risks-people.md) の「表の読み方」を見てください。

## このページの言葉

- **OS**: 端末の基本のソフトウェア（macOS、Windows など）です。
- **MDM**: 会社が端末の設定を遠隔で配り、管理する仕組みです。
- **EDR**: 端末の動きを記録し、怪しい動きを見つけて止める仕組みです。
- **FileVault と BitLocker**: Mac と Windows の、ディスク全体を暗号化する機能です。
- **情報窃取型マルウェア**: 端末に入り、保存されたパスワードやログイン中の状態を盗む悪いソフトです。
- **クッキー（ログイン中の状態）**: ログインした後、しばらく入り直さずに使えるよう、ブラウザーが持つデータです。盗まれたものが有効で、ほかの端末から再利用できれば、パスワードなしで入られることがあります。
- **脆弱性**: ソフトウェアの弱点で、攻撃に使えるものです。
- **npm**: JavaScript の部品を配る仕組みです。
- **ゼロデイ**: 修正がまだ出ていない脆弱性のことです。
- **セキュリティキー**: USB などで差す、本人確認用の小さな機器です。
- **パスキー**: 端末などに保存した鍵でログインする方式です。鍵は、端末の指紋や顔、暗証番号などで使います。パスワードの代わりにも、追加の確認にも使えます。登録したサイトでしか働きません。
- **ランサムウェア**: データを暗号化して使えなくし、身代金を求める悪いソフトです。
- **DNS**: ドメイン名を、通信先のサーバーの場所に変える仕組みです。
- **CNAME**: DNS の記録の一種で、ある名前を別の名前へ向けるものです。
- **TLS 証明書**: 接続先のドメインを確かめ、通信を暗号化するための証明書です。サイトの運営者が信頼できることまでは示しません。
- **SPF、DKIM、DMARC**: 自社のドメインから送ったメールが本物であることを、受け取る側が確かめるための設定です。DMARC では、確かめられなかったメールの扱い（`p=none` は何もしない、`quarantine` は隔離、`reject` は拒否）を指定します。
- **BIMI**: 認証されたメールに、送り主のロゴを表示させる仕組みです。
- **ターミナル**: 命令を文字で打ち込んで、端末を操作する画面です。
- **`.env` ファイル**: 開発の設定や鍵を書いておく、手元のファイルです。
- **リポジトリ**: コードとその変更の履歴を置く場所です。
- **SMS**: 携帯電話の番号あてに届く短いメッセージです。
- **SSH の鍵**: サーバーや GitHub に安全に接続するための鍵です。
- **API**: プログラムからサービスを使うための窓口です。
- **VPN**: 離れた場所から、暗号化した通信で社内のネットワークにつなぐ仕組みです。

## B-1 端末そのもの

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 端末の紛失や盗難 | 電源の切れた端末からディスクを抜かれ、中のコードや認証情報を読まれます | FileVault と BitLocker を MDM で強制し、復旧用の鍵を会社が預かります（[端末](04-devices.md)） | ログインして使っている最中に奪われた端末 | 半年（〜30 人） |
| なくした端末や退社した人の端末を消去できない | 管理の外にある端末には消去の命令が届かず、会社のデータが残ります | 会社の端末に切り替えたら、配る前に自動登録の割り当てを済ませ、試しの端末で遠隔での消去を試します。届いた端末は、最初の登録の後、業務のデータを置く前に、管理の下にあることを確かめます（[端末](04-devices.md)）。それまでは、ディスクの暗号化と、なくしたらすぐ報告してログイン中の状態を切る手順で補います | ネットにつながらない端末。消去の前に写されたデータ | 半年（〜30 人） |
| 私物や家族と共用の端末で仕事をする | 2024 年の Snowflake の顧客を狙った事件で、Mandiant は、ゲームや海賊版の入手にも使われていた委託先の端末に情報窃取型マルウェアが入り、そこから認証情報が漏れた例を報告しました | 10 人を超えたら、会社の端末にします。端末の状態をログインの条件にするのは、その後に検討します（[端末](04-devices.md)） | 会社の端末を配れない委託先。条件をかけられないサービス | 半年（〜30 人） |
| OS とアプリの更新の遅れ | 公開された脆弱性が残ったまま使われます。自宅では、再起動しない人が見えにくくなります | MDM で、期限付きの更新を強制します（[端末](04-devices.md)） | 修正のない脆弱性。業務の都合で延ばす例外 | 半年（〜30 人） |
| 普段のアカウントに管理者の権限がある | マルウェアが高い権限で動き、守りの機能を止めます | 一般の権限にし、必要なときだけ一時的に上げます（[端末](04-devices.md)）。切り替える前に、別の管理の手段で権限を上げられ、戻せることを試します。Entra ID か Windows Server AD に参加した Windows の端末は、Windows LAPS で端末ごとの管理者のパスワードを自動で替えます。どちらにも参加しない端末（Google の管理で済ませる構成）は、端末ごとのパスワードの変更と保管を、別の方法で行います | 権限を上げている間の悪用。クッキーや SSH の鍵は、一般の権限でも盗まれます | 半年（〜30 人） |
| 感染に気づかない、記録が残らない | 自宅の端末は会社のネットワークの中にないので、後から何が起きたか分かりません | 人を置けるようになったら、EDR を全台に入れ、入っていることを MDM で確かめます（[端末](04-devices.md)） | 警報を見る人がいないこと。新しい手口 | 1 年（〜100 人） |
| 届いた USB 機器を挿す | 米国の FBI は、FIN7 が企業に USB 機器を郵送する手口を確認しています。挿すとキーボードとして認識されて命令を打ち込み、マルウェアを入れます | 届いた機器や拾った機器は挿さないと、最初から全員に伝えます。EDR や MDM での外部機器の制限は、それぞれを入れたときから行います（[端末](04-devices.md)） | キーボードを装う機器は、記憶装置の制限では止まりません | 全期間 |
| 端末にしかないデータ | 故障や盗難で、まだ送っていないコードや手元の文書が消えます | 文書は共有ドライブに置き、コードはこまめに GitHub に送ります | 端末のバックアップを取れば、それ自体が新しい漏えい元になります | 全期間 |
| 画面共有やのぞき見 | 会議中に `.env`、ターミナル、通知、別のタブが映ります。人のいる場所で、画面や会話を見聞きされます | 画面全体ではなくウィンドウを選んで共有し、共有中は通知を止めます。秘密情報を画面に出しません。映ったら、すぐに古い値を無効にしてから、新しい値を作ります（[事故](09-incident.md)） | 人の不注意。守られているかを確かめる方法がありません | 全期間 |

## B-2 マルウェアとだましの誘導

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 情報窃取型マルウェア | Microsoft は 2025 年 5 月、Lumma Stealer の基盤の約 2,300 のドメインを、裁判所の命令などに基づいて差し押さえ、停止、遮断したと発表しました。2025 年 3 月 16 日から 5 月 16 日までに、39 万 4,000 台を超える Windows の端末が感染していました | 鍵を端末に置かず、OS とブラウザーを更新します（最初から）。管理者の権限を外します（私物の時期は本人が設定します。外す前に、別の管理の手段で権限を上げ直せることを試します。半年で会社が強制します）。EDR を入れます（1 年）（[前提](00-premise.md)、[端末](04-devices.md)、[開発](05-development.md)） | 差し押さえの後も、攻撃者は戻ってきます。EDR が見逃す新しい系統もあります | 全期間 |
| 命令を貼り付けて実行させる手口（ClickFix）。Mac も対象 | Sophos は、2025 年 11 月から 2026 年 2 月にかけての手口を報告しました。ターミナルに命令を貼らせてパスワードを聞き出し、MacSync を入れるものです。盗む対象は、ブラウザーのデータ、キーチェーン、SSH の鍵、クラウドの認証情報などです | 「ターミナルに貼って直せ」という画面はすべて疑うと、全員に伝えます。EDR を入れる時期には、Mac にも入れます（[前提](00-premise.md)、[チェック表](10-checklist.md)） | 開発者は普段から命令を貼るので、正規の作業と見分けにくいです | 全期間 |
| ブラウザーのゼロデイ | 2025 年 3 月、Kaspersky は、Chrome の守りの囲いを抜ける CVE-2025-2783 を使った攻撃を見つけました。メールのリンクを開くだけで感染しました。Google は 3 月 25 日に修正しました | Chrome の `RelaunchNotification` と `RelaunchNotificationPeriod` で、更新の後の再起動を期限付きで求めます | 修正が出るまでの期間 | 半年（〜30 人） |
| ログインの状態（クッキー）を盗まれて、2 段階認証（種類の違う 2 つ以上の方法で本人を確かめる仕組み）を素通りされる | 盗まれたクッキーが有効で、再利用できれば、パスワードもパスキーも通らずに入られることがあります | Workspace のクッキーの盗用を防ぐ仕組み（DBSC）は、全アカウントで既定で有効ですが、守られるのは新しいセッション（ログインしてから切れるまでの、一続きの利用の状態）だけです。Context-Aware Access の条件「Allow access to apps only from DBSC-bound sessions」で、結び付いていない接続を拒めます。ただし、まず監視の設定で、対応していない端末や既存のセッションを確かめてから強制します。Mac が混ざる会社で一度に強制すると、入れない人が出ます（[人と ID](02-identity.md)、[端末](04-devices.md)） | Google の説明では、対象は Windows の Chrome 146 以降で、TPM（端末に組み込まれた、鍵を守る部品）が要ります。モバイルアプリや API は対象外です。拒否を有効にすると、対応していない端末の人は入れません | 1 年（〜100 人） |

## B-3 ブラウザーと開発の道具

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| ブラウザーの拡張機能の乗っ取り | 2024 年 12 月、Cyberhaven の社員が、Google を装って「ウェブストアから削除される」と警告するフィッシングに誘われ、偽のアプリに権限を許しました。そのウェブストアの権限で、悪意のある版 24.10.4 が自動の更新で配られました。同じ手口の被害は、ほかの数十の拡張機能にも及びました | Chrome の `ExtensionSettings` で、`*` を `blocked` にして既定で止め、使ってよい拡張機能だけを許します。`blocked_permissions` で、危ない権限を求めるものも止めます | 許可した拡張機能が、後から乗っ取られること | 半年（〜30 人） |
| 会社の端末のブラウザーに、個人のアカウントでログインする | 2023 年 10 月の Okta の事件では、社員が会社のノート PC の Chrome に個人の Google のプロファイルでログインし、そこに保存したサービス用のアカウントの認証情報が漏れました（Okta は、個人の Google のアカウントか個人の端末が侵害されたことを、最も可能性の高い経路としています）。134 の顧客のファイルが見られました | Chrome の `BrowserSignin` と `RestrictSigninToPattern` で、Chrome の主なプロファイルに使えるアカウントを、会社のドメインに限ります（[リスク一覧 A](11-risks-people.md) の A-2 の同じ事件の行も参照）。サービス用の認証情報は、ブラウザーに保存させません。本番のアプリが使うものは AWS Secrets Manager、人と開発のものは 1Password に置きます（[開発](05-development.md)） | 私物の端末やスマホへの持ち出し | 半年（〜30 人） |
| エディタの拡張機能 | 2025 年 10 月に見つかった GlassWorm は、見えない文字でコードを隠した拡張機能として、Open VSX などに広がりました。npm、GitHub、Open VSX の認証情報を盗んで、さらに悪い版を出しました | VS Code の `AllowedExtensions` の方針（設定 `extensions.allowed`）を MDM などで配り、入れてよい拡張機能を絞ります。知らないリポジトリは、制限モードで開きます（[人](03-people.md)） | 許可した拡張機能の乗っ取り。方針の届かない別のエディタ | 半年（〜30 人） |
| Docker Desktop の脆弱性 | 2025 年 8 月の CVE-2025-9074 では、コンテナ（アプリを、ほかと切り離した小さな環境に入れて動かす仕組み）から認証なしで Docker Engine の API に届き、Windows ではホストの C: ドライブ全体を読み書きできました。Enhanced Container Isolation を有効にしていても、防げませんでした。修正版は 4.44.3 です | Docker Desktop の版数を MDM でそろえ、修正版にすぐ上げます | 次の脆弱性。隔離の仕組みを信じすぎること | 半年（〜30 人） |

## B-4 ランサムウェアとクラウドの保管場所

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 端末で暗号化されたファイルが、Google ドライブに同期される | 端末のランサムウェアが暗号化したファイルが、Drive for desktop で上書きされて広がります | Google は 2025 年 9 月 30 日に、Drive for desktop でランサムウェアを見つけると同期を止め、ファイルを戻せる機能を、ベータとして発表しました。既定で有効で、Business Standard 以上などが対象です。別にバックアップも持ちます（[情報](07-information.md)） | 同期を通らない、API からの暗号化や削除 | 半年（〜30 人） |
| 漏れた AWS の鍵で、S3 のデータを暗号化し直される（SSE-C の悪用） | 2025 年 1 月、Halcyon は、Codefinger と呼ぶ集団の手口を報告しました。漏れた鍵の読み書きの権限で、攻撃者が作った鍵を使って SSE-C（利用者が渡した鍵で S3 に暗号化させる方式）で暗号化し直し、7 日で消える設定にして身代金を求めました。AWS に鍵は残らないので、攻撃者の鍵がなければ戻せません | AWS は 2026 年 4 月から、新しいバケット（S3 でファイルを入れておく入れ物）と、SSE-C のデータがないアカウントの既存のバケットで、SSE-C を既定で止めました。SSE-C のデータがあるアカウントの既存のバケットはそのままなので、`BlockedEncryptionTypes` で止まっているか確かめます。長期の鍵を持ちません（[開発](05-development.md)） | 鍵が漏れれば、削除や上書きなど、別の壊し方はできます。バックアップを、同じ権限で消せないようにします（[情報](07-information.md)） | 創業期（〜10 人） |

## B-5 自宅と外のネットワーク

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 自宅のルーターの乗っ取り | 2024 年 1 月 31 日、米国の CISA と FBI は、中国の国家が支援する Volt Typhoon が小さな事務所や家庭のルーターを乗っ取っているとして、製造元に欠陥をなくすよう求めました | 家庭のネットワークを信用しない作りにし、通信は端末とサービスの間で暗号化されている前提にします。古いルーターの買い替えを補助します | 社員の家の機器を、会社は管理できません | 全期間 |
| 家庭の回線で、名前の解決（DNS）を書き換えられる | ルーターの管理画面を乗っ取られ、偽のサーバーに案内されます | 端末側で暗号化した DNS の設定を、MDM で配ります。証明書の警告が出たら進みません | 社員の家の機器 | 1 年（〜100 人） |
| 公衆の Wi-Fi と偽のアクセスポイント | オーストラリア連邦警察は 2024 年 6 月、空港や国内線の機内で偽の無料 Wi-Fi を立て、偽のログイン画面で、メールや SNS のログイン情報を集めた疑いで、男を起訴したと発表しました | パスキーを使い（[人と ID](02-identity.md)）、Wi-Fi のログイン画面に会社のパスワードを入れません。スマホの通信を使います | 人が偽の画面に入力してしまうこと | 全期間 |
| VPN の装置の脆弱性 | 2024 年 1 月 19 日、CISA は緊急指令 ED 24-01 で、広く悪用されている Ivanti Connect Secure などの脆弱性への対処を、連邦機関に命じました | 自社で VPN の装置を持ちません（[前提](00-premise.md)）。社内の画面は、ID（社員が誰であるかを示すアカウント）と端末の状態を確かめてから開く仕組み（Cloudflare Access や Google の IAP など）で守ります | その仕組みを提供する会社への依存 | 全期間 |
| 家族の端末や家電と同じネットワーク | 同じネットワークの感染した機器から、端末に入ろうとされます | MDM で端末のファイアウォールを有効にし、共有の機能を切ります | 家庭のネットワークの構成 | 1 年（〜100 人） |

## B-6 スマホ

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 私物のスマホに、会社のメールやチャットが入る | なくしたときや退社のときに、会社のデータだけを消せません | Android は仕事用のプロファイル（Workspace の高度なモバイル管理は Business Plus 以上など）、iPhone は Apple のアカウントによる利用者登録で、会社のデータと個人のデータを分けます | 画面の撮影や、管理外のアプリへの写し | 1 年（〜100 人） |
| 公式のストアにある悪いアプリ | 2025 年 2 月、Kaspersky は、写真の文字を読み取って暗号資産の復元用の言葉を盗む SparkCat を、Google Play と App Store のアプリで見つけたと発表しました。App Store で情報窃取型のトロイの木馬（役に立つアプリを装って入り込む悪いソフト）を確認したのは初めてとしています | 秘密情報を写真に撮りません。写真へのアクセスを許すアプリを絞ります | 個人の側のアプリ | 全期間 |
| SMS の確認コードに頼る 2 段階認証 | 電話番号を乗っ取られたり、偽の画面にコードを入れさせられたりします | 2 段階認証を、Google では、パスキーとセキュリティキーに限ります（[人と ID](02-identity.md)）。SMS の誘導は [人](03-people.md) で扱います | 復旧の手続きを悪用されること | 創業期（〜10 人） |
| スマホの OS の更新の遅れ | 修正が配られても、私物のスマホは更新されません | 最低の OS の版を決め、下回る端末からは会社のアプリに入れなくします | 例外にする古い機種 | 1 年（〜100 人） |

## B-7 ドメイン、DNS、証明書

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| ドメインの登録事業者のアカウントの乗っ取り | 2024 年 7 月 9〜12 日、Google Domains から Squarespace に移った、少なくとも十数の組織のドメインが乗っ取られ、暗号資産の利用者を狙う偽のサイトに向けられました。原因の説明は、研究者と Squarespace で食い違っています | 登録事業者のアカウントを会社の管理の保管庫に置き、強い 2 段階認証を付けます（[情報](07-information.md)）。移管しない設定（ロック）を有効にします。`.com` などでは、変更のたびに電話で確かめる Verisign の Registry Lock も使えます | 登録事業者そのものの不備 | 創業期（〜10 人） |
| ドメインの期限切れ | 更新の知らせが辞めた人のメールに届き、気づかないまま切れます。ICANN の規則では、削除の前に名前の解決が止められるので、サイトもメールも止まります | 自動更新と複数年の契約にし、連絡先を、個人ではなく共有のグループのアドレスにします | 支払いのカードの期限切れ | 創業期（〜10 人） |
| 使わなくなった DNS の記録から、サブドメインを乗っ取られる | 2024 年 2 月、Guardio は SubdoMailing を報告しました。放置された CNAME の行き先の、期限の切れたドメインを取り直され、有名企業などの 8,000 を超えるドメインから迷惑メールが送られました。Microsoft は、乗っ取ったサブドメインで正規の TLS 証明書も取れると注意しています | サービスを消すときは、先に DNS の記録を消します。DNS の記録を定期的に見直し、行き先が自社のものかを確かめます | 外部のサービスに向けた記録の把握漏れ | 半年（〜30 人） |
| TLS 証明書の期限切れ | CA/Browser Forum の決定 SC-081v3 で、公開の証明書の最長の有効期間は、2026 年 3 月 15 日から 200 日、2027 年 3 月 15 日から 100 日、2029 年 3 月 15 日から 47 日になります。手作業の更新は続きません | 自動で更新する仕組み（ACME、AWS Certificate Manager など）にします | 自動化から漏れた機器や、外部のサービスの独自ドメイン | 半年（〜30 人） |

## B-8 メール

| リスク | どう起きるか（実例） | 対策 | それでも残るもの | 時期 |
|---|---|---|---|---|
| 自社のドメインを名乗る偽のメール | DMARC が `p=none` のままだと、受け取る側に、なりすましのメールの拒否や隔離を求められません | SPF と DKIM を整え、DMARC を `p=none` から始めて、`quarantine`、`reject` へ上げます。報告は、個人ではなく専用のグループで受けます（Google の推奨） | 似た綴りのドメインからのメールは防げません | 創業期（〜10 人） |
| SPF に書いたままの、使っていない送信元 | SubdoMailing では、SPF に残っていた放置されたドメインを取り直され、攻撃者のサーバーが正規の送信元として扱われました | SPF に書いた送信元を定期的に見直し、使っていないものを消します。DMARC の集計の報告で、実際の送信元を確かめます | 外部の配信サービスの側の変更 | 半年（〜30 人） |
| 自社のメールが届かない | Google は 2024 年 2 月 1 日から、個人の Gmail に 1 日 5,000 通以上送る送信者に、SPF、DKIM、DMARC と、迷惑メールの率を 0.30% 未満に保つことなどを求めています。満たさないと、迷惑メールにされたり拒否されたりします | 配信サービスを含めて、DKIM の署名をそろえます。Postmaster Tools で迷惑メールの率を見ます | 外部の配信業者の設定の誤り | 半年（〜30 人） |
| 本物のメールを見分けにくい | 受け取る人が、送り主のロゴで本物を確かめられません | DMARC を強めた後に、BIMI を設定します。Google によれば、BIMI には `p=quarantine` か `reject` と、`pct=100` が要ります | 対応していないメールソフト。似た綴りのドメイン | 1 年（〜100 人） |
| 似た綴りのドメインと、ビジネスメール詐欺 | FBI の IC3 の 2024 年の報告では、ビジネスメール詐欺（社長や取引先になりすまして送金させる詐欺）の被害額は約 27 億 7,000 万ドルで、種類別で 2 番目に大きいものでした | 主な似た綴りのドメインを先に取ります。振込先の変更は、登録済みの電話番号にかけて確かめると決めます（[人](03-people.md)、[チェック表](10-checklist.md)。[リスクの全一覧 A](11-risks-people.md) の A-3 の行も参照） | 変種が無数にあること | 創業期（〜10 人） |
| Gmail の守りの設定を既定のままにする | Gmail の高度なフィッシングとマルウェアの守り（添付、なりすましなど）は、既定の動作が「警告を付けて受信トレイに残す」です | 管理画面の Gmail の「Safety」で各項目を有効にします。添付やなりすましなど、動作を選べる項目は、迷惑メールへの移動か隔離にします。リンクは、検査と、信頼できないドメインを開くときの警告を有効にします。Security advisor の推奨設定（Gmail の Enhanced Safe Browsing を含む）を見直します | 正規のサービスを踏み台にしたリンク | 創業期（〜10 人） |
| 社外への誤送信 | 社外の人を宛先に入れる、社外とのやり取りに機密を書く、といったことが起きます | 「Warn for external recipients」（既定で有効）を切りません | 連絡先やディレクトリにいる相手には、警告が出ません | 全期間 |
| 自動転送の悪用 | 乗っ取ったアカウントに転送を仕込み、気づかれずに読み続けます | 管理画面の Gmail の「End User Access」の「Automatic forwarding」で、利用者による自動転送を止めます。乗っ取りの後は、転送を確かめて外します（[事故](09-incident.md)） | 管理者が作る経路の設定や、連携したアプリからの読み出しは、別の経路です | 創業期（〜10 人） |
| カレンダーの招待を使ったフィッシング | 2024 年 12 月、Check Point は、送り主を偽った Google カレンダーの招待で偽のページに誘う攻撃を報告しました。4 週間で 4,000 通を超え、約 300 のブランドが巻き込まれました | 管理画面の Calendar の「Add invitations to Calendar」を「Invitations from known senders」にします。既定の値だけだと利用者が戻せるので、利用者が選べる最も緩い設定も同じにします | 知っている相手のアカウントが乗っ取られた場合 | 半年（〜30 人） |

## 関連ページ・出典

### このサイトの関連ページ

- [オフィスのない会社のセキュリティ（元の記事）](https://singularitysociety.org/articles/blog/2026-12-29-remote-company-security/)
- [端末](04-devices.md) ― このページの対策の多くは、この章の手順にあたります。
- [個人と少人数のチームのマルウェア対策](https://singularitysociety.org/articles/blog/2026-12-29-malware-protection-small-teams/) ― 情報窃取型マルウェア、「貼り付けて実行」させる手口（ClickFix）、npm などを経由するマルウェア、感染したときの手順。
- [AWS で実践する NW・WAF・EDR の設計構築](https://singularitysociety.org/articles/blog/2026-12-28-aws-security-infrastructure/)
- [セキュリティ脅威マップ: マルウェア](../security-malware.md)
- [セキュリティ脅威マップ: フィッシング](../security-phishing.md)
- [セキュリティ脅威マップ: 通信](../security-communication.md)
- [セキュリティ脅威マップ: 物理](../security-physical.md)
- [セキュリティ脅威マップ: DNS](../security-dns.md)
- [セキュリティ脅威マップ: インフラ](../security-infrastructure.md)

### 出典（付録 B）

- [Mandiant「UNC5537 Targets Snowflake Customer Instances」](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion)
- [Microsoft「Windows LAPS overview」](https://learn.microsoft.com/windows-server/identity/laps/laps-overview)
- [UCLA「FIN7 USB keystroke injection attacks」](https://www.security.ucla.edu/news/fin7-cyber-actors-targeting-us-businesses-through-usb-keystroke-injection-attacks)
- [Microsoft「Disrupting Lumma Stealer」](https://blogs.microsoft.com/on-the-issues/2025/05/21/microsoft-leads-global-action-against-favored-cybercrime-tool/)
- [Sophos「ClickFix and macOS infostealers」](https://www.sophos.com/en-us/blog/evil-evolution-clickfix-and-macos-infostealers)
- [Kaspersky「Operation ForumTroll」](https://securelist.com/operation-forumtroll/115989/)
- [Chrome Enterprise「Notify users to restart」](https://support.google.com/chrome/a/answer/7679871)
- [Google Workspace「Prevent cookie theft with session binding」](https://knowledge.workspace.google.com/admin/security/prevent-cookie-theft-with-session-binding)
- [TechTarget「Dozens of Chrome extensions hacked」](https://www.techtarget.com/searchsecurity/news/366617636/Dozens-of-Chrome-extensions-hacked-in-threat-campaign)
- [Chrome Enterprise「ExtensionSettings」](https://support.google.com/chrome/a/answer/9867568)
- [Okta「Root cause and remediation」](https://sec.okta.com/articles/2023/11/unauthorized-access-oktas-support-case-management-system-root-cause/)
- [Chrome Enterprise「User-level management」](https://support.google.com/chrome/a/answer/7572556)
- [Veracode「GlassWorm」](https://www.veracode.com/blog/glassworm-vs-code-extension/)
- [VS Code「Extensions for enterprises」](https://code.visualstudio.com/docs/enterprise/extensions)
- [The Register「Docker Desktop bug」](https://www.theregister.com/2025/08/26/docker_desktop_bug/)
- [Google Workspace Updates「Ransomware detection in Drive」](https://workspaceupdates.googleblog.com/2025/09/ransomware-detection-file-restoration-google-drive.html)
- [Help Net Security「Codefinger」](https://www.helpnetsecurity.com/2025/01/13/codefinger-encrypting-aws-s3-data-without-ransomware-sse-c/)
- [AWS「Blocking SSE-C for a bucket」](https://docs.aws.amazon.com/AmazonS3/latest/userguide/blocking-unblocking-s3-c-encryption-gpb.html)
- [CISA「Secure by Design alert on SOHO routers」](https://www.cisa.gov/news-events/alerts/2024/01/31/cisa-and-fbi-release-secure-design-alert-urging-manufacturers-eliminate-defects-soho-routers)
- [AFP「Evil twin WiFi」](https://afp.gov.au/news-centre/media-release/man-charged-over-creation-evil-twin-free-wifi-networks-access-personal)
- [CISA「ED 24-01」](https://www.cisa.gov/news-events/directives/ed-24-01-mitigate-ivanti-connect-secure-and-ivanti-policy-secure-vulnerabilities)
- [Google Workspace「Advanced mobile management」](https://knowledge.workspace.google.com/admin/devices/set-up-advanced-mobile-management)
- [Apple「User Enrollment and MDM」](https://support.apple.com/guide/deployment/user-enrollment-and-mdm-dep23db2037d/web)
- [Kaspersky「SparkCat」](https://www.kaspersky.com/blog/ios-android-ocr-stealer-sparkcat/52980/)
- [Krebs on Security「Squarespace domains hijacks」](https://krebsonsecurity.com/2024/07/researchers-weak-security-defaults-enabled-squarespace-domains-hijacks/)
- [Verisign「Registry Lock」](https://www.verisign.com/resources/registrar-resources/registry-lock)
- [ICANN「Expired domain not working」](https://www.icann.org/en/resources/compliance/complaints/renewal/expired-not-working)
- [Guardio「SubdoMailing」](https://guard.io/labs/subdomailing-thousands-of-hijacked-major-brand-subdomains-found-bombarding-users-with-millions)
- [Microsoft「Prevent subdomain takeover」](https://learn.microsoft.com/azure/security/fundamentals/subdomain-takeover)
- [Chromium Blog「An update on the lock icon」](https://blog.chromium.org/2023/05/an-update-on-lock-icon.html)
- [CA/Browser Forum「Ballot SC-081v3」](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/)
- [DigiCert「200-day validity」](https://knowledge.digicert.com/alerts/public-tls-certificates-199-day-validity)
- [Google Workspace「Set up DMARC」](https://knowledge.workspace.google.com/admin/security/set-up-dmarc)
- [Google「Email sender guidelines」](https://support.google.com/a/answer/81126)
- [FBI IC3「2024 Internet Crime Report」](https://ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf)
- [Google Workspace「Advanced phishing and malware protection」](https://knowledge.workspace.google.com/admin/gmail/advanced/advanced-phishing-and-malware-protection)
- [Google Workspace「Security advisor」](https://knowledge.workspace.google.com/admin/security/security-advisor-turn-on-recommended-settings)
- [Google Workspace「External recipient warnings」](https://knowledge.workspace.google.com/admin/gmail/advanced/control-gmail-external-recipient-warnings)
- [Google Workspace「Automatic forwarding」](https://knowledge.workspace.google.com/admin/gmail/let-users-automatically-forward-their-own-gmail-emails)
- [Check Point「Google Calendar notifications」](https://blog.checkpoint.com/securing-user-and-access/google-calendar-notifications-bypassing-email-security-policies/)
- [Google Workspace「Add invitations to Calendar」](https://knowledge.workspace.google.com/admin/calendar/automatically-add-events-to-calendars)
