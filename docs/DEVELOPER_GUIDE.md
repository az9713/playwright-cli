# Playwright CLI Developer Guide

**For future developers and contributors.**

---

## Table of Contents

1. [Welcome and Overview](#1-welcome-and-overview)
2. [Prerequisites](#2-prerequisites)
3. [Understanding the Technology Stack](#3-understanding-the-technology-stack)
4. [Setting Up Your Development Environment](#4-setting-up-your-development-environment)
- [Using Claude Code for Development](#using-claude-code-for-development)
5. [Project Structure Deep Dive](#5-project-structure-deep-dive)
6. [How the Code Works](#6-how-the-code-works)
7. [Understanding the Test Infrastructure](#7-understanding-the-test-infrastructure)
8. [The Skills System](#8-the-skills-system)
9. [Dependency Management](#9-dependency-management)
10. [CI/CD Pipeline](#10-cicd-pipeline)
11. [How to Add New Features](#11-how-to-add-new-features)
12. [How to Debug Issues](#12-how-to-debug-issues)
13. [Code Style and Conventions](#13-code-style-and-conventions)
14. [Git Workflow for Contributors](#14-git-workflow-for-contributors)
15. [Common Tasks Cheat Sheet](#15-common-tasks-cheat-sheet)

---

## 1. Welcome and Overview

### Who This Guide Is For

This guide is written for software developers who are comfortable with compiled languages like C, C++, or Java but have little or no experience with:

- JavaScript or TypeScript
- Node.js (server-side JavaScript)
- npm (the Node package manager)
- Web browser automation
- Modern CLI tooling in the JavaScript ecosystem

If you have built programs before, written makefiles, used Maven or pip, or worked with any compiled language, you already have the mental models you need. This guide will translate those concepts into the JavaScript world.

### What Is playwright-cli?

`playwright-cli` (published to npm as `@playwright/cli`) is a command-line interface (CLI) tool by Microsoft that wraps the [Playwright](https://playwright.dev) browser automation library. It lets you control web browsers—Chromium, Firefox, or WebKit—from the terminal, one command at a time.

Think of it as a programmable remote control for web browsers.

```
playwright-cli open https://example.com   # opens a browser tab
playwright-cli click e3                   # clicks element #3 on the page
playwright-cli screenshot                 # takes a screenshot
playwright-cli close                      # closes the browser
```

### What This Repository Is (and Is Not)

This is an important distinction. The actual browser automation logic does **not** live here.

| What lives HERE (playwright-cli repo) | What lives in Playwright monorepo |
|--------------------------------------|-----------------------------------|
| `playwright-cli.js` — the entry point | All browser control logic |
| `package.json` — npm package config | CLI command implementations |
| Integration tests | Skills/documentation generation |
| CI/CD pipeline (GitHub Actions) | The `playwright` npm package itself |
| `scripts/update.js` — version roller | |
| `skills/` — documentation for agents | |

This repo serves four purposes:

1. **npm distribution package** — Users install `@playwright/cli` from npm. This repo owns the `package.json` that defines what gets published.
2. **Skills/documentation distribution** — Provides structured reference guides that AI coding agents (like Claude Code, GitHub Copilot) use to understand how to operate the CLI.
3. **Testing wrapper** — The `tests/` directory verifies that the CLI works correctly end-to-end.
4. **Configuration template** — `playwright.config.ts` configures the test runner.

When you run `playwright-cli open`, execution immediately jumps into code inside the `playwright` package (installed in `node_modules/`). This repo is the thin launcher and packaging layer on top of that.

---

## 2. Prerequisites

### What You Need

Before you can work on this project you need:

1. **Node.js 18 or newer** — The JavaScript runtime (explained below)
2. **npm** — The package manager (comes bundled with Node.js)
3. **Git** — Version control
4. A terminal (Command Prompt, PowerShell, bash, zsh, etc.)

### Installing Node.js

Node.js is the JavaScript runtime. You install it once, globally, on your machine—similar to installing the JDK for Java.

**Windows:**

1. Go to [https://nodejs.org](https://nodejs.org)
2. Download the **LTS** (Long Term Support) version (18.x or newer)
3. Run the installer `.msi` file
4. Accept defaults and click through the wizard
5. Open a new Command Prompt or PowerShell and verify:

```
> node --version
v20.11.0

> npm --version
10.2.4
```

**macOS:**

Option A — installer (simplest):
1. Go to [https://nodejs.org](https://nodejs.org) and download the macOS installer
2. Run the `.pkg` file
3. Follow the wizard

Option B — Homebrew (recommended if you use Homebrew):
```bash
brew install node@20
```

Verify in Terminal:
```bash
node --version   # should print v18.x.x or higher
npm --version    # should print a version number
```

**Linux (Ubuntu/Debian):**

```bash
# Install Node.js 20.x (LTS)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify
node --version
npm --version
```

**Linux (Fedora/RHEL):**

```bash
sudo dnf install nodejs npm
node --version
npm --version
```

### Installing Git

If you do not already have Git:

- **Windows:** Download from [https://git-scm.com/download/win](https://git-scm.com/download/win) and run the installer
- **macOS:** Run `xcode-select --install` in Terminal, or install via Homebrew: `brew install git`
- **Linux:** `sudo apt-get install git` or `sudo dnf install git`

Verify:
```bash
git --version
# git version 2.43.0
```

---

## 3. Understanding the Technology Stack

### 3.1 Node.js: JavaScript Outside the Browser

You probably know JavaScript as a language that runs inside web browsers. **Node.js** is a runtime that lets JavaScript run directly on your operating system, like a compiled program would, but without the compilation step.

**Mental model for C/C++ developers:**

| Concept | C/C++ | Node.js |
|---------|-------|---------|
| Runtime | Your OS + glibc | Node.js process |
| Compilation | `gcc -o app main.c` | Not needed; JS is interpreted |
| Entry point | `main()` function | The `.js` file you give to `node` |
| Running a program | `./app` | `node app.js` |
| Standard library | `<stdio.h>`, `<stdlib.h>` | Built-in `fs`, `path`, `child_process` modules |
| Dynamic libraries | `.so` / `.dll` files | npm packages in `node_modules/` |

**Mental model for Java developers:**

| Concept | Java | Node.js |
|---------|------|---------|
| Runtime | JVM (Java Virtual Machine) | Node.js (V8 engine) |
| Compilation | `javac Main.java` -> `.class` | Not needed |
| Running | `java Main` | `node main.js` |
| Package manager | Maven / Gradle | npm |
| Package registry | Maven Central | npmjs.com |
| Dependencies file | `pom.xml` / `build.gradle` | `package.json` |
| Lock file | `pom.xml` versions / Gradle lock | `package-lock.json` |
| Import | `import com.example.Foo` | `require('foo')` or `import foo from 'foo'` |

Node.js uses the **V8 JavaScript engine** (the same one in Chrome) but adds APIs for file system access, networking, and process management that browsers do not have.

### 3.2 npm: The Node Package Manager

npm is to Node.js what Maven is to Java, or pip is to Python, or apt is to Debian Linux. It manages external libraries ("packages") for your project.

**Comparison table:**

| Action | Maven | pip | npm |
|--------|-------|-----|-----|
| Declare dependencies | `pom.xml` | `requirements.txt` | `package.json` |
| Install all deps | `mvn install` | `pip install -r requirements.txt` | `npm install` |
| Install exact locked versions | (handled by Maven) | `pip install -r requirements.txt` (with hashes) | `npm ci` |
| Add a new dependency | Edit `pom.xml` | `pip install foo` | `npm install foo` |
| Run a script | `mvn exec:java` | `python script.py` | `npm run scriptname` |
| Publish a package | `mvn deploy` | `pip publish` | `npm publish` |

**Key npm concepts:**

- `package.json` — The manifest. Declares project name, version, scripts, and dependencies.
- `package-lock.json` — The lock file. Records the exact version tree of every dependency (and dependency of dependencies) that was installed. Commit this to source control.
- `node_modules/` — Where installed packages go. Never commit this directory. It is like your Maven local repository, but inside the project.
- `npm install` — Reads `package.json`, resolves dependencies, writes `package-lock.json`, downloads packages.
- `npm ci` — Reads `package-lock.json` exactly, installs what is locked. Faster and deterministic. Use this in CI.

**The two types of dependencies in `package.json`:**

```json
{
  "dependencies": {
    "playwright": "1.59.0"
  },
  "devDependencies": {
    "@playwright/test": "1.59.0",
    "@types/node": "^25.2.1"
  }
}
```

- `dependencies` — Required to run the program in production. When someone installs `@playwright/cli` from npm, these are installed alongside it.
- `devDependencies` — Only needed during development/testing. Not installed when a user installs your package.

### 3.3 TypeScript: JavaScript with Types

TypeScript is a superset of JavaScript that adds static type checking. TypeScript files have the `.ts` extension. Before running, they must be compiled to JavaScript (`.js`) by the TypeScript compiler (`tsc`).

**Mental model for C++ / Java developers:**

| Concept | TypeScript | Java |
|---------|------------|------|
| Static typing | Yes (optional, but present) | Yes (mandatory) |
| Type annotations | `let x: number = 5` | `int x = 5` |
| Compilation | `tsc file.ts` -> `file.js` | `javac File.java` -> `File.class` |
| Interfaces | `interface Foo { bar: string }` | `interface Foo { String bar(); }` |
| Generics | `Array<string>` | `List<String>` |
| Runtime | Node.js runs the compiled `.js` | JVM runs the `.class` |

In this project:
- `playwright.config.ts` — TypeScript config file for the test runner
- `tests/integration.spec.ts` — TypeScript test file
- The test runner (`@playwright/test`) compiles these `.ts` files on-the-fly, so you do not need to manually run `tsc`

### 3.4 Playwright: Browser Automation

Playwright is Microsoft's open-source library for automating web browsers programmatically. Think of it as a programmatic version of a human operating a browser.

Playwright can:
- Open browser windows and navigate to URLs
- Click buttons, fill forms, submit data
- Read page content and extract data
- Take screenshots and generate PDFs
- Intercept and mock network requests
- Run JavaScript inside the browser

`playwright-cli` wraps these capabilities behind a simple CLI interface so that you do not need to write TypeScript code—you just issue short commands.

**The architecture:**

```
You type:  playwright-cli click e3
           |
           v
playwright-cli.js  (this repo's entry point)
           |
           v
playwright/lib/cli/client/program  (inside node_modules/playwright)
           |
           v
Playwright library code
           |
           v
Chromium/Firefox/WebKit browser process
```

### 3.5 How CLI Tools Work in Node.js

When you install a CLI tool globally via npm, two things happen:

1. The package code goes into a global `node_modules` directory
2. A wrapper script is created in a directory on your `PATH` (e.g., `/usr/local/bin/playwright-cli`)

The `package.json` `bin` field declares which files become executable commands:

```json
{
  "bin": {
    "playwright-cli": "playwright-cli.js"
  }
}
```

This tells npm: "When this package is installed, create a command called `playwright-cli` that runs `playwright-cli.js`."

The first line of `playwright-cli.js` is a **shebang**:

```javascript
#!/usr/bin/env node
```

A shebang tells the operating system which interpreter to use to run this file. `/usr/bin/env node` means "find `node` in the PATH and use it." On Windows, npm generates a `.cmd` wrapper that achieves the same effect.

When you type `playwright-cli open`, the OS:
1. Finds the `playwright-cli` script on your PATH
2. Sees the shebang and invokes `node`
3. Node runs `playwright-cli.js`
4. `playwright-cli.js` calls `require('playwright/lib/cli/client/program')` which runs the actual CLI logic

---

## 4. Setting Up Your Development Environment

### Step 1: Clone the Repository

```bash
git clone https://github.com/microsoft/playwright-cli.git
cd playwright-cli
```

Or if you are working from a local copy:

```bash
cd path/to/playwright-cli-main
```

### Step 2: Install Dependencies

```bash
npm ci
```

This command reads `package-lock.json` and installs the exact locked versions of all dependencies. The result is a `node_modules/` directory containing:

- `playwright` — the browser automation library (also includes browser binaries)
- `@playwright/test` — the test framework
- `minimist` — a library for parsing CLI arguments
- `@types/node` — TypeScript type definitions for Node.js built-ins

**Why `npm ci` instead of `npm install`?**

`npm install` recalculates the dependency tree and may update `package-lock.json`. `npm ci` is strict: it uses exactly what is in the lock file, deletes `node_modules/` first, and fails if the lock file is out of sync. This makes it reproducible and is what CI systems use.

**How long does it take?**

The first install downloads browser binaries (Chromium, Firefox, WebKit) as part of the `playwright` package's post-install script. This can take 2–5 minutes on a slow connection. Subsequent installs are faster because npm caches packages.

### Step 3: Verify the Setup

```bash
# Verify Node.js version (must be 18+)
node --version

# Verify the CLI entry point works
node playwright-cli.js --help

# Run the tests
npm test
```

If `npm test` passes, you are set up correctly.

### Step 4: (Optional) Install Globally for Manual Testing

```bash
npm install -g .
playwright-cli --help
```

This installs your local checkout as a global command. Useful for testing CLI behavior manually. To uninstall:

```bash
npm uninstall -g @playwright/cli
```

### Troubleshooting Setup

**"Cannot find module 'playwright/lib/cli/client/program'"**

This is the most common error when working from a repo clone. It means `npm ci` has not been
run yet. The `playwright-cli.js` entry point requires the `playwright` package in `node_modules/`:

```
Error: Cannot find module 'playwright/lib/cli/client/program'
Require stack:
- C:\Users\simon\Downloads\playwright-cli-main\playwright-cli.js
```

**Fix:** Run `npm ci` from the repo root. This installs the exact pinned `playwright` version
and its browser binaries.

> **Note for Claude Code users:** If you start Claude Code from inside the repo directory, it
> may run `node playwright-cli.js` (the local entry point) rather than the globally installed
> `playwright-cli` command. If you see this error, Claude Code will typically detect it and
> run `npm ci` automatically — but it's faster to run it once upfront.

**"node: command not found"**
Node.js is not installed or not on your PATH. Re-install Node.js and open a new terminal.

**"npm ci" fails with "missing: playwright"**
The `package-lock.json` may be out of sync. Run `npm install` once to regenerate it, then commit the result.

**Tests fail with "browser not found"**
Playwright installs browser binaries automatically, but on some systems the post-install hook fails silently. Run:
```bash
node node_modules/.bin/playwright install
```

### In Claude Code

```
> Set up the development environment and verify everything is working

> The browser binaries are missing — fix it and run the tests

> Clone the repo, install dependencies, and run the tests

> What version of Node.js do I need for this project?
```

---

## Using Claude Code for Development

Every task in this guide — running tests, rolling dependencies, debugging failures, writing new
tests, committing code — can be done by asking [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
in natural language. Claude Code is Anthropic's AI coding agent for the terminal. When started in this
repository, it reads `CLAUDE.md` and the dev skills in `.claude/skills/dev/` to understand the project's
architecture, conventions, and workflows.

### Why use Claude Code for development?

Instead of memorizing commands and file locations, you describe the task:

```
Manual                                     Claude Code
──────────────────────────────             ─────────────────────────────────────
vim package.json                           "Roll the Playwright dependency to
npm install                                 the latest version and run the tests"
node scripts/update.js
node playwright-cli.js --help
npm test
git checkout -b roll_1600
git add package.json package-lock.json
 skills/ README.md
git commit -m "chore: roll Playwright
 to 1.60.0"
```

Claude Code knows the project structure, the correct file to edit, the right commands to run,
and the commit message conventions — because it reads `CLAUDE.md` and the dev skills.

### Setup

**Step 1 — Install Claude Code**

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

On first run, Claude Code prompts you to authenticate. See
[Claude Code getting started](https://docs.anthropic.com/en/docs/claude-code/getting-started).

**Step 2 — Start Claude Code in the repo directory**

```bash
cd playwright-cli
claude
```

Claude Code automatically reads:
- `CLAUDE.md` — project overview, architecture summary, key conventions
- `.claude/skills/dev/SKILL.md` — development workflow triggers
- `.claude/skills/dev/roll.md` — step-by-step dependency rolling instructions

No additional configuration is needed.

**Step 3 — Verify**

```
> What is this project and how do I run the tests?
```

Claude Code should describe the thin-wrapper architecture and run `npm test`.

### What Claude Code can do in this repo

| Task | Example prompt |
|---|---|
| Run tests | "Run the tests" |
| Roll dependency | "Roll the Playwright dependency to the latest version" |
| Write a new test | "Add an integration test that verifies the screenshot command works" |
| Debug a failure | "The open command test is failing — investigate and fix it" |
| Understand code | "Explain how the runCli helper works in the test file" |
| Git workflow | "Create a branch, commit my changes, and push" |
| Update docs | "Update the README to reflect the new commands in SKILL.md" |

### Important: tool disambiguation

If Claude Code has multiple browser tools available (MCP extensions, etc.), it may not
automatically choose playwright-cli for browser tasks. The `CLAUDE.md` in this repo includes
a directive that tells Claude Code to prefer playwright-cli. If you are working in a different
project directory, either mention "playwright-cli" in your prompt or add a similar directive
to that project's `CLAUDE.md`.

### How it works

```
You type:                     Claude Code:                    Shell:
───────────────               ─────────────────               ──────────────────
"Roll Playwright to     ───>  Reads CLAUDE.md & roll.md ───>  Edits package.json
 latest and test"             Plans the full sequence          npm install
                              Executes each step               node scripts/update.js
                              Reads output & adapts            npm test
                              Reports results                  git checkout -b ...
```

---

## 5. Project Structure Deep Dive

Here is every file and directory in the repository, explained:

```
playwright-cli-main/
├── playwright-cli.js          <- CLI entry point
├── package.json               <- Project manifest and dependencies
├── package-lock.json          <- Dependency lock file (committed)
├── playwright.config.ts       <- Test runner configuration
├── scripts/
│   └── update.js              <- Dependency update automation script
├── tests/
│   └── integration.spec.ts    <- End-to-end integration tests
├── skills/
│   └── playwright-cli/
│       ├── SKILL.md           <- Main skill definition for AI agents
│       └── references/        <- Detailed reference guides (7 files)
│           ├── request-mocking.md
│           ├── running-code.md
│           ├── session-management.md
│           ├── storage-state.md
│           ├── test-generation.md
│           ├── tracing.md
│           └── video-recording.md
├── .claude/
│   └── skills/
│       └── dev/
│           ├── SKILL.md       <- Dev workflow skill for AI agents
│           └── roll.md        <- How to roll Playwright versions
├── .claude-plugin/
│   ├── plugin.json            <- Claude plugin metadata
│   └── marketplace.json       <- Claude plugin marketplace config
├── .github/
│   └── workflows/
│       ├── ci.yml             <- GitHub Actions CI pipeline
│       └── publish.yml        <- GitHub Actions npm publish pipeline
├── .gitignore                 <- Files Git should not track
├── .npmignore                 <- Files to exclude from npm publish
├── CONTRIBUTING.md            <- How to contribute (points to Playwright monorepo)
├── README.md                  <- User-facing documentation
├── SECURITY.md                <- Security reporting policy
└── LICENSE                    <- Apache-2.0 license
```

### File Details

#### `playwright-cli.js`

This is the entire entry point of the CLI. It is exactly two meaningful lines:

```javascript
#!/usr/bin/env node
require('playwright/lib/cli/client/program');
```

The shebang makes it executable directly. The `require` hands off execution to the Playwright package. There is nothing else here because all logic lives in the `playwright` npm package (which resides in the Playwright monorepo).

#### `package.json`

The npm manifest. Key fields:

```json
{
  "name": "@playwright/cli",          // The npm package name (scoped to @playwright org)
  "version": "0.1.1",                 // Current version
  "engines": { "node": ">=18" },      // Minimum Node.js version
  "bin": {
    "playwright-cli": "playwright-cli.js"  // Creates the "playwright-cli" command
  },
  "dependencies": {
    "playwright": "1.59.0-alpha-...", // The actual browser automation library
    "minimist": "^1.2.5"             // Parses command-line arguments
  },
  "devDependencies": {
    "@playwright/test": "1.59.0-alpha-...",  // Test framework (not shipped to users)
    "@types/node": "^25.2.1"                 // TypeScript types for Node.js built-ins
  },
  "scripts": {
    "test": "playwright test"          // "npm test" runs this command
  }
}
```

The `@playwright/` prefix in the package name is an **npm scope**. It groups related packages under one organization on npmjs.com.

#### `package-lock.json`

This file is automatically generated by npm and records the full, resolved dependency tree. It looks like:

```json
{
  "lockfileVersion": 3,
  "packages": {
    "node_modules/playwright": {
      "version": "1.59.0-alpha-...",
      "resolved": "https://registry.npmjs.org/playwright/-/playwright-...",
      "integrity": "sha512-..."
    }
  }
}
```

Every field is recorded: exact version, download URL, and a cryptographic hash to verify integrity. This makes installs 100% reproducible. Always commit `package-lock.json`. Never manually edit it.

#### `playwright.config.ts`

Configuration for the `@playwright/test` test runner:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',         // Look for test files in the ./tests directory
  fullyParallel: true,        // Run all tests concurrently (not sequentially)
  forbidOnly: !!process.env.CI,  // Fail if any test has .only() in CI
  workers: process.env.CI ? 2 : undefined,  // Limit to 2 workers in CI
  reporter: 'list',           // Use the simple list output format
});
```

`fullyParallel: true` means tests run in parallel. `forbidOnly` prevents accidentally committing a test with `.only()` (which would skip all other tests in CI).

#### `scripts/update.js`

A Node.js script that automates the process of rolling to a new Playwright version. See section 9 for a detailed walkthrough.

#### `tests/integration.spec.ts`

The integration tests. See section 7 for a detailed explanation.

#### `skills/playwright-cli/SKILL.md`

A structured Markdown file that AI coding agents (Claude Code, GitHub Copilot) read to understand how to use the CLI. See section 8.

#### `.claude/skills/dev/SKILL.md` and `roll.md`

Skills specifically for developers of this repository (as opposed to users of the CLI). These guide AI agents through repository maintenance tasks like rolling the Playwright dependency.

#### `.claude-plugin/plugin.json` and `marketplace.json`

Metadata for the Claude plugin system. These tell Claude's plugin marketplace how to display and install the playwright-cli skill.

#### `.github/workflows/ci.yml` and `publish.yml`

GitHub Actions workflow files. These define automated pipelines that run on GitHub's servers. See section 10.

#### `.npmignore`

Lists files that should **not** be included when the package is published to npm. Similar to `.gitignore` but for npm. For example, test files and CI configs do not need to be shipped to end users.

---

## 6. How the Code Works

Let's trace exactly what happens when a user runs:

```
playwright-cli open https://example.com
```

### Step 1: Shell Finds the Executable

The OS looks up `playwright-cli` on the `PATH`. It finds a script (on Unix) or a `.cmd` file (on Windows) that was created by npm during installation.

On Unix, that script looks roughly like:

```bash
#!/bin/sh
exec node "/usr/local/lib/node_modules/@playwright/cli/playwright-cli.js" "$@"
```

It calls `node` with the path to `playwright-cli.js`, passing all arguments through (`"$@"`).

### Step 2: Node.js Loads `playwright-cli.js`

Node.js reads and executes:

```javascript
#!/usr/bin/env node
require('playwright/lib/cli/client/program');
```

`require()` is Node.js's mechanism for loading modules. It finds the `playwright` package in `node_modules/`, locates `lib/cli/client/program.js` inside it, and executes that file.

### Step 3: Playwright's CLI Program Runs

Inside `node_modules/playwright/lib/cli/client/program.js`, Playwright has a full CLI implementation using Node.js's `commander` or similar library. This code:

1. Parses the command-line arguments (`open`, `https://example.com`)
2. Identifies the subcommand (`open`)
3. Executes the corresponding action (launches a browser, navigates to the URL)

The `minimist` package in this repo's dependencies is available for argument parsing, but the actual heavy lifting—the browser control—is all inside the `playwright` package.

### Step 4: Output

Playwright's code launches a Chromium browser process (headless by default), navigates to the URL, takes a snapshot of the page's accessibility tree, and prints the snapshot to stdout:

```
### Page
- Page URL: https://example.com/
- Page Title: Example Domain
### Snapshot
[Snapshot](.playwright-cli/page-2026-02-14T19-22-42-679Z.yml)
```

The snapshot references a YAML file written to disk. In addition to the snapshot, each command
may produce up to **three output files** in the `.playwright-cli/` directory:

| File | Pattern | Purpose |
|------|---------|---------|
| Snapshot | `page-<timestamp>.yml` | Accessibility tree with element refs (`e1`, `e2`, ...) |
| Screenshot | `page-<timestamp>.png` | Visual capture of the viewport (produced by `screenshot` command) |
| Console log | `console-<timestamp>.log` | Browser console messages — errors, warnings, and `console.log()` output |

The `.playwright-cli/` directory is created automatically in the current working directory. These
files accumulate over time; for tests, each test gets its own output directory via the
`PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST` environment variable (see [Section 7](#7-understanding-the-test-infrastructure)).

### The Daemon Pattern

An important design detail: the browser does not close after each command. Instead, `playwright-cli` uses a **daemon process**. When you run `playwright-cli open`, a background daemon starts and keeps the browser alive. Subsequent commands (`click`, `type`, `screenshot`) communicate with that daemon via a local socket. This is why state persists between commands.

The daemon exits when you run `playwright-cli close` or `playwright-cli close-all`.

---

## 7. Understanding the Test Infrastructure

### What Is `@playwright/test`?

`@playwright/test` is Playwright's own test runner—a full-featured testing framework similar to JUnit (Java), pytest (Python), or Google Test (C++). Despite having "Playwright" in the name, it is a general-purpose test runner. In this repo, we use it not to test browser interactions, but to test the CLI as a black-box process.

**Comparison:**

| Concept | JUnit | pytest | `@playwright/test` |
|---------|-------|--------|--------------------|
| Test function | `@Test void testFoo()` | `def test_foo():` | `test('foo', async () => {...})` |
| Assertion | `assertEquals(a, b)` | `assert a == b` | `expect(a).toEqual(b)` |
| Test file | `FooTest.java` | `test_foo.py` | `foo.spec.ts` |
| Run all tests | `mvn test` | `pytest` | `npx playwright test` |
| Config file | `pom.xml` plugins | `pytest.ini` / `pyproject.toml` | `playwright.config.ts` |

### How `playwright.config.ts` Works

The config file is loaded by `@playwright/test` before running tests. Each option controls test behavior:

```typescript
export default defineConfig({
  testDir: './tests',
  // Tells the runner to look for *.spec.ts files inside ./tests/
  // Pattern: files matching **/*.spec.{ts,js}

  fullyParallel: true,
  // All tests run concurrently. Opposite: sequential (one at a time).

  forbidOnly: !!process.env.CI,
  // In CI environments (where process.env.CI is set), fail the suite
  // if any test uses test.only(). This prevents accidentally running
  // a subset of tests and shipping broken code.
  // !! converts a string to boolean.

  workers: process.env.CI ? 2 : undefined,
  // Limit to 2 worker processes in CI (conservative, avoids resource issues).
  // undefined means "auto-detect based on CPU count" locally.

  reporter: 'list',
  // Output format. 'list' prints each test result as it completes.
  // Other options: 'dot', 'html' (generates an HTML report), 'json'.
});
```

### How the `runCli` Helper Works

The test file defines a helper function that runs the CLI as a child process and captures its output:

```typescript
async function runCli(...args: string[]): Promise<CliResult> {
  const cliPath = path.join(__dirname, '../playwright-cli.js');
  // __dirname is the directory of the current file (tests/)
  // So cliPath = /path/to/repo/playwright-cli.js

  return new Promise<CliResult>((resolve, reject) => {
    let stdout = '';
    let stderr = '';

    const childProcess = spawn(process.execPath, [cliPath, ...args], {
      // process.execPath is the path to the current `node` binary
      // e.g., /usr/local/bin/node
      // This spawns: node /path/to/playwright-cli.js ...args

      env: {
        ...process.env,  // inherit all current environment variables
        PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST: test.info().outputPath(),
        // Override this one: tell the CLI to write files into the test's
        // output directory (e.g., test-results/integration-open-data-URL/)
      },
      cwd: test.info().outputPath(),
      // Run with working directory set to the test's output directory.
      // This isolates test artifacts.
    });

    // Accumulate stdout chunks
    childProcess.stdout?.on('data', (data) => {
      stdout += data.toString();
    });

    // Accumulate stderr chunks
    childProcess.stderr?.on('data', (data) => {
      stderr += data.toString();
    });

    // When the process exits, resolve the Promise with results
    childProcess.on('close', (code) => {
      resolve({
        output: stdout.trim(),
        error: stderr.trim(),
        exitCode: code,
      });
    });

    childProcess.on('error', reject);
    // Reject (throw) if the process couldn't be spawned at all
  });
}
```

**Key concepts:**
- `spawn` — Creates a child process. Similar to `Runtime.exec()` in Java or `subprocess.Popen` in Python.
- `Promise` — JavaScript's mechanism for asynchronous operations. The `async/await` syntax makes it look sequential. See: [MDN Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- `stdout` / `stderr` — The process's output streams. We listen for `data` events and concatenate chunks.

### The Current Test: 'open data URL'

```typescript
test('open data URL', async ({}) => {
  // Test that we can open a data: URL (inline HTML, no network needed)
  expect(await runCli('open', 'data:text/html,hello', '--persistent')).toEqual(
    expect.objectContaining({
      output: expect.stringContaining('hello'),  // stdout must contain 'hello'
      exitCode: 0,                               // process must exit cleanly
    })
  );

  // Then test that delete-data cleans up the persistent profile
  expect(await runCli('delete-data')).toEqual(
    expect.objectContaining({
      output: expect.stringContaining('Deleted user data for'),
      exitCode: 0,
    })
  );
});
```

Using a `data:` URL means the test does not need network access—the HTML is embedded in the URL itself. `data:text/html,hello` is a complete HTML page containing just the text "hello". This makes the test fast and reliable in any environment.

The `--persistent` flag is tested because persistent mode creates a disk-based profile, which `delete-data` then removes. This exercises both the open and cleanup paths.

### How to Run Tests

```bash
# Run all tests
npm test

# Run tests and see browser (headed mode)
npm test -- --headed

# Run a specific test file
npm test -- tests/integration.spec.ts

# Run tests matching a name pattern
npm test -- --grep "open data URL"

# Run tests with verbose output
npm test -- --reporter=verbose

# Run tests and generate an HTML report
npm test -- --reporter=html
# Then open playwright-report/index.html in your browser
```

The `npm test` script runs `playwright test` (from `node_modules/.bin/playwright`). The `--` separator passes additional arguments through to the `playwright` command.

### How to Write New Tests

Here is a template for a new integration test:

```typescript
import path from 'path';
import { spawn } from 'child_process';
import { test, expect } from '@playwright/test';

// Re-use the runCli helper (or copy it into a shared file)
type CliResult = {
  output: string;
  error: string;
  exitCode: number | null;
};

async function runCli(...args: string[]): Promise<CliResult> {
  const cliPath = path.join(__dirname, '../playwright-cli.js');
  return new Promise<CliResult>((resolve, reject) => {
    let stdout = '';
    let stderr = '';
    const childProcess = spawn(process.execPath, [cliPath, ...args], {
      env: {
        ...process.env,
        PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST: test.info().outputPath(),
      },
      cwd: test.info().outputPath(),
    });
    childProcess.stdout?.on('data', d => stdout += d.toString());
    childProcess.stderr?.on('data', d => stderr += d.toString());
    childProcess.on('close', code => resolve({ output: stdout.trim(), error: stderr.trim(), exitCode: code }));
    childProcess.on('error', reject);
  });
}

// Your new test
test('my new feature', async ({}) => {
  // Arrange: set up any preconditions

  // Act: call the CLI
  const result = await runCli('some-command', '--some-flag');

  // Assert: check the result
  expect(result.exitCode).toBe(0);
  expect(result.output).toContain('expected output');
});

// Test with multiple steps
test('multi-step workflow', async ({}) => {
  // Open a browser
  const openResult = await runCli('open', 'data:text/html,<h1>Test</h1>', '--persistent');
  expect(openResult.exitCode).toBe(0);

  // Navigate to another page
  const gotoResult = await runCli('goto', 'data:text/html,<p>Page 2</p>');
  expect(gotoResult.exitCode).toBe(0);
  expect(gotoResult.output).toContain('Page 2');

  // Clean up
  const closeResult = await runCli('close');
  expect(closeResult.exitCode).toBe(0);

  await runCli('delete-data');
});

// Test that an invalid command fails correctly
test('invalid command exits with error', async ({}) => {
  const result = await runCli('not-a-real-command');
  expect(result.exitCode).not.toBe(0);
});
```

**Test naming conventions:**
- Use descriptive names that read as sentences: `'open data URL'`, `'close all sessions'`
- Group related tests in the same file
- Each test should be independent—do not rely on state from a previous test

### How to Debug Failing Tests

**1. Run with increased verbosity:**

```bash
npm test -- --reporter=verbose
```

**2. Look at the test output directory:**

After a test run, `@playwright/test` saves artifacts to `test-results/`. Each test gets its own directory:

```
test-results/
└── integration-open-data-URL/
    └── (any files created by the CLI during the test)
```

**3. Add console.log to understand what is happening:**

```typescript
test('debugging', async ({}) => {
  const result = await runCli('open', 'https://example.com', '--persistent');
  console.log('stdout:', result.output);
  console.log('stderr:', result.error);
  console.log('exit code:', result.exitCode);
  expect(result.exitCode).toBe(0);
});
```

**4. Run a single test in isolation:**

```bash
npm test -- --grep "open data URL"
```

**5. Check if the CLI itself works outside tests:**

```bash
node playwright-cli.js --help
node playwright-cli.js open data:text/html,hello --persistent
```

### In Claude Code

```
> Run the integration tests and show me the results

> Add a new integration test that verifies the --help flag prints usage information

> The "open data URL" test is failing. Debug it and tell me what's wrong.

> Generate an HTML test report and show me where the report was saved
```

---

## 8. The Skills System

### What Are Skills?

"Skills" are structured Markdown files that AI coding agents (like Claude Code or GitHub Copilot) read to understand how to operate the CLI. Think of them as machine-readable API documentation.

When a user tells their AI agent "use playwright-cli to screenshot this page", the agent does not know what commands are available or how they work. The skill file provides that context concisely.

The key difference from a regular README:
- A README is written for humans—narrative, explanation-heavy
- A SKILL.md is written for AI agents—structured, command-focused, minimal prose

### How SKILL.md Files Are Structured

Every skill file begins with YAML front matter (metadata):

```yaml
---
name: playwright-cli
description: Automates browser interactions for web testing, form filling, screenshots, and data extraction. Use when the user needs to navigate websites, interact with web pages, fill forms, take screenshots, test web applications, or extract information from web pages.
allowed-tools: Bash(playwright-cli:*)
---
```

- `name` — Identifier for this skill
- `description` — When should an agent use this skill? The agent reads this to decide if the skill is relevant.
- `allowed-tools` — Declares which tool calls this skill permits the agent to make (security boundary)

After the front matter comes the content—command references, examples, and explanations:

```markdown
## Quick start

```bash
playwright-cli open
playwright-cli goto https://playwright.dev
playwright-cli click e15
```
```

### The Two Skill Locations

This repo has two skill directories:

**`skills/playwright-cli/`** — For users of the CLI:
- `SKILL.md` — Main reference (commands, examples, patterns)
- `references/*.md` — Deep-dive guides for specific tasks (request mocking, video recording, etc.)

These are what gets installed when a user runs `playwright-cli install --skills`.

**`.claude/skills/dev/`** — For developers of this repository:
- `SKILL.md` — Links to maintenance skills
- `roll.md` — Step-by-step instructions for rolling the Playwright dependency

These are available to AI agents working on the repository itself (development mode).

### How Reference Guides Work

The `skills/playwright-cli/references/` directory contains 7 in-depth guides:

| File | Topic |
|------|-------|
| `request-mocking.md` | Intercepting and mocking network requests |
| `running-code.md` | Executing arbitrary Playwright code |
| `session-management.md` | Managing multiple browser sessions |
| `storage-state.md` | Working with cookies and localStorage |
| `test-generation.md` | Generating Playwright test files |
| `tracing.md` | Recording execution traces |
| `video-recording.md` | Capturing video of browser sessions |

The main `SKILL.md` links to these files:

```markdown
## Specific tasks

* **Request mocking** [references/request-mocking.md](references/request-mocking.md)
* **Test generation** [references/test-generation.md](references/test-generation.md)
```

An agent reads the main skill first and loads specific references only when needed for the task. This is the token-efficiency design—agents avoid loading context they do not need.

### How Skills Get Installed

When a user installs `@playwright/cli` and runs:

```bash
playwright-cli install --skills
```

The Playwright library writes skill files to:
- `.claude/skills/playwright-cli/` (for Claude Code)
- Other agent-specific locations depending on what agents are detected

The `scripts/update.js` script is the developer-side workflow for keeping the skills in this repo in sync with what Playwright generates. See section 9.

---

## 9. Dependency Management

### The Relationship Between Versions

This repo pins **exact versions** of `playwright` and `@playwright/test`:

```json
{
  "dependencies": {
    "playwright": "1.59.0-alpha-1771104257000"
  },
  "devDependencies": {
    "@playwright/test": "1.59.0-alpha-1771104257000"
  }
}
```

Both versions must always match. They are built together in the Playwright monorepo and released simultaneously.

The `alpha` tag indicates pre-release builds. The long number is a Unix timestamp, which uniquely identifies the build.

### How to Update the Playwright Version (Rolling Dependencies)

This process is sometimes called "rolling" the dependency. There is a dedicated skills document at `.claude/skills/dev/roll.md`. Here it is explained in full detail:

**Step 1: Determine the Target Version**

Find the latest Playwright version:

```bash
npm show playwright versions --json | tail -20
```

Or check [https://www.npmjs.com/package/playwright?activeTab=versions](https://www.npmjs.com/package/playwright?activeTab=versions)

**Step 2: Update `package.json`**

Open `package.json` and change both version strings:

```json
{
  "dependencies": {
    "playwright": "1.60.0"    // <- new version
  },
  "devDependencies": {
    "@playwright/test": "1.60.0"  // <- same new version
  }
}
```

Both must be identical.

**Step 3: Regenerate the Lock File**

```bash
npm install
```

This recalculates the dependency tree, downloads the new versions, and updates `package-lock.json`. (Use `npm install` here, not `npm ci`, because you are intentionally changing the lock file.)

**Step 4: Run the Update Script**

```bash
node scripts/update.js
```

This script:
1. Runs `node playwright-cli.js install --skills` — tells the new Playwright version to generate updated skill files, which it writes to `.claude/skills/playwright-cli/`
2. Copies those generated files to `skills/playwright-cli/` — replacing the old skills with the new ones
3. Deletes the `.claude/skills/playwright-cli/` directory — cleans up the temporary generated location

**Step 5: Update README.md**

Compare `skills/playwright-cli/SKILL.md` (updated by the script) with `README.md` (must be updated manually). If new commands were added or old ones changed, update the README's command tables to match.

**Step 6: Verify**

```bash
node playwright-cli.js --help
```

Check that the help output looks correct and does not throw errors.

**Step 7: Run Tests**

```bash
npm test
```

All tests must pass.

**Step 8: Commit**

```bash
git checkout -b roll_1600    # branch name: roll_<version without dots>
git add package.json package-lock.json skills/ README.md
git commit -m "chore: roll Playwright to 1.60.0"
```

### The Update Script Explained Line by Line

```javascript
const { execSync } = require('child_process');
// execSync runs a shell command synchronously (blocks until done)
// child_process is a built-in Node.js module for spawning subprocesses

const fs = require('fs/promises');
// fs/promises is the async file system API
// Alternative to the callback-based fs module

const path = require('path');
// path is a built-in module for manipulating file paths cross-platform
// path.join() handles Windows backslashes vs Unix forward slashes

const rootDir = path.resolve(__dirname, '..');
// __dirname = directory of scripts/update.js = /repo/scripts
// path.resolve(__dirname, '..') = /repo (go up one level)
// rootDir is the absolute path to the repository root

const skillsDir = path.join(rootDir, 'skills');
// skillsDir = /repo/skills

function run(command, options = {}) {
  console.log(`Running: ${command}`);
  execSync(command, { stdio: 'inherit', cwd: rootDir, ...options });
  // stdio: 'inherit' means the child process's output goes to this process's terminal
  // cwd: rootDir means the command runs from the repo root directory
}

async function main() {
  // Step 1: Generate new skills by running the CLI's install command
  run('node playwright-cli.js install --skills');
  // This tells Playwright to regenerate skill files.
  // Output goes to: .claude/skills/playwright-cli/

  const generatedSkillsDir = path.join(rootDir, '.claude', 'skills', 'playwright-cli');
  const targetSkillsDir = path.join(skillsDir, 'playwright-cli');
  // generatedSkillsDir = /repo/.claude/skills/playwright-cli  (temp output)
  // targetSkillsDir    = /repo/skills/playwright-cli          (permanent location)

  try {
    await fs.access(generatedSkillsDir);
    // fs.access() throws if the path doesn't exist.
    // This checks that the install command actually generated files.

    await fs.rm(targetSkillsDir, { recursive: true, force: true });
    // Delete the old skills directory.
    // recursive: true = delete directory and all contents
    // force: true = don't error if the directory doesn't exist

    await fs.cp(generatedSkillsDir, targetSkillsDir, { recursive: true });
    // Copy the newly generated skills to the permanent location.

    await fs.rm(generatedSkillsDir, { recursive: true });
    // Delete the temporary generated directory (cleanup).

  } catch {
    console.warn('Warning: Generated skills directory not found at', generatedSkillsDir);
    // If the generated directory doesn't exist, warn but don't crash.
    // This might happen if the install command failed silently.
  }
}

main().catch(err => {
  console.error('Error:', err);
  process.exit(1);
  // If anything throws, print the error and exit with code 1 (failure).
  // npm and CI systems treat exit code 1 as a failure.
});
```

### In Claude Code

```
> Roll the Playwright dependency to the latest version

> What version of Playwright is currently pinned in package.json?

> Update both playwright and @playwright/test to version 1.60.0, regenerate
  the skills, verify the CLI works, run the tests, and commit on a new branch

> Explain what scripts/update.js does step by step
```

---

## 10. CI/CD Pipeline

### What Is GitHub Actions?

GitHub Actions is a hosted CI/CD (Continuous Integration / Continuous Deployment) service built into GitHub. You define workflows in YAML files under `.github/workflows/`. GitHub runs these workflows on its servers automatically when triggered by events (push, pull request, release, etc.).

**Comparison to other CI systems:**

| Concept | Jenkins | GitHub Actions |
|---------|---------|----------------|
| Workflow file | `Jenkinsfile` | `.github/workflows/foo.yml` |
| Runner | Build agent | `runs-on: ubuntu-latest` |
| Trigger | Build triggers | `on: push:` |
| Steps | Pipeline stages | `steps:` |
| Artifacts | Archive artifacts | `actions/upload-artifact@v4` |

### `ci.yml`: The Test Pipeline

```yaml
name: CI            # Human-readable name shown in GitHub UI

on:                 # Triggers
  push:
    branches: [ main ]        # Run on every push to main branch
  pull_request:
    branches: [ main ]        # Run on every PR targeting main branch
```

This means CI runs automatically whenever:
1. Someone pushes commits directly to `main`
2. Someone opens or updates a pull request to `main`

```yaml
jobs:
  test:
    strategy:
      fail-fast: false
      # fail-fast: false means if Ubuntu tests fail, macOS and Windows still run.
      # Default (true) would cancel other jobs immediately on first failure.

      matrix:
        os: [ubuntu-latest, macos-15, windows-latest]
        # Matrix creates 3 parallel jobs, one for each OS.
        # This catches OS-specific bugs (path separators, line endings, etc.)

    runs-on: ${{ matrix.os }}
    # Each job runs on the OS from the matrix.
    # ${{ ... }} is GitHub Actions expression syntax.
```

```yaml
    steps:
    - uses: actions/checkout@v4
    # Checks out the repository code.
    # "actions/checkout" is a reusable action from GitHub's official library.
    # @v4 is the version tag.

    - name: Use Node.js 20
      uses: actions/setup-node@v4
      with:
        node-version: '20'    # Install Node.js version 20 on the runner
        cache: 'npm'          # Cache the npm package cache between runs (faster)

    - name: Install dependencies
      run: npm ci
      # Installs exact versions from package-lock.json.

    - name: Run tests
      run: npm run test
      # Runs "playwright test" (the test script in package.json).
```

**What happens if a test fails?**

If `npm run test` exits with a non-zero code, the step fails, the job fails, and GitHub marks the commit/PR with a red X. Contributors cannot merge a PR with failing CI (enforced by GitHub's branch protection rules).

### `publish.yml`: The Release Pipeline

```yaml
name: Publish
on:
  workflow_dispatch:
  # Can be triggered manually from the GitHub UI (useful for testing the pipeline)

  release:
    types: [published]
  # Triggers when a GitHub Release is published (not just created as draft)
```

```yaml
jobs:
  publish-npm:
    if: github.event_name == 'release'
    # Only run this job if triggered by a release event.
    # Prevents accidental publishing on workflow_dispatch without a release.

    runs-on: ubuntu-latest
    permissions:
      contents: read      # Read the repo (for checkout)
      id-token: write     # Required for OIDC authentication (see below)
```

```yaml
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-node@v5
        with:
          node-version: 20
          registry-url: https://registry.npmjs.org/
          # registry-url configures npm to use the public npm registry
          # and sets up the NPM_AUTH_TOKEN environment variable

      - run: npm install -g npm@latest
        # Upgrade npm to the latest version.
        # OIDC publishing requires npm 11.5.1+ (see comment in the file).

      - run: npm ci
        # Install dependencies (needed for the publish step).

      - run: npm publish
        # Publishes the package to npmjs.com.
        # Uses OIDC authentication (no API key needed—see below).
```

### How OIDC npm Publishing Works

Traditional npm publishing requires storing a secret API token in GitHub Secrets. OIDC (OpenID Connect) is a more secure alternative: GitHub proves to npm that the workflow is running inside an authorized GitHub Actions job, without any long-lived tokens.

How it works:
1. The workflow requests an ID token from GitHub's OIDC provider (`id-token: write` permission)
2. npm receives this token and verifies it with GitHub's OIDC server
3. npm allows the publish because the token proves it originates from the correct GitHub repository and workflow

This means no npm API token is stored as a GitHub Secret. If the repository is compromised, there is no token to steal.

Requirements:
- npm must be configured to trust the GitHub repository (set up on npmjs.com)
- npm version 11.5.1+ (which is why the workflow upgrades npm first)

### How to Trigger a Release

1. Update `version` in `package.json` (follow [semver](https://semver.org): `MAJOR.MINOR.PATCH`)
2. Commit and push to `main`
3. Create a GitHub Release on the repository page (GitHub UI -> Releases -> Draft a new release)
4. Tag the release (e.g., `v0.2.0`), write release notes, click "Publish release"
5. The `publish.yml` workflow starts automatically
6. After ~2 minutes, the new version appears on [npmjs.com/@playwright/cli](https://www.npmjs.com/package/@playwright/cli)

### In Claude Code

```
> Explain how the CI pipeline works in this repo

> What happens when I create a GitHub Release? Walk me through the publish flow.

> Check if there are any CI failures on the latest commit
```

---

## 11. How to Add New Features

### Understanding the Source Boundary

**Crucial**: The CLI's command implementations live in the **Playwright monorepo**, not here. To add a new CLI command (e.g., `playwright-cli my-new-command`), you must:

1. Work in [https://github.com/microsoft/playwright](https://github.com/microsoft/playwright)
2. Navigate to `packages/playwright/src/mcp/terminal/`
3. Implement the command there
4. Open a PR to the Playwright monorepo
5. Once it ships in a Playwright release, roll the dependency here

See `CONTRIBUTING.md` for the Playwright monorepo workflow.

### What You Can Add in THIS Repo

This repo owns:
- Integration tests (`tests/`)
- Skills and documentation (`skills/`, `.claude/skills/`)
- The update script (`scripts/update.js`)
- CI configuration (`.github/workflows/`)
- The package manifest (`package.json`)

### Adding New Integration Tests

1. Open `tests/integration.spec.ts`
2. Add a new `test(...)` block at the end
3. Follow the pattern of the existing test (use `runCli`, assert on output and exitCode)
4. Run `npm test` to verify your test passes

Example test to verify the `--help` flag works:

```typescript
test('--help prints usage', async ({}) => {
  const result = await runCli('--help');
  expect(result.exitCode).toBe(0);
  expect(result.output).toContain('playwright-cli');
});
```

If tests grow large, split them into multiple files. `@playwright/test` discovers all `*.spec.ts` files inside `testDir` automatically.

### Adding New Reference Guides

If a new feature is added to Playwright and warrants a reference guide:

1. Create a new file in `skills/playwright-cli/references/my-feature.md`
2. Follow the existing pattern: short intro, code examples, best practices
3. Add a link in `skills/playwright-cli/SKILL.md`:

```markdown
## Specific tasks

* **My new feature** [references/my-feature.md](references/my-feature.md)
```

4. Add the same link in `README.md` under the "Specific tasks" section
5. After rolling to the next Playwright version, `scripts/update.js` may overwrite these files if Playwright generates them. Check the diff carefully after running the script.

### Adding New Development Skills

To document a new maintenance task for developers:

1. Create a new file in `.claude/skills/dev/my-task.md`
2. Write the step-by-step procedure
3. Add a link in `.claude/skills/dev/SKILL.md`:

```markdown
# Development skills

* **My new task** [my-task.md](my-task.md)
```

### Updating the Package Version

```bash
# Edit package.json and change the "version" field
# Then commit:
git add package.json
git commit -m "chore: bump version to 0.2.0"
```

The version in `package.json` determines what `npm publish` uploads to npm.

### In Claude Code

```
> Add a new integration test that verifies the screenshot command creates
  a file and exits with code 0

> Create a new reference guide for a hypothetical "pdf-export" feature,
  following the pattern of existing reference guides

> Add a new dev skill document that describes how to run benchmarks

> Bump the package version to 0.2.0
```

---

## 12. How to Debug Issues

### Common Errors and Solutions

**Error: `Cannot find module 'playwright/lib/cli/client/program'`**

The `playwright` package is not installed. Run:
```bash
npm ci
```

**Error: `Error: Failed to launch chromium because executable doesn't exist`**

Browser binaries were not downloaded. Run:
```bash
node node_modules/.bin/playwright install
```

Or delete `node_modules` and reinstall:
```bash
rm -rf node_modules
npm ci
```

**Error: `npm ci` fails with `ENOENT: no such file or directory, open 'package-lock.json'`**

The lock file is missing. Run `npm install` once to generate it, then commit `package-lock.json`.

**Error: Tests pass locally but fail in CI**

Common causes:
1. **Browser binaries missing in CI** — The CI installs via `npm ci` which runs post-install hooks, but sometimes this fails on Linux. Add a step: `run: npx playwright install --with-deps`
2. **Timing issues** — CI machines are slower. The CLI might time out. Check if there is a `--timeout` option.
3. **Hardcoded paths** — If any test uses absolute paths, they will differ between machines. Always use `__dirname` relative paths.
4. **Platform differences** — Line endings (CRLF on Windows vs LF on Unix) can cause string matching to fail. Use `.trim()` on output.

**Error: `npm publish` fails with authentication error**

If publishing manually (not via CI), you need to be logged in:
```bash
npm login
npm publish
```

### Debugging CLI Commands

Run the CLI directly with Node.js for better error messages:

```bash
node playwright-cli.js open https://example.com --headed
```

The `--headed` flag makes the browser visible, which helps diagnose issues.

Add the `DEBUG` environment variable for verbose Playwright logging:

```bash
DEBUG=pw:api node playwright-cli.js open https://example.com
```

### Debugging Test Failures

**Strategy 1: Isolate the failing test**

```bash
npm test -- --grep "failing test name"
```

**Strategy 2: Add logging**

Temporarily add `console.log` in the test file to inspect values:

```typescript
const result = await runCli('some-command');
console.log('Full output:', JSON.stringify(result));
```

**Strategy 3: Check test artifacts**

After a run, look in `test-results/` for any output files the CLI created.

**Strategy 4: Run the CLI command manually**

If `runCli('open', 'data:text/html,hello', '--persistent')` fails, try:

```bash
node playwright-cli.js open data:text/html,hello --persistent
```

in a shell and observe what happens.

**Strategy 5: Generate an HTML report**

```bash
npm test -- --reporter=html
npx playwright show-report
```

This opens a rich interactive report in your browser showing test results, timings, and any captured output.

### Reading Error Messages

Node.js error messages follow a consistent pattern:

```
Error: Cannot find module 'some-module'
    at Function.Module._resolveFilename (node:internal/modules/cjs/loader:1039:15)
    at Function.Module._load (node:internal/modules/cjs/loader:885:27)
    at Module.require (node:internal/modules/cjs/loader:1105:19)
    at require (node:internal/modules/cjs/helpers:103:18)
    at Object.<anonymous> (/path/to/playwright-cli.js:1:1)
```

Read from the bottom of the stack trace upward—the bottom entry is where your code called into Node internals, and the top entries are inside Node itself. The most useful entry is usually near the bottom.

**Exit codes:**
- `0` — Success
- `1` — General error
- `2` — Misuse of shell command (invalid arguments)

Any non-zero exit code indicates failure. In tests, check `result.exitCode === 0` for success.

### In Claude Code

```
> The tests are failing with "Cannot find module" — investigate and fix it

> Run the CLI with debug logging enabled and show me what happens when
  I open https://example.com

> A test passes locally but fails in CI on Windows. What are the likely causes?

> Show me the test artifacts from the last test run
```

---

## 13. Code Style and Conventions

### JavaScript/TypeScript in This Project

**Modules:** The project uses two module systems:

- `playwright-cli.js` uses CommonJS (`require()`): `require('playwright/lib/cli/client/program')`
- `scripts/update.js` uses CommonJS (`require()`): `const fs = require('fs/promises')`
- `tests/integration.spec.ts` uses ES Modules (`import`): `import { test, expect } from '@playwright/test'`

CommonJS (`require`) is the older Node.js standard. ES Modules (`import`/`export`) is the modern standard. The `.js` files in this repo use CommonJS for compatibility. The TypeScript test files use ES Module syntax because `@playwright/test` expects it.

**Async/await:** All asynchronous operations use `async/await`. The `Promise`-based code uses explicit `new Promise()` only when wrapping callback-based APIs (like `child_process.spawn`).

**TypeScript types:** The test file defines a type for clarity:

```typescript
type CliResult = {
  output: string;
  error: string;
  exitCode: number | null;
};
```

`number | null` means the exit code is either a number or `null` (null if the process was killed by a signal rather than exiting normally).

### File Naming

| Pattern | Used for |
|---------|----------|
| `kebab-case.js` | JavaScript source files |
| `kebab-case.ts` | TypeScript source files |
| `UPPER_CASE.md` | Markdown documentation |
| `camelCase.json` | (avoided—JSON files use descriptive names) |

### Comments

Follow these conventions from the existing code:

```javascript
// Inline comments explain WHY, not WHAT
// "stdio: 'inherit' pipes child process output to the parent terminal"

/**
 * JSDoc for public functions
 * @param {string} command - The shell command to run
 * @param {object} options - Additional options for execSync
 */
function run(command, options = {}) { ... }
```

### Error Handling

Always handle Promise rejections:

```javascript
main().catch(err => {
  console.error('Error:', err);
  process.exit(1);
});
```

Never let unhandled rejections silently fail.

In tests, use `await` properly—forgetting `await` means the assertion runs before the async operation completes:

```typescript
// WRONG: assertion runs before runCli resolves
expect(runCli('open', 'url')).toEqual(...);

// CORRECT: await the result first
expect(await runCli('open', 'url')).toEqual(...);
```

---

## 14. Git Workflow for Contributors

### Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Stable, always deployable. Protected. |
| `roll_<version>` | Dependency update branches (e.g., `roll_1600`) |
| Feature branches | `feature/my-feature` or `fix/bug-description` |

### Workflow for Changes

```bash
# 1. Ensure main is up to date
git fetch origin
git checkout main
git pull origin main

# 2. Create a branch for your change
git checkout -b feature/add-screenshot-test

# 3. Make your changes
# (edit files, write tests, etc.)

# 4. Verify everything works
npm test

# 5. Stage your changes
git add tests/integration.spec.ts
# Be explicit about what you add—avoid "git add ." which can include
# unintended files like .env or large binaries

# 6. Commit
git commit -m "test: add screenshot command integration test"

# 7. Push
git push -u origin feature/add-screenshot-test

# 8. Open a Pull Request on GitHub
# GitHub will show a "Compare & pull request" button after pushing
```

### Commit Message Conventions

This project follows conventional commits:

| Prefix | When to use |
|--------|-------------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `test:` | Adding or fixing tests |
| `chore:` | Maintenance (dependency updates, CI changes) |
| `docs:` | Documentation only |
| `refactor:` | Code change without behavior change |

Examples:
```
feat: add delete-data command test
fix: handle null exitCode in runCli helper
chore: roll Playwright to 1.60.0
docs: add troubleshooting section to developer guide
test: add headed mode test for open command
```

### Pull Request Guidelines

1. **One concern per PR** — Do not mix a bug fix with a dependency update.
2. **CI must pass** — All 3 OS jobs (Ubuntu, macOS, Windows) must be green.
3. **Update documentation** — If you change behavior, update README and/or skills.
4. **Describe the change** — Write a clear PR description: what changed and why.

### Code Review

PRs require review from a maintainer. When reviewing, check:
- Tests cover the new behavior
- No hardcoded paths or OS-specific assumptions
- Skills/documentation is updated if needed
- Commit messages follow conventions

### In Claude Code

```
> Create a feature branch called "add-pdf-test", add my changes, and commit
  with a conventional commit message

> Rebase my branch on the latest main

> Show me the git log for the last 5 commits

> I'm ready to open a PR. Push my branch and create a pull request with a
  description of what I changed.
```

---

## 15. Common Tasks Cheat Sheet

### Development

```bash
# Install dependencies after cloning
npm ci

# Run all tests
npm test

# Run a specific test
npm test -- --grep "test name"

# Run tests on a single file
npm test -- tests/integration.spec.ts

# Generate an HTML test report
npm test -- --reporter=html && npx playwright show-report

# Run the CLI locally (without installing globally)
node playwright-cli.js --help
node playwright-cli.js open https://example.com --headed

# Install locally for manual testing
npm install -g .
playwright-cli --help

# Uninstall the local install
npm uninstall -g @playwright/cli
```

### Dependency Management

```bash
# Roll to a new Playwright version
# 1. Edit package.json: update both "playwright" and "@playwright/test" versions
# 2. Regenerate lock file
npm install

# 3. Regenerate skills from the new Playwright version
node scripts/update.js

# 4. Verify CLI works
node playwright-cli.js --help

# 5. Run tests
npm test

# 6. Commit
git checkout -b roll_<version>
git add package.json package-lock.json skills/ README.md
git commit -m "chore: roll Playwright to <version>"
```

### Testing

```bash
# Run tests with verbose output
npm test -- --reporter=verbose

# Run tests with dot reporter (compact)
npm test -- --reporter=dot

# List all discovered test files
npm test -- --list

# Debug a test (slow, headed, with pause on failure)
npm test -- --debug

# Update snapshots (if you use snapshot testing)
npm test -- --update-snapshots
```

### Git

```bash
# Create a feature branch
git checkout -b feature/my-feature

# Stage specific files (preferred over git add .)
git add tests/integration.spec.ts

# Commit with a message
git commit -m "test: add my new test"

# Push and create upstream tracking
git push -u origin feature/my-feature

# Sync with main before opening a PR
git fetch origin
git rebase origin/main
```

### npm

```bash
# Check what version of a package is installed
npm list playwright

# Check what version is available on npm
npm show playwright version
npm show playwright versions --json | tail -10

# Check for outdated dependencies
npm outdated

# View package info
npm show @playwright/cli
```

### Troubleshooting One-Liners

```bash
# Reinstall everything from scratch
rm -rf node_modules && npm ci

# Reinstall browser binaries
node node_modules/.bin/playwright install

# Check Node.js version
node --version

# See what npm scripts are available
npm run

# Verbose npm output for debugging install issues
npm ci --verbose
```

### In Claude Code — The Ultimate Cheat

Every command in this cheat sheet can be replaced with a natural language prompt. Here are the
most common developer tasks as Claude Code prompts:

```
> Run the tests
> Roll Playwright to the latest version
> Add a test for the screenshot command
> Debug why the tests are failing
> Create a branch, commit my changes, and push
> Check what Playwright version is installed
> Reinstall everything from scratch
> Show me what npm scripts are available
> Update the README to match the current SKILL.md
> Explain the project structure
```

---

## Appendix: Key Links

- **Playwright monorepo** (where CLI source lives): [https://github.com/microsoft/playwright](https://github.com/microsoft/playwright)
- **CLI source in monorepo**: `packages/playwright/src/mcp/terminal/`
- **Playwright documentation**: [https://playwright.dev](https://playwright.dev)
- **npm package page**: [https://www.npmjs.com/package/@playwright/cli](https://www.npmjs.com/package/@playwright/cli)
- **Node.js documentation**: [https://nodejs.org/docs/latest/api/](https://nodejs.org/docs/latest/api/)
- **@playwright/test documentation**: [https://playwright.dev/docs/test-intro](https://playwright.dev/docs/test-intro)
- **GitHub Actions documentation**: [https://docs.github.com/en/actions](https://docs.github.com/en/actions)
- **npm OIDC publishing**: [https://docs.npmjs.com/generating-provenance-statements](https://docs.npmjs.com/generating-provenance-statements)
- **Conventional commits**: [https://www.conventionalcommits.org](https://www.conventionalcommits.org)

---

*This guide was written for the `@playwright/cli` repository at version `0.1.1`. As the project evolves, some details may become outdated. When in doubt, the source files are the authoritative reference.*
