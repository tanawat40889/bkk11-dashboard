# BKK11 Dashboard: project context

- Purpose: read-only attendance dashboard for BKK11 สนทนาธรรม 4 ฝ่าย, รวมภาคกรุงเทพ 11. Public site, counts only.
- Stack: static HTML, CSS and vanilla JS on GitHub Pages. Data comes from a hosted database. No build step, no tests.
- Files:
  - `index.html`: markup and view logic (ภาค, เขต and ตำบล views, charts, tables, export).
  - `dash.js`: year and display order.
  - `tree.js`: area names.
  - `areas.js`: share-link codes.
  - `dash.css`: styles.
  - `db/`: table schema and a helper script. The owner's local copy may be ahead of this repo.
- Rules for changes:
  - Do not add secrets, member data, Drive or Sheet IDs, form links or contact details.
  - Do not change how data is read or who can write to it.
  - Push only when asked.
