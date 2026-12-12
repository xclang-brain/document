# 3. 仕組み

Copilot は、すべてのスキルの name と description を先に読み込み、SKILL.md の本文は依頼に合うスキルのものだけを読み込む[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/skill-loading-narrow.png 2x">
  <img src="img/skill-loading.png" alt="依頼「uart.c の変更をレビューして」を受けたときのコンテキストウィンドウ。起動時に、すべてのスキル（code-review と packet-analysis）の name と description が入る。依頼時に、依頼に合った code-review の SKILL.md の本文が入る。packet-analysis の SKILL.md の本文は読み込まれない">
</picture>

選ばれないスキルが使うコンテキストは、name と description の約100トークンだけなので、多くのスキルを置ける[^2]。

<div class="key-message" markdown>

スキルが選ばれるかどうかは、**description で決まる。**

</div>

[^1]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)
