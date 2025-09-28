
# 📧 NLP Spam Classification (Enron Dataset)

## 📌 Overview
This project demonstrates how to build an **NLP-based spam detection system** using the **Enron email dataset**. It walks through data loading, cleaning, preprocessing, feature extraction, model training, and evaluation.

The goal is to classify emails as **Spam** or **Ham** (not spam) using **machine learning techniques**.

## 📂 Project Structure
NLP_SPAM_NOSPAM.ipynb   - Main Jupyter Notebook with code, analysis & visualizations  
enron_spam_data.csv      - Dataset containing email Subject, Message, and Spam/Ham label  
README.md               - Project documentation  

## 🛠️ Features
- Data Cleaning – Handle null values, duplicates, and noise  
- Text Preprocessing – Lowercasing, removing numbers/punctuation/special characters  
- Feature Engineering – Convert text into numerical representation (Bag of Words / TF-IDF)  
- Model Building – Train ML models for spam detection  
- Model Evaluation – Accuracy, Confusion Matrix, and classification metrics  

## 🤖 Algorithms Used
The following machine learning algorithms were implemented and compared:
- **Multinomial Naive Bayes**  
- **Logistic Regression**  
- **Support Vector Machine (SVM)**  
- **Random Forest Classifier**

Among these, the **best performing model achieved 98% accuracy** on the test set.

## 📊 Dataset
The dataset used is the **Enron Spam Dataset**, containing:
- **Subject** – Email subject line  
- **Message** – Full email text  
- **Spam/Ham** – Target label (Spam or Ham)  

After cleaning, duplicates and missing data were removed for better model quality.

## 🚀 Installation & Usage
1. Clone the Repository:
   git clone https://github.com/yourusername/NLP_SPAM_NOSPAM.git  
   cd NLP_SPAM_NOSPAM  

2. Install Dependencies:
   pip install -r requirements.txt  

3. Run the Notebook:
   jupyter notebook NLP_SPAM_NOSPAM.ipynb  

## 📈 Results
- Preprocessing significantly improved text quality.  
- Model achieved **98% accuracy** in detecting spam emails.  
- The approach can be extended to production-level spam filtering systems.  

## 🔮 Future Improvements
- Experiment with word embeddings (Word2Vec, GloVe)  
- Try deep learning models (LSTM, BERT)  
- Deploy as a web app or API for real-time email filtering  

## 🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## 📜 License
This project is licensed under the MIT License – see the LICENSE file for details.

