{\rtf1\ansi\ansicpg1252\cocoartf2867
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Microsoft Purview Implementation - Week 1 Complete\
\
**Implementation Date:** [16/11/2025]  \
**Status:** Week 1 Complete \uc0\u9989 \
\
## Summary\
Successfully deployed Microsoft Purview to catalog and govern banking customer data, including comprehensive business glossary, data classification, and lineage documentation.\
\
## Business Glossary - 20 Terms Created\
\
### Customer Domain (6 terms)\
1. **Customer** - Individual or entity holding bank accounts\
2. **Customer ID** - Unique customer identifier (CIF)\
3. **Age** - Customer age in years (18-100 range)\
4. **Gender** - Customer gender identity (sensitive personal data)\
5. **Tenure** - Years of customer relationship with bank\
6. **Estimated Salary** - Annual income approximation (sensitive)\
\
### Account & Product Domain (4 terms)\
7. **Account** - Financial arrangement between customer and bank\
8. **Account Balance** - Total funds in customer account\
9. **Product** - Banking service or financial offering\
10. **Credit Card** - Credit payment card product\
\
### Financial & Behavioral Domain (4 terms)\
11. **Credit Score** - Creditworthiness rating (300-850)\
12. **Active Member** - Customer actively using bank services\
13. **Churn** - Customer account closure and relationship termination\
14. **Geography** - Customer location/country of residence\
\
### Data Governance Domain (6 terms)\
15. **PII** - Personally Identifiable Information (GDPR-protected)\
16. **Data Quality** - Fitness of data for intended use\
17. **Data Lineage** - Documentation of data origin and flow\
18. **Data Steward** - Role responsible for data governance\
19. **Data Classification** - Organizing data by sensitivity level\
\
## Data Source Registration\
- **Source Type:** Azure Blob Storage\
- **Container:** customer-data\
- **File:** Churn_Modelling.csv (10,000 records, 14 columns)\
- **Scan Status:** Completed successfully\
- **Scan Duration:** ~12 minutes\
- **Assets Discovered:** 1 CSV file, 14 columns cataloged\
\
## Data Classification Applied\
### PII Fields:\
- Surname (Person Name)\
- Gender (Personal Attribute)\
\
### Sensitive Financial Data:\
- CreditScore (Risk Assessment Data)\
- Balance (Account Financial Data)\
- EstimatedSalary (Income Data)\
\
### Non-Sensitive Fields:\
- CustomerId, Age, Tenure, Geography, NumOfProducts, HasCrCard, IsActiveMember, Exited\
\
## Glossary-to-Schema Mapping\
Successfully linked all 13 business-relevant columns to appropriate glossary terms:\
- Customer-related columns \uc0\u8594  Customer domain terms\
- Financial columns \uc0\u8594  Financial domain terms\
- Governance annotations \uc0\u8594  PII and classification terms\
\
## Data Lineage\
Created end-to-end lineage diagram documenting:\
- Source: Kaggle dataset\
- Storage: Azure Blob Storage (raw zone)\
- Governance: Purview catalog with classifications\
- Future: Analytics layer with governed access\
\
## Key Learnings\
1. **Business Glossary Value:** Linking glossary to schema dramatically improves data discoverability for business users\
2. **Classification Challenges:** Manual classification more accurate than auto-detection for domain-specific financial data\
3. **Scan Performance:** 10K records scanned in 12 minutes; performance scales well\
4. **Governance Integration:** Purview's integration with Azure storage enables seamless metadata harvesting\
\
## Next Steps (Week 2)\
- Expand glossary to 100 terms across all banking domains\
- Implement automated data quality monitoring\
- Deploy OpenMetadata for platform comparison\
- Begin Python-based quality validation\
\
## Evidence\
All implementation screenshots available in `/screenshots/purview/` directory.\
\
---\
*Implementation completed as part of Data Governance Portfolio Project*}