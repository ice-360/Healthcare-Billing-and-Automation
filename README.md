### Healthcare Billing and Automation – using Python and SQL

This project demonstrates a practical end-to-end solution for automating and validating healthcare billing rules using Python, SQL. It is designed for data analysts and healthcare RCM (Revenue Cycle Management) learners.

---

# Project Objectives

- Validate claim data based on real-life healthcare billing rules
- Automate rule checks using Python and Pandas
- Create structured reports in Excel and PDF format
- Perform SQL-based validation logic
- Understand how automation enhances billing compliance

---

# Files Included

 File Name                                Description                                
-------------------------------         --------------------------------------
healthcare_billing_automation.ipynb     Main Colab notebook                        
claims_data.csv                         Sample claim dataset                       
billing_report.xlsx                     Automated Excel report                     
billing_report.pdf                      Automated pdf report   
README.md                               Project overview & instructions            

---

# Billing Rules Applied

1. If Patient_Age < 18 and CPT_Code = 99213 → Invalid
2. If Claim_Amount > 500 and Insurance_Type != "Private" → Invalid
3. If CPT_Code = 99214 and Diagnosis_Code != "R10.9" → Invalid 


---

# Report Output

- billing_report.xlsx: Final structured report with rule status
- billing_report.pdf: Table of first 10 validated claims

---

# How to Run the Project
1. Open healthcare_billing_automation.ipynb in Google Colab
2. Upload claims_data.csv
3. Run all cells step-by-step
4. Download Excel/PDF report