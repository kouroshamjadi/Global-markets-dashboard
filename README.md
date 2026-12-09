# Global Markets & 100-Year Pring Cycle Dashboard — Phase 2

A dark-themed, single-file HTML finance dashboard built with Tailwind CSS (CDN) and Chart.js.

## Features

- **Multi-asset market snapshot.** Fourteen assets across equities (S&P 500, Nasdaq Composite, AEX, Euro Stoxx 50), bonds (US 10-year yield, 20+ year Treasury, 7–10 year Treasury), commodities (WTI crude, gold, copper), FX (EUR/USD and the US Dollar Index), and crypto (Bitcoin, Ethereum). Category filters, a shared window of 1D, 1W, 1M, 1Y, or 25Y, and a click on any card to show or hide that asset on the comparison chart. Cards carry a verified-snapshot or live-API badge.

- **Rebased comparison chart.** Selected series are rebased to 100 at the start of the active window, drawn with Chart.js. Optional ordinary-least-squares linear trendlines, an option to invert the US 10-year yield, and presets for Macro Core, Equities, Bonds vs Commodities, Crypto & FX, and Clear All. Live series are drawn in full; verified start-to-end anchors are dashed. Assets with no data for the window are marked N/A.

- **Business sectors.** Fifteen sectors: eleven US S&P groups and four STOXX 600 groups (technology, banks, energy, and autos). Filter to all, US S&P, or Europe. Selecting a row updates the headline change, the driver note, and a sparkline. European rows are marked N/A where the page has no free 1D, 1W, or 1M feed.

- **Pring's 6-stage business cycle.** An interactive grid of Martin Pring's six stages, each shown by the direction of bonds, stocks, and commodities. Stage 6 is marked as the current placement from the embedded one-month moves, with an on-page note that the placement is a heuristic and not a forecast.

- **Crypto and US-stocks Fear & Greed gauges.** The crypto gauge is a needle plus a 30-day trend, loaded from the alternative.me API, with an embedded fallback if the request fails. The US-stocks gauge shows a verified CNN reading (40, Fear, 8 December 2026). Its 30-day history is left as N/A; the page states that CNN blocks a free CORS history.

- **100-year S&P 500 explorer.** A compounded S&P 500 curve from 1926 through 2026 (ending 7 December 2026 at 7,222.54), with Pring stage bands, logarithmic or linear scale, and the historical-event markers defined in the page. A year scrubber and event chips open a year inspector (stage, annual return, and index level). A table lists each stage's year count, frequency, and average S&P 500 return, and clicking a row filters the chart.

- **Live data with auto-refresh.** CoinGecko updates Bitcoin and Ethereum spot prices and 24-hour changes. Frankfurter updates EUR/USD and a recent daily series. alternative.me updates the crypto Fear & Greed series. Feeds run on load, from Refresh Now, and every five minutes, with pause and resume. Other figures stay on the embedded verified snapshot.

## Tech Stack

- One HTML file. No package install and no build step.
- [Tailwind CSS](https://tailwindcss.com/) from the CDN (`cdn.tailwindcss.com`), configured for a dark theme.
- [Chart.js](https://www.chartjs.org/) 4.4.1 (UMD) from the jsDelivr CDN, plus a small in-page plugin for the century chart's stage bands and event markers. No external annotation plugin.
- Inter and JetBrains Mono from Google Fonts.

## How to Run

Open `index.html` in a modern browser. Nothing to install or build.

Live prices and the crypto Fear & Greed series need a network connection. If a feed does not load, the page keeps its embedded snapshot.

## Built with Grok

This dashboard was built with Grok.

## Disclaimer

Not financial advice.

## License

MIT. See [LICENSE](LICENSE).
