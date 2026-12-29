\# Capstone 3: Northeast Sales Analysis in Power BI



Power BI report analyzing sales for the Northeast region: Maryland, Massachusetts, Maine and New Jersey.



\## Video walkthrough



\[Watch the video](https://youtu.be/6zYNwnBwSJ0?si=hXUhLZjKGuIDqh\_1)



\## Files



\- `gonzalez\_capstone3.pbix`: the Power BI report

\- `Capstone3\_Sample\_Sales.xlsx`: source sales data

\- `book list.txt`: list of general books and authors



\## Report pages



\*\*Page 1: Northeast Sales Overview\*\*

\- Line chart: monthly sales trend, 2022 to 2025

\- Column chart: sales by product category

\- Donut chart: sales by state

\- Table: top-selling general books (textbooks excluded) with authors



\*\*Page 2: Channel Comparison: In-store vs Online\*\*

\- Channel slicer (In-store / Online)

\- Column chart: sales by state, split by channel



\## Data preparation



\- Combined in-store and online sales into one Sales table with a Channel column.

\- Built a date column for online sales from year, month and day.

\- Added the state to in-store sales by joining to Store Locations, and standardized state names (for example, MA to Massachusetts).

\- Filtered the data to the four Northeast states.

\- Linked Sales to Products using the product number.

\- Added book authors by joining the product list to the book list by title. Two titles contain asterisks and were fixed by hand.



\## Assumptions



\- Online orders shipped to Northeast states are included, even though the Management Team sheet lists online sales under the West region.

\- 238 identical online rows in the Northeast were kept, because there is no order ID to confirm they are errors.

