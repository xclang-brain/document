# 6. 作成と確認

スキルは、作成したら、VS Code と Copilot CLI で手順どおりに動くかを確認し、結果に応じて SKILL.md を直す。

## 6.1 作成

`.github/skills/code-review/` を作成し、4章の SKILL.md と5章の付属ファイルを置く[^1]。VS Code では、コマンドパレットの「Chat: Open Customizations」で「Skills」を開き、「Workspace」の「+」を押すと、フォルダと SKILL.md のひな形が作成される[^2]。

![VS Code の Customizations の画面。Skills を選ぶと、Workspace に code-review と、その SKILL.md のパスが表示され、右に新しいスキルを作成する「+」がある](img/vscode-skills.png){ width="878" }

## 6.2 VS Code での確認

新しいチャットの入力欄に `/` を入力すると、使えるスキルが表示される[^2]。

![VS Code のチャットの入力欄に「/code」と入力し、候補に /code-review と、その description が表示されている](img/vscode-slash.png){ width="461" }

`/code-review` を選んで小さな変更のレビューを依頼し、ツールの実行内容と結果から、手順どおりに `checklist.md` と `run-cppcheck.sh` を使ったかを確認する[^2]。自動で選ばれるかは、`/` を付けずに「uart.c の変更をレビューして」のような依頼を入力して、別に確認する[^2]。

## 6.3 Copilot CLI での確認

`copilot` で対話を始め、`/skills list` を入力すると、使えるスキルが表示される。対話の途中で追加したスキルは、`/skills reload` で読み込む[^1]。

![Copilot CLI の画面。/skills list の結果に、project として code-review と、その description が表示されている](img/cli-skills.png){ width="635" }

依頼に `/code-review` を含めると、スキルを指定して作業させられる[^1]。

![Copilot CLI の入力欄に「/code」と入力し、候補に /code-review と、その description が表示されている](img/cli-slash.png){ width="635" }

## 6.4 直し方

直すのは、SKILL.md の description と本文である。

| 確認の結果 | 直すこと |
| --- | --- |
| `/` を付けない依頼で、スキルが選ばれない | description に、依頼に出てくる語を入れる[^3] |
| 手順を飛ばす、出力の形式が違う | 本文の手順と出力の例を、具体的に書く[^3] |

[^1]: [GitHub Copilot CLI のスキルを追加する（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
[^2]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
[^3]: [Specification（Agent Skills）](https://agentskills.io/specification)
