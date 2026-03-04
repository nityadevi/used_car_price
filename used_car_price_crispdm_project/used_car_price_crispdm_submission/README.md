- What Drives the Price of a Used Car? (CRISP-DM)

- Summary (for Used Car Dealers)
Using a dataset of ~426K used-car listings, we analyzed which factors are associated with higher or lower vehicle prices.  
We built several regression models (baseline, linear, ridge, lasso, and random forest) with cross-validation and grid-search tuning.

- Key Findings (high-level)
  * Age and mileage are the strongest drivers of price *: newer vehicles and lower-odometer vehicles tend to be priced higher.
  * Title status and condition matter * : listings with clean titles and better condition tend to carry higher prices.
  * Vehicle type and manufacturer influence value retention *: certain types (e.g., trucks/SUVs in many markets)
    and certain manufacturers tend to command higher median prices, even after accounting for age/mileage.

> Exact rankings and quantified impacts are shown in the notebook via coefficient interpretation (Ridge/Lasso) and model evaluation.

- Recommendations
1. Inventory: Favor vehicles with lower mileage-per-year and strong condition/title status, especially in higher-value segments identified in the notebook.
2. Pricing: Anchor pricing on age and odometer, then adjust using manufacturer/type/condition and regional market context.
3. Process: Re-train the model periodically as market preferences change and inventory shifts.

- Notebook
- [`notebooks/11_1_used_car_price_crispdm.ipynb`](notebooks/11_1_used_car_price_crispdm.ipynb)

- Data
- `data/vehicles.csv` (provided for the assignment)

- How to Run
Open the notebook in Jupyter and make sure to run all cells top-to-bottom:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```
