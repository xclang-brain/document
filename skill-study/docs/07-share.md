# 7. 共有

リポジトリに置いたスキルを push すると、そのリポジトリを使う全員の Copilot が、同じ手順で作業する[^1]。

| 置き場所 | 使える範囲 |
| --- | --- |
| リポジトリの `.github/skills/` | そのリポジトリで作業する全員 |
| ホームディレクトリの `~/.copilot/skills/` | 自分だけ。すべてのリポジトリで使える |

リポジトリのスキルは、VS Code と Copilot CLI のほか、GitHub 上の Copilot cloud agent と Copilot code review も使う[^1]。

<div class="key-message" markdown>

課の手順をスキルにしてリポジトリで共有すると、**誰が依頼しても、Copilot は課の手順で作業する**。

</div>

[^1]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/agent-skills)
