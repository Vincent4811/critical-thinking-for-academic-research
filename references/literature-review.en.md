# Literature review decisions from question to report

[繁體中文](literature-review.zh-TW.md) · [20-minute EMI activity](../teaching/literature-review.en.md) · [Methods and tool sources](source-map.md#review-sources)

Start with the claim and what would change it. For each relevant step, recommend a tool, explain its job and name the record another person could check. Keep the user's protocol, database access and review team in view. A plan, a classroom demonstration and completed work have different evidentiary status.

## Choose a route

- **Exploratory reading or a narrative review.** Start from a seed paper, turn a broad search into a targeted query, and justify one inclusion and one limit. Use steps 1, 3, 5 and 9 selectively. Describe coverage honestly.
- **Scoping review.** Map concepts, populations and contexts with PCC. Plan the protocol, systematic search, selection and data charting. Report with PRISMA-ScR. Justify any appraisal against the mapping objective.
- **Systematic review.** Predefine eligibility and synthesis groups. Plan documentation at the outset. Work through the relevant decisions below, including an explicit reason to pool or keep results separate. The detailed example is for intervention effects. For exposure, qualitative or mixed questions, adapt the framework, sources, appraisal and synthesis.

## Nine decisions

| Step | What to recommend and why | What to keep |
| --- | --- | --- |
| 1 · Question | **PICO** defines population, intervention, comparator and outcome for an effect question. Specify time and design when they matter. For exposures consider PECO with a comparison level or PEO. For experiences see [question frameworks](question-frameworks.md). | The original claim, focused question and a finding that would change the initial view. |
| 2 · Protocol | Prespecify eligibility, outcomes, screening, appraisal, synthesis and amendments. Use **PRISMA-P** to report the protocol. Check current **PROSPERO** scope and timing before recommending prospective registration for an eligible review. | Dated protocol, changes and reasons, registration status and a verified ID only if one exists. |
| 3 · Search and organize | Use **PubMed** for biomedical concepts with MeSH and free text, **Embase** for complementary coverage with Emtree and free text when accessible, and **Cochrane Library** for trials via CENTRAL and prior reviews via CDSR. Add subject databases and trial registries as appropriate. Use **Zotero** to tag by source and merge verified duplicate records. | [Search log](../templates/search-log.csv), original exports, deduplication decisions and counts. Keep different reports of one study linked and distinct. |
| 4 · Screen | Use **Rayyan** for title/abstract and full-text decisions. Pilot the criteria, work independently before resolving disagreements, and retain both decisions. For a Cochrane-style intervention review use at least two independent people for final eligibility. | Decision by reviewer and stage, resolution, primary full-text exclusion reason, and reports not retrieved tracked separately. |
| 5 · Extract | Pilot the [results sheet](../templates/review-results.csv) in **Excel**. Link each report to a study ID. For Cochrane-style intervention reviews, have two people independently extract outcome data, then reconcile against the source. | One row per report, comparison, outcome and time point for each extractor. Record denominators, units, estimate, uncertainty, source location and analysis set. Missing is not zero. |
| 6 · Risk of bias | Use **RoB 2** for a specific randomized trial result, with the appropriate design variant. Consider **ROBINS-I** for non-randomized intervention effects, **ROBINS-E** for compatible exposure follow-up designs, or a design-specific **JBI** tool for analytical cross-sectional work. | Identify the result, design, tool version, domain judgments, supporting passages and unresolved concerns. |
| 7 · Synthesis | Compare populations, comparisons, definitions, time windows and effect measures. Resolve shared cohorts or controls. When pooling is meaningful, use **R** with **meta** or **metafor** as appropriate. Otherwise group results in a table and explain differences and uncertainty. | Synthesis groups, decision and rationale. When pooling, retain data, code, versions, model, estimates with intervals, heterogeneity and sensitivity checks. Avoid vote counting by significance. |
| 8 · Certainty | For an appropriate effect review, use **GRADE** for the body of evidence for each important outcome and comparison. Consider bias, inconsistency, indirectness, imprecision and publication bias. | Summary of findings with judgments and reasons. A single study's appraisal cannot determine certainty for the entire outcome. |
| 9 · Report | For systematic reviews use **PRISMA 2020**, the appropriate flow diagram and **PRISMA-S** for searches. Select the matching extension for other designs. Use **Zotero** to cite the checked sources. | Reconcile records, reports and studies. State departures, access limits, AI tasks and human checks. Link each conclusion to its evidence and limitations. |

## From a seed paper to a decision

**Fictional planning example.** Does providing a school breakfast, compared with usual arrangements, change adolescents' daily calcium intake over a school term? A draft PubMed free-text block, **not run**, is:

```text
(breakfast*[tiab] OR "school meal*"[tiab]) AND (adolescen*[tiab] OR teen*[tiab])
```

Check retrieval of known eligible papers, test synonyms and MeSH, and translate the strategy for each platform. Requiring calcium in every title or abstract could miss a trial reporting it only in a table. Document what changed. This teaching fragment alone cannot establish coverage.

Use **Litmaps**, **ResearchRabbit** or **Connected Papers** for citation or similarity leads. Record the seed, route, date and unique additions separately. Use **NotebookLM** or an AI summary to locate a passage in authorized material. Verify the original table, denominator and contrary results before citing. Keep proposed work separate from actual searches, counts and decisions. A tool recommendation never grants upload, registration or submission permission.

Use one search log row per database run or discovery route. Mark drafts as planned and leave their dates and counts blank. Record the deduplicated total once for a defined batch to avoid summing it across sources.

In Excel, import IDs as text. Give distinct reports of one study their own report IDs and the same study ID. Flag overlapping samples across studies separately. Reconcile source rows into one defensible estimate per independent contribution, or model dependence explicitly. Use the [evidence ledger](../templates/evidence-ledger.csv) for the supported claim (E), inference (A) and unresolved point (U). In class, ask **“Which result supports your claim, and what would change your judgment?”**
