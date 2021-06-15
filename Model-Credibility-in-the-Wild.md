### Reading List from Joshua
Understanding Ensemble models and COVID-19
* [COVID Data Tracker (CDC)](https://covid.cdc.gov/covid-data-tracker/#forecasting_weeklycases)
  * https://www.cdc.gov/coronavirus/2019-ncov/covid-data/forecasting-us-previous.html
* [Ensemble Forecasts of Coronavirus Disease 2019](https://www.medrxiv.org/content/10.1101/2020.08.19.20177493v1)
  - For a location (at the level of state or all of the USA) and 4 prediction horizons (1, 2, 3, 4 week predictions):
    - Each team/model submitted a median predicted cumulative death and 11 prediction intervals ranging from 10% to 98% weekly
  - Ensemble achieved by averaging the prediction interval end points for each prediction level and location
    - I assume they also averaged the median predicted death
  - Variable number of models per location, meaning that a prediction for a particular location may only have 2 models
  - Variable number of models in the course of the paper (6-20 depending on when)
  - No evaluation at the level of the individual models
    - They didn't consider the number of individual models in their evaluation (other than mean absolute error, which is divided by the number of models)
    - For example, what if the ensemble accuracy came from a single model (only one of its components)? What if some of the individual models were only good at predicting a particular location?
  - Each model used whatever approach or dataset they deemed appropriate
    - I would think that this would lead to different model strengths
  - The acceptance criteria for model in their ensemble is very basic (must include 1-4 week predictions and deaths can't be negative):
    - a forecast had to include all four week-ahead horizons,
    - the one week ahead forecast for cumulative deaths should not assign probability more than 0.1 to a reduction in cumulative deaths relative to already reported deaths, and 
    - at each quantile level, predictions should be non-decreasing over the four prediction horizons
  - Note on maximum number of new deaths reported per week
    - I think what they mean is max(number of deaths reported per week up through the week ending July 25)

* [COVID-19 Forecast Hub - Ensemble Model](https://covid19forecasthub.org/doc/ensemble/)
* [Evaluation of individual and ensemble probabilistic forecasts of COVID-19 mortality in the US](https://www.medrxiv.org/content/10.1101/2021.02.03.21250974v1.full-text#F2)
  - The 2nd ensemble model paper
* [UMass-MechBayes model paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7781348/)
  - One of the top 5 individual models in the paper
* [Paper on the interval metric used in the ensemble paper](https://arxiv.org/pdf/2005.12881.pdf)

### Metrics for measuring model skill
Given a set of models and different predictions (e.g. hospitalization and mortality rates), how can we measure and compare different models?
* Method to rank models in order of best (1) to worst (0) for a given skill/observation/prediction:
  - sr_{m,i} = 1 - \frac{r_{m,i}}{n_i -1}
  - m = model
  - i = observation (# of deaths, # of hospitalizations)
  - n_i = the number of models that forecasted that observation
  - r_{m,i} = the rank of model m out of all models (n_i)
    - The model with the best (i.e., lowest) WIS received a rank of 1 and the worst received a rank of n_i (last). The standardized rank then rescaled the ranks to between 0 and 1, where 0 corresponded to the worst rank and 1 to the best
    - Best model has r_{m,i} = 1, which leads to sr_{m,i} = 1 - 0 = 1
    - Worst model has r_{m,i} = n_i, which leads to sr_{m,i} = 1 - 1 = 0
    - IS_\alpha(F,y) = (u-l) + \frac{2}{\alpha}(l-y)\mathbbm{1}(y<l) + \frac{2}{\alpha}(y-u)\mathbbm{1}(y>u)
    - WIS_{\alpha_{0:K}}(F,y) = \frac{1}{K+\frac{1}{2}}(w_0 \cdot |y-m| + \sum^{K}_{k=1} w_k \cdot IS_{\alpha_k}(F,y))
      - \alpha = in the paper are 0.02, 0.05, 0.1, 0.2, …, 0.9
* IS and WIS are Interval Scores and Weighted Interval Scores respectively
  - WIS can be computed to summarize accuracy across the entire predictive distribution, a particular linear combination of K scores. The weighted interval score (WIS) is a proper score that combines a set of interval scores for probabilistic forecasts that provide quantiles of the predictive forecast distribution
* [IS, WIS, SR explanation slide](https://docs.google.com/presentation/d/1NTLL69UzLTfp0ADhTn0pkvDejhE0xu9bzzlS9mmzMbU/edit#slide=id.p)

### Data from the 2nd paper:
* [Individual model predictions (input to the skill metric and the ensemble model)](https://github.com/reichlab/covid19-forecast-hub/tree/master/data-processed)
* [Ground truth data](https://github.com/reichlab/covid19-forecast-hub/tree/master/data-truth)
