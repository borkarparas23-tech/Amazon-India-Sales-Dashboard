# Amazon India Sales Dashboard (Python)

**Internship project | Sapphire IQ | Data Analytics / Business Intelligence**

A Python-based dashboard project focused on presenting Amazon India business performance in a clear, management-friendly format. The project brief asks for a consolidated view of sales, profit, products, orders, payment methods, fulfilment, and geographic performance.

> **Project status:** This repository is a submission-ready structure and documentation pack. Add your actual Python source code, dataset (only if you are allowed to share it), and dashboard screenshots before publishing. No sales figures or analytical findings are invented in this README.

## Business objective

Build an easy-to-understand dashboard that helps a non-technical manager monitor business performance and use the findings to support decisions.

## Dashboard scope

The internship brief defines four areas:

### 1. Overall sales and profit performance
- Total sales and total profit
- Total orders and units sold
- Average order value (AOV)
- Profit margin
- Monthly sales and profit trend

### 2. Category and product performance
- Category-wise sales, profit, and units sold
- Top 10 products by sales
- Identify high-performing categories/products and products that may need attention

### 3. Order status and revenue loss
- Delivered, shipped, returned, and cancelled orders
- Return rate and cancellation rate
- Category-wise returns and cancellations

### 4. Payment, fulfilment, and geographic performance
- Sales and profit by payment method
- Sales and profit by fulfilment method
- State-wise sales, profit, and orders

## Technology

- **Language:** Python
- **Python packages:** Add the exact libraries used by your implementation to `requirements.txt` (for example, pandas, NumPy, Plotly, Matplotlib, Streamlit, or Dash only if your code imports them).
- **Dashboard framework:** Add the framework you actually used.

Do not list tools here unless you used them in the project.

## Repository structure

```text
Amazon-India-Sales-Dashboard/
├── README.md
├── requirements.txt
├── .gitignore
├── src/                    # Add your Python dashboard/source files
├── data/                   # Add permitted sample/public data, if shareable
├── screenshots/            # Add screenshots of your completed dashboard
└── docs/
    ├── project-requirements.pdf
    ├── project-requirements-summary.md
    ├── project-report-template.md
    └── github-submission-checklist.md
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Amazon-India-Sales-Dashboard.git
cd Amazon-India-Sales-Dashboard
```

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

Add the packages your project actually uses to `requirements.txt`, then run:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Add your data and run the dashboard

Place the permitted dataset in the location expected by your code, and update any file paths or configuration values. Then use the run command for your dashboard framework. Examples:

```bash
python src/app.py
```

For a Streamlit project, the command is commonly:

```bash
streamlit run src/app.py
```

Use only the command that matches the actual entry-point file and framework in your project.

## Screenshots

Add clear screenshots of the actual dashboard to `screenshots/`. Recommended images:

1. `01-overview.png` – overall sales and profit KPIs/trends
2. `02-products.png` – category and product performance
3. `03-order-status.png` – delivered, shipped, returned, and cancelled orders
4. `04-payment-geography.png` – payment, fulfilment, and state-wise performance

Only include screenshots that reflect your completed dashboard. Avoid exposing personal, confidential, or licensed information.

## Data and responsible sharing

Before uploading a dataset, check the internship instructions and your permission to redistribute it. If the source data is confidential, licensed, or supplied only for evaluation, do **not** publish it. Instead, document the expected file name, columns, and steps needed to obtain the data, or use an approved anonymised/sample dataset.

Never upload passwords, API keys, access tokens, `.env` files, or private credentials.

## What to include before submission

- [ ] Actual Python source code and the correct dashboard entry point
- [ ] `requirements.txt` containing the exact dependencies used
- [ ] Dataset or a safe sample dataset, only when redistribution is permitted
- [ ] Screenshots of the completed dashboard
- [ ] Updated run instructions and data-file path
- [ ] Project report / insights based on your actual analysis
- [ ] No confidential information, secrets, or unnecessary generated files

## Project reference

The original Sapphire IQ assignment brief is included in `docs/project-requirements.pdf`. It specifies the business objective and the four dashboard areas described above.

## Author

**Paras Borkar**  
Internship project – Sapphire IQ
