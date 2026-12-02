# 6. Markdown と Mermaid

- Mermaid は、テキストで書いた定義から図を生成するツール[^1]
- Markdown の中に ` ```mermaid ` で始まるコードブロックを置き、その中に図の定義を書く
- 図もテキストなので差分を確認でき、AI に書かせることも読ませることもできる

## 6.1 状態遷移図

遷移は `状態 --> 状態 : イベント` の形で、1行に1つずつ書く。`[*]` は開始点、`direction LR` は左から右へ並べる指定である。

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

メッセージは `送信元->>送信先: メッセージ` の形で、上から順に書く。`-->>` は破線の矢印で、応答を表すときに使う。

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

## 6.3 デザインの変更

6.1 と 6.2 の図は、標準の見た目である。Mermaid の記法では、配色やグループ分けも指定でき、図を読みやすくできる[^2]。6.2 のシーケンス図のデザインを変えた例を示す。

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

[^1]: [About Mermaid（Mermaid）](https://mermaid.js.org/intro/)
[^2]: [Theme Configuration](https://mermaid.js.org/config/theming.html) ／ [Sequence diagrams（Mermaid）](https://mermaid.js.org/syntax/sequenceDiagram.html)
