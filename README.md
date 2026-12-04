# Drip for Claude

Research what top investors are saying and how good they are: analyst calls on any stock, newsletter and fund track records scored against the S&P 500, 13F holdings and trades, and premium newsletter and podcast posts.

## Install

In Claude Code:

```
/plugin install drip --marketplace royal-io/drip-claude-plugin
```

On claude.ai or in Cowork, add Drip from the directory, or add this repository under Customize → Plugins → Add marketplace.

## Use it

After installing, connect the Drip connector on the plugin's page and sign in with your Drip account. Ask things like:

- "What are the latest analyst calls on NVDA?"
- "Is Doomberg any good? How have their calls done against the S&P 500?"
- "What did Berkshire Hathaway buy and sell last quarter?"
- "What stock picks came out today?"
- "Find newsletter posts about uranium supply."

Analyst calls, track records and fund data need an active Drip plan. Reading a paid post spends Drip credits, and Claude asks you to confirm the price first.

## Data

The plugin sends your questions' search terms, tickers and the names of newsletters or funds to Drip at https://dripstack.com/api/mcp, signed in as your Drip account. Drip records which posts you unlock and the credits you spend. See the privacy policy at https://dripstack.com/privacy.

## Support

Docs: https://docs.dripstack.com/v2/agents · Email: support@dripstack.com
