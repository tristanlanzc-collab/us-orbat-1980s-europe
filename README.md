# US Army 1980s Orbat Browser

A single-page, no-dependencies viewer for the US Army's 1980s order of battle in Europe. Pick a division, brigade or regiment and drill down through its battalions and companies, with era-specific notes (Division 86 changes, Bradley fielding, REFORGER roles, and so on).

Live demo: https://tristanlanzc-collab.github.io/us-orbat-1980s-europe/

## Features
- Formations grouped by corps (V, VII, III, XVIII Airborne) plus the 9th Motorized Division, Berlin Brigade and 3-325 PIR
- Expandable tree: formation, battalion, company, equipment
- Footnotes and date variants shown next to the unit they apply to
- Works on desktop and mobile, light and dark mode
- Plain HTML, CSS and JavaScript in one file

## Run it
Open `index.html` in a browser. No build step.

## Data source and credit
All order-of-battle data is adapted from **"USA 1980s TO&Es v2.7"** by R Mark Davies for *Battlefront: First Echelon*, with contributions from Greg Lyle, Mark Hayes, Allen Curtis and Max Wünderlich. That document is their work; this project only reorganises part of it into an interactive format. Unit details are paraphrased and shortened, so refer to the original for exact equipment footnotes.

This is an unofficial fan project and is not affiliated with the original author or Battlefront.

## Not yet included
USAF, Reserve and Air National Guard wings, corps-level assets, and the 4th Marine Amphibious Brigade.

## Code license
The code is released under the MIT license (add a `LICENSE` file via GitHub: Add file, Create new file, name it `LICENSE`, then choose a template). The MIT license covers the code only, not the underlying order-of-battle data.
