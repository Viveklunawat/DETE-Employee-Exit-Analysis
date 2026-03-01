# 🏫 DETE Employee Exit Analysis

An end-to-end HR analytics project analysing employee exit patterns across the Department of Education, Training and Employment (DETE). The project combines Python-based data processing, interactive Power BI dashboards, and a presentation-ready insights deck.

---

## 📁 Project Structure

```
├── DETE_Exit_Analysis.ipynb    # Jupyter Notebook — data cleaning, transformation & analysis
├── DETE_Exit_Analysis.pbix     # Interactive Power BI dashboard
├── DETE_Exit_Analysis.pptx     # Executive summary presentation
└── README.md
```

---

## 📊 Dataset Overview

| Metric | Value |
|--------|-------|
| Total Exits | 798 |
| Resignations | 399 (50%) |
| Retirements | 399 (50%) |
| Female Exits | 71.8% |
| Male Exits | 28.2% |

**Top roles affected:** Teachers (40%+), Teacher Aides (16%), Public Servants (15%)  
**Regions covered:** Metropolitan, Central Office, South East + others

---

## 🔍 Key Findings

### Exit Trends
- Resignations rose steadily from **2016 to 2022**, then began to decline.
- Retirements contributed to the early surge; both metrics now show a **downward trend**.
- The 60+ age group accounts for the majority of retirements.

### Workplace Satisfaction (1–5 Scale)
**Critical Issues (Score < 2.5)**
- Principals: Work-life balance & career aspirations (2.2)
- Cleaners: Opportunity for promotion (2.0)
- School Officers & Technical Officers: Promotion pathways (~2.1)
- Business units most affected: Policy/Research, Pacific Pines, HR, Corporate Strategy

**Core themes:** Lack of promotion opportunities and career development are the most prevalent drivers of dissatisfaction.

### Gender Deep Dive
| Group | Primary Exit Drivers |
|-------|---------------------|
| **Female** | Work-life balance, maternity/family responsibilities, private sector migration |
| **Male** | Workplace culture, low staff morale, lack of recognition, peer support gaps |

Female exits are driven by **flexibility and family** pressures; male exits are driven by **workplace culture and career stagnation** — requiring distinct intervention strategies.

### Age-Group Patterns
- **21–30:** High mobility; seeking better pay, work-life balance, and career development
- **31–40 (Female):** Peak family formation — cannot balance teaching workload with family demands *(Critical)*
- **41–50 (Male):** Workplace culture crisis — interpersonal conflict, low morale, no recognition after 15–20 years of service
- **51–60:** Premature loss of senior leadership (Principals/Deputies) due to burnout and unsustainable workloads

---

## 💡 Recommendations

### Priority 1 — Immediate Action
1. **Work-Life Balance Initiative** — flexible arrangements, reduced teacher contact hours, workload caps
2. **Competitive Compensation Review** — benchmark against private sector; target ~10% salary adjustment for high-risk roles
3. **Principal Support Program** — additional admin support, assistant principal roles, stress management resources

### Priority 2 — Short-Term
4. **Gender-Specific Interventions** — enhanced maternity/family leave (female); peer mentoring programs (male)
5. **Career Development Pathways** — clear promotion criteria, professional development funding, leadership training
6. **Staff Morale Campaign** — recognition programs and team-building initiatives

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python (Jupyter Notebook)** | Data cleaning, EDA, statistical analysis |
| **Power BI** | Interactive dashboard & visualisations |
| **PowerPoint** | Executive presentation of findings |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run the Notebook
```bash
jupyter notebook DETE_Exit_Analysis.ipynb
```

Open the notebook in your browser and run all cells sequentially. The notebook walks through data cleaning, exploratory analysis, and generates the summary statistics used in the Power BI dashboard.

### View the Dashboard
Open `DETE_Exit_Analysis.pbix` in **Power BI Desktop** to explore the interactive visualisations.

---

## 📌 Notes

- Satisfaction scores are on a **1–5 scale** (lower = more dissatisfied).
- Scores below **2.5** are flagged as critical issues requiring immediate intervention.
- Scores between **2.6–3.5** are flagged as moderate issues to monitor.

---

## 📄 License

This project is for educational and analytical purposes. Data sourced from DETE exit surveys.
