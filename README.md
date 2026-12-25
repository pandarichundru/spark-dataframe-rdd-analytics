# Big Data Log Analysis Using Apache Spark

This project demonstrates unstructured web server log data processing using Apache Spark's DataFrame and RDD APIs. It was developed as part of the Big Data Analytics coursework.

## 📌 Project Overview

The notebook performs end-to-end analysis on raw server logs, extracting key fields and conducting both statistical and exploratory analyses. It visualizes the results using PySpark and Matplotlib.

## 🧰 Technologies Used

- Apache Spark (DataFrame & RDD APIs)
- PySpark SQL
- Python (pandas, matplotlib)
- Jupyter Notebook


## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/pandarichundru/spark-dataframe-rdd-analytics.git
   cd spark-dataframe-rdd-analytics
   ```

2. **Install dependencies**
   PySpark needs a Java runtime:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   Open `spark-dataframe-rdd-analytics.ipynb` and run the cells in order.

The notebook was written for Google Colab and reads `web.log` from Google Drive. The log is not in this repository. To run it elsewhere, skip the `drive.mount` cell and point `data_path` at your own log file. The last two cells convert the original coursework file to HTML and can be skipped.

## 🔍 Key Features

- Converts raw log text to structured DataFrame using regex.
- Uses SQL queries for aggregation and filtering.
- Visualizes insights (top hosts, traffic stats, status code distribution).
- RDD transformations for low-level log byte analysis.

## 📊 Sample Analyses

- Top 3 hosts with highest average response size.
- Distribution of bytes in replies over time.
- Most frequently accessed URLs with status 200.
- HTTP version-wise total byte usage using RDDs.

## 📘 Author

**Pandari Naga Veera Sainath Chundru**  


## 📜 License

This project is for academic purposes only. Contact the author for reuse permissions.
