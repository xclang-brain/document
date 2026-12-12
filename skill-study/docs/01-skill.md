# 1. スキルとは

スキルは、特定の作業の手順と、その作業に使うファイルをまとめたフォルダである[^1]。

プロジェクトで決めたレビュー観点や指摘のまとめ方を、Copilot は知らない。これらをスキルに書いておくと、Copilot はレビューを依頼されたときにスキルを読み込み、書かれた手順でレビューする[^1]。

スキルに必須のファイルは、手順を書く SKILL.md だけである。ツールや資料を使う作業では、スクリプトや資料のファイルもスキルのフォルダに置く[^2]。

スキルは、自分だけで使うことも、プロジェクトで共有することもできる[^1]。

| 置き場所 | 使える範囲 |
| --- | --- |
| ホームディレクトリの `~/.copilot/skills/` | 自分だけ。すべてのプロジェクトで使える |
| プロジェクトのフォルダの `.github/skills/` | そのプロジェクトで作業する全員 |

同じスキルを、VS Code と Copilot CLI の両方で使える[^1]。

[^1]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)
