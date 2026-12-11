# Changelog

## 2026-12-11: Compact Packages

- Added a compact package of each skill for AI assistants that limit how many files a skill can have: `products/bi-for-intune/compact/endpoint-operations-analyst-compact.zip` and `products/bi-for-defender/compact/security-operations-analyst-compact.zip`. Each is one ZIP file with `SKILL.md` at the root and fewer than 20 files.
- The compact packages run the same briefings and quick questions as the full skills (Endpoint Operations Analyst 0.12.0-preview, Security Operations Analyst 0.2.0-preview). They don't include saved answers, executive presentations, or HTML reports.
- Both skills: the DAX query notes now say not to name a variable `id`, which is a reserved word in DAX.

## 2026-10-24: Quick Questions and Saved Answers

- **Endpoint Operations Analyst** 0.12.0-preview and **Security Operations Analyst** 0.2.0-preview answer short, single questions (for example "How many devices haven't checked in for 30 days?") with one query each, without running the full briefing.
- Answers are saved on your computer and reused for the same question until the semantic model refreshes. When the refresh time changes, saved answers for that model are discarded.
- Every answer states the data refresh time.

## 2026-10-24: Preview

- Added the **Endpoint Operations Analyst** skill for BI for Intune (version 0.11.0-preview).
- Added the **Security Operations Analyst** skill for BI for Defender (version 0.1.0-preview).
- Both skills can produce an executive PowerPoint presentation and a one-page interactive HTML report from a briefing.
