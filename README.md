
<div align="center">

# PASA | Data Science

### Pass it on, Save a semester.

**Retail Price Insights for a Campus Marketplace Using Descriptive Statistical Analysis**

![Python](https://img.shields.io/badge/Python-3.12-0F5C5A?style=flat-square&logo=python&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-Integration-0F5C5A?style=flat-square&logo=flutter)
![Records](https://img.shields.io/badge/Records-2%2C719-F2A63B?style=flat-square)
![Tests](https://img.shields.io/badge/Tests-55_Passed-0F5C5A?style=flat-square)

A Data Science extension for PASA that transforms historical retail listing data into accessible statistical price references for students.

[Overview](#overview) â€¢
[Dataset](#dataset) â€¢
[Methodology](#methodology) â€¢
[Results](#results-and-visualizations) â€¢
[Integration](#application-integration) â€¢
[Installation](#getting-started)

</div>

---

## Overview

PASA is a campus marketplace that enables students to buy, sell, swap, and give away pre-owned school materials.

This repository focuses on the Data Science integration developed for the PASA collaborative project. It introduces **Retail Price Insights**, a feature that provides historical retail price references derived from descriptive statistical analysis.

Rather than automatically predicting secondhand selling prices, the feature allows students to explore typical historical prices, price ranges, and variability across selected school item types.

### Project Objectives

- Prepare and curate a dataset of relevant school items.
- Analyze historical retail prices using descriptive statistics.
- Evaluate the consistency of statistical references using human-verified records.
- Integrate eligible statistical outputs into the PASA application.
- Establish a reproducible data processing and analysis pipeline.

## Project at a Glance

| Indicator | Result |
|---|---:|
| Extracted product records | 76,337 |
| Records with valid positive prices | 29,877 |
| Final analytical records | 2,719 |
| Human-verified analytical records | 300 |
| Analyzed product types | 10 |
| Product types integrated into PASA | 4 |
| Records supporting the integrated feature | 842 |
| Human-verified supporting records | 181 |
| Generated visualizations | 15 |
| Passed application tests | 55 |

## Dataset

The project uses the **Amazon Reviews 2023 â€“ Office Products** metadata dataset from the McAuley Lab.

| Attribute | Description |
|---|---|
| Source | Amazon Reviews 2023 |
| Category | Office Products |
| Original format | Compressed JSON Lines |
| Analytical format | CSV |
| Currency | USD |
| Observation unit | Individual product metadata record |
| Price basis | Historical retail listing prices |
| Data collection | Existing publicly available dataset |

**Dataset source:**  
https://amazon-reviews-2023.github.io/

### Selected Attributes

| Attribute | Description |
|---|---|
| `product_id` | Unique product identifier |
| `title` | Product title |
| `product_type` | Assigned school item type |
| `price_usd` | Historical retail listing price |
| `average_rating` | Average product rating |
| `rating_number` | Number of ratings |
| `verification_status` | Human verification or automated screening status |

Raw product records and individual annotations are excluded from the public repository because redistribution permissions have not been established. Aggregate analytical outputs and reproducibility scripts are provided instead.

## Methodology

### Data Science Pipeline

```mermaid
flowchart TD
    A[Amazon Office Products Metadata] --> B[Product Extraction]
    B --> C[Data Cleaning]
    C --> D[Product Classification and Refinement]
    D --> E[Human Verification and Automated Screening]
    E --> F[Final Analytical Dataset]
    F --> G[Exploratory Data Analysis]
    G --> H[Statistical Reference Generation]
    H --> I[Product Eligibility Assessment]
    I --> J[JSON Export]
    J --> K[Flutter Application Integration]
```

### Data Preparation

The dataset underwent several processing stages to improve its relevance and suitability for statistical analysis.

| Processing Stage | Records |
|---|---:|
| Initial product extraction | 76,337 |
| Valid positive-price records | 29,877 |
| Cleaned candidate dataset | 16,282 |
| Refined candidate dataset | 15,415 |
| Curated candidate dataset | 3,000 |
| Final analytical dataset | 2,719 |

Data preparation included:

- Removal of missing and invalid prices.
- Duplicate product identifier checks.
- School item classification.
- Screening of irrelevant products and accessories.
- Identification of multipacks and bundles.
- Price outlier screening.
- Human verification of selected records.
- Final product-type eligibility assessment.

The final analytical dataset contains no duplicate product identifiers or missing price values.

### Statistical Methods

| Measure | Purpose |
|---|---|
| Mean | Average historical listing price |
| Median | Typical historical listing price |
| First quartile (Q1) | Lower reference of the middle 50% |
| Third quartile (Q3) | Upper reference of the middle 50% |
| Interquartile range (IQR) | Spread of the middle 50% |
| Standard deviation | Overall price variability |
| Coefficient of variation | Relative price variability |
| Median difference | Consistency between analytical and verified subsets |

The median was selected as the primary price reference because it is less sensitive to extreme values than the mean.

## Results and Visualizations

### 1. Dataset Composition

<div align="center">
<img src="data_science/visualizations/01_product_distribution.png" width="850" alt="School item record distribution">
</div>

The final dataset contains 2,719 records distributed across ten school item types. Notebooks, ballpoint pens, mechanical pencils, and staplers account for the largest portions of the curated dataset.

Record counts reflect dataset curation and should not be interpreted as indicators of market demand.

### 2. Overall Price Distribution

<div align="center">
<img src="data_science/visualizations/02_overall_price_distribution.png" width="850" alt="Overall retail listing price distribution">
</div>

| Statistic | Historical Price (USD) |
|---|---:|
| Minimum | $0.90 |
| First quartile | $9.60 |
| Median | $14.99 |
| Mean | $20.51 |
| Third quartile | $23.50 |
| Maximum | $219.99 |
| Standard deviation | $22.12 |

The distribution is right-skewed, with the mean exceeding the median. This supports the use of the median as the primary typical-price reference.

### 3. Median Price Comparison

<div align="center">
<img src="data_science/visualizations/03_median_price_comparison.png" width="850" alt="Median price comparison by product type">
</div>

Graphing calculators have the highest median historical listing price, while common stationery items generally have lower median prices.

### 4. Price Variability

<div align="center">
<img src="data_science/visualizations/04_price_boxplots.png" width="850" alt="Price boxplots by product type">
</div>

Boxplots illustrate differences in price distributions, medians, quartiles, and variability across product types.

The interquartile range provides a descriptive reference for the middle 50% of observed prices.

### 5. Verified Subset Comparison

<div align="center">
<img src="data_science/visualizations/05_verified_subset_comparison.png" width="850" alt="Full dataset and human-verified subset median comparison">
</div>

The median price of each product type was compared with the median of its human-verified subset to assess the consistency of the generated price references.

This is a descriptive sensitivity assessment, not independent predictive validation.

### Statistical Summary

| Product Type | Records | Q1 (USD) | Median (USD) | Q3 (USD) |
|---|---:|---:|---:|---:|
| Graphing Calculator | 96 | 73.74 | 99.99 | 139.49 |
| Scientific Calculator | 100 | 15.02 | 20.45 | 29.24 |
| Binder | 315 | 11.99 | 17.39 | 25.97 |
| Stapler | 394 | 10.87 | 17.38 | 27.80 |
| Notebook | 491 | 10.83 | 15.99 | 21.99 |
| Ballpoint Pen | 445 | 9.50 | 14.99 | 27.99 |
| Pencil Case | 249 | 9.95 | 11.99 | 15.99 |
| Mechanical Pencil | 397 | 6.99 | 9.99 | 17.00 |
| Ruler | 90 | 6.67 | 9.99 | 14.18 |
| Gel Pen | 142 | 7.52 | 9.68 | 16.06 |

Additional product-specific histograms are available in the [visualizations directory](data_science/visualizations/).

## Product Eligibility Assessment

To determine which statistical references were suitable for the prototype, the project established two display criteria:

- At least 30 human-verified records per product type.
- An absolute median difference of no more than 10% between the full product subset and its human-verified subset.

The absolute percentage difference is calculated as:

```text
Difference (%) =
|Full Median - Verified Median| / Full Median Ã— 100
```

These are project-defined screening criteria, not statistical confidence levels.

### Eligible Product Types

| Product Type | Records | Verified | Median | Median Difference |
|---|---:|---:|---:|---:|
| Graphing Calculator | 96 | 49 | $99.99 | 1.00% |
| Scientific Calculator | 100 | 53 | $20.45 | 2.30% |
| Pencil Case | 249 | 39 | $11.99 | 0.00% |
| Mechanical Pencil | 397 | 40 | $9.99 | 5.96% |

Four product types met both display criteria, representing 842 analytical records, including 181 human-verified records.

## Application Integration

### Retail Price Insights

The Data Science component is integrated directly into the PASA Flutter application.

Users can access the feature through:

- The dedicated **Insights** navigation tab.
- The **View Retail Price Insights** button when creating a sale listing.

### Available Information

- Product type selection.
- Historical median retail price.
- First and third quartile references.
- Mean and standard deviation.
- Interquartile range.
- Coefficient of variation.
- Supporting and human-verified record counts.
- Median consistency assessment.
- Dataset source and limitations.

### Integration Architecture

```mermaid
flowchart LR
    A[Python Analysis] --> B[Statistical Outputs]
    B --> C[JSON Asset]
    C --> D[PriceInsightService]
    D --> E[PriceInsight Model]
    E --> F[Retail Price Insights UI]
    F --> G[Insights Tab]
    F --> H[Sale Listing Form]
```

The application loads precomputed statistical results from a bundled JSON asset. A separate analytics server is not required at runtime.

The feature does not automatically set selling prices or modify marketplace transaction records.

### Sample Data Output

```json
{
  "product_type": "Scientific Calculator",
  "record_count": 100,
  "verified_count": 53,
  "lower_reference_usd": 15.02,
  "typical_reference_usd": 20.45,
  "upper_reference_usd": 29.24,
  "verified_median": 19.98,
  "absolute_difference_percent": 2.30,
  "app_display_eligible": true,
  "currency": "USD"
}
```

The complete application data is stored in:

[`assets/data/pasa_price_insights.json`](assets/data/pasa_price_insights.json)

## Technology Stack

| Component | Technology |
|---|---|
| Data processing | Python, pandas, NumPy |
| Data visualization | Matplotlib, Seaborn |
| Statistical analysis | Descriptive statistics |
| Data interchange | CSV and JSON |
| Application | Flutter and Dart |
| Marketplace backend | Supabase |
| Testing | Flutter unit and widget tests |
| Version control | Git and GitHub |

## Repository Structure

```text
PASA-DS/
â”œâ”€â”€ assets/
â”‚   â””â”€â”€ data/
â”‚       â””â”€â”€ pasa_price_insights.json
â”œâ”€â”€ data_science/
â”‚   â”œâ”€â”€ scripts/
â”‚   â”‚   â”œâ”€â”€ extract_dataset.py
â”‚   â”‚   â”œâ”€â”€ clean_dataset.py
â”‚   â”‚   â”œâ”€â”€ validate_dataset.py
â”‚   â”‚   â”œâ”€â”€ refine_dataset.py
â”‚   â”‚   â”œâ”€â”€ targeted_refinement.py
â”‚   â”‚   â”œâ”€â”€ automated_curation.py
â”‚   â”‚   â”œâ”€â”€ finalize_dataset.py
â”‚   â”‚   â”œâ”€â”€ exploratory_data_analysis.py
â”‚   â”‚   â”œâ”€â”€ generate_price_references.py
â”‚   â”‚   â””â”€â”€ workspace_config.py
â”‚   â”œâ”€â”€ reports/
â”‚   â”‚   â”œâ”€â”€ preprocessing/
â”‚   â”‚   â”œâ”€â”€ eda/
â”‚   â”‚   â””â”€â”€ price_insights/
â”‚   â”œâ”€â”€ visualizations/
â”‚   â”œâ”€â”€ requirements.txt
â”‚   â””â”€â”€ README.md
â”œâ”€â”€ lib/
â”‚   â”œâ”€â”€ features/
â”‚   â”‚   â”œâ”€â”€ home/
â”‚   â”‚   â”œâ”€â”€ listings/
â”‚   â”‚   â””â”€â”€ price_insights/
â”‚   â”œâ”€â”€ models/
â”‚   â”‚   â””â”€â”€ price_insight.dart
â”‚   â””â”€â”€ services/
â”‚       â””â”€â”€ price_insight_service.dart
â”œâ”€â”€ test/
â”‚   â””â”€â”€ price_insights/
â”‚       â”œâ”€â”€ price_insight_test.dart
â”‚       â””â”€â”€ price_insight_widget_test.dart
â”œâ”€â”€ pubspec.yaml
â””â”€â”€ README.md
```

## Getting Started

### Prerequisites

- Flutter SDK compatible with the project's Dart SDK constraint.
- Python 3.12.10 for reproducing the analysis.
- Git.
- Chrome, Android emulator, or another supported Flutter target.
- Appropriate Supabase configuration for marketplace authentication and services.

### Clone the Repository

```bash
git clone https://github.com/onlymarkive/PASA-DS.git
cd PASA-DS
```

### Run the Application

```bash
flutter doctor
flutter pub get
flutter devices
flutter run -d chrome
```

Configure the marketplace backend as required by the application. Never commit private credentials.

### Reproduce the Statistical Analysis

Install the Python dependencies:

```bash
python -m pip install -r data_science/requirements.txt
```

Place the original final analytical dataset in the local workspace:

```text
data_science/datasets/workspace/
â””â”€â”€ pasa_final_analytical_dataset.csv
```

Run the analysis and reference generation scripts:

```bash
python data_science/scripts/exploratory_data_analysis.py
python data_science/scripts/generate_price_references.py
```

The scripts generate statistical reports, visualizations, and application-ready JSON outputs.

Full preprocessing requires the original Amazon metadata and the project's human-verification files. These row-level files are not distributed in this repository.

For detailed reproducibility instructions, refer to the [Data Science documentation](data_science/README.md).

## Testing and Evaluation

| Testing Component | Result |
|---|---|
| New Data Science feature tests | 40 passed |
| Original PASA tests | 15 passed |
| Total automated tests | 55 passed |
| Static analysis errors | 0 |
| Static analysis warnings | 0 |
| Static analysis informational findings | 31 |
| Browser functional testing | Passed |
| JSON reproduction comparison | Matched |

Testing covered:

- JSON loading and model parsing.
- Statistical consistency.
- Product eligibility filtering.
- Dataset metadata.
- User interface rendering.
- Product selection and statistics updates.
- Existing application functionality.

Run the tests using:

```bash
flutter test
flutter analyze
```

These results reflect the recorded project testing session. Native Android testing has not been independently verified.

## Limitations

- Prices represent historical Amazon retail listings in USD.
- The dataset does not represent current Philippine retail prices.
- Listing prices are not completed transaction prices.
- Product condition and package quantities may vary.
- Automated screening may retain classification errors.
- Only a subset of records was manually verified.
- Curated sampling and outlier screening may influence statistical results.
- The verified subset overlaps with the analytical dataset.
- The feature does not predict secondhand selling prices.

> Retail Price Insights provides descriptive historical price references for informational purposes only. Users remain responsible for determining their own selling prices.

## Future Improvements

- Incorporate relevant Philippine retail and secondhand marketplace data.
- Expand the number of supported school item types.
- Improve product classification and package quantity screening.
- Increase human-verification coverage.
- Evaluate the feature using independent datasets.
- Conduct additional mobile-device testing.

## Project Team

### HEHE â€” CS-4101

| Name | Role |
|---|---|
| Irish D. Rivera | Team Leader |
| Marc Vergel B. Niepes | Member |
| James Louie Lacerna | Member |
| Marielle J. Rectin | Member |

**Course:** CS 421 â€“ Fundamentals of Data Science  
**Instructor:** Dr. Francis Jesmar P. Montalbo

Batangas State University â€“ The National Engineering University  
Alangilan Campus  
College of Informatics and Computing Sciences

### Collaborating Team

**Fourman â€” CS-3104**

- John Rommel P. Fernandez â€” Team Leader
- Rjay D. Arazula
- Dhanreigh Atienza
- Lloyd Reinier Lopez

## Acknowledgments

This repository is a Data Science extension of the original PASA application developed by the collaborating third-year Computer Science team.

- [Original PASA Repository](https://github.com/Rjay29/PASA)
- [PASA Data Science Repository](https://github.com/onlymarkive/PASA-DS)
- [Amazon Reviews 2023 Dataset](https://amazon-reviews-2023.github.io/)

---

<div align="center">

**PASA**

Pass it on, Save a semester.

Developed as a collaborative academic project, December 2026.

</div>
