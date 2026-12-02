# 5. 閲覧方法

- Markdown のファイルは、テキストのままでも読めるが、整形して表示するツールを使うと読みやすい
- どのツールで読むかは、ファイルの置き場所で決まる

| ファイルの置き場所 | 読む方法 |
| --- | --- |
| 手元の PC（SVN の作業コピーなど） | VS Code のプレビュー（5.1） |
| GitHub | GitHub の画面（5.2） |
| SharePoint、OneDrive | SharePoint、OneDrive の画面（5.3） |
| Web サーバー | ブラウザ。Markdown を HTML に変換して置く（8章） |

## 5.1 VS Code

- ファイルを開き、++ctrl+shift+v++ でプレビューに切り替える（4.1）
- プレビューをダブルクリックすると、その場所の編集画面に移る[^1]
- 読むことが多いなら、Markdown のファイルを最初からプレビューで開く設定にできる[^1]

設定するには、コマンドパレット（++ctrl+shift+p++）で「Preferences: Open User Settings (JSON)」を選び、開いた設定ファイルの `{ }` の中に、次を追加します。

```json
"workbench.editorAssociations": {
  "*.md": "vscode.markdown.preview.editor"
}
```

## 5.2 GitHub

- GitHub（1.2）に置いた Markdown のファイルを開くと、整形して表示される。元のテキストに切り替えることもできる[^2]
- 見出しから、目次が自動で作られる[^3]
- ファイルを変更したときは、変更の前と後を、整形した表示で見比べられる[^2]

## 5.3 SharePoint、OneDrive

- Microsoft 365 の SharePoint や OneDrive に置いた Markdown のファイルを開くと、ブラウザで整形して表示される。2026年4月に公開された機能[^4]
- 表、リンク、コードも整形して表示される[^4]
- 同じ画面で編集もできる[^4]

## 5.4 表示の違い

同じファイルでも、読む方法によって、表示が変わることがあります。

- 基本の記法（2.1）で書いた部分は、どの方法でも同じように表示される
- 図（6章で説明する Mermaid）は、VS Code と GitHub では図として表示される。SharePoint と OneDrive については、公開時の説明に、図の表示は書かれていない[^4]
- 図を表示できない方法で開くと、図にならず、図のもとになるテキストがそのまま表示される
- 図を入れた文書は、読む人が使う方法で、図が表示されるかを確かめる

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^2]: [非コード ファイルの操作（GitHub Docs）](https://docs.github.com/ja/repositories/working-with-files/using-files/working-with-non-code-files)
[^3]: [リポジトリの README ファイルについて（GitHub Docs）](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
[^4]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
