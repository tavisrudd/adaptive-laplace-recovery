# The Price of Adaptivity in Recovering Multivariate Laplace Transforms

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25817609-blue.svg)](https://doi.org/10.5281/zenodo.25817609) · Originally published 2026-12-31 ([10.5281/zenodo.25817610](https://doi.org/10.5281/zenodo.25817610))

Tavis Rudd · December 2026

[Manuscript (PDF)](https://tavisrudd.github.io/adaptive-laplace-recovery/main.pdf) · [TeX source](main.tex) · [Try the two laws](https://tavisrudd.github.io/adaptive-laplace-recovery/interactive/pairing.html)

## Overview

Two probability laws can have exactly the same Laplace transform on
both axes and differ at every interior point. Axis measurements still
tell us where to look. Each drop along an axis bounds how much the
surface can change in that direction.

For rates in $[0,R]^d$ we study transforms bounded below by $2/5$ on
the unit simplex. At fixed dimension and sufficiently small fixed
log error, recovery in the plane costs order $(\log R)^2$ evaluations
in one batch and $(\log R)^{2/3}$ in two. Theorem 1.2 gives the
dependence on the number of batches in every fixed dimension.
Even exact derivatives through any fixed order leave this cost
unchanged. Section 5 asks when the axes alone can certify a short sum.

## Building the paper

With Nix flakes enabled, run `make check` to compare a fresh build with
the supplied PDF byte for byte. Run `make update` after editing the sources.

## AI assistance

This project was developed with extensive assistance from OpenAI Codex and
Anthropic Claude. Under the author's direction, the systems assisted with
proof exploration, literature research, exact computation, verification,
and manuscript drafting and revision. The author checked the resulting
arguments, computations, code, and cited sources, reviewed and edited all
AI-assisted material, and assumes responsibility for all content.

## Citation

Tavis Rudd, *The Price of Adaptivity in Recovering Multivariate Laplace Transforms*, December 2026, DOI [10.5281/zenodo.25817609](https://doi.org/10.5281/zenodo.25817609).

## License

Creative Commons Attribution 4.0 International. [License text](LICENSE)
