# Business Intelligence & ETL Lab

This repository hosts practical implementations, star schema data warehouse designs,
and Kettle ETL orchestration pipelines developed for the Business Intelligence (BI)
and Data Engineering curriculum at Mundiapolis University.

---

## Laboratory & Project Overview

The table below summarizes the academic laboratories and major BI projects included in this repository.

| Module | Category | Core Methodology | Primary Deliverables | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **[01-ecommerce-bi-case-study](./labs/01-ecommerce-bi-case-study)** | Academic Lab | Business requirements analysis, KPI definition, star schema design | Case study specification report | [Lab](./labs/01-ecommerce-bi-case-study/README.md) |
| **[02-hotel-dw-design](./labs/02-hotel-dw-design)** | Academic Lab | Decision-making analysis, Kimball dimensional modeling | Hotel data warehouse design report | [Lab](./labs/02-hotel-dw-design/README.md) |
| **[03-pentaho-etl-integration](./labs/03-pentaho-etl-integration)** | Academic Lab | Pentaho Kettle ETL automation, PostgreSQL loading | ETL integration lab report | [Lab](./labs/03-pentaho-etl-integration/README.md) |
| **[04-hotel-data-warehouse](./labs/04-hotel-data-warehouse)** | Academic Lab | Star schema modeling, Pentaho PDI dimension-first loading, master `.kjb` job orchestration | Data warehouse & KPI specifications | [Lab](./labs/04-hotel-data-warehouse/README.md) |
| **[e-commerce-bi-assignment](./projects/e-commerce-bi-assignment)** | Major Project | E-Commerce logistics & sales analytics, carrier delivery delay metrics, Metabase visualization | PostgreSQL DW & Metabase charts | [Project](./projects/e-commerce-bi-assignment/README.md) |
| **[medical-center-bi](./projects/medical-center-bi)** | Major Project | Healthcare consultation tracking, physician workload analytics, financial revenue metrics | Star schema DW & Power BI reports | [Project](./projects/medical-center-bi/README.md) |

---

## Repository Structure

The repository organizes sequential academic laboratories under `labs/` and end-to-end projects under `projects/`.

```text
bi-etl-lab/
├── README.md                              # Repository overview and running instructions
├── LICENSE                                # MIT License
├── labs/                                  # Academic laboratory modules
│   ├── 01-ecommerce-bi-case-study/        # E-Commerce BI requirements and KPIs
│   ├── 02-hotel-dw-design/                # Hotel data warehouse dimensional modeling
│   ├── 03-pentaho-etl-integration/        # Pentaho PDI ETL automation report
│   └── 04-hotel-data-warehouse/           # Hotel DW Kettle pipeline, CSVs, and docs
└── projects/                              # End-to-end BI & ETL projects
    ├── e-commerce-bi-assignment/          # E-Commerce DW, Kettle jobs, and Metabase report
    └── medical-center-bi/                 # Healthcare DW, Kettle transforms, and BI docs
```

---

## General Running Instructions

Follow the prerequisites and setup steps below to provision the database schemas and execute the Pentaho Data Integration pipelines.

### Prerequisites

- **Java Runtime:** OpenJDK 11 or 17 (required for Pentaho Data Integration / Kettle)
- **Database:** PostgreSQL 14+ (Local instance or Docker container)
- **ETL Tool:** Pentaho Data Integration (Spoon / Kitchen)
- **Visualization:** Metabase or Power BI Desktop

### Setup and Environment

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ind4x/bi-etl-lab.git
   cd bi-etl-lab
   ```

2. **Database Provisioning (PostgreSQL):**
   Execute the target DDL table creation scripts located in each module's `sql/` or `scripts/sql/` directory:
   ```bash
   psql -U postgres -d postgres -f projects/e-commerce-bi-assignment/sql/table-creation-postgres.txt
   ```

3. **Executing ETL Jobs with Pentaho Kettle:**
   - **Via GUI (Spoon):** Launch `spoon.sh` and open the desired `.kjb` job or `.ktr` transformation.
   - **Headless execution (Kitchen):**
     ```bash
     kitchen.sh -file="projects/e-commerce-bi-assignment/etl/Job.kjb" -level=Basic
     ```

---

## Technology Stack

The laboratories and projects rely on the following ETL, database, and visualization tools.

- **ETL Engine:** Pentaho Data Integration (PDI / Kettle Spoon 11)
- **Relational Databases:** PostgreSQL
- **Modeling Paradigms:** Dimensional Star Schema, Snowflaking, Kimball Methodology
- **BI Visualization:** Metabase, Power BI Desktop

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
