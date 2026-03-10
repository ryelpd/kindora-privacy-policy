# AGENTS.md

This file gives coding agents a working contract for this repository.
It is intentionally specific to the current state of the workspace.

## Repository Status

- Repository root inspected: `D:\Unity Project\Kindora Privacy and Policy`
- Current finding: the directory is empty at the time of analysis
- No source files were present
- No project manifest files were present
- No existing `AGENTS.md` was present
- No `.cursorrules` file was present
- No `.cursor/rules/` directory was present
- No `.github/copilot-instructions.md` file was present
- Because the repo is empty, build, lint, and test commands cannot be derived from code yet

## What Agents Should Assume Right Now

- Do not invent a language, framework, or package manager unless the user asks
- Treat this repository as uninitialized or intentionally empty
- Before making implementation choices, inspect the repo again for newly added files
- If manifests appear later, update this file to match the actual toolchain
- If the user asks for code, infer the smallest sensible setup from nearby files in this repo only

## Build / Lint / Test Commands

### Current State

- No build command identified
- No lint command identified
- No test command identified
- No single-test command identified

### Agent Behavior

- First inspect for `package.json`, `pyproject.toml`, `Cargo.toml`, `.csproj`, `go.mod`, `pom.xml`, `Makefile`, or Unity `Packages/manifest.json`
- If none exist, state clearly that no runnable project tooling exists yet
- Do not fabricate success for build or test execution
- If the user asks you to add tooling, document the exact commands you introduce in this file

### How To Re-check Commands Once Files Exist

- Node: inspect `scripts` in `package.json`
- Python: inspect `pyproject.toml`, `tox.ini`, `pytest.ini`, or `noxfile.py`
- Rust: use `cargo build`, `cargo test`, `cargo test <name>` where applicable
- .NET/C#: inspect `.sln` and `.csproj`; likely `dotnet build`, `dotnet test`, and `dotnet test --filter <expr>`
- Go: inspect `go.mod`; likely `go test ./...` and `go test ./path -run <regex>`
- Unity: inspect `Packages/manifest.json`, `ProjectSettings/`, and test assemblies before defining commands

## Single Test Guidance

Because there is no test framework in the repo yet, there is no verified single-test command.

When a framework is added, document the exact command format here, for example:

- Jest: `npm test -- -t "test name"`
- Vitest: `npx vitest run -t "test name" path/to/file`
- Pytest: `pytest path/to/test_file.py::test_name`
- Cargo: `cargo test test_name`
- Dotnet: `dotnet test --filter "FullyQualifiedName~TestName"`
- Go: `go test ./pkg/path -run TestName`
- Unity Editor tests: `-runTests -testPlatform editmode -testFilter <Name>`
- Unity Play Mode tests: `-runTests -testPlatform playmode -testFilter <Name>`

Do not claim any of these are valid for this repo until the relevant framework exists.

## Code Style Guidance

These guidelines are provisional because no codebase conventions exist yet.
Use them only until real repository conventions appear.

### General Principles

- Prefer the simplest implementation that satisfies the request
- Match existing patterns immediately when files are added later
- Keep diffs small and local
- Avoid broad refactors unless the user asks for them
- Favor readability over cleverness
- Remove dead code instead of commenting it out
- Use ASCII by default unless the file already requires Unicode

### Imports and Dependencies

- Add only dependencies required for the requested task
- Prefer standard library or built-in tooling before third-party packages
- Keep imports grouped by standard library, third-party, then local modules when the language supports it
- Remove unused imports
- Avoid wildcard imports unless the language or framework strongly expects them
- If introducing a dependency, explain why in the final response

### Formatting

- Follow the formatter already configured in the repo once one exists
- If no formatter exists, keep formatting idiomatic for the language you add
- Use consistent indentation within a file
- Keep line length reasonable; prioritize readability over rigid wrapping
- Avoid vertical padding that does not improve scanability

### Types and Interfaces

- Prefer explicit public types and signatures
- Let obvious local types be inferred where that improves readability
- Avoid `any`, overly loose maps, or untyped dynamic data unless unavoidable
- Validate external input at boundaries
- Keep interfaces small and purpose-driven
- Use domain names that describe intent, not implementation detail

### Naming

- Use clear, descriptive names
- Prefer full words over abbreviations unless the abbreviation is standard in the codebase
- Name functions after behavior
- Name variables after the value they hold
- Name booleans as predicates such as `is`, `has`, `can`, or `should`
- Keep filenames aligned with the main type or feature they define

### Error Handling

- Fail fast on invalid inputs at system boundaries
- Return structured errors where the language and framework support them
- Do not swallow exceptions or errors silently
- Add context when rethrowing or wrapping errors
- Show actionable messages for user-facing failures
- Keep success paths easy to read; avoid deeply nested conditionals

### Logging and Diagnostics

- Log meaningful state transitions and failures
- Do not log secrets, tokens, personal data, or credentials
- Prefer structured logging where available
- Remove temporary debug logging before finishing unless the user asked for it

### Comments and Documentation

- Add comments only when the code is not obvious from structure and naming
- Prefer self-explanatory code over explanatory comments
- Keep doc comments accurate and brief
- Update nearby docs when behavior changes

### Tests

- Add or update tests for behavior you change when a test framework exists
- Prefer focused unit tests over broad integration coverage unless integration is the real risk
- Keep fixtures small and local
- Test expected behavior and important edge cases
- Avoid brittle snapshot-style assertions unless already standard in the repo

### Configuration and Secrets

- Never commit secrets or credentials
- Use example env files or documented placeholders when configuration is needed
- Keep machine-specific paths out of committed code unless the repo explicitly requires them

## Cursor and Copilot Rules

No Cursor or Copilot instruction files were found during analysis.

- `.cursorrules`: not present
- `.cursor/rules/`: not present
- `.github/copilot-instructions.md`: not present

If any of these files are added later, agents should:

- Read them before making code changes
- Treat repo-local instructions as higher priority than this file
- Merge their rules into this document on the next update

## Recommended Agent Workflow

- Start by listing files in the repo root
- Identify the language and build system from manifests, if any
- Read project docs before changing code
- Look for linters, formatters, and test frameworks before editing
- Prefer repository conventions over global preferences
- Update this file when the repo gains real tooling or conventions

## Maintenance Note

This `AGENTS.md` is accurate only for the current empty state of the repository.
Once project files are added, it should be revised to include:

- verified build commands
- verified lint commands
- verified test commands
- verified single-test commands
- real style rules taken from the codebase
- any Cursor or Copilot instructions present in the repo
