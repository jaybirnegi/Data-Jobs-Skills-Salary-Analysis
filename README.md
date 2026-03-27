# Data Jobs Skills & Salary Analysis

## Overview

This project analyzes job posting data to examine how skills relate to salary and role requirements in the data job market.

The focus is not only on identifying commonly listed tools, but on understanding how those skills translate into compensation and how requirements vary across roles.

---

## Workflow

The project was completed in two main stages: data preparation and analysis.

### Data Preparation (Power Query)

The dataset was cleaned and structured using Power Query before any analysis was performed.

Key transformations included:

- removing records with missing or zero salary values  
- standardizing skill names to ensure consistent grouping  
- filtering incomplete records  
- restructuring the dataset to allow aggregation by skill and job role  

These steps were necessary to ensure that the analysis reflects consistent and comparable data rather than raw, unprocessed inputs.

---

### Data Analysis (Pivot Tables)

After preparation, the dataset was analyzed using Pivot Tables.

The analysis focused on three core measures:

- **Skill Frequency** → number of job postings containing each skill  
- **Median Salary** → calculated per skill and per role  
- **Skill Count per Role** → number of skills required for each job title  

Median was used instead of average to reduce the impact of outliers in salary data.

---

## Analysis & Findings

### 1. Skill Demand by Role

<img width="1372" height="603" alt="skills per job" src="https://github.com/user-attachments/assets/72417905-2f5d-48ea-a4f8-f68610cbe7fb" />


This analysis measures the number of skills associated with each job role.

Roles such as Data Engineer and Data Scientist show higher skill counts, while analyst roles require fewer.

**Interpretation:**  
Engineering roles require broader technical coverage, while analyst roles are more focused in scope.

---

### 2. Skill Frequency

<img width="1649" height="603" alt="which skills pay more" src="https://github.com/user-attachments/assets/488447b6-57b8-42e8-811c-f6fc5d30ae9f" />


This measures how often each skill appears across job postings.

A core group of skills appears consistently across roles, forming a baseline requirement for working in the data field.

**Interpretation:**  
High frequency indicates strong demand, but does not necessarily correspond to higher compensation.

---

### 3. Salary by Skill

<img width="978" height="386" alt="salary comparison" src="https://github.com/user-attachments/assets/677174ee-e864-4cd5-8028-55e87c54f924" />


Median salary was calculated for each skill to evaluate its market value.

Some skills are associated with higher salaries despite appearing less frequently.

**Interpretation:**  
There is a clear distinction between:
- widely required skills  
- high-value, specialized skills  

---

### 4. Skills vs Salary (Role Perspective)

<img width="1404" height="559" alt="top skills for data" src="https://github.com/user-attachments/assets/126059b3-a940-466e-aeff-c4e88a1df02c" />


This analysis compares the number of skills required for a role with its corresponding salary.

A general upward trend can be observed, where roles requiring more skills tend to offer higher compensation.

**Interpretation:**  
Compensation increases with role complexity, but the type of skill plays a critical role alongside quantity.

---

## Tools

- Microsoft Excel  
- Power Query  
- Pivot Tables  
- Pivot Charts  

---

## Conclusion

The analysis shows that skill selection should be evaluated from both a demand and compensation perspective.

While commonly required skills provide broader job opportunities, specialized skills contribute more significantly to salary growth. Additionally, role complexity is a key factor influencing both skill requirements and compensation.
