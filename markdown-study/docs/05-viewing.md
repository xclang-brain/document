# 5. 閲覧方法

- Markdown はテキストのままでも読めるが、レンダリングすると読みやすくなる
- 閲覧に使うツールは、ファイルの置き場所によって変わる

| ファイルの置き場所 | 閲覧方法 |
| --- | --- |
| 手元の PC | VS Code のプレビュー（5.1）、Obsidian（5.2） |
| GitHub | GitHub の画面（5.3） |
| SharePoint、OneDrive | SharePoint、OneDrive の画面（5.4） |

## 5.1 VS Code

編集せずに読むときは、ファイルを開き、++ctrl+shift+v++ でプレビューに切り替える[^1]。

![VS Code の画面。Markdown のファイルが、プレビューだけで表示されている](img/vscode-preview-only.png)

## 5.2 Obsidian

編集せずに読むときは、ファイルを開き、++ctrl+e++ で閲覧用の表示に切り替える[^2]。

## 5.3 GitHub

- GitHub 上で Markdown のファイルを開くと、レンダリングして表示される。元のテキストの表示にも切り替えられる[^3]
- 見出しから目次が自動生成される[^4]
- 変更前後の比較も、レンダリングした表示のまま行える[^3]

![GitHub の画面。Markdown のファイルが、見出しや表をレンダリングした状態で表示されている](img/github-rendered.png)

## 5.4 SharePoint、OneDrive

- Microsoft 365 の SharePoint や OneDrive でも、Markdown のファイルをブラウザ上でレンダリングして表示できる[^5]
- 表、リンク、コードブロックにも対応している[^5]

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^2]: [Views and editing mode（Obsidian Help）](https://obsidian.md/help/edit-and-read)
[^3]: [非コード ファイルの操作（GitHub Docs）](https://docs.github.com/ja/repositories/working-with-files/using-files/working-with-non-code-files)
[^4]: [リポジトリの README ファイルについて（GitHub Docs）](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
[^5]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
