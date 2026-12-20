# Cohby Currency

A phone-friendly, single-file currency converter. Edit an amount in any of the four currency rows to convert into the other three live.

## Features

- 166 currencies, live daily rates from [exchangerate-api.com](https://www.exchangerate-api.com/)
- Works offline using a built-in snapshot and locally cached rates
- Defaults to GBP / GHS / CAD / USD, all changeable
- Edit any currency directly in place regardless of position — the other three update live with cross-rates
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
