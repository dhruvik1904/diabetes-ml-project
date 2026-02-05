🩺 Diabetes Prediction using Machine Learning

This project predicts whether a person is Diabetic or Non-Diabetic using Machine Learning techniques.
The model is trained on a medical dataset using Support Vector Machine (SVM) for binary classification.

The complete workflow (data preprocessing, feature scaling, model training, evaluation, and model saving) is implemented in a Jupyter Notebook.
The dataset is also uploaded along with this repository.

📂 Project Structure

diabetes-ml-project/
│
├── dataset.csv — Uploaded dataset
├── notebook.ipynb — Complete ML workflow
├── requirements.txt — Required Python libraries
└── README.md — Project documentation

📊 Dataset Information

The dataset (diabetes.csv) contains medical attributes used to predict diabetes:

Pregnancies
Glucose
Blood Pressure
Skin Thickness
Insulin
BMI
Diabetes Pedigree Function
Age

Target Column:

Outcome
0 → Non-Diabetic
1 → Diabetic

The dataset is included in this repository for reproducibility.

🧠 Model Explanation

This project uses Support Vector Machine (SVM) for classification.

Machine Learning Pipeline:

Load dataset using Pandas

Separate features (X) and target (y)

Split data into training and testing sets

Apply StandardScaler for feature normalization

Train SVM classifier

Evaluate performance using Accuracy Score

Save trained model using joblib

SVM works by identifying the optimal hyperplane that best separates diabetic and non-diabetic patients based on medical features.

⚙ Libraries Used

numpy==2.1.3
pandas==2.2.3
scikit-learn==1.7.1
joblib

🚀 How to Run the Project

Step 1: Install dependencies

pip install -r requirements.txt

Step 2: Open Jupyter Notebook

jupyter notebook

Step 3: Run

Open notebook.ipynb and run all cells.

📈 Results

The model achieves good accuracy on the test dataset and can predict whether a patient is diabetic based on input medical parameters.

🔮 Future Improvements

Experiment with Logistic Regression and Random Forest
Build Streamlit web application
Add prediction script
Deploy model

👤 Author

Dhruvik Kapadiya
BCA (AI) Student | Machine Learning Enthusiast

⭐ Notes

Dataset is uploaded for reproducibility
Notebook contains full ML workflow
Model is saved using joblib