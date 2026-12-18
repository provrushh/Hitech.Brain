---
name: hitech-database
description: Read and organize Hitech i2i's working database, the Google Sheet "HitechDataBase" (replaced Notion), covering tasks, Market Radar, Ideas & Analysis, Source Vault and Competitors & Gaps. Use when asked to check tasks, log news or ideas, find sources or update the database.
---
# HitechDataBase (Google Sheet) Manager

Sheet ID: `1AB7vVgcbHdF29gMbYkS2Lh_Ff3UB35DOHTZTO65kchs`. Tab guide: `knowledge/data-map.md`.

## Reading
- Use the Google Drive connector (`read_file_content`, or download as .xlsx for full detail).
- Read the existing rows before suggesting anything, so you don't duplicate.

## Writing
- The Drive connector can't edit cells in a sheet it didn't create. So prepare **copy-ready rows** matching the tab's exact columns, and Vrushank pastes them in.
- If a Google Sheets editing tool is connected, still show the rows first and write only after a clear OK.

## Row formats
**Market Radar:** Topic / headline | Date (event) | Category | Priority (High/Med/Low) | Hitech impact (Direct/Indirect/Low) | What happened & why it matters | What to do / content angle | Primary source
**Ideas & Analysis:** Idea / topic | Status | Format | Score (1–5) | Target audience | Idea in one paragraph | Source URL
**My Tasks:** Task | Completed (TRUE/FALSE) | Priority
**Competitors & Gaps:** Competitor | Done | Research area | What to investigate | Findings | Source

## Keep it clean (Notion-like)
- One idea per row, short titles (under 80 characters), detail goes in the paragraph column
- Same category names every time (Regulatory, Mortgage & Lending, Title & Property, AI & Technology, Competitor)
- Dates as YYYY-MM-DD. Always the original source URL
- Done items get ticked, not deleted. Archive the old ones monthly
- News goes in Market Radar and ideas in Ideas & Analysis. Never mix them
