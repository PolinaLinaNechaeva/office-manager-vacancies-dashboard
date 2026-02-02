# Office Manager Vacancies Dashboard

## Project Overview
This project presents a data-driven analysis of Office Manager–related vacancies in Germany.  
The dashboard was created to assess whether it is reasonable for an educational institution to launch a new training program in this field.

The analysis is based on real job market data and focuses on demand, geography, contract types, salary ranges, and required skills.

---

## Business Question
**Should a school open a new training program for Office Manager / office administration roles based on current labor market demand?**

---

## Data Source & Preparation
- **Source:** LinkedIn job vacancies  
- **Roles analyzed:**  
  - Büroleiter  
  - Office Manager  
  - Bürosachbearbeiter  
  - Büroassistent  
- **Time period:** 22 August – 22 September 2025  

### Data Volume
- Initially collected: **3,347 vacancies**
- After cleaning: **339 unique vacancies**

### Cleaning steps included:
- Duplicate removal  
- Noise filtering  
- Invalid or incorrect locations removal  
- Empty or incomplete job descriptions exclusion  

### Collected attributes:
- Job title  
- Job description  
- Publication date  
- Salary (min / max, where available)  
- Employment type  
- Experience level  
- Location  
- Hard skills  
- Soft skills  

---

## Data Links

### Raw data
- https://docs.google.com/spreadsheets/d/1Lt2ja78rT072w52QaJCxCSUdrja-m_Wt/edit
- https://docs.google.com/spreadsheets/d/1RMWwKz6pKySwDE2gaMsGA3bmEq5eN_KOKZLzGA042fE/edit
- https://docs.google.com/spreadsheets/d/16c3FZk24dW9MlRnR6sA2v6lHZoo0Kkrz84Uheq-IE2o/edit
- https://docs.google.com/spreadsheets/d/11Bs-sBtlLDs_yxqAz3BRtPnNCysyMbMgfNMtjGBdFOY/edit

### Cleaned dataset
- https://docs.google.com/spreadsheets/d/1yhBp8Z4z8y2tEw6iBYjW_A_DnQy_FZkGs0WVK2orKUU/edit

### Data cleaning script
- https://colab.research.google.com/drive/17cybu2iTuKllmS_3XSLLqU9NcvV-b3qu

### Dataset used for dashboard
- https://docs.google.com/spreadsheets/d/1pbvCHNDNi02q4XECHlqCVidHIvS_ipJgwIzXXfRXxx0/edit

---

## Dashboard
Interactive dashboard:
https://public.tableau.com/app/profile/polina.nechaeva/viz/OfficeManager_new/Dashboard1

---

## Geography Insights
Vacancies are distributed across all of Germany, including both large and small cities.

### Main vacancy clusters:
- Rhine-Main region (Frankfurt, Wiesbaden, Mainz)
- North Rhine–Westphalia (Cologne, Düsseldorf)
- Berlin and surrounding areas
- Southern Germany (Munich, Stuttgart)

**Insight:**  
Vacancy concentration aligns with business hubs and regions with a high share of international companies.

---

## Employment Type & Experience
### Contract types:
- Full-time: ~80%
- Part-time: ~15%
- Temporary / Contract: <5%

### Experience levels:
- Junior / Entry: ~45%
- Mid-level: ~35%
- Senior / Lead: ~15%
- Not specified: ~5%

**Insight:**  
The market primarily targets junior and mid-level specialists. Senior roles are relatively rare, reflecting flat administrative structures.

---

## Salary Analysis
- Salary range (annual, EUR): **25,000 € – 65,000 €**
- Median salary:
  - Overall: **36,000 – 42,500 €**
  - Higher medians in Munich, Frankfurt, Stuttgart (up to ~48,000 €)

**Insight:**  
Salary levels strongly depend on region. Southern Germany and financial hubs offer higher compensation.

---

## Hard Skills Analysis
Key skill clusters identified from job descriptions:

### Administrative tasks
- Office management (supplies, meeting rooms, guest management)
- Events and offsites organization
- Vendor, procurement, and contract management
- Travel, calendar, and expense handling
- HR administration and onboarding

### Accounting & reporting
- Bookkeeping and payroll
- Reporting and documentation

### IT tools
- MS Office (Word, Excel, PowerPoint)
- Google Workspace
- Jira / ticketing systems
- SAP / ERP / DATEV
- Basic IT / hardware support

### Additional responsibilities
- Facilities and building management
- Fleet and logistics
- Compliance / GDPR
- Executive and management support

**Insight:**  
Office Manager roles require strong versatility, combining administrative, financial, HR, and IT-related tasks.

---

## Soft Skills Analysis
Most frequently mentioned soft skills:
- Communication and stakeholder management
- Organizational skills and prioritization
- Proactivity and ownership
- Teamwork and collaboration

Additional recurring skills:
- Stress tolerance and flexibility
- Attention to detail and accuracy
- Discretion and integrity
- Intercultural competence and empathy

**Insight:**  
Soft skills are as critical as hard skills. Employers emphasize communication, initiative, and resilience.

---

## Publication Dynamics
- Average: **5–8 new vacancies per day**
- Stable publication flow with no strong seasonal spikes

**Insight:**  
The labor market for Office Manager roles is stable and consistently active.

---

## Key Conclusions
1. Strong focus on junior and mid-level roles indicates low entry barriers but high competition.
2. Salaries are stable but lower compared to IT or BI roles.
3. Vacancy locations align with major business and economic centers.
4. Required skill set combines administration, accounting, HR, event management, and IT support.
5. The role is highly multifunctional, which limits salary growth.
6. Career growth to senior levels requires management, negotiation, and intercultural skills.

---

## Project Purpose
This dashboard supports strategic decision-making for educational institutions evaluating the feasibility of launching a new Office Manager training program.

---

## Author
Polina Nechaeva
