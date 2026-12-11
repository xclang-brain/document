# 2. SVN との違い

Git では、commit もブランチの作成も手元の PC で完結し、push して初めて共有される。

## 2.1 リポジトリ

SVN のリポジトリは、サーバーに1つだけある[^1]。Git は、リポジトリを履歴ごと手元の PC にも持つ[^2]。

<picture>
  <source media="(max-width: 600px)" srcset="img/svn-git-narrow.png 2x">
  <img src="img/svn-git.png" alt="SVN では、commit すると、手元の作業コピーの変更がサーバーのリポジトリに記録される。Git では、commit すると、変更は手元の PC にあるローカルリポジトリに記録される。push すると、GitHub のリモートリポジトリに送られる">
</picture>

## 2.2 操作

SVN の commit は、Git では commit と push の2つに分かれる[^3]。

<div class="rows-focus" markdown>

| 目的 | SVN | Git |
| --- | --- | --- |
| リポジトリの内容を手元に取得する | `svn checkout` | `git clone` |
| **変更を記録する** | `svn commit` | **`git commit`** |
| **変更を共有する** | `svn commit` | **`git push`** |
| ほかの人の変更を取り込む | `svn update` | `git pull` |

</div>

## 2.3 ブランチ

Git のブランチは、作成も破棄も手元で一瞬で終わる。そのため、作業ごとにブランチを作成する[^4]。

| | SVN | Git |
| --- | --- | --- |
| 実体 | リポジトリ内のディレクトリのコピー[^5] | コミットを指すポインタ[^4] |
| 作成する場所 | サーバー | 手元の PC、GitHub[^6] |

[^1]: [Version Control Basics（Version Control with Subversion）](https://svnbook.red-bean.com/en/1.7/svn.basic.version-control-basics.html)
[^2]: [Gitの基本（Pro Git）](https://git-scm.com/book/ja/v2/使い始める-Gitの基本)
[^3]: [Version Control the Subversion Way（Version Control with Subversion）](https://svnbook.red-bean.com/en/1.7/svn.basic.in-action.html) ／ [Working with repositories and remotes（Visual Studio Code Docs）](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes)
[^4]: [ブランチとは（Pro Git）](https://git-scm.com/book/ja/v2/Git-のブランチ機能-ブランチとは)
[^5]: [Using Branches（Version Control with Subversion）](https://svnbook.red-bean.com/en/1.7/svn.branchmerge.using.html)
[^6]: [リポジトリ内のブランチの管理（GitHub Docs）](https://docs.github.com/ja/pull-requests/how-tos/commit-changes/managing-branches-within-your-repository)
