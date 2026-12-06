# 4. 編集・閲覧方法

編集には、人が直接編集する方法と、AI に指示して編集させる方法がある。閲覧は、プレビューで読む。

| 目的 | 方法 |
| --- | --- |
| 編集：人が直接 | テキストとプレビューを並べて編集する<br>プレビューの表示のまま編集する |
| 編集：AI に指示 | 言葉で指示し、AI が Markdown を書き換える |
| 閲覧 | プレビューで読む |

使うツールは、ファイルの置き場所によって変わる。

| ファイルの置き場所 | ツール |
| --- | --- |
| 手元の PC | VS Code（4.1）、Obsidian（4.2） |
| GitHub | GitHub の画面（4.3） |
| SharePoint、OneDrive | SharePoint、OneDrive の画面（4.4） |

## 4.1 VS Code

VS Code には、Markdown のプレビュー機能が標準で付いている[^1]。拡張機能は不要である。

### テキストとプレビューを並べて編集

++ctrl+k++ を押してから ++v++ で、プレビューを横に並べて開く。左で編集し、右のプレビューで表示を確認する。プレビューは入力に合わせて更新される。

![VS Code の画面。左に Markdown のテキスト、右にレンダリングしたプレビューが並んでいる](img/vscode-preview.png)

- プレビューをダブルクリックすると、編集画面の該当箇所に移動する[^1]

### プレビューの表示のまま編集

試験的な機能として、レンダリングした表示のまま編集できる「Markdown Editor」がある。エディター右上の「…」から「Reopen Editor With」→「Markdown Editor」を選ぶ[^1]。

![VS Code の Markdown Editor の画面。見出しや表をレンダリングした表示のまま編集している。カーソルを置いた見出しには、Markdown の記号「#」が表示されている](img/vscode-markdown-editor.png)

### AI に指示して編集

GitHub Copilot のチャットに言葉で指示して、Markdown の文書を作成・編集する。

![VS Code の画面。左に Markdown の仕様書、右の GitHub Copilot のチャットに「通信条件の表に、ストップビット（1 bit）の行を追加して」と入力している](img/vscode-copilot-chat.png)

| 用途 | 依頼の例 |
| --- | --- |
| 下書きの作成 | 「この関数の処理を、Markdown の仕様書にまとめて」 |
| 図の作成 | 「この状態遷移を、Mermaid の状態遷移図にして」 |
| 校正 | 「この文書の表記ゆれを直して」 |

### 閲覧

ファイルを開き、++ctrl+shift+v++ でプレビューに切り替える[^1]。

![VS Code の画面。Markdown のファイルが、プレビューだけで表示されている](img/vscode-preview-only.png)

## 4.2 Obsidian

Obsidian は、Markdown のファイルを編集・閲覧するためのアプリである。業務でも無料で使える[^2]。インストーラーは、公式サイトの [Download](https://obsidian.md/download) のページから入手する。

使い始めるときは、起動画面の「保管庫としてフォルダを開く」で、Markdown のファイルを置いたフォルダを選ぶ[^3]。

- ファイルは、手元の PC にテキストのまま保存される[^4]
- 保管庫の外にある Markdown のファイルも、1つずつ開いて編集できる。ファイルを右クリックし、「プログラムから開く」で Obsidian を選ぶ[^5]

### プレビューの表示のまま編集

標準の編集画面では、レンダリングした表示のまま編集できる。カーソルを置いた箇所では、Markdown の記号が表示される[^6]。

### テキストとプレビューを並べて編集

++ctrl++ を押しながら右上の表示切り替えのアイコンをクリックすると、編集用の表示と閲覧用の表示を並べて開く[^6]。

### 閲覧

ファイルを開き、++ctrl+e++ で閲覧用の表示に切り替える[^6]。

## 4.3 GitHub

### 閲覧

- GitHub 上で Markdown のファイルを開くと、レンダリングして表示される。元のテキストの表示にも切り替えられる[^7]
- 見出しから目次が自動生成される[^8]

![GitHub の画面。Markdown のファイルが、見出しや表をレンダリングした状態で表示されている](img/github-rendered.png)

### プルリクエストでの差分の確認

プルリクエストでは、Markdown の差分もレンダリングした表示で確認できる[^7]。「Files changed」で、ファイルの右上にあるアイコンを押して切り替える。変更前は赤、変更後は緑の線で示される。

![GitHub のプルリクエストの画面。通信条件の表にストップビットの行を追加した差分が、レンダリングした表で表示されている。変更前の表に赤、変更後の表に緑の線が付いている](img/github-pr-rich-diff.png)

## 4.4 SharePoint、OneDrive

- Microsoft 365 の SharePoint や OneDrive でも、Markdown のファイルをブラウザ上でレンダリングして表示できる[^9]
- 表、リンク、コードブロックにも対応している[^9]
- 閲覧画面のまま、編集もできる[^9]

[^1]: [Markdown and Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
[^2]: [License overview（Obsidian）](https://obsidian.md/license)
[^3]: [Create a vault（Obsidian Help）](https://obsidian.md/help/vault)
[^4]: [How Obsidian stores data（Obsidian Help）](https://obsidian.md/help/data-storage)
[^5]: [Obsidian 1.14 Desktop（Obsidian Changelog、2026年10月5日）](https://obsidian.md/changelog/2026-10-05-desktop-v1.14.4/) ／ [Manage notes（Obsidian Help）](https://obsidian.md/help/manage-notes)
[^6]: [Views and editing mode（Obsidian Help）](https://obsidian.md/help/edit-and-read)
[^7]: [非コード ファイルの操作（GitHub Docs）](https://docs.github.com/ja/repositories/working-with-files/using-files/working-with-non-code-files)
[^8]: [リポジトリの README ファイルについて（GitHub Docs）](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
[^9]: [Introducing Markdown support in SharePoint and OneDrive（Microsoft Tech Community）](https://techcommunity.microsoft.com/blog/onedriveblog/introducing-markdown-support-in-sharepoint-and-onedrive/4512174)
