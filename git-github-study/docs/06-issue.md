# 6. Issue

作業を Issue から始めると、Issue、ブランチ、プルリクエストがひも付き、変更の経緯をたどれる[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/issue-link-narrow.png 2x">
  <img src="img/issue-link.png" alt="Issue #10「受信がタイムアウトしない」から、ブランチ feature/uart-rx-timeout を作成し、プルリクエスト #12「受信タイムアウトを追加」を作成する。プルリクエストをマージすると、Issue が自動で閉じる">
</picture>

## 6.1 作成

Issue は、機能の追加や不具合の修正などの作業を1件ずつ記録し、議論と進み具合を追う機能である[^2]。リポジトリの「Issues」タブで「New issue」を押し、タイトルと説明を入力して作成する[^3][^4]。

![GitHub の Issue の作成画面。タイトルと説明の入力欄があり、担当者（Assignee）やラベル（Labels）を設定できる](img/gh-issue-create.png){ width="520" }

作成した Issue には、`#10` のような番号が付く。

## 6.2 ブランチとプルリクエストのひも付け

Issue の「Development」にある「Create a branch」を押すと、Issue にひも付いたブランチが作成される。このブランチから作成したプルリクエストは、自動で Issue にひも付く[^5]。

![GitHub の Issue の画面の右側。「Development」の欄に「Create a branch」のリンクがある](img/gh-issue-branch.png){ width="300" }

ほかのブランチから作成したプルリクエストは、説明に `Closes #10` のように、キーワードと Issue の番号を書いてひも付ける[^1]。Issue の「Development」には、ひも付いたプルリクエストが表示される[^5]。

[^1]: [プルリクエストを課題にリンクする（GitHub Docs）](https://docs.github.com/ja/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
[^2]: [問題について（GitHub Docs）](https://docs.github.com/ja/issues/tracking-your-work-with-issues/learning-about-issues/about-issues)
[^3]: [課題の作成（GitHub Docs）](https://docs.github.com/ja/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)
[^4]: この章の GitHub の画面の画像は、[GitHub Docs](https://github.com/github/docs) のもの（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)）
[^5]: [Issueの作業のためのブランチの作成（GitHub Docs）](https://docs.github.com/ja/issues/tracking-your-work-with-issues/using-issues/creating-a-branch-for-an-issue)
