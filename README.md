# Student Exam Score Predictor

An end-to-end machine learning web application that predicts a student's maths score from demographic information and their reading and writing scores.

The Flask application provides a responsive prediction form, while the machine learning pipeline:

- Loads the Students Performance dataset
- Splits it into training and testing data
- Applies median/frequent-value imputation and scaling
- One-hot encodes categorical features
- Trains and compares several regression models
- Saves the best model and preprocessing pipeline

## Prediction Inputs

- Gender
- Race or ethnicity
- Parental level of education
- Lunch type
- Test preparation course status
- Reading score: 0-100
- Writing score: 0-100

## Technology Stack

- Python
- Flask
- Pandas and NumPy
- Scikit-learn
- CatBoost
- XGBoost
- HTML and CSS

## Project Structure

```text
.
|-- application.py                 # Flask web application
|-- artifacts/                     # Generated data and model files
|-- notebook/
|   `-- data/StudentsPerformance.csv
|-- src/
|   |-- components/
|   |   |-- data_ingestion.py
|   |   |-- data_transformation.py
|   |   `-- model_trainer.py
|   `-- pipeline/
|       |-- train_pipeline.py
|       `-- predict_pipline.py
|-- templates/
|   `-- home.html                  # Prediction interface
|-- requirement.txt                # Python dependencies
`-- setup.py                       # Package configuration
```

## Installation

Run these commands from the project directory.

### 1. Create a virtual environment

```powershell
py -m venv myenv
.\myenv\Scripts\Activate.ps1
```

If PowerShell blocks activation, enable scripts for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\myenv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirement.txt
python -m pip install flask xgboost
```

## Run the Application

```powershell
python application.py
```

Open `http://localhost:5000` in a browser.

## Train the Model

The training pipeline reads `notebook/data/StudentsPerformance.csv`, creates the files in `artifacts/`, and writes the selected model.

```powershell
python src/pipeline/train_pipeline.py
```

The application expects the trained model at `artifacts/model.pkl` and the fitted preprocessing object at `artifacts/preprocessor.pkl`.

## How Prediction Works

1. The browser submits the form values to `/predictdata`.
2. `CustomData` converts the values into a Pandas DataFrame.
3. `PredictPipeline` loads the fitted preprocessor and model.
4. The input is transformed and passed to the model.
5. The predicted maths score is returned to the web page.

## Dataset

The project uses the **Students Performance in Exams** dataset. It contains student demographic fields and reading, writing, and maths test scores.

## Disclaimer

Predictions are statistical estimates from a machine learning model. They are not official exam results and should not be used to make decisions about a student.

