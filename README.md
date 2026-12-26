# Weather Classification | Machine Learning

基于气象观测数据预测四类天气，完成数据处理、模型对比、交叉验证与集成优化。

## Project at a glance

| Metric | Result |
| --- | ---: |
| Training samples | 9,900 |
| Test samples | 3,300 |
| Input features | 10 |
| Mean out-of-fold Macro-F1 | 0.916009 |
| Final Kaggle score | **0.92550** |
| Leaderboard rank | 16 |

## Approach

1. Process weather features and inspect the input distributions.
2. Compare histogram-based gradient boosting with a probabilistic weather-profile model.
3. Run two stratified five-fold cross-validation experiments and combine predictions through weighted ensembles.
4. Evaluate classification performance using Macro-F1.

## My contribution

Contributed to code development, weather data processing, model experiments, experimental tuning and performance evaluation in collaboration with the team.

## Reproduce

Open [weather_classification.ipynb](weather_classification.ipynb) in Jupyter or Colab. Obtain the authorized dataset separately, prepare the input files according to the notebook and run the cells in order.

**Scope:** This is a collaborative project; the notebook contains team implementation and the metrics are team results. Datasets, student records and submitted predictions are excluded. The packaged notebook has not been rerun independently.
