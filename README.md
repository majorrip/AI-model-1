# 🤖 AI Model 1: Baseline Experiment

![Language](https://img.shields.io/badge/Language-Python-blue.svg)
![Framework](https://img.shields.io/badge/Framework-PyTorch%20%2F%20Scikit--Learn-orange.svg)
![Status](https://img.shields.io/badge/Status-Experimental-lightgrey.svg)

## 📌 Project Overview
**AI-model-1** is a foundational machine learning experiment designed to establish a baseline understanding of model architecture, data pipelines, and evaluation metrics. 

This repository documents the end-to-end lifecycle of training an AI model to solve a specific problem I wanted it to run an AI system to retreive documentation of a SaaS software. It serves as a building block for future, more complex Machine Learning Systems (MLSys) research.

## 🎯 Objectives
* Implement a robust data preprocessing and feature extraction pipeline.
* Train a baseline Neural Network to establish initial performance metrics.
* Evaluate the model using standard metrics Accuracy, F1-Score, Mean Squared Error to identify areas for optimization.

## 📁 Repository Structure
```text
AI-model-1/
│
├── data/                   # (Ignored in Git) Raw and processed datasets
├── notebooks/              # Jupyter notebooks for Exploratory Data Analysis (EDA)
├── src/                    # Core Python scripts
│   ├── data_loader.py      # Script for data ingestion and cleaning
│   ├── model.py            # Model architecture/definition
│   └── train.py            # Training loop and validation logic
├── models/                 # Saved model weights (.pth, .pkl, .h5)
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```
🛠️ Environment Setup
*Clone the repository:
```Bash
git clone https://github.com/majorrip/AI-model-1.git
cd AI-model-1
```
*Create a virtual environment (Recommended):
```Bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```
Install dependencies:
```Bash
pip install -r requirements.txt
🚀 How to Run the Experiment
```
1. Prepare the Data:
```Bash
python src/data_loader.py --input data/raw_data.csv --output data/processed_data.csv
```
2. Train the Model:
```Bash
python src/train.py --epochs 20 --batch_size 32
```
3. Evaluate the Results:

📊 Preliminary Results & Learnings
* Performance: The baseline model achieved a Recall@5 of 72% and a Mean Reciprocal Rank (MRR) of 0.64 on the baseline SaaS documentation test set, indicating that the correct documentation is successfully retrieved in the top results the majority of the time, though query-intent matching leaves room for improvement.
* Key Takeaway: Raw text chunking strategy heavily impacts retrieval quality; boilerplate documentation text (like sidebars and footers) introduces noise that degrades embedding quality. Moving forward, structural parsing (e.g., preserving Markdown hierarchy) is critical before training or fine-tuning the model. 

🔮 Next Steps
* Experiment with hyperparameter tuning to improve the baseline metric.
* Transition from this static model to a more complex architecture (e.g., integrating attention mechanisms or deep learning frameworks).
