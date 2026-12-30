# Documentation

## Business problem

Each channel holds its own stock and runs out at a different time. A total stock number hides this. The team needs one list of what to send first.

## Sheets

| Sheet | Use |
|---|---|
| Summary | Count of products by status and units to send, for each channel |
| Tracker | One row per channel and product |
| Settings | Target days, lead time, stock date |

## Tracker columns

| Column | Type | Meaning |
|---|---|---|
| Stock in hand | Input | Units available now |
| Sales last 30 days | Input | Units sold |
| In transit | Input | Sent but not received |
| Daily sale | Formula | Sales ÷ 30 |
| Days of cover | Formula | Stock ÷ daily sale |
| Runs out on | Formula | Stock date + days of cover |
| Target days | Formula | From Settings, using `INDEX` and `MATCH` |
| Status | Formula | See README |
| Qty to send | Formula | Target stock - stock in hand - in transit, never below 0 |

Blue text is input, black text is formula.

## Choices

- Status uses only stock in hand, not in transit. Stock on the way does not help if the shelf is empty today. Quantity to send does count it, so the same units are not sent twice.
- "Send now" depends on lead time. If stock lasts 5 days and delivery takes 10, it is already late.

## To add a channel

Add it in Settings, copy rows in Tracker, add a row in Summary, and extend the ranges in the formulas.
