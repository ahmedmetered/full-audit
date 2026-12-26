# full-audit

One command that runs a whole audit from the AI agent you already have: security, code, design, SEO, AEO (AI search), then a check in a real browser.

It runs twelve existing skills in order, checks what they find, merges the duplicates and gives you one ranked list. It changes nothing until you choose what to fix.

## Install

```bash
npx skills add ahmedmetered/full-audit
```

Or copy `SKILL.md` into a `full-audit` folder inside your agent's skills folder.

This repo holds the pipeline only. Install the skills it runs from their own repos:

| Stage | Skill | From |
|---|---|---|
| Security | `security-audit` | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) |
| Security | `implementing-secret-scanning-with-gitleaks` | [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| Security | `performing-security-headers-audit` | [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| Code | `anyaudit` | [ahmedmetered/anyaudit](https://github.com/ahmedmetered/anyaudit) |
| Code | `ponytail-audit` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| Design | `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| Design | `design-taste-frontend` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| Design | `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| Design | `web-design-guidelines` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| Search | `seo-audit` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| Search | `aeo-check` | [ahmedmetered/aeo-check](https://github.com/ahmedmetered/aeo-check) |
| Final check | `webapp-testing` | [anthropics/skills](https://github.com/anthropics/skills) |

Secret scanning also needs [Gitleaks](https://github.com/gitleaks/gitleaks). A missing skill or tool is reported as not run, never passed off as clean.

## Use

- `/full-audit`
- "Run a full audit on this project, the live site is https://example.com"

Stages that don't fit are skipped, with the reason: no SEO or AEO on private tools, no landing-page design rules on dashboards, no headers check without a live site.

The AEO stage can also scan a live site with [is-agentic.com](https://is-agentic.com), which publishes a public report of it. For a preview or a site that has not launched, it asks first.

It is a heavy run. Use it before a launch or after a big change, and the single skills for daily work. Only audit projects and sites you own or have permission to test.

## Credits and license

MIT for this pipeline. The skills it runs belong to their authors, under their own licenses, and none of their content is copied here. Independent project, not affiliated with or endorsed by any of them.
