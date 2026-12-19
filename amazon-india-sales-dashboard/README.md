# Amazon India Sales Dashboard

An Excel dashboard that turns 10,000 Amazon India orders into a one-page view of sales, profit, returns, payments, fulfilment and states. I built it for a non-technical manager, so every chart answers one plain question.

![Dashboard, part 1](images/dashboard-overview-1.png)
![Dashboard, part 2](images/dashboard-overview-2.png)

## The business problem

The manager (Ravi) needs to see how the business is doing without reading raw data. The dashboard answers four questions:

1. **How is the business doing overall?** Sales, profit, orders, units, average order value, profit margin and the monthly trend.
2. **Which categories and products drive the business?** Sales, profit and units by category, plus the top 10 products.
3. **How many orders do we lose?** Delivered, shipped, returned and cancelled orders, return and cancellation rates, and sales lost.
4. **Where does the money come from?** Sales and profit by payment method, fulfilment method and state.

## What I found

| Finding | Number |
|---|---|
| Total sales | ₹15.58 Cr |
| Total profit | ₹3.32 Cr (21.3% margin) |
| Orders / units sold | 10,000 / 24,926 |
| Average order value | ₹15,579 |
| Electronics share of sales | 79% from 30% of orders |
| Sales lost to returns and cancellations | ₹1.56 Cr (10.0% of sales) |
| Return rate / cancellation rate | 4.9% / 5.0% |
| Jan to Aug 2026 vs same months of 2025 | +7.5% |
| UPI share of sales | 50% |
| Top 3 states (Maharashtra, Karnataka, Delhi) | 49% of sales |

Other things worth knowing:
- Profit margin is almost the same in every category (about 21%), so profit follows sales volume.
- Returned and cancelled orders carry zero profit in the data, so each one is a full loss of margin.
- 2024 and 2025 had almost the same sales (₹5.70 Cr and ₹5.74 Cr). Growth shows up in 2026.

## Features

- **Year drop-down** in the header: pick All years, 2024, 2025 or 2026 and every KPI, chart and note updates.
- **"What I noticed" boxes** with plain-language takeaways. They are formulas, so they change with the year.
- **Live formulas, no pivot tables.** Everything is calculated with `SUMIFS`, `COUNTIFS` and `INDEX/MATCH`, so any number can be traced.
- **Self-sorting tables.** Top 10 products, states and categories re-sort when the year changes.

## Dataset

`data/Amazon_Sales_Data_India.xlsx`, 10,000 orders from 1 Jan 2024 to 30 Aug 2026.

| Column | Meaning |
|---|---|
| Order_ID, Order_Date | Order number and date |
| Category, Product | 5 categories, 25 products |
| Quantity, Unit_Price_INR, Discount_Pct | Units, price and discount |
| Total_Sales_INR, Profit_INR | Order value and profit (profit is 0 for returned and cancelled orders) |
| Payment_Method | UPI, Credit/Debit Card, COD, Net Banking, Amazon Pay Later |
| Fulfillment | Amazon (FBA), Seller Flex, Merchant (FBM) |
| Order_Status | Delivered, Shipped, Returned, Cancelled |
| Ship_State | 10 states |

## Workbook structure

| Sheet | What it does |
|---|---|
| `Dashboard` | The visual report: KPI cards, 10 charts and the notes |
| `Analysis` | All calculations, one table per breakdown |
| `Main Data` | The raw orders plus two helper columns (Year, Month) |

## How to use

1. Download `dashboard/Amazon_Sales_Data_India_Dashboard.xlsx`.
2. Open it in Microsoft Excel.
3. Use the drop-down at the top right to change the year.

The monthly trend table runs Jan 2024 to Aug 2026. If you paste in newer data, add rows to it on the `Analysis` sheet.

## Method notes

- Total sales uses `Total_Sales_INR` as recorded, so it includes returned and cancelled orders. The "Sales lost" card shows that part separately.
- Margin = total profit ÷ total sales.
- Return rate = returned orders ÷ all orders. Cancellation rate works the same way.

## Skills used

Excel (formulas, data validation, charts), data cleaning, KPI design, dashboard design, business storytelling.

## Repository layout

```
amazon-india-sales-dashboard/
├── README.md
├── LICENSE
├── .gitignore
├── dashboard/   finished Excel dashboard
├── data/        source dataset
└── images/      dashboard screenshots
```

## Author

**Varun Suthar**
GitHub: [Varun-Suthar-2006](https://github.com/Varun-Suthar-2006) · LinkedIn: [varun-suthar-630b2930b](https://linkedin.com/in/varun-suthar-630b2930b)
