# Pricing rules

**Status:** Draft

Prices come from the BrickLink price guide, fetched by the backend.

## Decided
- **Shown for every item:** new and used, each as **sold** (average of the last 6 months) and **listed** (current items for sale).
- **Headline price:** the 6-month sold average for the condition chosen in Settings ("Price shown first", [F-12](features/F-12-settings.md); used until Settings exist). It uses BrickLink's `avg_price`, where each sale counts once, so a single bulk lot cannot dominate it. `qty_avg_price` is not used.
- **Warnings** on the headline price, for the condition it shows. Both thresholds are configuration values:
  - **Sold and listed disagree:** the sold average and the listing average are more than **50% apart**, measured from the lower of the two: (higher − lower) ÷ lower > 0.5, in either direction. Shown only when both averages exist. Example text: "Listed prices are much higher than recent sales."
  - **Few sales:** fewer than **3 sales** in the 6 months. Example text: "Based on only 2 sales." The sales count is always shown next to the price (F-01); the warning only draws attention to a low count. Rare parts may sell rarely but list high, so a higher bar would warn on too many valid prices. No sales at all is not a warning but the "No sales in the last 6 months" state below.
  - Both warnings can show at once. A warning never hides or changes the price.
- **Defaults:** region EU (`region=eu`), currency EUR (`currency_code=EUR`), VAT excluded (`vat=N`). Region, currency, VAT, and the headline condition are user settings ([F-12](features/F-12-settings.md)), chosen from short lists (region: EU, North America, Worldwide; currency: EUR, USD, GBP; VAT: excluded or included). The price card shows the active parameters, and every combination is its own cache key.
- **Currency:** BrickLink returns prices in the requested currency, so every currency has data whenever the item has any (**to verify** in spike S-00).
- **No color:** when no color is known for a part, the price covers all colors and is labeled "Any color".
- **Caching:** price guide results are cached on the server and shared across users, keyed by item, color, condition, guide type, region, currency, and VAT mode. This keeps BrickLink load low.
  - Lifetime: 12 hours (configurable). BrickLink's terms allow shown price data to be at most 24 hours older than on its website, so the default keeps a margin. An expired entry is refreshed on the next request; there is no background refresh.
  - Empty results ("no price data", "unknown item") are cached like any other result.
  - Concurrent requests for the same uncached key cause one BrickLink fetch.
  - When BrickLink is unavailable or the quota is used up, an expired entry is **not** served: the card shows "Price unavailable". Prices are never stored on saved entries; they are fetched through this cache when shown.
- **Freshness:** every price shows when its data was fetched ("Prices as of <time>").
- **No price data:** a figure with no sales or listings is shown as such ("No sales in the last 6 months", "None listed"); the other figures are still shown.
