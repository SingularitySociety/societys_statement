---
title: "入力を楽にする仕組み — スマホのキーボード、自動入力、候補、確認コード（AI への頼み方つき）"
parent: "UI設計の基礎 — 読まなくても分かる画面の作り方"
grand_parent: "開発の心得"
nav_order: 10
---

# 第10章　入力を楽にする仕組み — スマホのキーボード、自動入力、候補、確認コード（AI への頼み方つき）

> 連載の入口 → [UI設計の基礎](README.md)

## ひとことで

電話番号の欄でスマホに数字のキーボードが出る。名前や住所を、ブラウザが覚えていた内容で一度に埋めてくれる。打ち始めると候補が出る。SMS の確認コードが、キーボードの上に出てきて押すだけで入る。こうした「入力を楽にする仕組み」の多くは、入力欄に**属性**（HTML の部品に付ける短い設定）を一つ足すだけで動きます。この章では、その属性と、AI に付けてもらうときの頼み方をまとめます。

## なぜ

[第8章](08-no-extra-work.md)で「聞かない」「寛容に受け付ける」「パスワードマネージャーを邪魔しない」という原則を見ました。この章はその実装編です。原則を守るつもりでも、属性が抜けていると、スマホでは文字のキーボードが出やすく、ブラウザの自動入力は効きにくく、確認コードは手で打つことになりがちです。

しかも、属性の抜けは画面を見ただけでは気づきにくいものです。パソコンのブラウザでは、どのキーボードが出るかは分かりません。AI に画面を作らせると、見た目は整っていても、こうした属性は付いていないことがよくあります。だから、**頼むときに名前を挙げて指示し、本物のスマホで確かめる**のが確実です。

各節の「AI への頼み方」は、そのまま AI に貼って使える文です。コードは、AI が書いたものが合っているかを見比べるための見本で、属性に絞って書いています。実際の画面では、欄の名前（ラベル）も表示します（[第9章](09-ai-review.md)）。

なお、属性はブラウザへの「希望」です。どのキーボードが出るか、自動入力の候補が出るかは、端末やブラウザ、利用者が保存している内容や設定によって変わります。以下は、対応している端末での例です。

---

## 1. 欄に合ったキーボードを出す — `type` と `inputmode`

スマホのキーボードは、入力欄の種類を見て切り替わります。それを決めるのが、入力欄の `type`（何が入る欄か）と `inputmode`（どのキーボードを出すか）です。

```html
<input type="tel"    name="phone">                      <!-- 電話のキーパッド -->
<input type="email"  name="email">                      <!-- @ や . のあるキーボード -->
<input type="url"    name="site">                       <!-- / や .com のあるキーボード -->
<input type="search" name="q">                          <!-- 改行キーが「検索」になることが多い -->
<input type="text"   name="zip"   inputmode="numeric">  <!-- 数字中心のキーボード -->
<input type="text"   name="price" inputmode="decimal">  <!-- 小数点のある数字 -->
```

郵便番号や確認コードのように「数字だけれど電話番号ではない欄」は、`type="text"` と `inputmode="numeric"` の組み合わせにします。

| 避けたい例 | 改善例 |
| --- | --- |
| 電話番号の欄で、文字のキーボードが出る | `type="tel"` にして、電話のキーパッドを出す |
| メールの欄で、「@」を探して記号のキーボードに切り替えさせる | `type="email"` にする |
| 郵便番号の欄で、数字に切り替えさせる | `inputmode="numeric"` を付ける |

> **AI への頼み方**
> このフォームのすべての入力欄に、スマホで適切なキーボードが出るように `type` と `inputmode` を設定してください。電話番号は `type="tel"`、メールは `type="email"`、URL は `type="url"`、郵便番号・カード番号と、数字だけの確認コードは `type="text"` と `inputmode="numeric"`（英字も使う確認コードには `inputmode` を付けない）、金額は `inputmode="decimal"` にしてください。変更した欄の一覧も出してください。

## 2. 「量ではない数字」に `type="number"` を使わない

「数字なら `type="number"`」と考えがちですが、郵便番号、電話番号、カード番号、確認コード、会員番号には向きません。英国政府のデザインシステムのチームは 2020 年、数字の欄を `type="number"` から `type="text"` と `inputmode="numeric"` に切り替えた理由を公開しています。

- マウスのホイールや上下のキーで、値がうっかり変わる
- 桁の多い数が丸められたり、「1e+21」のような書き方に変わったりする
- ブラウザによっては、数字以外の文字が何の知らせもなく消される
- 画面読み上げや音声入力の道具で、うまく扱えないことがある

Google の web.dev も、確認コードの欄に `type="number"` を使うと、増減の操作で先頭の 0 が消えることがある、と注意しています。`type="number"` が合うのは、個数や人数のように「足したり引いたりする量」だけです。

> **AI への頼み方**
> このフォームで `type="number"` を使っている欄を探してください。電話番号の欄は `type="tel"` に、郵便番号、カード番号、確認コード、会員番号のように「量ではない数字」の欄は、`type="text"` と `inputmode="numeric"` に変えてください。ハイフンや空白、全角の数字は弾かずに受け付け、全角を半角にし、ハイフン・長音の「ー」・マイナスの「−」・空白・かっこだけを区切りとして外してから確かめてください（電話番号の「+」や内線は消さないでください）。最終的な確認は必ずサーバーでも行ってください。

## 3. ブラウザに自動で埋めてもらう — `autocomplete`

Chrome や Safari は、前に入れた名前、メール、電話番号、住所、カードの情報を覚えています。入力欄に `autocomplete` を正しく付けておけば、利用者は候補を一度選ぶだけで、対応する欄をまとめて埋められます。

```html
<input name="name"   autocomplete="name">
<input name="email"  type="email" autocomplete="email">
<input name="phone"  type="tel"   autocomplete="tel">
<input name="zip"    inputmode="numeric" autocomplete="postal-code">
<input name="pref"   autocomplete="address-level1">  <!-- 都道府県 -->
<input name="city"   autocomplete="address-level2">  <!-- 市区町村 -->
<input name="street" autocomplete="address-line1">   <!-- 町名・番地 -->
<input name="bldg"   autocomplete="address-line2">   <!-- 建物名・部屋番号 -->
<input name="org"    autocomplete="organization">    <!-- 会社名 -->
```

名前を姓と名で分けるなら `family-name` と `given-name`、カードの欄には `cc-name`、`cc-number`、`cc-exp`、`cc-csc` があります。HTML の仕様は、日本の住所の例として、都道府県を `address-level1`、市区町村を `address-level2` に挙げています。

ふりがなについて。HTML の仕様には、ふりがなを表す値がありません。それでも Chrome は 2026 年 4 月から、ラベルが「セイ」「メイ」「姓（ふりがな）」のような欄を見分けて、ふりがなも埋めるようになりました。ふりがなの欄には `autocomplete` を付けないか、漢字の欄と同じ `family-name` や `given-name` を付けます。そのうえで、ラベルをはっきり「セイ」「メイ」と書くか、新しく作る欄なら、欄の名前（`name`）を `family-name-phonetic`、`given-name-phonetic` にして、ふりがなの欄だと分かるようにします。仕様にない独自の値を `autocomplete` に付けると、かえって埋まらなくなります。Chrome は、ラベルにカタカナがあればカタカナで、なければひらがなで埋めます。Safari などでは埋まらないこともあるので、ふりがなは本当に必要なときだけ聞きます。

自動入力を止めるために `autocomplete="off"` を付ける例をよく見ますが、名前や住所の欄には付けません。利用者の手間が増えるだけです。

`autocomplete` は手間を減らすだけでなく、ウェブのアクセシビリティ基準 WCAG 2.2 の達成基準1.3.5「入力目的の特定」（レベル AA）を満たすためにも使われます。入力欄の目的が機械に分かると、支援技術がアイコンを添えたり、自動で埋めたりできるからです。

> **AI への頼み方**
> このフォームのすべての入力欄に、HTML の仕様で決まっている `autocomplete` の値を付けてください。名前、メール、電話、郵便番号、都道府県（`address-level1`）、市区町村（`address-level2`）、番地、建物名、会社名、カード情報を対象にしてください。ふりがなの欄は、カタカナで欲しいならラベルを「セイ」「メイ」、ひらがなで欲しいなら「せい」「めい」にし、`autocomplete` には独自の値を付けないでください。今ある欄の `name` は、受け取る側が読んでいるので変えないでください。新しく作る欄なら、`name` を `family-name-phonetic`、`given-name-phonetic` にしてください。`autocomplete="off"` が付いている欄があれば、外してよいか理由と一緒に報告してください。

## 4. ログインの欄を、パスワードマネージャーに分かるようにする

[第8章](08-no-extra-work.md)で「貼り付けを禁止しない」「表示を切り替えられるようにする」を見ました。実装では、さらに `autocomplete` で欄の役割を伝えます。

```html
<!-- ログイン -->
<input name="username" autocomplete="username">
<input name="password" type="password" autocomplete="current-password">

<!-- 新規登録 -->
<input name="password" type="password" autocomplete="new-password">

<!-- パスワードの変更 -->
<input name="current"  type="password" autocomplete="current-password">  <!-- 今のパスワード -->
<input name="password" type="password" autocomplete="new-password">      <!-- 新しいパスワード -->
```

`new-password` を付けると、ブラウザやパスワードマネージャーが強いパスワードを作って提案してくれます。`current-password` と取り違えると、登録の画面で古いパスワードが入ってしまうことがあります。

米国国立標準技術研究所（NIST）の「SP 800-63B 第4版」は、パスワードマネージャーと自動入力を使えるようにすることを必須とし、貼り付けも許すよう勧めています。

> **AI への頼み方**
> ログインと新規登録のフォームを点検してください。ユーザー名の欄に `autocomplete="username"`、ログインのパスワードと、変更の画面の「今のパスワード」に `current-password`、新規登録と変更の画面の「新しいパスワード」に `new-password` を付けてください。貼り付けを禁止しているコード（`onpaste` で止めるなど）があれば削除してください。パスワードの表示・非表示を切り替えるボタンを付け、確認用の2つ目のパスワード欄はなくしてください。

## 5. SMS の確認コードを自動で入れる — `one-time-code`

SMS で届く6桁の確認コードを、アプリを切り替えて覚えて打つのは面倒です。確認コードの欄に `autocomplete="one-time-code"` を付けると、iPhone の Safari などでは、届いた SMS のコードがキーボードの上に候補として出て、押すだけで入ります。

```html
<input name="otp" type="text" inputmode="numeric" autocomplete="one-time-code">
```

1桁ずつ6つの欄に分けるデザインはよく見ますが、自動入力や貼り付けとの相性が悪いので、**欄は1つ**にします。見た目の間隔は CSS（見た目の設定）で空ければ足ります。

さらに、SMS の本文の最後の行を `@example.com #123456` の形（自分のサイトのドメインとコード）にしておくと、iPhone などの Safari では、そのドメインのサイトでだけコードを候補に出します。別のサイトにコードを入れさせる詐欺への備えにもなります。Android の Chrome でコードを自動で入れるには、これに加えて JavaScript で WebOTP API（ブラウザの機能を呼び出す窓口）を使います。このとき、**SMS を送る前に**受け取りの待ち受けを始めておく必要があります。

| 避けたい例 | 改善例 |
| --- | --- |
| 確認コードの欄が6つに分かれていて、貼り付けると1桁目にしか入らない | 欄は1つにして、見た目だけ間隔を空ける |
| SMS アプリに切り替えて、コードを覚えて戻って打つ | `autocomplete="one-time-code"` で、キーボードの上に候補を出す |

> **AI への頼み方**
> SMS の確認コードの入力欄を1つにまとめ、`type="text"` と `autocomplete="one-time-code"` を付けてください。コードが数字だけなら `inputmode="numeric"` も付け、英字も使うなら付けないでください。複数の欄に分かれている場合は1つにして、見た目の間隔は CSS の `letter-spacing` で付けてください。送る SMS の本文の最後の行を `@<自分のドメイン> #<コード>` の形にしてください。Android の Chrome 向けに、HTTPS のページでブラウザが対応しているときだけ、WebOTP API（`navigator.credentials.get({ otp: { transport: ["sms"] } })`）で受け取りの待ち受けを始めてから、その結果を待たずにサーバーへ SMS の送信を頼む順にしてください。再送のときも同じ順にしてください。利用者が許可しなかったときや対応していないときも、手で入力して進めるようにしてください。

## 6. パスキーを候補に出す — `username webauthn`

パスキーは、パスワードの代わりに、スマホやパソコンの指紋、顔、画面ロックの暗証番号などでログインする仕組みです。ログインのユーザー名の欄に `autocomplete="username webauthn"` を付け、ページを開いたときにパスキーの「条件付きの呼び出し」を始めておくと、欄を押したときに、保存してあるパスキーが候補に出ます。利用者は、名前を打たずに候補を選び、端末の案内（指紋や顔など）に従うだけでログインできます。

```html
<input name="username" autocomplete="username webauthn">
```

JavaScript の側では、サーバーから受け取った認証の情報（チャレンジと呼ばれる使い捨ての値を含む）を渡して、`navigator.credentials.get()` に `mediation: "conditional"` を指定します。候補が選ばれたあと、サーバーが結果を確かめて、はじめてログインが成立します。サーバー側の処理も要るので、使っている認証のサービスがパスキーに対応しているかを先に確かめます。

> **AI への頼み方**
> ログイン画面に、パスキーの自動入力（conditional mediation）を追加してください。ユーザー名の欄を `autocomplete="username webauthn"` にし、ページの読み込み時に、ブラウザが対応しているかを確かめてから、認証のサービス（またはサーバー）が作った要求の情報を、そのサービスの公式ライブラリなどでブラウザに渡せる形に直して `options` とし、`navigator.credentials.get({ publicKey: options, mediation: "conditional" })` を呼んでください。候補が選ばれたら、その結果をサーバーに送り、サーバーでの確認に成功したときだけログインさせてください。ブラウザが対応していない場合は、今のパスワードのログインがそのまま使えるようにしてください。サーバー側で必要な変更も一覧にしてください。

## 7. 打ち始めたら候補を出す（サジェスト） — `datalist` と検索の候補

選択肢が多いとき、長いプルダウンから探させるより、打ち始めたら候補が絞られるほうが速く済みます。[第8章](08-no-extra-work.md)の「値を打たせるより、結果を選ばせる」を、入力欄で実現する方法です。

候補が数十個までで決まっているなら、HTML の `datalist` だけで作れます。JavaScript はいりません。

```html
<label for="dept">部署</label>
<input id="dept" name="dept" list="dept-list">
<datalist id="dept-list">
  <option value="営業部">
  <option value="開発部">
  <option value="経理部">
</datalist>
```

`datalist` はあくまで「候補」なので、利用者は一覧にない値も入れられます。ブラウザや画面読み上げの環境によっては候補がうまく扱えないこともあるので、候補に頼らなくても入力できるかを確かめておきます。一覧の中からしか選ばせたくないなら、プルダウン（`select`）か、候補から選ぶ部品を使います。

候補が数千、数万あるとき（駅名、商品、取引先など）は、打った文字でサーバーに問い合わせて候補を出します。気をつけることは次の四つです。

- **打つたびに問い合わせない。** 打つのが止まってから少し待って問い合わせます（デバウンスと呼びます）
- **読みでも当たるようにする。** 「しぶや」「シブヤ」「shibuya」で「渋谷」が出ると親切です
- **キーボードだけで選べるようにする。** 上下の矢印で候補を移り、Enter で決め、Esc で閉じます。画面読み上げにも対応させるには、W3C がまとめた「コンボボックス」の作り方に沿います（[第6章](06-accessibility.md)のキーボード操作と同じ考え方です）
- **最近使ったもの、よく使うものを先に出す。** 何も打っていないときに出しておくと、打たずに選べます

> **AI への頼み方**
> 「取引先」の入力欄を、打ち始めると候補が出る欄にしてください。候補はサーバーの検索 API から取り、打つのが止まってから 300 ミリ秒後に問い合わせてください。ひらがな・カタカナ・ローマ字の読みでも当たるようにしてください。上下の矢印、Enter、Esc で操作でき、W3C の ARIA Authoring Practices のコンボボックスの作り方に沿ってください。何も打っていないときは、最近使った5件を出してください。

## 8. 書き方の違いを、システムの側でそろえる

[第8章](08-no-extra-work.md)の「形式や文字種で突き返さない」を実装するときのこつです。

- まず、全角の数字や英字を半角にします。JavaScript の `value.normalize("NFKC")` が使えます。ただし、これは半角カナを全角にしたり、「①」を「1」に変えたりと、ほかの文字も変えます。名前や自由に書く欄、パスワードには使いません
- 次に、区切りの記号を外します。日本語入力で打つと、ハイフンのつもりが長音の「ー」やマイナスの「−」になっていることがよくあるので、ハイフン、長音、マイナス、空白、かっこを区切りとして扱います。順番が大事で、半角にする前に「数字以外を全部消す」と、全角の数字まで消えてしまいます
- 電話番号の「+81」の「+」や内線の番号は、消すと意味が変わります。区切り以外の文字が残ったときは、勝手に消さずに利用者に確かめます
- 前後の空白は取り除きます。メールアドレスの末尾に空白が入ってログインできない、という問い合わせはよくあります
- 電話番号は1つの欄にします。英国政府のデザインシステムも、電話番号は空白やハイフン、かっこを含むいろいろな書き方を受け付けるよう勧めています

> **AI への頼み方**
> このフォームで、入力の書き方を利用者に強制している箇所（「ハイフンなし」「半角で」などの注意書きや、それを理由にしたエラー）を探してください。代わりに、値を整えてください。電話番号と郵便番号は、まず `normalize("NFKC")` で全角を半角にし、そのあとハイフン、長音の「ー」、マイナスの「−」、空白、かっこだけを区切りとして外してください。電話番号の「+」や内線は消さず、区切り以外の文字が残ったら利用者に確かめてください。郵便番号は、整えたあとの7桁で住所を検索してください。メールアドレスは、変換中は触らず、変換を確定した時点と、貼り付けなど変換を伴わない入力の時点で（どちらもブラウザの形式チェックより前に）、前後の空白を削除し、全角の英数字を半角にしてください。`normalize("NFKC")` は名前やパスワードの欄には使わないでください。電話番号が複数の欄に分かれていれば1つにまとめてください。

## 9. 郵便番号から住所を埋める

[第8章](08-no-extra-work.md)の「システムが分かることは入力させない」の代表例です。元になるのは日本郵便が公開している郵便番号のデータで、自分のサーバーに入れて引くか、日本郵便が 2025 年から無料で出している公式の API（郵便番号・デジタルアドレス API）か、このデータを使った外部のサービスやライブラリを使います。

作るときのこつです。

- 郵便番号の欄を、住所の欄より**上**に置く
- 7桁がそろった時点で自動で引く。全角や区切りの入った郵便番号も、整えてから引く。「住所を検索」ボタンを押させない
- 一つの郵便番号に複数の町名がある地域や、町名まで決まらない番号もある。決まる部分だけを埋め、複数あれば選んでもらい、決まらなければ手で入れてもらう。「以下に掲載がない場合」のような説明の文字を、町名として入れない
- 埋めたあとも、利用者が直せるようにしておく。すでに入れてある番地や建物名は消さない
- 入力の位置（カーソル）を勝手に動かさない。検索の結果が返る前に、利用者が別の欄に進んでいることもあるからです
- 外部のサービスが止まっても、手で住所を入れられるようにしておく

> **AI への頼み方**
> 住所の入力欄の上に郵便番号の欄を置き、全角や区切りを整えたあとの7桁がそろった時点で、都道府県・市区町村・町名を自動で埋めてください。町名が複数あれば選ばせ、決まらなければ空欄のまま手で入力させてください。データの説明の文字（「以下に掲載がない場合」など）を町名として入れないでください。データは日本郵便の郵便番号データか、日本郵便の郵便番号・デジタルアドレス API を使ってください（外部サービスを使う場合は候補を挙げて、私に選ばせてください）。入力の位置は自動で動かさず、すでに入っている番地や建物名は消さないでください。自動で埋めた値も利用者が直せるようにしてください。検索に失敗したときは、表示を壊さず、手で入力できるようにしてください。

## 10. 改行キーの表示を変える — `enterkeyhint`

スマホのキーボードの右下のキーは、ふつう「改行」と表示されます。`enterkeyhint` を付けると、そのキーの表示を「次へ」「検索」「送信」「完了」などに変えられます。押したら何が起きるかが分かるので、利用者が迷いません。

```html
<input name="name"  enterkeyhint="next">
<input name="email" type="email" enterkeyhint="next">
<input name="memo"  enterkeyhint="send">
<input name="q"     type="search" enterkeyhint="search">
```

`enterkeyhint` は、キーの表示の希望を伝える属性です。ただし、付けると押したときの動きが変わる端末もあります（Android の Chrome では、付けていないと端末が次の欄に移し、付けると Enter として扱われることがあります）。「次へ」にした欄は、押したら次の欄に移るように作っておきます。ただし、日本語の変換を確定するときの Enter、候補の一覧から選ぶときの Enter、複数行の欄の改行は、そちらを優先します。そこで次の欄に移ったり送信されたりすると、入力が台無しになります。表示と動きが食い違うと、[第3章](03-labels-switches.md)で見た「ボタンの言葉と結果が違う」のと同じ問題になります。

> **AI への頼み方**
> このフォームの1行の入力欄に、Enter を押したときの今の動きに合った `enterkeyhint` を設定してください。次の欄に移す欄は `next`、フォームを送信する欄は `send`、検索欄は `search` にしてください。Enter で次の欄に移す処理を足す場合は、日本語の変換中と変換を確定するときの Enter（`isComposing` だけでは見分けられない場合があるので、変換の開始と確定のイベントも見てください）、候補の一覧を開いているとき、複数行の欄（`textarea`）では、移動も送信もしないでください。変換を確定した Enter で次の欄に移らないこと、変換中でないときに「次へ」を押すと送信されずに次の欄へ一度だけ移ることを、実際のスマホ（iPhone と Android）とパソコンで確かめてください。

## 11. 余計な自動修正を止める — `autocapitalize`、`autocorrect`、`spellcheck`

スマホは、文の頭を大文字にしたり、知らない単語を直したりします。文章ならありがたい機能ですが、ユーザー名、会員番号、クーポンのコードでは邪魔になります。「taro」が勝手に「Taro」になって、ログインに失敗することもあります。

```html
<input name="username" autocomplete="username" autocapitalize="none" autocorrect="off" spellcheck="false">
<input name="coupon"   autocapitalize="characters" autocorrect="off" spellcheck="false">
```

`type="email"` の欄は、最初から自動の大文字がつきません。ユーザー名や ID の欄は `type="text"` なので、自分で付けます。大文字だけのコードなら、`autocapitalize="characters"` にすると最初から大文字で打てます。`autocorrect="off"` は単語の自動の置き換えを、`spellcheck="false"` は綴りの間違いの下線を止めます。`autocorrect` は対応していないブラウザもあります。

> **AI への頼み方**
> ユーザー名、ID、会員番号、クーポンコードなど、文章ではない文字列の入力欄に `autocapitalize="none"`、`autocorrect="off"`、`spellcheck="false"` を付けてください。大文字だけのコードの欄は `autocapitalize="characters"` にしてください。サーバー側では、サービスの仕様で大文字と小文字を区別しないと決めている値（クーポンコードなど）だけ、そろえてから比べてください。メールアドレスのように今の比べ方を変えると別の登録が同じものとして扱われうる値は、変えずに報告してください。

## 12. 生年月日は、カレンダーで選ばせない

予約の日付のように「近い日付」を選ぶなら、カレンダーが便利です。しかし生年月日をカレンダーで選ぶと、何十年も前まで月をさかのぼることになります。

英国政府のデザインシステムは、生年月日のように「本人が覚えている日付」は、年・月・日の三つの数字の欄で入れてもらうよう勧めています。年の欄には「例: 1985」と見本を添えます。和暦も受け付けるなら、選ばせるのではなく、入力された値をシステムの側で変換します。

| 避けたい例 | 改善例 |
| --- | --- |
| 生年月日をカレンダーで選ばせ、1985年まで月を何百回もさかのぼらせる | 年・月・日の三つの欄に数字で入れてもらう |
| 年を、1900年から並んだプルダウンで選ばせる | 数字で打ってもらう。見本は「例: 1985」 |

> **AI への頼み方**
> 生年月日の入力を、年・月・日の三つの欄に変えてください。どれも `type="text"`、`inputmode="numeric"` にして、`autocomplete` に `bday-year`、`bday-month`、`bday-day` を付けてください。年の欄には「例: 1985」と見本を表示してください。存在しない日付（2月30日など）は、送信時にその欄の近くでエラーにしてください。

---

## まとめて点検するプロンプト

今あるフォームを、AI にまとめて点検させるときの頼み方です。まず報告だけさせて、直す範囲は自分で決めます。

```text
このリポジトリのすべての入力フォームを点検して、入力の手間を減らす観点で、直すべき点を一覧にしてください。まだコードは変えないでください。

見る観点:
1. スマホで適切なキーボードが出るか（type、inputmode）
2. 量ではない数字の欄に type="number" を使っていないか
3. autocomplete が HTML の仕様どおりに付いているか。autocomplete="off" が不必要に付いていないか
4. ログインと登録の欄が、パスワードマネージャーとパスキーに対応しているか。貼り付けを禁止していないか
5. 確認コードの欄が1つで、autocomplete="one-time-code" が付いているか
6. 選択肢の多い欄に、打ち始めると候補が出る仕組みがあるか。キーボードだけで操作できるか
7. 全角・半角、ハイフン、空白の違いを、利用者に直させていないか。整えるときに電話番号の「+」や内線を消していないか
8. 郵便番号から住所を埋めているか
9. enterkeyhint、autocapitalize、autocorrect、spellcheck が欄に合っているか。Enter で変換の確定や候補の選択を邪魔していないか
10. 生年月日をカレンダーで選ばせていないか

出力: フォームごとに、ファイル名と行、問題、直し方、効果の大きさ（大・中・小）を表にしてください。効果の大きいものから並べてください。
```

[第9章](09-ai-review.md)の「画面のルール」に、次の数行を足しておくと、新しく作る画面にも毎回効きます。

```markdown
- 入力欄には、スマホで合うキーボードが出る type と inputmode を付ける。量ではない数字に type="number" を使わない
- 入力欄には HTML の仕様どおりの autocomplete を付ける。名前・住所・ログインの欄に autocomplete="off" を付けない
- 確認コードの欄は1つにして autocomplete="one-time-code" を付ける
```

## やってみる

自分のスマホで、自分のサービスのフォームを一度最後まで入力してみてください。iPhone と Android の両方があれば両方で。欄を押すたびに「出てきたキーボードは合っているか」「自動入力の候補が出たか」「改行キーの表示は何か」を見ます。この章に書いたことの多くは、パソコンの画面では違いが見えません。本物の端末で試すのが、いちばん確かな確認です。

## 出典

- MDN — [inputmode 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inputmode)、[input type="tel"](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/tel)、[autocomplete 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/autocomplete)、[datalist 要素](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/datalist)、[enterkeyhint 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/enterkeyhint)、[autocapitalize 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/autocapitalize)
- WHATWG「[HTML Living Standard — Autofill](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill)」 — autocomplete の値の一覧と、日本の住所の例
- Chrome for Developers「[Chrome の自動入力で日本語のふりがなに対応](https://developer.chrome.com/blog/japanese-phonetic-name-autofill?hl=ja)」（2026年4月15日）
- Chrome for Developers「[WebOTP API](https://developer.chrome.com/docs/identity/web-apis/web-otp)」 — Android の Chrome で SMS のコードを受け取る
- GOV.UK「[Why the GOV.UK Design System team changed the input type for numbers](https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/)」（2020年2月24日）
- GOV.UK Design System — [Phone numbers](https://design-system.service.gov.uk/patterns/phone-numbers/)、[Dates](https://design-system.service.gov.uk/patterns/dates/)、[Date input](https://design-system.service.gov.uk/components/date-input/)
- web.dev — [ログイン フォームのベスト プラクティス](https://web.dev/articles/sign-in-form-best-practices?hl=ja)、[住所と支払いのフォームのベスト プラクティス](https://web.dev/articles/payment-and-address-form-best-practices?hl=ja)、[SMS OTP フォームのベスト プラクティス](https://web.dev/articles/sms-otp-form?hl=ja)、[パスキーのフォーム自動入力](https://web.dev/articles/passkey-form-autofill?hl=ja)
- NIST「[SP 800-63B 第4版](https://pages.nist.gov/800-63-4/sp800-63b.html)」 — パスワードマネージャーと自動入力、貼り付け
- WAIC「[WCAG 2.2（日本語訳）](https://waic.jp/translations/WCAG22/)」 — 達成基準1.3.5 入力目的の特定
- W3C「[ARIA Authoring Practices Guide — Combobox Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)」
- 日本郵便「[郵便番号データダウンロード](https://www.post.japanpost.jp/service/search/zipcode/download/)」 — 郵便番号データと郵便番号・デジタルアドレス API

---

前の章 → [AI に画面を作らせるときの見方](09-ai-review.md) ／ 付録 → [用語ミニ辞典](apx-a-glossary.md) ／ [出典と書籍](apx-b-sources.md)
