# 📊 Data Science Assignment – Web3 Trading

This repository contains my solution for the **Data Science Assignment** from the Web3 Trading Team.  
The objective of the assignment was to analyze how **trader behavior** (PnL, trade size, leverage, etc.) aligns or diverges from the **Bitcoin Fear & Greed Index**.

---

## 📂 Folder Structure

```
ds_nitinpatil/
├── notebook_1.ipynb         # Main Google Colab notebook
├── csv_files/               # Cleaned & processed datasets
│   ├── cleaned_trader_data.csv
│   └── merged_data.csv
├── outputs/                 # Visualization outputs
│   ├── sentiment_distribution.png
│   ├── pnl_distribution.png
│   └── trade_size_boxplot.png
├── ds_report.pdf            # Final summary report
└── README.md                # Project documentation
```

---

## 🚀 Steps Performed

1. **Data Loading**  
   - Trader data (`historical_data.csv`)  
   - Sentiment data (`fear_greed_index.csv`)  

2. **Data Cleaning & Preparation**  
   - Parsed timestamps (`dd-mm-YYYY HH:MM`)  
   - Extracted `date_only` for daily alignment  
   - Merged trader data with sentiment classification  

3. **Exploratory Data Analysis (EDA)**  
   - Market sentiment distribution (Fear vs Greed)  
   - PnL distribution across sentiment states  
   - Trade size distribution during Fear vs Greed  

4. **Insights**  
   - Average PnL compared between Fear & Greed  
   - Average Trade Size differences  
   - Number of trades per sentiment  

---

## 📊 Key Results

- **Fear vs Greed Distribution** → Shows how often the market is in fear vs greed mode.  
- **PnL Distribution** → Profits and losses behave differently under Fear vs Greed.  
- **Trade Size Distribution** → Traders adjust trade size depending on sentiment.  

---

## 📁 How to Run

Open the Colab notebook here:  
👉 [notebook_1.ipynb](https://colab.research.google.com/drive/1k6pSabBWmCRRYsQfdMs-n23XnjW48JS5?usp=sharing)  

Steps:  
1. Open the notebook in Colab.  
2. Upload datasets when prompted:  
   - `historical_data.csv`  
   - `fear_greed_index.csv`  
3. Run all cells – processed CSVs and visual outputs will be saved automatically into:  
   - `csv_files/`  
   - `outputs/`  

---

## 📄 Report

See **`ds_report.pdf`** for a concise explanation of:  
- Objective  
- Methodology  
- Key Findings & Insights  

---

## ✅ Requirements

- Python 3.x  
- Google Colab or Jupyter Notebook  
- Libraries:  
  ```bash
  pandas
  matplotlib
  seaborn
  ```

---

✍️ **Author**: ds_nitinpatil  
