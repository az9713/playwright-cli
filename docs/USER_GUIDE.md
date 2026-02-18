# playwright-cli User Guide

A complete beginner's guide to browser automation from the command line.

---

## Table of Contents

1. [Welcome](#1-welcome)
2. [Installation](#2-installation)
- [Using playwright-cli from Claude Code](#using-playwright-cli-from-claude-code)
3. [Your First 5 Minutes](#3-your-first-5-minutes)
4. [Understanding Snapshots and Element Refs](#4-understanding-snapshots-and-element-refs)
5. [Use Cases](#5-use-cases)
   - [Use Case 1: Hello World - Your First Web Page Visit](#use-case-1-hello-world---your-first-web-page-visit)
   - [Use Case 2: Filling Out a Search Form](#use-case-2-filling-out-a-search-form)
   - [Use Case 3: Completing a Todo App](#use-case-3-completing-a-todo-app)
   - [Use Case 4: Taking Screenshots for Documentation](#use-case-4-taking-screenshots-for-documentation)
   - [Use Case 5: Working with Multiple Tabs](#use-case-5-working-with-multiple-tabs)
   - [Use Case 6: Saving and Restoring Login State](#use-case-6-saving-and-restoring-login-state)
   - [Use Case 7: Inspecting Network Traffic](#use-case-7-inspecting-network-traffic)
   - [Use Case 8: Mocking API Responses](#use-case-8-mocking-api-responses)
   - [Use Case 9: Recording a Video of Your Session](#use-case-9-recording-a-video-of-your-session)
   - [Use Case 10: Running Multiple Browser Sessions](#use-case-10-running-multiple-browser-sessions)
6. [Configuration Guide](#6-configuration-guide)
7. [Headed vs Headless Mode](#7-headed-vs-headless-mode)
8. [Tips and Tricks](#8-tips-and-tricks)
9. [Troubleshooting](#9-troubleshooting)
10. [Where to Go from Here](#10-where-to-go-from-here)

---

## 1. Welcome

### What is playwright-cli?

`playwright-cli` is a command-line tool by Microsoft that lets you control a web browser entirely from your terminal. Instead of clicking around a browser window with your mouse, you type short commands and the browser does exactly what you tell it.

Think of it like giving instructions to an invisible browser:

```
playwright-cli open https://example.com     # "Open this website"
playwright-cli snapshot                     # "Show me what's on the page"
playwright-cli click e3                     # "Click the third element"
playwright-cli screenshot                   # "Take a photo of the page"
playwright-cli close                        # "Close the browser"
```

Behind the scenes, `playwright-cli` uses [Playwright](https://playwright.dev/) - the industry-standard browser automation library from Microsoft - which means it works with real browsers: Chromium (Chrome), Firefox, WebKit (Safari), and Microsoft Edge.

### Who is it for?

- **Developers and testers** who want to automate web interactions without writing full test scripts
- **Documentation writers** who need to capture screenshots of websites programmatically
- **AI coding agents** (Claude Code, GitHub Copilot, etc.) that need a token-efficient way to control browsers
- **Anyone** who wants to automate repetitive web tasks from the command line

### What can you do with it?

| Category | Examples |
|---|---|
| Navigation | Open URLs, go back/forward, reload, open new tabs |
| Interaction | Click buttons, fill forms, type text, check checkboxes |
| Capture | Take screenshots, save PDFs, record videos |
| Data | Read/write cookies, localStorage, sessionStorage |
| Debugging | Inspect network requests, view console logs, record traces |
| Advanced | Mock API responses, run custom Playwright code, manage multiple browser sessions |

---

## 2. Installation

### Step 1: Install Node.js

`playwright-cli` requires Node.js version 18 or newer. Node.js is a JavaScript runtime that lets you run JavaScript tools on your computer.

**Check if you already have Node.js:**

```bash
node --version
```

If you see `v18.0.0` or higher, you can skip to Step 2. If you see an error or a lower version number, install Node.js first.

**Installing Node.js:**

- **Windows**: Download the installer from [nodejs.org](https://nodejs.org/) and run it. Choose the LTS (Long Term Support) version.
- **macOS**: Download the installer from [nodejs.org](https://nodejs.org/), or use Homebrew: `brew install node`
- **Linux (Ubuntu/Debian)**: `sudo apt update && sudo apt install nodejs npm`
- **Linux (Fedora/RHEL)**: `sudo dnf install nodejs`

After installing, verify it worked:

```bash
node --version   # Should show v18.0.0 or higher
npm --version    # Should show a version number
```

### Step 2: Install playwright-cli

With Node.js installed, run this command in your terminal:

```bash
npm install -g @playwright/cli@latest
```

The `-g` flag installs it globally, meaning you can use the `playwright-cli` command anywhere on your system.

**Verify the installation:**

```bash
playwright-cli --help
```

You should see a list of available commands printed to your terminal.

### Step 3: Install browser binaries

Playwright needs to download browser binaries (Chromium, Firefox, WebKit) to automate them. This happens automatically the first time you run a command, but you can trigger it manually:

```bash
npx playwright install
```

This downloads ~300-500 MB of browser binaries. You only need to do this once.

### Alternative: Local installation

If the global `playwright-cli` command does not work (for example, due to permission issues), you can install it locally in a project folder and use `npx` to run it:

```bash
# In your project directory:
npm install @playwright/cli

# Then run commands with npx:
npx playwright-cli open https://example.com
```

### Platform-specific notes

**Windows**:
- Use Command Prompt, PowerShell, or Windows Terminal
- If you get a "not recognized" error, restart your terminal after installing Node.js
- On Windows, paths use backslashes: `C:\Users\you\screenshots\page.png`

**macOS**:
- Use Terminal or iTerm2
- If you get a permission error with `npm install -g`, try: `sudo npm install -g @playwright/cli@latest`

**Linux**:
- If you get a permission error, try installing Node.js via [nvm](https://github.com/nvm-sh/nvm) (Node Version Manager) which avoids permission issues entirely

### If you cloned the playwright-cli repo

If you cloned the `playwright-cli` GitHub repository (e.g., to contribute or explore the source),
the local `node playwright-cli.js` entry point requires its npm dependencies to be installed first:

```bash
cd playwright-cli-main
npm ci
```

Without this, you'll see:

```
Error: Cannot find module 'playwright/lib/cli/client/program'
```

This does **not** affect the globally installed `playwright-cli` command — only the local repo
copy. If you installed via `npm install -g @playwright/cli@latest` (the normal installation path),
you can ignore this.

> **Why this matters for Claude Code:** If you start Claude Code from inside the cloned repo
> directory, it may use `node playwright-cli.js` (the local entry point) instead of the global
> `playwright-cli` command. In that case, make sure you've run `npm ci` first.

---

## Using playwright-cli from Claude Code

Everything in this guide — every command, every use case — can also be done by asking
[Claude Code](https://docs.anthropic.com/en/docs/claude-code) in plain English. Claude Code is
Anthropic's AI coding agent that runs in your terminal. When playwright-cli skills are installed,
Claude Code knows every command and can chain them together based on your natural language requests.

### Why use Claude Code?

Instead of memorizing commands and element refs, you describe what you want:

```
Terminal (manual)                          Claude Code (natural language)
─────────────────────────────              ────────────────────────────────────────
playwright-cli open https://example.com    "Open example.com, take a screenshot
playwright-cli screenshot --filename=x.png  named homepage.png, then close"
playwright-cli close
```

Claude Code reads the snapshot output, figures out element refs, and handles multi-step
sequences automatically.

### Setup

You need three things: Claude Code itself, playwright-cli, and the skill that connects them.

**Step 1 — Install Claude Code**

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

On first run, Claude Code will prompt you to authenticate with your Anthropic account.
See [Claude Code getting started](https://docs.anthropic.com/en/docs/claude-code/getting-started)
for full instructions.

**Step 2 — Make sure playwright-cli is installed**

If you followed [Section 2 (Installation)](#2-installation) above, you already have it.
Verify with:

```bash
playwright-cli --help
```

**Step 3 — Install the playwright-cli skill**

Choose one of these two options:

**Option A — Per-project skill (recommended for beginners)**

```bash
# Run from your project directory
playwright-cli install --skills
```

This creates `.claude/skills/playwright-cli/` in your project. Claude Code automatically reads
these files when you start a session in that directory.

**Option B — Global plugin**

```bash
claude plugin add @playwright/cli
```

This makes playwright-cli knowledge available in every Claude Code session, regardless of
directory.

**Step 4 — Verify it works**

```bash
# Start Claude Code
claude

# Type a natural language prompt:
> Open a browser, go to https://example.com, and tell me what's on the page
```

If Claude Code runs `playwright-cli open`, `playwright-cli goto`, and `playwright-cli snapshot`
commands, the integration is working.

### What happens when the skill loads

When Claude Code matches your prompt to the playwright-cli skill, you'll see output like:

```
● Skill(playwright-cli)
  ⎿  Successfully loaded skill · 1 tool allowed
```

This means Claude Code has loaded `skills/playwright-cli/SKILL.md` and read its configuration:

```yaml
name: playwright-cli
description: Automates browser interactions for web testing, form filling, screenshots...
allowed-tools: Bash(playwright-cli:*)
```

The `allowed-tools` line pre-authorizes Claude Code to run `playwright-cli` bash commands
without prompting you for permission each time. This is what makes the automation smooth — Claude
Code can chain multiple commands (open, snapshot, click, screenshot) in one go.

> **Note:** The exact skill name shown depends on how you installed it. You might see
> `Skill(playwright-cli)`, `Skill(browser-use)`, or another name if you have a custom wrapper.
> What matters is the "1 tool allowed" confirmation — that means the `Bash(playwright-cli:*)`
> permission is active.

### How it works

```
You type:                     Claude Code:                   playwright-cli:
───────────────               ─────────────────              ──────────────────
"Fill out the search    ───>  Reads SKILL.md          ───>   open https://...
 form on example.com          Plans command sequence          snapshot
 and screenshot the           Reads snapshot output           fill e1 "query"
 results"                     Uses element refs (e1..)        press Enter
                              Runs each command               screenshot
                              Reports back to you             close
```

### Important: making sure Claude Code uses playwright-cli

If you have other browser automation tools installed (such as browser extensions or MCP tools),
Claude Code may not automatically choose playwright-cli for generic prompts. To make sure it does:

1. **Mention playwright-cli in your prompt**: "Using playwright-cli, go to example.com..."
2. **Or add a directive to your CLAUDE.md**: Add the line `For all browser automation, use playwright-cli commands.` to your project's `CLAUDE.md`
3. **Or say "use playwright skills"**: This triggers Claude Code to load the skill and use its commands

### Quick tips

- **Say what you want, not how.** "Search for 'playwright' on DuckDuckGo and screenshot
  the results" is better than "run playwright-cli fill e1".
- **Include URLs.** Claude Code cannot guess your website's address.
- **Ask for files.** "Save the screenshot as docs/search.png" tells Claude Code where to write.
- **Claude Code handles refs for you.** It reads snapshots and picks the right element refs
  automatically — you never need to look up refs yourself.

---

## 3. Your First 5 Minutes

Let's get you running your first browser automation right now. Open your terminal and follow along.

### Minute 1: Open a browser and navigate to a page

```bash
playwright-cli open https://example.com
```

Nothing will appear to happen visually - the browser runs in the background (headless mode) by default. But the command will print output telling you what happened:

```
### Page
- Page URL: https://example.com/
- Page Title: Example Domain
### Snapshot
[Snapshot](.playwright-cli/page-2026-02-18T10-00-00-000Z.yml)
```

The browser is now open and has loaded example.com.

### Minute 2: See what's on the page

```bash
playwright-cli snapshot
```

This shows you a text representation of everything on the page. You'll see output like:

```
### Page
- Page URL: https://example.com/
- Page Title: Example Domain
### Snapshot
[Snapshot](.playwright-cli/page-2026-02-18T10-00-01-000Z.yml)
```

Open that `.yml` file to see the full page structure with element references like `e1`, `e2`, etc. These references are how you target elements in subsequent commands.

### Minute 3: Take a screenshot

```bash
playwright-cli screenshot
```

This saves a `.png` image of the current page to your working directory. Open it to see the page just as the browser sees it.

### Minute 4: Close the browser

```bash
playwright-cli close
```

The browser session ends and all memory is cleared.

### Minute 5: Watch the browser work (headed mode)

Now let's try something more exciting - run with `--headed` so you can actually watch the browser:

```bash
playwright-cli open https://example.com --headed
```

A real browser window will open on your screen. You can run more commands while the window stays open, watching each action happen in real time.

```bash
playwright-cli screenshot
playwright-cli close
```

That's the basics. Everything else builds on these fundamentals.

---

## 4. Understanding Snapshots and Element Refs

This section explains the most important concept in `playwright-cli`: how you identify and interact with elements on a page.

### The problem: how do you target an element?

When a human uses a browser, they just look at the screen and click on things. A command-line tool cannot do that - it needs a way to say "click on *this specific thing*."

Traditional approaches use CSS selectors (like `#submit-button` or `.nav-link`) or XPath expressions. These are powerful but require knowledge of the page's HTML structure.

`playwright-cli` takes a simpler approach: the **snapshot system**.

### How snapshots work

After every command you run, `playwright-cli` automatically captures a "snapshot" of the current page. A snapshot is a plain-text representation of the page's content and interactive elements, where every interactive element gets assigned a short reference ID like `e1`, `e2`, `e3`.

Here is what a snapshot for a simple login form might look like (inside the `.yml` file):

```
- Page URL: https://example.com/login
- Page Title: Login - Example App

- [e1] textbox "Email address"
- [e2] textbox "Password"
- [e3] button "Sign In"
- [e4] link "Forgot your password?"
- [e5] link "Create an account"
```

You then use these short ref IDs in your commands:

```bash
playwright-cli fill e1 "myemail@example.com"
playwright-cli fill e2 "mypassword123"
playwright-cli click e3
```

### The snapshot workflow - visualized

```
  You run a command
         |
         v
  playwright-cli executes the action in the browser
         |
         v
  The page changes (maybe)
         |
         v
  playwright-cli takes a snapshot of the new state
         |
         v
  Snapshot is saved to .playwright-cli/ folder
  and a link is printed in your terminal
         |
         v
  You open the snapshot file to see element refs
         |
         v
  You use ref IDs (e1, e2, ...) in your next command
         |
         v
  (repeat)
```

### ASCII diagram: snapshot to action

```
  BROWSER PAGE                    YOUR TERMINAL
  +-----------------------+
  |  [Search box]         |  ---> e1 [textbox "Search"]
  |  [Search button]      |  ---> e2 [button "Search"]
  |  [Sign In link]       |  ---> e3 [link "Sign In"]
  |  [Logo image]         |       (not interactive - no ref)
  +-----------------------+

  After seeing this snapshot, you type:

  playwright-cli fill e1 "cats"    <--- targets the search box
  playwright-cli click e2          <--- clicks the search button
```

### Key things to know about refs

1. **Refs reset after navigation.** When the page changes (after a click or goto), the refs from the old snapshot are no longer valid. Take a fresh snapshot to get new refs.

2. **Only interactive elements get refs.** Images, paragraphs, and decorative items usually do not get refs. Buttons, links, inputs, checkboxes, and select menus do.

3. **Refs are not stable across sessions.** The ref `e1` on one page visit might be `e1` or it might be `e47` on another visit, depending on what the page renders. Always take a fresh snapshot.

4. **Snapshot files are saved automatically.** You do not need to run `playwright-cli snapshot` after every command - it happens automatically. Run `snapshot` explicitly when you want to see the current state without performing any action.

### Taking a snapshot on demand

```bash
playwright-cli snapshot
```

This takes a snapshot of the current page without performing any other action. Useful when you want to check the current state, or when you've navigated to a page and want to see its elements before interacting.

---

## 5. Use Cases

The following ten use cases walk you through real browser automation tasks, step by step. Each one teaches you a new set of commands and concepts.

---

### Use Case 1: Hello World - Your First Web Page Visit

**What you'll learn:** `open`, `goto`, `snapshot`, `screenshot`, `close`

**Goal:** Visit a website, see what's on it, capture a screenshot, and cleanly close the browser.

---

#### Step-by-step commands

**Step 1: Open a browser**

```bash
playwright-cli open
```

This starts a browser without navigating anywhere. You will see output confirming the browser started (it may show a blank page or browser default).

**Step 2: Navigate to example.com**

```bash
playwright-cli goto https://example.com
```

Expected output:

```
### Page
- Page URL: https://example.com/
- Page Title: Example Domain
### Snapshot
[Snapshot](.playwright-cli/page-2026-02-18T10-00-00-000Z.yml)
```

The browser has loaded the page. The snapshot link shows you where the snapshot file was saved.

**Step 3: Open the snapshot file and look at it**

Open the `.yml` file linked in your terminal. You might see something like:

```yaml
- url: https://example.com/
- title: Example Domain
- heading [e1]: "Example Domain"
- paragraph: "This domain is for use in illustrative examples..."
- link [e2]: "More information..."
```

This tells you what elements are on the page and their ref IDs.

**Step 4: Take a screenshot**

```bash
playwright-cli screenshot
```

Expected output:

```
Screenshot saved to .playwright-cli/screenshot-2026-02-18T10-00-02-000Z.png
```

Find that file and open it. You will see a full-page image of example.com exactly as the browser rendered it.

**Step 5: Take a screenshot with a custom name**

```bash
playwright-cli screenshot --filename=my-first-screenshot.png
```

This saves the screenshot as `my-first-screenshot.png` in your current working directory - much easier to find.

**Step 6: Close the browser**

```bash
playwright-cli close
```

The browser session ends. All in-memory cookies and session data are discarded.

---

#### What just happened?

You opened a browser, navigated to a website, captured a snapshot (the text representation of the page) and a screenshot (the visual image), then cleanly closed the browser. These six commands form the skeleton of virtually every `playwright-cli` workflow.

#### The three output files

After running those commands, look inside the `.playwright-cli/` folder in your current directory.
You'll find **three files** for each interaction:

```
.playwright-cli/
├── console-2026-02-18T17-57-51-884Z.log   # Browser console log
├── page-2026-02-18T17-57-52-274Z.yml      # Page snapshot (accessibility tree)
└── page-2026-02-18T17-58-02-724Z.png      # Screenshot image
```

| File | What it contains | When you use it |
|------|-----------------|-----------------|
| `page-*.yml` | Accessibility tree with element refs (`e1`, `e2`, ...) | Read this to find refs for `click`, `fill`, `select` commands |
| `page-*.png` | Visual screenshot of the browser viewport | Open this to see what the page looks like |
| `console-*.log` | Browser console messages (errors, warnings, logs) | Check this when something goes wrong or to debug JavaScript |

**Example snapshot** (`page-*.yml`):

```yaml
- generic [ref=e2]:
  - heading "Example Domain" [level=1] [ref=e3]
  - paragraph [ref=e4]: This domain is for use in documentation...
  - paragraph [ref=e5]:
    - link "Learn more" [ref=e6] [cursor=pointer]:
      - /url: https://iana.org/domains/example
```

**Example console log** (`console-*.log`):

```
[     359ms] [ERROR] Failed to load resource: the server responded with a status of 404 () @ https://example.com/favicon.ico:0
```

This console log shows a harmless 404 for a missing favicon — common and ignorable. When debugging
real applications, this file captures JavaScript errors and `console.log()` output that can be
invaluable.

> **Tip:** The `.playwright-cli/` directory grows with each command. Add it to your `.gitignore`
> and periodically delete old files: `find .playwright-cli -mtime +7 -delete`

---

#### Try it yourself

Challenge: Visit `https://playwright.dev`, take a screenshot named `playwright-homepage.png`, then close the browser.

```bash
playwright-cli open https://playwright.dev
playwright-cli screenshot --filename=playwright-homepage.png
playwright-cli close
```

#### In Claude Code

```
> Open the Playwright website and take a screenshot called playwright-homepage.png
```

---

### Use Case 2: Filling Out a Search Form

**What you'll learn:** `snapshot` to find element refs, `fill`, `press`, `type`

**Goal:** Open a search page, find the search input, type a query, and press Enter to search.

---

#### The difference between `fill`, `type`, and `press`

Before diving in, understand the three ways to enter text:

| Command | What it does | When to use it |
|---|---|---|
| `fill e1 "text"` | Clears the field and sets its value | Forms, input boxes - the standard way |
| `type "text"` | Types text character by character into whatever has focus | When you need to simulate real keystrokes |
| `press Enter` | Presses a single key | Submitting forms, navigation |

---

#### Step-by-step commands

**Step 1: Open the DuckDuckGo search page**

```bash
playwright-cli open https://duckduckgo.com
```

**Step 2: Take a snapshot to see what elements are available**

```bash
playwright-cli snapshot
```

Open the snapshot file. You will find something like:

```yaml
- textbox [e1]: "Search the web without being tracked"
- button [e2]: "Search"
- link [e3]: "More"
- link [e4]: "Settings"
```

The search box is `e1` and the search button is `e2`.

**Step 3: Fill in the search query**

```bash
playwright-cli fill e1 "playwright browser automation"
```

This clears the search box and types the query into it. The command will confirm with output and show a new snapshot where the input now contains your text.

**Step 4: Press Enter to search**

```bash
playwright-cli press Enter
```

The browser submits the search form. You will see output showing the new URL (the search results page) and a new snapshot.

**Step 5: Take a snapshot of the results**

```bash
playwright-cli snapshot
```

Open the new snapshot file. You will see a list of search results as element refs - links you could click on, result titles, descriptions, and so on.

**Step 6: Click on the first result**

Looking at your snapshot, find the first result link. Let's say it shows up as `e5`:

```bash
playwright-cli click e5
```

The browser navigates to that page.

**Step 7: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You used `snapshot` to discover what elements exist on the page and their ref IDs. You then used `fill` to enter text into an input box and `press Enter` to submit the form. This is the fundamental pattern for interacting with any form on the web.

---

#### Try it yourself

Challenge: Search for "open source testing tools" on DuckDuckGo, take a snapshot of the results, then screenshot the page with filename `search-results.png`.

#### In Claude Code

```
> Go to DuckDuckGo, search for "open source testing tools", and
  screenshot the results page as search-results.png
```

---

### Use Case 3: Completing a Todo App

**What you'll learn:** `type`, `press`, `check`, `screenshot`

**Goal:** Use the official Playwright demo todo app to add todo items, mark them complete, and take a screenshot.

We will use `https://demo.playwright.dev/todomvc/` - this is a real, publicly accessible demo app built for testing.

---

#### Step-by-step commands

**Step 1: Open the todo app in a visible browser so you can watch**

```bash
playwright-cli open https://demo.playwright.dev/todomvc/ --headed
```

A browser window will open showing the TodoMVC app.

**Step 2: Take a snapshot to see the input field**

```bash
playwright-cli snapshot
```

In the snapshot file, you should see something like:

```yaml
- textbox [e1]: "What needs to be done?"
- heading: "todos"
```

The input field where you type new todos is `e1`.

**Step 3: Add the first todo item**

```bash
playwright-cli type "Buy groceries"
```

Notice we used `type` here, not `fill`. This is because the todo app listens to individual keystrokes, and `type` simulates real keystrokes character by character.

**Step 4: Press Enter to add the item**

```bash
playwright-cli press Enter
```

The todo item is added. Take a snapshot to see the result:

```bash
playwright-cli snapshot
```

You should now see the new todo item appear in the snapshot with its own ref ID.

**Step 5: Add more todo items**

```bash
playwright-cli type "Water the plants"
playwright-cli press Enter
playwright-cli type "Read for 30 minutes"
playwright-cli press Enter
```

**Step 6: Take a snapshot to see all items and find the checkboxes**

```bash
playwright-cli snapshot
```

Your snapshot will now show the three todo items. Each item has a checkbox next to it. It might look like:

```yaml
- textbox [e1]: "What needs to be done?"
- checkbox [e2]: "Buy groceries"    (toggle to mark complete)
- checkbox [e3]: "Water the plants" (toggle to mark complete)
- checkbox [e4]: "Read for 30 minutes" (toggle to mark complete)
- button [e5]: "Clear completed"
```

**Step 7: Mark the first two items as complete**

```bash
playwright-cli check e2
playwright-cli check e3
```

In the browser window (if you used `--headed`), you will see those items get strikethrough text showing they are done.

**Step 8: Take a screenshot of the finished state**

```bash
playwright-cli screenshot --filename=todos-complete.png
```

**Step 9: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You built a complete interaction flow with a real web application. You used `type` (character-by-character input) to add items, `press Enter` to submit them, `check` to tick checkboxes, and captured the final state with a screenshot. This same pattern works for any web form or interactive app.

Note: The actual ref IDs (`e1`, `e2`, etc.) you see may differ from the ones shown here. Always look at your actual snapshot output to find the correct refs for your session.

---

#### Try it yourself

Challenge: Add five todo items to the list, mark three of them complete, then click the "Active" filter to show only incomplete items. Screenshot the filtered view.

Hint: After marking items complete, take a snapshot to find the "Active" filter button ref.

#### In Claude Code

```
> Open https://demo.playwright.dev/todomvc/, add five todo items, mark
  three of them complete, click the Active filter, and screenshot the
  filtered list
```

---

### Use Case 4: Taking Screenshots for Documentation

**What you'll learn:** `screenshot`, `screenshot` with element ref, `--filename`, `pdf`

**Goal:** Capture different kinds of screenshots for use in documentation.

---

#### Types of screenshots

`playwright-cli screenshot` has several modes:

| Command | What it captures |
|---|---|
| `playwright-cli screenshot` | The full visible page |
| `playwright-cli screenshot e5` | Only the element with ref `e5` |
| `playwright-cli screenshot --filename=name.png` | Saves to a specific file |
| `playwright-cli pdf` | Saves the page as a PDF file |
| `playwright-cli pdf --filename=page.pdf` | PDF with a specific filename |

---

#### Step-by-step commands

**Step 1: Open the Playwright documentation homepage**

```bash
playwright-cli open https://playwright.dev --headed
```

**Step 2: Take a full-page screenshot**

```bash
playwright-cli screenshot --filename=playwright-full-page.png
```

Open `playwright-full-page.png` in an image viewer. This captures everything the browser can see.

**Step 3: Find a specific element to screenshot**

```bash
playwright-cli snapshot
```

Look through the snapshot for a navigation element, a hero section, or a code block. Say you find that the navigation bar is element `e7`.

**Step 4: Screenshot just that element**

```bash
playwright-cli screenshot e7 --filename=playwright-navbar.png
```

This crops the screenshot to contain only that specific element. This is useful for documentation where you want to highlight a specific part of a UI.

**Step 5: Save the page as a PDF**

```bash
playwright-cli pdf --filename=playwright-docs.pdf
```

A PDF is saved to your working directory. Open it to see the page rendered as a document.

**Step 6: Take screenshots at different window sizes**

Sometimes you need screenshots for mobile and desktop views. Use `resize` to change the browser window size:

```bash
playwright-cli resize 390 844
playwright-cli screenshot --filename=playwright-mobile.png

playwright-cli resize 1440 900
playwright-cli screenshot --filename=playwright-desktop.png
```

**Step 7: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You captured full-page screenshots, element-specific screenshots, and PDFs. You also resized the browser window to capture different viewport sizes. These capabilities are invaluable for generating documentation, sharing bug reports, or archiving the state of a web page.

---

#### Try it yourself

Challenge: Visit `https://github.com`, take a screenshot of just the header/navigation area, and save it as `github-header.png`. Then take a full-page screenshot and save it as `github-full.png`.

#### In Claude Code

```
> Go to https://playwright.dev and take four screenshots: the full page
  as docs-homepage.png, just the hero section element, the page as a PDF
  called homepage.pdf, and a mobile-sized version at 375x812
```

---

### Use Case 5: Working with Multiple Tabs

**What you'll learn:** `tab-new`, `tab-list`, `tab-select`, `tab-close`

**Goal:** Open multiple browser tabs, switch between them, and work with each independently.

---

#### Why multiple tabs?

Sometimes you need to open several pages at once - for example, comparing two pages side by side, or following links that open in new tabs.

---

#### Step-by-step commands

**Step 1: Open the browser and navigate to the first page**

```bash
playwright-cli open https://playwright.dev
```

You now have one tab open.

**Step 2: Open a second tab**

```bash
playwright-cli tab-new https://github.com/microsoft/playwright
```

This opens a new tab and navigates it to the GitHub repository. You now have two tabs.

**Step 3: Open a third tab (blank, to navigate later)**

```bash
playwright-cli tab-new
```

This opens a blank tab and switches focus to it.

**Step 4: List all open tabs**

```bash
playwright-cli tab-list
```

Expected output:

```
Tabs:
  [0] https://playwright.dev/ - "Fast and reliable end-to-end testing..."
  [1] https://github.com/microsoft/playwright - "GitHub - microsoft/playwright"
  [2] about:blank - "New Tab"
```

Tabs are numbered starting from `0`. The currently active tab is shown with an indicator.

**Step 5: Navigate the blank tab to a page**

The third tab (index `2`) is currently active. Navigate it:

```bash
playwright-cli goto https://example.com
```

**Step 6: Switch to the first tab (index 0)**

```bash
playwright-cli tab-select 0
```

All subsequent commands now apply to the first tab (playwright.dev). Take a snapshot to confirm:

```bash
playwright-cli snapshot
```

The snapshot should show the playwright.dev content.

**Step 7: Take a screenshot of the current tab**

```bash
playwright-cli screenshot --filename=tab-playwright.png
```

**Step 8: Switch to the second tab and screenshot it**

```bash
playwright-cli tab-select 1
playwright-cli screenshot --filename=tab-github.png
```

**Step 9: Close the third tab**

```bash
playwright-cli tab-close 2
```

**Step 10: List tabs again to confirm**

```bash
playwright-cli tab-list
```

You should now see only two tabs.

**Step 11: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You opened three tabs in a single browser session, listed them by index, switched between them with `tab-select`, and closed a specific tab with `tab-close`. Each tab maintains its own independent state (URL, page content, scroll position), but they all share the same cookies and session storage within the same browser session.

---

#### Try it yourself

Challenge: Open four tabs - one each for `https://example.com`, `https://playwright.dev`, `https://github.com`, and `https://nodejs.org`. List all tabs, then screenshot each one with a descriptive filename. Finally, close all except the playwright.dev tab.

#### In Claude Code

```
> Open https://example.com in one tab and https://playwright.dev in
  another tab. List the open tabs, take a screenshot of each one, then
  close the browser.
```

---

### Use Case 6: Saving and Restoring Login State

**What you'll learn:** `fill`, `click`, `state-save`, `state-load`

**Goal:** Log into a website, save your login state to a file, then restore it in a new browser session so you do not have to log in again.

This is one of the most practical features of `playwright-cli`. Logging in once and reusing the session saves time in automation workflows.

---

#### How state saving works

When you log into a website, the site stores your identity in cookies (and sometimes localStorage). `state-save` captures all of those cookies and storage values into a JSON file. Later, `state-load` reads that file and injects all those cookies back into a new browser session, making the site think you are already logged in.

---

#### Step-by-step commands

**Part 1: Log in and save state**

For this example, we will use a demo authentication site. Replace these values with a real site you have an account on.

**Step 1: Open the login page**

```bash
playwright-cli open https://practicetestautomation.com/practice-test-login/ --headed
```

**Step 2: Take a snapshot to find the input fields**

```bash
playwright-cli snapshot
```

Your snapshot will show the login form elements. Find the username input, password input, and submit button refs. For this demo site they might be something like:

```yaml
- textbox [e1]: "Username"
- textbox [e2]: "Password"
- button [e3]: "Submit"
```

**Step 3: Fill in the credentials**

```bash
playwright-cli fill e1 "student"
playwright-cli fill e2 "Password123"
```

**Step 4: Click the submit button**

```bash
playwright-cli click e3
```

**Step 5: Confirm you are logged in**

```bash
playwright-cli snapshot
```

The page should now show a logged-in state (a dashboard, welcome message, etc.).

**Step 6: Save the authentication state**

```bash
playwright-cli state-save auth.json
```

This saves all cookies and storage values to `auth.json` in your current directory.

Important security note: this file contains your session credentials. Do not commit it to version control. Add `auth.json` to your `.gitignore` file.

**Step 7: Close the browser**

```bash
playwright-cli close
```

---

**Part 2: Restore state and skip the login**

**Step 8: Start a completely new browser session**

```bash
playwright-cli open
```

**Step 9: Load the saved state**

```bash
playwright-cli state-load auth.json
```

**Step 10: Navigate directly to the protected page**

```bash
playwright-cli goto https://practicetestautomation.com/logged-in-successfully/
```

**Step 11: Take a snapshot to confirm you are still logged in**

```bash
playwright-cli snapshot
```

You should see the logged-in content without having entered your credentials again.

**Step 12: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You performed a login flow, saved the resulting browser state (cookies + localStorage) to a JSON file, then restored that state in a new browser session. The second session skipped the login entirely because the site's cookies were already present. This pattern is extremely useful for automation workflows where you need to interact with authenticated pages repeatedly.

---

#### Try it yourself

Challenge: Inspect the `auth.json` file with a text editor. You will see it contains cookies with names, values, domains, and expiry dates. This shows you exactly what the browser sends to the server to prove you are logged in.

#### In Claude Code

```
> Log into https://app.example.com/login with my credentials from the
  APP_EMAIL and APP_PASSWORD environment variables. Save the browser
  state to ./auth/auth.json so I can reuse it in future sessions.

> Load the saved auth state from ./auth/auth.json and go to the
  dashboard page. Verify I'm still logged in.
```

---

### Use Case 7: Inspecting Network Traffic

**What you'll learn:** `network`, `console`

**Goal:** Open a web page and inspect what network requests it makes and what messages appear in the browser's developer console.

This is useful for debugging, understanding how a page works, or verifying that specific API calls are being made.

---

#### Step-by-step commands

**Step 1: Open a page that makes network requests**

```bash
playwright-cli open https://playwright.dev
```

**Step 2: Interact with the page to trigger some network activity**

```bash
playwright-cli snapshot
```

Taking a snapshot causes some interaction that may trigger additional network calls.

**Step 3: View all network requests made since the page loaded**

```bash
playwright-cli network
```

Expected output (abbreviated):

```
Network requests:
  GET https://playwright.dev/ [200] 45ms
  GET https://playwright.dev/css/main.css [200] 12ms
  GET https://playwright.dev/js/app.js [200] 23ms
  GET https://playwright.dev/img/logo.svg [200] 8ms
  GET https://fonts.googleapis.com/css2?family=... [200] 34ms
```

Each line shows:
- The HTTP method (`GET`, `POST`, etc.)
- The full URL
- The HTTP status code (`200` = success, `404` = not found, `500` = server error)
- How long the request took

**Step 4: View console messages from the page**

```bash
playwright-cli console
```

This shows all messages that JavaScript on the page has logged to the browser console:

```
Console messages:
  [info] App initialized
  [info] Analytics loaded
  [warning] Deprecated API usage detected
```

**Step 5: Filter console messages by level**

You can filter to only see warnings and errors:

```bash
playwright-cli console warning
```

This shows messages at the `warning` level and above (which includes `error`). Options are:
- `debug` - shows everything
- `info` - shows info, warnings, and errors (default)
- `warning` - shows warnings and errors only
- `error` - shows errors only

**Step 6: Navigate to a page and check for errors**

```bash
playwright-cli goto https://example.com
playwright-cli console error
```

If the page has JavaScript errors, they will appear here. An empty result means no errors - good news.

**Step 7: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You used `network` to see every HTTP request the browser made and their status codes - this tells you what resources a page loads and whether any failed. You used `console` to see JavaScript log messages, which is invaluable for debugging web applications. These are the same things you would see in a browser's DevTools panel, but accessible directly from the command line.

---

#### Try it yourself

Challenge: Open `https://demo.playwright.dev/todomvc/`, add a todo item, then check the network requests. Notice which requests are made when you interact with the app. Then check the console for any messages.

#### In Claude Code

```
> Open https://demo.playwright.dev/todomvc/, add a todo item, then show
  me the network requests the page made and any console messages
```

---

### Use Case 8: Mocking API Responses

**What you'll learn:** `route`, `route-list`, `unroute`

**Goal:** Intercept a network request and return a fake response instead of letting it hit the real server.

This is extremely powerful for testing. It lets you simulate error conditions, test edge cases, or run tests without network connectivity.

---

#### How routing works

When you set up a route, `playwright-cli` intercepts matching network requests before they reach the server and returns whatever you specify. The browser never knows the difference - it receives a response just as if the real server answered.

---

#### Step-by-step commands

**Step 1: Open a browser**

```bash
playwright-cli open
```

**Step 2: Set up a route that returns fake JSON data**

Let's mock an API endpoint to return custom data:

```bash
playwright-cli route "**/api/users" --body='[{"id":1,"name":"Alice"},{"id":2,"name":"Bob"}]' --content-type=application/json
```

Breaking this down:
- `"**/api/users"` - the URL pattern to intercept (the `**` matches any hostname and path prefix)
- `--body=...` - the response body to return
- `--content-type=application/json` - the content type header of the response

**Step 3: Check what routes are active**

```bash
playwright-cli route-list
```

Expected output:

```
Active routes:
  [0] **/api/users -> body: [{"id":1,...}], content-type: application/json
```

**Step 4: Navigate to a page and verify the mock is working**

```bash
playwright-cli goto https://reqres.in/api/users
```

Instead of the real data from reqres.in, the browser receives your fake data. Take a snapshot to confirm.

**Step 5: Set up a route that simulates an error**

You can also make requests fail. This is useful for testing how your application handles server errors:

```bash
playwright-cli route "**/api/products" --status=500
```

Any request to `**/api/products` now returns a `500 Internal Server Error` status.

**Step 6: Set up a route that blocks images**

You can use routes to block specific types of resources, which speeds up page loads in automation:

```bash
playwright-cli route "**/*.{png,jpg,jpeg,gif,webp}" --status=404
```

**Step 7: List all routes**

```bash
playwright-cli route-list
```

**Step 8: Remove a specific route**

```bash
playwright-cli unroute "**/api/users"
```

**Step 9: Remove all routes**

```bash
playwright-cli unroute
```

**Step 10: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You intercepted network requests using URL patterns and substituted your own responses. You simulated a successful API response with custom data, a server error, and blocked images. This is the foundation of API mocking in testing - it lets you test your application in scenarios that might be hard to reproduce with a real server.

---

#### Try it yourself

Challenge: Set up a route that intercepts requests to `**/api/posts` and returns an empty array `[]`. Then navigate to `https://jsonplaceholder.typicode.com/posts` and observe that the page (if it renders the JSON) shows your empty array instead of the real 100 posts.

Note: The `route` command applies to new page loads after it is set. Open a new page or reload after setting up routes to see them in effect.

#### In Claude Code

```
> Open a browser and mock all requests to **/api/posts so they return
  an empty array. Then go to https://jsonplaceholder.typicode.com/posts
  and screenshot what the page shows with the mocked response.
```

---

### Use Case 9: Recording a Video of Your Session

**What you'll learn:** `video-start`, `video-stop`

**Goal:** Record a video of the browser session as you interact with it, saving the result as a `.webm` video file.

Video recording is useful for:
- Creating demo videos of a web application
- Documenting a bug with visual evidence
- Reviewing what automation did when something went wrong

---

#### Step-by-step commands

**Step 1: Open the browser**

```bash
playwright-cli open
```

**Step 2: Start recording**

```bash
playwright-cli video-start
```

From this point forward, everything the browser displays is being recorded.

**Step 3: Navigate to a page**

```bash
playwright-cli goto https://demo.playwright.dev/todomvc/ --headed
```

Note: Video recording captures what happens in the browser regardless of whether you use `--headed` or not.

**Step 4: Perform some actions that will be in the video**

```bash
playwright-cli snapshot
playwright-cli type "Record this task"
playwright-cli press Enter
playwright-cli type "And this one too"
playwright-cli press Enter
playwright-cli check e2
playwright-cli screenshot --filename=todo-state.png
```

**Step 5: Stop the recording and save it**

```bash
playwright-cli video-stop my-session.webm
```

The video is saved as `my-session.webm` in your current directory.

If you do not provide a filename, a timestamped filename is used automatically:

```bash
playwright-cli video-stop
```

**Step 6: Play the video**

Open `my-session.webm` with a video player. VLC media player works on all platforms. The video will show the browser session from the moment you ran `video-start` to when you ran `video-stop`.

**Step 7: Close the browser**

```bash
playwright-cli close
```

---

#### What just happened?

You recorded a browser automation session as a video. The `.webm` format uses the VP8/VP9 codec and plays in most modern video players and web browsers. The recording captures everything at the screen level - page renders, animations, typing, and all visual changes.

---

#### Tracing vs Video

If you need more than just a visual recording - for example, you want to see DOM snapshots, network requests, and console logs - use tracing instead of (or in addition to) video:

```bash
playwright-cli tracing-start
# ... perform actions ...
playwright-cli tracing-stop
```

Tracing produces a detailed record that you can inspect with Playwright's Trace Viewer tool.

---

#### Try it yourself

Challenge: Record a video of yourself searching DuckDuckGo for "playwright cli", clicking the first result, and taking a screenshot. Save the video as `search-demo.webm`.

#### In Claude Code

```
> Record a video of searching DuckDuckGo for "playwright cli", clicking
  the first result, and taking a screenshot. Save the video as
  search-demo.webm
```

---

### Use Case 10: Running Multiple Browser Sessions

**What you'll learn:** `-s` flag, `list`, `close-all`, `kill-all`

**Goal:** Run two completely separate browser sessions at the same time, each with their own cookies, storage, and browsing state.

---

#### Why multiple sessions?

By default, all `playwright-cli` commands share the same default browser session. Sometimes you need isolation - for example:

- Testing the same page as two different logged-in users simultaneously
- Comparing two different versions of a page side by side
- Running parallel automation scripts without them interfering with each other
- Working on one project without disrupting another ongoing automation task

The `-s` (session) flag lets you name your sessions and address them independently.

---

#### Step-by-step commands

**Step 1: Open the first named session**

```bash
playwright-cli -s=session-alpha open https://example.com
```

This creates a browser session named `session-alpha` and navigates to example.com.

**Step 2: Open a second named session**

```bash
playwright-cli -s=session-beta open https://playwright.dev
```

This creates a completely separate browser session named `session-beta`. It has its own cookies, its own tabs, and its own browsing history - entirely independent from `session-alpha`.

**Step 3: List all active sessions**

```bash
playwright-cli list
```

Expected output:

```
Sessions:
  session-alpha  https://example.com/ - "Example Domain"
  session-beta   https://playwright.dev/ - "Playwright"
```

**Step 4: Interact with session-alpha**

```bash
playwright-cli -s=session-alpha snapshot
playwright-cli -s=session-alpha screenshot --filename=session-alpha.png
```

**Step 5: Interact with session-beta**

```bash
playwright-cli -s=session-beta snapshot
playwright-cli -s=session-beta screenshot --filename=session-beta.png
```

Both sessions are running at the same time. Commands are routed to the correct session by the `-s` flag.

**Step 6: Navigate each session independently**

```bash
playwright-cli -s=session-alpha goto https://example.com/page1
playwright-cli -s=session-beta goto https://playwright.dev/docs/intro
```

**Step 7: Set a cookie in one session and verify it is isolated**

```bash
playwright-cli -s=session-alpha cookie-set test_cookie "session-alpha-value"
playwright-cli -s=session-alpha cookie-list

playwright-cli -s=session-beta cookie-list
```

The cookie you set in `session-alpha` will not appear in `session-beta`. Sessions are truly isolated.

**Step 8: Close one specific session**

```bash
playwright-cli -s=session-alpha close
```

Only `session-alpha` is closed. `session-beta` continues running.

**Step 9: List sessions again to confirm**

```bash
playwright-cli list
```

Only `session-beta` should appear now.

**Step 10: Close all remaining sessions**

```bash
playwright-cli close-all
```

Every browser session is closed. If any sessions are unresponsive or zombie processes remain:

```bash
playwright-cli kill-all
```

This forcefully terminates all browser processes.

---

#### What just happened?

You ran two independent browser sessions simultaneously. Each had its own URL, cookies, storage, and browsing state. You targeted each session using the `-s=name` flag, inspected all sessions with `list`, and closed them individually or all at once.

---

#### Using the PLAYWRIGHT_CLI_SESSION environment variable

If you are always working in one specific session (for example, your AI coding agent is configured to use a dedicated session), set the environment variable instead of typing `-s=...` on every command:

**macOS / Linux:**
```bash
export PLAYWRIGHT_CLI_SESSION=my-project
playwright-cli open https://example.com    # uses my-project session automatically
playwright-cli snapshot                    # same session
```

**Windows (Command Prompt):**
```cmd
set PLAYWRIGHT_CLI_SESSION=my-project
playwright-cli open https://example.com
```

**Windows (PowerShell):**
```powershell
$env:PLAYWRIGHT_CLI_SESSION = "my-project"
playwright-cli open https://example.com
```

---

#### Try it yourself

Challenge: Create three sessions - `admin`, `user`, and `guest`. Open a different website in each one. List all sessions. Take a screenshot from each session. Close the `guest` session, then use `close-all` to close the rest.

#### In Claude Code

```
> Open three separate browser sessions named "admin", "user", and
  "guest". Navigate admin to https://example.com, user to
  https://playwright.dev, and guest to https://demo.playwright.dev/todomvc/.
  Screenshot each session, then close them all.
```

---

## 6. Configuration Guide

Instead of typing options on every command, you can put your preferences in a configuration file that `playwright-cli` reads automatically.

### Creating a configuration file

Create a file named `playwright-cli.json` in your project directory. `playwright-cli` will find and load it automatically without you needing to specify it.

Here is a minimal configuration to get started:

```json
{
  "browser": {
    "browserName": "chromium"
  },
  "outputDir": "./playwright-output"
}
```

### Full configuration reference

```json
{
  "browser": {
    "browserName": "chromium",
    "launchOptions": {
      "headless": false,
      "slowMo": 50
    },
    "contextOptions": {
      "viewport": { "width": 1280, "height": 720 },
      "locale": "en-US",
      "timezoneId": "America/New_York"
    }
  },

  "outputDir": "./playwright-output",

  "outputMode": "file",

  "console": {
    "level": "warning"
  },

  "timeouts": {
    "action": 5000,
    "navigation": 60000
  }
}
```

### Configuration options explained

#### `browser.browserName`
Which browser to use. Options: `"chromium"`, `"firefox"`, `"webkit"`.

```json
{ "browser": { "browserName": "firefox" } }
```

#### `browser.launchOptions.headless`
Whether to run in headless mode (no visible window). Set to `false` to always see the browser.

```json
{ "browser": { "launchOptions": { "headless": false } } }
```

#### `browser.launchOptions.slowMo`
Slow down all operations by the specified number of milliseconds. Useful for watching automation run at a pace you can follow.

```json
{ "browser": { "launchOptions": { "slowMo": 100 } } }
```

#### `browser.contextOptions.viewport`
Set the browser window size.

```json
{ "browser": { "contextOptions": { "viewport": { "width": 1440, "height": 900 } } } }
```

#### `outputDir`
Where to save screenshots, snapshots, and other output files.

```json
{ "outputDir": "./my-automation-output" }
```

#### `outputMode`
Whether output goes to stdout (your terminal) or to files.
- `"stdout"` (default): Output printed to terminal
- `"file"`: Output saved to files in `outputDir`

```json
{ "outputMode": "file" }
```

#### `timeouts.action`
How long (in milliseconds) to wait for an element action (like a click) before giving up. Default is 5000ms (5 seconds).

```json
{ "timeouts": { "action": 10000 } }
```

#### `timeouts.navigation`
How long to wait for page navigation to complete. Default is 60000ms (60 seconds).

```json
{ "timeouts": { "navigation": 30000 } }
```

### Using a config file with a specific name

If you want to use a configuration file with a different name, pass it explicitly:

```bash
playwright-cli --config=my-custom-config.json open https://example.com
```

### Example: A config for documentation screenshots

```json
{
  "browser": {
    "browserName": "chromium",
    "launchOptions": {
      "headless": true
    },
    "contextOptions": {
      "viewport": { "width": 1280, "height": 800 }
    }
  },
  "outputDir": "./docs/screenshots",
  "outputMode": "file"
}
```

With this configuration, all screenshots automatically go to `./docs/screenshots/`, the viewport is a standard desktop size, and the browser is always headless.

---

## 7. Headed vs Headless Mode

Understanding the difference between headed and headless mode is important for getting the most out of `playwright-cli`.

### Headless mode (default)

By default, `playwright-cli` runs in **headless** mode, which means the browser runs completely invisibly in the background - no window appears on your screen.

```bash
playwright-cli open https://example.com
# No window appears - but the browser IS running
```

**When to use headless mode:**
- Automated scripts that run on servers (which have no display)
- CI/CD pipelines
- When you just want the output (snapshots, screenshots) without the visual distraction
- When running many automation tasks quickly
- In production environments

**Benefits:**
- Faster startup
- Lower memory usage
- Works on servers and cloud environments with no display

### Headed mode

**Headed** mode shows a real browser window that you can see and watch.

```bash
playwright-cli open https://example.com --headed
```

**When to use headed mode:**
- Learning and exploring - watch what each command does
- Debugging - see visually what the page looks like when something goes wrong
- Building new automation - confirm your commands are doing what you expect
- Demonstrations - show someone else what the automation is doing

### Switching between modes

The `--headed` flag goes on the `open` command:

```bash
# Headless (default):
playwright-cli open https://example.com

# Headed (visible window):
playwright-cli open https://example.com --headed
```

You cannot switch a running session between headed and headless - you need to close and reopen.

### Making headed mode the default

Add it to your configuration file:

```json
{
  "browser": {
    "launchOptions": {
      "headless": false
    }
  }
}
```

### Browser choices

`playwright-cli` supports four browsers:

| Browser | Flag | Notes |
|---|---|---|
| Chromium | `--browser=chromium` | Default. Chrome-based, most widely used. |
| Firefox | `--browser=firefox` | Mozilla Firefox engine. |
| WebKit | `--browser=webkit` | Apple's engine, powers Safari. |
| Microsoft Edge | `--browser=msedge` | Uses the real Edge browser. |
| Google Chrome | `--browser=chrome` | Uses the real Chrome browser. |

```bash
playwright-cli open https://example.com --browser=firefox --headed
playwright-cli open https://example.com --browser=webkit --headed
playwright-cli open https://example.com --browser=msedge --headed
```

---

## 8. Tips and Tricks

### Always take a snapshot before interacting

Before using `click`, `fill`, or any element-targeting command, run `snapshot` to get fresh ref IDs. Using stale refs from a previous snapshot is a common cause of errors.

```bash
playwright-cli goto https://example.com
playwright-cli snapshot    # <-- always do this to get current refs
playwright-cli click e5    # then interact
```

### Refs change on every navigation

After any navigation (clicking a link, pressing Enter on a form, running `goto`), the page changes and so do the element refs. Always take a new snapshot after navigation.

### Use `--headed` while developing

When building a new automation script, use `--headed` so you can see what the browser is doing. Switch to headless only when you are confident everything works.

```bash
playwright-cli open https://example.com --headed
```

### Use descriptive session names

If you use named sessions, give them meaningful names. `playwright-cli -s=admin-user` is much clearer than `playwright-cli -s=s1`.

### Save screenshots with timestamps

When automating and capturing screenshots for records, use timestamps in filenames to avoid overwriting:

```bash
playwright-cli screenshot --filename="page-$(date +%Y%m%d-%H%M%S).png"
```

### Use the persistent flag for login sessions

If you log into a site frequently, use `--persistent` to keep the browser profile on disk. Your login session will survive between `playwright-cli` runs.

```bash
playwright-cli open https://myapp.com --persistent
```

### Block images to speed up automation

If you do not need images in your automation, block them to make page loads faster:

```bash
playwright-cli route "**/*.{png,jpg,jpeg,gif,webp,svg}" --status=404
playwright-cli goto https://news-site.com    # loads much faster without images
```

### Close sessions when done

Leaving browser sessions running wastes memory. Always close them when finished:

```bash
playwright-cli close        # close default session
playwright-cli close-all    # close every session
```

### Handle dialog boxes

Some pages show alert, confirm, or prompt dialogs. These will block automation if not handled. Dismiss or accept them:

```bash
playwright-cli dialog-accept          # accept (OK) the dialog
playwright-cli dialog-dismiss         # dismiss (Cancel) the dialog
playwright-cli dialog-accept "text"   # accept a prompt and type this text
```

### Resize the browser for mobile testing

Test your page at mobile dimensions:

```bash
playwright-cli resize 390 844    # iPhone 15 size
playwright-cli screenshot --filename=mobile-view.png
playwright-cli resize 1280 800   # Desktop size
playwright-cli screenshot --filename=desktop-view.png
```

### Run the visual dashboard to monitor sessions

If you have multiple sessions running, open the dashboard to see them all at once:

```bash
playwright-cli show
```

A window opens showing live previews of all active browser sessions. You can click on any session to take control.

---

## 9. Troubleshooting

### "playwright-cli: command not found"

The `playwright-cli` binary is not in your PATH. Try these solutions:

**Solution 1:** Use `npx`:
```bash
npx playwright-cli open https://example.com
```

**Solution 2:** Reinstall globally:
```bash
npm install -g @playwright/cli@latest
```

**Solution 3:** Check where npm installs global packages:
```bash
npm config get prefix
```
Make sure that path's `bin` directory is in your system PATH.

---

### "browserType.launch: Failed to launch chromium"

The browser binary is not installed or cannot be found.

**Solution:**
```bash
npx playwright install
```

This downloads the browser binaries. It may take a few minutes.

If that does not work on Linux, you may need system dependencies:

```bash
npx playwright install-deps
```

---

### Element not found / ref ID error

You tried to use a ref ID that does not exist on the current page.

**Cause:** The page changed since you took your last snapshot, making the old refs invalid.

**Solution:** Take a fresh snapshot and use the new ref IDs:

```bash
playwright-cli snapshot
# Look at the new snapshot file for current ref IDs
playwright-cli click e7   # use refs from the NEW snapshot
```

---

### Commands time out

Actions (clicks, fills) time out after 5 seconds by default if the element is not found or not interactable.

**Solution 1:** Increase the timeout in your config file:
```json
{ "timeouts": { "action": 15000 } }
```

**Solution 2:** Check that the element ref you are targeting actually exists in the current snapshot.

**Solution 3:** The page may not have finished loading. Try taking a snapshot first to wait for the page to settle.

---

### Screenshots are blank or cut off

The page may still be loading when you take the screenshot.

**Solution 1:** Take a snapshot first (which waits for the page to be ready) before screenshotting:
```bash
playwright-cli goto https://example.com
playwright-cli snapshot     # waits for page, shows elements
playwright-cli screenshot   # page is ready now
```

**Solution 2:** Resize the window to ensure full content is visible:
```bash
playwright-cli resize 1280 900
playwright-cli screenshot
```

---

### Video or trace files not appearing

**Solution:** Check your current working directory - files are saved to the directory where you ran the command (or the `outputDir` set in your config).

```bash
# Find recently created webm files in the current directory
playwright-cli video-stop my-video.webm
# Then look in your current directory for my-video.webm
```

---

### Multiple sessions interfere with each other

**Cause:** All commands without `-s=` go to the same default session.

**Solution:** Use named sessions with the `-s` flag:
```bash
playwright-cli -s=project-a open https://site-a.com
playwright-cli -s=project-b open https://site-b.com
playwright-cli -s=project-a snapshot   # targets project-a only
```

---

### Stale browser processes after a crash

If `playwright-cli` crashed or was interrupted, browser processes may still be running in the background.

**Solution:**
```bash
playwright-cli kill-all
```

This forcefully terminates all browser processes managed by playwright-cli.

---

### "Permission denied" errors on Linux/macOS

When installing globally with `npm install -g`, you may get permission errors.

**Solution 1:** Use sudo (not recommended for npm but works):
```bash
sudo npm install -g @playwright/cli@latest
```

**Solution 2 (recommended):** Use nvm (Node Version Manager) which installs Node.js in your home directory, avoiding permission issues entirely:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20
npm install -g @playwright/cli@latest
```

---

## 10. Where to Go from Here

You now know everything you need to start using `playwright-cli` effectively. Here are resources to go deeper:

### Reference guides included with playwright-cli

After installing, run this command to install the skill files locally:

```bash
playwright-cli install --skills
```

This places detailed reference guides in your project's `skills/playwright-cli/references/` directory:

| Guide | What it covers |
|---|---|
| `request-mocking.md` | Advanced API mocking with conditional responses, delays, and network failures |
| `running-code.md` | Executing arbitrary Playwright JavaScript for advanced scenarios |
| `session-management.md` | Managing multiple browser sessions with full isolation |
| `storage-state.md` | Cookies, localStorage, sessionStorage, and IndexedDB |
| `test-generation.md` | How playwright-cli generates Playwright test code from your interactions |
| `tracing.md` | Recording and inspecting detailed execution traces |
| `video-recording.md` | Capturing sessions as video for demos and debugging |

### Official Playwright documentation

- **Playwright API Reference**: [playwright.dev/docs/api/class-playwright](https://playwright.dev/docs/api/class-playwright)
- **Playwright Getting Started**: [playwright.dev/docs/intro](https://playwright.dev/docs/intro)
- **Writing tests**: [playwright.dev/docs/writing-tests](https://playwright.dev/docs/writing-tests)

### GitHub repository

- **playwright-cli source**: [github.com/microsoft/playwright-cli](https://github.com/microsoft/playwright-cli)
- **Report issues**: Use the GitHub Issues tab to report bugs or request features
- **playwright main repository**: [github.com/microsoft/playwright](https://github.com/microsoft/playwright)

### Quick command reference

```bash
# Open and navigate
playwright-cli open [url] [--headed] [--browser=chromium|firefox|webkit|msedge]
playwright-cli goto <url>
playwright-cli go-back
playwright-cli go-forward
playwright-cli reload
playwright-cli close

# Observe the page
playwright-cli snapshot
playwright-cli screenshot [ref] [--filename=name.png]
playwright-cli pdf [--filename=name.pdf]

# Interact with elements
playwright-cli click <ref>
playwright-cli fill <ref> "text"
playwright-cli type "text"
playwright-cli press <key>
playwright-cli check <ref>
playwright-cli uncheck <ref>
playwright-cli select <ref> <value>
playwright-cli hover <ref>

# Tabs
playwright-cli tab-new [url]
playwright-cli tab-list
playwright-cli tab-select <index>
playwright-cli tab-close [index]

# Sessions
playwright-cli -s=<name> <command>
playwright-cli list
playwright-cli close-all
playwright-cli kill-all

# Storage
playwright-cli state-save [filename]
playwright-cli state-load <filename>
playwright-cli cookie-list
playwright-cli cookie-set <name> <value>
playwright-cli localstorage-list
playwright-cli localstorage-set <key> <value>

# Network
playwright-cli network
playwright-cli console [level]
playwright-cli route "<pattern>" [--body=...] [--status=...] [--content-type=...]
playwright-cli route-list
playwright-cli unroute [pattern]

# Recording
playwright-cli video-start
playwright-cli video-stop [filename.webm]
playwright-cli tracing-start
playwright-cli tracing-stop

# Dashboard
playwright-cli show
```

---

*This guide covers playwright-cli version 0.1.x. Commands and output format may evolve in newer versions. Always check `playwright-cli --help` for the most up-to-date command list.*
