# Pre-registration: Forward Shadow Test — Bayse 15m Cross-Venue Fade (AMM alts)

**Locked:** 2026-12-19, before any forward data was collected for this test.
**Runner:** `src/forward_shadow_test.py`
**Companion:** `Bayse_15m_Deeper_Dive_and_Shadow_Test.md` (§6 proposed this test), `src/verify_deeper_dive.py` (independent reproduction of that report's numbers).

This document fixes the rule, the endpoint, the sample size and the decision rule **before** the data is collected. Anything not specified here is secondary/diagnostic and cannot change the decision.

---

## 1. Purpose

Confirm or kill one candidate: on Bayse's AMM coins (HYPE, BNB, DOGE), buying the side Polymarket's 15-minute mid favours when it disagrees with Bayse's current Up price by more than 3 cents, holding to settlement.

The test uses **live quotes and live Polymarket prices only**. It never reads Bayse `/price-history` (corrupted from 2026-12-10 ~11:00 UTC; see the package README §4).

---

## 2. Universe and sampling

- **Coins:** `hype`, `bnb`, `doge` only (Bayse `engine == "AMM"`). BTC/ETH are excluded (CLOB, 10% fee).
- **Windows:** all 15-minute windows, 96/day.
- **Two timing points per window** (the two survivors from the dev analysis):
  - **P1** at elapsed **300 s** (= +5 min; Polymarket 600 s before close).
  - **P2** at elapsed **600 s** (= +10 min; Polymarket 300 s before close).
- The logger samples at the target time plus request latency. A sample is **timing-valid** if `|elapsed − target| ≤ 5 s`. Samples outside that are logged but excluded from the primary endpoint.
- Polymarket reference: the 15-minute market for the same coin and window. Required: a two-sided book with `0 < bestBid ≤ bestAsk < 1`; the reference is `pm_mid = (bestBid + bestAsk)/2`, taken from Gamma's `bestBid`/`bestAsk`, falling back to the CLOB book (`/book?token_id=…`) if Gamma's fields are missing.

## 3. Signal and trade

- **Bayse current Up price** `bayse_cur_up` = `currentMarketPrice` from a live **$1 BUY quote** on the Up outcome (AMM mid at quote time).
- `d = pm_mid − bayse_cur_up`.
- **Signal:** buy **Up** if `d > +0.03`; buy **Down** if `d < −0.03`; otherwise no trade.
- **Executable price** `px_exec` = the fee-inclusive per-share price of the **$1 BUY quote on the bought side** (`price` in the quote response; equals `amount / quantity`). For AMM, the 5% fee is embedded in this price — verified against the live quote's `quantity` and `price`. **Do not apply the fee formula a second time.**
- **Primary filter (the cap):** `0.01 < px_exec ≤ 0.50`.
- Every sample is logged, including no-signal and out-of-cap rows, so the unfiltered set can be reported as a diagnostic.

## 4. Outcomes

- Resolution = official Polymarket outcome from the closed Gamma market: `up_won = 1` if the closed Up price ≥ 0.99, `0` if ≤ 0.01, else unresolved (retried). This is the same label source used for the development/holdout analysis.
- `win = up_won` if the trade was Up, else `1 − up_won`.
- **PnL per $1 staked:** `pnl_exec = win / px_exec − 1` (fee already embedded in `px_exec`). Mid-based PnL (`win/px_mid × (1 − 0.05·max(1−px_mid, 0.5)) − 1`) is logged as a secondary diagnostic only.

> Note on the report's §6 formula: `win / exec_price × (1 − 0.05·max(1−px, 0.5)) − 1` applies the AMM fee to a price that already includes it, understating PnL by roughly the fee (~1–2.5%). This pre-registration uses the executable quote as-is.

## 5. Primary endpoint (the only decision metric)

**Pooled equal-weight mean `pnl_exec` per $1 across all resolved, timing-valid, capped (px_exec ≤ 0.50) trades from P1 and P2 combined.**

- One observation per trade. No weighting by stake, no compounding, no bankroll simulation in the decision.
- Confidence interval: **day-clustered bootstrap** over UTC days (resample days with replacement, 10,000 resamples, seed 20261219). If fewer than 10 day-clusters exist, report an iid bootstrap and mark the interval unreliable.
- One-sided decision uses the **two-sided 95% CI lower bound** (2.5th percentile of the day-clustered bootstrap distribution).

## 6. Sample size and single-look decision rule

- **N = 1,700 qualifying resolved capped trades** (P1 + P2 pooled).
- **No interim decision.** Do not stop early on a good or bad run. Progress reports may show accrual counts and the current mean, but they are not decisions.
- At N = 1,700, one analysis:
  - **GO** if `mean pnl_exec > +0.03` **and** the day-clustered 95% CI lower bound > 0.
  - **KILL** if `mean pnl_exec ≤ +0.01`.
  - **INCONCLUSIVE** otherwise → one-time pre-specified extension to **N = 3,400** with the same rule. At 3,400: **GO** if `mean > +0.03` and CI lower bound > 0; otherwise **NO-GO**.
- The data collection runs continuously; the decision is read only when the resolved primary count reaches 1,700 (then 3,400 if extended).

### Power and time (honest arithmetic)

From the out-of-sample capped trades in the package (test + valid holdout, n=825): per-trade SD ≈ 1.96, day-cluster ICC ≈ 0.003 → design effect ≈ 1.21.

- At N = 1,700, the standard error of the mean is ≈ 5.2% per $1. The binding GO condition (CI lower bound > 0) requires an observed mean of roughly **+10%** or more.
- Approximate power at N = 1,700: ~80% if the true effect is ≈ +13–14%; ~60% at +10%; ~45% at +8%. 1,700 is **not** a 3-point-edge design.
- At N = 3,400: ~80% power at ≈ +10%; still < ~60% at +8%.
- Observed capped signal rate in dev: P1 37.2/day + P2 28.3/day ≈ **65/day**. So N = 1,700 is ≈ **26 days (3.5–4 weeks)**, not 2–3 weeks; N = 3,400 is ≈ 7–8 weeks.
- If the result is NO-GO at 3,400, the correct conclusion is "not demonstrated at this sample size", not necessarily "no edge". If GO, it is still only a green light for small fixed-stake real-money validation with a kill switch.

## 7. Diagnostics (reported, never used to change the decision)

- Unfiltered set (all signals, no cap), P1-only, P2-only, per-coin breakdowns.
- Hit rate, mean buy price, mean PnL, max losing streak, max drawdown of cumulative per-$1 PnL, day-level means and positive-day share.
- Execution friction: `px_exec / px_mid − 1` (quote premium over mid), quote latency (`quote_resp − quote_req`; the Bayse API returns no quote timestamp, so client-side latency is the logged proxy), and the $10-quote price impact on signal sides.
- Data-quality counts: samples, missing PM book, Bayse quote errors, non-AMM or fee ≠ 5 events, timing-invalid samples, unresolved rows.

## 8. Exclusions and data integrity

- Exclude from the primary endpoint: timing-invalid samples, missing PM two-sided book, Bayse quote error, engine not AMM or `feePercentage != 5`, unresolved rows, `px_exec` outside (0.01, 0.99).
- Log every sample including failures; never delete rows. De-duplicate only on `(coin, ws, timing_point)`.
- Do not change coins, timing points, threshold, cap, formula, endpoint or decision rule after the start. If the venue mechanics change (fee percentage, engine, API shape), stop and document rather than adapting the rule.
- Never use Bayse `/price-history` as a live signal.

## 9. How to run

```bash
# 1. sanity-check live connectivity (no writes)
python src/forward_shadow_test.py --check

# 2. run the logger (writes data/forward_shadow_test.csv + data/forward_shadow_raw.jsonl)
#    --end-date is optional; default is 40 days from start
python src/forward_shadow_test.py --run --end-date 2027-01-31

# 3. resolve pending outcomes (also done automatically during --run)
python src/forward_shadow_test.py --resolve

# 4. status / pre-registered endpoint report (safe at any time; does not decide before N=1,700)
python src/forward_shadow_test.py --analyze

# 5. offline self-test of the analysis code (no network, no workspace files)
python src/forward_shadow_test.py --selftest
```
