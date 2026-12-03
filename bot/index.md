---
title: PriceSaver bot
---

# PriceSaver bot

PriceSaver is a price-alert app for shoppers in Finland. Users save a product link from an online shop, and the app tells them when the price drops.

Our price checker identifies itself with this User-Agent:

```
PriceSaverBot/1.0 (+https://pricesaver.github.io/bot/)
```

## What it does
- It reads only **public product pages**:
  - pages that a user of the app has saved or pasted;
  - when a user asks to compare prices, product pages for the same item found through a web search.
- It does not crawl shops, follow links or read search pages.
- It reads only product information:
  - name, brand, category, price and earlier price, currency;
  - image link, sizes and stock, the colours on offer;
  - product codes such as EAN.
- It never logs in, never adds anything to a cart and never collects personal data.

## How often
- Each saved product is checked **at most about twice a day**, plus once when a user pastes a new link.
- Requests to one shop are spaced at least **5 seconds** apart. The one exception: right after reading a shop's robots.txt, the first product page follows after 1 second.
- If a shop's robots.txt sets a **Crawl-delay** for PriceSaverBot or `*` longer than 5 seconds, product pages are spaced by that delay (up to 60 seconds), including the first page after robots.txt. If the delay is longer than 60 seconds, our bot doesn't fetch that shop's pages.
- robots.txt is cached for up to 24 hours, and page results are cached.

## Rules it follows
- It respects **robots.txt**. Pages that robots.txt disallows are not fetched by our bot.
- If a shop blocks it or shows a challenge page, it **pauses** for that shop: at least a day, then longer each time it is refused again. It never tries to get around a block. We use no proxies and no disguised requests.
- When our bot can't read a page, the app may ask **Anthropic's web fetcher** (used by the Claude AI) to read that one page instead. Anthropic's fetcher follows its own rules and may refuse too. For such pages, a saved product is checked this way at most once a day.

## Contact and opt-out
If you run a shop and want us to stop checking your pages, or you have any question, please [open an issue](https://github.com/PriceSaver/pricesaver.github.io/issues/new). We stop checking a shop as soon as it asks. This includes checks through Anthropic's fetcher.
