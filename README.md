# Czech Economic Analysis: Wages vs Food Prices (2000–2025)

## 📊 Project Overview
This Power BI project provides a comprehensive analysis of the economic relationship between average wages and food prices in the Czech Republic over the last two decades. The goal is to determine if buying power—specifically for varying food categories—has increased or decreased despite nominal wage growth.

## 🧠 Key Insights & Features
*   **Wages vs. Prices Trend:** Visualizes the correlation between the rise in average wages and the inflation of food prices.
*   **Buying Power Index:** A custom metric calculating how many units of a specific product can be purchased with an average wage in a given year.
*   **Affordability Deep Dive:** A detailed matrix highlighting which food categories represent the best and worst value for money, with red/green indicators for rapid price hikes.
*   **European Context:** A map view comparing the Czech economic situation (GDP, Gini coefficient) with other European nations.

## 🚀 How to Run the Project
1.  **Install Power BI Desktop:** Ensure you have the latest version of Microsoft Power BI Desktop installed (free download from the Microsoft Store or web).
2.  **Open the Project:**
    *   Download or clone this repository.
    *   Double-click the `engeto-pbi-project.pbix` file.
3.  **Interact with the Data:**
    *   Use the **Slicers** on the left or top to filter by Year or Food Category (e.g., "Chléb", "Mléko").
    *   Navigate between pages using the tabs at the bottom or the navigation buttons (if available).

## 📂 Data Sources
The report is built upon two primary datasets located in the `data/` folder:
*   **`primary_data.csv`:** Detailed records of average wages and food prices in the Czech Republic (sourced from CZSO).
*   **`secondary_data.csv`:** Macroeconomic indicators (GDP, Gini, Population) for European countries to provide broader context.
*   **Data Model:** The project uses a Star Schema with a central `Calendar` table to synchronize filtering across both datasets.

## 🛠️ Technical Details
*   **DAX Measures:** Custom calculations for *Year-over-Year Growth*, *Buying Power*, and dynamic *Aggregations*.
*   **Power Query:** Data transformation steps to handle locale differences (decimal formats) and data cleaning.
