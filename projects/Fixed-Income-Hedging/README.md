# Fixed Income Portfolio Valuation and Static Hedging

**Work in progress · University of Turin · MSc in Quantitative Finance · 2026–2027**

An academic study of interest-rate risk in a small bond portfolio, comparing a parallel-shift hedge with a two-factor level-and-slope hedge. The implementation values two fixed-rate bonds and two forward-starting interest-rate swaps, estimates sensitivities by central differences, solves for hedge quantities, and measures residual risk through full revaluation under seven curve shocks.

Portfolio project presented by **Francesco Florio**. The pricing library comes from the course's Lab 4, and the hedging approach extends Lab 6.

## Current Status

The notebook implements initial valuation, sensitivity analysis, two static hedges, seven revaluation scenarios, financial interpretation and embedded consistency checks. The project remains in progress for the Fixed Income course. The English edition was checked against the supplied Italian notebook in the same Python environment, with identical numerical results.

## Methodology

| Component | Implementation |
| --- | --- |
| Valuation dates | Curve reference on 21 October 2026 and settlement on 23 October 2026 |
| Initial portfolio | EUR 1,000,000 in a two-year 2% bond and EUR 750,000 in a five-year 4% bond |
| Bond conventions | Semiannual coupons, ACT/360, TARGET and Modified Following |
| Curve | Supplied LSEG discount-factor nodes, with linear interpolation of log discount factors and no extrapolation |
| Curve framework | One curve for discounting and floating-rate projection, rebased to settlement inside the pricers |
| Hedging instruments | Two- and five-year payer swaps starting six months after settlement, with EUR 1,000,000 reference notionals |
| Swap conventions | Annual fixed payments on 30/360 Bond Basis, semiannual floating payments on ACT/360 and fixed contractual rates set at initial par |
| Risk factors | Parallel shifts and a slope rotation around a three-year pivot |
| H1 | Long-swap hedge of parallel-shift sensitivity |
| H2 | Short- and long-swap hedge of parallel-shift and slope sensitivities, obtained from a linear system |
| Scenario analysis | Parallel shifts of ±25 and ±100 bp, a steepener and flattener of ±50 bp, and a local upward bump of 50 bp |
| Validation | Cash-flow and valuation identities, par swaps, payer/receiver symmetry, curve-node recovery, hedge residuals and scenario reconciliation |

Risk calculations use dirty currency values and contractual terms held fixed across scenarios. The scenario analysis applies instantaneous shocks at the original valuation date. It excludes transaction costs, funding, credit risk and dynamic rebalancing.

## Files

| File | Purpose |
| --- | --- |
| [Hedging_small_bond_portfolio.ipynb](Hedging_small_bond_portfolio.ipynb) | Analysis, financial interpretation, checks, tables and two figures |
| `FI_library.py` (local course dependency) | Supplied Lab 4 schedule, curve and pricing functions. Obtain an authorised copy from the course materials |
| [requirements.txt](requirements.txt) | Exact direct dependencies used for verification |
| [data/README.md](data/README.md) | Workbook format, provenance and local placement instructions |

## Environment and Execution

The supplied environment uses **Python 3.12.5** and **QuantLib 1.44**. In JupyterLab Desktop, select a kernel containing the versions in `requirements.txt`. For a separate environment, create it with Python 3.12 and install the dependencies there.

```bash
python -m venv .venv
```

Activate `.venv` using `.venv\Scripts\Activate.ps1` on Windows PowerShell or `source .venv/bin/activate` on macOS/Linux, then run the following command.

```bash
python -m pip install -r requirements.txt
```

Place your authorised copy of `FI_library.py` next to the notebook, and your authorised copy of `lseg_curve_6m_2026-10-21.xlsx` in `data/`. Open the notebook from this project's folder in JupyterLab, select the environment above, and choose **Restart Kernel and Run All Cells**. The notebook rebuilds inputs and runs all embedded assertions. The source notebook and pricing library must remain together.

The exported workbook and the supplied library are checked against their original SHA-256 values. To analyse a different export, review the input date, node-count and checksum checks explicitly alongside the financial assumptions.

## Scope and Interpretation

H1 neutralises one local sensitivity, while H2 neutralises two. Finite shocks can leave nonlinear residuals, and a local bump can expose directions outside the hedged factors. The notebook compares signed P&L and absolute value changes across the prescribed scenarios.

This is a course exercise using one supplied curve snapshot. Its results describe a static scenario analysis.

## Data and Credits

The curve workbook was supplied as an LSEG export. The public project includes the English analysis notebook and documentation. The Lab 4 library, Excel workbook and saved notebook outputs are local dependencies or outputs. Local execution requires an authorised copy of the original input. The complete translated working copy retains the supplied input locally for verification.

`FI_library.py` is the supplied Lab 4 teaching library. The locally verified copy is byte-identical to the supplied implementation. The library is omitted from this public folder because the supplied archive contains no redistribution permission. The LSEG workbook is also omitted. Obtain authorised local copies to reproduce the analysis.

[Francesco Florio on GitHub](https://github.com/Francesco-Florio) · [LinkedIn](https://www.linkedin.com/in/francesco-florioo/)
