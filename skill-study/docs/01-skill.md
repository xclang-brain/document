# 1. スキルとは

スキルは、特定の作業の手順と、その作業に使うファイルをまとめたフォルダである[^1]。

GitHub Copilot は、依頼された作業にスキルが合うと判断すると、スキルを読み込み、書かれた手順で作業する[^1]。手順は SKILL.md に書き、作業に使うスクリプトや資料は同じフォルダに置く[^2]。たとえば、課のレビュー手順をまとめた `code-review` スキルは、次のフォルダになる。

```text
code-review/
├── SKILL.md
├── scripts/
│   └── run-cppcheck.sh
├── references/
│   └── checklist.md
└── assets/
    └── report-template.md
```

スキルの形式は、Agent Skills というオープンな仕様で決まっている[^2]。VS Code と Copilot CLI は、同じスキルを読み込む[^1]。

[^1]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)
