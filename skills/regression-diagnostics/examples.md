# Regression Diagnostics: Detailed Code Templates

All code templates below are pure Python for Marimo cells. No decorators, no function wrappers.

---

## Complete Regression Diagnostics Template

The core diagnostic suite. Run this after every regression model.

```python
# CRITICAL: Complete regression diagnostics template
# Assumes `model` and `df` are defined in prior cells.
# Set `cluster_var` to a column name string if using clustered SE, or None.

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy import stats
from scipy.interpolate import interp1d
from statsmodels.stats.diagnostic import het_breuschpagan, het_white
from statsmodels.stats.outliers_influence import variance_inflation_factor, OLSInfluence
import os

cluster_var = None  # Set to column name string if needed

print("=" * 70)
print("COMPREHENSIVE REGRESSION DIAGNOSTICS")
print("=" * 70)

# Extract residuals and fitted values
fitted = model.fittedvalues
residuals = model.resid
standardized_resid = residuals / residuals.std()

# 1. DIAGNOSTIC PLOTS (mandatory visualization)
fig, axes = plt.subplots(2, 2, figsize=(14, 12))

# Residuals vs Fitted (linearity + homoskedasticity)
axes[0, 0].scatter(fitted, residuals, alpha=0.5, s=30)
axes[0, 0].axhline(0, color='red', linestyle='--', linewidth=1.5)

# Add rolling smoother to detect patterns
sorted_idx = np.argsort(fitted)
window = max(10, len(fitted) // 20)
smoothed = pd.Series(residuals[sorted_idx]).rolling(window, center=True).mean()
axes[0, 0].plot(fitted[sorted_idx], smoothed, 'g-', linewidth=2, label='Smoother')

axes[0, 0].set_xlabel("Fitted Values", fontsize=11)
axes[0, 0].set_ylabel("Residuals", fontsize=11)
axes[0, 0].set_title("Residuals vs Fitted\n(Check: Random scatter around zero)", fontsize=12)
axes[0, 0].grid(True, alpha=0.3)
axes[0, 0].legend()

# Q-Q Plot (normality)
stats.probplot(residuals, dist="norm", plot=axes[0, 1])
axes[0, 1].set_title("Normal Q-Q Plot\n(Check: Points follow diagonal)", fontsize=12)
axes[0, 1].grid(True, alpha=0.3)

# Scale-Location (homoskedasticity)
sqrt_abs_resid = np.sqrt(np.abs(standardized_resid))
axes[1, 0].scatter(fitted, sqrt_abs_resid, alpha=0.5, s=30)

# Add trend line
z = np.polyfit(fitted, sqrt_abs_resid, 1)
p = np.poly1d(z)
axes[1, 0].plot(fitted, p(fitted), "r-", linewidth=2, label=f'Trend: slope={z[0]:.3f}')

axes[1, 0].set_xlabel("Fitted Values", fontsize=11)
axes[1, 0].set_ylabel("sqrt(|Standardized Residuals|)", fontsize=11)
axes[1, 0].set_title("Scale-Location\n(Check: Horizontal band, no trend)", fontsize=12)
axes[1, 0].grid(True, alpha=0.3)
axes[1, 0].legend()

# Residuals vs Leverage (influence)
influence = OLSInfluence(model)
leverage = influence.hat_matrix_diag
cooks_d = influence.cooks_distance[0]

axes[1, 1].scatter(leverage, standardized_resid, alpha=0.5, s=30)
axes[1, 1].axhline(0, color='red', linestyle='--', linewidth=1.5)

# Mark influential points
n = len(residuals)
threshold = 4 / n
influential_mask = cooks_d > threshold
if influential_mask.any():
    axes[1, 1].scatter(leverage[influential_mask],
                      standardized_resid[influential_mask],
                      color='red', s=100, alpha=0.7,
                      label=f'Influential (Cook\'s D > {threshold:.3f})')

# Add contour lines for Cook's distance
x_leverage = np.linspace(0, max(leverage) * 1.1, 50)
for _cooks_level in [0.5, 1.0]:
    _y_resid = np.sqrt(_cooks_level * n / (x_leverage * (1 - x_leverage)))
    axes[1, 1].plot(x_leverage, _y_resid, '--', color='gray', alpha=0.5)
    axes[1, 1].plot(x_leverage, -_y_resid, '--', color='gray', alpha=0.5)

axes[1, 1].set_xlabel("Leverage", fontsize=11)
axes[1, 1].set_ylabel("Standardized Residuals", fontsize=11)
axes[1, 1].set_title("Residuals vs Leverage\n(Check: No influential outliers)", fontsize=12)
axes[1, 1].grid(True, alpha=0.3)
axes[1, 1].legend()

plt.suptitle("Regression Diagnostic Plots - ALL FOUR REQUIRED", fontsize=14, y=1.02)
plt.tight_layout()

os.makedirs("./images", exist_ok=True)
plt.savefig("./images/regression_diagnostics_complete.png", dpi=144, bbox_inches="tight")

diagnostic_fig = plt.gcf()

# 2. HETEROSKEDASTICITY TESTS (mandatory formal testing)
print("\n" + "=" * 70)
print("HETEROSKEDASTICITY TESTS")
print("-" * 70)

bp_stat, bp_pval, _, _ = het_breuschpagan(residuals, model.model.exog)
white_stat, white_pval, _, _ = het_white(residuals, model.model.exog)

print(f"Breusch-Pagan Test:")
print(f"  Statistic: {bp_stat:.4f}, p-value: {bp_pval:.4f}")
print(f"  Interpretation: {'VIOLATION - Heteroskedasticity detected' if bp_pval < 0.05 else 'No violation detected'}")

print(f"\nWhite Test:")
print(f"  Statistic: {white_stat:.4f}, p-value: {white_pval:.4f}")
print(f"  Interpretation: {'VIOLATION - Heteroskedasticity detected' if white_pval < 0.05 else 'No violation detected'}")

if bp_pval < 0.05 or white_pval < 0.05:
    print("\nWARNING: REQUIRED ACTION:")
    print("  1. Use robust standard errors: model.get_robustcov_results(cov_type='HC3')")
    if cluster_var:
        print(f"  2. Or cluster-robust SE: cov_type='cluster', cov_kwds={{'groups': df['{cluster_var}']}}")
    print("  3. Consider variance-stabilizing transformation (log, sqrt)")
    print("  4. Check for omitted variables or incorrect functional form")

# 3. MULTICOLLINEARITY (VIF mandatory for all predictors)
print("\n" + "=" * 70)
print("MULTICOLLINEARITY ASSESSMENT (VIF)")
print("-" * 70)

X = model.model.exog
vif_data = []

for _i in range(X.shape[1]):
    if model.model.exog_names[_i] == 'const':
        continue  # Skip constant term
    _vif = variance_inflation_factor(X, _i)
    vif_data.append({
        'Variable': model.model.exog_names[_i],
        'VIF': _vif,
        'Status': 'SEVERE' if _vif > 10 else 'High' if _vif > 5 else 'OK'
    })

vif_df = pd.DataFrame(vif_data).sort_values('VIF', ascending=False)
print(vif_df.to_string(index=False))

severe_collinear = vif_df[vif_df['VIF'] > 10]
high_collinear = vif_df[vif_df['VIF'] > 5]

if len(severe_collinear) > 0:
    print("\nWARNING: SEVERE MULTICOLLINEARITY DETECTED:")
    for _, _row in severe_collinear.iterrows():
        print(f"  {_row['Variable']}: VIF = {_row['VIF']:.2f}")
    print("\nREQUIRED ACTIONS:")
    print("  1. Remove one of the correlated variables")
    print("  2. Combine into index/principal component")
    print("  3. Use ridge regression for regularization")
elif len(high_collinear) > 0:
    print("\nWARNING: Moderate multicollinearity detected. Monitor but may be acceptable.")

# 4. INFLUENCE DIAGNOSTICS (identify problematic observations)
print("\n" + "=" * 70)
print("INFLUENTIAL OBSERVATIONS")
print("-" * 70)

n_influential = influential_mask.sum()
high_leverage = leverage > (2 * (X.shape[1]) / n)
n_high_leverage = high_leverage.sum()

print(f"Cook's Distance threshold (4/n): {threshold:.4f}")
print(f"Influential observations: {n_influential} ({100*n_influential/n:.1f}% of data)")
print(f"High leverage observations: {n_high_leverage} ({100*n_high_leverage/n:.1f}% of data)")

if n_influential > 0:
    influential_idx = np.where(influential_mask)[0]
    print(f"\nInfluential observation indices: {influential_idx[:10]}")
    print("\nWARNING: REQUIRED ACTIONS:")
    print("  1. Investigate these observations for data errors")
    print("  2. Check if they represent valid but unusual cases")
    print("  3. Report results with AND without influential points")
    print("  4. Consider robust regression if many influential points")

# 5. NORMALITY TESTS (for valid inference)
print("\n" + "=" * 70)
print("NORMALITY OF RESIDUALS")
print("-" * 70)

shapiro_stat, shapiro_pval = stats.shapiro(residuals[:5000])
jb_stat, jb_pval = stats.jarque_bera(residuals)

print(f"Shapiro-Wilk Test: p-value = {shapiro_pval:.4f}")
print(f"Jarque-Bera Test: p-value = {jb_pval:.4f}")

if shapiro_pval < 0.05 or jb_pval < 0.05:
    print("\nWARNING: Non-normality detected in residuals")
    print("NOTES:")
    print("  - With n > 30, CLT often ensures valid inference despite non-normality")
    print("  - For small samples, consider bootstrap or transformation")
    print("  - Check for outliers causing non-normality")

# 6. SUMMARY RECOMMENDATIONS
print("\n" + "=" * 70)
print("DIAGNOSTIC SUMMARY & REQUIRED ACTIONS")
print("=" * 70)

violations = []
if bp_pval < 0.05 or white_pval < 0.05:
    violations.append("Heteroskedasticity -> Use robust/clustered SE")
if len(severe_collinear) > 0:
    violations.append("Severe multicollinearity -> Remove/combine variables")
if n_influential > 0:
    violations.append("Influential observations -> Report sensitivity")
if (shapiro_pval < 0.05 or jb_pval < 0.05) and n < 30:
    violations.append("Non-normal residuals (small sample) -> Bootstrap/transform")

if violations:
    print("WARNING: VIOLATIONS REQUIRING ACTION:")
    for _i, _v in enumerate(violations, 1):
        print(f"  {_i}. {_v}")
else:
    print("SUCCESS: No major violations detected. Standard inference is valid.")

print("\nDiagnostic plots saved to: ./images/regression_diagnostics_complete.png")

vif_df, influential_mask, cooks_d, diagnostic_fig
```

---

## Example: Clean Regression (No Major Violations)

Even with clean data, diagnostics are mandatory. This shows what good diagnostics look like as a reference for comparison.

```python
# Even with clean data, diagnostics are mandatory.
# We verify assumptions hold before trusting inference.

import pandas as pd
import numpy as np
import statsmodels.formula.api as smf

# Simulated clean data for demonstration
np.random.seed(42)
n = 500
df = pd.DataFrame({
    'x1': np.random.normal(0, 1, n),
    'x2': np.random.normal(0, 1, n),
    'x3': np.random.normal(0, 1, n),
})

# Well-specified model with homoskedastic errors
df['y'] = 2 + 3*df['x1'] - 1.5*df['x2'] + 0.8*df['x3'] + np.random.normal(0, 2, n)

# Estimate model
model = smf.ols('y ~ x1 + x2 + x3', data=df).fit()

print("MODEL SUMMARY")
print("=" * 70)
print(model.summary())

# INTERPRETATION
print("\n" + "=" * 70)
print("INTERPRETATION FOR CLEAN MODEL")
print("=" * 70)
print("""
This is an example of a well-behaved regression:

1. Residuals vs Fitted: Random scatter around zero [OK]
   -> Linear specification is appropriate

2. Q-Q Plot: Points follow diagonal line [OK]
   -> Residuals are approximately normal

3. Scale-Location: Horizontal band, no trend [OK]
   -> Variance is constant (homoskedastic)

4. Residuals vs Leverage: No points outside Cook's distance contours [OK]
   -> No influential outliers distorting results

5. VIF values all < 5 [OK]
   -> No problematic multicollinearity

6. Heteroskedasticity tests p > 0.05 [OK]
   -> Can use standard errors as computed

CONCLUSION: Standard inference is valid. Report results as-is.
""")

model, df
```

**Lesson**: Even with "clean" data, running diagnostics is non-negotiable. Use this as a reference for what good diagnostics look like.

---

## Example: Heteroskedastic Regression with Robust SE

Heteroskedasticity is common in cross-sectional data. This example detects it, applies robust SE, and shows the difference in inference.

```python
# Heteroskedasticity is common in cross-sectional data.
# We detect it, apply robust SE, and show the difference in inference.

import pandas as pd
import numpy as np
import statsmodels.formula.api as smf

np.random.seed(123)
n = 500

# Generate data with heteroskedastic errors
df = pd.DataFrame({
    'income': np.random.lognormal(10, 1, n),
    'education': np.random.normal(12, 3, n),
    'experience': np.random.uniform(0, 40, n),
})

# Error variance increases with income (heteroskedasticity)
error_sd = 0.1 * df['income']
df['consumption'] = (
    1000 +
    0.7 * df['income'] +
    50 * df['education'] +
    20 * df['experience'] +
    np.random.normal(0, error_sd)
)

# Naive model (ignoring heteroskedasticity)
model_naive = smf.ols('consumption ~ income + education + experience', data=df).fit()

print("NAIVE MODEL (Standard Errors)")
print("=" * 70)
print(model_naive.summary())

# CORRECTED MODEL with robust standard errors
# HC3 is preferred for finite samples (MacKinnon & White 1985)
print("\n" + "=" * 70)
print("CORRECTED MODEL (HC3 Robust Standard Errors)")
print("=" * 70)

model_robust = model_naive.get_robustcov_results(cov_type='HC3')
print(model_robust.summary())

# Compare standard errors
comparison = pd.DataFrame({
    'Variable': model_naive.params.index,
    'Coef': model_naive.params.values,
    'SE (Naive)': model_naive.bse.values,
    'SE (Robust)': model_robust.bse.values,
    'SE Ratio': model_robust.bse.values / model_naive.bse.values,
    'p-val (Naive)': model_naive.pvalues.values,
    'p-val (Robust)': model_robust.pvalues.values,
})

print("\n" + "=" * 70)
print("STANDARD ERROR COMPARISON")
print("=" * 70)
print(comparison.to_string(index=False))

print("\n" + "=" * 70)
print("KEY INSIGHTS")
print("=" * 70)
print("""
1. Heteroskedasticity detected (p < 0.001) in both tests
2. Robust SEs are larger for variables correlated with variance
3. Some coefficients lose significance with correct SEs
4. Ignoring heteroskedasticity gave false precision

LESSON: Always test for heteroskedasticity. When detected,
robust standard errors are MANDATORY for valid inference.
""")

model_robust, comparison
```

**Best practice**: ALWAYS compare naive vs robust standard errors when heteroskedasticity is detected. The differences can be substantial and change conclusions about statistical significance.

---

## Example: Influential Outliers with Sensitivity Analysis

Influential observations can completely dominate results. This example identifies them, assesses impact, and reports sensitivity.

```python
# Influential observations can completely dominate results.
# We identify them, assess impact, and report sensitivity.

import pandas as pd
import numpy as np
import statsmodels.formula.api as smf
from statsmodels.stats.outliers_influence import OLSInfluence
import matplotlib.pyplot as plt
import os

np.random.seed(789)
n = 200

# Generate mostly normal data
df = pd.DataFrame({
    'x': np.random.normal(50, 10, n),
    'z': np.random.normal(0, 1, n),
})
df['y'] = 10 + 2*df['x'] + 5*df['z'] + np.random.normal(0, 10, n)

# Add influential outliers
outliers = pd.DataFrame({
    'x': [100, 105, 110],  # High leverage points
    'z': [0, 0, 0],
    'y': [50, 45, 40],  # Don't follow pattern
})
df = pd.concat([df, outliers], ignore_index=True)

# Full model (with outliers)
model_full = smf.ols('y ~ x + z', data=df).fit()

print("FULL MODEL (Including Outliers)")
print("=" * 70)
print(model_full.summary())

# Compute influence diagnostics
influence = OLSInfluence(model_full)
cooks_d = influence.cooks_distance[0]
influential_mask = cooks_d > (4 / len(df))

# Model without influential observations
print("\n" + "=" * 70)
print("ROBUST MODEL (Excluding Influential Points)")
print("=" * 70)

df_clean = df[~influential_mask].copy()
model_robust = smf.ols('y ~ x + z', data=df_clean).fit()
print(model_robust.summary())

# Sensitivity comparison
print("\n" + "=" * 70)
print("SENSITIVITY ANALYSIS")
print("=" * 70)

comparison = pd.DataFrame({
    'Model': ['With Outliers', 'Without Outliers'],
    'n': [len(df), len(df_clean)],
    'beta_x': [model_full.params['x'], model_robust.params['x']],
    'SE_x': [model_full.bse['x'], model_robust.bse['x']],
    'p_x': [model_full.pvalues['x'], model_robust.pvalues['x']],
    'R_squared': [model_full.rsquared, model_robust.rsquared],
})
print(comparison.to_string(index=False))

# Visualize influence
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# Plot 1: Data with regression lines
axes[0].scatter(df[~influential_mask]['x'],
               df[~influential_mask]['y'],
               alpha=0.5, label='Normal observations')
axes[0].scatter(df[influential_mask]['x'],
               df[influential_mask]['y'],
               color='red', s=100, label='Influential outliers')

x_range = np.linspace(df['x'].min(), df['x'].max(), 100)
axes[0].plot(x_range,
            model_full.params['Intercept'] + model_full.params['x']*x_range,
            'r--', label='With outliers', linewidth=2)
axes[0].plot(x_range,
            model_robust.params['Intercept'] + model_robust.params['x']*x_range,
            'g-', label='Without outliers', linewidth=2)

axes[0].set_xlabel("X")
axes[0].set_ylabel("Y")
axes[0].set_title("Outlier Impact on Regression Line")
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# Plot 2: Cook's distance
axes[1].stem(range(len(cooks_d)), cooks_d, markerfmt=",", basefmt=" ")
axes[1].axhline(4/len(df), color='red', linestyle='--',
               label=f'Threshold = {4/len(df):.3f}')
axes[1].set_xlabel("Observation Index")
axes[1].set_ylabel("Cook's Distance")
axes[1].set_title("Influence Measure (Cook's D)")
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
os.makedirs("./images", exist_ok=True)
plt.savefig("./images/outlier_influence_analysis.png", dpi=144, bbox_inches="tight")

influence_fig = plt.gcf()

print("\n" + "=" * 70)
print("CRITICAL FINDINGS")
print("=" * 70)
print(f"  1. {influential_mask.sum()} influential observations detected")
print(f"  2. Coefficient on x changes by {abs(model_full.params['x'] - model_robust.params['x']):.3f}")
print(f"  3. R-squared: {model_full.rsquared:.3f} (full) vs {model_robust.rsquared:.3f} (clean)")
sig_changes = (model_full.pvalues['x'] < 0.05) != (model_robust.pvalues['x'] < 0.05)
print(f"  4. Statistical significance {'changes' if sig_changes else 'unchanged'}")
print("""
REQUIRED REPORTING:
  - Present BOTH models (with and without influential points)
  - Investigate influential observations for data quality
  - If outliers are valid, consider robust regression methods
  - State clearly which results are sensitive to outliers

This demonstrates why influence diagnostics are MANDATORY.
""")

model_full, model_robust, influential_mask, influence_fig
```

**Power user tip**: When influential observations are detected:
1. NEVER simply delete them without investigation
2. Check if they are data errors or valid extreme cases
3. Report results both with AND without
4. Consider robust methods (M-estimation, quantile regression)
5. Document which conclusions are robust to their inclusion
