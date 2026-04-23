# use-omicverse

English | [中文](./README.zh-CN.md)

## Acknowledgements

This project exists because OmicVerse is an exceptional omics toolkit. It combines broad workflow coverage, practical single-cell, bulk, spatial, microbiome, metabolomics, foundation-model, and automation support, and a coherent public `ov.*` API surface that is genuinely useful in day-to-day omics analysis. We are sincerely grateful to the OmicVerse authors, maintainers, and community for building and sharing such a powerful ecosystem.

Official project:

https://github.com/omicverse/omicverse

## What This Skill Does

`use-omicverse` is a thin OmicVerse-first skill and routing guide for AI coding or research agents that can read these rules. Its purpose is simple: when OmicVerse can express an omics workflow through public `ov.*` APIs, generated analysis code should use OmicVerse first.

This repository is not an installation guide, environment guide, dependency debugger, tutorial collection, or compatibility matrix. For environment or dependency issues, follow the official OmicVerse documentation.

The skill contains only the rule surface needed to route work: `SKILL.md` defines the hard behavior, and `task_router.yaml` lists compact OmicVerse-first routes across the main public domains.

The boundary is strict. If a workflow cannot be kept on a public OmicVerse route, the skill should say that clearly instead of silently switching to `scanpy`, `scvelo`, `cellrank`, `liana`, `cellphonedb`, or another substitute.

## How To Use

This skill is explicit-invocation only. It should start only when the user calls `$use-omicverse` directly.

For Codex, download the skill into your local skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/LeonYiFan/use-omicverse.git ~/.codex/skills/use-omicverse
```

For other AI tools, place this repository wherever that tool loads custom skills, memories, project rules, or context files from. Keep `SKILL.md` and `task_router.yaml` in the same folder.

Examples:

- Claude Code or other terminal coding agents: clone this repository into a local skills folder such as `~/ai-skills/use-omicverse`, then tell the agent to read `SKILL.md` and `task_router.yaml` when `$use-omicverse` is invoked.
- Cursor, Windsurf, or other IDE agents: clone this repository into the project or a shared rules folder, then reference `SKILL.md` and `task_router.yaml` from the tool's project rules.
- Chat-based agents without a skill system: paste or attach `SKILL.md` and `task_router.yaml` as context, then start the request with `$use-omicverse`.

Example prompts:

- `$use-omicverse write a single-cell QC, preprocessing, clustering, and marker workflow for my AnnData object.`
- `$use-omicverse convert this scanpy-style workflow into OmicVerse-first code without silent fallback.`
- `$use-omicverse tell me whether this requested workflow can stay on public OmicVerse APIs.`
