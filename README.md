# Hospital Operations Dashboard

An interactive Excel dashboard that analyzes 16,383 hospital patient records to show how the hospital is performing on patient volume, revenue, waiting times, length of stay and patient outcomes.

## Objective
Hospital managers need a quick way to see where patients come from, how long they wait and stay, and what care generates in cost and revenue. This dashboard brings those answers into one view so they can:

- Monitor overall hospital performance through key KPIs
- Compare departments by patient volume and revenue
- Understand the patient mix by gender, severity and insurance type
- Track treatment outcomes (recovered, improved, transferred, deceased)
- Spot operational pressure points such as long waits and long stays
- Filter every chart at once to focus on any group of patients

## Dataset
- 16,383 patient records, 16 columns
- Fields: Patient_ID, Age, Gender, Department, Diagnosis, Severity_Level, Admission_Date, Discharge_Date, Length_of_Stay_Days, Wait_Time_Minutes, Doctor_ID, Insurance_Type, Treatment_Cost_USD, Readmission_Flag, Outcome
- Helper sheets: doctor-to-department lookup, IF-based categories (cost, wait, stay), and date breakdowns (month, year, day)

## Overall Dashboard
![Overall Dashboard](screenshots/dashboard.jpeg)

## KPI Cards
![KPI Cards](screenshots/kpi-cards.jpeg)

| KPI | Value |
|---|---|
| Total Patients | 16,383 |
| Total Revenue | $80.4M |
| Average Treatment Cost | $4,908 |
| Average Wait Time | 152 minutes |
| Average Length of Stay | 5.4 days |
| Doctors | 500 |

## Charts
![Charts](screenshots/charts.jpeg)

- **Patients by department:** 10 departments with similar volumes, from Gynecology (1,736 patients) to Oncology (1,573)
- **Revenue by department:** Dermatology is highest ($8.64M) and Oncology lowest ($7.48M)
- **Gender:** 8,276 male and 8,107 female patients, a near-even split
- **Insurance type:** Employer, Government, Private and Self-Pay each cover about a quarter of patients
- **Severity:** Low 6,520, Medium 5,775, High 3,277, Critical 811
- **Outcome:** Recovered 11,253, Improved 3,338, Transferred 1,396, Deceased 396

## Slicers
![Slicers](screenshots/slicers.jpeg)

Five slicers (Department, Gender, Insurance Type, Severity Level and Outcome) filter the whole dashboard at once, so any group of patients can be explored in a click.

## Key Insights
1. About 69% of patients recovered and a further 20% improved, while 2.4% of cases ended in death.
2. Average wait time is about 152 minutes, which is above the 120-minute "long wait" threshold used in the analysis.
3. Revenue is spread fairly evenly across departments, with only about $1.2M separating the highest and lowest.
4. Most patients are low or medium severity (about 75%), and only 5% are critical.
5. Insurance coverage is balanced, with no single payer type dominating.

## Excel Skills Demonstrated
- Pivot tables and pivot charts
- Slicers for interactive filtering
- VLOOKUP to map doctors to departments
- IF logic to categorize cost, wait time and length of stay
- Date functions (TEXT, MONTH, YEAR, DAY)
- Dashboard layout and KPI cards

## Files
- [Download the Excel dashboard](Hospital_Operations_Dashboard.xlsx)
- Open in Excel (desktop) to use slicers and pivot charts, because GitHub only shows a preview of the screenshots.

## Author
**Varshini**
- GitHub: [Varshini-178](https://github.com/Varshini-178)
- LinkedIn: [Varshini](https://www.linkedin.com/in/varshini178)
