# 5. プルリクエスト

プルリクエストは、ブランチの変更を `main` にマージする前に、GitHub 上でレビューを受ける機能である[^1]。

## 5.1 作成

ブランチを push すると、GitHub のリポジトリのページに「Compare & pull request」が表示される[^2]。これを押し、タイトルと説明を入力して作成する[^3]。説明には、変更の概要と、解決する問題を書く[^4]。

![GitHub のリポジトリのページ。push したブランチの名前と、「Compare & pull request」のボタンが表示されている](img/gh-pr-compare.png)

## 5.2 レビュー

レビュアーは、「Files changed」タブで差分を確認する。行の「+」を押すと、その行にコメントを書ける[^5]。

![GitHub のプルリクエストの「Files changed」タブ。差分の行の左に、コメントを書くための「+」のボタンが表示されている](img/gh-pr-comment.png){ width="490" }

確認が終わったら、「Review changes」を押して結果を選ぶ[^5][^6]。

![GitHub のプルリクエストの画面。「Conversation」「Commits」「Checks」「Files changed」のタブがあり、右に「Review changes」のボタンがある](img/gh-pr-review.png)

| 結果 | 意味 |
| --- | --- |
| Comment | 承認も修正の依頼もせずに、意見を伝える |
| Approve | 変更を承認する |
| Request changes | マージの前に、修正を依頼する |

## 5.3 指摘への対応

同じブランチで修正を commit し、push する。プルリクエストは自動で更新される[^4]。

<picture>
  <source media="(max-width: 600px)" srcset="img/pr-update-narrow.png 2x">
  <img src="img/pr-update.png" alt="ローカルリポジトリの feature/uart-rx-timeout ブランチに、commit「受信タイムアウトを追加」と、新しい commit「指摘を修正」がある。push すると、プルリクエスト #12 の Commits にも「指摘を修正」が追加される">
</picture>

## 5.4 マージ

承認されたら、「Merge pull request」を押して、ブランチの変更を `main` に取り込む[^7]。

![GitHub のプルリクエストの画面。「Merge pull request」のボタンのメニューに、「Create a merge commit」「Squash and merge」「Rebase and merge」の3つの方法が表示されている](img/gh-pr-merge.png){ width="467" }

| 方法 | `main` に入る commit[^8] |
| --- | --- |
| Create a merge commit | ブランチの commit すべてと、マージを表す commit |
| Squash and merge | ブランチの commit を1つにまとめた commit |
| Rebase and merge | ブランチの commit すべて。マージを表す commit は作成しない |

マージしたら、ブランチを削除する[^4]。手元の `main` には、pull でマージの結果を取り込む（4.5）。

[^1]: [Pull Request（GitHub Docs）](https://docs.github.com/ja/pull-requests/reference/pull-requests)
[^2]: [pull request の作成（GitHub Docs）](https://docs.github.com/ja/pull-requests/how-tos/create-pull-requests/creating-a-pull-request)
[^3]: この章の GitHub の画面の画像は、[GitHub Docs](https://github.com/github/docs) のもの（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)）
[^4]: [GitHub フロー（GitHub Docs）](https://docs.github.com/ja/get-started/using-github/github-flow)
[^5]: [プルリクエストで提案された変更をレビューする（GitHub Docs）](https://docs.github.com/ja/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
[^6]: [プルリクエストのレビュー（GitHub Docs）](https://docs.github.com/ja/pull-requests/reference/pull-request-reviews)
[^7]: [pull request のマージ（GitHub Docs）](https://docs.github.com/ja/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request)
[^8]: [プル要求のマージ（GitHub Docs）](https://docs.github.com/ja/pull-requests/reference/pull-request-merges)
