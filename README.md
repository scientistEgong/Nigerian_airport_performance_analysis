# Nigerian Domestic Aviation Passenger & Airport Performance Analysis

## 1. Executive Summary

This analysis examines the operational performance of domestic airlines using a synthetic dataset containing **3,001 flight records** across eight airlines.

The analysis conducted so far focuses primarily on **airline operational performance**, using total flight volume, on-time performance, delay rate, and cancellation rate.

The results show substantial differences in operational reliability among the airlines. **Green Africa Airways and Ibom Air recorded the highest on-time rates**, while **Max Air recorded the highest delay rate and lowest on-time rate**. Air Peace operated by far the largest number of flights in the dataset, but its large operational volume does not translate into the strongest reliability performance.

Overall, only **45.48% of flights were classified as on-time**, while **39.99% were delayed** and **3.07% were cancelled**. The remaining flights fall into the early category under the project's flight-timing classification.

These results indicate that operational performance varies considerably between airlines and that **flight volume alone should not be used to judge airline performance**. Rates provide a more meaningful basis for comparing airlines of different sizes.

---

# 2. Dataset Overview

The cleaned dataset contains:

**3,001 flight records**

The airlines represented are:

- Aero Contractors
- Air Peace
- Arik Air
- Green Africa Airways
- Ibom Air
- Max Air
- United Nigeria Airlines
- Valuejet

The analysis uses the following measures:

### Total Flights
The number of flight records for each airline.

### On-Time Flights
Flights classified as on-time according to the project's timing definition.

### Delayed Flights
Flights classified as delayed.

### Cancelled Flights
Flights classified as cancelled.

### On-Time Rate

**On-Time Flights ÷ Total Flights × 100**

### Delay Rate

**Delayed Flights ÷ Total Flights × 100**

### Cancellation Rate

**Cancelled Flights ÷ Total Flights × 100**

The distinction between **counts and rates** is important. Counts describe the scale of an airline's operations, while rates allow airlines of different sizes to be compared more fairly.

---

# 3. Airline Flight Volume

| Airline | Total Flights | Share of Dataset |
|---|---:|---:|
| Air Peace | 1,041 | 34.69% |
| Ibom Air | 480 | 15.99% |
| United Nigeria Airlines | 456 | 15.19% |
| Arik Air | 327 | 10.90% |
| Max Air | 279 | 9.30% |
| Valuejet | 201 | 6.70% |
| Aero Contractors | 133 | 4.43% |
| Green Africa Airways | 84 | 2.80% |
| **Total** | **3,001** | **100%** |

### Finding

**Air Peace has the largest operational volume**, with **1,041 flights**, representing approximately **34.69% of all flights in the dataset**.

This is considerably higher than Ibom Air's 480 flights and United Nigeria Airlines' 456 flights.

This means Air Peace is responsible for roughly one-third of the flight activity represented in this dataset.

However, high volume should not automatically be interpreted as high operational performance.

An airline operating more flights naturally has the opportunity to accumulate more on-time, delayed, and cancelled flights.

Therefore, **rates are more appropriate than raw counts when comparing reliability.**

---

# 4. Overall Operational Performance

Across all 3,001 flights:

| Metric | Number | Rate |
|---|---:|---:|
| Total Flights | 3,001 | 100% |
| On-Time Flights | 1,365 | **45.48%** |
| Delayed Flights | 1,200 | **39.99%** |
| Cancelled Flights | 92 | **3.07%** |

The remaining flights fall into the **Early** category under the project's timing classification.

### Finding

The overall on-time rate of **45.48%** means fewer than half of all flights in the dataset were classified as on-time.

At the same time, approximately **39.99%** of flights were classified as delayed.

This suggests that **delay performance is a significant operational issue within the dataset**.

Cancellation is comparatively less frequent, with an overall cancellation rate of approximately **3.07%**.

Therefore, based on the analysis conducted so far, **delays appear to be a much larger operational issue than cancellations**.

---

# 5. Airline Reliability Comparison

| Airline | Flights | On-Time Flights | On-Time Rate | Delayed Flights | Delay Rate | Cancelled | Cancellation Rate |
|---|---:|---:|---:|---:|---:|---:|---:|
| Aero Contractors | 133 | 58 | **43.61%** | 59 | **44.36%** | 7 | **5.26%** |
| Air Peace | 1,041 | 431 | **41.40%** | 456 | **43.80%** | 39 | **3.75%** |
| Arik Air | 327 | 140 | **42.81%** | 134 | **40.98%** | 13 | **3.98%** |
| Green Africa Airways | 84 | 52 | **61.90%** | 26 | **30.95%** | 0 | **0.00%** |
| Ibom Air | 480 | 289 | **60.21%** | 104 | **21.67%** | 9 | **1.88%** |
| Max Air | 279 | 105 | **37.63%** | 143 | **51.25%** | 8 | **2.87%** |
| United Nigeria Airlines | 456 | 187 | **41.01%** | 213 | **46.71%** | 11 | **2.41%** |
| Valuejet | 201 | 103 | **51.24%** | 65 | **32.34%** | 5 | **2.49%** |

---

# 6. Strongest On-Time Performers

The highest on-time rates are:

1. **Green Africa Airways — 61.90%**
2. **Ibom Air — 60.21%**
3. **Valuejet — 51.24%**
4. Aero Contractors — 43.61%
5. Arik Air — 42.81%
6. Air Peace — 41.40%
7. United Nigeria Airlines — 41.01%
8. **Max Air — 37.63%**

### Finding

**Green Africa Airways has the highest on-time rate at 61.90%.**

However, it is important to interpret this result carefully because Green Africa Airways has only **84 flights** in the dataset.

Ibom Air is therefore particularly notable because it combines a high on-time rate of **60.21%** with a much larger operational volume of **480 flights**.

This makes Ibom Air a stronger candidate for further investigation as a high-performing airline.

---

# 7. Airlines With the Highest Delay Rates

The highest delay rates are:

1. **Max Air — 51.25%**
2. **United Nigeria Airlines — 46.71%**
3. **Aero Contractors — 44.36%**
4. **Air Peace — 43.80%**
5. Arik Air — 40.98%
6. Valuejet — 32.34%
7. Green Africa Airways — 30.95%
8. **Ibom Air — 21.67%**

### Finding

**Max Air has the highest delay rate at 51.25%.**

This means more than half of Max Air's recorded flights were classified as delayed.

Its on-time rate is also the lowest among the eight airlines at **37.63%**.

This makes Max Air the clearest candidate for further operational investigation.

However, the current analysis does **not** establish why Max Air has a high delay rate.

Further analysis of delay reasons, airports, routes, months, and aircraft would be required before recommending a specific intervention.

---

# 8. Airlines With the Lowest Cancellation Rates

The cancellation rates are:

- Green Africa Airways — **0.00%**
- Ibom Air — **1.88%**
- United Nigeria Airlines — **2.41%**
- Valuejet — **2.49%**
- Max Air — **2.87%**
- Air Peace — **3.75%**
- Arik Air — **3.98%**
- Aero Contractors — **5.26%**

### Finding

Green Africa Airways recorded **no cancelled flights** in the dataset.

Ibom Air also recorded a relatively low cancellation rate of **1.88%**.

Aero Contractors recorded the highest cancellation rate at **5.26%**.

However, cancellation rates should be interpreted alongside flight volume. Aero Contractors has only **133 flights**, so a relatively small number of cancellations can produce a comparatively high rate.

---

# 9. Air Peace: Volume Versus Performance

Air Peace deserves separate attention because of its operational scale.

It recorded:

- **1,041 flights**
- **431 on-time flights**
- **456 delayed flights**
- **39 cancelled flights**
- **41.40% on-time rate**
- **43.80% delay rate**
- **3.75% cancellation rate**

Air Peace has the largest number of on-time flights (**431**) and also the largest number of delayed flights (**456**).

At first this may appear contradictory.

It is not.

Air Peace operates substantially more flights than the other airlines. Therefore, it can have the highest number of both successful and unsuccessful flight outcomes.

Its rates provide the more meaningful comparison.

At **41.40%**, its on-time rate is below the overall dataset rate of **45.48%**.

Its **43.80% delay rate** is also above the overall delay rate of **39.99%**.

### Finding

Air Peace is the **largest airline by flight volume in this dataset**, but its operational reliability does not rank among the strongest performers.

This demonstrates why **counts alone should not be used to evaluate airline performance**.

---

# 10. Ibom Air: Strong Overall Performance

Ibom Air recorded:

- **480 flights**
- **289 on-time flights**
- **104 delayed flights**
- **9 cancelled flights**
- **60.21% on-time rate**
- **21.67% delay rate**
- **1.88% cancellation rate**

Compared with the overall dataset:

| Metric | Ibom Air | Overall |
|---|---:|---:|
| On-Time Rate | **60.21%** | 45.48% |
| Delay Rate | **21.67%** | 39.99% |
| Cancellation Rate | **1.88%** | 3.07% |

### Finding

Ibom Air performs considerably better than the overall dataset on all three reliability measures.

Its on-time rate is approximately **14.73 percentage points higher** than the overall rate.

Its delay rate is approximately **18.32 percentage points lower** than the overall rate.

Its cancellation rate is also below the overall rate.

Therefore, based on the metrics currently available, **Ibom Air is one of the strongest operational performers in the dataset**.

---

# 11. Max Air: Area Requiring Investigation

Max Air recorded:

- **279 flights**
- **105 on-time flights**
- **143 delayed flights**
- **8 cancelled flights**
- **37.63% on-time rate**
- **51.25% delay rate**
- **2.87% cancellation rate**

Compared with the overall dataset:

| Metric | Max Air | Overall |
|---|---:|---:|
| On-Time Rate | **37.63%** | 45.48% |
| Delay Rate | **51.25%** | 39.99% |
| Cancellation Rate | **2.87%** | 3.07% |

### Finding

Max Air's major weakness is **delay performance rather than cancellation**.

Its cancellation rate is slightly below the overall dataset rate, but its delay rate is substantially higher.

This distinction is important.

The analysis therefore suggests that if management were investigating Max Air, the first area to examine would be **the causes and concentration of delays**, rather than cancellations.

---

# 12. Key Comparative Findings

The analysis currently supports the following findings:

### Finding 1 — Flight volume is highly concentrated

Air Peace accounts for approximately **34.69% of all flights** in the dataset, making it the largest operator by flight volume.

### Finding 2 — Overall on-time performance is below 50%

Only **45.48%** of all flights were classified as on-time.

### Finding 3 — Delays are a major operational issue

**39.99%** of flights were classified as delayed, making delays substantially more common than cancellations.

### Finding 4 — Ibom Air is a strong performer

Ibom Air achieved:

- **60.21% on-time**
- **21.67% delayed**
- **1.88% cancelled**

This is one of the strongest overall reliability profiles in the dataset.

### Finding 5 — Green Africa Airways has the highest on-time rate

Green Africa Airways recorded **61.90% on-time**, although its relatively small sample of **84 flights** means the result should be interpreted cautiously.

### Finding 6 — Max Air has the weakest reliability profile

Max Air recorded the lowest on-time rate (**37.63%**) and highest delay rate (**51.25%**).

### Finding 7 — Large flight volume does not equal strong performance

Air Peace operates the most flights but has an on-time rate of only **41.40%**, below the overall rate of **45.48%**.

### Finding 8 — Cancellation is not the primary operational problem

The overall cancellation rate is only **3.07%**, compared with a **39.99% delay rate**.

Therefore, the current evidence suggests that **improving delay performance would potentially be a more important operational priority than reducing cancellations**.

---

# 13. Management Implications

Based strictly on the analysis completed so far, management could consider the following areas.

### 1. Investigate the causes of delays

Because delays account for approximately **40% of all flights**, delay performance deserves deeper investigation.

The next analysis should examine:

- Delay reasons
- Airports
- Routes
- Months
- Aircraft types

This would help determine whether the delays are concentrated in specific operational areas.

### 2. Investigate Max Air's operational performance

Max Air's **51.25% delay rate** and **37.63% on-time rate** make it a priority for further investigation.

However, management should identify the underlying causes before taking corrective action.

### 3. Examine practices associated with high-performing airlines

Ibom Air's **60.21% on-time rate** and **21.67% delay rate** provide an opportunity for comparative analysis.

The next question should be:

> What operational characteristics are associated with Ibom Air's stronger performance?

### 4. Avoid evaluating airlines using passenger or flight counts alone

Airlines operate at different scales.

A large airline may naturally have more delayed flights simply because it operates more flights.

Therefore, management should use **rates alongside counts** when comparing operational performance.

---

# 14. Limitations of the Current Analysis

This report should not yet be treated as a complete aviation performance assessment.

The dataset is a **synthetic educational dataset**, not official Nigerian aviation statistics.

Furthermore, the current analysis does not yet establish:

- Which airports experience the most delays
- Which routes experience the most delays
- Why flights are delayed
- Which months have the highest delays
- Which aircraft types are associated with delays
- Passenger demand patterns
- Revenue performance
- Airport-level operational performance
- Delay severity distribution

Therefore, the conclusions above should be considered **preliminary findings from the airline-performance analysis**.

---

# 15. Recommended Next Analytical Question

The current analysis has answered:

> **Which airlines appear to perform better or worse operationally?**

The next logical question is:

> **Why are flights being delayed, and where are those delays concentrated?**

That moves the project from simply identifying a problem to investigating its potential causes.

The analytical chain becomes:

**Airline Performance → Identify performance differences → Investigate Delay Reasons → Investigate Airports/Routes/Months → Identify Patterns → Develop Management Recommendations**

---

# 16. Overall Conclusion

The analysis of 3,001 flight records shows significant differences in operational performance among the eight airlines.

**Ibom Air and Green Africa Airways demonstrate the strongest on-time performance**, while **Max Air demonstrates the weakest on-time performance and highest delay rate**. Air Peace dominates the dataset in terms of flight volume but does not demonstrate similarly strong reliability rates.

At the overall level, only **45.48% of flights were on-time**, while **39.99% were delayed** and **3.07% were cancelled**. This indicates that delays are a substantially larger operational issue than cancellations within the dataset.

The most important analytical lesson from the results is that **operational scale and operational performance are different concepts**. Air Peace has the largest number of flights and therefore the largest number of both on-time and delayed flights, but its rates provide a clearer picture of its reliability.

The current findings therefore point toward **delay management as the major area requiring further investigation**, with particular attention to Max Air's high delay rate and the operational characteristics associated with stronger performers such as Ibom Air.

Further analysis of delay reasons, routes, airports, time periods, aircraft types, passenger demand, and revenue is required before making broader operational recommendations.