##FAOSTAT SDG Indicators – Data Audit for East Africa

**What this project is about**
I took FAOSTAT SDG data for eight East African countries – Burundi, DRC, Kenya, Rwanda, Somalia, South Sudan, Uganda, Tanzania – from 2016 to 2024. I wanted to know: can I trust this data? Before using it for any policy or forecast, I checked what's missing, who collected it, and what decisions are actually safe to make.

**What I have found**
Three things stood out from the coverage heatmap:

1. Forest area (15.1.1) and agriculture value added share of GDP have great coverage – almost every country reports every year. Those are safe to use.
2. Income and productivity indicators for food producers (2.3.1, 2.3.2) are a mess. Less than 20% of the data exists. You cannot use them for anything serious across countries.
3. Somalia's water stress numbers are constant (24.4) for every single year. That's not real – it's imputed or copied. Do not include Somalia in any water stress comparison without finding better data.

**What decisions this data can and cannot support**
Safe to use: forest area trends, agriculture share of GDP. You can compare countries and see changes over time.

Use with caution: agriculture government spending. Somalia and South Sudan have gaps – show the missing years clearly.
Don't use: any 2.3.x indicator, sectoral water stress breakdowns, or any average that includes Somalia's water stress.

**How to run this notebook**
Clone the repo, install requirements pandas , matplotlib, `seaborn`, openpyxl, and run the Jupyter notebook. The heatmap saves automatically.

**Data source**
FAOSTAT (Food and Agriculture Organization of the UN) – SDG Indicators dataset. Downloaded May 2026.

**About me**
I'm Kamal Mohamed, a decision‑focused ML and forecasting analyst building a portfolio in policy and development.
