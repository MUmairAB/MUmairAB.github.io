---
order: 8
title: "Predicting component failures in Scania trucks"
short_title: "Predictive maintenance"
area: Machine learning
when: "Mar 2026"
summary: "Predicts which trucks are at risk of a component failure, from real sensor data. XGBoost reached a ROC-AUC of 0.734, against 0.651 for the best LSTM."
lead: "Predicts which heavy-duty trucks are at risk of a component failure, from real sensor data of a Scania fleet, and shows which measurements led to each prediction."
facts:
  Data: "SCANIA Component X, tested on 5,045 trucks"
  Features: "1,770 from sensors and truck details, 647 kept"
  Models: "Logistic Regression, Random Forest, XGBoost, two LSTMs"
  Explained with: "SHAP"
links:
  Code: https://github.com/MUmairAB/Predictive-Maintenance-in-Heavy-Duty-Scania-Trucks-An-Interpretable-ML-Approach
  Report (PDF): https://github.com/MUmairAB/Predictive-Maintenance-in-Heavy-Duty-Scania-Trucks-An-Interpretable-ML-Approach/blob/main/Research%20Paper.pdf
figure:
  src: /images/projects/scania-roc.webp
  width: 1300
  height: 970
  alt: "ROC curves of Logistic Regression, Random Forest and XGBoost. XGBoost has the largest area, 0.734."
  caption: "ROC curves of the three classical models on the test trucks."
---

## Problem

A truck that breaks down on the road costs much more than a planned repair. Only about 3% of the trucks in the test data fail, so a model has to find a few failures among many healthy trucks. A workshop also needs to know why a truck was selected.

## Method

- The sensor counters are turned into features such as recent averages, trends and sudden changes.
- SMOTE adds more failure examples to the training data only.
- The decision threshold is chosen on separate validation data, and it gives more weight to finding failures than to avoiding false alarms.
- SHAP shows how much each feature contributed to a prediction.

## Results

<div class="scroll"><table class="nums">
<thead><tr><th>Model</th><th>ROC-AUC</th><th>Failures found</th><th>Correct alarms</th></tr></thead>
<tbody><tr><td>XGBoost</td><td>0.734</td><td>64.8%</td><td>5.8%</td></tr>
<tr><td>Random Forest</td><td>0.702</td><td>66.9%</td><td>4.9%</td></tr>
<tr><td>LSTM</td><td>0.651</td><td>37.3%</td><td>5.4%</td></tr>
<tr><td>Logistic Regression</td><td>0.626</td><td>30.3%</td><td>5.7%</td></tr></tbody></table></div>

The total use of the truck and its most recent sensor values had the largest effect on the predictions.

## Limits

Most alarms are false, so the model can suggest which trucks to inspect first, but it cannot decide on a repair. The LSTMs saw only the last 100 readings of each truck, while XGBoost used the full history.
