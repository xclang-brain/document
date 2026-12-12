# 2. カスタム指示、プロンプトとの違い

Copilot への指示を書く場所のうち、スキルは、依頼に合ったときだけ読み込まれる[^1]。

<div class="rows-focus" markdown>

| | 書く場所 | Copilot が読み込むとき | 書く内容の例 |
| --- | --- | --- | --- |
| プロンプト | チャットの入力欄 | 人が入力したとき | 「uart.c の変更をレビューして」 |
| カスタム指示 | `.github/copilot-instructions.md` | リポジトリでのすべての依頼[^2] | コーディング規約 |
| **スキル** | **`.github/skills/code-review/SKILL.md`** | **依頼がスキルに合ったとき** | **レビューの手順と観点** |

</div>

レビューの手順をプロンプトに書くと、レビューのたびに人が手順を入力することになる。カスタム指示に書くと、コードの作成などレビュー以外の依頼でも、Copilot が関係のない手順を読み込む[^1]。

<div class="key-message" markdown>

コーディング規約はカスタム指示に、**レビューの手順はスキルに**書く。

</div>

[^1]: [Copilotカスタマイズ機能の比較（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/comparing-customizations)
[^2]: [GitHub Copilotのカスタム手順（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/prompting-and-context/custom-instructions)
