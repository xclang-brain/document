# 6. 共有

スキルはリポジトリのファイルなので、ソースコードと同じく push と pull で共有できる[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/share-narrow.png 2x">
  <img src="img/share.png" alt="自分の PC の .github/skills/ にある code-review スキルを push すると、GitHub のリポジトリに入り、Copilot cloud agent と Copilot code review が使う。ほかの人の PC には pull で入り、VS Code と Copilot CLI が使う">
</picture>

| 置き場所 | 使える範囲 |
| --- | --- |
| リポジトリの `.github/skills/` | そのリポジトリで作業する全員 |
| ホームディレクトリの `~/.copilot/skills/` | 自分だけ。すべてのリポジトリで使える |

<div class="key-message" markdown>

作業の手順をスキルにしてリポジトリで共有すると、**リポジトリを使う全員が、同じ手順で Copilot に作業を任せられる。**

</div>

[^1]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/agent-skills)
