# 🚚 Delivery Route Optimization using Recurrence, Greedy, DP, Graphs, and TSP

## 📘 Overview

This project models and optimizes delivery routes for an e-commerce logistics system (like Amazon or Flipkart).  
It integrates **multiple algorithmic paradigms** — recurrence relations, greedy heuristics, dynamic programming, graph algorithms (Dijkstra, Prim/Kruskal), and the Traveling Salesman Problem (TSP).  
The goal is to **minimize delivery cost and travel time** while **maximizing parcel value** under **capacity and time-window constraints**.

---

## 🎯 Objectives

- Model complex delivery optimization using multiple algorithmic paradigms.  
- Implement recurrence-based route cost estimation.  
- Apply greedy + DP for parcel selection and time-window feasibility.  
- Use graph algorithms for shortest path and MST construction.  
- Demonstrate TSP’s intractability through brute-force and DP (Held–Karp) methods.  
- Visualize delivery routes, performance, and computation growth.

---

## 🧩 Problem Description

A delivery vehicle starts from a warehouse and visits multiple customer locations to deliver parcels.  
Each parcel has:
- A **value**
- A **time window** (earliest, latest)
- A **weight**

The objective is to:
1. Minimize total travel distance or time.  
2. Deliver within each customer’s time window.  
3. Maximize the total parcel value without exceeding vehicle capacity.

---

## 🧮 Input Model

```python
locations = ['Warehouse', 'C1', 'C2', 'C3']
distance_matrix = [
    [0, 4, 8, 6],
    [4, 0, 5, 7],
    [8, 5, 0, 3],
    [6, 7, 3, 0]
]

parcels = {
    'C1': {'value': 50, 'time': (9, 12), 'weight': 10},
    'C2': {'value': 60, 'time': (10, 13), 'weight': 20},
    'C3': {'value': 40, 'time': (11, 14), 'weight': 15}
}

vehicle_capacity = 30

| Unit | Technique                        | Description                                              |
| ---- | -------------------------------- | -------------------------------------------------------- |
| 1    | Recurrence Relation              | Recursive cost estimation for route planning             |
| 2    | Greedy + DP                      | Item selection (value/weight) + time-window optimization |
| 3    | Graph Algorithms                 | Dijkstra for shortest path, Prim/Kruskal for MST         |
| 4    | TSP (Brute-Force & Held–Karp DP) | Compute minimal tour cost for small `n`                  |```

