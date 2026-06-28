# Technical Equation Specifications & Coding Interpretations

## Dummy Variable Formulation Details
To include qualitative categories within our regression workflows, we transformed the store_type variable. The dataset records four specific store types: Airport, High Street, Mall, and Residential.

We established three distinct dummy tracking columns using basic Excel conditional IF statements:
* store_type_High_Street = =IF(D4="High Street", 1, 0)
* store_type_Mall = =IF(D4="Mall", 1, 0)
* store_type_Residential = =IF(D4="Residential", 1, 0)

### Reference Baseline Category Definition
The **Airport** store layout served as our omitted baseline reference profile. When an evaluated branch is located at an Airport, all three custom dummy parameters naturally fall to zero ($0$). The baseline performance is captured directly by the model's constant intercept. This design avoids the dummy variable trap, a mathematical conflict where adding every category creates redundant columns that prevent the regression from solving correctly.

---

## Formal Model Equations

### 1. Simple Linear Regression Models
* **Model 1: Isolated Marketing Spend Focus**
  $$	ext{Predicted Monthly Sales} = 560,777.35 + 2.1296 	imes (	ext{marketing\_spend})$$
* **Model 2: Isolated Footfall Volume Focus**
  $$	ext{Predicted Monthly Sales} = 446,410.58 + 35.6780 	imes (	ext{footfall})$$

### 2. Integrated Multiple Linear Regression Model (Model 3)
$$	ext{Predicted Monthly Sales} = 146,249.80 + 1.1767 	imes (	ext{marketing\_spend}) + 33.6836 	imes (	ext{footfall}) + 3,062.9340 	imes (	ext{inventory\_availability\_pct}) - 22,957.90 	imes (	ext{High\_Street\_Dummy}) - 11,306.63 	imes (	ext{Mall\_Dummy}) - 39,654.57 	imes (	ext{Residential\_Dummy})$$

---

## Core Statistical Analysis & Business Interpretations
* **Model Constant (Intercept = \$146,249.80):** Represents the theoretical sales level if independent metrics like footfall, marketing spend, and inventory percentages dropped to zero for a baseline Airport store. *Student Analytical Note:* Realistically, a retail storefront cannot generate \$146k in sales with zero inventory and zero visitors. This baseline constant is a mathematical anchor for our linear model, rather than an expected real-world scenario.
* **Marketing Spend Variable Impact (\$1.1767):** Shows that for every additional \$1.00 added to marketing budgets, monthly revenue expands by roughly \$1.18, assuming other operational variables remain fixed. This return is lower than the single-variable estimate of \$2.13 because the simple model incorrectly credited marketing for sales driven by customer footfall.
* **Footfall Volume Impact (\$33.6836):** Highly significant driver ($p pprox 0.000$). Each additional visitor is associated with an extra \$33.68 in monthly revenue, holding all other operational variables constant.
* **Inventory Availability Metric Impact (\$3,062.9340):** Shows that each $1\%$ improvement in a store's product availability on floor shelves yields an extra \$3,062.93 in monthly revenue. For example, lifting a store's shelf stock levels from a $80\%$ baseline up to $90\%$ generates an estimated monthly gain of **\$30,629**.
* **High Street Format Adjustment (-\$22,957.90):** Indicates that when evaluating a High Street branch, it generates \$22,957.90 less in monthly revenue compared to an Airport branch with the same footfall, marketing spend, and inventory metrics.
* **Mall Format Adjustment (-\$11,306.63 - Statistically Weak Category):** This coefficient carries an elevated P-value of **0.25103**, which misses standard significance thresholds ($p < 0.05$). This indicates that the estimated \$11,306 deficit is not statistically reliable. We lack sufficient evidence to conclude that Mall branch performance differs fundamentally from an Airport branch once operational variables are accounted for.
* **Residential Format Adjustment (-\$39,654.57):** Highly significant location indicator ($p < 0.01$). Residential branches experience a structural deficit of \$39,654.57 compared to equivalent Airport baseline spaces.

---

## Final Analytical Model Choice Summary
Model 3 was selected as our primary analytical framework. Its strong $R^2$ value ($81.99\%$) provides leadership with a more accurate predictive tool than single-variable alternatives, helping to prevent resource allocation errors based on incomplete metrics.
