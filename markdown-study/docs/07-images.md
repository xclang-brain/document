# 7. Markdown と画像

- 画像は Markdown のファイルには埋め込まれない。画像ファイルを別に置き、Markdown からパスで参照する
- スクリーンショット、写真、測定波形、他のツールで描いた図などを載せるときに使う

## 7.1 書き方

```markdown title="記述例"
![UART の送信波形](img/uart-frame.png)
```

<div class="preview" markdown>

表示結果

![UART の送信波形](img/uart-frame.png)

</div>

- `[ ]` の中には画像の説明を書く。画像が表示できないときは、この説明が代わりに表示される
- `( )` の中には画像ファイルのパスを書く

## 7.2 置き場所

- 画像は、Markdown のファイルと同じフォルダか、その下のフォルダ（`img/` など）に置く
- パスは相対パスで書く。フォルダごと移動してもリンクが切れない[^1]
- `C:\Users\...` のような絶対パスで書くと、他の人の環境では表示されない

```text
docs/
├── 07-images.md        # ここから img/uart-frame.png を参照する
└── img/
    └── uart-frame.png
```

- 他のツールで描いた図を画像として入れる場合は、元データも一緒に管理する。画像だけでは後から修正できない

## 7.3 VS Code での貼り方

- コピーした画像（スクリーンショットなど）を編集画面に貼り付けると、画像ファイルが保存され、`![](パス)` が挿入される[^2]
- エクスプローラーから画像ファイルをドラッグし、++shift++ を押しながら編集画面にドロップしても挿入できる
- 貼り付けた画像の保存先は、設定項目 `markdown.copyFiles.destination` で指定できる

## 7.4 大きさの指定

Markdown には、画像の大きさを指定する記法がありません。

VS Code と GitHub では、HTML の `<img>` タグを使って指定します。

```html
<img src="img/uart-frame.png" alt="UART の送信波形" width="400">
```

MkDocs では、画像の記法の後ろに属性を付けて指定します（`attr_list` の設定が必要）[^3]。MkDocs で `<img>` タグを使うと、標準の設定では画像のパスがずれて表示されません。

```markdown
![UART の送信波形](img/uart-frame.png){ width="400" }
```

ただし、この書き方は VS Code のプレビューと GitHub では解釈されず、`{ width="400" }` が文字のまま表示されます。

[^1]: [基本的な書き込みと書式設定の構文（GitHub Docs）](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
[^2]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^3]: [Images（Material for MkDocs）](https://squidfunk.github.io/mkdocs-material/reference/images/)
