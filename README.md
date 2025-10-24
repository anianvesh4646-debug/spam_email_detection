# Spam Email Detection using Machine Learning

This project classifies emails as *Spam* or *Not Spam* using *Natural Language Processing (NLP)* and *Machine Learning*.

## Technologies Used
- Python  
- Scikit-learn  
- NLP (CountVectorizer)  
- Logistic Regression  
- Google Colab

## How It Works
1. Email text is converted into numerical features using *CountVectorizer*.
2. A *Logistic Regression* model is trained on labeled email data.
3. Saved models:
   - cv.pkl → vectorizer
   - spam_model.pkl → trained ML model

##  Accuracy
The model achieves *~99% accuracy* 

| Metric | Score |
|---------|-------|
| Precision | 1.0 |
| Recall | 0.97 |
| F1-score | 0.98 |


##  Example Predictions
| Input Message | Output |
|----------------|---------|
| "Free entry! Claim your prize now." | SPAM |
| "Hey bro, are we meeting today?" | HAM |


## Files
| File | Description |
|------|--------------|
| spam_detection.ipynb | Jupyter notebook with full code |
| cv.pkl | Saved CountVectorizer |
| spam_model.pkl | Trained ML model |


##  Author
*Ranaveni Anvesh*  
CSE (AI & ML) Student  

[LinkedIn Profile](https://linkedin.com/in/YOUR-LINKEDIN-Ranaveni Anvesh)

If you found this useful, give it a star on GitHub!
