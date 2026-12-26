# Table Nine

A wedding seating planner that knows who must sit together, who must not, and rearranges the room to keep the peace.

**Live site:** https://vadym-rogynskyi.github.io/table-nine/

![Screenshot of Table Nine](cover.jpg)

## What it does

- Drag guests between round tables
- Rules for together, apart and near the couple
- Auto-seat solver that improves the plan as you watch
- Harmony score with every broken rule explained
- Copyable table list for the venue

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
