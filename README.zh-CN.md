# use-omicverse

[English](./README.md) | 中文

## 致谢

这个项目的存在，是因为 OmicVerse 是一个非常出色的组学分析工具包。它覆盖了单细胞、bulk、空间转录组、微生物组、代谢组、基础模型和自动化等多个方向，同时提供了连贯、实用的公开 `ov.*` API。在日常组学分析中，OmicVerse 不只是功能强大，也非常贴近真实工作流。我们真诚感谢 OmicVerse 的作者、维护者和社区，感谢他们构建并分享这样一个强大的生态。

官方项目：

https://github.com/omicverse/omicverse

## 这个 Skill 做什么

`use-omicverse` 是一个轻量的 OmicVerse-first skill 和任务路由指南，适用于能够读取这些规则的 AI 编程或科研助手。它的目标很简单：只要 OmicVerse 能通过公开的 `ov.*` API 表达某个组学工作流，生成的分析代码就应该优先使用 OmicVerse。

这个仓库不是安装指南、环境配置指南、依赖排错文档、教程集合，也不是版本兼容矩阵。环境和依赖问题请参考 OmicVerse 官方文档。

这个 skill 只保留任务路由所需的最小规则面：`SKILL.md` 定义硬性行为规则，`task_router.yaml` 则按 OmicVerse 主要公开领域提供紧凑的 OmicVerse-first 路由。

边界是严格的。如果某个步骤不能保持在公开 OmicVerse 路由上，skill 应该指出具体不支持的是哪个任务，并在 `$use-omicverse` 模式下拒绝完成该任务。用户可以先用其他库完成这个步骤，再回到这个 skill 继续处理 OmicVerse 能覆盖的部分。

## 如何使用

- **显式调用：** 这个 skill 只应在用户直接写出 `$use-omicverse` 时启动。

- **默认运行环境：** 默认情况下，生成的脚本和 notebook 应该使用名为 `omicverse` 的 Python 环境，以及同名的 Jupyter kernel。除非用户明确指定其他环境或 kernel，否则都按 `omicverse` 处理。

- **在 Codex 中安装：** 可以把这个 skill 下载到本地 Codex skills 目录。

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/LeonYiFan/use-omicverse.git ~/.codex/skills/use-omicverse
```

- **在 Claude Code 中使用：** 可以把这个 skill 下载到 Claude Code 的本地 skills 目录。

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/LeonYiFan/use-omicverse.git ~/.claude/skills/use-omicverse
```

- **在 Cursor 中使用：** 可以把这个 skill 下载到 Cursor 的本地 skills 目录。

```bash
mkdir -p ~/.cursor/skills
git clone https://github.com/LeonYiFan/use-omicverse.git ~/.cursor/skills/use-omicverse
```

- **没有 skill 系统的对话式助手：** 把 `SKILL.md` 和 `task_router.yaml` 作为上下文粘贴或上传，然后用 `$use-omicverse` 开始请求。

- **OmicVerse 源码仓库：** 使用这个 skill 不要求把 OmicVerse 源码仓库克隆到本地。这个 skill 只要求 AI 工具能够读取 `SKILL.md` 和 `task_router.yaml`；真正运行生成代码的 Python 环境需要已经可以 `import omicverse as ov`。

- **推荐保留本地 OmicVerse 源码：** 为了让支持本地源码检索的 AI 工具获得更好的上下文，建议同时把 OmicVerse 本体源码保存在本地。

```bash
mkdir -p ~/src
git clone https://github.com/omicverse/omicverse.git ~/src/omicverse
```

- **示例 prompt：**

  - `$use-omicverse write a single-cell QC, preprocessing, clustering, and marker workflow for my AnnData object.`
  - `$use-omicverse convert this scanpy-style workflow into OmicVerse-first code without silent fallback.`
  - `$use-omicverse tell me whether this requested workflow can stay on public OmicVerse APIs.`
