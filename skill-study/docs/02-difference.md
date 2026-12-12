# 2. カスタム指示、プロンプトとの違い

Copilot への指示のうち、スキルは、必要なときだけ読み込まれる[^1]。

<div class="rows-focus" markdown>

| | Copilot が読み込むとき | 書く内容 | 例 |
| --- | --- | --- | --- |
| プロンプト | 人が入力したとき | その場の依頼 | 「uart.c の変更をレビューして」 |
| カスタム指示 | 常に、または指定したファイルを扱うとき[^2] | 作業を問わず守る決まり[^1] | 回答の言語 |
| **スキル** | **依頼に合ったとき、<br>または `/スキル名` で指定したとき**[^3] | **特定の作業の手順**[^1] | **レビューの手順と観点** |

</div>

レビューの手順をプロンプトに書くと、レビューのたびに人が手順を入力することになる。カスタム指示に書くと、コードの作成などレビュー以外の依頼でも、Copilot が関係のない手順を読み込む[^1]。

<div class="key-message" markdown>

作業を問わず守る決まりはカスタム指示に、**特定の作業の手順はスキルに**書く。

</div>

[^1]: [Copilotカスタマイズ機能の比較（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/comparing-customizations)
[^2]: [GitHub Copilotのカスタム手順（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/prompting-and-context/custom-instructions)
[^3]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
