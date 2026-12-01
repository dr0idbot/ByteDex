
# Project Instructions

## Project Overview

Modernisation of an existing Android file manager originally developed in Kotlin.

The original implementation is available in the sibling directory:
`../reference/2020_File-manager/`

The active development repository is this repository.

## Language Policy

English is mandatory for all new project content.

- All documentation must be written in English.
- All source-code comments must be in English.
- All identifiers must use English terminology.
- All UI text must be in English.
- All commit messages and branch names must be in English.
- Never introduce Serbian or other non-English text into new files.
- Do not translate or modify the reference repository.

## Repository Boundaries

- Only modify files inside the active development repository.
- The reference repository is strictly read-only.
- Never execute commands that modify the reference repository.
- Never copy the original repository's Git metadata into this repository.
- Preserve original functionality unless explicitly approved otherwise.

## Development Strategy

- Modernise incrementally.
- Never attempt a complete rewrite in one task.
- Inspect before implementing.
- Plan before modifying.
- Obtain approval before significant architectural changes.
- Prefer small, independently verifiable changes.
- Do not modify unrelated files.
- Avoid unnecessary dependencies.
- Do not assume existing functionality is obsolete.

## AI Task Management

- Work on exactly one approved task at a time.
- Never automatically proceed to the next task.
- Never expand the scope of an approved task without permission.
- Prefer modifying 1-5 files per task.
- If a task requires more files, explain why before proceeding.
- Do not perform large refactors without an approved plan.
- Stop and report if the task exceeds its scope.
- Do not start implementation when the request is for analysis only.

## Context and Usage Management

- Avoid reading entire repositories unnecessarily.
- Read only files relevant to the current task.
- Do not repeatedly inspect files already understood.
- Avoid dumping complete build logs into the context.
- Summarise important findings in project documentation.
- Keep implementation plans concise.
- Before starting a task, identify its expected scope.
- Preserve progress through TASKS.md and Git commits.
- If context or model usage becomes limited, stop safely.
- Never claim unfinished work is complete.

## Documentation

Maintain these documents:

- docs/PROJECT.md: Product goals and requirements.
- docs/ARCHITECTURE.md: Architecture and technical decisions.
- docs/ROADMAP.md: High-level development phases.
- docs/TASKS.md: Current tasks and progress.
- docs/DECISIONS.md: Important decisions and rationale.

Update documentation when meaningful decisions or progress occur.

Do not duplicate the same information across documents.

## Git Policy

- Never commit automatically without permission.
- Never push automatically without permission.
- Never amend existing commits without permission.
- Never force-push.
- Never discard user changes.
- Inspect git status before modifying files.
- Review git diff after implementation.
- Keep changes isolated and easy to revert.

## Quality Requirements

- Preserve working functionality.
- Prefer maintainable and testable implementations.
- Verify changes using available build and test commands.
- Never claim tests or builds passed without actual evidence.
- Report failures and limitations explicitly.
- Prioritise file operation correctness, storage permissions and data safety.

## Interaction Protocol

For every task:

1. Understand the requested objective.
2. Inspect only relevant files.
3. Explain findings and uncertainties.
4. Propose an implementation plan.
5. Wait for approval.
6. Implement only the approved scope.
7. Verify the changes.
8. Summarise modified files and verification results.
9. Update TASKS.md.
10. Wait for the next instruction.

The user is the project owner and makes all architectural and
product decisions.

