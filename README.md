<div align="center">

<img src="art/banner.svg" alt="765,138 requests walked into a web server. Spark asked them where they were going." width="100%">

### A server never forgets. *It just mumbles.*

Every visit leaves one line of text. This notebook turns those lines into answers,<br>
first with DataFrames and SQL, then with plain RDDs.

## [Open the notebook](spark-dataframe-rdd-analytics.ipynb)

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-PySpark-e0a63a)
![Notebook](https://img.shields.io/badge/Jupyter-notebook-14110d)
![Coursework](https://img.shields.io/badge/MSc-coursework-c9bda5)

</div>

<br>

<img src="art/line-1.svg" alt="What the log said: real output from the notebook" width="100%">

| Question | Answer |
|---|---|
| How many requests did the SQL part read? | **765,138** |
| What is a typical reply? | About **50 KB**, half are smaller and half larger |
| Which version of HTTP won? | Nobody. Three versions, almost exactly a third each |
| How often did the server fail? * | **7.15%** of requests ended in status 500 |
| How many 2022 lines carried an unusual behaviour warning? * | **177,981** |
| Where did everyone go? * | Everywhere. Ten sections, about **300,000** hits each |

<sub>Every number is read from the saved output in the notebook. Rows marked * come from the RDD part, whose saved counts add up to about 3 million requests, so it seems to have run on a larger log.</sub>

<br>

<img src="art/line-2.svg" alt="How it was asked: DataFrames, SQL and RDDs" width="100%">

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#e0a63a", "primaryTextColor": "#14110d", "primaryBorderColor": "#8a6420", "lineColor": "#c08a2a"}}}%%
flowchart LR
    L([web.log]) -->|one regular expression| D([DataFrame])
    D --> S([Spark SQL]) --> C([Charts])
    D --> R([RDD]) -->|map, filter, reduceByKey| C
```

One line goes in like this:

```text
94.79.228.218 - - [05/May/2023:13:37:41] "PUT /machine-learning/frontend-frameworks-comparison/ HTTP/2.0" 201 12453 Potential issue detected.
```

and comes out as host, timestamp, method, URL, version, status, bytes and message.

<details>
<summary><b>What to look for in the notebook</b></summary>
<br>

| Part | You will see |
|---|---|
| Task 1, DataFrames and SQL | A window function ranking hosts by reply size, quartiles, subqueries |
| Task 2, RDDs | The same kind of question answered with `map`, `filter` and `reduceByKey` |
| The last part | Legal, social, ethical and professional notes on log data |

</details>

<br>

<img src="art/line-3.svg" alt="Ask it yourself: bring your own web.log" width="100%">

PySpark needs a Java runtime.

```sh
git clone https://github.com/pandarichundru/spark-dataframe-rdd-analytics.git
cd spark-dataframe-rdd-analytics
pip install -r requirements.txt
jupyter notebook spark-dataframe-rdd-analytics.ipynb
```

> [!NOTE]
> The notebook was written for Google Colab and reads `web.log` from Google Drive. The log is not in this repository. To run it elsewhere, skip the `drive.mount` cell and point `data_path` at your own file. The last two cells convert the original coursework file and can be skipped.

## Small print

By Pandari Naga Veera Sainath Chundru, for the Big Data Analytics module. For academic purposes only. Please ask before reusing it.

<div align="center"><br>

*200 OK. Thanks for visiting.*

**[Back to my station](https://github.com/pandarichundru)**

</div>
