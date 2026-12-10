# 3. 開発の流れ

作業は、ブランチ作成、commit、push、プルリクエスト、マージの順に進める[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/flow-narrow.png 2x">
  <img src="img/flow.png" alt="main からブランチを作成し、ブランチに commit する。push してプルリクエストを作成し、マージすると、ブランチの変更が main に入る。ブランチ作成、commit、push は手元の PC で、プルリクエストとマージは GitHub で行う">
</picture>

| 手順 | 内容 |
| --- | --- |
| 1. ブランチ作成 | `main` から、作業用のブランチを作成する |
| 2. commit | 変更をブランチに記録する |
| 3. push | ブランチを GitHub に送る |
| 4. プルリクエスト | ブランチの変更を `main` に取り込むよう依頼し、レビューを受ける |
| 5. マージ | ブランチの変更を `main` に取り込む |

`main` は、SVN の trunk にあたるブランチである。直接は変更せず、レビューを受けた変更をマージする。

[^1]: [GitHub フロー（GitHub Docs）](https://docs.github.com/ja/get-started/using-github/github-flow)
