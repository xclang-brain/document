# 3. 仕組み

Copilot は、スキルを3段階で読み込み、作業に必要な分だけをコンテキストに入れる[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/skill-loading-narrow.png 2x">
  <img src="img/skill-loading.png" alt="依頼「capture.pcapng の通信を調べて」を受けたときのコンテキストウィンドウ。1. 発見では、起動時に、code-review と packet-analysis の name と description が入る。2. 手順では、依頼に合った packet-analysis の SKILL.md の本文が入る。3. ファイルでは、手順が参照した protocol.md と report-template.md が入る。code-review の SKILL.md の本文は読み込まれない">
</picture>

使わないスキルは、name と description の約100トークンしかコンテキストを使わない[^2]。そのため、スキルを多く置ける[^1]。

一方で、依頼が description に合わないと、スキルは選ばれない[^1]。

[^1]: [Use Agent Skills in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agent-customization/agent-skills)
[^2]: [Specification（Agent Skills）](https://agentskills.io/specification)
