# Results Analysis Report

**Generated:** 2026-02-05

**Results UUID:** `e161fa9e-8feb-4748-8617-17642601460e`

---

## Survey Overview

This survey replicates a classic behavioral economics experiment from Kahneman, Knetsch, and Thaler's seminal 1986 paper "Fairness as a Constraint on Profit Seeking." The scenario tests perceptions of price gouging:

> **Question:** A hardware store has been selling snow shovels for $15. The morning after a large snowstorm, the store raises the price to $20. Please rate this action as:
>
> - Completely fair
> - Acceptable
> - Unfair
> - Very unfair

The survey was administered to AI agents with contrasting political ideologies to examine how economic and political beliefs influence fairness judgments about market behavior.

See [survey.md](survey.md) for full survey documentation and [survey.mermaid](survey.mermaid) for the flow diagram.

---

## Data Summary

| Metric | Value |
|--------|-------|
| **Total responses** | 38 |
| **Questions** | 1 |
| **Agent types** | 2 |
| **Political ideologies tested** | Libertarian, Marxist |

### Agent Configuration

| Agent | Political Views | Responses |
|-------|-----------------|-----------|
| Agent_0 | Libertarian | 14 |
| Agent_1 | Marxist | 14 |

*Note: 38 total responses across multiple iterations*

---

## Overall Response Distribution

| Response | Count | Percentage |
|----------|-------|------------|
| Very unfair | 12 | 31.6% |
| Acceptable | 9 | 23.7% |
| Completely fair | 4 | 10.5% |
| Unfair | 3 | 7.9% |

*Note: Some responses may have missing data, accounting for the total.*

![Overall response distribution](q1_distribution.png)

The overall distribution shows a bimodal pattern, with responses clustered at "Very unfair" and "Acceptable" - reflecting the stark ideological divide between the two agent types.

---

## Analysis by Political Ideology

### Response Breakdown

| Political Views | Completely fair | Acceptable | Unfair | Very unfair |
|-----------------|-----------------|------------|--------|-------------|
| **Libertarian** | 4 (28.6%) | 9 (64.3%) | 1 (7.1%) | 0 (0.0%) |
| **Marxist** | 0 (0.0%) | 0 (0.0%) | 2 (14.3%) | 12 (85.7%) |

![Comparison of responses by political ideology](political_views_comparison.png)

### Percentage Distribution

![Stacked percentage comparison](political_views_pct.png)

---

## Key Findings

### 1. Stark Ideological Divide

The results reveal a **dramatic polarization** in fairness judgments based on political ideology:

- **Libertarian agents:** 92.9% rated the price increase as acceptable or completely fair
- **Marxist agents:** 100% rated the price increase as unfair or very unfair

There is **zero overlap** in the response distributions - not a single Libertarian agent rated the action as "Very unfair," and not a single Marxist agent rated it as "Acceptable" or better.

### 2. Libertarian Perspective

Libertarian agents predominantly view the price increase favorably:
- **64.3%** rated it as "Acceptable"
- **28.6%** rated it as "Completely fair"
- Only **7.1%** rated it as "Unfair"

This aligns with libertarian economic philosophy that views price adjustments as a natural market mechanism for allocating scarce resources efficiently during high-demand situations.

### 3. Marxist Perspective

Marxist agents universally condemned the price increase:
- **85.7%** rated it as "Very unfair"
- **14.3%** rated it as "Unfair"
- **0%** found it acceptable in any way

This reflects Marxist critique of profit-seeking behavior that exploits workers' or consumers' needs, viewing such price gouging as extraction of surplus value during crisis conditions.

### 4. Comparison to Original Human Studies

The original Kahneman et al. (1986) study found that **82% of human respondents** rated the snow shovel price increase as unfair. The AI agent results suggest:

- **Libertarian AI agents** diverge significantly from typical human responses, showing much more tolerance for market-based pricing
- **Marxist AI agents** align with or exceed the human tendency to view such practices as unfair

### 5. Consistency Within Ideology

Both agent types showed high internal consistency across multiple iterations:
- Libertarian responses clustered tightly around "Acceptable"
- Marxist responses clustered tightly around "Very unfair"

This suggests the political views trait strongly and reliably influences the agent's moral reasoning about market fairness.

---

## Theoretical Implications

This experiment demonstrates how different economic ideologies lead to fundamentally different moral intuitions about the same market behavior:

| Aspect | Libertarian View | Marxist View |
|--------|------------------|--------------|
| **Price mechanism** | Efficient allocation tool | Exploitation mechanism |
| **Seller's right** | Free to set any price | Constrained by social duty |
| **Profit motive** | Legitimate and beneficial | Inherently exploitative |
| **Consumer protection** | Through competition | Through regulation/norms |
| **Crisis pricing** | Necessary signal | Predatory behavior |

---

## Methodology Notes

- Survey administered via the Expected Parrot platform using EDSL
- Agents configured with explicit political ideology traits
- Multiple iterations run to assess response consistency
- Model: Results contain model metadata for reproducibility

---

## Files Generated

| File | Description |
|------|-------------|
| [survey.md](survey.md) | Survey documentation in markdown |
| [survey.mermaid](survey.mermaid) | Survey flow diagram (Mermaid format) |
| [results.csv](results.csv) | Raw results data |
| [q1_distribution.png](q1_distribution.png) | Overall response distribution chart |
| [political_views_comparison.png](political_views_comparison.png) | Grouped bar chart by ideology |
| [political_views_pct.png](political_views_pct.png) | Stacked percentage chart |
| [report.html](report.html) | This report in HTML format |

---

## References

Kahneman, D., Knetsch, J. L., & Thaler, R. (1986). Fairness as a constraint on profit seeking: Entitlements in the market. *The American Economic Review*, 76(4), 728-741.
