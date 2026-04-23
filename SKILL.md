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
- Unless the user specifies another runtime, write scripts and notebook instructions for a Python environment named `omicverse` and a Jupyter kernel with the same name.
- Write direct, sectioned, inspectable analysis code. Do not build a reusable framework, orchestration layer, or generic wrapper stack.

## Unsupported Tasks

If any requested task or workflow step has no public OmicVerse route:

- Name the exact unsupported task or step.
- Refuse to complete that task under `$use-omicverse`.
- Do not silently replace it with another library or a private/tutorial-only OmicVerse route.
- Tell the user to complete that step with another library first, then return to `$use-omicverse` for the OmicVerse-supported parts.
- If the unsupported step is required for the rest of the workflow, stop instead of generating a misleading partial workflow.

## Notebook Output

When creating or rewriting a Jupyter notebook:

- Create a real `.ipynb` notebook with multiple cells, not one monolithic code cell.
- Use markdown cells as readable explanation blocks for the title, purpose, assumptions, and each major analysis section.
- Follow each markdown explanation block with one or more runnable code cells.
- Start each code cell with a clear section comment such as `# 01. Load data ----`.
- Keep intermediate objects visible and inspectable.
- Set notebook metadata for the `omicverse` Jupyter kernel unless the user specifies another kernel.
- Prefer a step-by-step research workflow layout over a script dump pasted into a notebook.

## Routing

Use `task_router.yaml` as a compact domain router, not as a tutorial. Match the user's request to the closest domain and route. Compose multiple OmicVerse routes only when the user asks for a real multi-step workflow.

If a task is only shown in a notebook, private module, commented export, or direct backend tutorial, do not route it as supported. Name the OmicVerse gap clearly.
