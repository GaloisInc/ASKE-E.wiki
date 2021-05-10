### Reading List from Joshua
Understanding Ensemble models and COVID-19
* [COVID Data Tracker (CDC)](https://covid.cdc.gov/covid-data-tracker/#forecasting_weeklycases)
  * https://www.cdc.gov/coronavirus/2019-ncov/covid-data/forecasting-us-previous.html
* [Ensemble Forecasts of Coronavirus Disease 2019](https://www.medrxiv.org/content/10.1101/2020.08.19.20177493v1)
  - For a location (at the level of state or all of the USA) and 4 prediction horizons (1, 2, 3, 4 week predictions):
    - Each team/model submitted a median predicted death and 11 prediction intervals ranging from 10% to 98% weekly
  - Ensemble achieved by averaging the prediction interval end points for each prediction level and location
    - I assume they also averaged the median predicted death
  - Variable number of models per location, meaning that a prediction for a particular location may only have 2 models
  - Variable number of models in the course of the paper (6-20 depending on when)
  - They didn't consider the number of individual models in their evaluation (other than mean absolute error, which is divided by the number of models)
  - No breakdown of the individual models
    - For example, what if the ensemble accuracy came from a single model (only one of its components)? What if some of the individual models were only good at predicting a particular location?

* [COVID-19 Forecast Hub - Ensemble Model](https://covid19forecasthub.org/doc/ensemble/)