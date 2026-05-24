# Healthcare Data Analysis — SQL Project

## About
Analyzed 55,500+ real patient records using PostgreSQL

## Dataset
Kaggle Healthcare Dataset — 55,500 rows, 15 columns

## Key Findings
- Total Patients: 55,500
- Most Common Condition: Arthritis (9,308 patients)
- Highest Avg Billing: Obesity ($25,805)
- Gender Split: Female 27,726 | Male 27,774  
- Top Hospital: LLC Smith (44 patients)

## SQL Queries Used
SELECT, WHERE, GROUP BY, ORDER BY, 
COUNT, AVG, ROUND, LIMIT

## Tools
- PostgreSQL 18
- pgAdmin 4

## Skills Demonstrated
- Data aggregation and filtering
- Healthcare domain analysis
- Business insight generation<img width="1080" height="1205" alt="SQLP5" src="https://github.com/user-attachments/assets/2f4f41de-10d7-4d4a-b1c0-b57edc033b7b" />
<img width="1047" height="791" alt="SQLP4" src="https://github.com/user-attachments/assets/68ea3f30-52b9-4a8f-b8ee-eb3573b8440e" />
<img width="1080" height="948" alt="SQLP3" src="https://github.com/user-attachments/assets/040f913d-f164-4c55-88df-d00624b4bf17" />
<img width="773" height="812" alt="SQLP2" src="https://github.com/user-attachments/assets/642385c3-3b83-4df7-b02f-66f49ece820c" />
<img width="1033" height="1047" alt="SQLP1 (1)" src="https://github.com/user-attachments/assets/19f1dbc5-4c53-45c8-baef-a3b67971f724" />
## SQL Queries

-- 1. Total Patients
SELECT COUNT(*) AS total_patients 
FROM healthcare;

-- 2. Most Common Conditions
SELECT medical_condition, COUNT(*) AS total
FROM healthcare
GROUP BY medical_condition
ORDER BY total DESC;

-- 3. Average Billing by Condition
SELECT medical_condition, 
ROUND(AVG(billing_amount)::numeric,2) AS avg_billing
FROM healthcare
GROUP BY medical_condition
ORDER BY avg_billing DESC;

-- 4. Patients by Gender
SELECT gender, COUNT(*) AS total
FROM healthcare
GROUP BY gender;

-- 5. Top 5 Hospitals
SELECT hospital, COUNT(*) AS total_patients
FROM healthcare
GROUP BY hospital
ORDER BY total_patients DESC
LIMIT 5;

## Business Insights
- Obesity generates highest average billing
- Arthritis is most common condition
- Gender split nearly equal — 27,726 Female | 27,774 Male
- LLC Smith handles most patients among all hospitals
- 
