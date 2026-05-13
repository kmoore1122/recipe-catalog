# Instagram Recipe Catalog

A single-file HTML tool for turning your Instagram saved recipe posts into a browsable, plannable, shoppable catalog.

Built as part of a practical AI workflow: export your Instagram data, upload it to Claude, get a structured spreadsheet, load it into this tool. The full write-up is [on LinkedIn](https://www.linkedin.com/posts/kristin-moore-mba-pmp_ai-productthinking-automation-share-7460299094528376832-it29?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAangN4BmTmkXRcRLYAFDnSbORFk53vR07U).

---

## What it does

**Browse** — Filter your saved recipes by status, category, cuisine, or protein. Search across names, ingredients, and instructions. Click any card to read the full recipe.

**My Week** — Select recipes you want to make and pin them to a weekly planner.

**Grocery List** — Auto-generates a shopping list from your planned recipes, broken out by dish. Check off items as you shop, or copy the whole list to your clipboard.

**Manage** — Add recipes manually, import from an Instagram data export or a catalog JSON file, export your catalog for backup or sharing, and edit or delete any existing recipe.

---

## How to use it

Download `recipe-catalog-tool.html` and open it in any browser. No install, no server, no dependencies.

Your edits (new recipes, changes, planner selections) persist in your browser's localStorage, so they survive page refreshes as long as you're using the same browser.

---

## Importing your own Instagram recipes

1. Go to Instagram → Settings → Your Activity → Download your information
2. Request a JSON export (not HTML)
3. Wait for the download link (usually arrives within 24 hours)
4. Unzip the export and find `saved_collections.json`
5. In the tool, go to **Manage → Import from Instagram export** and upload that file
6. Choose which collections to pull in — only new posts (matched by URL) are added, duplicates are skipped
7. Imported posts come in as "Needs review" so you can fill in missing details

The honest caveat: Instagram captions vary a lot. Some posts have full recipes. Some have ingredient lists without measurements. Some are gated behind a DM request or a link in bio. The Status field (Complete / Needs review / Link only) is how this tool handles that reality instead of pretending everything worked.

---

## Seeded data

The tool ships with 50 example recipes from Kmo's actual Instagram saved folder, produced by uploading an Instagram data export to Claude and asking it to structure the captions into a spreadsheet. 17 are complete recipes ready to cook from. 10 have partial info. 24 are link-only.

To start fresh with your own data: open the file, go to Manage, import your export, then delete the seed recipes you don't want.

---

## Technical notes

- Single HTML file, all CSS and JS inline
- No framework, no build step, no external dependencies
- Data persists in `localStorage` under the key `recipe_catalog_v1`
- To hard-reset to the seed data: open browser devtools → Application → Local Storage → delete the `recipe_catalog_v1` key and refresh

---

## Background

This started as a personal productivity problem: two years of saved Instagram recipes, zero of them findable when actually needed for dinner.

The workflow that produced the seed data: Instagram data export → Claude parses 51 post captions → structured spreadsheet with status flags → this tool. The interesting part wasn't the recipes. It was watching a fuzzy personal task surface the same patterns that come up in product and design work: scoping before doing, honest status flags over clean-looking output, and the fact that AI handles execution while humans handle judgment.

More on that in the [LinkedIn article](https://www.linkedin.com/posts/kristin-moore-mba-pmp_ai-productthinking-automation-share-7460299094528376832-it29?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAangN4BmTmkXRcRLYAFDnSbORFk53vR07U).
