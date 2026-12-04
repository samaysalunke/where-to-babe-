# Where to in 2027?

An interactive picker for a 2027 international trip from Mumbai: 24 destinations, the best months for each, what's special every month, and an estimated budget for two (flights, visa, stay, food, activities).

Live site: https://samaysalunke.github.io/where-to-babe-/

## How it works

- **Swipe**, **All places** and **By month** are three ways to browse the same 24 places.
- Wishlisting a place asks which months you'd go.
- The wishlist can be sent on WhatsApp or copied as a link. Opening someone's link adds their list to "Everyone's picks", which shows where you agree.
- Nothing is stored on a server. Picks live in each browser and in the shared links.

## Editing

Plain HTML, CSS and JavaScript, no build step.

- `assets/data.js`: destinations, fares, daily costs, visa notes, season ratings
- `assets/months.js`: what's special each month
- `index.html`: everything else

Visa rules and 2027 festival dates were checked in early December 2026. Prices are estimates.
