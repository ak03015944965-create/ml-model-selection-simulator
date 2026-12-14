# Online ML Model Selection & Evaluation Simulator

**Course:** Artificial Intelligence (Fall 2026) — Assignment 2  
**Department:** Department of Electrical Engineering, The Superior University Lahore  
**Topic:** Development of an Online ML Model Selection and Evaluation Simulator Based on Practical Case Studies  

---

## Live Demo & Deployment
This simulator is built as a zero-dependency, single-page interactive web application (`index.html`) ready for immediate free hosting on **GitHub Pages** (or Netlify / Vercel / Hugging Face Static Spaces).

### How to Deploy on GitHub Pages in 60 Seconds
1. Create a new public repository on GitHub (e.g., `ml-model-selection-simulator`).
2. Upload `index.html` and `README.md` to the root of the repository.
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)** and click **Save**.
4. Open your live public link: `https://<your-username>.github.io/ml-model-selection-simulator/`.

---

## Core Architecture & Features

### 1. Case-Study Bank & Visual Panel (Scenario 1)
- **32 Practical Case Studies** spanning both **Classification** and **Regression**:
  - **12 Electrical Engineering & Smart Systems Cases:** Substation transformer dissolved-gas fault detection, residential smart-meter load forecasting, solar PV output estimation, overcurrent relay trip verification, PCB solder joint optical inspection, wearable IMU tremor classification, SCADA alarm log routing, EV Li-Ion battery SoH estimation, induction motor bearing fault diagnosis, RF impedance matching selection, HV insulator flashover risk, and power-quality harmonic classification.
  - **20 General Industry & Healthcare Cases:** ICU sepsis early warning, warehouse heating cost, SMS spam filtering, loan compliance rules, breast cancer biopsy classification, wine cultivar fingerprinting, e-commerce sentiment routing, wheat crop yield, telecom churn, clinical triage rules, optical digit recognition, botanical morphology, IT ticket routing, fleet fuel consumption, steel slab defect inspection, bug severity triage, insurance claim audit rules, tablet dissolution QC, acoustic bird call ID, and data-center cooling demand.
- **Balanced Algorithm Coverage:** Every required algorithm (**Linear Regression, Naive Bayes, Decision Tree, Random Forest, KNN, SVM**) is the optimal solution **5 to 6 times** across the 32-case bank.
- **Visual Panel:** Features a dynamic SVG **ML Pipeline Diagram** (`Data Profile → Preprocessing → Stage 1: Model → Stage 2: Eval`) that updates in real time alongside a **Feature Geometry & Decision Boundary Scatter Plot**.

### 2. Stage 1 — Model Selection & Deterministic Checking Rules (Scenario 2)
- Evaluates the user's chosen **Task Type** and **Algorithm** against **7 explicit suitability rules**:
  1. **Task Type Compatibility** (Classification vs. Continuous Regression)
  2. **Dataset Scalability** ($O(N \cdot d)$ inference cost in KNN and $O(N^2)$ kernel cost in SVM on large datasets)
  3. **Feature Type Handling** (Sparse high-dimensional Text vs. Mixed categorical/numeric vs. Continuous numeric)
  4. **Linearity vs. Non-Linearity** (High structural bias of plain Linear Regression on non-linear curves)
  5. **Interpretability Requirements** (White-box auditability of Decision Trees/Linear Regression vs. black-box ensembles/kernels)
  6. **Prediction Latency Limits** (Strict $<5\text{ ms}$ real-time constraints vs. lazy distance search)
  7. **Noise & Imbalance Robustness** (Variance sensitivity of single Decision Trees and unregularized KNN under heavy sensor noise)

### 3. Stage 2 — Evaluation & Problem Diagnosis Module (Scenario 3)
- Dynamically computes all metrics directly from raw confusion matrices (`TP, FN, FP, TN`) or raw regression residual sums (`N, Σ|e|, SS_res, SS_tot`)—zero hard-coded metric outputs:
  - **Classification:** Accuracy, Precision, Recall, F1-Score, and Train–Test Accuracy Gap.
  - **Regression:** MAE, RMSE, $R^2$, and Train–Test $R^2$ Gap.
- Injects **5 distinct ML failure modes** across the case bank:
  1. **Underfitting (High Bias)**
  2. **Overfitting (High Variance)**
  3. **Class Imbalance** (High Accuracy masking low minority Recall)
  4. **Unscaled Features** (Feature magnitude distortion in KNN and RBF SVM)
  5. **Data Leakage** (Post-event or target-derived features inflating test performance)

---

## AI Coding Assistant Disclosure
In accordance with assignment guidelines:
- An AI coding assistant (Gemini) was used to help structure the HTML/CSS layout, organize the 32 case-study JSON objects, and implement the DOM rendering functions in `index.html`.
- All analytical checking rules (`evaluateRules()`), mathematical metric formulas (`Accuracy, Precision, Recall, F1, MAE, RMSE, R²`), case-study domain constraints, and diagnostic explanations were verified against course principles and manual hand calculations.
