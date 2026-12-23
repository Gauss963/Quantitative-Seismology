# Quantitative-Seismology

A LaTeX transcription of Aki & Richards, *Quantitative Seismology*, 2nd edition, re-set on A4 (the original page is 7 × 10 in). The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, front cover, title page, table of contents; inputs each chapter |
| `preface.tex` | Preface to the Paperback Version of the Second Edition (book pp. xiii–xv, original PDF pp. 5–7) and Preface to the First Edition (pp. xvii–xviii, original PDF pp. 3–4) |
| `chapter1.tex` | Chapter 1: Introduction (book pp. 1–10, original PDF pp. 15–24) |
| `chapter2.tex` | Chapter 2: Basic Theorems in Dynamic Elasticity (book pp. 11–36, original PDF pp. 25–50) |
| `chapter3.tex` | Chapter 3: Representation of Seismic Sources (book pp. 37–62, original PDF pp. 51–76) |
| `chapter4.tex` | Chapter 4: Elastic Waves from a Point Dislocation Source (book pp. 63–117, original PDF pp. 77–131) |
| `chapter5.tex` | Chapter 5: Plane Waves in Homogeneous Media and Their Reflection and Transmission at a Plane Boundary (book pp. 119–187, original PDF pp. 132–200) |
| `chapter6.tex` | Chapter 6: Reflection and Refraction of Spherical Waves; Lamb's Problem (book pp. 189–248, original PDF pp. 201–260) |
| `chapter7.tex` | Chapter 7: Surface Waves in a Vertically Heterogeneous Medium (book pp. 249–330, original PDF pp. 261–342) |
| `figures/figC-NN.tex` | Every figure redrawn in TikZ; each file holds only one `tikzpicture`. `figBC-N….tex` are the drawings in boxes, `figPC-NN.tex` those in problems, `skC-N.tex` small sketches without a number. |
| `cover/` | Front cover, included as a full page |

Not transcribed yet: everything from Chapter 8 on. References to those chapters are printed as plain text and become links once the chapter exists.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the original begins. The comment `% Source PDF NN` beside it gives the page number in the scanned PDF (book page + 14 up to Chapter 4, + 13 in Chapter 5, + 12 in Chapters 6 and 7: the blank pages 118 and 188 are not in the scan).
- **Equation numbers:** `\eqn{2.41}` sets the book's own number; `\er{2.41}` refers to it. `\eqnagain{5.81}` is for an equation printed a second time, "(5.81 again)".
- **Other references:** `\fr` figure, `\sr` section, `\br` box, `\tr` table, `\pr` problem, `\chr` chapter.
- **Boxes:** `\begin{seisbox}{2.6}{Title} … \end{seisbox}`. They break across pages with "(continued)", as in the book. Numbered equations inside a box use `\beqn{2.6}{3}` and `\ber{2.6}{3}`.
- **Vectors and tensors:** `\vect{u}` (bold), `\bg{\xi}` (bold Greek), `\uv{x}` (unit vector), `\scr{W}` (script).
- **Figures:** `\figcaption{2.1}{…}`. The `scan` TikZ style uses coordinates measured on the scan in printer's points, with *y* downward.
- **Tables:** `\tabcaption{5.1}{…}` above the table, `\tabrule` for the heavy rules.
- **Lists (i), (ii), …:** the environment `romanlist`.
- **Reflection coefficients:** `\Pu \Su` (acute accent, upgoing) and `\Pd \Sd` (grave accent, downgoing), so `\Pu\Sd` is the *P*-to-*S* reflection from below.
- **Titles:** `\wave{SV}` keeps the name of a wave italic in a title, `\titlemath{…}` does the same for a formula. `\boxfig{…}` keeps a drawing in a box on the page of its caption.
- **Problems:** `\problems` opens the list, then `\problem{2.1}` for each problem.
- **Transcription notes:** footnotes marked †.

Boxes and figures sit near the text that mentions them, so their place on the page can differ from the book.

## Transcription notes

The text keeps the book's printed readings. Each of these has a † note on the page:

| Location (book page) | As printed | Should be / note |
|---|---|---|
| p. 29, Eq. (2.43), first term | G_in^free(x, t − τ; ξ, 0) | Should be G_ni^free, as in (2.42) and in the second term |
| p. 40, Eq. (3.3), left side | u_n(x, t) with a light x | Elsewhere, as in (3.1), a bold **x** |
| p. 65, Box 4.1, last sentence | dt | dτ |
| p. 73, Eq. (4.25), left side | light x | bold **x** |
| p. 94, Eq. (4.60) | no comma after U¹(t − T(**x**)) | Compare (4.62) |
| p. 95, Eqs. (4.63), (4.64) | α under the roots | β |
| p. 96, Eq. (4.65) | U³ | U² |
| p. 100, after (4.83) | T(x) with a light x | bold **x** |
| p. 110, Eq. (4.92), third line | t − r/α | t − r/β |
| p. 112, Box 4.4 | "From (2.21) and (2.23)" | Equations of Chapter 3 are meant; the relation follows from (3.21) and (3.24) |
| p. 117, Problem 4.14 | "a factor of two smaller" | larger |
| p. 144, Eq. (5.39) | D = … = (det **M**)/(α₁α₂β₁β₂) | A minus sign is missing before det **M** |
| p. 147 | **S** "is still Hermitian and unitary" | Symmetric and unitary; with complex entries not Hermitian in general |
| p. 168, Box 5.8, Eq. (15) | φ₀ = H[log\|f\|] | A minus sign is missing |
| p. 171, Eq. (5.86), last exponential | exp(iωτ) | exp(iωt) |
| p. 175, after (5.94) | "first order in Q" | in 1/Q |
| p. 183, Silver (1996) | pages 38–432 | 385–432 |
| p. 186, Problem 5.13(b) | logarithm of a negative fraction | The absolute value is needed |
| p. 187, Problem 5.18 | Box 5.5, for the definition of Q | Box 5.7 |
| p. 203, Eq. (6.22) | a₃(t − R₀/α₁)² | ½a₃(…)², in general a_n(…)ⁿ⁻¹/(n − 1)! |
| p. 207, Box 6.4, Fig. E | 30 km/s for the surface layer | Probably 3.0 km/s |
| p. 222, before (6.51) | "the large arc C" | C₁ |
| p. 224, after (6.53) | μ₁η₂ + μ₂η₂ in the denominator | μ₁η₁ + μ₂η₂ |
| p. 226 | R₀ "see Fig. 6.15b" | Fig. 6.15a |
| p. 227 | half-space z < 0 | z > 0 |
| p. 228, Eq. (6.63), ψ^inc | ξ in the exponent | η |
| p. 230, after (6.69) | upper limit i∞ of the t-integral | ∞ |
| p. 231, Fig. 6.16b | label 1 | 1/α |
| p. 231, caption of Fig. 6.17 | S̀Ś(p) ∝ (p − 1/c_R)⁻¹ | ŚS̀(p) |
| p. 231, Eq. (6.71) | \|p(x/c_R)\| | \|p(x/c_R) − 1/c_R\| |
| p. 232 | "poles of R(p)" | zeros of R(p) |
| p. 244 | \|z\| → 0 | \|z\| → ∞ |
| p. 245 | ŚP̀: t = px + ηz + ξh | t = px + ξz + ηh |
| p. 248, Problem 6.4 | Fig. 6.18 | Fig. 6.19 |
| p. 265, Box 7.3 | "in possible" | "is possible" |
| p. 268, γ_{n+1} | ω under the root | ω² |
| p. 277, Box 7.6 | r₁(z₀) is the unknown component | r₂(z₀); r₁ vanishes at the free surface of a liquid |
| p. 296, Eq. (7.104), last line | i | −i |
| p. 296, after (7.104), last exponent | i(k_m − k_n)a | i(k_n − k_m)a |
| p. 303, Eq. (7.125) | Y_k^{−m} | The complex conjugate of Y_k^m |
| p. 313, Eq. (7.156) | iω in the exponent | σ |
| p. 316, Eq. (7.166) | exp(−iγ_n t) | exp(−iω_n t) |
| p. 318, Eq. (7.171) | dk twice | once |
| p. 318, Eq. (7.172) | minus sign before the logarithm | plus |
| p. 322, Eq. (7.183) | ω_n in the denominator, exponent −α₁t/2H, +ψ | ω_n″, +α₁t/2H, −ψ (−ψ also in (7.187)) |
| p. 322, Eq. (7.185) | 4/(πr) | 2√(2/(πr)); the factor sinh γ₁z is missing |
| p. 323, Q_n | (iω_sn + σ) | (iω_sn − σ); the factor sinh γ₁z is missing |
| p. 328, Problem 7.12a, **G**^L | phase k_n r − π/4 | k_n r + π/4 |
| p. 329, Problem 7.12b | rake λ = 0° | 90° |

Smaller slips are kept as printed without a note:

- Chapter 1 reading list, "London/NewYork" and "Andrew, C."
- Eq. (3.9), the limits of the bracket with a light ξ
- p. 86, U̇ and Ü in light type after (4.37)
- Fig. 4.10, "coordinated system"
- Problem 4.13(c), a closing parenthesis missing
- p. 126, "separation constraints"
- p. 183, "Liu, H.-P,"
- Box 6.5, "forces. it is"
- p. 226, "This an example"
- p. 236, "two inverse Fourier transform"
- p. 245, "Applied Science Research"
- Box 7.6, "layers matrices"
- p. 285, "The inverse problem, is"
- Box 7.9, "(1970, 1971), 1975, 1977)" and "anistropy"
- Box 7.11, "general axisymmetric case"
- p. 325, "Engelwood Cliffs"

In Fig. 4.19 the symbols of the dense clusters merge in the scan; their number and exact places there are a best estimate.

The knovel stamps on the scan and a previous reader's grey highlighting are not part of the book and are left out.
