# Repository Guidelines

## Project Structure & Module Organization

This repository currently contains design and coordination material for the Lucreative online card game. Core architecture notes live in `ARCHITECTURE.md`. Game-system source notes are in `루크_게임_시스템_정리.md`. Reference PDFs are stored at the repository root as `1.pdf` and `2.pdf`. Card and role artwork is under `로고/`; preserve original filenames unless a cleanup task explicitly covers asset naming. Agent workflow rules are in `.agents/`, with role-specific instructions in `.agents/roles/`. Temporary coordination outputs belong in `docs/coordination/YYYY-MM-DD/` and are ignored by Git.

## Build, Test, and Development Commands

No application build or test toolchain is committed yet. Use repository inspection commands while this remains a documentation-first project:

- `rg --files`: list tracked and untracked project files quickly.
- `git status --short`: check pending changes before editing.
- `git diff -- <path>`: review focused edits before committing.

When source code is added, document the canonical install, build, test, and local-run commands here in the same change.

## Coding Style & Naming Conventions

For Markdown, use clear headings, short paragraphs, and fenced code blocks for commands or examples. Keep English filenames for shared process documents, such as `AGENTS.md` and `ARCHITECTURE.md`; retain Korean names for existing domain documents unless renaming is part of an agreed migration. Prefer UTF-8 for all text files. Coordination plan output from the plan agent must be named `PLANS.md` inside the dated coordination directory.

## Testing Guidelines

There is no automated test suite yet. For documentation changes, verify Markdown readability and confirm links or referenced paths exist. For future implementation work, add tests beside the relevant source module or in a clearly named `tests/` directory, and document the test command in this file. Include coverage expectations once a framework is selected.

## Commit & Pull Request Guidelines

Recent commits use Conventional Commit-style prefixes, for example `docs: require plan agent output name` and `chore: document multi-agent workflow`. Keep commits focused and avoid mixing unrelated documentation, assets, and implementation changes. Pull requests should describe the purpose, list changed files or areas, include verification steps, and attach screenshots only when visual assets or UI are affected.

## Agent-Specific Instructions

Follow `.agents/workflow.md` for multi-agent work. Do not commit `docs/coordination/`. Do not revert user or other-agent changes without explicit instruction. Only the commit agent may commit to `develop`.
