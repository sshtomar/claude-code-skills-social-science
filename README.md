# Social Science Research Skills for Claude Code

A curated collection of [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) that encode rigorous social science methodology directly into your AI coding workflow. These skills transform Claude from a general-purpose coding assistant into a methodologically aware research partner that enforces statistical best practices, prevents common analytical errors, and produces publication-quality outputs.

## What Are Claude Code Skills?

[Skills](https://docs.anthropic.com/en/docs/claude-code/skills) are markdown files that give Claude Code deep domain expertise. When you place a `SKILL.md` file in a `.claude/skills/` directory, Claude automatically loads the relevant skill based on your task -- enforcing best practices, catching methodological errors, and generating code that follows disciplinary standards.

Unlike generic prompts, skills encode **mandatory requirements with consequences**. For example, the Difference-in-Differences skill won't let Claude generate a DID analysis without parallel trends testing -- because Bertrand, Duflo & Mullainathan (2004) showed that skipping this step leads to a 45% false positive rate. Every requirement cites the research that justifies it.

## Skills Included

### Foundation

| Skill | Description |
|-------|-------------|
| **[Core Methodology](skills/core-methodology/)** | Loaded on every analysis. Enforces reproducibility (seeds, version documentation), defensive input validation, RATIONALE comments on every statistical choice, and transparent data provenance. Built on lessons from the replication crisis -- Nosek et al. (2015) found only 39% of psychology studies replicated, often due to undocumented analytical choices. |

### Causal Inference

| Skill | Description |
|-------|-------------|
| **[Difference-in-Differences](skills/difference-in-differences/)** | The workhorse of policy evaluation. Enforces parallel trends testing, cluster-robust standard errors, event study specifications, and proper handling of staggered adoption (Callaway & Sant'Anna 2021). Includes pre-trends diagnostic templates. |
| **[RCT Design](skills/rct-core-design/)** | Randomized controlled trial design from pre-registration through theory of change. Requires pre-analysis plans, adequate power, IRB consideration, and clear identification of treatment mechanisms. |
| **[RCT Randomization](skills/rct-randomization/)** | Implementation of random assignment with seed documentation, permutation-based methods, stratification, and cluster randomization. Produces verifiable, reproducible allocation sequences. |
| **[RCT Power Calculations](skills/rct-power-calculations/)** | Statistical power analysis with design effect adjustments for clustering, attrition inflation factors, and minimum detectable effect size computation. Prevents underpowered studies that waste resources. |
| **[RCT Data Analysis](skills/rct-data-analysis/)** | Intent-to-treat analysis, LATE estimation, balance tables, attrition handling, and multiple testing corrections. Enforces cluster-robust standard errors and pre-specified outcome hierarchies. |
| **[RCT Ethics & Registration](skills/rct-ethics-registration/)** | IRB protocols, informed consent frameworks, trial registration (AEA RCT Registry, ClinicalTrials.gov), pre-analysis plan templates, and data security requirements. |

### Analysis & Communication

| Skill | Description |
|-------|-------------|
| **[Descriptive Statistics](skills/descriptive-statistics/)** | Summary statistics, missing data analysis, distribution visualization, and multi-select question handling. Goes beyond `df.describe()` to produce genuinely informative data exploration. |
| **[Regression Diagnostics](skills/regression-diagnostics/)** | Complete diagnostic suite: heteroskedasticity testing (Breusch-Pagan, White), multicollinearity detection (VIF), influence diagnostics (Cook's distance, DFBETAS), normality assessment, and specification tests. Every regression needs these checks. |
| **[Visualization](skills/visualization/)** | Publication-quality figures with mandatory uncertainty bands, proper axis labeling, colorblind-accessible palettes, and reproducible styling. Enforces the principle that visualization is statistical communication, not decoration. |
| **[Literature Review](skills/literature-review/)** | Systematic review methodology with explicit search strategies, structured evidence tables (as DataFrames), quality assessment rubrics, thematic synthesis, and gap analysis. Designed for social science norms where working papers and gray literature carry weight. |

## Installation

### Quick Start

Clone and symlink into your project's Claude Code skills directory:

```bash
git clone https://github.com/sshtomar/claude-code-skills-social-science.git

# In your project directory:
mkdir -p .claude/skills
ln -s /path/to/claude-code-skills-social-science/skills/* .claude/skills/
```

### Per-Skill Installation

Install only specific skills you need:

```bash
mkdir -p .claude/skills
cp -r claude-code-skills-social-science/skills/difference-in-differences .claude/skills/
cp -r claude-code-skills-social-science/skills/regression-diagnostics .claude/skills/
```

### User-Level Installation

Install skills globally so they're available across all your projects:

```bash
mkdir -p ~/.claude/skills
cp -r claude-code-skills-social-science/skills/* ~/.claude/skills/
```

See the [Claude Code skills documentation](https://docs.anthropic.com/en/docs/claude-code/skills) for more details on skill loading and configuration.

## How They Work

Each skill defines:

- **Mandatory requirements** with priority levels (critical, high, medium) and citations to the methodological literature that justifies them
- **Implementation patterns** with ready-to-use Python code templates (pandas, statsmodels, scipy, matplotlib)
- **Worked examples** demonstrating correct usage on realistic research scenarios
- **Common mistakes** with explanations of why they're wrong and how to fix them
- **Interpretation guides** that help you communicate results accurately

When you ask Claude Code to run a DID analysis, the skill automatically loads and enforces requirements like:

```
REQUIREMENT [CRITICAL]: Parallel Trends Testing
MUST test the parallel trends assumption using pre-treatment data.

RATIONALE: Parallel trends is THE identifying assumption. Without it,
DID estimates are biased. Violations have invalidated numerous published
studies (Roth, 2022).

CONSEQUENCE: Biased treatment effect estimates that could be entirely spurious.
```

Claude won't skip steps that matter. It produces code with `# RATIONALE:` comments explaining every statistical choice, validates assumptions before reporting results, and flags when your data doesn't support the method you've chosen.

## Adapting Skills for Your Organization

These open-source skills provide a strong methodological foundation, but every research organization has its own standards, data conventions, and reporting requirements.

**[Inquiro](https://inquiro.dev)** helps you adapt these skills for your specific context:

- **Domain-specific customization**: Adapt skills to your sector's data formats, compliance requirements, and reporting standards -- whether you're in public health, education policy, international development, or economic research.
- **Organizational methodology standards**: Encode your team's preferred estimation strategies, model specifications, and quality thresholds directly into skills that every analyst follows.
- **Integrated notebook workspace**: Run these skills inside an AI-native notebook environment purpose-built for social science research, with sandboxed execution and persistent storage.
- **Custom skill development**: Build new skills for methods and workflows specific to your organization, from proprietary data pipelines to internal peer review checklists.

Visit [inquiro.dev](https://inquiro.dev) to learn how Inquiro turns these foundational skills into a complete research platform for your team.

## Skill Structure

Each skill follows a consistent structure:

```
skills/
  difference-in-differences/
    SKILL.md          # Core skill definition with requirements
    examples.md       # Worked examples with real-world scenarios
    pre_trends.md     # Supporting reference material
```

The `SKILL.md` file is what Claude Code loads. Supporting files (`examples.md`, `reference.md`, etc.) provide additional context that the skill references during code generation.

## Contributing

Contributions are welcome. If you have methodological expertise in social science methods not yet covered (e.g., synthetic control, instrumental variables, regression discontinuity), please open an issue or submit a pull request.

Skills should:
- Cite the methodological literature justifying each requirement
- Include worked examples with realistic data scenarios
- Document common mistakes and their consequences
- Follow the existing `SKILL.md` format with `<requirement>` tags

## References

Key papers that inform these skills:

- Bertrand, M., Duflo, E., & Mullainathan, S. (2004). How Much Should We Trust Differences-In-Differences Estimates? *Quarterly Journal of Economics*.
- Callaway, B., & Sant'Anna, P. H. (2021). Difference-in-Differences with multiple time periods. *Journal of Econometrics*.
- Nosek, B. A., et al. (2015). Estimating the reproducibility of psychological science. *Science*.
- Roth, J. (2022). Pretest with Caution: Event-Study Estimates after Testing for Parallel Trends. *American Economic Review: Insights*.
- Simmons, J. P., Nelson, L. D., & Simonsohn, U. (2011). False-Positive Psychology. *Psychological Science*.

## License

MIT License. See [LICENSE](LICENSE) for details.
