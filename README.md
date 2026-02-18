# playwright-cli (enhanced documentation fork)

> **This is a clone of Microsoft's [`@playwright/cli`](https://github.com/microsoft/playwright-cli) enhanced with comprehensive documentation, including AI workflow guides for coding agents like Claude Code.**

The original repo provides the CLI source code and npm package. This fork adds:

- **[User Guide](docs/USER_GUIDE.md)** — 10 hands-on use cases from hello world to multi-session automation
- **[Developer Guide](docs/DEVELOPER_GUIDE.md)** — complete contributor guide for the JavaScript/TypeScript ecosystem
- **[Architecture Guide](docs/ARCHITECTURE.md)** — deep dive into the thin-wrapper design and daemon pattern
- **[AI Workflows](docs/AI_WORKFLOWS.md)** — 25 production-ready browser automation workflows with bash scripts
- **[Claude Code integration](#using-playwright-cli-with-claude-code)** — natural language browser automation via skill system
- **[Test transcripts](outputs/)** — real Claude Code session transcripts demonstrating playwright-cli in action

Original repo: https://github.com/microsoft/playwright-cli

---

> A CLI wrapper around Playwright for browser automation, optimized for coding agents like Claude Code and GitHub Copilot.

[![npm version](https://img.shields.io/npm/v/@playwright/cli)](https://www.npmjs.com/package/@playwright/cli)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Node.js 18+](https://img.shields.io/badge/node-%3E%3D18-brightgreen)](https://nodejs.org/)
[![Playwright](https://img.shields.io/badge/powered%20by-Playwright-45ba4b)](https://playwright.dev)

---

## Table of Contents

- [What is playwright-cli?](#what-is-playwright-cli)
- [playwright-cli vs Playwright MCP](#playwright-cli-vs-playwright-mcp)
- [Key Features](#key-features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Using playwright-cli with Claude Code](#using-playwright-cli-with-claude-code)
- [Quick Start: 5-Minute Guide](#quick-start-5-minute-guide)
- [Headed vs Headless Operation](#headed-vs-headless-operation)
- [Sessions](#sessions)
- [Monitoring with `playwright-cli show`](#monitoring-with-playwright-cli-show)
- [Understanding Snapshots and Refs](#understanding-snapshots-and-refs)
- [Command Reference](#command-reference)
  - [Core Commands](#core-commands)
  - [Navigation](#navigation)
  - [Keyboard](#keyboard)
  - [Mouse](#mouse)
  - [Save As](#save-as)
  - [Tabs](#tabs)
  - [Storage](#storage)
  - [Network Mocking](#network-mocking)
  - [DevTools](#devtools)
  - [Session Management](#session-management)
- [Configuration File](#configuration-file)
- [Environment Variables](#environment-variables)
- [Skills Installation for Agent Integration](#skills-installation-for-agent-integration)
- [Specific Task Guides](#specific-task-guides)
- [Running Tests](#running-tests)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## What is playwright-cli?

### The building blocks: browsers, automation, and CLIs

A **web browser** (Chrome, Firefox, Safari) is software that downloads and displays web pages.
Normally a human sits at a keyboard and controls it. **Browser automation** means writing code that
controls the browser instead — clicking buttons, filling in forms, taking screenshots — all without
a human.

**Playwright** is a library made by Microsoft that makes browser automation easy. It can drive
Chromium, Firefox, and WebKit browsers. Developers use it to write automated tests and scraping
scripts in JavaScript, Python, Java, and other languages.

A **CLI** (Command-Line Interface) is a program you run by typing commands in a terminal (the black
window where you compile C++ programs). Instead of calling library functions inside a program, you
run short shell commands like:

```
playwright-cli open https://example.com
playwright-cli click e3
playwright-cli screenshot
```

**playwright-cli** wraps the full Playwright engine behind these short shell commands. Each command
connects to a running browser, performs one action, and exits. Your browser session stays alive
between calls so you can build up complex workflows command by command.

### What are coding agents?

A **coding agent** is an AI assistant (like Claude Code or GitHub Copilot Workspace) that can read
your codebase, reason about tasks, and take actions — including running shell commands — to complete
work. When you ask Claude Code to "write a Playwright test for the login page", it can run
`playwright-cli` commands directly to explore the page, discover element references, and verify its
work, all without leaving your terminal.

playwright-cli is specifically optimized for this agent-plus-human workflow.

---

## playwright-cli vs Playwright MCP

Microsoft also makes **Playwright MCP**, which exposes Playwright through the Model Context Protocol.
Both tools automate browsers for AI agents, but they make different trade-offs.

### The core difference: token efficiency

Every word sent to an AI model costs **tokens** — think of tokens as the AI's working memory.
Context windows (the amount the AI can hold in mind at once) are limited, and loading heavy tool
schemas eats into that budget fast.

```
Playwright CLI skill loaded into agent context: ~68 tokens
Playwright MCP tools loaded into agent context: ~3,600 tokens
```

That 50x difference matters when your agent also needs to hold a large codebase, test files, and
reasoning steps in context simultaneously.

### When to use which

| Situation | Best choice |
|-----------|-------------|
| Coding agents (Claude Code, Copilot) with large codebases | **playwright-cli** |
| High-throughput automation inside tight context windows | **playwright-cli** |
| Simple bash scripts for end-to-end testing | **playwright-cli** |
| Exploratory autonomous agents that reason over page structure | **Playwright MCP** |
| Self-healing tests that need rich DOM introspection | **Playwright MCP** |
| Cross-platform standardized integrations (mobile/desktop/browser) | **Playwright MCP** |

From a real-world comparison: the same automation task used 16% of the context window with
playwright-cli vs 18% with MCP — and playwright-cli makes all advanced features (PDF, tracing, etc.)
available by default, while MCP restricts them to manage token costs.

Learn more: [Playwright MCP](https://github.com/microsoft/playwright-mcp)

---

## Key Features

- **Token-efficient** — the skill definition is tiny (~68 tokens); page data is never forced into
  the model context
- **Full Playwright engine** — all 52+ commands covering navigation, interaction, storage, network
  mocking, video, tracing, PDF generation
- **Multi-session support** — run several isolated browsers side by side with named sessions
- **State persistence** — optionally persist cookies and storage across browser restarts
- **Visual monitoring dashboard** — watch your agent's browser sessions live with `playwright-cli show`
- **Test code generation** — every action produces the equivalent Playwright TypeScript code
- **Agent-ready skills** — install structured skill files that Claude Code and GitHub Copilot
  understand natively
- **Cross-platform** — Windows, macOS, Linux
- **Config file + env vars** — flexible configuration without hard-coded values

---

## Prerequisites

Before installing playwright-cli, you need:

### 1. Node.js 18 or newer

Node.js is a runtime that lets you execute JavaScript outside a browser — the same role the JVM
plays for Java programs. npm (Node Package Manager) comes bundled with Node.js and is how you
install JavaScript packages, similar to how `apt` or `brew` installs system packages.

**Check if you already have it:**

```bash
node --version
# Should print: v18.x.x or higher

npm --version
# Should print: 9.x.x or higher
```

**If you don't have Node.js:**

Go to https://nodejs.org and download the **LTS** (Long Term Support) version for your operating
system. Run the installer and follow the prompts. When the installer finishes, open a new terminal
window and run the version checks above.

### 2. A terminal

- **Windows**: Use Git Bash, WSL, or Windows Terminal with PowerShell
- **macOS/Linux**: Use Terminal or any shell

### 3. A coding agent (optional but recommended)

playwright-cli works perfectly well as a standalone CLI tool. If you also want to use it with an
AI coding agent, you'll need one installed:

- [Claude Code](https://docs.anthropic.com/claude-code) — Anthropic's coding agent (recommended)
- [GitHub Copilot](https://github.com/features/copilot) — GitHub's coding agent

---

## Installation

### Step 1: Install playwright-cli globally

The `-g` flag installs the package globally so the `playwright-cli` command is available everywhere
on your system, not just inside one project folder.

```bash
npm install -g @playwright/cli@latest
```

You will see npm downloading and installing the package. This may take a minute.

### Step 2: Install browser binaries

Playwright needs browser executables to drive. This command downloads Chromium (and optionally
Firefox and WebKit):

```bash
npx playwright install chromium
```

To install all three browsers:

```bash
npx playwright install
```

### Step 3: Verify the installation

```bash
playwright-cli --help
```

You should see a list of available commands. If you see a "command not found" error, see
[Troubleshooting](#troubleshooting).

### Local installation (alternative)

If you prefer not to install globally (or if the global install fails), install locally inside
a project folder:

```bash
mkdir my-automation && cd my-automation
npm init -y
npm install @playwright/cli
```

Then prefix every command with `npx`:

```bash
npx playwright-cli open https://example.com
npx playwright-cli click e1
```

---

## Using playwright-cli with Claude Code

Every command in this README can also be invoked through natural language in
[Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's AI coding agent for
the terminal. Instead of typing individual commands, you describe what you want and Claude Code
translates it into the correct playwright-cli commands.

### Setup

**Step 1 — Install Claude Code** (if you haven't already)

```bash
npm install -g @anthropic-ai/claude-code
```

**Step 2 — Install the playwright-cli skill** (choose one)

```bash
# Option A: Per-project skill
playwright-cli install --skills

# Option B: Global plugin
claude plugin add @playwright/cli
```

### What happens when the skill loads

When you start Claude Code, it discovers installed skills and matches them to your prompts.
The playwright-cli skill (`skills/playwright-cli/SKILL.md`) contains:

```yaml
name: playwright-cli
description: Automates browser interactions for web testing, form filling, screenshots...
allowed-tools: Bash(playwright-cli:*)
```

When Claude Code loads this skill, you'll see a line like:

```
● Skill(playwright-cli)
  ⎿  Successfully loaded skill · 1 tool allowed
```

This means Claude Code has read the skill definition and now has permission to run
`playwright-cli` commands via Bash. The `allowed-tools: Bash(playwright-cli:*)` directive
pre-authorizes these commands so you won't be prompted for each one.

> **Note:** The exact skill name shown (e.g., `playwright-cli`, `browser-use`, `agent-browser`)
> depends on how the skill was installed and whether you have custom skill wrappers. What matters
> is that the loaded skill grants `Bash(playwright-cli:*)` tool access.

**Step 3 — Start Claude Code and try it**

```bash
claude
```

```
> Open https://demo.playwright.dev/todomvc/, add three todo items, check the
  first one off, and screenshot the result as todos.png
```

Claude Code reads the snapshot output, picks the right element refs, and runs each command
automatically.

### Important: ensuring Claude Code uses playwright-cli

If Claude Code has other browser tools available (such as MCP browser extensions), a generic
prompt like "open a website" may not use playwright-cli. To ensure playwright-cli is used:

**Option A — Mention it in your prompt** (simplest):

```
> Using playwright-cli, open https://example.com and take a screenshot
```

**Option B — Add a directive to your project's CLAUDE.md** (recommended for teams):

Add this line to your project's `CLAUDE.md` file:

```markdown
For all browser automation, use playwright-cli commands (not MCP browser tools).
```

Claude Code reads `CLAUDE.md` at the start of every session, so this ensures consistent routing.

**Option C — Use the skill name as a prefix**:

```
> Use playwright skills to test the login form on https://myapp.com
```

The phrase "playwright skills" triggers Claude Code to load the playwright-cli skill, which
contains the `allowed-tools: Bash(playwright-cli:*)` directive.

### Natural language instead of commands

```
Manual commands                              Claude Code prompt
─────────────────────────────────────        ────────────────────────────────────────
playwright-cli open https://example.com      "Go to example.com, search for
playwright-cli snapshot                       'playwright', and screenshot the
playwright-cli fill e5 "playwright"           results page as search.png"
playwright-cli press Enter
playwright-cli screenshot --filename=search.png
playwright-cli close
```

### Tips

- **Say what you want, not how.** Claude Code knows the commands.
- **Include URLs.** Claude Code cannot guess your site's address.
- **Ask for files.** "Save the screenshot as docs/hero.png" tells Claude Code where to write.
- **Claude Code handles refs.** It reads snapshots and picks element refs for you.
- **Chain tasks.** "Log in, navigate to settings, change the theme to dark mode, and screenshot."

---

## Quick Start: 5-Minute Guide

Let's automate the TodoMVC demo app — a classic to-do list web app used to demonstrate browser
automation.

### Step 1: Open a browser

```bash
playwright-cli open https://demo.playwright.dev/todomvc/ --headed
```

The `--headed` flag makes the browser window visible so you can watch what's happening. Without it,
the browser runs invisibly in the background (headless mode).

You will see output like:

```
### Page
- Page URL: https://demo.playwright.dev/todomvc/
- Page Title: React • TodoMVC
### Snapshot
[Snapshot](.playwright-cli/page-2026-02-18T12-00-00-000Z.yml)
```

### Step 2: Understand the snapshot

The **snapshot** is playwright-cli's way of describing the current page. Open the `.yml` file it
created, or run:

```bash
playwright-cli snapshot
```

The snapshot output looks something like this (simplified):

```
- textbox "What needs to be done?" [ref=e1]
- button "Toggle All" [ref=e2]
```

Each interactive element on the page gets a **ref** — a short label like `e1`, `e2`, `e21`. You
use these refs to target elements in subsequent commands. Think of them like line numbers: they
change when the page changes, so always take a fresh snapshot if you're unsure.

### Step 3: Add some todos

```bash
playwright-cli type "Buy groceries"
playwright-cli press Enter
playwright-cli type "Water flowers"
playwright-cli press Enter
playwright-cli type "Call the dentist"
playwright-cli press Enter
```

`type` sends keystrokes to whatever element is currently focused (the input box in this case).
`press Enter` submits the todo.

### Step 4: Take a fresh snapshot and check some boxes

```bash
playwright-cli snapshot
```

Look at the snapshot output for the checkboxes. They will have refs like `e21`, `e35`, etc.

```bash
playwright-cli check e21
playwright-cli check e35
```

### Step 5: Take a screenshot

```bash
playwright-cli screenshot --filename=todos.png
```

The screenshot is saved to `.playwright-cli/todos.png` (or the path you specify).

### Step 6: Close the browser

```bash
playwright-cli close
```

Congratulations — you just automated a browser from the command line. The same commands work inside
shell scripts, CI pipelines, and agent instructions.

### In Claude Code

The entire quick start above can be done with a single prompt:

```
> Open the TodoMVC demo at https://demo.playwright.dev/todomvc/ in headed mode.
  Add three todos: "Buy groceries", "Water flowers", "Call the dentist". Check
  off the first two. Take a screenshot called todos.png. Then close the browser.
```

---

## Headed vs Headless Operation

### Headless mode (default)

By default, playwright-cli runs the browser with no visible window. The browser process runs in the
background, invisible to you:

```
Your terminal ----command----> playwright-cli ----drives----> [invisible browser]
```

Headless mode is faster, uses less memory, and works on servers without displays. Use it in CI
pipelines and agent workflows.

```bash
playwright-cli open https://example.com
# Browser is invisible
```

### Headed mode

Adding `--headed` to `open` makes the browser window appear on screen. This is useful when:

- Debugging: you want to see exactly what is happening
- Learning: you want to watch the automation run
- Interacting: you want to take over from your agent

```bash
playwright-cli open https://example.com --headed
```

Once the browser is open, subsequent commands (`click`, `type`, etc.) work the same regardless of
whether the browser is headed or headless. The `--headed` flag only affects the `open` command.

### Mixing modes

You can open one session headed and another headless at the same time using [named sessions](#sessions):

```bash
playwright-cli -s=visible open https://example.com --headed
playwright-cli -s=background open https://example.com
```

---

## Sessions

### What is a session?

A **session** is a single browser instance managed by playwright-cli. Each session has its own:

- Cookies
- localStorage and sessionStorage
- IndexedDB
- Browsing history
- Open tabs

Sessions are how playwright-cli keeps the browser running between commands. When you run
`playwright-cli open`, it starts a browser. When you run `playwright-cli click e3`, it finds that
browser and sends the click. When you run `playwright-cli close`, it shuts the browser down.

```
playwright-cli open   ---> [browser starts, session created]
playwright-cli click  ---> [browser receives click, stays open]
playwright-cli type   ---> [browser receives keystrokes, stays open]
playwright-cli close  ---> [browser shuts down, session ends]
```

### The default session

When you don't specify a session name, commands use the **default** session. All the Quick Start
examples above used the default session.

### Named sessions

Named sessions let you run multiple browsers simultaneously, each completely isolated from the
others. Use the `-s=name` flag:

```bash
# Browser 1: logged in as admin
playwright-cli -s=admin open https://myapp.com/login

# Browser 2: logged in as regular user
playwright-cli -s=user open https://myapp.com/login

# Commands go to whichever session you specify
playwright-cli -s=admin fill e1 "admin@example.com"
playwright-cli -s=user fill e1 "user@example.com"
```

Name sessions descriptively so you can tell them apart:

```bash
# GOOD: purpose is clear
playwright-cli -s=github-auth open https://github.com
playwright-cli -s=staging-test open https://staging.myapp.com

# AVOID: generic names
playwright-cli -s=s1 open https://github.com
```

### In-memory vs persistent profiles

By default, browser profiles are kept **in memory**. Your cookies and storage survive across
multiple CLI commands within the same session, but are lost when the browser closes.

To save the profile to disk so it survives browser restarts, use `--persistent`:

```bash
playwright-cli open https://github.com --persistent
# Log in to GitHub...
playwright-cli close
# Later:
playwright-cli open https://github.com --persistent
# Still logged in!
```

For a specific directory:

```bash
playwright-cli open https://example.com --profile=/path/to/my/profile
```

### Setting a default session with an environment variable

When your coding agent runs inside a project, you want it to always use a named session for that
project so its browser stays isolated from other work. Set the `PLAYWRIGHT_CLI_SESSION` environment
variable:

```bash
# All playwright-cli commands in this shell will use the "todo-app" session
PLAYWRIGHT_CLI_SESSION=todo-app claude .
```

Or export it in your shell configuration:

```bash
export PLAYWRIGHT_CLI_SESSION=my-project
playwright-cli open https://example.com  # Uses "my-project" automatically
```

### Listing and managing sessions

```bash
playwright-cli list                     # List all active sessions
playwright-cli close-all                # Gracefully close all browsers
playwright-cli kill-all                 # Forcefully kill all browser processes
```

### In Claude Code

```
> Open two browser sessions: one called "admin" logged into https://myapp.com
  as admin@example.com, and one called "user" logged in as user@example.com.
  Screenshot both dashboards side by side.

> List all active browser sessions and close the ones I'm not using
```

---

## Monitoring with `playwright-cli show`

When your coding agent is running browser automation in the background, you can open a visual
dashboard to watch what it's doing:

```bash
playwright-cli show
```

This opens a browser window with two views:

**Session grid** — shows all active sessions grouped by workspace, each with:
- A live screencast preview of the browser
- The session name
- The current URL
- The page title

Click any session to zoom in.

**Session detail** — shows a full live view of a selected session with:
- A tab bar showing all open tabs
- Navigation controls (back, forward, reload, address bar)
- Full remote control — click into the viewport to take over mouse and keyboard input; press Escape
  to release control back to the agent

From the grid you can also close running sessions or delete saved data for inactive ones.

![playwright-cli show dashboard](https://github.com/user-attachments/assets/99df739d-106a-4520-b004-bb315db41da7)

---

## Understanding Snapshots and Refs

### What is a snapshot?

After every command, playwright-cli captures a **snapshot** of the browser's current state and
saves it as a YAML file. The snapshot describes every visible, interactive element on the page in a
structured, text-based format. This is what your coding agent reads to understand the page — not a
screenshot, not raw HTML, but a clean structured description.

```bash
playwright-cli goto https://example.com
```

Output:

```
### Page
- Page URL: https://example.com/
- Page Title: Example Domain
### Snapshot
[Snapshot](.playwright-cli/page-2026-02-18T12-00-00-000Z.yml)
```

### What is a ref?

Every interactive element in the snapshot gets a **ref** — a short, stable identifier like `e1`,
`e2`, `e15`, `e21`. Refs are assigned in document order (top to bottom, left to right).

Example snapshot excerpt:

```yaml
- textbox "Search":
    ref: e5
- button "Submit":
    ref: e6
- link "Home":
    ref: e7
```

You use refs as arguments to commands:

```bash
playwright-cli fill e5 "Playwright"
playwright-cli click e6
playwright-cli click e7
```

### Important: refs change when the page changes

Refs are assigned fresh each time a snapshot is taken. If you navigate to a new page, submit a
form, or the page updates dynamically, the refs change. Always take a fresh snapshot before acting
on elements if the page may have changed:

```bash
playwright-cli click e3          # Page changes after click
playwright-cli snapshot          # Take fresh snapshot to see new refs
playwright-cli fill e12 "value"  # Use refs from the NEW snapshot
```

### Taking snapshots on demand

```bash
playwright-cli snapshot                          # Print to stdout, save to timestamped file
playwright-cli snapshot --filename=before.yaml   # Save to a specific file
```

Use named snapshot files when the snapshot is a meaningful artifact — for example, saving a
"before" and "after" state as part of a test workflow. Use the default timestamped naming for
exploratory or debugging snapshots.

### Output files

Every playwright-cli command that interacts with a page produces up to **three files** in the
`.playwright-cli/` directory (created automatically in your current working directory):

| File | Pattern | Contents |
|------|---------|----------|
| **Snapshot** | `page-<timestamp>.yml` | Accessibility tree with element refs (e1, e2, ...) for use in subsequent commands |
| **Screenshot** | `page-<timestamp>.png` | Visual screenshot of the browser viewport |
| **Console log** | `console-<timestamp>.log` | Browser console messages (errors, warnings, `console.log` output) |

Example from a real session:

```
.playwright-cli/
├── console-2026-02-18T17-57-51-884Z.log   # Console: "Failed to load resource: 404 @ favicon.ico"
├── page-2026-02-18T17-57-52-274Z.yml      # Snapshot: heading "Example Domain", link "Learn more" [e6]
└── page-2026-02-18T17-58-02-724Z.png      # Screenshot: visual capture of example.com
```

- The **snapshot** (`.yml`) is the most important file for automation — it contains the element
  refs you need for `click`, `fill`, `select`, and other interaction commands.
- The **console log** (`.log`) is useful for debugging — it captures JavaScript errors, network
  failures, and application log output.
- The **screenshot** (`.png`) is produced by the `screenshot` command or any command that
  triggers a visual capture.

### In Claude Code

You never need to look up refs manually. Claude Code reads the snapshot and picks the right
elements:

```
> Go to https://example.com and click the "More information" link

> Fill out the search form on https://duckduckgo.com with "playwright cli"
  and press Enter
```

Claude Code runs `snapshot`, reads the element refs from the output, and uses them in the
next command — you just describe what you want to interact with by its visible label or purpose.

---

## Command Reference

### Core Commands

These are the commands you'll use most often.

```bash
playwright-cli open [url]               # Start a browser, optionally navigate to a URL
playwright-cli goto <url>               # Navigate to a URL in an already-open browser
playwright-cli close                    # Close the current browser session
playwright-cli snapshot                 # Capture the page state and get element refs
playwright-cli snapshot --filename=f    # Save snapshot to a specific file
```

**Interacting with elements** (all require a ref from a snapshot):

```bash
playwright-cli click <ref>              # Left-click an element
playwright-cli click <ref> right        # Right-click an element
playwright-cli dblclick <ref>           # Double-click an element
playwright-cli fill <ref> <text>        # Clear and type text into an input field
playwright-cli type <text>              # Type text into whatever is currently focused
playwright-cli hover <ref>              # Move the mouse over an element (triggers tooltips, etc.)
playwright-cli check <ref>              # Check a checkbox or radio button
playwright-cli uncheck <ref>            # Uncheck a checkbox or radio button
playwright-cli select <ref> <value>     # Select an option in a <select> dropdown
playwright-cli drag <startRef> <endRef> # Drag from one element and drop onto another
playwright-cli upload <file>            # Upload a file via the file picker dialog
```

**Page-level actions:**

```bash
playwright-cli eval <expression>        # Evaluate a JavaScript expression on the page
playwright-cli eval <expression> <ref>  # Evaluate JavaScript on a specific element
playwright-cli dialog-accept [text]     # Accept an alert/confirm/prompt dialog (optionally type text)
playwright-cli dialog-dismiss           # Dismiss a dialog (clicks Cancel)
playwright-cli resize <width> <height>  # Resize the browser window (e.g., 1920 1080)
```

**Difference between `fill` and `type`:**

- `fill e5 "hello"` clears the field first, then types. Use this for input fields and textareas.
- `type "hello"` sends keystrokes to whatever element currently has keyboard focus. Use this when
  you want to type into the active element without specifying a ref (for example, after pressing Tab
  to move focus).

### Navigation

```bash
playwright-cli go-back                  # Go to the previous page in browser history
playwright-cli go-forward               # Go forward in browser history
playwright-cli reload                   # Reload the current page
```

### Keyboard

Key names follow the [Playwright key naming convention](https://playwright.dev/docs/api/class-keyboard#keyboard-press),
which is the same as the browser's `KeyboardEvent.key` values.

```bash
playwright-cli press <key>              # Press and release a key
playwright-cli keydown <key>            # Press a key down (hold it)
playwright-cli keyup <key>              # Release a key
```

Common key names:

```bash
playwright-cli press Enter
playwright-cli press Tab
playwright-cli press Escape
playwright-cli press ArrowDown
playwright-cli press ArrowUp
playwright-cli press ArrowLeft
playwright-cli press ArrowRight
playwright-cli press Backspace
playwright-cli press Delete
playwright-cli press Space
playwright-cli press a                  # Individual letter keys (lowercase)
playwright-cli press F5
```

For keyboard shortcuts, use `keydown` and `keyup`:

```bash
playwright-cli keydown Control
playwright-cli press a                  # Select all (Ctrl+A)
playwright-cli keyup Control
```

### Mouse

These commands move and click the mouse at pixel coordinates rather than on named elements. Use
them when a click target is not an HTML element (for example, on a canvas).

```bash
playwright-cli mousemove <x> <y>        # Move mouse to pixel position (x, y)
playwright-cli mousedown                # Press left mouse button down
playwright-cli mousedown right          # Press right mouse button down
playwright-cli mousedown middle         # Press middle mouse button down
playwright-cli mouseup                  # Release left mouse button
playwright-cli mouseup right            # Release right mouse button
playwright-cli mousewheel <dx> <dy>     # Scroll the mouse wheel (dx=horizontal, dy=vertical)
```

Example — drag on a canvas at pixel level:

```bash
playwright-cli mousemove 100 200
playwright-cli mousedown
playwright-cli mousemove 300 400
playwright-cli mouseup
```

### Save As

```bash
playwright-cli screenshot               # Screenshot the full page, save to timestamped file
playwright-cli screenshot <ref>         # Screenshot a specific element
playwright-cli screenshot --filename=page.png   # Save screenshot to a specific filename
playwright-cli pdf                      # Save the current page as a PDF
playwright-cli pdf --filename=page.pdf  # Save PDF to a specific filename
```

Screenshots are saved as PNG files. PDFs use the page's print layout.

### Tabs

Tabs within a session share the same cookies and storage, just like tabs in a normal browser.

```bash
playwright-cli tab-list                 # List all open tabs (shows index, URL, title)
playwright-cli tab-new                  # Open a new empty tab
playwright-cli tab-new <url>            # Open a new tab and navigate to a URL
playwright-cli tab-select <index>       # Switch to a tab by its index (0-based)
playwright-cli tab-close                # Close the current tab
playwright-cli tab-close <index>        # Close a tab by its index
```

Example — compare two pages side by side:

```bash
playwright-cli open https://example.com
playwright-cli tab-new https://example.org
playwright-cli tab-list
# Tab 0: https://example.com | Example Domain
# Tab 1: https://example.org | Example Domain
playwright-cli tab-select 0
playwright-cli screenshot --filename=example-com.png
playwright-cli tab-select 1
playwright-cli screenshot --filename=example-org.png
playwright-cli close
```

### Storage

These commands let you read and write browser storage directly, which is useful for:

- Setting up authentication state before a test
- Verifying that your app stores data correctly
- Saving and restoring browser state across sessions

#### Storage State (full snapshot of all storage)

```bash
playwright-cli state-save               # Save all cookies + localStorage to a timestamped JSON file
playwright-cli state-save auth.json     # Save to a specific file
playwright-cli state-load auth.json     # Restore cookies + localStorage from a file
```

The saved JSON file contains:

```json
{
  "cookies": [
    {
      "name": "session_id",
      "value": "abc123",
      "domain": "example.com",
      "path": "/",
      "expires": 1735689600,
      "httpOnly": true,
      "secure": true,
      "sameSite": "Lax"
    }
  ],
  "origins": [
    {
      "origin": "https://example.com",
      "localStorage": [
        { "name": "theme", "value": "dark" },
        { "name": "user_id", "value": "12345" }
      ]
    }
  ]
}
```

**Security note:** Never commit state files that contain auth tokens. Add `*.auth-state.json` and
`auth.json` to your `.gitignore`.

#### Cookies

```bash
playwright-cli cookie-list                              # List all cookies
playwright-cli cookie-list --domain=example.com         # Filter by domain
playwright-cli cookie-list --path=/api                  # Filter by path
playwright-cli cookie-get <name>                        # Get one cookie's value
playwright-cli cookie-set <name> <value>                # Set a cookie
playwright-cli cookie-set <n> <v> --domain=example.com --httpOnly --secure --sameSite=Lax
playwright-cli cookie-set <n> <v> --expires=1735689600  # With Unix timestamp expiry
playwright-cli cookie-delete <name>                     # Delete a cookie
playwright-cli cookie-clear                             # Delete all cookies
```

#### localStorage

localStorage persists across page reloads but not across different origins (domains).

```bash
playwright-cli localstorage-list                        # List all localStorage items
playwright-cli localstorage-get <key>                   # Get one value
playwright-cli localstorage-set <key> <value>           # Set a value
playwright-cli localstorage-set theme dark              # String value
playwright-cli localstorage-set prefs '{"lang":"en"}'   # JSON value
playwright-cli localstorage-delete <key>                # Delete one item
playwright-cli localstorage-clear                       # Delete all items
```

#### sessionStorage

sessionStorage is cleared when the tab closes. Otherwise identical to localStorage commands.

```bash
playwright-cli sessionstorage-list
playwright-cli sessionstorage-get <key>
playwright-cli sessionstorage-set <key> <value>
playwright-cli sessionstorage-delete <key>
playwright-cli sessionstorage-clear
```

#### Authentication state reuse pattern

A very common pattern: log in once, save the state, then restore it for subsequent test runs to
skip the login step:

```bash
# Step 1: Log in and save state
playwright-cli open https://app.example.com/login
playwright-cli snapshot
playwright-cli fill e1 "user@example.com"
playwright-cli fill e2 "password123"
playwright-cli click e3
playwright-cli state-save auth.json
playwright-cli close

# Step 2: Later runs restore state and go straight to the app
playwright-cli state-load auth.json
playwright-cli open https://app.example.com/dashboard
# Already logged in - no login form needed
```

### Network Mocking

Intercept network requests and return fake responses. Useful for testing error states and speeding
up tests by removing real API calls.

```bash
playwright-cli route <pattern> [options]   # Create a route rule
playwright-cli route-list                  # List all active routes
playwright-cli unroute <pattern>           # Remove a specific route
playwright-cli unroute                     # Remove all routes
```

**Route pattern examples:**

```bash
playwright-cli route "**/*.jpg" --status=404            # Return 404 for all JPEG requests
playwright-cli route "**/api/users" --body='[{"id":1}]' --content-type=application/json
playwright-cli route "**/api/data" --body='{"ok":true}' --header="X-Custom: value"
playwright-cli route "**/*" --remove-header=cookie,authorization  # Strip headers
```

**URL pattern syntax:**

```
**/api/users           Exact path match
**/api/*/details       Wildcard in path segment
**/*.{png,jpg,jpeg}    Match multiple file extensions
**/search?q=*          Match query parameters
```

For advanced cases — conditional responses, modifying real responses, simulating network failures —
use `run-code` (see [DevTools](#devtools)):

```bash
# Return different responses based on the request body
playwright-cli run-code "async page => {
  await page.route('**/api/login', route => {
    const body = route.request().postDataJSON();
    if (body.username === 'admin') {
      route.fulfill({ body: JSON.stringify({ token: 'mock-token' }) });
    } else {
      route.fulfill({ status: 401, body: JSON.stringify({ error: 'Invalid' }) });
    }
  });
}"

# Simulate a network error
playwright-cli run-code "async page => {
  await page.route('**/api/data', route => route.abort('internetdisconnected'));
}"
```

### DevTools

```bash
playwright-cli console                  # Print all console messages from the page
playwright-cli console warning          # Print only warnings and errors
playwright-cli console error            # Print only errors
playwright-cli network                  # List all network requests since the page loaded
playwright-cli run-code "<code>"        # Execute an arbitrary Playwright code snippet
playwright-cli tracing-start            # Begin recording a trace
playwright-cli tracing-stop             # Stop recording and save the trace file
playwright-cli video-start              # Begin recording a video of the browser
playwright-cli video-stop [filename]    # Stop recording and save to a .webm file
```

#### `run-code` — arbitrary Playwright code

`run-code` gives you access to the full Playwright API for anything the named commands don't cover.
The argument is a JavaScript async function that receives the Playwright `page` object:

```bash
# Get the page title
playwright-cli run-code "async page => { return await page.title(); }"

# Grant geolocation permission and set a location
playwright-cli run-code "async page => {
  await page.context().grantPermissions(['geolocation']);
  await page.context().setGeolocation({ latitude: 51.5074, longitude: -0.1278 });
}"

# Wait for a slow element to appear
playwright-cli run-code "async page => {
  await page.waitForSelector('.result', { timeout: 10000 });
}"

# Work inside an iframe
playwright-cli run-code "async page => {
  const frame = page.locator('iframe#my-iframe').contentFrame();
  await frame.locator('button').click();
}"

# Download a file
playwright-cli run-code "async page => {
  const [download] = await Promise.all([
    page.waitForEvent('download'),
    page.click('a.download-link')
  ]);
  await download.saveAs('./downloaded-file.pdf');
  return download.suggestedFilename();
}"
```

#### Tracing

Traces capture a complete recording of your automation session: every action, the full DOM before
and after each action, all network requests and responses, console messages, and timing information.
They are invaluable for debugging failures.

```bash
playwright-cli tracing-start
playwright-cli open https://example.com
playwright-cli click e4
playwright-cli fill e7 "test data"
playwright-cli tracing-stop
```

Tracing creates a `traces/` directory containing:

| File | Contents |
|------|----------|
| `trace-{timestamp}.trace` | Action log, DOM snapshots, screenshots, timing |
| `trace-{timestamp}.network` | All HTTP requests, responses, headers, bodies, timing |
| `resources/` | Cached assets needed to replay the trace |

Open trace files in the [Playwright Trace Viewer](https://trace.playwright.dev/).

#### Video recording

```bash
playwright-cli video-start
playwright-cli open https://example.com
playwright-cli click e1
playwright-cli fill e2 "some text"
playwright-cli video-stop recordings/my-session.webm
```

Videos are saved as `.webm` files (VP8/VP9 codec), playable in any modern browser or VLC.

| Comparison | Trace | Video | Screenshot |
|------------|-------|-------|------------|
| Format | `.trace` file | `.webm` video | `.png` image |
| DOM inspection | Yes | No | No |
| Network details | Yes | No | No |
| Step-by-step replay | Yes | No | Single frame |
| Best for | Debugging | Demos, docs | Quick capture |

### Session Management

```bash
playwright-cli -s=<name> <command>      # Run any command in a named session
playwright-cli list                     # List all active sessions
playwright-cli close                    # Close the default session's browser
playwright-cli -s=<name> close          # Close a specific named session
playwright-cli close-all                # Gracefully close all sessions
playwright-cli kill-all                 # Forcefully kill all browser processes
playwright-cli delete-data              # Delete saved profile data for the default session
playwright-cli -s=<name> delete-data    # Delete profile data for a named session
```

### Open parameters

These flags are passed to the `open` command to configure the browser session:

```bash
playwright-cli open --browser=chrome    # Use Google Chrome (requires Chrome installed)
playwright-cli open --browser=firefox   # Use Firefox
playwright-cli open --browser=webkit    # Use WebKit (Safari engine)
playwright-cli open --browser=msedge    # Use Microsoft Edge
playwright-cli open --headed            # Show the browser window
playwright-cli open --persistent        # Save browser profile to disk
playwright-cli open --profile=<path>    # Use a specific profile directory
playwright-cli open --config=file.json  # Use a configuration file
playwright-cli open --extension         # Connect via the Playwright MCP Bridge extension
```

### In Claude Code

You don't need to memorize commands. Describe the task and Claude Code picks the right ones:

```
> Take a screenshot of https://mysite.com as homepage.png

> Fill out the contact form on https://mysite.com/contact with name "Jane",
  email "jane@example.com", and message "Hello". Submit it.

> Open two tabs — one with Google, one with GitHub — and screenshot each

> Mock the API at /api/users to return an empty array, then reload the page

> Start recording a video, navigate through the checkout flow, then stop
  and save the video as checkout-demo.webm

> Start a tracing session, click through the login flow, stop tracing, and
  tell me where the trace file was saved
```

---

## Configuration File

playwright-cli can be configured via a JSON file. By default it looks for `playwright-cli.json`
in the current directory, so you don't need to specify it every time.

```bash
# Explicit config file
playwright-cli --config path/to/config.json open example.com

# Automatic: playwright-cli.json in current directory is loaded automatically
playwright-cli open example.com
```

Here is a complete `playwright-cli.json` with all available options and explanations:

```json
{
  "browser": {
    "browserName": "chromium",
    "isolated": false,
    "userDataDir": "/path/to/profile",
    "launchOptions": {
      "headless": true,
      "channel": "chrome",
      "executablePath": "/path/to/custom/chrome",
      "slowMo": 0,
      "args": []
    },
    "contextOptions": {
      "viewport": { "width": 1280, "height": 720 },
      "locale": "en-US",
      "timezoneId": "America/New_York"
    },
    "cdpEndpoint": "ws://localhost:9222",
    "cdpHeaders": {
      "Authorization": "Bearer token"
    },
    "cdpTimeout": 30000,
    "remoteEndpoint": "ws://playwright-server:8080",
    "initScript": ["./scripts/setup.js"],
    "initPage": ["./scripts/page-setup.ts"]
  },

  "saveVideo": {
    "width": 1280,
    "height": 720
  },

  "outputDir": ".playwright-cli",

  "outputMode": "stdout",

  "console": {
    "level": "info"
  },

  "network": {
    "allowedOrigins": ["https://trusted-api.example.com"],
    "blockedOrigins": ["https://ads.example.com", "https://tracking.example.com"]
  },

  "testIdAttribute": "data-testid",

  "timeouts": {
    "action": 5000,
    "navigation": 60000
  },

  "allowUnrestrictedFileAccess": false,

  "codegen": "typescript"
}
```

### Configuration option reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `browser.browserName` | string | `"chromium"` | Browser engine: `"chromium"`, `"firefox"`, or `"webkit"` |
| `browser.isolated` | boolean | `false` | Keep profile in memory only, never write to disk |
| `browser.userDataDir` | string | temp dir | Path to persistent profile directory |
| `browser.launchOptions` | object | `{}` | Options passed to `browserType.launchPersistentContext()` |
| `browser.contextOptions` | object | `{}` | Options like `viewport`, `locale`, `timezoneId` |
| `browser.cdpEndpoint` | string | — | Connect to an existing Chrome/Edge instance via CDP |
| `browser.cdpHeaders` | object | `{}` | Headers sent with the CDP connection request |
| `browser.cdpTimeout` | number | `30000` | Timeout in ms for CDP connection (0 = no timeout) |
| `browser.remoteEndpoint` | string | — | Connect to a remote Playwright server |
| `browser.initScript` | string[] | `[]` | JS files evaluated in every page before page scripts |
| `browser.initPage` | string[] | `[]` | TypeScript files evaluated on the Playwright page object |
| `saveVideo` | object | — | Auto-record video; specify `width` and `height` |
| `outputDir` | string | `".playwright-cli"` | Directory for screenshots, snapshots, PDFs, traces |
| `outputMode` | string | `"stdout"` | `"stdout"` prints results to terminal; `"file"` saves to disk |
| `console.level` | string | `"info"` | Minimum console level to capture: `"error"`, `"warning"`, `"info"`, `"debug"` |
| `network.allowedOrigins` | string[] | all | Only allow requests to these origins |
| `network.blockedOrigins` | string[] | none | Block requests to these origins (evaluated first) |
| `testIdAttribute` | string | `"data-testid"` | HTML attribute used as the test ID |
| `timeouts.action` | number | `5000` | Default timeout in ms for actions like `click`, `fill` |
| `timeouts.navigation` | number | `60000` | Default timeout in ms for page navigation |
| `allowUnrestrictedFileAccess` | boolean | `false` | Allow file uploads from anywhere on disk |
| `codegen` | string | `"typescript"` | Language for generated test code: `"typescript"` or `"none"` |

### In Claude Code

```
> Create a playwright-cli.json config file that uses Firefox, sets the viewport
  to 1920x1080, and blocks requests to google-analytics.com

> What configuration options are available for playwright-cli?
```

---

## Environment Variables

All `PLAYWRIGHT_MCP_*` environment variables configure the underlying Playwright engine. They can
be used as an alternative to the config file, useful in CI environments or Docker containers.

| Variable | Description |
|----------|-------------|
| `PLAYWRIGHT_CLI_SESSION` | Default session name; equivalent to passing `-s=<name>` to every command |
| `PLAYWRIGHT_MCP_ALLOWED_HOSTS` | Comma-separated list of hosts the server is allowed to serve from. Pass `*` to disable the check |
| `PLAYWRIGHT_MCP_ALLOWED_ORIGINS` | Semicolon-separated list of trusted origins the browser can request. Default: all |
| `PLAYWRIGHT_MCP_ALLOW_UNRESTRICTED_FILE_ACCESS` | Allow access to files outside workspace roots and `file://` URLs |
| `PLAYWRIGHT_MCP_BLOCKED_ORIGINS` | Semicolon-separated list of origins to block. Evaluated before the allowlist |
| `PLAYWRIGHT_MCP_BLOCK_SERVICE_WORKERS` | Block service workers |
| `PLAYWRIGHT_MCP_BROWSER` | Browser to use: `chrome`, `firefox`, `webkit`, `msedge` |
| `PLAYWRIGHT_MCP_CDP_ENDPOINT` | CDP WebSocket endpoint to connect to an existing browser instance |
| `PLAYWRIGHT_MCP_CDP_HEADER` | CDP headers for the connect request (can specify multiple times) |
| `PLAYWRIGHT_MCP_CODEGEN` | Code generation language: `"typescript"` or `"none"` |
| `PLAYWRIGHT_MCP_CONFIG` | Path to a configuration JSON file |
| `PLAYWRIGHT_MCP_CONSOLE_LEVEL` | Console capture level: `"error"`, `"warning"`, `"info"`, `"debug"` |
| `PLAYWRIGHT_MCP_DEVICE` | Device to emulate, e.g. `"iPhone 15"` |
| `PLAYWRIGHT_MCP_EXECUTABLE_PATH` | Path to the browser executable |
| `PLAYWRIGHT_MCP_EXTENSION` | Connect to a running browser via the Playwright MCP Bridge extension |
| `PLAYWRIGHT_MCP_GRANT_PERMISSIONS` | Permissions to grant: `"geolocation"`, `"clipboard-read"`, etc. |
| `PLAYWRIGHT_MCP_HEADLESS` | Run browser headlessly when set (browser is headless by default in CLI) |
| `PLAYWRIGHT_MCP_HOST` | Host to bind the server to. Default: `localhost`. Use `0.0.0.0` for all interfaces |
| `PLAYWRIGHT_MCP_IGNORE_HTTPS_ERRORS` | Ignore HTTPS certificate errors |
| `PLAYWRIGHT_MCP_INIT_PAGE` | Path to TypeScript file evaluated on the Playwright page object |
| `PLAYWRIGHT_MCP_INIT_SCRIPT` | Path to JS file added as an initialization script (can specify multiple) |
| `PLAYWRIGHT_MCP_ISOLATED` | Keep browser profile in memory only, do not write to disk |
| `PLAYWRIGHT_MCP_IMAGE_RESPONSES` | Whether to send image responses: `"allow"` or `"omit"`. Default: `"allow"` |
| `PLAYWRIGHT_MCP_NO_SANDBOX` | Disable the Chrome sandbox (use only in controlled environments) |
| `PLAYWRIGHT_MCP_OUTPUT_DIR` | Directory for output files |
| `PLAYWRIGHT_MCP_OUTPUT_MODE` | `"file"` or `"stdout"`. Default: `"stdout"` |
| `PLAYWRIGHT_MCP_PORT` | Port for SSE transport |
| `PLAYWRIGHT_MCP_PROXY_BYPASS` | Comma-separated domains to bypass proxy, e.g. `".com,chromium.org"` |
| `PLAYWRIGHT_MCP_PROXY_SERVER` | Proxy server URL, e.g. `"http://myproxy:3128"` or `"socks5://myproxy:8080"` |
| `PLAYWRIGHT_MCP_SAVE_SESSION` | Save the session to the output directory |
| `PLAYWRIGHT_MCP_SAVE_TRACE` | Save a Playwright Trace to the output directory |
| `PLAYWRIGHT_MCP_SAVE_VIDEO` | Save session video, e.g. `"1280x720"` |
| `PLAYWRIGHT_MCP_SECRETS` | Path to a dotenv file containing secrets |
| `PLAYWRIGHT_MCP_SNAPSHOT_MODE` | Snapshot mode: `"incremental"`, `"full"`, or `"none"`. Default: `"incremental"` |
| `PLAYWRIGHT_MCP_STORAGE_STATE` | Path to storage state JSON file for isolated sessions |
| `PLAYWRIGHT_MCP_TEST_ID_ATTRIBUTE` | HTML attribute for test IDs. Default: `"data-testid"` |
| `PLAYWRIGHT_MCP_TIMEOUT_ACTION` | Action timeout in milliseconds. Default: `5000` |
| `PLAYWRIGHT_MCP_TIMEOUT_NAVIGATION` | Navigation timeout in milliseconds. Default: `60000` |
| `PLAYWRIGHT_MCP_USER_AGENT` | Custom user agent string |
| `PLAYWRIGHT_MCP_USER_DATA_DIR` | Path to the user data directory |
| `PLAYWRIGHT_MCP_VIEWPORT_SIZE` | Browser viewport size, e.g. `"1280x720"` |

---

## Skills Installation for Agent Integration

**Skills** are structured documentation files that coding agents load to understand how to use a
tool. When you install skills, agents like Claude Code and GitHub Copilot automatically know every
playwright-cli command and pattern without needing to read the help text themselves.

### Install skills

```bash
playwright-cli install --skills
```

This writes skill files into your project's `.claude/skills/` directory (for Claude Code) and other
agent-specific locations.

### What agents can do with skills

Once skills are installed, you can give your agent natural language instructions:

```
Use playwright skills to test the login flow on https://myapp.com.
Try logging in with invalid credentials and verify an error message appears.
Then log in with valid credentials and verify the dashboard loads.
Take screenshots of each result.
```

The agent reads the skill, runs the appropriate `playwright-cli` commands, interprets the snapshot
output, and reports back — all without you needing to write any code.

### Skills-less operation

Skills are optional. Without them, point the agent at the `--help` output:

```
Test the "add todo" flow on https://demo.playwright.dev/todomvc using playwright-cli.
Check `playwright-cli --help` for available commands.
```

The agent will discover the commands from the help text. Skills just make it faster and more
reliable, since the skill file includes patterns and examples, not just a command list.

### Installed skill reference guides

The installed skill includes detailed reference guides for specific tasks:

| Guide | Contents |
|-------|----------|
| `references/request-mocking.md` | Intercept and mock network requests |
| `references/running-code.md` | Execute arbitrary Playwright scripts |
| `references/session-management.md` | Manage multiple browser sessions |
| `references/storage-state.md` | Persist and restore cookies and localStorage |
| `references/test-generation.md` | Generate Playwright test code from interactions |
| `references/tracing.md` | Record and inspect execution traces |
| `references/video-recording.md` | Capture browser session videos |

### Claude Code plugin

playwright-cli also includes a plugin for the Claude Code marketplace, which provides a richer
integration. The plugin definition is in `.claude-plugin/`.

### In Claude Code

Once skills are installed, every section in this README becomes a natural language prompt. For
example, instead of reading the Storage commands reference, just ask:

```
> Save my current browser cookies and localStorage to auth.json

> Load the saved state from auth.json and go to the dashboard

> What cookies does this site have? List them all.
```

---

## Running Tests

playwright-cli ships with an integration test suite that verifies the CLI works end to end.

### Prerequisites

Ensure you have the development dependencies installed:

```bash
npm install
npx playwright install chromium
```

### Run the tests

```bash
npm test
```

This runs `playwright test` which executes `tests/integration.spec.ts`. The test uses
`@playwright/test` as the test runner and spawns real `playwright-cli` processes to verify
their output.

### CI configuration

The `playwright.config.ts` is configured for CI:

- `fullyParallel: true` — tests run in parallel
- `forbidOnly` — `test.only` in CI causes a test failure, preventing accidentally committed
  focused tests
- `workers: 2` — two workers in CI, unlimited locally

---

## Troubleshooting

### `playwright-cli: command not found`

The global npm bin directory is not in your PATH. Find it and add it to PATH:

```bash
npm bin -g
# Prints something like /usr/local/bin or C:\Users\you\AppData\Roaming\npm
```

Add that directory to your PATH environment variable, then open a new terminal and try again.

Alternatively, use `npx` to run without a global install:

```bash
npx playwright-cli open https://example.com
```

### `Error: browserType.launchPersistentContext: Executable doesn't exist`

Playwright's browser binaries are not installed. Run:

```bash
npx playwright install chromium
```

For all browsers:

```bash
npx playwright install
```

### `Error: connect ECONNREFUSED` or `No browser session found`

playwright-cli could not find a running browser session. You need to `open` a browser first:

```bash
playwright-cli open https://example.com
# Then subsequent commands work
playwright-cli snapshot
```

If a browser session got stuck (crash, zombie process), clean up and start fresh:

```bash
playwright-cli kill-all
playwright-cli open https://example.com
```

### Commands time out

The default action timeout is 5 seconds and navigation timeout is 60 seconds. If your app is slow:

**Via config file (`playwright-cli.json`):**

```json
{
  "timeouts": {
    "action": 10000,
    "navigation": 120000
  }
}
```

**Via environment variables:**

```bash
PLAYWRIGHT_MCP_TIMEOUT_ACTION=10000 playwright-cli click e5
```

### Element ref not found

Refs change whenever the page changes. If you get a "ref not found" error:

1. Take a fresh snapshot: `playwright-cli snapshot`
2. Look for the element in the new snapshot output
3. Use the new ref

### Browser window not appearing with `--headed`

On Linux headless servers (common in CI), there is no display to show a window. Use a virtual
display:

```bash
# Install Xvfb if not available
sudo apt-get install xvfb

# Run with a virtual display
Xvfb :99 -screen 0 1280x720x24 &
DISPLAY=:99 playwright-cli open https://example.com --headed
```

### Permission denied installing globally on macOS/Linux

Do not use `sudo` with npm. Instead, configure npm to use a directory you own:

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.profile
source ~/.profile
npm install -g @playwright/cli@latest
```

### Screenshot / PDF is blank or shows wrong content

The page may not have finished loading. Add a wait:

```bash
playwright-cli goto https://example.com
playwright-cli run-code "async page => { await page.waitForLoadState('networkidle'); }"
playwright-cli screenshot
```

### Snapshot files accumulating on disk

Snapshots are written to `.playwright-cli/` with timestamped filenames. Clean up old ones:

```bash
# Remove snapshot files older than 7 days
find .playwright-cli -name "*.yml" -mtime +7 -delete
```

Add `.playwright-cli/` to your `.gitignore` to avoid committing snapshots:

```
.playwright-cli/
auth.json
*.auth-state.json
```

### In Claude Code

Claude Code can diagnose and fix common issues:

```
> playwright-cli isn't working — the command is not found. Help me fix it.

> I'm getting "Executable doesn't exist" when I try to open a browser

> My screenshots are blank. What's wrong and how do I fix it?

> Clean up old snapshot files in .playwright-cli/ that are more than a week old
```

---

## Contributing

playwright-cli is part of the [Playwright monorepo](https://github.com/microsoft/playwright). The
CLI source code lives at:

```
packages/playwright/src/mcp/terminal
```

### Set up the development environment

```bash
git clone https://github.com/microsoft/playwright
cd playwright
npm install
```

### Build

```bash
npm run watch
```

### Run the CLI from source

```bash
npm run playwright-cli open example.com -- --headed
```

### Run the CLI tests

```bash
npm run test-playwright-cli
```

### Contributor License Agreement

Most contributions require you to sign a Contributor License Agreement (CLA). When you open a pull
request, a bot will check automatically and guide you through the process if needed. You only need
to do this once across all Microsoft open source repositories.

See the full [CONTRIBUTING.md](CONTRIBUTING.md) for details.

This project follows the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
Questions: [opencode@microsoft.com](mailto:opencode@microsoft.com)

---

## License

Apache-2.0 — Copyright (c) Microsoft Corporation.

See [LICENSE](LICENSE) for the full text.
