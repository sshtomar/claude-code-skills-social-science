# Literature Review Examples

<examples>

<example context="education_policy_cct" difficulty="intermediate">
<description>Systematic review of conditional cash transfers and educational outcomes in developing countries</description>
<code>
```python
import pandas as pd
from datetime import date

# LITERATURE REVIEW: Conditional Cash Transfers and Education
# ============================================================

search_strategy = {
    "research_question": (
        "What is the effect of conditional cash transfer (CCT) programs "
        "on educational outcomes (enrollment, attendance, test scores) "
        "in low- and middle-income countries?"
    ),
    "framework": "SPIDER",
    "sample": "School-age children in low- and middle-income countries",
    "phenomenon": "Conditional cash transfer programs tied to school attendance",
    "design": "RCT, DID, IV, RDD",
    "evaluation": "Enrollment, attendance, grade progression, test scores, dropout",
    "research_type": "Quantitative",
    "search_terms": [
        '("conditional cash transfer" OR "CCT" OR "Progresa" OR "Oportunidades" OR "Bolsa Familia")',
        'AND ("education" OR "school enrollment" OR "attendance" OR "learning outcomes" OR "test scores")',
        'AND ("developing countries" OR "low-income" OR "Global South" OR "Latin America" OR "Sub-Saharan Africa")',
    ],
    "databases": [
        "Google Scholar",
        "NBER Working Papers",
        "J-PAL Evidence",
        "3ie Development Evidence Portal",
        "World Bank Open Knowledge Repository",
    ],
    "date_range": "2000-2025",
    "inclusion_criteria": [
        "Empirical study with quantitative educational outcomes",
        "Study design: RCT, DID, IV, or RDD",
        "Population: school-age children (5-18) in LMICs",
        "CCT program with explicit education conditionality",
    ],
    "exclusion_criteria": [
        "Unconditional cash transfers (different mechanism)",
        "Purely qualitative studies without outcome measures",
        "Studies with N < 200",
        "Reviews and meta-analyses (used for citation chaining only)",
    ],
    "review_type": "systematic",
    "date_executed": str(date.today()),
}

print("=" * 60)
print("SEARCH PROTOCOL")
print("=" * 60)
for key, value in search_strategy.items():
    if isinstance(value, list):
        print(f"\n{key}:")
        for _item in value:
            print(f"  - {_item}")
    else:
        print(f"\n{key}: {value}")
```
</code>
<output_interpretation>
The search strategy cell documents everything needed to reproduce the review.
Key choices: limiting to RCTs and quasi-experimental designs for causal evidence,
including J-PAL and 3ie alongside Google Scholar for development-specific coverage,
and excluding unconditional transfers which operate through different mechanisms.
</output_interpretation>
</example>

<example context="labor_minimum_wage" difficulty="intermediate">
<description>Evidence table and quality assessment for minimum wage employment effects</description>
<code>
```python
import pandas as pd

# Evidence Table: Minimum Wage and Employment
# ============================================================

sources = [
    {
        "authors": "Card & Krueger",
        "year": 1994,
        "title": "Minimum Wages and Employment: A Case Study of the Fast-Food Industry in New Jersey and Pennsylvania",
        "journal": "American Economic Review",
        "methodology": "DID",
        "sample_size": "N=410 restaurants",
        "geographic_scope": "New Jersey/Pennsylvania, USA",
        "key_finding": "No significant negative employment effect from NJ minimum wage increase",
        "effect_size": "+2.76 FTE employees (SE=1.34)",
        "quality": "high",
        "relevance": "high",
        "source_db": "Google Scholar",
        "doi_or_url": "https://doi.org/10.2307/2118030",
    },
    {
        "authors": "Neumark & Wascher",
        "year": 2000,
        "title": "Minimum Wages and Employment: A Case Study of the Fast-Food Industry -- Comment",
        "journal": "American Economic Review",
        "methodology": "DID",
        "sample_size": "N=~400 restaurants",
        "geographic_scope": "New Jersey/Pennsylvania, USA",
        "key_finding": "Using payroll data (not survey), finds negative employment effects",
        "effect_size": "-4.03 FTE employees",
        "quality": "high",
        "relevance": "high",
        "source_db": "Google Scholar",
        "doi_or_url": "https://doi.org/10.1257/aer.90.5.1362",
    },
    {
        "authors": "Dube, Lester & Reich",
        "year": 2010,
        "title": "Minimum Wage Effects Across State Borders",
        "journal": "Review of Economics and Statistics",
        "methodology": "DID (contiguous counties)",
        "sample_size": "N=1,381 county pairs",
        "geographic_scope": "USA (all state borders)",
        "key_finding": "No discernible disemployment effects in restaurant or retail sectors",
        "effect_size": "Employment elasticity: -0.016 to 0.054 (all insignificant)",
        "quality": "high",
        "relevance": "high",
        "source_db": "NBER",
        "doi_or_url": "https://doi.org/10.1162/rest_a_00039",
    },
    {
        "authors": "Cengiz, Dube, Lindner & Zipperer",
        "year": 2019,
        "title": "The Effect of Minimum Wages on Low-Wage Jobs",
        "journal": "Quarterly Journal of Economics",
        "methodology": "Bunching estimator",
        "sample_size": "138 state-level MW events",
        "geographic_scope": "USA (1979-2016)",
        "key_finding": "Missing jobs below new MW offset by excess jobs above; net effect near zero",
        "effect_size": "Overall employment elasticity: -0.04 (SE=0.07)",
        "quality": "high",
        "relevance": "high",
        "source_db": "Google Scholar",
        "doi_or_url": "https://doi.org/10.1093/qje/qjz014",
    },
    {
        "authors": "Harasztosi & Lindner",
        "year": 2019,
        "title": "Who Pays for the Minimum Wage?",
        "journal": "American Economic Review",
        "methodology": "RDD",
        "sample_size": "N=~90,000 firms",
        "geographic_scope": "Hungary",
        "key_finding": "Firms absorb MW increase through reduced profits rather than employment cuts",
        "effect_size": "Employment: -0.7% (insignificant); Profits: -9.3%",
        "quality": "high",
        "relevance": "medium",
        "source_db": "Google Scholar",
        "doi_or_url": "https://doi.org/10.1257/aer.20171445",
    },
]

lit_table = pd.DataFrame(sources)
lit_table = lit_table.sort_values(["quality", "year"], ascending=[False, False])

print(f"Total included studies: {len(lit_table)}")
print(f"\nBy methodology:")
print(lit_table["methodology"].value_counts().to_string())
print(f"\nBy quality:")
print(lit_table["quality"].value_counts().to_string())

lit_table[["authors", "year", "methodology", "effect_size", "quality"]]
```
</code>
<output_interpretation>
This example demonstrates structured recording of a contested literature. The minimum
wage debate has high-quality studies on both sides. The evidence table makes
conflicting findings visible and allows systematic comparison across methodologies.
Note how each study gets a quality rating based on identification strategy, not venue.
</output_interpretation>
</example>

<example context="thematic_synthesis" difficulty="advanced">
<description>Thematic synthesis showing how to organize findings by theme rather than study-by-study</description>
<code>
```python
# THEMATIC SYNTHESIS: Minimum Wage and Employment
# ============================================================

print("=" * 60)
print("EVIDENCE SYNTHESIS")
print("=" * 60)

# Theme 1: Overall employment effects
print("\n--- Theme 1: Overall Employment Effects ---")
print("Studies: Card & Krueger (1994), Neumark & Wascher (2000),")
print("         Dube et al. (2010), Cengiz et al. (2019)")
print()
print("Finding: The weight of recent evidence, using improved identification")
print("strategies (contiguous county pairs, bunching estimators), suggests")
print("that moderate minimum wage increases have near-zero effects on overall")
print("employment. Earlier conflicting results (Card & Krueger vs. Neumark &")
print("Wascher) are partially resolved by data quality differences: the pattern")
print("is consistent with small or zero disemployment effects when better")
print("identification is used.")
print()
print("Strength of evidence: Strong (multiple high-quality studies)")
print("Consistency: Converging toward small/zero effects in recent work")

# Theme 2: Distributional effects
print("\n--- Theme 2: Who Bears the Cost? ---")
print("Studies: Harasztosi & Lindner (2019), Cengiz et al. (2019)")
print()
print("Finding: When minimum wages rise, adjustment occurs primarily through")
print("reduced firm profits and price increases, not through employment cuts.")
print("Firms with low profit margins may reduce hours or slow hiring rather")
print("than laying off workers. The bunching evidence from Cengiz et al. shows")
print("jobs disappear below the new minimum but appear just above it.")
print()
print("Strength of evidence: Moderate (fewer studies, more recent)")
print("Consistency: Consistent direction, limited geographic scope")

# Evidence map
print("\n" + "=" * 60)
print("EVIDENCE MAP")
print("=" * 60)

print("\nConsensus findings:")
print("  1. Moderate MW increases (10-15%) have small or zero aggregate employment effects")
print("  2. Low-wage workers who keep jobs see clear earnings gains")

print("\nContested findings:")
print("  1. Whether very large MW increases (50%+) cause disemployment (limited evidence)")
print("  2. Whether monopsony power or competitive labor market model better explains results")

print("\nKnowledge gaps:")
print("  1. Long-run effects beyond 3-5 years (most studies are short-run)")
print("  2. Effects on informal sector employment in developing countries")
print("  3. Interaction between MW and automation/technology adoption")
print("  4. Effects on firm entry/exit vs. existing firm adjustment")

print("\nMethodological observations:")
print("  - Earlier studies using state-level variation (pre-2010) find larger negative effects")
print("  - More recent studies using local comparisons find smaller effects")
print("  - This pattern suggests earlier estimates suffered from confounding by")
print("    state-level economic trends, which local comparison methods address")
```
</code>
<best_practice>
This example shows proper thematic synthesis:
1. Findings organized by theme, not by study
2. Studies compared and contrasted WITHIN themes
3. Explicit strength-of-evidence assessment
4. Methodological evolution noted (newer methods change conclusions)
5. Gaps identified with specificity (not vague "more research needed")
6. Contested findings presented with both sides and analysis of why they diverge
</best_practice>
</example>

<example context="screening_flow" difficulty="basic">
<description>Documenting the screening and selection process for reproducibility</description>
<code>
```python
import pandas as pd

# SCREENING FLOW
# ============================================================
print("SCREENING FLOW DIAGRAM")
print("=" * 60)

# Document each stage of screening
flow = {
    "Records identified": {
        "Google Scholar": 1240,
        "NBER": 28,
        "J-PAL Evidence": 15,
        "3ie Portal": 42,
        "Citation chaining": 38,
    },
    "Total records": 1363,
    "After deduplication": 987,
    "Title/abstract screened": 987,
    "Excluded at screening": 892,
    "Full-text assessed": 95,
    "Full-text excluded": 53,
    "Included in synthesis": 42,
}

print("\nIdentification:")
for _db, _n in flow["Records identified"].items():
    print(f"  {_db}: n = {_n}")

print(f"\nTotal identified: n = {flow['Total records']}")
print(f"After deduplication: n = {flow['After deduplication']}")

print(f"\nScreening:")
print(f"  Title/abstract screened: n = {flow['Title/abstract screened']}")
print(f"  Excluded at screening: n = {flow['Excluded at screening']}")

print(f"\nEligibility:")
print(f"  Full-text assessed: n = {flow['Full-text assessed']}")
print(f"  Full-text excluded: n = {flow['Full-text excluded']}")

print(f"\nIncluded:")
print(f"  Studies in synthesis: n = {flow['Included in synthesis']}")

# Exclusion reasons at full-text stage
print("\n" + "-" * 40)
print("Full-text exclusion reasons:")
_exclusions = pd.DataFrame([
    {"reason": "No quantitative outcome measure", "count": 15},
    {"reason": "Wrong population (high-income country)", "count": 12},
    {"reason": "Unconditional transfer (not CCT)", "count": 10},
    {"reason": "Study design below threshold (no causal ID)", "count": 9},
    {"reason": "Duplicate (earlier version of included paper)", "count": 4},
    {"reason": "Sample size < 200", "count": 3},
])
print(_exclusions.to_string(index=False))
print(f"\nTotal excluded: {_exclusions['count'].sum()}")
```
</code>
<output_interpretation>
The screening flow makes the selection process transparent and reproducible.
Documenting exclusion reasons at the full-text stage is important for demonstrating
that the review is systematic rather than selective. This enables readers (and
reviewers) to assess whether the inclusion criteria were applied consistently.
</output_interpretation>
</example>

<example context="publication_bias_check" difficulty="advanced">
<description>Checking for publication bias when enough studies exist for quantitative assessment</description>
<code>
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import os

# PUBLICATION BIAS ASSESSMENT
# ============================================================
# RATIONALE: Published studies tend to overstate effects because
# significant results are more likely to be published (Andrews & Kasy, 2019).
# We check for this using a funnel plot and effect-precision relationship.

# Extract effect sizes and standard errors from evidence table
_studies = pd.DataFrame([
    {"study": "Study A", "effect": 0.08, "se": 0.02, "published": True},
    {"study": "Study B", "effect": 0.12, "se": 0.04, "published": True},
    {"study": "Study C", "effect": 0.03, "se": 0.03, "published": False},
    {"study": "Study D", "effect": 0.06, "se": 0.015, "published": True},
    {"study": "Study E", "effect": 0.15, "se": 0.06, "published": True},
    {"study": "Study F", "effect": 0.02, "se": 0.05, "published": False},
    {"study": "Study G", "effect": 0.09, "se": 0.025, "published": True},
    {"study": "Study H", "effect": -0.01, "se": 0.04, "published": False},
    # ... more studies
])

_studies["precision"] = 1 / _studies["se"]
_weighted_mean = np.average(_studies["effect"], weights=_studies["precision"])

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# Funnel plot
axes[0].scatter(_studies["effect"], _studies["precision"],
                c=_studies["published"].map({True: "#2c3e50", False: "#e74c3c"}),
                s=80, zorder=3)
axes[0].axvline(_weighted_mean, color="gray", linestyle="--", alpha=0.5,
                label=f"Weighted mean: {_weighted_mean:.3f}")
axes[0].set_xlabel("Effect Size")
axes[0].set_ylabel("Precision (1/SE)")
axes[0].set_title("Funnel Plot (Publication Bias Check)")
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# Add note for colors
axes[0].text(0.02, 0.98, "Black = published, Red = working paper",
             transform=axes[0].transAxes, fontsize=9, va="top")

# Effect size by study quality
_studies["quality_order"] = range(len(_studies))
axes[1].barh(_studies["study"], _studies["effect"], color="#2c3e50", alpha=0.7)
axes[1].axvline(0, color="gray", linestyle="-", alpha=0.3)
axes[1].axvline(_weighted_mean, color="#e74c3c", linestyle="--",
                alpha=0.5, label=f"Mean: {_weighted_mean:.3f}")
axes[1].set_xlabel("Effect Size")
axes[1].set_title("Effect Sizes Across Studies")
axes[1].legend()
axes[1].grid(True, alpha=0.3, axis="x")

plt.tight_layout()
os.makedirs("./images", exist_ok=True)
plt.savefig("./images/publication_bias.png", dpi=144, bbox_inches="tight")

# Statistical assessment
_published_mean = _studies[_studies["published"]]["effect"].mean()
_unpublished_mean = _studies[~_studies["published"]]["effect"].mean()

print("PUBLICATION BIAS ASSESSMENT")
print("=" * 60)
print(f"Mean effect (published): {_published_mean:.4f}")
print(f"Mean effect (working papers): {_unpublished_mean:.4f}")
print(f"Difference: {_published_mean - _unpublished_mean:.4f}")

if _published_mean > _unpublished_mean * 1.5:
    print("\nWARNING: Published studies show substantially larger effects.")
    print("This is consistent with publication bias. Weight working papers")
    print("appropriately in the synthesis.")
else:
    print("\nNo strong evidence of publication bias in effect sizes.")

fig = plt.gcf()
```
</code>
<best_practice>
Publication bias assessment is critical in social science reviews. Key patterns to watch:
1. Published studies with larger effects than working papers
2. Funnel plot asymmetry (small studies only published if significant)
3. Effect sizes that shrink as sample sizes grow
4. Significant results clustered just below p=0.05

Even informal assessment (comparing published vs. unpublished effect sizes)
adds value when too few studies exist for formal funnel plot analysis.
</best_practice>
</example>

</examples>
