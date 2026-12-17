# RFM Customer Segmentation and Market Basket Analysis: KNIME, Tableau and Python retail analytics

**A marketing and retail analytics project in two parts. Part 1 segments an automobile-parts company's customers with RFM (recency, frequency, monetary) scoring to find best, loyal, at-risk and lost customers. Part 2 runs market basket analysis (Apriori: support, confidence, lift) on 20,641 grocery transactions to find product bundles. Built with KNIME workflows, Tableau dashboards and Python EDA.**

🔗 **Live dashboards:** [RFM segmentation (Tableau)](https://public.tableau.com/app/profile/deepti.agrawal2022/viz/MRAMIL-1deepti/Story1?publish=yes) · [Market basket analysis (Tableau)](https://public.tableau.com/app/profile/deepti.agrawal2022/viz/MRAMIL-2DEEPTI/Story1?publish=yes)

---

## What this project does

| Part | Data | Tools | Output |
|---|---|---|---|
| 1. RFM segmentation | `Sales_Data.xlsx`: 2,747 order lines × 19 columns (customer, product line, price, quantity, deal size, country, order date) | Python EDA (`MRA MIL1_DEEPTI.ipynb`), KNIME RFM workflow (`MRA_MIL1_KNIME_project_Deepti.knwf`), Tableau | `Sales_Data_RFM_1.xlsx` with RFM scores and segments, sales-trend and segment dashboards |
| 2. Market basket analysis | `dataset_group.csv`: 20,641 grocery transaction lines (date, order ID, product) | Python EDA (`MRA MIL-2 Deepti.ipynb`), KNIME association rules (`Deepti_MRA_MIL-2.knwf`), Tableau | Association rules ranked by lift and confidence |

Presentations for both parts are in the `.pptx` files.

## Workflow

```mermaid
flowchart LR
    subgraph P1["Part 1 · RFM"]
        S[Sales_Data.xlsx] --> E1["EDA (Python)"] --> K1["KNIME<br/>Recency · Frequency · Monetary<br/>scores → segments"] --> T1["Tableau<br/>trends + segments"]
    end
    subgraph P2["Part 2 · Market basket"]
        G[dataset_group.csv] --> E2["EDA (Python)<br/>drop 'none' products"] --> K2["KNIME<br/>Apriori rules"] --> R["Support · confidence · lift"] --> T2["Tableau"]
    end
```

## Prerequisites

- Python 3.9+ and Jupyter with `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `openpyxl` (for the EDA notebooks)
- [KNIME Analytics Platform](https://www.knime.com/downloads) (free) to open the `.knwf` workflows
- Tableau Public (free) only if you want to rebuild the dashboards; the live ones are linked above

## Setup and run

```bash
git clone https://github.com/deept-agl/Marketing_and_Retail_Analytics_Project.git
cd Marketing_and_Retail_Analytics_Project
pip install pandas numpy scipy matplotlib seaborn openpyxl jupyter
jupyter notebook
```

1. **Python EDA:** open `MRA MIL1_DEEPTI.ipynb` and `MRA MIL-2 Deepti.ipynb` and run all cells. `MRA MIL1_DEEPTI.ipynb` reads **`Sales_Data (1).xlsx`**; rename `Sales_Data.xlsx` or edit the path.
2. **KNIME:** File > Import KNIME Workflow, pick each `.knwf`, point the reader nodes at the data files in this folder, and execute.
3. **Tableau:** open the live dashboards, or connect Tableau to `Sales_Data_RFM_1.xlsx` and `dataset_group.csv`.

## Results

**RFM segmentation**
- Best customers: Euro Shopping Channel and Anna's Decorations (high on all three scores).
- Lost customers: for example Auto-Moto Classics Inc.
- Madrid is the top city by sales, and Classic Cars is the top product line.

**Market basket analysis.** Strong rules for bundles and shelf placement:
- poultry + dinner rolls
- eggs + soda
- poultry + yoghurt + milk + cheese
- sandwich bags + tortillas
- detergent + mixes

**What to do with it:** bundle offers from the strongest rules, win-back offers for at-risk and lost customers, and loyalty perks for the best segment.

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError: Sales_Data (1).xlsx` | Rename `Sales_Data.xlsx` or change the path in the notebook. |
| KNIME says nodes are missing | Install the extensions KNIME suggests when opening the workflow. |
| KNIME can't find the data | Reconfigure the Excel / CSV Reader nodes to the files in your clone. |

## What you'll learn

- RFM scoring and turning scores into actionable segments
- Market basket analysis with support, confidence and lift
- No-code analytics in KNIME and storytelling dashboards in Tableau
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
