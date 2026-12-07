---
title: "付録A　いつかデータベースに移すとき"
parent: "データ設計の基礎 — 何を記録するかを決める"
grand_parent: "開発の心得"
nav_order: 90
---

# 付録A　いつかデータベースに移すとき

> 連載の入口 → [データ設計の基礎](README.md)

## ひとことで

手元の JSON で、この連載のとおりに作っておけば、データベースへの引っ越しは難しくありません。ID でつながり、一つの事実が一か所にあり、値の書き方が決まっていれば、ほぼそのまま表に入ります。引っ越すと、これまで自分で作ってきた守り（関門、点検、版の番号）の多くを、データベースが代わりに受け持ってくれます。代わりに、新しく気をつけることも増えます。

## 引っ越しを考える合図

次のどれかが起き始めたら、引っ越しを考える時期です。

- 何人もが同時に使うようになった（[第19章](19-concurrency.md)の「保存を一つずつ並ばせる」が、一つのアプリの中では収まらなくなった）
- アプリをインターネットに公開して、データを店のパソコンの外に置くことになった
- データが増えて、ファイルを読み書きするたびに待たされる
- 「この条件の予約だけ」を探す処理が、遅くなってきた

逆に言えば、一人か数人で、一台のパソコンで使っているうちは、JSON のままで構いません。次に移る先としては、SQLite が手ごろです。公式文書には "SQLite does not compete with client/server databases. SQLite competes with fopen()"（SQLite が張り合う相手はサーバー型のデータベースではなく、ファイルを開いて読み書きすること）とあります。手元のファイルの延長として使えるデータベースです。

## 連載で作った守りは、データベースの仕組みに置き換わる

| 連載で作ったもの | データベースでの名前 | 何をしてくれるか |
| --- | --- | --- |
| ID（[第3章](03-identity.md)） | 主キー（PRIMARY KEY） | 同じ ID の記録を二つ作らせない |
| 保存の関門の「必須」（[第12章](12-validation.md)） | NOT NULL | 空のまま保存させない |
| 関門の「決めた値だけ」（[第6章](06-states.md)） | CHECK | 決めた状態以外を保存させない |
| 関門の「同じ枠に二件入れない」 | UNIQUE（一意） | 同じ組み合わせを二つ作らせない（下の注意も） |
| 点検の「参照切れ」（[第15章](15-check-data.md)） | 外部キー（FOREIGN KEY） | ない相手を指す記録を作らせない |
| 壊れない保存（[第18章](18-safe-write.md)） | トランザクション | 全部書くか、何も書かないか |
| 版の番号（[第19章](19-concurrency.md)） | トランザクション、行のロック | 同時の書き込みをぶつからせない |

これらはまとめて**制約**と呼ばれます。美容院の予約を SQLite に入れて、決まりに合わないデータを保存しようとすると、手元ではこう断られました。

```text
UNIQUE constraint failed: reservations.staff_id, reservations.start_at
FOREIGN KEY constraint failed
CHECK constraint failed: status IN ('tentative','confirmed','visited','cancelled','no_show')
NOT NULL constraint failed: customers.name
```

上から、同じスタッフの同じ時刻に二件目を入れようとした、いない会員 `c_404` を指した、決めていない状態 `done` を入れた、名前のない会員を作ろうとした、です。JSON では、関門を作らないかぎり全部黙って保存されたものです。

> ⚠️ **キャンセルした枠も、一意に数えられてしまう** — 「同じスタッフの同じ時刻は一件まで」を素直に UNIQUE にすると、キャンセルした予約も数に入ります。[第17章](17-deletion.md)のとおりキャンセルした予約は残すので、空いたはずの枠に二度と予約が入りません。SQLite では、「確定の予約だけ」に絞った一意の索引（部分インデックス）にします（[第6章](06-states.md)のとおり、仮の予約はまだ枠を押さえていません）。手元で、確定の予約がある枠への二件目は断られ、その予約をキャンセルにしたあとは、同じ枠の仮の予約を確定にできることを確かめました。
>
> ```sql
> CREATE UNIQUE INDEX one_booking_per_slot
>   ON reservations (staff_id, start_at)
>   WHERE status = 'confirmed';
> ```

> ⚠️ **SQLite の外部キーは、ふだん効いていない** — SQLite では、外部キーの確かめは最初は**切ってあります**。公式文書にも「disabled by default（ふだんは無効）」とあります。手元で切ったまま試すと、いない会員 `c_404` を指す予約が、何の文句もなく保存されました。使うときは、つなぐたびに `PRAGMA foreign_keys = ON;` を送るよう、AI に頼んでおきます。

## 新しく気をつけること

### 探すための索引（インデックス）

「12 月 11 日の予約」を探すとき、データベースは何もしなければ全部の予約を一件ずつ見ます。件数が増えると遅くなります。よく探す項目には**索引**（インデックス）を作ります。本の巻末の索引と同じで、「12 月 11 日は何ページ」がすぐ分かるようになります。

どの項目に作るかは、[第1章](01-questions-first.md)の「答えたい質問」から決まります。「日付で探す」「会員ごとに探す」が多いなら、日付と会員の ID に作ります。

### 一件ずつ何度も聞く（N+1）

予約の一覧を出すとき、AI が次のように書くことがあります。

1. 予約を 100 件取り出す
2. 一件ずつ、その会員の名前をデータベースに聞きに行く（100 回）

合わせて 101 回、データベースに聞きに行きます。これを「N+1 問題」と呼びます。手元では速くても、データが離れた場所にあると一回ごとに待たされ、画面が遅くなります。「予約と会員を、一回でまとめて取り出して」と頼めば直ります。Rails ガイドの「Active Record クエリインターフェイス」に、この問題とまとめて取り出す方法の説明があります。

### 誰が見てよいかを、データの側で守る

[第9章](09-ownership.md)で、記録に持ち主を書きました。公開したアプリでは、「この会員は自分の予約だけ見られる」をデータの側で守ります（理由は第9章のとおりです）。

- **Supabase**（PostgreSQL） … 行ごとの権限（Row Level Security）で、「`customer_id` がログインしている人と同じ行だけ」と書く
- **Firestore** … セキュリティ ルールで、同じことを書く

どちらも、第9章で持ち主の欄（`customerId` など）を最初から入れておけば、ほぼその項目を使って一行で書けます。

### 外から来た文字を、命令として扱わない（SQL インジェクション）

データベースには、SQL という言葉で命令を送ります。お客さんが入力した名前を、そのまま命令の文の中に貼り合わせると、名前の中に命令を紛れ込ませることができてしまいます。これを SQL インジェクションと呼び、IPA の「安全なウェブサイトの作り方」でも最初に挙げられている攻撃です。

防ぎ方は決まっています。入力した値は命令の文に貼り合わせず、「ここに値が入る」という穴（プレースホルダ）を使って別に渡します。AI に「SQL は必ずプレースホルダを使って、文字を貼り合わせないで」と指示書に書いておきます。

## 引っ越しの手順

引っ越しも、[第16章](16-migration.md)の移行の一つです。

1. JSON の写しを取る（[第20章](20-privacy-backup.md)）
2. [第10章](10-schema-doc.md)の一枚から、表の形（CREATE TABLE の文）を AI に作らせる。上の制約を入れる
3. JSON を読んで表に入れる仕組みを AI に作らせる。制約に断られた記録は、一覧にして出す
4. 断られた記録を直す（JSON の点検で見つけていたものと同じはずです）
5. 件数と中身を、JSON と見比べる
6. アプリの保存先を切り替える。しばらくは JSON も読めるようにしておき、問題がなければ外す

断られる記録が多いほど、JSON の時代に関門と点検が効いていなかったということです。逆に、連載どおりに作っていれば、ほとんど断られません。

## 出典

- SQLite「[Appropriate Uses For SQLite](https://www.sqlite.org/whentouse.html)」、「[SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html)」、「[CREATE INDEX](https://www.sqlite.org/lang_createindex.html)」、「[Partial Indexes](https://www.sqlite.org/partialindex.html)」
- Railsガイド「[Active Record クエリインターフェイス](https://railsguides.jp/active_record_querying.html)」（N + 1 クエリ問題）
- Supabase「[Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)」
- Google「[Cloud Firestore セキュリティ ルールを使ってみる](https://firebase.google.com/docs/firestore/security/get-started?hl=ja)」
- IPA「[安全なウェブサイトの作り方 - 1.1 SQLインジェクション](https://www.ipa.go.jp/security/vuln/websecurity/sql.html)」

---

次 → [付録B　言葉の一覧](apx-b-glossary.md)
