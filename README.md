<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/signature-dark.svg">
  <img src="assets/signature-light.svg" width="100%" alt="Salaheddine Feqqoussi. Maths and Physics in 2022, EHTP Casablanca in 2024, Centrale Lille in 2026, next: an apprenticeship in September 2027">
</picture>

# I turn data into decisions.

**Engineering student at École Centrale de Lille, focused on data science and machine learning.**<br>
Looking for an **apprenticeship (alternance) from September 2027**.

[**LinkedIn**](https://www.linkedin.com/in/salaheddine-feqqoussi-6a25402a9)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/vlille-dark.svg">
  <img src="assets/vlille-light.svg" width="100%" alt="Actual and predicted hourly bike departures at 10 stations, 19 to 23 April 2025">
</picture>

### V'Lille: how many bikes will leave this station in the next hour?

Hourly demand forecasting for Lille's bike-share network, from 200,000 real trips and weather data. On days the model had never seen, it is off by 2.4 trips per station and hour on average, against 2.8 for a weekly baseline: **14% less error**. One day with almost no recorded trips is left out. The data covers three weeks, so this is a first result.

[**See the code**](https://github.com/Salah-fq/smart-mobility-ai-vlille) · Python, pandas, scikit-learn, SQLite, Streamlit

<br>

### SupplyMind: how much could we sell over the next 28 days?

Daily sales forecasts for 50 food products in one Walmart store, each with a low and a high bound. On eight weeks kept out of model selection, the forecast error is **8% lower** than a seasonal baseline, and **88.6% of actual sales stay at or below the high bound**, for a target of 90%. The central forecast still runs about 13% too low.

I then tested whether these forecasts lead to better orders, in a stock simulation with assumed costs and delivery times. So far they do not: a simple rule based on past sales does as well, and optimising a tight budget brings no proven gain, mostly because every product has the same assumed margin. Next step: one final test on 28 days never used so far.

[**See the code**](https://github.com/Salah-fq/SupplyMind) · Python, pandas, LightGBM, Parquet, pytest

<br>

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fraud-dark.svg">
  <img src="assets/fraud-light.svg" width="100%" alt="Fraud rate by hour of day, highest at hour 7 with 10.6 percent">
</picture>

**Payment fraud detection**<br>
590,540 transactions explored, 3.5% of them fraud. A tuned Random Forest, trained and tested on a 50,000-row sample, catches 67% of fraud, and one alert in three is real fraud (AUPRC 0.60). Team of two.

Python, scikit-learn, SQL
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chargeguard-dark.svg">
  <img src="assets/chargeguard-light.svg" width="100%" alt="Charger messages go to detection, then an audited decision, then a dashboard">
</picture>

**ChargeGuard AI**<br>
Spots suspicious commands sent to electric vehicle chargers. Lab prototype on simulated chargers, with anomaly models benchmarked offline. Private code, demo on request.

Python, FastAPI, PostgreSQL, React, Docker
</td>
</tr>
</table>

<br>

### En français

Élève ingénieur à l'École Centrale de Lille, en double diplôme avec l'École Hassania des Travaux Publics (génie informatique). Je cherche une **alternance en data science, IA ou machine learning à partir de septembre 2027**. Je suis aussi disponible pour un stage de 8 semaines entre fin juin et fin août 2027.
