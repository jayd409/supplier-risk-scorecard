# Supplier Risk Scorecard

A supply chain is only as strong as its weakest supplier. This scorecard rates every supplier on delivery, quality and cost risk, so a procurement team knows where to diversify and who to watch.

**Live case study:** https://jayd409.github.io/projects/supplier-risk-scorecard/

## Business question
Which suppliers pose the most operational risk, and where should sourcing be diversified?

## Approach
- Scores each supplier on delivery, quality, financial health, concentration, lead time and incidents.
- Combines them into a weighted 0-100 risk score and Low / Medium / High tiers.
- Uses SQL to summarise risk and spend by tier, category and country.

## Key results
- 150 suppliers and $219.0M annual spend; 29 are High risk.
- Raw Materials (60.56) and Textiles (60.53) have the highest average risk; Automotive the lowest (33.90).
- Highest-risk supplier: Guangzhou Materials #143 (risk score 87.6).

## Data
Supplier names are fictional (city plus category). Simulated with a fixed random seed, so every run produces identical results.

## How to run
Requires Python 3.9 or newer.

```bash
git clone https://github.com/jayd409/supplier-risk-scorecard.git
cd supplier-risk-scorecard
pip install -r requirements.txt
python main.py
```

Then open `outputs/supplier_dashboard.html` in a browser.

## Outputs
- `outputs/supplier_dashboard.html`
- `outputs/data.db` (SQLite database)

## Project structure
```
.gitignore
main.py
requirements.txt
src/analysis.py
src/database.py
src/scorer.py
src/supplier_analysis.py
src/supplier_charts.py
src/supplier_data.py
src/utils.py
```

## Tech stack
Python, pandas, NumPy, SQLite, Matplotlib, Seaborn

## Author
Jay Desai · [desai.p.jay@gmail.com](mailto:desai.p.jay@gmail.com) · [Portfolio](https://jayd409.github.io) · [GitHub](https://github.com/jayd409)
