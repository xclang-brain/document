# 6. Markdown と Mermaid

- Mermaid は、テキストで書いた定義から図を生成するツール[^1]
- Markdown の中に ` ```mermaid ` で始まるコードブロックを置き、その中に図の定義を書く
- 図もテキストなので差分を確認でき、AI に書かせることも読ませることもできる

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

## 6.3 デザインの指定

色やグループ分けを指定すると、図が読みやすくなります。

### 色分け（状態遷移図）

`classDef` で色を定義し、`class` で状態に適用します[^2]。

````markdown title="記述例"
```mermaid
stateDiagram-v2
    direction LR
    classDef idle fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef busy fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef error fill:#ffebee,stroke:#c62828,color:#b71c1c,font-weight:bold
    state "待機" as Idle
    state "計測中" as Busy
    state "異常" as Error
    [*] --> Idle
    Idle --> Busy : 開始要求
    Busy --> Idle : 計測完了
    Busy --> Error : センサ異常
    Error --> Idle : リセット
    class Idle idle
    class Busy busy
    class Error error
```
````

<div class="preview" markdown>

表示結果

```mermaid
stateDiagram-v2
    direction LR
    classDef idle fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef busy fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef error fill:#ffebee,stroke:#c62828,color:#b71c1c,font-weight:bold
    state "待機" as Idle
    state "計測中" as Busy
    state "異常" as Error
    [*] --> Idle
    Idle --> Busy : 開始要求
    Busy --> Idle : 計測完了
    Busy --> Error : センサ異常
    Error --> Idle : リセット
    class Idle idle
    class Busy busy
    class Error error
```

</div>

### 配色とグループ分け（シーケンス図）

図全体の配色は、先頭の `config` で指定します[^3]。図の中では、次の書き方が使えます[^4]。

| 書き方 | 効果 |
| --- | --- |
| `autonumber` | メッセージに番号を付ける |
| `box 色 名前` 〜 `end` | 参加者をグループにまとめる |
| `+`、`-` | 処理中の区間を帯で示す |
| `Note` | 注記を付ける |
| `rect 色` 〜 `end` | 範囲に背景色を付ける |

````markdown title="記述例"
```mermaid
---
config:
  theme: base
  themeVariables:
    actorBkg: "#14304d"
    actorBorder: "#14304d"
    actorTextColor: "#ffffff"
    signalColor: "#37474f"
    signalTextColor: "#263238"
    noteBkgColor: "#fff8e1"
    noteBorderColor: "#f9a825"
    activationBkgColor: "#b3d4f5"
    activationBorderColor: "#14304d"
---
sequenceDiagram
    autonumber
    box rgb(232, 240, 250) ソフトウェア
        participant App as アプリ
        participant Drv as UART ドライバ
    end
    box rgb(255, 244, 229) ハードウェア
        participant HW as UART
    end
    App->>+Drv: 送信要求
    Drv->>HW: 送信データを書き込む
    Note right of HW: 送信中
    HW-->>Drv: 送信完了割り込み
    Drv-->>-App: 送信完了を通知
    rect rgb(253, 236, 234)
        Note over Drv,HW: 異常時
        HW-->>Drv: エラー割り込み
        Drv-->>App: エラーを通知
    end
```
````

<div class="preview" markdown>

表示結果

<!-- このサイトのテーマは図の配色を上書きするため、表示用の図には themeCSS と fontFamily を足している -->

```mermaid
---
config:
  theme: base
  themeCSS: ".x{}"
  themeVariables:
    fontFamily: "Noto Sans JP, sans-serif"
    actorBkg: "#14304d"
    actorBorder: "#14304d"
    actorTextColor: "#ffffff"
    signalColor: "#37474f"
    signalTextColor: "#263238"
    noteBkgColor: "#fff8e1"
    noteBorderColor: "#f9a825"
    activationBkgColor: "#b3d4f5"
    activationBorderColor: "#14304d"
---
sequenceDiagram
    autonumber
    box rgb(232, 240, 250) ソフトウェア
        participant App as アプリ
        participant Drv as UART ドライバ
    end
    box rgb(255, 244, 229) ハードウェア
        participant HW as UART
    end
    App->>+Drv: 送信要求
    Drv->>HW: 送信データを書き込む
    Note right of HW: 送信中
    HW-->>Drv: 送信完了割り込み
    Drv-->>-App: 送信完了を通知
    rect rgb(253, 236, 234)
        Note over Drv,HW: 異常時
        HW-->>Drv: エラー割り込み
        Drv-->>App: エラーを通知
    end
```

</div>

[^1]: [About Mermaid（Mermaid）](https://mermaid.js.org/intro/)
[^2]: [State diagrams（Mermaid）](https://mermaid.js.org/syntax/stateDiagram.html)
[^3]: [Theme Configuration（Mermaid）](https://mermaid.js.org/config/theming.html)
[^4]: [Sequence diagrams（Mermaid）](https://mermaid.js.org/syntax/sequenceDiagram.html)
