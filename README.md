# OM 620: Safety Stock Calculation
This repository is for my Tools and Technology for Analytics course at Cal State San Marcos. It combines my group's Assignments 1 and 2 into a single notebook.

## Objective
The goal of this project is to calculate safety stock for every Make-to-Stock (MTS) SKU at the 75%, 90%, and 95% service levels, using a dataset of 772,807 inventory transactions.

Safety stock is calculated with the formula `SS = z * σD * √L`, where z is the z-score of the service level, σD is the standard deviation of demand (order quantity), and L is the lead time. Since both inputs come from the raw data, we first cleaned and explored the data, then calculated safety stock, then tested the formula's normality assumption.

## Repository Contents
- Data has the transaction dataset and the metadata.
- Notebooks has one notebook that combines Assignments 1 and 2, organized into the steps below.

## Phase 1: Prepare and Explore the Data

**Step 1: Make column names consistent.** The column names did not match the convention from the metadata, so we renamed leadTime, Manufacturing Site, and division Code.

**Step 2: Fix negative prices and quantities.** Using describe(), we found negative values for both unit price and order quantity, which is not feasible. We converted them to positive values. This matters because order quantity is our measure of demand.

**Step 3: Handle missing values.** Five columns had missing values, with manufacturing site missing the most at 149,524. For exploring the data, we dropped these rows, which left 552,807 transactions (about 28% removed).

**Step 4: Map sites to countries.** We created a country column from the manufacturing site codes.

**Step 5: Profile SKUs, sites, divisions, and top/bottom orders.** The cleaned data has 619 unique SKUs, 18 manufacturing sites across 4 countries (United States, Japan, Canada, and Poland), and 54 divisions. We also created a sales_value column (unit price × order quantity) and found the top and bottom 10 transactions by order quantity and by sales value.

## Phase 2: Calculate Safety Stock

For safety stock, we reloaded the data and repeated the cleaning. This time we filled missing values with "Unknown" instead of dropping them, because every order is a demand observation and dropping 28% of the data would lose too much demand history.

**Step 6: Fix lead times and filter MTS SKUs.** We found lead times with extra zeros added (for example, 2800 instead of 28) and fixed them, since lead time is an input to the formula. We then filtered for Make-to-Stock SKUs, which left 497,889 orders, and grouped them by SKU to find the min, max, median, variance, standard deviation, and average of order quantity, along with the average lead time.

**Step 7: Calculate safety stock.** We used SciPy to find the z-score for each service level and applied the formula to every SKU at the 75%, 90%, and 95% service levels.

**Step 8: Analyze the safety stock results.** At the 95% service level:
- SKU 7D640DC9 has the largest safety stock at 361 units.
- SKU 16A11D4A has the smallest safety stock at 31 units.
- The average safety stock across all SKUs is 118 units.

**Step 9: Compare with empirical quantiles.** The formula assumes demand is normally distributed, which isn't always the case. So we also calculated safety stock using each SKU's empirical quantiles. This gave a lower average of about 112 units, which shows the normal distribution can overestimate safety stock for some SKUs.

## Conclusion
Each cleaning step directly affected the safety stock result, since order quantity and lead time are the two inputs to the formula. At the 95% service level, safety stock ranges from 31 to 361 units across SKUs, with an average of 118. Comparing with empirical quantiles showed that the normal distribution assumption can overestimate how much safety stock is needed.