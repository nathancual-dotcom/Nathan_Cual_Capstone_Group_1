# 🏗️ BuildWise — Residential Cost & Schedule Estimator

**BuildWise** is a Python and Streamlit web application built for the **Python for Data & AI Capstone**. It provides benchmark-calibrated Philippine Peso (PHP) construction cost estimates, trade-package cost breakdowns, Critical Path Method (CPM) project schedules, and plain-language AI explanations for Philippine residential building projects.

> **Important Dataset & Scope Notice:** All machine learning models and cost benchmarks in BuildWise are trained on a **SYNTHETIC - Benchmark Calibrated** dataset (`806` projects). Schedules are generated from an **illustrative WBS template** scaled to predicted project duration. Estimates are for educational and preliminary planning purposes only and do **not** represent real-world contractor quotes or engineering sign-offs.

---

## ✨ Key Features

* **ML-Powered Cost & Duration Estimation:**
  * **Cost Model:** Scikit-learn `Ridge` regression pipeline predicting $\log(\text{cost per sqm})$ in PHP, complete with an ~80% cross-validation confidence band (`q10`–`q90`).
  * **Duration Model:** Scikit-learn `GradientBoostingRegressor` pipeline predicting $\log(\text{duration in weeks})$ with an ~80% confidence band.
* **Flexible Project Configuration:**
  * Supports **Single-Detached House**, **Townhouse**, and **Duplex** project types across Philippine provinces.
  * Supports **1 to 9 storeys** and floor areas up to **100,000.0 sqm** with live validation and cautionary warnings for combinations outside the training distribution.
* **Deterministic Trade-Package Cost Breakdown (No ML):**
  * Allocates total estimated cost across 8 construction components (Structural Works, Architectural Finishing, Electrical, Plumbing/Sanitary, Mechanical, Labor, General Requirements, and Other Costs) using historical average shares by Finish Tier and Project Scope.
* **Critical Path Method (CPM) Schedule & Interactive Gantt Chart:**
  * Runs forward/backward CPM passes over a 16-activity WBS template tailored to the selected Project Scope, highlighting **Critical Path** activities (red) and **Flexible/Float** activities (blue) via Plotly.
* **Grounded Plain-Language AI Explainer (`Claude Haiku`):**
  * Uses Anthropic's `claude-haiku-4-5-20251001` at low temperature (`0.1`) to summarize outputs clearly for homeowners and stakeholders.
  * Protected by a strict system prompt, a regex numeric verification guardrail (`numbers_pass_check`) that blocks unverified or hallucinated figures, and an automatic deterministic Python fallback when offline or without an API key.

---

## 📂 Repository Structure

```text
BuildWise-Capstone/
├── app.py                              # Main Streamlit entry point, custom CSS theme, and session state
├── ui_form.py                          # 7-input Streamlit project form and live input validation
├── app_logic.py                        # Prediction wrapper and shared dashboard data contract
├── ai_explainer.py                     # Claude Haiku integration, numeric post-check guardrail, and fallback
├── dashboard.py                        # KPI cards, breakdown table/chart, Plotly Gantt, and AI summary UI
├── buildwise_core.py                   # Single source of truth: validation, ML inference, cost shares, and CPM
├── buildwise_model_card.json           # Model metadata, dataset label, category bounds, and CV error metrics
├── buildwise_cost_model.joblib         # Trained Scikit-learn cost-per-sqm pipeline
├── buildwise_duration_model.joblib     # Trained Scikit-learn project duration pipeline
├── buildwise_component_shares.csv      # Historical cost share lookup table by Finish Tier & Project Scope
├── Additional_Data.xlsx                # Illustrative WBS construction schedule template
├── requirements.txt                    # Python dependencies for local and Streamlit Cloud deployment
├── test_stage1.py                      # Stage 1 environment and BuildWise core engine sanity tests
├── test_stage4.py                      # Stage 4 AI explainer and numeric guardrail unit tests
├── test_stage5.py                      # Stage 5 end-to-end edge-case and hallucination-blocking tests
├── residential_projects.csv            # Cleaned 806-row synthetic benchmark-calibrated training dataset
├── BuildWise_EDA.ipynb                 # Exploratory data analysis and data leakage audit notebook
└── group1_capstone_pipeline_ML.ipynb   # ML model training, cross-validation, and evaluation notebook
```

---

## 🚀 Running Locally (Windows / PowerShell)

1. **Clone the repository and navigate to the project directory:**
   ```powershell
   git clone https://github.com/paulealecmagne/BuildWise-Capstone.git
   cd BuildWise-Capstone
   ```

2. **Create and activate a virtual environment (recommended):**
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. **Install required dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

4. **Run automated verification tests (optional):**
   ```powershell
   python test_stage1.py
   python test_stage4.py
   python test_stage5.py
   ```

5. **Launch the Streamlit application:**
   > **Note:** Ensure `Additional_Data.xlsx` is closed in Microsoft Excel before running so Windows does not lock the file.
   ```powershell
   # Optional: set your Anthropic API key for live Claude Haiku explanations
   $env:ANTHROPIC_API_KEY="sk-ant-your-api-key-here"

   streamlit run app.py
   ```
   Open **`http://localhost:8501`** in your browser. If `ANTHROPIC_API_KEY` is not set, BuildWise automatically uses its built-in deterministic summary generator.

---

## ☁️ Deploying on Streamlit Community Cloud

1. Push your updated project files to the `main` branch on GitHub (`paulealecmagne/BuildWise-Capstone`).
2. Sign in to [Streamlit Community Cloud](https://share.streamlit.io) and click **Create app**.
3. Configure the deployment settings:
   * **Repository:** `paulealecmagne/BuildWise-Capstone`
   * **Branch:** `main`
   * **Main file path:** `app.py`
4. Open **Advanced settings** (or **App settings → Secrets** after deployment) and add your Anthropic API key in TOML format:
   ```toml
   ANTHROPIC_API_KEY = "sk-ant-your-actual-anthropic-api-key"
   ```
5. Click **Deploy!** Any future commits pushed to `main` will automatically redeploy the live application.

---

## 🛠️ Tech Stack

* **Language:** Python 3.11+
* **Data & Machine Learning:** Pandas, NumPy, Scikit-learn, Joblib, OpenPyXL
* **Frontend & Visualization:** Streamlit, Plotly
* **Generative AI Layer:** Anthropic Python SDK (`claude-haiku-4-5-20251001`), HTTPX (`<0.28`)

---

## ⚠️ Disclaimer

This software was developed as a capstone project for academic demonstration. All numerical predictions rely on a synthetic dataset calibrated to general Philippine residential construction benchmarks and illustrative scheduling logic. Always consult licensed Philippine civil engineers, architects, and quantity surveyors for formal project estimates and structural assessments.