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

边界是严格的。如果某个工作流不能保持在公开 OmicVerse 路由上，skill 应该明确说明这一点，而不是悄悄切换到 `scanpy`、`scvelo`、`cellrank`、`liana`、`cellphonedb` 或其他替代库。

## 如何使用

这个 skill 只应显式调用。只有当用户直接写出 `$use-omicverse` 时，它才应该启动。

对于 Codex，可以把这个 skill 下载到本地 skills 目录：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/LeonYiFan/use-omicverse.git ~/.codex/skills/use-omicverse
```

对于其他 AI 工具，可以把这个仓库放到该工具用于加载自定义 skills、记忆、项目规则或上下文文件的位置。请确保 `SKILL.md` 和 `task_router.yaml` 位于同一个文件夹中。

示例：

- Claude Code 或其他终端编程助手：把这个仓库克隆到本地 skills 文件夹，例如 `~/ai-skills/use-omicverse`，然后告诉助手在调用 `$use-omicverse` 时读取 `SKILL.md` 和 `task_router.yaml`。
- Cursor、Windsurf 或其他 IDE 助手：把这个仓库克隆到项目中，或者放到共享规则文件夹中，再从工具的项目规则里引用 `SKILL.md` 和 `task_router.yaml`。
- 没有 skill 系统的对话式助手：把 `SKILL.md` 和 `task_router.yaml` 作为上下文粘贴或上传，然后用 `$use-omicverse` 开始请求。

示例 prompt：

- `$use-omicverse write a single-cell QC, preprocessing, clustering, and marker workflow for my AnnData object.`
- `$use-omicverse convert this scanpy-style workflow into OmicVerse-first code without silent fallback.`
- `$use-omicverse tell me whether this requested workflow can stay on public OmicVerse APIs.`
