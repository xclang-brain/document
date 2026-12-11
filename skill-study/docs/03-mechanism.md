# 3. 仕組み

Copilot は、スキルを3段階で読み込み、作業に必要な分だけをコンテキストに入れる[^1]。

| 段階 | 読み込むもの | 読み込むとき | 量の目安[^2] | `code-review` の例 |
| --- | --- | --- | --- | --- |
| 1. 発見 | name と description | 起動時 | 約100トークン | `code-review` と、その説明 |
| 2. 手順 | SKILL.md の本文 | 依頼が description に合ったとき、または `/code-review` で呼んだとき | 5,000トークン未満を推奨 | レビューの手順 |
| 3. ファイル | 付属のファイル | 手順の中でファイルを参照したとき | 必要な分 | `checklist.md`、`run-cppcheck.sh` |

使わないスキルは、name と description の分しかコンテキストを使わない。そのため、スキルを多く置ける[^1]。

一方で、依頼が description に合わないと、スキルは選ばれない[^1]。

[^1]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)。量は、スキルを書くときの目安として仕様が示す値
