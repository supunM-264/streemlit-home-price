# Boston Housing Prices Prediction App

This project is an end-to-end Machine Learning deployment using the Boston Housing dataset. It includes a training pipeline and a Streamlit web application.

## Project Structure
- `train_model.py`: Script to fetch data, train models (Linear Regression vs Random Forest), and save the best model.
- `app.py`: Streamlit application for EDA and predictions.
- `requirements.txt`: List of Python dependencies.
- `model.pkl`: The trained model file (generated after running `train_model.py`).

## Analysis & Model 
We compare a Linear Regression model and a Random Forest Regressor. Based on typical performance on this dataset, the Random Forest model is usually selected as the best model due to its ability to capture non-linear relationships. We use Mean Absolute Error (MAE) and R2 Score for evaluation.

## How to Run

1. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```pip uninstall -r requirements.txt -y


2. **Train the Model**
   Run the training script to generate the `model.pkl` file.
   ```bash
   python train_model.py
   ```

3. **Run the App**
   Start the Streamlit application.
   ```bash
   streamlit run app.py
   ```

## App Features
- **Home**: Overview of the project and dataset.
- **EDA**: Explore the dataset with a dataframe view, correlation heatmap, and distribution plots.
- **Prediction**: Interactive sliders for `RM`, `LSTAT`, `PTRATIO`, and `CRIM` to predict the logic house price (`MEDV`).
