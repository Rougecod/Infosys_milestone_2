Job Post Fraud Detection — Milestone 2​

A compact notebook to detect fraudulent job postings using TF‑IDF features with Decision Tree and Random Forest classifiers on a labeled jobs dataset. It loads data, vectorizes key text fields, trains models, and reports accuracy, classification report, and a confusion matrix heatmap.​

How to run
Place your dataset (with columns like title, description, requirements, benefits, and target fraudulent) in data/jobs.csv or update the path in the notebook.​

Create a Python 3.9+ environment and install: pandas, scikit‑learn, matplotlib, seaborn.​

Open and run Infosys_milestone_2.ipynb cell by cell to preprocess, train, and evaluate.​

Tech stack
pandas, scikit‑learn (TfidfVectorizer, DecisionTreeClassifier, RandomForestClassifier, metrics), matplotlib, seaborn.​

Notes
Use train_test_split with a fixed random_state for reproducibility and fit TF‑IDF only on the train split to avoid leakage.​
