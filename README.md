# Student Dropout Prediction Model

A machine learning project that predicts student dropout and academic success using logistic regression on educational dataset from UCI Machine Learning Repository.

## 📋 Project Overview

This project analyzes student enrollment data to identify key risk factors for dropout and builds a predictive model to identify students at risk of dropping out. The model achieves **83% accuracy** in predicting student outcomes.

## 🎯 Key Findings

1. **Tuition Fee Impact**: Students with unpaid tuition fees have an **88% dropout rate** compared to only **25%** for those with paid fees
2. **Academic Performance**: Students who drop out have notably lower first-semester grades (median ~11) versus those who complete (median ~13)
3. **Model Performance**: The model achieved **95% recall** in identifying students who would successfully continue

## 📊 Dataset

- **Source**: [UCI Machine Learning Repository - Student Dropout Dataset](https://archive.ics.uci.edu/datasets)
- **Format**: ZIP file with semicolon-separated values
- **Selected Features**:
  - Age at enrollment
  - Course
  - Scholarship holder status
  - Tuition fees up to date
  - Curricular units 1st semester grade
  - Target (Dropout status)

## 🔧 Technologies & Libraries

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computations
- **scikit-learn** - Machine learning model (LogisticRegression)
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization

## 📈 Project Workflow

### 1. Data Loading & Preprocessing
- Load dataset from UCI repository
- Select relevant features
- Create binary target variable (Dropout / Not Dropout)
- Handle missing values
- Filter data based on valid ranges

### 2. Feature Engineering
- Encode categorical features using one-hot encoding
- Prepare features (X) and target (y) for model training

### 3. Data Visualization
- Box plot: First semester grades by student status
- Stacked bar chart: Tuition payment status vs dropout percentage

### 4. Model Training & Evaluation
- Split data: 80% training, 20% testing (stratified)
- Train Logistic Regression model
- Calculate accuracy score
- Generate confusion matrix
- Produce classification report

## 📁 Notebook Structure

The project is implemented as a Jupyter notebook (`gdg_ayush.ipynb`) with 5 cells:

1. **Cell 1**: Import libraries and load data
2. **Cell 2**: Data cleaning and missing value handling
3. **Cell 3**: Feature encoding and preparation
4. **Cell 4**: Data visualization
5. **Cell 5**: Model training and evaluation

## 🚀 How to Run

1. Ensure you have Python and required libraries installed:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

2. Open the notebook in Jupyter:
```bash
jupyter notebook gdg_ayush.ipynb
```

3. Run all cells sequentially to:
   - Load and preprocess data
   - Visualize key insights
   - Train the model
   - View performance metrics

## 📊 Model Performance

- **Accuracy**: 83.04%
- **Strong Point**: 95% recall for identifying successful students
- **Limitation**: Misses some actual dropouts due to class imbalance

## 💡 Recommendations

Early intervention strategies should target:
1. **Financial Support**: Address tuition payment issues
2. **Academic Support**: Provide tutoring for students struggling with first-semester grades
3. **Early Warning System**: Implement this model to flag at-risk students early in the semester

## 👤 Author

Created for GDG (Google Developer Group) educational initiative

## 📝 License

This project uses data from UCI Machine Learning Repository. Please refer to the dataset's original terms.

## 🔗 References

- [UCI Machine Learning Repository](https://archive.ics.uci.edu/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [Pandas Documentation](https://pandas.pydata.org/)
