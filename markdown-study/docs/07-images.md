# 7. Markdown と画像

- 画像は Markdown のファイルには埋め込まれない。別に置いた画像ファイルを、パスで参照する
- スクリーンショット、写真、測定波形、他のツールで描いた図などは、画像として入れる

## 7.1 書き方

```markdown title="記述例"
![UART の送信波形](img/uart-frame.png)
```

<div class="preview" markdown>

表示結果

![UART の送信波形](img/uart-frame.png)

</div>

- `[ ]` の中には画像の説明を書く
- `( )` の中には画像ファイルのパスを書く

## 7.2 置き場所

- 画像は、Markdown のファイルと同じフォルダか、その下のフォルダ（`img/` など）に置く
- パスは相対パスで書く。フォルダごと移動してもリンクが切れない[^1]

```text
docs/
├── 07-images.md        # ここから img/uart-frame.png を参照する
└── img/
    └── uart-frame.png
```

## 7.3 VS Code での貼り方

コピーした画像（スクリーンショットなど）を編集画面に貼り付けると、画像ファイルが保存され、`![](パス)` が挿入される[^2]。

## 7.4 大きさの指定

Markdown には、画像の大きさを指定する記法がない。

VS Code と GitHub では、HTML の `<img>` タグを使って指定する。

```html
<img src="img/uart-frame.png" alt="UART の送信波形" width="400">
```

MkDocs では、画像の記法の後ろに属性を付けて指定する[^3]。

```markdown
![UART の送信波形](img/uart-frame.png){ width="400" }
```

[^1]: [基本的な書き込みと書式設定の構文（GitHub Docs）](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
[^2]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^3]: [Images（Material for MkDocs）](https://squidfunk.github.io/mkdocs-material/reference/images/)
