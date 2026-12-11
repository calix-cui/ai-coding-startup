# 仓库维护约定

## 文档写作

文档按清晰的逻辑组织，只保留理解结论、依据和行动所需的信息。删去重复和铺垫，补充细节在用户追问时展开。

## 内容维护

- 先找同主题的现有内容，优先原位修订。跨场景约束归入 Rules，专项任务的输入、动作和交付物归入 Prompts。
- 权威资料和取舍依据归入 Principles。区分短引原文、中文释义、综合判断与自主新增，注明出处、版本或查阅日期，按原始资料的引用条件使用。
- 用真实任务检查修改是否解决原问题，核对相邻阶段能否接续。记录实际观察和未验证项。用户只要求讨论时，交付方案并停在该阶段。

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->
