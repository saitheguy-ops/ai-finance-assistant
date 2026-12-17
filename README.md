# AI Finance Assistant

A chat assistant for researching stocks, plus a paper-trading portfolio. You can ask "how did NVDA do this month?", compare stocks, or say "buy 10 TSLA" with $100,000 of fake money. Prices and charts come from real market data.

This is an educational project, not financial advice. It only paper trades and never places real trades.

| Chat | Portfolio | Mobile |
| --- | --- | --- |
| ![Jarvis chat](docs/screenshots/chat.png) | ![Paper portfolio](docs/screenshots/portfolio.png) | <img src="docs/screenshots/mobile-chat.png" alt="Chat on a phone in dark mode" width="220"> |

## Why I built it

I wanted to build something bigger than my first app, something like Jarvis that you can just talk to. Stock questions were a good fit because they have real answers you can check. I went with paper trading so you can buy and sell without risking real money.

## What it does

- Takes plain-English commands like `price of NVDA`, `compare AAPL MSFT`, `buy $500 of NVDA` or `show my portfolio`, and answers with quote cards and charts.
- If you add an Anthropic API key, Claude can answer any question. It uses the same tools, so it still can't make up prices.
- Paper trades with fake cash, and tracks holdings, cost basis, profit and loss, and portfolio value over time.
- Has a watchlist and stock pages with near-live prices, charts from 1 day to 5 years, key stats and news.
- Shows clear error messages for bad tickers, data outages and AI errors.
- Works on phones, has a dark mode, and has 80+ automated tests.

## How I built it

I wrote one long prompt that worked like a spec. It listed the features plus rules like "never invent a price," "must run with no API keys," and "commit after each phase." Claude Code then built it overnight in five phases (data layer, dashboard, trading, chat, polish). The work came in as a pull request, and lint, type checks, tests and the build all ran on it before I merged.

## What I learned

- Most of the work was writing a clear spec. Because the app had to run without a key, the chat got a built-in command mode, and Claude mode falls back to it.
- Tool use keeps the AI from making up numbers. Claude never states a price itself. It calls functions like `get_quote` and answers from what they return.
- The API key is read in one server-only file, so it never reaches the browser and never gets committed. `.env.example` shows what's needed.
- Free market data is tricky. Most APIs need keys because exchanges charge for data. Yahoo Finance doesn't, but it's unofficial and can break, so all the data fetching is in one place that's easy to swap out.
- Yahoo was blocked in the cloud environment where the app was built, so the error handling was the first thing I saw working.
- I got used to a normal Git workflow: feature branches, pull requests, and CI checks that have to pass before merging.

## Run it

You need Node.js 22 or newer.

```bash
git clone https://github.com/saitheguy-ops/ai-finance-assistant.git
cd ai-finance-assistant
npm install
npm run dev
```

Then open http://localhost:3000. You don't need any keys or a database.

For the optional AI mode, copy `.env.example` to `.env.local`, add your `ANTHROPIC_API_KEY`, and restart. To use a cheaper model, set `ANTHROPIC_MODEL` (for example `claude-sonnet-5-5`).

To deploy, import the repo on [Vercel](https://vercel.com/new) and click Deploy. It runs on the free tier, and any keys go in Settings, then Environment Variables.

## Tech stack

Next.js 16, React 19, TypeScript, Tailwind CSS, Recharts, SWR, Zod, Anthropic SDK, yahoo-finance2, Vitest, Playwright and GitHub Actions.

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) explains how the pieces fit together.

## Disclaimer

For learning only. This isn't investment advice, it isn't affiliated with Yahoo or Anthropic, and the data may be delayed or wrong.
