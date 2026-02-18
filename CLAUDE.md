# CLAUDE.md — playwright-cli

## Project Overview

`@playwright/cli` (v0.1.1) is a **thin distribution wrapper** published to npm by Microsoft Corporation. It re-exports the Playwright CLI that lives in the [Playwright monorepo](https://github.com/microsoft/playwright/tree/main/packages/playwright/src/mcp/terminal). This repo does not contain the CLI source — it pins a Playwright version, installs skills for Claude Code, and provides an integration test suite. Node.js 18+ required. License: Apache-2.0.

---

## Quick Reference Commands

| Task | Command |
|---|---|
| Install dependencies | `npm ci` |
| Run tests | `npm run test` |
| Verify CLI works | `node playwright-cli.js --help` |
| Regenerate skills after version bump | `node scripts/update.js` |
| Run CLI directly | `node playwright-cli.js <command>` |

---

## Architecture Summary

```
This repo                          Playwright monorepo
─────────────────────────────      ──────────────────────────────────────────
playwright-cli.js  ──────────────> playwright/lib/cli/client/program
                   require()       (github.com/microsoft/playwright/tree/main/
                                    packages/playwright/src/mcp/terminal)
```

**Key point:** All CLI logic, commands, and behavior live in the Playwright monorepo. This repo only:
1. Pins a specific Playwright version in `package.json`
2. Provides the `playwright-cli` binary shim
3. Hosts the skills files for Claude Code
4. Runs integration tests against the installed CLI

Do NOT look here for CLI command implementations — they are upstream.

---

## File Structure

| Path | Role |
|---|---|
| `playwright-cli.js` | CLI entry point — one line: `require('playwright/lib/cli/client/program')` |
| `package.json` | Version pins for `playwright` and `@playwright/test`; defines `playwright-cli` bin |
| `playwright.config.ts` | Test config: `fullyParallel: true`, `list` reporter, 2 workers on CI |
| `scripts/update.js` | Runs `install --skills`, copies generated skills to `skills/`, cleans up |
| `tests/integration.spec.ts` | Integration tests — spawn CLI as child process via `runCli()` helper |
| `skills/playwright-cli/SKILL.md` | Main skill definition (source of truth for CLI commands/flags) |
| `skills/playwright-cli/references/` | 7 reference guides (mocking, tracing, sessions, storage, video, etc.) |
| `.claude/skills/dev/SKILL.md` | Dev workflow skill — triggered when user asks about rolling/releasing |
| `.claude/skills/dev/roll.md` | Step-by-step instructions for rolling the Playwright dependency |
| `.claude-plugin/plugin.json` | Claude plugin metadata |
| `.claude-plugin/marketplace.json` | Marketplace listing config |
| `.github/workflows/ci.yml` | CI: ubuntu-latest, macos-15, windows-latest, Node.js 20 |
| `.github/workflows/publish.yml` | npm publish via OIDC on GitHub release |
| `CONTRIBUTING.md` | Points contributors to the Playwright monorepo for source changes |

---

## Testing

### How Tests Work

Tests spawn `playwright-cli.js` as a real child process using Node's `spawn`. The `runCli()` helper in `tests/integration.spec.ts` returns `{ output, error, exitCode }`.

```typescript
// Pattern used by all tests
const result = await runCli('open', 'https://example.com', '--persistent');
expect(result).toEqual(expect.objectContaining({ exitCode: 0 }));
```

### Test Isolation

Set `PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST` env var — the helper sets this automatically to `test.info().outputPath()` so each test gets an isolated working directory.

### Running Tests

```bash
# Full test run
npm run test

# Tests run against the actual installed CLI — no mocking of playwright internals
```

### CI Matrix

- OS: `ubuntu-latest`, `macos-15`, `windows-latest`
- Node: `20`
- Workers on CI: `2` (set in `playwright.config.ts`)

---

## Development Workflow — Rolling Dependencies

When Playwright releases a new version, follow these steps in order:

```
1. Update versions in package.json
   - "playwright": "<new-version>"
   - "@playwright/test": "<new-version>"

2. npm install
   (updates package-lock.json)

3. node scripts/update.js
   (runs: node playwright-cli.js install --skills)
   (copies: .claude/skills/playwright-cli/ -> skills/playwright-cli/)
   (cleans: .claude/skills/playwright-cli/ removed)

4. Update README.md
   (compare with skills/playwright-cli/SKILL.md — update commands/flags/examples)

5. node playwright-cli.js --help
   (verify CLI boots without errors)

6. npm run test
   (verify integration tests pass)

7. Create branch and commit
   Branch:  roll_<version>   e.g. roll_159
   Message: chore: roll Playwright to <version>
```

---

## Key Conventions

- **No CLI logic here.** Never implement CLI commands in this repo. All changes go to the Playwright monorepo.
- **Skills are generated, not hand-written.** `skills/playwright-cli/` is produced by `node scripts/update.js`. Edits will be overwritten on the next roll.
- **The `.claude/skills/dev/` files ARE hand-maintained.** These describe repo maintenance workflows and are not overwritten by `update.js`.
- **Version pins are exact** (not `^` or `~`) for `playwright` and `@playwright/test` to ensure reproducible installs.
- **OIDC publishing** — no npm token stored in secrets; publishing uses GitHub's OIDC token flow.

---

## Common Tasks

### Verify the CLI is functional after any change
```bash
node playwright-cli.js --help
node playwright-cli.js open --help
```

### Run a single test file
```bash
npx playwright test tests/integration.spec.ts
```

### Check what Playwright version is installed
```bash
node -e "console.log(require('./node_modules/playwright/package.json').version)"
```

### Manually trigger skill generation
```bash
node playwright-cli.js install --skills
# Generated to: .claude/skills/playwright-cli/
```

### Inspect the actual CLI source (upstream)
```
https://github.com/microsoft/playwright/tree/main/packages/playwright/src/mcp/terminal
```

---

## Important Notes — Thin Wrapper Pattern

1. **`playwright-cli.js` is intentionally 1 line.** It delegates entirely to `playwright/lib/cli/client/program`. Do not add logic here.

2. **Skills reflect the installed Playwright version.** After a version bump, `skills/playwright-cli/SKILL.md` is the authoritative reference for what commands and flags are available.

3. **The `bin` field in `package.json`** maps the `playwright-cli` shell command to `playwright-cli.js`. When installed globally (`npm i -g @playwright/cli`), users get the `playwright-cli` binary.

4. **Bug reports for CLI behavior** belong in the [Playwright monorepo](https://github.com/microsoft/playwright), not here.

5. **This repo's tests only verify** that the CLI binary boots, runs commands, and exits correctly — not that Playwright internals work correctly.

## Browser Automation

For all browser automation tasks in this project, use `playwright-cli` commands via the Bash tool.
Do NOT use MCP browser tools (claude-in-chrome, etc.) unless the user explicitly requests them.

The playwright-cli skill at `skills/playwright-cli/SKILL.md` is the authoritative reference for available commands.

---
