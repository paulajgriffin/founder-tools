# Founder tools


## Bootstrap calculator

**Can you bootstrap your company?** Put in your best guesses about price, costs and growth, and see how much of your own money the business needs before it pays for itself.

Use it: <https://paulajgriffin.github.io/founder-tools/bootstrap-calculator/>

What it does:

- Asks a short set of questions, each pre-filled with a starting value you can keep or change.
- Models four kinds of product: subscription app, ad-supported app, usage-based or AI product, and hardware plus subscription.
- Gives a verdict (can bootstrap, needs outside money, or not viable) with cash needed, cash payback and the month the business turns profitable.
- Shows what one customer is worth, month-by-month charts, a year-by-year table, and which inputs move the answer most.
- Lets you save scenarios and share a result: copy a link, or export it as a PDF (through the print dialog, with every input listed), a month-by-month spreadsheet (CSV), or a standalone HTML report. Each export carries a link back to the calculator, and leads with the scenario's name if you gave it one.
- Has a "Show the math" switch that writes out each formula with your numbers in it.

It is a rough model with no guarantees. Its results are only as good as the guesses you put in. Check assumptions independently, and get professional advice, before you invest money.

## Your data

There is no server and no analytics.

- What you type and the scenarios you save stay in your browser's local storage.
- A shared link carries the inputs in the part of the address after `#`, which browsers do not send to a server. Anyone you give the link to can read those numbers. Scenario names and notes are not in the link.
- The only outside request the page makes is for its fonts, from Google Fonts.

## Run it locally

Each tool is one self-contained HTML file with no build step. Open `bootstrap-calculator/index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/bootstrap-calculator/>.

## Layout

```
index.html                      forwards to the one tool; becomes a landing page when there is a second
bootstrap-calculator/index.html the calculator: markup, styles and model in one file
```

A new tool goes in its own folder with its own `index.html`. Do not rename a tool's folder once it is public: shared links include the full address and would stop working.

## Licence

Copyright © 2026 Paula Griffin.

This is free software: you can redistribute it and modify it under the terms of the [GNU Affero General Public License, version 3](LICENSE). It comes with no warranty. If you run a modified version where other people can use it, the licence requires you to offer them its source.
