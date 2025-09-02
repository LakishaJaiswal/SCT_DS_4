# Accident Analysis – EDA & Visualization

This project performs **Exploratory Data Analysis (EDA)** and **visualization** on an Accident dataset.  
The analysis includes:
- Data cleaning & preprocessing
- Distribution of accidents by time, location, severity
- Correlation heatmaps
- Interactive accident location heatmap (using Folium)

---

## 📂 Project Structure
accident-analysis/
│── data/ # (optional) contains dataset if small, otherwise use Kaggle link
│── results/ # generated results like heatmap.html, charts, etc.
│── Accident_EDA.ipynb # main Jupyter notebook
│── README.md # project documentation
│── requirements.txt # dependencies
│── .gitignore # files to ignore in GitHub

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/accident-analysis.git
   cd accident-analysis
python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows
pip install -r requirements.txt
jupyter notebook Accident_EDA.ipynb
