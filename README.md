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
  <img src="assets/vlille-light.svg" width="100%" alt="Actual and predicted hourly bike departures for the whole network, 9 to 15 November 2026">
</picture>

### V'Lille: how many bikes will leave each station in the next hour?

Hourly demand forecasts for Lille's bike-share network, learned from 5.3 million public trips, weather and holidays. On a final 90-day test across 267 stations, the model made **24% less error than reusing last week's figures**, and 16% less than a four-week average. Retrained month by month, it beat both in all 12 months tested. The chart shows the last week of the 90-day test.

Trips are published about six weeks late, so this is a test on the past. To forecast live, I now record every station every ten minutes. Simple one-hour forecasts are already scored in public, and a model will follow once there is enough data.

[**Live map**](https://salah-fq.github.io/smart-mobility-ai-vlille/) · [**Scoreboard**](https://salah-fq.github.io/smart-mobility-ai-vlille/scores.html) · [**See the code**](https://github.com/Salah-fq/smart-mobility-ai-vlille) · Python, pandas, scikit-learn, GitHub Actions

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/supplymind-dark.svg">
  <img src="assets/supplymind-light.svg" width="100%" alt="Daily sales and forecast range of the best-selling product over two 28-day tests, 28 March to 22 May 2016. Sales passed the high bound on 8 days of 56">
</picture>

### SupplyMind: how much could we sell over the next 28 days?

Daily sales forecasts for 50 food products in one Walmart store, each with a low and a high bound. I froze every choice before each of two 28-day tests. **The high bound covered 92.5%, then 88.9% of actual sales**, for a target of 90%, against 81% and 83% for a simple baseline. The central forecast matched its baseline in the first test and had 7% less error in the second, where it still ran 12% too low. The chart shows the best-selling of the 50 products, where sales stayed under the high bound on 48 of 56 days.

I also tested whether these forecasts lead to better orders, in a stock simulation with assumed costs and delivery times: no proven gain over a simple rule based on past sales.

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
