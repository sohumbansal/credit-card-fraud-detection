# 💳 Payment Fraud Analytics Platform

An end-to-end **Credit Card Fraud Detection and Analytics Platform** that combines machine learning, REST APIs, SQL databases, and interactive business intelligence dashboards to detect fraudulent transactions in real time.

The system enables financial institutions to classify incoming transactions, maintain historical fraud logs, and monitor fraud trends through dynamic Power BI dashboards.

---

# 🚀 Key Features

- Real-time credit card fraud prediction using Machine Learning
- REST API built with Flask for online transaction scoring
- MySQL integration for storing prediction history
- Interactive Power BI dashboards for fraud analytics
- Responsive web interface for transaction submission
- Model optimization using GridSearchCV
- Modular architecture for easy deployment and scalability

---

# 🏗️ System Architecture

```
User
   │
   ▼
Flask Web Application
   │
   ▼
Machine Learning Model
   │
   ├────────► Fraud Prediction
   │
   ▼
MySQL Database
   │
   ▼
Power BI Dashboard
```

---

# 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming | Python |
| Machine Learning | Scikit-learn, Random Forest |
| Backend | Flask |
| Database | MySQL |
| Data Processing | Pandas, NumPy |
| API Testing | Postman |
| Visualization | Power BI |
| Model Optimization | GridSearchCV |

---

# 📂 Project Structure

```
credit-card-fraud-detection/

├── app.py
├── appsql.py
├── config.py
├── sql/
│   ├── create_table.sql
│   └── data.sql
├── models/
├── notebooks/
├── templates/
├── images/
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/sohumbansal/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Database

Update the MySQL credentials inside **config.py**

```python
DB_CONFIG = {
    "host": "localhost",
    "user": "root",
    "password": "password",
    "database": "fraud",
    "port": 3306
}
```

### Initialize Database

```bash
mysql -u root -p < sql/create_table.sql
mysql -u root -p < sql/data.sql
```

### Run the Application

```bash
python app.py
```

Open

```
http://127.0.0.1:5000
```

---

# 📡 REST API

### Endpoint

```
POST /predict
```

### Sample Request

```json
{
    "amt":281.06,
    "city_pop":885,
    "lat":35.99,
    "long":-81.72,
    "merch_lat":36.43,
    "merch_long":-81.17,
    "unix_time":1325466397,
    "category":"grocery_pos"
}
```

### Sample Response

```json
{
    "prediction":"Fraud"
}
```

API endpoints were validated using **Postman** before deployment.

---

# 📊 Business Intelligence Dashboard

Power BI dashboards provide insights into fraud activity using data stored in MySQL.

### Dashboard Highlights

- Fraud vs Legitimate Transactions
- Merchant Category Analysis
- Geographic Fraud Distribution
- Transaction Trends
- Customer Demographics
- Time-based Fraud Patterns

The dashboards automatically reflect newly predicted transactions stored in the database.

---

# 📈 Model Performance

| Metric | Score |
|---------|------:|
| Accuracy | 99.59% |
| ROC-AUC | 99.20% |
| Precision | 99.90% |
| Recall | 99.69% |
| F1 Score | **99.79%** |

Model Used:

- Random Forest Classifier
- 200 Estimators
- Balanced Class Weights
- Hyperparameter tuning using GridSearchCV

---

# 📸 Application Preview

The project includes:

- Flask Web Interface
- REST API Testing (Postman)
- System Architecture Diagram
- Power BI Dashboards
- Fraud Analytics Reports

---

# 💡 Future Enhancements

- Docker Deployment
- CI/CD Pipeline
- JWT Authentication
- Real-time Streaming with Kafka
- Cloud Deployment (AWS / Azure)
- Model Monitoring Dashboard

---

# 📚 Skills Demonstrated

- Machine Learning
- Fraud Detection
- REST API Development
- SQL Database Design
- Data Visualization
- Business Intelligence
- ETL Pipeline
- Flask Development
- Power BI
- Postman
- MySQL
- Python
- Scikit-learn

---

# ⭐ Resume Highlights

- Built an end-to-end fraud analytics platform integrating Machine Learning, Flask APIs, MySQL, and Power BI.
- Developed automated fraud prediction pipelines with persistent transaction logging and interactive dashboards.
- Optimized a Random Forest classifier using GridSearchCV, achieving **99.79% F1-score** on highly imbalanced transaction data.
- Designed REST APIs for real-time fraud prediction and validated endpoints using Postman.

---

## License

Apache 2.0
