# Stock Cover Tracker

An Excel file that shows how many days the current stock will last on each channel, and what to send next.

![Summary](images/summary.png)

## How to use it

1. **Settings** sheet: set the stock date, target days and lead time for each channel
2. **Tracker** sheet: paste stock, last 30 days sales and in-transit quantity (blue columns)
3. Everything in black is a formula and updates by itself

## Formulas

- Daily sale = last 30 days sales ÷ 30
- Days of cover = stock in hand ÷ daily sale
- Quantity to send = target days × daily sale - stock - in transit

## Status

| Status | Rule |
|---|---|
| Out of stock | No stock |
| Send now | Stock will finish before a new delivery can arrive (cover is below lead time) |
| Plan next | Above lead time but below target days |
| OK | Between target and double the target |
| Too much stock | More than double the target |
| No sale | Nothing sold in 30 days |

Targets are different by channel. Quick commerce gets deliveries more often, so it needs fewer days.

![Tracker](images/tracker.png)

In this sample, 8 of 48 products need stock now, and 12 have too much.

**Note:** if a product was out of stock during the last 30 days, its daily sale will look low. Check those by hand. The numbers are made up.

Columns, rules and assumptions are in [DOCUMENTATION.md](DOCUMENTATION.md).
