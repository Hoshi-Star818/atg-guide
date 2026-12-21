# Arithmetic Tensor Geometry (ATG) — A Hand-Calculated Primer

**EN / 日本語 / 简体中文** · LaTeX source + compiled rigorous PDFs + X Article drafts

This repository turns a sequence of pencil-and-paper examples for OpenAI's preprint *Arithmetic tensor geometry* (`openai/math`, folder `Arithmetic-tensor-geometry-December-11-2026`, internal PDF date December 9, 2026, pinned commit `2c4c41bc28c6b9ea621a8ca587988cfff55c269c`) into **one cohesive 6-chapter primer**—moving smoothly from an everyday rock-paper-scissors tie table to tensors, flattening rank, Euclidean placement, convex-hull half-perimeters, local complex DFT equivalence, and the two-simultaneous-errors lower bound.

> **Disclosure & Verification Status**
> - All finite arithmetic, enumerations, matrix ranks, and the complex 3-point DFT identity in this primer are self-contained and verified by proof and Python script.
> - Statements quoted from OpenAI's *Arithmetic tensor geometry* preprint are **not peer-reviewed**; this repository explains definitions and geometric intuition only and does not claim independent verification of the full stability theorem or downstream number-theory preprints.
> - See Section 6 of each PDF for an explicit table separating what is proved here, what is cited from the preprint, and what remains open/unverified (including real-only tensor rank of the 3-player tie tensor and realizable shortest wiring lengths).

## Downloads (Compiled PDFs)

| Language | PDF | LaTeX Source |
|---|---|---|
| English | [`pdf/ATG-Guide-EN.pdf`](pdf/ATG-Guide-EN.pdf) | [`latex/atg-guide-en.tex`](latex/atg-guide-en.tex) |
| 日本語 | [`pdf/ATG-Guide-JA.pdf`](pdf/ATG-Guide-JA.pdf) | [`latex/atg-guide-ja.tex`](latex/atg-guide-ja.tex) |
| 简体中文 | [`pdf/ATG-Guide-ZH.pdf`](pdf/ATG-Guide-ZH.pdf) | [`latex/atg-guide-zh.tex`](latex/atg-guide-zh.tex) |

## X Article Companion Drafts

- [`x-article/article-ja.md`](x-article/article-ja.md) (with ordered images in [`x-article/images/`](x-article/images/))
- [`x-article/article-zh.md`](x-article/article-zh.md)
- [`x-article/article-en.md`](x-article/article-en.md)
- [`x-article/comment-github-link.txt`](x-article/comment-github-link.txt)

## Building the PDFs

All three sources use **pure vector TikZ diagrams** (no external image dependencies) and compile cleanly with **XeLaTeX** (TeX Live 2026):

```bash
cd latex
xelatex -interaction=nonstopmode atg-guide-en.tex && xelatex -interaction=nonstopmode atg-guide-en.tex
xelatex -interaction=nonstopmode atg-guide-ja.tex && xelatex -interaction=nonstopmode atg-guide-ja.tex
xelatex -interaction=nonstopmode atg-guide-zh.tex && xelatex -interaction=nonstopmode atg-guide-zh.tex
```

*Font note:* `atg-guide-ja.tex` uses `Meiryo` (standard on Windows; swap to `Noto Sans CJK JP` / `HaranoAji` on Linux/Overleaf). `atg-guide-zh.tex` uses `ctexart` with default system CJK fonts (`Microsoft YaHei` / `SimSun` on Windows; `Noto CJK` / `Fandol` on Linux).

## License & Attribution

Self-made educational examples and diagrams by `@YamiHoshi_x`. Red-blue card constraint inspired by `@wakara_nagomi` and `@TomiyaAkio`; tensor-input question prompted by `@zsxg4`. Source definitions cited directly to pinned commit `2c4c41bc` of `github.com/openai/math`.
