# A/B Testing Framework for Web Analytics

## Project Overview

This project evaluates a realistic website A/B test for a redesigned product page / checkout CTA experience.

It is designed as a professional **Digital Analytics / Product Analytics / Conversion Rate Optimization / Experimentation** portfolio project.

---

## Business Problem

A digital product team wants to know whether a new website experience improves customer conversion.

The key business question is:

> Did the new product page / checkout CTA experience significantly improve conversion rate compared with the existing experience?

This project analyzes:

- Conversion rate
- Revenue per visitor
- Add-to-cart rate
- Checkout-start rate
- Bounce rate
- Device-level performance
- Traffic-source-level performance
- Statistical significance
- Sample size planning

---

## Experiment Design

### Control

Existing product page / checkout CTA experience.

### Variant

Redesigned CTA and simplified checkout entry.

### Primary KPI

Conversion rate.

### Secondary KPIs

- Revenue per visitor
- Add-to-cart rate
- Checkout-start rate
- Bounce rate
- Average session duration
- Pageviews

---

## Dataset

The dataset is synthetic but designed to reflect realistic web analytics experimentation data.

### Files

```text
data/ab_test_web_analytics.csv
data/web_funnel_events_sample.csv
data/data_dictionary.csv
```

### Dataset Size

- 42,000 users
- 28-day experiment window
- Control and variant groups
- Web analytics funnel events
- Device, traffic source, and country dimensions
- Ecommerce conversion and revenue fields

---

## Statistical Methods

This project uses:

- Two-proportion z-test for conversion rate
- Wilson confidence intervals
- Welch t-test for revenue per visitor
- Segment analysis by device and traffic source
- Sample size estimation using power analysis

---

## Folder Structure

```text
web_ab_testing_framework/
│
├── data/
│   ├── ab_test_web_analytics.csv
│   ├── web_funnel_events_sample.csv
│   └── data_dictionary.csv
│
├── notebooks/
│   └── web_ab_testing_framework.ipynb
│
├── reports/
│   ├── ab_test_summary.csv
│   ├── statistical_test_results.csv
│   ├── device_segment_results.csv
│   ├── traffic_source_segment_results.csv
│   ├── sample_size_estimate.csv
│   └── figures/
│       ├── conversion_rate_by_variant.png
│       ├── revenue_per_visitor_by_variant.png
│       ├── funnel_rate_comparison.png
│       ├── conversion_rate_by_device.png
│       └── conversion_rate_by_traffic_source.png
│
├── docs/
│   └── project_summary.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Key Outputs

| Output | Description |
|---|---|
| `ab_test_summary.csv` | KPI summary by control and variant |
| `statistical_test_results.csv` | Conversion test, confidence intervals, lift, p-value |
| `device_segment_results.csv` | Device-level segment results |
| `traffic_source_segment_results.csv` | Channel-level segment results |
| `sample_size_estimate.csv` | Required sample size for target MDE |
| `conversion_rate_by_variant.png` | Conversion rate comparison |
| `revenue_per_visitor_by_variant.png` | RPV comparison |
| `funnel_rate_comparison.png` | Add-to-cart, checkout, conversion comparison |
| `conversion_rate_by_device.png` | Device-level conversion comparison |
| `conversion_rate_by_traffic_source.png` | Traffic-source conversion comparison |

---

## Business Recommendations

### If Variant Wins

- Roll out the variant to all users
- Prioritize rollout for segments with strongest lift
- Monitor revenue per visitor and bounce rate after launch
- Continue follow-up experiments on CTA copy, checkout friction, and payment options

### If Variant Is Inconclusive

- Extend the test until required sample size is reached
- Reduce noise by segmenting device and traffic source
- Re-test with a stronger UX change or clearer hypothesis

### If Variant Loses

- Do not roll out
- Review funnel metrics to identify whether drop-off increased at product, cart, or checkout stage
- Use qualitative research and session replay to identify friction

---

## Tools Used

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- A/B Testing
- Web Analytics
- CRO
- Product Analytics

---

## Author

Kaushik Somashekar  
Digital Analyst | Product Analyst | Data Analyst | Aspiring Data Scientist
