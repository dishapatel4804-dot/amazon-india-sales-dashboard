# Amazon India Sales Dashboard

**Student:** Disha Patel | **Tool used:** Microsoft Excel

## 1. Project overview
This project analyzes 10,000 e-commerce transactions across India to evaluate revenue generation, profitability, order fulfillment efficiency, and customer return behavior. The dashboard is built for e-commerce operations and category managers to identify high-performing product segments, optimize payment and fulfillment channels, and reduce revenue leakage from returns and cancellations.

## 2. Dataset
The dataset (`Amazon_Sales_Data_India.xlsx`) contains 10,000 rows representing individual customer orders across 5 product categories, 5 payment methods, 3 fulfillment channels, and multiple Indian states. The analysis covers:
- Overall KPIs: Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value (AOV), and Profit Margin %.
- Product & Category Performance: Sales, profit, and unit volume breakdown across categories and Top-10 products.
- Order Lifecycle: Breakdown of Delivered, Shipped, Cancelled, and Returned orders.
- Channel & Geographic Performance: Revenue and profit distribution by payment method, fulfillment type, and shipping state.

## 3. Data preparation
- Checks done: Verified all 10,000 records for missing values, duplicate order IDs, consistent text casing across categories and states, and accurate numeric formatting for sales and profit columns.
- Fields I created: Calculated Average Order Value (`Total Sales / Total Orders`), Profit Margin %, Return Rate %, and Cancellation Rate % using dynamic Pivot Table summaries and cell references.
- How I treated cancelled and returned orders: Kept all 10,000 orders in the master dataset so that Order Status distributions, Return Rate % (4.85%), and Cancellation Rate % (5.00%) could be accurately tracked alongside gross sales and unit volume.

## 4. KPI definitions
- Total Sales = `=SUM(Total_Sales_INR)` → **₹15,57,89,893.90** (₹15.58 Cr)
- Total Profits = `=SUM(Profit_INR)` → **₹3,31,67,008.49** (₹3.32 Cr)
- Total Orders = `=COUNTA(Order_ID)` → **10,000**
- Average Order Value (AOV) = `=Total_Sales / Total_Orders` → **₹15,578.99**
- Profit Margin % = `=(Total_Profits / Total_Sales) * 100` → **22%**
- Return Rate % = `=Returned_Orders / Total_Orders` → **4.85%** (0.0485)
- Cancellation Rate % = `=Cancelled_Orders / Total_Orders` → **5.00%** (0.05)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.docx)

## 6. Key findings
1. Electronics & Mobiles dominates revenue and profit: Electronics & Mobiles is the primary revenue driver, generating ₹2.63 Cr (`₹2,63,10,257.24`) in profit—accounting for **79.3%** of the total ₹3.32 Cr profit across all categories.
2. High unit volume in Apparel does not translate to top-line profit: While Apparel & Fashion ranks second in units sold (6,452 units) behind Electronics' (7,579 units), its total profit is only ₹20.85 Lakhs (`₹20,85,354`), trailing Home & Kitchen (₹38.37 Lakhs).
4. UPI is the leading payment channel: UPI generates the highest sales volume and total profit among all payment methods, followed by Credit/Debit Card and Cash on Delivery (COD), while Amazon Pay Later accounts for the smallest share.
5. Amazon (FBA) outperforms other fulfillment models: Amazon (FBA) drives the vast majority of both total sales and net profit compared to Seller Flex and Merchant (FBM).
6. Order completion remains strong with ~9.85% combined leakage: Out of 10,000 total orders, the vast majority are Delivered, while 5.00% are Cancelled and **4.85%** are Returned.

## 7. Recommendations
1. Expand FBA inventory for Electronics & Home Kitchen: Because Electronics & Mobiles (₹2.63 Cr profit) and Home & Kitchen (₹38.37 Lakhs profit) generate over 90% of total profit and Amazon (FBA) leads fulfillment performance, prioritizing FBA stock allocation for top SKUs like Mixer Grinders, Smartwatches, and Wireless Earbuds will protect high-margin sales.
2. Incentivize UPI and Card checkouts over COD: Since UPI leads in both sales and profit while COD carries higher return/cancellation friction, offering instant small-cart discounts on UPI/Card payments can reduce the 5.00% cancellation and 4.85% return rates.
3. Optimize Apparel & Fashion margins: Apparel moves high unit volume (6,452 units) at relatively low profit margins compared to Electronics. Bundling high-volume items (such as Cotton Kurta Sets and Printed T-Shirts) can increase Average Order Value and improve category profitability.

## 8. How to use the dashboard
- Category Slicers: Filter Total Sales, Total Profit, and Units Sold charts dynamically by selecting one or more product categories (*Apparel & Fashion*, *Beauty & Personal Care*, *Electronics & Mobiles*, *Home & Kitchen*, *Pantry & Groceries*).
- Product Slicer: Isolate specific SKU performance inside the Top-10 Products chart.
- Order Status Slicer: Filter order counts by *Delivered*, *Shipped*, *Cancelled*, or *Returned*.
- Payment & Fulfillment Slicers: Compare revenue and profit performance across *UPI*, *Credit/Debit Card*, *COD*, *Net Banking*, and *Amazon Pay Later*, or toggle between *Amazon (FBA)*, *Seller Flex*, and *Merchant (FBM)*.
- Ship State Slicer: Drill down into regional sales and profit performance across Indian states (e.g., *Maharashtra*, *Karnataka*, *Tamil Nadu*, *Delhi*, *Gujarat*).

## 9. Limitations
- Time-series granularity: The current dashboard view aggregates performance across the dataset without a monthly or quarterly trend line to show seasonal spikes (e.g., festive sales).
- Net vs. Gross adjustment: Total Sales (`₹15.58 Cr`) reflects gross order value before deducting refunded amounts from the 4.85% returned orders.
- State label visibility: On the state-level bar charts, long state names on the horizontal axis are truncated/hidden due to chart width constraints.
