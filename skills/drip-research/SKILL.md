---
name: drip-research
description: Research what investors, analysts and finance newsletters are saying and how good their record is. Use when the user asks about analyst calls or sentiment on a stock, ticker or crypto token; a newsletter's, analyst's, podcast's or fund's track record, holdings, trades or best calls; today's stock picks; premium posts on a market topic; or wants stock picks pulled out of text.
---

# Drip research

Drip turns what investors publish — Substack and email newsletters, podcasts, YouTube and SEC 13F filings — into structured calls, trades and track records scored against the S&P 500. Every call links to the post or filing it came from. Use the Drip connector's tools.

## Pick the first call

Pick the first call by the question, and take the shortest path:
- One ticker, company or crypto token — latest mentions, who is bullish or bearish, what analysts, newsletters or people say about it, calls over a window → `get_ticker_coverage` (resolve a name with `search_tickers` first; `type: CRYPTO` for a token) — not paging the stock-picks feed by day or searching articles.
- Every call across all tickers on a day or date range (no single ticker) → `list_stock_picks_v2`.
- Whether a newsletter or analyst is any good — their track record → `search_profiles` → `get_profile` (then `get_profile_benchmark` for vs SPY) — not the stock-picks feed or the legacy source stock-picks endpoint.
- A newsletter's current positions, or trades it closed → `get_profile_trades` with `status: open` (now) or `status: closed` (exited).
- Every stock a writer mentioned, or that writer's mentions of one ticker → `get_profile_picks` (`ticker` to filter) — not the stock-picks feed or the legacy source stock-picks endpoint.
- A fund or famous investor's 13F — holdings, buys and sells, or whether copying it beat the S&P 500 → `search_profiles` → `get_profile` with the returned `id` (holdings) / `get_profile_trades` (buys and sells; `ticker` for one stock) / `get_profile_benchmark` — not company lookup or article search — `search_profiles` already returns the id.
- A record over a specific period, or counting only real trades (not opinions) → pass `from`/`to` (YYYY-MM-DD) or `opinions: exclude` on every profile call you make.
- A writer's best or worst calls → `get_profile_calls` with `sort: excess` (return beyond the S&P 500).
- Who is bullish or bearish on a ticker → `get_ticker_coverage` with `sentiment: [BULLISH]` or `[BEARISH]`.
- A question with two parts (who is bullish on X, and is their record any good) → one call per part — `get_ticker_coverage`, then `get_profile` for the top analysts it names; do not stop after the first.
- Upcoming earnings or other company events — when a company reports, what is coming up this week, what move options price for an event → `list_events` (`ticker`, `kind: [earnings]`, `from`/`to`) → `get_event` for one event's flags — not searching articles for an earnings date.
- Macro releases — when CPI, jobs or the Fed is out, what printed, what options price, how markets reacted → `list_macro_events` (`series`, `reaction`) → `get_macro_event` — not searching articles for a release date or a number.
- Posts about a topic or theme → `search_posts`.
- Articles that mention a person or organization (not a ticker's calls — that is `get_ticker_coverage`) → `search_entities`.
- Which company a ticker, domain or CIK belongs to → `search_companies`.
- A named newsletter, podcast or author and its recent posts → `search_sources` → `get_source`.
- Read a post (paid; confirm the price first) → `get_source` for post cards and prices → `unlock_post` only after the user confirms.
- The user's credits, or posts they already unlocked → `get_credits_balance` / `list_unlocked_posts`.
- Picks from text the user pasted — always use the tool, never extract them yourself → `extract_picks` → `get_extraction`.
Make one call that answers the question before trying alternatives.

## Ground rules

- Use free discovery tools before paid tools.
- `list_sources` only to browse the curated catalog. `get_source` for a known slug; otherwise `search_sources`. `get_company` for a known company id.
- Most data tools need an active Drip plan. When a tool reports no plan, say so and offer `get_subscription_upgrade_url`.
- A track record is history, not a forecast or investment advice. Every return is a fraction (`0.0521` is 5.21%).

## Paid posts

- Do not unlock paid posts until the user explicitly selects article options, says to buy/unlock the top/best N currently displayed results, shares a direct article and clearly asks to read/buy/unlock it, or asks for synthesis/comparison across selected results.
- Before unlocking an article, use the selected search or publication result's `priceCents` to show the exact credit charge and ask for confirmation. Calculate `priceUsd = priceCents / 100`, formatted with two decimal places. Format the prompt as: `Unlock “{title}” for {price} in Drip credits?` For example: `Unlock “Article Title” for $0.10 in Drip credits?` Do not hardcode a price. If the user already explicitly authorized that exact unlock after seeing its price, do not ask twice.
- If the user says "buy the top N", "use the best N", "synthesize the top N", or similar after a result menu, treat that as explicit selection of the top N currently displayed search results.
- On `503` with code `summary_not_ready`, tell the user the summary is not ready and ask them to retry shortly. On auth failures or insufficient credits, tell the user and stop — do not invent alternate payment schemes.

## Presenting results

- Present picks as ticker, call (action), conviction, analyst, rationale, and source. Do not expose `publicationSlug`, `postSlug`, `evidenceQuote`, or other internal fields unless the user asks.
- For user-facing options, render `{title} ({publicationSlug}, {YYYY-MM-DD})` when `publishedAt` is present, or `{title} ({publicationSlug})` when no date is available. When `priceCents` is known, append ` — the price in dollars` (`priceCents / 100`, two decimals) so the user can confirm spend. Convert ISO timestamps to date-only `YYYY-MM-DD`. Do not show `slug`, `subtitle`, `snippet`, `whyMatched`, relevance scores, or other internal metadata in user-facing menus.
- `unlock_post` returns the post's `synthesizedSummary` and `url`, not its full text or podcast transcript. Answer only from `synthesizedSummary`. For one post, return a rich curated summary (synthesis, notable claims, caveats, implications, source context). For multiple posts, compare claims, mechanisms, tensions, caveats, and implications across sources. Append one source line per fetched post with its `url`, where the reader can open the full article or episode: `Source: {Title} — {Publication}, {date if available} — {URL if available}`. If a paid fetch fails, surface the failure rather than substituting model knowledge. If some selected posts succeed and others fail, synthesize only from the successful ones and name the failed fetches.
- Speak naturally. Do not narrate tools, internal flow names, tool decisions, or what instructions are being followed.
