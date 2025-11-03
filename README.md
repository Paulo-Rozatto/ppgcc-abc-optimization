# Artificial Bee Colony for C12 and Rolling Element Bearing Optimization

This repository implements the **Artificial Bee Colony (ABC)** algorithm to solve two constrained optimization problems:

1. **C12** — from the CEC2010 benchmark suite.  
2. **Rolling Element Bearing Design Problem** — maximizing the bearing’s dynamic load capacity.

Two penalty methods are compared:
- **Static penalty**: fixed penalization for constraint violations.  
- **Dynamic penalty**: progressively increases penalties during iterations.

---

## Experimental Setup

- **Algorithm:** ABC (from [MEALPY](https://github.com/thieu1995/mealpy))  
- **Runs:** 25 seeds per configuration  
- **Max FES:** 200,000  
- **Population size:** 50  

| Problem | Type | R values tested |
|----------|------|-----------------|
| C12 | Minimization | 1e4, 1e5, 1e6, 1e7 |
| Bearing Design | Maximization | 1e4, 1e8, 1e16, 1e20 |

---

## Results Summary

- The **static penalty** produced stable, feasible results for both problems.  
- The **dynamic penalty** showed higher sensitivity to \( R \) and occasional infeasible solutions.  
- For the bearing design, the ABC matched the literature result (~8.19×10⁴) close to **Heidari et al. (2019)** using **HHO (8.30×10⁴)**.

---

## References

- Heidari, A. A. *et al.* (2019). *Harris Hawks Optimization: Algorithm and Applications.* FGCS 97, 849–872.  
- Mallipeddi, R., & Suganthan, P. N. (2010). *CEC2010 Constrained Optimization Benchmark.*  

