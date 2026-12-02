# 5. Markdown と Mermaid

- Mermaid は、テキストから図を作るツール[^1]
- Markdown の中に ` ```mermaid ` で始まるコードブロックを作り、その中に図を書く
- 図もテキストなので、差分を確認でき、AI に書かせることも読ませることもできる

Mermaid の図は、次の場所で表示されます。

| 場所 | 対応 |
| --- | --- |
| VS Code | 1.121 以降は、プレビューに標準で表示される（4.1） |
| GitHub | Issue、プルリクエスト、Markdown ファイルなどで表示される[^2] |
| MkDocs | 設定を追加すると表示される（7章） |

## 5.1 フローチャート

箱を `-->` でつなぎます。`LR` は左から右、`TB` は上から下に並べる指定です。

````markdown
```mermaid
flowchart LR
    A["電源 ON"] --> B["初期化"]
    B --> C{"自己診断"}
    C -->|正常| D["通常動作"]
    C -->|異常| E["エラー表示"]
```
````

```mermaid
flowchart LR
    A["電源 ON"] --> B["初期化"]
    B --> C{"自己診断"}
    C -->|正常| D["通常動作"]
    C -->|異常| E["エラー表示"]
```

## 5.2 状態遷移図

`状態 --> 状態 : イベント` の形で、1行に1つの遷移を書きます。`[*]` は開始を表します。

````markdown
```mermaid
stateDiagram-v2
    [*] --> 待機
    待機 --> 計測中 : 開始要求
    計測中 --> 待機 : 計測完了
    計測中 --> 異常 : センサ異常
    異常 --> 待機 : リセット
```
````

```mermaid
stateDiagram-v2
    [*] --> 待機
    待機 --> 計測中 : 開始要求
    計測中 --> 待機 : 計測完了
    計測中 --> 異常 : センサ異常
    異常 --> 待機 : リセット
```

## 5.3 シーケンス図

`送り手->>受け手: メッセージ` の形で、上から順に書きます。`-->>` は破線の矢印で、応答に使います。

````markdown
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

## 5.4 注意点

- 図の配置は自動で決まる。箱の位置や線の通り道を細かく指定することはできない
- 回路図や、配置に意味がある図は、Mermaid ではなく画像で入れる（6章）
- 表示するツールによって Mermaid のバージョンが違う。新しい種類の図は、表示されないことがある

[^1]: [About Mermaid（Mermaid）](https://mermaid.js.org/intro/)
[^2]: [ダイアグラムの作成（GitHub Docs）](https://docs.github.com/ja/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
