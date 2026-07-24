# Next-Day Bike Rental Demand Forecasting

## Overview

This machine learning project forecasts the number of bike rentals expected on the following day.

The business objective was to support daily operational planning and improve the allocation of the company’s social media budget. Predictions are designed to be generated every day at 15:00 using only information available at that moment.

The project was developed for the Machine Learning course within the Master's in Data-Driven Marketing at NOVA IMS.

## Business Problem

Bike rental demand changes significantly according to weather, seasonality, holidays and recent rental activity.

Poor forecasts can lead to:

- Too few bikes available during periods of high demand
- Excess staff or fleet resources during quiet periods
- Lower customer satisfaction
- Unnecessary marketing expenditure
- Missed opportunities to stimulate demand

The model therefore aims to answer:

**How many bicycles are expected to be rented tomorrow?**

## Data Preparation

The analysis included:

- Data-quality assessment
- Missing-value and outlier treatment
- Removal of leakage variables
- External precipitation data
- Cyclical calendar encoding
- Long-weekend indicators
- Historical demand lags
- Feature scaling

The variables `casual` and `registered` were excluded because they directly determine the target and would create data leakage.

## Validation Strategy

A chronological train-test split was used instead of random sampling.

This reflects the real business situation, where future demand must be predicted using only past information. Random splitting produced stronger metrics, but those results were rejected because they created an unrealistic forecasting scenario.

## Models Compared

- Linear Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Support Vector Regression
- Multi-Layer Perceptron
- LSTM

## Results

The tuned Multi-Layer Perceptron produced the strongest documented performance on the chronological test set:

- R²: approximately 0.82
- RMSE: approximately 791 rentals
- MAE: approximately 625 rentals

Gradient Boosting and Linear Regression also achieved competitive results.

## Marketing Conclusions

Demand is strongly influenced by weather, seasonality and recent rental behaviour. Warmer and more favourable days tend to generate higher demand, while rain and poor weather reduce rental activity.

The results suggest that marketing investment should not remain fixed across all days.

On days when the model predicts naturally high demand, the company can reduce broad promotional spending because customer demand is already expected to be strong.

On days when demand is expected to be lower, marketing activity can be increased to stimulate rentals, particularly when conditions remain suitable enough for cycling.

The model therefore supports a shift from a static daily advertising budget to a demand-responsive marketing approach.

## Recommended Marketing Strategy

### High-Demand Days

When the forecast indicates strong demand:

- Reduce generic paid social media spending
- Focus communication on availability and convenience
- Promote early booking or advance planning
- Prioritise operational readiness over acquisition
- Ensure enough bikes and staff are available

Marketing should avoid creating additional demand that the company may not have the capacity to serve.

### Medium-Demand Days

When demand is expected to be moderate:

- Maintain regular campaign activity
- Use contextual messaging linked to weather or commuting
- Promote practical use cases such as work travel, leisure and city mobility
- Monitor performance before increasing spend

These days provide the best environment for testing messaging and promotional formats.

### Low-Demand but Suitable Weather Days

When the forecast indicates lower demand despite acceptable cycling conditions:

- Increase targeted social media investment
- Use limited-time promotions or discount codes
- Promote leisure routes, local activities or weekend plans
- Target casual users and less frequent customers
- Use urgency-based messaging to encourage same-day or next-day rentals

These are the days where marketing has the greatest potential to create incremental demand.

### Low-Demand and Poor-Weather Days

When low demand is linked to heavy rain or extreme weather:

- Avoid wasting budget on broad acquisition campaigns
- Use retention or awareness communication instead
- Promote future bookings rather than immediate rentals
- Share safety information or alternative mobility content
- Protect spend for days with greater conversion potential

The project also recommends a business rule for extreme weather conditions not represented in the training data, as the model cannot reliably learn from events it has never observed.

## Operational Strategy

The forecast should also guide:

- Daily staff scheduling
- Bike redistribution
- Maintenance planning
- Fleet availability
- Customer-service preparation

Marketing and operations should use the same forecast. Increasing promotional spend without ensuring sufficient capacity could damage the customer experience.

## Suggested Decision Framework

Each daily forecast could be converted into a simple planning category:

- **High demand:** protect capacity and reduce unnecessary acquisition spend
- **Normal demand:** maintain standard operations and campaign activity
- **Low demand with favourable conditions:** activate promotional campaigns
- **Low demand with adverse conditions:** conserve budget and focus on future demand

The exact thresholds should be defined using company capacity, campaign costs and historical profitability.

## Key Learnings

- Chronological validation is essential for forecasting.
- Random splitting can produce overly optimistic performance.
- Weather and recent demand are important predictors.
- Marketing spend should respond to predicted demand rather than remain fixed.
- High forecast accuracy is only valuable when translated into operational decisions.
- Marketing and fleet planning must be coordinated.
- More complex models do not automatically outperform simpler alternatives.

## Tools

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Jupyter Notebook

## Skills Demonstrated

- Machine Learning Regression
- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- External Data Integration
- Time-Aware Validation
- Hyperparameter Tuning
- Model Comparison
- Marketing Strategy
- Business Interpretation
