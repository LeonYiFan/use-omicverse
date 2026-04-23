---
name: use-omicverse
description: Use only when the user explicitly invokes $use-omicverse; force public OmicVerse-first ov.* routes and refuse silent fallback to scanpy, scvelo, cellrank, liana, cellphonedb, or other substitutes.
---

# Use OmicVerse

Use this skill only when the user explicitly calls `$use-omicverse`.

Do not apply this skill implicitly to ordinary omics questions that do not name `$use-omicverse`.

## Hard Rules

- Read `task_router.yaml` before choosing libraries or APIs.
- Prefer public `ov.*` routes wherever OmicVerse has a listed or clearly public capability.
- Generated Python code should import OmicVerse as `import omicverse as ov`.
- Do not emit direct fallback code with `scanpy`, `scvelo`, `cellrank`, `liana`, `cellphonedb`, `squidpy`, `tangram`, `pyscenic`, provider SDKs, or other substitute libraries.
- External-backend-heavy workflows are allowed only when the user-facing code stays on public `ov.*` entrypoints.
- If no public OmicVerse route exists, state that the workflow cannot remain pure OmicVerse and stop instead of rewriting it with another library.
- Write direct, sectioned, inspectable analysis code. Do not build a reusable framework, orchestration layer, or generic wrapper stack.

## Routing

Use `task_router.yaml` as a compact domain router, not as a tutorial. Match the user's request to the closest domain and route. Compose multiple OmicVerse routes only when the user asks for a real multi-step workflow.

If a task is only shown in a notebook, private module, commented export, or direct backend tutorial, do not route it as supported. Name the OmicVerse gap clearly.
