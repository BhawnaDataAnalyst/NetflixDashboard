# 🎬 Netflix Content Analytics Dashboard | Power BI

An end-to-end Power BI project that cleans, models, analyzes, and visualizes a Netflix content catalogue to understand content mix, growth trends, genre distribution, and country-wise presence.

## 📊 Dashboard Overview

This interactive Power BI dashboard provides insights into Netflix's content library through three analytical pages:

- **Netflix Analytics Overview:** Content distribution, KPIs, content additions, and audience ratings.
- **Genre Analysis:** Genre-wise content distribution and comparison of Movies and TV Shows.
- **Country Analysis:** Country-wise content contribution and geographical distribution.

### Dashboard Preview

![Netflix Dashboard Overview](images/overview.png)

---

## 📌 Table of Contents

1. [Business Problem](#-business-problem)
2. [Dataset](#-dataset)
3. [Tools & Skills](#-tools--skills)
4. [Data Cleaning & Preparation](#-data-cleaning--preparation)
5. [Data Model](#-data-model)
6. [DAX Measures](#-dax-measures)
7. [Dashboard Pages](#-dashboard-pages)
8. [Key Insights](#-key-insights)
9. [Business Recommendations](#-business-recommendations)
10. [Repository Structure](#-repository-structure)
11. [How to Use](#-how-to-use)
12. [Future Improvements](#-future-improvements)
13. [Author](#-author)

---

## 🎯 Business Problem

Streaming platforms invest heavily in licensing and producing content. Understanding the composition, geographical distribution, and growth of their content libraries is essential for making informed content strategy decisions.

**Problem Statement:**

As a Content Strategy Analyst, the objective is to analyze the Netflix content catalogue to identify content mix, genre distribution, regional contributions, and potential content gaps. These insights can help decision-makers prioritize licensing and production strategies.

### Key Business Questions

- What is the distribution of Movies and TV Shows in the catalogue?
- How much content was added each year, quarter, and month?
- Which genres dominate the catalogue?
- Which countries contribute the highest number of titles?
- How is content distributed across audience rating categories?
- What are the average movie runtimes and TV show seasons?
- Does the catalogue primarily consist of recent releases or older content?

---

## 📂 Dataset

The project uses an Excel-based Netflix Analytics Practice Dataset containing information about movies and TV shows.

| Dataset Attribute | Details |
|---|---|
| Data Source | Netflix Analytics Practice Dataset (Excel) |
| Total Records | 1,200 |
| Total Columns | 12 |
| Date Added Period | January 2015 – December 2025 |
| Movies | 808 |
| TV Shows | 392 |
| File Format | Excel (.xlsx) |

### Dataset Columns

| Column | Description |
|---|---|
| show_id | Unique ID for each title |
| title | Name of the movie or TV show |
| type | Content type (Movie or TV Show) |
| director | Director's name |
| cast | Actors and cast members |
| country | Country associated with the title |
| date_added | Date the title was added |
| release_year | Original release year |
| rating | Audience content rating |
| duration | Movie runtime or number of seasons |
| listed_in | Genres associated with the title |
| description | Short description of the content |

**Note:** This is a practice dataset. The findings are illustrative and should not be considered representative of Netflix's actual content catalogue.

---

## 🛠 Tools & Skills

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and data visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated columns and analytical measures |
| Microsoft Excel | Source dataset |
| Data Modelling | Star schema and relationship management |

### Skills Demonstrated

- Data Cleaning and Data Transformation
- Exploratory Data Analysis (EDA)
- Data Modelling
- DAX Calculations
- Power Query
- Interactive Dashboard Development
- KPI Development
- Data Visualization
- Business Analysis and Data Storytelling

---

## 🧹 Data Cleaning & Preparation

Data cleaning and transformation were performed using Power Query to improve data quality and prepare the dataset for analysis.

| Step | Action Performed |
|---|---|
| Missing Values | Handled missing values in director (4), cast (3), country (3), rating (3), and duration (2). Used "Unknown" where appropriate. |
| Duration | Split duration into numerical Duration_value and categorical Duration_unit (Minutes/Seasons). |
| Genre Transformation | Split the listed_in column into multiple rows to create a separate Genre_Analysis table. |
| Country Transformation | Split multiple country values into separate rows to create a Country_Analysis table. |
| Rating Classification | Created Rating_Category to group audience ratings into categories such as Kids, Teens, and Mature. |
| Data Types | Corrected date, numerical, and text data types and removed unnecessary whitespace. |
| Date Dimension | Created Dim_date with Date, Month, Month Name, Quarter, and Year columns. |

---

## 🧱 Data Model

A relational data model was created to organize the transformed data and support efficient analysis.

### Data Model Tables

| Table Name | Role | Description |
|---|---|---|
| Netflix_Content | Fact Table | Contains one record per title |
| Genre_Analysis | Bridge Table | Connects show_id with individual genres |
| Country_Analysis | Bridge Table | Connects show_id with individual countries |
| Dim_date | Date Dimension | Calendar table connected to date_added |
| All_Measures | Measures Table | Stores all DAX measures |

### Relationships

- Netflix_Content (1) → Genre_Analysis (*) using show_id.
- Netflix_Content (1) → Country_Analysis (*) using show_id.
- Dim_date (1) → Netflix_Content (*) using Date and date_added.

### Data Model Screenshot

![Netflix Data Model](images/data_model.png)

---

## 🧮 DAX Measures

DAX was used to create measures for calculating KPIs, content distribution, genre analysis, country analysis, and average duration.

### Key Measures

| Measure | Purpose |
|---|---|
| Total Titles | Counts all titles in the catalogue |
| Total Movies | Counts all movies |
| Total TV Shows | Counts all TV shows |
| Movie % | Calculates the percentage of movies |
| TV Show % | Calculates the percentage of TV shows |
| Total Genre | Counts distinct genres |
| Total Countries | Counts distinct countries |
| Title By Genre | Calculates titles associated with each genre |
| Title By Country | Calculates titles associated with each country |
| Content Added | Counts titles added during the selected period |
| Average Movie Duration | Calculates average movie runtime in minutes |
| Average TV Show Duration | Calculates average number of seasons |

### Example DAX Calculations

**1. Total Titles**

```dax
Total Titles = COUNTROWS(Netflix_Content)
```

**2. Total Movies**

```dax
Total Movies =
CALCULATE(
    [Total Titles],
    Netflix_Content[type] = "Movie"
)
```

**3. Movie Percentage**

```dax
Movie % =
DIVIDE(
    [Total Movies],
    [Total Titles]
)
```

**4. Average Movie Duration**

```dax
Average Movie Duration =
CALCULATE(
    AVERAGE(Netflix_Content[Duration_value]),
    Netflix_Content[type] = "Movie"
)
```

**5. Titles by Genre**

```dax
Title By Genre =
COUNTROWS(Genre_Analysis)
```

*Note: These are illustrative DAX examples. Actual measure names and formulas may differ depending on the final Power BI model.*

---

## 📊 Dashboard Pages

The dashboard consists of three interactive analytical pages.

### 1. Netflix Analytics Overview

![Netflix Analytics Overview](images/overview.png)

This page provides a high-level overview of the Netflix content catalogue.

**Key Visualizations:**

- KPI cards displaying total titles, movies, and TV shows.
- Movie and TV Show percentage distribution.
- Average movie runtime and TV show seasons.
- Content addition trends over time.
- Audience rating category distribution.
- Content type comparison.

### 2. Genre Analysis

![Netflix Genre Analysis](images/genre_analysis.png)

This page focuses on understanding genre-wise content distribution.

**Key Visualizations:**

- Number of titles by genre.
- Genre-wise content distribution.
- Movie and TV Show comparison across genres.
- Interactive genre slicers.

### 3. Country Analysis

![Netflix Country Analysis](images/country_analysis.png)

This page analyzes the geographical distribution of Netflix content.

**Key Visualizations:**

- Country-wise title distribution.
- Top contributing countries.
- Total country count.
- Country-level interactive slicers and tables.

### Interactive Features

All dashboard pages include:

- Page navigation buttons.
- Content type slicer.
- Genre slicer.
- Country slicer.
- Year slicer.

These interactive features allow users to explore the dataset from different analytical perspectives.

---

## 🔍 Key Insights

The following insights were identified from the practice dataset:

### 1. Movies Lead the Content Catalogue

Movies account for 808 titles (approximately 67%), while TV Shows account for 392 titles (approximately 33%).

This indicates a higher representation of movies compared to television series.

### 2. Genre Distribution Is Relatively Balanced

Action (163), Adventure (154), Romantic Movies (153), and Sports Movies (153) are among the leading genres.

Anime Features (132) and Stand-Up Comedy (130) have comparatively fewer titles. However, the differences across genres are relatively small.

### 3. Content Is Distributed Across Multiple Countries

The leading countries by title contribution include:

- France: 121 titles
- United States: 112 titles
- United Kingdom: 112 titles
- Italy: 111 titles
- Spain: 109 titles

The distribution indicates contributions from multiple geographical markets.

### 4. Content Additions Show Growth Over Time

The number of titles added each year ranges between 91 and 129, with 2024 recording the highest number of additions at 129 titles.

### 5. Different Content Formats Have Different Duration Profiles

- Average Movie Duration: Approximately 124 minutes.
- Average TV Show Duration: Approximately 4.7 seasons.

### 6. Catalogue Contains a Significant Share of Older Releases

Only approximately 21% of titles were released within two years of being added to the platform.

This suggests that the catalogue contains a considerable proportion of older content.

---

## 💡 Business Recommendations

Based on the analysis, the following recommendations can be considered:

1. **Expand TV Show Content:** With TV Shows representing approximately one-third of the catalogue, increasing series content could help diversify the content mix.

2. **Explore Underrepresented Genres:** Genres such as Anime and Stand-Up Comedy could offer opportunities to diversify the catalogue and target specific audience segments.

3. **Focus on Recent Releases:** Increasing the share of recently released content could help maintain catalogue freshness and audience interest.

4. **Use Historical Trends for Planning:** Analyze yearly and monthly content addition patterns to support future content acquisition and production planning.

5. **Evaluate Regional Opportunities:** Country-wise distribution can help identify markets that may deserve further content investment and licensing research.

---

## 📁 Repository Structure

```text
netflix-powerbi-analysis/
│
├── data/
│   └── Netflix_Analytics_Practice_Dataset.xlsx
│
├── images/
│   ├── overview.png
│   ├── genre_analysis.png
│   ├── country_analysis.png
│   └── data_model.png
│
├── docs/
│   └── Netflix_Dashboard.pdf
│
├── Netflix_Analysis.pbix
│
└── README.md
```

---

## ▶️ How to Use

Follow these steps to explore the project on your local machine.

### Step 1: Clone the Repository

Open your terminal or command prompt and run:

```bash
git clone https://github.com/<your-username>/netflix-powerbi-analysis.git
```

### Step 2: Open the Power BI File

Navigate to the downloaded repository and open:

```text
Netflix_Analysis.pbix
```

### Step 3: Update the Data Source

If Power BI asks for the source file location:

1. Open Power BI Desktop.
2. Go to Transform Data.
3. Select Data Source Settings.
4. Choose Change Source.
5. Browse to the Excel dataset inside the data folder.

### Step 4: Refresh the Data

Click Refresh in Power BI Desktop to load the dataset.

### Step 5: Explore the Dashboard

Navigate through the three dashboard pages and interact with the available slicers, filters, and visualizations.

---

## 🚀 Future Improvements

The project can be enhanced further by incorporating additional datasets and analytical techniques.

- Integrate IMDb ratings or viewership data to measure content performance.
- Add director-wise and cast-wise content analysis.
- Perform time-series forecasting to estimate future content additions.
- Analyze genre trends across different countries.
- Publish the dashboard to Power BI Service.
- Implement scheduled data refresh.
- Develop additional KPIs to evaluate catalogue diversity and content freshness.

---

## 👤 Author

**Bhawna Choudhary**

Aspiring Data Analyst | Power BI | SQL | Excel | Python

- 📧 Email: bhawna660@gmail.com

---

⭐ If you found this project useful, consider giving this repository a star!

**Thank you for visiting!**
