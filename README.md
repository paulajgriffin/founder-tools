# Founder tools


## Bootstrap calculator

**Can you bootstrap your company?** Put in your best guesses about price, costs and growth, and see how much of your own money the business needs before it pays for itself.

Use it: <https://paulajgriffin.github.io/founder-tools/bootstrap-calculator/>

[![The results page for a subscription app: the inputs on the left, and on the right the verdict "You can bootstrap this", with cash needed, cash payback and the month the business turns profitable.](screenshots/bootstrap-calculator/results.png)](https://paulajgriffin.github.io/founder-tools/bootstrap-calculator/)

What it does:

- Asks a short set of questions, each pre-filled with a starting value you can keep or change.
- Models four kinds of product: subscription app, ad-supported app, usage-based or AI product, and hardware plus subscription.
- Gives a verdict (can bootstrap, needs outside money, or not viable) with cash needed, cash payback and the month the business turns profitable.
- Shows what one customer is worth, month-by-month charts, a year-by-year table, and which inputs move the answer most.
- Lets you save scenarios and share a result: copy a link, or export it as a PDF (through the print dialog, with every input listed), a month-by-month spreadsheet (CSV), or a standalone HTML report. Each export carries a link back to the calculator, and leads with the scenario's name if you gave it one.
- Has a "Show the math" switch that writes out each formula with your numbers in it.

<table>
  <tr>
    <td width="50%" align="center" valign="top"><a href="screenshots/bootstrap-calculator/questions.png"><img src="screenshots/bootstrap-calculator/questions.png" alt="The first question, &quot;What are you building?&quot;, with four product types to pick from."></a><br>A short set of questions</td>
    <td width="50%" align="center" valign="top"><a href="screenshots/bootstrap-calculator/charts.png"><img src="screenshots/bootstrap-calculator/charts.png" alt="Three line charts: monthly revenue, costs and profit; active customers; and new customers per month."></a><br>Month-by-month charts</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="screenshots/bootstrap-calculator/sensitivity.png"><img src="screenshots/bootstrap-calculator/sensitivity.png" alt="A bar chart ranking inputs by how much a 20% change in each moves the cash needed, with price at the top."></a><br>Which inputs move the answer most</td>
    <td width="50%" align="center" valign="top"><a href="screenshots/bootstrap-calculator/math.png"><img src="screenshots/bootstrap-calculator/math.png" alt="The formulas for cash needed, cash payback and run-rates, written out with the scenario's numbers in them."></a><br>&quot;Show the math&quot;</td>
  </tr>
</table>

The screenshots show the subscription app's starting values, unchanged.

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
index.html                        forwards to the one tool; becomes a landing page when there is a second
bootstrap-calculator/index.html   the calculator: markup, styles and model in one file
screenshots/bootstrap-calculator/ the images in this README
```

A new tool goes in its own folder with its own `index.html`. Do not rename a tool's folder once it is public: shared links include the full address and would stop working.

## Licence

Copyright © 2026 Paula Griffin.

This is free software: you can redistribute it and modify it under the terms of the [GNU Affero General Public License, version 3](LICENSE). It comes with no warranty. If you run a modified version where other people can use it, the licence requires you to offer them its source.
