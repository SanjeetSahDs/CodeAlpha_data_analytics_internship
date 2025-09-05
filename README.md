# 📚 **Book Data Analysis**

This project was completed during the **CodeAlpha Data Analytics Internship**. It involves **scraping book data** from an online e-commerce platform, conducting **data analysis** to uncover trends and insights, and **visualizing key findings**.

---

## 🛠️ **Project Workflow**

### 🔍 **Web Scraping**
- Utilized `requests` and `BeautifulSoup` libraries to extract book details (Title, Price, Rating, Availability) from [Books to Scrape](http://books.toscrape.com).
- Collected data across all pages available on the website.
- Stored the extracted data in a list of dictionaries for further analysis.

### 📥 **Data Import and Initial Exploration**
- Loaded the scraped data into a `pandas` DataFrame for easier manipulation.
- Saved the DataFrame as `books.csv` for future use.
- Conducted an initial inspection of the dataset using `.head()` and `.info()` to understand its structure.

### 📊 **Data Analysis & Insights**
- Calculated the **mean book price**.
- Determined the **most frequently occurring rating**.
- Extracted the **top 10 highest-priced books**.
- Identified books with a **rating of 0**.
- Analyzed the **availability status** of books in the dataset.
- Investigated the **correlation between price and rating**.
- Visualized the **rating distribution** across all books.
- Categorized books into **price tiers** (cheap, medium, expensive) and explored rating patterns within each tier.

### 📈 **Data Visualization**
- Created a **histogram** to show the distribution of book prices.
- Generated a **bar chart** to represent the distribution of book ratings.
- Produced a **scatter plot** to explore the relationship between price and rating.

### ⚠️ **Anomaly Detection**
- Used **descriptive statistics** to summarize price and rating data.
- Applied the 1.5 * IQR rule to detect potential **outliers in prices**.
- Checked for **rating anomalies** (i.e., ratings outside the 1-5 range).

### 📌 **Key Findings**
- The book prices are generally **moderate**, with no extreme price outliers.
- The **rating distribution** is skewed towards higher ratings (3-5 stars).
- All books are marked as **"In stock"**.
- There are no **invalid ratings** or unusual entries in the dataset.

---

## 📂 **Files Included**

- `books_scraper_eda.ipynb`: Jupyter Notebook containing the web scraping code and exploratory data analysis.
- `books.csv`: Cleaned and processed dataset.

---

## 🧰 **Libraries Used**

- `requests`
- `BeautifulSoup`
- `pandas`
- `matplotlib`

---

## 🚀 **How to Run**

1. Clone this repository to your local machine.
2. Install the required dependencies listed below.
3. Open and execute the Jupyter notebook to run the analysis.

```bash
pip install requests beautifulsoup4 pandas matplotlib
