# 📊 Student Satisfaction Survey Analysis

This project analyzes the feedback data collected from students on various aspects of their academic experience, aiming to evaluate satisfaction levels across different courses and identify areas for improvement.

---

## 📁 Dataset Description

- **Total Rows:** 580
- **Columns:**
  - SN
  - Total Feedback Given
  - Total Configured
  - Questions
  - Weightage 1–5
  - Average/Percentage
  - Course Name
  - Basic Course

The dataset contains responses to standardized feedback questions rated on a 1–5 weightage scale.

---

## 🔧 Technologies Used

- **Python**
- **Pandas** for data manipulation
- **NumPy** for numerical operations
- **Matplotlib** & **Seaborn** for visualization
- **Jupyter Notebook** for analysis

---

## 📊 Key Steps Performed

1. **Data Loading & Cleaning**
   - Imported CSV using `pandas.read_csv`
   - Converted `Average/ Percentage` column into numeric `Average`
   - Checked for nulls and duplicates (none found)

2. **Descriptive Statistics**
   - Summary statistics using `df.describe()`
   - Histogram of average scores shows positive feedback trend

3. **Visualizations**
   - 📈 **Histogram** of average scores
   - 📉 **Bar chart**: Average feedback per basic course
   - 🔢 **Frequency bar chart**: Weightage scores across all responses
   - 🧮 **Average score per course** with ranking

4. **Observations**
   - Highest feedback scores were mostly 5 (positive skew)
   - Top-rated courses: B.A., B.Com (Banking & Insurance), M.Sc IT
   - Lower-rated: M.Sc Data Science, B.VOC Food Tech

---

## 🔍 Insights & Recommendations

- **High performing programs** (e.g., BA, BCom) can offer benchmarks for teaching quality and student engagement.
- **Underperforming programs** (e.g., MSc Data Science) may need curriculum review, enhanced teaching practices, or further investigation through focused feedback.

---
