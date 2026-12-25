# Proof of Concept — VPERP Testnet Trading UI Bugs

**Target:** https://vperp-testnet.io/trade (public testnet)
**Date tested:** 25 December 2026
**Tester:** @0xNitaRose
**Method:** Manual testing in a mobile browser, without connecting a wallet. No funds, accounts, or other users were affected. All findings below are reproducible from the public UI alone.

---

## Bug 1 (Critical): Margin mode and leverage selections are silently discarded — maximum-leverage Cross remains effective

### Steps to reproduce
1. Open https://vperp-testnet.io/trade?market=BTC-USD
2. Tap the **Cross / 40×** controls to open the Margin & Leverage dialog.
3. Select **Isolated** and **1×**. Both appear selected in the dialog.
4. Close the dialog with the × button.
5. Observe the order form, then reopen the dialog.

### Expected
The form shows **Isolated / 1×**, or the UI clearly states that changes require a connected wallet and will not be saved.

### Actual
The form still shows **Cross / 40×**. Reopening the dialog shows Cross/40× selected again. No message says the changes were discarded.

### Impact
A user who believes they reduced risk to 1× Isolated can connect a wallet and trade at **40× Cross**, putting their entire balance at risk of liquidation. This is compounded by Market Order Confirmation being **off** by default in Settings, while generic Order Confirmation is on — the riskiest order type has no confirmation step.

---

## Bug 2 (Critical): Estimated fill price can exceed the stated maximum buy price; market orders preview normally on a near-empty book

### Steps to reproduce
1. Open BTC-USD, Long, Market order.
2. Enter size **2,000,000 USDC**.
3. Compare "Max buy price" with "Est. fill price" on the same screen.

### Expected
Estimated fill never exceeds the stated maximum, or the UI warns the order will partially fill or be rejected.

### Actual
The screen showed **Max buy price ≤ $50,699.0** and **Est. fill price ~50,702.3** at the same time, with no warning. In another observation, est. fill was ~50,923 against a max of ≤ $50,596. At other moments the visible ask side contained a single $6 level, or was completely empty (depth 100%/0%), yet a $10,000 market long still previewed a normal fill with no liquidity warning. Orders of $500,000–$2,000,000 previewed full fills although visible asks totalled only ~$29k–$43k.

### Impact
Either execution breaks the stated price cap, or the preview promises a fill the order book cannot provide. Traders sizing positions from this preview will misjudge slippage and liquidation risk.

---

## Bug 3 (High): Decimal leverage input is silently concatenated (2.5 → 25×, 0.5 → 5×)

### Steps to reproduce
1. Open ETH-USD and open the Margin & Leverage dialog.
2. First tap the 6× preset (so the result cannot be confused with the 25× default).
3. Type **2.5** into the leverage field. Repeat with **1.5**, **0.5**, **2,5**, **-5**, and **1e2**.

### Expected
Fractional or invalid leverage is rejected or rounded with a clear message.

### Actual
The field strips every non-digit character: **2.5 → 25×** (maximum, slider maxed), **1.5 → 15×**, **0.5 → 5×**, **2,5 → 25×**, **-5 → 5×**, **1e2 → 12×**, **2.55 → 255** then silently reset to maximum. Leverage **0** shows 0 with the slider at 1 and no error, while 100 correctly shows "Leverage must be between 1× and 25×".

### Impact
A user typing a conservative 2.5× or 0.5× silently gets 10× the intended leverage, with liquidation roughly 10× closer than expected.

---

## Bug 4 (High): TP/SL values with thousand separators are silently invalid — no error, preview stays live

### Steps to reproduce
1. Open ETH-USD, Long, size 0.5 ETH.
2. Enable **Take profit / Stop loss**.
3. Enter TP **1,650.5** and SL **1,580.5** — the exact number format the site itself displays everywhere (e.g. mark price "1,592.8").
4. Also try SL **abc**.

### Expected
The separator is parsed correctly, or the field is blocked with an error, as happens in the limit-price and size fields with the same format.

### Actual
Both values display normally. No red border, no error message, and the order preview remains fully populated. The only clue is that the +%/-% labels next to TP/SL disappear. Even SL "abc" produces no error.

### Impact
A trader can believe a stop-loss is set when the value is silently invalid. If submission drops the TP/SL instead of rejecting the order, a leveraged position opens with no protection.

---

## Bug 5 (High): TP/SL re-enables itself after reduce-only is unticked

### Steps to reproduce
1. Enable **Take profit / Stop loss** and set values.
2. Tick **Reduce-only** (TP/SL unchecks and disables).
3. Untick **Reduce-only**.

### Expected
TP/SL stays off until the user turns it on again.

### Actual
TP/SL re-checks itself and re-expands with the old values (mirrored after a direction flip), without the user re-enabling it.

### Impact
Unexpected exit orders can close a newly opened position.

---

## Additional findings

- **Bad tick on chart:** the BTC 1h candle axis runs to 200,000 with a wick to ~205,000 while BTC traded near 50,400; other wicks reach ~62,000, crushing the real candles.
- **Crossing limit preview:** a Long limit at 1,700 with mark ~1,592 previews liquidation at 1,665.31 — already above current mark — with no warning; the preview assumes fill at the limit price rather than at the book.
- **Margin basis unexplained:** margin required uses max(limit price, mark), so margin ≠ order value ÷ leverage and the liquidation buffer looks farther than the selected leverage implies.
- **Comma format kills the form silently:** limit price "50,000", size "1,5", size "1e3", and vault deposit "1,000" blank the preview with no error message, while other invalid inputs get clear errors with one-tap fixes.
- **Stale form state:** switching Market→Limit resurrects an old limit price; disabling and re-enabling TP/SL resurrects old values.
- **Vaults numbers contradict each other:** share price $1.0139 (+1.39%) vs PnL +$172.5k on $104.4M TVL (+0.17%).
- **Defaults are the riskiest:** default leverage is the maximum (BTC 40×, ETH 25×) and market-order confirmation is off by default.
- **Feedback requires a wallet:** Settings → Feedback only offers Connect Wallet, so a disconnected user who hits a bug cannot report it in-app.
- **Mobile clipping:** fee-tier Maker column and chart stats strip are cut off at the right edge; sticky bottom navigation covers the liquidation-price/fee rows when TP/SL is expanded.

## What worked correctly

Decimals are preserved in size, limit price, and TP/SL fields; market-order margin, fee, and liquidation maths recompute correctly; TP below entry and SL beyond liquidation are rejected with messages; dangerous URL parameters (leverage=999, size=-5, price=0) are ignored; size does not leak across markets; settings toggles persist after reload.

## Suggested fixes

1. Apply margin/leverage selections locally to the preview, or state clearly that they require a wallet and will be discarded. Never silently keep maximum-leverage Cross.
2. Guarantee est. fill ≤ max buy price in the preview, and warn on partial-fill/rejection when book depth is insufficient.
3. Validate leverage input as a number; reject or round fractional values with a message instead of stripping characters.
4. Parse thousand separators in TP/SL (and everywhere), or block invalid TP/SL with the same clear errors other fields show. Never let an invalid stop-loss look valid.
5. Keep TP/SL off after reduce-only until the user re-enables it.
6. Use safer defaults: lower default leverage and market-order confirmation on.
