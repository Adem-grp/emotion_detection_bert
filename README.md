# 😄 Emotion Classification with BERT

This project demonstrates **emotion detection** using modern **BERT transformers** alongside traditional **TF-IDF NLP preprocessing**.  
It includes **training**, **evaluation**, **model saving**, and **visualization** for easy future inference.

---

## 🗂 Dataset
- CSV files: `training.csv`, `validation.csv`, `test.csv`  
- Columns: 
  - `text` → input sentences  
  - `label` → emotion category  
- Emotion mapping:
  - 0: 😢 Sadness
  - 1: 😄 Joy
  - 2: ❤️ Love
  - 3: 😡 Anger
  - 4: 😨 Fear

---

## 🧹 Preprocessing
- Lowercasing, stripping whitespace, removing punctuation  
- Tokenization & lemmatization using NLTK  
- Stopwords removal  
- TF-IDF vectorization demonstrates classical NLP workflow  
- BERT tokenizer prepares input for transformers  

---

## 🤖 Model
- `BertForSequenceClassification` (bert-base-uncased)  
- Labels: 5  
- Optimizer: `AdamW`, learning rate 2e-5  
- Scheduler: Linear with warmup  
- Device: GPU if available  

---

## 🏋️ Training
- Batch size: 16  
- Max sequence length: 64 tokens  
- Epochs: 3  
- Training loss recorded per epoch  
- Test evaluation separated from training for efficiency  

---

## 📊 Evaluation
- Metrics: **Accuracy, Precision, Recall, F1-score**  
- Evaluation performed **after all epochs** to reduce runtime  
- Reported using **classification report** format  
- Designed for **efficiency and reproducibility**  

---

## 💾 Model Saving
- Model weights saved after training  
- Reloadable for inference without retraining  

---

## 🎨 Visualization
- Training loss per epoch plotted to track learning progress  
- Clear visual comparison of model improvement  

---

## 📝 Notes & Highlights
- TF-IDF preprocessing demonstrates classical NLP knowledge  
- BERT implementation shows modern transformer pipeline  
- Test evaluation **decoupled from training** for faster experimentation  
- Fully reproducible, simple, and extendable for future projects  
- Designed for clarity, maintainability, and easy adaptation to other datasets
