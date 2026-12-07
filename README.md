[medical_noshow_readme.md](https://github.com/user-attachments/files/35996535/medical_noshow_readme.md)
# Clinical Operations: Appointment No-Shows, Scheduling & Provider Utilization BI

An end-to-end Healthcare BI case study transforming **110,527 medical appointment records** into an indexed **3-table SQLite Star Schema** (`dim_patients`, `dim_clinics`, `fact_appointments`), diagnosing **Simpson's Paradox** in SMS appointment reminders, and delivering an interactive **Power BI Clinical Operations Dashboard**.

## Star-Schema Architecture & Query Optimization

```
erDiagram
    dim_patients ||--o{ fact_appointments : "patient_id"
    dim_clinics ||--o{ fact_appointments : "clinic_id"
    dim_patients {
        int patient_id PK
        string gender
        int age
        string age_group
        int scholarship
        int hypertension
        int diabetes
    }
    dim_clinics {
        int clinic_id PK
        string clinic_neighbourhood "Location proxy (no provider IDs in source)"
    }
    fact_appointments {
        int appointment_id PK
        int patient_id FK
        int clinic_id FK
        string appointment_date
        int lead_time_days
        string lead_time_bucket
        int sms_received
        int is_no_show
    }

```

* **Indexing & Performance:** Created SQLite B-tree indexes on `fact_appointments(patient_id)`, `fact_appointments(clinic_id)`, and `fact_appointments(appointment_date)`, plus a `1:*` single-direction `DimDate` star-schema relationship in Power BI (`clinic_neighbourhood` serves as the clinic location proxy).

## Key Findings

* **Messy-Data Audit & Scale:** Audited `110,527` raw appointments, filtered invalid ages and negative lead times (`110,514` clean visits across `62,294` unique patients and `81` clinics), and established a **`20.19%` overall no-show rate** (`22,311` missed visits).

* **Scheduling Lead Time (`chi2 = 9,622.82, p < 0.001`):** Same-day visits miss only **`4.65%`**, whereas `15–30 day` (`32.59%`) and `31+ day` (`33.00%`) advance bookings miss **7x more often**.

* **Simpson's Paradox in SMS Reminders:** Naive aggregate metrics make SMS reminders look harmful (`27.58%` vs. `16.70%` no-show) because same-day walk-ins (`4.65%`) never receive texts. Once stratified by lead time, **SMS reminders cut no-shows in every advance-booking tier** (e.g., `37.51%` → `30.20%` at `31+ days`, a **-7.31pp** drop).

* **Demographic Risk & Capacity Impact:** Young Adults (`18–34`) miss most frequently (**`23.97%`** vs. `15.74%` for Seniors `55+`). Reducing advance-booking no-shows (`20,519` missed visits in `1+ day` tiers) by `15%–20%` recovers **\~3,078–4,104 clinical slots** (`+$462K–$616K` at an illustrative US `$150`/visit outpatient benchmark).

## Repository Files

* [medical_noshow_star_schema_etl.ipynb](https://www.google.com/search?q=medical_noshow_star_schema_etl.ipynb) — Python messy-data audit, indexed 3-table SQLite Star Schema, and CSV export.

* [medical_appointments_powerbi_scored.csv](https://www.google.com/search?q=medical_appointments_powerbi_scored.csv) — Star-joined dataset for Power BI.

* [medical_noshow_bi_case_study.pdf](https://www.google.com/search?q=medical_noshow_bi_case_study.pdf) — 6-slide executive Healthcare BI deck (featuring the Power BI dashboard).
