# Menu Planner - COMING SOON

A Windows desktop app for building a 7-day menu plan against nutrient
targets. Ingredients carry nutrient values (calories, protein, sodium,
fibre, and anything else you choose to track), recipes are built from
ingredients, and the Planner tab totals up whichever recipes you've picked
for each day -- colour-coded against the minimums and maximums you set.

This repo exists only to publish the installer. The app's source code is
maintained privately elsewhere.

## Disclaimer

Menu Planner is a general-purpose tool for tracking nutrient values,
building recipes, and planning meals -- it does not provide medical or
dietary advice. Any ingredients, recipes, menus, and nutrient or daily
limits included in the sample database this app ships with, or that you
enter yourself, are provided purely as examples of how to use the app, not
as recommendations for what to eat or how much of anything is safe or
appropriate for you. Always consult a qualified health professional for
dietary advice specific to your own circumstances.

## Download

Grab the latest `MenuPlanner-Setup.exe` from the
[Releases page](https://github.com/daveM246/MenuPlanner-app/releases/latest).

- No admin rights needed -- it installs just for your own user account.
- Windows SmartScreen will likely show an "unrecognized app" warning the
  first time you run it, since the installer isn't code-signed. Click
  **More info → Run anyway** to continue.
- The app comes with a small sample database (a few ingredients, recipes,
  and a sample week's menu) so there's something to look at right away --
  replace it with your own data whenever you're ready.

## Features

- Ingredients tab: a personal nutrient database, with **Compare Online**
  to look values up against USDA FoodData Central, Open Food Facts, the
  NZ Food Composition Database, AUSNUT, or CoFID.
- Recipes tab: build recipes from batch and per-serving ingredients, with
  live nutrient totals per serving.
- Planner tab: a 7-day plan, colour-coded against minimum/maximum targets
  you set per nutrient category.
- Multiple diet types, each with its own targets, sharing the same
  ingredients and recipes.
- Print a day's plan or a single recipe through the standard Windows
  print dialog.
- Archive and restore named snapshots of the whole database.

See **Help → How to Use...** inside the app for the full walkthrough.

## Updates

The app checks this repo for a newer release automatically (no more than
once a week) and shows a notice with a link here if one's available -- it
never downloads or installs anything on its own. You can also check
manually any time via **Help → Check for Updates...** inside the app.

---

Made by [daveM246](https://github.com/daveM246). Found a bug or have a
suggestion? [Open an issue](https://github.com/daveM246/MenuPlanner-app/issues).
