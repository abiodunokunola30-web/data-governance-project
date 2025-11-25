📘 README.md — Data Governance & Data Quality Automation Project
Banking Customer Data Governance & Data Quality Framework

A Professional Consulting-Style Implementation

📌 Project Overview

This project delivers an end-to-end Data Governance and Data Quality framework for a Banking Customer Churn dataset. It applies industry-standard governance practices—business glossary, classification, metadata enrichment—combined with automated data quality validation using Python and Great Expectations.

The project demonstrates capability across:

Data Governance (Glossary, Classification, Metadata, Lineage)

Data Quality Automation (DQ rules, validation, scoring)

Cloud Governance (Purview)

Technical Implementation (Python, Pandas, GX)

Documentation and Evidence Gathering

This repository showcases how to operationalise governance & quality controls for regulated sectors such as banking, insurance, and public services.

🧩 1. Business Context

Financial institutions rely heavily on customer analytics for:

Churn prediction

Customer lifetime value

Cross-sell and up-sell models

Behavioural segmentation

These processes require trusted, high-quality, well-classified, and well-governed data.

This project establishes governance foundations to ensure:

Customer data is properly classified

Sensitive and PII data is labelled

Quality rules prevent invalid analytical outputs

Metadata is discoverable and maintained

Lineage provides transparency and auditability

🗂️ 2. Data Assets

Dataset: Banking Customer Churn
Records: 10,000
Columns: 14
Source: Public Kaggle dataset
Format: CSV
Storage: Local data zone (data/Churn_Modelling.csv)

🏛️ 3. Data Governance Implementation (Purview)
✔️ 3.1 Business Glossary

100 business glossary terms created

Terms linked to dataset columns

Definitions aligned with banking domain standards

Enhances business-technical alignment

📸 Glossary Evidence:

screenshots/Purview/glossary-10-terms.png
screenshots/Purview/glossary-20-terms-final.png

✔️ 3.2 Data Classification Framework

A classification approach aligned to GDPR and internal data sensitivity requirements was applied:

Sensitivity Level	Columns	Controls Required
GDPR (PII)	Surname, Gender	Masking, Access Restriction
Sensitive Financial Data	CreditScore, Balance, EstimatedSalary	Encryption, Limited Access
Internal Data	Tenure, Age, CustomerId, NumOfProducts, Product Flags	Standard Access
Public Data	Geography	Minimal Restrictions

📸 Classification Evidence:

screenshots/Purview/custom-classifications.png
screenshots/Purview/schema-with-classifications.png
screenshots/Purview/sensitive-column-classification.png

✔️ 3.3 Metadata Enrichment

Purview automated scanning enriched metadata with:

Schema extraction

Null / distinct profiling

Column statistics

Sample data

Technical metadata

📸 Evidence:

screenshots/Purview/catalog-csv-discovered.png

🔍 4. Data Lineage Documentation

A full lineage trace was developed to show the lifecycle of customer data, including:

Source → Storage → Catalog → Quality → Consumption

Governance controls per stage

Quality gates and approvals

📁 Lineage documentation:

documentation/classification-summary.md
documentation/data-dictionary.txt
documentation/purview-week1-summary.md
diagrams/data-lineage-diagram.png

🧪 5. Data Quality Automation (Python + Great Expectations)

This project includes an automated data quality pipeline implemented using:

Python

Pandas

Great Expectations (0.15.50)

Script-based validator with expectations

The script validates:

Implemented Quality Rules (6 Expectations)
Rule	Column	Expectation
Completeness	CustomerId	Not null
Uniqueness	CustomerId	Unique values
Valid Range	CreditScore	300–850
Valid Range	Age	18–100
Valid Set	Geography	France, Spain, Germany
Non-Negative	Balance	>= 0
Quality Score Calculation

The script outputs:

Total expectations

Pass/Fail counts

Quality Score (%)

Quality Rating (EXCELLENT / GOOD / FAIR / NEEDS IMPROVEMENT)

✔️ Script Location
python/great_expectations_demo.py

✔️ Generated Results
python/outputs/great_expectations_results.csv

📸 6. Python Evidence Screenshots
✔️ Terminal Validation Output
screenshots/Python/terminal-validation.png

✔️ CSV Results
screenshots/Python/results-csv.png

✔️ Project Folder Structure
screenshots/Python/project-folder-structure.png

🚀 7. How to Run This Project
Step 1 — Set up environment
conda create -n data-quality python=3.11 -y
conda activate data-quality
pip install pandas numpy "great_expectations==0.15.50"

Step 2 — Navigate to the project
cd data-governance-project/python

Step 3 — Run the data quality script
python great_expectations_demo.py

Outputs

Terminal summary report

CSV with detailed results

🧮 8. Tools & Technologies
Category	Tools
Governance	Microsoft Purview
Data Quality	Python, Pandas, Great Expectations
Documentation	Markdown, Draw.io
Version Control	Git, GitHub
OS	macOS
🧠 9. Skills Demonstrated

Data Governance Framework Design

Data Classification (PII, Sensitive, Internal)

Cloud Governance (Purview scanning, metadata, business glossary)

Data Quality Engineering

Python (pandas, validation logic)

Great Expectations (script-based validation)

Data Lineage Documentation

Technical writing and consulting-style documentation

Portfolio development

📈 10. Next Steps (Future Enhancements)

Implement Checkpoint-based GX validations

Add HTML reports for DQ monitoring

Automate quality runs using GitHub Actions

Extend glossary with richer metadata

Add business rules for segmentation & risk scoring

Implement dbt transformations

Add a star schema + analytics model

📬 Contact

This project was completed as part of a professional Data Governance & Data Quality skill development pathway.