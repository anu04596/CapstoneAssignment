## 📊 Analysis of Results & Plots

### 🔹 1. Locations Graph (Network Plot)
The network plot visualizes the warehouse and customer nodes (`C1`, `C2`, `C3`) connected by edges representing distances.  
Edge weights indicate travel distances, helping identify the shortest and most efficient delivery connections.

---

### 🔹 2. TSP Route Sequence
This plot shows the **optimal delivery route** computed using the Traveling Salesman Problem (TSP) approach.  
Optimal route: `Warehouse → C1 → C2 → C3 → Warehouse` with a **total minimal cost of 18 units**, confirming efficient route planning.

---

### 🔹 3. Parcel Value vs Weight Plot
This graph illustrates the trade-off between **parcel value** and **weight**.  
The greedy algorithm selects parcels with the **highest value-to-weight ratio**, here being `C1` and `C2`, maximizing value (110) under the vehicle’s 30-unit capacity.

---

### 🔹 4. Delivery Window Feasibility Plot
This plot compares **delivery time windows (earliest-latest)** with **actual arrival times**.  
Only `C2` is feasible within its time window, showing that dynamic programming optimization effectively respects timing constraints.

---

### 🔹 5. TSP Profiling Plot (n = 3–6 nodes)
Profiling results demonstrate the **exponential growth of computation time** as the number of delivery locations increases.  
This confirms the **NP-hard nature** of the TSP and the limits of brute-force methods beyond small instances.

---

### 🔹 Summary Insight
- **Recurrence and TSP** → Provide global optimal routes for small delivery sets.  
- **Greedy + DP** → Achieve realistic solutions under capacity and time constraints.  
- **Graph algorithms (Dijkstra, Prim)** → Offer efficient subroutines for path and connection optimization.  
- **Visualizations** → Help interpret trade-offs among **distance, time, and parcel value** in a logistics context.
