
# Indian Airlines Performance, Customer Experience & Profit Analytics

An interactive **Power BI** dashboard analyzing Indian airline operations across **customer experience (ratings)**, **passenger volume**, **demand trends**, and **estimated profit contribution** across carriers, routes, and destination cities.

## Dashboard Preview
![Indian Airlines Dashboard](C:\Users\User\OneDrive\Desktop\Indian airline dashboard\Airline overview.png)

## Key Business Areas Covered
- **Customer Experience:** Compared carrier ratings across airlines (such as Air India, IndiGo, Akasa Air, Star Air, and SpiceJet) to spot service and rating gaps.
- **Passenger Volume & Capacity:** Tracked total passengers alongside passenger capacity, average flight duration, fuel efficiency, and $\text{CO}_2$ emissions per passenger.
- **Demand Patterns:** Analyzed traffic trends across time periods, routes, and destination cities using interactive slicers.
- **Estimated Profit Contribution:** Evaluated estimated profit totals and share across airlines to highlight high-contributing carriers.

## Data Preparation & Modeling
1. **Data Import:** Loaded raw airline operational, passenger, rating, and financial data from **Excel** into Power BI.
2. **Data Cleaning & Transformation:** Handled missing/inconsistent values, standardized text fields and airline/route/city labels, verified numeric data types, and removed duplicates prior to modeling.
3. **DAX Measures & KPIs:** Built DAX measures using functions such as `SUM` and `DIVIDE` (alongside aggregation and ratio calculations) to power dynamic KPI cards, profit shares, averages, and filtered visuals.

## Key Insights & Recommendations
- **High-Volume vs. Profitable Mix:** Compare passenger counts against estimated profit contribution per airline to see where high volume translates into strong margins versus where cost/pricing pressures limit profit.
- **Experience vs. Demand:** Cross-check airline ratings and operational metrics (like flight duration and emissions/efficiency) against demand to identify retention risks and service improvement priorities.
- **Route & City Targeting:** Use the **Route** and **Destination City** filters to pinpoint high-demand corridors for capacity allocation and targeted promotions.

## Repository Structure
- `dashboard.pbix` — Interactive Power BI report file
- `data/` — Source/cleaned dataset used for analysis
- `screenshots/` — Dashboard visual captures
- `README.md` — Project documentation and summary
