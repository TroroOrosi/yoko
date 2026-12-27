# 要旨の横に置く（yoko）

日本語原稿の自分の文の横に、DOI から取得した論文要旨の原文を並べて読み、本文の確認印と抜き書き箇所を CSV で持ち帰るブラウザ完結ツールです。

- **公開ツール（ログイン不要・ブラウザで即利用可）**：https://troroorosi.github.io/yoko/
- **解説記事（Zenn）**：https://zenn.dev/formeia/articles/83857e58a4c1ac

## 特徴と境界

- **原稿本文は外部送信しません**：送信するのは確認画面で確かめた DOI のみ（`api.crossref.org` と `api.openalex.org`）。
- **通信なしの見本で試せます**：「見本を入れる」を押すと 4 行のサンプルで操作と CSV 出力を確認できます。
- **引用の正誤を自動判定しません**：要旨が取れない DOI にも原文リンクを残し、本文確認の印は人が付ける設計です。

## 関連ツール・感想窓口

- DOI・arXiv ID の登録・書誌照合：[ja-doi-check](https://troroorosi.github.io/ja-doi-check/)
- FORMEIA 公開ツール一覧・実務窓口：https://troroorosi.github.io/
- 誤判定や改善の連絡：[GitHub Issue](https://github.com/TroroOrosi/TroroOrosi.github.io/issues/new) または [Zenn記事コメント](https://zenn.dev/formeia/articles/83857e58a4c1ac)

## ライセンス

[MIT License](LICENSE)
