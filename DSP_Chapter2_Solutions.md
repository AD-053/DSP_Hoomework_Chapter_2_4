# DSP Chapter 2 — Quick Solutions & Tricks

---

## 2.1 Norms
**Formula:** L1 = Σ|x[n]| , L2 = √(Σx[n]²) , L∞ = max|x[n]|
**Trick:** L1 = "add all absolute values", L2 = "energy square-root", L∞ = "just find the biggest one".

(a) x1[n] = {1.21,-3.42,10.01,-0.13,-5.11,-1.29,3.87,2.16,-3.21,0.02}
- L1 = **30.43**
- L2 = √171.10 = **13.08**
- L∞ = **10.01**

(b) x2[n] = {9.81,6.22,1.17,0.81,0.12,-6.21,-12.01,3.16,-0.14,1.87}
- L1 = **41.52**
- L2 = √333.27 = **18.26**
- L∞ = **12.01**

---

## 2.2 Show ‖x‖₂ ≤ ‖x‖₁
**Formula/Idea:** ‖x‖₁² = (Σ|x[n]|)² = Σ|x[n]|² + Σ(cross terms |x[i]||x[j]|, i≠j)
Since cross terms ≥ 0: ‖x‖₁² ≥ Σ|x[n]|² = ‖x‖₂² ⟹ **‖x‖₁ ≥ ‖x‖₂**. ∎
**Trick:** Squaring a sum always ≥ sum of squares (extra positive cross terms).

---

## 2.3 Basic operations
x[n]={2,0,-1,6,-3,2,0}, -3≤n≤3 | y[n]={8,2,-7,-3,0,1,1}, -5≤n≤1 | w[n]={3,6,-1,2,6,6,1}, -2≤n≤4

**Trick:** x[n-k] shifts RIGHT (delay), x[n+k] shifts LEFT (advance). x[-n] flips the sequence about n=0.

**(a) c[n]=x[n+3]** (shift left 3):
c[n] = {2,0,-1,6,-3,2,0}, **-6≤n≤0**

**(c) e[n]=x[-n]** (time reverse):
e[n] = {0,2,-3,6,-1,0,2}, **-3≤n≤3**

**(e) v[n]=y[n-3]·w[n+2]** (pointwise multiply, shift y right 3, w left 2):
Overlap region n=-2..2:
v[n] = {-8, 4, -42, -18, 0}, **-2≤n≤2**

**(g) r[n]=3.9w[n]** (scale):
r[n] = {11.7, 23.4, -3.9, 7.8, 23.4, 23.4, 3.9}, **-2≤n≤4**

---

## 2.4 Block diagrams (Fig P2.1)
**Trick:** Read the diagram left→right: multiply by gain, delay boxes (z⁻¹) cascade to give x[n-1], x[n-2]..., then sum all branches into y[n].

**(a):** direct path ×p0, one delay branch ×(-d1), two-delay branch ×(-d2):
**y[n] = p0·x[n] − d1·x[n-1] − d2·x[n-2]**

**(c):** (Note: this diagram is denser — verify tap positions against your printed figure.) Reading it as an FIR-type tapped-delay structure with direct gain h[0] and delayed taps β11, β12, β13:
**y[n] ≈ h[0]·x[n] + β11·x[n-1] + β12·x[n-2] + β13·x[n-3]**
(General rule for ALL these diagrams: each z⁻¹ box = one more delay of x[n]; multiply the delayed signal by the label next to it; sum everything at the (+) node.)

---

## 2.5 Convolution length = M+N-1
**Formula:** If x[n] nonzero for 0≤n≤M-1 and h[n] nonzero for 0≤n≤N-1,
y[n]=Σx[k]h[n-k] is nonzero only when 0≤k≤M-1 AND n-N+1≤k≤n.
Smallest n giving overlap: n=0. Largest: n=(M-1)+(N-1)=M+N-2.
So y[n] nonzero for 0≤n≤M+N-2 → **length = M+N-1**. ∎

---

## 2.7 Show x1⊛x2 = x3⊛x4
x1[n]={1,0,1,0,1,0,1,0,1,0,1,0,1,0,1} (n=0..14), x2={1,1}, x3={1,1,0,0,0,0,0,0,1,1} (n=0..9), x4={1,0,1,0,1,0,1} (n=0..6)

**Trick:** Convolving an alternating 1,0,1,0... pattern with {1,1} "fills the gaps" — every output sample becomes 1.

y1 = x1⊛x2: since x2=[1,1], y1[n]=x1[n]+x1[n-1]. Because x1 alternates 1/0, every consecutive pair sums to 1:
**y1[n] = 1 for all n = 0…15 (sixteen 1's)**

y2 = x3⊛x4: x3's 1's are at positions {0,1,8,9}; x4's 1's are at {0,2,4,6}. Adding position pairs covers n = 0,1,2,...,15 exactly once each:
**y2[n] = 1 for all n = 0…15 (sixteen 1's)**

Since y1[n] = y2[n] for all n → **x1⊛x2 = x3⊛x4** ✔ (both = all-ones sequence, length 16)

---

## 2.8 Self-convolution
**Formula:** Treat sequence as polynomial coefficients and multiply the polynomial by itself (standard coefficient convolution).

**(a)** x1[n]={1,-1,1}, -1≤n≤1
Self-conv coefficients: {1,-2,3,-2,1}
**y[n] = {1,-2,3,-2,1}, -2≤n≤2**

**(c)** x3[n]={-1,2,0,-2,1}, -3≤n≤1
Self-conv coefficients: {1,-4,4,4,-10,4,4,-4,1}
**y[n] = {1,-4,4,4,-10,4,4,-4,1}, -6≤n≤2**

---

## 2.10 Shift property of convolution
**Formula:** Convolution of two shifted sequences = original convolution shifted by sum of shifts.
**v[n] = y[n − N1 − N2]**

---

## 2.12 Lengths/ranges of convolved finite sequences
h[n]: -M≤n≤N (length N+M+1) | g[n]: K≤n≤N (length N-K+1) | w[n]: -L≤n≤-R (length L-R+1)

**Trick:** New length = L1+L2-1. New start index = sum of start indices. New end index = sum of end indices.

**(a)** y1=h⊛h: length **2N+2M+1**, range **-2M ≤ n ≤ 2N**

**(c)** y3=w⊛w: length **2L-2R+1**, range **-2L ≤ n ≤ -2R**

**(e)** y5=h⊛w: length **N+M+L-R+1**, range **-M-L ≤ n ≤ N-R**

---

## 2.15 Deconvolution (find x[n] given y=x⊛h)
**Formula/Trick:** Solve recursively: x[0]=y[0]/h[0], then for each n:
x[n] = [y[n] − Σ_{k=1}^{n} h[k]x[n-k]] / h[0]   ("peel off" one term at a time, like synthetic division)

**(a)** y={2,5,-5,0,12,10,3}, h={2,-3,1,3} (n=0 start)
**x[n] = {1, 4, 3, 1}, n=0..3**

**(c)** y={6,8,-12,-11,14,-22,-12,3,-18}, h={-3,2,2,0,3} (n=0 start)
**x[n] = {-2, -4, 0, 1, -6}, n=0..4**

---

## 2.17 Circular shift
g[n]={-3,0,4,9,2,0,-2,5}, -4≤n≤3 (N=8)
**Formula:** Right circular shift by m: new sample at position i = old sample at position (i-m) mod N (wrap around).

**(a)** Right circular shift by 5:
**h[n] = {9, 2, 0, -2, 5, -3, 0, 4}, -4≤n≤3**
(i.e., h[-4]=9, h[-3]=2, h[-2]=0, h[-1]=-2, h[0]=5, h[1]=-3, h[2]=0, h[3]=4)

---

## 2.18 Average power = power of even part + power of odd part
**Formula:** x[n]=xev[n]+xod[n]. Px = avg{(xev+xod)²} = avg{xev²} + 2·avg{xev·xod} + avg{xod²}.
Since xev·xod is an **odd function of n**, its sum over symmetric range (-N to N) = 0.
**⟹ Px = Pxev + Pxod** ∎

---

## 2.19 Energy of x[n]=sin(2πkn/N), 0≤n≤N-1
**Formula:** sin²θ = (1-cos2θ)/2
E = Σsin²(2πkn/N) = N/2 − (1/2)Σcos(4πkn/N)
The cosine sum over a full period = 0 (standard result).
**⟹ E = N/2**

---

## 2.24 Recovery from even/odd parts (causal sequence)
**(a)** xev[n]=(x[n]+x[-n])/2. For causal x (x[n]=0, n<0): at n>0, x[-n]=0 ⟹ x[n]=2xev[n]. At n=0, x[0]=xev[0] directly.
**⟹ x[n] fully recovered for all n≥0 from xev[n].**

xod[n]=(x[n]-x[-n])/2. For n>0: xod[n]=x[n]/2 ⟹ x[n]=2xod[n]. But at n=0: xod[0]=0 always (no info about x[0]).
**⟹ x[n] recovered from xod[n] only for n>0 (NOT at n=0).**

**(b)** Same logic for complex causal y[n]: for n>0, y[n]=2y_ca[n]=2y_cs[n] (both work). But at n=0: y_ca[0]=j·Im(y[0]) (imaginary part only), y_cs[0]=Re(y[0]) (real part only).
**⟹ Neither y_ca nor y_cs alone gives the full complex value at n=0** — only n>0 is fully recoverable from either.

---

## 2.27 Even and odd parts
**Formula:** xev[n]=(x[n]+x[-n])/2, xod[n]=(x[n]-x[-n])/2

**(a)** x1[n]=μ[n-3]:
- **xev[n] = ½ for |n|≥3, 0 for |n|≤2**
- **xod[n] = ½ for n≥3, −½ for n≤-3, 0 for |n|≤2**

**(c)** x3[n]=nα^n μ[n+1]:
- **xev[n] = ½[nα^n μ[n+1] + (-n)α^(-n) μ[-n+1]]**
- **xod[n] = ½[nα^n μ[n+1] − (-n)α^(-n) μ[-n+1]]**

---

## 2.28 Bounded sequences?
**Trick:** Check if |x[n]| stays under some finite ceiling for all n.

**(a)** x[n]=Aα^|n|, |α|<1 → since |α|^|n|≤1, |x[n]|≤|A|. **BOUNDED**

**(c)** y[n]=α^nμ[n-1], |α|<1 → max at n=1 is |α|<1, decreasing after. **BOUNDED**

**(e)** w[n]=3cos((ωo)²n) → cosine always between -1,1 regardless of argument. **BOUNDED** (|w[n]|≤3)

---

## 2.30 Absolutely summable proofs
**Trick:** Use geometric series sum formula or ratio test.

**(a)** x1[n]=α^nμ[n-1], |α|<1:
Σ_{n=1}^∞|α|^n = |α|/(1-|α|) < ∞ (geometric series) **⟹ absolutely summable** ∎

**(c)** x3[n]=n²α^nμ[n-1], |α|<1:
Ratio test: lim (n+1)²|α|^(n+1) / (n²|α|^n) = |α|·lim(n+1)²/n² = |α| < 1
**⟹ series converges ⟹ absolutely summable** ∎

---

## 2.36 Average power & energy
**Formula:** Energy E=Σ|x[n]|², Average Power Px = lim(N→∞) (1/(2N+1))Σ_{-N}^{N}|x[n]|²

**(a)** x1[n]=(-1)^n: E = **∞** (infinite), Px = **1**

**(c)** x3[n]=nμ[n]: E = **∞**, Px = **∞** (grows without bound, n² term dominates)

**(e)** x5[n]=Acos(2πn/M+φ): E = **∞**, Px = **A²/2** (standard sinusoid power formula)

---

## 2.38 Find A, ω0, φ from one period of Asin(ω0n+φ)
**Trick:** Use x[0]=Asinφ and x[1]=Asin(ω0+φ) as 2 equations; ω0=2π/N where N=period length.

**(a)** {1,1,-1,-1}, N=4 → ω0=π/2
Solve: A sinφ=1, A cosφ=1 → tanφ=1 → φ=π/4, A=√2
**A=√2, ω0=π/2, φ=π/4**

**(c)** {0, 0.5878, -0.9511, 0.9511, -0.5878}, N=5 → try ω0=4π/5 (2nd harmonic), φ=0:
Checks out perfectly for all 5 samples with A=1.
**A=1, ω0=4π/5, φ=0**

---

## 2.39 Fundamental period
**Formula:** For e^(jω0n) or cos/sin(ω0n): periodic iff ω0/2π is rational = p/q (lowest terms) → N=q.
For sums of sinusoids: **N = LCM of individual periods.**

**(a)** e^(j0.25πn): ω0/2π=1/8 → **N=8**

**(c)** Re(e^(jπn/8}) + Im(e^(jπn/5}): N1=16, N2=10 → **N=LCM(16,10)=80**

**(e)** sin(0.1πn+0.75π) − 3cos(0.8πn+0.2π) + cos(1.3πn): N1=20, N2=5, N3=20 → **N=LCM(20,5,20)=20**

---

## 2.42 Fundamental period + average power
**Formula:** Px (single sinusoid, amplitude A) = A²/2. For sum of harmonically related sinusoids (common period), total power = sum of individual A²/2 (cross terms vanish).

**(a)** 5cos(πn/3): N=6, **Px = 25/2 = 12.5**

**(c)** 2cos(2πn/7): N=7, **Px = 2**

**(e)** 4cos(2πn/5)+3cos(3πn/5): N1=5, N2=10 → **N=10**, Px = 4²/2+3²/2 = **12.5**

---

## 2.44 Express x[n]={2.1,-3.3,-1.7,5.2}, -1≤n≤2, using μ[n]
**Trick:** Coefficient of each step = difference between consecutive sample values (d[k]=x[k]-x[k-1]); add a final negative step to cancel the sequence back to 0 after it ends.

**x[n] = 2.1μ[n+1] − 5.4μ[n] + 1.6μ[n-1] + 6.9μ[n-2] − 5.2μ[n-3]**

(Verified: matches all 4 given values, and returns to 0 for n≥3 and n<-1.)

---

## 2.47 Convolution of impulse-train sequences
**Formula/Trick:** δ[n-a]⊛δ[n-b] = δ[n-a-b] (position adds, coefficients multiply). Just pair up every impulse in one sequence with every impulse in the other.

x1[n]=2δ[n-1]-2δ[n+1] (impulses at n=1 coef 2, n=-1 coef -2)
h1[n]=δ[n+3]-1.5δ[n]-δ[n-2] (impulses at n=-3 coef1, n=0 coef-1.5, n=2 coef-1)
h2[n]=-δ[n+1]+2δ[n-1]+3δ[n-3] (impulses at n=-1 coef-1, n=1 coef2, n=3 coef3)

**(a) y1[n]=x1⊛h1:**
**y1[n] = -2δ[n+4] + 2δ[n+2] + 3δ[n+1] − δ[n-1] − 2δ[n-3]**

**(c) y3[n]=x1⊛h2:**
**y3[n] = 2δ[n+2] − 6δ[n] − 2δ[n-2] + 6δ[n-4]**

---

## 2.51 Sampling a sinusoid — periodicity
xa(t)=cos(Ω0t), Ω0=30 rad/s, T=π/6 s → x[n]=cos(Ω0Tn)
**Formula:** x[n] periodic iff Ω0T/2π is rational.
Ω0T = 30×π/6 = 5π ≡ π (mod 2π). ω0/2π = 1/2 (rational) → **periodic**, with N=2 (lowest terms p/q=1/2 → N=2).
**Fundamental period N = 2**

---

## 2.52 Autocorrelation / cross-correlation (sequences of Prob 2.3)
**Formula:** r_xx[l] = Σ_n x[n]x[n-l] (real sequence, no conjugate needed). Symmetric: r[l]=r[-l].
**Trick:** Line up the sequence with a shifted copy of itself and multiply-add, like a "sliding dot product."

**(a) Autocorrelations** (l = -6…6, using symmetry r[-l]=r[l]):

r_xx[l] (x[n] from 2.3): **{0,4,-6,10,13,-30,54,-30,13,10,-6,4,0}**

r_yy[l] (y[n] from 2.3): **{8,10,-5,-34,-65,24,128,24,-65,-34,-5,10,8}**

r_ww[l] (w[n] from 2.3): **{3,24,53,38,21,64,123,64,21,38,53,24,3}**

(Peak always at l=0 = energy of the sequence — good way to check your work: r[0]=Σx[n]².)

**(b) Cross-correlations r_xy[l], r_xw[l]:** use r_xy[l] = Σ_n x[n]y[n-l]. Same sliding-dot-product method — align x[n] and a shifted y[n], multiply term by term, sum. (Set up the same table method as above, being careful with the different starting indices of x and y.)

---

## 2.53 Autocorrelation — general formula, show even, find peak
**Formula:** r_xx[l]=Σx[n]x[n-l]; always **even** (r[l]=r[-l]) since relabeling n→n+l in the sum swaps the roles symmetrically; **max always at l=0** (Cauchy-Schwarz: |r[l]|≤r[0]).

**(a)** x1[n]=α^nμ[n], |α|<1:
**r_xx[l] = α^|l| / (1-α²)**, even in l, **max at l=0**, value 1/(1-α²)

**(b)** x2[n]=1 for 0≤n≤N-1:
**r_xx[l] = N - |l|** for |l|≤N-1, else 0 (triangular shape), even, **max at l=0**, value N

---

## 2.54 Autocorrelation of periodic sequences
**Formula:** r̃xx[l] = Σ_{n=0}^{N-1} x̃[n]x̃[n+l] (sum over one period), itself periodic with the same period N.

**(a)** x̃1[n]=cos(πn/M): **r̃xx[l] = (N/2)cos(πl/M)**, period **N=2M**

**(b)** x̃2[n]=n mod 6 (period N=6):
**r̃xx[l] = {55, 40, 31, 28, 31, 40}** for l=0..5, repeating with period 6

**(c)** x̃3[n]=(-1)^n (period N=2):
**r̃xx[l] = {2, -2}** for l=0,1, repeating with period 2

---

# 📋 MASTER FORMULA SHEET

| Concept | Formula |
|---|---|
| L1 / L2 / L∞ norm | Σ\|x[n]\|  /  √(Σx[n]²)  /  max\|x[n]\| |
| Norm inequality | ‖x‖₂ ≤ ‖x‖₁ |
| Shifting | x[n-k]=delay(right), x[n+k]=advance(left) |
| Time reversal | x[-n] = flip about n=0 |
| Convolution sum | y[n]=Σ_k x[k]h[n-k] |
| Convolution length | length = M+N-1 |
| Convolution index shift | if v[n]=x[n-N1]⊛h[n-N2], v[n]=y[n-N1-N2] |
| Deconvolution (find x from y,h) | x[n] = [y[n] − Σ_{k=1}^n h[k]x[n-k]] / h[0] |
| Circular shift (right by m, length N) | new[i] = old[(i-m) mod N] |
| Even part | xev[n] = (x[n]+x[-n])/2 |
| Odd part | xod[n] = (x[n]-x[-n])/2 |
| Conjugate-symmetric part | xcs[n] = (x[n]+x*[-n])/2 |
| Conjugate-antisymmetric part | xca[n] = (x[n]-x*[-n])/2 |
| Total average power | Px = Pxev + Pxod |
| Energy of sequence | E = Σ\|x[n]\|² |
| Average power | Px = lim(N→∞) (1/(2N+1)) Σ_{-N}^{N} \|x[n]\|² |
| Power of A cos(ω0n+φ) | Px = A²/2 |
| Periodicity check | periodic iff ω0/2π = rational (p/q) → N = q (lowest terms) |
| Period of sum of sinusoids | N = LCM of individual periods |
| Unit step decomposition | x[n] = Σ (x[k]-x[k-1])·μ[n-k] |
| Impulse convolution | δ[n-a]⊛δ[n-b] = δ[n-a-b] (positions add, coefficients multiply) |
| Autocorrelation (real) | r_xx[l] = Σ_n x[n]x[n-l], always even, max at l=0 |
| Cross-correlation | r_xy[l] = Σ_n x[n]y[n-l] |
| Periodic autocorrelation | r̃xx[l] = Σ (one period) x̃[n]x̃[n+l], period = same as x̃[n] |
| Absolutely summable test | Σ\|x[n]\| < ∞ (geometric series / ratio test) |
| Bounded sequence test | \|x[n]\| ≤ some finite constant for all n |

---
**Exam tip:** For any convolution/deconvolution numeric problem, the fastest safe method under time pressure is the "peel-off" recursive method shown in 2.15 — it never fails and is fast to write out. Good luck! 🍀
