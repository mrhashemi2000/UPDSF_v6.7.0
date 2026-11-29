
# The ~357× Stability Ratio — Composition and Provenance

[![DOI](https://img.shields.io/badge/DOI-10.26434/chemrxiv.15012436/v1-green)](https://doi.org/10.26434/chemrxiv.15012436/v1) [![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

[![DOI](https://img.shields.io/badge/DOI-10.26434/chemrxiv.15011902/v1-green)](https://doi.org/10.26434/chemrxiv.15011902/v1)
[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

This document decomposes the **uracil-to-thymine hydrolysis rate ratio** (k_U / k_T ≈ 357) used in UPDSF v6.1.1. It documents what the ratio is physically, how it is assembled from model parameters, and — critically — which parts are measured, which are extrapolated, and which are assumed.

---

## 1. What the Ratio Is (and Is Not)

The ratio is a **nucleotide-level quantity**. Every factor operates on the **glycosidic bond of the intact nucleoside/nucleotide**, not on the free base.

- It is **not** a free-base ring-degradation ratio.
- It is **not** a free-base deamination ratio.
- It **is** the differential rate at which the uracil nucleotide and the thymine nucleotide lose their base from the sugar (glycosidic hydrolysis) under the modeled vent conditions.

### 1.1 Why Nucleosides/Nucleotides Are the Necessary Unit

The sugar is not an optional accessory to the base — it is **constitutive of the substrate** for every process this model represents:

1. **Polymerization requires the sugared nucleotide.** Free bases are not substrates for template-directed or mineral-templated polymerization. A base can only be incorporated into an RNA or DNA strand while attached to its ribose or deoxyribose. The competing monomers are therefore **ribo-U and deoxy-T nucleotides**, not free uracil and free thymine.

2. **The rate constants are sugar–base linkage constants.** The reference rates (`k_U_ref = 1.3e-10 s^-1`, `k_T_ref = 1.1e-13 s^-1`) are glycosidic hydrolysis rates of nucleosides — they describe base loss *from the sugar*. They have no meaning for a free base, which has no glycosidic bond to cleave.

3. **Every factor in the decomposition modifies the same glycosidic bond.** The Arrhenius term, the pH factor, and the base-catalysis factor all act on the sugar–base linkage of the intact nucleotide. None of them is a free-base property. The composition of the ratio is therefore a **physically coherent decomposition of nucleotide glycosidic hydrolysis**, not a patchwork of free-base terms.

4. **The RNA-to-DNA transition is a sugar transition.** The transition from uracil to thymine is inseparable from the transition from ribose to deoxyribose. Treating the base in isolation would sever the very chemistry the model is meant to explain.

In short: **the nucleoside/nucleotide is the unit of selection because it is the unit of polymerization, the unit of hydrolysis, and the unit of the RNA-to-DNA transition itself.** The sugar is intrinsic to the calculation, not an add-on, and no explicit declaration to that effect is required — the rate constants carry it implicitly.

---

## 2. Complete Rate Ratio

The implementation composes the ratio from three multiplicative factors:

```text
k_U / k_T
    = (k_U,Arr / k_T,Arr)
      * (f_pH,U / f_pH,T)
      * (BASE_CATALYSIS_FACTOR_U / BASE_CATALYSIS_FACTOR_T)
```

Using the implementation's values:

```text
k_U / k_T
    ≈ 260.95 * 1.026 * (1.0 / 0.75)
    ≈ 357
```

Therefore:

```text
k_U / k_T ≈ 357
```

---

## 3. Factor Decomposition

| Factor | Value | Physical meaning | Provenance |
|---|---|---|---|
| Arrhenius term | ≈260.95 | Glycosidic hydrolysis extrapolated to 90 °C | Reference rates + Ea extrapolation |
| pH factor | ≈1.026 | Differential protonation affecting the sugar–base linkage | pKa values |
| Base-catalysis factor | 1.333 | Differential base-catalyzed glycosidic cleavage at pH 11 | **Assumed** (`BASE_CATALYSIS_FACTOR_T = 0.75`) |

Approximate contribution to the final magnitude:

- Arrhenius term: ~73%
- Base-catalysis factor: ~27%
- pH factor: ~3% (negligible)

All three factors act on the same glycosidic bond of the intact nucleotide. Their product is a **physically coherent decomposition of nucleotide glycosidic hydrolysis** into:

1. intrinsic Arrhenius kinetics,
2. base-catalyzed acceleration at high pH,
3. base-specific protonation effects.

Because each factor is a sugar–base linkage modifier, the decomposition confirms — rather than merely asserts — that the ratio is a nucleotide-level quantity.

---

## 4. Reference Parameters

| Parameter | Value | Role |
|---|---|---|
| `k_U_ref` | `1.3e-10 s^-1` | U-nucleotide glycosidic hydrolysis reference rate |
| `k_T_ref` | `1.1e-13 s^-1` | T-nucleotide glycosidic hydrolysis reference rate |
| `Ea_U` | `27 kcal/mol` | Activation energy for U-nucleotide hydrolysis |
| `Ea_T` | `32 kcal/mol` | Activation energy for T-nucleotide hydrolysis |
| `BASE_CATALYSIS_FACTOR_U` | `1.0` | Base-catalysis multiplier for U (reference) |
| `BASE_CATALYSIS_FACTOR_T` | `0.75` | Base-catalysis multiplier for T (**assumed**) |

Different pKa values for uracil and thymine are applied when calculating the pH-dependent factors.

---

## 5. What Is Measured, Extrapolated, and Assumed

| Component | Status | Notes |
|---|---|---|
| `k_U_ref`, `k_T_ref` | **Literature** | Lindahl-type glycosidic hydrolysis reference rates |
| `Ea_U`, `Ea_T` | **Extrapolated** | Used to project reference rates to 90 °C |
| pH factors | **Derived** | From pKa values of U and T |
| `BASE_CATALYSIS_FACTOR_T = 0.75` | **Assumed** | Not independently measured; multiplies the ratio by 1.333 |

The base-catalysis factor is the only component that is asserted rather than derived from a measured rate or a tabulated constant.

---

## 6. Important Caveat

> **Numerical consistency does not independently establish empirical validity.**

The implementation's result is mathematically consistent with its full set of model factors. However, this consistency does **not** establish:

- the empirical validity of the assumed catalysis factor (`BASE_CATALYSIS_FACTOR_T = 0.75`);
- the empirical validity of the extrapolated activation energies (`Ea_U`, `Ea_T`);
- the empirical validity of the underlying reference rates;
- that the reaction network is complete;
- that the model's biological interpretation is correct.

Numerical verification and scientific validation are distinct tasks and should be reported separately.

---

## 7. Confounding in the Robustness Sweep

In the paired robustness analysis, `Ea_T` co-varies with the nominal rate ratio across the five tested settings:

| Nominal target ratio | `Ea_T` (kcal/mol) |
|---|---|
| 4.7 | 46.33322 |
| 10 | 43.83397 |
| 106.6 | 36 |
| 357 | 32 |
| 1195 | 28 |

Because the two quantities co-vary, a trend across the five rows **cannot be attributed uniquely to `k_U / k_T`**. The robustness analysis therefore supports the *direction* and *robustness* of the selection response, but it does **not** isolate the independent causal effect of the rate ratio from the effect of `Ea_T`.

---

## 8. How to Read the 357×

| Question | Answer supported by the documents |
|---|---|
| Is the ratio nucleotide-level? | **Yes** — all factors act on the glycosidic bond of the intact nucleotide; the sugar is constitutive of the substrate. |
| Is the direction (T more stable than U) robust? | **Yes** — across a 250-fold range of the nominal ratio (4.7 → 1195), all 50 paired comparisons are in the same direction. |
| Is the precise magnitude (~357×) independently validated? | **No** — ~27% comes from an assumed catalysis factor, and the Arrhenius term is an extrapolation with `Ea_T` confounded with the ratio in the sweep. |
| Is 357 a special or critical value? | **No** — the raw paired response is near-plateau across the upper range; 357 sits between its neighbors with no discontinuity. |

**Recommended reading:** treat ~357× as *"a plausible nucleotide-level hydrolysis ratio consistent with a family of extrapolations and one assumed factor"* — not as a measured constant.

---

