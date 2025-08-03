🚀 AI Echo: Your Smartest Conversational Partner
Sentiment Analysis of ChatGPT User Reviews — NLP, EDA, Machine Learning & Deployment

📌 Project Overview
AI Echo is a smart sentiment analysis system that uses Natural Language Processing (NLP) to automatically analyze and classify user reviews of a ChatGPT-like conversational application.
This project demonstrates how customer feedback can be mined to reveal insights, track satisfaction trends, and drive product improvement.

🎯 Problem Statement
Businesses receive massive amounts of user feedback daily — understanding whether reviews are positive, neutral, or negative is crucial for:

Improving features

Tracking customer satisfaction

Managing brand reputation

Prioritizing complaints for support

Enhancing marketing strategies

AI Echo addresses this by building an end-to-end pipeline that takes raw text reviews and turns them into actionable insights.

🧩 Key Features
Text Cleaning & NLP Preprocessing

Sentiment Classification Model

Exploratory Data Analysis (EDA)

Insight Visualizations

Streamlit Web Dashboard

Model Export for Reuse

⚙️ Tech Stack & Tools
Languages: Python

Libraries: Pandas, NumPy, Scikit-learn, NLTK, Matplotlib, Seaborn, WordCloud

Deployment: Streamlit

Dataset: chatgpt_style_reviews_dataset.xlsx

💡 Project Skills
#NLP
#TextPreprocessing
#EDA
#MachineLearning
#LogisticRegression
#TFIDF
#Visualization
#ConfusionMatrix
#ModelEvaluation
#StreamlitDeployment
#CustomerAnalytics
#SentimentAnalysis

📂 Dataset Explanation
The dataset consists of user reviews with these features:

date: When the review was submitted.

title: Short summary.

review: Full review text — main input for sentiment analysis.

rating (1–5 stars): Indicates user satisfaction.

username: Reviewer ID.

helpful_votes: Number of users who found the review helpful.

review_length: Characters in the review.

platform: Web or Mobile.

language: ISO language code.

location: User’s country.

version: ChatGPT version.

verified_purchase: Indicates if the review is from a paid user.

🔍 Step-by-Step Process
✅ 1️⃣ Data Loading
Imported the Excel dataset into a Colab notebook using pandas for easy data exploration and cleaning.

✅ 2️⃣ Data Preprocessing
Performed essential NLP cleaning steps:

Removed special characters, punctuation, and stopwords.

Tokenized text into individual words.

Applied lemmatization to reduce words to their root form (e.g., “running” → “run”).

Converted all text to lowercase for consistency.

Filled missing values with blanks to prevent errors.

✅ 3️⃣ Sentiment Labeling
Since explicit sentiment wasn’t given, we mapped rating to sentiment:

4–5 stars → Positive

3 stars → Neutral

1–2 stars → Negative

This labeling provides clear supervised learning targets for model training.

✅ 4️⃣ Exploratory Data Analysis (EDA)
Performed visual analysis to answer business questions, such as:

Rating distribution — Are users mostly satisfied?

Word clouds — What do happy vs. unhappy users say?

Helpful votes — How much value do other users find in reviews?

Trends over time — How has sentiment changed with new versions?

Platform & Location — Are there regional or platform-specific issues?

Used Seaborn, Matplotlib, and WordCloud to create clear, actionable visuals.

✅ 5️⃣ Feature Engineering
Converted text to numerical features using TF-IDF Vectorization:

Highlights important words.

Ignores common, less informative words.

Generates a sparse matrix representing each review numerically.

✅ 6️⃣ Model Building
Split the data:

80% Training

20% Testing

Trained a Logistic Regression classifier as a baseline:

Easy to interpret.

Works well for text classification.

Can be swapped with more advanced models (e.g., Random Forest, SVM, LSTM).

✅ 7️⃣ Model Evaluation
Evaluated the model using:

Accuracy: Overall correctness.

Precision & Recall: How well positives/negatives were identified.

F1-Score: Balance of precision and recall.

Confusion Matrix: Visual snapshot of prediction performance.

✅ 8️⃣ Save Model for Deployment
Saved the trained Logistic Regression model and TF-IDF vectorizer as .pkl files for easy reuse in a web app.

✅ 9️⃣ Web Deployment with Streamlit
Built a Streamlit app for an interactive user experience:

Users can type or paste reviews into a text box.

The app cleans, vectorizes, and predicts sentiment instantly.

Displays real-time results (Positive, Neutral, Negative).

Includes example EDA visuals to demonstrate trends and keyword highlights.

📈 Key Business Outcomes
✅ Product teams get clear signals on user sentiment.
✅ Support teams can prioritize complaints.
✅ Marketing teams understand what features delight or frustrate users.
✅ Continuous monitoring helps track brand reputation across updates.

🔑 Project Deliverables
Cleaned, preprocessed dataset.

EDA report with visuals.

Trained sentiment analysis model.

Streamlit dashboard for prediction & insights.

Model performance report.

🤝Created by: Guru prasad V

🏷️ #NLP #EDA #MachineLearning #Streamlit #SentimentAnalysis

📌 Ready to deploy and impress.
✨ Happy Analyzing!
