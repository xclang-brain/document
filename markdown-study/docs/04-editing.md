# 4. 編集方法

Markdown はテキストファイルなので、どのエディターでも編集できる。SharePoint や OneDrive に置いたファイルは、ブラウザ上の閲覧画面（5.4）でそのまま編集もできる[^1]。

## 4.1 VS Code での編集

VS Code には、Markdown のプレビュー機能が標準で付いている[^2]。拡張機能は不要である。

++ctrl+k++ を押してから ++v++ で、プレビューを横に並べて開く。左で編集し、右のプレビューで表示を確認する。プレビューは入力に合わせて更新される。

![VS Code の画面。左に Markdown のテキスト、右にレンダリングしたプレビューが並んでいる](img/vscode-preview.png)

- プレビューをダブルクリックすると、編集画面の該当箇所に移動する[^2]
- 試験的な機能として、レンダリングした表示のまま編集できる「Markdown Editor」もある。エディター右上の「…」から「Reopen Editor With」→「Markdown Editor」を選ぶ[^2]

## 4.2 Obsidian での編集

Obsidian は、Markdown のファイルを編集・閲覧するためのアプリである。業務でも無料で使える[^3]。

使い始めるときは、起動画面の「保管庫としてフォルダを開く」で、Markdown のファイルを置いたフォルダを選ぶ[^4]。標準の編集画面では、レンダリングした表示のまま編集できる。カーソルを置いた箇所では、Markdown の記号が表示される[^5]。

- ファイルは、手元の PC にテキストのまま保存される[^6]
- 保管庫の外にある Markdown のファイルも、1つずつ開いて編集できる。ファイルを右クリックし、「プログラムから開く」で Obsidian を選ぶ[^7]

## 4.3 AI への依頼

AI に言葉で指示して、Markdown の文書を作成・編集する。

![VS Code の画面。左に Markdown の仕様書、右の GitHub Copilot のチャットに「通信条件の表に、ストップビット（1 bit）の行を追加して」と入力している](img/vscode-copilot-chat.png)

| 用途 | 依頼の例 |
| --- | --- |
| 下書きの作成 | 「この関数の処理を、Markdown の仕様書にまとめて」 |
| 図の作成 | 「この状態遷移を、Mermaid の状態遷移図にして」 |
| 校正 | 「この文書の表記ゆれを直して」 |

[^1]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
[^2]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^3]: [License overview（Obsidian）](https://obsidian.md/license)
[^4]: [Create a vault（Obsidian Help）](https://obsidian.md/help/vault)
[^5]: [Views and editing mode（Obsidian Help）](https://obsidian.md/help/edit-and-read)
[^6]: [How Obsidian stores data（Obsidian Help）](https://obsidian.md/help/data-storage)
[^7]: [Obsidian 1.14 Desktop（Obsidian Changelog、2026年10月5日）](https://obsidian.md/changelog/2026-10-05-desktop-v1.14.4/) ／ [Manage notes（Obsidian Help）](https://obsidian.md/help/manage-notes)
