# Market Multiplier Analyzer

A mobile-first, read-only educational research dashboard for Deriv Volatility Indices.

## Included
- Discovers available volatility symbols from Deriv's public active-symbol catalogue.
- Loads historical tick samples and calculates descriptive up/down/unchanged counts, mean absolute tick movement, and observed range.
- Compares sampled markets in a table and exports the session's research data as CSV.
- Provides a read-only live tick observation panel.
- Responsive layout for mobile and desktop.

## Run locally
Open `index.html` in a modern browser with an internet connection.

## Publish with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages URL to appear on the same settings page.

## Data connection
The app connects to Deriv's public WebSocket API using the app ID configured in Settings. The default value is a public example ID; register and use your own app ID if needed. No account token is requested, stored, or used.

## Scope and limitations
This is an educational observation and historical-statistics tool. It does not place trades, connect to a trading account, provide entry timing, generate trade signals, or recommend stop-loss/take-profit levels. Historical distributions and rankings describe only the loaded sample; they do not predict future movement. Samples are limited by API availability and the selected observation count.
