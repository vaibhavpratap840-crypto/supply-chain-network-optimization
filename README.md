# Week 4: Supply Chain Network Optimization Using Python

**Submitted By:** Vaibhav Pratap Singh  
**College:** Institute of Engineering and Technology (IET), Dr. RML Avadh University, Ayodhya  
**Track:** Logistics & Supply Chain Analytics (Week 4)  
**Google Colab Notebook:** [Open in Google Colab](PASTE_YOUR_COLAB_LINK_HERE)

## Project Overview
This project formulates and solves a multi-echelon Indian supply chain network optimization problem (**3 Manufacturing Plants → 4 Candidate Regional Hubs → 6 Customer Demand Zones**, serving **34,500 units/month**) using Mixed-Integer Linear Programming (MILP) in Python (`scipy.optimize.milp` with the HiGHS solver).

## Scenario Comparison Results

| Scenario | Open Hubs | Monthly Cost | Cost / Unit | Avg Transit | vs. Status Quo (S0) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **S0: Status Quo (All 4 Hubs)** | W, N, S, E (4) | ₹86,70,600 | ₹251.32 | 13.42 hrs | Baseline |
| **S1: Cost-Optimal (Unconstrained)** | W, S (2) | ₹75,17,300 | ₹217.89 | 25.63 hrs | −₹11.53L (−13.3%) |
| **S2: Balanced SLA ≤ 18 hrs (Recommended)** | **W, N, S (3)** | **₹80,14,600** | **₹232.31** | **17.17 hrs** | **−₹6.56L (−7.6%)** |
| **S3: Q4 Peak Surge (+25% Demand)** | W, N, S (3) | ₹94,12,250 | ₹218.26 | 16.56 hrs | Handles 43,125 units |
| **S4: West Hub Outage + 20% Fuel** | N, S, E (3) | ₹84,43,100 | ₹244.73 | 22.54 hrs | −₹2.28L vs. S0 |

## Key Analytical Highlights
* **Recommended Network (S2):** Closing the underutilized East Hub (26.2% utilization) saves **₹6.56 Lakhs/month (₹78.7 Lakhs/year)** while keeping average transit fast at **17.17 hours** and leaving healthy capacity buffers at West, North, and South Hubs.
* **Simpson's Paradox & Aggregation Traps:**
  * *Hub Cost Reversal:* East Hub has the lowest variable handling cost (₹15/unit) and lowest lease (₹6.90L), yet due to low volume (3,400 units), its true all-in hub cost is **₹229.94/unit**—more than double South Hub (₹99.93/unit) and West Hub (₹101.15/unit).
  * *SLA Masking:* While S2 meets the 18-hour network average (17.17 hrs), zone-level inspection reveals Kolkata's transit time jumps from **12 hrs to 50 hrs (+38 hrs)**, highlighting the need for a flexible 3PL backup in Kolkata.
* **90-Day Production Roadmap:** Outlines a phased transition covering Stochastic MILP + FTL truck constraints (Days 1–30), Multi-SKU & Scope-3 CO2 optimization (Days 31–60), and automated ERP-connected deployment (Days 61–90).

## Repository Contents
* `Week4_Supply_Chain_Network_Optimization_Human-v2.pdf` / `.docx` — Full report with submission page, MILP formulation, Python code, 4 charts, Simpson's Paradox deep-dive, and 90-day roadmap.
* `Week4_Supply_Chain_Optimization.ipynb` — Runnable Google Colab notebook.
