# 4. 基本操作

流れの前半は、VS Code の「Source Control」ビューで操作できる[^1]。UART ドライバに受信タイムアウトを追加する変更を例に、順に操作する。

## 4.1 clone

clone は、GitHub のリポジトリを、履歴ごと手元の PC に複製する操作である[^2]。「Clone Repository」を押し、リポジトリの URL を入力する。

![VS Code の Source Control ビュー。「Clone Repository」を押し、画面上部の入力欄にリポジトリの URL を入力している](img/vscode-clone.png)

## 4.2 ブランチ作成

ステータスバーのブランチ名を押し、「Create new branch...」を選んで、ブランチ名を入力する[^3]。今のブランチ（`main`）から新しいブランチが作成され、そのブランチに切り替わる。GitHub で作成したブランチは、fetch してから、同じ選択肢でリモートのブランチを選ぶと、手元に作成されて切り替わる[^2][^3]。

![VS Code の画面。ステータスバーのブランチ名「main」を押すと、画面上部に「Create new branch...」などの選択肢が表示される](img/vscode-branch.png)

## 4.3 commit

Git では、commit に含める変更を選んでから commit する。変更を選ぶ操作を「ステージ」と呼ぶ[^4]。変更したファイルの「+」を押してステージし、メッセージを入力して「Commit」を押す。

![VS Code の Source Control ビュー。「Staged Changes」に uart.c と uart.h があり、メッセージの欄に「受信タイムアウトを追加」と入力している。右側に、uart.c の変更前と変更後の差分が表示されている](img/vscode-commit.png)

## 4.4 push

push は、手元の commit を GitHub に送る操作である[^2]。作成したブランチを初めて送るときは、「Publish Branch」を押す。

![VS Code の Source Control ビュー。「Publish Branch」のボタンがある。下のグラフに、feature/uart-rx-timeout ブランチの commit「受信タイムアウトを追加」が表示されている](img/vscode-push.png){ width="340" }

## 4.5 pull

pull は、GitHub にあるほかの人の commit を、手元のブランチに取り込む操作である[^2]。「Sync Changes」を押すと、pull してから、手元の commit を push する。

![VS Code の Source Control ビュー。ボタンに「Sync Changes 2↓」と表示され、GitHub の main に、手元にない commit が2つあることを示している](img/vscode-pull.png){ width="340" }

## 4.6 コンフリクトの解消

pull やマージで、同じ箇所を別々に変更した commit を取り込むと、コンフリクトが起きる[^5]。VS Code は、コンフリクトした箇所に両方の変更を表示する。どちらを残すかを選んで解消する。

![VS Code の画面。feature/uart-rx-timeout ブランチに main を取り込み、uart.c の uart_receive 関数の宣言がコンフリクトしている。今のブランチの変更（Current Change）と、取り込む変更（Incoming Change）が並び、その上に「Accept Current Change」「Accept Incoming Change」「Accept Both Changes」の選択肢が表示されている](img/vscode-conflict.png)

| 選択肢 | 残る変更 |
| --- | --- |
| Accept Current Change | 今のブランチの変更 |
| Accept Incoming Change | 取り込むブランチの変更 |
| Accept Both Changes | 両方の変更 |

解消したファイルを「+」でステージし、「Continue」を押すと、取り込みが完了する。

## 4.7 コマンド

ここまでの操作は、ターミナルのコマンドでも行える[^6]。

| 操作 | コマンド |
| --- | --- |
| clone | `git clone <URL>` |
| ブランチ作成 | `git switch -c <ブランチ名>` |
| GitHub で作成したブランチへの切り替え | `git fetch`<br>`git switch <ブランチ名>` |
| commit | `git add <ファイル名>`<br>`git commit -m "<メッセージ>"` |
| push | `git push -u origin <ブランチ名>` |
| pull | `git pull` |

[^1]: [Source control in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/sourcecontrol/overview)
[^2]: [Working with repositories and remotes（Visual Studio Code Docs）](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes)
[^3]: [Git branches and worktrees in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/sourcecontrol/branches-worktrees)
[^4]: [Staging and committing changes（Visual Studio Code Docs）](https://code.visualstudio.com/docs/sourcecontrol/staging-commits)
[^5]: [Resolve merge conflicts in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/sourcecontrol/merge-conflicts)
[^6]: [Reference（Git）](https://git-scm.com/docs)
