# Insurance Claims & Policy Analytics

**Business question:** Which policy types should the portfolio team review first for claim pressure relative to premiums?

This portfolio project uses SQL and Power BI to explore policy coverage, premium amounts and claim activity across 10,004 source records. It separates measures of volume, frequency and claim amounts so that one measure is not mistaken for another.

## Dashboard preview

![Power BI insurance dashboard showing policy, premium, claim and customer breakdowns](insurance-dashboard.png)

## Data and approach

- **Fields in scope:** Policy type, premium and coverage amounts, claim amount and status, policy start date, and customer segments.
- **Tools:** SQL for aggregations and rankings; Power BI, Power Query and DAX for the report; Excel/CSV for tabular data.
- Compare premiums and claim amounts by policy type. Use policy type, claim status and other filters to see whether the patterns change by segment.
- **Grain check:** 10,004 refers to source records, not necessarily unique policies or distinct claims. Before reusing the calculations, check the policy and claim identifiers and make sure multiple claims on one policy do not multiply premium or coverage totals.

## KPI definitions

| KPI | How to interpret it |
| --- | --- |
| Policy volume | Count distinct policies in scope. |
| Premium and coverage | Sum each measure at its original grain; coverage is not revenue. |
| Recorded claim amount | Sum claim amounts in scope; distinguish reported amounts from payments. |
| Policy claim rate | Distinct policies with a claim / distinct policies in scope. |
| Claims as % of premium | Recorded claim amount / premium amount for the same policy cohort and scope. |

## How to interpret the analysis

A policy type can have the largest total claim amount because it has more policies. To choose what to review, compare its **policy count, claim rate and claims-to-premium ratio** together. Then check whether the pattern is concentrated in a few large claims or changes when you filter by status.

## Business recommendation

Start with policy types that combine a meaningful policy count and high recorded claims relative to premiums. Review their claim-status mix and large claims first, then confirm the calculation with finance or claims operations before recommending a pricing or coverage change.

## Limitations

The dashboard measures recorded claims against recorded premiums. Without verified incurred losses and earned premiums for the same period, do not label this a formal insurance loss ratio. The report does not establish fraud, profitability or a causal link between customer characteristics and claims.

## How to review

Start with the screenshot, then trace one policy type from the premium and claims comparison to the status distribution. This repository currently includes the README and dashboard screenshot; SQL files are not included in the public repo.

**Harsh Kumar** · [Portfolio](https://harsh12103.github.io/) · [GitHub](https://github.com/harsh12103)
