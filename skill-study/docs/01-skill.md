# 1. スキルとは

スキルは、特定の作業の手順と、その作業に使うファイルをまとめたフォルダである[^1]。

GitHub Copilot は、依頼された作業にスキルが合うと判断すると、スキルを読み込み、書かれた手順で作業する[^1]。スキルに必須のファイルは、手順を書く SKILL.md だけである。ツールや資料を使う作業では、スクリプトや資料などの付属ファイルを、同じフォルダに加える[^2]。

```text title="code-review：課の手順でのコードレビュー"
code-review/
└── SKILL.md
```

```text title="packet-analysis：tshark でのパケット解析"
packet-analysis/
├── SKILL.md
├── scripts/
│   └── summarize.sh
├── references/
│   └── protocol.md
└── assets/
    └── report-template.md
```

スキルの形式は、Agent Skills というオープンな仕様で決まっている[^2]。VS Code と Copilot CLI は、同じスキルを読み込む[^1]。

[^1]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)
