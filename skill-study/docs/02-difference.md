# 2. カスタム指示、プロンプトとの違い

カスタム指示は作業の種類に関係なく読み込まれ、スキルは特定の作業を依頼したときだけ読み込まれる[^1]。

<div class="rows-focus" markdown>

| | 読み込まれるとき | 書く内容 | レビューでの例 |
| --- | --- | --- | --- |
| カスタム指示 | 常に、または指定したファイルを扱うとき[^2] | どの作業にも当てはまる決まり[^1] | コーディング規約 |
| プロンプト | 人が入力したとき | その場の依頼 | 「uart.c の変更をレビューして」 |
| **スキル** | **スキルに合う作業を依頼したとき**[^2] | **特定の作業の手順と、作業に使うファイル**[^1] | **レビューの手順と観点** |

</div>

レビューの手順をカスタム指示に書くと、レビュー以外の作業でも読み込まれ、関係のない指示がコンテキストを消費する[^1]。プロンプトに書くと、レビューのたびに人が手順を入力することになる[^2]。

<div class="key-message" markdown>

コーディング規約はカスタム指示に、**レビューの手順はスキルに**書く。

</div>

[^1]: [Copilotカスタマイズ機能の比較（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/comparing-customizations)
[^2]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
