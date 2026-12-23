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
| `chapter1.tex` | Chapter 1: Introduction (book pp. 1–10, original PDF pp. 15–24) |
| `chapter2.tex` | Chapter 2: Basic Theorems in Dynamic Elasticity (book pp. 11–36, original PDF pp. 25–50) |
| `chapter3.tex` | Chapter 3: Representation of Seismic Sources (book pp. 37–62, original PDF pp. 51–76) |
| `figures/figC-NN.tex` | Every figure redrawn in TikZ; each file holds only one `tikzpicture`. `figP3-04.tex` is the unnumbered diagram in Problem 3.4. |
| `cover/` | Front cover, included as a full page |

Not transcribed yet: the prefaces (original PDF pp. 3–7) and everything from Chapter 4 on. References to those chapters are printed as plain text and become links once the chapter exists.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the original begins. The comment `% Source PDF NN` beside it gives the page number in the scanned PDF (book page + 14).
- **Equation numbers:** `\eqn{2.41}` sets the book's own number; `\er{2.41}` refers to it.
- **Other references:** `\fr` figure, `\sr` section, `\br` box, `\pr` problem, `\chr` chapter.
- **Boxes:** `\begin{seisbox}{2.6}{Title} … \end{seisbox}`. They break across pages with "(continued)", as in the book. Numbered equations inside a box use `\beqn{2.6}{3}` and `\ber{2.6}{3}`.
- **Vectors and tensors:** `\vect{u}` (bold), `\bg{\xi}` (bold Greek), `\uv{x}` (unit vector), `\scr{W}` (script).
- **Figures:** `\figcaption{2.1}{…}`. The `scan` TikZ style uses coordinates measured on the scan in printer's points, with *y* downward.
- **Problems:** `\problems` opens the list, then `\problem{2.1}` for each problem.
- **Transcription notes:** footnotes marked †.

Boxes and figures sit near the text that mentions them, so their place on the page can differ from the book.

## Transcription notes

The text keeps the book's printed readings. The first two have a † note on the page:

| Location | As printed | Note |
|---|---|---|
| Eq. (2.43), first term | G_in^free(x, t − τ; ξ, 0) | Should be G_ni^free, as in (2.42) and in the second term |
| Eq. (3.3), left side | u_n(x, t) with a light x | Elsewhere, as in (3.1), a bold **x** |
| Eq. (3.9), limits of the bracket | ξ = (ξ₁, ξ₂, h^±) with a light ξ | The vector ξ is bold elsewhere |
| Chapter 1 reading list | "London/NewYork"; "Andrew, C." | Kept as printed |

The knovel stamps on the scan and a previous reader's grey highlighting are not part of the book and are left out.
