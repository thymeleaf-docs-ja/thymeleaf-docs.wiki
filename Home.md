Githubよくわかってないので適当に使ってますけど、こんな風にしたほうがいいよとかあったら教えてください。

## 最初に

Thymeleafのドキュメントの日本語翻訳プロジェクトへようこそ。翻訳に参加するには、まず最初にThymeleafプロジェクト自体のCONTRIBUTINGを確認してください。

https://github.com/thymeleaf/thymeleaf/blob/3.0-master/CONTRIBUTING.markdown

上記の条件で問題なければ、一緒に楽しみましょうー。 @bufferings までツイッターで連絡ください。このORGにメンバーとして追加します。

## Project

"Using Thymeleaf Ja 3.0"作ってみた。思いついたタスクをこっちで書いといて、着手する前にIssueにConvertしとくと便利そうかな。

https://github.com/thymeleaf-docs-ja/thymeleaf-docs/projects/1

## Rules

こういうところ気にして書いてます的な。

[Rules](Rules)

## Words

翻訳するかカタカナにするかとか迷ったりするので。そういうのはメモ。

[Words](Words)

## Build

gradleとPandoc入れておけば十分かと。参照:

https://github.com/thymeleaf-docs-ja/thymeleaf-docs/blob/devja/README.md

## 進め方：全体

こんな感じで進めてみるかな

1. devjaブランチから作業ブランチを切る
1. devjaブランチに対してpull requestを出す
1. ぜーんぶ終わったら変更内容を1個のコミットにまとめてmasterjaブランチにpushする
1. masterjaからthymeleaf本家のリポジトリにpull requestを出す

masterはupstreamの追従用のブランチとして使用しようと思う。

## 進め方：個別

1章ずつ進めたらいいかな。

1. 準備
    1. プロジェクトボード( https://github.com/thymeleaf-docs-ja/thymeleaf-docs/projects/1 ) を見て、Issue化されてなかったらIssue化する
    1. 翻訳したい章のIssueに自分をアサインする
    1. プロジェクトボードのタスクをDoingに移動する
    1. Issue番号のブランチをdevjaから切ってそこで作業をする
1. 翻訳
    1. オリジナルの文章をコメントとしてコピーする
    1. 翻訳する
1. レビュー
    1. Issue番号のブランチからdevjaにプルリクエスト出す
    1. プロジェクトボードのタスクをReviewに移動する
    1. レビューが終わってマージされたらIssueとタスクをクローズする
