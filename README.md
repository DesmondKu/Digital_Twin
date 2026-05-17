# Digital_Twin
Digital Twin using synthetic data to optimize inventory management. Simulates real-world inventory scenarios for better forecasting and decision-making. Helps improve stock levels, reduce costs, and enhance supply chain efficiency. Simple, modular, and ready for integration with existing systems.

# Supply Chain Inventory Optimization Model

A browser-based, interactive inventory optimization tool built as part of a supply chain digital twin project. No backend, no database, no install — open the HTML file and it runs.

---

## What it does

- Calculates the **Economic Order Quantity (EOQ)** for 5 synthetic SKUs
- Computes **safety stock** accounting for both demand and lead time variability
- Derives **reorder points** per SKU
- Simulates **90 days of inventory movement** with stochastic daily demand
- Visualizes **annual cost breakdown** (holding vs ordering) per SKU
- All parameters are adjustable via sliders — results update instantly

---

## How to run it

1. Download `inventory_optimizer.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)

That's it. No server needed, no `npm install`, no Python environment.

**Recommended for development:** install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension in VS Code, then right-click the file → *Open with Live Server*. The browser refreshes automatically on every save.

---

## How it was built — step by step

### Public Kaggle dataset was used

Online Retail II UCI: https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci?resource=download



### EOQ (Economic Order Quantity)

EOQ finds the order quantity that minimizes the sum of **ordering cost** and **holding cost**:

```
EOQ = √(2 × D × S / H)

D  =  annual demand (daily demand × 365)
S  =  cost per order placed ($)
H  =  holding cost per unit per year (unit cost × holding cost %)
```

**Intuition:** ordering more at once reduces how often you order (lower ordering cost) but increases the average inventory you hold (higher holding cost). EOQ is the sweet spot.

---

### Safety stock with combined variability

Safety stock is a buffer held to protect against stockouts when demand spikes or suppliers deliver late. The formula accounts for **both** sources of uncertainty simultaneously:

```
SS = Z × √(L × σd² + d² × σL²)

Z   =  z-score for target service level (e.g. 95% → 1.645)
L   =  average lead time (days)
σd  =  standard deviation of daily demand
d   =  average daily demand
σL  =  standard deviation of lead time (days)
```

**Service level z-score table used:**

| Service level | Z-score |
|---|---|
| 80% | 0.842 |
| 85% | 1.036 |
| 90% | 1.282 |
| 95% | 1.645 |
| 99% | 2.326 |

---

### Reorder point

The reorder point tells you when to place a new order so it arrives before you stock out:

```
ROP = (average daily demand × average lead time) + safety stock
```

When inventory drops to this level, a new order of size EOQ is triggered.

---

### Simulate inventory over 90 days

For the chart, each day's demand is randomly sampled using a simplified normal-like approximation:

```javascript
const demand = Math.max(0, avgDemand + (Math.random() - 0.5) * 2 * stdDev);
```

When stock hits the reorder point, an order is placed with a randomly sampled lead time. The order arrives and replenishes stock. This creates the **sawtooth wave** pattern visible in the simulation chart.

---

## Tech stack

| Layer | Tool |
|---|---|
| UI & logic | Vanilla HTML + CSS + JavaScript |
| Charts | [Chart.js 4.4](https://www.chartjs.org/) via CDN |
| Math | All done inline — no external libraries |

---

## Project structure

```
inventory_optimizer.html   ← the entire app (single file)
README.md                  ← this file
```

---

## What to build next

- **Demand forecasting** — add Prophet or statsforecast to predict future demand from real historical data
- **SimPy simulation** — Python-based discrete event simulation for more realistic supply chain modelling
- **ABC / XYZ classification** — prioritize which SKUs to optimize most aggressively
- **ERP integration** — push reorder alerts to SAP, Oracle, or any REST API
- **CSV upload** — let the user drop in a sales history file and auto-populate the model

---

## Author

Built as a personal supply chain digital twin project.  
Feel free to fork, adapt, and share.