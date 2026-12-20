# Cohby Currency

A phone-friendly, single-file currency converter. Edit an amount on any currency card to convert into all the others live.

## Features

- 166 currencies, live daily rates from [exchangerate-api.com](https://www.exchangerate-api.com/)
- Works offline using a built-in snapshot and locally cached rates
- Defaults to GBP / GHS / CAD / USD, all changeable
- Add as many currency cards as you like; swipe a card left to delete it (two is the minimum). Your cards are remembered on the device
- Edit any currency directly in place regardless of position — the others update live with cross-rates
- Charts tab has its own currency list (add, hide or swipe to delete, separate from Convert) and compares it over 2D, 1W, 1M, 3M, 1Y, 2Y, 3Y, 5Y, 7Y, 10Y and 20Y, using daily reference rates from [Frankfurter](https://frankfurter.dev)
- Drag any currency onto another row to reorder them
- Searchable currency picker — filter by name or code from a bottom sheet
- Duplicate selections swap automatically instead of repeating a currency
- Light/dark themes, safe-area padding for notched phones, no horizontal overflow
- No build step, no API key, no runtime dependencies

## Deploying

The site is just `index.html`. The `cohby-currency` Cloudflare Pages project is connected to this repository, so every push to `main` deploys automatically. Its settings are:

- Build command: *(none)*
- Build output directory: `/`
- Root directory: `/`

© Cohby consulting services
