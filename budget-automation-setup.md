# Task: Automate my daily budget edits on itbudget.koton.com.tr

You are Claude Code running in VS Code on my own computer. I edit budgets every day at
**https://itbudget.koton.com.tr/budget/category-change** (an internal Koton app, reachable
only from the company network / VPN). Set up everything needed so that from now on I can
just type `/budget-update` and you do the daily work for me.

Work through the phases below in order. Ask me whenever you need input, and tell me
clearly what you did at the end of each phase.

---

## Ground rules (apply in every phase)

- **Never press Save / Submit / Approve / Confirm on the budget app without my explicit "OK" in chat**, after showing me exactly what will change. These are real company budgets.
- **Never store my password** in any file. I log in myself in the browser; you reuse that session.
- If something on the page looks different from what you expect (new field, error message, popup), **stop and ask me**. Don't guess.
- Keep every file inside this project folder.
- Ask me before installing anything globally.

---

## Phase 1: Browser access

1. Check whether you already have a browser tool:
   - Claude in Chrome tools (`mcp__claude-in-chrome__*`), or
   - Playwright MCP tools (`mcp__playwright__*`).
2. If you have neither, set up Playwright MCP for this project:
   ```
   claude mcp add playwright --scope project -- npx @playwright/mcp@latest
   ```
   Then tell me to restart Claude Code / reload the VS Code window so the tools load, and wait.
   (Requires Node.js. If `npx` is missing, tell me to install Node.js LTS from nodejs.org.)
3. Open https://itbudget.koton.com.tr/budget/category-change in the browser.
   - If it doesn't load, tell me to check my VPN or company network.
   - If a login page shows, tell me to log in myself in that browser window, and wait for me to say "done".

## Phase 2: Learn the page (read-only)

1. Take a snapshot of the page and describe it to me in a short list:
   - every input, dropdown, table and button,
   - what seems to be the flow (e.g. choose year → choose source category → target category → amount → save).
2. Ask me to confirm or correct the flow, and ask me:
   - Which fields I change every day.
   - Where the daily numbers come from (Excel file, email, I type them, …).
   - Whether there's an approve step after saving, and how I know a change succeeded.
3. **Optional, but faster and more reliable:** with my permission, watch the network requests while I do (or you do, after my OK) ONE real change. If the save is a simple API call (JSON POST), note the endpoint and payload shape (without any tokens or cookies) in `docs/budget-app-notes.md`. Tell me whether direct API calls look possible.

Write everything you learned to `docs/budget-app-notes.md`: page URL, field names, selectors and labels, the step-by-step flow, how success and errors show up, and screenshots if useful (`docs/screens/`).

## Phase 3: Input file

Create the daily input template based on my answers. By default, use `input/changes.csv`:

```csv
date,source_category,target_category,amount,note
2026-12-11,Example Category A,Example Category B,5000,example row - delete me
```

Adjust the columns to whatever the page actually needs. If I said my numbers come from Excel, read `.xlsx` instead (use Python + openpyxl, or ask me which I prefer).

## Phase 4: Create the skill

Create `.claude/skills/budget-update/SKILL.md` with:

- Frontmatter:
  ```
  ---
  name: budget-update
  description: Apply my daily budget category changes on itbudget.koton.com.tr from input/changes.csv. Use when I say /budget-update, "update budget", or "bütçe güncelle".
  ---
  ```
- Instructions for the daily run:
  1. Read the input file and validate it (categories exist, amounts are numbers, no duplicates). Show me a table of the planned changes.
  2. Open the page (check login; if logged out, ask me to log in).
  3. For each row: fill the form exactly like the flow in `docs/budget-app-notes.md`, **stop before Save**.
  4. Show me a summary of all filled changes and **wait for my "OK"**. Then save them one by one.
  5. After each save, check the success message or that the new value shows up. On any error, stop and report it.
  6. Write a log to `logs/YYYY-MM-DD.md`: what changed, before and after values, success or failure.
  7. Move the processed input to `input/done/YYYY-MM-DD-changes.csv`.
- A "Known pitfalls" section you fill in from what you learned in Phase 2 (slow-loading dropdowns, popups, Turkish characters in category names, number formats like `5.000,00` vs `5000`).

## Phase 5: Optional script for speed

If Phase 2 showed the flow is stable, also write `scripts/apply_changes.py` (Playwright for Python) or `scripts/apply-changes.ts` (Playwright for Node). It should:
- reuse a saved browser login state (`.auth/state.json`; I log in once by hand; add `.auth/` to `.gitignore`),
- have a `--dry-run` mode that fills everything but doesn't save (this is the default),
- only save with `--commit`.

Then update the skill so it runs the script in dry-run mode first, shows me the result, and runs `--commit` only after my OK. If something fails, it falls back to the browser tool.

## Phase 6: Test run

1. Put ONE small, real (or harmless) change in the input file. Ask me which.
2. Run `/budget-update` end to end in front of me.
3. Fix anything that broke, and update `docs/budget-app-notes.md` and the skill.
4. Finish with a short summary for me:
   - what files you created,
   - my daily routine (e.g. "fill `input/changes.csv` → type `/budget-update` → check the summary → say OK"),
   - anything I still need to do by hand.

---

## Final folder layout (expected)

```
budget-automation/
├── .claude/
│   └── skills/budget-update/SKILL.md
├── .mcp.json                 (Playwright MCP, if used)
├── docs/budget-app-notes.md
├── input/changes.csv
├── input/done/
├── logs/
├── scripts/                  (optional, Phase 5)
└── .gitignore                (.auth/, logs/ if I want)
```

Start with Phase 1 now.
