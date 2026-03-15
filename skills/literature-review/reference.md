# Literature Review Reference

## Database Search Strategies for Social Sciences

### Google Scholar
- Coverage: Broadest cross-disciplinary indexing including journals, books, theses, working papers
- Strengths: Citation counts, "Cited by" for forward chaining, comprehensive
- Limitations: No advanced Boolean in basic search; limited export; no API
- Search tips:
  - Use quotes for exact phrases: "difference in differences"
  - Use `author:` prefix: `author:duflo`
  - Use `source:` for journal: `source:"American Economic Review"`
  - Use date range filter in Advanced Search
  - Sort by relevance or date (citation sort not available directly)
  - "Cited by" feature is essential for forward citation chaining

### SSRN (Social Science Research Network)
- Coverage: Working papers in economics, finance, law, political science, sociology
- Strengths: Early access to research, download counts as popularity signal
- Limitations: No peer review; variable quality; some paywalled
- Search tips:
  - Filter by subject area and JEL codes
  - Sort by downloads or date for recency
  - Check if paper has been subsequently published (often noted on page)
  - Authors sometimes post multiple versions; use most recent

### NBER Working Papers
- Coverage: Economics working papers from NBER-affiliated researchers
- Strengths: High average quality (NBER affiliation is selective), often 2-5 years ahead of publication
- Limitations: US-centric; economics-focused; requires subscription for full text (abstracts free)
- Search tips:
  - Browse by program: Labor Studies, Public Economics, Development Economics, etc.
  - Filter by author or date range
  - Cross-reference with published versions (many NBER papers become top-5 publications)

### EconLit (American Economic Association)
- Coverage: Economics-specific: journals, books, working papers, dissertations
- Strengths: JEL classification codes for precise subject filtering
- Limitations: Requires institutional access; limited to economics
- Search tips:
  - Use JEL codes for systematic searching (e.g., J31 for wage differentials)
  - Combine subject headings with free-text search
  - Filter by publication type (journal article, working paper, book chapter)

### ERIC (Education Resources Information Center)
- Coverage: Education research: journals, reports, conference papers, dissertations
- Strengths: Free access; education-specific thesaurus for controlled searching
- Limitations: US education focus; limited international coverage
- Search tips:
  - Use ERIC thesaurus descriptors for controlled vocabulary
  - Filter by publication type (journal article vs. report)
  - Peer-reviewed filter available

### Web of Science / Scopus
- Coverage: Citation-indexed peer-reviewed literature across all disciplines
- Strengths: Citation analysis tools, impact factors, author profiles, comprehensive metadata
- Limitations: Requires institutional access; underrepresents working papers and books
- Search tips:
  - Use "Cited Reference Search" for backward/forward chaining
  - Filter by Web of Science categories
  - Export to citation manager with full metadata

### J-PAL Evidence
- Coverage: RCTs in development economics and social policy
- Strengths: Curated evaluations with policy summaries; high methodological standard
- Limitations: Only RCTs; development economics focus
- Search tips:
  - Browse by sector (education, health, governance, etc.)
  - Filter by country/region
  - Check related policy publications and scale-up efforts

### 3ie Development Evidence Portal
- Coverage: Impact evaluations and systematic reviews in international development
- Strengths: Broader than J-PAL (includes quasi-experimental); evidence gap maps
- Limitations: Development focus; may lag recent publications
- Search tips:
  - Use evidence gap maps to identify understudied areas
  - Filter by intervention type and outcome
  - Check systematic review registry for ongoing reviews

### RePEc / IDEAS
- Coverage: Economics working papers, articles, software, and author profiles
- Strengths: Free; comprehensive economics coverage; author rankings
- Limitations: Economics only; interface can be dated
- Search tips:
  - Use IDEAS search for working papers across multiple series
  - Check author pages for complete publication lists
  - NEP (New Economics Papers) alerts for monitoring new research

### World Bank Open Knowledge Repository
- Coverage: World Bank research and policy documents
- Strengths: Policy-relevant research on development; free access; well-organized
- Limitations: World Bank perspective; may not include external critiques
- Search tips:
  - Browse by topic, region, or document type
  - Policy Research Working Papers are often high quality
  - Check associated datasets

### IZA Discussion Papers
- Coverage: Labor economics working papers
- Strengths: Large collection; free access; international scope
- Limitations: Labor economics focus
- Search tips:
  - Filter by JEL code or keyword
  - Many IZA papers later published in top journals

### CEPR Discussion Papers
- Coverage: European economics research
- Strengths: High quality; European perspective
- Limitations: Requires subscription for full text; abstracts are free
- Search tips:
  - Browse by programme (International Macroeconomics, Labour Economics, etc.)

### Campbell Collaboration
- Coverage: Systematic reviews in social sciences (education, crime, social welfare)
- Strengths: Rigorous systematic review methodology; protocols available
- Limitations: Limited number of completed reviews; slow production
- Search tips:
  - Check for existing reviews on your topic before starting a new one
  - Use completed review protocols as methodological templates

## Citation Style Quick Reference

### APA 7th Edition (Default for Social Sciences)

Journal article:
  Author, A. A., Author, B. B., & Author, C. C. (Year). Title in sentence case. Journal Title in Title Case, Volume(Issue), Pages. https://doi.org/xxx

Working paper:
  Author, A. A. (Year). Title in sentence case (Working Paper No. XXXX). Institution. https://doi.org/xxx

Book:
  Author, A. A. (Year). Title in sentence case: Subtitle. Publisher.

Edited chapter:
  Author, A. A. (Year). Chapter title. In E. E. Editor (Ed.), Book title (pp. xx-xx). Publisher.

In-text:
  - (Author, Year) or Author (Year)
  - Two authors: (Author & Author, Year)
  - Three+: (Author et al., Year)

### Chicago Author-Date (Alternative for Political Science/Sociology)

Journal article:
  Author, First. Year. "Article Title." Journal Title Volume (Issue): Pages. https://doi.org/xxx.

In-text:
  - (Author Year) or Author (Year)
  - (Author and Author Year) for two authors
  - (Author et al. Year) for three+

## Quality Assessment Frameworks

### For RCTs
- Was randomization properly implemented? (Balance tables)
- Was attrition differential between treatment and control?
- Were there compliance issues (crossover, partial treatment)?
- Was the analysis pre-registered?
- Are intention-to-treat and treatment-on-treated both reported?

### For Difference-in-Differences
- Is there evidence of parallel pre-trends?
- Are standard errors clustered at the treatment level?
- Is the treatment timing cleanly identified?
- Are event study results shown?
- Is the no-anticipation assumption plausible?

### For Instrumental Variables
- Is the first stage strong? (F-statistic > 10, or better >100)
- Is the exclusion restriction plausible and argued?
- Are reduced-form results shown?
- Is the instrument relevant to the population of interest?
- Is the monotonicity assumption discussed?

### For Regression Discontinuity
- Is the running variable manipulable? (McCrary density test)
- Is the bandwidth selection justified?
- Are results robust to bandwidth choices?
- Is the functional form appropriate?
- Are covariate balance checks shown at the cutoff?

### For Observational Studies
- Are potential confounders identified and controlled?
- Is selection bias addressed?
- Are sensitivity analyses conducted (e.g., Oster bounds)?
- Are results robust to alternative specifications?
- Is the direction of potential bias discussed?

## Social Science Journal Tiers

### Economics
Tier 1 ("Top 5"): AER, QJE, Econometrica, JPE, ReStud
Tier 2 ("Top Field"): ReStat, JEEA, AEJ series, JF, JME, JDE, JPubE, JLE, JHR, EJ
Tier 3 ("Good Field"): JUE, JHE, JOLE, JEG, EDCC, WBER, JPopE

### Political Science
Tier 1: APSR, AJPS, JOP
Tier 2: CPS, WP, IO, BJPS, PA
Tier 3: Field journals

### Sociology
Tier 1: ASR, AJS
Tier 2: Social Forces, Demography, SoE
Tier 3: Field journals

### Public Health / Health Economics
Tier 1: NEJM, Lancet, BMJ, JAMA
Tier 2: Health Affairs, JHE, AJE, Social Science & Medicine

### Education
Tier 1: AERJ, AER (education papers), QJE (education papers)
Tier 2: Journal of Education Finance, Economics of Education Review, Educational Evaluation and Policy Analysis

### Interdisciplinary
Science, Nature, PNAS, Proceedings of the Royal Society B
