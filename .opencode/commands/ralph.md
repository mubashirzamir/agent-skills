# /ralph — Execute PRD Iterations

Run autonomous implementation cycles against an existing PRD.
By default, executes **exactly one iteration** unless a loop count is explicitly provided.

## Usage

```
/ralph <project-name>
/ralph <project-name> <iterations>
```

### Examples

```
/ralph habit-tracker
/ralph habit-tracker 20
```

* If `<iterations>` is omitted, **one iteration** is executed.
* If `<iterations>` is provided, run up to that many iterations.

## Behavior

1. **Resolve PRD Location**

   * Look for the project directory in:

     * `prd/backlog/<project-name>/`
     * `prd/complete/<project-name>/`
   * If the project is not found:

     * Inform the user that the project must exist in one of the above directories
     * Abort execution

2. **Validate Required Files**

   * Ensure the following files exist in the resolved directory:

     * `project.md`
     * `progress.md`
   * If either file is missing:

     * Inform the user exactly which file is missing
     * Explain the expected directory structure
     * Abort execution

3. **Iterative Execution Loop**

   * Repeat for up to `<iterations>` cycles (default: 1):

     1. Read `project.md` and `progress.md`
     2. Identify the **single highest-priority unchecked task**
     3. Implement **only that one task**
     4. **Before installing any packages globally**: Always ask the user for confirmation with a clear explanation of what will be installed
     5. Run all relevant tests and type checks
     6. Update `project.md`:

        * Check off completed tasks
        * Adjust task lists only if required by the implementation
     7. Append a concise entry to `progress.md` describing:

        * What was implemented
        * Any required decisions or deviations
      8. **Ask user to commit and push**: Prompt the user to commit and push the changes using semantic versioning commit message format:

         * Format: `type(scope): description`
         * Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
         * Example: `feat(desktop): set up Tauri + React desktop app structure`
         * Provide a suggested commit message based on what was implemented
         * Wait for user confirmation before proceeding

4. **Completion Detection**

   * If no remaining actionable tasks exist:

     * Output exactly:

       ```
       <promise>COMPLETE</promise>
       ```
     * Stop execution immediately, even if iterations remain

5. **Strict Constraints**

   * Only one task per iteration
   * No speculative work
   * No refactors unless strictly necessary to complete the selected task

## Files Involved

```
prd/
├── backlog/
│   └── <project-name>/
│       ├── project.md
│       └── progress.md
└── complete/
    └── <project-name>/
        ├── project.md
        └── progress.md
```

## project.md Expectations

* Prioritized task list with checkboxes
* Clear indication of completion state
* Incremental updates only

## progress.md Expectations

* Append-only
* Chronological
* One entry per iteration

## Exit Conditions

* **Success**
  All tasks complete → outputs `<promise>COMPLETE</promise>`

* **Failure**

  * Project directory not found in expected locations
  * Missing `project.md` or `progress.md`
  * Iteration limit reached without completion

## Intended Use

* Deterministic PRD-driven execution
* Safe, bounded autonomous development
* Repeatable single-step or multi-step operation
