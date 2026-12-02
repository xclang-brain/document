# 5. 閲覧方法

- Markdown のファイルは、記号の入ったテキスト。読むときは、整形して表示するツールを使う
- どのツールで読むかは、ファイルの置き場所で決まる

| ファイルの置き場所 | 読む方法 |
| --- | --- |
| 手元の PC | VS Code のプレビュー（5.1） |
| GitHub のリポジトリ | GitHub の画面（5.2） |
| SharePoint、OneDrive | SharePoint、OneDrive の画面（5.3） |
| Web サーバー | HTML に変換したサイト（8章） |

## 5.1 VS Code

- ファイルを開き、++ctrl+shift+v++ でプレビューに切り替える（4.1）
- プレビューをダブルクリックすると、その場所の編集画面に移る[^1]
- 読むことが多いなら、Markdown のファイルを最初からプレビューで開く設定にできる[^1]

```json title="settings.json"
"workbench.editorAssociations": {
  "*.md": "vscode.markdown.preview.editor"
}
```

## 5.2 GitHub

- リポジトリの中の Markdown のファイルを開くと、整形して表示される。元のテキストに切り替えることもできる[^2]
- `README.md` は、リポジトリを開いたときに表示される[^3]
- 見出しから、目次が自動で作られる[^3]
- 変更の内容も、整形した表示で確認できる[^2]

## 5.3 SharePoint、OneDrive

- SharePoint や OneDrive に置いた Markdown のファイルを開くと、ブラウザで整形して表示される。2026年4月に公開された機能[^4]
- 表、チェックボックス、リンク、コードブロックが表示される[^4]
- 同じ画面で編集もできる[^4]

## 5.4 表示の違い

同じファイルでも、読む方法によって、表示が変わることがあります。

- 基本の記法（2.1）は、どの方法でも同じように表示される
- Mermaid の図（6章）は、対応していない方法で開くと、図にならず、書いたコードがそのまま表示される
- 基本の記法以外を使うときは、読む人が使う方法で、表示を確かめる

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^2]: [非コード ファイルの操作（GitHub Docs）](https://docs.github.com/ja/repositories/working-with-files/using-files/working-with-non-code-files)
[^3]: [リポジトリの README ファイルについて（GitHub Docs）](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
[^4]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
