# CitiBike Data Warehouse & Predictive Analytics Dashboard

Interactive Web Analytics & Predictive Mining Dashboard for the **Third-Year B.Tech Integrated Data Warehouse, OLAP and Data Mining Project**.

---

## 🚴 Project Overview
- **Project Domain:** Bike Sharing & Urban Micro-Mobility
- **Dataset:** Official Citi Bike Trip Histories (NYC)
- **Period:** January 2025 – June 2025 (H1 2025)
- **Live Tech Stack:** HTML5, CSS3, JavaScript (ES6+), Chart.js, Leaflet.js, FontAwesome

---

## 👥 Project Team & Contributors
- **Samruddhi Mhaske** (PRN: 202401040292)
- **Aastha Pradhan** (PRN: 202401040298)
- **Shravani Desai** (PRN: 202401040299)
- **Gita Solanke** (PRN: 202401040329)

---

## 📊 Dashboard Modules & Features
1. **Executive KPI Overview:** Total Trips (3.7M+ records), Active Stations, Fleet Utilization, Average Duration.
2. **Interactive OLAP Visualizations:** Temporal Demand, Member vs. Casual Riders, Electric Bike Adoption, Spatial Station Imbalance, and Route Network Flows.
3. **Machine Learning & Predictive Mining:**
   - **Simple Linear Regression (SLR):** Baseline single-predictor duration model (`MAE: 5.76 min`, `RMSE: 11.77 min`, `R²: 0.049`).
   - **Multiple Linear Regression (MLR):** 6-feature trip duration model (`MAE: 6.25 min`, `RMSE: 11.66 min`, `R²: 0.067`) with an interactive real-time duration calculator.
   - **Decision Tree Classifier:** Rider type prediction (`Accuracy: 88.58%`, `ROC-AUC: 0.940`) with interactive feature-based classification.
   - **Apriori Association Rule Mining:** Top 10 high-confidence rules discovered (`Lift: up to 2.85x`, `Confidence: up to 88.3%`).
4. **Live Stream & Grafana Telemetry:** ClickHouse + Spark Structured Streaming + Grafana real-time architecture integration.

---

## 🚀 Deployment
This static package is optimized for zero-configuration deployment on **Vercel**, **GitHub Pages**, or **Netlify**.
