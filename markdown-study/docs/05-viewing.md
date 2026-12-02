# 5. 閲覧方法

- Markdown はテキストのままでも読めるが、レンダリングする（書式を反映して表示する）と読みやすくなる
- 閲覧に使うツールは、ファイルの置き場所によって変わる

| ファイルの置き場所 | 閲覧方法 |
| --- | --- |
| 手元の PC | VS Code のプレビュー（5.1） |
| GitHub | GitHub の画面（5.2） |
| SharePoint、OneDrive | SharePoint、OneDrive の画面（5.3） |

## 5.1 VS Code

- ファイルを開き、++ctrl+shift+v++ でプレビューに切り替える（4.1）
- プレビューをダブルクリックすると、編集画面の該当箇所に移動する[^1]
- レンダリングした表示のまま編集できる「Markdown Editor」もある（試験的な機能）。エディター右上の「…」から「Reopen Editor With」→「Markdown Editor」を選ぶ[^1]

## 5.2 GitHub

- GitHub 上で Markdown のファイルを開くと、レンダリングして表示される。元のテキストの表示にも切り替えられる[^2]
- 見出しから目次が自動生成される[^3]
- 変更前後の比較も、レンダリングした表示のまま行える[^2]

## 5.3 SharePoint、OneDrive

- Microsoft 365 の SharePoint や OneDrive でも、Markdown のファイルをブラウザ上でレンダリングして表示できる（2026年4月から順次提供されている機能）[^4]
- 表、リンク、コードブロックにも対応している[^4]
- 同じ画面でそのまま編集もできる[^4]

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^2]: [非コード ファイルの操作（GitHub Docs）](https://docs.github.com/ja/repositories/working-with-files/using-files/working-with-non-code-files)
[^3]: [リポジトリの README ファイルについて（GitHub Docs）](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
[^4]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
