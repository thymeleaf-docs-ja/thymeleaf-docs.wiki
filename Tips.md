```
<!--
That `prod : ${prods}` attribute value you see above means "for each element in
the result of evaluating `${prods}`, repeat this fragment of template setting
that element into a variable called prod". Let's give a name each of the things
we see:
-->
上記の `prod : ${prods}` 属性値は「 `${prods}` の評価結果の各要素に対して、その要素をprodという変数に詰めて、
このテンプレートのフラグメントを繰り返し処理する」という意味になります。呼び名を決めておきましょう。
```

* 基本
  * 英語版の文章をHTMLコメントで記載、その下に日本語の文章を記載
  * 1つのパラグラフを1行の日本語で書く(半角スペースが入らないようにするため。日本語には単語の区切りがないので。)
  * markdownの要素( `abcde` や **abcde** など)の前後には半角スペースを入れる
  * 本文中の"ダブルクォート"は「かっこ」に置き換える
* 本文中のHTMLコメント
  * 英語版の文中に `<!-- -->` が含まれる場合はそこでコメントアウトが終了してしまわないように `<!ーー ーー>` に置換
* コードサンプル
  * コードサンプルで、翻訳する必要がない部分はコメントアウト不要でそのまま書いておく
  * コードサンプルのJavadocなどで英語コメントが含まれていて、それを翻訳する場合はコード全体をコメントアウトしてコピーして翻訳する
* 行間
  * 3.0のドキュメントは次のように行間を開けているみたいなので従うことにする
    * `==============` の前は4行 
    * `--------------` の前は3行
    * `### abcde` の前は2行



