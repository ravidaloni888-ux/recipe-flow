# Recipe Flow

Recipe Flow turns a recipe into a time-saving cooking plan. Instead of working through steps one by one, it shows which steps run at the same time (for example: make the custard while the dough chills).

## What's in this repo

| Folder | Contents |
|---|---|
| `app/index.html` | The web app: one self-contained HTML file (responsive, light and dark theme). |
| `design/` | The design screens (mobile and desktop) as Design canvas files: `canvas.json` plus one `.dc.html` per screen. |
| `data/recipe-ideas.json` | Six recipe ideas, one per category from [veggie-einhorn.de](https://veggie-einhorn.de/), each with a link to the original recipe. |

## Features

- Add a recipe from text, a photo, a PDF or a link
- Planner for one cook: active work never overlaps, hands-free steps (baking, chilling, simmering) run alongside
- Step list with check-off and progress, plus a swimlane flow chart ("your hands" vs. "runs by itself")
- Ingredients with estimated cost per serving, equipment with icons, calories per serving
- Recipe collection with search and sorting, total time saved
- Cooking assistant chat that knows the recipe and your current step
- Drawn dish illustrations, basil and tomato theme

## Live version

https://ravidaloni888-ux.github.io/recipe-flow/

## Running it

The app was built as a Claude artifact. Recipe analysis and the cooking assistant use Claude, and the collection is stored in the artifact's database.

Served as a normal web page (GitHub Pages, or `app/index.html` on any web server), the app still runs, but:

- recipes are only saved in that browser (localStorage)
- recipe analysis and the assistant are switched off, because they need Claude
- the recipe ideas are loaded from `data/recipe-ideas.json` when the app is served from this repository (for example on GitHub Pages)

## Credits

Recipe ideas are based on recipes from [veggie-einhorn.de](https://veggie-einhorn.de/). Steps are rewritten in English; amounts come from the originals. Prices and calories are estimates.
