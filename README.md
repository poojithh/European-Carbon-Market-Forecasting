# EU Carbon Market Forecasting System

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-%23FF4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

> **European carbon allowance forecasting | Power generation costs | Trading strategy backtesting**

**Guguloth Sai Poojith** | BTech Mechanical Engineering | IIT Madras | Class of 2027

[LinkedIn](https://www.linkedin.com/in/sai-poojith-58901a29a/) | [Email](mailto:me23b106@smail.iitm.ac.in) | [Source repository](https://github.com/wyne1/carbon-market-forecasting)

## 🌟 Overview

**When does a rise in carbon prices make gas cheaper to run than coal?**

At IIT Madras, I study how efficiently machines convert energy into useful work. In this case study, I apply that perspective to European electricity markets. A plant that burns more fuel per unit of electricity can face a larger carbon bill even when its output stays the same.

The original project forecasts auction prices under the European Union Emissions Trading System (EU ETS). My worked example translates a change in the price of European Union Allowances (EUAs) into a change in generation costs.

### Key capabilities

* 🧠 **Forecasting** combines convolutional and LSTM models with a seven day forecast horizon
* 📊 **Market analysis** draws on more than 80 features, including volatility, momentum and seasonal patterns
* 📈 **Backtesting** tracks simulated positions, returns and drawdowns
* 🖥️ **Streamlit dashboard** displays forecasts and historical performance
* 📄 **Reporting** exports PDF reports and CSV files, with optional MongoDB storage

## 🏗️ Architecture

```mermaid
flowchart TD
    A[Auction prices] --> D[Align data by date]
    B[Trader positioning] --> D
    C[Options and ICE data] --> D
    D --> E[Build features and time windows]
    E --> F[Convolutional model]
    E --> G[LSTM model]
    F --> H[Price forecasts]
    G --> H
    H --> I[Strategy backtest]
    H --> J[Streamlit dashboard]
    I --> K[PDF and CSV reports]
    H --> L[Optional MongoDB storage]
```

## ⚡ Market Analysis

### Worked example

Suppose the price of a European Union Allowance (EUA) rises from **€70 to €75 per tonne of CO₂**. At the starting price, coal costs €2/MWh less to run than gas. Fuel prices, plant efficiencies and other operating costs stay constant.

| Plant | Assumed tonnes of CO₂ per MWh | Carbon cost at €70/t | Carbon cost at €75/t | Increase |
| --- | ---: | ---: | ---: | ---: |
| Gas | 0.36 | €25.20/MWh | €27.00/MWh | €1.80/MWh |
| Coal | 0.90 | €63.00/MWh | €67.50/MWh | €4.50/MWh |

Each €1/t rise in the allowance price adds €0.54/MWh more to coal costs than to gas costs. Coal loses its €2/MWh advantage after a rise of about €3.70/t. Starting from €70/t, the switching threshold is **€73.70/t**.

### Sample morning note

> At €75/t, gas would be cheaper than coal by €0.70/MWh for the two plants in this scenario. That margin is narrow. A rise of more than €0.70/MWh in gas generation costs relative to coal would reverse the result. I would check both fuel quotes before revising the power market view.

### Market indicators

| Indicator | What I would check |
| --- | --- |
| EUA auction clearing price | How far is the latest auction price from the switching threshold? |
| Auction cover ratio | How did the volume bid compare with the volume offered at recent auctions? |
| Gas and coal prices | After allowing for plant efficiency, how much does each fuel cost per MWh of electricity? |
| Trader positioning | When was the latest report published, and was it available when the model ran? |
| Model disagreement | Do the convolutional model and the LSTM place allowance prices on opposite sides of the threshold? |

### Scenario results

The starting cost gap determines whether the same €5/t carbon move changes which plant is cheaper.

| Initial coal advantage | Lower cost plant at €75/t | Remaining advantage |
| ---: | --- | ---: |
| €2.00/MWh | Gas | €0.70/MWh |
| €2.70/MWh | Equal cost | €0.00/MWh |
| €4.00/MWh | Coal | €1.30/MWh |

These figures describe operating costs for two plants. Estimating the wholesale electricity price would also require demand, available generation and grid constraints.

## 📈 Performance Metrics

The original software supports historical simulations. The figures above are scenario calculations. I have not independently reproduced the model accuracy or trading returns.

| Metric | Question it answers |
| --- | --- |
| Mean absolute error | By how many euros per tonne did the forecast miss on average? |
| Signed error | Did the model tend to overestimate or underestimate auction prices? |
| Maximum drawdown | How far did simulated equity fall from its previous peak? |
| Win rate | What share of closed trades earned a profit? |

### Validation plan

The original project uses more than 80 features and produces forecasts over seven days. I would evaluate the models against the most recent published auction price.

| Test | Method |
| --- | --- |
| Information available at forecast time | Match reports to publication times and exclude auction results released after each forecast. |
| Forecast accuracy | Move forward through time and report mean absolute error in €/t for each horizon. Score only dates with an observed auction price. |
| Commercial relevance | Hold fuel assumptions fixed and compare the cheaper plant implied by each forecast with the one implied by the realised allowance price. Report ties separately. |
| Error near the threshold | Inspect cases where a small forecast error changed the plant ranking. Compare the frequency and size of these errors across models. |

## 🚀 Quick Start

### Installation on Windows

Open PowerShell in the folder where you want to store the repository. These commands follow the supplied project documentation and use a local Python environment.

```powershell
git clone https://github.com/wyne1/carbon-market-forecasting.git
cd carbon-market-forecasting
python -m venv venv
.\venv\Scripts\python.exe -m pip install pandas numpy tensorflow streamlit matplotlib seaborn pymongo ta-lib ta scikit-learn reportlab Pillow openpyxl
.\venv\Scripts\python.exe install_pdf_deps.py
```

Before running the analysis, check that the workbook selected in `config.py` exists. The original documentation lists `data/latest_data_jul.xlsx`. Check its last observation date before interpreting a forecast.

### Open the dashboard

```powershell
.\venv\Scripts\python.exe -m streamlit run app2.py
```

### Run the analysis and generate a report

```powershell
.\venv\Scripts\python.exe run_analysis.py
```

### Rebuild a PDF from existing results

```powershell
.\venv\Scripts\python.exe generate_pdf.py
```

## 📁 Project Structure

```text
carbon-market-forecasting/
├── app2.py
├── automated_pipeline.py
├── config.py
├── run_analysis.py
├── generate_pdf.py
├── install_pdf_deps.py
├── data/
├── models/
├── notebooks/
├── output_plots/
└── utils/
    ├── dataset.py
    ├── smart_preprocessing.py
    ├── windowgenerator.py
    ├── model_utils.py
    ├── prediction_utils.py
    └── backtesting.py
```

### Where to inspect the analysis

* `utils/dataset.py` and `utils/smart_preprocessing.py` handle feature construction and auction dates
* `utils/windowgenerator.py` defines the observation and prediction windows
* `utils/model_utils.py` and `utils/prediction_utils.py` contain model and forecast logic
* `utils/backtesting.py` contains the trading simulation
* `output_plots/` holds generated charts, reports, performance metrics and trade logs

