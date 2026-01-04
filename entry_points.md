# Entry Points

This document describes the commands required to run the solution code.

## Data Preparation

```bash
python prepare_data.py
```

This script:
- Reads training data from `RAW_DATA_DIR` (specified in SETTINGS.json)
- Runs any preprocessing steps
- Saves the cleaned data to `CLEAN_DATA_DIR` (specified in SETTINGS.json)

## Model Training

```bash
python train.py
```

This script:
- Reads training data from `TRAIN_DATA_CLEAN_PATH` (specified in SETTINGS.json)
- Trains your model
- If checkpoint files are used, saves them to `CHECKPOINT_DIR` (specified in SETTINGS.json)
- Saves your trained model to `MODEL_DIR` (specified in SETTINGS.json)

## Prediction

```bash
python predict.py
```

This script:
- Reads test data from `TEST_DATA_CLEAN_PATH` (specified in SETTINGS.json)
- Loads your model from `MODEL_DIR` (specified in SETTINGS.json)
- Uses your model to make predictions on new samples
- Saves your predictions to `SUBMISSION_DIR` (specified in SETTINGS.json)

## Complete Pipeline

To run the complete pipeline from start to finish:

```bash
python prepare_data.py
python train.py
python predict.py
```

