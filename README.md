# Graduate Admission Prediction Model using Machine Learning

Predict the probability of graduate admission based on students’ profiles—GRE, TOEFL, CGPA, LOR strength, SOP strength, and more.

---

## About

This repository offers a predictive model for assessing a student’s chances of admission to a master's program using machine learning techniques. The prediction is based on:

- GRE Score  
- TOEFL Score  
- CGPA  
- Letter of Recommendation (LOR) Strength  
- Statement of Purpose (SOP) Strength  
- Additional relevant criteria  
:contentReference[oaicite:0]{index=0}

---

## Dataset

- `Admission_Predict.csv`: Contains student profiles and historical admission outcomes—used as the training/testing dataset.

---

## Features

The dataset includes the following key attributes:

| Feature      | Description                                  |
|--------------|----------------------------------------------|
| GRE Score    | Graduate Record Exam score                   |
| TOEFL Score  | TOEFL score for English proficiency          |
| CGPA         | Cumulative Grade Point Average               |
| LOR          | Quality of LOR (on a numeric scale)          |
| SOP          | Strength of Statement of Purpose             |
| … etc.       | Additional relevant features (e.g., research experience, university rating) |

---

## Modeling

- The Jupyter Notebook (`Graduate Admission Analysis Prediction.ipynb`) explores data preprocessing, feature analysis, model training, and evaluation.
- A predictive model is pre-trained and stored in `admission_model.pkl`.

---

## Demo Application

- `app.py` hosts a simple web interface (e.g., using Flask) that allows users to input feature values and receive admission probability predictions using the model from `admission_model.pkl`.

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/GoodyLAD/Graduate-Admission-Prediction-Model-using-Machine-Learning.git
   cd Graduate-Admission-Prediction-Model-using-Machine-Learning
