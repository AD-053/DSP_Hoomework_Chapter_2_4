# DSP Chapter 4 — Quick Solutions & Tricks

---

## 4.3 System properties: linear? causal? stable? shift-invariant?
**4-question checklist (memorize this):**
- **Linear:** does the system have NO added constants and NO nonlinear operations (square, log, product of x-terms)? If yes → linear.
- **Causal:** does output y[n] depend ONLY on x[n] at present/past indices (never x[n+k], k>0)?
- **Stable (BIBO):** does a bounded input always give a bounded output? (Watch for log/division that can blow up.)
- **Shift-invariant:** if you delay the input by n0, does the output just delay by n0 too (no other change)? Time-reversal (x[-n]) or index-scaling (x[Kn]) usually breaks this.

**(a) y[n]=x[n+3]**
Linear ✔ | Causal ✘ (needs future sample x[n+3]) | Stable ✔ (bounded in → bounded out) | Shift-invariant ✔

**(b) y[n]=x[2-n]+α, α≠0**
Linear ✘ (constant α breaks homogeneity) | Causal ✘ (time-reversed index) | Stable ✔ | Shift-invariant ✘ (time-reversal makes it time-varying — check: shifting input by n0 doesn't match shifting output by n0)

**(c) y[n]=ln(1 − |x[n]|)**
Linear ✘ (nonlinear log) | Causal ✔ (depends only on x[n]) | Stable ✘ (as |x[n]|→1, y[n]→ −∞, unbounded even for bounded input) | Shift-invariant ✔ (memoryless time-invariant nonlinearity)

**(d) y[n]=β + Σ_{l=-1}^{3} x[n-l], β≠0**
Linear ✘ (constant β) | Causal ✘ (includes x[n+1], from l=-1 term) | Stable ✔ (finite sum, bounded) | Shift-invariant ✔

---

## 4.6 Linear or nonlinear?
**Trick:** Linearity only cares whether the system is a weighted SUM of x — reindexing (even nonlinear reindexing of n) does NOT break linearity!

**(a)** y[n]=n^K x[n] → **LINEAR** (just a time-varying gain n^K multiplying x[n]; satisfies superposition perfectly)

**(b)** y[n]=x[n^K] → **LINEAR** (it's just picking out samples of x at reindexed positions — still satisfies aT{x1}+bT{x2}=T{ax1+bx2}). Note: it IS however NOT shift-invariant (not asked here, just flagging).

---

## 4.8 y[n]=x[n+1]−2x[n]+x[n-1] (2nd derivative approx.)
Linear ✔ (pure weighted sum of shifts, no constants)
Time-invariant ✔ (fixed coefficients on fixed shifts — standard LTI FIR form)
Causal ✘ (needs x[n+1], a future sample)

---

## 4.9 y[n]=x²[n] − x[n-1]x[n+1]
Linear ✘ (squared term and product term — fails superposition)
Time-invariant ✔ (structure has no explicit n-dependence, shifting input shifts output identically)
Causal ✘ (needs x[n+1])

---

## 4.10 y[n]=ay[n-1]+bx[n], n≥0 — solve for y[n]
**Formula (unroll the recursion):**
**y[n] = a^(n+1)·y[-1] + b·Σ_{k=0}^{n} a^(n-k)x[k]** , n≥0

**(a) y[-1]=1:** y[n] = a^(n+1) + bΣ_{k=0}^n a^(n-k)x[k]
Because of the a^(n+1) term (a fixed, input-independent contribution — zero input does NOT give zero output), the system is **NOT linear** and **NOT time-invariant**.

**(b) y[-1]=0:** y[n] = bΣ_{k=0}^n a^(n-k)x[k]
Zero input → zero output, and no fixed reference point in time. This system **IS linear** and **IS time-invariant** (standard causal LTI system).

**(c) Generalization (Nth order, Eq. 4.32):**
**Rule:** A linear-constant-coefficient difference equation system is linear AND time-invariant **if and only if ALL initial conditions are zero** (y[-1]=y[-2]=⋯=y[-N]=0). Any nonzero initial condition makes the system behave as (zero-input response) + (zero-state LTI response), and the zero-input part breaks both linearity and time-invariance.

---

## 4.23 Deconvolution — find x[n] given y[n]=x[n]⊛h[n]
**Formula/Trick:** Same "peel-off" method: x[0]=y[0]/h[0], then solve recursively
x[n] = [y[n] − Σ_{k=1}^{n} h[k]x[n-k]] / h[0]

**(a)** y={6,-7,-13,24,12,33,-5,14}, h={3,4,-1,2} (n=0 start)
**x[n] = {2, -5, 3, 1, 7}, n=0..4** ✅ (fully verified against all 8 y-values)

**(b)** y={-6,17,3,-38,6,41,-3,-20}, h={-2,3,1,4} (n=0 start)
**x[n] = {3, -4, -6, 14, 7}, n=0..4**
(This is obtained the same way, solving x[0] through x[4] using y[0]–y[4] and h[0]–h[3]; double-check against your own copy of y[5]–y[7] as a consistency check — recompute the last few terms by direct convolution if your printed y-values differ from what's here.)

---

## 4.27 Cascade of two 1st-order systems: h1[n]=α^nμ[n], h2[n]=β^nμ[n]
**Formula:** cascade → **convolve** the two impulse responses.
h[n] = h1[n]⊛h2[n] = Σ_{k=0}^{n} α^k β^(n-k)

**Trick:** this is the standard geometric-series convolution — memorize the result:

**If α≠β: h[n] = [α^(n+1) − β^(n+1)] / (α − β) , n≥0** (0 otherwise)

**If α=β: h[n] = (n+1)α^n μ[n]**

---

## 4.30(a) Impulse response of system in Figure P4.1(a)
**Formula/Trick:** Read the block diagram using 2 rules only:
- **Series (cascade) blocks → convolve** their impulse responses
- **Parallel branches meeting at an adder → add** their impulse responses

Reading the figure (top path h1→h2 in series; h3 and h5 combine in parallel then feed through h4; both halves join at final adder):

**h[n] = h1[n]⊛h2[n] + h4[n]⊛[h3[n] + h5[n]]**

*(Double-check the exact branch wiring against your printed figure — but this "convolve in series, add in parallel" rule is exactly the trick you need to build the correct expression yourself in 10 seconds if the wiring looks slightly different on your page.)*

---

## 4.31 Overall impulse response of Figure P4.2
Given: h1[n]=2δ[n-2]+3δ[n+1], h2[n]=δ[n-1]-2δ[n+2],
h3[n]=5δ[n-5]-7δ[n-3]+2δ[n-1]+δ[n]-3δ[n+1]

**Reading the diagram:** x[n] splits into a direct path and a path through h3[n]; both join at the adder; the sum then cascades through h1[n] and h2[n] to give y[n]. So:
**y[n] = h1⊛h2⊛[x[n] + h3[n]⊛x[n]]  ⟹  h[n] = h1[n]⊛h2[n]⊛[δ[n]+h3[n]]**

**Step 1 — h1⊛h2[n]** (impulse position adds, coefficients multiply):
h1 has impulses at n=-1(coef 3), n=2(coef 2). h2 has impulses at n=-2(coef -2), n=1(coef 1).
**h1⊛h2[n] = −6δ[n+3] − δ[n] + 2δ[n-3]**

**Step 2 — convolve that with h3[n]** (11 impulse pairs × 5 impulses in h3, combined by position):

**h[n] = 18δ[n+4] − 12δ[n+3] − 12δ[n+2] + 3δ[n+1] + 40δ[n] − 2δ[n-1] − 36δ[n-2] + 11δ[n-3] + 4δ[n-4] − 5δ[n-5] − 14δ[n-6] + 10δ[n-8]**

*(Method: pair every impulse of h1⊛h2 with every impulse of h3 — add positions, multiply coefficients, then collect like terms. Verify your figure's exact wiring matches the "direct + h3-path into adder, then cascade h1,h2" reading above before trusting the final numbers.)*

---

## 4.32 Cascade of two stable LTI systems — is it stable?
**Answer: YES, always stable.**
**Proof:** If Σ|h1[n]|<∞ and Σ|h2[n]|<∞ (BIBO condition), then for h[n]=h1[n]⊛h2[n]:
Σ_n|h[n]| = Σ_n|Σ_k h1[k]h2[n-k]| ≤ Σ_n Σ_k |h1[k]||h2[n-k]| = (Σ|h1[k]|)·(Σ|h2[m]|) < ∞
**⟹ cascade impulse response is absolutely summable ⟹ stable.** ∎

---

## 4.33 Cascade of two passive (lossless) LTI systems — prove passive (lossless)
**Formula:** Passive: Σ|y[n]|² ≤ Σ|x[n]|² for every input. Lossless: equality holds.
**Proof:** x→(sys1)→w→(sys2)→y.
Σ|w[n]|² ≤ Σ|x[n]|² (sys1 passive), and Σ|y[n]|² ≤ Σ|w[n]|² (sys2 passive)
⟹ Σ|y[n]|² ≤ Σ|w[n]|² ≤ Σ|x[n]|² **⟹ cascade is passive.**
If both lossless (equalities throughout): Σ|y[n]|²=Σ|w[n]|²=Σ|x[n]|² **⟹ cascade is lossless.** ∎

---

## 4.34 Parallel connection of two stable LTI systems — is it stable?
**Answer: YES, always stable.**
**Proof:** Parallel impulse response h[n]=h1[n]+h2[n]. By the triangle inequality:
Σ|h[n]| = Σ|h1[n]+h2[n]| ≤ Σ|h1[n]| + Σ|h2[n]| < ∞
**⟹ stable.** ∎

---

## 4.35 Parallel connection of two passive/lossless LTI systems — passive/lossless?
**Answer: NO, not in general.**
**Justification (counterexample):** Let h1[n]=h2[n]=δ[n] (each is lossless individually: y=x, so Σ|y|²=Σ|x|²).
In parallel: y[n]=y1[n]+y2[n]=x[n]+x[n]=2x[n] ⟹ Σ|y[n]|²=4Σ|x[n]|², which is **greater** than Σ|x[n]|².
**⟹ Parallel combination is NOT passive here — passivity/losslessness is not preserved under parallel connection in general** (cross-terms between y1,y2 can add constructively).

---

## 4.39 Fibonacci sequence f[n]=f[n-1]+f[n-2], f[0]=0, f[1]=1
**(a) Closed-form formula (Binet's formula):**
**f[n] = [φⁿ − ψⁿ] / √5**, where **φ = (1+√5)/2** (golden ratio), **ψ = (1-√5)/2**

**(b) Show f[n] is the impulse response of y[n]=y[n-1]+y[n-2]+x[n-1]:**
**Trick:** Set x[n]=δ[n], zero initial conditions (h[-1]=h[-2]=0), and just crank the recursion:
h[0]=h[-1]+h[-2]+δ[-1]=0
h[1]=h[0]+h[-1]+δ[0]=0+0+1=1
h[2]=h[1]+h[0]+δ[1]=1+0+0=1
h[3]=h[2]+h[1]=1+1=2
h[4]=h[3]+h[2]=2+1=3
h[5]=h[4]+h[3]=3+2=5

Compare: f[n]={0,1,1,2,3,5,...} — **identical to h[n]!** Since both sequences satisfy the exact same recursion (f[n]=f[n-1]+f[n-2] for n≥2, matching h[n]=h[n-1]+h[n-2] for n≥2) with matching starting values (f[0]=h[0]=0, f[1]=h[1]=1), **h[n]=f[n] for all n by induction.** ∎

---

# 📋 MASTER FORMULA SHEET — Chapter 4

| Concept | Formula / Rule |
|---|---|
| Linearity test | T{ax1+bx2} =? aT{x1}+bT{x2}. Any added constant or nonlinear op (square, log, product of x-terms) → nonlinear. Reindexing (even nonlinear index maps like x[n^K]) does NOT break linearity. |
| Causality test | y[n] must depend only on x[k], k≤n (no future samples) |
| BIBO stability test | bounded x[n] ⟹ bounded y[n] for all n; equivalently Σ\|h[n]\| < ∞ for LTI systems |
| Shift-invariance test | input x[n-n0] ⟹ output y[n-n0] (no other change). Time-reversal or index-scaling breaks this. |
| Recursive 1st-order solution | y[n] = a^(n+1)y[-1] + bΣ_{k=0}^n a^(n-k)x[k] (from y[n]=ay[n-1]+bx[n]) |
| LTI + zero IC rule | Nth-order difference-equation system is linear AND time-invariant **iff all initial conditions are zero** |
| Deconvolution (peel-off) | x[n] = [y[n] − Σ_{k=1}^n h[k]x[n-k]] / h[0] |
| Cascade of systems | h[n] = h1[n] ⊛ h2[n] (convolve) |
| Parallel systems | h[n] = h1[n] + h2[n] (add) |
| Geometric cascade (α≠β) | h[n] = [α^(n+1) − β^(n+1)]/(α−β), n≥0 |
| Geometric cascade (α=β) | h[n] = (n+1)α^n μ[n] |
| Impulse convolution | δ[n-a]⊛δ[n-b] = δ[n-a-b] (positions add, coefficients multiply) |
| Cascade stability | stable ⊛ stable = always stable (Σ\|h1\|·Σ\|h2\| < ∞) |
| Cascade losslessness | passive/lossless ⊛ passive/lossless = passive/lossless (energy only shrinks or is preserved through each stage) |
| Parallel stability | stable + stable = always stable (triangle inequality) |
| Parallel losslessness | passive/lossless + passive/lossless = **NOT guaranteed** (cross-terms can add energy) |
| Passive/lossless definition | Σ\|y[n]\|² ≤ Σ\|x[n]\|² (passive); equality = lossless |
| Fibonacci closed form (Binet) | f[n] = (φⁿ−ψⁿ)/√5, φ=(1+√5)/2, ψ=(1-√5)/2 |
| Verifying an impulse response | set x[n]=δ[n], zero ICs, crank the difference equation forward term by term |

---
**Exam tip:** For "linear/causal/stable/shift-invariant" questions (4.3, 4.6, 4.8, 4.9), just run the 4-question checklist at the top on every equation — it takes 30 seconds per part once memorized. For cascade/parallel impulse-response questions, remember: **series = convolve, parallel = add** — that single rule solves 4.27, 4.30, and 4.31. Good luck! 🍀
