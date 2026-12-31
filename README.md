## Health data analyst · health records and information

I turn messy health records into data that clinics can trust and act on: capture, patient
registration, ICD coding, EMR and DHIS2 reporting, data quality, and dashboards. Based in Kenya.

**Tools:** SQL (PostgreSQL) · Power BI (DAX, Power Query) · Excel · Python · KoboToolbox ·
DHIS2 / KHIS · OpenMRS / KenyaEMR · HL7 FHIR · ICD-10 and ICD-11

---

### Projects

#### [Kenya OPD health information system](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system)
One patient record followed through its whole life in a fictional sub-county hospital outpatient department: collected on a
**KoboToolbox** form, matched in a **master patient index**, coded to **ICD-11**, sent to **OpenMRS** (FHIR) and **DHIS2**, then assessed,
analysed in **Power BI** and accepted through **UAT**.

- Master patient index: **100% precision**, 98.5% of duplicate registrations resolved
- ICD-11 coding through the WHO API plus coder review: **87.2% correct, 0 wrong codes**
- EMR and DHIS2 read back and reconciled value for value
- Root cause of entry errors traced to one clerk, not the weekend; 14 corrective actions
- De-identified extract, role-based access and a release-of-information log enforced in the database

<a href="https://github.com/patienceind8ta-gif/kenya-opd-health-information-system"><img src="https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/raw/main/docs/images/powerbi-1-overview.png" width="720" alt="Ujima OPD dashboard overview"></a>

#### [Healthcare performance analytics](https://github.com/patienceind8ta-gif/healthcare-analytics-portfolio)
216,648 free-text clinical reports cleaned and standardised in **PostgreSQL**, then a six-page **Power BI** dashboard and an executive report.

- Accuracy **up 43.75 points** against an answer key; **416,944** values corrected
- 11% of patients account for 36% of visits; self-pay patients pay only 77% of charges
- **668 deceased patients** still flagged for follow-up, found only through cleaning

<a href="https://github.com/patienceind8ta-gif/healthcare-analytics-portfolio"><img src="https://github.com/patienceind8ta-gif/healthcare-analytics-portfolio/raw/main/docs/images/1-overview.png" width="720" alt="Healthcare performance dashboard overview"></a>

#### [Dental clinic analytics in Excel](https://github.com/patienceind8ta-gif/dental-clinic-excel-analytics)
A year of messy appointment, billing and patient exports from a fictional two-branch dental clinic, cleaned with **Power Query** and
turned into a one-page **PivotTable dashboard** with slicers, a front-desk **recall list** and a **patient lookup** (XLOOKUP, LET, FILTER).

- No-shows rise from 9% (booked the same week) to 28% (booked over 4 weeks ahead); SMS reminders roughly halve them
- One dentist carries 75% of a branch's bookings, and his patients wait twice as long for a slot
- KES 1.57M of insurance claims unpaid, 60% of it with SHA

<a href="https://github.com/patienceind8ta-gif/dental-clinic-excel-analytics"><img src="https://github.com/patienceind8ta-gif/dental-clinic-excel-analytics/raw/main/docs/images/dashboard.png" width="720" alt="Dental clinic Excel dashboard"></a>

#### [Predicting missed dental appointments](https://github.com/patienceind8ta-gif/dental-no-show-prediction)
A **Python** notebook (pandas, scikit-learn) that ranks bookings by no-show risk so the front desk knows whom to call first.
Logistic regression, tested on the last three months of the year: calling the riskiest 20% of bookings reaches 39% of no-shows.

---

### Skills and where to see them

| Skill | Evidence |
| --- | --- |
| Data capture and form design | [KoboToolbox form with validation rules](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/tree/main/01-collect) |
| Patient registration, MPI | [Matching, clerical review and merge log](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/tree/main/02-register) |
| ICD-10 / ICD-11 coding | [WHO API coding, coder review](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/tree/main/03-code) · [coding SOP](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/blob/main/07-support/coding_sop.md) · [ICD-10 repair in SQL](https://github.com/patienceind8ta-gif/healthcare-analytics-portfolio/tree/main/sql) |
| EMR, DHIS2 and HL7 FHIR | [OpenMRS and DHIS2 integration](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/tree/main/04-integrate) |
| Data quality and root cause | [28 rules, root cause, corrective actions](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/tree/main/05-assess) |
| Confidentiality | [De-identification, access roles, disclosure procedure](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/blob/main/05-assess/confidentiality_and_disclosure.md) |
| SQL data cleaning | [14-script PostgreSQL pipeline](https://github.com/patienceind8ta-gif/healthcare-analytics-portfolio/tree/main/sql) |
| Excel | [Power Query, PivotTables, slicers, XLOOKUP, dynamic arrays](https://github.com/patienceind8ta-gif/dental-clinic-excel-analytics) |
| Python | [pandas, scikit-learn, Jupyter](https://github.com/patienceind8ta-gif/dental-no-show-prediction) |
| Dashboards | [Power BI: healthcare](https://github.com/patienceind8ta-gif/healthcare-analytics-portfolio) · [Power BI: OPD](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/tree/main/06-analyse) |
| UAT and documentation | [Test cases, defect log, user guide, data dictionary](https://github.com/patienceind8ta-gif/kenya-opd-health-information-system/tree/main/07-support) |

<sub>All patient data in these projects is synthetic.</sub>
