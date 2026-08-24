# Deceptive Opinion Spam Classification

A Natural Language Processing (NLP) machine learning pipeline designed to detect fake, deceptive, or spam reviews. 

As automated bot networks and AI-generated text become more prevalent, data integrity is a critical cybersecurity concern. This project tackles data poisoning by accurately distinguishing between genuine user opinions and deceptive text.

## 🚀 Key Features
* **Textual Data Classification:** Processes and classifies unstructured text data into binary categories (Genuine vs. Deceptive).
* **High-Accuracy Modeling:** Utilizes Scikit-learn to build a robust classification model capable of effectively identifying sophisticated spam patterns.
* **Corpus Utilization:** Trained and validated exclusively on the **Deceptive Opinion Spam Corpus**, a gold-standard dataset for identifying fake reviews.

## 🛠️ Technical Stack
* **Language:** Python
* **Machine Learning:** Scikit-learn
* **Data Manipulation:** Pandas, NumPy
* **Environment:** Google Colab / Jupyter Notebook

## 📊 Model Performance
The classification system was rigorously evaluated against the Deceptive Opinion Spam Corpus, yielding exceptional results:
* **Overall Accuracy:** >90%
* *Demonstrates high precision in filtering out deceptive textual data without heavily penalizing genuine reviews.*

## ⚙️ How to Run
1. Clone the repository:
   `git clone https://github.com/youssefshalaby230/Spam-Review-Classifier.git`
2. Install the required dependencies:
   `pip install pandas numpy scikit-learn`
3. Open the Jupyter Notebook (`Spam_Review_Classifier.ipynb`) to view the preprocessing steps, model training, and evaluation metrics.
