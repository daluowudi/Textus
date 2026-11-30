# 问题跟踪器：本地 Markdown

本仓库的问题和规格说明以 Markdown 文件形式保存在 `.scratch/` 中。

## 约定

- 每个功能使用一个目录：`.scratch/<feature-slug>/`
- 规格说明位于 `.scratch/<feature-slug>/spec.md`
- 每个实现问题单独使用一张工单：`.scratch/<feature-slug>/issues/<NN>-<slug>.md`，从 `01` 开始编号，不得将所有工单合并到一个文件中
- 分类状态记录在每张问题文件顶部附近的 `Status:` 行中
- 评论和对话记录追加到文件底部的 `## Comments` 标题下

## 当技能要求“发布到问题跟踪器”时

在 `.scratch/<feature-slug>/` 下新建文件，必要时先创建目录。

## 当技能要求“获取相关工单”时

读取所引用路径对应的文件。用户通常会直接提供路径或问题编号。

## Wayfinding 操作

这些约定供 `/wayfinder` 使用。**地图**是一个文件，每张工单对应一个**子文件**。

- **地图**：`.scratch/<effort>/map.md`，正文包含 Notes / Decisions-so-far / Fog。
- **子工单**：`.scratch/<effort>/issues/NN-<slug>.md`，从 `01` 开始编号，正文包含问题。`Type:` 行记录工单类型（`research`/`prototype`/`grilling`/`task`）；`Status:` 行记录 `claimed`/`resolved`。
- **阻塞**：在文件顶部附近使用 `Blocked by: NN, NN` 行。所列文件全部变为 `resolved` 后，工单即解除阻塞。
- **待处理边界**：扫描 `.scratch/<effort>/issues/` 中开放、未阻塞且未被认领的文件，优先选择编号最小者。
- **认领**：开始任何工作之前，先将状态设为 `Status: claimed` 并保存。
- **解决**：在 `## Answer` 标题下追加答案，将状态设为 `Status: resolved`，然后向 `map.md` 的 Decisions-so-far 追加上下文指针（摘要和链接）。
