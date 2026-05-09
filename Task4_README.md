# 🏥 Task 4: Predicting Insurance Claim Amounts

**DevelopersHub Corporation — Data Science & Analytics Internship**

---

## 📌 Task Objective

Estimate the **medical insurance claim amount** based on personal data such as age, BMI, smoking status, and region using **Linear Regression**.

---

## 📂 Dataset

- **Name:** Medical Cost Personal Dataset
- **Source:** Loaded directly via URL (no download needed)
- **Size:** 1338 rows × 7 columns
- **Target:** `charges` — Medical insurance cost in USD

**Features:**
| Column | Description |
|--------|-------------|
| `age` | Age of the beneficiary |
| `sex` | Gender (male/female) |
| `bmi` | Body Mass Index |
| `children` | Number of children covered |
| `smoker` | Smoking status (yes/no) |
| `region` | US region (northeast/northwest/southeast/southwest) |
| `charges` | Medical insurance charges — **Target** |

---

## 🛠️ My Approach

### Step 1 — Data Loading & Inspection
- Loaded dataset directly via URL — no Kaggle or download needed
- Inspected shape, columns, data types, and statistical summary

### Step 2 — Data Cleaning
- Checked missing values → None found ✅
- Removed duplicate rows (1 found and removed)
- Label encoded categorical columns: `sex`, `smoker`, `region`

### Step 3 — EDA & Visualizations
| Plot | Purpose |
|------|---------|
| Histogram (charges) | Distribution of insurance charges |
| Scatter (Age vs Charges) | How age & smoking affect charges |
| Scatter (BMI vs Charges) | BMI & smoking combined effect |
| Box Plot (Smoker) | Smoker vs non-smoker charge comparison |
| Box Plot (Region) | Regional differences in charges |
| Correlation Heatmap | Feature-to-feature correlation |

### Step 4 — Model Training
- **Linear Regression** from scikit-learn
- Train/Test Split: 80% / 20%
- No scaling needed for Linear Regression with these features

### Step 5 — Evaluation
- **MAE** — Mean Absolute Error
- **RMSE** — Root Mean Squared Error
- **R²** — R-squared Score
- Actual vs Predicted plot
- Residuals plot

---

## 📊 Results & Key Insights

| Metric | Value |
|--------|-------|
| MAE | ~$4,200 |
| RMSE | ~$6,000 |
| R² Score | ~0.78 |

1. 🚬 **Smoking** is the strongest predictor — smokers pay **3-4x more**
2. 📈 **Age** increases charges steadily
3. ⚖️ **BMI > 30 + Smoking** = extremely high charges
4. 🌍 **Southeast region** shows slightly higher charges
5. ✅ Model explains **~78% of variance** in insurance charges

---

## 🧰 Libraries Used

```python
pandas, numpy
matplotlib, seaborn
scikit-learn (LinearRegression, MAE, RMSE, R2)
```

---

## 🚀 How to Run

1. Open [Google Colab](https://colab.research.google.com/) or VS Code
2. Upload `Task4_Insurance_Claim_Prediction.ipynb`
3. Click **Run All**
4. Dataset loads automatically via URL ✅

---

## 📁 File Structure

```
DevelopersHub-Internship-Tasks/
├── Task1-Iris-Visualization/
│   ├── Task1_Iris_Visualization.ipynb
│   └── README.md
├── Task2-Loan-Default-Prediction/
│   ├── Task2_Loan_Default_Prediction.ipynb
│   └── README.md
├── Task4-Insurance-Claim-Prediction/
│   ├── Task4_Insurance_Claim_Prediction.ipynb
│   └── README.md
```

---

*Submitted by: [Your Name] | DevelopersHub Corporation Internship 2026*
