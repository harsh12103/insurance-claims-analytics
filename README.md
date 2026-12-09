# Insurance Claims & Policy Analytics

**Business question:** Which policy types should the portfolio team review first for claim pressure relative to premiums?

This portfolio project uses SQL and Power BI to explore policy coverage, premium amounts and claim activity across 10,004 source records. It separates measures of volume, frequency and claim amounts so that one measure is not mistaken for another.

## KPIs

| KPI | How to read it | Result |
| --- | --- | ---: |
| Premium amount | Sum of recorded premiums at the correct policy grain | 5.98M |
| Coverage amount | Sum of recorded coverage; not revenue or paid claims | 600.55M |
| Claim amount | Sum of recorded claim amounts; not necessarily what was paid | 16.91M |

The dataset contains 10,004 source rows. Don’t assume that is the number of unique policies or unique claims. To calculate claim rate, divide distinct policies with claims by distinct policies in the same population. For claims as a share of premiums, align the policy cohort and time scope first.

![Insurance KPI cards for premium, coverage and claim amounts](Screenshots/readme-kpi-cards.png)

## Charts and interpretation

### 1. Dashboard records by gender

The dashboard shows 5,001 female and 5,003 male records. Check customer IDs before interpreting these counts as unique people.

![Dashboard records by gender](Screenshots/readme-policy-records-by-gender.png)

### 2. Premium amount by policy type

Travel has the largest displayed premium total (2.5M). Compare per-policy figures before concluding individual travel policies cost more.

![Premium amount by policy type](Screenshots/readme-premium-by-policy.png)

### 3. Active and inactive policies

The visual shows roughly 58% active and 42% inactive. This is a status snapshot, not a cancellation or retention rate.

![Active and inactive policies](Screenshots/readme-active-inactive.png)

### 4. Claims by status

Rejected claims have the highest displayed count, followed by settled and pending. Reconcile rounding and count distinct claim IDs before comparing rates.

![Claims by status](Screenshots/readme-claims-by-status.png)

### 5. Claim amount by age group

Adults account for the largest recorded claim amount (8.8M). Check claim frequency, policy count and large claims before treating age as a risk factor.

![Claim amount by age group](Screenshots/readme-claim-amount-by-age.png)

### 6. Claim amounts by policy and status

This matrix shows recorded amounts split by pending, rejected and settled. Use it to diagnose which statuses drive totals; don’t read the total as paid losses.

![Claim amounts by policy and status](Screenshots/readme-policy-status-matrix.png)

## Data and approach

- **Fields in scope:** Policy type, premium and coverage amounts, claim amount and status, policy start date, and customer segments.
- **Tools:** SQL for aggregations and rankings; Power BI, Power Query and DAX for the report; Excel/CSV for tabular data.
- Compare premiums and claim amounts by policy type. Use policy type, claim status and other filters to see whether the patterns change by segment.
- **Grain check:** 10,004 refers to source records, not necessarily unique policies or distinct claims. Before reusing the calculations, check the policy and claim identifiers and make sure multiple claims on one policy do not multiply premium or coverage totals.

## Business recommendation

Start with policy types that combine a meaningful policy count and high recorded claims relative to premiums. Review their claim-status mix and large claims first, then confirm the calculation with finance or claims operations before recommending a pricing or coverage change.

## Limitations

The dashboard measures recorded claims against recorded premiums. Without verified incurred losses and earned premiums for the same period, do not label this a formal insurance loss ratio. The report does not establish fraud, profitability or a causal link between customer characteristics and claims.

**Harsh Kumar** · [Portfolio](https://harsh12103.github.io/) · [GitHub](https://github.com/harsh12103)


## Project structure

```text
insurance-claims-analytics/
├── Dataset/
│   ├── README.md
│   ├── InsuranceData.csv
│   └── INSURANCE_DATA_LICENSE.txt
├── Screenshots/
│   ├── README.md
│   ├── insurance-dashboard.png
│   ├── readme-kpi-cards.png
│   ├── readme-policy-records-by-gender.png
│   ├── readme-premium-by-policy.png
│   ├── readme-active-inactive.png
│   ├── readme-claims-by-status.png
│   ├── readme-claim-amount-by-age.png
│   └── readme-policy-status-matrix.png
└── README.md
```

**Browse:** [Dataset](Dataset/) · [Screenshots](Screenshots/)

**Files:** [InsuranceData.csv](Dataset/InsuranceData.csv) · [INSURANCE_DATA_LICENSE.txt](Dataset/INSURANCE_DATA_LICENSE.txt).

The CSV contains 10,004 practice records with policy, claim and customer keys. Sum `PremiumAmount`, `CoverageAmount` and `ClaimAmount` to reproduce the three headline cards. A [public copy of the same practice file](https://github.com/Harish-Uta17/Insurance-Claims-Analytics-Dashboard/blob/main/InsuranceData.csv) and its accompanying MIT notice are credited here.

Original root-level data and image paths remain available for existing links.

## Full dashboard

![Full insurance Power BI dashboard](Screenshots/insurance-dashboard.png)
