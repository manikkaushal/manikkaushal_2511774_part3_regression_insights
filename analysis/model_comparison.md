# Analytical Framework & Model Comparison Report

We ran three distinct ordinary least squares (OLS) linear models to isolate how specific business decisions correlate with revenue performance across our store network.

### Model Performance Matrix

| Core Metric Evaluated | Model 1: Marketing Focus | Model 2: Traffic Focus | Model 3: Integrated Operational Framework |
| **Model Classification Identifier** | Simple Linear Regression Structure A | Simple Linear Regression Structure B | Comprehensive Multiple Linear Regression |
| **Variables Integrated** | **Dependent:** monthly_sales<br>**Independent:** marketing_spend | **Dependent:** monthly_sales<br>**Independent:** footfall | **Dependent:** monthly_sales<br>**Independent:** marketing_spend, footfall, inventory_availability_pct, plus 3 Categorical Format Dummies |
| **R-Squared Explanatory Power** | $0.1672$ ($16.72\%$) | $0.7363$ ($73.63\%$) | $0.8199$ ($81.99\%$) |
| **Statistically Significant Metrics Identified** | marketing_spend ($p < 0.01$, highly predictive in isolation). | footfall ($p < 0.01$, extremely dominant singular tracking driver). | marketing_spend, footfall, inventory_availability_pct, High Street Dummy, and Residential Dummy ($p < 0.05$). |
| **Variables Lacking Statistical Significance** | None included. | None included. | store_type_Mall Dummy ($p = 0.2510$, indicating low statistical reliability). |
| **Strategic Business Utility** | **Low.** Confirms that marketing has an overall positive link to revenue, but leaves too much variance unexplained to guide major investment shifts. | **Moderate to High.** Clearly highlights consumer traffic volume as a critical driver of branch revenue. | **Very High.** Provides leadership with an operational view showing how traffic, product availability, and store formats interact. |
| **Analytical Constraints & Blindspots** | Completely omits operational factors like stock shortages or format differences, leading to an overestimation of direct marketing returns. | Assumes branches can fulfill every customer request, ignoring the revenue impact of shelf stockouts. | The Mall dummy variable is statistically weak, meaning the model cannot reliably distinguish Mall performance from Airport baselines. |

### Comparative Summary & Review
Model 3 is the most effective choice for strategic planning. Moving from Model 2 to Model 3 explains an additional $8.36\%$ of network sales variation. This improvement shows that tracking inventory availability and location characteristics provides a more accurate view of performance drivers, helping leadership avoid over-indexing on any single operational metric.
