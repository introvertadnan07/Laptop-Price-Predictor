Laptop Price Predictor

Predict laptop prices from specifications using a trained scikit-learn pipeline and a simple Flask web app.

Live files and model: this repo contains a Jupyter notebook, a trained pipeline (pipe.pkl), a small dataset (laptop_data.csv / df.pkl), and a Flask app (app.py). 
GitHub

Table of contents

About

Features

Files

Requirements

Quick start

Run notebook

Deploy

How it works (brief)

Contributing

License & contact

About

This project trains and packages a machine learning pipeline to predict laptop prices from specs such as brand, type, RAM, CPU, memory, GPU, and OS. It includes a notebook for exploration and a lightweight Flask app to serve predictions. 
GitHub

Features

Preprocessing + model pipeline saved as pipe.pkl. 
GitHub

Dataset included for reproducibility and testing (laptop_data.csv, df.pkl). 
GitHub

Jupyter notebook (Laptop Price.ipynb) with EDA and model training. 
GitHub

Flask app (app.py) that serves a simple prediction endpoint or UI. 
GitHub

Files

Laptop Price.ipynb — Notebook with data cleaning, EDA, model training. 
GitHub

app.py — Flask application (serves prediction form / API). 
GitHub

pipe.pkl — Trained scikit-learn pipeline (preprocessing + model). 
GitHub

df.pkl — Pickled DataFrame used for UI options or evaluation. 
GitHub

laptop_data.csv — Raw dataset used for training/EDA. 
GitHub

requirements.txt — Python dependencies. 
GitHub

Procfile, setup.sh — deployment helper files (Heroku-style). 
GitHub

Requirements

Tested with Python 3.8+ (adjust as needed). Install dependencies:

python -m venv venv
source venv/bin/activate     # macOS / Linux
venv\Scripts\activate        # Windows PowerShell
pip install -r requirements.txt


If you run into scikit-learn or xgboost build issues on Windows, use prebuilt wheels or install from conda.

Quick start (run locally)

Clone the repo (or use your local copy).

Create and activate a virtual environment, then install requirements as above.

Run the app:

# if app.py uses Flask's default run
python app.py

# or, if Flask env is needed
export FLASK_APP=app.py
export FLASK_ENV=development
flask run


Open http://127.0.0.1:5000 (or whatever URL the app prints) and use the form to predict a laptop price. If the app exposes an API endpoint (e.g., /predict), you can POST JSON with the same fields used in the notebook.

Run the notebook

Open Laptop Price.ipynb in Jupyter or VS Code:

jupyter notebook Laptop\ Price.ipynb
# or
code Laptop\ Price.ipynb


Notebook contains EDA, feature engineering steps, and model training. Use it to retrain or improve the model before re-saving a new pipe.pkl.

Deployment notes

Procfile and setup.sh suggest the project was prepared with Heroku in mind. You can adapt these to other platforms (Render, Railway, Vercel — for serverless you'd need to wrap prediction in an API). 
GitHub

Make sure pipe.pkl is compatible with your runtime Python and scikit-learn versions. If you change packages, re-export the pipeline.

For production: keep models and pickles in a secure storage (S3, Git LFS, or a model registry), not directly in the git repo if they’re large or sensitive.

How it works (brief)

Input specs (brand, type, RAM, CPU, memory, GPU, OS).

Preprocessing pipeline transforms categorical fields and scales numeric ones.

Trained regressor predicts the price (likely log-transformed in notebook; check code to confirm). See Laptop Price.ipynb for exact transformations. 
GitHub

Tips & common issues

If the app errors loading pipe.pkl, confirm the Python and scikit-learn versions match those used when saving the pipeline.

When installing dependencies, prefer pip install -r requirements.txt inside a venv. If you get build errors for packages like xgboost, try conda-forge or prebuilt wheels.

If UI shows unexpected choices for dropdowns, the app may read df.pkl for option values — regenerate that file from the notebook if you change preprocessing.
