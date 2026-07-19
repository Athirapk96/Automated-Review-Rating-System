# 🤖 Automated AI Review Rating Prediction System  

---

### 📘 Project Overview
- This project focuses on building an **AI-powered review rating prediction system** from **customer review text** across the product categories of **Mobile Phones & Accessories**.  
- The system uses **Natural Language Processing (NLP)** and **Machine Learning/Deep Learning** techniques to analyze customer opinions and automatically predict their **review ratings (1–5 stars)**.  
- It aims to help e-commerce platforms and brands to understand customer sentiment and improve product quality and customer satisfaction.

---
## 🧩 Selected Category  

**Category 3: ELECTRONICS – MOBILE DEVICES**  
### Subcategories:
- Smartphones  
- Mobile Accessories  
- Screen Protectors & Cases  
- Chargers & Cables  
- Powerbanks  
---
## 🏗️ Project Architecture / Workflow

1. Data Collection (HuggingFace – 9 lakh reviews)
2. Data Cleaning & Preprocessing
3. Text Vectorization (TF-IDF, Word Embeddings, Transformers)
4. Model Training (ML, DL, Transformer models)
5. Hyperparameter Tuning
6. Model Evaluation (Accuracy, Precision, Recall, F1-score)
7. Final Model Selection
8. **Backend & Frontend Integration**  
   - Built a **Flask backend API** to serve the final model  
   - Connected it to a **frontend UI** for real-time review rating prediction  

---

## 🧾 Dataset Description  

**Dataset:** [smartphones and Accesories Dataset](https://github.com/SeionixAi/B112-Athira-P-K.-Full-Stack-Automated-Review-Rating-System-/blob/main/Data/data.md)  
**Domain:** Mobile Phones & Accessories  
**Size:** 9,00,000+ Reviews  
**Format:** csv

---
## 🧹 Data Preprocessing

To prepare the raw review text for model training, the following preprocessing steps were performed:

- Removal of HTML tags and special characters  
- Lowercasing all text  
- Tokenization  
- Stopword removal using NLTK  
- Lemmatization using WordNetLemmatizer  
- Handling missing and duplicate entries  
- Managing class imbalance using Class Weights  
- Train–test–validation split  

---
## 🔧 4. Technologies Used

### **Machine Learning Models**
- [Logistic Regression](models/ml_model/logistic_regression_model.pkl)
- [Support Vector Machine (SVM)](models/ml_model/svm_model.pkl)
- [Random Forest](Models/ML/random_forest.pkl)
- [XGBoost](models/ml_model/xgboost_model.pkl)
- [Naive Bayes](models/ml_model/naive_bayes_model.pkl)

### **Deep Learning Models**
- [Deeplearning models](models/Deeplearning_models/models.md)

### **Transformer Models**
- [Transformermodes](models/Transformer/models.md)


### **Libraries & Frameworks**
- **Data Processing:** pandas, numpy
- **Machine Learning:** scikit-learn
- **Visualization:** matplotlib, seaborn, wordcloud
- **NLP:** nltk, spaCy
- **Deep Learning:** TensorFlow/Keras
- **Transformers:** Hugging Face Transformers

---

## 📊 Model Evaluation

The models were evaluated using:

- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion Matrix

---
## ⚙️ Deployment Architecture

The final review rating prediction system was deployed using:

- **Flask Backend API**
  - Loads the trained model  
  - Receives review text from the frontend  
  - Returns the predicted rating (1–5 stars)

- **Frontend Interface**
  - Simple UI to input review text  
  - Communicates with Flask API  
  - Displays predicted rating to the user  

This setup enables a complete end-to-end automated rating prediction workflow.

---

## 📂 Application Structure

```bash

amazon-review-system/
├── backend/                 # Python Flask API
│   ├── model/               # Model files (Manually added)
│   ├── api.py               # Main Flask server
│   ├── reviews.json         # JSON Database for reviews
│   └── requirements.txt     # Python dependencies
├── frontend/                # React Application
│   ├── src/
│   │   ├── components/      # React Components (ReviewForm, ProductDetail, etc.)
│   │   └── App.js           # Main layout logic
│   └── package.json
└── README.md                # Documentation

```
---


## 🚀 Setup & Installation

### **1️⃣ Backend Setup (Python)**

Navigate to the backend folder:

```bash
cd backend
pip install -r requirements.txt
python api.py

```
---

Install dependencies:

```bash
pip install -r requirements.txt

```
---

Start the Server:

```bash

python api.py
```
---
The server will start on http://127.0.0.1:5000

###  **Frontend**

Open a new terminal and navigate to the frontend folder

Install dependencies:

```bash

npm install

```
---
Start the React App:
```bash
npm start
```
---
The app will open at http://localhost:3000

---

## 🔌 API Endpoints
---

### Analyze Review (AI Prediction)

**Endpoint:** `POST /api/analyze`

**Body:**
```json
{
  "text": "Great phone with amazing battery life!"
}

```
**Response:**

```bash
{
  "generated_rating": 5
}
```



