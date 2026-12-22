# Cross-Impact and Price Manipulation from Finite Lag Observations

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](Cross_Impact_and_Price_Manipulation.pdf) · [LaTeX source](Cross_Impact_and_Price_Manipulation.tex)

Given each asset's power-law self-impact and finitely many directed cross-impact averages, can the data be explained by a model in which no round trip makes an expected profit? Theorem 1.1 gives a necessary and sufficient test, including at boundary observations. The decay exponents can differ across assets.

The paper addresses [item 5 of the earlier MathFinLib survey](https://github.com/formal-applied-math/mathfinlib/blob/main/docs/open-problems.md).

| Result | Location |
| --- | --- |
| An exact test for finite lag bins on a common grid, using correlation matrices at each frequency | Theorem 1.1 and Section 4 |
| Linear dependence on the past rate for a general vector response depending on both dates and the trade | Theorem 2.1 |
| A single matrix test for finite sums of power responses | Theorem 5.1 |
| A safe one-way response and a three-asset manipulation missed by all pairwise tests | Examples 5.2–5.3 |

The fixed-horizon result builds on [Lee's scalar theorem](https://arxiv.org/abs/2609.02447). The spectral argument uses the positive-type characterization of linear impact. The model permits arbitrary finite changes of trading rate and includes no spread or instantaneous fee. The finite observation test concerns existence of a compatible model. It does not certify every interpolation of the data.

## Build

Run `latexmk -pdf Cross_Impact_and_Price_Manipulation.tex` with a current TeX Live installation. The bibliography is included in the source.

