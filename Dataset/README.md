
# Student Performance Dataset

## 1. Dataset Overview

The **Student Performance Dataset** is a public educational dataset provided by the UCI Machine Learning Repository.

The dataset contains information about students' academic achievement in secondary education at two Portuguese schools.

It includes demographic, family, social, school-related, and academic attributes collected through school reports and student questionnaires.

The dataset is designed to support the study of student achievement and can be used for classification and regression tasks.

**Official Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/320/student+performance)

---

## 2. Dataset Information

| Property | Description |
|---|---|
| Dataset Name | Student Performance |
| Dataset ID | 320 |
| Repository | UCI Machine Learning Repository |
| Creator | Paulo Cortez |
| Publication Year | 2008 |
| Domain | Social Science / Education |
| Data Type | Multivariate |
| Number of Attributes | 33 |
| Number of Datasets | 2 |
| Tasks | Classification and Regression |
| Feature Types | Integer and Categorical |
| Missing Values | None reported by UCI |
| License | CC BY 4.0 |

### Dataset Files

The dataset contains two separate CSV files:

| File Name | Description | Instances |
|---|---|---:|
| `student-mat.csv` | Mathematics student performance | 395 |
| `student-por.csv` | Portuguese language student performance | 649 |

Both files contain the same 33 attributes but represent different school subjects.

---

## 3. Data Collection

The data was collected from two Portuguese secondary schools:

- Gabriel Pereira (GP)
- Mousinho da Silveira (MS)

The information was obtained using:

- School reports.
- Student questionnaires.

The collected information covers students' personal backgrounds, family circumstances, social activities, study habits, school support, and academic grades.

---

## 4. Dataset Structure

Each CSV file contains 33 attributes divided into five main categories.

### 4.1 School and Demographic Attributes

| Attribute | Description | Values |
|---|---|---|
| `school` | Student's school | GP, MS |
| `sex` | Student's sex | F, M |
| `age` | Student's age | 15–22 |
| `address` | Home address type | U, R |

### 4.2 Family Attributes

| Attribute | Description | Values |
|---|---|---|
| `famsize` | Family size | LE3, GT3 |
| `Pstatus` | Parents' cohabitation status | T, A |
| `Medu` | Mother's education level | 0–4 |
| `Fedu` | Father's education level | 0–4 |
| `Mjob` | Mother's occupation | teacher, health, services, at_home, other |
| `Fjob` | Father's occupation | teacher, health, services, at_home, other |
| `guardian` | Student's guardian | mother, father, other |
| `famrel` | Quality of family relationships | 1–5 |
| `famsup` | Family educational support | yes, no |

### 4.3 Educational Attributes

| Attribute | Description | Values |
|---|---|---|
| `reason` | Reason for choosing the school | home, reputation, course, other |
| `traveltime` | Travel time from home to school | 1–4 |
| `studytime` | Weekly study time | 1–4 |
| `failures` | Number of previous class failures | 0–4 |
| `schoolsup` | Extra educational support | yes, no |
| `paid` | Extra paid classes in the subject | yes, no |
| `higher` | Desire to pursue higher education | yes, no |
| `nursery` | Attended nursery school | yes, no |

### 4.4 Social and Lifestyle Attributes

| Attribute | Description | Values |
|---|---|---|
| `activities` | Participation in extracurricular activities | yes, no |
| `internet` | Internet access at home | yes, no |
| `romantic` | Romantic relationship status | yes, no |
| `freetime` | Free time after school | 1–5 |
| `goout` | Frequency of going out with friends | 1–5 |
| `Dalc` | Workday alcohol consumption | 1–5 |
| `Walc` | Weekend alcohol consumption | 1–5 |
| `health` | Current health status | 1–5 |
| `absences` | Number of school absences | 0–93 |

### 4.5 Academic Attributes

| Attribute | Description | Values |
|---|---|---|
| `G1` | First-period grade | 0–20 |
| `G2` | Second-period grade | 0–20 |
| `G3` | Final grade | 0–20 |

---

## 5. Attribute Value Definitions

Some attributes use numerical codes to represent categories or levels.

### Education Levels

`Medu` and `Fedu`:

| Value | Meaning |
|---|---|
| 0 | None |
| 1 | Primary education (4th grade) |
| 2 | 5th to 9th grade |
| 3 | Secondary education |
| 4 | Higher education |

### Travel Time

`traveltime`:

| Value | Meaning |
|---|---|
| 1 | Less than 15 minutes |
| 2 | 15–30 minutes |
| 3 | 30 minutes–1 hour |
| 4 | More than 1 hour |

### Weekly Study Time

`studytime`:

| Value | Meaning |
|---|---|
| 1 | Less than 2 hours |
| 2 | 2–5 hours |
| 3 | 5–10 hours |
| 4 | More than 10 hours |

### Family Relationships and Lifestyle

The following attributes use a scale from 1 to 5:

- `famrel`: Very bad to excellent.
- `freetime`: Very low to very high.
- `goout`: Very low to very high.
- `Dalc`: Very low to very high.
- `Walc`: Very low to very high.
- `health`: Very bad to very good.

---

## 6. Academic Grade Information

The dataset contains three academic grade attributes:

| Attribute | Description | Range |
|---|---|---|
| `G1` | First-period grade | 0–20 |
| `G2` | Second-period grade | 0–20 |
| `G3` | Final grade | 0–20 |

All grades are associated with the corresponding subject.

`G3` is the final grade and is identified as the output target in the original dataset description.

**Important:** UCI reports a strong correlation between G3 and the previous grades G1 and G2. This relationship should be considered when using the dataset for predictive analysis.

---

## 7. Data Format

The original dataset files are provided in CSV format.

Important characteristics:

- File format: CSV
- Field separator: Semicolon (`;`)
- Character encoding: Text data
- Each row represents one student.
- Each column represents one attribute.

When loading the files with Pandas, specify the semicolon delimiter.

```python
import pandas as pd

# Load Mathematics dataset
math_data = pd.read_csv("student-mat.csv", sep=";")

# Load Portuguese dataset
portuguese_data = pd.read_csv("student-por.csv", sep=";")

# Display dataset dimensions
print("Math Dataset:", math_data.shape)
print("Portuguese Dataset:", portuguese_data.shape)

# Display first five records
print(math_data.head())
print(portuguese_data.head())
```

---

## 8. Download and Access

The original dataset can be downloaded from the following official source:

[Download Student Performance Dataset – UCI](https://archive.ics.uci.edu/dataset/320/student+performance)

### Access Using Python

The dataset can also be retrieved using the `ucimlrepo` package.

Install the package:

```bash
pip install ucimlrepo
```

Load the dataset:

```python
from ucimlrepo import fetch_ucirepo

# Fetch Student Performance dataset
student_performance = fetch_ucirepo(id=320)

# Access features and targets
X = student_performance.data.features
y = student_performance.data.targets

# Display metadata
print(student_performance.metadata)

# Display variable information
print(student_performance.variables)
```

---

## 9. Dataset Characteristics

The Student Performance Dataset provides several characteristics that make it useful for educational data analysis:

- Contains both categorical and numerical attributes.
- Includes academic, demographic, family, and social information.
- Provides two different subject datasets.
- Includes three academic grade measurements.
- Supports classification and regression tasks.
- Allows investigation of relationships between student characteristics and academic achievement.

---

## 10. License and Usage

The dataset is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

This license allows users to share and adapt the dataset for any purpose, provided appropriate credit is given to the original source.

For more information:

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)

---

## 11. Citation

If you use this dataset in academic work, please cite the original source:

Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository.

DOI: https://doi.org/10.24432/C5TG7T

Official URL:

https://archive.ics.uci.edu/dataset/320/student+performance

---

## 12. References

- [UCI Student Performance Dataset](https://archive.ics.uci.edu/dataset/320/student+performance)
- [Dataset DOI](https://doi.org/10.24432/C5TG7T)
- [CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/)
