# 6. Markdown と画像

- 画像は Markdown のファイルの中には入らない。画像ファイルを別に置き、Markdown からパスで参照する
- スクリーンショット、写真、測定した波形、他のツールで描いた図などを入れるときに使う

## 6.1 書き方

```markdown
![UART の送信波形](img/uart-frame.png)
```

![UART の送信波形](img/uart-frame.png)

- `[ ]` の中には画像の説明を書く。画像を表示できないときに、代わりに表示される
- `( )` の中には画像ファイルのパスを書く

## 6.2 置き場所

- 画像は、Markdown と同じフォルダか、その下のフォルダ（`img/` など）に置く
- パスは相対パスで書く。フォルダごと移動しても、画像が表示される[^1]
- `C:\Users\...` のような自分の PC のパスを書くと、他の人の環境では表示されない

```text
docs/
├── 06-images.md        # ここから img/uart-frame.png を参照する
└── img/
    └── uart-frame.png
```

## 6.3 VS Code での貼り方

- スクリーンショットなどをコピーし、Markdown の編集画面に貼り付ける。画像ファイルが保存され、`![](パス)` が挿入される[^2]
- 画像ファイルをエクスプローラーからドラッグし、++shift++ を押しながら編集画面にドロップしても挿入できる
- 貼り付けた画像の保存先は、設定の `markdown.copyFiles.destination` で決められる

## 6.4 大きさの指定

Markdown の記法には、画像の大きさを指定する方法がありません。次のどちらかで指定します。

| 方法 | 書き方 | 使える場所 |
| --- | --- | --- |
| HTML の `<img>` タグ | `<img src="img/uart-frame.png" alt="UART の送信波形" width="400">` | VS Code、GitHub、MkDocs |
| 属性を後ろに付ける | `![UART の送信波形](img/uart-frame.png){ width="400" }` | MkDocs（設定が必要）[^3] |

## 6.5 Mermaid と画像の使い分け

| | Mermaid | 画像 |
| --- | --- | --- |
| 向いている図 | フローチャート、状態遷移図、シーケンス図 | スクリーンショット、写真、測定した波形、回路図 |
| 差分 | 変更した行がわかる | 変更があったことしかわからない |
| 修正 | Markdown の中のテキストを直す | 元のデータを直し、画像を書き出し直す |

- 他のツールで描いた図を画像にして入れるときは、元のデータも一緒に管理する。画像だけでは修正できない

[^1]: [基本的な書き込みと書式設定の構文（GitHub Docs）](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
[^2]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^3]: [Images（Material for MkDocs）](https://squidfunk.github.io/mkdocs-material/reference/images/)
