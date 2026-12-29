
# Hospital Emergency Room Performance Analysis

### Healthcare Analytics | Emergency Room Operations | Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346)
![DAX](https://img.shields.io/badge/DAX-Business%20Intelligence-0078D4)
![Domain](https://img.shields.io/badge/Domain-Healthcare%20Analytics-009688)

---

## Project Overview

This project presents an interactive Hospital Emergency Room
Performance Dashboard developed using Microsoft Power BI.

The analysis focuses on patient demographics, emergency room
waiting times, admission status, patient satisfaction, and
department referral patterns.

The objective is to transform patient-level operational data
into actionable insights that support healthcare performance
monitoring and evidence-based operational planning.

---

## Business Objectives

- Monitor emergency room patient volume.
- Evaluate average patient waiting time.
- Measure waiting-time target achievement.
- Analyse patient admission patterns.
- Evaluate patient satisfaction scores.
- Identify department referral demand.
- Explore patient demographic distributions.
- Identify opportunities for operational improvement.

---

## Key Performance Indicators

| KPI | Displayed Value |
|---|---:|
| Patient Records Represented | 9,216 |
| Average Waiting Time | 35.26 |
| Average Patient Satisfaction Score | 4.99 |
| Admitted Patients / Records | 4,612 |
| Non-Admitted Patients / Records | 4,604 |
| Waiting-Time Target Missed | 59.3% |
| Within Waiting-Time Target | 40.7% |
| Records with Named Department Referrals | 3,816 |

> These figures are based on the published dashboard and its
> documentation. The original source workbook is not included,
> so the results have not been independently recalculated.
> The satisfaction scale and record-level granularity require
> further validation.

---

## Dashboard Preview

### 01. Emergency Room Overview

![ER Overview](./screenshort%201.jpeg)

Provides an overview of patient demographics, waiting time,
satisfaction scores, and department referral patterns.

### 02. Operational Performance

![Operational Performance](./screenshort%202.jpeg)

Highlights waiting-time target achievement, patient admission
status, and operational performance indicators.

### 03. Patient Details

A detailed patient-level report is included in the Power BI
template for record-level exploration.

Patient-level screenshots should only be publicly shared
after confirming that the data is synthetic or appropriately
de-identified.

### 04. Analytical Insights

The report includes a narrative insights page highlighting
observed patterns and operational considerations.

### 05. Resource Allocation Analysis

The report explores potential resource allocation priorities
based on patient demand and emergency room performance.

---

## Key Analytical Findings

### 1. Waiting-Time Performance

The dashboard reports an average waiting time of 35.26,
described as minutes in the report narrative.

Approximately 59.3% of records are classified as missing
the waiting-time target, while 40.7% are within the target.

| Target Status | Records | Percentage |
|---|---:|---:|
| Target Missed | 5,467 | 59.3% |
| Within Target | 3,749 | 40.7% |

This pattern highlights the need to investigate waiting-time
distributions, patient demand, and operational capacity.

### 2. Patient Admission Analysis

| Admission Status | Records |
|---|---:|
| Admitted | 4,612 |
| Not Admitted | 4,604 |

Admission and non-admission records are almost evenly
distributed in the displayed dataset.

### 3. Department Referral Analysis

| Department | Records |
|---|---:|
| No Referral | 5,400 |
| General Practice | 1,840 |
| Orthopedics | 995 |
| Physiotherapy | 276 |
| Cardiology | 248 |
| Neurology | 193 |
| Gastroenterology | 178 |
| Renal | 86 |

General Practice has the highest recorded referral volume
among the named departments, followed by Orthopedics.

A total of 3,816 records are associated with named referral
departments. The number of distinct referred patients
requires validation using unique patient identifiers.

### 4. Patient Demographics

| Gender Category | Percentage |
|---|---:|
| Male | 51.05% |
| Female | 48.69% |
| NC | 0.26% |

The dataset contains a nearly balanced gender distribution.

The meaning of the NC category requires documentation.
Demographic distributions are descriptive and do not
independently establish differences in healthcare outcomes.

### 5. Patient Satisfaction

The dashboard displays an average patient satisfaction
score of 4.99.

The original scoring scale and satisfaction response count
should be verified before interpreting this value.

---

## Tools & Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI | Interactive Dashboard Development |
| Power Query | Data Cleaning and Transformation |
| DAX | KPI Development and Business Calculations |
| Microsoft Excel | Source Dataset Format |
| GitHub | Project Documentation and Version Control |

---

## Data Preparation & Analysis Workflow

1. Import the source Excel dataset into Power BI.
2. Promote headers and standardize data types.
3. Review missing values and invalid records.
4. Extract temporal attributes from admission timestamps.
5. Create patient age and time-based groupings.
6. Develop analytical measures using DAX.
7. Design interactive visualizations and report pages.
8. Validate KPI calculations and filter behaviour.
9. Generate operational insights and recommendations.

---

## Dataset Structure

The primary data table is:

`Hospital ER_Hospital ER`

| Data Category | Fields |
|---|---|
| Patient Identification | Patient Id |
| Demographics | Patient Gender, Patient Age, Patient Race |
| Admission | Patient Admission Date, Patient Admin Flag |
| Referral | Department Referral |
| Operational Performance | Patient Waittime, Target Status |
| Patient Experience | Patient Satisfaction Score |
| Derived Attributes | Day, Month, Hour, Age Group |

---

## Proposed DAX Measure Improvements

The following measures are proposed corrections and additions.
They must be implemented and validated in Power BI Desktop
before the dashboard visuals are updated.

### Total Unique Patients

```dax
Total Unique Patients =
DISTINCTCOUNTNOBLANK(
    'Hospital ER_Hospital ER'[Patient Id]
)
```

### Total Patient Records

```dax
Total Patient Records =
COUNTROWS('Hospital ER_Hospital ER')
```

Patient records should only be interpreted as visits after
confirming that each row represents one emergency room visit.

### Average Waiting Time

```dax
Average Waiting Time =
AVERAGE(
    'Hospital ER_Hospital ER'[Patient Waittime]
)
```

### Average Patient Satisfaction

```dax
Average Patient Satisfaction =
AVERAGE(
    'Hospital ER_Hospital ER'[Patient Satisfaction Score]
)
```

### Valid Satisfaction Responses

```dax
Satisfaction Response Count =
COUNT(
    'Hospital ER_Hospital ER'[Patient Satisfaction Score]
)
```

### Records with Valid Waiting Time

```dax
Valid Waiting Time Records =
COUNTROWS(
    FILTER(
        'Hospital ER_Hospital ER',
        NOT ISBLANK(
            'Hospital ER_Hospital ER'[Patient Waittime]
        ) &&
        'Hospital ER_Hospital ER'[Patient Waittime] >= 0
    )
)
```

### Records Within Waiting-Time Target

```dax
Within Waiting Time Target =
COUNTROWS(
    FILTER(
        'Hospital ER_Hospital ER',
        NOT ISBLANK(
            'Hospital ER_Hospital ER'[Patient Waittime]
        ) &&
        'Hospital ER_Hospital ER'[Patient Waittime] >= 0 &&
        'Hospital ER_Hospital ER'[Patient Waittime] <= 30
    )
)
```

### Waiting-Time Target Achievement Rate

```dax
Target Achievement Rate =
DIVIDE(
    [Within Waiting Time Target],
    [Valid Waiting Time Records]
)
```

### Waiting-Time Target Missed Rate

```dax
Target Missed Rate =
VAR ValidRecords = [Valid Waiting Time Records]
RETURN
    DIVIDE(
        ValidRecords - [Within Waiting Time Target],
        ValidRecords
    )
```

Format both rate measures as percentages.

The 30-minute threshold is based on the existing model logic
and should be validated against the intended target definition.

### Corrected Referred Patients Measure

```dax
Referred Patients =
CALCULATE(
    [Total Unique Patients],
    KEEPFILTERS(
        FILTER(
            VALUES(
                'Hospital ER_Hospital ER'[Department Referral]
            ),
            NOT ISBLANK(
                'Hospital ER_Hospital ER'[Department Referral]
            ) &&
            TRIM(
                'Hospital ER_Hospital ER'[Department Referral]
            ) <> "" &&
            UPPER(
                TRIM(
                    'Hospital ER_Hospital ER'[Department Referral]
                )
            ) <> "NONE"
        )
    )
)
```

### Referral Rate

```dax
Referral Rate =
DIVIDE(
    [Referred Patients],
    [Total Unique Patients]
)
```

Format Referral Rate as a percentage.

The corrected measure calculates distinct referred patients
rather than counting distinct department categories.

---

## Operational Recommendations

- Investigate peak patient arrival periods.
- Analyse waiting-time performance by day and hour.
- Compare staffing availability with patient demand.
- Evaluate the referral workload of General Practice
  and Orthopedics.
- Monitor waiting-time target achievement consistently.
- Validate patient satisfaction scoring and response counts.
- Improve KPI definitions and reporting consistency.
- Conduct further analysis before implementing operational
  or resource allocation changes.

---

## Skills Demonstrated

- Healthcare Data Analytics
- Exploratory Data Analysis
- Data Cleaning and Transformation
- DAX Measure Development
- KPI Design and Validation
- Interactive Dashboard Development
- Data Visualization
- Business Intelligence Reporting
- Analytical Storytelling
- Operational Performance Analysis

---

## Repository Contents

| File | Description |
|---|---|
| Hopital Emergency Room PPT.pbit | Power BI Report Template |
| screenshort 1.jpeg | ER Overview |
| screenshort 2.jpeg | Operational Performance |
| screenshort 3.jpeg | Patient Details |
| screenshort 4.jpeg | Analytical Insights |
| screenshort 5.jpeg | Resource Allocation Insights |
| README.md | Project Documentation |

[View Power BI Template](./Hopital%20Emergency%20Room%20PPT.pbit)

---

## How to Use This Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `.pbit` template file.
4. Obtain the compatible source Excel workbook.
5. Update the source file path in Power Query.
6. Apply changes and refresh the report.
7. Validate all calculations before using the results.

The original source workbook is currently not included
in this repository.

---

## Limitations & Future Enhancements

- Document the original dataset source and reporting period.
- Validate the distinction between unique patients and visits.
- Implement the corrected referral KPI.
- Standardize missing-value handling.
- Confirm the patient satisfaction scale.
- Reconcile static insights with dynamic dashboard results.
- Improve chronological sorting of time-based categories.
- Parameterize the source file path.
- Add dynamic trend analysis and performance comparisons.
- Verify patient data anonymization before public sharing.

This project is intended for analytical demonstration.
It does not establish measured clinical improvements or
provide clinical decision-making guidance.

---

## Author

**Junaed Bogdadi**

Data Analytics Portfolio | Power BI | Business Intelligence

[GitHub Profile](https://github.com/junaed-bogdadi)

---

*Transforming Healthcare Data into Actionable Insights.*
