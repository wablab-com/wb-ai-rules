# Agent Rules

This domain documents the reusable agent rules and templates maintained in this repository. Keep this page at the domain level: one concise paragraph per feature or subsystem, with details remaining in the rule files themselves.

## Documentation-First Protocol

The documentation-first protocol owns mandatory reading of `.wbdocs/index.md`, `.wbdocs/environment.md`, relevant domain docs, and affected `.wbdocs/` pages before tasks, plus mandatory documentation updates after every task when anything is changed, learned, clarified, or discovered. Environment registration must use enough safe fingerprints to identify the runtime reliably; hostname alone is only sufficient when documented as unique and stable. Checklist item 82a requires English in agent-facing Markdown, including material gathered from conversations in other languages. The protocol's source files include `.wbrules/pre-0-documentation-first.md`, `.wbrules/pre-4-documentation-contract.md`, `.wbrules/post-2-update-documentation.md`, and the relevant templates under `.wbrules/templates/`.

## Agent Working Checklist

The agent working checklist in `.wbrules/index.md` is a milestone source checklist. Agents must understand the task first, select only applicable checklist items for the task, use that scoped sub-checklist internally while working, and print the completed scoped checklist once in the final response. Its milestone groups distinguish startup, scoping, discovery gates, work, validation, and closeout; missing-documentation items are discovery gates that may trigger during scoping, investigation, or implementation and must be satisfied before proceeding in the affected area. Progress updates should describe current work and blockers without repeatedly printing checklist tables. Documentation-update items remain mandatory for every task, including questions, whenever anything is changed, learned, clarified, or discovered.

## Root-Cause Bug Fixes

Checklist item 11a and `.wbrules/pre-1-core-principles.md` require agents to verify where a bug originates, fix it at the source within the user's authorized scope, and obtain explicit approval before changing anything outside that scope. If the source fix is blocked, the agent reports the blocker and leaves the bug open.

## Alternatives for User Ideas

Checklist item 12a and `.wbrules/pre-1-core-principles.md` require agents to explore a different way to achieve the user's exact outcome when the user shares an idea for consideration. Agents discuss cost, result quality, performance, and security in an **Out-of-the-box suggestion** blockquote before any implementation. The user controls whether the discussion moves to implementation and which approach is authorized.

## Rule Catalog

The rule catalog in `.wbrules/README.md` explains loading order and maps rule files by phase. Keep it generic, synchronized with `.wbrules/index.md`, and free of application-specific project details.
