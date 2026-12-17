# build-a-bi-dashboard-using-google-looker-studio-and-bigquery
For as long as business intelligence (BI) has been around, visualization tools have played an important role in helping analysts and decision-makers quickly get insights from data.  In this lab, you step into the shoes of a tree services manager for a large city.

In this lab, you step into the shoes of a tree services manager for a large city. Your mission: build a powerful dashboard using Data Studio and BigQuery to uncover valuable insights hidden within your large tree service usage logs. This dashboard helps you make informed, data-backed decisions to optimize your operations.

Why is this important? Visualizations turn raw data into actionable insights. With a well-designed dashboard, you'll quickly identify trends, spot potential issues, and make strategic choices that can improve efficiency and service quality. This lab assumes some familiarity with BigQuery and Data Studio. 

For more information, review the background documentation
- BigQuery concepts: https://cloud.google.com/bigquery/docs/concepts
- Data Studio overview: https://cloud.google.com/looker-studio

## Objectives
In this lab, you will learn how to:

- Upload queryable data to BigQuery.
- Create a reports dataset in BigQuery.
- Run one-time queries in BigQuery and schedule queries.
- Create a report in Data Studio using BigQuery data.

## Solution overview
Typically, a dashboard shows an aggregated view of usage — it doesn't need details all the way to the level of an order ID, for instance. So, to reduce query costs, you first aggregate your needed logs into another dataset called "Reports" then create a table of aggregated data.

You query the table from the Looker dashboard. This way, when your dashboard is refreshed, the reporting dataset queries process less data. Since usage logs from the past never change, you only refresh new usage data into the Reports dataset.

![Solution Overview](images/solution-overview.png)

### Task 1. Upload queryable data
1. In the Google Cloud console, in the Navigation menu (Navigation menu icon), click **BigQuery**.
   
The BigQuery console opens.

3. Click **Add Data** in the **Explorer** section. In the left pane, click **Public Datasets**.
4. Search for "trees" and press **Enter**.
5. Click **Street Trees**, then click **View Dataset**.
   
A new tab opens, a new project called **bigquery-public-data** is added to the Explorer panel:

![bigquery-public-data](images/bigquery-public-data.png)

> **Note**: If the new project `bigquery-public-data` doesn't appear in the Explorer panel, then click on **+ ADD DATA > Star a project by name (under Additional sources) > Enter project name** (bigquery-public-data) and **STAR**.

### Task 2. Create a reports dataset in BigQuery
Next you create a new dataset called Reports in your project. A separate dataset has a couple of benefits: it reduces the amount of data queried by the dashboard, and it removes unnecessary access to your source datasets by users who are only interested in aggregated data.

1. Click **View actions** (view actions icon) next to your Qwiklabs project ID (`Project ID`) and select **Create dataset**.
2. Set **Dataset ID** to **Reports**.

Leave the other options at their default values.

3. Click **Create dataset**.

### Task 3. Query the dashboard data
In this section, you run a one-time query to pull the data for the last year, summarizing:

- The number of trees planted each month
- Which species of trees were planted
- Who the caretaker of the trees is
- Address of the planted trees
- Tree site information

1. Open the Query editor by clicking SQL query (SQL query icon) on the top of the BigQuery console.

2. Add the following to the Query Editor:
 ```sql
 SELECT
   TIMESTAMP_TRUNC(plant_date, MONTH) as plant_month,
    COUNT(tree_id) AS total_trees,
    species,
    care_taker,
    address,
    site_info
  FROM
    `bigquery-public-data.san_francisco_trees.street_trees`
  WHERE
    address IS NOT NULL
    AND plant_date >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 365 DAY)
    AND plant_date < TIMESTAMP_TRUNC(CURRENT_TIMESTAMP(), DAY)
  GROUP BY
    plant_month,
    species,
    care_taker,
    address,
    site_info
```

3. In the Query action bar, click **Edit > Query settings**.

  - Select **Set a destination table for query results**.
  - For **Dataset name**, type **Reports** and then select the **Reports** dataset you created earlier.
  - For **Table Id**, type **Trees**.
  - For **Destination table write preference**, select **Write if empty**.

Because you specified a **Table name** and selected the **Write if empty** preference, the query creates a table if the table does not already exist.

4. Accept the other default settings and click **Save**.

5. Click **Run** to run the query.

6. When the query completes, you can view its results in the **Query results** section.

### Task 4. Schedule a query in BigQuery
To keep your dashboard up-to-date, you can schedule queries to run on a recurring basis. Scheduled queries must be written in **standard SQL** (https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax), which can include **Data Definition Language (DDL)** (https://cloud.google.com/bigquery/docs/data-definition-language) and **Data Manipulation Language (DML)** (https://cloud.google.com/bigquery/docs/reference/standard-sql/data-manipulation-language) statements. The query string and destination table can be parameterized, allowing you to organize query results by date and time.

Now you add a query that checks each day for new data. When new trees are planted, you'll get the additional stats updated directly into the **reports.trees** table.

1. Open a new **Query Editor** tab and run the following query to pull incremental data into the `reports.trees` table on a daily basis using the scheduled query feature:
```sql
SELECT
 TIMESTAMP_TRUNC(plant_date, MONTH) as plant_month,
  COUNT(tree_id) AS total_trees,
  species,
  care_taker,
  address,
  site_info
FROM
  `bigquery-public-data.san_francisco_trees.street_trees`

WHERE
  address IS NOT NULL
  AND plant_date >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
  AND plant_date < TIMESTAMP_TRUNC(CURRENT_TIMESTAMP(), DAY)
GROUP BY
  plant_month,
  species,
  care_taker,
  address,
  site_info
```

2. Click **Schedule** to open the **Export as scheduled query** page. Set the following:

  - **Name for scheduled query**: Update_trees_daily
  
  - **Schedule options**:
    **Repeat frequency**: Hours
    **Repeat frequency**: 1 hour

3. In the **Destination for query results** section, select **Set a destination table for query results** and set the following:

  - **Dataset**: type **Reports**, then select the **Reports** dataset you created earlier.
  
  - **Table id**: Trees
  
  - **Destination table write preference**: **Append to table** so it doesn't overwrite existing data.

4. Click **Save**.

5. Click through the dialogs to choose the student account and allow the BigQuery Data Transfer Service to access your Google account. Next, agree to replace your query.

> **Note**: If you run the query, you won't see any new results because they haven't occurred yet.

### Task 5. Create new data sources in Data Studio
In this task, you build your dashboard using the tree data you've just aggregated with Data Studio.

1. Open a new tab in your browser and go to **Data Studio** (https://datastudio.google.com/).

2. Click **Create** in the top left, then click **Report**.

3. Enter your **Country**, any company name, and agree to terms and conditions.

4. Click **Continue**.

5. Select **No** for all email offers, then click **Continue**.

### Task 6. Create a new report in Data Studio
1. In the **Add data to report** dialog, click **BigQuery**, then click **Authorize**. For the account to utilize the data, select the student user credentials associated with your lab instance.

Now you'll use the BigQuery connector to connect to the **reports.trees** table.

2. Select your **Recent Projects > `Project ID` > Reports > Trees**.

3. Click **Add**, then click **Add to Report**.

Now you can create charts using the data in this table.

4. Click on **Add a chart** dropdown and select the type you want. In this example, you can see the following types of charts:
  - Stacked column bar graph showing for each species of tree, the number planted each month and the name of the caretaker who planted them.
  - A scorecard showing the total number of trees added last year.
  - A pie chart showing the percent distribution of trees planted by their species.
  - A table chart along with a bar graph representing the number of trees planted by site.

![Dashboard](images/dashboard-solution.png)
