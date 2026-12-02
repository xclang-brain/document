# 6. Markdown と Mermaid

- Mermaid は、テキストから図を作るツール[^1]
- Markdown の中に ` ```mermaid ` で始まるコードブロックを作り、その中に図を書く
- 図もテキストなので、差分を確認でき、AI に書かせることも読ませることもできる

Mermaid の図は、次のツールで表示できます。

| ツール | 対応 |
| --- | --- |
| VS Code | 1.121 以降は、プレビュー（4.1）に標準で表示される[^2] |
| GitHub | Issue、プルリクエスト、Markdown ファイルなどで表示される[^3] |
| MkDocs | 設定を追加すると、変換した HTML に表示される（8章） |

## 6.1 状態遷移図

`状態 --> 状態 : イベント` の形で、1行に1つの遷移を書きます。`[*]` は開始を表します。`direction LR` は、左から右に並べる指定です。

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

`送り手->>受け手: メッセージ` の形で、上から順に書きます。`-->>` は破線の矢印で、応答に使います。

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

- 図の配置は自動で決まる。図形の位置や線の経路を細かく指定することはできない
- 回路図や、配置に意味がある図は、Mermaid ではなく画像で入れる（7章）
- 表示するツールによって Mermaid のバージョンが違う。新しい種類の図は、表示されないことがある

[^1]: [About Mermaid（Mermaid）](https://mermaid.js.org/intro/)
[^2]: [Visual Studio Code 1.121](https://code.visualstudio.com/updates/v1_121)
[^3]: [ダイアグラムの作成（GitHub Docs）](https://docs.github.com/ja/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
