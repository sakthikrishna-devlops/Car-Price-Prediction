# Car-Price-Prediction
A simple machine learning project that predicts the selling price of used cars based on details like car age, mileage, fuel type, engine capacity, and kilometers driven using Python and Flask.

# Car Price Prediction Using Machine Learning

## 1. Introduction

This project predicts the estimated resale price of
used cars using Machine Learning.

The system analyzes vehicle information such as age,
kilometers driven, mileage, engine capacity, fuel type,
transmission, and ownership history.

A Flask web application allows users to enter vehicle
details and receive an estimated selling price.

## 2. Dataset

Dataset: CarDekho Vehicle Dataset

Source:
https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho

File used: Car details v3.csv

Features:
- Vehicle age
- Kilometers driven
- Mileage
- Engine capacity
- Maximum power
- Number of seats
- Fuel type
- Seller type
- Transmission
- Previous owners

Target: Selling Price

## 3. Data Preprocessing

- Removed duplicate records.
- Converted numerical text values into numbers.
- Handled missing values using median and mode.
- Converted manufacturing year into vehicle age.
- Encoded categorical variables using One-Hot Encoding.
- Selected relevant features for prediction.

## 4. Machine Learning Algorithms

Two regression algorithms were implemented:

1. Linear Regression
2. Random Forest Regression

The models were evaluated and compared using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

The model with the lower RMSE was selected.

## 5. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- HTML
- CSS
- Pickle

## 6. How to Run

1. Download or clone this repository.
2. Install dependencies:

   pip install -r requirements.txt

3. Place Car details v3.csv inside the dataset folder.
4. Train the model:

   python train_model.py

5. Run the Flask application:

   python app.py

6. Open http://127.0.0.1:8001/ in your browser.

## 7. Results and Insights

Model evaluation results are generated when
train_model.py is executed.

Record the actual MAE, RMSE, and R² scores
in your final project report.

## 8. Future Improvements

- Try Gradient Boosting and XGBoost.
- Improve feature selection.
- Perform hyperparameter tuning.
- Add interactive data visualizations.
- Improve the website interface.
- Deploy the application online.

## 9. Conclusion

This project demonstrates how machine learning
can be used to estimate used car selling prices
based on vehicle specifications and historical data.
