# 7. 応用編

パケット解析のようにツールや資料を使う作業では、ツールを実行するスクリプト、判断の基準になる資料、出力のひな形を SKILL.md から分け、役割ごとのフォルダに置く[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/packet-flow-narrow.png 2x">
  <img src="img/packet-flow.png" alt="packet-analysis スキルのファイルと作業の流れ。1. scripts/ の summarize.sh が、tshark でコマンドと応答を抽出する。2. references/ の protocol.md の通信仕様と照合する。3. 照合の結果を、assets/ の report-template.md のひな形で報告する">
</picture>

## 7.1 SKILL.md

SKILL.md の手順では、各ファイルをスキルのフォルダからの相対パスで参照する[^1]。

```markdown title=".github/skills/packet-analysis/SKILL.md"
---
name: packet-analysis
description: キャプチャファイル（.pcap、.pcapng）に記録された制御装置との通信を、通信仕様に照らして解析する。パケットの解析や、制御装置との通信不具合の調査を依頼されたときに使う。
---

# パケット解析

1. `scripts/summarize.sh <キャプチャファイル>` を実行し、コマンドと応答の組と、応答時間を取得する
2. 各組を[通信仕様](references/protocol.md)に照らし、応答の内容と応答時間を確認する
3. 結果を、[報告のひな形](assets/report-template.md)の形式で出力する
```

## 7.2 scripts/

tshark[^4] でコマンドと応答の組を取り出すには、フィルタと項目の指定に加え、出力の加工が必要になる。これを動作確認済みのスクリプトにしておくと、Copilot は毎回同じ方法で取り出せる[^3]。

```sh title=".github/skills/packet-analysis/scripts/summarize.sh"
#!/bin/sh
# 使い方: scripts/summarize.sh <キャプチャファイル>
# コマンドと応答の組と、応答時間を出力する
set -eu

tshark -r "$1" -o data.show_as_text:TRUE \
  -Y "tcp.port == 5000 && tcp.len > 0" \
  -T fields -e frame.number -e frame.time_relative -e tcp.dstport -e data.text |
awk -F '\t' '
  BEGIN { printf "%-6s %-11s %-13s %s\n", "FRAME", "COMMAND", "RESPONSE", "TIME_MS" }
  { sub(/\\n$/, "", $4) }
  $3 == 5000 { frame = $1; command = $4; sent = $2; next }
  { printf "%-6s %-11s %-13s %.0f\n", frame, command, $4, ($2 - sent) * 1000 }
'
```

出力は、判断に必要な項目だけに絞る。tshark の出力は長く、そのまま渡すと途中で切り捨てられることがある[^2]。

```text title="summarize.sh の出力" hl_lines="3"
FRAME  COMMAND     RESPONSE      TIME_MS
4      GET_STATUS  STATUS READY  20
8      GET_TEMP    TEMP 42       250
12     RESET       OK            100
16     GET_STATUS  STATUS READY  20
```

## 7.3 references/

通信仕様のように、判断の基準になる資料は references/ に置く。references/ の資料は、SKILL.md の手順で参照されたときだけ読み込まれる[^5]。

```markdown title=".github/skills/packet-analysis/references/protocol.md"
# 制御装置の通信仕様

制御装置は、TCP のポート 5000 でコマンドを受け付け、1行の文字列で応答する。

| コマンド | 応答 | 応答時間の上限 |
| --- | --- | --- |
| GET_STATUS | STATUS <状態> | 100 ms |
| GET_TEMP | TEMP <温度> | 100 ms |
| RESET | OK | 500 ms |
```

7.2 の出力では、GET_TEMP の応答時間が 250 ms で、この仕様の上限 100 ms を超えている。

## 7.4 assets/

報告のひな形のように、出力に使うファイルは assets/ に置く[^1]。ひな形を SKILL.md から分けると、報告を作成するときだけ読み込まれる[^3]。

```markdown title=".github/skills/packet-analysis/assets/report-template.md"
# パケット解析の結果

- 対象：<キャプチャファイル名>
- 結果：異常あり／異常なし

## 異常

| フレーム | コマンド | 内容 | 通信仕様 |
| --- | --- | --- | --- |
| <フレーム番号> | <コマンド> | <仕様と違う点> | <仕様の該当箇所> |
```

<div class="key-message" markdown>

ツールの実行はスクリプトに、判断の基準は資料に、出力の形式はひな形に分けると、**SKILL.md には手順だけが残る。**

</div>

[^1]: [Specification（Agent Skills）](https://agentskills.io/specification)
[^2]: [Using scripts in skills（Agent Skills）](https://agentskills.io/skill-creation/using-scripts)
[^3]: [Best practices for skill creators（Agent Skills）](https://agentskills.io/skill-creation/best-practices)
[^4]: [tshark(1)（Wireshark）](https://www.wireshark.org/docs/man-pages/tshark.html)
[^5]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
