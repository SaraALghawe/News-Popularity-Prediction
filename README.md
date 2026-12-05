# News-Popularity-Prediction
📰 Which News Will Go Viral?

Predicting Online News Popularity Using Machine Learning

📌 Project Overview

This project explores the factors that influence online news popularity and uses Machine Learning classification models to predict whether a news article is likely to receive a High or Low number of shares.

The project uses the UCI Online News Popularity Dataset, which contains approximately 39,644 articles published on Mashable, along with 58 predictive features describing their content, structure, and publication characteristics.

The main goal is to build a complete Data Science pipeline, from data exploration and preprocessing to model training, evaluation, and comparison.

🎯 Objectives

- Explore the characteristics and distribution of online news popularity.
- Identify features associated with higher article engagement.
- Apply feature selection techniques to identify the most informative variables.
- Train and evaluate different Machine Learning classification models.
- Compare model performance using multiple evaluation metrics.
- Predict the popularity category of an unseen news article.

🛠️ Technologies & Libraries

- Python – Main programming language.
- Pandas & NumPy – Data manipulation and numerical computing.
- Matplotlib & Seaborn – Data visualization and exploratory analysis.
- Scikit-learn – Feature selection, model training, and evaluation.
- Google Colab / Jupyter Notebook – Development environment.

📊 Dataset

Source: "UCI Machine Learning Repository – Online News Popularity" (https://archive.ics.uci.edu/dataset/332/online+news+popularity)

The dataset includes:

- Approximately 39,644 online news articles.
- 58 predictive features.
- The number of shares ("shares") as the original popularity indicator.

The original numerical target was transformed into a binary classification target:

- High (1): Articles with shares greater than or equal to the median.
- Low (0): Articles with shares below the median.

🔬 Project Workflow

The project follows a structured Machine Learning workflow:

1. Data Loading & Exploration

- Load the dataset from the UCI repository.
- Inspect dataset dimensions, data types, and missing values.
- Examine descriptive statistics.
- Explore the distribution of article shares.

2. Data Cleaning & Preprocessing

- Remove unnecessary columns ("url" and "timedelta").
- Identify and remove invalid records.
- Create a binary target variable based on the median number of shares.

3. Exploratory Data Analysis (EDA)

- Analyze correlations between features and popularity.
- Investigate the relationship between news categories and popularity.
- Explore publication weekday patterns.
- Examine the influence of images, videos, and hyperlinks.

4. Feature Selection

- Apply Mutual Information to measure the statistical dependency between features and the target.
- Select the top 25 features.
- Perform feature selection using only the training data to prevent data leakage.

5. Model Training

Three classification approaches were used:

Model| Description
Dummy Classifier| Baseline model for performance comparison
Random Forest| Ensemble learning using multiple decision trees
Logistic Regression| Linear classification model with feature scaling

6. Model Evaluation & Comparison

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curves

Feature importance and Logistic Regression coefficients were also analyzed to understand the contribution of different variables to model predictions.

📈 Results & Key Findings

The experiments showed that:

- The distribution of article shares is highly right-skewed.
- Social Media articles showed a higher proportion of popular articles in the exploratory analysis.
- Saturday had the highest observed popularity rate among the weekdays examined.
- Mutual Information and Random Forest feature importance identified informative features, although their rankings differed.

Model Performance

Model| Accuracy
Logistic Regression| 64.15%
Random Forest| 66.50%
The Random Forest model achieved the highest accuracy in this experiment, outperforming Logistic Regression by 2.35 percentage points.

These results represent a single train/test split and should not be interpreted as a guarantee of performance on future news articles.

💡 Key Learning Outcomes

Through this project, I practiced:

- Building an end-to-end Data Science pipeline.
- Performing Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Understanding feature-target relationships.
- Applying Mutual Information for feature selection.
- Preventing data leakage through proper train/test separation.
- Training and comparing classification models.
- Interpreting model performance and feature importance.
- Understanding the difference between statistical association and causation.

⚠️ Limitations & Future Improvements

News popularity depends on several external factors that are not fully represented in the dataset, such as current events, publisher audience size, and social media distribution.

Potential improvements include:

- Incorporating richer textual representations of news articles.
- Adding more information about publishers and their audiences.
- Using precise publication timestamps and current-event indicators.
- Performing temporal validation on newer articles.
- Exploring additional classification algorithms and hyperparameter tuning.
- Improving probability calibration and conducting further error analysis.

An important ethical consideration is ensuring that popularity prediction does not encourage sensationalist content at the expense of accurate and meaningful journalism.

📁 Repository Structure

News-Popularity-Prediction/
│
├── Sara_Alghawi_News_Popularity.ipynb
│
└── README.md

👩‍💻 Author

Sara Alghawi

Informatics Engineering Student | AI Specialization

Interested in Artificial Intelligence, Machine Learning, and Data Science.

---

This project was completed as a practical Machine Learning assignment focused on understanding and implementing an end-to-end Data Science workflow.
