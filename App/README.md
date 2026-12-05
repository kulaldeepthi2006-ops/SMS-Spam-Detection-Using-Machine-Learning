# SMS Spam Detection App

## About the Application

This is a Machine Learning-based web application that predicts whether an SMS message is **Spam** or **Ham (Normal)**.

The application uses a trained Machine Learning model and TF-IDF vectorization to classify SMS messages.

## Features

- Enter any SMS message.
- Detect whether the message is Spam or Ham.
- Display the prediction result instantly.
- Simple and user-friendly interface.
- Built using Streamlit.

## Technologies Used

- Python
- Streamlit
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Joblib

## Project Files

- `app.py` – Streamlit application code.
- `spam_model.pkl` – Trained Machine Learning model.
- `tfidf.pkl` – Saved TF-IDF vectorizer.
- `requirements.txt` – Required Python libraries.

## How to Run the Application

### Step 1: Install the Libraries

```bash
pip install -r requirements.txt
```

### Step 2: Run the Application

```bash
python -m streamlit run app.py
```

### Step 3: Use the Application

1. Open the Streamlit application in your browser.
2. Enter an SMS message.
3. Click the prediction button.
4. View the result as Spam or Ham.

## Expected Output

- **Spam:** The message is identified as unwanted or promotional.
- **Ham:** The message is identified as a normal SMS.

## Project Goal

The main goal of this project is to identify unwanted SMS messages using Machine Learning and help users recognize potential spam messages.

## Developed By

BCA AI/ML Project Programme
