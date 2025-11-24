# 📺 YouTube Video Views Prediction

[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/) [![Streamlit](https://img.shields.io/badge/Streamlit-App-orange)](https://streamlit.io/) [![Machine Learning](https://img.shields.io/badge/ML-LinearRegression-green)](https://scikit-learn.org/stable/modules/linear_model.html)

---

## 🔹 Project Overview

This project predicts the **number of views a YouTube video may receive** using **video metadata** and historical engagement metrics.  
It helps content creators estimate **future video performance** based on features like duration, publish time, engagement metrics, and more.  

---

## 📊 Features Used

| Feature | Description |
|---------|-------------|
| ⏱️ `duration` | Video length in seconds |
| 📝 `title_length` | Number of characters in the title |
| 🏷️ `tags_length` | Number of tags used |
| 📅 `published_year` | Year of publishing |
| 📅 `published_month` | Month of publishing |
| 📅 `published_day` | Day of publishing |
| ⏰ `published_hour` | Hour of publishing |
| ⏰ `published_minute` | Minute of publishing |
| ⏰ `published_second` | Second of publishing |
| 👍 `likes_log` | Log-transformed likes count |
| 💬 `comments_log` | Log-transformed comments count |
| ❤️ `like_ratio_log` | Log-transformed like ratio |
| 📈 `engagement_score_log` | Log-transformed engagement score |

**Target:**  
- 👁️ `views_log` (log-transformed views)

---

## ⚙️ Project Steps

### 1️⃣ Data Collection

- Used **YouTube Data API v3** to fetch:
  - Video ID  
  - Published date & time  
  - Views, likes, comments  
  - Title, tags, duration  
- Fetched **200+ videos per channel** using `nextPageToken`.

### 2️⃣ Feature Engineering

- Converted `published` column to **datetime** and extracted:
  - Year, Month, Day, Hour, Minute, Second
- Calculated:
  - `like_ratio = likes / views`  
  - `engagement_score = (likes + comments) / views`
- Applied **log-transform** to skewed features:  
  `views`, `likes`, `comments`, `like_ratio`, `engagement_score`

### 3️⃣ Model Building

- Used **Linear Regression / Ridge Regression**  
- Controlled **overfitting** using **L2 regularization**  
- Evaluation metrics:
  - **MAE**: 0.0423  
  - **MAPE**: 0.32%  
  - **RMSE**: 0.0496  
  - **R² Score**: 0.9924  

### 4️⃣ Model Validation

- Residual analysis confirmed **errors are randomly distributed**  
- **5-fold cross-validation** ensured robust generalization

### 5️⃣ Deployment (Streamlit App)

- Created a **front-end app** using Streamlit:
  - User inputs video features via sidebar  
  - App predicts **expected views**  
  - Converts **log-predicted values** back to original scale  

**Run the app:**

```bash
streamlit run app.py
