# Quantitative-Seismology

A LaTeX transcription of Aki & Richards, *Quantitative Seismology*, 2nd edition, re-set on A4 (the original page is 7 × 10 in). The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

The whole book compiles without a warning. `\XeTeXtracingfonts=0`, right after `newtxtext` in the preamble, only switches off the "Requested font" lines that XeTeX prints for information.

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
| `chapter8.tex` | Chapter 8: Free Oscillations of the Earth (book pp. 331–383, original PDF pp. 343–395) |
| `chapter9.tex` | Chapter 9: Body Waves in Media with Depth-Dependent Properties (book pp. 385–489, original PDF pp. 396–500) |
| `chapter10.tex` | Chapter 10: The Seismic Source: Kinematics (book pp. 491–536, original PDF pp. 501–546) |
| `chapter11.tex` | Chapter 11: The Seismic Source: Dynamics (book pp. 537–594, original PDF pp. 547–604) |
| `chapter12.tex` | Chapter 12: Principles of Seismometry (book pp. 595–645, original PDF pp. 605–655) |
| `appendix1.tex` | Appendix 1: Glossary of Waves (book pp. 647–654, original PDF pp. 658–665) |
| `appendix2.tex` | Appendix 2: Definition of Magnitudes (book pp. 655–656, original PDF pp. 666–667) |
| `bibliography.tex` | Bibliography, 532 entries (book pp. 657–685, original PDF pp. 668–696) |
| `index.tex` | Index (from book p. 687 on, original PDF pp. 697–742) |
| `keyformulas.tex` | Key Formulas, from the endpapers of the book (no page numbers, original PDF pp. 656–657) |
| `figures/figC-NN.tex` | Every figure redrawn in TikZ; each file holds only one `tikzpicture`. `figBC-N….tex` are the drawings in boxes, `figPC-NN.tex` those in problems, `skC-N.tex` small sketches without a number. |
| `cover/` | Front cover, included as a full page |

The whole book is transcribed. The page numbers in the index are links to the text; citations in the text are plain text, not links to the bibliography.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the original begins. The comment `% Source PDF NN` beside it gives the page number in the scanned PDF (book page + 14 up to Chapter 4, + 13 in Chapter 5, + 12 in Chapters 6 to 8, + 11 in Chapter 9, + 10 in Chapters 10 to 12, + 11 in the appendices: the blank pages 118, 188, 384, and 490 are not in the scan, and the two pages of Key Formulas stand before Appendix 1 in it).
- **Equation numbers:** `\eqn{2.41}` sets the book's own number; `\er{2.41}` refers to it. `\eqnagain{5.81}` is for an equation printed a second time, "(5.81 again)".
- **Other references:** `\fr` figure, `\sr` section, `\br` box, `\tr` table, `\pr` problem, `\chr` chapter, `\apr` appendix.
- **Boxes:** `\begin{seisbox}{2.6}{Title} … \end{seisbox}`. They break across pages with "(continued)", as in the book; an optional first argument passes extra `tcolorbox` keys. Numbered equations inside a box use `\beqn{2.6}{3}` and `\ber{2.6}{3}`.
- **Vectors and tensors:** `\vect{u}` (bold), `\bg{\xi}` (bold Greek), `\uv{x}` (unit vector), `\scr{W}` (script).
- **Figures:** `\figcaption{2.1}{…}`. The `scan` TikZ style uses coordinates measured on the scan in printer's points, with *y* downward.
- **Tables:** `\tabcaption{5.1}{…}` above the table, `\tabrule` for the heavy rules.
- **Lists (i), (ii), …:** the environment `romanlist`.
- **Reflection coefficients:** `\Pu \Su` (acute accent, upgoing) and `\Pd \Sd` (grave accent, downgoing), so `\Pu\Sd` is the *P*-to-*S* reflection from below.
- **Titles:** `\wave{SV}` keeps the name of a wave italic in a title, `\titlemath{…}` does the same for a formula. `\boxfig{…}` keeps a drawing in a box on the page of its caption.
- **Line breaks:** `\looseline{6pt}` ends a line early, with a little extra space, where a formula that cannot be broken would run into the margin.
- **Problems:** `\problems` opens the list, then `\problem{2.1}` for each problem.
- **Small headings:** `\smallhead{…}`, the small capitals below the subsections of Section 11.2.
- **Appendices:** `\appendices` starts them. The glossary uses the environment `wavelist` with `\gloss{P-waves}`; the Key Formulas use `keyformulas`, with `\eqnkey{…}` for the equation numbers.
- **Bibliography:** `\book{…}` for an entry, `\samebook{…}` for a further work of the same author(s), which the book marks with a rule.
- **Index:** `\entry{level}{…}`, with `\iref{57}{57--58}` for a page number that links to the anchor of that page. The numbers are those of the printed book.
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
| p. 333, Eq. (8.4), last term | p | P |
| p. 337, Box 8.1, after (11) | b_{i+1} | b_{i−2} |
| p. 343, before (8.19) | (8.16) | (8.17) |
| p. 348, Table 8.1, 2e_{rφ} | 2i e_{rΔ} | 2im e_{rΔ} |
| p. 359, Eq. (8.58) | σ_{i,jj} | σ_{ij,j} |
| p. 359, after (8.58) | **u** = **X** − **u** exp(−iωt) | **x** = … |
| p. 362 | −m ≤ l ≤ m | −l ≤ m ≤ l |
| p. 369, after (8.69) | G⁽⁰⁾ | G⁽ˡ⁾ |
| p. 370 | trace M₁ + M₂ + M₃, twice | M₁ + M₄ + M₆ with the numbering used before (8.67) |
| p. 376, Eq. (8.88), second line | δV_{,j} e_kk | δV_{,i} e_kk |
| p. 377, Eq. (8.97) | δL₀ | δL |
| p. 379, Eq. (8.105), rule (ii) | s < 2l | s ≤ 2l |
| p. 379, before (8.106) | P_l(0); m′ in the formula above it | P_l(1); m |
| p. 397, Box 9.1, Eq. (2) | −1/(ωμη) sin and +ωμη sin | The two signs are reversed |
| p. 407, Fig. 9.12 | labels (b) and (c) in the drawing | Interchanged with respect to text and caption |
| p. 411 | "(e.g., (4.57))" | (4.62), (4.65), (4.66) |
| p. 420, X(p) | 1/c² | 1/c₀² |
| p. 428, after (9.49) | "lower and upper boundaries" | upper and lower |
| p. 436, Box 9.6, after (11) | the integrated τ | The constant −(l + ½)π/2ω is missing |
| p. 448, Eq. (9.80) | t = 0 under the first sum | l = 0 |
| p. 448, Eq. (9.81) | λ + 1μ; −4 in the last element | λ + 2μ; −4μ |
| p. 448, Eq. (9.82), last element | 3/r | −3/r |
| p. 449, Eq. (9.87), ή | σ⁽²⁾, twice | σ⁽¹⁾ |
| p. 455, after (9.89) | ξ̀_m ~ ξ́_m | ξ̀_m ~ −ξ́_m |
| p. 463, caption of Fig. 9.37(b) | ∂Δ/∂p > 0 | < 0 |
| pp. 461–465, before and after (9.93), and before (9.95) | (4.85), (4.89) | (4.90), (4.94) |
| p. 467, Box 9.11 | β⁻¹ cos i | β⁻¹ cos j |
| p. 472, Box 9.12, after (8) | cos ρ | cos φ |
| p. 484, Problem 9.1a | L + dt′/dp | L = dt′/dp |
| p. 487, Problem 9.2g | (P̀P̀₁) | (P̀P̀)₁ |
| p. 494, after (10.8) | c_jkpq[u̇_j]γ_qν_k | The factor γ_p is missing |
| p. 505, after (10.25) | (t − r₀/c)/(q_c/v)v | The last v is superfluous |
| p. 525, w(x, y, s) after (10.52) | minus sign in front | None |
| p. 527, after (10.58) | element 2ik√…; determinant negative | 2i√…; positive |
| p. 529, after (10.62) | log[…] | −log[…] |
| p. 530, τ_xx and τ_xy before (10.65) | (v²/α² − v²/2β²); (1 − v²/β²)² | (v²/α² − v²/2β² − 1); (1 − v²/2β²)² |
| p. 530 | Problem 14.2 | Problem 10.2 |
| p. 531, integrals after (10.67) | Δu/2π | Δu/2πs |
| p. 540, after (11.3) | slip velocity Δẇ | Δu̇, as in (11.4) |
| p. 540; caption of Fig. 11.2 | g(x) = 1/√x; f(ξ) = H(−ξ)√−ξ | −1/√x; H(−ξ)/√−ξ |
| p. 541, K′ | 1 − v²β² under the last root | 1 − v²/β² |
| p. 544, g(x′, 0) | sign and constant factor of the integral | +π/(2√x′) for f = 1/x′; the minus sign belongs to f = −1/x′ |
| p. 546, Eq. (11.14), last line | u̇_{i,j} | u_{i,j} |
| p. 548 | "From equations (11.9) and (11.12)" | (11.9) and (11.10) |
| p. 548, Eq. (11.17) | tan⁻¹(ε/δγ) | tan⁻¹(δ/εγ), with ε → 0 taken first |
| p. 549, Box 11.2 | (11.34) | (11.56) |
| p. 554, step (i) | f(k₁, k₂, k₃, s) | f(k₁, k₂, x₃, s) |
| p. 555, Eq. (11.32), last term | arguments (q_uv, w, θ) on the line | They belong to the exponent |
| p. 556, acceleration of S | (1 − Dα² sin²θ/β²)² in the denominator | A factor β is missing |
| p. 559, Eq. (11.36) | 4 in the denominator | 2 |
| p. 566, before (11.40) | τ_yx | τ_yz |
| p. 572, before (11.57) | η₂(ξ), twice | η₂(ξ₁) |
| p. 576, Eq. (11.61) and the later equation for ẋ₂ | no factor β | The factor β of (11.60) is missing |
| p. 578 | (ξ_n, η_n) | (ξ_n, η_m) |
| p. 579, before (11.67) | x₂(t) = 0 | ẋ₂(t) = 0 |
| p. 582, Eq. (11.70) | x_t(t) | x₁(t) |
| p. 583, Eq. (11.74) | signs of the three lines | The opposite sign, with the definitions given before (11.73) |
| p. 584 | "stress component (11.72)" | τ_xy; (11.72) is the condition on u |
| p. 584, Eq. (11.76), left side | ξ_i | ξ_j |
| p. 586 | σ²_yz | σ⁰_yz |
| p. 600, after (12.4) | "faithfully at low frequencies" | high frequencies |
| p. 605, d²**r**/dt² | sin θ, cos θ | sin ϑ, cos ϑ |
| p. 614 | 1 mm/s | 0.1 mm/s |
| p. 618 | 25 to 60 mHz | 2.5 to 6 mHz |
| p. 623, Eq. (12.32); p. 624, Eq. (12.35) | plus sign | A minus sign is missing |
| p. 624, Eq. (12.35) | 4εkT | 2εkT |
| p. 625, before (12.41) | 10⁻¹⁷ and 10⁻¹⁹ (m/s)²/Hz | Interchanged; the unit is (m/s²)²/Hz |
| p. 631, σ² | μ₁μ₁ | μ₁μ₂ |
| p. 640 | ε = D/M; ω_s a "free period" | D/(2M); the natural frequency |
| p. 640, before (12.66) | ẍ_f = rAβV | βV |
| p. 644, Problem 12.3a | (5.60), (5.65), (5.54) | (5.62), (5.69), (5.56) |
| p. 644, Problem 12.3b | i in the first exponent of u_x; factor cP/(ωρβ²) | i in the second exponent; cP/(2ωρβ²) |
| p. 645, Problem 12.7 | sin(ω + Δωt) | sin(ω + Δω)t |
| Key Formulas | (8.39) | (8.38) |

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
- p. 346, "two type of modes"
- Fig. 8.4, "the observe radial displacement spectrum"
- Box 8.2, "Columbia"
- p. 356, "(see ((7.93))"
- p. 361, "rather that"
- p. 378, "Clebsch–Gordon"
- p. 393, "surface-waves modes"
- p. 437, "lessor of"
- p. 447, "reflections and transmission coefficients"
- Box 9.12, "in terms a linear sum"
- p. 468, "composed on many"
- p. 482, "Fuch's"
- p. 495, "homogenous"
- p. 498, "Russakof"
- p. 502, "estimation of *D* and *T* require"
- p. 519, "synthesized for the solutions"
- p. 521, "Burger's vector", and p. 523, "Liebfried"
- Problem 10.7(a), F(γ, ω) with a light γ
- p. 537, "that we all we need to know"
- p. 538, "section that outline" and "Sleep, 1987, Marone"
- p. 540, "these two function share"
- Box 11.1, "both ends of the crack *x* = *a*"
- Box 11.2, "It practice" and "In equation (11.15) and (11.16)"
- p. 552, "(see Figure 11.7))"
- p. 574, "crack tip *t* > 0"
- p. 577, τ₀ = 10 bar, where the symbol elsewhere is p₀
- Fig. 11.21, σ_xy in the caption for an anti-plane crack
- p. 586, "from 0.5 to 5 … varies from 2.10 to 2.53", in reversed order
- p. 588, "Andrew's result", and p. 589, "a finite stress, Thus"
- p. 591, "homogenous", and p. 592, "individual earthquake occur"
- Fig. 12.3, ω₀ on the axes for ω_s
- p. 612, "superceded"
- p. 617, "Hasselman"
- p. 618, "relative motion typical amounting"
- p. 622, "the smoothest curve correspond"
- Fig. 12.17, "Hagiwara, 1968" in the caption, 1958 in the text
- Box 12.4, "db", and panels A–D called (a)–(d) in places
- p. 635, "the the signal"
- Appendix 1, "Inhomogenous"
- Bibliography: "Vocanology" (Aki, Fehler, and Das), "Ben-Menahmen" (Anderson and others, 1965), "Discontinious", "2nd. ed.", pages "5699–6704" (Beavan and Bilham), "23–247" (Chapman, 1972), and "579–695" (Luh and Dziewonski), "Seismology: Body, Waves and Sources", "Schraufenversetzung", "Geophysical Review Letters", "Russakof"; Pancha and others (2000) without a title; Su and Dorman twice, the first time without a year
- Index: "Carson, J. R." twice; page numbers out of order under Backus, Cagniard, Rayleigh, and Wiggins; "Sign conventions, 25–126"; "Keith, C., 188", a blank page (the citation is on p. 180, and this number is not a link); "Jordon's Lemma", "White, J., E."

Records, scatter plots, and similar drawings were traced from the scan. Where lines or symbols merge there, single ones are a best estimate: the dense clusters of Fig. 4.19, the crowded modes of Fig. 8.8 and records of Fig. 8.9, the overlapping pulses of Figs. 9.8c, 9.9, 9.44, 9.45, and 9.47, the crosses of Fig. 9.25, and the ray bundles of Figs. 9.12 and 9.37d. The same holds for the last branches of stations 3 and 4 in Fig. 11.9, the dashed curves of Fig. 11.14 where they run inside the solid ones, about a dozen weak digits of Figs. 11.23 and 11.24, the dense parts of the records in Fig. 12.1, the finest jitter of Fig. 12.19, and the four lower curves at the left end of the drawing in Box 12.3. The amplitude curves of Fig. 12.3 are computed from (12.4). In Box 11.3 two denominators and the arrowhead of the *t*-axis are missing on the scan; the two denominators β − *v* follow from what is left of them and from the geometry, and the arrowhead of the *t*-axis is added. In Fig. 8.10 only the envelopes were measured; the oscillation between them is a sinusoid with the printed period of 53.8 min.

The index of the source PDF is not a scan but a version reformatted by its distributor, with one number column after another and without the folios of its pages. Here it is set in two columns again; its headings repeated as "(Cont.)" at page breaks are merged with their entries, and the page anchors end at p. 685.

The knovel stamps on the scan and a previous reader's grey highlighting are not part of the book and are left out, and so is the line "Continued on rear endpaper" in the Key Formulas.
