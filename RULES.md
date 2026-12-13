# VouChain — Complete System Rules

**Source of truth for current mechanism** (aligned with `vouchain_simulator.html`, `vouchain-schema.html`, `vouchain-concept-paper.md`).

**Voucher pay (plain English):** vouchers are paid from **real repaid interest**, weighted by **capital at risk**, and **only after** they prove they brought in a repaid loan. That is the work — not printing cash.
Prototype numbers are **policy defaults**, not sacred optima.

---

## 0. Purpose (one line)

People vouch with real capital → repayments build a shared **Reserve** and a digital reputation asset **Cr** → Cr holders can **sell Cr to the Reserve for cash** and later **buy it back** — so DeFi credit need not start from over-collateralization alone.

---

## 1. Core assets

| Asset | Rule |
|-------|------|
| **Deposit $** | Real cash a participant puts in. Can be locked to vouch or withdrawn if free. |
| **Cr** | Reputation / credit asset. Minted from **recognized** interest. **Not money.** Not spent like a fee. |
| **Idle Cr** | Cr not on an open sell/buyback. Earns βCr (age-weighted). **Also = ρB / wait vote weight.** |
| **Sold Cr** | Cr on an open sell/buyback. No idle yield until returned. |
| **Vault R** | Cash in the Reserve. **Sell debits the vault** (no printing). |
| **L** | Cash out on open Cr sell/buybacks. |
| **R_gross** | `vault + L`. Sell: vault↓ L↑ (gross unchanged). |
| **Sell line `σ·R_gross`** | Max L (`L ≤ σ·R_gross`). Example: gross=$1000, σ=50% → $500. |
| **Cr backing `(1−σ)·R_gross`** | Sets **base Cr value**. Redeem pays against this claim (vault debit, sell-line invariant held). |
| **Base Cr value** | `backing / totalIdleCr` — redeem price. **Not** sell/buyback price. Idle ≈ 0 → n/a. |
| **U (sell)** | `U = L / (σ·R_gross)` (capped at 1). |
| **R shares (`rHeld`)** | Optional ledger of $ that funded R (not used for votes). |
| **Yield accounts** | `pendingInterest`, `pendingCreditYield`, `claimedInterest`. |

---

## 2. Participants & accounts

Each participant may hold:

- `deposit` + `claimedInterest` (cash book)
- `interestPaid` → **Cr face** (`Cr = interestPaid`)
- `pendingInterest` / `pendingCreditYield`
- `rHeld` / optional `rhoBVote` / optional `waitVote`
- `borrowed` (Tier‑1 cash received; Tier‑2 is **not** booked as personal debt)

**Two books:** Cr (standing) and Yield (cash).

---

## 3. Deposit / withdraw

1. Anyone can **deposit** cash under a name.  
2. **Free balance** = deposit + claimedInterest − capital locked in active vouches.  
3. **Withdraw** only free balance.  
4. Capital locked behind active Tier‑1 loans **cannot** be withdrawn until those loans repay (or default settles against the voucher).

---

## 4. Tier 1 — Vouched lending

### 4.1 Origination
1. Voucher must have enough **free** deposit.  
2. Voucher locks `P` behind a **named borrower** (not self).  
3. Voucher sets private rate **ρV**.  
4. Borrower receives `P` cash.  
5. Loan gets a **repay wait** from idle-Cr governance: `dueTick = open + waitTicks`.  
6. If borrower **defaults** (cannot pay), voucher loses locked capital. **No Reserve bailout. No contagion into R.**

### 4.1b Wait timeout → forced Reject
Idle Cr holders vote **how long** Tier‑1 may stay open (see §5).  
If the borrower has **not repaid by `dueTick`**:

| Case | Settlement |
|------|------------|
| Borrower can pay | Auto-collect + **Reject** path (voucher gets interest as cash, **no Cr**, pending forfeited) |
| Borrower cannot pay | **Default** — voucher loses lock; still **no Cr** (Reject-like for the commons) |

After the wait expires, **Accept is blocked** — only Reject (or default) remains.

### 4.2 Repayment — voucher chooses Accept or Reject ρB tax
Borrower always pays interest `I = ρV · P` (if paying on time).  
The **backing voucher (lender)** then chooses (only while still inside the wait):

| Choice | What happens |
|--------|----------------|
| **Accept ρB tax** | Communal path: tax recognized interest into the commons → voucher **earns Cr** |
| **Reject ρB tax** | Voucher **keeps all interest as cash** → **no Cr**, no Reserve cut, no shared pool from this loan |

```
I      = ρV · P
I_rec  = min(ρV, ρB) · P     # used only if Accept
I_exc  = max(ρV − ρB, 0) · P # used only if Accept
```

**If Accept:**

| Slice | Destination |
|-------|-------------|
| `αV · I_rec` | → **Reserve R** (the ρB tax path) |
| `(1 − αV) · I_rec` | → **voucher yield pool** |
| `I_rec` | → **backing voucher’s Cr** (credit / reputation mint) |
| `I_exc` | → **backing voucher cash** (private premium; no extra Cr) |

Also: loan rate enters **ρB history** (fallback governance). Voucher’s new Cr raises **idle Cr** → ρB vote weight.

**If Reject:**

Reject means the voucher treated this deal as **plain P2P** — they opted out of the commons for this loan.

| Slice | Destination |
|-------|-------------|
| Full `I = ρV · P` | → **backing voucher cash only** (interest from *their* borrower) |
| Cr | **not minted** |
| Reserve from this interest | **unchanged** |
| ρB history | **not updated** |
| Their **pending** yield from others | **forfeited** — redistributed to other eligible vouchers (by yield weight). If none → R |

They do **not** claim network pending. Keeping pending while Rejecting would let them harvest commons yield without contributing.

**Tradeoff:** Reject = own-loan interest as cash only, like offline P2P. Accept = contribute ρB tax path → earn **Cr** + may claim pending from the network.

Prototype: **αV = 0.20**.

### 4.3 Exclusion (anti-self-dealing)
On **Accept**, the backing voucher is excluded from that loan’s shared yield pool, then may **claim** their pending from others.

On **Reject**, pending is **not** claimed — it is forfeited and re-split to other eligible vouchers.

### 4.4 Shared yield weights
Other active vouchers split the pool by:

```
VoucherYieldCap_k    = (1 − αV) · min(ρV_k, ρB)
VoucherYieldWeight_k = Locked_k · VoucherYieldCap_k
```

- ρV below ρB → lower Cr mint, lower R contribution, **lower** shared-yield rights.  
- ρV at ρB → full communal recognition for that rate.  
- ρV above ρB → excess is **private only**; no extra shared-yield rights.

### 4.5 Pending → claimed (Accept only)
Shared voucher yield accrues as **pending** while you are an active voucher in the commons.  
On **Accept**, pending becomes **claimed** when your own borrower repays.  
On **Reject**, pending is forfeited to other eligible vouchers (plain P2P = no network claim).

### 4.6 Orphan pool
If no eligible other vouchers, yield pool (including forfeited pending) → **Reserve R**.

---

## 5. System base rate ρB (governance)

### 5.1 Who votes
**Idle Cr holders** — weight = **idle Cr currently held** (`Cr face − Cr sold`).

### 5.2 How weight moves
| Event | Effect on vote weight |
|-------|------------------------|
| Accept tax → Cr mint | Idle Cr ↑ → weight ↑ |
| Sell Cr | Idle ↓ → weight ↓ (sold Cr does not vote) |
| Buyback success | Sold Cr returns to idle → weight ↑ |
| Redeem at base | Idle burned → weight ↓ |

### 5.3 Vote formula
```
ρB = Σ (idleCr_i · vote_i) / Σ idleCr_i     # over voters with idleCr > 0 only
```
- Abstain (`vote = null`) → not counted.  
- Idle Cr = 0 → weight 0 even if a vote is stored.  
- **No votes** → fallback:

```
ρB = principal-weighted average of completed vouched rates
```

### 5.4 What ρB controls
- Size of `I_rec` vs `I_exc` on Tier 1  
- Voucher shared-yield caps (`min(ρV, ρB)`)

### 5.5 Tier‑1 repay wait (same voters)
Idle Cr holders also vote **wait ticks** for vouched loans:

```
waitTicks = round( Σ (idleCr_i · waitVote_i) / Σ idleCr_i )
```

- Bounds (prototype): 1–30 ticks.  
- No wait votes → default **5** ticks.  
- Snapshotted onto each new Tier‑1 loan at open (`dueTick = open + waitTicks`).  
- Unpaid by deadline → **auto Reject** (or default if insolvent) — see §4.1b.

---

## 6. Reserve split — sell line vs Cr backing

Reserve `R` is split by allocation rate **σ** (prototype **σ = 50%**):

```
SellBucket   = σ · R              # available for sell / buyback (L)
BackingPool  = (1 − σ) · R        # backs idle Cr (not for new sells)
BaseCrValue  = BackingPool / TotalIdleCr
```

**Example:** R = $1000, σ = 50%, idle Cr = 2000  
→ sell line = $500 (max L)  
→ backing = $500  
→ base value = $500 / 2000 = **$0.25 per Cr**

When the sell line is fully lent (`L = $500`), further sell/buyback stops. The remaining **$500 backing** still supports idle Cr at base value.

Idle Cr may **redeem at base value** (burn Cr → take pro-rata cash from backing). That lowers R and raises base value for remaining Cr holders.

Utilization for credit pricing uses the sell line:

```
U_sell = L / (σ · R)
```

---

## 7. Tier 2 — Sell Cr / buyback (not “spend Cr”)

### 7.1 Conceptual rule
Credit is **sell Cr to Reserve now, with a timed option to buy Cr back** — not conventional over-collateral borrow, and not burning Cr.  
Separate path: **redeem at base value** against the backing slice (no buyback option).

### 7.2 Open (sell)
1. Only **idle Cr** can be sold.  
2. Cash out uses the **sell line only** (`σ·R`), never the backing slice:

```
B = min( SoldCr · Arc(U) · Slip(SoldCr),  Headroom,  SoldCr · q_max )

Arc(U)   = (1 − U²)^0.7
Slip(c)  = max(0, 1 − c / (2 · SellBucket))
Headroom = σ·R − L
U        = L / (σ·R)
q        = B / SoldCr
```

3. **Anti-print:** `q ≤ q_max = 1` (cash per Cr ≤ interest that minted that Cr face).  
   Note: `αV` is a **tax into R**, not the sell cap. Selling above αV is allowed; selling above full I_rec (`q > 1`) is printing.  
4. Sold Cr leaves idle → open position counts toward **L**.  
5. Cash credits the seller’s deposit book. Tier 2 is **not** marked as personal debt.  
6. A **buyback term** starts (prototype: ~5 ticks).

### 7.3 Close (buyback) — success
Holder pays `B + I` where:

```
I = ρC · B
ρC(U) = 0.05 + 0.20 · U_sell     # U_sell = L/(σ·R)
```

Interest split (**three-way**, with safety cap):

```
αC + βV + βCr = 1

R            += αC · I + max(0, βV·I − αC·I)   # βV cannot exceed αC; excess → R
Voucher pool += min(βV · I, αC · I)
Idle-Cr pool += βCr · I
```

Prototype: **αC = 0.30**, **βV = 0.50**, **βCr = 0.20**.

On success:
- Sold Cr **returns** to idle  
- Payer mints **+I Cr** (standing grows by interest paid)  
- Cr **freshness renews** (age reset)  
- Payer may claim their `pendingCreditYield`  
- Sold Cr returns to idle (vote weight returns with it)  


### 7.4 Missed buyback / expiry
- Sold Cr is **not returned** (forfeited / standing destroyed for that slice)  
- Open cash position settles against Reserve rules (sim: debit R for open cash)  
- Tier 2 is **not** a free option on communal cash  

### 7.5 Redeem at base value (backing path)
Not a sell/buyback. Holder burns idle Cr and withdraws cash from **backing**:

```
cash = CrRedeemed · BaseCrValue
R   -= cash
Cr  -= CrRedeemed
```

Redeem is capped so the sell-line invariant still holds after the vault debit:

```
L ≤ σ · (vault − cash + L)
```

If the sell line is already full (`L = σ·R_gross`), redeemable cash is **$0** until buybacks return cash to the vault. Base value for remaining idle Cr then recomputes from the new backing / idle stock.

### 7.6 Exclusion on credit-side pools
- Buyback **payer excluded** from that event’s voucher-pool share and idle-Cr pool share (same anti-self-dealing spirit).

### 7.7 Orphan credit pools
If no eligible recipients → remainder → **R**.

---

## 8. Cr yield age-decay

1. **Cr quantity does not decay.**  
2. What decays: right to share in **βCr** (idle-Cr yield).  

```
AgeFactor = 2^(−age / halfLife)     # prototype half-life = 8 ticks
IdleCrYieldWeight = IdleCr · AgeFactor
```

3. Only **idle** Cr participates in βCr.  
4. Successful **sell → buyback** renews freshness to 1.  
5. Purpose: discourage permanent hoarding; renewal requires using Cr (and paying ρC into the commons).

---

## 9. Reserve R — what it is for / not for

**R is for:**
1. Permanent tax from Tier 1 (`αV · I_rec`)  
2. **Sell line `σ·R`** — liquidity for Cr sell/buybacks (`L ≤ σ·R`)  
3. **Backing `(1−σ)·R`** — base value for idle Cr + redemptions  
4. Recovering buyback cash + αC (and βV excess)  
5. Price/quantity throttle on the sell line (ρC↑ and sell size↓ as U_sell↑)  
6. Fallback sink for orphan yield pools  

**R is not for:**
- Bailing out Tier‑1 defaults  
- Equating to TVL / total deposits  
- Letting sell/buyback drain the Cr-backing slice  
- Treating Tier 2 as ordinary personal debt

---

## 10. Rates summary

| Rate | Who sets it | Role |
|------|-------------|------|
| **ρV** | Voucher per loan | Borrower price; also caps that voucher’s shared-yield rights |
| **ρB** | Idle-Cr vote (else history) | Communal recognition ceiling |
| **Tier‑1 wait** | Idle-Cr vote (else 5 ticks) | Repay deadline; miss → auto Reject |
| **ρC** | Function of U_sell | Buyback premium / credit-side interest |
| **σ** | Protocol param (prototype 50%) | Share of R for sell line; `(1−σ)` backs Cr |

---

## 11. Bootstrap / anti-farm constraints (design rules)

1. Fake vouch loops still pay **αV into R** permanently.  
2. Face Cr minted ≠ withdrawable cash.  
3. Sell cash bounded by R headroom, U compression, and `q ≤ 1`.  
4. Large fake Cr against thin genuine base → high U → Cr cash value compresses.  
5. Idle farmed Cr loses **βCr rights** over time unless renewed via sell+buyback (which pays ρC).  
6. Community captures tax on mint **and** interest on use.

**Simulator — Cr farm lab** (left panel): run sock-puppet scenarios (2 wallets, 5 wallets, farm-then-genuine, Reject control). Board resets first. Report shows face Cr vs max sellable cash vs stranded claim.

---

## 12. Prototype parameters (simulator defaults)

| Symbol | Value | Meaning |
|--------|------:|---------|
| αV | 0.20 | Recognized vouched interest → R |
| αC | 0.30 | Buyback interest → R |
| βV | 0.50 | Buyback → vouchers (capped ≤ αC) |
| βCr | 0.20 | Buyback → idle Cr holders |
| σ | 0.50 | Sell-line share of R; `(1−σ)` = Cr backing |
| q_max | 1.00 | Anti-print ceiling |
| ρC | 0.05 + 0.20·U_sell | Buyback rate |
| Cr half-life | 8 ticks | βCr age decay |
| Buyback term | 5 ticks | Option window |

---

## 13. Lifecycle (happy path)

```
Deposit
  → Vouch (lock $ @ ρV)
  → Borrower repays
      → Voucher ACCEPTS ρB tax → R grows · Cr minted · yield to others
         or REJECTS → keep all interest cash · no Cr
  → (optional) idle-Cr holders vote ρB
  → Holder sells idle Cr → cash from R (q≤1, U limits)
  → Holder buys back within term (cash + ρC)
      → Cr returned + Cr minted · freshness renewed
      → interest → R / vouchers / idle-Cr holders
  → Withdraw free cash when unlocked
```

---

## 14. Companion files

| File | Role |
|------|------|
| `RULES.md` | This checklist — every rule |
| `vouchain-concept.html` | Plain-language concept |
| `vouchain-concept-paper.md` | Longer draft + attack notes |
| `vouchain-schema.html` | Diagrams |
| `vouchain_simulator.html` | Playable demo |
| `FUNDRAISING.md` | Donate address |
| `DONORS.md` | Donor thank-you list |

---

*If a rule in code and this doc disagree, treat the simulator formulas as the live prototype and update this file.*
