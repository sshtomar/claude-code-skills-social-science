# Visualization Skill -- Detailed Code Examples

These examples complement [SKILL.md](SKILL.md) with full, copy-paste-ready code templates.
All code is pure Python intended for a single Marimo cell -- no `@app.cell` decorators,
no `def` wrappers, no `plt.show()`.

---

## Treatment Effects (Forest Plot)

Visualizing treatment effects with proper uncertainty bands. Forest plots are the gold
standard for showing treatment effects. Always include: point estimates, confidence
intervals, sample sizes, p-values, and a reference line at zero.

```python
# Treatment effects must show uncertainty to enable proper inference.
# This example shows the gold standard for presenting experimental
# results with multiple treatments.

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import os

# Simulated treatment effects from an experiment
treatments = ['Control', 'Treatment A', 'Treatment B', 'Treatment C']
effects = [0, 2.3, 3.7, 1.8]
std_errors = [0.5, 0.6, 0.8, 0.7]
sample_sizes = [102, 98, 95, 101]
p_values = [1.000, 0.001, 0.0001, 0.042]

# MANDATORY: Colorblind-safe palette
colors = ['#808080', '#0173B2', '#029E73', '#DE8F05']

fig, ax = plt.subplots(figsize=(10, 6), dpi=144)

# Calculate 95% confidence intervals
ci_lower = [e - 1.96*se for e, se in zip(effects, std_errors)]
ci_upper = [e + 1.96*se for e, se in zip(effects, std_errors)]

# Create coefficient plot (forest plot style)
y_positions = range(len(treatments))

for i, (treatment, effect, lower, upper, n, p, color) in enumerate(
    zip(treatments, effects, ci_lower, ci_upper, sample_sizes, p_values, colors)
):
    # Plot point estimate
    ax.scatter(effect, i, s=150, color=color, zorder=3,
              edgecolors='black', linewidth=1.5)

    # Plot confidence interval
    ax.plot([lower, upper], [i, i], linewidth=3, color=color, alpha=0.7)

    # Add caps to CI
    cap_width = 0.05
    ax.plot([lower, lower], [i-cap_width, i+cap_width], linewidth=2, color=color)
    ax.plot([upper, upper], [i-cap_width, i+cap_width], linewidth=2, color=color)

    # Add text annotations with sample size and p-value
    significance = '***' if p < 0.001 else '**' if p < 0.01 else '*' if p < 0.05 else 'ns'
    ax.text(upper + 0.2, i, f'n={n}, p={p:.3f} {significance}',
           verticalalignment='center', fontsize=9)

# MANDATORY: Reference line at zero
ax.axvline(0, color='red', linestyle='--', alpha=0.5, linewidth=1.5,
          label='No effect')

# Shade region of practical significance (example: +/-0.5)
ax.axvspan(-0.5, 0.5, alpha=0.1, color='gray',
          label='Region of practical equivalence')

# MANDATORY: Complete labeling
ax.set_yticks(y_positions)
ax.set_yticklabels(treatments)
ax.set_xlabel('Treatment Effect (units of outcome)', fontweight='bold', fontsize=12)
ax.set_title('Treatment Effects with 95% Confidence Intervals\nRelative to Control Group',
            fontweight='bold', fontsize=14)

# Add grid for easier reading
ax.grid(True, axis='x', alpha=0.3, linestyle='--')

# Legend
ax.legend(loc='upper right', frameon=True)

# Add interpretation guide
fig.text(0.12, 0.02,
        'Interpretation: Points show estimates, bars show 95% CI. ' +
        'Effects excluding zero are statistically significant at alpha=0.05.',
        fontsize=9, style='italic', wrap=True)

# Statistical significance legend
fig.text(0.88, 0.02,
        '*** p<0.001, ** p<0.01, * p<0.05, ns: not significant',
        ha='right', fontsize=8, style='italic')

plt.tight_layout(rect=[0, 0.05, 1, 1])

# Save
os.makedirs("./images", exist_ok=True)
plt.savefig("./images/treatment_effects.png", dpi=144, bbox_inches="tight")
plt.savefig("./images/treatment_effects.pdf", bbox_inches="tight")

print("Treatment effect plot created with:")
print("   - 95% confidence intervals")
print("   - Sample sizes and p-values")
print("   - Colorblind-safe colors")
print("   - Reference line at zero")
print("   - Region of practical equivalence")

# CRITICAL: Last expression is figure object for inline notebook display
plt.gcf()
```

---

## Time Series with Intervention

Time series with intervention points and uncertainty bands. For interrupted time
series: always mark the intervention clearly, show pre/post trends separately,
quantify level and slope changes, and include uncertainty bands.

```python
# Time series plots must clearly show when interventions occurred
# and quantify uncertainty around trends. This example shows best
# practices for interrupted time series visualization.

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from scipy import stats
import os

# Generate example time series data
np.random.seed(42)
dates = pd.date_range('2020-01-01', '2023-12-31', freq='M')
n_points = len(dates)

# Pre-intervention trend
pre_intervention = 36  # Month 36 is intervention
trend_pre = 100 + 2 * np.arange(pre_intervention)
noise_pre = np.random.normal(0, 10, pre_intervention)

# Post-intervention (level shift + trend change)
level_shift = 20
trend_change = -1.5
trend_post = (100 + 2 * pre_intervention + level_shift +
             trend_change * np.arange(n_points - pre_intervention))
noise_post = np.random.normal(0, 12, n_points - pre_intervention)

# Combine
values = np.concatenate([trend_pre + noise_pre, trend_post + noise_post])

df = pd.DataFrame({
    'date': dates,
    'value': values,
    'period': ['Pre' if i < pre_intervention else 'Post' for i in range(n_points)]
})

# Calculate rolling mean and std for uncertainty band
df['rolling_mean'] = df['value'].rolling(window=3, center=True).mean()
df['rolling_std'] = df['value'].rolling(window=3, center=True).std()

# VISUALIZATION
fig, ax = plt.subplots(figsize=(14, 7), dpi=144)

# Different colors for pre/post periods
pre_color = '#0173B2'  # Blue
post_color = '#DE8F05'  # Orange

# Plot pre-intervention
pre_data = df[df['period'] == 'Pre']
ax.plot(pre_data['date'], pre_data['value'],
       marker='o', markersize=4, linewidth=1.5,
       color=pre_color, label='Pre-intervention', alpha=0.8)

# Plot post-intervention
post_data = df[df['period'] == 'Post']
ax.plot(post_data['date'], post_data['value'],
       marker='s', markersize=4, linewidth=1.5,
       color=post_color, label='Post-intervention', alpha=0.8)

# Add uncertainty bands (+/-1.96 SE)
ax.fill_between(df['date'],
               df['rolling_mean'] - 1.96*df['rolling_std'].fillna(0),
               df['rolling_mean'] + 1.96*df['rolling_std'].fillna(0),
               alpha=0.2, color='gray', label='95% CI (rolling)')

# MANDATORY: Mark intervention point
intervention_date = dates[pre_intervention]
ax.axvline(intervention_date, color='red', linestyle='--', linewidth=2,
          label='Intervention', alpha=0.7)

# Add shaded region for intervention period
ax.axvspan(intervention_date, dates[-1], alpha=0.1, color='yellow')

# Fit trend lines for each period
from sklearn.linear_model import LinearRegression

# Pre-intervention trend
X_pre = np.arange(len(pre_data)).reshape(-1, 1)
model_pre = LinearRegression().fit(X_pre, pre_data['value'])
trend_line_pre = model_pre.predict(X_pre)
ax.plot(pre_data['date'], trend_line_pre, '--',
       color=pre_color, linewidth=2, alpha=0.5)

# Post-intervention trend
X_post = np.arange(len(post_data)).reshape(-1, 1)
model_post = LinearRegression().fit(X_post, post_data['value'])
trend_line_post = model_post.predict(X_post)
ax.plot(post_data['date'], trend_line_post, '--',
       color=post_color, linewidth=2, alpha=0.5)

# Add annotations with effect sizes
pre_slope = model_pre.coef_[0]
post_slope = model_post.coef_[0]
level_change = trend_line_post[0] - trend_line_pre[-1]

# Text box with results
textstr = f'Pre-trend: {pre_slope:.2f}/month\n'
textstr += f'Post-trend: {post_slope:.2f}/month\n'
textstr += f'Level change: {level_change:.1f} units\n'
textstr += f'Trend change: {post_slope - pre_slope:.2f}/month'

props = dict(boxstyle='round', facecolor='wheat', alpha=0.8)
ax.text(0.02, 0.98, textstr, transform=ax.transAxes, fontsize=10,
       verticalalignment='top', bbox=props)

# MANDATORY: Complete labeling
ax.set_xlabel('Date', fontweight='bold', fontsize=12)
ax.set_ylabel('Outcome Measure (units)', fontweight='bold', fontsize=12)
ax.set_title('Interrupted Time Series Analysis\nWith Intervention Effect Quantification',
            fontweight='bold', fontsize=14)

# Format x-axis dates
import matplotlib.dates as mdates
ax.xaxis.set_major_locator(mdates.YearLocator())
ax.xaxis.set_major_formatter(mdates.DateFormatter('%Y'))
ax.xaxis.set_minor_locator(mdates.MonthLocator([1, 4, 7, 10]))

# Grid and legend
ax.grid(True, alpha=0.3, linestyle='--')
ax.legend(loc='upper left', frameon=True)

# Add note about statistical testing
fig.text(0.5, 0.01,
        'Note: Formal interrupted time series analysis required for causal inference',
        ha='center', fontsize=9, style='italic')

plt.tight_layout()

# Save
os.makedirs("./images", exist_ok=True)
plt.savefig("./images/time_series_intervention.png", dpi=144, bbox_inches="tight")
plt.savefig("./images/time_series_intervention.pdf", bbox_inches="tight")

print("Time series plot created with:")
print("   - Clear intervention marking")
print("   - Pre/post trend lines")
print("   - Uncertainty bands")
print("   - Effect size quantification")
print("   - Proper date formatting")

# CRITICAL: Last expression is figure object for inline notebook display
plt.gcf()
```

---

## Multi-Panel Publication Figure

Multi-panel figures are standard in publications. This example shows how to create
a complex figure with multiple related plots that share formatting and meet journal
standards.

For multi-panel figures: use GridSpec for precise control, maintain consistent
aesthetics across panels, label panels with letters (A, B, C...), and include a
comprehensive caption that explains each panel.

```python
# Multi-panel publication-ready figure with shared aesthetics.

import matplotlib.pyplot as plt
import matplotlib.gridspec as gridspec
import numpy as np
import pandas as pd
import seaborn as sns
from scipy import stats
import os

# Generate example data
np.random.seed(123)
n = 200
df = pd.DataFrame({
    'x': np.random.normal(50, 15, n),
    'y': np.random.normal(100, 20, n),
    'group': np.random.choice(['Control', 'Treatment'], n),
    'covariate': np.random.uniform(0, 100, n)
})

# Add treatment effect
treatment_mask = df['group'] == 'Treatment'
df.loc[treatment_mask, 'y'] += 10 + 0.3 * df.loc[treatment_mask, 'covariate']

# MANDATORY: Set up publication-quality figure
# For Nature/Science: width = 180mm (7.09 inches) for full page
fig = plt.figure(figsize=(7, 8), dpi=300)

# Use GridSpec for complex layout
gs = gridspec.GridSpec(3, 2, height_ratios=[1, 1, 0.8],
                      width_ratios=[1, 1], hspace=0.3, wspace=0.3)

# Colorblind-safe colors
colors = {'Control': '#0173B2', 'Treatment': '#DE8F05'}

# ---- PANEL A: Distribution comparison ----
ax_a = fig.add_subplot(gs[0, :])

for group in ['Control', 'Treatment']:
    subset = df[df['group'] == group]['y']

    # Histogram with KDE
    counts, bins, _ = ax_a.hist(subset, bins=20, alpha=0.5,
                                label=group, color=colors[group],
                                edgecolor='black', linewidth=0.5)

    # Add KDE
    kde = stats.gaussian_kde(subset)
    x_range = np.linspace(subset.min(), subset.max(), 100)
    kde_values = kde(x_range) * len(subset) * (bins[1] - bins[0])
    ax_a.plot(x_range, kde_values, color=colors[group],
             linewidth=2, alpha=0.8)

    # Add mean line
    mean_val = subset.mean()
    ax_a.axvline(mean_val, color=colors[group], linestyle='--',
                linewidth=2, alpha=0.7)

    # Add text with stats
    ax_a.text(mean_val, ax_a.get_ylim()[1]*0.9,
             f'mu={mean_val:.1f}',
             ha='center', fontsize=8, color=colors[group])

ax_a.set_xlabel('Outcome (units)', fontweight='bold')
ax_a.set_ylabel('Frequency', fontweight='bold')
ax_a.set_title('A. Distribution by Group', fontweight='bold', loc='left')
ax_a.legend(loc='upper right')
ax_a.grid(True, alpha=0.3)

# Statistical test annotation
t_stat, p_value = stats.ttest_ind(df[df['group'] == 'Control']['y'],
                                  df[df['group'] == 'Treatment']['y'])
ax_a.text(0.02, 0.95, f't-test: p={p_value:.3f}',
         transform=ax_a.transAxes, fontsize=9,
         bbox=dict(boxstyle='round', facecolor='white', alpha=0.8))

# ---- PANEL B: Scatter plot with regression ----
ax_b = fig.add_subplot(gs[1, 0])

for group in ['Control', 'Treatment']:
    subset = df[df['group'] == group]
    ax_b.scatter(subset['covariate'], subset['y'],
                alpha=0.6, s=30, color=colors[group],
                edgecolor='black', linewidth=0.5, label=group)

    # Add regression line
    slope, intercept, r_value, _, _ = stats.linregress(subset['covariate'], subset['y'])
    x_line = np.linspace(subset['covariate'].min(), subset['covariate'].max(), 100)
    y_line = slope * x_line + intercept
    ax_b.plot(x_line, y_line, color=colors[group],
             linewidth=2, alpha=0.8)

ax_b.set_xlabel('Covariate (units)', fontweight='bold')
ax_b.set_ylabel('Outcome (units)', fontweight='bold')
ax_b.set_title('B. Relationship with Covariate', fontweight='bold', loc='left')
ax_b.legend(loc='upper left', fontsize=9)
ax_b.grid(True, alpha=0.3)

# ---- PANEL C: Box plot comparison ----
ax_c = fig.add_subplot(gs[1, 1])

positions = [1, 2]
box_data = [df[df['group'] == 'Control']['y'],
           df[df['group'] == 'Treatment']['y']]

bp = ax_c.boxplot(box_data, positions=positions,
                  widths=0.6, patch_artist=True,
                  showfliers=True, showmeans=True)

# Color the boxes
for patch, group in zip(bp['boxes'], ['Control', 'Treatment']):
    patch.set_facecolor(colors[group])
    patch.set_alpha(0.7)

# Customize appearance
for element in ['whiskers', 'fliers', 'means', 'medians', 'caps']:
    plt.setp(bp[element], color='black', linewidth=1.5)

ax_c.set_xticks(positions)
ax_c.set_xticklabels(['Control', 'Treatment'])
ax_c.set_ylabel('Outcome (units)', fontweight='bold')
ax_c.set_title('C. Group Comparison', fontweight='bold', loc='left')
ax_c.grid(True, alpha=0.3, axis='y')

# Add sample sizes
for i, (pos, group) in enumerate(zip(positions, ['Control', 'Treatment'])):
    n_group = len(df[df['group'] == group])
    ax_c.text(pos, ax_c.get_ylim()[0] - 5, f'n={n_group}',
             ha='center', fontsize=9)

# ---- PANEL D: Effect size with CI ----
ax_d = fig.add_subplot(gs[2, :])

# Calculate effect sizes for different quantiles
quantiles = [0.1, 0.25, 0.5, 0.75, 0.9]
effects = []
ci_lower = []
ci_upper = []

for q in quantiles:
    control_q = df[df['group'] == 'Control']['y'].quantile(q)
    treatment_q = df[df['group'] == 'Treatment']['y'].quantile(q)
    effect = treatment_q - control_q
    effects.append(effect)

    # Bootstrap CI
    n_bootstrap = 1000
    bootstrap_effects = []
    for _ in range(n_bootstrap):
        control_sample = df[df['group'] == 'Control']['y'].sample(n=100, replace=True)
        treatment_sample = df[df['group'] == 'Treatment']['y'].sample(n=100, replace=True)
        bootstrap_effects.append(treatment_sample.quantile(q) - control_sample.quantile(q))

    ci_lower.append(np.percentile(bootstrap_effects, 2.5))
    ci_upper.append(np.percentile(bootstrap_effects, 97.5))

# Plot quantile treatment effects
ax_d.errorbar(quantiles, effects, yerr=[np.array(effects) - np.array(ci_lower),
                                        np.array(ci_upper) - np.array(effects)],
             fmt='o-', markersize=8, linewidth=2, capsize=5,
             color='#CC78BC', ecolor='gray', alpha=0.8)

ax_d.axhline(0, color='red', linestyle='--', alpha=0.5, linewidth=1.5)
ax_d.set_xlabel('Quantile', fontweight='bold')
ax_d.set_ylabel('Treatment Effect (units)', fontweight='bold')
ax_d.set_title('D. Quantile Treatment Effects (95% Bootstrap CI)',
              fontweight='bold', loc='left')
ax_d.grid(True, alpha=0.3)

# Overall title
fig.suptitle('Comprehensive Treatment Effect Analysis',
            fontsize=16, fontweight='bold', y=0.98)

# Add figure caption
caption = ("Figure 1. Multi-panel analysis of treatment effects. " +
          "(A) Distribution comparison showing treatment shifts the outcome distribution. " +
          "(B) Covariate relationship reveals heterogeneous treatment effects. " +
          "(C) Box plot comparison with means (triangles) and medians (lines). " +
          "(D) Quantile treatment effects show larger effects at higher quantiles.")

fig.text(0.1, 0.01, caption, fontsize=9, wrap=True,
        ha='left', style='italic')

plt.tight_layout(rect=[0, 0.05, 1, 0.96])

# Save in multiple formats
os.makedirs("./images", exist_ok=True)
plt.savefig("./images/figure1_publication.pdf", bbox_inches="tight", dpi=300)
plt.savefig("./images/figure1_review.png", bbox_inches="tight", dpi=300)
plt.savefig("./images/figure1_presentation.png", bbox_inches="tight", dpi=144)

print("Publication-ready multi-panel figure created:")
print("   - Four complementary panels (A-D)")
print("   - Consistent color scheme throughout")
print("   - Statistical annotations")
print("   - Bootstrap confidence intervals")
print("   - Complete figure caption")
print("   - Saved in PDF (submission) and PNG (review) formats")

# CRITICAL: Last expression is figure object for inline notebook display
plt.gcf()
```
