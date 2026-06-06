# Loan Default Prediction App

A machine learning-powered web application that predicts whether a loan borrower is likely to default or if the loan can be safely approved. The project uses a **Logistic Regression** model trained on historical borrower data and features an interactive web interface built with **Streamlit**.

---

## 📋 Features

- **Interactive User Interface**: A clean, user-friendly Streamlit web interface for inputting borrower details.
- **Automated Feature Engineering**: Calculates key financial metrics such as the **Debt-to-Income (DTI) Ratio** dynamically from monthly expenditures.
- **Smart Interest Rates**: Automatically determines interest rates based on the chosen loan purpose (e.g., Education, Business, Home, etc.).
- **Robust Preprocessing**: Uses a pre-trained `StandardScaler` to ensure input data is scaled exactly as the model expects.
- **Real-Time Predictions**: Instant classification of whether the borrower is a default risk or eligible for approval.

---

## 🛠️ Tech Stack

- **Frontend Interface**: [Streamlit](https://streamlit.io/)
- **Machine Learning**: [Scikit-learn](https://scikit-learn.org/) (Logistic Regression, StandardScaler, LabelEncoder)
- **Data Manipulation**: [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/)
- **Model Persistence**: [Joblib](https://joblib.readthedocs.io/)
- **Image Processing**: [Pillow (PIL)](https://python-pillow.org/)

---

## 📁 Project Structure

```text
LOAN/
│
├── app.py                  # The main Streamlit web application
├── train_model.py          # Script to train the model and save the scaler & model artifacts
├── dataset.csv             # Historical loan dataset (used for training)
├── logreg_model.pkl        # Trained Logistic Regression model artifact
├── scaler.pkl              # Fitted StandardScaler artifact
├── requirements.txt        # Python package dependencies
├── th.jpg                  # Application header image
└── README.md               # Project documentation (this file)
```

---

## 📊 Dataset & Model Details

The model is trained on a comprehensive dataset containing demographic and financial details of past borrowers.

### Model Features (Inputs)
The model utilizes 15 distinct features to make its prediction:

1. **Age**: Age of the borrower.
2. **Income**: Annual income of the borrower.
3. **Loan Amount**: Total amount of money requested.
4. **Credit Score**: Credit score (ranging from 300 to 850).
5. **Months Employed**: Number of months the borrower has been employed.
6. **Interest Rate**: Interest rate of the loan (automatically derived based on purpose).
7. **Loan Term**: Duration of the loan in months.
8. **DTI Ratio**: Debt-to-Income ratio (calculated dynamically).
9. **Education**: Education level (High School, Bachelors, Masters, PhD).
10. **Employment Type**: Type of employment (Full Time, Part Time, Self Employed, Unemployed).
11. **Marital Status**: Marital status (Married, Single).
12. **Has Mortgage**: Whether the borrower has an active mortgage (Yes/No).
13. **Has Dependents**: Whether the borrower has dependents (Yes/No).
14. **Loan Purpose**: Purpose of the loan (Automobiles, Business, Education, Home, Others).
15. **Has Co-Signer**: Whether the loan has a co-signer (Yes/No).

### Target Variable (Output)
- **`Default = 1`**: High default risk (predicted as: *⚠️ Borrower cannot pay the loan*).
- **`Default = 0`**: Safe to approve (predicted as: *✅ Loan can be approved*).

---

## 🚀 How to Setup and Run

Follow these steps to set up and run the application locally:

### 1. Prerequisites
Make sure you have **Python 3.8+** installed on your system.

### 2. Install Dependencies
Navigate to the project directory and install the required packages:
```bash
pip install -r requirements.txt
```

### 3. (Optional) Train the Model
The repository already contains the pre-trained `logreg_model.pkl` and `scaler.pkl`. However, if you want to re-train the model on a fresh or updated `dataset.csv`, run:
```bash
python train_model.py
```
This script will:
- Clean and preprocess the dataset.
- Fit and save a new `scaler.pkl`.
- Train and save a new `logreg_model.pkl` model.

### 4. Run the Streamlit Application
Start the Streamlit local development server:
```bash
streamlit run app.py
```

After executing, a browser window will automatically open at `http://localhost:8501` displaying the application interface.

---

## 💡 How it Works Under the Hood

1. **User Input Collection**: The user enters their profile details via numeric inputs and select boxes in the Streamlit UI.
2. **Dynamic Mappings**: Text selections (like Education and Employment Type) are mapped to numerical labels matching the model's training configuration.
3. **Feature Scaling**: The raw inputs are scaled using the saved `scaler.pkl` to match the distributions used during training.
4. **Classification**: The scaled array is passed to the Logistic Regression model loaded from `logreg_model.pkl`.
5. **Result Display**: The model returns a binary probability threshold prediction which is translated into a clean, colored success or error card on screen.
