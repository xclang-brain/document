# 4. 編集方法

Markdown はテキストファイルなので、どのエディターでも編集できる。SharePoint や OneDrive に置いたファイルは、ブラウザ上でも編集できる[^1]。ここでは、VS Code で編集する方法と、AI に依頼する方法を説明する。

## 4.1 VS Code での編集

VS Code には、Markdown のプレビュー機能が標準で付いている[^2]。拡張機能は不要である。

- ++ctrl+k++ を押してから ++v++ で、プレビューを横に並べて開く
- 左で編集し、右のプレビューで表示を確認する。プレビューは入力に合わせて更新される
- プレビューをダブルクリックすると、編集画面の該当箇所に移動する[^2]
- 試験的な機能として、レンダリングした表示のまま編集できる「Markdown Editor」もある。エディター右上の「…」から「Reopen Editor With」→「Markdown Editor」を選ぶ[^2]

## 4.2 AI への依頼

AI に言葉で指示して、Markdown の文書を作成・編集する。

| 用途 | 依頼の例 |
| --- | --- |
| 下書きの作成 | 「この関数の処理を、Markdown の仕様書にまとめて」 |
| 図の作成 | 「この状態遷移を、Mermaid の状態遷移図にして」 |
| 校正 | 「この文書の表記ゆれを直して」 |

[^1]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
[^2]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
