# Mini Clinical Data Platform

### A Secure Clinical Data Processing and Patient Records Query API

A Python-based clinical data platform designed to clean, validate, standardize, and protect patient-related datasets while providing structured access to clinical records through a FastAPI application.

## Project Overview

The Mini Clinical Data Platform implements an end-to-end data processing pipeline for four clinical datasets: Patients, Conditions, Medications, and Observations.

The project focuses on data quality, patient ID pseudonymization, privacy protection, secure dataset preparation, and API-based clinical record retrieval.

## Key Features

- **Data Quality & Cleaning:** Standardization of column names, text cleaning, missing-value handling, and duplicate removal.
- **Data Validation:** Dataset integrity checks, duplicate investigation, and clinical date validation.
- **Patient ID Pseudonymization:** Consistent replacement of original patient identifiers with pseudonymous IDs.
- **Privacy Protection:** Removal of direct identifiers and secure handling of clinical datasets.
- **Date De-identification:** Consistent patient-specific date shifting.
- **Encounter ID Pseudonymization:** Replacement of original encounter identifiers.
- **Dataset Verification:** Cross-dataset relationship validation and secure data integrity checks.
- **FastAPI Integration:** REST API endpoints for retrieving patient details and clinical records.
- **Swagger Documentation:** Interactive API documentation for endpoint testing.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Pandas | Data cleaning and processing |
| FastAPI | REST API development |
| Uvicorn | API server |
| Jupyter Notebook | Development and analysis |
| HMAC & SHA-256 | Pseudonymization support |
| Git & GitHub | Version control |

## Data Pipeline

1. Clinical dataset loading
2. Data exploration and auditing
3. Duplicate and date validation
4. Controlled data cleaning
5. Patient ID pseudonymization
6. Privacy risk assessment
7. Secure dataset preparation and de-identification
8. Final secure dataset verification
9. Export of verified secure CSV datasets
10. FastAPI application development
11. Clinical records API testing

## Dataset Structure

The project works with four CSV datasets:

- `patients.csv`
- `conditions.csv`
- `medications.csv`
- `observations.csv`

The processed secure datasets are exported as:

- `patients_secure.csv`
- `conditions_secure.csv`
- `medications_secure.csv`
- `observations_secure.csv`

**Note:** Original clinical datasets and sensitive patient information are not included in this repository.

## Project Structure

```text
Mini-Clinical-Data-Platform/
│
├── Mini_Clinical_Data_Platform.ipynb
├── main.py
├── README.md
├── requirements.txt
│
├── data/
│   └── Original CSV datasets
│
├── outputs/
│   ├── patients_secure.csv
│   ├── conditions_secure.csv
│   ├── medications_secure.csv
│   └── observations_secure.csv
│
├── reports/
│
└── tests/
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Apurvwan/Mini-Clinical-Data-Platform.git
cd Mini-Clinical-Data-Platform
```

### 2. Install Dependencies

```bash
pip install pandas fastapi uvicorn jupyter
```

### 3. Prepare the Datasets

Place the four required input CSV files in the `data/` directory.

Run the Jupyter Notebook cells in sequence to perform data cleaning, pseudonymization, privacy validation, and secure dataset export.

Ensure the four secure CSV files are available in the `outputs/` directory before starting the API.

### 4. Run the FastAPI Application

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

### 5. Open API Documentation

Swagger UI:

http://127.0.0.1:8000/docs

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API status |
| GET | `/patients` | List patient IDs |
| GET | `/patients/{patient_id}` | Retrieve patient details |
| GET | `/patients/{patient_id}/conditions` | Retrieve patient conditions |
| GET | `/patients/{patient_id}/medications` | Retrieve patient medications |
| GET | `/patients/{patient_id}/observations` | Retrieve patient observations |

Clinical record endpoints support a configurable `limit` parameter.

## Privacy & Security

- Original patient identifiers are replaced with pseudonymous identifiers.
- Direct identifying fields are removed from the secure patient dataset.
- Patient-specific date shifting is applied consistently.
- Encounter identifiers are pseudonymized.
- Relationships between patient and clinical datasets are validated.
- Secret keys and original patient mappings should never be committed to GitHub.
- Secure CSV files should only be shared after checking for remaining sensitive information.

**Important:** Pseudonymization is not the same as full anonymization. The project should not be considered a certified clinical or regulatory compliance solution.

## Project Objective

To demonstrate practical Data Science and Python development skills through a secure clinical data processing pipeline and a REST API for structured patient record retrieval.

## Author

**Apurv Wankhede**

GitHub: [@Apurvwan](https://github.com/Apurvwan)

---

*Built with Python, Pandas, and FastAPI.*
