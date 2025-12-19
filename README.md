# Customer Churn Prediction using ANN

This project implements an Artificial Neural Network (ANN) to predict customer churn for a bank. It includes a Streamlit web application that allows users to input customer details and get a probability of churn.

## Project Structure

- **`app.py`**: The main Streamlit application file. It loads the trained model and provides a user interface for making predictions.
- **`experiments.ipynb`**: Jupyter notebook used for data exploration, preprocessing, feature engineering, and training the ANN model.
- **`predictions.ipynb`**: Jupyter notebook for testing the model and encoders with sample data.
- **`churn_model.h5`**: The trained Keras model saved in HDF5 format.
- **`Churn_Modelling.csv`**: The dataset used for training and testing.
- **`*.pkl`**: Pickled files for the Label Encoder, OneHot Encoder, and StandardScaler to ensure consistent preprocessing.
- **`requirements.txt`**: List of Python dependencies.

## Features

- **Data Preprocessing**: Handles categorical variables (Gender, Geography) using Label Encoding and One-Hot Encoding. Scales numerical features using StandardScaler.
- **ANN Model**: A deep learning model built with TensorFlow/Keras to classify customers as likely to churn or not.
- **Interactive UI**: A user-friendly web interface built with Streamlit to input customer data and view predictions in real-time.

## Installation

1.  Clone the repository or download the files.
2.  Create a virtual environment (optional but recommended):
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```
3.  Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  **Train the Model (Optional)**:
    If you want to retrain the model, run the `experiments.ipynb` notebook. This will generate the `churn_model.h5` and `.pkl` files.

2.  **Run the Application**:
    Start the Streamlit app by running:
    ```bash
    streamlit run app.py
    ```

3.  **Make Predictions**:
    - Open the URL provided by Streamlit (usually `http://localhost:8501`).
    - Enter the customer's details (Credit Score, Geography, Gender, Age, etc.).
    - The app will display the probability of the customer churning.

## Technologies Used

- **Python**
- **TensorFlow / Keras** (Deep Learning)
- **Scikit-Learn** (Preprocessing)
- **Pandas & NumPy** (Data Manipulation)
- **Streamlit** (Web Framework)
