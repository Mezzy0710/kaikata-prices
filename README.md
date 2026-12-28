# KAIKATA price files

Daily Magic card prices for KAIKATA, a free, non-commercial browser extension. Not made or endorsed by Cardmarket.

## Sources and rights

- Prices: Cardmarket's public price guide. Days before 21 December 2026: Cardmarket's trend as published by
  [MTGJSON](https://mtgjson.com), see [NOTICE-MTGJSON.txt](NOTICE-MTGJSON.txt).
- Tournament figures in `play.json`: data provided by [TopDeck.gg](https://topdeck.gg). Whoever shows them must show that credit
  with the link, and must not sell them.
- The prices belong to Cardmarket. This repository gives no license to reuse them.

## Format in short

- `index.json` lists every file with its size and sha256, the first and last day and the missing days.
- `months/YYYY-MM.bin.gz` holds all days of a finished month and starts from zero.
- `days/YYYY-MM-DD.bin.gz` holds the change to the day before, which the file names as `after`.
- Prices are whole euro cents for trend, foil trend, lowest offer and foil lowest offer. 0 means no price.
- `weeks/YYYY-MM-DD.bin.gz` is for long-term charts: the prices of the last day of each finished week (Monday to Sunday),
  as the change to the week before. The file is named after that day.
- `jumps.json` lists sudden price jumps of the last 120 days, with a ban, unban or new printing shortly before, or a link to
  an article that names a possible reason. The timing fits, but that is no proof. It is replaced every day.
- `play.json` holds how many published tournament decks of the last 12 months play a card, per format, by Scryfall's oracle ID,
  and the day of the next Standard rotation. Totals only. It changes about once a week.
- `sold.json` says how every printing was sold (boosters, a deck, a special product), made from MTGJSON, see the notice above.
- Published price files (`.bin.gz`) are never changed.
