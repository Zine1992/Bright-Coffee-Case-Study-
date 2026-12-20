<img width="736" height="1104" alt="_Every Sip Tells A Story_ _ Cozy Coffee Poster Graphic" src="https://github.com/user-attachments/assets/cab88b47-c566-4c48-9ac6-57ebc8fca16a" />

# Bright-Coffee-Case-Study-
Analysing CEO Sales Trade

An analysis and dashboard of sales across three New York coffee shops, **1 January to 30 June 2023**.

**Dataset:** 149,116 transactions | **Revenue:** $698.8K | **Units sold:** 214,470 | **Average sale:** $4.69

---

<a id="contents"></a>
<img src="assets/headings/contents.svg" alt="Contents" width="900">

- [Objective](#objective)
- [Project overview](#project-overview)
- [Key findings](#key-findings)
- [Quick start](#quick-start)
- [Build the dashboard in each tool](#build-the-dashboard-in-each-tool)
- [Data dictionary](#data-dictionary)
- [Method](#method)
- [Recommendations](#recommendations)

---

<a id="objective"></a>
<img src="assets/headings/objective.svg" alt="Objective" width="900">

Understand how Bright Coffee Shop performs by month, store, product and time of day, and turn that into clear actions to grow revenue.

<a id="project-overview"></a>
<img src="assets/headings/project-overview.svg" alt="Project overview" width="900">

The cleaned dataset is analysed in Python, summarised in Excel, presented in PowerPoint, and shown in an interactive dashboard. Paste-ready files are included for building the same dashboard in Power BI, Databricks and Looker Studio.

<a id="key-findings"></a>
<img src="assets/headings/key-findings.svg" alt="Key findings" width="900">

| Area | Finding |
|---|---|
| Growth | Monthly revenue grew from $81.7K in January to $166.5K in June (+104%). February dipped to $76.1K, then every month beat the last. |
| Products | Coffee (38.6%) and tea (28.1%) make up two thirds of revenue. Bakery (11.8%) and drinking chocolate (10.4%) bring the top four to 89%. |
| Stores | Hell's Kitchen $236.5K, Astoria $232.2K, Lower Manhattan $230.1K, all within 3% of each other. Lower Manhattan earns the most per sale ($4.81). |
| Time of day | 7:00 to 10:59 brings in 45.8% of revenue (8:00 to 10:59 alone is about 37%). Sales halve after 11:00 and stay flat near $40K per hour until 18:00. |
| Top product | Barista Espresso is the best seller at about $91K (13% of revenue). |
| Long tail | Branded, loose tea, flavours and packaged chocolate are each under 2% of revenue. |

<a id="quick-start"></a>
<img src="assets/headings/quick-start.svg" alt="Quick start" width="900">

**View the dashboard locally:** double-click `index.html`. It needs an internet connection because the charts load the Chart.js library from a CDN.

**Use the filters:** pick a store, category or month from the drop-downs. The monthly, category and store charts ignore their own filter so you can still compare. Click **Reset filters** to start again.

**Check your numbers:** with no filters the dashboard should show $698,812 revenue, 149,116 transactions, 214,470 units and a $4.69 average sale.

<a id="build-the-dashboard-in-each-tool"></a>
<img src="assets/headings/build-the-dashboard-in-each-tool.svg" alt="Build the dashboard in each tool" width="900">

Each file is written step by step for beginners. Open the file and follow it from the top.

| Tool | File | What you do |
|---|---|---|
| Power BI | `powerbi/PowerBI_Bright_Coffee_Dashboard.txt` | Paste the Power Query script into the Advanced Editor, add 9 DAX measures, then drag fields to build the report page. |
| Databricks | `databricks/Databricks_Bright_Coffee_Dashboard.py` | Import as a notebook, set `FILE_PATH` to your uploaded CSV, click Run all, then add the `bc_sales` tables to a Dashboard. |
| Looker Studio | `looker_studio/LookerStudio_Bright_Coffee_Dashboard.txt` | Upload the CSV to Google Sheets, connect it, add 5 calculated fields, then insert the charts. |

<a id="data-dictionary"></a>
<img src="assets/headings/data-dictionary.svg" alt="Data dictionary" width="900">

| Column | Description |
|---|---|
| `transaction_id` | Unique ID for each sale |
| `transaction_date` | Date of sale, format M/D/YYYY |
| `transaction_time` | Time of sale, format H:MM:SS |
| `transaction_qty` | Number of items sold |
| `store_id` | Store ID number |
| `store_location` | Astoria, Hell's Kitchen or Lower Manhattan |
| `product_id` | Product ID number |
| `unit_price` | Price of one item in dollars |
| `product_category` | Group such as Coffee, Tea, Bakery |
| `product_type` | More detailed group such as Barista Espresso |
| `product_detail` | Specific product name |

**Columns added by the dashboards**

| Column | How it is made |
|---|---|
| `revenue` | `transaction_qty * unit_price` |
| `sales_date` | `transaction_date` converted to a real date |
| `hour` | Hour taken from `transaction_time` |
| `month` | Year and month of the sale |
| `daypart` | Early (before 7), Morning rush (7 to 10), Midday (11 to 14), Afternoon (15 to 18), Evening (19+) |

<a id="method"></a>
<img src="assets/headings/method.svg" alt="Method" width="900">

1. Start from the cleaned CSV (no missing values or duplicate transaction IDs found).
2. Calculate revenue for each transaction.
3. Summarise by month, store, category, hour, weekday and product type.
4. Build charts and the interactive dashboard from those summaries.
5. Write recommendations from the patterns found.

<a id="project-plan"></a>
<img src="assets/headings/project-plan.svg" alt="Project plan" width="900">

See [PROJECT_PLAN.md](PROJECT_PLAN.md) for the task list, status table and suggested timeline.

<a id="recommendations"></a>
<img src="assets/headings/recommendations.svg" alt="Recommendations" width="900">

1. **Protect the morning rush.** Schedule extra staff and pre-stock for 7:00 to 10:59.
2. **Raise bakery sales.** Bundle pastries with espresso and chai at the morning peak.
3. **Fill the afternoon.** Test offers between 11:00 and 18:00, where revenue is flat.
4. **Review the long tail.** Trim or reposition products that each make under 2% of revenue.

---

*Revenue = quantity x unit price. Period: 1 Jan to 30 Jun 2023.*
