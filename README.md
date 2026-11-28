# LocalStack Disaster Recovery

A disaster recovery (DR) project built with Python and [LocalStack](https://localstack.cloud/), simulating AWS services locally to design, test and validate a recovery workflow without any cloud cost.

## Overview

This project simulates a cloud infrastructure on LocalStack and uses it to study how a system can detect failures and recover from them. It relies on a dataset of **API monitoring logs** that I built myself, which feeds the simulated services and the analysis.

## Architecture

The project simulates the following AWS services locally:

| Service | Role in the project |
|---|---|
| **S3** | [e.g. storage of logs and backups] |
| **DynamoDB** | [e.g. storage of monitoring records] |
| **Lambda** | [e.g. processing and recovery functions] |
| **SQS** | [e.g. message queue between components] |
| **SNS** | [e.g. alert notifications] |
| **CloudWatch** | [e.g. monitoring and metrics] |

## Disaster scenarios

- [Scenario 1: e.g. loss of a storage service]
- [Scenario 2: e.g. failure of a processing function]
- [Scenario 3: ...]

## Results

- [e.g. recovery time, data recovered, detection results]

## Repository structure

```
.
├── init_infra_vers_final.ipynb   # Infrastructure initialization on LocalStack
├── projet_pyth_localstack.ipynb  # Main notebook: scenarios, monitoring and recovery
├── scripts/                      # Supporting scripts
└── .gitignore
```

## Getting started

### Prerequisites

- Python 3.x
- Docker
- LocalStack
- Jupyter Notebook / Anaconda
- Python libraries: `boto3`, `pandas` [add the ones your notebooks import]

### Run the project

1. Clone the repository:
   ```bash
   git clone https://github.com/hajar1madloumi/localstack_disaster_recovery.git
   cd localstack_disaster_recovery
   ```
2. Start LocalStack:
   ```bash
   localstack start
   ```
   [or the Docker command you use]
3. Open Jupyter and run the notebooks in this order:
   1. `init_infra_vers_final.ipynb`
   2. `projet_pyth_localstack.ipynb`

## Technologies

Python, LocalStack, AWS services (S3, DynamoDB, Lambda, SQS, SNS, CloudWatch), boto3, Jupyter Notebook.

## Author

**Hajar Madloumi**: Master's student in Artificial Intelligence and Cybersecurity
 · [GitHub: hajar1madloumi](https://github.com/hajar1madloumi)
