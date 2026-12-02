# 🚗 Traffic Accident Hotspot Detection and Severity Prediction

## 📌 Project Overview 



Traffic Accident Hotspot Detection and Severity Prediction is a Machine Learning-based project that analyzes US traffic accident data to identify accident-prone geographical regions and predict accident severity.

The project uses **K-Means Clustering** to identify accident hotspots and **Random Forest Classification** to predict accident severity based on environmental, geographical, and time-related factors.

It also generates interactive geographical visualizations to help understand accident patterns and high-risk zones.

## 🎯 Project Objectives

- Analyze historical traffic accident data.
- Identify accident-prone geographical locations.
- Discover accident patterns based on time and weather conditions.
- Classify geographical clusters into Low, Medium, and High Risk.
- Predict accident severity using Machine Learning.
- Visualize accident hotspots using interactive maps.
- Provide safety recommendations based on accident patterns.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Clustering | K-Means |
| Classification | Random Forest, Logistic Regression |
| Imbalanced Data Handling | SMOTE |
| Geographical Visualization | Folium |
| Model Persistence | Joblib |
| Development Environment | Jupyter Notebook, VS Code |

## 📂 Dataset

**Dataset:** US Accidents March 2023

The project uses the `US_Accidents_March23.csv` dataset.

- Records analyzed: 300,000
- Original features: 46
- Features used for model training: 8

Important attributes include:

- Accident Severity
- Start Time
- Latitude and Longitude
- Weather Condition
- Visibility
- Temperature
- Humidity
- Wind Speed

## ⚙️ Project Workflow

### 1. Data Collection and Preprocessing

- Loaded 300,000 accident records.
- Selected relevant features for analysis.
- Identified missing values.
- Handled missing numerical values using median imputation.
- Replaced missing weather conditions with "Unknown".
- Converted accident timestamps into datetime format.
- Extracted Hour, DayOfWeek, and Month features.

### 2. Exploratory Data Analysis (EDA)

Performed data analysis to understand accident patterns.

- Accident severity distribution.
- Number of accidents by hour.
- Identification of peak accident hours.
- Analysis of environmental and weather-related factors.

**Key Finding:** The peak accident hour in the analyzed dataset was 8 AM.

### 3. Accident Hotspot Detection Using K-Means

Applied K-Means clustering to geographical coordinates (latitude and longitude).

- Number of clusters: 8
- Algorithm: K-Means
- Random State: 42

The algorithm groups accident locations into geographical zones to identify accident-prone regions.

### 4. Cluster Risk Analysis

Calculated risk scores using accident frequency and average accident severity.

**Risk Score = Average Severity × Accident Count**

Clusters were classified into three categories:

- High Risk
- Medium Risk
- Low Risk

**Key Finding:** Cluster 0 was identified as the most accident-prone cluster, with 73,194 recorded accidents and a High Risk classification.

### 5. Accident Severity Prediction

Implemented Machine Learning classification models.

**Random Forest Classifier**
- Number of estimators: 100
- Train-test split: 80:20
- Stratified sampling
- SMOTE for handling class imbalance

**Logistic Regression**
- Used as a comparison model.
- Maximum iterations: 1000.
- Balanced class weights.

The models predict accident severity using eight features, including time, weather conditions, and geographical cluster information.

### 6. Model Evaluation

Evaluated the classification model using:

- Accuracy Score
- Classification Report
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Cross-Validation

Feature importance analysis was also performed to identify influential prediction factors.

### 7. Geographical Visualization

Used Folium to generate interactive maps.

**Generated Visualizations:**

- Accident Hotspot Map
- Accident Heatmap
- Risk-level visualization using color-coded geographical markers.

Risk categories:
- 🔴 Red – High Risk
- 🟠 Orange – Medium Risk
- 🟢 Green – Low Risk

### 8. Severity Prediction Function

Developed a prediction function that accepts:

- Hour
- Month
- Day of Week
- Visibility
- Temperature
- Humidity
- Wind Speed
- Geographical Cluster

The trained Random Forest model returns the predicted accident severity.

## 📊 Model Performance

| Model | Accuracy |
|---|---:|
| Random Forest | 64.99% |
| Logistic Regression | 24.55% |

**Best Performing Model:** Random Forest Classifier.

Random Forest achieved better test accuracy than Logistic Regression in this experiment.

The reported Random Forest cross-validation accuracy was approximately 85.79%. This is a separate evaluation result from the 64.99% test accuracy and should be interpreted accordingly.

## 🔍 Key Project Findings

- Total accident records analyzed: 300,000.
- Geographical clusters identified: 8.
- Peak accident hour: 8 AM.
- Most accident-prone cluster: Cluster 0.
- Highest-risk cluster: Cluster 0.
- Most influential feature reported: Humidity.
- Best-performing classification model: Random Forest.

## 📁 Project Structure

```text
Accident_Project/
│
├── data/
│   └── US_Accidents_March23.csv
│
├── notebooks/
│   └── new accident.ipynb
│
├── outputs/
│   ├── accident_severity_model.pkl
│   ├── cluster_risk_analysis.csv
│   ├── final_heatmap.html
│   └── review1_hotspot_map.html
│
├── src/
│
├── main.py
│
├── README.md
│
└── .gitignore
```

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Traffic-Accident-Hotspot-Detection.git
```

### 2. Navigate to the Project Directory

```bash
cd Traffic-Accident-Hotspot-Detection
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn folium joblib jupyter
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `notebooks/new accident.ipynb` and execute the cells sequentially.

**Note:** Ensure the dataset is available in the `data/` directory and the notebook's relative file paths match the project structure.

## 🌟 Future Enhancements

- Develop a web-based dashboard for accident analysis.
- Integrate live traffic and weather data.
- Improve model performance through hyperparameter tuning.
- Explore advanced geographical clustering techniques.
- Deploy the prediction model using Flask or FastAPI.
- Develop a real-time accident risk monitoring system.


---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.
