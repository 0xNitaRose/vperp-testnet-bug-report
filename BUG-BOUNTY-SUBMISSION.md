# VPERP Bug Bounty Submission — Trading UI Logic Flaws (Testnet)

**Reporter:** @0xNitaRose
**Target:** https://vperp-testnet.io/trade (public testnet, mobile layout)
**Date tested:** 25–26 December 2026
**Method:** Manual black-box testing of the public UI. No wallet was connected, nothing was signed or submitted, no other users or funds were affected. Every finding is reproducible from the public interface alone, and each was verified at least twice.

**Summary:** The trading form silently accepts or transforms user input in ways that multiply risk without any warning: leverage typed as 2.5 becomes 25x, a deliberately selected Isolated 1x is silently discarded leaving Cross 40x, and stop-loss values that look valid are silently invalid. A trader can open a maximum-leverage cross-margined position with no stop-loss while believing they set 1x isolated with protection. Full report with screenshots: https://github.com/0xNitaRose/vperp-testnet-bug-report

---

## Finding 1 — Isolated + 1x selection silently discarded; Cross 40x maximum remains effective
**Suggested severity: High** (funds at risk through silently ignored risk controls; whole balance exposed at maximum leverage)

**Steps:**
1. Open https://vperp-testnet.io/trade?market=BTC-USD
2. Open the Margin & Leverage dialog, select **Isolated** and **1×** (both show selected).
3. Close the dialog and inspect the order form; reopen the dialog.

**Expected:** Form shows Isolated / 1×, or a clear message that changes require a wallet and will not be saved.
**Actual:** Form still shows **Cross / 40×**; reopening shows Cross/40× selected. No message that changes were discarded. Compounded by Market Order Confirmation being OFF by default while generic Order Confirmation is ON.
**Impact:** A user who believes they de-risked to 1× Isolated can connect and trade 40× Cross with their entire balance at liquidation risk.

## Finding 2 — Decimal leverage input silently concatenated (2.5 → 25×, 0.5 → 5×)
**Suggested severity: High** (10× intended leverage with no warning; liquidation ~10× closer than expected)

**Steps:** ETH-USD → Margin & Leverage dialog → tap 6× preset first (to rule out the 25× default) → type **2.5**. Repeat with 1.5, 0.5, 2,5, -5, 1e2, 2.55, 0.

**Expected:** Fractional/invalid leverage rejected or rounded with a message.
**Actual:** Non-digit characters are stripped: **2.5 → 25×** (maximum, slider maxed), **1.5 → 15×**, **0.5 → 5×**, **2,5 → 25×**, **-5 → 5×**, **1e2 → 12×**, **2.55 → 255** then silently reset to maximum, **0** shows 0 with slider at 1 and no error (while 100 correctly errors "Leverage must be between 1× and 25×").
**Impact:** Conservative leverage entries silently become maximum leverage.

## Finding 3 — TP/SL silently invalid in three ways (thousand separators, blank, zero, garbage)
**Suggested severity: High** (position opens believing stop-loss is attached when none is set)

**Steps:**
1. ETH-USD, Long, size 0.5 ETH, enable Take profit / Stop loss.
2. Enter TP **1,650.5** / SL **1,580.5** — the exact format the site itself displays (e.g. mark "1,592.8"). Also try SL **abc**, both fields blank, and both fields **0** (BTC-USD, size 10000).

**Expected:** Separators parsed, or the same clear blocking error other fields show for the same format.
**Actual:** Values display normally, no red border, no error, order preview stays fully populated; only the +%/-% labels disappear. Blank/zero TP/SL with the checkbox ticked is also accepted with no error. Whether submission drops the TP/SL or rejects could not be tested without a wallet — the UI gives no warning either way.
**Impact:** Unprotected leveraged positions; at 40× the difference between a planned loss and liquidation.

## Finding 4 — Estimated fill price exceeds the stated maximum buy price; market orders preview on a near-empty book
**Suggested severity: Medium** (constrained logic issue; preview contradicts the exchange's own price cap)

**Steps:** BTC-USD, Long, Market, size 2,000,000 USDC. Compare "Max buy price" with "Est. fill price".
**Actual:** Same screen showed **Max buy price ≤ $50,699.0** and **Est. fill ~50,702.3**, no warning (another observation: ~50,923 vs ≤ $50,596). With the ask side nearly empty (one $6 level, or completely empty), a $10,000 market long still previewed a normal fill; $500k–$2M orders previewed full fills against ~$29k–$43k visible asks.
**Impact:** Either execution breaks the stated cap, or the preview promises fills the book cannot provide; slippage/liquidation sizing from this preview is wrong.

## Finding 5 — Leverage-tier table contradicts margin preview; silent margin cliff
**Suggested severity: Medium** (margin/liquidation surprise; wrong position sizing)

**Steps:** ETH-USD, Long, Market. Tier table: ≤$50M 25×, $50–100M 15×, >$100M 10×. Check preview margin at $60M, $100M, $100,000,001, $150M, $200M.
**Actual:** Preview uses 25× at $60M and $100M, then adding **$1** jumps margin $4.0M → $6,666,667 (+66.7%) and moves liquidation ~1,524 → ~1,498, label still "Cross 25x", no warning. At $150M/$200M it uses 15×, never the table's 10×. BTC: $150M margin $3.75M, $150,000,001 margin $7.5M, label still 40×.
**Impact:** Insufficient-margin rejections or far more margin committed than intended, unexplained on screen.

## Finding 6 — Unfillable IOC orders previewed as opening a position; TP/SL re-enables itself
**Suggested severity: Medium**

- Limit IOC Long at 45,000 with mark ~49,336 (and Short at 55,000) previews full order value/margin/liquidation/fee with no "will cancel" warning, although ALO crossing correctly warns. TIF persists across Market↔Limit switches, so a forgotten IOC leaves a trader believing a hedge exists when it instantly cancels.
- Enabling TP/SL, ticking Reduce-only (TP/SL disables), then unticking Reduce-only makes TP/SL re-check itself with old values — unexpected exit orders can close a new position.

## Finding 7 — Data-consistency issues across the site
**Suggested severity: Low** (best-practice / display integrity gaps)

- Last price repeatedly prints above the best resting ask (e.g. last 49,565 vs ask 49,537); the two "last" displays disagree on the same screen.
- Vault "30D" chart spans only ~10 days (Dec 16–26), curve is cumulative-since-inception labelled as a range; APR (30D) annualises a mostly 7-day gain.
- Leaderboard win rate is impossible: 100% over 297/258 trades, 100% with negative PnL, 0% with +$3,610 profit.
- Referral code "!" auto-saves and enables "Activate & Save 4%" with zero validation.
- Invalid market deep links (e.g. ?market=DOGE-USD, ?market=eth-usd) silently load BTC-USD while the URL keeps the requested market.
- ETH and SOL 24h volumes repeatedly identical; vault URL address differs from the address in the page header; comma/scientific-notation inputs ("50,000", "5e4") silently blank the preview with no error; chart bad tick wick to ~205,000 on BTC ~50,400; no Terms of Service (/terms is 404).

## What was checked and found safe
Decimals preserved in size/limit/TP-SL fields; margin/fee/liquidation maths recompute correctly at normal sizes; wrong-side TP/SL and SL beyond liquidation blocked with messages; ALO crossing blocked; >10% limit guard; dangerous URL parameters (leverage/size/price/side) ignored; market switching resets size/TP-SL; settings toggles persist; unit conversion accurate at normal sizes.

## Wallet wall (untested)
Order placement, whether invalid TP/SL / IOC / tier mismatches are rejected or silently accepted on submission, actual fill/trigger behaviour, funding payments, and leverage/margin-mode application — all require a connected wallet and were not tested.

## Suggested fixes
1. Apply margin/leverage selections to the preview, or state clearly they require a wallet and will be discarded. Never silently keep maximum-leverage Cross.
2. Validate leverage as a number; reject/round fractional input with a message instead of stripping characters.
3. Parse thousand separators everywhere; block blank/zero/garbage TP/SL with the same clear errors other fields show.
4. Guarantee est. fill ≤ max buy price; warn on partial fill/rejection when depth is insufficient.
5. Make tier table and margin preview agree; warn when effective leverage changes.
6. Warn that non-crossing IOC orders will cancel; keep TP/SL off after reduce-only until re-enabled.
7. Safer defaults: lower default leverage, market-order confirmation ON.

**Payout address (Base USDC):** 0x089bd78Aec1F8942de1B08E8b4d46C10d2252db0
