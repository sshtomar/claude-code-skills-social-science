# Pre-Trends Diagnostics for Difference-in-Differences

## Why Pre-Trends Testing Matters

The **parallel trends assumption** is the foundation of DID. It states that, absent treatment, the treatment and control groups would have followed parallel trajectories.

**Problem**: We can never directly test this assumption because we don't observe the counterfactual (what would have happened to the treated group without treatment).

**Solution**: We can provide *evidence consistent with* parallel trends by showing that the groups followed parallel trends in the pre-treatment period.

## Event Study Specification

An event study (also called "dynamic DID") estimates separate treatment effects for each time period relative to treatment.

### Implementation

```python
@app.cell
def event_study_did(df):
    # RATIONALE: Event study to test pre-trends and visualize treatment
    # effect dynamics. We estimate separate coefficients for each period
    # relative to treatment, omitting t=-1 as the reference period.

    import statsmodels.formula.api as smf
    import numpy as np
    import pandas as pd
    import matplotlib.pyplot as plt
    import os

    # Required columns
    required = {"outcome", "unit_id", "time", "first_treat"}
    assert required.issubset(df.columns), f"Missing: {required - set(df.columns)}"

    # Create relative time variable (periods since treatment)
    # For never-treated units, this will be a large negative number
    d = df.copy()
    d["rel_time"] = d["time"] - d["first_treat"]
    d.loc[d["first_treat"].isna(), "rel_time"] = -999  # Never treated

    # Determine event study window
    min_rel = int(d[d["rel_time"] > -999]["rel_time"].min())
    max_rel = int(d[d["rel_time"] > -999]["rel_time"].max())

    # Usually focus on [-5, +5] or similar window
    window_start = max(min_rel, -5)
    window_end = min(max_rel, 5)

    print(f"Event study window: {window_start} to {window_end}")
    print(f"Reference period: t = -1 (omitted)")

    # Create event time dummies (omit t=-1 as reference)
    for k in range(window_start, window_end + 1):
        if k == -1:
            continue  # Reference period
        d[f"event_{k}"] = (d["rel_time"] == k).astype(int)

    # Build formula
    event_vars = [f"event_{k}" for k in range(window_start, window_end + 1) if k != -1]
    formula = f"outcome ~ {' + '.join(event_vars)} + C(unit_id) + C(time)"

    # Estimate with clustered SE
    cluster_var = "unit_id"
    if "cluster_id" in df.columns:
        cluster_var = "cluster_id"

    model = smf.ols(formula, data=d).fit(
        cov_type="cluster",
        cov_kwds={"groups": d[cluster_var]}
    )

    # Extract coefficients for plotting
    coefs = []
    ses = []
    periods = []

    for k in range(window_start, window_end + 1):
        if k == -1:
            # Reference period: coefficient = 0, SE = 0
            coefs.append(0)
            ses.append(0)
        else:
            var_name = f"event_{k}"
            coefs.append(model.params.get(var_name, 0))
            ses.append(model.bse.get(var_name, 0))
        periods.append(k)

    # Plot event study
    fig, ax = plt.subplots(figsize=(12, 6))

    ax.errorbar(
        periods,
        coefs,
        yerr=[1.96 * se for se in ses],
        fmt='o',
        capsize=5,
        capthick=2,
        label='Point estimate ± 95% CI'
    )

    # Add reference line
    ax.axhline(0, color='gray', linestyle='--', alpha=0.5)
    ax.axvline(-0.5, color='red', linestyle='--', alpha=0.5, label='Treatment')

    ax.set_xlabel("Periods Relative to Treatment")
    ax.set_ylabel("Treatment Effect")
    ax.set_title("Event Study: Dynamic Treatment Effects")
    ax.legend()
    ax.grid(True, alpha=0.3)

    os.makedirs("./images", exist_ok=True)
    plt.savefig("./images/event_study.png", dpi=144, bbox_inches="tight")
    plt.close()

    print("\nSaved: ./images/event_study.png")
    print("\nInterpretation Guide:")
    print("- PRE-TREATMENT (t < 0): Should be close to zero and statistically insignificant")
    print("- POST-TREATMENT (t >= 0): Shows treatment effect evolution")
    print("\nIf pre-treatment coefficients are non-zero or trending:")
    print("  -> Parallel trends assumption is questionable")
    print("  -> Consider alternative identification strategies")

    return model, pd.DataFrame({"period": periods, "coef": coefs, "se": ses}),
```

## Interpreting Event Study Plots

### Good Pre-Trends (Supports Parallel Trends)

```
Effect
  |
  |         ┌─────●
  |     ┌───┘
  |   ┌─┘         Treatment effect
0 ●───●───●───┼───○
  |           │
  ↑           ↑
  Pre-treat   Treatment
```

- Pre-treatment coefficients hover around zero
- No statistically significant pre-treatment effects
- Clear break at treatment period
- Confidence intervals include zero before treatment

### Problematic Pre-Trends (Violates Parallel Trends)

```
Effect
  |       ┌───●
  |     ┌─┘
  |   ┌─┘     Trending even before treatment
  | ┌─┘
0 ●─┘       ┼───○
  |         │
  ↑         ↑
  Pre-treat Treatment
```

- Pre-treatment coefficients show a trend
- Statistically significant pre-treatment effects
- Treatment effect may be confounded with pre-existing trend

## Formal Pre-Trends Test

Test the joint hypothesis that all pre-treatment coefficients equal zero:

```python
@app.cell
def test_pretrends(model, window_start):
    # RATIONALE: F-test for joint significance of all pre-treatment
    # event study coefficients. Rejection suggests violation of parallel trends.

    import numpy as np
    from scipy import stats

    # Collect pre-treatment event time variables
    pretrend_vars = [f"event_{k}" for k in range(window_start, -1) if k != -1]

    # F-test for joint significance
    hypothesis = " = ".join(pretrend_vars) + " = 0"
    f_test = model.f_test(hypothesis)

    print("Pre-Trends Test (Joint F-Test)")
    print("=" * 50)
    print(f"Null: All pre-treatment coefficients = 0")
    print(f"F-statistic: {f_test.fvalue[0][0]:.4f}")
    print(f"p-value: {f_test.pvalue:.4f}")

    if f_test.pvalue < 0.05:
        print("\nRESULT: REJECT null hypothesis")
        print("Pre-treatment coefficients are jointly significant")
        print("WARNING: Parallel trends assumption is questionable")
    else:
        print("\nRESULT: FAIL TO REJECT null hypothesis")
        print("Pre-treatment coefficients not jointly significant")
        print("Evidence consistent with parallel trends")

    return (),
```

## Alternative: Placebo Tests

Instead of (or in addition to) event studies, run a placebo DID using only pre-treatment data:

```python
@app.cell
def placebo_did(df):
    # RATIONALE: Placebo test using only pre-treatment periods. If we find
    # a "treatment effect" when no treatment occurred, this suggests
    # pre-existing differential trends that violate parallel trends.

    import statsmodels.formula.api as smf

    # Filter to pre-treatment periods only
    pre_df = df[df["post"] == 0].copy()

    # Split pre-period in half
    median_time = pre_df["time"].median()
    pre_df["fake_post"] = (pre_df["time"] >= median_time).astype(int)

    # Run DID on pre-treatment data with fake treatment period
    pre_df["fake_did"] = pre_df["treat"] * pre_df["fake_post"]

    formula = "outcome ~ fake_did + C(unit_id) + C(time)"
    model = smf.ols(formula, data=pre_df).fit(
        cov_type="cluster",
        cov_kwds={"groups": pre_df["unit_id"]}
    )

    fake_effect = model.params["fake_did"]
    fake_se = model.bse["fake_did"]
    fake_pval = model.pvalues["fake_did"]

    print("Placebo DID Test (Pre-Treatment Periods Only)")
    print("=" * 50)
    print(f"Fake Treatment Effect: {fake_effect:.4f}")
    print(f"Standard Error: {fake_se:.4f}")
    print(f"p-value: {fake_pval:.4f}")

    if fake_pval < 0.05:
        print("\nWARNING: Significant placebo effect detected")
        print("This suggests pre-existing differential trends")
        print("Parallel trends assumption may be violated")
    else:
        print("\nGood: No significant placebo effect")
        print("Evidence consistent with parallel pre-treatment trends")

    return model,
```

## What To Do If Pre-Trends Fail

If pre-trends tests suggest violations of parallel trends:

### 1. Adjust the Specification

- Add **covariates** to control for observable differences
- Include **group-specific linear time trends**
- Try **matching** on pre-treatment characteristics first

### 2. Restrict the Sample

- Focus on units with **similar pre-treatment characteristics**
- Use a **shorter pre-treatment window** (if early divergence)
- Drop **always-treated or never-treated units**

### 3. Consider Alternative Methods

- **Synthetic control**: If you have one treated unit
- **Regression discontinuity**: If treatment assignment has a cutoff
- **Difference-in-difference-in-differences**: Add another control dimension
- **Matching DID**: Match treated and control units on pre-trends

### 4. Be Transparent

If you can't fix pre-trends violations:

- **Report the problem** honestly in your analysis
- **Interpret results cautiously** as associational, not causal
- **Discuss alternative explanations** for the pattern

## Reporting Pre-Trends Results

Always include in your analysis:

1. **Visual evidence**: Event study plot
2. **Statistical test**: Joint F-test on pre-treatment coefficients
3. **Interpretation**: Whether evidence supports or questions parallel trends
4. **Robustness**: Placebo tests or alternative specifications

**Example write-up:**

```
"Figure X shows the event study plot with point estimates and 95% confidence
intervals for each period relative to treatment. Pre-treatment coefficients
are small in magnitude and statistically indistinguishable from zero. A joint
F-test fails to reject the null that all pre-treatment coefficients equal zero
(F = 1.23, p = 0.31), providing evidence consistent with the parallel trends
assumption."
```
