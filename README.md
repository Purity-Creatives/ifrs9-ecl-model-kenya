# IFRS 9 Expected Credit Loss (ECL) Model for a Kenya Asset Finance Portfolio

**Author:** Purity 
**Sector:** Banking & Financial Services - Kenya / East Africa  
**Alignment:** CBK Prudential Guidelines | IFRS 9 Impairment Framework  

---

## Project Overview

End-to-end Python implementation of an IFRS 9 Expected Credit Loss model for a Kenya-based asset finance loan portfolio (motorcycles, tuk-tuks, light commercial vehicles). Covers every stage of the ECL computation cycle - from loan staging and PD/LGD/EAD estimation through to forward-looking macroeconomic overlays, monthly variance analysis, and Board-ready Excel reporting.

This project mirrors real ECL model builds delivered during assurance engagements at PricewaterhouseCoopers for CBK-regulated fintech and asset finance lenders including motorcycle finance (200,000+ active clients) and vehicle hire-purchase portfolios.

---

## Portfolio Summary

| Metric | Value |
|--------|-------|
| Total Loans | 2,000 |
| Total EAD | KES 1.09 Billion |
| Total ECL Provision | KES 154.6 Million |
| Coverage Ratio | 14.2% |
| PD Model AUC-ROC | **0.860** |
| Macro Scenarios | Optimistic / Base / Stress |

---

## IFRS 9 Staging Results

| Stage | Description | Loans | ECL Horizon |
|-------|-------------|-------|-------------|
| Stage 1 | Current / < 30 DPD | 1,424 | 12-Month ECL |
| Stage 2 | Watch / 30–89 DPD (SICR) | 358 | Lifetime ECL |
| Stage 3 | Default / 90+ DPD | 218 | Lifetime ECL |

![IFRS 9 Staging](ifrs9_staging.png)

---

## Methodology

### 1. Loan Portfolio Staging
Staging criteria aligned to CBK Prudential Guidelines:
- **Stage 1:** Days Past Due < 30 - 12-month ECL applied
- **Stage 2:** Days Past Due 30–89 or evidence of Significant Increase in Credit Risk (SICR) - lifetime ECL applied
- **Stage 3:** Days Past Due ≥ 90 (credit-impaired) - lifetime ECL applied

### 2. Probability of Default (PD) Model
Logistic regression trained on historical default flags using five behavioural and structural features:
- Days Past Due (primary driver)
- Collateral coverage ratio
- Loan-to-term ratio (seasoning)
- Loan term in months
- Months elapsed since origination

**Model performance: AUC-ROC = 0.860** - strong discriminatory power, exceeding the 0.70 industry threshold for acceptable credit models.

![PD Distribution by Stage](pd_distribution.png)

### 3. Loss Given Default (LGD)
Collateral-informed LGD with stage-specific haircuts reflecting forced-sale recovery rates:
- **Stage 1:** Full collateral value applied
- **Stage 2:** 20% haircut on collateral recovery (early stress)
- **Stage 3:** 40% haircut (forced sale / repossession scenario)

Minimum LGD floor: 5% (no loan assumed to recover 100%).

### 4. Exposure at Default (EAD)
Outstanding balance plus estimated two months accrued interest at contractual rate - consistent with IFRS 9 gross carrying amount definition.

### 5. Forward-Looking Macroeconomic Overlay
Three-scenario probability-weighted PD adjustment using Kenya macroeconomic drivers, consistent with CBK Monetary Policy Committee forecast ranges:

| Scenario | GDP Growth | Inflation | PD Scalar | Weight |
|----------|-----------|-----------|-----------|--------|
| Optimistic | 6.5% | 5.5% | 0.85x | 25% |
| Base Case | 5.0% | 6.8% | 1.00x | 55% |
| Stress | 2.5% | 9.5% | 1.35x | 20% |

![Macro Overlay Scenarios](macro_overlay.png)

### 6. ECL Computation
ECL = PD (probability-weighted) × LGD × EAD

Applied per IFRS 9 horizon rules:
- Stage 1 loans: 12-month PD
- Stage 2 and Stage 3 loans: lifetime PD scaled by remaining loan term

![ECL Results by Stage](ecl_results.png)

### 7. Month-on-Month Variance Analysis
Simulated prior-month ECL to demonstrate the variance attribution framework used in monthly credit risk reporting to senior management and the Board:
- Net ECL movement (KES millions)
- PD change impact
- Stage migration count
- New originations impact
- Coverage ratio trend

![ECL Variance Trend](ecl_variance.png)

---

## Output Files

| File | Description |
|------|-------------|
| `ifrs9_ecl_model_kenya.ipynb` | Full annotated Python notebook |
| `ifrs9_ecl_report_kenya.xlsx` | Board-ready Excel report (4 sheets) |
| `ifrs9_staging.png` | Loan count and balance by IFRS 9 stage |
| `pd_distribution.png` | PD distribution across Stage 1/2/3 |
| `macro_overlay.png` | ECL sensitivity across macro scenarios |
| `ecl_results.png` | ECL provision by stage |
| `ecl_variance.png` | 6-month ECL trend and variance monitoring |

The Excel report contains four worksheets:
1. **Loan Portfolio** - loan-level ECL data (2,000 rows)
2. **ECL by Stage** - stage-level summary with coverage ratios
3. **Macro Scenarios** - scenario outputs and probability weights
4. **Variance Analysis** - month-on-month movement attribution

---

## Tools and Libraries

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| pandas / numpy | Data manipulation and ECL computation |
| scikit-learn | Logistic regression PD model |
| matplotlib / seaborn | Charts and visualisations |
| openpyxl | Excel Board report export |
| Google Colab | Execution environment |

---

## Regulatory Context

This model is designed in alignment with:
- **IFRS 9 Financial Instruments** - impairment section (IASB, effective 2018)
- **CBK Prudential Guidelines** - credit risk classification and provisioning
- **Basel II/III** - PD, LGD, EAD parameter definitions
- **ICPAK technical guidance** on IFRS 9 implementation for Kenyan entities

---

## Professional Background

This project draws on hands-on IFRS 9 ECL model review builds and audits conducted in one of the Big 4s for CBK-regulated financial institutions, including:
- Asset finance lenders with 200,000+ active loan clients
- Vehicle hire-purchase and lease portfolios
- Digital SME lending platforms
- Regulatory capital-adequacy computations under CBK guidelines

---

## Contact

**Purity**
assist.clientke@gmail.com
