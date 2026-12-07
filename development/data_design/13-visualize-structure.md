---
title: "形を図にして見る — 構造を見える化する"
parent: "データ設計の基礎 — 何を記録するかを決める"
grand_parent: "開発の心得"
nav_order: 13
---

# 第13章　形を図にして見る — 構造を見える化する

> 連載の入口 → [データ設計の基礎](README.md)

## ひとことで

データの形（どんな種類の記録があり、どうつながっているか）は、JSON を読んで頭の中で組み立てるのではなく、図にして見ます。図は文字で書ける道具（Mermaid）で作り、AI に描かせます。実物の JSON の形も、道具で取り出して図や表にします。

## JSON をそのまま読むのはつらい

予約の JSON を開くと、こういう文字が何百行も続きます。

```json
[{"id":"r_0001","customerId":"c_001","staffId":"s_01","startAt":"2026-12-10T10:00:00+09:00","status":"visited","items":[{"menuId":"m_cut","name":"カット","price":3300}]},{"id":"r_0002","customerId":"c_002", ...
```

ここから「予約は会員とスタッフを指していて、中にメニューの明細を持つ」という形を読み取るのは、慣れた人でも大変です。見たいものは二つに分かれます。

| 見たいもの | 問い | この連載の章 |
| --- | --- | --- |
| **形**（構造） | どんな種類の記録があり、どの項目を持ち、どうつながっているか | この章 |
| **中身**（データそのもの） | 何件あり、どんな値が入っているか | [第14章](14-view-data.md)、[第15章](15-check-data.md) |

この章は「形」を見る方法です。

## 道具1 — Mermaid（文字で書く図）

**Mermaid（マーメイド）** は、決まった書き方の文字を書くと、図に変えてくれる道具です。図を手で描く代わりに文字で書くので、AI にも書かせやすく、直すのも簡単です。

見る場所は二つあります。

- **GitHub** … Markdown のファイルに ```` ```mermaid ```` で始まるかたまりを書くと、GitHub の画面では図として表示される（GitHub の公式文書に説明がある）
- **Mermaid Live Editor**（[mermaid.live](https://mermaid.live/)）… ブラウザで開き、左に文字を貼ると右に図が出る。何も入れなくてよい

### データの形の図（ER 図）

記録の種類とつながりを描いた図を、**ER 図**（Entity Relationship 図。もの・出来事と、そのつながりの図）と呼びます。美容院の予約を Mermaid で書くと、こうなります。

```text
erDiagram
  CUSTOMER ||--o{ RESERVATION : "予約する"
  STAFF ||--o{ RESERVATION : "担当する"
  RESERVATION ||--|{ ITEM : "含む"
  MENU ||--o{ ITEM : "選ばれる"
  RESERVATION ||--o| PAYMENT : "支払われる"
  STAFF }o--o{ MENU : "できる"

  RESERVATION {
    string id PK
    string customerId FK
    string staffId FK
    datetime startAt
    string status
  }
  ITEM {
    string menuId FK
    string name "予約した時点の写し"
    int price "予約した時点の写し"
  }
```

これを mermaid.live に貼ると、箱と線の図になります。線の両端の記号が、[第4章](04-relationships.md)の「つながり方」を表しています。

- `||` … ちょうど一つ
- `o|` … 0 か 1 つ
- `o{` … 0 以上（いくつでも、なくてもよい）
- `|{` … 1 以上

`CUSTOMER ||--o{ RESERVATION` は「会員一人に、予約は 0 件以上」、`RESERVATION ||--|{ ITEM` は「予約一件に、明細は 1 件以上」と読みます。`PK` は ID（その記録を見分ける欄）、`FK` はほかの記録を指す ID の欄です。

図にすると、文字では気づきにくいことが見えます。

- 線が一本もつながっていない箱 … どこからも使われていない記録か、つなぎ忘れ
- 同じ二つの箱を結ぶ線が二本 … 同じつながりを二か所に書いている（[第5章](05-normalization.md)）
- 線が箱を一周して戻ってくる … 写しを持っているかもしれない。どちらが元か決めてあるか

### 状態の図

[第6章](06-states.md)の状態の移り変わりも、Mermaid で書けます。

```text
stateDiagram-v2
  [*] --> tentative
  tentative --> confirmed
  tentative --> cancelled
  confirmed --> visited
  confirmed --> cancelled
  confirmed --> no_show
  visited --> [*]
  cancelled --> [*]
  no_show --> [*]
```

`[*]` は始まりと終わりです。図にすると、「終わりへ行けない状態」や「どこからも来られない状態」がすぐ分かります。

### AI に描かせる

書き方を覚える必要はありません。AI にこう頼みます。

```text
docs/data-model.md を読んで、Mermaid の erDiagram で データの形の図を書いてください。
つながりの記号（||--o{ など）は、data-model.md に書いた「1対多」「多対多」に合わせること。
状態の移り変わりは stateDiagram-v2 で別に書いてください。
できた図は docs/data-model.md の先頭に貼ってください。
```

[第10章](10-schema-doc.md)の一枚の先頭に図を貼っておくと、GitHub で開いたときに、表より先に全体の形が目に入ります。

> ⚠️ **外のサイトに貼るもの** — mermaid.live に貼るのは「形」（項目の名前とつながり）だけにします。形には個人情報が入っていないので安全です。実際のお客さんの名前や電話番号の入った中身は、外のサイトに貼りません。

## 道具2 — 実物から形を取り出す

図に描いたのは「こうするつもり」の形です。実際の JSON が本当にその形になっているかは、別に確かめます。AI が途中で項目を足していたり、名前を変えていたりするからです。

**jq（ジェイキュー）** は、JSON から必要なところを取り出したり数えたりする小さな道具です。Mac なら `brew install jq` で入ります（Windows の入れ方は公式サイトにあります）。ターミナル（文字でコンピューターに指示する画面）で使います。

予約の JSON に、どの項目が何件の記録にあるかを数えるには、こう打ちます。

```bash
jq -r '[.[] | keys[]] | group_by(.) | map("\(.[0])\t\(length)") | .[]' data/reservations.json
```

[第15章](15-check-data.md)で使う、わざと崩した見本のデータ（予約 5 件）で動かすと、こう出ました。

```text
customerId	5
id	5
items	5
staffId	5
startAt	4
status	5
```

予約は 5 件あるのに、`startAt`（来店の日時）だけ 4 件です。どれか一件に来店の日時が入っていません。[第10章](10-schema-doc.md)の一枚では「必須」にした項目です。図と見比べると、「つもり」と「実物」のずれが見つかります。

コマンドは覚えなくて構いません。AI に「data/reservations.json の項目ごとの件数を jq で数えるコマンドを書いて、実行して」と頼めば足ります。

## 道具3 — 入れ子をたどる図（JSON Crack）

JSON の入れ子（予約の中の明細の中の…）を、木の形の図にして見せてくれる道具もあります。**JSON Crack**（[jsoncrack.com](https://jsoncrack.com/)）は、JSON を貼るとつながりを図にして表示します。VS Code の拡張機能もあります。

入れ子が深い JSON を初めて見るときに、全体の形をつかむのに向いています。ただし、貼るのは**見本のデータ**（架空の名前と番号）にします。サイトは「データをサーバーに保存しない」と書いていますが、本物の個人情報は外のサイトに貼らない、と決めておくほうが簡単で確実です（[第20章](20-privacy-backup.md)）。

## 避けたい例と改善例

| 避けたい例 | 改善例 |
| --- | --- |
| JSON を開いて、形を頭の中で組み立てる | ER 図にして、箱と線で見る |
| 図を手で描き、データの形を変えるたびに描き直さない | Mermaid の文字で書き、AI に一枚と一緒に直させる |
| 図の「つもり」の形を信じる | jq で実物の項目と件数を取り出し、図と見比べる |
| 本物のデータを、図にするサイトに貼る | 外のサイトに貼るのは形と見本のデータだけ |

![左は一行に詰まった長い JSON の文字が画面を埋め尽くしている様子。右は会員・スタッフ・予約・明細・メニュー・支払いの六つの箱が線でつながった ER 図で、線の端に「1」「0以上」の記号がついている様子](../../images/data_design/13-er-diagram.svg)

## やってみる

自分のアプリについて、AI に「docs/data-model.md（なければ、いま保存しているデータ）から Mermaid の ER 図を書いて」と頼み、[mermaid.live](https://mermaid.live/) に貼って図を見てください。線がつながっていない箱、思っていたのと違う記号（「ちょうど一つ」のつもりが「0 以上」など）がないかを確かめます。

## 出典

- Mermaid「[Entity Relationship Diagrams](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)」「[State diagrams](https://mermaid.js.org/syntax/stateDiagram.html)」
- GitHub Docs「[ダイアグラムの作成](https://docs.github.com/ja/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)」（GitHub で Mermaid の図を表示する）
- jq「[公式サイト](https://jqlang.org/)」
- JSON Crack「[公式サイト](https://jsoncrack.com/)」

---

次の章 → [中身を表にして見る](14-view-data.md)
