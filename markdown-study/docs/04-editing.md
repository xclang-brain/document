# 4. 編集方法

Markdown はテキストなので、どのエディタでも編集できます。ここでは VS Code での方法を説明します。

## 4.1 VS Code でプレビューを見ながら編集する

VS Code は、拡張機能を入れなくても Markdown のプレビューを表示できます[^1]。

| 操作 | キー |
| --- | --- |
| プレビューを横に並べて開く | ++ctrl+k++ を押してから ++v++ |
| 編集画面をプレビューに切り替える | ++ctrl+shift+v++ |

- 左で書き、右のプレビューで表示を確かめる。プレビューは、入力に合わせて更新される
- 編集画面とプレビューは、スクロールが連動する
- エクスプローラーの「アウトライン」に見出しの一覧が出る。文書の構成を確かめ、見出しへ移動できる
- Mermaid の図（5章）もプレビューに表示される（VS Code 1.121 以降）[^2]

## 4.2 Copilot に書かせる

Copilot Chat に、Markdown で書くように頼みます。

| 頼むこと | 依頼の例 |
| --- | --- |
| 下書きを作る | 「この関数の処理を、Markdown の仕様書にまとめて」 |
| 表にする | 「貼り付けた Excel の表を、Markdown の表にして」 |
| 図にする | 「この状態遷移を、Mermaid の状態遷移図にして」 |
| 直す | 「この文書の表記ゆれを直して」 |

- Copilot が書いた内容は、プレビューで表示を確かめ、内容が正しいかを人が確かめる

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^2]: [Visual Studio Code 1.121](https://code.visualstudio.com/updates/v1_121)
