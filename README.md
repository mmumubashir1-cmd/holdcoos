# HoldCoOS

**HoldCoOS — Multi-Project Capital, Milestone & Valuation OS** is a lightweight, mobile-first workspace for tracking a portfolio of independent projects. It brings monthly revenue, operating costs, user milestones, operating efficiency and illustrative exit valuations into one private dashboard. HoldCoOS is **100% free**, with no paywalls, pricing tiers or paid upgrades.

## Features

- **Portfolio overview:** combined monthly recurring revenue, net monthly profit, active users and estimated exit value.
- **Multi-currency display:** switch between USD, EUR, GBP and NGN using built-in offline reference rates.
- **Project management:** add, edit and remove projects across SaaS, AI Tool, E-Commerce and Media categories.
- **Milestone tracking:** follow active users toward a paid-unlock target and maintain a checklist of project milestones.
- **Operating metrics:** see net margin, profit per estimated work hour and standalone revenue-multiple valuation for each project.
- **Tear-sheet export:** generate a project-specific Markdown summary for acquisition or investment discussions.
- **Local persistence:** project data is saved in the browser with `localStorage`.
- **JSON backup and restore:** export a portable backup or restore a previously exported file.
- **Two sample projects:** explore the dashboard immediately, then remove demo records with **Clear Sample Data**.

## Run locally

No build step, account, server, API key or database is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Add your projects and keep a JSON backup from time to time.

The interface uses [Tailwind CSS](https://tailwindcss.com), loaded from its CDN at `https://cdn.tailwindcss.com`. An internet connection is needed for the Tailwind stylesheet/script on first load; the application logic and saved project data run in the browser.

## Data and privacy

Project data is stored in the current browser's local storage. It is not sent to a HoldCoOS server. Clearing browser site data may remove the locally saved portfolio, so use **Backup JSON** to keep an external copy. Restoring a backup replaces the current portfolio after confirmation.

The built-in currency rates are static, indicative display rates intended for offline modelling, not live foreign-exchange quotes. Update the `FX_RATES` constant in `index.html` when you want a different reference. Stored revenue and costs are normalised to USD so changing the display currency does not alter project records.

## Valuation methodology

For each project, the standalone estimate is calculated as:

`Monthly Revenue × 12 × Valuation Multiple`

The valuation multiple can be adjusted from **2.0x to 5.0x**. Portfolio exit value is the sum of project estimates. Profit per estimated work hour is calculated as net monthly profit divided by weekly hours multiplied by 4.33. These are planning calculations based on user-entered data, not an appraisal, offer, guarantee or investment recommendation.

## Deploy

The app is static and can be hosted by any static web host. For GitHub Pages, enable Pages for the repository's default branch and select the repository root as the publishing source.

## License

MIT. See [`LICENSE`](LICENSE).
