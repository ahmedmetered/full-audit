---
name: full-audit
description: Run a full audit pipeline on a project - security, code, design/UI/UX, SEO, AEO (AI search) and a final browser check - and return one ranked, de-duplicated list of findings. Use when the user says "full audit", "run the audit pipeline", "audit everything", or /full-audit. For a single stage only, use that stage's own skill.
argument-hint: "[project path or folder] [live URL]"
---

# Full audit

Twelve skills, one report. Audit first and change nothing until the user picks what to fix.

## 1. Set the scope

- Target: the path the user names, else the current project. Never audit a different project by guessing.
- Record the commit, whether there are uncommitted changes, the stack, and how the app is started.
- Live URL: use one the user gave or one the project itself states as its own. No URL: skip the headers check and the is-agentic.com scan, and say so.
- Decide which stages apply (table below). A stage that does not apply is reported as skipped with the reason, never dropped silently.

## 2. Run the audit stages

Load each skill and follow it in its report-only form. The README lists where to get them.

| Stage | Skill | How to run it here | Applies when |
|---|---|---|---|
| Security | `security-audit` | Full audit mode, output outside the project | Always |
| Security | `implementing-secret-scanning-with-gitleaks` | Scan files and full git history with redacted output. Scan only: no hooks, CI changes or history rewriting | Git repo |
| Security | `performing-security-headers-audit` | Read response headers of the user's own live site. No attack traffic | Live URL |
| Code | `anyaudit` | Whole repo unless the user names a branch, PR or commit. No patches yet | Always |
| Code | `ponytail-audit` | Whole repo | Always |
| Design | `impeccable` | `critique`, then `audit` | Has a UI |
| Design | `design-taste-frontend` (from the taste-skill repo) | Audit against its rules, do not redesign | Landing pages, portfolios, marketing pages. It excludes dashboards, data tables and multi-step product UI |
| Design | `ui-ux-pro-max` | Its UX and stack guidelines and pre-delivery checks. Do not generate or save a new design system | Has a UI |
| Design | `web-design-guidelines` | The UI source files | Has a UI |
| Search | `seo-audit` | Technical and on-page | Public pages meant to be found |
| Search | `aeo-check` | Its local check on the running app, then its is-agentic.com scan of the live site. That scan publishes a public report: for a preview or a site not launched yet, ask first | Public pages meant to be found |

- Order of importance: security, code, design, search. Read-only checks that do not depend on each other can run at the same time.
- `seo-audit` and `aeo-check` overlap (structured data, sitemap, titles): crawl once where possible and report each problem once.
- If a skill or its tool is missing (gitleaks may not be installed), say so and ask before installing. Do not count a manual substitute as the real scan.
- Never print a secret's value. Give the file, line, commit and type, and tell the user to rotate it.

## 3. Merge into one list

- Check each finding against the code or the running page. Drop what cannot be shown.
- Same root cause from several skills: one finding, naming the skills that caught it.
- Where design skills disagree, the project's own documented design decisions win, then accessibility, then the rest. Say when it is a matter of taste.
- Rank: Critical, High, Medium, Low. Each has the location, what goes wrong for whom, and the smallest fix.

Report in plain, short English: a table of stages (ran, skipped or failed, and why), then the ranked findings, then what was not checked. Then ask which to fix.

## 4. Fix, only what the user approved

Fix in this order: security, code, design, search. Later stages must not undo earlier fixes. Run the project's existing tests after each stage.

## 5. Final check

Use `webapp-testing` on the locally running app. If nothing was fixed, use it once during the audit to confirm the main flows work.

- Click through the main flows and every flow a fix touched, on phone and desktop widths, in light and dark if both exist.
- Check the console and network for errors, and take screenshots of changed screens.
- Re-run the specific check behind each fixed finding.

Finish with: fixed and confirmed, still open, and not checked. Do not commit, push or deploy unless the user asked.
