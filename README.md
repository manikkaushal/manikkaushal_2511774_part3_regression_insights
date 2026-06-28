

## 1. Business Problem Summary
Our executive leadership team wants to understand what specific variables influence monthly sales across our retail chain locations. They are planning future business actions such as raising marketing spend, improving supply chains to avoid stockouts, modifying our discounting strategies, re-allocating physical on-site staff, or shifting strategic investments into specific geographic regions or storefront formats. Our mandate as business analysts is to execute a regression modeling framework to identify which operational variables hold the strongest linear associations with monthly revenue and summarize a supported operational layout.

## 2. Dataset Description & Structural Exploration
The working dataset from business_regression_data.xlsx captures 320 records representing distinct operational monthly intervals for diverse branch locations.
* **Dependent Target Variable (DV):**
  * monthly_sales ($): Represents total revenue achieved by a branch during the studied monthly period.
* **Potential Predictor Variables (IVs):**
  * **Numerical/Continuous Matrix:** marketing_spend ($), footfall (visitor count), avg_discount_pct (decimal metric), staff_count (personnel density), inventory_availability_pct (product stock level ratio), competitor_distance_km (geographic proximity metric), and customer_rating (1-5 scoring scale).
  * **Categorical Formats:** region (East, West, North, South) and store_type (Airport, High Street, Mall, Residential).
* **Variables Requiring Attention or Clean-up:**
  * competitor_distance_km: Contains 6 null blank values.
  * customer_rating: Contains 8 null blank values.
  * *Student Assessment Note:* Because our primary assigned modeling frameworks did not integrate competitor proximities or user satisfaction rankings, we bypassed replacing these values with averages or running drop procedures. They sit unchanged in our spreadsheets, which is fine since they do not intersect our active regression spaces!
* **Variables Not Beneficial for Regression Use:**
  * store_id: A simple text string used to name individual physical entities. Running linear coefficients over IDs lacks standard mathematical meaning.
  * month: Set as individual date tracking tags. Converting time strings cleanly is overly complicated for standard basic regressions, so we omitted it.
  * monthly_profit ($): This constitutes a secondary outcome metric. Because profit is calculated dynamically from sales revenue, adding it as an independent factor would cause structural feedback errors and logical redundancy (multicollinearity).

## 3. Regression Approach
Our study utilized the standard ordinary least squares (OLS) regression processing methodology using Excel's integrated Data Analysis Toolpak formulas. We created two isolated, single-variable baseline benchmarks (Simple Regressions) to evaluate individual variable predictive power before constructing an expanded, comprehensive integrated model (Multiple Linear Regression) to resolve shared variance and establish a clearer business picture.

## 4. Dummy Variable Approach
To process the text strings of the categorical feature store_type, we performed dummy encoding transformations by building distinct binary flag matrices for three of the four subcategories: store_type_High_Street, store_type_Mall, and store_type_Residential. The **Airport** branch structure was fully withheld from active structural inclusion to operate as our fixed baseline reference indicator. This structural design prevents complete column dependency conflicts, which can produce mathematical errors in regression models.

## 5. Model Comparison Summary
* **Model 1 (Marketing Focus):** $R^2 = 0.1672$ ($16.72\%$). Reveals that marketing spend has a statistically significant positive effect when analyzed in isolation, but leaves over $83\%$ of sales fluctuations completely unexplained.
* **Model 2 (Footfall Traffic Focus):** $R^2 = 0.7363$ ($73.63\%$). Suggests that customer footfall volume is a highly descriptive predictor on its own, accounting for nearly three-quarters of recorded sales shifts.
* **Model 3 (Integrated Multi-Variable Operational Model):** $R^2 = 0.8199$ ($81.99\%$). Our highest-performing framework, incorporating shared variables across footfall, marketing levels, shell inventory, and layout format indicators.

## 6. Final Model Selected & Structural Reasoning
We officially designated **Model 3 (Multiple Linear Regression)** as the core model for leadership guidance. Moving beyond individual variables improves our overall predictive accuracy, raising our explanatory power from $73.6\%$ to nearly $82.0\%$. This structure prevents leadership from overestimating single variables by acknowledging that consumer traffic, product stock levels, and store formats act together to influence financial performance.

## 7. Strategic Business Recommendation Summary
* **Prioritize Operational Stock and Traffic Conversion Over Broad Marketing Expansion:** The return on broad marketing spend drops notably when modeled alongside real-world branch footfall. Leadership should direct immediate capital investments into maximizing supply chain accuracy (inventory_availability_pct) to eliminate stockouts on floor shelves, while using local promotions to support existing high-traffic regions.
* **Incorporate Location Format Penalties into Corporate Target Frameworks:** Standard storefront locations face structural performance penalties when evaluated alongside high-traffic Airport travel spaces. Branch performance goals must be adjusted to account for these format realities.

## 8. Analytical Assumptions & Critical Model Limitations
* **Linearity Constraints:** We assumed relationships match straight-line linear paths. If key factors like marketing spend hit plateaus or experience diminishing returns at high scales, our constant coefficients will miscalculate those changes.
* **Omitted Operational Metrics:** As shown by our largest modeling residuals, certain branches deviate from our predictions by up to \$158,000. These gaps indicate that critical real-world elements—such as regional management capability, localized weather events, or nearby competitive changes—remain uncaptured by our current mathematical models.
* **Association vs. Proven Causation:** Linear relationships show mathematical associations, but do not automatically prove direct physical causation.
