Here is the finalized `README.md` updated to reflect that the raw data is already included in the repository, and I have strictly ensured there are no long dashes anywhere in the text.

---

# Credit Risk Analysis & Portfolio EDA

## 📌 Project Overview

This project analyzes the historical performance of funded loans to identify the primary drivers of borrower default. Using the Lending Club dataset, the analysis focuses on financial health indicators, loan characteristics, and demographic data to segment borrowers by risk.

The objective is to provide actionable insights for portfolio managers to tighten underwriting standards and mitigate future exposure to high-risk applicants.

## 🛠️ Tech Stack & Tools

* **Language:** Python 3.x
* **Libraries:** Pandas, NumPy (Data Wrangling), Matplotlib, Seaborn (Visualization)
* **Environment:** Jupyter Notebooks, VS Code
* **Architecture:** Cookiecutter Data Science directory structure

## 📂 Repository Structure

```text
credit-risk-portfolio/
│
├── data/
│   ├── processed/              # Cleaned data ready for reporting/dashboarding
│   └── raw/                    # Raw Lending Club dataset (included in repo)
├── notebooks/
│   ├── 01_exploratory_data_analysis.ipynb
│   └── 02_risk_visualizations_and_insights.ipynb
├── requirements.txt            # Project dependencies
└── README.md                   # Project documentation

```

## 📊 Key Insights & Business Value

1. **Portfolio Baseline:** Establishing the overall average default rate created a benchmark to evaluate specific borrower segments. Segments exceeding this baseline represent a higher risk to the portfolio.
2. **Risk by Loan Grade:** Lending Club's internal grading system is highly effective, with default rates steadily climbing from Grade A to G. However, the highest *volume* of defaults originates from the middle grades (B, C, and D) due to the sheer number of loans issued in those tiers.
3. **Financial Health Drivers:** A high Debt-to-Income (DTI) ratio is a much stronger warning sign than a low annual income. Borrowers who are highly leveraged pose the most significant risk, regardless of their total earnings.
4. **Loan Purpose Profiling:** "Small Business" loans carry the highest risk of default by a noticeable margin. Meanwhile, the highest volume categories, Debt Consolidation and Credit Card refinancing, hover right around the average portfolio baseline.
5. **Feature Correlation:** The multicollinearity check confirmed that `loan_amount` and `installment` are almost perfectly correlated, which is a necessary consideration before moving into predictive modeling. Furthermore, higher interest rates strongly correlate with higher default rates.

## 🚀 How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/bighdealbro/credit-risk-portfolio.git
cd credit-risk-portfolio

```

**2. Set up the virtual environment**

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows use: .venv\Scripts\activate

```

**3. Install dependencies**

```bash
pip install -r requirements.txt

```

**4. Run the notebooks**
The raw dataset is already included in the `data/raw/` directory. Execute the Jupyter notebooks sequentially to clean the data and generate the visualizations.

## ✍️ Author

**Bighnesh Prasanna Rath**

* [LinkedIn](https://www.linkedin.com/in/bighnesh-rath-57a62032a/)
* [GitHub](https://www.google.com/search?q=https://github.com/bighdealbro)