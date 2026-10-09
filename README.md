# Sentiment Analysis of Nigerian Pidgin Using Machine Learning and Transformer-Based Models

## Project Overview
This research investigates sentiment analysis of Nigerian Pidgin text using traditional machine learning and transformer-based models. It explores the challenges of sentiment classification in a low-resource language characterised by code-mixing, informal expressions and orthographic variation.

## Research Objectives
- Develop sentiment classification models for Nigerian Pidgin.
- Compare traditional machine learning approaches with transformer-based models.
- Investigate the effects of different text preprocessing strategies.
- Evaluate model performance across negative, neutral and positive sentiment classes.

## Dataset
The research uses Nigerian Pidgin sentiment data from the NaijaSenti/AfriSenti resources, organised into training, development and test datasets.

## Models
- Logistic Regression with TF-IDF
- Linear Support Vector Machine (SVM) with TF-IDF
- AfriBERTa transformer-based sentiment classifier

## Preprocessing Approaches
- Minimal preprocessing
- Standard preprocessing
- Orthographic-aware preprocessing

## Evaluation
Model performance is assessed using classification metrics, including accuracy, precision, recall and macro-F1 score.

## Development Results

| Model | Macro-F1 |
|---|---|
| Logistic Regression | 0.4309 |
| Linear SVM | 0.4134 |
| AfriBERTa | 0.4154 |

These are development-stage results. Further analysis is needed to establish full comparability across experimental configurations.

## Tools and Technologies
Python, Google Colab, pandas, scikit-learn, Hugging Face Transformers and PyTorch.

## Research Status
Development experiments and initial model evaluation completed. Further validation and analysis remain.

## Dataset Attribution
The research acknowledges the NaijaSenti/AfriSenti dataset creators. Dataset reuse remains subject to the applicable original dataset licence and attribution requirements.

## Author
**Chichi Okafor**

Data Science, Machine Learning and Generative AI — Datara Flow Academy.
