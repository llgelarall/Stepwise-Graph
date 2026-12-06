# Fault Tolerance in Stepwise Irregular Graphs

This project investigates the fault-tolerant behavior of stepwise irregular graphs through Python simulations using NetworkX. It analyzes how progressive node and edge failures affect graph fragility and resilience and explores the mathematical relationship between these metrics.

## Graph Models

Two graph families are investigated, where $d(v)$ denotes the degree of vertex $v$:

| Graph | Degree constraint for every edge $(u,v)$ | Implementation |
| --- | --- | --- |
| SNI | $\lvert d(u)-d(v)\rvert=1$ | Layered tree with progressively decreasing vertex degrees |
| SEI | $\lvert d(u)-d(v)\rvert\leq1$ | Complete graph with one randomly removed edge |

## Methodology

1. Generate SNI and SEI graphs using NetworkX.
2. Simulate progressive node and edge failures using random or degree-based selection and a configurable removal probability.
3. Calculate fragility and resilience after fault-injection steps.
4. Analyze the effects of graph size and failure probability on both metrics.
5. Normalize the results and apply polynomial regression to model their relationship.

## Fault-Tolerance Metrics

**Fragility:** Calculated as the negative largest eigenvalue of the adjacency matrix $A_t$ at simulation step $t$:

$$
F_t=-\lambda_{\max}(A_t)
$$

**Resilience:** Evaluated using the cumulative size of the largest connected component during progressive failures, as defined in the original implementation.

## Experimental Results

- SNI graphs with maximum degrees 3–6 and SEI graphs with 3–9 vertices are evaluated.
- Failure probabilities of 0.1, 0.3, 0.5, 0.7, and 0.9 are investigated.
- Progressive failures generally increase signed fragility toward zero and decrease the calculated resilience.
- Normalized results exhibit an inverse relationship between fragility and resilience, approximated using polynomial regression.

These observations are specific to the simulated configurations. The fitted relationships are exploratory; metric alignment, fit-error calculation, and repeated randomized trials require further validation.

## Getting Started

```bash
pip install networkx numpy matplotlib scipy scikit-learn notebook
jupyter notebook Final_version.ipynb
```

The original notebook uses Python 3.9.13. Minor compatibility changes may be required with newer dependency versions.

## Repository Contents

- [Final_version.ipynb](Final_version.ipynb): Simulation, experimental results, and visualizations.
- [Original project report (Persian)](<گزارش پروژه نهایی فالت.pdf>): Detailed methodology and analysis.

## Author

**Gelara Jafari Pouyani**

Developed as a graduate-level Fault-Tolerant Systems course project.
