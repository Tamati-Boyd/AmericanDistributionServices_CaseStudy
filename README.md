# American Distribution Services (ADS): 3PL Operations Analysis

American Distribution Services is a fictional business-to-business (B2B) third-party logistics (3PL) provider operating 20 facilities across the United States. The company serves 250 clients across 12 industries and partners with 12 contracted carriers to manage transportation and shipping operations.

Case study: [Link](https://github.com/Tamati-Boyd/AmericanDistributionServices_CaseStudy/blob/main/assets/docs/ADS_CaseStudy.pdf)  |  **Dashboard screenshots:** [Dashboard Screenshots](https://github.com/Tamati-Boyd/AmericanDistributionServices_CaseStudy/blob/main/assets/docs/ADS_CaseStudy.pdf)

> **All data is AI-generated and fictional.** Patterns in the results (fuel cycles, inflation, client margins, facility costs) come from the rules in the generator, not from real-world behavior.

## What this project answers

1. Which clients and industries drive revenue and margin?
2. Which products earn the profit?
3. How do the 20 facilities compare on cost, margin, and service?
4. Are shipments leaving and arriving on time?
5. What drives transportation cost, and why does cost per pallet change?

## Headline results

| Metric | Value |
|---|---|
| Revenue | $1.29B |
| Gross profit | $203.7M (15.8% margin) |
| Shipments | 807,768 (TL 20.8%, LTL 79.2%) |
| Shipments shipped / delivered on time | 90.9% / 94.8% |
| Cost per pallet | $233.57 |
| Transportation share of cost | about 93% |
| Top 10 clients | 13.1% of revenue |

Period: January 2023 to October 2026.

## Tools

- SQL Server 2025, SSMS 2022: schema design, data generation, validation (set-based T-SQL)
- Power BI Desktop: data model, DAX measures, dashboard

## Repository contents

```
/powerbi    ADS dashboard (.pbix)
/images     dashboard and model screenshots
ADS_CaseStudy.pdf  The complete case study with analysis, findings, and recommendations.
README.md
```

## Database (ADS)

| Table | Rows |
|---|---|
| Facilities | 20 |
| IndustryCategories | 12 |
| Clients | 250 |
| ShipToLocations | 1,200 |
| ClientShipToLocations | 7,703 |
| Products | 495 |
| Carriers | 12 (5 TL, 5 LTL, 2 both) |
| ServiceLevels | 3 (Economy, Standard, Expedited) |
| Orders | 1,002,526 |
| OrderLines | 1,237,492 |
| Shipments | 807,768 |
| ShipmentAllocations | 1,273,675 |
| ShipmentEvents | 4,154,465 |
| ShipmentCosts / ClientBilling | 807,768 each |

Reporting views: `vw_ClientDim`, `vw_ShipmentFact`, `vw_OrderFact`, `vw_AllocationFact`.

## Key design decisions

**Orders and shipments**
- Service level is the speed tier requested on the order. Shipment mode (TL or LTL) is set by the load: TL at 10,000 lb or 12 pallets and above.
- Carriers are matched to mode. Each shipment belongs to one client.
- Shipments consolidate orders only for the same client, facility, ship-to location and ship date. About 45% of orders are eligible. Trucks are capped at 44,000 lb and 26 pallets, and about 3% of lines ship in two parts.
- Only fulfilled orders ship (97.66% fulfilled, 1.6% cancelled, 0.75% open).

**Transit and delivery**
- Transit uses about 500 miles per day (900 for Expedited), with a minimum by service level and one extra terminal day for LTL.
- Required delivery dates are distance-aware.

**Pricing and cost**
- TL: $2.25 per mile (minimum $900). LTL: priced by weight (cwt) with weight discounts (minimum $95).
- Carrier index 0.92 to 1.08, plus or minus 6% noise, 3% annual inflation, and a fuel surcharge cycling roughly 14% to 24%.
- Handling: ($18 + $8.50 per pallet + $3 per line) x a facility index. Storage: $1.90 per pallet.
- Client markups: transport 10% to 24%, handling 30% to 60%. About 8% of clients are low-margin negotiated accounts.

**Dates**
- Revenue and cost are dated by billing date, which equals the delivery date. Order counts use the order date.
- Deliveries are capped at 2026-11-06, so November 2026 is excluded from monthly trends.

**Other**
- Hash-based randomization uses `HASHBYTES`, since `CHECKSUM` clustered badly on sequential integers.
- Product-level profit (`vw_AllocationFact`) allocates transport cost by weight share and fulfillment cost by pallet share.

## Validation

- 13 integrity checks in SQL, all passing.
- Product-level gross profit reconciles to shipment-level gross profit within $0.03 on $203.7M (no filters).
- Power BI totals were checked against SQL: revenue $1,290,063,497, margin 15.8%, 808K shipments.
- 246 of 250 clients and 488 of 495 products appear in the shipment data (four clients with no shipments; seven products never ordered).
- One product name (Motor Drive Unit M486) maps to two product IDs, so product visuals use a ProductID-based label.

## Power BI model

Three fact tables at different grains (shipments, orders, product allocations) share conformed dimensions for client, facility, date, ship-to location, service level, carrier, and product.

- 17 one-to-many, single-direction relationships.
- `Dim_Date` is a DAX calendar (2023 to 2026) marked as the date table, with auto date/time turned off. It has one active relationship to billing date and two inactive ones (ship date, delivery date).
- A month-completeness flag on the date table keeps the partial November out of trend charts.

Model view               
<img width="800"  alt="Data Model" src="https://github.com/Tamati-Boyd/AmericanDistributionServices_CaseStudy/blob/main/assets/images/Star_Schema.JPG">



**Measures** (kept in a measures table): revenue, cost, gross profit and margin, shipments, pallets, cost per pallet, transportation and fulfillment cost, transport share, TL cost per mile, linehaul per pallet, fuel surcharge %, four on-time rates (shipments or orders, shipped or delivered), active clients, top 10 client share, product revenue/profit/margin, and prior-year comparisons.

## Dashboard pages

| Page | Focus |
|---|---|
| Executive Overview | KPIs, monthly revenue and margin, revenue by industry, mode and cost mix |
| Clients and Industries | Top 15 clients, margin by industry, industry table |
| Products | Top 15 products by profit, 15 lowest-margin products, profit per product by industry |
| Facilities | Map, cost per pallet by facility, facility table |
| Service Performance | On-time trends, by service level, mode, and carrier |
| Costs | Cost per pallet, fuel surcharge, linehaul per pallet by year and month |


<!--<img width="800" height="449" alt="Executive_Overview" src="https://github.com/user-attachments/assets/7316a75d-42a1-44cb-a4b7-5a4ecd003f5c" />-->
Executive Overview Dashboard
<img width="800"  alt="Executive Overview" src="https://github.com/Tamati-Boyd/AmericanDistributionServices_CaseStudy/blob/main/assets/images/Executive_Overview.JPG">



## Limitations

- Fictional, generated data (see above).
- Fulfillment cost is a simplified per-shipment allocation with no inventory holding (about 7% of total cost).
- Order lines total 1.24M, below the original 3 to 5 million target, because the product catalog has 495 items.
- The dashboard uses imported views for portability; a production version would use a governed semantic model and live source feeds.
- Shipment-event data (73,725 departure delays, 41,900 delivery delays) is in the database but not in the Power BI model.
