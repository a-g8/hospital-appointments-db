<p align="center">
  <img src="assets/banner.svg" alt="Hospital Appointments & Records Database" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL 8.0">
  <img src="https://img.shields.io/badge/MySQL_Workbench-ERD-00758F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL Workbench">
  <img src="https://img.shields.io/badge/SQL-DDL%20%7C%20DML%20%7C%20Triggers-F29111?style=for-the-badge" alt="SQL">
  <img src="https://img.shields.io/badge/Status-Completed-2ea44f?style=for-the-badge" alt="Completed">
</p>

<p align="center">
  A relational database for a small hospital: patients book appointments within a doctor's working hours,
  doctors record diagnoses, and prescriptions are tracked medicine by medicine.<br>
  <b>Database Systems (CENG-1527) course project, Computer Engineering, Al-Baha University, Fall 2026.</b>
</p>

<p align="center">
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-database-design">Design</a> ·
  <a href="#-business-rules-enforced-by-the-database">Business rules</a> ·
  <a href="#-business-questions">Queries</a> ·
  <a href="#-repository-structure">Structure</a> ·
  <a href="docs/project_report.pdf">Full report (PDF)</a>
</p>

---

## 📊 At a glance

| Tables | CHECK constraints | Triggers | Foreign keys | Sample rows | Business queries |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **10** | **43** | **8** | **9** | **341** | **10** |

All numbers were counted from the running database (`information_schema`) after a clean build on MySQL 8.0.

---

## 🩺 The scenario

> A patient calls the clinic with a persistent cough. The receptionist creates her file, finds a chest
> specialist, checks his working hours and books her for tomorrow at 2:00 PM. That slot is now taken.
> The next day the visit is marked **Completed**, the doctor writes a medical record (bronchitis) and a
> prescription. Two weeks later she books a follow-up as a new appointment, and the
> first visit stays stored exactly as it was.

Every table, column and rule in this database comes from that story.

---

## 🚀 Quick start

**Requirements:** MySQL Server **8.0.16 or newer** (CHECK constraints are enforced from 8.0.16), and MySQL Workbench or the `mysql` command-line client.

```bash
git clone https://github.com/a-g8/hospital-appointments-db.git
```

**In MySQL Workbench:** File → Open SQL Script → `sql/Final_SQL_v10_DDL_Constraints_Data_Queries.sql` → Execute (⚡).

The script creates the `hospitaldb` schema, all tables, keys, constraints and triggers, loads the sample data and runs the business queries.
After that, [`sql/Test_Queries.txt`](sql/Test_Queries.txt) has the insert, update, delete and constraint tests.

> [!NOTE]
> Run the script once, on a server that does not already have a `hospitaldb` schema.

---

## 🧩 Database design

### Final ERD (MySQL Workbench)

<p align="center">
  <img src="erd/final_erd.png" alt="Final ERD" width="100%">
</p>

The editable model is in [`erd/hospital_model.mwb`](erd/hospital_model.mwb) (open it with MySQL Workbench).

<details>
<summary><b>All 10 tables</b></summary>

<br>

| Table | Holds |
|---|---|
| `PATIENTS` | Personal and contact data, blood type |
| `CLINIC` | Clinics (name, location, phone) |
| `DOCTORS` | Doctors, specialization, consultation fee, clinic |
| `NURSES` | Nurses, qualification, clinic |
| `DOCTOR_AVALIABILITY` | One 8-hour working day per doctor per date |
| `APPOINTMENTS` | Bookings with status: Scheduled, Completed, Cancelled, No-Show |
| `MEDICAL_RECORDS` | Diagnosis for a completed appointment |
| `PRESCRIPTIONS` | Prescription header linked to a medical record |
| `PRESCRIPTION_DETAILS` | One row per medicine in a prescription (M:N bridge) |
| `MEDICINES` | Medicine catalogue (name, strength, type) |

</details>

---

## 🛡️ Business rules enforced by the database

The rules live in the database itself (constraints and triggers), so they hold no matter which application writes the data.
Every row below was tested on MySQL 8.0, and the response column is the real error message.

| What someone tries to do | How the database responds |
|---|---|
| Book a doctor at 3:00 AM, outside his working day | ❌ `Appointment is outside the doctor active availability` (trigger) |
| Book a second patient with the same doctor at the same hour | ❌ `Duplicate entry ... for key 'uq_appt_doctor_hour'` |
| Book at 11:30 instead of on the hour | ❌ `Check constraint 'chk_appointments_hour_start' is violated` |
| Write a medical record for a visit that has not happened yet | ❌ `A medical record needs a Completed appointment` (trigger) |
| Register a patient born in the future | ❌ `Patient date of birth cannot be in the future` (trigger) |
| Save blood type `Z+` | ❌ `Check constraint 'chk_patients_blood' is violated` |
| Delete a patient who has appointments | ❌ Error 1451, blocked by the foreign key |
| Cancel an appointment | ✅ The hour is released automatically for other bookings |
| Delete a prescription | ✅ Its medicine lines are deleted with it (`ON DELETE CASCADE`) |

<details>
<summary><b>How the double-booking rule works</b></summary>

<br>

A stored generated column rounds each appointment to its hour and becomes `NULL` when the appointment is cancelled.
Two UNIQUE keys on that column stop a doctor or a patient from having two active appointments in the same hour,
and because `NULL` values never clash, a cancelled appointment frees its slot.

```sql
ALTER TABLE `APPOINTMENTS`
  ADD COLUMN `active_hour_slot` DATETIME
    GENERATED ALWAYS AS (
      IF(
        `status` = 'Cancelled',
        NULL,
        TIMESTAMP(DATE(`appointment_date`), MAKETIME(HOUR(`appointment_date`), 0, 0))
      )
    ) STORED,
  ADD UNIQUE KEY `uq_appt_doctor_hour` (`doctor_id`, `active_hour_slot`),
  ADD UNIQUE KEY `uq_appt_patient_hour` (`patient_id`, `active_hour_slot`);
```

</details>

---

## 🔎 Business questions

The questions are listed in [`docs/business_questions.pdf`](docs/business_questions.pdf), and the SQL is at the end of [`sql/Final_SQL_v10_DDL_Constraints_Data_Queries.sql`](sql/Final_SQL_v10_DDL_Constraints_Data_Queries.sql).
A few examples with their real output on the sample data:

<details>
<summary><b>How many appointments are there for each status?</b> · <code>GROUP BY</code> + <code>COUNT</code></summary>

```sql
select status,count(appointment_id) as NumberOfStatus
from appointments as a
GROUP BY status ;
```

| status | NumberOfStatus |
|---|---:|
| Completed | 16 |
| No-Show | 4 |
| Scheduled | 30 |

</details>

<details>
<summary><b>Which specialization generates the most appointment revenue?</b> · <code>JOIN</code> + <code>SUM</code> + <code>ORDER BY</code></summary>

```sql
select d.specialization , sum(d.consultation_fee) as TR
from appointments a
join doctors d on d.doctor_id = a.doctor_id
group by d.specialization
order by TR desc
limit 1;
```

| specialization | TR |
|---|---:|
| Pediatrics | 2200.00 |

</details>

<details>
<summary><b>Which doctors charge more than the hospital's average fee?</b> · scalar subquery</summary>

```sql
SELECT doctor_id, first_name, last_name, consultation_fee
FROM doctors
WHERE consultation_fee > (SELECT AVG(consultation_fee) FROM doctors)
ORDER BY consultation_fee DESC;
```

| doctor_id | first_name | last_name | consultation_fee |
|---:|---|---|---:|
| 4 | Mona | Al-Shahrani | 300.00 |
| 12 | Reem | Al-Mutairi | 300.00 |
| 3 | Khalid | Al-Shahrani | 250.00 |
| 7 | Majed | Al-Juhani | 250.00 |

</details>

<details>
<summary><b>Every medicine with its prescriptions, including unused ones</b> · <code>FULL OUTER JOIN</code> (LEFT + RIGHT + UNION)</summary>

MySQL has no `FULL OUTER JOIN`, so it is built from a `LEFT JOIN` and a `RIGHT JOIN` combined with `UNION`.

```sql
SELECT m.medicine_name,p.prescription_id,p.date_of_prescriptions
FROM medicines AS m
LEFT JOIN prescription_details AS pd ON pd.medicine_id = m.medicine_id
LEFT JOIN prescriptions AS p ON pd.prescription_id = p.prescription_id

UNION

SELECT m.medicine_name,p.prescription_id,p.date_of_prescriptions
FROM medicines AS m
RIGHT JOIN prescription_details AS pd ON pd.medicine_id = m.medicine_id
RIGHT JOIN prescriptions AS p ON pd.prescription_id = p.prescription_id;
```

</details>

---

## 🛠️ How it was built

```text
Scenario ──► Entities & attributes ──► ERD v1 ──► Keys & M:N ──► ERD review ──► Workbench model
                                                                                      │
   Report & demo ◄── Testing ◄── Business queries ◄── Sample data ◄── Constraints & triggers ◄── DDL
```

The design went through several ERD iterations before the final Workbench model. The full process, every iteration and the
constraint list are documented in the [project report](docs/project_report.pdf) and the [presentation](docs/presentation.pdf).

**Skills practised:** requirements analysis · ER modelling · normalization · forward engineering in MySQL Workbench ·
DDL and DML · CHECK, UNIQUE and FK constraints · triggers with `SIGNAL` · generated columns · joins, subqueries and aggregation · testing with deliberate constraint violations

---

## 📁 Repository structure

```text
hospital-appointments-db/
├── README.md
├── sql/
│   ├── Final_SQL_v10_DDL_Constraints_Data_Queries.sql   ← the full project script
│   └── Test_Queries.txt
├── erd/
│   ├── final_erd.png
│   └── hospital_model.mwb              ← open in MySQL Workbench
├── docs/
│   ├── project_report.pdf
│   ├── presentation.pdf
│   └── business_questions.pdf
└── assets/
    └── banner.svg
```

---

## 🔭 Future improvements (from the project report)

- Add stored procedures for booking appointments and generating daily appointment lists
- Improve data privacy by creating user roles with different access levels
- Keep a history of changes (audit log) to track when patient records are updated
- Add a qualifications attribute for doctors

---

<p align="center">
  <sub>Group project · Database Systems (CENG-1527) · Al-Baha University · Fall 2026<br>
  All people in the sample data are fictional.</sub>
</p>
