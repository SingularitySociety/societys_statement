# セキュリティ脅威マップの front matter を grand_parent にそろえる（Issue #150）

## ゴール

`development/security/` の12ページの `grandparent:` を、just-the-docs が読む `grand_parent:` に書き換える。値（`"開発の心得"`）は変えない。

## 確かめること

1. `grep -rn "^grandparent:" --include='*.md' .` が0件になる
2. 差分がキー名の12行だけである
3. 公開後、各ページのパンくずが「開発の心得 › セキュリティ脅威マップ › ページ名」のまま変わらない
