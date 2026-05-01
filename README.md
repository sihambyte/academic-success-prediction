# Academic Success Prediction

This project was completed for an AI Ethics and Explainability course. It uses a Random Forest machine learning model to analyze student academic outcome data and predict whether a student is likely to drop out, remain enrolled, or graduate.

## Project Overview

The goal of this project was to explore how machine learning can be used to identify students who may be at risk of dropping out, while also evaluating the ethical considerations of using predictive models in education.

The dataset comes from a Portuguese higher education institution and includes academic, demographic, socioeconomic, and enrollment-related features for students. Because the data comes from a specific educational context, part of the project focused on understanding how model results may not generalize directly to other countries or school systems.

## What I Built

I led the implementation of the Random Forest model using Python and Scikit-learn. My work included:

- Preprocessing and analyzing the dataset
- Training Random Forest models
- Performing feature selection and hyperparameter tuning
- Evaluating model performance using accuracy, precision, recall, and F1 score
- Analyzing feature importance to understand which factors influenced predictions
- Contributing to the AI ethics audit and model explainability analysis

## Key Insight

One important insight was that early academic performance was one of the strongest predictors of student outcome. Specifically, the number of courses a student successfully completed in their second semester had a strong influence on whether the model predicted dropout, enrollment, or graduation.

This was interesting because it shifted the analysis away from only looking at demographic or socioeconomic factors and highlighted the importance of early academic intervention.

## Ethical Considerations

The project also included an ethics audit of the model and dataset. Since the data was collected from a Portuguese university, the model may reflect patterns specific to that education system. Applying the same model to students in other countries, such as the United States, could introduce bias or lead to inaccurate conclusions.

Because of this, the model should be used as a decision-support tool rather than as an automated decision-making system.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Files

- `student_success_model.pdf` – Notebook/code export showing the model implementation
- `FinalReport.pdf` – Full project report, including methodology, results, and ethics audit

## Skills Demonstrated

- Data preprocessing
- Machine learning model development
- Feature importance analysis
- Model evaluation
- AI ethics and bias analysis
- Communicating technical findings clearly
