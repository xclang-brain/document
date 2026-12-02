# 2. Markdown とは

- 記号を使って、見出しや箇条書きなどの書式を表すテキスト形式。2004年に John Gruber が公開した[^1]
- 拡張子は `.md`。中身はテキストなので、メモ帳でも開ける
- 整形して表示しなくても、そのまま文章として読めるように作られている[^2]

## 2.1 基本の記法

| 書くもの | 書き方 |
| --- | --- |
| 見出し | `# 見出し1`、`## 見出し2`、`### 見出し3` |
| 箇条書き | `- 項目` |
| 番号付きの箇条書き | `1. 項目` |
| 太字 | `**太字**` |
| コード | 文中は `` `code` ``、複数行は ` ``` ` の行で囲む |
| リンク | `[表示する文字](URL)` |
| 表 | 列を `|` で区切り、見出し行の下に `| --- |` の行を書く |
| 画像 | `![説明](画像のパス)`（6章） |

## 2.2 記述例と表示結果

次のように書きます。

```markdown
## UART 受信処理

受信割り込みで **1バイトずつ** リングバッファに格納する。

| 項目 | 値 |
| --- | --- |
| ボーレート | 115200 bps |
| バッファ長 | 256 バイト |

- オーバーランを検出したら、エラーカウンタを加算する
- データの取り出しは `uart_read()` で行う
```

次のように表示されます。

<div class="md-sample" markdown>

<p class="md-sample-heading">UART 受信処理</p>

受信割り込みで **1バイトずつ** リングバッファに格納する。

| 項目 | 値 |
| --- | --- |
| ボーレート | 115200 bps |
| バッファ長 | 256 バイト |

- オーバーランを検出したら、エラーカウンタを加算する
- データの取り出しは `uart_read()` で行う

</div>

## 2.3 仕様とツールによる違い

- 共通の仕様は CommonMark。最初の Markdown の説明にはあいまいな部分があり、ツールごとに解釈が分かれたため作られた[^3]
- GitHub の Markdown は、CommonMark に表やタスクリストなどを追加したもの（GitHub Flavored Markdown）[^4]
- 見出し、箇条書き、リンクなどは、どのツールでも同じように書ける。表、脚注、Mermaid（5章）などは、対応していないツールがある

[^1]: [Markdown（Daring Fireball）](https://daringfireball.net/projects/markdown/)
[^2]: [Markdown: Syntax（Daring Fireball）](https://daringfireball.net/projects/markdown/syntax)
[^3]: [CommonMark](https://commonmark.org/)
[^4]: [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
