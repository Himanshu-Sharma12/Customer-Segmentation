# 🛍️ Customer Segmentation using K-Means Clustering

An unsupervised Machine Learning web application that segments customers based on their purchasing habits, income levels, loyalty scores, and demographics using **K-Means Clustering** with an intuitive **Streamlit** user interface.

Customer segmentation enables businesses to categorize their customer base into distinct cohorts to personalize marketing campaigns, optimize pricing, boost retention, and enhance customer lifetime value (CLV).

---

## 📌 Badges

![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.x-FF4B4B.svg?logo=streamlit&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E.svg?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458.svg?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

---

## 🎯 Key Highlights & Features

- **Interactive Streamlit Web Interface**: Input customer profiles on the fly using intuitive numeric inputs and dropdown selectors.
- **Unsupervised K-Means Model**: Utilizes a trained K-Means clustering algorithm (`kmeans_model.pkl`) to assign customers to distinct behavioral groups.
- **Automated Feature Standardization**: Scales continuous numeric features (`age`, `annual_income`, `purchase_amount`) with `StandardScaler` fitted against baseline customer purchasing behaviors.
- **Geographic One-Hot Encoding**: Converts categorical regional divisions (`East`, `North`, `South`, `West`) into binary feature vectors.
- **Instant Cluster Assignment**: Displays assigned cluster segments immediately upon execution.

---

## 🏗️ Architecture & ML Workflow

```
┌─────────────────────────────────┐
│     User Input (Streamlit)      │
│  Age, Income, Spend, Loyalty... │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│      Feature Preprocessing      │
│  - One-Hot Encode Region        │
│  - StandardScaler Normalization │
│    (Age, Income, Purchase Amt)  │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│  K-Means Model (kmeans_model)   │
│      Cluster Assignment         │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│       Streamlit Dashboard       │
│   "Customer belongs to Cluster" │
└─────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend UI** | [Streamlit](https://streamlit.io/) | Interactive dashboard and real-time form inputs |
| **Machine Learning** | [Scikit-Learn](https://scikit-learn.org/) | K-Means clustering algorithm & StandardScaler |
| **Data Processing** | [Pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/) | Dataframe manipulation and feature engineering |
| **Data Visualization** | [Seaborn](https://seaborn.pydata.org/) | Exploratory data analysis |
| **Language** | [Python 3.9+](https://www.python.org/) | Application codebase |

---

## 📊 Dataset & Features

The model is trained on **Customer Purchasing Behaviors** (`Customer Purchasing Behaviors.csv`), utilizing the following core attributes:

| Feature | Description | Range / Values |
|---|---|---|
| `age` | Customer's age in years | 10 – 100 |
| `annual_income` | Annual earnings in USD | $0 – $1,000,000 |
| `purchase_amount` | Average transaction spend | $0 – $100,000 |
| `loyalty_score` | Brand loyalty rating | 0.0 – 10.0 |
| `purchase_frequency` | Number of transactions per period | 0 – 1,000 |
| `region` | Geographical location | `East`, `North`, `South`, `West` |

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python 3.9 or higher installed on your system.

```bash
python --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/Himanshu-Sharma12/Customer-Segmentation.git
cd Customer-Segmentation
```

### 2. Set Up a Virtual Environment (Optional but Recommended)

```bash
# On macOS / Linux
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app_kmeans.py
```

Open your browser at `http://localhost:8501` to test customer segmentation.

---

## 📁 Repository Structure

```
Customer-Segmentation/
├── Customer Purchasing Behaviors.csv  # Reference dataset for scaling and fitting
├── app_kmeans.py                      # Streamlit application and inference logic
├── kmeans_model.pkl                   # Pre-trained K-Means clustering model
├── requirements.txt                   # Project package dependencies
└── README.md                          # Comprehensive documentation
```

---

## 💡 How It Works

1. Enter customer attributes such as age, annual income, transaction amount, loyalty score, and purchase frequency.
2. Select customer geographical region (`East`, `North`, `South`, `West`).
3. Click **"Predict Cluster"** to standardize the numeric variables and predict which behavioral cluster the customer belongs to.

---

## 👨‍💻 Author

**Himanshu Sharma**  
- **GitHub**: [@Himanshu-Sharma12](https://github.com/Himanshu-Sharma12)  
- **Repository**: [Customer-Segmentation](https://github.com/Himanshu-Sharma12/Customer-Segmentation)

---

## 📄 License

This repository is available for educational and portfolio demonstration purposes.
