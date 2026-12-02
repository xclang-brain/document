# 5. 閲覧方法

- Markdown はテキストのままでも読めるが、整形して表示すると読みやすくなる
- 閲覧に使うツールは、ファイルの置き場所によって変わる

| ファイルの置き場所 | 閲覧方法 |
| --- | --- |
| 手元の PC | VS Code のプレビュー（5.1） |
| GitHub | GitHub の画面（5.2） |
| SharePoint、OneDrive | SharePoint、OneDrive の画面（5.3） |

Markdown を HTML に変換して Web サーバーに置けば、ブラウザだけで閲覧できます（8章）。

## 5.1 VS Code

- ファイルを開き、++ctrl+shift+v++ でプレビューに切り替える（4.1）。SVN の作業コピーにあるファイルも同じ方法で読める
- プレビューをダブルクリックすると、編集画面の該当箇所に移動する[^1]
- 閲覧が中心なら、Markdown のファイルを最初からプレビューで開くように設定できる[^1]

設定するには、コマンドパレット（++ctrl+shift+p++）で「Preferences: Open User Settings (JSON)」を選び、開いた設定ファイルの `{ }` の中に次の設定を追加します。

```json
"workbench.editorAssociations": {
  "*.md": "vscode.markdown.preview.editor"
}
```

## 5.2 GitHub

- GitHub 上で Markdown のファイルを開くと、整形された状態で表示される。元のテキスト表示にも切り替えられる[^2]
- 見出しから目次が自動生成される[^3]
- 変更内容も、整形された表示のまま変更前後を比較できる[^2]

## 5.3 SharePoint、OneDrive

- Microsoft 365 の SharePoint や OneDrive でも、Markdown のファイルをブラウザ上で整形表示できる（2026年4月から順次提供されている機能）[^4]
- 表、リンク、コードブロックにも対応している[^4]
- 同じ画面でそのまま編集もできる[^4]

## 5.4 表示の違い

同じファイルでも、閲覧に使うツールによって表示が異なる場合があります。

- 基本の記法（2.1）で書いた部分は、どのツールでもほぼ同じように表示される
- Mermaid の図（テキストで書く図。6章）は、表示できるツールが限られる。対応していないツールでは、図ではなく元のテキストがそのまま表示される
- 図を入れた文書は、読み手が使うツールで正しく表示されるかを確認しておく。対応しているツールは6章の表を参照

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^2]: [非コード ファイルの操作（GitHub Docs）](https://docs.github.com/ja/repositories/working-with-files/using-files/working-with-non-code-files)
[^3]: [リポジトリの README ファイルについて（GitHub Docs）](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
[^4]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
