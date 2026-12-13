# 解决方案（Solution）

## 字段

**`name`** — 字符串，方案的唯一标识，必填。顶层方案用目录名，如 `devops-engineering`；子方案用 `{parent}-{child}`，如 `software-engineering-collect`。

**`parent`** — 字符串，可选。父方案的 `name`；顶层方案没有这个属性。

**`title`** — 字符串，方案标题，必填，对应正文一级标题。

**`description`** — 字符串，一句话摘要，必填，可以为空字符串。

**`content`** — 字符串，Markdown 正文，必填，按需求、意图、方案、验收四段组织；验收标准写在“验收”段的任务列表条目里，原文变化后旧判定不再计数。
