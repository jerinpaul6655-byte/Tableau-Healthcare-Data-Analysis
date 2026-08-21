# Healthcare Data Analysis and Visualization using Tableau

## 📌 Project Overview

This project presents an interactive **Healthcare Data Analysis and Visualization** solution developed using **Tableau**. The objective is to transform healthcare records into meaningful visual insights that can help understand patient demographics, hospital distribution, admission patterns, billing information, and medication usage.

The project uses a healthcare dataset containing patient, hospital, admission, billing, medication, and medical condition information. Tableau is used to explore the dataset through multiple visualization techniques and present the information in an easy-to-understand format.

## 🎯 Objectives

* Analyze healthcare data using Tableau.
* Understand patient age distribution and demographic patterns.
* Examine billing amounts across different admission types and years.
* Analyze the distribution of patients across hospitals.
* Identify medication usage patterns.
* Demonstrate different Tableau visualization techniques.
* Convert raw healthcare data into meaningful visual insights.

## 📊 Dataset

The project uses the **Healthcare Dataset (`healthcare_dataset.csv`)**.

The dataset contains the following major attributes:

| Column               | Description                 |
| -------------------- | --------------------------- |
| `Name`               | Patient name                |
| `Age`                | Patient age                 |
| `Gender`             | Patient gender              |
| `Blood Type`         | Patient blood group         |
| `Medical Condition`  | Patient's medical condition |
| `Date of Admission`  | Date of hospital admission  |
| `Doctor`             | Treating doctor             |
| `Hospital`           | Hospital name               |
| `Insurance Provider` | Insurance company           |
| `Billing Amount`     | Medical billing amount      |
| `Room Number`        | Assigned room number        |
| `Admission Type`     | Type of hospital admission  |
| `Discharge Date`     | Date of discharge           |
| `Medication`         | Medication prescribed       |
| `Test Results`       | Patient test result         |

## 📈 Visualizations

### 1. Billing Amount by Admission Type

**Chart Type:** Bar Chart

This visualization analyzes the total billing amount over different years and compares the contribution of different admission types.

**Columns:** `Date of Admission` — Year
**Rows:** `SUM(Billing Amount)`
**Color:** `Admission Type`

This helps identify changes in healthcare billing and compare billing patterns among different admission categories.

### 2. Patient Age Distribution

**Chart Type:** Histogram

A histogram is used to analyze the distribution of patients across different age groups.

**Columns:** `Age (bin)`
**Rows:** `COUNT(Age)`
**Bin Size:** 5 years

This visualization provides an overview of the age groups that appear most frequently in the dataset.

### 3. Patients by Hospital

**Chart Type:** Treemap

The treemap represents hospitals using different-sized blocks based on the number of patients.

**Label:** `Hospital`
**Size:** `COUNT(Name)`
**Color:** `Medical Condition`

Larger blocks represent hospitals with a higher number of patient records. The color coding also provides an additional view based on medical conditions.

### 4. Medication Usage

**Chart Type:** Packed Bubble Chart

The packed bubble chart visualizes medication usage based on the number of patient records.

**Label:** `Medication`
**Size:** `COUNT(Name)`
**Color:** `Medical Condition`

Larger bubbles represent medications associated with a greater number of patient records.

## 🛠️ Tools and Technologies

* **Tableau** – Data visualization and analysis
* **CSV** – Data source
* **Tableau Workbook (`.twb`)** – Visualization and workbook configuration

## 🔄 Project Workflow

```text
Healthcare Dataset
        ↓
Data Connection in Tableau
        ↓
Data Exploration
        ↓
Data Aggregation
        ↓
Chart Creation
        ↓
Healthcare Insights
```

## 🔍 Key Analysis Areas

The project focuses on four major areas of healthcare analytics:

**Patient Demographics**
The age histogram provides an understanding of the distribution of patients across different age groups.

**Financial Analysis**
Billing analysis helps compare total healthcare billing across admission types and different years.

**Hospital Analysis**
The hospital treemap provides a visual comparison of patient distribution across hospitals.

**Medication Analysis**
The packed bubble chart helps identify frequently occurring medications and their association with medical conditions.

## 🚀 How to Run the Project

1. Install **Tableau Desktop** or use a compatible Tableau environment.
2. Download or clone this project.
3. Keep `healthcare_dataset.csv` available on the local system.
4. Open `mitta.twb` using Tableau.
5. If Tableau asks for the data source location, reconnect it to `healthcare_dataset.csv`.
6. Open the individual worksheets to explore the visualizations.
7. Interact with the charts to analyze the healthcare data.

## 💡 Project Outcome

The project demonstrates how Tableau can be used to convert a large healthcare dataset into clear and meaningful visualizations. Different chart types are used for different analytical purposes, making it easier to understand patient demographics, hospital distribution, medication patterns, admission types, and healthcare billing.

## 🔮 Future Enhancements

The project can be further improved by adding:

* Interactive healthcare dashboard
* KPI cards for total patients and total billing
* Filters for gender, hospital, medical condition, and admission type
* Test result analysis
* Insurance provider analysis
* Average billing analysis
* Patient admission trends
* Additional calculated fields and parameters
* Dashboard-level interactivity and drill-down features

## 👨‍💻 Author

**Jerin Paul R**
B.Tech – Artificial Intelligence and Data Science

---

## 📄 Conclusion

This Tableau project provides a practical example of **healthcare data visualization and exploratory analysis**. By applying multiple visualization techniques to healthcare records, the project demonstrates how data visualization can make complex datasets easier to understand and support data-driven analysis.
