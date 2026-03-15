# Descriptive Statistics -- Detailed Examples

This file contains extended code templates for the `descriptive-statistics` skill.
See [SKILL.md](SKILL.md) for the overview, mandatory requirements, and interpretation guide.

---

## Basic: Survey Data Descriptive Statistics

Survey data requires checking for response patterns, missing data from non-response, and scale distributions to identify potential response biases or data entry errors.

```python
import pandas as pd
import numpy as np

# Check response scales
likert_cols = [col for col in df.columns if 'rating' in col.lower() or 'scale' in col.lower()]

if likert_cols:
    print("Likert Scale Variables:")
    for _col in likert_cols:
        print(f"\n{_col}:")
        print(f"  Range: {df[_col].min()} - {df[_col].max()}")
        print(f"  Mean: {df[_col].mean():.2f}, Median: {df[_col].median():.2f}")
        print(f"  % at ceiling: {(df[_col] == df[_col].max()).mean()*100:.1f}%")
        print(f"  % at floor: {(df[_col] == df[_col].min()).mean()*100:.1f}%")

# Check for response patterns (straight-lining)
if len(likert_cols) > 3:
    straight_line = (df[likert_cols].std(axis=1) == 0).sum()
    print(f"\nStraight-lining detected: {straight_line} respondents ({straight_line/len(df)*100:.1f}%)")
```

**Output interpretation:**
- Ceiling/floor effects (>15% at extremes suggests scale problems)
- Straight-lining (>5% suggests inattentive respondents)
- Unexpected ranges (values outside scale bounds indicate data errors)

---

## Basic: Multi-Select Survey Questions

Multi-select questions appear in two common formats depending on survey platform. ALWAYS inspect before analyzing to avoid counting errors.

- **Format 1 (Binary/Dummy)**: ODK, SurveyCTO, Qualtrics, RedCap -- One column per option with values {0, 1, NaN}. Example: `activities/Business`, `activities/Farming`
- **Format 2 (Concatenated)**: Google Forms, TypeForm, some Excel -- One column with space/comma-separated text. Example: `activities` = `"Business Farming CHE"`

### Step 1: Inspect the format

```python
import pandas as pd

# STEP 1: Identify potential multi-select columns
# Look for column name patterns
potential_multiselect = [col for col in df.columns
                        if 'select all' in col.lower()
                        or col.count('/') > 0  # Binary format indicator
                        or 'activities' in col.lower()]

print("=" * 70)
print("MULTI-SELECT QUESTION FORMAT INSPECTION")
print("=" * 70)

# STEP 2: For each potential column, check format
for _col in potential_multiselect[:5]:  # Check first 5
    print(f"\nColumn: {_col}")
    print(f"Data type: {df[_col].dtype}")

    # Check unique values
    unique_vals = df[_col].dropna().unique()
    n_unique = len(unique_vals)

    print(f"Unique values: {n_unique}")

    # DIAGNOSTIC: Is this binary format?
    if df[_col].dtype in ['float64', 'int64'] and set(unique_vals).issubset({0, 1}):
        print("-> FORMAT: Binary/Dummy variable (count where value = 1)")
        missing = df[_col].isna().sum()
        zeros = (df[_col] == 0).sum()
        ones = (df[_col] == 1).sum()
        print(f"  Missing: {missing} ({missing/len(df)*100:.1f}%)")
        print(f"  0 (not selected): {zeros}")
        print(f"  1 (selected): {ones}")

    # DIAGNOSTIC: Is this concatenated format?
    elif df[_col].dtype == 'object':
        print("-> FORMAT: Concatenated string (parse with .str.contains)")
        missing = df[_col].isna().sum()
        print(f"  Missing: {missing} ({missing/len(df)*100:.1f}%)")
        print(f"  Sample values:")
        for _val in df[_col].dropna().head(3):
            val_str = str(_val)[:70] + "..." if len(str(_val)) > 70 else str(_val)
            print(f"    - {val_str}")
    else:
        print(f"-> UNKNOWN FORMAT - Manual inspection needed")
```

### Step 2a: Analyze binary/dummy format

```python
import pandas as pd

# Identify all binary columns for a multi-select question
question_prefix = "What are your main income-generating activities? (select all that apply)/"
activity_cols = [col for col in df.columns if col.startswith(question_prefix)]

print("=" * 70)
print("BINARY FORMAT MULTI-SELECT ANALYSIS")
print("=" * 70)
print(f"Total respondents: {len(df)}")
print()

results = []
for _col in activity_cols:
    activity_name = _col.replace(question_prefix, "")

    # CRITICAL: Count only where value = 1 (NOT .notna() which counts 0s too!)
    count = (df[_col] == 1).sum()
    percentage = (count / len(df)) * 100

    results.append({
        'Activity': activity_name,
        'N': count,
        'Percentage': percentage
    })

results_df = pd.DataFrame(results).sort_values('N', ascending=False)
print(results_df.to_string(index=False))

# Calculate average selections per person
total_selections = sum(r['N'] for r in results)
avg_per_person = total_selections / len(df)
print(f"\nAverage selections per person: {avg_per_person:.2f}")

results_df
```

### Step 2b: Analyze concatenated string format

```python
import pandas as pd

col = 'main_income_generating'  # Adjust column name
assert col in df.columns, f"Column {col} not found"

# Define possible options to search for
possible_activities = [
    'Community Health Entrepreneur (CHE)',
    'Community Health Promoter (CHP)',
    'Business',
    'Farming',
    'Casual work',
    'Teaching',
    'Tailoring',
    'Other'
]

print("=" * 70)
print("CONCATENATED STRING MULTI-SELECT ANALYSIS")
print("=" * 70)
print(f"Total respondents: {len(df)}")
print(f"Missing: {df[col].isna().sum()}")
print()

results = []
for _activity in possible_activities:
    # CRITICAL: Use regex=False for literal matching (parentheses are special in regex!)
    count = df[col].str.contains(_activity, na=False, regex=False).sum()
    percentage = (count / len(df)) * 100

    if count > 0:  # Only include if found
        results.append({
            'Activity': _activity,
            'N': count,
            'Percentage': percentage
        })

results_df = pd.DataFrame(results).sort_values('N', ascending=False)
print(results_df.to_string(index=False))

# Calculate average selections per person
total_selections = sum(r['N'] for r in results)
avg_per_person = total_selections / len(df)
print(f"\nAverage selections per person: {avg_per_person:.2f}")

results_df
```

**Output interpretation:**

- **Binary format**: Value counts show {0, 1}. Use `(df[col] == 1).sum()` to count selections. Using `.notna().sum()` counts BOTH 0s and 1s, giving wrong totals. Missing values (NaN) represent true non-response, not "not selected".
- **Concatenated format**: Sample values show multiple activities in one string. MUST use `regex=False` in `.str.contains()` if options have special chars like parentheses. Delimiter varies (space, comma, semicolon) -- inspect samples first. Person can select multiple activities, so counts will sum to > 100%.
- **Common error**: Using `.notna()` on binary format counts all non-missing as "selected". Fix: Always use `== 1` for binary, `.str.contains()` for strings.

**Best practice:** ALWAYS run format inspection first:
1. Check data type (float/int = binary, object = string)
2. Check unique values (`value_counts(dropna=False)`)
3. View sample rows to confirm structure
4. Choose appropriate counting method

Survey platforms export differently:
- **Binary**: ODK, SurveyCTO, Qualtrics, RedCap, LimeSurvey
- **Concatenated**: Google Forms, TypeForm, some Excel/manual entry

Document which format you found and method used!

---

## Intermediate: Skewed Income Data

Income data is typically right-skewed with outliers. Report both standard statistics and robust alternatives, and consider log transformation for modeling.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import os

income_col = 'income'  # Adjust as needed
assert income_col in df.columns, f"Column {income_col} not found"

income = df[income_col].dropna()

# Report both parametric and robust statistics
print("Income Distribution Analysis")
print("=" * 50)
print(f"N: {len(income):,}")
print(f"\nCentral Tendency:")
print(f"  Mean: ${income.mean():,.2f}")
print(f"  Median: ${income.median():,.2f}")
print(f"  Trimmed Mean (5%): ${stats.trim_mean(income, 0.05):,.2f}")

print(f"\nDispersion:")
print(f"  Std Dev: ${income.std():,.2f}")
print(f"  IQR: ${income.quantile(0.75) - income.quantile(0.25):,.2f}")
print(f"  MAD: ${stats.median_abs_deviation(income):,.2f}")

print(f"\nDistribution Shape:")
print(f"  Skewness: {income.skew():.2f}")
print(f"  Kurtosis: {income.kurtosis():.2f}")

# Suggest transformation if highly skewed
if abs(income.skew()) > 2:
    print(f"\nHigh skewness detected. Consider log transformation.")
    log_income = np.log1p(income)  # log(1+x) to handle zeros
    print(f"  Log-transformed skewness: {log_income.skew():.2f}")

# Percentiles for inequality measures
print(f"\nPercentiles:")
for _p in [10, 25, 50, 75, 90, 95, 99]:
    print(f"  P{_p}: ${income.quantile(_p/100):,.2f}")

print(f"\nInequality Measures:")
print(f"  P90/P10 ratio: {income.quantile(0.9) / income.quantile(0.1):.2f}")
print(f"  P90/P50 ratio: {income.quantile(0.9) / income.quantile(0.5):.2f}")

# Visualize with both linear and log scales
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# Original scale histogram
axes[0].hist(income, bins=50, edgecolor='black', alpha=0.7)
axes[0].set_xlabel('Income ($)')
axes[0].set_ylabel('Frequency')
axes[0].set_title('Income Distribution (Linear Scale)')

# Log scale histogram
axes[1].hist(income, bins=50, edgecolor='black', alpha=0.7)
axes[1].set_xlabel('Income ($)')
axes[1].set_ylabel('Frequency')
axes[1].set_title('Income Distribution (Log Scale)')
axes[1].set_xscale('log')

# Box plot to show outliers
axes[2].boxplot(income, vert=True)
axes[2].set_ylabel('Income ($)')
axes[2].set_title('Income Box Plot')
axes[2].set_yscale('log')

plt.tight_layout()
os.makedirs("./images", exist_ok=True)
plt.savefig("./images/income_distribution.png", dpi=144, bbox_inches="tight")

plt.gcf()
```

**Lesson:** For skewed data:
1. Always report both mean and median
2. Consider robust statistics (trimmed mean, MAD)
3. Visualize on both linear and log scales
4. Document transformation decisions

---

## Advanced: Panel/Longitudinal Data

Panel data requires checking both cross-sectional and time-series properties. Examine balance, attrition, and within vs. between variation.

```python
import pandas as pd
import numpy as np

# Identify panel structure columns
unit_col = 'unit_id'  # Adjust as needed
time_col = 'year'      # Adjust as needed

assert {unit_col, time_col}.issubset(df.columns), f"Panel columns not found"

print("PANEL DATA STRUCTURE")
print("=" * 60)

# Basic panel properties
n_units = df[unit_col].nunique()
n_periods = df[time_col].nunique()
n_obs = len(df)

print(f"Units: {n_units:,}")
print(f"Time periods: {n_periods}")
print(f"Total observations: {n_obs:,}")
print(f"Theoretical balanced panel size: {n_units * n_periods:,}")

# Check balance
obs_per_unit = df.groupby(unit_col).size()
is_balanced = (obs_per_unit == n_periods).all()

print(f"\nPanel balance: {'Balanced' if is_balanced else 'Unbalanced'}")
if not is_balanced:
    print(f"  Units with complete data: {(obs_per_unit == n_periods).sum()} ({(obs_per_unit == n_periods).sum()/n_units*100:.1f}%)")
    print(f"  Mean observations per unit: {obs_per_unit.mean():.1f}")
    print(f"  Min observations: {obs_per_unit.min()}")
    print(f"  Max observations: {obs_per_unit.max()}")

# Attrition analysis
first_period = df[time_col].min()
last_period = df[time_col].max()

units_first = set(df[df[time_col] == first_period][unit_col])
units_last = set(df[df[time_col] == last_period][unit_col])

attrition = len(units_first - units_last)
entry = len(units_last - units_first)

print(f"\nPanel dynamics:")
print(f"  Units at start: {len(units_first):,}")
print(f"  Units at end: {len(units_last):,}")
print(f"  Attrition: {attrition} units ({attrition/len(units_first)*100:.1f}%)")
print(f"  Late entry: {entry} units")

# Within vs. between variation for numeric variables
numeric_cols = df.select_dtypes(include=[np.number]).columns
numeric_cols = [c for c in numeric_cols if c not in [unit_col, time_col]]

if numeric_cols:
    print(f"\nWITHIN VS. BETWEEN VARIATION")
    print("=" * 60)

    for _col in numeric_cols[:5]:  # First 5 numeric variables
        # Overall variation
        overall_std = df[_col].std()

        # Between variation (across units)
        unit_means = df.groupby(unit_col)[_col].mean()
        between_std = unit_means.std()

        # Within variation (within units over time)
        df_demeaned = df[_col] - df.groupby(unit_col)[_col].transform('mean')
        within_std = df_demeaned.std()

        print(f"\n{_col}:")
        print(f"  Overall SD: {overall_std:.3f}")
        print(f"  Between SD: {between_std:.3f} ({between_std/overall_std*100:.1f}% of total)")
        print(f"  Within SD:  {within_std:.3f} ({within_std/overall_std*100:.1f}% of total)")

        # Check if mostly cross-sectional or time-series variation
        if between_std > within_std * 2:
            print(f"  -> Primarily cross-sectional variation")
        elif within_std > between_std * 2:
            print(f"  -> Primarily time-series variation")
        else:
            print(f"  -> Substantial both between and within variation")

obs_per_unit
```

**Best practice:** For panel data:
1. Always check balance and attrition patterns
2. Decompose variation (within/between) to inform model choice
3. Consider if fixed effects will absorb key variables
4. Document entry/exit patterns for external validity
