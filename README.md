# Microsoft Cowork Skills

This repo is here to share Cowork skills that I've created and that I think can be useful for others.

## Skills

| Skill | What it does |
|---|---|
| [Find available time slots](skills/find-available-time-slots/) | Lists the time slots when everyone on a list of people is free in Outlook, across time zones and lunch hours. |
| [CRM pipeline vs. email & calendar](skills/crm-pipeline-vs-email-calendar/) | Compares your Dynamics 365 leads and opportunities with your email and calendar, and emails you a weekly report of deals missing in CRM, unrealistic close dates and clients you haven't been in touch with. Includes a built-in setup guide. |
## How the repo is organised

Each skill has its own folder with a README (what it does, screenshot, setup) and the skill file itself:

```
skills/
  <skill-name>/
    README.md        ← start here: what it does, requirements, how to install
    <skill file>.md  ← the skill itself
    images/          ← screenshots and examples (optional)
```

Folder names use lowercase-with-hyphens and match the skill's `name`.

## Installing a skill

Open the skill's folder and follow its README. In short: download the skill file, upload it to a
Microsoft 365 Copilot Cowork chat and ask Copilot to install (or set up) the skill. Copilot saves it among
your personal skills as `<skill-name>/SKILL.md`, which is the name Cowork needs to recognise a skill.

## License

MIT – see [LICENSE](LICENSE).
