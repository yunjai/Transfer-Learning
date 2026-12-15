# Transfer Learning for Building Energy and Water Demand Forecasting

Conference research code exploring whether sequence models trained on one consumption domain can be adapted to forecast demand in another. The experiments cover domestic hot water (DHW), electricity, and water consumption.

## Research question

To what extent can a model pretrained on DHW consumption be reused for a different forecasting target, including a target with fewer training observations?

## Experimental design

1. Train a source-domain sequence model using an LSTM encoder and decoder.
2. Load the pretrained DHW model, freeze selected layers, and adapt the model to the target domain.
3. Compare forecasts using ordered train/test splits. The notebooks include target-domain comparisons with support vector regression, XGBoost, LightGBM, and LSTM, and report metrics including MAE, MSE, and R².

## Notebook guide

| Notebook | Experiment |
| --- | --- |
| [Source_for_dhw_seq2seq.ipynb](notebooks/Source_for_dhw_seq2seq.ipynb) | DHW source-domain sequence model |
| [DHW_to_2_domain.ipynb](notebooks/DHW_to_2_domain.ipynb) | DHW transfer across electricity domains |
| [DHW_to_NELEC_sizedown.ipynb](notebooks/DHW_to_NELEC_sizedown.ipynb) | DHW-to-electricity transfer with fewer target training observations |
| [DHW_to_new_water.ipynb](notebooks/DHW_to_new_water.ipynb) | DHW-to-water transfer |
| [3_domain_for_ML.ipynb](notebooks/3_domain_for_ML.ipynb) | Target-domain machine learning comparisons |

## Data and reproducibility

The underlying consumption datasets are private. This public snapshot includes the experiment notebooks with stored outputs cleared. The notebooks reference CSV inputs and pretrained Keras checkpoints. Reproducing the original metrics requires access to those inputs and checkpoints. The code uses Python, TensorFlow/Keras, pandas, NumPy, scikit-learn, XGBoost, and LightGBM.
