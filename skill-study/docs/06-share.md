# 6. 共有

リポジトリに置いたスキルを push すると、そのリポジトリを使う全員の Copilot が、同じ手順で作業する[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/share-narrow.png 2x">
  <img src="img/share.png" alt="自分の PC の .github/skills/ にある code-review スキルを push すると、GitHub のリポジトリに入り、Copilot cloud agent と Copilot code review が使う。ほかの人の PC には pull で入り、VS Code と Copilot CLI が使う">
</picture>

| 置き場所 | 使える範囲 |
| --- | --- |
| リポジトリの `.github/skills/` | そのリポジトリで作業する全員 |
| ホームディレクトリの `~/.copilot/skills/` | 自分だけ。すべてのリポジトリで使える |

<div class="key-message" markdown>

課の手順をスキルにしてリポジトリで共有すると、**誰が依頼しても、Copilot は課の手順で作業する。**

</div>

[^1]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/agent-skills)
