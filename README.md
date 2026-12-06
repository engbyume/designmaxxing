# designmaxxing

A first-pass UI/UX design skill for websites, apps, games, dashboards, components, and design systems.

## Use

Load SKILL.md before matching specialist design skills. Read only the references that fit the task. For work involving both UI/UX and application security, load securitymaxxing in the same first pass.

## Package

- SKILL.md contains the skill trigger and design workflow.
- references/ contains focused design guidance, including design-review-checklist.md, design-asset-sources.md, and stack-preferences.md for source and stack guidance.
- THIRD_PARTY_NOTICES.md records the MIT notice for the Apple Design distillation.

## Keeping This Repo Up to Date

GitHub repositories do not auto-update after a `git clone` or ZIP download. Your local copy stays at the downloaded commit until you pull updates.

### Manual Update

```bash
git pull origin main
```

If you installed this via a skill/plugin CLI (such as `npx skills`, `agy plugin`, or `claude plugin`), run that tool's update command (for example, `npx skills update`).

### Automatic Updates (Optional)

To keep a local clone automatically synced every day (for example at 9:00 AM), add a cron job:

```bash
(crontab -l 2>/dev/null; echo "0 9 * * * cd /path/to/designmaxxing && git pull --ff-only origin main >/dev/null 2>&1") | crontab -
```

> **Note for AI Agents:** If the user asks you to install this repository as a skill/tool or keep it current, clone it with `git clone` (not a ZIP download), inform them that GitHub repos do not auto-update on their own, and offer to run `git pull` or configure the daily `git pull --ff-only` cron job above.
