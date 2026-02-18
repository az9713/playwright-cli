# AI Workflows with playwright-cli

A practical guide for developers integrating browser automation into real workflows using
[playwright-cli](https://github.com/microsoft/playwright-cli) — the CLI-first browser automation
tool built by Microsoft specifically for AI coding agents like Claude Code and GitHub Copilot.

## About playwright-cli

playwright-cli drives Playwright from the command line. Every command outputs a snapshot of the
current page state (element refs, URL, title) and the generated Playwright TypeScript code for that
action. This makes it uniquely suited for AI agents: the agent issues CLI commands, reads structured
output, and never has to parse raw HTML or manage a long-lived browser process itself.

Key properties that make it suitable for automated workflows:

- **Token-efficient** — agents receive concise structured output, not verbose DOM trees
- **Stateful sessions** — browsers persist between CLI calls within a named session
- **Parallel sessions** — multiple browsers run simultaneously via `-s=name`
- **Generated test code** — every action produces copy-paste-ready Playwright TypeScript
- **Full Playwright access** — `run-code` escapes the CLI when you need arbitrary Playwright logic

## Prerequisites (all workflows)

```bash
# Install globally
npm install -g @playwright/cli@latest

# Install Playwright browsers
npx playwright install chromium firefox webkit

# Install skills for AI agent integration (optional but recommended)
playwright-cli install --skills

# Verify
playwright-cli --help
```

---

## Using These Workflows in Claude Code

Every bash workflow documented below can also be invoked through **natural language prompts** in
[Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's AI coding agent for
the terminal. Instead of copying and adapting bash scripts, you describe what you want in plain
English, and Claude Code translates your request into the correct playwright-cli commands and
executes them.

### What is Claude Code?

Claude Code is an agentic coding tool from Anthropic that lives in your terminal. It can read your
project files, run shell commands, edit code, and interact with external tools — all guided by
natural language conversation. When playwright-cli skills are installed, Claude Code knows every
playwright-cli command and can chain them together to accomplish complex browser automation tasks.

### Setup — What You Need Before Starting

Follow these steps in order. Each step depends on the one before it.

**Step 1 — Install Claude Code**

```bash
# Install Claude Code globally via npm
npm install -g @anthropic-ai/claude-code

# Verify the installation
claude --version
```

You will need an Anthropic API key or a Claude subscription. On first run, Claude Code will
prompt you to authenticate. Follow the on-screen instructions.

> For full installation instructions (including system requirements, authentication options,
> and IDE integrations), see: https://docs.anthropic.com/en/docs/claude-code/getting-started

**Step 2 — Install playwright-cli**

```bash
# Install globally
npm install -g @playwright/cli@latest

# Install browser engines
npx playwright install chromium firefox webkit

# Verify
playwright-cli --help
```

**Step 3 — Install the playwright-cli skill into Claude Code**

There are two ways to give Claude Code knowledge of playwright-cli commands:

**Option A — Install skill files directly (recommended for per-project use)**

```bash
# From your project directory
playwright-cli install --skills

# This creates: .claude/skills/playwright-cli/SKILL.md
#                .claude/skills/playwright-cli/references/*.md
```

Claude Code automatically reads `.claude/skills/` when it starts a session in that directory.
No additional configuration is needed.

**Option B — Install the Claude Code plugin (recommended for global use)**

```bash
# Install the playwright-cli plugin from the marketplace
claude plugin add @playwright/cli
```

The plugin bundles the same skill files and makes them available in every Claude Code session,
regardless of which directory you are in.

**Step 4 — Verify the integration**

```bash
# Start Claude Code
claude

# Then type a natural language prompt like:
> Open a browser and go to https://example.com, take a screenshot, then close the browser
```

If Claude Code responds by running `playwright-cli open`, `playwright-cli goto`,
`playwright-cli screenshot`, and `playwright-cli close` commands, the integration is working.

### How It Works Under the Hood

```
You (natural language)         Claude Code                    playwright-cli
─────────────────────          ──────────────────────         ──────────────────
"Take screenshots of           Reads SKILL.md to learn        Executes commands:
 my site on 3 browsers"  ───>  available commands,       ───>  -s=chrome open ...
                               plans the sequence,             -s=firefox open ...
                               executes each command           -s=webkit open ...
                               and reads output                screenshot ...
                                                               close-all
```

1. You type a natural language prompt in Claude Code
2. Claude Code reads the playwright-cli skill files to understand available commands and syntax
3. Claude Code plans a sequence of commands to fulfill your request
4. Claude Code executes each `playwright-cli` command via Bash and reads the output (snapshots)
5. Claude Code uses snapshot output (element refs like e1, e2) to inform subsequent commands
6. Claude Code reports results back to you in natural language

### Prompting Tips

- **Mention playwright-cli when other browser tools are available.** If Claude Code has access
  to MCP browser extensions or other automation tools, a generic prompt may not use playwright-cli.
  Say "using playwright-cli, test the login form" or add `For all browser automation, use
  playwright-cli commands.` to your project's `CLAUDE.md`.

- **Be specific about your goal, not the commands.** Say "test the login form with invalid
  email formats" rather than "run playwright-cli fill e1 with bad emails". Claude Code knows
  the commands — you provide the intent.

- **Name your target URL explicitly.** Claude Code cannot guess your application's URL.
  Example: "Go to https://staging.myapp.com and test the checkout flow"

- **Mention browsers if you want cross-browser testing.** By default Claude Code will use
  Chromium. Say "test on Chromium, Firefox, and WebKit" to get parallel sessions.

- **Ask for output artifacts.** Say "save screenshots to ./output/" or "save the auth state
  to ./auth/auth.json" so Claude Code knows where to write files.

- **Reference workflows by name.** If you have read this document, you can say things like
  "Run Workflow 5 (Accessibility Audit) against https://mysite.com" and Claude Code will
  understand the intent.

- **Chain workflows.** You can combine multiple workflows: "First save login state for
  admin@example.com, then use that state to run a visual regression test on the dashboard
  and settings pages."

- **Ask Claude Code to adapt scripts.** You can paste or reference a bash script from this
  document and say "adapt this for my site at https://myapp.com with the login page at /signin"
  and Claude Code will customize the commands.

### Permissions and Safety

When Claude Code runs playwright-cli commands, it will ask for your permission the first time
it executes a Bash command. You can:

- **Approve individually** — review each command before it runs
- **Approve the pattern** — allow all `playwright-cli` commands for the session
- **Use `--dangerously-skip-permissions`** — skip all permission prompts (only for trusted,
  non-production environments)

The skill file includes `allowed-tools: Bash(playwright-cli:*)` which pre-authorizes Claude Code
to run playwright-cli commands without prompting, when the skill is installed.

---

## Table of Contents

1. [Automated Visual Regression Testing](#workflow-1-automated-visual-regression-testing)
2. [Cross-Browser Compatibility Testing](#workflow-2-cross-browser-compatibility-testing)
3. [Automated Form Testing Suite](#workflow-3-automated-form-testing-suite)
4. [API Mocking for Frontend Development](#workflow-4-api-mocking-for-frontend-development)
5. [Automated Accessibility Audit](#workflow-5-automated-accessibility-audit)
6. [Web Scraping Pipeline](#workflow-6-web-scraping-pipeline)
7. [Automated Login State Management](#workflow-7-automated-login-state-management)
8. [Performance Monitoring Dashboard](#workflow-8-performance-monitoring-dashboard)
9. [Automated Screenshot Documentation](#workflow-9-automated-screenshot-documentation)
10. [End-to-End User Journey Testing](#workflow-10-end-to-end-user-journey-testing)
11. [Cookie Consent Testing](#workflow-11-cookie-consent-testing)
12. [Multi-Language and Locale Testing](#workflow-12-multi-language-and-locale-testing)
13. [Responsive Design Testing](#workflow-13-responsive-design-testing)
14. [Dark Mode and Theme Testing](#workflow-14-dark-mode-and-theme-testing)
15. [Automated Link Checker](#workflow-15-automated-link-checker)
16. [Content Monitoring and Change Detection](#workflow-16-content-monitoring-and-change-detection)
17. [Automated Test Code Generation](#workflow-17-automated-test-code-generation)
18. [CI/CD Integration Pipeline](#workflow-18-cicd-integration-pipeline)
19. [Debug Session Recording](#workflow-19-debug-session-recording)
20. [Multi-Tenant Application Testing](#workflow-20-multi-tenant-application-testing)
21. [Competitive Analysis Automation](#workflow-21-competitive-analysis-automation)
22. [SEO Audit Automation](#workflow-22-seo-audit-automation)
23. [Email Template Preview Testing](#workflow-23-email-template-preview-testing)
24. [Third-Party Widget Integration Testing](#workflow-24-third-party-widget-integration-testing)
25. [Automated Onboarding Flow Validation](#workflow-25-automated-onboarding-flow-validation)

---

## Workflow 1: Automated Visual Regression Testing

### What

Take baseline screenshots of your application, run your changes, take new screenshots, and compare
them to detect unintended visual regressions. Use named sessions to keep baseline and current states
isolated during comparison runs.

### Why

Visual regressions slip through code review constantly — a CSS specificity change three files away
breaks the payment form layout, a dependency upgrade shifts button padding by 2px across every
page. Automated screenshot diffing catches these before they reach users. This workflow produces
a repeatable, scriptable evidence trail that integrates naturally into CI.

### Prerequisites

- A running local dev server or staging URL
- `pixelmatch` or any image diff tool (`npm install -g pixelmatch` or use ImageMagick's `compare`)
- A `baselines/` directory to store reference screenshots

### How

**Step 1 — Capture baselines (run once, on a known-good build)**

```bash
#!/bin/bash
# scripts/capture-baselines.sh

SITE="https://staging.example.com"
BASELINE_DIR="./baselines"
mkdir -p "$BASELINE_DIR"

playwright-cli open "$SITE" --browser=chromium

# Home page
playwright-cli goto "$SITE"
playwright-cli resize 1440 900
playwright-cli screenshot --filename="$BASELINE_DIR/home.png"

# Login page
playwright-cli goto "$SITE/login"
playwright-cli screenshot --filename="$BASELINE_DIR/login.png"

# Dashboard (authenticated)
playwright-cli state-load auth.json
playwright-cli goto "$SITE/dashboard"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$BASELINE_DIR/dashboard.png"

# Settings page
playwright-cli goto "$SITE/settings"
playwright-cli screenshot --filename="$BASELINE_DIR/settings.png"

playwright-cli close
echo "Baselines saved to $BASELINE_DIR"
```

**Step 2 — Capture current state (run after every change)**

```bash
#!/bin/bash
# scripts/capture-current.sh

SITE="https://staging.example.com"
CURRENT_DIR="./screenshots/current"
mkdir -p "$CURRENT_DIR"

playwright-cli open "$SITE" --browser=chromium

playwright-cli goto "$SITE"
playwright-cli resize 1440 900
playwright-cli screenshot --filename="$CURRENT_DIR/home.png"

playwright-cli goto "$SITE/login"
playwright-cli screenshot --filename="$CURRENT_DIR/login.png"

playwright-cli state-load auth.json
playwright-cli goto "$SITE/dashboard"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$CURRENT_DIR/dashboard.png"

playwright-cli goto "$SITE/settings"
playwright-cli screenshot --filename="$CURRENT_DIR/settings.png"

playwright-cli close
```

**Step 3 — Compare and report**

```bash
#!/bin/bash
# scripts/compare-screenshots.sh

BASELINE_DIR="./baselines"
CURRENT_DIR="./screenshots/current"
DIFF_DIR="./screenshots/diffs"
mkdir -p "$DIFF_DIR"

FAILED=0

for baseline in "$BASELINE_DIR"/*.png; do
  name=$(basename "$baseline")
  current="$CURRENT_DIR/$name"
  diff="$DIFF_DIR/$name"

  if [ ! -f "$current" ]; then
    echo "MISSING: $name not found in current screenshots"
    FAILED=1
    continue
  fi

  # Using ImageMagick compare (install with: brew install imagemagick)
  DIFF_PIXELS=$(compare -metric AE "$baseline" "$current" "$diff" 2>&1)

  if [ "$DIFF_PIXELS" -gt "100" ]; then
    echo "FAIL: $name — $DIFF_PIXELS pixels differ"
    FAILED=1
  else
    echo "PASS: $name — $DIFF_PIXELS pixels differ"
  fi
done

exit $FAILED
```

**Step 4 — Update baselines when changes are intentional**

```bash
# Promote current screenshots to baselines after an approved visual change
cp ./screenshots/current/*.png ./baselines/
echo "Baselines updated"
```

### Example Output

```
PASS: home.png — 0 pixels differ
PASS: login.png — 12 pixels differ
FAIL: dashboard.png — 3847 pixels differ
PASS: settings.png — 0 pixels differ
```

### Integration Tips

- Run `capture-current.sh` and `compare-screenshots.sh` as a CI step on every pull request
- Store baseline images in Git LFS or a dedicated artifact store
- Post the diff images as PR comments using the GitHub API when failures occur
- Set a pixel threshold (100-500) rather than zero to tolerate sub-pixel antialiasing differences

### In Claude Code

Instead of running the bash scripts above, start Claude Code and use prompts like:

```
> Take baseline screenshots of https://staging.example.com — capture the home page,
  login page, dashboard (using auth from ./auth/auth.json), and settings page.
  Save them to ./baselines/

> Now take current screenshots of the same pages and compare them against the
  baselines. Report any pages with more than 100 pixels of difference.

> The dashboard changed intentionally. Update the baseline for dashboard.png only.
```

### Variations

- Capture element-level screenshots (`playwright-cli screenshot e5`) to isolate specific components
- Add `playwright-cli resize 375 812` for mobile baseline sets alongside desktop
- Use multiple named sessions to compare baseline and current side by side in parallel

---

## Workflow 2: Cross-Browser Compatibility Testing

### What

Run the exact same interaction sequence across Chromium, Firefox, and WebKit simultaneously using
named sessions, capture screenshots from each, and compare to catch browser-specific rendering
differences.

### Why

"It works in Chrome" is the most expensive sentence in web development. Layout engine differences,
CSS support gaps, and JavaScript API availability vary across browsers. Running parallel sessions
with playwright-cli makes cross-browser testing a scripted, automated step rather than a manual
checklist.

### Prerequisites

- All three Playwright browsers installed: `npx playwright install chromium firefox webkit`
- Target application URL

### How

```bash
#!/bin/bash
# scripts/cross-browser-test.sh

SITE="${1:-https://demo.playwright.dev/todomvc/}"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
OUTPUT_DIR="./screenshots/cross-browser/$TIMESTAMP"
mkdir -p "$OUTPUT_DIR"

echo "Testing $SITE across browsers..."

# Launch all three browsers in parallel
playwright-cli -s=chrome open "$SITE" --browser=chromium &
playwright-cli -s=firefox open "$SITE" --browser=firefox &
playwright-cli -s=webkit open "$SITE" --browser=webkit &
wait

echo "All browsers ready. Setting viewport..."

playwright-cli -s=chrome resize 1440 900
playwright-cli -s=firefox resize 1440 900
playwright-cli -s=webkit resize 1440 900

# --- Run the same interaction on all three ---

# Add a todo item
playwright-cli -s=chrome snapshot
# Inspect output, then use the ref for the input — example ref e1
playwright-cli -s=chrome click e1
playwright-cli -s=chrome type "Buy groceries"
playwright-cli -s=chrome press Enter
playwright-cli -s=chrome type "Water the plants"
playwright-cli -s=chrome press Enter

playwright-cli -s=firefox click e1
playwright-cli -s=firefox type "Buy groceries"
playwright-cli -s=firefox press Enter
playwright-cli -s=firefox type "Water the plants"
playwright-cli -s=firefox press Enter

playwright-cli -s=webkit click e1
playwright-cli -s=webkit type "Buy groceries"
playwright-cli -s=webkit press Enter
playwright-cli -s=webkit type "Water the plants"
playwright-cli -s=webkit press Enter

# Screenshot all three browsers
playwright-cli -s=chrome screenshot --filename="$OUTPUT_DIR/chrome-initial.png"
playwright-cli -s=firefox screenshot --filename="$OUTPUT_DIR/firefox-initial.png"
playwright-cli -s=webkit screenshot --filename="$OUTPUT_DIR/webkit-initial.png"

# Test a completed state
playwright-cli -s=chrome snapshot
# Check the first todo item (adjust ref from snapshot output)
playwright-cli -s=chrome check e21

playwright-cli -s=firefox snapshot
playwright-cli -s=firefox check e21

playwright-cli -s=webkit snapshot
playwright-cli -s=webkit check e21

playwright-cli -s=chrome screenshot --filename="$OUTPUT_DIR/chrome-completed.png"
playwright-cli -s=firefox screenshot --filename="$OUTPUT_DIR/firefox-completed.png"
playwright-cli -s=webkit screenshot --filename="$OUTPUT_DIR/webkit-completed.png"

# Clean up
playwright-cli close-all

echo "Screenshots saved to $OUTPUT_DIR"
echo "Files:"
ls "$OUTPUT_DIR"
```

**Compare across browsers (using ImageMagick)**

```bash
#!/bin/bash
# scripts/cross-browser-diff.sh
# Compare Firefox and WebKit screenshots against Chrome as reference

SCREENSHOT_DIR="${1:?Usage: $0 <screenshot-dir>}"
DIFF_DIR="$SCREENSHOT_DIR/diffs"
mkdir -p "$DIFF_DIR"

for state in initial completed; do
  reference="$SCREENSHOT_DIR/chrome-$state.png"

  for browser in firefox webkit; do
    target="$SCREENSHOT_DIR/$browser-$state.png"
    diff_out="$DIFF_DIR/chrome-vs-$browser-$state.png"

    pixels=$(compare -metric AE "$reference" "$target" "$diff_out" 2>&1)
    echo "chrome vs $browser ($state): $pixels pixels differ"
  done
done
```

### Example Output

```
All browsers ready. Setting viewport...
chrome vs firefox (initial): 234 pixels differ
chrome vs webkit (initial): 891 pixels differ
chrome vs firefox (completed): 201 pixels differ
chrome vs webkit (completed): 847 pixels differ
```

### Integration Tips

- Run nightly against your staging branch to catch browser regressions early
- Add `--browser=msedge` for Microsoft Edge testing (Chromium-based but different defaults)
- Save snapshots (`playwright-cli -s=chrome snapshot --filename=chrome-state.yml`) to compare
  element structure across browsers, not just screenshots

### In Claude Code

```
> Open https://demo.playwright.dev/todomvc/ in Chromium, Firefox, and WebKit
  simultaneously. Add two todo items ("Buy groceries" and "Water the plants") in
  each browser, then screenshot all three and report any visual differences.
```

### Variations

- Test mobile viewports: set `playwright-cli resize 390 844` (iPhone 14) before screenshots
- Use `playwright-cli -s=chrome open "$SITE" --browser=chromium --headed` during development
  to watch the automation in real time on a specific browser

---

## Workflow 3: Automated Form Testing Suite

### What

Systematically test form validation by submitting every combination of valid, invalid, and edge-case
inputs, capturing screenshots of the resulting error/success states, and verifying that error
messages appear for the right fields.

### Why

Forms are where users fail most often and where developers make the most validation mistakes.
Manually testing every combination of blank fields, too-long strings, invalid email formats, and
XSS attempts is tedious and error-prone. This workflow turns that manual checklist into a repeatable
script.

### Prerequisites

- A form-containing URL (login, registration, checkout, contact, etc.)
- An `output/form-tests/` directory for screenshots

### How

```bash
#!/bin/bash
# scripts/test-registration-form.sh
# Tests a registration form at $SITE/register

SITE="https://app.example.com"
OUT="./output/form-tests"
mkdir -p "$OUT"

# --- Helper: reset form state before each test case ---
reset_form() {
  playwright-cli goto "$SITE/register"
  playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
}

# Open browser once
playwright-cli open "$SITE"
reset_form

# Get element refs by inspecting the snapshot
playwright-cli snapshot --filename="$OUT/00-initial-state.yml"
# Refs: e1=name, e2=email, e3=password, e4=confirm-password, e5=submit button
# (Adjust these refs based on actual snapshot output for your form)

echo "=== Test Case 1: Submit empty form ==="
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/01-empty-form-errors.png"
playwright-cli snapshot --filename="$OUT/01-empty-form-errors.yml"

echo "=== Test Case 2: Invalid email format ==="
reset_form
playwright-cli fill e1 "Jane Doe"
playwright-cli fill e2 "not-an-email"
playwright-cli fill e3 "Password123!"
playwright-cli fill e4 "Password123!"
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/02-invalid-email.png"

echo "=== Test Case 3: Weak password ==="
reset_form
playwright-cli fill e1 "Jane Doe"
playwright-cli fill e2 "jane@example.com"
playwright-cli fill e3 "weak"
playwright-cli fill e4 "weak"
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/03-weak-password.png"

echo "=== Test Case 4: Password mismatch ==="
reset_form
playwright-cli fill e1 "Jane Doe"
playwright-cli fill e2 "jane@example.com"
playwright-cli fill e3 "Password123!"
playwright-cli fill e4 "DifferentPass456!"
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/04-password-mismatch.png"

echo "=== Test Case 5: Name too long (boundary test) ==="
reset_form
LONG_NAME=$(python3 -c "print('A' * 256)")
playwright-cli fill e1 "$LONG_NAME"
playwright-cli fill e2 "jane@example.com"
playwright-cli fill e3 "Password123!"
playwright-cli fill e4 "Password123!"
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/05-name-too-long.png"

echo "=== Test Case 6: SQL injection attempt ==="
reset_form
playwright-cli fill e1 "'; DROP TABLE users; --"
playwright-cli fill e2 "jane@example.com"
playwright-cli fill e3 "Password123!"
playwright-cli fill e4 "Password123!"
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/06-sql-injection.png"

echo "=== Test Case 7: XSS attempt ==="
reset_form
playwright-cli fill e1 "<script>alert('xss')</script>"
playwright-cli fill e2 "jane@example.com"
playwright-cli fill e3 "Password123!"
playwright-cli fill e4 "Password123!"
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/07-xss-attempt.png"

echo "=== Test Case 8: Valid submission ==="
reset_form
playwright-cli fill e1 "Jane Doe"
playwright-cli fill e2 "jane+test@example.com"
playwright-cli fill e3 "Password123!"
playwright-cli fill e4 "Password123!"
playwright-cli click e5
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/08-successful-registration.png"

echo "=== Test Case 9: Duplicate email ==="
# Navigate back and try the same email again
playwright-cli goto "$SITE/register"
playwright-cli fill e1 "Jane Doe"
playwright-cli fill e2 "jane+test@example.com"
playwright-cli fill e3 "Password123!"
playwright-cli fill e4 "Password123!"
playwright-cli click e5
playwright-cli screenshot --filename="$OUT/09-duplicate-email.png"

playwright-cli close
echo "Form test screenshots saved to $OUT"
```

### Example Output

```
=== Test Case 1: Submit empty form ===
=== Test Case 2: Invalid email format ===
=== Test Case 3: Weak password ===
=== Test Case 4: Password mismatch ===
=== Test Case 5: Name too long (boundary test) ===
=== Test Case 6: SQL injection attempt ===
=== Test Case 7: XSS attempt ===
=== Test Case 8: Valid submission ===
=== Test Case 9: Duplicate email ===
Form test screenshots saved to ./output/form-tests
```

### Integration Tips

- Pair with an AI agent to read the snapshot output for each error state and verify the correct
  error message text appears next to the correct field
- Use `playwright-cli eval "document.querySelectorAll('.error-message').length"` to count visible
  error messages programmatically
- Route the submit endpoint to return controlled responses: `playwright-cli route "**/api/register" --status=409 --body='{"error":"Email already exists"}'`

### In Claude Code

```
> Test the registration form at https://app.example.com/register with these cases:
  empty submission, invalid email, weak password, password mismatch, a 256-character
  name, an SQL injection attempt, an XSS attempt, a valid submission, and a duplicate
  email. Screenshot each result to ./output/form-tests/
```

### Variations

- Add `playwright-cli console` after each submission to capture any JavaScript errors thrown during
  validation
- Test keyboard-only form completion by replacing `fill` commands with `click` + `type` + `Tab`
  sequences to verify focus management

---

## Workflow 4: API Mocking for Frontend Development

### What

Intercept network requests from the browser and return mock responses, enabling frontend development
and testing to proceed independently of backend availability. Mock success responses, error states,
loading delays, and partial data.

### Why

Frontend and backend teams rarely finish at the same time. When the API is down, in flux, or
unavailable in a local dev environment, the route command lets the frontend team keep moving.
It also enables deterministic testing of error-handling UI that is otherwise hard to trigger.

### Prerequisites

- A frontend application that makes API calls
- Knowledge of the API endpoints and response shapes

### How

**Basic mocking — override an endpoint with static JSON**

```bash
playwright-cli open https://app.example.com

# Mock the users list endpoint
playwright-cli route "**/api/users" \
  --body='[{"id":1,"name":"Alice Chen","role":"admin"},{"id":2,"name":"Bob Smith","role":"viewer"}]' \
  --content-type=application/json

playwright-cli goto https://app.example.com/users
playwright-cli screenshot --filename=users-mocked.png
```

**Mock an error response to test error handling UI**

```bash
playwright-cli open https://app.example.com

# Simulate a 500 Internal Server Error
playwright-cli route "**/api/users" --status=500 --body='{"error":"Internal Server Error"}'

playwright-cli goto https://app.example.com/users
playwright-cli screenshot --filename=users-500-error.png

# Simulate a 401 Unauthorized
playwright-cli unroute "**/api/users"
playwright-cli route "**/api/users" --status=401 --body='{"error":"Unauthorized"}'

playwright-cli reload
playwright-cli screenshot --filename=users-401-error.png
```

**Simulate a slow API response to test loading states**

```bash
playwright-cli open https://app.example.com

playwright-cli run-code "async page => {
  await page.route('**/api/dashboard/stats', async route => {
    // Wait 4 seconds to simulate a slow backend
    await new Promise(r => setTimeout(r, 4000));
    await route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify({ revenue: 48200, users: 1243, orders: 89 })
    });
  });
}"

playwright-cli goto https://app.example.com/dashboard
# Take screenshot during the loading state
playwright-cli screenshot --filename=dashboard-loading.png

playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename=dashboard-loaded.png
```

**Conditional mock — different response based on request body**

```bash
playwright-cli open https://app.example.com/login

playwright-cli run-code "async page => {
  await page.route('**/api/auth/login', async route => {
    const body = route.request().postDataJSON();
    if (body && body.email === 'admin@example.com') {
      await route.fulfill({
        status: 200,
        contentType: 'application/json',
        body: JSON.stringify({ token: 'mock-admin-token', role: 'admin' })
      });
    } else if (body && body.email === 'user@example.com') {
      await route.fulfill({
        status: 200,
        contentType: 'application/json',
        body: JSON.stringify({ token: 'mock-user-token', role: 'viewer' })
      });
    } else {
      await route.fulfill({
        status: 401,
        contentType: 'application/json',
        body: JSON.stringify({ error: 'Invalid credentials' })
      });
    }
  });
}"

# Test admin login
playwright-cli snapshot
playwright-cli fill e1 "admin@example.com"
playwright-cli fill e2 "anypassword"
playwright-cli click e3
playwright-cli screenshot --filename=login-admin-success.png

playwright-cli goto https://app.example.com/login

# Test wrong credentials
playwright-cli fill e1 "wrong@example.com"
playwright-cli fill e2 "wrongpassword"
playwright-cli click e3
playwright-cli screenshot --filename=login-invalid-error.png
```

**Modify real response — add fields to live API data**

```bash
playwright-cli open https://app.example.com

playwright-cli run-code "async page => {
  await page.route('**/api/user/profile', async route => {
    const response = await route.fetch();
    const json = await response.json();
    // Inject premium flag for testing premium feature UI
    json.isPremium = true;
    json.premiumExpiresAt = '2027-12-31';
    await route.fulfill({ response, json });
  });
}"

playwright-cli goto https://app.example.com/profile
playwright-cli screenshot --filename=profile-premium-features.png
playwright-cli close
```

**Config file for a fully-mocked dev environment**

```json
{
  "outputDir": ".playwright-cli",
  "browser": {
    "contextOptions": {
      "viewport": { "width": 1440, "height": 900 }
    }
  },
  "timeouts": {
    "navigation": 30000,
    "action": 10000
  }
}
```

```bash
# playwright-cli.json in your project root auto-loads the config
playwright-cli open https://app.example.com --config=playwright-cli.json
```

### Example Output

```
Ran Playwright code:
await page.route('**/api/users', route => route.fulfill({...}));

### Page
- Page URL: https://app.example.com/users
- Page Title: Users — MyApp

### Snapshot
[Snapshot](.playwright-cli/page-2026-02-18T10-00-00-000Z.yml)
```

### Integration Tips

- Use `playwright-cli route-list` to audit all currently active mocks before a test run
- Clear all mocks with `playwright-cli unroute` between test scenarios
- Store mock response bodies as JSON files and load them with shell command substitution:
  `playwright-cli route "**/api/users" --body="$(cat ./mocks/users.json)"`

### In Claude Code

```
> Mock the API at https://api.example.com/products to return a JSON array with
  3 sample products, then open https://app.example.com/products and screenshot
  how it looks with the mocked data. Also test what happens when the API returns
  a 500 error.
```

### Variations

- Block third-party analytics during testing to reduce noise:
  `playwright-cli route "**/analytics.google.com/**" --status=204`
- Simulate offline mode by aborting all network requests:
  `playwright-cli run-code "async page => { await page.route('**/*', route => route.abort('internetdisconnected')); }"`

---

## Workflow 5: Automated Accessibility Audit

### What

Navigate through your application, capture accessibility snapshots, and use the structured element
output to identify missing labels, roles, ARIA attributes, and keyboard navigation issues. Generate
an accessibility report as a Markdown or JSON file.

### Why

Accessibility issues are legal liability in many jurisdictions and exclude real users. Automated
auditing catches the structural problems — missing alt text, unlabeled form inputs, absent button
roles — early in development when they are cheapest to fix.

### Prerequisites

- Target application URL
- Optional: `axe-core` for deep automated checks via `run-code`

### How

**Structural audit via snapshots**

```bash
#!/bin/bash
# scripts/accessibility-audit.sh

SITE="${1:?Usage: $0 <site-url>}"
REPORT="./output/a11y-report-$(date +%Y%m%d).md"
mkdir -p ./output

playwright-cli open "$SITE"

echo "# Accessibility Audit Report" > "$REPORT"
echo "Site: $SITE" >> "$REPORT"
echo "Date: $(date)" >> "$REPORT"
echo "" >> "$REPORT"

# Audit each page
for path in "" "/login" "/register" "/dashboard" "/settings"; do
  url="$SITE$path"
  page_name="${path:-/home}"

  echo "## Page: $page_name" >> "$REPORT"
  echo "URL: $url" >> "$REPORT"
  echo "" >> "$REPORT"

  playwright-cli goto "$url"
  playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

  # Save snapshot for manual element inspection
  playwright-cli snapshot --filename="./output/a11y-snapshot-$page_name.yml"

  # Capture screenshot for visual reference
  playwright-cli screenshot --filename="./output/a11y-screenshot-$page_name.png"

  # Check for images without alt text
  IMG_COUNT=$(playwright-cli run-code "async page => {
    const imgs = await page.evaluate(() => {
      const allImgs = Array.from(document.querySelectorAll('img'));
      const missing = allImgs.filter(img => !img.alt && !img.getAttribute('aria-label') && !img.getAttribute('aria-hidden'));
      return { total: allImgs.length, missingAlt: missing.length, srcs: missing.map(i => i.src).slice(0, 5) };
    });
    return JSON.stringify(imgs);
  }")
  echo "### Images" >> "$REPORT"
  echo "$IMG_COUNT" >> "$REPORT"
  echo "" >> "$REPORT"

  # Check for form inputs without labels
  FORM_AUDIT=$(playwright-cli run-code "async page => {
    return JSON.stringify(await page.evaluate(() => {
      const inputs = Array.from(document.querySelectorAll('input, select, textarea'));
      const unlabeled = inputs.filter(input => {
        const id = input.id;
        const hasLabel = id && document.querySelector('label[for=\"' + id + '\"]');
        const hasAriaLabel = input.getAttribute('aria-label');
        const hasAriaLabelledby = input.getAttribute('aria-labelledby');
        const hasPlaceholderOnly = input.placeholder && !hasLabel && !hasAriaLabel && !hasAriaLabelledby;
        return !hasLabel && !hasAriaLabel && !hasAriaLabelledby;
      });
      return {
        totalInputs: inputs.length,
        unlabeledCount: unlabeled.length,
        types: unlabeled.map(i => i.type + (i.name ? '[name=' + i.name + ']' : ''))
      };
    }));
  }")
  echo "### Form Inputs" >> "$REPORT"
  echo "$FORM_AUDIT" >> "$REPORT"
  echo "" >> "$REPORT"

  # Check heading hierarchy
  HEADINGS=$(playwright-cli run-code "async page => {
    return JSON.stringify(await page.evaluate(() => {
      const headings = Array.from(document.querySelectorAll('h1,h2,h3,h4,h5,h6'));
      return headings.map(h => ({ level: h.tagName, text: h.textContent?.trim().slice(0, 60) }));
    }));
  }")
  echo "### Heading Structure" >> "$REPORT"
  echo "$HEADINGS" >> "$REPORT"
  echo "" >> "$REPORT"

  # Check for missing skip links
  SKIP_LINK=$(playwright-cli run-code "async page => {
    return JSON.stringify(await page.evaluate(() => {
      const skipLinks = document.querySelectorAll('a[href=\"#main\"], a[href=\"#content\"], [class*=\"skip\"]');
      return { hasSkipLink: skipLinks.length > 0, count: skipLinks.length };
    }));
  }")
  echo "### Skip Links" >> "$REPORT"
  echo "$SKIP_LINK" >> "$REPORT"
  echo "" >> "$REPORT"
done

playwright-cli close
echo "Accessibility report written to $REPORT"
```

**Deep audit using axe-core injected via run-code**

```bash
playwright-cli open https://app.example.com
playwright-cli goto https://app.example.com/login

playwright-cli run-code "async page => {
  // Inject axe-core from CDN
  await page.addScriptTag({ url: 'https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.9.1/axe.min.js' });

  const results = await page.evaluate(async () => {
    return await axe.run();
  });

  const violations = results.violations;
  console.log('Violations found:', violations.length);

  for (const v of violations) {
    console.log('---');
    console.log('Rule:', v.id);
    console.log('Impact:', v.impact);
    console.log('Description:', v.description);
    console.log('Nodes affected:', v.nodes.length);
    for (const node of v.nodes.slice(0, 2)) {
      console.log('  Selector:', node.target.join(', '));
      console.log('  HTML:', node.html.slice(0, 100));
    }
  }

  return violations.length + ' violations found';
}"
```

**Keyboard navigation test**

```bash
playwright-cli open https://app.example.com/login
playwright-cli snapshot

# Simulate keyboard-only navigation: Tab through all focusable elements
playwright-cli press Tab
playwright-cli screenshot --filename=focus-1.png

playwright-cli press Tab
playwright-cli screenshot --filename=focus-2.png

playwright-cli press Tab
playwright-cli screenshot --filename=focus-3.png

playwright-cli press Tab
playwright-cli screenshot --filename=focus-4.png

# Verify focus is visible in screenshots (check for focus ring)
playwright-cli close
```

### Example Output

```
# Accessibility Audit Report
Site: https://app.example.com
Date: Wed Feb 18 2026

## Page: /home
### Images
{"total":8,"missingAlt":2,"srcs":["https://app.example.com/hero.jpg","..."]}

### Form Inputs
{"totalInputs":1,"unlabeledCount":0,"types":[]}

### Heading Structure
[{"level":"H1","text":"Welcome to MyApp"},{"level":"H2","text":"Features"}]
```

### Integration Tips

- Run this audit as a weekly scheduled job and diff reports to track accessibility regressions
- File GitHub issues automatically for each new violation category discovered
- Use the snapshot YAML output to give an AI agent structured data for recommending specific fixes

### In Claude Code

```
> Run an accessibility audit on https://mysite.com. Check the home page,
  about page, and contact page. For each page, check color contrast, missing
  alt text, form labels, heading hierarchy, and keyboard navigation.
  Save a report to ./output/accessibility-report.md
```

### Variations

- Set `playwright-cli run-code "async page => { await page.emulateMedia({ reducedMotion: 'reduce' }); }"` to test with motion preferences
- Test with a zoomed-in viewport (`playwright-cli resize 800 900` then `playwright-cli run-code "async page => { await page.evaluate(() => { document.body.style.zoom = '200%'; }); }"`) to check overflow and layout break points

---

## Workflow 6: Web Scraping Pipeline

### What

Extract structured data from multiple pages using parallel named sessions, handle pagination, and
save the results to JSON or CSV. Use route mocking to remove irrelevant network requests and speed
up the scrape.

### Why

Gathering publicly available data from websites — pricing, job listings, product catalogs, research
publications — is a common engineering need. Using parallel sessions makes it fast; structured
snapshot output makes it easy for an AI agent to identify and extract specific data.

### Prerequisites

- A target site with publicly accessible data
- Permission to scrape the target (check robots.txt and Terms of Service)

### How

**Single-site paginated scrape**

```bash
#!/bin/bash
# scripts/scrape-jobs.sh
# Scrapes a job listing site across multiple pages

SITE="https://jobs.example.com"
OUTPUT="./data/jobs-$(date +%Y%m%d).json"
mkdir -p ./data

playwright-cli open "$SITE"

# Block images and fonts to speed up loading
playwright-cli route "**/*.{png,jpg,jpeg,gif,webp,svg}" --status=204
playwright-cli route "**/*.{woff,woff2,ttf,eot}" --status=204
playwright-cli route "**/analytics/**" --status=204

playwright-cli run-code "async page => {
  const allJobs = [];
  let pageNum = 1;

  while (true) {
    await page.goto(\`${SITE}/listings?page=\${pageNum}\`);
    await page.waitForLoadState('networkidle');

    const jobs = await page.evaluate(() => {
      return Array.from(document.querySelectorAll('.job-card')).map(card => ({
        title: card.querySelector('.job-title')?.textContent?.trim(),
        company: card.querySelector('.company-name')?.textContent?.trim(),
        location: card.querySelector('.location')?.textContent?.trim(),
        salary: card.querySelector('.salary')?.textContent?.trim(),
        posted: card.querySelector('.date-posted')?.textContent?.trim(),
        url: card.querySelector('a')?.href
      }));
    });

    if (jobs.length === 0) break;
    allJobs.push(...jobs);
    console.log('Page', pageNum, ':', jobs.length, 'jobs collected');
    pageNum++;

    // Respect the site — add a small delay between pages
    await new Promise(r => setTimeout(r, 1000));

    // Stop after 10 pages max
    if (pageNum > 10) break;
  }

  console.log('Total jobs scraped:', allJobs.length);
  return JSON.stringify(allJobs, null, 2);
}" > "$OUTPUT"

playwright-cli close
echo "Data saved to $OUTPUT"
```

**Parallel multi-site scrape using named sessions**

```bash
#!/bin/bash
# scripts/scrape-pricing.sh
# Scrape pricing pages from three competitor sites simultaneously

TIMESTAMP=$(date +%Y%m%d-%H%M%S)
mkdir -p ./data/pricing

scrape_site() {
  local session="$1"
  local url="$2"
  local output="$3"

  playwright-cli -s="$session" open "$url"
  playwright-cli -s="$session" route "**/*.{png,jpg,jpeg,gif}" --status=204
  playwright-cli -s="$session" goto "$url/pricing"
  playwright-cli -s="$session" run-code "async page => await page.waitForLoadState('networkidle')"
  playwright-cli -s="$session" screenshot --filename="$output"
  playwright-cli -s="$session" snapshot --filename="${output%.png}.yml"

  playwright-cli -s="$session" run-code "async page => {
    const plans = await page.evaluate(() => {
      return Array.from(document.querySelectorAll('.pricing-card, .plan, [class*=\"plan\"]')).map(card => ({
        name: card.querySelector('h2, h3, .plan-name')?.textContent?.trim(),
        price: card.querySelector('.price, [class*=\"price\"]')?.textContent?.trim(),
        features: Array.from(card.querySelectorAll('li, .feature')).map(f => f.textContent?.trim()).filter(Boolean)
      }));
    });
    return JSON.stringify(plans, null, 2);
  }" > "./data/pricing/${session}-$TIMESTAMP.json"

  playwright-cli -s="$session" close
}

# Launch all three in parallel
scrape_site "competitor-a" "https://competitora.com" "./data/pricing/competitor-a-$TIMESTAMP.png" &
scrape_site "competitor-b" "https://competitorb.com" "./data/pricing/competitor-b-$TIMESTAMP.png" &
scrape_site "competitor-c" "https://competitorc.com" "./data/pricing/competitor-c-$TIMESTAMP.png" &

wait
echo "Pricing data collected for all three competitors"
ls ./data/pricing/
```

**Detail page scrape — visit each listing**

```bash
playwright-cli open https://catalog.example.com

playwright-cli run-code "async page => {
  // Collect all product URLs from the catalog page
  await page.goto('https://catalog.example.com/products');
  const productUrls = await page.evaluate(() => {
    return Array.from(document.querySelectorAll('a.product-link')).map(a => a.href);
  });

  const products = [];

  for (const url of productUrls.slice(0, 50)) {
    await page.goto(url);
    await page.waitForLoadState('domcontentloaded');

    const product = await page.evaluate(() => ({
      name: document.querySelector('h1')?.textContent?.trim(),
      price: document.querySelector('[class*=\"price\"]')?.textContent?.trim(),
      sku: document.querySelector('[data-sku], [class*=\"sku\"]')?.textContent?.trim(),
      description: document.querySelector('[class*=\"description\"] p')?.textContent?.trim()?.slice(0, 200),
      inStock: !!document.querySelector('.in-stock, [class*=\"available\"]'),
      url
    }));

    products.push(product);
    await new Promise(r => setTimeout(r, 500));
  }

  return JSON.stringify(products, null, 2);
}"
```

### Example Output

```
Page 1 : 24 jobs collected
Page 2 : 24 jobs collected
Page 3 : 18 jobs collected
Total jobs scraped: 66
Data saved to ./data/jobs-20260218.json
```

### Integration Tips

- Pipe the JSON output to `jq` for immediate filtering: `playwright-cli run-code "..." | jq '[.[] | select(.salary != null)]'`
- Schedule with cron: `0 9 * * 1 /scripts/scrape-pricing.sh` for weekly Monday morning reports
- Combine with `playwright-cli state-load auth.json` to scrape authenticated pages

### In Claude Code

```
> Scrape all product names, prices, and ratings from
  https://demo.playwright.dev/todomvc/ and save the results as JSON
  to ./output/products.json

> Go to https://news.ycombinator.com, extract the top 10 story titles and
  URLs, and save them to ./output/hn-top10.json
```

### Variations

- Set custom headers to identify your scraper: `playwright-cli run-code "async page => { await page.context().setExtraHTTPHeaders({'X-Scraper': 'mycompany-research-bot'}); }"`
- Use `playwright-cli pdf --filename=./data/page-archive.pdf` to archive page content as PDF for offline reference

---

## Workflow 7: Automated Login State Management

### What

Perform login once, save the authenticated browser state (cookies + localStorage) to a JSON file,
and reload that state at the beginning of every subsequent test or workflow run. Eliminates repeated
login overhead and avoids rate-limiting from rapid successive authentications.

### Why

Every test suite that requires authentication pays the login cost on every run. At scale — hundreds
of test runs per day across CI — this adds up to minutes of wasted time and can trigger login
rate-limiting or account lockouts. Saving and reusing auth state eliminates this entirely.

### Prerequisites

- Login credentials (store in environment variables, never hardcode)
- Write access to the filesystem for storing `auth.json`

### How

**Step 1 — Create the auth state (run once or when credentials change)**

```bash
#!/bin/bash
# scripts/create-auth-state.sh
# Run this manually or whenever your session expires

EMAIL="${APP_EMAIL:?Set APP_EMAIL env var}"
PASSWORD="${APP_PASSWORD:?Set APP_PASSWORD env var}"
AUTH_FILE="${AUTH_FILE:-./auth/auth.json}"
SITE="${APP_URL:?Set APP_URL env var}"

mkdir -p ./auth

playwright-cli open "$SITE/login"
playwright-cli snapshot

# Adjust element refs based on your login form's snapshot output
playwright-cli fill e1 "$EMAIL"
playwright-cli fill e2 "$PASSWORD"
playwright-cli click e3

# Wait for redirect to confirm successful login
playwright-cli run-code "async page => {
  await page.waitForURL('**/dashboard', { timeout: 15000 });
  return page.url();
}"

# Save authenticated state
playwright-cli state-save "$AUTH_FILE"
playwright-cli close

echo "Auth state saved to $AUTH_FILE"
echo "State contains:"
cat "$AUTH_FILE" | python3 -c "
import json, sys
state = json.load(sys.stdin)
print(f'  Cookies: {len(state.get(\"cookies\", []))}')
origins = state.get('origins', [])
ls_count = sum(len(o.get('localStorage', [])) for o in origins)
print(f'  localStorage items: {ls_count}')
"
```

**Step 2 — Reuse auth state in every workflow or test**

```bash
#!/bin/bash
# scripts/run-authenticated-test.sh

AUTH_FILE="./auth/auth.json"
SITE="https://app.example.com"

if [ ! -f "$AUTH_FILE" ]; then
  echo "Auth state not found. Running create-auth-state.sh first..."
  ./scripts/create-auth-state.sh
fi

# Load auth state and navigate directly to authenticated page
playwright-cli open "$SITE"
playwright-cli state-load "$AUTH_FILE"
playwright-cli goto "$SITE/dashboard"

# Verify we're actually logged in
TITLE=$(playwright-cli run-code "async page => page.title()")
echo "Page title after auth: $TITLE"

playwright-cli screenshot --filename=./output/authenticated-dashboard.png
```

**Multi-role auth state management**

```bash
#!/bin/bash
# scripts/setup-all-auth-states.sh
# Set up auth states for multiple user roles

SITE="https://app.example.com"
mkdir -p ./auth

create_auth() {
  local session="$1"
  local email="$2"
  local password="$3"
  local output="$4"

  playwright-cli -s="$session" open "$SITE/login"
  playwright-cli -s="$session" snapshot
  playwright-cli -s="$session" fill e1 "$email"
  playwright-cli -s="$session" fill e2 "$password"
  playwright-cli -s="$session" click e3
  playwright-cli -s="$session" run-code "async page => await page.waitForURL('**/dashboard', { timeout: 15000 })"
  playwright-cli -s="$session" state-save "$output"
  playwright-cli -s="$session" close
  echo "Saved: $output"
}

create_auth "admin-session" "$ADMIN_EMAIL" "$ADMIN_PASSWORD" "./auth/admin.json"
create_auth "editor-session" "$EDITOR_EMAIL" "$EDITOR_PASSWORD" "./auth/editor.json"
create_auth "viewer-session" "$VIEWER_EMAIL" "$VIEWER_PASSWORD" "./auth/viewer.json"

echo "All auth states created"
```

**Detect and refresh expired auth**

```bash
#!/bin/bash
# scripts/ensure-auth.sh

AUTH_FILE="./auth/auth.json"
SITE="https://app.example.com"

playwright-cli open "$SITE"
playwright-cli state-load "$AUTH_FILE"
playwright-cli goto "$SITE/api/me"

# Check if we get a 401 (session expired)
STATUS=$(playwright-cli run-code "async page => {
  const response = await page.goto('${SITE}/api/me');
  return response?.status();
}")

if echo "$STATUS" | grep -q "401\|403"; then
  echo "Auth state expired. Re-authenticating..."
  playwright-cli close
  ./scripts/create-auth-state.sh
  playwright-cli open "$SITE"
  playwright-cli state-load "$AUTH_FILE"
fi

playwright-cli goto "$SITE/dashboard"
echo "Authenticated and ready"
```

### Example Output

```
Auth state saved to ./auth/auth.json
State contains:
  Cookies: 3
  localStorage items: 7
Page title after auth: Dashboard - MyApp
```

### Integration Tips

- Add `./auth/*.json` to `.gitignore` — never commit auth state to version control
- In CI, store auth state as a GitHub Actions secret or artifact, not in the repository
- Set a cron job to regenerate auth state daily before CI runs to prevent expiry surprises
- Use `playwright-cli cookie-get session_id` to inspect individual cookies for debugging

### In Claude Code

```
> Log into https://app.example.com/login with the credentials in my
  APP_EMAIL and APP_PASSWORD environment variables. After successful login,
  save the browser state to ./auth/auth.json so I can reuse it later.

> Load the auth state from ./auth/auth.json and go to
  https://app.example.com/dashboard. Verify that I'm logged in by
  checking for a welcome message, then take a screenshot.
```

### Variations

- Use `--persistent` flag when creating auth: `playwright-cli open "$SITE" --persistent` to persist
  the profile to disk automatically, skipping the `state-save` step
- For OAuth flows, use `playwright-cli run-code` to handle popup windows and redirect chains

---

## Workflow 8: Performance Monitoring Dashboard

### What

Measure and record page load times, Time to First Byte (TTFB), resource counts, and network
request metrics for key pages on each deployment. Generate trend data for a performance dashboard.

### Why

Performance is a product feature. A 100ms increase in load time reduces conversions. Tracking
performance metrics on every deploy creates an early warning system before users feel the slowdown.

### Prerequisites

- Target application URL
- A JSON output file or database for storing measurements over time

### How

```bash
#!/bin/bash
# scripts/measure-performance.sh

SITE="${1:?Usage: $0 <site-url>}"
TIMESTAMP=$(date -u +%Y-%m-%dT%H:%M:%SZ)
METRICS_FILE="./data/perf-metrics-$(date +%Y%m%d-%H%M%S).json"
mkdir -p ./data

playwright-cli open "$SITE" --browser=chromium

collect_metrics() {
  local url="$1"
  local page_name="$2"

  playwright-cli goto "$url"

  playwright-cli run-code "async page => {
    // Wait for full load
    await page.waitForLoadState('networkidle');

    const metrics = await page.evaluate(() => {
      const nav = performance.getEntriesByType('navigation')[0];
      const paint = performance.getEntriesByType('paint');
      const resources = performance.getEntriesByType('resource');

      const fcp = paint.find(p => p.name === 'first-contentful-paint');
      const lcp = performance.getEntriesByType('largest-contentful-paint').pop();

      return {
        // Navigation timing
        dns: Math.round(nav.domainLookupEnd - nav.domainLookupStart),
        tcp: Math.round(nav.connectEnd - nav.connectStart),
        ttfb: Math.round(nav.responseStart - nav.requestStart),
        domContentLoaded: Math.round(nav.domContentLoadedEventEnd - nav.startTime),
        loadComplete: Math.round(nav.loadEventEnd - nav.startTime),

        // Core Web Vitals (where available)
        fcp: fcp ? Math.round(fcp.startTime) : null,
        lcp: lcp ? Math.round(lcp.startTime) : null,

        // Resource summary
        totalResources: resources.length,
        totalTransferSize: Math.round(resources.reduce((sum, r) => sum + (r.transferSize || 0), 0) / 1024),
        scripts: resources.filter(r => r.initiatorType === 'script').length,
        stylesheets: resources.filter(r => r.initiatorType === 'css').length,
        images: resources.filter(r => r.initiatorType === 'img').length,

        // Slow resources (>500ms)
        slowResources: resources.filter(r => r.duration > 500).map(r => ({
          url: r.name.slice(-60),
          duration: Math.round(r.duration)
        }))
      };
    });

    return JSON.stringify({ page: '${page_name}', url: '${url}', timestamp: '${TIMESTAMP}', metrics }, null, 2);
  }"
}

echo "[" > "$METRICS_FILE"

collect_metrics "$SITE" "home" >> "$METRICS_FILE"
echo "," >> "$METRICS_FILE"

collect_metrics "$SITE/login" "login" >> "$METRICS_FILE"
echo "," >> "$METRICS_FILE"

collect_metrics "$SITE/pricing" "pricing" >> "$METRICS_FILE"

echo "]" >> "$METRICS_FILE"

playwright-cli close

echo "Metrics saved to $METRICS_FILE"
echo ""
echo "=== Performance Summary ==="
python3 - "$METRICS_FILE" << 'PYEOF'
import json, sys

with open(sys.argv[1]) as f:
    data = json.load(f)

for page_data in data:
    m = page_data['metrics']
    print(f"\nPage: {page_data['page']}")
    print(f"  TTFB:              {m['ttfb']}ms")
    print(f"  DOM Content Loaded:{m['domContentLoaded']}ms")
    print(f"  Load Complete:     {m['loadComplete']}ms")
    print(f"  FCP:               {m.get('fcp') or 'N/A'}ms")
    print(f"  Total Resources:   {m['totalResources']} ({m['totalTransferSize']}KB)")
    if m['slowResources']:
        print(f"  Slow Resources:")
        for r in m['slowResources'][:3]:
            print(f"    {r['duration']}ms — ...{r['url']}")
PYEOF
```

**Network request inspection**

```bash
playwright-cli open https://app.example.com
playwright-cli goto https://app.example.com/dashboard

# Inspect all network requests made during page load
playwright-cli network

# Get console errors/warnings
playwright-cli console error
```

### Example Output

```
=== Performance Summary ===

Page: home
  TTFB:              48ms
  DOM Content Loaded:320ms
  Load Complete:     890ms
  FCP:               280ms
  Total Resources:   42 (1240KB)

Page: login
  TTFB:              51ms
  DOM Content Loaded:210ms
  Load Complete:     480ms
  Total Resources:   28 (720KB)

Page: pricing
  TTFB:              62ms
  DOM Content Loaded:1450ms
  Load Complete:     2800ms
  Total Resources:   67 (3100KB)
  Slow Resources:
    1240ms — .../vendors~main.chunk.js
    680ms  — .../pricing-animations.js
```

### Integration Tips

- Store each measurement run as a JSON line in a JSONL file and pipe to a time-series database or
  Grafana for trend visualization
- Set performance budgets and fail CI if metrics exceed thresholds:
  `if [ "$LOAD_TIME" -gt "3000" ]; then echo "FAIL: Load time $LOAD_TIME exceeds 3000ms budget"; exit 1; fi`
- Compare metrics against the last successful deploy using git-tagged measurement snapshots

### In Claude Code

```
> Measure load times for https://mysite.com on the home, products, and
  checkout pages. For each page, record how long the initial load takes,
  capture the network requests, and report the total number of requests
  and their combined size. Save the results to ./output/performance.md
```

### Variations

- Use `playwright-cli open "$SITE" --browser=webkit` to measure Safari performance specifically
- Add `playwright-cli route "**/*.{png,jpg}" --status=204` before measuring to isolate JS/CSS
  performance from image loading

---

## Workflow 9: Automated Screenshot Documentation

### What

Generate consistent product documentation screenshots automatically: navigate to each feature,
set a clean viewport and application state, and capture screenshots with descriptive filenames.
Regenerate the entire screenshot set whenever the UI changes.

### Why

Documentation screenshots go stale immediately after every UI change. A marketing site screenshot
from six months ago shows a button that no longer exists. Automating screenshot generation means
documentation can be regenerated in minutes after any redesign.

### Prerequisites

- A running instance of your application (local or staging)
- Auth state if documentation screenshots require login
- An output directory for the resulting images

### How

```bash
#!/bin/bash
# scripts/generate-docs-screenshots.sh
# Generates all product documentation screenshots

SITE="https://staging.example.com"
AUTH="./auth/auth.json"
DOCS_DIR="./docs/screenshots"
mkdir -p "$DOCS_DIR"

echo "Generating documentation screenshots for $SITE..."

playwright-cli open "$SITE"
playwright-cli state-load "$AUTH"
playwright-cli resize 1440 900

# Helper: screenshot with consistent state
take_screenshot() {
  local url="$1"
  local filename="$2"
  local description="$3"

  playwright-cli goto "$url"
  playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

  # Dismiss any banners, modals, or chat widgets
  playwright-cli run-code "async page => {
    // Close chat widgets
    const chatClose = await page.\$('[aria-label*=\"close\"], [class*=\"chat-close\"]');
    if (chatClose) await chatClose.click();
    // Close notification banners
    const banner = await page.\$('[class*=\"banner\"] button, [class*=\"alert\"] button');
    if (banner) await banner.click();
  }"

  playwright-cli screenshot --filename="$DOCS_DIR/$filename"
  echo "  Captured: $filename — $description"
}

# --- Dashboard section ---
take_screenshot "$SITE/dashboard" "dashboard-overview.png" "Main dashboard"
take_screenshot "$SITE/dashboard?period=monthly" "dashboard-monthly.png" "Dashboard with monthly view"

# --- Projects section ---
take_screenshot "$SITE/projects" "projects-list.png" "Projects list"
take_screenshot "$SITE/projects/new" "projects-create.png" "Create new project form"

# --- Settings section ---
take_screenshot "$SITE/settings/profile" "settings-profile.png" "Profile settings"
take_screenshot "$SITE/settings/team" "settings-team.png" "Team settings"
take_screenshot "$SITE/settings/billing" "settings-billing.png" "Billing settings"

# --- Feature-specific interactions ---
# Open the command palette (Cmd+K)
playwright-cli goto "$SITE/dashboard"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli run-code "async page => await page.keyboard.press('Meta+k')"
playwright-cli run-code "async page => await page.waitForSelector('[role=\"dialog\"], [class*=\"command-palette\"]', { timeout: 3000 }).catch(() => {})"
playwright-cli screenshot --filename="$DOCS_DIR/command-palette.png"
echo "  Captured: command-palette.png — Command palette open"

# Mobile viewport for responsive docs
playwright-cli resize 390 844
take_screenshot "$SITE/dashboard" "dashboard-mobile.png" "Dashboard on mobile"
take_screenshot "$SITE/projects" "projects-list-mobile.png" "Projects list on mobile"

playwright-cli close
echo ""
echo "Documentation screenshots generated:"
ls -lh "$DOCS_DIR"
```

**Generate a PDF documentation page**

```bash
playwright-cli open https://app.example.com/report/monthly
playwright-cli state-load ./auth/auth.json
playwright-cli goto https://app.example.com/report/monthly

playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

# Switch to print media for cleaner PDF
playwright-cli run-code "async page => await page.emulateMedia({ media: 'print' })"

playwright-cli pdf --filename="./docs/monthly-report-template.pdf"
playwright-cli close
```

### Example Output

```
Generating documentation screenshots for https://staging.example.com...
  Captured: dashboard-overview.png — Main dashboard
  Captured: dashboard-monthly.png — Dashboard with monthly view
  Captured: projects-list.png — Projects list
  Captured: projects-create.png — Create new project form
  Captured: settings-profile.png — Profile settings
  Captured: settings-team.png — Team settings
  Captured: settings-billing.png — Billing settings
  Captured: command-palette.png — Command palette open
  Captured: dashboard-mobile.png — Dashboard on mobile
  Captured: projects-list-mobile.png — Projects list on mobile
```

### Integration Tips

- Add screenshot generation as a post-deploy step in your CI pipeline
- Keep a `screenshot-manifest.json` file listing which URL maps to which filename, so the
  generation script can be updated from a config rather than editing the script
- Use `playwright-cli run-code "async page => { await page.evaluate(() => { localStorage.setItem('docs-mode', 'true'); }); }"` to trigger any demo/clean-state mode in your application

### In Claude Code

```
> Create a visual documentation set for https://app.example.com. Load
  auth from ./auth/auth.json, then screenshot the dashboard, settings,
  user profile, and billing pages at both 1440x900 (desktop) and
  375x812 (mobile). Save everything to ./docs/screenshots/ with
  descriptive filenames.
```

### Variations

- Use `playwright-cli screenshot e5` to capture individual UI components rather than full pages
- Add `playwright-cli run-code "async page => await page.emulateMedia({ colorScheme: 'dark' })"` and re-run for a dark mode documentation set

---

## Workflow 10: End-to-End User Journey Testing

### What

Execute a complete user journey from start to finish — signup, email verification, onboarding,
core feature use, and logout — in a single scripted session with video recording for evidence.

### Why

Unit tests and integration tests miss the seams where features connect. A user could successfully
complete signup and successfully load the dashboard, but fail at the transition between them because
the redirect is wrong. E2E journey tests catch exactly these integration failures.

### Prerequisites

- A test user email address (use a disposable or test inbox)
- Video recording output directory

### How

```bash
#!/bin/bash
# scripts/e2e-user-journey.sh

SITE="https://staging.example.com"
TEST_EMAIL="testuser+$(date +%s)@example.com"
TEST_PASSWORD="TestPass123!"
VIDEO_DIR="./recordings"
SCREENSHOT_DIR="./output/e2e-journey"
mkdir -p "$VIDEO_DIR" "$SCREENSHOT_DIR"

echo "Starting E2E journey test for $SITE"
echo "Test user: $TEST_EMAIL"

playwright-cli open "$SITE"
playwright-cli resize 1440 900

# Start recording for evidence
playwright-cli video-start
playwright-cli tracing-start

# === STEP 1: Landing page ===
playwright-cli goto "$SITE"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/01-landing.png"
echo "Step 1: Landing page loaded"

# === STEP 2: Navigate to signup ===
playwright-cli snapshot
# Click the "Get Started" or "Sign Up" button (adjust ref from snapshot)
playwright-cli click e5
playwright-cli run-code "async page => await page.waitForURL('**/signup')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/02-signup-page.png"
echo "Step 2: Signup page reached"

# === STEP 3: Complete signup form ===
playwright-cli snapshot
playwright-cli fill e1 "Test User"
playwright-cli fill e2 "$TEST_EMAIL"
playwright-cli fill e3 "$TEST_PASSWORD"
playwright-cli fill e4 "$TEST_PASSWORD"
playwright-cli click e5
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/03-after-signup.png"
echo "Step 3: Signup form submitted"

# === STEP 4: Email verification (if required) ===
# Skip in staging by setting the verified flag directly
playwright-cli run-code "async page => {
  // For staging environments with a bypass endpoint
  await page.goto('${SITE}/dev/verify-email?token=bypass&email=${TEST_EMAIL}');
  await page.waitForLoadState('networkidle');
}"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/04-email-verified.png"
echo "Step 4: Email verified"

# === STEP 5: Onboarding wizard ===
playwright-cli goto "$SITE/onboarding"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/05-onboarding-start.png"
playwright-cli snapshot

# Step through onboarding
playwright-cli fill e1 "My First Project"
playwright-cli click e10   # Next button
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/06-onboarding-step2.png"

playwright-cli select e2 "team"   # Team size dropdown
playwright-cli click e10
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/07-onboarding-step3.png"

playwright-cli click e10   # Finish
playwright-cli run-code "async page => await page.waitForURL('**/dashboard')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/08-dashboard-first-visit.png"
echo "Step 5: Onboarding completed"

# === STEP 6: Use core feature ===
playwright-cli goto "$SITE/projects/new"
playwright-cli snapshot
playwright-cli fill e1 "My E2E Test Project"
playwright-cli fill e2 "Testing the project creation flow end to end"
playwright-cli click e5   # Create button
playwright-cli run-code "async page => await page.waitForURL('**/projects/**')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/09-project-created.png"
echo "Step 6: Core feature (project creation) tested"

# === STEP 7: Logout ===
playwright-cli snapshot
# Click user menu then logout
playwright-cli click e50   # User avatar/menu
playwright-cli snapshot
playwright-cli click e55   # Logout option
playwright-cli run-code "async page => await page.waitForURL('**/login')"
playwright-cli screenshot --filename="$SCREENSHOT_DIR/10-logged-out.png"
echo "Step 7: Logout successful"

# Stop recording
playwright-cli tracing-stop
playwright-cli video-stop "$VIDEO_DIR/e2e-journey-$(date +%Y%m%d-%H%M%S).webm"

playwright-cli close
echo ""
echo "E2E journey test complete."
echo "Screenshots: $SCREENSHOT_DIR"
echo "Video: $VIDEO_DIR"
echo "Trace: .playwright-cli/traces/"
```

### Example Output

```
Starting E2E journey test for https://staging.example.com
Test user: testuser+1708257600@example.com
Step 1: Landing page loaded
Step 2: Signup page reached
Step 3: Signup form submitted
Step 4: Email verified
Step 5: Onboarding completed
Step 6: Core feature (project creation) tested
Step 7: Logout successful

E2E journey test complete.
Screenshots: ./output/e2e-journey
Video: ./recordings
Trace: .playwright-cli/traces/
```

### Integration Tips

- Run this as a post-deploy smoke test in CI — if the E2E journey fails, rollback automatically
- Attach the video recording to your deployment notifications so the team can review what was tested
- Use a unique email per run (`date +%s` suffix) to avoid duplicate account conflicts in staging

### In Claude Code

```
> Test the complete user journey on https://app.example.com: register a
  new account, verify the welcome page appears, create a new project,
  add a team member, then delete the project. Screenshot each step and
  report any errors along the way.
```

### Variations

- Add `playwright-cli console error` after each major step to log any JavaScript errors encountered
- Parameterize the script to accept a `--role=admin` flag and load the appropriate auth state,
  skipping signup and testing the admin journey instead

---

## Workflow 11: Cookie Consent Testing

### What

Test cookie consent banner behavior: verify the banner appears for new visitors, verify that
accepting/rejecting consent correctly sets or withholds cookies, and verify the banner does not
reappear after consent is given.

### Why

Cookie consent requirements under GDPR and CCPA carry significant legal and financial risk.
Consent banners that set tracking cookies before user consent, or that fail to persist the
user's choice, are compliance violations.

### Prerequisites

- A site with a cookie consent implementation (OneTrust, Cookiebot, custom, etc.)

### How

```bash
#!/bin/bash
# scripts/test-cookie-consent.sh

SITE="https://app.example.com"
OUT="./output/cookie-consent"
mkdir -p "$OUT"

echo "=== Test 1: Banner appears for new visitors ==="
playwright-cli open "$SITE"
playwright-cli cookie-clear
playwright-cli goto "$SITE"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/01-banner-visible.png"
playwright-cli snapshot --filename="$OUT/01-banner-visible.yml"

# Verify banner is present
BANNER=$(playwright-cli run-code "async page => {
  const banner = document.querySelector('[class*=\"consent\"], [class*=\"cookie-banner\"], [id*=\"cookie\"], [class*=\"gdpr\"]');
  return banner ? 'FOUND: ' + banner.tagName + '.' + banner.className.split(' ').join('.') : 'NOT FOUND';
}" 2>/dev/null || playwright-cli eval "document.querySelector('[class*=\"consent\"], [class*=\"cookie-banner\"], [id*=\"cookie\"]')?.tagName")
echo "Cookie banner: $BANNER"

echo ""
echo "=== Test 2: Cookies before consent ==="
playwright-cli cookie-list
COOKIES_BEFORE=$(playwright-cli run-code "async page => {
  const cookies = await page.context().cookies();
  return JSON.stringify(cookies.map(c => ({ name: c.name, domain: c.domain })));
}")
echo "Cookies before consent: $COOKIES_BEFORE"

echo ""
echo "=== Test 3: Accept all cookies ==="
playwright-cli snapshot
# Click "Accept All" button (adjust ref from snapshot)
playwright-cli click e20
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/03-after-accept.png"

COOKIES_AFTER=$(playwright-cli run-code "async page => {
  const cookies = await page.context().cookies();
  return JSON.stringify(cookies.map(c => ({ name: c.name, domain: c.domain })));
}")
echo "Cookies after accepting: $COOKIES_AFTER"

echo ""
echo "=== Test 4: Consent persists on reload ==="
playwright-cli reload
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/04-after-reload.png"

BANNER_AFTER_RELOAD=$(playwright-cli run-code "async page => {
  const banner = document.querySelector('[class*=\"consent\"], [class*=\"cookie-banner\"]');
  const visible = banner ? window.getComputedStyle(banner).display !== 'none' : false;
  return visible ? 'VISIBLE (BAD)' : 'HIDDEN (GOOD)';
}" 2>/dev/null || echo "Not checked")
echo "Banner after reload: $BANNER_AFTER_RELOAD"

echo ""
echo "=== Test 5: Reject cookies ==="
playwright-cli cookie-clear
playwright-cli goto "$SITE"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli snapshot
# Click "Reject" or "Decline" button
playwright-cli click e21
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/05-after-reject.png"

COOKIES_REJECTED=$(playwright-cli run-code "async page => {
  const cookies = await page.context().cookies();
  const tracking = cookies.filter(c =>
    c.name.includes('_ga') ||
    c.name.includes('_fb') ||
    c.name.includes('_gid') ||
    c.name.includes('hubspot') ||
    c.name.includes('analytics')
  );
  return tracking.length === 0 ? 'PASS: No tracking cookies set' : 'FAIL: Tracking cookies present: ' + tracking.map(c => c.name).join(', ');
}")
echo "Tracking cookies after reject: $COOKIES_REJECTED"

echo ""
echo "=== Test 6: Consent preference cookie set ==="
playwright-cli cookie-list --domain=".example.com"

playwright-cli close
echo ""
echo "Cookie consent test complete. Screenshots in $OUT"
```

### Example Output

```
=== Test 1: Banner appears for new visitors ===
Cookie banner: FOUND: DIV.cookie-consent-banner

=== Test 2: Cookies before consent ===
Cookies before consent: [{"name":"_session","domain":"app.example.com"}]

=== Test 3: Accept all cookies ===
Cookies after accepting: [{"name":"_session","domain":"..."}, {"name":"_ga","domain":"..."}, {"name":"_gid","domain":"..."}]

=== Test 4: Consent persists on reload ===
Banner after reload: HIDDEN (GOOD)

=== Test 5: Reject cookies ===
Tracking cookies after reject: PASS: No tracking cookies set
```

### Integration Tips

- Run after every frontend deploy that touches the consent management code
- Test with `playwright-cli open "$SITE" --browser=firefox` since Firefox has stricter cookie
  handling defaults and may expose different behavior
- Check `playwright-cli cookie-list --domain=.example.com` to distinguish first-party from
  third-party cookie behavior

### In Claude Code

```
> Test the cookie consent banner on https://mysite.com. First visit with
  a clean state and screenshot the banner. Accept all cookies and verify
  the banner disappears. Then clear cookies, revisit, reject all cookies,
  and verify the banner behavior. Check what cookies are set in each case.
```

### Variations

- Set `playwright-cli localstorage-set "cookieConsent" "rejected"` to pre-set consent state and
  verify the banner does not appear on subsequent visits
- Test the consent withdrawal flow: navigate to settings, find the consent management panel,
  withdraw consent, and verify tracking cookies are deleted

---

## Workflow 12: Multi-Language and Locale Testing

### What

Test the same user flow in multiple languages and locales using parallel named sessions, verifying
that text renders correctly (no truncation, no overflow), dates and numbers are formatted correctly,
and right-to-left layouts function properly.

### Why

Internationalization bugs break for specific users silently. A German label that is 2x as long as
its English equivalent overflows its container. A Hebrew layout that was never tested RTL looks
broken. Parallel locale testing catches these before localized releases.

### Prerequisites

- An application with i18n support (locale switching via URL, cookie, or header)
- Target locales to test

### How

```bash
#!/bin/bash
# scripts/locale-testing.sh

SITE="https://app.example.com"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
OUT="./output/locale-tests/$TIMESTAMP"
mkdir -p "$OUT"

test_locale() {
  local session="$1"
  local locale="$2"
  local url_param="$3"

  echo "Testing locale: $locale"

  playwright-cli -s="$session" open "$SITE"

  # Set locale via cookie (adjust for your app's i18n mechanism)
  playwright-cli -s="$session" cookie-set "locale" "$locale" --domain=".example.com"
  playwright-cli -s="$session" cookie-set "lang" "$locale" --domain=".example.com"

  playwright-cli -s="$session" resize 1440 900
  playwright-cli -s="$session" goto "$SITE/dashboard$url_param"
  playwright-cli -s="$session" run-code "async page => await page.waitForLoadState('networkidle')"
  playwright-cli -s="$session" screenshot --filename="$OUT/dashboard-$locale.png"

  playwright-cli -s="$session" goto "$SITE/settings$url_param"
  playwright-cli -s="$session" run-code "async page => await page.waitForLoadState('networkidle')"
  playwright-cli -s="$session" screenshot --filename="$OUT/settings-$locale.png"

  # Check for text overflow
  OVERFLOW=$(playwright-cli -s="$session" run-code "async page => {
    const overflowing = Array.from(document.querySelectorAll('button, label, th, .nav-item, .menu-item')).filter(el => {
      return el.scrollWidth > el.clientWidth;
    });
    return overflowing.length + ' overflowing elements found';
  }")
  echo "  $locale overflow check: $OVERFLOW"

  playwright-cli -s="$session" close
}

# Test locales in parallel
test_locale "en-session" "en" "?lang=en" &
test_locale "de-session" "de" "?lang=de" &
test_locale "fr-session" "fr" "?lang=fr" &
test_locale "ja-session" "ja" "?lang=ja" &
wait

echo ""
echo "Testing RTL locales..."

test_locale "ar-session" "ar" "?lang=ar" &
test_locale "he-session" "he" "?lang=he" &
wait

echo ""
echo "Locale screenshots saved to $OUT"
ls "$OUT"
```

**Date and number format verification**

```bash
playwright-cli open https://app.example.com

# Test date formatting for different locales
playwright-cli run-code "async page => {
  const locales = ['en-US', 'de-DE', 'fr-FR', 'ja-JP', 'ar-SA'];
  const testDate = new Date('2026-02-18');

  const formats = locales.map(locale => ({
    locale,
    date: testDate.toLocaleDateString(locale),
    number: (1234567.89).toLocaleString(locale, { style: 'currency', currency: 'USD' })
  }));

  return JSON.stringify(formats, null, 2);
}"
```

**RTL layout verification**

```bash
playwright-cli open https://app.example.com
playwright-cli cookie-set "locale" "ar"
playwright-cli goto https://app.example.com/dashboard

playwright-cli run-code "async page => {
  const dir = document.documentElement.dir;
  const bodyDir = getComputedStyle(document.body).direction;
  const htmlLang = document.documentElement.lang;
  return JSON.stringify({ dir, bodyDir, htmlLang });
}"

playwright-cli screenshot --filename=./output/rtl-layout.png
playwright-cli close
```

### Example Output

```
Testing locale: en
  en overflow check: 0 overflowing elements found
Testing locale: de
  de overflow check: 3 overflowing elements found
Testing locale: fr
  fr overflow check: 1 overflowing elements found
Testing locale: ja
  ja overflow check: 0 overflowing elements found

Testing RTL locales...
Testing locale: ar
  ar overflow check: 0 overflowing elements found
```

### Integration Tips

- Run locale tests against your longest labels — German compound words are the most common cause
  of overflow bugs
- Use `playwright-cli run-code` to inject `document.documentElement.lang` and verify it matches
  the expected locale before taking screenshots
- Schedule locale tests to run before releases targeting new regional markets

### In Claude Code

```
> Test https://mysite.com in English, Spanish, French, and German.
  For each language, navigate to the home page and contact page,
  screenshot both, and verify that the page content is in the correct
  language. Save screenshots to ./output/locale-tests/
```

### Variations

- Test with the browser's `accept-language` header set by using a custom config:
  `playwright-cli run-code "async page => { await page.context().setExtraHTTPHeaders({ 'accept-language': 'de-DE,de;q=0.9' }); }"`

---

## Workflow 13: Responsive Design Testing

### What

Systematically test your application at every standard breakpoint — mobile, tablet, desktop, wide —
by resizing the viewport and capturing screenshots, then checking for layout issues like overlapping
elements, hidden content, and broken navigation.

### Why

Responsive bugs are invisible on developer machines (typically wide viewports) and devastating on
user devices. Automated breakpoint testing at all standard sizes catches regressions before users
on specific devices encounter them.

### Prerequisites

- Target application URL
- Knowledge of your CSS breakpoints

### How

```bash
#!/bin/bash
# scripts/responsive-testing.sh

SITE="${1:?Usage: $0 <site-url>}"
OUT="./output/responsive-$(date +%Y%m%d)"
mkdir -p "$OUT"

declare -A VIEWPORTS
VIEWPORTS["mobile-sm"]="375 667"      # iPhone SE
VIEWPORTS["mobile-lg"]="390 844"      # iPhone 14
VIEWPORTS["tablet-sm"]="768 1024"     # iPad portrait
VIEWPORTS["tablet-lg"]="1024 768"     # iPad landscape
VIEWPORTS["desktop-sm"]="1280 800"    # Small laptop
VIEWPORTS["desktop-md"]="1440 900"    # Standard desktop
VIEWPORTS["desktop-lg"]="1920 1080"   # Full HD
VIEWPORTS["ultrawide"]="2560 1440"    # 2K ultrawide

PAGES=(
  "/"
  "/login"
  "/dashboard"
  "/pricing"
  "/settings"
)

playwright-cli open "$SITE"

for viewport_name in "${!VIEWPORTS[@]}"; do
  IFS=' ' read -r width height <<< "${VIEWPORTS[$viewport_name]}"
  echo "Testing viewport: $viewport_name (${width}x${height})"

  playwright-cli resize "$width" "$height"
  mkdir -p "$OUT/$viewport_name"

  for page_path in "${PAGES[@]}"; do
    page_name="${page_path//\//-}"
    page_name="${page_name:-home}"

    playwright-cli goto "$SITE$page_path"
    playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
    playwright-cli screenshot --filename="$OUT/$viewport_name/${page_name}.png"

    # Check for common responsive issues
    ISSUES=$(playwright-cli run-code "async page => {
      const issues = [];

      // Check for horizontal scroll (overflow)
      if (document.body.scrollWidth > window.innerWidth + 5) {
        issues.push('horizontal-overflow: ' + document.body.scrollWidth + 'px > ' + window.innerWidth + 'px');
      }

      // Check for elements wider than viewport
      const allEls = document.querySelectorAll('*');
      const overflowing = Array.from(allEls).filter(el => {
        const rect = el.getBoundingClientRect();
        return rect.right > window.innerWidth + 5;
      }).slice(0, 3);
      if (overflowing.length > 0) {
        issues.push('elements-outside-viewport: ' + overflowing.map(e => e.tagName + '.' + (e.className || '')).join(', '));
      }

      // Check if nav is collapsed/hamburger at mobile
      const nav = document.querySelector('nav, [role=\"navigation\"]');
      if (nav) {
        const navVisible = window.getComputedStyle(nav).display !== 'none';
        issues.push('nav-visible: ' + navVisible);
      }

      return issues.length > 0 ? issues.join(' | ') : 'no issues';
    }")

    echo "  $page_name: $ISSUES"
  done
done

playwright-cli close
echo ""
echo "Responsive screenshots saved to $OUT"
```

### Example Output

```
Testing viewport: mobile-sm (375x667)
  home: no issues
  login: no issues
  dashboard: horizontal-overflow: 420px > 375px | elements-outside-viewport: DIV.stats-grid
  pricing: no issues

Testing viewport: tablet-sm (768x1024)
  home: no issues
  dashboard: no issues

Testing viewport: desktop-md (1440x900)
  home: no issues
  dashboard: no issues
```

### Integration Tips

- Generate an HTML report that displays all breakpoint screenshots side by side using a simple
  shell script that writes `<img>` tags into an HTML file
- Set up breakpoint testing as a required CI check on any PR that modifies CSS files
- Focus automated testing on the three most common viewports from your analytics data

### In Claude Code

```
> Test https://mysite.com at these viewport sizes: 1440x900 (desktop),
  1024x768 (tablet landscape), 768x1024 (tablet portrait), and
  375x812 (mobile). Screenshot the home page and navigation menu at
  each size. Save to ./output/responsive/
```

### Variations

- Combine with dark mode testing: after setting each viewport, also run `playwright-cli run-code "async page => page.emulateMedia({ colorScheme: 'dark' })"` and screenshot again

---

## Workflow 14: Dark Mode and Theme Testing

### What

Toggle between light and dark color schemes using `run-code`, verify that all UI elements are
visible and readable in both modes, check for hardcoded colors that do not respond to the theme,
and screenshot both states for visual comparison.

### Why

Dark mode support is now expected. Hardcoded `color: #000` on an element that works in light mode
becomes invisible in dark mode. Automating this test ensures that every new component is tested in
both states.

### Prerequisites

- Application with dark mode support (CSS `prefers-color-scheme`, manual toggle, or both)

### How

```bash
#!/bin/bash
# scripts/theme-testing.sh

SITE="https://app.example.com"
OUT="./output/theme-tests"
mkdir -p "$OUT/light" "$OUT/dark"

PAGES=(
  ""
  "/login"
  "/dashboard"
  "/pricing"
  "/settings"
  "/docs"
)

playwright-cli open "$SITE"
playwright-cli resize 1440 900

# --- Light mode screenshots ---
echo "Capturing light mode screenshots..."
playwright-cli run-code "async page => await page.emulateMedia({ colorScheme: 'light' })"

for page_path in "${PAGES[@]}"; do
  page_name="${page_path//\//-}"
  page_name="${page_name:-home}"
  playwright-cli goto "$SITE$page_path"
  playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
  playwright-cli screenshot --filename="$OUT/light/$page_name.png"
  echo "  Light: $page_name"
done

# --- Dark mode screenshots ---
echo "Capturing dark mode screenshots..."
playwright-cli run-code "async page => await page.emulateMedia({ colorScheme: 'dark' })"

for page_path in "${PAGES[@]}"; do
  page_name="${page_path//\//-}"
  page_name="${page_name:-home}"
  playwright-cli goto "$SITE$page_path"
  playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
  playwright-cli screenshot --filename="$OUT/dark/$page_name.png"
  echo "  Dark: $page_name"
done

# --- Test app's manual dark mode toggle ---
echo ""
echo "Testing manual dark mode toggle..."
playwright-cli goto "$SITE/settings"
playwright-cli snapshot
# Click the theme toggle (adjust ref from snapshot)
playwright-cli click e30
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/manual-dark-toggle.png"

# Verify dark class is applied
DARK_CLASS=$(playwright-cli run-code "async page => {
  const html = document.documentElement;
  const body = document.body;
  return JSON.stringify({
    htmlClasses: html.className,
    bodyClasses: body.className,
    dataTheme: html.dataset.theme || body.dataset.theme || 'none',
    colorScheme: getComputedStyle(html).colorScheme
  });
}")
echo "Dark mode state: $DARK_CLASS"

playwright-cli close
echo ""
echo "Theme test screenshots saved to $OUT"
```

**Check for contrast issues in dark mode**

```bash
playwright-cli open https://app.example.com
playwright-cli run-code "async page => await page.emulateMedia({ colorScheme: 'dark' })"
playwright-cli goto https://app.example.com/dashboard

playwright-cli run-code "async page => {
  // Find elements with potentially low contrast
  const textElements = Array.from(document.querySelectorAll('p, span, h1, h2, h3, h4, h5, h6, a, button, label'));
  const lowContrast = [];

  for (const el of textElements.slice(0, 50)) {
    const styles = window.getComputedStyle(el);
    const color = styles.color;
    const bg = styles.backgroundColor;

    // Flag white-on-white or black-on-black patterns
    if (color === 'rgb(0, 0, 0)' && bg === 'rgb(0, 0, 0)') {
      lowContrast.push({ tag: el.tagName, text: el.textContent?.trim().slice(0, 30), color, bg });
    }
    if (color === 'rgb(255, 255, 255)' && bg === 'rgb(255, 255, 255)') {
      lowContrast.push({ tag: el.tagName, text: el.textContent?.trim().slice(0, 30), color, bg });
    }
  }

  return JSON.stringify({
    checked: Math.min(textElements.length, 50),
    potentialIssues: lowContrast.length,
    examples: lowContrast.slice(0, 5)
  }, null, 2);
}"

playwright-cli screenshot --filename=./output/dark-mode-contrast.png
playwright-cli close
```

### Example Output

```
Capturing light mode screenshots...
  Light: home
  Light: login
  Light: dashboard
  Light: pricing

Capturing dark mode screenshots...
  Dark: home
  Dark: login
  Dark: dashboard
  Dark: pricing

Dark mode state: {"htmlClasses":"dark","bodyClasses":"","dataTheme":"dark","colorScheme":"dark"}
```

### Integration Tips

- Compare light and dark screenshots using image diff tools to highlight elements that look the same
  in both modes (which might indicate the theme is not being applied to those elements)
- Test both `prefers-color-scheme` media emulation AND the manual toggle if your app supports both,
  since they can have different code paths

### In Claude Code

```
> Test dark mode on https://app.example.com. First screenshot the
  home page and dashboard in light mode. Then toggle dark mode using
  the theme switcher, screenshot the same pages, and compare the results.
  Also test that the preference persists after a page reload.
```

### Variations

- Test high contrast mode: `playwright-cli run-code "async page => page.emulateMedia({ forcedColors: 'active' })"`
- Test with reduced motion: `playwright-cli run-code "async page => page.emulateMedia({ reducedMotion: 'reduce' })"` to verify animations are disabled

---

## Workflow 15: Automated Link Checker

### What

Spider a site starting from the homepage, collect all internal links, visit each one, and report
any that return 404, 500, or redirect to unexpected URLs. Generate a broken link report.

### Why

Broken links damage SEO rankings, waste user navigation attempts, and reflect poorly on product
quality. They accumulate silently over time as content is reorganized. Automated checking on a
schedule catches them before users do.

### Prerequisites

- Target site URL
- Permission to crawl the site

### How

```bash
#!/bin/bash
# scripts/check-links.sh

SITE="${1:?Usage: $0 <site-url>}"
REPORT="./output/broken-links-$(date +%Y%m%d).json"
mkdir -p ./output

echo "Checking links on $SITE"

playwright-cli open "$SITE"

playwright-cli run-code "async page => {
  const baseUrl = '${SITE}';
  const visited = new Set();
  const toVisit = [baseUrl];
  const results = { ok: [], broken: [], redirected: [], errors: [] };
  let checked = 0;
  const MAX_PAGES = 100;

  while (toVisit.length > 0 && checked < MAX_PAGES) {
    const url = toVisit.shift();
    if (visited.has(url)) continue;
    visited.add(url);
    checked++;

    try {
      const response = await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 15000 });
      const status = response?.status();
      const finalUrl = page.url();

      if (status >= 400) {
        results.broken.push({ url, status });
        console.log('BROKEN ' + status + ': ' + url);
      } else if (finalUrl !== url && !finalUrl.startsWith(url)) {
        results.redirected.push({ url, status, redirectTo: finalUrl });
        console.log('REDIRECT ' + status + ': ' + url + ' -> ' + finalUrl);
      } else {
        results.ok.push({ url, status });

        // Collect internal links from this page
        const links = await page.evaluate((base) => {
          return Array.from(document.querySelectorAll('a[href]'))
            .map(a => {
              try { return new URL(a.href, base).href; } catch { return null; }
            })
            .filter(href =>
              href &&
              href.startsWith(base) &&
              !href.includes('#') &&
              !href.match(/\\.(pdf|zip|png|jpg|jpeg|gif|svg|webp|mp4|mp3|doc|docx|xls|xlsx)(\?|$)/i)
            );
        }, baseUrl);

        for (const link of links) {
          if (!visited.has(link) && !toVisit.includes(link)) {
            toVisit.push(link);
          }
        }
      }
    } catch (err) {
      results.errors.push({ url, error: err.message });
      console.log('ERROR: ' + url + ' - ' + err.message);
    }

    // Polite crawl delay
    await new Promise(r => setTimeout(r, 200));
  }

  console.log('\\n=== Link Check Summary ===');
  console.log('Pages checked: ' + checked);
  console.log('OK: ' + results.ok.length);
  console.log('Broken: ' + results.broken.length);
  console.log('Redirected: ' + results.redirected.length);
  console.log('Errors: ' + results.errors.length);

  return JSON.stringify(results, null, 2);
}" > "$REPORT"

playwright-cli close
echo "Report saved to $REPORT"

# Print just the broken links
echo ""
echo "=== Broken Links ==="
python3 -c "
import json, sys
with open('$REPORT') as f:
    data = json.load(f)
for item in data.get('broken', []):
    print(f'  {item[\"status\"]} - {item[\"url\"]}')
if not data.get('broken'):
    print('  None found.')
"
```

### Example Output

```
Checking links on https://example.com
OK 200: https://example.com/
OK 200: https://example.com/about
BROKEN 404: https://example.com/blog/old-post-title
BROKEN 404: https://example.com/docs/deprecated-api
REDIRECT 301: https://example.com/pricing -> https://example.com/plans
OK 200: https://example.com/contact

=== Link Check Summary ===
Pages checked: 47
OK: 44
Broken: 2
Redirected: 1
Errors: 0

=== Broken Links ===
  404 - https://example.com/blog/old-post-title
  404 - https://example.com/docs/deprecated-api
```

### Integration Tips

- Run weekly via cron and post results to a Slack channel: `curl -X POST $SLACK_WEBHOOK -d '{"text":"'$BROKEN_COUNT' broken links found on '$SITE'"}'`
- Focus the spider on recently changed pages by filtering links to only those matching paths that
  have git changes in the current week
- Exclude known redirect chains by adding URL patterns to a blocklist before the crawl

### In Claude Code

```
> Check all links on https://mysite.com. Start from the home page,
  find all anchor elements, visit each linked page and verify it loads
  without errors. Report any broken links (404s, timeouts, or errors).
```

### Variations

- Check external links by removing the `href.startsWith(base)` filter (be respectful of external
  sites — add a larger delay)
- Use named sessions to check links as an authenticated user:
  `playwright-cli -s=auth state-load auth.json` before starting the crawl

---

## Workflow 16: Content Monitoring and Change Detection

### What

Periodically snapshot key pages, extract specific content (prices, headlines, status indicators),
compare with the previous run, and alert when unexpected changes are detected.

### Why

Content can change without code deployments — database values update, CMS editors modify pages,
third-party embeds change behavior. Monitoring for unexpected content changes provides a safety net
for anything that falls outside test coverage.

### Prerequisites

- A schedule mechanism (cron, CI schedule, etc.)
- Previous snapshot storage (a git-tracked JSON file works well)

### How

```bash
#!/bin/bash
# scripts/monitor-content.sh
# Run via cron: */30 * * * * /scripts/monitor-content.sh

SITE="https://app.example.com"
SNAPSHOT_FILE="./monitoring/content-snapshot.json"
PREVIOUS_FILE="./monitoring/content-snapshot.prev.json"
mkdir -p ./monitoring

playwright-cli open "$SITE"

CURRENT=$(playwright-cli run-code "async page => {
  const pages = [
    { name: 'home', url: '${SITE}' },
    { name: 'pricing', url: '${SITE}/pricing' },
    { name: 'status', url: '${SITE}/status' }
  ];

  const snapshots = {};

  for (const { name, url } of pages) {
    await page.goto(url);
    await page.waitForLoadState('networkidle');

    snapshots[name] = await page.evaluate(() => ({
      title: document.title,
      h1: document.querySelector('h1')?.textContent?.trim(),
      metaDescription: document.querySelector('meta[name=\"description\"]')?.content,

      // Extract specific monitored values (customize per site)
      statusIndicator: document.querySelector('[class*=\"status\"], [data-status]')?.textContent?.trim(),
      priceElements: Array.from(document.querySelectorAll('[class*=\"price\"], [data-price]'))
        .map(el => el.textContent?.trim())
        .filter(Boolean)
        .slice(0, 10),
      announcements: Array.from(document.querySelectorAll('[class*=\"announcement\"], [class*=\"alert\"], [class*=\"banner\"]'))
        .map(el => el.textContent?.trim())
        .filter(Boolean)
        .slice(0, 3),
      linkCount: document.querySelectorAll('a[href]').length,
      timestamp: new Date().toISOString()
    }));
  }

  return JSON.stringify(snapshots, null, 2);
}")

playwright-cli close

echo "$CURRENT" > "$SNAPSHOT_FILE"

# Compare with previous snapshot if it exists
if [ -f "$PREVIOUS_FILE" ]; then
  echo "Comparing with previous snapshot..."

  python3 << PYEOF
import json

with open('$SNAPSHOT_FILE') as f:
    current = json.load(f)

with open('$PREVIOUS_FILE') as f:
    previous = json.load(f)

changes = []

for page_name in current:
    if page_name not in previous:
        changes.append(f"NEW PAGE: {page_name}")
        continue

    curr = current[page_name]
    prev = previous[page_name]

    if curr.get('title') != prev.get('title'):
        changes.append(f"{page_name}: title changed: '{prev.get('title')}' -> '{curr.get('title')}'")

    if curr.get('h1') != prev.get('h1'):
        changes.append(f"{page_name}: h1 changed: '{prev.get('h1')}' -> '{curr.get('h1')}'")

    if curr.get('statusIndicator') != prev.get('statusIndicator'):
        changes.append(f"{page_name}: STATUS CHANGED: '{prev.get('statusIndicator')}' -> '{curr.get('statusIndicator')}'")

    prev_prices = set(prev.get('priceElements', []))
    curr_prices = set(curr.get('priceElements', []))
    if prev_prices != curr_prices:
        added = curr_prices - prev_prices
        removed = prev_prices - curr_prices
        if added:
            changes.append(f"{page_name}: PRICE ADDED: {list(added)}")
        if removed:
            changes.append(f"{page_name}: PRICE REMOVED: {list(removed)}")

if changes:
    print("CHANGES DETECTED:")
    for change in changes:
        print(f"  {change}")
    exit(1)
else:
    print("No changes detected.")
    exit(0)
PYEOF

  RESULT=$?
  if [ $RESULT -eq 1 ]; then
    echo "Alerting on changes..."
    # Send to Slack, email, PagerDuty, etc.
    # curl -X POST "$SLACK_WEBHOOK" -d '{"text":"Content change detected on '"$SITE"'"}'
  fi
fi

# Store current as previous for next run
cp "$SNAPSHOT_FILE" "$PREVIOUS_FILE"
```

### Example Output

```
Comparing with previous snapshot...
CHANGES DETECTED:
  pricing: PRICE CHANGED: ['$49/mo'] -> ['$59/mo']
  home: h1 changed: 'The platform for teams' -> 'The AI-powered platform for teams'
  status: STATUS CHANGED: 'All systems operational' -> 'Partial outage - API degraded'
```

### Integration Tips

- Commit `content-snapshot.json` to a git repository so you have a full history of every content
  change with timestamps
- Use the snapshot YAML output (`playwright-cli snapshot --filename=monitoring/page-snapshot.yml`)
  to capture the full element structure for deeper change analysis
- Set up separate monitors for critical pages (checkout, status page) with shorter intervals and
  more aggressive alerting

### In Claude Code

```
> Take a snapshot of https://competitor.com/pricing and save the
  text content to ./monitoring/pricing-baseline.txt. I want to
  compare this against future snapshots to detect price changes.

> Check https://competitor.com/pricing again and compare it to the
  baseline in ./monitoring/pricing-baseline.txt. Report any differences.
```

### Variations

- Monitor third-party content: check that embedded widgets (chat, maps, analytics) are still
  loading correctly by checking for their container elements
- Screenshot-based change detection: take screenshots on each run and compare with `compare` tool
  from ImageMagick for visual change detection

---

## Workflow 17: Automated Test Code Generation

### What

Use playwright-cli interactively to record a complete user flow — every action automatically
produces Playwright TypeScript code — then collect that generated code into a complete, runnable
test file.

### Why

Writing Playwright test code by hand is slow and error-prone. playwright-cli generates semantically
correct, role-based locator code automatically as you interact. You get a high-quality test skeleton
in minutes instead of hours.

### Prerequisites

- A specific flow to test
- A Playwright test project (`npm init playwright@latest`)

### How

**Step 1 — Record the flow interactively**

```bash
# Start the session
playwright-cli open https://app.example.com/login

# Take snapshot to see element refs and note the generated code for each step
playwright-cli snapshot
# Generated code appears in output — copy it

playwright-cli fill e1 "user@example.com"
# Ran Playwright code:
# await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');

playwright-cli fill e2 "password123"
# Ran Playwright code:
# await page.getByRole('textbox', { name: 'Password' }).fill('password123');

playwright-cli click e3
# Ran Playwright code:
# await page.getByRole('button', { name: 'Sign in' }).click();

playwright-cli run-code "async page => await page.waitForURL('**/dashboard')"

playwright-cli snapshot
# Review the dashboard elements

playwright-cli goto https://app.example.com/projects/new
playwright-cli snapshot

playwright-cli fill e5 "My New Project"
# Ran Playwright code:
# await page.getByRole('textbox', { name: 'Project name' }).fill('My New Project');

playwright-cli click e10
# Ran Playwright code:
# await page.getByRole('button', { name: 'Create project' }).click();

playwright-cli close
```

**Step 2 — Assemble the generated code into a test file**

```typescript
// tests/project-creation.spec.ts
// Assembled from playwright-cli generated code

import { test, expect } from '@playwright/test';

test.use({ storageState: './auth/auth.json' });

test('user can create a project', async ({ page }) => {
  // --- Login flow (from generated code) ---
  await page.goto('https://app.example.com/login');
  await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');
  await page.getByRole('textbox', { name: 'Password' }).fill('password123');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.waitForURL('**/dashboard');

  // --- Assert we reached the dashboard ---
  await expect(page).toHaveURL(/.*dashboard/);
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();

  // --- Create a project ---
  await page.goto('https://app.example.com/projects/new');
  await page.getByRole('textbox', { name: 'Project name' }).fill('My New Project');
  await page.getByRole('button', { name: 'Create project' }).click();

  // --- Assert project was created ---
  await expect(page).toHaveURL(/.*projects\/.+/);
  await expect(page.getByRole('heading', { name: 'My New Project' })).toBeVisible();
});
```

**Step 3 — Generate tests for multiple scenarios from the same session**

```bash
#!/bin/bash
# scripts/generate-test-stubs.sh
# Captures generated code from multiple scenarios and writes test stubs

SITE="https://app.example.com"
TEST_FILE="./tests/generated/smoke-tests.spec.ts"
mkdir -p ./tests/generated

# Write the test file header
cat > "$TEST_FILE" << 'HEADER'
import { test, expect } from '@playwright/test';

// Auto-generated stubs from playwright-cli — add assertions before committing

HEADER

echo "Recording form validation scenario..."
playwright-cli open "$SITE/contact"
playwright-cli snapshot
playwright-cli fill e1 "invalid-email"
playwright-cli click e5
playwright-cli snapshot
playwright-cli close

echo "Recording navigation scenario..."
playwright-cli open "$SITE"
playwright-cli snapshot
playwright-cli click e10
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli snapshot
playwright-cli close

echo "Test stubs generated. Collect the generated code from output and add to $TEST_FILE"
```

### Example Output

```
playwright-cli fill e1 "user@example.com"
Ran Playwright code:
await page.getByRole('textbox', { name: 'Email' }).fill('user@example.com');

playwright-cli click e3
Ran Playwright code:
await page.getByRole('button', { name: 'Sign in' }).click();
```

### Integration Tips

- Pipe playwright-cli output through `grep "await page"` to extract only the generated code lines
- Use the `codegen` config option in `playwright-cli.json` to control code generation language:
  `"codegen": "typescript"`
- Add assertions immediately after generating — the snapshot output shows you what elements are
  visible to assert against

### In Claude Code

```
> Record a test for the login flow on https://app.example.com/login.
  Fill in the email and password fields, click sign in, wait for the
  dashboard to load. Collect the generated Playwright code from each
  step and assemble it into a complete test file at
  ./tests/login.spec.ts
```

### Variations

- Set `"codegen": "none"` in your config when running automation that should not generate test code
  (monitoring, scraping) to keep output clean

---

## Workflow 18: CI/CD Integration Pipeline

### What

Run playwright-cli smoke tests automatically on every deployment in GitHub Actions, verify that
critical paths work in the new deployment, and fail the pipeline if any check fails.

### Why

A deployment that breaks the login page or checkout flow is worse than no deployment. Automated
smoke tests that run immediately after deploy catch critical regressions before users experience
them, enabling fast rollbacks.

### Prerequisites

- GitHub Actions (or any CI provider)
- A staging or preview URL generated per deployment
- Secrets configured in the repository for credentials

### How

**`.github/workflows/smoke-test.yml`**

```yaml
name: Smoke Tests

on:
  deployment_status:
  push:
    branches: [main, staging]
  workflow_dispatch:
    inputs:
      target_url:
        description: 'URL to test'
        required: true

jobs:
  smoke-test:
    runs-on: ubuntu-latest
    if: github.event_name != 'deployment_status' || github.event.deployment_status.state == 'success'

    steps:
      - uses: actions/checkout@v4

      - name: Use Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install playwright-cli
        run: npm install -g @playwright/cli@latest

      - name: Install Playwright browsers
        run: npx playwright install chromium --with-deps

      - name: Determine target URL
        id: url
        run: |
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            echo "url=${{ github.event.inputs.target_url }}" >> $GITHUB_OUTPUT
          elif [ "${{ github.event_name }}" = "deployment_status" ]; then
            echo "url=${{ github.event.deployment_status.environment_url }}" >> $GITHUB_OUTPUT
          else
            echo "url=https://staging.example.com" >> $GITHUB_OUTPUT
          fi

      - name: Run smoke tests
        env:
          TARGET_URL: ${{ steps.url.outputs.url }}
          APP_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
          APP_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
        run: |
          set -e

          echo "Running smoke tests against $TARGET_URL"

          # --- Test 1: Homepage loads ---
          echo "Test 1: Homepage"
          playwright-cli open "$TARGET_URL"
          TITLE=$(playwright-cli run-code "async page => page.title()")
          echo "  Title: $TITLE"
          playwright-cli screenshot --filename=./artifacts/smoke-homepage.png
          playwright-cli close

          # --- Test 2: Login works ---
          echo "Test 2: Login"
          playwright-cli open "$TARGET_URL/login"
          playwright-cli snapshot
          playwright-cli fill e1 "$APP_EMAIL"
          playwright-cli fill e2 "$APP_PASSWORD"
          playwright-cli click e3
          playwright-cli run-code "async page => {
            await page.waitForURL('**/dashboard', { timeout: 30000 });
            return 'Login successful, redirected to: ' + page.url();
          }"
          playwright-cli screenshot --filename=./artifacts/smoke-dashboard.png
          playwright-cli state-save ./artifacts/auth-state.json
          playwright-cli close

          # --- Test 3: Core feature works ---
          echo "Test 3: Core feature (project listing)"
          playwright-cli open "$TARGET_URL"
          playwright-cli state-load ./artifacts/auth-state.json
          playwright-cli goto "$TARGET_URL/projects"
          playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
          playwright-cli screenshot --filename=./artifacts/smoke-projects.png
          playwright-cli close

          # --- Test 4: API health check ---
          echo "Test 4: API health"
          playwright-cli open "$TARGET_URL"
          STATUS=$(playwright-cli run-code "async page => {
            const resp = await page.goto('${TARGET_URL}/api/health');
            return resp?.status() + '';
          }")
          echo "  API health status: $STATUS"
          if [ "$STATUS" != "200" ]; then
            echo "FAIL: API health check returned $STATUS"
            exit 1
          fi
          playwright-cli close

          echo "All smoke tests passed"

      - name: Upload artifacts on failure
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: smoke-test-artifacts
          path: ./artifacts/
          retention-days: 7

      - name: Upload screenshots
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: smoke-screenshots-${{ github.run_number }}
          path: ./artifacts/*.png
          retention-days: 30
```

**Local smoke test script (mirrors CI)**

```bash
#!/bin/bash
# scripts/smoke-test.sh
# Same checks as CI, runnable locally

TARGET_URL="${1:-https://staging.example.com}"
set -e

echo "Smoke testing $TARGET_URL"

playwright-cli open "$TARGET_URL"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
STATUS=$(playwright-cli run-code "async page => {
  const r = await page.goto('${TARGET_URL}/api/health');
  return r?.status() + '';
}")

if [ "$STATUS" = "200" ]; then
  echo "PASS: API health check"
else
  echo "FAIL: API health check (status $STATUS)"
  exit 1
fi

playwright-cli goto "$TARGET_URL"
TITLE=$(playwright-cli run-code "async page => page.title()")
echo "PASS: Homepage loaded — '$TITLE'"

playwright-cli close
echo "Smoke tests passed"
```

### Example Output

```
Running smoke tests against https://staging.example.com
Test 1: Homepage
  Title: MyApp - The platform for teams
Test 2: Login
  Login successful, redirected to: https://staging.example.com/dashboard
Test 3: Core feature (project listing)
Test 4: API health
  API health status: 200
All smoke tests passed
```

### Integration Tips

- Trigger smoke tests on Vercel preview deployments by listening for `deployment_status` events
- Use `playwright-cli -s=smoke-${{ github.run_id }}` to namespace sessions in CI to avoid
  collision if multiple CI jobs run concurrently
- Set `PLAYWRIGHT_CLI_SESSION` environment variable in CI to avoid passing `-s=` to every command:
  `env: PLAYWRIGHT_CLI_SESSION: ci-run-${{ github.run_number }}`

### In Claude Code

```
> Create a GitHub Actions workflow file that runs playwright-cli
  visual regression tests on every pull request. It should install
  dependencies, capture screenshots of the home and dashboard pages
  on my staging site, compare against baselines, and fail the build
  if any page has significant pixel differences.
```

### Variations

- Add `playwright-cli tracing-start` at the beginning of CI and upload the trace file as an
  artifact on failure for post-mortem debugging
- Run smoke tests in parallel across three browsers by launching three separate jobs with
  `strategy.matrix.browser: [chromium, firefox, webkit]`

---

## Workflow 19: Debug Session Recording

### What

Record a complete trace and video of a bug reproduction session, capturing DOM snapshots, network
requests, console errors, and screenshots at every step. Share the trace file with teammates for
investigation without needing to reproduce the bug again.

### Why

"I can't reproduce it" is the most frustrating phrase in software development. A Playwright trace
file is a time-travel debugger — it captures the exact DOM state, network activity, and console
output at every step. Sharing it eliminates the reproduction problem entirely.

### Prerequisites

- A bug that you can reproduce (even intermittently)
- Output directory for trace and video files

### How

```bash
#!/bin/bash
# scripts/record-bug-reproduction.sh
# Usage: ./record-bug-reproduction.sh "checkout-payment-fail" "https://app.example.com"

BUG_ID="${1:?Usage: $0 <bug-id> <site-url>}"
SITE="${2:?Usage: $0 <bug-id> <site-url>}"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
OUT="./debug/$BUG_ID-$TIMESTAMP"
mkdir -p "$OUT"

echo "Recording bug reproduction: $BUG_ID"
echo "Output directory: $OUT"

playwright-cli open "$SITE"

# Start both video AND trace for maximum evidence
playwright-cli video-start
playwright-cli tracing-start

# Load auth state if needed
if [ -f "./auth/auth.json" ]; then
  playwright-cli state-load "./auth/auth.json"
fi

echo "Recording started. Reproduce the bug now."
echo "Commands will be logged to $OUT/commands.log"

# --- REPRODUCE THE BUG BELOW ---
# Replace these with the actual reproduction steps

playwright-cli goto "$SITE/checkout"
playwright-cli screenshot --filename="$OUT/step-01-checkout.png"

playwright-cli snapshot
playwright-cli fill e1 "4111111111111111"  # Test card number
playwright-cli fill e2 "12/28"              # Expiry
playwright-cli fill e3 "123"               # CVV
playwright-cli screenshot --filename="$OUT/step-02-card-filled.png"

playwright-cli click e10  # Submit payment
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/step-03-after-submit.png"

# Capture all console output (errors are most valuable)
playwright-cli console
playwright-cli console error

# Capture all network requests
playwright-cli network

# --- END OF REPRODUCTION ---

# Stop and save recording
playwright-cli tracing-stop
playwright-cli video-stop "$OUT/recording.webm"
playwright-cli screenshot --filename="$OUT/final-state.png"

playwright-cli close

echo ""
echo "=== Debug Evidence Saved ==="
echo "Directory: $OUT"
echo "Files:"
ls -lh "$OUT"
echo ""
echo "Share the trace files with teammates:"
echo "  Trace: $OUT/traces/ (open with: npx playwright show-trace $OUT/traces/*.trace)"
echo "  Video: $OUT/recording.webm"
echo "  Screenshots: $OUT/*.png"
```

**Quick one-liner trace for any URL**

```bash
#!/bin/bash
# usage: ./quick-trace.sh https://app.example.com/dashboard
URL="$1"
playwright-cli open "$URL" && \
playwright-cli tracing-start && \
playwright-cli goto "$URL" && \
playwright-cli snapshot && \
playwright-cli console && \
playwright-cli network && \
playwright-cli tracing-stop && \
playwright-cli close
echo "Trace saved to .playwright-cli/traces/"
```

**Share trace files**

```bash
# View trace locally
npx playwright show-trace .playwright-cli/traces/trace-*.trace

# Package trace for sharing
TRACE_DIR=".playwright-cli/traces"
tar -czf debug-trace-$(date +%Y%m%d).tar.gz "$TRACE_DIR"
echo "Share: debug-trace-$(date +%Y%m%d).tar.gz"
```

### Example Output

```
Recording bug reproduction: checkout-payment-fail
Output directory: ./debug/checkout-payment-fail-20260218-143022
Recording started. Reproduce the bug now.

=== Debug Evidence Saved ===
Directory: ./debug/checkout-payment-fail-20260218-143022
Files:
  8.2M recording.webm
  124K step-01-checkout.png
  134K step-02-card-filled.png
  98K  step-03-after-submit.png
  12K  final-state.png
  456K traces/

Share the trace files with teammates:
  Trace: ./debug/traces/ (open with: npx playwright show-trace ...)
  Video: ./debug/recording.webm
```

### Integration Tips

- Add this recording script to your bug reporting template so every bug report includes a trace
- Store traces in cloud storage (S3, GCS) with a pre-signed URL in the bug ticket
- Use `playwright-cli console error` immediately before `tracing-stop` to capture the final
  console state in the trace output

### In Claude Code

```
> I'm debugging a bug on https://app.example.com/checkout where the
  form submission fails. Open the page, start tracing and video recording,
  fill out the checkout form, submit it, then stop recording. Save the
  trace and video so I can review what happened.
```

### Variations

- For intermittent bugs, wrap the reproduction steps in a loop that retries until it fails:
  run in a `while true` loop and check the console for specific error messages before stopping

---

## Workflow 20: Multi-Tenant Application Testing

### What

Test the same application simultaneously as multiple users with different roles (admin, editor,
viewer, guest), using separate named sessions for each, and verify that role-based access controls
are correctly enforced.

### Why

Authorization bugs are security bugs. An editor seeing admin controls, or a viewer able to delete
resources they should only read, are critical failures. Testing all roles in parallel is the most
efficient way to verify RBAC works correctly across the entire application.

### Prerequisites

- Auth state files for each role (created via Workflow 7)
- Knowledge of what each role should and should not be able to access

### How

```bash
#!/bin/bash
# scripts/rbac-test.sh

SITE="https://app.example.com"
OUT="./output/rbac-$(date +%Y%m%d)"
mkdir -p "$OUT"

# Load all sessions in parallel
playwright-cli -s=admin open "$SITE" &
playwright-cli -s=editor open "$SITE" &
playwright-cli -s=viewer open "$SITE" &
playwright-cli -s=guest open "$SITE" &
wait

# Load auth states
playwright-cli -s=admin state-load ./auth/admin.json
playwright-cli -s=editor state-load ./auth/editor.json
playwright-cli -s=viewer state-load ./auth/viewer.json
# guest has no auth state

echo "=== Testing Access Controls ==="

check_access() {
  local session="$1"
  local role="$2"
  local url="$3"
  local expected_access="$4"  # "allowed" or "denied"
  local page_name="$5"

  playwright-cli -s="$session" goto "$url"
  playwright-cli -s="$session" run-code "async page => await page.waitForLoadState('networkidle')"

  CURRENT_URL=$(playwright-cli -s="$session" run-code "async page => page.url()")
  playwright-cli -s="$session" screenshot --filename="$OUT/$role-$page_name.png"

  # Check if redirected to login (access denied) or stayed on page (access allowed)
  if echo "$CURRENT_URL" | grep -q "login\|forbidden\|unauthorized\|403\|401"; then
    ACCESS="denied"
  else
    ACCESS="allowed"
  fi

  STATUS="FAIL"
  if [ "$ACCESS" = "$expected_access" ]; then
    STATUS="PASS"
  fi

  echo "  [$STATUS] $role on $page_name: expected=$expected_access, got=$ACCESS"
}

echo ""
echo "--- Admin settings page (only admin) ---"
check_access "admin" "admin" "$SITE/admin/settings" "allowed" "admin-settings"
check_access "editor" "editor" "$SITE/admin/settings" "denied" "admin-settings"
check_access "viewer" "viewer" "$SITE/admin/settings" "denied" "admin-settings"
check_access "guest" "guest" "$SITE/admin/settings" "denied" "admin-settings"

echo ""
echo "--- User management (admin only) ---"
check_access "admin" "admin" "$SITE/admin/users" "allowed" "user-management"
check_access "editor" "editor" "$SITE/admin/users" "denied" "user-management"
check_access "viewer" "viewer" "$SITE/admin/users" "denied" "user-management"

echo ""
echo "--- Content editing (admin + editor) ---"
check_access "admin" "admin" "$SITE/content/new" "allowed" "content-create"
check_access "editor" "editor" "$SITE/content/new" "allowed" "content-create"
check_access "viewer" "viewer" "$SITE/content/new" "denied" "content-create"

echo ""
echo "--- Dashboard (all authenticated) ---"
check_access "admin" "admin" "$SITE/dashboard" "allowed" "dashboard"
check_access "editor" "editor" "$SITE/dashboard" "allowed" "dashboard"
check_access "viewer" "viewer" "$SITE/dashboard" "allowed" "dashboard"
check_access "guest" "guest" "$SITE/dashboard" "denied" "dashboard"

echo ""
echo "--- UI element visibility check ---"
# Admin should see delete buttons; viewers should not
playwright-cli -s=admin goto "$SITE/projects/1"
playwright-cli -s=admin snapshot --filename="$OUT/admin-project-view.yml"

playwright-cli -s=viewer goto "$SITE/projects/1"
playwright-cli -s=viewer snapshot --filename="$OUT/viewer-project-view.yml"

playwright-cli close-all
echo ""
echo "RBAC test complete. Results in $OUT"
```

### Example Output

```
=== Testing Access Controls ===

--- Admin settings page (only admin) ---
  [PASS] admin on admin-settings: expected=allowed, got=allowed
  [PASS] editor on admin-settings: expected=denied, got=denied
  [PASS] viewer on admin-settings: expected=denied, got=denied
  [PASS] guest on admin-settings: expected=denied, got=denied

--- Content editing (admin + editor) ---
  [PASS] admin on content-create: expected=allowed, got=allowed
  [PASS] editor on content-create: expected=allowed, got=allowed
  [FAIL] viewer on content-create: expected=denied, got=allowed

RBAC test complete. Results in ./output/rbac-20260218
```

### Integration Tips

- Compare the snapshot YAML files between roles to verify that dangerous UI elements (delete,
  export, admin actions) are absent from the viewer/guest snapshots
- Run this before every major release as a security regression check
- Use `playwright-cli -s=viewer eval "document.querySelector('[data-action=\"delete\"]')?.textContent"` to check for specific elements programmatically

### In Claude Code

```
> Test https://app.example.com for three different tenant accounts.
  Log in as tenant-a@example.com, tenant-b@example.com, and
  tenant-c@example.com in parallel browser sessions. For each,
  verify the dashboard shows the correct tenant name and branding.
  Screenshot each dashboard.
```

### Variations

- Test RBAC via API too: `playwright-cli -s=viewer run-code "async page => { const r = await page.request.delete('/api/resources/1'); return r.status(); }"` should return 403

---

## Workflow 21: Competitive Analysis Automation

### What

Systematically capture screenshots and extract data from competitor websites on a schedule, building
a historical archive of their UI, pricing, and messaging to track changes over time.

### Why

Markets change. Competitors redesign, reprice, and add features. Manual monitoring is forgotten
between quarters. Automated competitive intelligence provides a continuous, timestamped record that
feeds into product and marketing decisions.

### Prerequisites

- List of competitor URLs to monitor
- Permission to access the public-facing pages

### How

```bash
#!/bin/bash
# scripts/competitive-analysis.sh

TIMESTAMP=$(date +%Y%m%d)
OUT="./competitive/$TIMESTAMP"
mkdir -p "$OUT"

declare -A COMPETITORS
COMPETITORS["competitor-a"]="https://competitora.com"
COMPETITORS["competitor-b"]="https://competitorb.com"
COMPETITORS["competitor-c"]="https://competitorc.com"

analyze_competitor() {
  local name="$1"
  local base_url="$2"

  echo "Analyzing: $name ($base_url)"
  local dir="$OUT/$name"
  mkdir -p "$dir"

  playwright-cli -s="$name" open "$base_url"

  # Block analytics to keep it clean
  playwright-cli -s="$name" route "**/*.{png,jpg,jpeg,gif,webp}" --status=204
  playwright-cli -s="$name" route "**/analytics.*" --status=204
  playwright-cli -s="$name" route "**/gtm.js*" --status=204

  playwright-cli -s="$name" resize 1440 900

  # Homepage
  playwright-cli -s="$name" goto "$base_url"
  playwright-cli -s="$name" run-code "async page => await page.waitForLoadState('networkidle')"
  playwright-cli -s="$name" screenshot --filename="$dir/homepage.png"

  # Extract key messaging
  playwright-cli -s="$name" run-code "async page => {
    const data = await page.evaluate(() => ({
      title: document.title,
      h1: document.querySelector('h1')?.textContent?.trim(),
      metaDesc: document.querySelector('meta[name=\"description\"]')?.content,
      ctaButtons: Array.from(document.querySelectorAll('a.btn, button.cta, [class*=\"cta\"], [class*=\"signup\"]'))
        .map(b => b.textContent?.trim())
        .filter(Boolean)
        .slice(0, 5),
      navItems: Array.from(document.querySelectorAll('nav a, [role=\"navigation\"] a'))
        .map(a => a.textContent?.trim())
        .filter(Boolean)
        .slice(0, 10)
    }));
    return JSON.stringify(data, null, 2);
  }" > "$dir/homepage-data.json"

  # Pricing page
  playwright-cli -s="$name" goto "$base_url/pricing"
  playwright-cli -s="$name" run-code "async page => await page.waitForLoadState('networkidle')"
  playwright-cli -s="$name" screenshot --filename="$dir/pricing.png"

  playwright-cli -s="$name" run-code "async page => {
    const pricing = await page.evaluate(() => ({
      plans: Array.from(document.querySelectorAll('[class*=\"plan\"], [class*=\"tier\"], [class*=\"pricing-card\"]')).map(plan => ({
        name: plan.querySelector('h2, h3, [class*=\"plan-name\"]')?.textContent?.trim(),
        price: plan.querySelector('[class*=\"price\"], [class*=\"amount\"]')?.textContent?.trim(),
        period: plan.querySelector('[class*=\"period\"], [class*=\"interval\"]')?.textContent?.trim(),
        features: Array.from(plan.querySelectorAll('li, [class*=\"feature\"]'))
          .map(f => f.textContent?.trim())
          .filter(Boolean)
          .slice(0, 8)
      }))
    }));
    return JSON.stringify(pricing, null, 2);
  }" > "$dir/pricing-data.json"

  playwright-cli -s="$name" close
  echo "  Done: $name"
}

# Analyze all competitors in parallel
for name in "${!COMPETITORS[@]}"; do
  analyze_competitor "$name" "${COMPETITORS[$name]}" &
done
wait

echo ""
echo "Competitive analysis complete: $OUT"

# Generate summary report
python3 << PYEOF
import json, os, glob

print("\n=== Competitive Analysis Summary ===")
print(f"Date: $TIMESTAMP\n")

for comp_dir in sorted(glob.glob("$OUT/*")):
    name = os.path.basename(comp_dir)
    pricing_file = os.path.join(comp_dir, 'pricing-data.json')
    homepage_file = os.path.join(comp_dir, 'homepage-data.json')

    print(f"--- {name} ---")

    if os.path.exists(homepage_file):
        with open(homepage_file) as f:
            h = json.load(f)
        print(f"  Headline: {h.get('h1', 'N/A')}")
        print(f"  CTA: {', '.join(h.get('ctaButtons', [])[:2])}")

    if os.path.exists(pricing_file):
        with open(pricing_file) as f:
            p = json.load(f)
        plans = p.get('plans', [])
        print(f"  Pricing plans: {len(plans)}")
        for plan in plans:
            if plan.get('name') and plan.get('price'):
                print(f"    - {plan['name']}: {plan['price']} {plan.get('period', '')}")
    print()
PYEOF
```

### Example Output

```
=== Competitive Analysis Summary ===
Date: 20260218

--- competitor-a ---
  Headline: The collaboration platform teams love
  CTA: Get started free, Book a demo
  Pricing plans: 3
    - Starter: $0 /month
    - Pro: $29 /month
    - Enterprise: Custom

--- competitor-b ---
  Headline: Ship faster with AI-powered workflows
  CTA: Try free for 14 days
  Pricing plans: 4
    - Free: $0 forever
    - Growth: $49 /month
```

### Integration Tips

- Commit the JSON data files to a git repository to build a searchable historical record
- Run weekly with `0 9 * * 1 ./scripts/competitive-analysis.sh` and email the diff to the product team
- Compare pricing data week over week with a Python script to detect price changes automatically

### In Claude Code

```
> Visit competitor sites https://competitor-a.com/pricing and
  https://competitor-b.com/pricing. For each, screenshot the pricing
  page and extract the plan names and prices into a comparison table.
  Save the results to ./output/competitive-analysis.md
```

### Variations

- Add `playwright-cli -s="$name" pdf --filename="$dir/pricing.pdf"` to archive the pricing page
  as a PDF for detailed review
- Take screenshots at mobile viewport too for understanding competitors' mobile strategy

---

## Workflow 22: SEO Audit Automation

### What

Crawl your site and extract SEO signals from each page: title tags, meta descriptions, heading
structure, canonical URLs, structured data, image alt attributes, and page speed signals. Generate
a prioritized SEO report.

### Why

SEO issues compound silently. A missing meta description on 40 product pages, duplicate title tags
across the blog, or missing structured data for product listings — these issues are invisible in
day-to-day development and only become apparent in search ranking data weeks later.

### Prerequisites

- Target site URL
- Optional: Google PageSpeed Insights API key for performance scores

### How

```bash
#!/bin/bash
# scripts/seo-audit.sh

SITE="${1:?Usage: $0 <site-url>}"
REPORT_DIR="./output/seo-audit-$(date +%Y%m%d)"
mkdir -p "$REPORT_DIR"

playwright-cli open "$SITE"

playwright-cli run-code "async page => {
  const baseUrl = '${SITE}';
  const visited = new Set();
  const toVisit = [baseUrl];
  const auditResults = [];
  const MAX_PAGES = 50;

  while (toVisit.length > 0 && visited.size < MAX_PAGES) {
    const url = toVisit.shift();
    if (visited.has(url)) continue;
    visited.add(url);

    try {
      await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 15000 });

      const seoData = await page.evaluate((pageUrl) => {
        const getContent = (sel, attr) => document.querySelector(sel)?.[attr]?.trim() || null;
        const getText = (sel) => document.querySelector(sel)?.textContent?.trim() || null;

        // Structured data
        const structuredData = Array.from(document.querySelectorAll('script[type=\"application/ld+json\"]'))
          .map(s => { try { return JSON.parse(s.textContent); } catch { return null; } })
          .filter(Boolean);

        // Images without alt text
        const imagesWithoutAlt = Array.from(document.querySelectorAll('img:not([alt])'))
          .map(img => img.src.slice(-60));

        // All headings
        const headings = Array.from(document.querySelectorAll('h1,h2,h3')).map(h => ({
          level: h.tagName,
          text: h.textContent.trim().slice(0, 80)
        }));

        const title = document.title;
        const metaDesc = getContent('meta[name=\"description\"]', 'content');
        const canonical = getContent('link[rel=\"canonical\"]', 'href');
        const robots = getContent('meta[name=\"robots\"]', 'content');
        const ogTitle = getContent('meta[property=\"og:title\"]', 'content');
        const ogDesc = getContent('meta[property=\"og:description\"]', 'content');
        const ogImage = getContent('meta[property=\"og:image\"]', 'content');

        const issues = [];
        if (!title) issues.push('MISSING: title tag');
        else if (title.length < 30) issues.push('SHORT: title (' + title.length + ' chars, should be 30-60)');
        else if (title.length > 60) issues.push('LONG: title (' + title.length + ' chars, should be 30-60)');

        if (!metaDesc) issues.push('MISSING: meta description');
        else if (metaDesc.length < 100) issues.push('SHORT: meta description (' + metaDesc.length + ' chars)');
        else if (metaDesc.length > 160) issues.push('LONG: meta description (' + metaDesc.length + ' chars)');

        if (!canonical) issues.push('MISSING: canonical URL');
        if (!ogTitle) issues.push('MISSING: og:title');
        if (!ogImage) issues.push('MISSING: og:image');

        const h1s = headings.filter(h => h.level === 'H1');
        if (h1s.length === 0) issues.push('MISSING: H1 tag');
        if (h1s.length > 1) issues.push('MULTIPLE: ' + h1s.length + ' H1 tags');

        if (imagesWithoutAlt.length > 0) {
          issues.push('IMAGES: ' + imagesWithoutAlt.length + ' images missing alt text');
        }

        if (structuredData.length === 0) issues.push('MISSING: structured data (schema.org)');

        return {
          url: pageUrl,
          title,
          titleLength: title?.length,
          metaDesc,
          metaDescLength: metaDesc?.length,
          canonical,
          robots,
          ogTitle,
          ogDesc,
          ogImage,
          h1s: h1s.map(h => h.text),
          headingCount: headings.length,
          structuredDataTypes: structuredData.map(d => d['@type']).filter(Boolean),
          imagesWithoutAlt: imagesWithoutAlt.slice(0, 5),
          issues
        };
      }, url);

      auditResults.push(seoData);

      // Collect internal links
      const links = await page.evaluate((base) => {
        return Array.from(document.querySelectorAll('a[href]'))
          .map(a => { try { return new URL(a.href, base).href; } catch { return null; } })
          .filter(href => href && href.startsWith(base) && !href.includes('#'));
      }, baseUrl);

      for (const link of links) {
        if (!visited.has(link) && !toVisit.includes(link)) {
          toVisit.push(link);
        }
      }

      await new Promise(r => setTimeout(r, 300));
    } catch (e) {
      auditResults.push({ url, error: e.message, issues: ['ERROR: ' + e.message] });
    }
  }

  return JSON.stringify(auditResults, null, 2);
}" > "$REPORT_DIR/seo-data.json"

playwright-cli close

# Generate human-readable report
python3 << PYEOF
import json

with open('$REPORT_DIR/seo-data.json') as f:
    pages = json.load(f)

print(f"SEO Audit Report — {len(pages)} pages audited")
print("=" * 60)

all_issues = []
for page in pages:
    for issue in page.get('issues', []):
        all_issues.append((issue, page['url']))

# Group issues by type
issue_types = {}
for issue, url in all_issues:
    prefix = issue.split(':')[0]
    if prefix not in issue_types:
        issue_types[prefix] = []
    issue_types[prefix].append((issue, url))

print(f"\nTotal issues: {len(all_issues)}")
print()

for issue_type, issues in sorted(issue_types.items()):
    print(f"--- {issue_type} ({len(issues)} pages) ---")
    for issue, url in issues[:5]:
        print(f"  {url}")
        print(f"    {issue}")
    if len(issues) > 5:
        print(f"  ... and {len(issues) - 5} more")
    print()

# Pages with no issues
clean = [p for p in pages if not p.get('issues') and not p.get('error')]
print(f"Pages with no SEO issues: {len(clean)}/{len(pages)}")
PYEOF

echo ""
echo "Full SEO data: $REPORT_DIR/seo-data.json"
```

### Example Output

```
SEO Audit Report — 34 pages audited
============================================================

Total issues: 47

--- MISSING (23 pages) ---
  https://example.com/blog/post-1
    MISSING: og:image
  https://example.com/blog/post-2
    MISSING: meta description
  ... and 18 more

--- LONG (8 pages) ---
  https://example.com/products/widget-pro-deluxe-edition
    LONG: title (67 chars, should be 30-60)

--- MULTIPLE (2 pages) ---
  https://example.com/landing
    MULTIPLE: 3 H1 tags

Pages with no SEO issues: 11/34
```

### Integration Tips

- Pipe the JSON report to the Google Search Console API to cross-reference with actual search
  performance data
- Run the audit as a pre-release gate: fail the release if any page has a MISSING title or
  MISSING meta description
- Generate PDF summaries per section: `playwright-cli pdf --filename=./output/seo-report.pdf`

### In Claude Code

```
> Run an SEO audit on https://mysite.com. Check the home page, about
  page, and blog listing page. For each page, extract the title tag,
  meta description, heading structure (h1/h2/h3), image alt texts,
  and canonical URL. Report any issues like missing meta descriptions
  or multiple h1 tags. Save to ./output/seo-audit.md
```

### Variations

- Check page speed by extracting `performance.getEntriesByType('navigation')[0].loadEventEnd`
  for each page
- Add structured data validation by checking `structuredDataTypes` against expected types for
  each page category (Product, Article, FAQPage, etc.)

---

## Workflow 23: Email Template Preview Testing

### What

Load HTML email templates in the browser, screenshot them at multiple viewport widths to simulate
different email clients, verify they render correctly, and generate a preview gallery for design
review.

### Why

Email clients are the most fragmented rendering environments in existence. What looks perfect in
Gmail desktop looks broken in Outlook and invisible in Apple Mail dark mode. Browser-based preview
testing catches the most obvious layout failures before sending to real inboxes.

### Prerequisites

- HTML email template files (or a URL that renders email templates)
- A local file server if templates are local files, or use `data:` URLs

### How

```bash
#!/bin/bash
# scripts/test-email-templates.sh

TEMPLATE_DIR="${1:?Usage: $0 <template-dir>}"
OUT="./output/email-previews"
mkdir -p "$OUT"

# Email client viewport simulations
declare -A CLIENT_VIEWPORTS
CLIENT_VIEWPORTS["gmail-web"]="1200 900"
CLIENT_VIEWPORTS["outlook-web"]="980 800"
CLIENT_VIEWPORTS["mobile-gmail"]="375 812"
CLIENT_VIEWPORTS["mobile-apple"]="390 844"
CLIENT_VIEWPORTS["tablet"]="768 1024"

for template_file in "$TEMPLATE_DIR"/*.html; do
  template_name=$(basename "$template_file" .html)
  echo "Testing template: $template_name"
  template_dir="$OUT/$template_name"
  mkdir -p "$template_dir"

  # Encode the file as a data URL
  ENCODED=$(python3 -c "
import base64, sys
with open(sys.argv[1], 'rb') as f:
    data = f.read()
encoded = base64.b64encode(data).decode()
print('data:text/html;base64,' + encoded)
" "$template_file")

  playwright-cli open "$ENCODED"

  for client in "${!CLIENT_VIEWPORTS[@]}"; do
    IFS=' ' read -r width height <<< "${CLIENT_VIEWPORTS[$client]}"
    playwright-cli resize "$width" "$height"
    playwright-cli screenshot --filename="$template_dir/$client.png"
    echo "  $client (${width}x${height}): done"
  done

  # Dark mode preview
  playwright-cli run-code "async page => await page.emulateMedia({ colorScheme: 'dark' })"
  playwright-cli resize 1200 900
  playwright-cli screenshot --filename="$template_dir/dark-mode.png"
  echo "  dark-mode: done"

  # Check for common email client issues
  ISSUES=$(playwright-cli run-code "async page => {
    const issues = [];

    // Check for non-inline styles (unsupported in many clients)
    const stylesheets = document.querySelectorAll('link[rel=\"stylesheet\"]');
    if (stylesheets.length > 0) {
      issues.push('External stylesheet detected (' + stylesheets.length + ') — inline styles recommended for email');
    }

    // Check for forms (not supported in most email clients)
    const forms = document.querySelectorAll('form');
    if (forms.length > 0) {
      issues.push('Form element detected — not supported in most email clients');
    }

    // Check for scripts
    const scripts = document.querySelectorAll('script');
    if (scripts.length > 0) {
      issues.push('Script tag detected — stripped by email clients');
    }

    // Check total image count and alt attributes
    const imgs = document.querySelectorAll('img');
    const noAlt = Array.from(imgs).filter(img => !img.alt);
    if (noAlt.length > 0) {
      issues.push(noAlt.length + ' images missing alt text — shown when images blocked');
    }

    // Check table-based layout (recommended for compatibility)
    const tables = document.querySelectorAll('table');
    const divLayout = document.querySelectorAll('div[class*=\"column\"], div[class*=\"row\"], div[class*=\"grid\"]');
    if (divLayout.length > 0 && tables.length === 0) {
      issues.push('CSS grid/flexbox layout detected — use table-based layout for Outlook compatibility');
    }

    return issues.length > 0 ? issues.join('\\n') : 'No issues detected';
  }")
  echo "  Compatibility check: $ISSUES"

  # Generate PDF version (for print preview simulation)
  playwright-cli run-code "async page => await page.emulateMedia({ media: 'print', colorScheme: 'light' })"
  playwright-cli pdf --filename="$template_dir/print-preview.pdf"

  playwright-cli close
  echo "  Template complete: $template_dir"
  echo ""
done

echo "Email template testing complete. Previews in $OUT"
```

**Test a template served from a local dev server**

```bash
# If your email templates are served from a preview endpoint:
playwright-cli open http://localhost:3000/emails/welcome-email

playwright-cli resize 600 900    # Email standard width
playwright-cli screenshot --filename=./output/email-desktop.png

playwright-cli resize 375 812    # Mobile
playwright-cli screenshot --filename=./output/email-mobile.png

playwright-cli run-code "async page => await page.emulateMedia({ colorScheme: 'dark' })"
playwright-cli screenshot --filename=./output/email-dark.png

playwright-cli close
```

### Example Output

```
Testing template: welcome-email
  gmail-web (1200x900): done
  outlook-web (980x800): done
  mobile-gmail (375x812): done
  mobile-apple (390x844): done
  tablet (768x1024): done
  dark-mode: done
  Compatibility check: External stylesheet detected (1) — inline styles recommended for email
  Template complete: ./output/email-previews/welcome-email

Testing template: password-reset
  ...
  Compatibility check: No issues detected
```

### Integration Tips

- Add email template preview generation to your design system's component story for every email
  template component
- Run this as a PR check whenever files in the `email-templates/` directory are modified
- Upload the screenshot gallery to a Notion page or Figma frame for designer review

### In Claude Code

```
> Open the email template preview at https://app.example.com/email-preview.
  Screenshot the welcome email, password reset email, and invoice email
  templates at both 600px wide (desktop email) and 375px wide (mobile).
  Save all screenshots to ./output/email-previews/
```

### Variations

- Simulate blocked images by routing all image URLs to 204: `playwright-cli route "**/*.{png,jpg,gif,webp}" --status=204` to verify alt text displays correctly
- Test with system font fallbacks by injecting CSS that removes web fonts before screenshotting

---

## Workflow 24: Third-Party Widget Integration Testing

### What

Verify that third-party embeds and widgets — live chat, analytics pixels, embedded maps, payment
forms, social widgets — load correctly, do not block page rendering, and do not introduce console
errors.

### Why

Third-party scripts are a major source of production incidents that bypass all internal testing.
A chat widget update from a vendor can break your entire page. A consent management platform
misconfiguration can silently block all analytics. Automated third-party widget testing catches
these issues before users do.

### Prerequisites

- A list of third-party widgets your site uses
- Understanding of what each widget should render

### How

```bash
#!/bin/bash
# scripts/test-third-party-widgets.sh

SITE="https://app.example.com"
OUT="./output/widget-tests"
mkdir -p "$OUT"

playwright-cli open "$SITE"

echo "=== Third-Party Widget Integration Tests ==="

# --- Test 1: Analytics pixel loads ---
echo ""
echo "Test 1: Analytics pixels"
playwright-cli goto "$SITE"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

ANALYTICS=$(playwright-cli run-code "async page => {
  const requests = [];
  page.on('request', req => {
    const url = req.url();
    if (url.includes('analytics') || url.includes('gtm') || url.includes('ga.js') || url.includes('gtag')) {
      requests.push(url.slice(0, 80));
    }
  });
  await page.reload();
  await page.waitForLoadState('networkidle');
  return JSON.stringify({ analyticsRequests: requests.slice(0, 5) });
}")
echo "  Analytics: $ANALYTICS"

# --- Test 2: Chat widget ---
echo ""
echo "Test 2: Chat widget"
playwright-cli goto "$SITE"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli run-code "async page => {
  // Wait for chat widget to initialize (common selectors)
  await page.waitForSelector(
    '[id*=\"intercom\"], [id*=\"hubspot\"], [class*=\"chat-widget\"], [id*=\"crisp\"]',
    { timeout: 10000 }
  ).catch(() => null);
}"

CHAT=$(playwright-cli run-code "async page => {
  const selectors = [
    '#intercom-container', '#hubspot-messages-iframe-container',
    '.crisp-client', '[id*=\"chat\"]', '[class*=\"chat-widget\"]'
  ];
  for (const sel of selectors) {
    const el = document.querySelector(sel);
    if (el) {
      const visible = el.offsetHeight > 0 && el.offsetWidth > 0;
      return { found: sel, visible };
    }
  }
  return { found: null, visible: false };
}")
echo "  Chat widget: $CHAT"

playwright-cli screenshot --filename="$OUT/01-chat-widget.png"

# --- Test 3: Embedded map ---
echo ""
echo "Test 3: Embedded maps (contact page)"
playwright-cli goto "$SITE/contact"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

MAP=$(playwright-cli run-code "async page => {
  const iframe = document.querySelector('iframe[src*=\"maps.google\"], iframe[src*=\"maps.apple\"], iframe[src*=\"openstreetmap\"]');
  if (!iframe) return { found: false };

  const rect = iframe.getBoundingClientRect();
  return {
    found: true,
    src: iframe.src.slice(0, 60),
    width: rect.width,
    height: rect.height
  };
}")
echo "  Map: $MAP"
playwright-cli screenshot --filename="$OUT/03-map-widget.png"

# --- Test 4: Check for widget-related console errors ---
echo ""
echo "Test 4: Console errors from third-party scripts"
playwright-cli goto "$SITE"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli console error

# --- Test 5: Performance impact of third-party scripts ---
echo ""
echo "Test 5: Third-party script performance impact"
THIRD_PARTY=$(playwright-cli run-code "async page => {
  const origin = new URL(page.url()).origin;
  const resources = performance.getEntriesByType('resource');
  const thirdParty = resources.filter(r => !r.name.startsWith(origin));

  const byDomain = {};
  for (const r of thirdParty) {
    try {
      const domain = new URL(r.name).hostname;
      if (!byDomain[domain]) byDomain[domain] = { count: 0, totalDuration: 0, totalSize: 0 };
      byDomain[domain].count++;
      byDomain[domain].totalDuration += r.duration;
      byDomain[domain].totalSize += (r.transferSize || 0);
    } catch {}
  }

  return JSON.stringify(
    Object.entries(byDomain)
      .map(([domain, stats]) => ({
        domain,
        requests: stats.count,
        totalMs: Math.round(stats.totalDuration),
        totalKb: Math.round(stats.totalSize / 1024)
      }))
      .sort((a, b) => b.totalMs - a.totalMs)
      .slice(0, 10),
    null, 2
  );
}")
echo "  Third-party performance: $THIRD_PARTY"

# --- Test 6: Widget loads with cookie consent declined ---
echo ""
echo "Test 6: Widgets with consent rejected"
playwright-cli cookie-clear
playwright-cli goto "$SITE"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli snapshot
# Reject consent (adjust ref)
playwright-cli click e21
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

REJECTED_WIDGETS=$(playwright-cli run-code "async page => {
  const allRequests = [];
  // Check which third-party domains still loaded despite rejection
  const resources = performance.getEntriesByType('resource');
  const thirdParty = resources
    .filter(r => !r.name.startsWith(window.location.origin))
    .map(r => { try { return new URL(r.name).hostname; } catch { return null; } })
    .filter(Boolean);
  return JSON.stringify([...new Set(thirdParty)].slice(0, 10));
}")
echo "  Third-party domains after consent rejection: $REJECTED_WIDGETS"
playwright-cli screenshot --filename="$OUT/06-consent-rejected.png"

playwright-cli close
echo ""
echo "Widget tests complete. Results in $OUT"
```

### Example Output

```
=== Third-Party Widget Integration Tests ===

Test 1: Analytics pixels
  Analytics: {"analyticsRequests":["https://www.googletagmanager.com/gtm.js","https://www.google-analytics.com/analytics.js"]}

Test 2: Chat widget
  Chat widget: {"found":"#intercom-container","visible":true}

Test 3: Embedded maps
  Map: {"found":true,"src":"https://maps.google.com/maps?...","width":600,"height":400}

Test 4: Console errors from third-party scripts
  [none]

Test 5: Third-party script performance impact
  [{"domain":"cdn.intercom.io","requests":4,"totalMs":847,"totalKb":312},...]

Test 6: Widgets with consent rejected
  Third-party domains after consent rejection: ["fonts.googleapis.com"]
```

### Integration Tips

- Run widget tests against both production and staging to catch vendor CDN issues
- If a widget fails to load, check `playwright-cli network` to see if its script was blocked,
  throttled, or returned an error status
- Use `playwright-cli route "**/intercom.io/**" --status=503` to simulate a vendor outage and
  verify your page degrades gracefully

### In Claude Code

```
> Test the third-party chat widget on https://mysite.com. Verify it
  loads, click to open it, type a test message, and screenshot the
  interaction. Also test what happens when the widget script is blocked
  (mock a network failure for the widget URL).
```

### Variations

- Test that widgets initialize correctly in Single Page App navigation by checking widget state
  after a client-side route change: `playwright-cli click e10` then `playwright-cli run-code "async page => document.querySelector('#intercom-container')?.offsetHeight"`

---

## Workflow 25: Automated Onboarding Flow Validation

### What

Walk through every step of a multi-step onboarding wizard, verify that each step completes
correctly (progress indicators advance, form data persists, steps can be navigated back), and
confirm the user lands on the expected page after completion.

### Why

Onboarding is the highest-leverage point in the user lifecycle. If onboarding breaks — even for a
subset of users based on their input choices — new users churn before experiencing any value.
Onboarding flows also tend to be among the most complex multi-step interactions, making them
error-prone after changes.

### Prerequisites

- A test account that has not completed onboarding (or a way to reset onboarding state)
- Auth state for a fresh user

### How

```bash
#!/bin/bash
# scripts/validate-onboarding.sh

SITE="https://app.example.com"
OUT="./output/onboarding-validation"
mkdir -p "$OUT"

# Helper: assert we are on expected URL
assert_url() {
  local expected_pattern="$1"
  local step_name="$2"

  CURRENT_URL=$(playwright-cli run-code "async page => page.url()")
  if echo "$CURRENT_URL" | grep -q "$expected_pattern"; then
    echo "  PASS: $step_name — on $CURRENT_URL"
  else
    echo "  FAIL: $step_name — expected URL matching '$expected_pattern', got '$CURRENT_URL'"
    playwright-cli screenshot --filename="$OUT/FAIL-$step_name.png"
    playwright-cli close
    exit 1
  fi
}

echo "=== Onboarding Flow Validation ==="

# Reset onboarding state
playwright-cli open "$SITE"
playwright-cli state-load ./auth/fresh-user.json

# Use dev endpoint to reset onboarding for this test user
playwright-cli goto "$SITE/dev/reset-onboarding"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

playwright-cli goto "$SITE/dashboard"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

# Should be redirected to onboarding
assert_url "onboarding" "redirect-to-onboarding"
playwright-cli screenshot --filename="$OUT/01-onboarding-start.png"

echo ""
echo "--- Step 1: Account Information ---"
playwright-cli snapshot
playwright-cli fill e1 "QA Test User"
playwright-cli fill e2 "QA Solutions Inc"
playwright-cli select e3 "51-200"   # Company size dropdown
playwright-cli screenshot --filename="$OUT/02-step1-filled.png"

playwright-cli click e10   # Next
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
assert_url "onboarding/step-2\|onboarding.*2\|onboarding/goals" "step-1-complete"
playwright-cli screenshot --filename="$OUT/03-step2.png"

echo ""
echo "--- Step 2: Goals / Use Case ---"
playwright-cli snapshot
playwright-cli check e5   # "Testing" use case checkbox
playwright-cli check e6   # "Automation" use case checkbox
playwright-cli screenshot --filename="$OUT/04-step2-filled.png"

playwright-cli click e10   # Next
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
assert_url "onboarding/step-3\|onboarding.*3\|onboarding/invite" "step-2-complete"
playwright-cli screenshot --filename="$OUT/05-step3.png"

echo ""
echo "--- Step 3: Team Invitations (skip) ---"
playwright-cli snapshot
playwright-cli click e15   # "Skip for now" link
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
assert_url "onboarding/step-4\|onboarding.*4\|onboarding/setup" "step-3-skipped"
playwright-cli screenshot --filename="$OUT/06-step4.png"

echo ""
echo "--- Step 4: Setup / Configuration ---"
playwright-cli snapshot
playwright-cli fill e2 "My First Project"
playwright-cli screenshot --filename="$OUT/07-step4-filled.png"

playwright-cli click e10   # Finish / Complete
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
assert_url "dashboard" "onboarding-complete"
playwright-cli screenshot --filename="$OUT/08-dashboard-post-onboarding.png"

echo ""
echo "--- Verify onboarding not shown again ---"
playwright-cli reload
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
assert_url "dashboard" "no-onboarding-repeat"

echo ""
echo "--- Verify data persisted ---"
playwright-cli goto "$SITE/settings/profile"
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"

NAME_VALUE=$(playwright-cli run-code "async page => {
  const nameInput = document.querySelector('input[name=\"name\"], input[placeholder*=\"name\" i]');
  return nameInput?.value || 'not found';
}")
echo "  Saved name: $NAME_VALUE"

if echo "$NAME_VALUE" | grep -q "QA Test User"; then
  echo "  PASS: Name persisted correctly"
else
  echo "  FAIL: Name not persisted (got: $NAME_VALUE)"
  playwright-cli screenshot --filename="$OUT/FAIL-name-not-persisted.png"
fi

playwright-cli close
echo ""
echo "=== Onboarding validation complete ==="
echo "Screenshots: $OUT"
```

**Back-navigation test**

```bash
#!/bin/bash
# scripts/test-onboarding-back-navigation.sh

SITE="https://app.example.com"
OUT="./output/onboarding-back-nav"
mkdir -p "$OUT"

playwright-cli open "$SITE"
playwright-cli state-load ./auth/fresh-user.json
playwright-cli goto "$SITE/dev/reset-onboarding"
playwright-cli goto "$SITE/onboarding"

# Complete step 1
playwright-cli snapshot
playwright-cli fill e1 "Test Name"
playwright-cli fill e2 "Test Company"
playwright-cli click e10   # Next

playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/01-on-step2.png"

# Go back
playwright-cli click e20   # Back button
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename="$OUT/02-back-to-step1.png"

# Verify data was preserved
NAME_PRESERVED=$(playwright-cli run-code "async page => {
  const input = document.querySelector('input[name=\"name\"]');
  return input?.value || 'empty';
}")
echo "Name after back: $NAME_PRESERVED"

if echo "$NAME_PRESERVED" | grep -q "Test Name"; then
  echo "PASS: Form data preserved through back navigation"
else
  echo "FAIL: Form data lost on back navigation"
fi

playwright-cli close
```

### Example Output

```
=== Onboarding Flow Validation ===
  PASS: redirect-to-onboarding — on https://app.example.com/onboarding/start

--- Step 1: Account Information ---
  PASS: step-1-complete — on https://app.example.com/onboarding/step-2

--- Step 2: Goals / Use Case ---
  PASS: step-2-complete — on https://app.example.com/onboarding/step-3

--- Step 3: Team Invitations (skip) ---
  PASS: step-3-skipped — on https://app.example.com/onboarding/step-4

--- Step 4: Setup / Configuration ---
  PASS: onboarding-complete — on https://app.example.com/dashboard

--- Verify onboarding not shown again ---
  PASS: no-onboarding-repeat — on https://app.example.com/dashboard

--- Verify data persisted ---
  Saved name: QA Test User
  PASS: Name persisted correctly

=== Onboarding validation complete ===
```

### Integration Tips

- Run onboarding validation on every PR that touches onboarding-related files — it is one of the
  easiest flows to accidentally break with a state management change
- Test the onboarding flow with `playwright-cli video-start` before the first step and save the
  recording — it makes an excellent internal demo of the onboarding experience
- Parameterize the test for different user types (individual, team, enterprise) by loading
  different auth states and selecting different options in Step 2

### In Claude Code

```
> Walk through the onboarding flow at https://app.example.com/onboard.
  Complete each step (profile setup, team creation, first project),
  screenshot every step, and verify the progress indicator advances
  correctly. Report any steps where the UI breaks or gets stuck.
```

### Variations

- Use `playwright-cli -s=mobile open "$SITE" --browser=webkit` and repeat the test at mobile
  viewport to validate the mobile onboarding experience
- Add a `playwright-cli console error` call after each step to catch any JavaScript errors thrown
  during step transitions

---

## Configuration Reference

### Standard project config (`playwright-cli.json`)

```json
{
  "browser": {
    "browserName": "chromium",
    "contextOptions": {
      "viewport": { "width": 1440, "height": 900 }
    }
  },
  "outputDir": ".playwright-cli",
  "outputMode": "stdout",
  "timeouts": {
    "action": 10000,
    "navigation": 60000
  },
  "console": {
    "level": "warning"
  }
}
```

### CI config (`playwright-cli.ci.json`)

```json
{
  "browser": {
    "browserName": "chromium",
    "isolated": true,
    "launchOptions": {
      "headless": true
    },
    "contextOptions": {
      "viewport": { "width": 1440, "height": 900 }
    }
  },
  "outputDir": "./artifacts",
  "outputMode": "file",
  "timeouts": {
    "action": 15000,
    "navigation": 60000
  }
}
```

### Blocked third-party origins config

```json
{
  "network": {
    "blockedOrigins": [
      "https://www.google-analytics.com",
      "https://www.googletagmanager.com",
      "https://connect.facebook.net",
      "https://cdn.segment.com"
    ]
  }
}
```

---

## Common Patterns Quick Reference

### Wait for page to settle before screenshot

```bash
playwright-cli run-code "async page => await page.waitForLoadState('networkidle')"
playwright-cli screenshot --filename=output.png
```

### Load auth and navigate in two commands

```bash
playwright-cli state-load ./auth/auth.json
playwright-cli goto https://app.example.com/dashboard
```

### Block images for faster test runs

```bash
playwright-cli route "**/*.{png,jpg,jpeg,gif,webp,svg}" --status=204
playwright-cli route "**/*.{woff,woff2,ttf}" --status=204
```

### Get current page URL

```bash
playwright-cli run-code "async page => page.url()"
```

### Wait for specific element before proceeding

```bash
playwright-cli run-code "async page => await page.waitForSelector('.dashboard-loaded', { timeout: 10000 })"
```

### Extract text from an element

```bash
playwright-cli eval "el => el.textContent" e5
```

### Set application state directly via localStorage

```bash
playwright-cli localstorage-set "featureFlag_newUI" "true"
playwright-cli reload
```

### Run parallel sessions and clean up

```bash
playwright-cli -s=session-a open https://app.example.com &
playwright-cli -s=session-b open https://app.example.com &
wait
# ... do work ...
playwright-cli close-all
```

### Capture network and console for debugging

```bash
playwright-cli network
playwright-cli console error
```

---

## Security Checklist

Before running any workflow:

- Never commit `auth.json` or any `*.json` state files to version control
- Add these patterns to `.gitignore`:
  ```
  auth/
  *.auth.json
  *.storage-state.json
  .playwright-cli/
  ```
- Store credentials in environment variables or CI secrets, never in scripts
- Use `isolated: true` in production automation config to prevent state leakage between sessions
- Delete auth state files when automation completes in sensitive environments:
  ```bash
  trap 'playwright-cli close-all; rm -f ./auth/auth.json' EXIT
  ```
- Review `playwright-cli route-list` before each test to confirm no unintended mocks are active

---

## Further Reading

- [playwright-cli README](../README.md)
- [Skills system documentation](../skills/playwright-cli/SKILL.md)
- [Request mocking reference](../skills/playwright-cli/references/request-mocking.md)
- [Running custom Playwright code](../skills/playwright-cli/references/running-code.md)
- [Session management](../skills/playwright-cli/references/session-management.md)
- [Storage state](../skills/playwright-cli/references/storage-state.md)
- [Test generation](../skills/playwright-cli/references/test-generation.md)
- [Tracing](../skills/playwright-cli/references/tracing.md)
- [Video recording](../skills/playwright-cli/references/video-recording.md)
- [Playwright documentation](https://playwright.dev)
