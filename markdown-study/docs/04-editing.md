# 4. 編集方法

Markdown はテキストファイルなので、どのエディターでも編集できる。SharePoint や OneDrive に置いたファイルは、ブラウザ上の閲覧画面（5.4）でそのまま編集もできる[^1]。ここでは VS Code と Obsidian を使う方法を説明する。

## 4.1 VS Code での編集

VS Code には、Markdown のプレビュー機能が標準で付いている[^2]。拡張機能は不要である。

++ctrl+k++ を押してから ++v++ で、プレビューを横に並べて開く。左で編集し、右のプレビューで表示を確認する。プレビューは入力に合わせて更新される。

- プレビューをダブルクリックすると、編集画面の該当箇所に移動する[^2]
- 試験的な機能として、レンダリングした表示のまま編集できる「Markdown Editor」もある。エディター右上の「…」から「Reopen Editor With」→「Markdown Editor」を選ぶ[^2]

## 4.2 Obsidian での編集

Obsidian は、Markdown のファイルを編集・閲覧するためのアプリである。業務でも無料で使える[^3]。

標準の編集画面は「ライブプレビュー」である。レンダリングした表示のまま編集でき、カーソルを置いた箇所だけ Markdown の記号が表示される[^4]。

- ファイルは、手元の PC にテキストのまま保存される。同じファイルを VS Code でも編集できる[^5]
- フォルダを「保管庫」として開き、その中のファイルを編集する[^5]
- 2026年10月公開のバージョン 1.14 から、保管庫の外にある Markdown のファイルも、1つずつ開いて編集できる[^6]
- リンクは、標準では Obsidian 独自の形式 `[[ファイル名]]` で作成され、ほかのツールではリンクにならないことがある。設定の「ファイルとリンク」で「[[ウィキリンク]]を使用」をオフにすると、標準の Markdown の形式で作成される[^7]

## 4.3 AI への依頼

AI に言葉で指示して、Markdown の文書を作成・編集する。

| 用途 | 依頼の例 |
| --- | --- |
| 下書きの作成 | 「この関数の処理を、Markdown の仕様書にまとめて」 |
| 図の作成 | 「この状態遷移を、Mermaid の状態遷移図にして」 |
| 校正 | 「この文書の表記ゆれを直して」 |

[^1]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
[^2]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^3]: [License overview（Obsidian）](https://obsidian.md/license)
[^4]: [Views and editing mode（Obsidian Help）](https://help.obsidian.md/edit-and-read)
[^5]: [How Obsidian stores data（Obsidian Help）](https://help.obsidian.md/data-storage) ／ [Create a vault（Obsidian Help）](https://help.obsidian.md/vault)
[^6]: [Obsidian 1.14 Desktop（Obsidian Changelog、2026年10月5日）](https://obsidian.md/changelog/2026-10-05-desktop-v1.14.4/) ／ [Manage notes（Obsidian Help）](https://help.obsidian.md/manage-notes)
[^7]: [Internal links（Obsidian Help）](https://help.obsidian.md/links) ／ [Obsidian Flavored Markdown（Obsidian Help）](https://help.obsidian.md/obsidian-flavored-markdown)
