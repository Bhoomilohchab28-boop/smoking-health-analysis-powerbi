# Smoking and Health Analysis Dashboard (Power BI)

Interactive Power BI dashboard analysing 10,000 patient records: smoking patterns, organ-wise health conditions, cholesterol and blood pressure.

Built as part of the Sapphire IQ Healthcare Analytics project.

![Dashboard](images/Dashboard_Reference_Layout.png)

## Objectives
1. **Overall patient health KPIs:** total patients, current smokers, patients with a recorded organ, patients with a recorded condition
2. **DAX calculated columns:** Age Group, BP Risk Category (plus Smoking Exposure Level)
3. **Smoking patterns and health indicators:** average cigarettes per day by status, organ-wise conditions, smoking status distribution, cholesterol by BP risk category
4. **Demographics and patterns:** current smokers by age group, recorded conditions by estimated smoking exposure

## Dataset
`data/Smoking_Health_Analysis.csv`: 10,000 patients, 15 columns (Age, Gender, Region, Smoking_Status, Cigarettes_Per_Day, Years_Smoking, Diagnosed_Organ, Health_Condition, Total_Cholesterol_mg_dL, Systolic_BP_mmHg, Diastolic_BP_mmHg, BMI, Resting_Heart_Rate_bpm, and more). No missing values or duplicates.

## Key findings
- 30.2% of patients are current smokers (3,015 of 10,000); 27.2% are former smokers and 42.6% never smoked
- Current smokers average 17.1 cigarettes per day
- 7,227 patients have a recorded organ and 5,772 have a recorded health condition
- Average cholesterol is almost flat across BP risk categories (195.4 to 197.9 mg/dL)
- Current smokers average 202.5 mg/dL cholesterol vs about 194.5 for former and never smokers
- About 57% of patients have a recorded condition in every smoking group, so there is no clear link in this data

## DAX logic
| Column | Rule |
|---|---|
| Age Group | 18-29, 30-44, 45-59, 60+ |
| BP Risk Category | High: systolic >= 140 or diastolic >= 90. Elevated: systolic >= 120 or diastolic >= 80. Otherwise Lower Range |
| Smoking Exposure Level | Pack-years = cigarettes per day / 20 x years smoking. Bands: No Exposure, Former (Not Estimable), Low (<10), Moderate (10 to <20), High (20+) |

Full code: `dax/DAX_Calculated_Columns_and_Measures.dax`

## Data notes and limitations
- Cigarettes_Per_Day is 0 for all former smokers, so their past intensity and exposure cannot be estimated
- "Recorded organ" and "recorded condition" do not fully overlap (e.g. hypertension has no organ attached)
- BP categories use fixed reference thresholds and are not a diagnosis

## Folder structure
```
├── README.md
├── Smoking_Health_Analysis_Dashboard.pbix
├── data/
│   └── Smoking_Health_Analysis.csv
├── dax/
│   └── DAX_Calculated_Columns_and_Measures.dax
├── theme/
│   └── SapphireIQ_Health_Theme.json
└── images/
    └── Dashboard_Reference_Layout.png
```

## How to use
1. Open `Smoking_Health_Analysis_Dashboard.pbix` in Power BI Desktop
2. If the data source path is wrong: Home > Transform data > Data source settings > point to `data/Smoking_Health_Analysis.csv`
3. Use the slicers (Gender, Region, Age Group, Smoking Status) to filter every visual

## Disclaimer
Exploratory analysis for educational purposes only. It does not establish medical diagnoses or prove that smoking causes any health condition.

## Tools
Power BI Desktop, DAX, Power Query
