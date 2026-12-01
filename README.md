# Independent Technical & Quantitative Due-Diligence Report: `liquidity-migration`

> [!IMPORTANT]
> **Prepared for:** Scott Phillips  
> **Subject:** Repository, Strategy Suite, Live Operations, and Role-Readiness Audit  
> **Candidate Background:** Second-year Computer Science student, University of Glasgow; 8-month build (`2026-04-05` to `2026-12-01`)  
> **Audit Posture:** Independent, adversarial, evidence-bound, zero advocacy. Every figure below is extracted directly from committed code, git history, `research/ledger/`, backtest parquets, live host telemetry (`2026-12-01 21:45 UTC`), and mainnet state backups. Proprietary signal formulas, external data sources, exact thresholds, and live ticker positions are redacted in this public summary and available in full during private review.

---

## 1. Executive Verdict

**Is the candidate ready to be handed an independent Portfolio Manager book today? No.**

Handing institutional capital to an untested book with **`$1,078.35 USDT`** of freshly funded live equity, **zero truly prospective out-of-sample days** on the four live sleeves, **one week of live Sleeve 2 (`XS Trend`) trading** (`-$2.72` across `47` closed trips during pre-deposit micro-lot testing), and a **567k-LOC codebase heavily co-authored by AI coding agents** would be a risk-management mistake.

**Should you hire him in a structured, supervised capacity? Conditional Yes — high-upside Junior Quant Developer / Junior Quant Researcher / Ring-Fenced Sub-PM Incubator (`$10k–$25k` test allocation).**

What separates this pitch from typical independent quant applications is not a proven Sharpe-3.5 live track record—that does not exist yet. What stands out is **production-first engineering discipline and intellectual honesty**: he built a unified single-engine Rust live/simulator architecture (`ec-host` / `ec-sim`) designed from the start to run real capital safely, executed live on Bybit mainnet at a verified **92.2% maker fill rate**, and built an anti-contamination research firewall that **refuses to hide his own backtests' flaws** (explicitly labeling his own strategies `prospective: no day` and `status: diagnostic`, and killing his own ML execution model and v2 alpha tweaks when they failed holdout).

### Scorecard

| Dimension | Grade | Summary Assessment |
| --- | --- | --- |
| **Systems & Execution Engineering** | **B+** | Production-first Rust live/sim core (`197k` prod LOC, `2,658` unit/E2E tests), bit-exact replay, live Bybit mainnet `92.2%` maker fills. Deducted for large AI-authored surface area and single-venue Bybit lock-in. |
| **Research Governance & Honesty** | **A-** | Cryptographically pinned `trials.jsonl` (`1,542` trials), preregistration enforcement, placebo/latency/plateau checks, documented graveyard of killed ML/carry ideas (`physics_facts.md`). Still bypassed in practice by staging ungraded `2.5x` sizing. |
| **Strategy Alpha & Scalability** | **C+** | Economically plausible crypto mechanisms with low pairwise correlations (`-0.05` to `+0.25`), especially Sleeve 2 (`XS Trend`) on liquid majors. Undercut by `0` prospective OOS days, short-squeeze/delisting tail concentration in Sleeve 1, bar-level 5Y fills, and a hard `$50k–$250k` capacity ceiling (Sleeve 4 caps under `$1k`/slot). |
| **Live Production Track Record** | **D** | Too short to prove alpha. Live account holds `$1,078.35 USDT` as of `2026-12-01` (`13` open Sleeve 2 positions, `+$0.24` unrealized, `+$0.81` 24h rolling net) after one active week on Sleeve 2 (`47` closed trips, `-$2.72` net on pre-deposit sizing). Proves execution plumbing works; proves nothing about edge yet. |
| **Standalone PM Readiness** | **C-** | Not ready for autonomous risk ownership. Jumping straight to `5x`-leverage `2.5x` equal-risk sizing before live validation across all four sleeves shows aggressive risk appetite that needs senior PM oversight. |

---

## 2. The Candidate & The AI-Engineering Reality

Any principal inspecting the private repository will notice immediately that its scale reflects heavy AI-agent acceleration alongside human architecture:

| Metric | Verified Value |
| --- | --- |
| Timeline | `2026-04-05` to `2026-12-01` (8 months) |
| Total commits | `5,629` (`~23 commits/day` average; peak `1,507` commits in Nov 2026) |
| Git author breakdown | `rob435`: `2,870` · `Claude`: `2,041` · `Test`: `712` · other: `6` |
| Rust codebase (`engine/`) | `438,508` LOC across `700` files (`~197k` prod LOC, `~242k` test LOC, `2,658` `#[test]` functions) |
| Python & Shell (`fleet/`, `scripts/`, `research/`, `tests/`) | `125,332` LOC across `407` files |
| Total repository size | `~566,575` LOC |

**Honest Interpretation:**
- **Do not mistake `438k` lines of Rust for 8 months of solo hand-typed systems code.** Over 36% of commits are explicitly authored by `Claude`, `AGENTS.md` governs multi-agent workflows, and the November sprint (`1,507` commits) relied heavily on AI coding agents for implementation, adversarial code audits, and test generation.
- **Do not dismiss it as "vibe-coded slop" either.** AI agents cannot spontaneously produce a coherent 20-crate Rust event-sourced engine with Bybit mainnet venue parity (`27` probed behaviors matching `ec-mock`, `0` divergences), live-to-sim bit-exact parity soak tests, strict workspace panic/slice lints, and a zero-import prod-vs-research firewall without a human architect setting invariants, catching edge-case bugs, and auditing outputs.
- **The exact risk you must test in interview:** **Operational comprehension debt.** When a `197k`-LOC Rust engine stalls, latches on drift, or double-spends margin at 3:00 AM UTC with firm capital on the line, can the candidate debug the core state machine (`ec-core`, `ec-orders`, `ec-risk`, `ec-exec`) from first principles without an LLM? (See Section 7 for exact live-debugging probes.)

---

## 3. Live Track Record Audit (Verified Live Account & Last-Week Sleeve 2 Performance)

Everything in backtest land is hypothesis until capital hits the order book. Below is the exact state read directly from the live Tokyo host at **`2026-12-01 21:45 UTC`** and the latest mainnet state backups:

- **Live account snapshot (`2026-12-01 21:45 UTC`):**
  - **Equity:** **`$1,078.35 USDT`** (`$1,062.44 USDT` available)
  - **Active exposure:** **`13` live positions**, all in Sleeve 2 (`XS Trend`) across liquid perpetuals
  - **Current open / 24h P&L:** `+$0.24 USDT` unrealized on Sleeve 2 (`-$0.008` closed net since today's funding reset); **`+$0.81 USDT`** 24h rolling net; `0` replica divergence, `0` lost order records.
- **Last 7 days of live Sleeve 2 (`XS Trend`) performance (`2026-11-25` to `2026-12-01`):**
  - Sleeve 2 is the only sleeve that has traded live over the past week (`47` closed trips, `115` fills). Most of those 7 days ran on pre-deposit test equity where Bybit's venue minimums distorted position sizing before today's step-up to `$1,078.35 USDT`.
  - **7-day closed trips (Sleeve 2):** `47` trips, gross `-$2.54 USDT`, fees `$0.18 USDT`, net **`-$2.72 USDT`** (`Nov 25: -$0.01`, `Nov 26: -$0.58`, `Nov 27: -$0.41`, `Nov 28: +$0.18`, `Nov 29: -$0.90`, `Nov 30: -$0.60`, `Dec 1: -$0.39`).
  - **Live execution telemetry (`115` mainnet fills on Sleeve 2):**
    - **`92.2%` maker fill rate** via the Rust adaptive passive/paced execution worker
    - **`-2.48 bp` mean / `-2.12 bp` median 10-second post-fill markout** (`n = 70` measured fills)
- **Other three sleeves:** Sleeve 1 has `0` live recorded fills over the past week; Sleeves 3 and 4 were wired live on `2026-11-29` (`<48h` ago) with `0` fills yet.

> [!CAUTION]
> **Bottom line on live track record:** The live engine is armed, healthy, and actively holding `13` positions on `$1,078.35 USDT`, and the past week of live Sleeve 2 fills confirms real Bybit mainnet execution at `92.2%` maker with `-2.48 bp` 10s adverse selection. However, one week on a single sleeve—mostly at pre-deposit sizing—provides **no statistical proof of live alpha yet**.

---

## 4. Strategy & Alpha Audit

### 4.1 Portfolio Overview (Canonical 5-Year Bars Benchmark: `2022-01-01..2026-11-28`)

The portfolio combines four distinct rules on Bybit USDT linear perpetuals. All figures below are from the canonical `2026-12-01` **fixed-base `$10,000`** bars-tier benchmark at `2x` equal-risk weighting (`5x` leverage, **100% taker crossing at VIP-0 `5.5 bp` fees**—conservative on fees, optimistic on tick-level slippage):

| Sleeve | Archetype *(exact rules redacted)* | 5Y Net (`$10k`) | Raw SR / DD | DEV `22–24` SR | VAL `2025` SR | HO `2026` SR | Trades / Win% | Net bps / Notional | Funding Share of Net | Top-5 Sym Share | Ledger Grade & Checks (`S/M/L/P`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Sleeve 1 (`Breakout`)** | Long-only regime-gated vol-adjusted breakout on liquid alt perps | `+$16,230` | `+1.93` / `-19.4%` | `+2.31` | `+1.08` | `+1.95` | `1,588` / `38.8%` | `+261 bp` | `21.4%` (`+$3.5k`) | **`37.9%`** | **`SHIP`** (`++++`), diag, `real=47%` |
| **Sleeve 2 (`XS Trend`)** | Intraday cross-sectional L/S trend in liquid majors, inv-vol & vol-regime scaled | `+$14,671` | `+2.33` / `-9.4%` | `+2.02` | `+2.26` | `+3.22` | `7,043` / `43.9%` | **`+84 bp`** (`+9 bp`/trade peak) | `7.5%` (`+$1.1k`) | `34.6%` (majors) | **`KEEP`** (`+x++`), diag, placebo `CAP_EXC` |
| **Sleeve 3 (`Positioning Fade`)** | Daily dollar-neutral L/S fade on an external venue positioning series | `+$11,959` | `+1.87` / `-14.1%` | `+1.64` | `+1.82` | `+2.59` | `3,434` / `42.6%` | `+115 bp` | **`40.6%`** (`+$4.9k`) | **`45.1%`** | **`KEEP`** (`+xx+`), diag, late/placebo `CAP_EXC` |
| **Sleeve 4 (`Event Short`)** | Event-driven short fade on external spot-listing catalysts (hard per-slot notional cap) | `+$10,770` | `+1.84` / `-14.0%` | `+1.08` | `+2.19` | `+3.51` | `181` / `70.7%` | `+662 bp` | `-21.8%` (`-$2.3k`) | `19.7%` | **`KEEP`** (`+xxx`), **TAINTED** `CAP_EXC` |
| **Combined 4-Sleeve** | Equal-risk (`1:1:1:1` risk budget; pairwise corr `-0.054` to `+0.253`) | **`+$54,083`** | **`+3.52`** / `-16.3%` | `+3.07` | `+3.50` | `+4.79` | `12,189` / `43.4%` | `+155 bp` | `13.1%` (`+$7.1k`) | — | Diagnostic portfolio (`$10k` fixed) |

![5-Year Cumulative Return & Drawdown by Sleeve](assets/equity_curves_4sleeves.png)

---

### 4.2 Six Critical Quantitative Red Flags (What You Should Tear Into)

#### 1. Zero Truly Prospective Out-of-Sample Days
The `2025` (`VAL`) and `2026` (`HO`) columns above **look** like out-of-sample stability—even improving to Sharpe `4.79` in 2026. **Do not be fooled.** Git history proves all four live strategy configs were created and finalized between **`2026-10-28` and `2026-11-29`** *with full visibility of 2022–2026 data*.

To his credit, the candidate's own grading tool (`ec run`) prints the exact truth on every single sleeve: **`prospective: no day: an earlier look read every one`**, across **`1,542` logged trials** in `trials.jsonl` (`182` trials of Sleeve 1 alone). The "rising Sharpe from 2022 to 2026" is a classic signature of regime-recency selection bias—especially in Sleeve 4 (`5` trades in 2022 and `12` in 2023 vs `129` in 2025–2026).

#### 2. Sleeve 1 (`Breakout`) Alpha Is Heavily Concentrated in Violent Short-Squeeze / Delisting Tails
On paper, Sleeve 1 is the *only* sleeve that graded `SHIP` (`4/4` checks pass). Under the hood, it is arguably the most fragile:
- **Bayesian reality check:** Random turnover-matched long draws in Sleeve 1's own placebo test scored `t = +0.29` to `+2.47` (`67%` of Sleeve 1's raw `t = +4.27` is structural universe drift). After docking for selection inflation and matched placebos, the engine's own belief model assigns Sleeve 1 only a **`47%` probability of being a real edge** (`believed Sharpe = 0.41`, needing `2,218` live days to reach 90% confidence).
- **Outlier & delisting dependence:** **`37.9%` of 5-year net P&L comes from just 5 symbols**, including its #1 and #2 winners (`+$2,071` and `+$1,841` on 4 trades each—the latter including a contract `delivery` settlement during an infamous 2025 delisting short squeeze).
- **Hidden funding-squeeze mechanism:** A *long-only* breakout strategy collecting **`+$3,470` in positive funding** (`21.4%` of net P&L) is implicitly harvesting extreme negative-funding short squeezes on low-float altcoins. In live execution at institutional size, entering those squeezes carries severe slippage and ADL (auto-deleveraging) risk that 1h bars cannot model.

#### 3. Asymmetric Belief Inflation & Unverified Grading of Staged `2.5x` Configs
- All four canonical runs carry **`status: diagnostic`** (not `graded`) due to archive `FUNDING_GAP` / `LIQUIDITY_UNKNOWN` warnings (`5–8` fills / `6–7` holds) and `CAPACITY_EXCEEDED` on Sleeve 4.
- Worse, because `11/20` (Sleeve 2), `16/20` (Sleeve 3), and `13/20` (Sleeve 4) placebo draws hit `CAPACITY_EXCEEDED` at `$10k`, their placebo checks **FAILED** (`KEEP` instead of `SHIP`), which caused their Bayesian belief engine to fall back to **unmatched** `z`-scores—inflating their reported `real` probabilities (`98%–100%`) relative to Sleeve 1 (`47%`).
- Finally, the candidate has staged **uniform `2.5x` equal-risk sizing** for release **without running a canonical regrade at those weights** (the ledger only covers `2x` ERC; `docs/research/registry.md` explicitly flags all four sleeves as `(prior config)`).

#### 4. The 5-Year Execution Bridge Is Incomplete
- All 5-year results run on **1-hour bar closes** (assuming 100% taker crossing at `5.5 bp` fee + simplified impact, with zero tick-level queue dynamics or L2 book depth).
- Tardis L2 order-book archives cover only `2025-07` through `2026-10`, and an attempt on `2026-12-01` to run a paired 2026 L2 bridge failed due to missing warmup partitions and instrument decimal mismatches. Earlier `2026-11-30` L2 checks passed (`82–100%` maker, `2.0–2.6 bp` effective fee), and live Sleeve 2 fills show `92.2%` maker—**but live 10s markout is `-2.48 bp`**, meaning passive maker execution is paying real adverse selection that must be tracked against Sleeve 2's razor-thin **`+9 bp` mean net return per peak notional trade**.
- Furthermore, Sleeve 3 (`Positioning Fade`) derives **`40.6%` of its 5Y net P&L (`+$4,848`) from funding** and **`45.1%` from 5 symbols**, and its external positioning poller has never been live-validated over a real trading month.

#### 5. Hard Institutional Capacity Ceiling (`$50k–$250k`, Not `$1M+`)
A 5Y fixed-base AUM capacity sweep (`2x` ERC, 100% taker) across `$1k` to `$1M` shows where the strategies break:

| AUM (`2x` ERC) | 5Y Net P&L | Sharpe | Max DD | Notional >2% Hourly Vol (`CAP_EXC`) | Institutional Verdict |
| --- | --- | --- | --- | --- | --- |
| `$1,079` | `+$6,562` | `+3.66` | `-19.4%` | `~0%` (1 fill) | Personal live scale |
| `$50,000` | `+$223,021` | `+3.17` | `-18.2%` | `0.52%` | **Clean** |
| `$100,000` | `+$431,816` | `+3.08` | `-20.0%` | `1.50%` | **Viable (watch Sleeve 4)** |
| `$250,000` | `+$1,035,580` | `+2.96` | `-21.2%` | `6.53%` | **Degrading; impact understated on bars** |
| `$500,000` | `+$2,011,135` | `+2.88` | `-21.8%` | `14.43%` | **Over-capacity** |
| `$1,000,000` | `+$3,844,705` | `+2.76` | `-22.3%` | **`26.21%`** | **Uninvestable as-is** |

- **Sleeve 4 (`Event Short`) does not scale at all:** It carries a hard per-slot notional cap under `$1,000` (`~$5.4k` max sleeve gross). On a `$1M` book, Sleeve 4 is a rounding error (`0.5%` gross).
- **Bar-tier impact understates real slippage above `$100k`:** At `$250k–$1M`, `6.5%–26.2%` of traded notional exceeds `2%` of trailing hourly turnover. Realistic deployable capacity of this exact 4-sleeve book without redesigning execution/universes is **`$50k–$250k`**, with **Sleeve 2 (`XS Trend`)** carrying the highest scalable capacity (liquid majors).

#### 6. Premature Leverage & Governance Drift
Alongside funding the live account to `$1,078.35 USDT`, the candidate overrode conservative `1x` equal-risk sizing and staged **`2.5x` equal-risk (`5x` leverage, `~4.3x` calm peak gross, `30%` stop-loss per lot, `30%` sleeve loss budget)** as a uniform setting. At `2.5x` ERC, simulated compounding max drawdown hits `-24.4%` on bars *before* accounting for live slippage, flash-crash stop gaps, or regime breaks. In a multi-PM shop with a 10–15% drawdown stop-out, this sizing would get the pod liquidated in its first bad month.

---

### 4.3 What Actually Holds Up (Credit Where Due)

To remain strictly unbiased, several aspects of this strategy suite are **genuinely strong** relative to typical independent pitches:

1. **Sleeve 2 (`XS Trend`) is a real, scalable institutional-style building block:** Intraday cross-sectional momentum on Bybit's most liquid crypto perpetuals with inverse-vol and volatility-regime scaling generated positive Sharpe in **every single calendar year** (`2022: +1.90`, `2023: +1.98`, `2024: +2.36`, `2025: +2.26`, `2026: +3.22`), with its top-5 P&L contributors being liquid majors and balanced long/short contribution (`$4.6k` long / `$10.0k` short).
2. **True multi-strategy diversification:** Daily pairwise correlations across the four sleeves range from **`-0.054` to `+0.253`**. Equal-risk (`1:1:1:1`) matches in-sample Markowitz Sharpe (`3.48` vs `3.52`) with lower drawdown (`-12.8%` vs `-14.9%`).
3. **Supreme VIP Fee Economics (`0 bp` maker / `2 bp` taker) Is a Material Tailwind:** The 5-year VIP-0 (`5.5 bp` taker) backtest paid **`$4,252` in fees on `$10k`** (Sleeve 2 `49%`, Sleeve 3 `30%`, Sleeve 1 `16%`, Sleeve 4 `4%`). If live `~92%` maker execution persists under a firm's Supreme VIP (`0 / 2 bp`) schedule, annual fee drag collapses by **`>90%`** (roughly **`+8% to +10%/yr`** net return lift at `2x` ERC—most dramatically on Sleeve 2, whose `+9 bp`/trade net margin nearly doubles).
4. **Proven discipline in killing bad ideas:** `research/ledger/physics_facts.md` documents the candidate killing retail market-making (`474` trials), `1,184` public theses (`0` survivors), native funding carry (blown up by intraday stops), a distilled Rust MLP execution model (which won 2025 Val at `t=+2.81` and lost 2026 Holdout at `t=-4.19`, then was **deleted from the repo**), and all four v2 alpha tweaks on holdout. Most junior quants quietly ship those.

---

## 5. Infrastructure & Operational Audit

### Strengths (Built Production-First for Real Capital)
The infrastructure was deliberately engineered ahead of scale so it could handle institutional capital without a ground-up rewrite:
- **Single-engine live/sim parity:** `ec-host trade` and `ec run` execute the exact same Rust strategy/order/risk state machine (`ec-core`, `ec-exec`, `ec-risk`, `ec-orders`), tested end-to-end against `ec-mock` (`27/27` probed Bybit behaviors identical) plus a 200-seed adversarial fuzz harness and `$1k–$10M` scale/restart parity tests.
- **Deterministic event log & crash recovery:** Append-only binary log (`ec-log`), streaming snapshot verification, shadow trading (`ec shadow live`), warm seeding, and automatic venue reconciliation on restart.
- **Strict safety & observability hygiene:** Workspace-level Clippy lints banning panics/slices on hot paths, explicit off-engine kill switch (`/kill` and CLI), 11 Grafana alerts + 53 Prometheus rules + Discord controls allow-listed by user ID, automated zero-import boundary between production (`fleet/`) and `research/`, and NTP-disciplined Tokyo deployment (`0.04 ms` RMS clock offset).

### Concrete Gaps Remaining
- **Single-venue concentration:** 100% hard-wired to Bybit USDT linear perpetuals. No Binance/OKX/Hyperliquid abstraction; any Bybit API outage, ADL event, or fee-tier change hits 100% of capital.
- **Unfinished production checklist items (`STATE.md`):**
  - **No venue Cancel-on-Disconnect** (requires institutional tier; engine relies on manual fence + venue stops).
  - **No TPM2** sealing on the Tokyo VPS; host key seals API credentials.
  - **Shared signing key:** `deploy/order_signers` currently reuses one `claude-environment` key across all 5 order namespaces.
  - **Kernel CPU isolation (`isolcpus`/`nohz_full`)** is still unapplied (awaits host reboot).
  - **`failover`, `move`, and no-GitHub recovery paths** are documented and coded, **never exercised on a real host**.
  - **Live doc drift:** Even in the latest commit, `STATE.md` lines 7 and 22–25 still list stale `1x` weights while line 53 lists the newly staged `2.5x` weights—a symptom of high-velocity agentic editing outrunning human review.

---

## 6. Hiring Recommendation & Proposed Structure

### Clear Decision Matrix

| Role Option | Verdict | Rationale |
| --- | --- | --- |
| **Independent PM (`$500k–$5M+` book)** | **HARD NO** | Zero prospective OOS proof, only one week of live Sleeve 2 history (`-$2.72` across pre-deposit micro-lot trips) on a newly funded `$1,078.35` account, `$50k–$250k` strategy capacity cap, unverified comprehension of AI-authored Rust engine under stress. |
| **Junior Quant Researcher / Quant Dev + Supervised Sub-PM Incubator** | **RECOMMENDED** | High-agency builder who already designed for event-driven parity, adverse selection, multiple-testing traps, and production ops far beyond his peer group. Asymmetric option with a hard downside cap. |

### Suggested 90-Day Incubation Terms (If You Proceed)
If you want to evaluate him without risking meaningful firm capital or wasting your time:
1. **Capital & Risk Cap:** Ring-fenced **`$10,000–$25,000`** on your Supreme VIP Bybit sub-account, capped at **`1.0x` equal-risk** (`~0.5x–1.5x` gross, max `10%` hard drawdown kill-switch—*not* his `2.5x` vault setting).
2. **Sleeve Scope:** Run **Sleeve 2 (`XS Trend`) + Sleeve 3 (`Positioning Fade`)** first (and optionally Sleeve 1 at half weight with a hard liquidity/delisting filter); drop or cap Sleeve 4 as a research-only curiosity since its per-slot cap cannot scale.
3. **Hard 90-Day Graduation Gates (Prospective OOS):**
   - **Operational:** Zero unscheduled outages, zero unowned position drift, live-to-shadow execution reconciliation within `±5 bps/trade`, maker rate `≥85%`, verified 10s/60s markout ledger.
   - **Statistical:** Positive realized net Sharpe over 90 *prospective* live days, realized slippage within `1.5x` of L2 simulation, and clean comprehension in weekly code/risk reviews.
   - **Research Deliverable:** Produce **one new scalable (`$1M+` capacity) alpha sleeve** or multi-venue (`Binance`/`OKX`) extension under strict frozen preregistration with zero lookahead.

---

## 7. The 45-Minute Tear-Down: Exact Questions to Grill the Candidate

Use these eight questions (with the private repository open) to separate what the candidate genuinely owns from what AI agents wrote:

1. **Whiteboard the Order Path (No Laptop):** *"Walk me through what happens in `ec-core` / `ec-orders` / `ec-exec` when a position flips from short to long while a partial fill is in flight and the private WebSocket drops for 8 seconds. How does your engine prevent double-spending margin or leaving an orphaned venue stop?"*
2. **Attack Sleeve 1's `SHIP` Grade:** *"Your own engine says Sleeve 1 has only a 47% Bayesian probability of being real (`believed Sharpe = 0.41`), `67%` of its `t`-stat comes from matched placebos, `21%` of its P&L is receiving funding while long, and its #2 winner includes a delisting short squeeze. Defend why this deserves a single dollar of firm capital."*
3. **Attack Sleeve 2's Thin Margin:** *"Sleeve 2 averages `+9 bp` net per trade peak notional across `7,043` trades, while your live mainnet fills show `-2.48 bp` 10-second adverse selection. At `$500k` AUM, how much additional market impact before Sleeve 2 goes negative EV even at Supreme VIP `0/2 bp` fees?"*
4. **Confront Zero Prospective OOS:** *"All four live strategy configs were committed between October 28 and November 29, 2026 after `1,542` logged trials. Why shouldn't I assume 2025–2026's Sharpe `3.5–4.8` is pure regime-recency selection bias?"*
5. **Confront the `2.5x` Sizing Jump:** *"You built a strict preregistration and grading firewall—and then immediately staged `2.5x` equal-risk (`5x` leverage) for production without regrading it, while 3 of 4 sleeves still have zero live fills. Why should I trust your risk discipline with my money?"*
6. **Challenge Sleeve 4's Relevance:** *"Why is a strategy hard-capped under `$1,000` per trade sitting in a portfolio you're pitching to a professional PM?"*
7. **Probe Sleeve 3's Funding Dependency:** *"`41%` of Sleeve 3's net return comes from funding and `45%` from 5 symbols. Is this actually a positioning-fade alpha, or a disguised funding-carry trade that will get smoked in a prolonged short-squeeze regime?"*
8. **AI Comprehension Test:** *"Show me one gnarly bug from your November `CHANGELOG` (e.g., cross-zero stale stops or non-commutative slot ordering) and explain the exact root cause and fix without opening Claude."*

---

*Audit compiled directly from private repository state (`2026-12-01`), live Tokyo host status (`2026-12-01 21:45 UTC`), `research/ledger/runs.jsonl` (42 rows), `configs/research.toml` (`1,542` pinned trials), canonical 5-year benchmark artifacts, and mainnet state backups (`2026-11-25` through `2026-12-01`).*
