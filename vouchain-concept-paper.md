# VouChain — Concept Paper

Early idea / open prototype — draft notes, not a finished product.  
Shorter read: [`vouchain-concept.html`](vouchain-concept.html) · sandbox: [`vouchain_simulator.html`](vouchain_simulator.html).

---

## 1. Idea

VouChain lets people vouch for each other with real capital at risk, turns successful repayments into a shared reserve and a transferable reputation asset (Cr), and lets Cr holders temporarily sell that reputation to the reserve for cash — with a timed option to buy it back, plus interest that grows their Cr.

---

## 2. Why this exists

Ordinary peer-to-peer lending works when you know someone and lock your own money behind them. It fails when:

- Good borrowers cannot find a voucher fast enough
- Successful repayments do not create **portable standing** for the next loan
- The community has no shared view of how much collective capacity exists
- Losses stay bilateral, but rewards never become a commons

Banks and over-collateralized DeFi solve scale differently (courts, KYC, or crypto collateral). VouChain’s bet is different:

> Keep **entry gated by personal guarantee**, then **graduate** people into borrowing against standing they earned inside the system — without pretending strangers trust each other.

It is a mechanism for communities that already lend on trust (trade circles, diaspora networks, cooperatives, family groups) and want on-chain accounting of who backed whom, what was repaid, and how much communal capacity exists.

---

## 3. The system at a glance

Two tiers, one economy.

```
TIER 1 — VOUCHED                    TIER 2 — CREDIT (Cr buyback)
─────────────────                    ───────────────────────────
Voucher locks $                      Holder sells Cr to Reserve
→ funds a named borrower             → receives cash now
→ borrower repays                    → has a timed option to buy Cr back
→ builds Reserve + Cr + yield        → pays cash + interest
                                     → gets Cr back + Cr from interest
```

**Lifecycle**

```
Deposit → Vouch → Repay
                 ↓
         Reserve grows · Cr minted · yield shared
                 ↓
         Sell Cr to Reserve (cash out)
                 ↓
         Buy Cr back within period (cash + interest in)
                 ↓
         Cr returned + larger Cr balance
```

---

## 4. Core assets

| Asset | What it is | What it is not |
|-------|------------|----------------|
| **Deposit $** | Real cash liquidity | Not automatic yield |
| **Cr** | Credit / reputation asset earned from recognized interest | Not spendable money; not burned on borrow |
| **Reserve R** | Communal cash pool funded by interest cuts | Not the same as total deposits (TVL) |
| **Yield pool** | Shared cash from others’ repayments | Not paid to the loan’s own voucher |

Each voucher (and later Cr holder) has two books:

1. **Cr account** — reputation standing  
2. **Yield account** — cash from the network  

---

## 5. Tier 1 — Vouched lending (bootstrap)

### 5.1 How it works

1. A **voucher** locks their own deposit to back a **named borrower**.
2. The voucher sets a private rate **ρV** for that loan.
3. If the borrower defaults, the voucher loses the locked capital. Risk is **local** — no protocol bailout, no contagion into the reserve.

### 5.2 What repayment does — Accept or Reject ρB tax

Borrower pays interest at **ρV**. The **voucher (lender)** then chooses whether to pay the **ρB tax into Reserve**.

There is a system base rate **ρB**. **Idle Cr holders** vote on ρB and on the **Tier‑1 repay wait** (weighted by idle Cr currently held). Sell or redeem cuts weight. If a vouched loan is unpaid by that wait, it is **auto Rejected** (no Cr). If no ρB votes, ρB falls back to the principal-weighted average of loans that **Accepted** the tax.

| Choice | Result |
|--------|--------|
| **Accept** | Recognized interest (`min(ρV,ρB)·P`) enters the commons; voucher **earns Cr** |
| **Reject** | Plain P2P: keep **own-loan** interest as cash; **no Cr**; forfeit any **pending** network yield → redistribute to other eligible vouchers |

**On Accept**, recognized vs excess:

| Slice | Formula | Goes to |
|-------|---------|---------|
| **Recognized interest** | `min(ρV, ρB) × Principal` | Communal accounting |
| **Excess interest** | `max(ρV − ρB, 0) × Principal` | Backing voucher cash only |

Recognized interest then splits:

| Cut | Destination |
|-----|-------------|
| **αV** | Reserve R (ρB tax path) |
| **1 − αV** | Shared voucher yield pool |
| Full recognized amount | Backing voucher’s **Cr** (reputation / credit mint) |

Excess above ρB (Accept only):

- Paid as private cash to the backing voucher  
- Does **not** mint Cr  
- Does **not** enter the shared yield pool  

**Tradeoff:** Reject = offline-style P2P (own interest only — no Cr, no claim on others’ yield). Accept = contribute to the commons for **portable Cr** and the right to claim pending network yield.

### 5.2b Reject forfeits pending

While Tum’s capital was locked, other vouchers’ borrowers may have repaid and Tum may have accrued **pending** yield. If Tum then **Rejects** ρB tax, that is the same as never joining the shared system for this deal — so:

1. Tum keeps only interest from **his** borrower.  
2. Tum’s pending is **cleared without claiming**.  
3. That pending pool is **re-distributed** to other eligible vouchers by yield weight (or → R if none).

### 5.3 Exclusion rule (anti-self-dealing)

When a vouched loan repays, the **backing voucher is excluded** from that loan’s shared yield.

They get:

- Unlock of their locked capital  
- Cr from recognized interest  
- Any private excess premium  

They do **not** get a cut of the shared yield from their own borrower. That yield goes to **other** active vouchers.

**Economic meaning:** You are paid by the network’s success, not by recycling your own loan’s interest back to yourself.

### 5.4 Rate = contribution + yield cap

A voucher’s chosen **ρV** is both:

1. The price their borrower pays  
2. A **cap** on how much shared-system yield they can earn from others  

```
VoucherYieldCap    = (1 − αV) × min(ρV, ρB)
VoucherYieldWeight = LockedCapital × VoucherYieldCap
```

| Choice | Effect |
|--------|--------|
| ρV below ρB | Easier to find borrowers, less Cr, lower reserve contribution, **lower shared yield rights** |
| ρV at ρB | Full communal recognition and full shared yield cap |
| ρV above ρB | Extra is private premium only; **no extra shared yield rights** |

This blocks “duration farming”: locking cheap capital forever while harvesting high communal yield from everyone else.

---

## 6. Tier 2 — Credit as sell / buyback (the key reframing)

### 6.1 Conceptual model

Credit is **not** “spend Cr.”  
It is closer to:

> **Sell Cr to the Reserve now, with a timed option to buy that Cr back.**

| Step | What happens |
|------|----------------|
| **Open** | Holder transfers / pledges a Cr slice to the Reserve |
| **Cash out** | Reserve pays cash `B` for that Cr (conversion `q < 1`, further limited by utilization) |
| **Term** | A specific buyback window / maturity period |
| **Close** | Holder pays back `B + interest` |
| **Settlement** | Holder receives **original Cr back**, plus **new Cr minted from interest paid** |

So successful buyback **increases** the holder’s Cr balance:

```
Cr_after = Cr_returned + Cr_from_interest_paid
```

If they miss the period / default:

- The sold Cr is not returned (slashed / forfeited to the commons rules)  
- Their standing is destroyed — Tier 2 is not a free option on communal cash  

### 6.2 Why this framing matters

| Old wording | New wording | Why better |
|-------------|-------------|------------|
| “Lock Cr and borrow” | “Sell Cr to Reserve with buyback option” | Matches economic substance: temporary transfer of claim for cash |
| “Spend Cr” | “Cr is sold, then optionally repurchased” | Cr is not consumed like a fee; it is a reclaimable asset |
| “Interest pays vouchers somehow” | “Interest is the buyback premium, split three ways” | Clear who funds whom |

### 6.3 Conversion and capacity

Cash received on sell:

```
B = SoldCr × q          (q < 1)
```

Live capacity is also throttled by:

- Reserve headroom (`R − outstanding credit cash`)  
- Utilization `U` (scarce reserve → higher ρC, smaller available B)  
- Concentration / arc / slippage rules (engineering dials around the same solvency idea)

### 6.4 Buyback interest — three-way distribution

When the holder buys Cr back, they pay interest on the cash drawn. That interest is the **buyback premium** and is split:

```
CreditInterest = ρC × B

→ Reserve          αC · CreditInterest
→ Voucher pool     min(βV · CreditInterest, αC · CreditInterest)
→ Idle Cr holders  βCr · CreditInterest

with αC + βV + βCr = 1
```

**Safety rule:** voucher share from credit interest cannot exceed the reserve’s cut.

```
VoucherCreditPool ≤ ReserveCut
```

Any βV excess returns to the Reserve first — because credit cash came from the Reserve.

| Recipient | Why they get a cut |
|-----------|--------------------|
| **Reserve** | Rebuilds the commons that funded the cash-out |
| **Vouchers** | Compensates the Tier 1 underwriters who originally manufactured R and Cr |
| **Idle Cr holders** | Rewards people holding unencumbered credit assets (not currently sold into a buyback) |

### 6.5 Cr after successful buyback

Example (illustrative numbers):

1. Holder has **100 Cr** idle  
2. Sells **80 Cr** to Reserve → receives **$40** cash (`q = 0.5`)  
3. Within the period, pays back **$40 + $4 interest**  
4. Receives **80 Cr** back, and mints **+4 Cr** from interest paid  
5. Ends with **24 idle + 84 returned/minted = 108 Cr** (net Cr up)

The interest cash itself was already split three ways into Reserve / vouchers / idle Cr holders. The **Cr mint** records that the holder paid into the system and graduates standing upward.

### 6.6 Cr yield age-decay (quantity stays; yield rights age)

Cr **quantity does not decay**. What decays is the right to receive **idle-Cr yield** from buyback interest (`βCr` pool).

| Idea | Rule |
|------|------|
| **What ages** | Yield weight of idle Cr in the credit-holder pool |
| **What does not age** | Cr balance itself (still sellable / buybackable under capacity rules) |
| **Effect** | Older idle Cr earns less of each buyback’s βCr slice |
| **Renewal** | Successful **sell → buyback** resets that Cr’s age / freshness |

**Why:**

1. **Encourages use** — sitting on Cr forever earns progressively less buyback yield.  
2. **Fuels the commons** — using Cr means sell + buyback → interest flows into R / vouchers / Cr holders.  
3. **Discourages hoarding** — idle Cr is not a permanent claim on others’ buyback premiums.  
4. **Anti-farm** — makes “mint Cr once, lock forever, collect βCr” a losing strategy.

Illustrative weight (exact curve open):

```
CrYieldWeight = IdleCr × AgeFactor(time_since_last_buyback)

AgeFactor → 1 right after buyback renew
AgeFactor → decays toward a floor as Cr sits idle
```

Only **idle** (unsold) Cr participates in `βCr`. Cr currently sold into an open buyback earns no idle yield until returned.

---

## 7. Bootstrap attack: huge fake Cr is mostly unusable

### 7.1 The attack setup

Early stage: almost no genuine participants. One adversary opens **two voucher accounts** and two controlled borrowers:

```
Account V1 ←──vouch──→ Fake borrower B1
Account V2 ←──vouch──→ Fake borrower B2

Cycle: borrow → repay → borrow → repay …  (fake interest FI)
```

Assume `ρV = ρB` so all interest is recognized.

On each fake repayment of principal `P`:

```
I_rec = ρB · P

αV · I_rec        → Reserve R          (permanent tax)
(1 − αV) · I_rec  → yield pool         (at most to the other sock puppet)
Cr_backer        += I_rec              (face Cr minted)
```

Exclusion: the backer of that loan gets **no** shared yield from it. With only two colluding vouchers, they recirculate at most `(1−αV)·I_rec` between themselves. **`αV · I_rec` always stays in Reserve.**

### 7.2 Face Cr ≠ cash you can take

Suppose the attacker mints a huge stock of fake Cr:

```
FakeCr = 100_000          (sum of I_rec paid into the system)
Tax paid into R = αV · 100_000
```

They did **not** create 100_000 of withdrawable cash. They created:

1. **Cr face amount** = 100_000 (an accounting claim)  
2. **Reserve contribution** = `αV · 100_000` (the only cash the commons actually gained from them)

When they later **sell Cr to Reserve**, cash out is limited by:

- Conversion `B = SoldCr × q` with `q < 1`  
- **Reserve headroom** and utilization `U`  
- Draw compression as `U` rises (arc / slippage / ρC↑)

So the **absolute cash ceiling** related to their own tax is on the order of what they put in:

```
Max cash economically backed by their farm ≈ αV · FakeCr
                                         = tax they already paid into R
```

Minting more fake Cr does not unlock proportionally more spendable capacity — it mostly mints an oversized claim against a Reserve that only grew by `αV` per unit Cr.

### 7.3 Three scenarios after genuine vouchers arrive

Genuine activity later adds its own tax into R and its own Cr stock.

```
R = αV · FakeI_rec + αV · GenuineI_rec
  = αV · (FakeCr + GenuineCr)     under pure recognized flow
```

**Scenario A — Genuine much smaller than fake**

Example: fake tax `100_000·αV`, genuine tax only `10·αV`.

```
R ≈ 100_010 · αV
FakeCr >> GenuineCr
```

If the attacker tries to sell a large share of FakeCr into R:

- Outstanding credit cash **L** rises toward R  
- Utilization **U = L / (σ·R_gross)** on the sell line shoots up  
- Draw power / effective Cr value **falls** (arc + slippage)  
- ρC rises — buybacks get more expensive  

They **cannot cover the tax they paid** by draining R at full face value. The closer they get to emptying the commons, the less each remaining Cr unit is worth in cash. Huge fake Cr is mostly **stranded face amount**.

**Scenario B — Genuine comparable or larger**

Fake Cr becomes usable only when **genuine Cr (and genuine reserve contribution) is relatively large**. Then:

- R is not almost entirely their own recycled tax  
- Selling some Cr does not immediately push U to the cliff  
- Capacity is shared with real participants  

Even then, their **absolute maximum sellable cash** is still bounded by Reserve capacity and conversion rules — never by FakeCr face alone.

**Scenario C — Attacker wants even more FakeCr**

To raise total Cr further they must pay **more interest** → more `αV` tax. For that larger fake stock to stay usable, **genuine credit must be relatively much higher still**. Otherwise they only enlarge a stranded claim.

```
More fake minting
  → more tax into R
  → larger FakeCr face
  → usability still requires GenuineCr ≳ FakeCr (order-of-magnitude)
  → otherwise U-compression strands them again
```

### 7.4 Selling Cr is selling a real asset — community still wins

If they do sell farmed Cr:

| Action | Attacker effect | System effect |
|--------|-----------------|---------------|
| **Sell Cr** | Cash out now; give up the asset | R cash leaves; Cr pledged/sold |
| **Buyback** | Must return cash + **ρC interest** | Interest splits to R / vouchers / idle Cr holders |
| **More buybacks** | More interest paid | More fuel for the commons |
| **Don’t use Cr** | Face Cr sits idle | **Yield rights age-decay** — less βCr income |
| **Renew yield rights** | Must sell + buyback again | Pay interest again — community earns |

So:

- Unused fake Cr **decays in yield value** (not quantity)  
- Renewing it requires **using** it → paying buyback interest  
- Using it at scale against a thin genuine base hits **U** and compresses value  
- The server / community captures tax on mint **and** interest on use  

**Community / protocol wins on both paths:** hoard (decay) or use (pay ρC into the three-way split).

### 7.5 What `q` may be — and what would actually be printing

**Wrong framing (discarded):** `q ≤ αV`  
That would say: you paid `$20` into Reserve (if `αV = 20%` on `$100` interest), so you may never sell Cr for more than `$20`. That is not the rule. The `$20` is the **Reserve tax / overcollateral contribution**, not the redemption ceiling.

**Correct framing:**

When `$100` recognized interest is paid into the system:

| Slice | Amount | Meaning |
|-------|--------|---------|
| **αV → Reserve** | `$20` | Tax / commons funding (overcollateralization into R) |
| **(1−αV) → other vouchers** | `$80` | Shared yield — system success paid to *other* vouchers |
| **Cr minted** | `100 Cr` | Standing equal to interest paid **into the system** |

The `$100` was paid **to the system** (borrower interest), not kept as the backer’s private pocket money. The backer gets **Cr**, not that `$100` cash (and is excluded from the `$80` yield on their own loan).

**Printing** would mean selling the minted Cr for **more cash than the interest that created it**:

```
Sell 100 Cr for > $100  →  printing (rational attack)
Sell 100 Cr for ≤ $100  →  not printing; within interest paid into the system
Sell 100 Cr for > $20   →  allowed in principle; $20 was only the Reserve cut, not the cap
```

So the face-value anti-print bound is:

```
q ≤ 1
```

i.e. cash out per Cr ≤ recognized interest that minted that Cr.  
Getting above `αV` (above the Reserve tax) is fine. Getting above **full I_rec** is where mint→sell becomes a money press.

In practice, usable cash is still further limited by **Reserve headroom and U** (Sections 7.2–7.4). `q ≤ 1` is the accounting ceiling; relative genuine activity is what makes large fake Cr hard to cash out.

### 7.6 Voucher benefits — and when yield is claimable

A voucher earns from the **system**, not from recycling their own borrower’s interest:

| Benefit | Source | Timing |
|---------|--------|--------|
| **Shared yield ($)** | Other vouchers’ borrowers’ repaid recognized interest | **Accumulates as pending** from when those deals repay; **claimable only when this voucher’s own borrower repays** |
| **Cr** | Recognized interest on *their* vouched loans | On that loan’s repay |
| **Private excess** | `ρV > ρB` premium on their loan | On that loan’s repay (cash, no Cr) |
| **Credit-side yield** | Buyback interest (`βV` pool) and/or idle-Cr yield (`βCr`) | Per credit buyback events (Cr yield rights also age) |

Pending yield is registered across the life of others’ activity **between deal registration / their repayments and your own borrower’s repayment**. Until your borrower repays, that network yield stays **accumulated / locked as pending** — you cannot withdraw it while your own underwriting is still open.

That ties cash-out of network dividends to resolution of your own vouch.

---

## 8. Why it is one economy (not two products)

| Without Tier 1 | Without Tier 2 |
|----------------|----------------|
| No organic Reserve, no Cr manufacturing | Only bilateral guarantees forever — no graduation |
| Tier 2 would need external seed money | No portable standing after successful vouching |

The connection:

1. Tier 1 repayments fund **R** and mint **Cr**  
2. Tier 2 sells **Cr** into **R** for cash  
3. Tier 2 buybacks refill **R** and pay vouchers / Cr holders  
4. Shared yield + exclusion make participation a network game  
5. Cr yield age-decay + buyback renewal keep standing **active**, not parked  
6. Fake Cr without genuine relative activity is mostly **stranded** by U-compression  

A lone voucher earns **Cr only** (no one else to pay them yield). Cash yield appears only when others also lock capital — network effect by construction. A dual-account Sybil still pays **αV** forever into R; huge FakeCr cannot be cashed out at face value against a thin genuine base.

---

## 9. Rules we refuse to break

These are the constraints the design is built around:

1. **Skin in the game at entry** — vouching is loss-bearing; the protocol does not underwrite strangers.  
2. **Graduation path** — repayment history becomes Cr; Cr becomes reclaimable cash via sell/buyback.  
3. **Commons funded by flows** — Reserve is built from interest, not from hoping deposits earn yield while idle.  
4. **No self-dealing on yield** — backer excluded from own loan’s shared pool.  
5. **Honest pricing** — ρV caps shared yield rights; excess above ρB is private, not fake communal contribution.  
6. **Reserve primacy on credit** — when credit interest is split, Reserve recovery ≥ voucher reward.  
7. **Destructible standing** — missed buyback destroys sold Cr; Tier 2 cannot be free commons extraction.  
8. **Isolated Tier 1 loss** — vouched default hits the voucher, not the Reserve or other vouchers.  
9. **Active Cr** — idle Cr’s buyback-yield rights age; sell+buyback renews them.  
10. **Face Cr ≠ cash** — sell capacity is reserve- and utilization-bounded; farmed Cr without relative genuine activity strands.  
11. **No print above interest paid** — cash from selling Cr cannot exceed the recognized interest that minted it (`q ≤ 1`); `αV` is Reserve tax, not the sell cap.  
12. **Pending yield waits on your own loan** — network yield accumulates but is claimable only when your own borrower repays.

---

## 10. What this draft covers (and what it doesn’t)

Covered here and in the simulator: vouch → Cr → sell/buyback; ρB / ρC; yield exclusion and rate caps; three-way buyback split with βV ≤ αC; Cr yield age-decay; relative Cr usability vs genuine activity; `q ≤ 1`; pending yield only after your own borrower repays.

Not claimed: a finished interest-rate theory, anonymous global credit, a legal credit-bureau replacement, or “optimal” α / β / ρ values (those are policy choices).

The mechanism assumes some community enforcement (social, repeated game, or legal) alongside on-chain rules. It does not create trust between total strangers. Bounds stop the cheapest Sybil cash-out; they do not stop every form of collusion.

---

## 11. Still undecided

Questions still open in the design:

1. **Buyback term** — fixed maturity, rolling window, or callable under stress?  
2. **Partial buyback** — repurchase Cr in slices?  
3. **Who mints Cr on Tier 2** — always the buyback payer (current intent)?  
4. **Cr transferability** — OTC Cr sales outside the Reserve (moral hazard if yes)?  
5. **Age curve** — shape and floor for βCr rights?  
6. **Age granularity** — per Cr lot vs wallet average?  
7. **Missed buyback** — sold Cr stays in Reserve forever, or gets auctioned?  
8. **Governance** — who sets αV, αC, βV, βCr, q, term, age parameters?  
9. **`q ≤ 1`** — hard ceiling vs softer U-only limits?  
10. **Fake vs genuine Cr** — explicit ratio caps, or only U / headroom?

---

## 12. Glossary

| Term | Meaning |
|------|---------|
| **Voucher** | Participant who locks deposit to back a named borrower |
| **ρV** | Voucher-chosen rate on a Tier 1 loan |
| **ρB** | System base rate — idle-Cr vote (weight = idle Cr now); else vouched history |
| **ρC** | Credit buyback interest rate (rises with utilization) |
| **Cr** | Credit / reputation asset |
| **Cr age** | Freshness for βCr yield rights (not Cr quantity) |
| **Renewal** | Successful sell+buyback resets Cr age |
| **Sell Cr** | Temporary transfer of Cr to Reserve for cash |
| **Buyback** | Repurchase of sold Cr by paying cash + interest within term |
| **q** | Cash received per Cr sold to Reserve (anti-print: `q ≤ 1`; `αV` is tax not sell cap) |
| **Pending yield** | Shared yield accrued from others; claimable only when own borrower repays |
| **R** | Reserve — communal cash capacity for Cr sellouts |
| **Yield pool** | Shared cash to other vouchers (exclusion applies) |
| **Recognized interest** | Interest capped at ρB that enters communal accounting |
| **Excess interest** | Private premium above ρB to the backing voucher |
| **FI (fake interest)** | Controlled borrow/repay loops used to farm Cr in bootstrap |

---

## 13. Formal economics (as in the simulator)

Notation matches `vouchain_simulator.html`. Prototype constants (policy choices, not claimed optima):

| Symbol | Prototype | Role |
|--------|-----------|------|
| αV | 0.20 | Share of *recognized* vouched interest → Reserve |
| αC | 0.30 | Share of buyback interest → Reserve |
| βV | 0.50 | Nominal buyback → voucher pool (capped by αC) |
| βCr | 0.20 | Buyback → idle-Cr holders (age-weighted) |
| q_max | 1 | Anti-print ceiling on cash per Cr sold |
| ρC(U) | 0.05 + 0.20·U | Buyback interest rate |
| Cr half-life | 8 ticks | Age-decay of βCr rights |

### 13.1 Tier 1 — vouched repayment

```
ActualInterest     I      = ρV · P
RecognizedInterest I_rec  = min(ρV, ρB) · P
ExcessInterest     I_exc  = max(ρV − ρB, 0) · P

# voucher chooses on repay:
if REJECT:
  Cash_backer += I            # own-loan interest only
  forfeit pending_b → redistribute to other vouchers (else R)
  # no Cr, no R tax, no ρB-history update, no claim of pending

if ACCEPT:
  R          += αV · I_rec
  YieldPool  += (1 − αV) · I_rec
  Cr_backer  += I_rec
  Cash_backer += I_exc        # private premium; no Cr
  claimed_b += pending_b; pending_b ← 0
  # update ρB history; idle Cr ↑ (vote weight)

# distribution of YieldPool (exclude backer b) — Accept path
w_k = Locked_k · (1 − αV) · min(ρV_k, ρB)
share_k = YieldPool · w_k / Σ_{j≠b} w_j     # → pending_k
```

```
# ρB governance (idle Cr holders)
Vote weight = idle Cr held now (sell/redeem ↓ weight; buyback restores idle)
ρB = Σ (idleCr · vote) / Σ idleCr     # voters with idleCr > 0 only
if no votes: ρB = principal-weighted average of completed vouched rates
```

### 13.2 Tier 2 — sell Cr / buyback

**Open (sell)**

```
SoldCr ∈ (0, IdleCr]
Cash B = min( SoldCr · Arc(U) · Slip(SoldCr),  Headroom,  SoldCr · q_max )

Arc(U)  = (1 − U²)^0.7
Slip(c) = max(0, 1 − c/(2R))
Headroom = σ·R_gross − L
U = L / (σ·R_gross)
q = B / SoldCr ≤ q_max = 1
```
(Simulator: sell line is `σ` of gross reserve; backing is `(1−σ)`.)


**Close (buyback)**

```
I = ρC · B

R               += αC · I + max(0, βV·I − αC·I)   # βV excess → R
VoucherPool     += min(βV·I, αC·I)
IdleCrPool      += βCr · I

# idle-Cr weights (exclude buyback payer)
AgeFactor_k = 2^(−age_k / halfLife)
w_k = IdleCr_k · AgeFactor_k

Cr_payer += I                 # standing grows by interest paid
return SoldCr to idle
renew AgeFactor_payer ← 1
```

Missed buyback / default: SoldCr not returned (standing destroyed) — Tier 2 is not a free option.

### 13.3 Accounting identities (recognized-only path)

Under pure recognized flow (no excess games):

```
dR   = αV · dI_rec     (from Tier 1)
dCr  = dI_rec          (mint to backers)
⇒ cumulative Fake-or-real:  R_from_mint ≈ αV · ΣCr_minted
```

Face Cr is not cash. Usable sell cash is limited by R, U-compression, and `q ≤ 1`.  
Printing would require cash out **>** interest that minted the Cr (`q > 1`).

### 13.4 Simulator mapping

| Concept | In the UI |
|---------|-----------|
| Vouch | Lend to someone I trust |
| Sell Cr | Turn Cr into cash |
| Buyback | Repay on an open Cr→cash deal |
| Pending yield claim | When that voucher’s own borrower repays |
| Cr freshness | Ages each tick; renews on buyback |

---

## 14. Where this leaves us

The question underneath the design:

> Can a community pool the side effects of many guaranteed loans — repayments, standing, and capacity — without pretending that strangers trust each other?

Tier 1 makes guarantees costly and visible. Tier 2 turns earned standing into a sellable claim on the commons with a timed buyback. Age-decay keeps idle Cr from sitting forever as a free claim on others’ premiums. Thin fake Cr against a thin genuine base mostly strands under utilization limits.

What remains is detail, governance choices, and trying this with real communities.

---

Also: [`vouchain-concept.html`](vouchain-concept.html) · [`vouchain_simulator.html`](vouchain_simulator.html) · [`vouchain-schema.html`](vouchain-schema.html) · [`RULES.md`](RULES.md)
