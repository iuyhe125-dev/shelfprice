# ShelfPrice

ShelfPrice is a community price board on Gno.land for posting and verifying local shelf prices.

## Problem

Shelf prices for everyday goods vary a lot between nearby stores, but that information is scattered, quickly goes stale, and is hard to trust. Shoppers cannot easily tell whether a price they saw is current, typical, or an outlier.

## What ShelfPrice does

- Anyone can post a shelf price: product, store, location, price, and date observed.
- Other community members confirm or dispute a posting, so fresh, corroborated prices rise above stale or incorrect ones.
- Each product page shows the latest verified price, the price range across stores, and the history of postings.
- Postings expire unless re-confirmed, keeping the board current instead of accumulating dead prices.

## Why Gno.land

Price postings and confirmations are small, public, append-only records — a natural fit for a Gno realm. Keeping the board in a realm makes every posting attributable to an address, every confirmation auditable, and the whole price history readable by anyone without trusting a central operator. Gno's Go-like language keeps the realm logic simple and reviewable.

## How it works

1. A poster submits a product, store, and observed shelf price to the ShelfPrice realm.
2. The realm stores the posting with the poster's address and timestamp.
3. Other users confirm ("still this price") or dispute ("price changed") a posting; confirmations refresh its freshness.
4. Readers query the realm for a product and see verified prices ranked by recency and confirmations.

## Status

Built for the Gnome Tavern Hackathon on Gno.land. This repository holds the project description and realm design; the board logic follows the model above.

## License

MIT
