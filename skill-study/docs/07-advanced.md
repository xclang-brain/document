# 7. 応用編

ツールの実行、判断の基準、出力の形式は、SKILL.md とは別のファイルにし、役割ごとのフォルダに置く[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/packet-flow-narrow.png 2x">
  <img src="img/packet-flow.png" alt="packet-analysis スキルのファイルと作業の流れ。1. scripts/ の summarize.sh で、tshark によってコマンドと応答を抽出する。2. references/ の protocol.md の通信仕様と照合する。3. 照合の結果を、assets/ の report-template.md のひな形で報告する">
</picture>

## 7.1 SKILL.md

SKILL.md の手順から、各ファイルをスキルのフォルダからの相対パスで参照する[^1]。

```markdown title=".github/skills/packet-analysis/SKILL.md"
---
name: packet-analysis
description: キャプチャファイル（.pcap、.pcapng）の、制御装置との通信を解析し、通信仕様に合わない応答や TCP の異常を報告する。パケットの解析や、通信の不具合の調査を頼まれたときに使う。
---

# パケット解析

1. `scripts/summarize.sh <キャプチャファイル>` を実行し、TCP の警告と、コマンドと応答の一覧を取得する
2. コマンドと応答を、[通信仕様](references/protocol.md)と照らし、応答の内容と、コマンドから応答までの時間を確認する
3. 結果を、[報告のひな形](assets/report-template.md)の形式で出力する

TCP の警告は、すべて異常として報告する。
```

## 7.2 scripts/

tshark[^4] のコマンドはオプションが多く、一度で正しく書くのが難しい。動作を確認したスクリプトにすると、Copilot は毎回同じコマンドで解析できる[^2]。

```sh title=".github/skills/packet-analysis/scripts/summarize.sh"
#!/bin/sh
# 使い方: scripts/summarize.sh <キャプチャファイル>
set -eu
file="$1"

echo "## TCP の警告"
tshark -r "$file" -q -z expert,warn

echo "## コマンドと応答"
tshark -r "$file" -o data.show_as_text:TRUE \
  -Y "tcp.port == 5000 && tcp.len > 0" \
  -T fields -E header=y -e frame.number -e frame.time_relative -e tcp.srcport -e data.text
```

出力は、解析に必要な項目だけに絞る。tshark の出力をそのまま渡すと長くなり、途中で切り捨てられることがある[^2]。

```text title="summarize.sh の出力" hl_lines="6 7"
## TCP の警告
## コマンドと応答
frame.number	frame.time_relative	tcp.srcport	data.text
4	0.000075684	56760	GET_STATUS\n
6	0.020491701	5000	STATUS READY\n
8	0.320969000	56760	GET_TEMP\n
10	0.571443237	5000	TEMP 42\n
12	0.872184407	56760	SET_MODE 3\n
14	0.882683329	5000	ERR 01\n
16	1.182998329	56760	RESET\n
18	1.283386399	5000	OK\n
20	1.583879580	56760	GET_STATUS\n
22	1.604588448	5000	STATUS READY\n
```

## 7.3 references/

課の通信仕様のように、判断の基準になる資料は、references/ に置く。SKILL.md の手順には、その資料を読む場面を書く[^3]。

```markdown title=".github/skills/packet-analysis/references/protocol.md"
# 制御装置の通信仕様

制御装置は、TCP のポート 5000 でコマンドを受け付け、1行の文字列で応答する。

| コマンド | 応答 | 応答時間の上限 |
| --- | --- | --- |
| GET_STATUS | STATUS <状態> | 100 ms |
| GET_TEMP | TEMP <温度> | 100 ms |
| RESET | OK | 500 ms |

受け付けられないコマンドには、ERR <エラーコード> で応答する。
```

7.2 の出力では、GET_TEMP の応答までに 250 ms かかっており、この仕様の上限 100 ms を超えている。

## 7.4 assets/

報告の形式は、ひな形にして assets/ に置く。形式を文章で説明するより、ひな形を渡すほうが、決まった形式で出力される[^3]。

```markdown title=".github/skills/packet-analysis/assets/report-template.md"
# パケット解析の結果

- 対象：<キャプチャファイル名>
- 結果：異常あり／異常なし

## 異常

| フレーム番号 | 内容 | 仕様 |
| --- | --- | --- |
| <番号> | <何が起きたか> | <仕様の該当箇所> |
```

<div class="key-message" markdown>

ツールの実行はスクリプトに、判断の基準は資料に、出力の形式はひな形に分けると、**SKILL.md には手順だけが残る。**

</div>

[^1]: [Specification（Agent Skills）](https://agentskills.io/specification)
[^2]: [Using scripts in skills（Agent Skills）](https://agentskills.io/skill-creation/using-scripts)
[^3]: [Best practices for skill creators（Agent Skills）](https://agentskills.io/skill-creation/best-practices)
[^4]: [tshark(1)（Wireshark）](https://www.wireshark.org/docs/man-pages/tshark.html)
