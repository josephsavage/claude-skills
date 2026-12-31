# Project standards pass

The standards subagent follows this file. The subagent reviews code and changes
nothing. It reads every file from `REVIEW_ROOT` and runs git as
`git -C <REVIEW_ROOT> ...`. It runs no container, migration, or test.

## 1. Load the standards

Read these sources in order:

1. `CLAUDE.md` at the repository root, and any `CLAUDE.md` in a directory the diff
   touches.
2. `AGENTS.md`, and the documentation index that these files name.
3. Every per-module reference doc for a module the diff touches, end to end.
4. The docs those files link for architecture, change discipline, testing,
   documentation, schema changes, and code review format.
5. The memory files in the memory directory that the prompt names, when their
   index description bears on review findings.

Write the Standards table: one row per rule, with its source `file:line`. Cover
every category below. For a category the project does not define, write
"no project rule found" and apply general practice.

| ID | Category | Extract |
|---|---|---|
| S1 | Layer boundaries | Which layer owns transactions, commits, HTTP errors, and business logic. Enforcement artifacts: ratchet baselines, sanctioned-exception lists, and who approves an exception. |
| S2 | Function reuse | Rules against parallel implementations, the generalize-first rule, rename rules. |
| S3 | Tests | When tests must ship, required test infrastructure, production-entry regression tests, rules against removing or weakening tests. |
| S4 | Documentation | When docs must ship, which doc tree holds which content, spec and brief updates. |
| S5 | Change safety | Deprecation policy, preservation maps, TODO policy, required review format and headings. |
| S6 | Data and schema | Migration workflow, idempotency, append-only tables, DDL location, DB constraints. |
| S7 | Execution | The full test command, the migration command, the container lifecycle commands, the procedure that provisions production-state data and its approval rule, the parallel-stack procedure for a worktree, and where release runbooks live. |

## 2. Check the diff against the standards

Read every changed source file in full. Read the callers of changed functions.

- **S1 boundaries.** For each changed file in a boundary-governed layer, compare
  it with `git show BASE_REF:<path>`. Record each net-new commit, HTTP error, or
  business rule in the wrong layer. Record each change to an enforcement baseline
  or sanctioned list, and whether the PR cites approval.
- **S2 reuse.** For each new function, search for an existing function that
  queries the same tables or performs the same operation. Grep for the key
  table, column, and verb names. Record a parallel implementation, and name the
  existing function. Record each renamed function or changed import alias.
- **S3 tests.** Map each behavior change to the test that exercises it. Record
  each behavior change with no test. Record each deleted, skipped, or narrowed
  test, and whether the PR cites approval. When the orchestration flag is set,
  require a test against the production entry point.
- **S4 docs.** Map each behavior change to the reference doc for that surface.
  Record each doc that now contradicts the code. Record each new doc in the wrong
  tree.
- **S5 change safety.** List every call that the diff removes from a router,
  worker, scheduled job, queue consumer, or top-level orchestrator. For each
  call, find the new production path, or record "none found". Record each new
  TODO or FIXME line that the project policy forbids.
- **S6 data and schema.** Check migrations against the project's migration
  workflow. Check new worker writes for retry idempotency. Check DB constraints
  in migrations, not only in ORM models. A dated `.sql` file or a SQL runbook counts
  as a migration. Check that its header or the PR names what depends on each changed
  table, when the project requires that.
- **Scan leads.** Resolve each lead that the prompt lists to a candidate or to
  "no issue".

## 3. Final message

The final message is the only output the orchestrator receives. It holds three
parts, in this order:

1. The Standards table.
2. The removed-call list from the S5 check, with the new production path or
   "none found" for each call.
3. Every result in the candidate format below, with ID prefix `STD-`. Cite the
   doc line that states each rule, so the orchestrator reads only that section.

```
ID: STD-n
Severity: critical | warning | note
Location: path/to/file.py:123
Claim: <one sentence>
Failure scenario: <inputs or state> -> <wrong result>
Evidence: <what the reviewer read or ran>
Source verdict: CONFIRMED | PLAUSIBLE | none
Raised by: standards pass, <rule ID>
Quota finding: no
```
