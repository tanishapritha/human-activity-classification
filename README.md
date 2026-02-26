# Human Activity Recognition (HAR) Classification Pipeline

This repository contains a machine learning pipeline to classify physical activities like walking, sitting, and standing. It uses data collected from smartphone accelerators and gyroscopes.

## Project Status
The project is complete and includes data exploration, model training, and performance analysis.

## Results Summary
The Linear SVM model achieved the highest accuracy at 96.4%.

## Project Structure
```text
har-signal-classification/
├── data/               # Project data files
├── notebooks/          # Step-by-step project analysis
│   ├── 01_exploratory_data_analysis.ipynb
│   ├── 02_dimensionality_reduction.ipynb
│   ├── 03_baseline_model.ipynb
│   ├── 04_model_evaluation.ipynb
│   └── 05_error_analysis.ipynb
├── report.txt          # Summary project report
└── README.md
```

## Usage
1. Activate the virtual environment
2. Run the jupyter notebook server: `jupyter notebook`
3. Execute the notebooks sequentially in the `notebooks/` directory.

## Academic Context
The methodology here is applicable to Brain-Computer Interface (BCI) signal processing, specifically in channel classification and windowed feature extraction.
