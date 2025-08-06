# 🔄 Customer Churn Prediction using ANN

This project builds a basic Artificial Neural Network (ANN) to predict customer churn—whether a customer is likely to leave a service. It serves as an introduction to neural networks and deep learning. The model is trained on tabular customer data with various features such as tenure, charges, and services.

> ⚠️ Note: This is a basic implementation — no advanced Exploratory Data Analysis (EDA) or class imbalance handling has been applied yet.

---

## 🧠 Technologies Used

- Python
- TensorFlow / Keras
- Pandas, NumPy
- Scikit-learn

---

## 🔧 Steps Followed

1. **Data Loading:** Customer churn dataset loaded from CSV.
2. **Preprocessing:** Handled categorical variables and performed standard scaling.
3. **Model Building:** Simple ANN with Dense layers and ReLU/Softmax activation.
4. **Training & Evaluation:** Trained on the dataset and evaluated with accuracy and loss metrics.

---

## ⚙️ Model Architecture

- Input Layer: Based on number of features after preprocessing
- Hidden Layers: 2 Dense layers with ReLU activation
- Output Layer: 1 neuron with Sigmoid activation (binary classification)

---

## 📉 Limitations

- No EDA or visualization
- No handling of class imbalance
- Future improvements could include SMOTE, ROC-AUC analysis, and advanced metrics

---

## 👨‍💻 Author

**Aman Kishore**  
[LinkedIn](https://www.linkedin.com/in/aman-kishore-145b47306/) | [GitHub](https://github.com/amankshr2508)

---

Feel free to build upon this by exploring dropout, batch normalization, or moving to more complex models like CNNs or LSTMs for sequence data!
