# 3. 開発の流れ

作業は、ブランチ作成、commit、push、プルリクエスト、マージの順に進める[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/flow-narrow.png 2x">
  <img src="img/flow.png" alt="上にリモートリポジトリ（GitHub）、下にローカルリポジトリ（手元の PC）がある。1. ローカルリポジトリの main からブランチを作成し、2. commit する。3. push すると、リモートリポジトリにブランチができる。4. リモートリポジトリでプルリクエストを作成し、5. main にマージする">
</picture>

| 手順 | 内容 |
| --- | --- |
| 1. ブランチ作成 | `main` から、作業用のブランチを作成する |
| 2. commit | 変更をブランチに記録する |
| 3. push | ブランチを GitHub に送る |
| 4. プルリクエスト | ブランチの変更を `main` に取り込むよう依頼し、レビューを受ける |
| 5. マージ | ブランチの変更を `main` に取り込む |

`main` は、SVN の trunk にあたるブランチである。直接は変更せず、レビューを受けた変更をマージする。

ブランチは、GitHub でも作成できる[^2]。GitHub で作成したブランチは、fetch で手元に取得し、切り替えてから commit する[^3]。

<picture>
  <source media="(max-width: 600px)" srcset="img/flow-github-narrow.png 2x">
  <img src="img/flow-github.png" alt="1. リモートリポジトリ（GitHub）の main からブランチを作成する。fetch でローカルリポジトリ（手元の PC）に取得し、2. commit する。3. push すると、リモートリポジトリのブランチに commit が追加される。4. プルリクエストを作成し、5. main にマージする">
</picture>

[^1]: [GitHub フロー（GitHub Docs）](https://docs.github.com/ja/get-started/using-github/github-flow)
[^2]: [リポジトリ内のブランチの管理（GitHub Docs）](https://docs.github.com/ja/pull-requests/how-tos/commit-changes/managing-branches-within-your-repository)
[^3]: [リモートブランチ（Pro Git）](https://git-scm.com/book/ja/v2/Git-のブランチ機能-リモートブランチ)
