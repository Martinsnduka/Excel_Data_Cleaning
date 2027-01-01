## Zephrylink Customer Data Cleaning & Quality Improvement
### Project Overview
This project documents the cleaning and quality-improvement process applied to Zephrylink's customer dataset. The work focused on making customer, subscription, billing, tenure, support and churn information more consistent and reliable for subsequent analysis.

The project used Microsoft Excel and Power Query to inspect data-quality issues, resolve duplicates, handle missing values, standardise fields and perform final validation checks. A structured cleaning log was maintained to document the issues found, the decisions made, the methods used and the reasoning behind each decision.
## Project Objectives
- Identify and resolve duplicate customer records.
- Investigate CustomerIDs associated with conflicting customer details.
- Handle missing values using rules informed by the meaning of each field.
- Correct inconsistent and out-of-range monthly charges.
- Standardise dates, locations and categorical values.
- Retain flags where records require further review instead of making unsupported assumptions.
- Validate the cleaned dataset before downstream analysis.
## Dataset
The supplied Excel workbook contains four worksheets:
Worksheet	Purpose
### Clean	:
Cleaned customer dataset used for subsequent analysis
### Zephrylink_Raw_Data	
Original source data retained for reference
### Checks
Before-and-after data-quality checks and duplicate review

The cleaned worksheet contains 4,000 rows and 21 columns. Fields cover customer identifiers, signup dates, city and state, demographics, plans, contract types, payment methods, billing, tenure, support tickets, data usage, streaming add-ons and churn.
## Tools and Techniques
- Microsoft Excel: Initial inspection, filtering, duplicate checks and conditional formatting.
- Power Query: Data transformation, conditional rules, replacement, standardisation and creation of review flags.
- Lookup/mapping tables: Consistent mapping of alternative spellings and labels to standard values.
## Data Cleaning Process
### 1. Duplicate identification and removal
The raw dataset contained 4,038 records. The cleaning log records 30 exact duplicate rows and eight repeated CustomerID pairs with conflicting details. In total, 38 records were removed, resulting in 4,000 customer records.

For exact duplicates, a temporary helper flag was created in Excel to identify repeated rows. For repeated CustomerIDs with conflicting details, Power Query's Keep Duplicates feature and Excel conditional formatting were used to inspect the affected records. One record was retained for each affected CustomerID based on the resolution rule used in the workbook.

The cleaned worksheet has no repeated CustomerIDs.

### 2. Missing-value treatment
Missing values were handled according to field meaning:
Field	Cleaning decision
- TotalChargesINR : 	Set to zero where TenureMonths was zero. Remaining missing financial values were left null and flagged rather than filled with an assumed average or median.
- Gender :	Blank values replaced with Unknown.
- AgeBand	: Blank values replaced with Unknown.
- MonthlyChargeINR : 	Missing values for the Basic 40 plan were replaced using the median monthly charge for that plan.
- SupportTickets90d	: Missing values were replaced using the overall median, as documented in the cleaning log.
- TenureMonth : 	Invalid values were identified using a rule and flagged instead of being arbitrarily replaced with zero.
- ChurnDate	: Blank values were retained where applicable to customers who had not churned.
The workbook includes helper fields such as ChargeFilledFlag, TenureMonth_flag and TicketFilledFlag to support traceability of selected transformations.

### 3. Outlier correction
Four extreme values in MonthlyChargeINR were identified. Values above ₹2,148 were divided by 100, based on the correction rule documented in the cleaning log.
The final monthly-charge range in the cleaned worksheet is ₹399 to ₹2,148.


4. Standardisation
The following fields were standardised:
- Contract type: Variants such as “month to month”, “Monthly” and “2 yr” were mapped to consistent contract labels.
- State and city: Abbreviations and alternative city spellings were mapped to standard names, including MH to Maharashtra and Bangalore to Bengaluru.
- Signup date: Inconsistent date formats were converted using the en-GB locale and presented consistently.
- Monthly charges: Currency text such as INR and Rs. was removed so the field contains numeric values.
- Gender: Short labels such as F and M were mapped to Female and Male.
- Payment method: Labels such as Netbanking were standardised to Net banking.
- Churn and streaming add-on: Binary values were mapped to consistent Yes and No labels.
  
## Data Quality Results
Measure	Result
Raw records	4,038
Duplicate records removed	38
Clean records	4,000
Duplicate CustomerIDs in cleaned data	0
Cleaned worksheet columns	21
Monthly charge range	₹399–₹2,148
Distinct states represented	29
Distinct cities represented	49
The cleaned worksheet contains no fully duplicated rows and no repeated CustomerIDs. The signup-date range is 15 January 2023 to 29 November 2026.

## Validation and Items for Review
The cleaning log reports checks for unique CustomerIDs, valid date ordering, consistency between churn status and churn dates, monthly-charge range, tenure range, total-charge reasonableness and consistent text labels.

A direct inspection of the supplied Clean worksheet also identified the following items that should remain visible to analysts:
- Five records have missing TenureMonths and are marked Invalid in TenureMonth_flag.
- Four records have ContractType set to Unverified following the conflicting CustomerID review.
- Twelve records have missing TotalChargesINR; the cleaning approach intentionally preserves unresolved financial values rather than imputing them.

### Business Relevance
The cleaned dataset provides a more consistent foundation for customer analysis, including:
- Customer churn and retention analysis.
- Customer tenure and loyalty segmentation.
- Billing and revenue-related analysis.

The cleaning log notes that customers who have remained for more than eight months make up the majority of customers who have not churned. It also suggests focusing campaigns and discounts on newer and churned customers. These are observations recorded in the cleaning log and should be tested further through dedicated analysis before being treated as causal conclusions or campaign recommendations.


