---
title: "付録B　出典と書籍"
parent: "UI設計の基礎 — 読まなくても分かる画面の作り方"
grand_parent: "開発の心得"
nav_order: 91
---

# 付録B　出典と書籍

> 連載の入口 → [UI設計の基礎](README.md)

この連載で引いた出典の一覧です。すべて、連載を書いた時点で開けることを確認しています。

## 日本語で読める指針

**ソシオメディア「ヒューマンインターフェース ガイドライン」** — <https://www.sociomedia.co.jp/category/shig>

一項目が短く、そのまま画面レビューの観点にできます。この連載で引いた項目:

- [シンプルにする](https://www.sociomedia.co.jp/9008)
- [シグニファイア](https://www.sociomedia.co.jp/9043)
- [一貫性](https://www.sociomedia.co.jp/9055)
- [ユーザーの主導権](https://www.sociomedia.co.jp/9058)
- [視覚ゲシュタルト](https://www.sociomedia.co.jp/9099)
- [ユーザーの言葉を使う](https://www.sociomedia.co.jp/9108)
- [ユーザーの記憶に頼らない](https://www.sociomedia.co.jp/9111)
- [エラーを回避する](https://www.sociomedia.co.jp/9138)
- [フィッツの法則](https://www.sociomedia.co.jp/9146)
- [ヒックの法則](https://www.sociomedia.co.jp/9177)
- [メンタルモデル](https://www.sociomedia.co.jp/9012)、[マッピング](https://www.sociomedia.co.jp/9049)、[モードレス](https://www.sociomedia.co.jp/9094)、[フリップフロップ問題を避ける](https://www.sociomedia.co.jp/9502)
- [プリコンピュテーション](https://www.sociomedia.co.jp/9123)、[タスクコヒーレンス](https://www.sociomedia.co.jp/9194)、[ショートカットを用意する](https://www.sociomedia.co.jp/9228)、[モバイルでは包括的より階層的に](https://www.sociomedia.co.jp/9801)
- [複雑性保存の法則](https://www.sociomedia.co.jp/9187)、[ユーザーがとれる操作がひとつしかないなら自動化する](https://www.sociomedia.co.jp/9299)、[整合性を損なうような操作をユーザーに求めない](https://www.sociomedia.co.jp/9408)、[値を入力させるのではなく結果を選ばせる](https://www.sociomedia.co.jp/9464)、[ユーザーが入力したものはユーザーのもの](https://www.sociomedia.co.jp/9398)

**デジタル庁デザインシステム** — <https://design.digital.go.jp/>

部品ごとの使い方とアクセシビリティ。この連載で引いたページ:

- [ボタン: 使い方](https://design.digital.go.jp/components/button/usage/)、[ボタン: アクセシビリティ](https://design.digital.go.jp/components/button/accessibility/)
- [スイッチ](https://design.digital.go.jp/components/switch/)、[チェックボックス: 使い方](https://design.digital.go.jp/components/checkbox/usage/)、[インプットテキスト: 使い方](https://design.digital.go.jp/components/input-text/usage/)
- [カラー](https://design.digital.go.jp/foundations/color/)、[タイポグラフィ](https://design.digital.go.jp/foundations/typography/)、[余白](https://design.digital.go.jp/foundations/spacing/)
- [ウェブアクセシビリティ](https://design.digital.go.jp/webaccessibility/)
- [ステップナビゲーション](https://design.digital.go.jp/components/step-navigation/)、[パンくずナビゲーション: 使い方](https://design.digital.go.jp/components/breadcrumb/usage/)、[プログレスインジケーター](https://design.digital.go.jp/components/progress-indicator/)、[ディスクロージャー](https://design.digital.go.jp/components/disclosure/)
- [インプットテキスト: 使い方](https://design.digital.go.jp/components/input-text/usage/) — 入力値の文字種を限定しない

**ウェブアクセシビリティ基盤委員会（WAIC）「WCAG 2.1（日本語訳）」** — <https://waic.jp/translations/WCAG21/>。**「WCAG 2.2（日本語訳）」** — <https://waic.jp/translations/WCAG22/>（第8章で引く達成基準3.3.7 冗長な入力項目、3.3.8 アクセシブルな認証）。WCAG はウェブコンテンツ・アクセシビリティ・ガイドラインの略

**Apple「Human Interface Guidelines」（日本語）** — <https://developer.apple.com/jp/design/human-interface-guidelines/>。第8章で引くページ: [データの入力](https://developer.apple.com/jp/design/human-interface-guidelines/entering-data)、[取り消し/やり直し](https://developer.apple.com/jp/design/human-interface-guidelines/undo-and-redo)

**導線・ログイン・入力の基準（第7・8章）**

- GOV.UK Design System「[Back link](https://design-system.service.gov.uk/components/back-link/)」 — 入口が多いなら「戻る」ではなく行き先を書く

- 米国国立標準技術研究所（NIST）「[SP 800-63B 第4版 Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html)」 — パスワードの表示、貼り付けとパスワードマネージャー、構成ルールと定期変更を求めない
- web.dev「[ログイン フォームのベスト プラクティス](https://web.dev/articles/sign-in-form-best-practices?hl=ja)」 — 入力を重複させない、表示の切り替え
- GOV.UK Design System「[Passwords](https://design-system.service.gov.uk/patterns/passwords/)」 — 貼り付け、長さの下限、定期変更を求めない

**入力欄の属性（第10章）**

- MDN — [inputmode 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inputmode)、[input type="tel"](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/tel)、[autocomplete 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/autocomplete)、[datalist 要素](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/datalist)、[enterkeyhint 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/enterkeyhint)、[autocapitalize 属性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/autocapitalize) — 属性ごとの値と動き（英語）
- WHATWG「[HTML Living Standard — Autofill](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill)」 — autocomplete の値の一覧
- Chrome for Developers — [Chrome の自動入力で日本語のふりがなに対応](https://developer.chrome.com/blog/japanese-phonetic-name-autofill?hl=ja)、[WebOTP API](https://developer.chrome.com/docs/identity/web-apis/web-otp)
- GOV.UK — [Why the GOV.UK Design System team changed the input type for numbers](https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/)、[Phone numbers](https://design-system.service.gov.uk/patterns/phone-numbers/)、[Dates](https://design-system.service.gov.uk/patterns/dates/)、[Date input](https://design-system.service.gov.uk/components/date-input/)
- web.dev — [住所と支払いのフォームのベスト プラクティス](https://web.dev/articles/payment-and-address-form-best-practices?hl=ja)、[SMS OTP フォームのベスト プラクティス](https://web.dev/articles/sms-otp-form?hl=ja)、[パスキーのフォーム自動入力](https://web.dev/articles/passkey-form-autofill?hl=ja)
- W3C「[ARIA Authoring Practices Guide — Combobox Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)」 — 候補を出す入力欄のキーボード操作
- 日本郵便「[郵便番号データダウンロード](https://www.post.japanpost.jp/service/search/zipcode/download/)」 — 郵便番号データと郵便番号・デジタルアドレス API

## NN/g（ニールセン・ノーマン・グループ）の記事

英語です。原則の名前と要点だけ押さえれば十分で、本文はブラウザの翻訳で読めます。

- [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/) — 10原則の本体
- [Jakob's Law of Internet User Experience](https://www.nngroup.com/videos/jakobs-law-internet-ux/) — 利用者は他のサイトと同じ動きを期待する
- [How Users Read on the Web](https://www.nngroup.com/articles/how-users-read-on-the-web/) — 人は読まない、拾い読みする
- [Recognition vs. Recall in UX](https://www.nngroup.com/articles/recognition-and-recall/) — 記憶より認識
- [Icon Usability](https://www.nngroup.com/articles/icon-usability/) — アイコンにはテキストラベル
- [Toggle-Switch Guidelines](https://www.nngroup.com/articles/toggle-switch-guidelines/) — スイッチのラベルと使いどころ
- [Confirmation Dialogs Can Prevent User Errors — If Not Overused](https://www.nngroup.com/articles/confirmation-dialog/) — 確認は重大なときだけ、ボタンは結果が分かる言葉で
- [Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/) — エラー文の書き方
- [The Principle of Proximity in Gestalt Psychology](https://www.nngroup.com/articles/gestalt-proximity/) — 近いものはまとまって見える
- [Fitts's Law and Its Applications in UX](https://www.nngroup.com/articles/fitts-law/) — 大きく近いものは押しやすい
- [Progress Indicators Make a Slow System Less Insufferable](https://www.nngroup.com/articles/progress-indicators/) — 処理中の表示と待ち時間の目安
- [Breadcrumbs: 11 Design Guidelines for Desktop and Mobile](https://www.nngroup.com/articles/breadcrumbs/) — パンくず
- [Designing Empty States in Complex Applications: 3 Guidelines](https://www.nngroup.com/articles/empty-state-interface-design/) — 空の画面
- [Mental Models and User Experience Design](https://www.nngroup.com/articles/mental-models/) — メンタルモデル
- [Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/) — 段階的開示
- [The Power of Defaults](https://www.nngroup.com/articles/the-power-of-defaults/) — 初期値の力
- [Wizards: Definition and Design Recommendations](https://www.nngroup.com/articles/wizards/) — ウィザードの向き不向き
- [Flexibility and Efficiency of Use](https://www.nngroup.com/articles/flexibility-efficiency-heuristic/) — 10原則の7番目
- [Help and Documentation](https://www.nngroup.com/articles/help-and-documentation/) — 10原則の10番目
- [Preventing User Errors: Avoiding Unconscious Slips](https://www.nngroup.com/articles/slips/) — 制約、提案、初期値、寛容な形式
- [Preventing User Errors: Avoiding Conscious Mistakes](https://www.nngroup.com/articles/user-mistakes/) — 取り消し
- [Website Forms Usability: Top 10 Recommendations](https://www.nngroup.com/articles/web-form-design/) — フォームの基本
- [Stop Password Masking](https://www.nngroup.com/articles/stop-password-masking/) — パスワードを隠したままにしない

## 書籍

| 書籍 | 向いている目的 |
| --- | --- |
| D. A. ノーマン『[誰のためのデザイン？ 増補・改訂版 — 認知科学者のデザイン原論](https://www.shin-yo-sha.co.jp/book/b455574.html)』新曜社、2015年 | 人が操作に迷う理由と、分かりやすいデザインの原理を理解する。シグニファイア・フィードバック・制約・概念モデル・対応づけの出どころ |
| Jenifer Tidwell『[デザイニング・インターフェース 第2版](https://www.oreilly.co.jp/books/9784873115313/)』オライリー・ジャパン、2011年 | 画面構成・ナビゲーション・入力などの解決パターンを実務で引く。画面例には時代を感じるが、パターンの体系は今も使える |

前者は考え方の土台、後者はパターン集です。まず一冊なら前者です。

## 道具

- [eslint-plugin-jsx-a11y](https://www.npmjs.com/package/eslint-plugin-jsx-a11y)（React）、[eslint-plugin-vuejs-accessibility](https://www.npmjs.com/package/eslint-plugin-vuejs-accessibility)（Vue） — アクセシビリティの基本を lint で指摘する
- Chrome「[Lighthouse の概要](https://developer.chrome.com/docs/lighthouse/overview?hl=ja)」 — ブラウザからアクセシビリティ診断を実行する

---

連載の入口 → [UI設計の基礎](README.md)
