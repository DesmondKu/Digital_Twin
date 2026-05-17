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

### No external dataset was used

All data is **synthetic** — generated mathematically inside the code. This makes the model self-contained and easy to understand before connecting real data.

---

### Step 1 — Define SKUs with multipliers

Instead of a real dataset, 5 SKUs are defined with multipliers that scale a single set of base parameters (set by the sliders):

```javascript
const SKUS = [
  { id: 'SKU-001', cat: 'Electronics',  demMult: 1.0, costMult: 3.0, leadMult: 1.0 },
  { id: 'SKU-002', cat: 'Packaging',    demMult: 2.5, costMult: 0.4, leadMult: 0.7 },
  { id: 'SKU-003', cat: 'Raw Material', demMult: 1.8, costMult: 0.8, leadMult: 1.5 },
  { id: 'SKU-004', cat: 'Spare Parts',  demMult: 0.4, costMult: 5.0, leadMult: 2.0 },
  { id: 'SKU-005', cat: 'Consumables',  demMult: 3.2, costMult: 0.2, leadMult: 0.5 },
];
```

If base demand is set to 80 units/day, SKU-002 gets `80 × 2.5 = 200`. This creates realistic variety across SKUs without a real dataset.

---

### Step 2 — EOQ (Economic Order Quantity)

EOQ finds the order quantity that minimizes the sum of **ordering cost** and **holding cost**:

```
EOQ = √(2 × D × S / H)

D  =  annual demand (daily demand × 365)
S  =  cost per order placed ($)
H  =  holding cost per unit per year (unit cost × holding cost %)
```

**Intuition:** ordering more at once reduces how often you order (lower ordering cost) but increases the average inventory you hold (higher holding cost). EOQ is the sweet spot.

---

### Step 3 — Safety stock with combined variability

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

### Step 4 — Reorder point

The reorder point tells you when to place a new order so it arrives before you stock out:

```
ROP = (average daily demand × average lead time) + safety stock
```

When inventory drops to this level, a new order of size EOQ is triggered.

---

### Step 5 — Simulate inventory over 90 days

For the chart, each day's demand is randomly sampled using a simplified normal-like approximation:

```javascript
const demand = Math.max(0, avgDemand + (Math.random() - 0.5) * 2 * stdDev);
```

When stock hits the reorder point, an order is placed with a randomly sampled lead time. The order arrives and replenishes stock. This creates the **sawtooth wave** pattern visible in the simulation chart.

---

## Public datasets to replace synthetic data

Once you want to move beyond synthetic data, these are good free starting points:

| Dataset | Contents | Source |
|---|---|---|
| UCI Online Retail | 500k real UK retail transactions | [archive.ics.uci.edu](https://archive.ics.uci.edu/dataset/352/online+retail) |
| Kaggle Supply Chain | Orders, shipping, product info | [kaggle.com](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis) |
| Superstore Sales | Orders, categories, lead times | [kaggle.com](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| M5 Forecasting | Walmart item-level sales (competition) | [kaggle.com](https://www.kaggle.com/competitions/m5-forecasting-accuracy) |

To plug real data in, calculate the average daily demand per SKU from your CSV and replace the `demMult` values accordingly.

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