# Arithmetic Tensor Geometry (ATG) by Hand: A 6-Step Primer for First-Year Students

> **X Article Draft (English Edition)**
> - **Recommended Cover Image**: `1221-16/janken-1-en.png`
> - **Arc**: Every chapter leads directly into the next — **Input (Tensor) → Information & Cuts (Rank) → Adding Location (Geometry) → 3+ Players (Convex Hull) → Complex Basis Change & Dual Errors (Core ATG) → Verification Limits & Exercises** — with every hook explicitly tied back to understanding ATG.
> - **Pinned Reply**: Place your GitHub repo link using `comment-github-link.txt` (LaTeX source + rigorous EN / JA / ZH PDFs).

---

## Why I put this note together

When OpenAI released *Arithmetic tensor geometry* (`main.tex`, folder Dec 11, 2026; internal PDF date Dec 9, 2026), the hardest part for most readers wasn't the theorems at the end — it was the very first jump: *"Why does an index have a position in the plane?"*

As I read through the draft, I kept checking every sticking point with tiny pencil-and-paper examples. Instead of dumping disconnected puzzles, this article merges overlaps into **one continuous 6-chapter staircase**. For formal definitions, full proofs, TikZ vector diagrams, and worked exercise solutions, grab the **rigorous EN / JA / ZH PDFs and LaTeX source** in the GitHub link in the reply below.

---

## 1. The Input: 2-player and 3-player ties both happen 1/3 of the time — then 4 players jump to 48%

**Hook.** Rock-paper-scissors with 2 players ties 1/3 of the time. With 3 players, does a tie get rarer? Nope — **still 1/3**. And with 4 players, it jumps to **48%**.

**By hand.** With 2 players (9 outcomes), 3 ties are same-move (`3/9 = 1/3`). With 3 players (27 outcomes), there are 3 same-move ties plus **6 all-different ties** (`9/27 = 1/3`). Label Rock = `0`, Scissors = `1`, Paper = `2`: a 3-player tie is literally `A + B + C ≡ 0 (mod 3)`. Slicing by C’s move gives three `3×3` permutation tables — one `1` per row and column. *(Insert `1221-16/janken-1-en.png`.)*

In general, for $n \ge 2$ players, non-ties are outcomes with exactly two distinct moves, giving $3(2^n-2)$ non-ties and tie probability $1 - 3(2/3)^n + 6(1/3)^n \to 1$ as $n\to\infty$ (`n=4`: `39/81 ≈ 48.1%`, `n=5`: `153/243 ≈ 63.0%`).

**How this connects to ATG.** A reader asked why ATG’s input is a *tensor*. That `3×3×3` stack of tables is the simplest answer: two players give a matrix; three players add a third axis (player C). ATG assigns each axis of a multi-way table to a point in the plane (`main.tex` L167–173).

---

## 2. Information vs. Cuts: Double the valid choices, half the rank — and one tensor with rank 1 AND rank 4

**Hook.** Double the allowed combinations, and the rank drops in half. Worse: take a fixed 4-entry tensor, flip how you split the players in two, and its flattening rank leaps from **1 to 4**.

**By hand.**
- *Red-blue cards:* Three players A, B, C play red or blue. All-same (`RRR, BBB`, 2 choices) gives a `C × (A,B)` matrix of **rank 2** (knowing C determines A and B). Let C pick freely (4 choices): both rows become identical, so **rank drops to 1** (knowing C tells you nothing).
- *Four 1s trap:* Let A, B share `i ∈ {0,1}` and C, D share an independent `j ∈ {0,1}` (nonzero at `0000, 0011, 1100, 1111`). Cutting `AB | CD` gives a `2×2` all-ones block (**rank 1**). Cutting `AC | BD` gives the `4×4` identity matrix (**rank 4**).

**How this connects to ATG.** Matrix rank counts the minimum independent states crossing a bipartition. For two points a unit distance apart sharing a $d$-valued index, ATG’s weight is simply $\log_2 d$ — the log of its rank (`main.tex` L190–192). The four-1s cut is a reminder never to confuse one flattening’s rank with general tensor rank.

---

## 3. Why Geometry Appears: Moving to the farthest corner changes nothing; moving one seat forward adds 41%

**Hook.** Four friends swap seats around a unit square. Swap with the **farthest** diagonal seat: cost unchanged. Swap with the seat **right in front of you**: cost jumps **+41.4%**.

**By hand.** Pairs `AB` and `CD` each agree on a shared yes/no bit (`○/×`). Regardless of seating, the 4 possible outcomes (`○○, ○×, ×○, ××`) never change — the outcome table is identical. Yet the sum of the two pair distances goes from `1 + 1 = 2` to `√2 + √2 = 2√2 ≈ 2.83` (`+41.4%`) when C swaps with B, while swapping with diagonal A keeps `1 + 1 = 2`. *(Insert vector diagram in PDF or `images/04-seating-swap-ja.png`.)*

**How this connects to ATG.** No algebraic inspection of the 4-entry outcome table can see that `+41%`. You need a **seating map**. ATG places the indices on the Euclidean plane and assigns each 2-point shared index (a *wire*) weight `distance × log₂ d` (`main.tex` L179–188). That is where the “G” in ATG comes from.

---

## 4. Three or More Points: Same area 9 gives 6 vs. 10 — and adding an interior point is free

**Hook.** Two rectangles both have area 9, yet one scores **6** and the other scores **10**. And placing a 4th player strictly inside a triangle adds **zero** to this term.

**By hand.** Wrap a rubber band (convex hull) around all points sharing a $d$-valued index $I$, and let $\Delta(I)$ be half its perimeter (`main.tex` L175–184):
- *Area 9, 1 shared bit:* a `3×3` square has half-perimeter **`6`**; a `1×9` strip has half-perimeter **`10`** (`+66.7%`).
- *`3-4-5` right triangle, 2 shared bits:* `(3+4+5)/2 × log₂4 = 6 × 2 = 12`. Add an interior point D sharing the same index — the rubber band doesn’t move, so the term stays **`12`**.

**How this connects to ATG.** Keep the caveat crisp: $w(Y) = \sum_\nu \Delta(I_\nu)\log_2 d_\nu$ is a term in an **asymptotic lower bound**, not actual shortest wiring length.

---

## 5. Closing the Loop from Ch. 1: How 9 Janken Ties Collapse Back into 3 Terms

**Hook.** Do the 6 extra all-different ties from Chapter 1 force extra ATG cost?

**By hand.** In the standard `{R, S, P}` basis, only the 3 same-move entries lie on the shared diagonal $D_{\{A,B,C\}}(3)$. Yet applying a **local 3-point discrete Fourier transform** over $\mathbb{C}$ ($\omega = e^{2\pi i/3}$) separately at A, B, and C gives:
$$T_{\text{tie},3} = \frac{1}{3}\sum_{r=0}^2 v_r \otimes v_r \otimes v_r \cong D_{\{A,B,C\}}(3), \quad v_r = (1, \omega^r, \omega^{2r}).$$
All 9 ties pack cleanly back into just 3 diagonal terms! *(Insert `1221-16/janken-2-en.png`.)*

**How this connects to ATG (the core theorem).** Separate local linear maps over $\mathbb{C}$ are allowed *tensor restrictions* (`main.tex` L169–173, L218–225). And the preprint’s headline planar question (`main.tex` L195–204) asks whether *simultaneous approximation* can beat $n w(Y) - o(n)$ when writing $Y^{\otimes n} = Z_n + G_n + L_n$ with: (1) $Z_n$ a sum of $2^{o(n)}$ restricted wire products with entries in $2^{-b_n}\mathbb{Z}$, (2) $G_n$ in $2^{q_n}\mathbb{Z}$ ($b_n/q_n \to 0$), and (3) $\|L_n\|_F / \|Y\|_F^n \to 0$.

---

## 6. What I Verified vs. What Remains Open (+ 3 Self-Checks)

- **Verified by hand & Python:** All finite counts, $T(n)=3^n-3\cdot 2^n+6$, and the exact complex 3-point DFT identity.
- **Cited from un-peer-reviewed preprint:** OpenAI’s ATG draft (`main.tex`, commit `2c4c41bc`). Note: `arXiv:2611.09716` independently unpacks the matrix-multiplication *upper* bound, not the lower bound or all of ATG.
- **Still open / unchecked here:** (1) real-only tensor rank of $T_{\text{tie},3}$, (2) realizable shortest wiring vs. the lower bound, (3) full independent verification of ATG’s stability theorem and downstream number-theory preprints.

**3 Quick Exercises (solutions in the PDF):**
1. What is the tie probability for 5-player rock-paper-scissors?
2. For area-16 rectangles `4×4` and `2×8` sharing 1 bit at the corners, what are their half-perimeters?
3. On the `3-4-5` triangle, if you pull C far away, does the all-same weight or the C-free weight grow?

*See the GitHub link in the reply for the LaTeX source and rigorous EN / JA / ZH PDFs.*
