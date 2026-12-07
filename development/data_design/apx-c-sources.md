---
title: "付録C　出典の一覧"
parent: "データ設計の基礎 — 何を記録するかを決める"
grand_parent: "開発の心得"
nav_order: 92
---

# 付録C　出典の一覧

> 連載の入口 → [データ設計の基礎](README.md)

各章の出典を、種類ごとにまとめました。もっと深く知りたいときは、まず「本」の二冊から読むのがおすすめです。

## 本

| 出典 | 使った章 |
| --- | --- |
| M. Kleppmann『[データ指向アプリケーションデザイン](https://www.oreilly.co.jp/books/9784873118703/)』（オライリー・ジャパン） | [第1章](01-questions-first.md)、[第2章](02-things-and-events.md)、[第4章](04-relationships.md)、[第5章](05-normalization.md)、[第8章](08-derived.md)、[第15章](15-check-data.md) |
| B. Karwin『[SQLアンチパターン 第2版](https://www.oreilly.co.jp/books/9784814400744/)』（オライリー・ジャパン） | [第3章](03-identity.md)、[第4章](04-relationships.md)、[第5章](05-normalization.md) |

## 設計の考え方（Martin Fowler のサイト）

| 出典 | 使った章 |
| --- | --- |
| M. Fowler「[Identity Field](https://martinfowler.com/eaaCatalog/identityField.html)」 | [第3章](03-identity.md) |
| M. Fowler「[Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)」 | [第2章](02-things-and-events.md)、[第7章](07-history.md) |
| M. Fowler「[Bitemporal History](https://martinfowler.com/articles/bitemporal-history.html)」 | [第7章](07-history.md) |
| M. Fowler「[Money](https://martinfowler.com/eaaCatalog/money.html)」 | [第11章](11-values.md) |
| M. Fowler, P. Sadalage「[Evolutionary Database Design](https://martinfowler.com/articles/evodb.html)」 | [第16章](16-migration.md) |
| D. Sato「[Parallel Change](https://martinfowler.com/bliki/ParallelChange.html)」 | [第16章](16-migration.md) |
| M. Fowler「[Optimistic Offline Lock](https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html)」 | [第19章](19-concurrency.md) |

## 規格

| 出典 | 使った章 |
| --- | --- |
| T. Bray（編）「[RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)」 | [第11章](11-values.md) |
| G. Klyne, C. Newman「[RFC 3339: Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339)」 | [第11章](11-values.md) |
| JSON Schema「[公式サイト](https://json-schema.org/)」 | [第10章](10-schema-doc.md)、[第12章](12-validation.md) |

## データベースとサービスの公式文書

| 出典 | 使った章 |
| --- | --- |
| AWS「[NoSQL design for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html)」 | [第1章](01-questions-first.md) |
| Google「[Cloud Firestore データモデル](https://firebase.google.com/docs/firestore/data-model?hl=ja)」 | [第4章](04-relationships.md) |
| Google「[データ構造の選択](https://firebase.google.com/docs/firestore/manage-data/structure-data?hl=ja)」 | [第4章](04-relationships.md)、[第5章](05-normalization.md) |
| Google「[トランザクションとバッチ書き込み](https://firebase.google.com/docs/firestore/manage-data/transactions?hl=ja)」 | [第19章](19-concurrency.md) |
| Google「[Cloud Firestore セキュリティ ルールを使ってみる](https://firebase.google.com/docs/firestore/security/get-started?hl=ja)」 | [付録A](apx-a-database.md) |
| SQLite「[Atomic Commit In SQLite](https://www.sqlite.org/atomiccommit.html)」 | [第18章](18-safe-write.md) |
| SQLite「[Appropriate Uses For SQLite](https://www.sqlite.org/whentouse.html)」、「[SQLite Foreign Key Support](https://www.sqlite.org/foreignkeys.html)」、「[CREATE INDEX](https://www.sqlite.org/lang_createindex.html)」、「[Partial Indexes](https://www.sqlite.org/partialindex.html)」 | [付録A](apx-a-database.md) |
| Supabase「[Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)」 | [付録A](apx-a-database.md) |
| Railsガイド「[Active Record クエリインターフェイス](https://railsguides.jp/active_record_querying.html)」 | [付録A](apx-a-database.md) |
| Stripe「[PaymentIntent と SetupIntent の仕組み](https://docs.stripe.com/payments/paymentintents/lifecycle)」 | [第6章](06-states.md) |
| Stripe「[Idempotent requests](https://docs.stripe.com/api/idempotent_requests)」、Stripe Blog「[Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)」 | [第19章](19-concurrency.md) |

## 道具

| 出典 | 使った章 |
| --- | --- |
| Mermaid「[Entity Relationship Diagrams](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)」「[State diagrams](https://mermaid.js.org/syntax/stateDiagram.html)」 | [第6章](06-states.md)、[第13章](13-visualize-structure.md) |
| GitHub Docs「[ダイアグラムの作成](https://docs.github.com/ja/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)」 | [第13章](13-visualize-structure.md) |
| jq「[公式サイト](https://jqlang.org/)」 | [第13章](13-visualize-structure.md)、[第14章](14-view-data.md)、[第15章](15-check-data.md) |
| JSON Crack「[公式サイト](https://jsoncrack.com/)」 | [第13章](13-visualize-structure.md) |
| Firefox Source Docs「[JSON viewer](https://firefox-source-docs.mozilla.org/devtools-user/json_viewer/index.html)」 | [第14章](14-view-data.md) |
| Visual Studio Code「[Editing JSON with Visual Studio Code](https://code.visualstudio.com/docs/languages/json)」 | [第10章](10-schema-doc.md)、[第14章](14-view-data.md) |
| DB Browser for SQLite「[公式サイト](https://sqlitebrowser.org/)」、VisiData「[公式サイト](https://www.visidata.org/)」 | [第14章](14-view-data.md) |
| Zod「[公式サイト](https://zod.dev)」 | [第10章](10-schema-doc.md)、[第12章](12-validation.md) |
| MDN「[Number.MAX_SAFE_INTEGER](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER)」 | [第11章](11-values.md) |
| Node.js「[File system](https://nodejs.org/api/fs.html)」、npm「[write-file-atomic](https://github.com/npm/write-file-atomic)」 | [第18章](18-safe-write.md) |
| Git「[gitignore Documentation](https://git-scm.com/docs/gitignore)」 | [第20章](20-privacy-backup.md) |
| GitHub Docs「[リポジトリからの機微なデータの削除](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)」「[シークレット スキャン](https://docs.github.com/ja/code-security/secret-scanning/introduction/about-secret-scanning)」 | [第20章](20-privacy-backup.md) |
| Anthropic「[Claude があなたのプロジェクトを記憶する方法](https://code.claude.com/docs/ja/memory)」 | [第21章](21-ai-review.md) |

## 事例と意見

| 出典 | 使った章 |
| --- | --- |
| J. Skeet「[Storing UTC is not a silver bullet](https://codeblog.jonskeet.uk/2019/03/27/storing-utc-is-not-a-silver-bullet/)」 | [第11章](11-values.md) |
| Brandur「[Soft Deletion Probably Isn't Worth It](https://brandur.org/soft-deletion)」 | [第17章](17-deletion.md) |
| GitLab「[Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)」 | [第20章](20-privacy-backup.md) |

## 安全と個人情報

| 出典 | 使った章 |
| --- | --- |
| OWASP「[A01:2025 アクセス制御の不備（Broken Access Control）](https://top10.owasp.org/2025/ja/A01_2025-Broken_Access_Control/)」 | [第9章](09-ownership.md) |
| IPA「[安全なウェブサイトの作り方 - 1.1 SQLインジェクション](https://www.ipa.go.jp/security/vuln/websecurity/sql.html)」 | [付録A](apx-a-database.md) |
| 個人情報保護委員会「[法令・ガイドライン等](https://www.ppc.go.jp/personalinfo/legal/)」 | [第17章](17-deletion.md)、[第20章](20-privacy-backup.md) |

## 同じサイトの関連記事

- [セキュリティはゼロベースで考える](../security/security-zero-base.md)（[第9章](09-ownership.md)、[第20章](20-privacy-backup.md)）
- [UI設計の基礎 第4章　状態を伝える・間違いを防ぐ](../ui_design/04-feedback-errors.md)（[第12章](12-validation.md)、[第17章](17-deletion.md)）
- [AIハーネス入門](../harness/README.md)、[Vibe Coding について](../vibe_coding.md)（[第10章](10-schema-doc.md)、[第12章](12-validation.md)、[第21章](21-ai-review.md)）

---

連載の入口に戻る → [データ設計の基礎](README.md)
