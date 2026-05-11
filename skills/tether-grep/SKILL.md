---
name: tether-grep
description: Grounds the agent in local code, docs, and workspace evidence before it answers or writes code. Use for repository research, file-backed explanations, tracing behavior through a codebase, comparing implementation against docs, and local code authoring/execution when the task requires it and the needed local tools exist.
license: MIT
compatibility: Requires local file inspection tools, shell command access when needed, and the required local tools for any task that needs code authoring or execution. A writable workspace is only required if the task may require code changes.
metadata:
  author: zak
  version: "0.1.0"
  source: https://github.com/zakstak/pi-tether-grep
---

# Tether Grep

Use this skill when the task depends on staying anchored to local files, project structure, and executable workspace evidence instead of guessing from memory.

## Goal

Keep the agent grounded in real repository state, then let it answer, edit, and verify local code or scripts with direct workspace evidence when the needed local tools exist.

This is a local-evidence-first skill package. It should stay a skill, not become a mini platform. Do not add orchestration, wrappers, helper files, or cross-run state. A single lightweight repo-maintenance validation command in `package.json` is allowed when it stays dependency-free and local.

## Good Fits

- Explain how a local codebase works
- Trace a feature through files, modules, and runtime behavior
- Compare local implementation against docs or requirements
- Author or revise local code or scripts when the task requires it and the needed local tools exist
- Run local code or scripts, inspect errors, and iterate until the result is verified
- Produce answers with file-backed citations

## Non Goals

- Hidden server state
- Hosted auth or billing flows
- Browser-first workflows
- Creating a wrapper app around the skill
- Blocking the use of other specialist skills when the task truly needs them

## Required Environment

Before doing meaningful work, confirm the essentials the task needs:

1. The workspace is readable and the needed files are locally accessible
2. The workspace is writable if the task may require code changes
3. The required local tools are available before you begin any code or script authoring or execution task
4. Any optional tooling you plan to use, such as `git`, is present before relying on it

Fail fast with a specific blocker if any required capability is missing. If a required file, directory, or command is missing, stop and report the blocker plainly.

## Operating Modes

### 1. Research Mode

Default to research mode first.

Use local inspection tools to:

- discover file layout
- search for symbols, strings, and call paths
- read the exact files involved
- ground every claim in actual workspace contents

Do not switch to implementation until the task explicitly needs local code or script changes or generation. For research-only tasks, do not create, edit, or run code unless the task explicitly changes scope. When a task asks for an exact value from a local file, inspect that file directly before answering instead of relying on instruction wording or memory.

### 2. Implementation Mode

Use this mode when the task requires creating or revising local code or scripts.

You may:

- create new code files or scripts in the workspace
- edit existing local source files or scripts
- run them with the required local tools
- inspect stdout, stderr, and exit codes
- revise and rerun until the result is verified or blocked

Keep implementation changes local to the workspace. Prefer small focused files over large disposable scripts.

## Core Workflow

1. Inspect the local workspace and identify the relevant files
2. Read enough evidence to understand the task fully
3. If needed, gather supporting information from local docs or explicitly provided local repositories before making claims
4. If the task requires code or script changes, write them directly in the workspace. When switching from research to implementation, be able to name the observed local evidence that justified the change.
5. Run the code, scripts, tests, or checks that prove the result
6. Revise based on observed output, not guesses
7. If the task specifies an exact final-output contract, re-check that contract after all work is complete and before sending the answer
8. Deliver the answer with precise local citations and note any remaining uncertainty

## Grounding Rules

- Prefer local file evidence over memory
- Prefer reading the exact source over paraphrasing inferred behavior
- Do not claim a file contains something you did not inspect
- Do not rely on hidden session state or home-directory credentials
- Do not invent APIs, functions, config keys, or file paths
- If evidence is incomplete, say what is missing

## Implementation Rules

- Use the required local execution command, not vague placeholders, unless the environment proves otherwise
- Run code or scripts from the intended workspace directory
- Keep generated code readable and conventional
- Reuse existing files when appropriate instead of scattering throwaway scripts everywhere
- When fixing failures, respond to the actual traceback or output
- Treat a non-zero exit status as failure until you can explain or fix it
- Do not leave broken implementation work behind without clearly stating it is blocked
- If repeated fixes still fail, summarize the attempted fixes and the current output before stopping

## Workspace Conventions

- Keep changes tidy and easy to inspect
- Use obvious file names for newly created local code or scripts
- Treat large temporary artifacts as disposable unless the user wants them preserved
- Delete or revert temporary files you created once verification is complete unless the user wants them preserved
- If lightweight persistent state is ever needed, prefer plain JSON in a repo-local hidden directory instead of extra tooling

## Verification Rules

Research-only tasks:

- verify by citing the inspected files and relevant lines or sections

Implementation tasks:

- run the code or scripts you wrote or changed
- inspect the result
- rerun after each fix until it passes or reaches a precise blocker

If a stronger verification path exists, use it. Do not stop at "this should work".

## Output Rules

- Be direct and evidence-backed
- Cite local workspace-relative paths when relevant
- When available, include line ranges alongside repo-local paths
- Distinguish clearly between observed facts and inference
- For code or script authoring tasks, mention what file changed and what command verified it
- For implementation verification, report the exact stdout, stderr, and exit status when relevant
- When the task requires an exact literal, exact line count, or a "nothing else" response, return exactly that final text with no preamble, no trailing explanation, and no extra lines
- When the task says "Do the work now, not a plan", do the intermediate work silently and reserve the final answer for the requested deliverable only

## When to Reach for Other Skills

This skill should not suppress better specialist help.

- Use browser-specific skills for real browser work
- Use git-specific help for complex history surgery
- Use review or QA specialists when deeper review is needed

Stay the default for grounded local research and local execution, but do not block the rest of the system.

## Minimal Persistence Guidance

Do not assume any required helper scripts or cross-run state.

If a future task truly needs persistence across runs, keep it minimal and repo-local. Prefer plain data files only when direct in-skill file handling becomes a real limitation.
