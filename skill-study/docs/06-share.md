# 6. 共有

プロジェクトのフォルダに置いたスキルは、そのプロジェクトでしか使えない。ほかのプロジェクトでも使うスキルは、プラグインにまとめ、マーケットプレースで配布する[^1]。

## 6.1 プラグイン

プラグインは、スキルなどのカスタマイズをまとめ、一緒にインストールできるようにしたものである。4章のスキルは、プラグインの skills/ の下に置く[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/plugin-tree-narrow.png 2x">
  <img src="img/plugin-tree.png" alt="embedded-tools プラグインのフォルダツリー。plugin.json はプラグインの情報。skills/ の code-review/ に、レビューの手順の SKILL.md がある">
</picture>

plugin.json に必須の項目は、プラグインの形式を示す $schema と、プラグインの名前の name だけである[^2]。

```json title="embedded-tools/plugin.json"
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "embedded-tools"
}
```

## 6.2 マーケットプレース

マーケットプレースは、プラグインの一覧を置いた Git のリポジトリである。6.1 のプラグインも、このリポジトリに置く[^3]。

<picture>
  <source media="(max-width: 600px)" srcset="img/marketplace-tree-narrow.png 2x">
  <img src="img/marketplace-tree.png" alt="dev-plugins リポジトリのフォルダツリー。.github/plugin/ の marketplace.json はプラグインの一覧。plugins/ の embedded-tools/ は 6.1 のプラグイン">
</picture>

marketplace.json に必須の項目は、マーケットプレースの名前の name、所有者の owner、プラグインの一覧の plugins である。plugins には、プラグインごとに名前と、リポジトリのルートからのパスを書く[^2]。

```json title="dev-plugins/.github/plugin/marketplace.json"
{
  "name": "dev-plugins",
  "owner": { "name": "your-org" },
  "plugins": [
    {
      "name": "embedded-tools",
      "source": "plugins/embedded-tools"
    }
  ]
}
```

組織の非公開のリポジトリも、マーケットプレースにできる。メンバーには、リポジトリの読み取り権限が要る[^3]。

## 6.3 インストールと更新

メンバーは、マーケットプレースを追加してから、プラグインをインストールする。

VS Code では、コマンドパレットの「Chat: Add Plugin Marketplace」で `your-org/dev-plugins` を入力し、マーケットプレースを追加する。次に、「Chat: Open Customizations」の「Browse」で、検索欄の右のメニューから dev-plugins を選ぶ。表示された embedded-tools の「Install」を押す[^4]。

![VS Code の Customizations の Browse。検索欄の右のメニューで dev-plugins を選ぶと、embedded-tools と「Install」が表示される](img/vscode-plugin-install.png){ width="878" }

Copilot CLI では、`copilot plugin marketplace add` でマーケットプレースを追加し、`copilot plugin install` でインストールする。インストールするプラグインは、「プラグインの名前@マーケットプレースの名前」で指定する[^5]。

![Copilot CLI で copilot plugin marketplace add your-org/dev-plugins と copilot plugin install embedded-tools@dev-plugins を実行し、マーケットプレースの追加とプラグインのインストールが成功した画面](img/cli-plugin-install.png){ width="537" }

スキルを修正したら、マーケットプレースのリポジトリに push する。メンバーは、VS Code では「Chat: Update Plugins」[^4]、Copilot CLI では `copilot plugin update embedded-tools`[^5] で、修正したスキルを受け取る。

<div class="key-message" markdown>

プラグインにして配布したスキルは、**どのプロジェクトでも使え、更新も受け取れる。**

</div>

[^1]: [GitHub Copilot 用のプラグイン（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/customizations/plugins)
[^2]: [GitHub Copilot CLI プラグイン リファレンス（GitHub Docs）](https://docs.github.com/ja/copilot/reference/copilot-cli-reference/cli-plugin-reference)
[^3]: [GitHubでのプラグイン マーケットプレースの作成と共有（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/copilot-on-github/customize-copilot/create-and-share-plugin-marketplaces)
[^4]: [Agent plugins in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-plugins)
[^5]: [GitHub Copilot CLI のプラグインの検索とインストール（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing)
