# 6. Markdown と Mermaid

- Mermaid は、テキストで書いた定義から図を生成するツール[^1]
- Markdown の中に ` ```mermaid ` で始まるコードブロックを置き、その中に図の定義を書く
- 図もテキストなので差分を確認でき、AI に書かせることも読ませることもできる

Mermaid の図は、次のツールで表示できます。

| ツール | 対応状況 |
| --- | --- |
| VS Code | バージョン 1.121 以降は、プレビュー（4.1）に標準で表示される[^2] |
| GitHub | Issue、プルリクエスト、Markdown のファイルなどで表示される[^3] |
| MkDocs | 設定を追加すれば、変換後の HTML に図が表示される（8章） |
| SharePoint、OneDrive | 公式の発表に、Mermaid への対応についての記載はない[^4] |

## 6.1 状態遷移図

遷移は `状態 --> 状態 : イベント` の形で、1行に1つずつ書きます。`[*]` は開始点、`direction LR` は左から右へ並べる指定です。

````markdown title="記述例"
```mermaid
stateDiagram-v2
    direction LR
    [*] --> 待機
    待機 --> 計測中 : 開始要求
    計測中 --> 待機 : 計測完了
    計測中 --> 異常 : センサ異常
    異常 --> 待機 : リセット
```
````

<div class="preview" markdown>

表示結果

```mermaid
stateDiagram-v2
    direction LR
    [*] --> 待機
    待機 --> 計測中 : 開始要求
    計測中 --> 待機 : 計測完了
    計測中 --> 異常 : センサ異常
    異常 --> 待機 : リセット
```

</div>

## 6.2 シーケンス図

メッセージは `送信元->>送信先: メッセージ` の形で、上から順に書きます。`-->>` は破線の矢印で、応答を表すときに使います。

````markdown title="記述例"
```mermaid
sequenceDiagram
    participant App as アプリ
    participant Drv as UART ドライバ
    participant HW as UART
    App->>Drv: 送信要求
    Drv->>HW: 送信データを書き込む
    HW-->>Drv: 送信完了割り込み
    Drv-->>App: 送信完了を通知
```
````

<div class="preview" markdown>

表示結果

```mermaid
sequenceDiagram
    participant App as アプリ
    participant Drv as UART ドライバ
    participant HW as UART
    App->>Drv: 送信要求
    Drv->>HW: 送信データを書き込む
    HW-->>Drv: 送信完了割り込み
    Drv-->>App: 送信完了を通知
```

</div>

## 6.3 注意点

- レイアウトは自動で決まる。図形の位置や線の経路は細かく指定できない
- 回路図など、配置そのものに意味がある図は、Mermaid ではなく画像で入れる（7章）
- ツールによって対応する Mermaid のバージョンが異なる。新しい種類の図は表示されないことがある

[^1]: [About Mermaid（Mermaid）](https://mermaid.js.org/intro/)
[^2]: [Visual Studio Code 1.121](https://code.visualstudio.com/updates/v1_121)
[^3]: [ダイアグラムの作成（GitHub Docs）](https://docs.github.com/ja/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
[^4]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
