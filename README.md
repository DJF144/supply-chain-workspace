# Supply Chain Workspace

Live: https://djf144.github.io/supply-chain-workspace/

A portfolio demo that connects demand planning and purchasing for a maker of liquid analysis instruments (pH, conductivity, oxygen, turbidity and chlorine sensors, transmitters, analyzers and consumables). All products, suppliers and figures are fictional. It is not affiliated with any manufacturer.

The app opens on a home page. Use the menu button (three lines) in the top-left corner to switch between Home, Demand Planning, Procurement and the Case Study.

## Demand planning

Overview, Forecast, Accuracy, Exceptions, Inventory and Demand Review. This part covers:

- three forecast models: moving average + seasonality, Holt-Winters and seasonal naive
- MAPE, WMAPE, bias and forecast value added
- ABC/XYZ segmentation
- safety stock and reorder points
- a consensus planning view
- Excel import on the Data page

## Procurement

A **My commodities** filter at the top lets a buyer show only their own commodity groups. Every procurement page follows it, and the browser remembers the choice.

- **Overview:** spend, supplier on-time delivery, quality (PPM), purchase price variance, open POs, and today's actions.
- **Material Needs:** which parts need to be ordered, how many and by when. Part requirements come from the consensus demand plan multiplied by the bill of materials, with safety stock, order-by date and status (Covered, Plan, Order now, Late). If you change the consensus on Demand Review, the needs update. The dashboard shows where to act; purchase orders are created in SAP.
- **Open POs:** late, unconfirmed and due-soon orders. Shows how many days the stock on hand still covers, and the next step for expediting.
- **Agreements:** stocking agreement tracker. Agreed vs. actual stock at the supplier, coverage, contract and price validity dates, liability if a part is phased out, and next steps; urgent items also appear in Today's actions.
- **Suppliers:** top supplier scorecard with on-time delivery, PPM, actual lead time, PPV, sole-source flag, score and A/B/C rating, plus supplier detail and recent receipts.

- **Strategy:** Kraljic matrix (profit impact vertical, supply risk horizontal). Start positions are suggested from data; buyers drag each commodity group to where they judge it, as Kraljic (1983) intended. The detail panel lists Kraljic's own factors (volume, share of purchase cost, impact on quality, business growth; availability, number of suppliers, competitive demand, substitution, storage risk). Positions are saved in the browser.
- **Settings:** targets for on-time delivery and quality (PPM), plus how each number is calculated.

## Case study: source-to-pay

A fictional end-to-end case: the 316L sensor body P-2107 moves from a single source in Germany to Lone Star Precision Machining (Texas, 70%), with the German supplier kept as second source (30%). Six phases (source-to-contract, procure-to-pay, supplier management) open into steps, SAP transactions and people involved, and each phase links to the dashboard page that shows the result. The part, both suppliers, their receipts, open POs and the stocking agreement are in the sample data.

## Data

Both sections read from one Excel workbook (`supply-chain-sample-data.xlsx`). Open the **Data** tab in either section to download the sample file or import your own. The workbook has an Overview sheet, six demand planning sheets (Sales, Inventory, Orders, Plan, Consensus History, Previous Plan) and eight procurement sheets (Suppliers, Parts, BOM, Receipts, Open POs, Agreements, Commodity Inputs, Targets), each formatted as an Excel table and mapped to its real-life SAP source.

Built by David Fulton.
