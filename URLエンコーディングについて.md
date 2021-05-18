# 盤面のURLエンコーディングについて（案）

メモ
- 日本語文字列のエンコードには [encodeURIComponent()](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) 関数を使う
- 「じっくり推理パズル」の最後の方の盤面でも2000文字は超えないようにしたい
- `/`で各要素を区切っていくイメージ

書式
- プレフィックス：`https://subaru-saito1.github.io/suirieditor?`
- numElems, numItemsの表示：`/3/5`
- 要素名：`/%xx%xx%xx`
- サブ要素フラグ：`/n`　　サブ要素の個数
  - Type0: `0/start/size/contents`
  - Type1: `1/start/size/contents1/contents2`
- 項目名：`%xx%xx%xx`