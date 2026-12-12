# 1. スキルとは

スキルは、特定の作業の手順と、その作業に使うファイルをまとめたフォルダである[^1]。

課のレビューの観点や、指摘をまとめる形式は、Copilot が知らない情報である。これらをスキルに書いておくと、Copilot はレビューを依頼されたときにスキルを読み込み、課の手順でレビューする[^1]。

スキルに必須のファイルは、手順を書く SKILL.md だけである[^2]。リポジトリでは、`.github/skills/` に、スキルごとのフォルダを置く[^1]。

```text title="uart-driver リポジトリ"
uart-driver/
├── .github/
│   └── skills/
│       └── code-review/
│           └── SKILL.md
├── uart.c
└── uart.h
```

ツールや資料を使う作業では、スクリプトや資料などのファイルを、同じフォルダに加える[^2]。

同じスキルを、VS Code と Copilot CLI の両方で使える[^1]。

[^1]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)
