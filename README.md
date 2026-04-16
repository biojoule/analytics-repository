# Analytics Repository
Central repository for all ETL transformation scripts powering the Biojoule data warehouse on Amazon Redshift.
## Overview
This repository contains AWS Glue ETL jobs that extract data from various source systems, apply transformations, and load the results into our Redshift data warehouse. Each job is version-controlled here to ensure traceability, collaboration, and deployment consistency.
## Architecture
Source Systems ──▶ AWS Glue ETL Jobs ──▶ Amazon Redshift (Data Warehouse)

### Data Sources
| Source | Description |
|--------|-------------|
| Salesforce | CRM data including accounts, contacts, opportunities, and orders |
| *(additional sources to be documented as jobs are added)* |
## Repository Structure
├── jobs/ │ ├── salesforce/ │ │ ├── SalesforceOrderBonfryRedshift.py │ │ └── ... │ └── <source_name>/ │ └── .py └── README.md

## Naming Convention
ETL job scripts follow the pattern:
.py

Example: `SalesforceOrderBonfryRedshift.py` — extracts Order data from Salesforce and loads it into Redshift.
## Getting Started
### Prerequisites
- AWS account with access to AWS Glue
- Appropriate IAM permissions for Glue job management
- GitHub personal access token with `repo` scope (for Glue version control integration)
### Connecting AWS Glue to This Repository
1. Open the AWS Glue job in the AWS Console
2. Navigate to the **Version Control** tab
3. Select **GitHub** as the Git service
4. Enter your GitHub personal access token
5. Set **Repository owner** to `biojoule`
6. Select `analytics-repository` from the repository dropdown
7. Choose the target branch and folder
## Contributing
1. Create a feature branch from `main`
2. Develop and test your Glue job in the AWS Console
3. Push changes via the Glue Version Control integration or directly through Git
4. Open a Pull Request for review
5. Merge into `main` after approval
