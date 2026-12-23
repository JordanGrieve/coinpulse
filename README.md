# CoinPulse

A live crypto market dashboard: Bitcoin candlesticks and trending coins on the
home page, a paginated table of every coin by market cap, and a detail page per
coin with a price header, a candlestick chart across six time ranges, and
a currency converter. I built it by
following JavaScript Mastery's
[CoinPulse tutorial](https://github.com/adrianhajdin/coinpulse), to practise
server-first data fetching in Next.js against a rate-limited third-party API.

**Live:** [coinpulse-cyan.vercel.app](https://coinpulse-cyan.vercel.app)

![The CoinPulse home page: a Bitcoin candlestick chart with range buttons, and a table of trending coins with their 24-hour change and price](docs/images/dashboard.jpg)

## Stack

- Next.js 16 (App Router) and React 19, TypeScript
- Tailwind CSS 4 with Radix UI primitives (shadcn-style components)
- [lightweight-charts](https://github.com/tradingview/lightweight-charts) for the candlestick charts
- CoinGecko REST API (demo tier) for all market data
- Vercel for hosting

## What was hard

**Keeping the API key and the rate limit on the server.** Every CoinGecko
call goes through one server-side `fetcher` in `lib/coingecko.actions.ts`. It
attaches the key, so the browser never sees it, and sets a Next.js
`revalidate` window (60 seconds by default) so repeated page views are served
from the cache instead of spending the demo tier's request budget. The home
page is prerendered and refreshed at most once a minute, so a slow API call
doesn't hold up a visitor. Each of its three data sections handles its own
failure: the chart falls back to a skeleton, and the other two show an error
message.

**Switching chart ranges without stale data winning.** The chart
loads each range through a server action, and Next.js runs those one at a
time. Click 1W then 1M, and the 1W data arrives after you've moved on. The
chart keeps a request counter in a ref and only commits a response if it is
still the latest, inside a `useTransition` so the buttons stay responsive.

**Getting CoinGecko's OHLC data onto a TradingView chart.** CoinGecko returns
millisecond timestamps and lightweight-charts expects seconds, so the data is
normalised before it reaches the series. The chart is created once per mount
and resized through a `ResizeObserver`, with the series updated in place when
the range changes rather than tearing the chart down.

## Run locally

```bash
git clone https://github.com/JordanGrieve/coinpulse.git
cd coinpulse
npm install
```

Create `.env.local` with a free CoinGecko demo key. Both variables are required:
without them the build stops, and every page returns an error.

```bash
COINGECKO_BASE_URL=https://api.coingecko.com/api/v3
COINGECKO_API_KEY=your_demo_key
```

Then:

```bash
npm run dev
```

Open http://localhost:3000.

`npm run build` makes the production build, `npm start` serves it, and `npm run lint` runs
ESLint, which currently reports errors. There are no automated tests.

## License

There's no licence file, so the code isn't licensed for reuse.
