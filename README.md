# Kaggle Winning Model Documentation Framework

This repository contains the complete framework for documenting and delivering a winning Kaggle competition solution.

## Table of Contents

- [Hardware Requirements](#hardware-requirements)
- [Software Requirements](#software-requirements)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Usage](#usage)
- [Model Documentation](#model-documentation)
- [Important Notes](#important-notes)

## Hardware Requirements

**CPU:** [Specify CPU model, e.g., Intel Core i7-9700K, AMD Ryzen 9 5900X]

**CPU Cores:** [Number of cores, e.g., 8 cores]

**Memory:** [RAM size, e.g., 32 GB DDR4]

**GPU:** [GPU model if used, e.g., NVIDIA RTX 3090, NVIDIA A100]

**Number of GPUs:** [If multiple GPUs, e.g., 2x NVIDIA RTX 3090]

## Software Requirements

**OS/Platform:** [Operating system and version, e.g., Ubuntu 20.04 LTS, macOS 12.0, Windows 11]

**Python Version:** [Python version, e.g., Python 3.8.10]

### Third-Party Software

All required packages are listed in `requirements.txt`. Install them using:

```bash
pip install -r requirements.txt
```

**Key Dependencies:**
- [List major dependencies, e.g., pandas, numpy, scikit-learn, tensorflow, xgboost]

**Note:** For exact version numbers, see `requirements.txt`. Alternatively, a Dockerfile can be provided instead of manual installation steps.

## Installation

1. Clone this repository:
```bash
git clone [repository-url]
cd FourEdgedCube
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up configuration files:
   - Place any necessary configuration files in the `config/` directory
   - See `config/README.md` for specific instructions

4. Configure paths in `SETTINGS.json`:
   - Update paths to match your local directory structure if needed

## Project Structure

```
FourEdgedCube/
├── README.md                 # This file
├── SETTINGS.json            # Path configuration file
├── requirements.txt         # Python package dependencies
├── entry_points.md          # Command reference
├── directory_structure.txt  # Directory tree structure
├── prepare_data.py          # Data preprocessing script
├── train.py                 # Model training script
├── predict.py               # Prediction script
├── data/
│   ├── raw/                 # Raw data from Kaggle
│   ├── clean/               # Processed/cleaned data
│   └── test/                # Test data
├── models/                  # Saved trained models
├── checkpoints/             # Training checkpoints (if applicable)
├── outputs/                 # Prediction outputs/submissions
├── config/                  # Configuration files
└── documentation/           # Model documentation
    └── MODEL_SUMMARY_TEMPLATE.md
```

## Configuration

### SETTINGS.json

All data paths are configured in `SETTINGS.json`. This is the only place that specifies paths to directories. Any code doing I/O should use the appropriate base paths from this file.

**Important:** Update paths in `SETTINGS.json` to match your local setup if needed.

### Configuration Files

Configuration files (such as `keras.json`) should be placed in the `config/` directory. See `config/README.md` for specific placement instructions.

## Usage

### Complete Pipeline

Run the complete pipeline from data preparation to prediction:

```bash
python prepare_data.py
python train.py
python predict.py
```

### Individual Steps

See `entry_points.md` for detailed documentation on each script.

**Data Preparation:**
```bash
python prepare_data.py
```
- Reads training data from `RAW_DATA_DIR` (specified in SETTINGS.json)
- Runs preprocessing steps
- Saves cleaned data to `CLEAN_DATA_DIR` (specified in SETTINGS.json)

**Model Training:**
```bash
python train.py
```
- Reads training data from `TRAIN_DATA_CLEAN_PATH` (specified in SETTINGS.json)
- Trains your model
- Saves checkpoints to `CHECKPOINT_DIR` (if applicable)
- Saves trained model to `MODEL_DIR` (specified in SETTINGS.json)

**Prediction:**
```bash
python predict.py
```
- Reads test data from `TEST_DATA_CLEAN_PATH` (specified in SETTINGS.json)
- Loads model from `MODEL_DIR` (specified in SETTINGS.json)
- Makes predictions on test data
- Saves predictions to `SUBMISSION_DIR` (specified in SETTINGS.json)

## Model Documentation

### Model Summary

Complete the Model Summary document using the template in `documentation/MODEL_SUMMARY_TEMPLATE.md`. This document should be converted to Word or PDF format for submission.

The Model Summary includes:
- A1: Background on you/your team
- A2: Team member details
- A3: Summary (4-6 sentences)
- A4: Features Selection/Engineering
- A5: Training Method(s)
- A6: Interesting findings
- A7: Simple Features and Methods
- A8: Model Execution Time
- A9: References

### Submission Archive

When preparing your submission archive, ensure it contains:
- All code (prepare_data.py, train.py, predict.py, etc.)
- Trained model files in `models/` directory
- Configuration files
- README.md (this file)
- requirements.txt
- entry_points.md
- directory_structure.txt
- SETTINGS.json

**Note:** Do not include data downloaded from Kaggle in the archive.

## Important Notes

### Key Assumptions

- The `outputs/` folder should be empty when starting a new prediction run (or predictions will be overwritten)
- The `models/` directory should contain the trained model before running `predict.py`
- Cleaned data must exist in `data/clean/` before running `train.py`

### Side Effects

- Data processing code may overwrite existing cleaned data files
- Training code will overwrite existing model files in `MODEL_DIR`
- Prediction code will overwrite existing submission files in `SUBMISSION_DIR`

### Model Checkpoints

If your training process uses checkpoint files, they will be saved in `CHECKPOINT_DIR` (specified in SETTINGS.json). The README should reference this path for checkpoint locations.

### Reproducibility

To reproduce the solution:
1. Ensure all paths in `SETTINGS.json` are correctly configured
2. Place raw data in `data/raw/` directory
3. Run the pipeline in order: `prepare_data.py` → `train.py` → `predict.py`
4. The final predictions should match the leaderboard score within a reasonable margin

## Contact

For questions or issues, please contact:
- [Your Email]
- [Team Member Emails]
