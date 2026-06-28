# Model Error & Residual Analysis Report

Residual values are calculated by subtracting the model's predicted sales from actual reported revenues ($	ext{Residual} = 	ext{Actual Sales} - 	ext{Predicted Sales}$). Examining our largest modeling errors helps identify external performance drivers not captured by our quantitative variables.

---

## Top 5 Largest Positive Model Residuals (Under-Prediction Gaps)
These locations generated substantially higher revenue than their traffic, marketing levels, and inventory percentages suggested.

1. **Record 290 (Store Identifier: STR-1073 | Month: 03 | East Region | Residential Format):**
   * *Actual Revenue:* \$813,316.71 | *Model Prediction:* \$707,767.97 | **Model Under-Prediction Error:** **+\$105,548.74**
2. **Record 117 (Store Identifier: STR-1030 | Month: 02 | West Region | Residential Format):**
   * *Actual Revenue:* \$820,519.04 | *Model Prediction:* \$715,770.95 | **Model Under-Prediction Error:** **+\$104,748.09**
3. **Record 111 (Store Identifier: STR-1028 | Month: 04 | East Region | Mall Format):**
   * *Actual Revenue:* \$713,611.16 | *Model Prediction:* \$614,751.11 | **Model Under-Prediction Error:** **+\$98,860.05**
4. **Record 124 (Store Identifier: STR-1032 | Month: 01 | South Region | High Street Format):**
   * *Actual Revenue:* \$914,544.17 | *Model Prediction:* \$815,726.57 | **Model Under-Prediction Error:** **+\$98,817.60**
5. **Record 199 (Store Identifier: STR-1050 | Month: 04 | North Region | Residential Format):**
   * *Actual Revenue:* \$735,786.64 | *Model Prediction:* \$642,285.15 | **Model Under-Prediction Error:** **+\$93,501.49**

---

## Top 5 Largest Negative Model Residuals (Over-Prediction Gaps)
These branches underperformed expectations, falling short of predictions based on their traffic and operational metrics.

1. **Record 66 (Store Identifier: STR-1017 | Month: 03 | West Region | High Street Format):**
   * *Actual Revenue:* \$685,379.08 | *Model Prediction:* \$844,194.64 | **Model Over-Prediction Error:** **-\$158,815.56**
2. **Record 89 (Store Identifier: STR-1023 | Month: 02 | South Region | Mall Format):**
   * *Actual Revenue:* \$627,171.90 | *Model Prediction:* \$749,860.67 | **Model Over-Prediction Error:** **-\$122,688.77**
3. **Record 44 (Store Identifier: STR-1012 | Month: 01 | West Region | Residential Format):**
   * *Actual Revenue:* \$595,467.60 | *Model Prediction:* \$713,439.74 | **Model Over-Prediction Error:** **-\$117,972.14**
4. **Record 25 (Store Identifier: STR-1007 | Month: 02 | West Region | Mall Format):**
   * *Actual Revenue:* \$800,451.94 | *Model Prediction:* \$902,543.28 | **Model Over-Prediction Error:** **-\$102,091.34**
5. **Record 32 (Store Identifier: STR-1009 | Month: 01 | North Region | Residential Format):**
   * *Actual Revenue:* \$641,865.03 | *Model Prediction:* \$743,585.50 | **Model Over-Prediction Error:** **-\$101,720.47**

---

## Business Meaning of Residual Variations & Format Vulnerabilities
* **Explaining Under-Prediction Anomalies (+ Residuals):** Branches like STR-1073 and STR-1030 beat their statistical targets by over \$100k. Because the model is blind to qualitative factors, these positive spikes likely indicate exceptional local management, effective in-store merchandising, specific regional events, or a competitor branch closing nearby.
* **Explaining Over-Prediction Anomalies (- Residuals):** Branch STR-1017 underperformed its prediction by nearly \$159k despite strong traffic and marketing support. This gap suggests local operational issues, such as construction blocking storefront access, negative local reviews, or stocking errors with slow-moving inventory.
* **Format Predictability Patterns:** Residential and Mall formats appear frequently among our largest prediction errors. This indicates that neighborhood and center-based store performance can be highly volatile, influenced by external local conditions that broad operational metrics do not fully capture.
