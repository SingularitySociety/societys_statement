---
title: "まとめと出典 — Webの表側（フロントエンド）のセキュリティ"
parent: "Webの表側（フロントエンド）のセキュリティを丁寧に"
grand_parent: "開発の心得"
nav_order: 10
---

# まとめと出典

> Webの表側（フロントエンド）のセキュリティを丁寧に ／ [目次](README.md)

## 大原則をもう一度

> **利用者の手元にあるものは、全部、見られるし、変えられる。**

- 判断は裏側で（[第1章](01-tamper.md)）
- 秘密は表側に置かない（[第2章](02-secrets.md)・[第3章](03-sourcemap.md)）
- 他人の文字は文字として出す（[第4章](04-xss.md)）
- ブラウザがだまされて動かないよう、入館証と札で指示する（[第5章](05-csrf.md)〜[第7章](07-headers.md)・[第9章](09-cookie.md)）
- 外から来るものを信じすぎない（[第8章](08-third-party.md)）

## チェックリスト

- [ ] 値段・権限・割引など、お金や権利にかかわる判断を、裏側で調べ直している
- [ ] 表側でしている入力チェックを、裏側でもしている
- [ ] 表側のプログラムと組み立て後のファイルに、APIキーやパスワードが入っていない
- [ ] 本番向けの組み立てでソースマップを公開していない
- [ ] 利用者の書いた文字を、`innerHTML`・`v-html`・`dangerouslySetInnerHTML` で差し込んでいない。URL・プログラム・CSS の中に利用者の文字を直接つないでいない
- [ ] カード番号は、決済サービスが自分のサイトとは別のサイトから表示する入力欄で受け取っている
- [ ] 削除・変更・送金などの操作に合言葉（トークン）があり、`GET` で実行できない。`SameSite` も補助として付けている
- [ ] ほかのサイトの枠に入れて表示させない札（`frame-ancestors` / `X-Frame-Options`）を付けている
- [ ] ログイン後などの戻り先を、自分のサイトの中だけに限っている
- [ ] 自分のページに入れたほかのサイトの枠に `sandbox` を付け、`postMessage` は送り主を確かめてから受け取っている
- [ ] CSP を設定している（少なくとも報告だけの札から始めている）
- [ ] `X-Content-Type-Options`・`Referrer-Policy`・`Strict-Transport-Security` を付けている
- [ ] CORS で「どのサイトにも読ませる」許可を、ログインが必要なデータに付けていない
- [ ] 外から読み込む部品を一覧にして、必要なものだけにしている。外から読むものに `integrity` を付けている
- [ ] ログインの入館証を、`HttpOnly`・`Secure`・`SameSite` 付きの Cookie に入れている
- [ ] Cookie に利用者の番号や権限を書いて、それで誰かを決めていない
- [ ] ログアウトで、裏側でも入館証を無効にしている

## AIに作らせるときに頼む指示文の例

AIに画面を作らせるときは、次のような指示を最初に渡しておくと、この文章の内容を守らせやすくなります。

```text
画面（表側）を作るときは、次を守ってください。

- 値段・権限・在庫・割引など、お金や権利の判断は、表側で決めず、裏側で調べ直す。
  表側から送るのは「どの商品をいくつ」のような希望だけにする。
- 表側の入力チェックは、同じものを裏側にも書く。
- APIキーやパスワードを表側のコードや VITE_ で始まる環境変数に書かない。
  外部サービスの呼び出しは裏側で行う。
- 本番の組み立てではソースマップを公開しない。
- 利用者の入力を innerHTML / v-html / dangerouslySetInnerHTML で差し込まない。
  URL・script・style・イベント属性に利用者の入力を直接つながない。
- カード番号は自分のページで受け取らず、決済事業者が別オリジンで提供する入力欄（hosted fields）を公式手順どおりに使う。
- 削除・変更・送金は POST などで送り、CSRF トークンを付ける。
- ログイン用の Cookie には HttpOnly / Secure / SameSite=Lax を付ける。
  ログインの合鍵を localStorage に置かない。
  Cookie に uid などの利用者の番号や権限を入れて、それで利用者を判定しない。
- 次のヘッダーを付ける：
  Content-Security-Policy（frame-ancestors 'none' を含む）、X-Content-Type-Options: nosniff、
  Referrer-Policy: strict-origin-when-cross-origin、Strict-Transport-Security。
- ログイン後の戻り先は、自分のサイトの中の場所だけを許す。
- 外部の script を読み込むときは integrity を付け、必要なものだけにする。
- ほかのサイトを iframe で入れるときは sandbox を付け、postMessage は送り主（origin）を確かめてから受け取る。

守れない箇所があれば、作る前に理由といっしょに教えてください。
```

指示文はお願いなので、AIが守らないこともあります。最後は、各章の「確かめ方」で自分の目で点検してください。

## 出典

- OWASP（Webの安全を研究する国際的な非営利団体）
  - [OWASP Top 10](https://owasp.org/www-project-top-ten/) — Webの弱点の上位10項目
  - [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — 文字を出す場所ごとの置き換え方（[第4章](04-xss.md)）
  - [Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — 合言葉と `SameSite` による対策（[第5章](05-csrf.md)）
  - [Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) — 枠への表示を断る札（[第6章](06-frames-redirect.md)）
  - [Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) — 戻り先の確かめ方（[第6章](06-frames-redirect.md)）
  - [Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) と [HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — 札の推奨値（[第7章](07-headers.md)）
  - [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — 入館証の扱い（[第9章](09-cookie.md)）
- MDN Web Docs（Web技術の解説書。日本語版）
  - [コンテンツセキュリティポリシー (CSP)](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/CSP)
  - [オリジン間リソース共有 (CORS)](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/CORS)
  - [HTTP Cookie の使用](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/Cookies) と [Set-Cookie](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Set-Cookie) — `SameSite=Lax` は、ほかのサイトからでもリンクで移動するときなどには Cookie を送る（[第5章](05-csrf.md)）
  - [connect-src](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/connect-src) — プログラムが送り先にできる場所を限る CSP の指定（[第4章](04-xss.md)）
  - [サブリソース完全性（SRI）](https://developer.mozilla.org/ja/docs/Web/Security/Subresource_Integrity)
  - [ソースマップ](https://developer.mozilla.org/ja/docs/Glossary/Source_map)
  - [`<iframe>` 要素](https://developer.mozilla.org/ja/docs/Web/HTML/Reference/Elements/iframe) と [`postMessage`](https://developer.mozilla.org/ja/docs/Web/API/Window/postMessage) — 枠の `sandbox` と、伝言の送り主の確かめ方（[第6章](06-frames-redirect.md)）
  - 札の個別の説明：[X-Frame-Options](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/X-Frame-Options)、[Strict-Transport-Security](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)、[X-Content-Type-Options](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/X-Content-Type-Options)、[Referrer-Policy](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Referrer-Policy)、[Permissions-Policy](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Permissions-Policy)
- Vite（画面を組み立てる道具）
  - [Env Variables and Modes](https://vite.dev/guide/env-and-mode) — `VITE_` で始まる値は利用者側のコードに入る（[第2章](02-secrets.md)）
  - [Build Options](https://vite.dev/config/build-options) — `build.sourcemap` の既定値は `false`（[第3章](03-sourcemap.md)）
- IPA（情報処理推進機構）[安全なウェブサイトの作り方](https://www.ipa.go.jp/security/vuln/websecurity/about.html) — 日本語で読める、Webの弱点と対策の定番資料
- 実例
  - Wikipedia「[Samy (computer worm)](https://en.wikipedia.org/wiki/Samy_(computer_worm))」 — 見ただけで同じ仕掛けが広がった MySpace の件（[第4章](04-xss.md)）
  - InfoQ「[Claude Code source leak](https://www.infoq.com/news/2026/04/claude-code-source-leak/)」 — 配布パッケージにソースマップが含まれた件（[第3章](03-sourcemap.md)）
  - Sansec「[Polyfill supply chain attack hits 100K+ sites](https://sansec.io/research/polyfill-supply-chain-attack)」 — 外から読み込む部品が差し替えられた件（[第8章](08-third-party.md)）

---

← 前の章：[第9章 ブラウザに保存するものに気をつける（Cookie とログインの合鍵）](09-cookie.md) ／ [目次へ](README.md)
