# Optiver Arbitrage Strategy — Mini Hackathon (Aachen, 11 Nov 2025)

This project implements a real-time arbitrage strategy developed during the **Optiver Mini Hackathon in Aachen (11 November 2025)**.  
Our team — **Christian Fidler**, **Raphael Egging**, and **Devanshu Sharma** — built and deployed a Python-based trading system on Optiver’s **OptiBook** simulation platform with the objective of maximizing PnL through cross-market arbitrage.

The strategy operates on two synthetic stocks (`PHILIPS_A` and `PHILIPS_B`) listed on two markets and continuously seeks pricing discrepancies while respecting position limits, order-book liquidity, and fill dynamics.

---

## 🔍 Core Idea

The system compares two markets, identifies one as *more liquid* and the other as *less liquid*, and then:

- Places **passive limit orders** on the less-liquid market using reference prices from the more-liquid one.  
- **Buys low and sells high** based on the best bid/ask of the liquid book ± an adaptive epsilon.  
- Monitors **fills, PnL, and positions**, and performs rebalancing when exposure deviates from neutrality.

The objective is to **capture spread inefficiencies while reducing adverse selection**.

---

## ⚙️ Key Components

### 1. Liquidity Scoring
Each order book is evaluated using:
- Bid–ask spread  
- Top-N depth  
- Order-book imbalance  

A weighted score determines which market serves as the reference venue.

---

### 2. Adaptive Pricing (Epsilon Adjustment)
The limit-order offset (`epsilon`) adapts according to:
- Recent fill ratio  
- Local volatility  
- Target fill probability  

This maintains queue priority without overpaying for execution.

---

### 3. Position-Aware Order Sizing
Before sending an order:
- Position limits are checked  
- Trade size adjusts dynamically to avoid breaches  

---

### 4. Passive Spread Capture
For the less-liquid market:

- **Sell** at:  
  `best_ask_liquid + ε`  
- **Buy** at:  
  `best_bid_liquid − ε`

This allows spread capture as the less-liquid market converges toward the reference price.

---

### 5. Auto-Rebalancing
When inventory accumulates, the strategy neutralizes exposure via **IOC (immediate-or-cancel)** orders on the more-liquid venue.

---

