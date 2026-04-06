❤️ Heart Disease Prediction with TensorFlow & Keras

This project builds a deep learning classification model using TensorFlow and Keras to predict whether a patient is likely to have heart disease based on clinical features such as age, cholesterol level, chest pain type, and more.

The goal is to demonstrate a complete machine learning workflow including preprocessing, feature encoding, normalization, model training, and evaluation.

🧠 Project Workflow

This project follows a structured ML pipeline:

1️⃣ Data preprocessing
Loaded dataset using pandas
Checked class balance
Identified categorical vs numerical variables
Applied one-hot encoding to categorical features
Standardized numerical features using training set mean and standard deviation

2️⃣ Train-test split

Dataset divided into:

training set
testing set

to evaluate real-world model performance

3️⃣ Model building

Built a neural network using:

TensorFlow
Keras Sequential API

Example architecture:

Dense hidden layers
ReLU activation
Sigmoid output layer (binary classification)

4️⃣ Model evaluation

Model performance evaluated using:

accuracy
confusion matrix
classification report (precision, recall, F1-score)

⚙️ Technologies Used

Python
TensorFlow
Keras
Pandas
NumPy
Scikit-learn
Matplotlib

## How to run

1. Install dependencies:
pip install -r requirements.txt

2. Open the notebook `heart_disease_model.ipynb` and run the cells.
