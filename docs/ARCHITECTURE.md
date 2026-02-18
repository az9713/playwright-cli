# playwright-cli Architecture

**Project:** `@playwright/cli`
**Version documented:** 0.1.1
**Maintained by:** Microsoft Corporation
**Source:** https://github.com/microsoft/playwright-cli
**Core implementation:** https://github.com/microsoft/playwright/tree/main/packages/playwright/src/mcp/terminal
**License:** Apache 2.0

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [High-Level Architecture Diagram](#2-high-level-architecture-diagram)
3. [Component Architecture Diagram](#3-component-architecture-diagram)
4. [Detailed Component Descriptions](#4-detailed-component-descriptions)
- [Exploring This Architecture with Claude Code](#exploring-this-architecture-with-claude-code)
5. [Communication Flow Diagrams](#5-communication-flow-diagrams)
   - 5.1 [Command Execution Flow](#51-command-execution-flow)
   - 5.2 [Session Management Flow](#52-session-management-flow)
   - 5.3 [Snapshot and Reference System Flow](#53-snapshot-and-reference-system-flow)
   - 5.4 [Configuration Loading Flow](#54-configuration-loading-flow)
   - 5.5 [Skill Installation Flow](#55-skill-installation-flow)
   - 5.6 [Test Execution Flow](#56-test-execution-flow)
6. [Data Flow Diagrams](#6-data-flow-diagrams)
7. [Session Architecture](#7-session-architecture)
8. [Snapshot System](#8-snapshot-system)
9. [Configuration System](#9-configuration-system)
10. [Skills System](#10-skills-system)
11. [Build and CI/CD Pipeline](#11-build-and-cicd-pipeline)
12. [Testing Architecture](#12-testing-architecture)
13. [Extension Points](#13-extension-points)
14. [Technology Stack](#14-technology-stack)
15. [Glossary](#15-glossary)

---

## 1. System Overview

### What is playwright-cli?

`playwright-cli` is a thin command-line wrapper around Microsoft's Playwright browser automation library. Its primary design goal is to make browser automation accessible to **coding agents** (AI systems like Claude Code, GitHub Copilot, etc.) that can only communicate through text-based terminal commands.

Traditional Playwright requires writing JavaScript/TypeScript programs. `playwright-cli` converts that programmatic API into discrete, stateless terminal commands that an AI can issue one at a time, just like a human typing at a shell prompt.

### Why does it exist?

Consider how a human developer uses a browser:
- They click, type, scroll, and observe results
- Each action is independent and produces immediate visual feedback
- They maintain mental state of what they have done

An AI agent faces the same problem but with a fundamental constraint: **it cannot see the browser screen**. The `playwright-cli` tool solves this with a snapshot system: after every command, the tool returns a text description of the current page state, including numbered element references (e1, e2, e3...) that the agent can use in subsequent commands.

### Design Philosophy

The tool follows a Unix-style "do one thing well" philosophy:

- Each invocation of `playwright-cli` is a **single atomic command** (open, click, type, snapshot)
- State is maintained by a **daemon process**, not in the CLI process itself
- Output is structured text that both humans and machines can parse
- The CLI binary itself is intentionally minimal (one line of actual logic)

### Relationship to Playwright

```
playwright-cli          <-- This repository (thin wrapper)
      |
      v
playwright npm package  <-- The real implementation lives here
      |
      v
playwright monorepo     <-- Open source at github.com/microsoft/playwright
(src/mcp/terminal/)     <-- The specific subdirectory for CLI client code
```

This is analogous to how a thin adapter class delegates all work to a library it wraps. The `playwright-cli` package exists as a separately versioned, separately published package for discoverability and npm distribution purposes. The actual CLI command parsing, session management, and browser interaction logic all live inside the `playwright` npm package.

### In Claude Code

```
> What is this project? Give me a one-paragraph summary.

> Explain the thin-wrapper pattern used here. What code lives in this repo
  vs the Playwright monorepo?
```

---

## 2. High-Level Architecture Diagram

This diagram shows the three major layers of the system and their relationships.

```
+------------------------------------------------------------------+
|                      USER / CODING AGENT                         |
|                                                                  |
|   "playwright-cli goto https://example.com"                      |
|   "playwright-cli click e3"                                      |
|   "playwright-cli snapshot"                                      |
+------------------------------------------------------------------+
         |                                    ^
         | Shell command (stdin/args)          | Text output (stdout)
         |                                    | YAML snapshots
         v                                    |
+------------------------------------------------------------------+
|                    playwright-cli BINARY                         |
|                                                                  |
|   playwright-cli.js              (Entry point, 1 line of logic)  |
|       |                                                          |
|       v                                                          |
|   playwright/lib/cli/client/program   (Argument parsing,         |
|                                        command dispatch,         |
|                                        session management)       |
+------------------------------------------------------------------+
         |                                    ^
         | Playwright API calls               | Browser events,
         | (JavaScript function calls)        | DOM state, results
         v                                    |
+------------------------------------------------------------------+
|                  PLAYWRIGHT ENGINE                               |
|                                                                  |
|   Browser Context Management                                     |
|   Page Object Model                                              |
|   CDP / DevTools Protocol Client                                 |
|   Snapshot Generator (YAML formatter)                           |
+------------------------------------------------------------------+
         |                                    ^
         | CDP WebSocket messages             | Events, responses
         | (Chrome DevTools Protocol)         |
         v                                    |
+------------------------------------------------------------------+
|                      BROWSER PROCESS                             |
|                                                                  |
|   Chromium  |  Firefox  |  WebKit  |  Chrome  |  MS Edge        |
|                                                                  |
|   Renders pages, executes JavaScript, manages DOM               |
+------------------------------------------------------------------+


Legend:
  ---->  Data or control flow direction
  |      Vertical connection between layers
  ()     Parentheses indicate role/description
```

### Layer Explanations (for C/Java developers)

**Layer 1 - User / Coding Agent:**
The human or AI that types commands. Think of this as a client making system calls. Each command is a separate process invocation (like running `ls` or `grep`).

**Layer 2 - playwright-cli Binary:**
The executable that the OS runs. In Node.js, a "binary" is a JavaScript file with a shebang line (`#!/usr/bin/env node`) that makes it executable. This is analogous to a C program's `main()` function delegating immediately to a library.

**Layer 3 - Playwright Engine:**
The library that manages browser sessions, tracks page state, and communicates with browsers. Think of this as a driver or hardware abstraction layer (HAL) for web browsers.

**Layer 4 - Browser Process:**
The actual browser (Chromium, Firefox, WebKit) running as a separate OS process. Playwright communicates with it via CDP (Chrome DevTools Protocol), a JSON-over-WebSocket remote procedure call protocol.

---

## 3. Component Architecture Diagram

This diagram shows all components in the repository and their relationships, including external dependencies.

```
+==================================================================================+
| playwright-cli REPOSITORY                                                        |
|                                                                                  |
|  +------------------------+    +-----------------------------------------------+|
|  | playwright-cli.js      |    | package.json                                  ||
|  | (Entry Point)          |--->| - name: "@playwright/cli"                     ||
|  |                        |    | - bin: { "playwright-cli": "./playwright-     ||
|  | #!/usr/bin/env node    |    |          cli.js" }                            ||
|  | require(               |    | - dependencies: { playwright, minimist }      ||
|  |   'playwright/lib/     |    | - devDependencies: { @playwright/test }       ||
|  |    cli/client/program' |    +-----------------------------------------------+|
|  | )                      |                                                      |
|  +------------------------+                                                      |
|           |                                                                      |
|           | delegates to                                                         |
|           v                                                                      |
|  +============================+   +==========================================+   |
|  | node_modules/playwright/   |   | SKILLS SYSTEM                            |   |
|  | lib/cli/client/program     |   |                                          |   |
|  | (Actual Implementation)    |   | skills/playwright-cli/                   |   |
|  |                            |   |   SKILL.md  (main skill definition)      |   |
|  | - Argument parsing         |   |   references/                            |   |
|  |   (via minimist)           |   |     request-mocking.md                   |   |
|  | - Command dispatch         |   |     running-code.md                      |   |
|  | - Session management       |   |     session-management.md                |   |
|  | - Snapshot generation      |   |     storage-state.md                     |   |
|  | - Browser control          |   |     test-generation.md                   |   |
|  +============================+   |     tracing.md                           |   |
|                                   |     video-recording.md                   |   |
|  +----------------------------+   +==========================================+   |
|  | TESTS                      |                                                  |
|  |                            |   +==========================================+   |
|  | tests/integration.spec.ts  |   | CLAUDE PLUGIN                            |   |
|  |   - runCli() helper        |   |                                          |   |
|  |   - Spawns CLI as          |   | .claude-plugin/                          |   |
|  |     child process          |   |   plugin.json   (plugin metadata)        |   |
|  |   - Captures stdout,       |   |   marketplace.json (marketplace config)  |   |
|  |     stderr, exit code      |   |                                          |   |
|  |                            |   | .claude/skills/dev/                      |   |
|  | playwright.config.ts       |   |   SKILL.md   (dev workflow skills)       |   |
|  |   - testDir: ./tests       |   |   roll.md    (dependency update steps)   |   |
|  |   - fullyParallel: true    |   +==========================================+   |
|  |   - workers: 2 on CI       |                                                  |
|  +----------------------------+   +==========================================+   |
|                                   | CI/CD                                    |   |
|  +----------------------------+   |                                          |   |
|  | SCRIPTS                    |   | .github/workflows/ci.yml                 |   |
|  |                            |   |   - Triggers: push/PR to main            |   |
|  | scripts/update.js          |   |   - Matrix: ubuntu, macos-15, windows    |   |
|  |   - Runs install --skills  |   |   - Steps: checkout, node 20, npm ci,   |   |
|  |   - Copies generated       |   |            npm test                      |   |
|  |     skills to skills/      |   |                                          |   |
|  |   - Cleans up temp files   |   | .github/workflows/publish.yml            |   |
|  +----------------------------+   |   - Triggers: release published          |   |
|                                   |   - OIDC authentication to npm           |   |
|                                   |   - npm publish                          |   |
|                                   +==========================================+   |
+==================================================================================+
         |
         | npm install (dependency resolution)
         v
+==================================================================================+
| EXTERNAL DEPENDENCIES (node_modules/)                                            |
|                                                                                  |
|  +-------------------------------+  +------------------------------------------+|
|  | playwright  v1.59.0-alpha     |  | minimist  ^1.2.5                         ||
|  |                               |  |                                          ||
|  | The browser automation engine |  | Minimal argument parser.                 ||
|  | - Contains the actual CLI     |  | Parses "playwright-cli -s=name click e1" ||
|  |   client code at:             |  | into:                                    ||
|  |   lib/cli/client/program      |  |   { _: ['click', 'e1'], s: 'name' }      ||
|  | - Manages browser processes   |  |                                          ||
|  | - Implements CDP client       |  | Used by Playwright's CLI client          ||
|  | - Generates YAML snapshots    |  | internally, not by playwright-cli.js     ||
|  +-------------------------------+  +------------------------------------------+|
|                                                                                  |
|  +-------------------------------+                                               |
|  | @playwright/test  v1.59.0-alpha (devDependency - not in production)           |
|  |                               |                                               |
|  | The test runner framework     |                                               |
|  | Used only by tests/           |                                               |
|  | Provides: test(), expect()    |                                               |
|  +-------------------------------+                                               |
+==================================================================================+


Legend:
  +----+  Box boundary (component)
  +====+  Box boundary (external/generated component)
  ---->   Dependency or delegation relationship
  |       Vertical connection
```

---

## 4. Detailed Component Descriptions

### 4.1 Entry Point: `playwright-cli.js`

**Location:** `/playwright-cli.js`
**Size:** 18 lines (17 lines of license header, 1 line of actual logic)

```javascript
#!/usr/bin/env node
// [Apache 2.0 license header omitted for brevity]

require('playwright/lib/cli/client/program');
```

**What this does:**

The `#!/usr/bin/env node` line is a Unix shebang (magic comment). When the OS encounters this as the first line of an executable file, it runs the rest of the file using the specified interpreter (`node`). This is the same mechanism as `#!/bin/bash` for shell scripts.

When npm installs this package globally (or locally), it creates a binary symlink in the OS path. On Unix-like systems this is a symlink at `~/.local/share/npm/bin/playwright-cli -> playwright-cli.js`. On Windows, npm creates a `.cmd` wrapper file.

The `require()` call is Node.js's module system. It loads and executes the file at `node_modules/playwright/lib/cli/client/program.js`. This is equivalent to:
```c
// C analogy
#include "playwright/cli/client/program.h"
program_main(argc, argv); // Playwright's code takes over from here
```

**Registration in `package.json`:**

```json
"bin": {
  "playwright-cli": "playwright-cli.js"
}
```

This tells npm: "When this package is installed, create a binary named `playwright-cli` that points to `playwright-cli.js`."

---

### 4.2 Playwright CLI Client: `playwright/lib/cli/client/program`

**Location:** External — `node_modules/playwright/lib/cli/client/program.js`
**Source:** `github.com/microsoft/playwright/tree/main/packages/playwright/src/mcp/terminal`

This is where all real work happens. This component:

1. **Parses command-line arguments** using `minimist`. When you type:
   ```
   playwright-cli -s=mySession click e3
   ```
   `minimist` converts it to:
   ```javascript
   { _: ['click', 'e3'], s: 'mySession' }
   ```
   The `_` array contains positional arguments; named flags become properties.

2. **Dispatches to command handlers.** Each command (`open`, `click`, `goto`, `snapshot`, etc.) has a handler function. The dispatch mechanism is like a switch statement on the first positional argument.

3. **Manages the daemon process.** Browser sessions must persist between CLI invocations (since each `playwright-cli` invocation is a separate OS process). A daemon process runs in the background and maintains open browser connections. The CLI client communicates with this daemon.

4. **Generates YAML snapshots.** After each browser interaction, the current page state is serialized to YAML with numbered element references.

---

### 4.3 `package.json`

**Location:** `/package.json`

```json
{
  "name": "@playwright/cli",
  "version": "0.1.1",
  "engines": { "node": ">=18" },
  "bin": { "playwright-cli": "playwright-cli.js" },
  "dependencies": {
    "minimist": "^1.2.5",
    "playwright": "1.59.0-alpha-1771104257000"
  },
  "devDependencies": {
    "@playwright/test": "1.59.0-alpha-1771104257000",
    "@types/node": "^25.2.1"
  }
}
```

Key architectural decisions visible here:

- **`playwright` is pinned to an alpha build** — this package tracks Playwright's development branch, ensuring the CLI always matches the latest browser automation capabilities
- **`minimist` is a runtime dependency** — it is used by Playwright's CLI client code, which is bundled inside the `playwright` package
- **`@playwright/test` is a devDependency** — it is only used during development for running integration tests; it is not required for the tool to function in production
- **`node >= 18` requirement** — enforces use of modern Node.js with stable async/await, `fs/promises`, and ESM support

---

### 4.4 Test Suite: `tests/integration.spec.ts`

**Location:** `/tests/integration.spec.ts`

```typescript
async function runCli(...args: string[]): Promise<CliResult> {
  const cliPath = path.join(__dirname, '../playwright-cli.js');
  return new Promise<CliResult>((resolve, reject) => {
    const childProcess = spawn(process.execPath, [cliPath, ...args], {
      env: { ...process.env, PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST: test.info().outputPath() },
      cwd: test.info().outputPath(),
    });
    // collect stdout, stderr, exit code...
  });
}
```

The test suite uses a black-box integration testing approach: it treats the CLI as an external binary and spawns it as a child process. This mirrors exactly how a user or coding agent would invoke it.

`process.execPath` is the path to the current Node.js binary (e.g., `/usr/bin/node`). This avoids hardcoding a path and ensures the same Node.js version is used for both the test runner and the CLI process.

`PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST` is an environment variable that redirects where the CLI stores its data (profiles, snapshots, etc.) so tests do not pollute the developer's home directory.

---

### 4.5 Dependency Update Script: `scripts/update.js`

**Location:** `/scripts/update.js`

This script automates the process of upgrading the `playwright` dependency and keeping the skills documentation in sync. It is not part of the production binary.

```
update.js execution sequence:
  1. Runs: node playwright-cli.js install --skills
     (Playwright generates updated skill markdown files from its internal templates)
     (These are written to .claude/skills/playwright-cli/)

  2. Reads:  .claude/skills/playwright-cli/  (generated, fresh)
     Writes: skills/playwright-cli/          (committed to repo, source of truth)

  3. Deletes: .claude/skills/playwright-cli/ (temporary, cleaned up)
```

**Why this matters architecturally:** The `skills/` directory in this repository is not hand-authored. It is generated by Playwright's own `install --skills` command and then committed. This means the skills documentation is always in sync with the actual commands the current version of Playwright supports.

---

### 4.6 Configuration File: `playwright.config.ts`

**Location:** `/playwright.config.ts`

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  workers: process.env.CI ? 2 : undefined,
  reporter: 'list',
});
```

This is the test runner configuration (not the browser CLI configuration — see Section 9 for the browser CLI config).

- `fullyParallel: true` — individual test cases run in parallel, not just test files
- `forbidOnly: !!process.env.CI` — `test.only()` causes a build failure in CI, preventing accidental test isolation from being merged
- `workers: 2` on CI — limits parallelism in CI to avoid resource contention; unlimited locally
- `reporter: 'list'` — concise one-line-per-test output format

### In Claude Code

```
> Read each source file in this repo and summarize what it does in one line

> Show me the actual code in playwright-cli.js and explain why it's only one line

> Read package.json and explain each field — dependencies, scripts, bin, etc.

> Read the test file and explain how the runCli helper works
```

---

## Exploring This Architecture with Claude Code

Every diagram, component, and flow described in this document can be explored interactively using
[Claude Code](https://docs.anthropic.com/en/docs/claude-code). Instead of tracing code paths
manually, you can ask questions in natural language and Claude Code will read the source files,
follow the execution flow, and explain what it finds.

### Setup

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Start it in the repo directory
cd playwright-cli
claude
```

Claude Code automatically reads `CLAUDE.md` and understands the project's architecture.

> **Note:** If Claude Code has other browser tools available (MCP extensions, etc.), mention
> "playwright-cli" explicitly in prompts that involve browser automation to ensure the correct
> tool is used. For architecture exploration (reading files, explaining code), this is not an
> issue — only for browser-driving commands.

### Example Prompts for Exploring the Architecture

**Understanding the big picture:**

```
> What is this project and how is it structured?

> Show me the entry point and trace what happens when I run "playwright-cli goto https://example.com"

> What is the relationship between this repo and the Playwright monorepo?
```

**Investigating specific components:**

```
> Read playwright-cli.js and explain what it does

> What does scripts/update.js do and why does it exist?

> Show me how the test infrastructure works — read the test file and config
```

**Understanding communication flows:**

```
> How does a CLI command get from the terminal to the browser?

> Explain the session management system — how do named sessions work?

> How are snapshots generated and what do element refs look like?
```

**Exploring the skills system:**

```
> Read the skill files and explain how they teach AI agents to use playwright-cli

> What is the allowed-tools directive and how does it work?

> Walk me through the skill update lifecycle when Playwright releases a new version
```

**Investigating the CI/CD pipeline:**

```
> Read the GitHub Actions workflow files and explain how CI and publishing work

> How does OIDC npm publishing work in this project?
```

Any question you have while reading this document can be answered by Claude Code with direct
references to the source files.

---

## 5. Communication Flow Diagrams

### 5.1 Command Execution Flow

This diagram shows what happens from the moment a user types a command to when output appears on screen.

```
User types: playwright-cli goto https://example.com
                          |
                          | OS process creation
                          v
+------------------------------------------------+
| OS: Find "playwright-cli" in PATH              |
| Result: /usr/local/bin/playwright-cli          |
|         -> symlink -> /path/to/playwright-     |
|            cli.js                             |
+------------------------------------------------+
                          |
                          | Execute with node interpreter
                          v
+------------------------------------------------+
| Node.js process starts                         |
| argv = ['node', 'playwright-cli.js',           |
|         'goto', 'https://example.com']         |
+------------------------------------------------+
                          |
                          | require()
                          v
+------------------------------------------------+
| playwright/lib/cli/client/program.js loads     |
| Reads process.argv                             |
+------------------------------------------------+
                          |
                          | minimist parses argv
                          v
+------------------------------------------------+
| Parsed args:                                   |
| {                                              |
|   _: ['goto', 'https://example.com'],          |
|   s: undefined,   // no session flag           |
|   config: undefined                            |
| }                                              |
+------------------------------------------------+
                          |
                          | Command dispatch: _[0] === 'goto'
                          v
+------------------------------------------------+
| Find active browser session                    |
| (session name: 'default')                     |
| Locate daemon process via IPC or socket        |
+------------------------------------------------+
                          |
                          | IPC / local socket message
                          v
+-------------------------------------------+
| DAEMON PROCESS (long-running)              |
| Holds: { 'default': BrowserContext }      |
|                                            |
| Receives: { command: 'goto',               |
|             url: 'https://example.com',    |
|             session: 'default' }           |
+-------------------------------------------+
                          |
                          | Playwright API call
                          v
+------------------------------------------------+
| page.goto('https://example.com')               |
| (async JavaScript, awaited)                    |
+------------------------------------------------+
                          |
                          | CDP over WebSocket
                          v
+------------------------------------------------+
| Browser Process (Chromium)                     |
| Page.navigate(url)                             |
| [Browser loads the page, executes JS, etc.]    |
+------------------------------------------------+
                          |
                          | CDP events: load complete, DOM ready
                          v
+------------------------------------------------+
| Playwright receives navigation complete        |
| Captures accessibility tree / DOM structure    |
| Assigns element references (e1, e2, e3...)     |
| Serializes to YAML                             |
+------------------------------------------------+
                          |
                          | Return value to CLI client
                          v
+------------------------------------------------+
| CLI client writes to stdout:                   |
|                                                |
| ### Page                                       |
| - Page URL: https://example.com/               |
| - Page Title: Example Domain                   |
| ### Snapshot                                   |
| [Snapshot](.playwright-cli/page-2026-02-...yml)|
+------------------------------------------------+
                          |
                          | stdout pipe
                          v
User sees the output on their terminal.
Coding agent receives it as tool output.


Legend:
  ---->   Direction of information flow
  [...]   Process or data transformation
  (...) in snapshot: timestamp auto-generated filename
```

---

### 5.2 Session Management Flow

Each named session (`-s=name`) maps to an isolated browser context managed by a daemon process.

```
                    CLI INVOCATIONS                    DAEMON PROCESS
                                                       (persistent)
                                                      +------------------+
playwright-cli -s=auth open https://login.com         | sessions: {}     |
  |                                                   |                  |
  |--[IPC: create session 'auth', open browser]-----> | sessions:        |
  |                                                   |   auth:          |
  |<-[snapshot of login page]------------------------ |     BrowserCtx   |
  |                                                   |     Page         |
                                                      |                  |
playwright-cli -s=public open https://news.com        |                  |
  |                                                   |                  |
  |--[IPC: create session 'public', open browser]--> | sessions:        |
  |                                                   |   auth:          |
  |<-[snapshot of news page]------------------------ |     BrowserCtx A |
  |                                                   |   public:        |
                                                      |     BrowserCtx B |
                                                      |                  |
playwright-cli -s=auth fill e1 "user@example.com"     |                  |
  |                                                   |                  |
  |--[IPC: fill e1 in session 'auth']--------------> | Look up 'auth'   |
  |                                                   | BrowserCtx A     |
  |<-[updated snapshot]----------------------------- |   page.fill(...) |
  |                                                   |                  |
playwright-cli -s=public snapshot                     |                  |
  |                                                   |                  |
  |--[IPC: snapshot from session 'public']----------> | Look up 'public' |
  |                                                   | BrowserCtx B     |
  |<-[snapshot of news page]------------------------ |   page.snapshot()|
  |                                                   |                  |
playwright-cli list                                   |                  |
  |                                                   |                  |
  |--[IPC: list all sessions]-----------------------> | Return all keys  |
  |<-[auth (open), public (open)]------------------- |                  |
  |                                                   |                  |
playwright-cli close-all                              |                  |
  |                                                   |                  |
  |--[IPC: close all sessions]----------------------> | For each session:|
  |                                                   |   ctx.close()    |
  |<-[confirmation]--------------------------------- |   browser.close()|
  |                                                   | sessions: {}     |
                                                      +------------------+

Session Isolation Model:
  Each BrowserContext has its own:
  +------------------+     +------------------+
  | BrowserCtx 'auth'|     |BrowserCtx 'public|
  | - Cookies: {     |     | - Cookies: {     |
  |   session=abc123 |     |   (none)         |
  | }                |     | }                |
  | - localStorage:{ |     | - localStorage:{ |
  |   user=alice     |     |   (none)         |
  | }                |     | }                |
  | - History: [     |     | - History: [     |
  |   /login         |     |   /news          |
  |   /dashboard     |     | ]                |
  | ]                |     |                  |
  | - Open tabs: 1   |     | - Open tabs: 1   |
  +------------------+     +------------------+

Legend:
  --[...]->   Message with description sent over IPC
  <-[...]--   Response received
  BrowserCtx  Playwright BrowserContext object (analogous to an incognito window)
```

---

### 5.3 Snapshot and Reference System Flow

The snapshot system is the key innovation that makes CLI-based browser automation tractable for AI agents.

```
STEP 1: User navigates to a page
=====================================

playwright-cli open https://example.com/login
  |
  v
Browser renders the page:
+------------------------------------------+
| <html>                                   |
|   <body>                                 |
|     <h1>Sign In</h1>                     |
|     <form>                               |
|       <input type="email" name="email">  |
|       <input type="password" name="pass">|
|       <button type="submit">Sign In      |
|     </form>                              |
|   </body>                                |
| </html>                                  |
+------------------------------------------+


STEP 2: Playwright captures accessibility tree
=====================================

Playwright reads the browser's accessibility tree (not raw HTML).
The accessibility tree is a structured representation of semantically
meaningful elements, similar to how a screen reader sees the page.

Raw accessibility tree (simplified):
  RootWebArea "Sign In"
    heading "Sign In" level=1
    textbox "Email"  (focused=false, required=true)
    textbox "Password"  (focused=false, required=true)
    button "Sign In"  (disabled=false)


STEP 3: Element reference assignment
=====================================

Playwright assigns sequential integer references to interactive/visible elements:

  e1 -> textbox "Email"
  e2 -> textbox "Password"
  e3 -> button "Sign In"
  e4 -> heading "Sign In"    (if included)

These refs are stable within a single page load but change when:
  - The page navigates
  - New elements are added/removed from the DOM
  - A snapshot is retaken after DOM mutation


STEP 4: YAML snapshot generation
=====================================

Playwright serializes this to YAML (written to a timestamped file):

  - page: https://example.com/login
  - title: Sign In
  - snapshot:
    - role: heading
      name: "Sign In"
      level: 1
    - role: textbox
      name: "Email"
      ref: e1
    - role: textbox
      name: "Password"
      ref: e2
    - role: button
      name: "Sign In"
      ref: e3


STEP 5: CLI prints reference to snapshot
=====================================

### Page
- Page URL: https://example.com/login
- Page Title: Sign In
### Snapshot
[Snapshot](.playwright-cli/page-2026-02-14T19-22-42-679Z.yml)


STEP 6: Agent uses refs for next command
=====================================

Agent reads snapshot, sees e1=email, e2=password, e3=submit button.
Agent issues:
  playwright-cli fill e1 "alice@example.com"
  playwright-cli fill e2 "hunter2"
  playwright-cli click e3

Each command:
  1. Receives the ref (e.g., "e1")
  2. Looks up which element e1 refers to in the current session
  3. Playwright resolves it to a specific DOM element
  4. Performs the action (fill, click, etc.)
  5. Generates a new snapshot reflecting the updated page state


REF LIFECYCLE:
=====================================

  Page Load -----> Refs assigned (e1, e2, e3...)
       |                |
       |                v
       |         Agent uses refs for actions
       |                |
       v                v
  Navigation -----> Refs RESET (new e1, e2, e3... for new page)
  OR
  DOM change -----> Refs may CHANGE (snapshot must be retaken)

  Best practice: Always retake snapshot after navigation or
  major DOM changes before issuing interaction commands.


Legend:
  ----->   Transformation or flow direction
  e1, e2   Element references (stable shorthand for DOM elements)
  YAML     "Yet Another Markup Language" - human-readable structured data format
  DOM      Document Object Model - the browser's in-memory representation of HTML
```

---

### 5.4 Configuration Loading Flow

```
playwright-cli open https://example.com --config=my-config.json
  |
  v
+---------------------------------------------+
| Configuration Resolution Priority            |
| (highest priority wins, like CSS specificity)|
|                                              |
| 1. Command-line flags                        |
|    --browser=firefox                         |
|    --headed                                  |
|    --persistent                              |
|    --profile=/path/to/profile               |
|                                              |
| 2. Config file (--config=path or default)    |
|    playwright-cli.json  (in working dir)     |
|    OR                                        |
|    path/specified/by/--config flag           |
|                                              |
| 3. Environment variables                     |
|    PLAYWRIGHT_MCP_*  prefix                 |
|    PLAYWRIGHT_CLI_SESSION (session name)     |
|                                              |
| 4. Built-in defaults                         |
|    browser: chromium                         |
|    headed: false                             |
|    persistent: false                         |
+---------------------------------------------+
  |
  v
Merged configuration object used for this command.

Config file format (playwright-cli.json):
+-----------------------------------------------+
| {                                              |
|   "browser": {                                 |
|     "type": "chromium",                        |  <- which browser engine
|     "headed": false,                           |  <- show/hide UI window
|     "viewport": { "width": 1280, "height": 720}|
|   },                                           |
|   "network": {                                 |
|     "timeout": 30000                           |  <- milliseconds
|   },                                           |
|   "output": {                                  |
|     "snapshotDir": ".playwright-cli"           |  <- where YAMLs are saved
|   }                                            |
| }                                              |
+-----------------------------------------------+

Environment variables:
  PLAYWRIGHT_MCP_BROWSER=firefox
  PLAYWRIGHT_MCP_HEADED=1
  PLAYWRIGHT_CLI_SESSION=my-default-session


Legend:
  Priority 1 > Priority 2 > Priority 3 > Priority 4
  Higher priority settings override lower priority ones
```

---

### 5.5 Skill Installation Flow

Skills are markdown documentation files that coding agents (like Claude Code) read to understand what commands are available.

```
TRIGGER: playwright-cli install --skills
  |
  v
+--------------------------------------------------+
| Playwright reads its internal skill templates    |
| (embedded in the playwright npm package)        |
| These templates contain command documentation   |
| formatted for consumption by coding agents      |
+--------------------------------------------------+
  |
  | Writes generated files
  v
+--------------------------------------------------+
| .claude/skills/playwright-cli/                  |
|   SKILL.md           (main skill file)          |
|   references/                                   |
|     request-mocking.md                          |
|     running-code.md                             |
|     session-management.md                       |
|     storage-state.md                            |
|     test-generation.md                          |
|     tracing.md                                  |
|     video-recording.md                          |
+--------------------------------------------------+
  |
  | Agent reads from here (for development use)
  |
  | SEPARATELY: scripts/update.js runs to update committed skills
  v
+--------------------------------------------------+
| scripts/update.js copies generated skills to:   |
| skills/playwright-cli/                           |
|   (same files, now committed to git repo)        |
+--------------------------------------------------+
  |
  | git commit (manual step)
  v
+--------------------------------------------------+
| skills/ directory in git repo                   |
| This is the canonical committed version of      |
| the skill documentation for the repository      |
+--------------------------------------------------+

WHERE AGENTS LOOK FOR SKILLS:

  Claude Code:    .claude/skills/  (after install --skills runs)
  GitHub Copilot: .github/copilot/ (different location, different format)
  Direct users:   skills/          (committed version in this repo)

  Note: The .claude/skills/dev/ directory contains skills for
  DEVELOPING this repository itself (how to roll dependencies),
  not for using the playwright-cli tool.


Legend:
  ----->   Data flow or file copy direction
  Skills   Markdown files teaching agents what commands exist
  install  Sub-command of playwright-cli that generates skill files
```

---

### 5.6 Test Execution Flow

```
Developer runs: npm test
  |
  v
+--------------------------------------------------+
| npm resolves "test" script in package.json:      |
|   "test": "playwright test"                      |
|                                                  |
| This runs: ./node_modules/.bin/playwright test   |
+--------------------------------------------------+
  |
  v
+--------------------------------------------------+
| @playwright/test reads playwright.config.ts:     |
|   testDir: './tests'                             |
|   fullyParallel: true                            |
|   workers: 2  (on CI)  / unlimited (local)      |
+--------------------------------------------------+
  |
  | Discovers test files
  v
+--------------------------------------------------+
| Finds: tests/integration.spec.ts                 |
| Finds 1 test: 'open data URL'                   |
+--------------------------------------------------+
  |
  | For each test, spawns a worker
  v
+--------------------------------------------------+
| Worker process executes test body:               |
|                                                  |
| test('open data URL', async ({}) => {            |
|   await runCli('open',                           |
|                'data:text/html,hello',           |
|                '--persistent')                   |
|   // ...                                         |
| })                                               |
+--------------------------------------------------+
  |
  | runCli() calls Node.js child_process.spawn()
  v
+--------------------------------------------------+
| NEW OS PROCESS: node playwright-cli.js           |
|   args: ['open', 'data:text/html,hello',         |
|           '--persistent']                        |
|   env: { PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST:   |
|           '/tmp/test-output-dir/' }              |
|   cwd: '/tmp/test-output-dir/'                   |
+--------------------------------------------------+
  |
  | CLI runs the command (full execution flow per 5.1)
  v
+--------------------------------------------------+
| CLI writes to stdout:                            |
|   "### Page\n- Page URL: data:text/html,hello\n" |
|   "- Page Title: ...\n"                          |
|   "### Snapshot\n..."                            |
|                                                  |
| CLI exits with code 0 (success)                  |
+--------------------------------------------------+
  |
  | child_process 'close' event fires
  v
+--------------------------------------------------+
| runCli() Promise resolves with:                  |
|   {                                              |
|     output: "### Page\n- Page URL:...",          |
|     error: "",                                   |
|     exitCode: 0                                  |
|   }                                              |
+--------------------------------------------------+
  |
  | Test assertions run
  v
+--------------------------------------------------+
| expect(result).toEqual(expect.objectContaining({ |
|   output: expect.stringContaining('hello'),      |
|   exitCode: 0,                                   |
| }))                                              |
|                                                  |
| PASS or FAIL reported to test runner             |
+--------------------------------------------------+
  |
  v
+--------------------------------------------------+
| Test runner aggregates results                   |
| Outputs: (list reporter format)                  |
|   [chromium] > integration.spec.ts:62:1          |
|   open data URL (1.2s)                           |
|                                                  |
| Exit code: 0 (all pass) / 1 (any fail)           |
+--------------------------------------------------+


Legend:
  ----->        Sequential execution flow
  spawn()       Creates a new OS-level child process
  Promise       JavaScript async pattern (like a Future<T> in Java)
  data:          URL scheme for inline HTML (no server needed)
```

### In Claude Code

```
> Trace what happens step by step when I run "playwright-cli click e3"

> How does session management work? What happens when I use -s=mysession?

> Explain the snapshot system — how are element refs assigned?

> Walk me through how configuration is loaded when the CLI starts
```

---

## 6. Data Flow Diagrams

### 6.1 Input to Output Data Flow

```
INPUT                   TRANSFORM                    OUTPUT
======                  =========                    ======

Shell args              minimist parsing             JavaScript object
"goto example.com"  --> { _: ['goto',           --> Command handler
                           'https://example.com'      receives structured
                         }                            args, not raw string

Command handler         Playwright API call           Browser action
{ cmd: 'goto',      --> await page.goto(url)     --> Browser navigates
  url: 'example.com'}                                 to URL

Page DOM                Accessibility tree           Element map
<input id="email">  --> { role: 'textbox',       --> { e1: <ref to
  name="Email"            name: 'Email',               input#email> }
/>                        ref: 'e1' }

Element map +           Playwright interaction        Browser state change
'fill e1 "alice"'   --> page.fill(resolvedRef,   --> input.value = "alice"
                          "alice")

Browser state           Snapshot serializer          YAML file + stdout
(after each cmd)    --> YAML generator           --> .playwright-cli/
                                                      page-timestamp.yml

YAML file               Agent reads output           Next command
(snapshot output)   --> Agent parses refs        --> playwright-cli
                        e1 = email input              click e3
                        e2 = password input
                        e3 = submit button


Legend:
  -->     Transformation step
  [...]   Description of transformation
```

### 6.2 Session Data Persistence Model

```
IN-MEMORY SESSION (default):
  playwright-cli open https://example.com
  playwright-cli click e1
  playwright-cli close
         |
         v
  All browser data (cookies, localStorage, history) is
  LOST when `close` is called or process exits.
  Data lives only in browser process memory.

  +------------------+
  | RAM               |
  |   BrowserContext |  <-- All data here
  |   Page           |
  | (freed on close) |
  +------------------+


PERSISTENT SESSION (--persistent or --profile):
  playwright-cli open https://example.com --persistent
  playwright-cli click e1
  playwright-cli close
         |
         v
  Browser profile saved to disk. Data SURVIVES close.
  Next `open` in same session restores previous state.

  +------------------+     +-------------------------+
  | RAM               |     | DISK                    |
  |   BrowserContext |<--->|  ~/.playwright-cli/      |
  |   Page           |     |  profiles/default/       |
  +------------------+     |    Cookies.db           |
                           |    Local Storage/       |
                           |    History             |
                           |    Cache/              |
                           +-------------------------+


STORAGE STATE FILE (state-save / state-load):
  playwright-cli state-save auth.json    # export snapshot of current state
  playwright-cli state-load auth.json    # import into current context

  auth.json:
  +-----------------------------+
  | {                           |
  |   "cookies": [...],         |
  |   "origins": [              |
  |     {                       |
  |       "origin": "example",  |
  |       "localStorage": [...] |
  |     }                       |
  |   ]                         |
  | }                           |
  +-----------------------------+
  Portable between sessions and machines.


Legend:
  <--->   Bidirectional data flow (read and write)
  ---->   One-way data flow
```

---

## 7. Session Architecture

### 7.1 Session Isolation Model

A "session" in `playwright-cli` corresponds to a Playwright `BrowserContext`. Understanding what a `BrowserContext` is requires a browser analogy:

```
Physical Browser Window Analogy:
=================================

  Regular Window       Incognito Window      Another Incognito
  (your normal tabs)   (separate cookies)    (yet another context)
  +-----------------+  +-----------------+  +-----------------+
  | Tab 1: gmail    |  | Tab 1: github   |  | Tab 1: twitter  |
  | Tab 2: docs     |  |                 |  |                 |
  |                 |  | Cookies:        |  | Cookies:        |
  | Cookies:        |  |   github=xyz    |  |   (none)        |
  |   gmail=abc     |  |                 |  |                 |
  |   docs=def      |  | No access to   |  | No access to   |
  +-----------------+  | regular cookies |  | other windows   |
                       +-----------------+  +-----------------+

playwright-cli Session Analogy:
=================================

  Session 'default'    Session 'auth'        Session 'scraper'
  +-----------------+  +-----------------+  +-----------------+
  | BrowserContext  |  | BrowserContext  |  | BrowserContext  |
  |                 |  |                 |  |                 |
  | Tabs: [Page]    |  | Tabs: [Page]    |  | Tabs: [Page,   |
  |                 |  |                 |  |        Page]    |
  | Cookies: {}     |  | Cookies:        |  | Cookies: {}     |
  | localStorage: {}|  |   session=abc   |  | localStorage: {}|
  | IndexedDB: {}   |  | localStorage:   |  |                 |
  | History: []     |  |   user=alice    |  | History: [      |
  |                 |  | History: [      |  |   /page1        |
  |                 |  |   /login        |  |   /page2        |
  |                 |  |   /dashboard    |  | ]               |
  +-----------------+  | ]               |  +-----------------+
                       +-----------------+
```

### 7.2 Session Lifecycle State Machine

```
                  playwright-cli -s=name open <url>
                             |
                             v
                      +----------+
                      | CREATING |
                      | Browser  |
                      | Process  |
                      +----------+
                             |
                   Browser ready signal
                             |
                             v
                       +--------+
              +-------->  OPEN  |<---------+
              |        +--------+          |
              |             |              |
              |     Commands execute       |
              |     (click, fill, goto)    |
              |             |              |
              |       +----------+         |
              |       | EXECUTING|         |
              |       | Command  |         |
              |       +----------+         |
              |             |              |
              |     Command completes      |
              |     Snapshot generated     |
              |             |              |
              +-------------+              |
                                           |
     playwright-cli -s=name close          |
              |                            |
              v                            |
       +----------+                        |
       | CLOSING  |    playwright-cli      |
       | Context  |    -s=name open  ------+
       | Browser  |    (re-open same session name)
       +----------+
              |
     BrowserContext.close() completes
              |
              v
       +----------+
       |  CLOSED  |
       | (session |
       | removed  |
       | from map)|
       +----------+
              |
     playwright-cli -s=name delete-data
              |
              v
       +----------+
       | DELETED  |
       | Profile  |
       | removed  |
       | from disk|
       +----------+


Legend:
  +------+   State
  ----->    Transition trigger
  (text)    Condition or action during transition
```

### In Claude Code

```
> How are sessions isolated from each other? What state is shared vs separate?

> What is the lifecycle of a session from open to close?

> What is the difference between an in-memory session and a persistent one?
```

---

## 8. Snapshot System

### 8.1 Why Snapshots Instead of Screenshots?

A screenshot is a pixel array. An AI model (or any program) that receives a screenshot must perform visual recognition to understand what is on the screen. This is:
- Computationally expensive
- Error-prone (text may be misread)
- Inaccessible to blind users and screen readers
- Not directly actionable (you can't click "the 3rd button from the left at pixel (320,440)")

A YAML snapshot is a structured semantic description. It is:
- Small (text, not image data)
- Precise (exact element names, roles, and states)
- Directly actionable (ref `e3` means "the submit button")
- Deterministic (same page always produces same snapshot content)

### 8.2 Accessibility Tree vs. HTML

```
HTML (raw markup):                Accessibility Tree (semantic view):
===================               ================================

<div class="container">           RootWebArea "Login"
  <div class="header">              heading "Login" level=1
    <h1>Login</h1>                  textbox "Email" (required)
  </div>                            textbox "Password" (required)
  <form>                            button "Sign In" (not disabled)
    <label for="e">Email</label>    link "Forgot Password?"
    <input id="e" type="email">     link "Create Account"
    <label for="p">Password</label>
    <input id="p" type="password">
    <button type="submit">Sign In
    </button>
    <a href="/forgot">Forgot...
    <a href="/signup">Create...
  </form>
</div>

The accessibility tree:                The YAML snapshot:
- Strips visual-only markup           - Lists only semantically
- Flattens nesting that doesn't         meaningful elements
  convey meaning                      - Assigns stable refs
- Preserves roles (button,            - Each ref maps to a
  textbox, heading, link)               specific interactive element
- Preserves names (the text           - Agent uses refs for
  that identifies each element)         subsequent commands
```

### 8.3 Element Reference Assignment Rules

```
Elements that RECEIVE refs:                Elements that do NOT get refs:
================================           ==============================
- Interactive elements:                    - Pure layout divs
    textbox, button, link,                 - Decorative images
    checkbox, radio, select,               - Non-interactive spans
    slider, spinbutton                     - Structural containers
                                               (header, footer, nav)
- Visible text content                       unless they contain
  that provides context                      interactive children

- Form elements (all types)

Assignment order:
  Refs are assigned sequentially (e1, e2, e3...)
  in document order (top to bottom, left to right).

  The same semantic element always gets the same ref
  WITHIN a single page load, but refs are NOT stable
  across navigations or major DOM mutations.
```

### In Claude Code

```
> Why does playwright-cli use text snapshots instead of screenshots?

> Show me an example of what a snapshot looks like and explain the element refs

> How is the accessibility tree different from raw HTML?
```

---

## 9. Configuration System

### 9.1 Configuration Hierarchy

```
                LOWEST PRIORITY
                ================
+--------------------------------------------------+
| BUILT-IN DEFAULTS (hardcoded in Playwright)      |
|                                                  |
|   browser: chromium                              |
|   headed: false                                  |
|   persistent: false (in-memory only)             |
|   timeout: 30000ms (30 seconds)                  |
|   snapshotDir: ".playwright-cli"                 |
+--------------------------------------------------+
                      |
                      | Overridden by
                      v
+--------------------------------------------------+
| ENVIRONMENT VARIABLES                            |
|                                                  |
|   PLAYWRIGHT_MCP_BROWSER=firefox                 |
|   PLAYWRIGHT_MCP_HEADED=1                        |
|   PLAYWRIGHT_CLI_SESSION=my-default-session      |
|   PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST=...       |
|     (test isolation - redirects data storage)   |
+--------------------------------------------------+
                      |
                      | Overridden by
                      v
+--------------------------------------------------+
| CONFIG FILE (playwright-cli.json)                |
|                                                  |
|   Searched in current working directory.         |
|   Can be specified with --config=path flag.      |
|                                                  |
|   Sections:                                      |
|     browser:   engine, headed, viewport          |
|     network:   timeout, proxy settings           |
|     output:    snapshot directory, format        |
|     codegen:   test generation settings          |
+--------------------------------------------------+
                      |
                      | Overridden by
                      v
+--------------------------------------------------+
| COMMAND-LINE FLAGS (highest priority)            |
|                                                  |
|   playwright-cli open                            |
|     --browser=webkit                             |
|     --headed                                     |
|     --persistent                                 |
|     --profile=/custom/path                       |
|     --config=./my-config.json                    |
|     -s=session-name                              |
|                                                  |
|   These win over everything else.                |
+--------------------------------------------------+
                HIGHEST PRIORITY
```

---

## 10. Skills System

### 10.1 What Are Skills?

Skills are structured markdown files that teach coding agents (Claude Code, GitHub Copilot, etc.) what a tool can do and how to use it. They are the "documentation" layer between the tool and the AI.

Think of skills as the equivalent of a well-written man page, but structured so that an AI can reliably parse and act on the instructions.

### 10.2 Skills Directory Structure

```
playwright-cli-main/
|
+-- skills/                              (committed to git)
|   +-- playwright-cli/
|       +-- SKILL.md                     (main skill file)
|       +-- references/                  (7 detailed guides)
|           +-- request-mocking.md
|           +-- running-code.md
|           +-- session-management.md
|           +-- storage-state.md
|           +-- test-generation.md
|           +-- tracing.md
|           +-- video-recording.md
|
+-- .claude/                             (local, for Claude Code)
|   +-- skills/
|       +-- dev/                         (development workflows)
|       |   +-- SKILL.md
|       |   +-- roll.md
|       +-- playwright-cli/              (generated by install --skills)
|           +-- SKILL.md                 (same content as skills/)
|           +-- references/              (same content as skills/)
|
+-- .claude-plugin/                      (Claude plugin registry)
    +-- plugin.json                      (plugin metadata)
    +-- marketplace.json                 (marketplace listing)


KEY DISTINCTION:
  skills/           -> committed to git, for repository consumers
  .claude/skills/   -> local/generated, for Claude Code during development
```

### 10.3 Skill File Structure

The `SKILL.md` file has a YAML front matter header followed by markdown body:

```markdown
---
name: playwright-cli
description: Automates browser interactions...
allowed-tools: Bash(playwright-cli:*)
---

# Browser Automation with playwright-cli

## Quick start
[commands and examples]

## Commands
[full command reference]
```

The `allowed-tools: Bash(playwright-cli:*)` front matter is a security boundary. It tells the coding agent: "When using this skill, you may only run Bash commands that start with `playwright-cli`." This prevents the skill from being used as a general shell execution mechanism.

### 10.4 Skills Update Lifecycle

```
+--------------------+       +-------------------+      +------------------+
| Playwright monorepo|       | scripts/update.js |      | skills/ in git   |
| (source of truth   |       |                   |      | (committed copy) |
| for CLI commands)  |       |                   |      |                  |
+--------------------+       +-------------------+      +------------------+
         |                           |                          |
         | New Playwright version    |                          |
         | adds/changes commands     |                          |
         v                           |                          |
+--------------------+               |                          |
| playwright npm     |               |                          |
| package updated    |               |                          |
| (internal skill    |               |                          |
| templates updated) |               |                          |
+--------------------+               |                          |
         |                           |                          |
         | Developer updates         |                          |
         | package.json version pin  |                          |
         | npm install               |                          |
         v                           |                          |
+--------------------+               |                          |
| node playwright-   |               |                          |
| cli.js install     |               |                          |
| --skills           |               |                          |
| (generates fresh   |               |                          |
| .claude/skills/)   |               |                          |
+--------------------+               |                          |
         |                           |                          |
         | node scripts/update.js    |                          |
         v                           v                          |
+--------------------+       +-------------------+              |
| .claude/skills/    |------>| Copies generated  |              |
| playwright-cli/    | read  | skills to skills/ |              |
| (generated, fresh) |       | Cleans up .claude |              |
+--------------------+       | /skills/          |              |
                             +-------------------+              |
                                      |                         |
                                      | git commit              |
                                      v                         v
                             +-------------------------------------------+
                             | skills/ updated in git repo               |
                             | README.md updated to match                |
                             | PR submitted, CI runs, merged             |
                             +-------------------------------------------+


Legend:
  ----->   Data flow
  (text)   Description of data or action
```

### In Claude Code

```
> Read the skill files and explain their structure

> What does the allowed-tools directive do?

> Walk me through what happens when a developer runs "node scripts/update.js"
  after a Playwright version bump
```

---

## 11. Build and CI/CD Pipeline

### 11.1 Repository Branching Model

```
  Feature branches --> main --> (GitHub Release) --> npm registry
                         |
                         v
                    CI runs on
                    every push
                    and PR
```

### 11.2 CI Workflow (`.github/workflows/ci.yml`)

```
Trigger: push to main, or pull_request targeting main
          |
          v
+-------------------------------------------------------+
| Matrix Strategy: fail-fast=false                     |
| Runs 3 parallel jobs (one per OS):                   |
|                                                      |
|  +------------------+  +------------------+  +----+ |
|  | ubuntu-latest    |  | macos-15         |  |    | |
|  |                  |  |                  |  |win | |
|  | 1. checkout@v4   |  | 1. checkout@v4   |  |lat | |
|  | 2. setup-node@v4 |  | 2. setup-node@v4 |  |est | |
|  |    node: '20'    |  |    node: '20'    |  |    | |
|  |    cache: 'npm'  |  |    cache: 'npm'  |  |(sa | |
|  | 3. npm ci        |  | 3. npm ci        |  |me  | |
|  | 4. npm run test  |  | 4. npm run test  |  |ste | |
|  +------------------+  +------------------+  |ps) | |
|                                              +----+ |
+-------------------------------------------------------+
          |
          | All 3 must pass for CI to be green
          v
   Merge allowed (if branch protection configured)


Key CI details:
  npm ci vs npm install:
    'npm ci' reads package-lock.json exactly, no version resolution.
    Equivalent to a reproducible build - same packages every time.
    Faster than npm install on CI because it skips resolution logic.

  cache: 'npm':
    GitHub Actions caches the npm cache directory (~/.npm).
    Subsequent runs download only changed packages.
    Cache key is based on package-lock.json hash.

  fail-fast: false:
    If ubuntu fails, macos and windows still run.
    Useful to see platform-specific failures independently.
```

### 11.3 Publish Workflow (`.github/workflows/publish.yml`)

```
Trigger: GitHub Release published (manual release creation)
          OR workflow_dispatch (manual trigger from GitHub UI)
          |
          | Note: Automatic publish only fires for 'release' events.
          | workflow_dispatch runs the job regardless.
          |
          v
+-------------------------------------------------------+
| Job: publish-npm                                     |
| Runs on: ubuntu-latest                               |
|                                                      |
| Permissions:                                         |
|   contents: read      (clone the repo)              |
|   id-token: write     (OIDC token for npm auth)     |
|                                                      |
| Steps:                                               |
| 1. checkout@v5         (clone repo)                 |
| 2. setup-node@v5                                    |
|      node-version: 20                               |
|      registry-url: https://registry.npmjs.org/      |
|      (Configures NODE_AUTH_TOKEN for npm)           |
| 3. npm install -g npm@latest                        |
|    (Ensures OIDC publishing support, needs npm 11.5+)|
| 4. npm ci              (install exact dependencies) |
| 5. npm publish         (publish to npm registry)    |
+-------------------------------------------------------+

OIDC Authentication Explained (for C/Java developers):
  Traditional approach: Store an npm token as a GitHub Secret.
    Problem: Long-lived tokens are a security risk.

  OIDC approach: No stored secrets at all.
    1. GitHub Actions requests a short-lived JWT (JSON Web Token)
       from GitHub's OIDC provider.
    2. JWT proves "this job was triggered by github.com/microsoft/
       playwright-cli for a release event."
    3. npm registry validates the JWT directly with GitHub.
    4. npm grants publish access for this specific job run only.
    5. Token expires automatically; cannot be stolen and reused.

  This is analogous to certificate-based SSH authentication
  vs password-based authentication.
```

---

## 12. Testing Architecture

### 12.1 Test Design Philosophy

The tests use **black-box integration testing**: the test does not import or call any functions from the CLI source. Instead, it spawns the CLI as a child process and observes only its external behavior (stdout, stderr, exit code).

This is a deliberate choice that mirrors real-world usage:
- If the CLI works correctly as a spawned process, it works correctly for users
- Tests remain valid even if internal implementation changes completely
- No coupling between test code and implementation code

### 12.2 Test Infrastructure

```
tests/integration.spec.ts structure:
=====================================

CliResult type:
  {
    output: string,    // what CLI printed to stdout
    error: string,     // what CLI printed to stderr
    exitCode: number   // 0 = success, non-zero = failure
  }

runCli() helper function:
  Parameters: ...args (spread of string arguments)
  Returns: Promise<CliResult>

  Implementation:
    1. Resolves full path to playwright-cli.js
    2. Calls child_process.spawn(node, [cliPath, ...args])
    3. Sets PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST env var
       to isolate test data from developer's home directory
    4. Collects all stdout chunks into a string
    5. Collects all stderr chunks into a string
    6. Waits for 'close' event with exit code
    7. Resolves Promise with { output, error, exitCode }


Test case pattern:
  test('description', async ({}) => {
    const result = await runCli('command', 'args...');
    expect(result).toEqual(expect.objectContaining({
      output: expect.stringContaining('expected text'),
      exitCode: 0,
    }));
  });

  Note: async ({}) => {} is a test function with an empty destructure.
  The {} destructs the test fixtures object (from @playwright/test).
  No fixtures are used in these tests because the browser is controlled
  via the CLI child process, not via Playwright's fixture system.
```

### 12.3 Test Environment Isolation

```
Without isolation:                    With PLAYWRIGHT_CLI_INSTALLATION_FOR_TEST:
==================                    ==========================================

playwright-cli stores data at:        playwright-cli stores data at:
~/.playwright-cli/                    /tmp/test-output-dir/  (per-test temp dir)
  sessions/                             sessions/
  profiles/                             profiles/
  snapshots/                            snapshots/

Problem: Tests would                  Result: Each test gets a clean
pollute developer's home              empty directory. Tests cannot
directory and potentially             interfere with each other or
conflict with real browser            with the developer's environment.
sessions.
```

### 12.4 Running Tests

```bash
# Run all tests (locally, unlimited parallelism)
npm test

# Run with specific reporter
npx playwright test --reporter=dot

# Run a specific test file
npx playwright test tests/integration.spec.ts

# Run in headed mode (to observe browser visually)
npx playwright test --headed

# Run with specific number of workers
npx playwright test --workers=1
```

### In Claude Code

```
> Read the test file and explain the testing strategy

> How does test isolation work? What prevents tests from interfering with
  each other?

> Show me an example test and explain each line
```

---

## 13. Extension Points

This section describes where a developer can add new capabilities to the system.

### 13.1 Adding New CLI Commands

New commands are implemented in the Playwright monorepo, not in this repository:

```
Source location: github.com/microsoft/playwright
  packages/playwright/src/mcp/terminal/

To add a new command:
  1. Clone the Playwright monorepo
  2. Add command handler in the terminal/ directory
  3. Register the command in the dispatch table
  4. Add documentation to skill templates
  5. Submit PR to Playwright monorepo
  6. After merge and release, update playwright dependency
     in this repository's package.json
  7. Run scripts/update.js to update skills
```

### 13.2 Adding New Test Cases

Tests live in this repository and can be added directly:

```
To add a new integration test:
  1. Open tests/integration.spec.ts
  2. Add a new test() block:

     test('new feature works', async ({}) => {
       const result = await runCli('new-command', '--flag');
       expect(result).toEqual(expect.objectContaining({
         output: expect.stringContaining('expected output'),
         exitCode: 0,
       }));
     });

  3. Run npm test to verify
  4. Submit PR

Test file location: tests/integration.spec.ts
Test runner config: playwright.config.ts
```

### 13.3 Adding New Skills Documentation

```
To add a new skills reference guide:
  1. Add to skills/playwright-cli/references/new-feature.md
  2. Link from skills/playwright-cli/SKILL.md:
     * **New feature** [references/new-feature.md](references/new-feature.md)

  Note: Skills are generated from Playwright's internal templates.
  For changes to persist through the update script, the source
  templates in the Playwright monorepo must be updated as well.
  Direct edits here will be overwritten by the next update run.
```

### 13.4 Supporting New Coding Agents

```
Current support:
  - Claude Code (.claude/skills/ directory)
  - Generic (skills/ directory with markdown files)

To add support for a new agent (e.g., a hypothetical "AgentX"):
  1. Understand AgentX's skill/plugin specification format
  2. Implement a generator in the Playwright monorepo's install command
     OR manually create AgentX-format files in this repository
  3. Add the files to the appropriate directory:
     - If AgentX reads from .agentx/skills/: create that directory
     - If AgentX has its own format: convert SKILL.md content
  4. Update scripts/update.js to copy generated files to the right place
  5. Document in README.md
```

### 13.5 Configuration Extension

```
To add new configuration options:
  1. Options are defined in the Playwright monorepo
  2. Add new keys to playwright-cli.json schema in Playwright source
  3. Implement the option's effect in the CLI client code
  4. Add PLAYWRIGHT_MCP_* environment variable support if applicable
  5. Document in skills/playwright-cli/SKILL.md

Local configuration for development:
  playwright-cli.json in the project root is NOT committed.
  Each developer/agent creates their own as needed.
```

### In Claude Code

```
> Where would I add a new integration test? Show me the pattern to follow.

> How do I add a new skill reference guide? What files need to change?

> Walk me through the process of adding a new configuration option
```

---

## 14. Technology Stack

### 14.1 Runtime: Node.js

Node.js is a JavaScript runtime built on Chrome's V8 engine. For C/Java developers:

```
Java analogy:               Node.js reality:
=============               ================
JVM                         V8 JavaScript engine (+ Node.js APIs)
.jar file                   .js file (or npm package)
java -jar app.jar           node app.js
Maven/Gradle                npm (Node Package Manager)
pom.xml                     package.json
.m2 local repo              node_modules/ directory
mvn install                 npm install
mvn compile                 (no separate compile step - JS is interpreted)
mvn test                    npm test
java.io.File                Node.js 'fs' module
java.net.Socket             Node.js 'net' module
Thread                      (mostly single-threaded, async I/O instead)
Future<T>                   Promise<T>
CompletableFuture           async/await
```

Key Node.js concepts used in this project:
- `require()` — CommonJS module system (equivalent to `#include` or `import`)
- `async/await` — asynchronous programming without callback hell
- `child_process.spawn()` — create OS child processes
- `process.argv` — command-line arguments array
- `process.env` — environment variables map
- `process.exit(code)` — exit with status code

### 14.2 Package Manager: npm

npm (Node Package Manager) serves the same role as Maven/Gradle for JavaScript:

```
package.json            pom.xml / build.gradle
package-lock.json       pom.xml's resolved dependency tree
node_modules/           ~/.m2/repository/ (but local per project)
npm install             mvn install
npm ci                  mvn install with exact versions (reproducible)
npm publish             mvn deploy
npm run <script>        mvn exec:java or gradle run
```

The `package-lock.json` file records the exact version and checksum of every installed package, including transitive dependencies. This ensures reproducible builds: `npm ci` installs exactly what is in `package-lock.json`, never doing version resolution.

### 14.3 TypeScript

TypeScript is a superset of JavaScript that adds static type checking. Files with `.ts` extension are TypeScript; they must be compiled to `.js` before running. In this project:

```
TypeScript files:                     Compiled to JavaScript:
================                      =====================
playwright.config.ts                  (compiled by @playwright/test internally)
tests/integration.spec.ts             (compiled by @playwright/test internally)

Note: playwright-cli.js is plain JavaScript (not TypeScript).
@playwright/test handles TypeScript compilation transparently
when running tests.
```

TypeScript types used in the test:
```typescript
type CliResult = {
  output: string;    // stdout content
  error: string;     // stderr content
  exitCode: number | null;  // null if process was killed
};
```

The `number | null` union type is TypeScript's way of expressing "this can be a number OR null" — similar to `Optional<Integer>` in Java.

### 14.4 Playwright

Playwright is a browser automation library originally developed by the same team that created Puppeteer at Google. Key architectural concepts:

```
Browser        One browser process (Chromium, Firefox, or WebKit)
               Multiple browsers can run simultaneously.

BrowserContext Isolated browser session within a browser process.
               Like an incognito window. Multiple contexts per browser.
               Each playwright-cli session is one BrowserContext.

Page           One browser tab within a context.
               playwright-cli maintains one active Page per session
               (though multi-tab workflows are supported via tab-* commands).

Locator        A reference to DOM elements, resolved lazily.
               playwright-cli translates ref strings (e1, e2) to Locators.

CDP            Chrome DevTools Protocol. A JSON-over-WebSocket API
               built into Chromium (and by extension Chrome, Edge).
               Firefox and WebKit have their own equivalent protocols
               that Playwright's engine adapts to.
```

### 14.5 YAML

YAML ("YAML Ain't Markup Language") is a human-readable data serialization format. It is used for snapshot files because:
- It is more readable than JSON (no quotes around keys, no curly braces)
- It supports comments
- It maps naturally to the tree structure of accessibility trees
- It is widely supported in all programming languages

```yaml
# Example snapshot content (simplified):
- page: https://example.com/login
- title: Sign In
- elements:
  - role: heading
    name: "Sign In"
    level: 1
  - role: textbox
    name: "Email"
    ref: e1
    required: true
  - role: textbox
    name: "Password"
    ref: e2
    required: true
  - role: button
    name: "Sign In"
    ref: e3
```

### 14.6 GitHub Actions

GitHub Actions is a CI/CD platform integrated into GitHub. Workflows are YAML files in `.github/workflows/`. Each workflow defines triggers (events) and jobs (sequences of steps). Jobs run in containers (ubuntu-latest, windows-latest, macos-15) provided by GitHub.

Runners are ephemeral: each job starts with a fresh OS image. State does not persist between jobs unless explicitly uploaded (e.g., as artifacts) and downloaded.

---

## 15. Glossary

**Accessibility Tree**
A structured, hierarchical representation of a web page's semantic content, maintained by the browser. Similar in concept to an AST (Abstract Syntax Tree) for code, but for UI elements. Used by screen readers and Playwright's snapshot system.

**BrowserContext**
A Playwright abstraction for an isolated browser environment. Analogous to an incognito window — separate cookies, storage, and browsing history from all other contexts. Each playwright-cli session corresponds to one BrowserContext.

**CDP (Chrome DevTools Protocol)**
A JSON-based remote procedure call protocol implemented by Chromium-based browsers. Playwright uses CDP to send commands to (and receive events from) browser processes. Firefox and WebKit have analogous protocols.

**Coding Agent**
An AI system (such as Claude Code, GitHub Copilot Agent, etc.) that can autonomously execute terminal commands to accomplish programming tasks. playwright-cli is designed specifically for use by these agents.

**Daemon Process**
A long-running background process. In playwright-cli's architecture, a daemon maintains open browser sessions between individual CLI invocations. Analogous to a server process that clients connect to. The daemon is transparent to users.

**DevDependency**
A dependency that is needed to build or test the project but is NOT required to run the project in production. In `package.json`, these appear in `devDependencies`. `npm install --production` skips these.

**Element Reference (ref)**
A short string (e1, e2, e3...) that uniquely identifies an interactive element in the current page snapshot. Refs are assigned after each command and can be used as arguments to subsequent commands (e.g., `playwright-cli click e3`).

**Headless Mode**
Running a browser without a visible UI window. This is the default for playwright-cli because it is faster and works in server/CI environments without a display. Headed mode (`--headed`) shows the browser window.

**IPC (Inter-Process Communication)**
Mechanisms for separate OS processes to communicate. Examples include sockets, pipes, and shared memory. playwright-cli uses IPC to communicate between CLI invocations and the persistent daemon process.

**minimist**
A minimal JavaScript library for parsing command-line arguments. Converts an array like `['--browser=firefox', '-s=name', 'click', 'e1']` into an object like `{ browser: 'firefox', s: 'name', _: ['click', 'e1'] }`.

**MCP (Model Context Protocol)**
The protocol framework used internally by Playwright for its CLI/agent integration. The source directory `src/mcp/terminal` in the Playwright monorepo reflects this.

**npm (Node Package Manager)**
The package manager for Node.js. Handles installing dependencies, running scripts, and publishing packages to the npm registry (npmjs.com).

**OIDC (OpenID Connect)**
An authentication protocol built on OAuth 2.0. Used in the publish workflow so GitHub Actions can authenticate to npm without storing long-lived secret tokens.

**Page**
A Playwright abstraction for a single browser tab. Provides methods for navigation (`goto`), interaction (`click`, `fill`), and introspection (`title`, `content`).

**Persistent Session**
A playwright-cli session where browser profile data (cookies, localStorage, history) is written to disk and survives the `close` command. Created with `playwright-cli open --persistent`.

**Shebang**
The `#!` characters at the start of a script file, followed by the path to the interpreter. On Unix systems, when an executable file starts with `#!/usr/bin/env node`, the OS uses Node.js to run the file.

**Skill**
A structured markdown file that teaches a coding agent what tools and commands are available and how to use them. Skills are installed into agent-specific directories (e.g., `.claude/skills/`) so the agent discovers them automatically.

**Snapshot**
A YAML-formatted text file capturing the semantic state of the current browser page, including element references. Generated automatically after each playwright-cli command.

**Transitive Dependency**
A dependency of a dependency. If package A depends on B, and B depends on C, then C is a transitive dependency of A. `package-lock.json` records all transitive dependencies with exact versions.

**Worker (in testing)**
A parallel test execution context. `@playwright/test` can run multiple tests simultaneously by spawning multiple worker processes. The `workers` setting in `playwright.config.ts` controls how many run concurrently.

**YAML (YAML Ain't Markup Language)**
A human-readable data serialization format. Used for snapshot files and configuration. Indent-sensitive like Python. Key-value pairs with `:`, lists with `-`.

---

*This document reflects the architecture of playwright-cli version 0.1.1 with Playwright 1.59.0-alpha as of February 2026.*
*Core CLI implementation: github.com/microsoft/playwright/tree/main/packages/playwright/src/mcp/terminal*
