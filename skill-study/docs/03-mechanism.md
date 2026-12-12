# 3. 仕組み

Copilot は、使うスキルだけ、SKILL.md の本文を読み込む[^1]。

## 3.1 読み込み

SKILL.md の先頭には、スキルの名前を表す name と、説明を表す description を書く。Copilot は、起動時にすべてのスキルの name と description を読み込み、依頼時に使うスキルの本文を読み込む[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/skill-loading-narrow.png 2x">
  <img src="img/skill-loading.png" alt="依頼「uart.c の変更をレビューして」を受けたときのコンテキストウィンドウ。起動時に、すべてのスキル（code-review と packet-analysis）の name と description が入る。依頼時に、使うスキルである code-review の SKILL.md の本文が入る。packet-analysis の SKILL.md の本文は読み込まれない">
</picture>

使わないスキルがコンテキストウィンドウに占めるのは、1つあたり約100トークンの name と description だけである。そのため、多くのスキルを置ける[^2]。

## 3.2 使うスキルの決め方

| 依頼の例 | 使うスキルの決め方 |
| --- | --- |
| 「uart.c の変更をレビューして」 | Copilot が、依頼の内容と description を照らし合わせて選ぶ[^1] |
| 「`/code-review` uart.c の変更をレビューして」 | 人が、name で指定する[^1] |

<div class="key-message" markdown>

使うスキルは、Copilot が **description** で選ぶか、人が **name** で指定する。

</div>

[^1]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)
