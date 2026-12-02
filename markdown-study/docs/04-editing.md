# 4. 編集方法

Markdown はテキストファイルなので、どのエディターでも編集できます。ここでは VS Code を使う方法を説明します。

## 4.1 VS Code での編集

VS Code には、Markdown のプレビュー機能が標準で付いています[^1]。拡張機能は不要です。

| 操作 | キー |
| --- | --- |
| プレビューを横に並べて開く | ++ctrl+k++ を押してから ++v++ |
| 編集画面をプレビューに切り替える | ++ctrl+shift+v++ |

左で編集し、右のプレビューで表示を確認します。プレビューは入力に合わせて更新されます。

## 4.2 Copilot への依頼

Copilot Chat に言葉で指示して、Markdown の文書を作成・編集します。

| 用途 | 依頼の例 |
| --- | --- |
| 下書きの作成 | 「この関数の処理を、Markdown の仕様書にまとめて」 |
| 図の作成 | 「この状態遷移を、Mermaid の状態遷移図にして」 |
| 校正 | 「この文書の表記ゆれを直して」 |

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
