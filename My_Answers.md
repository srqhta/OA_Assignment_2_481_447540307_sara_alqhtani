# My Answers - Assignment 2 (CFLP: Tabu Search vs Genetic Algorithm vs Gurobi)

**Student Information:**
- **Student ID:** ___________________________
- **Student Name:** ___________________________
- **Gurobi Version Used:** [ ] Academic [ ] Free
- **Date Completed:** ___________________________

> Use specific numbers from **YOUR** results (`results_student_<ID>.csv/.xlsx`) and reference the plots by name (e.g., "As shown in `gap_by_size.png`..."). Explain **why**, not only **what**.

---

## Section A: Solution Quality Analysis (4 marks)

### A1 (1 mark) - Overall Mean Optimality Gap

| | Tabu Search | Genetic Algorithm |
|---|---|---|
| Number of instances used (Gurobi optimal) | 144 | 144 |
| Mean gap (%) | 10.25% | 10.84% |

**Method with the lower overall gap:** [ x ] TS [ ] GA

**Comment:Tabu Search achieved a lower overall mean optimality gap of 10.25%, compared to 10.84% for Genetic Algorithm. The difference is 0.59 percentage points, indicating that Tabu Search produced solutions closer to the optimal Gurobi solutions on average. Both methods were evaluated on the same 144 instances for a fair comparison.**


---

### A2 (1 mark) - Gap by Instance Size

| | Small | Medium | Large |
|---|---|---|---|
| TS mean gap (%) | 8.95% | 10.45% | 11.33% |
| GA mean gap (%) | 9.73% | 11.01% | 11.78% |

**Does the gap increase with size?** TS: [ x ] Yes [ ] No  GA: [ x ] Yes [ ] No

**Comparison of the trends (TS vs GA):Both algorithms showed a higher gap as the instance size increased. For Tabu Search, the gap went from 8.95% for small instances to 11.33% for large ones. Genetic Algorithm showed a similar pattern, increasing from 9.73% to 11.78%. Tabu Search had a lower gap in all three sizes, but the difference between the two methods was relatively small.**


---

### A3 (1 mark) - Gap by Difficulty Level

| | Easy | Moderate | Expensive |
|---|---|---|---|
| TS mean gap (%) | 8.06% | 13.45% | 9.23% |
| GA mean gap (%) | 8.30% | 14.42% | 9.81% |

- Hardest difficulty for TS: Moderate
- Hardest difficulty for GA: Moderate

**Explanation:Moderate instances were the most difficult for both algorithms, as they had the highest average gaps. The gap was lower for easy instances and also decreased for expensive instances. Tabu Search performed slightly better than Genetic Algorithm across all three difficulty levels. This shows that the moderate instances were more challenging for both methods in this experiment.**


---

### A4 (1 mark) - TS vs GA Head-to-Head (`ts_vs_ga_scatter.png`)

- Fraction of instances where TS has a lower gap than GA: 75 ( 52.08% )
- Fraction of instances where GA has a lower gap than TS: 2  ( 1.39% )

**Instance types where one method consistently dominates:Tabu Search performed better in most instances, achieving a lower gap in 75 out of 144 cases. Genetic Algorithm had a lower gap in only 2 cases, while both methods achieved the same gap in 67 cases. This suggests that Tabu Search generally provided better solution quality. However, the results also show that the difference between the two methods was small in many instances, as they often produced equal gaps. Both methods achieved the same gap in 67 instances (46.53%), showing that their performance was equal in a considerable number of cases.**



---

## Section B: Computational Efficiency Analysis (4 marks)

### B1 (1 mark) - Computation Time and TS Speedup

| Mean time (s) | Small | Medium | Large |
|---|---|---|---|
| Gurobi | 9.11 | 11.18 | 4.85 |
| Tabu Search | 3.07 | 3.12 | 1.51 |
| Genetic Algorithm | 2.96 | 3.30 | 1.66 |

**TS speedup over Gurobi on large instances:** 5.18x

**Comment:Both Tabu Search and Genetic Algorithm required less time than Gurobi across the three instance sizes. Tabu Search was slightly faster than Genetic Algorithm for medium and large instances, while Genetic Algorithm was faster for small instances. The largest time difference between the two algorithms appeared in large instances, where Tabu Search took 1.51 seconds compared to 1.66 seconds for Genetic Algorithm. Overall, both heuristic methods were faster than Gurobi in this experiment.**


---

### B2 (1 mark) - GA Speedup vs TS Speedup

- Mean GA speedup over Gurobi (all sizes): 3.93x
- Mean TS speedup over Gurobi (all sizes): 5.31x
- Faster metaheuristic and by how much: Tabu Search by 1.38x

**Comment: Tabu Search achieved a higher average speedup than Genetic Algorithm compared to Gurobi. Its average speedup was 5.31x, while Genetic Algorithm achieved 3.93x. The difference was about 1.38x. This means that Tabu Search was more effective in reducing computation time on average across all instance sizes.**


---

### B3 (1 mark) - Growth of Gurobi Time vs Metaheuristic Time

| | Small -> Medium (x) | Medium -> Large (x) |
|---|---|---|
| Gurobi time growth | 1.23x | 0.43x |
| TS time growth | 1.02x | 0.49x |
| GA time growth | 1.11x | 0.50x |

**Comparison: Gurobi showed the largest increase in computation time when moving from small to medium instances, with a growth ratio of 1.23x. Tabu Search had almost no change in its execution time, with a ratio of 1.02x, while Genetic Algorithm increased slightly to 1.11x. From medium to large instances, the execution time decreased for all three methods. Overall, the metaheuristics showed more stable computation times than Gurobi as the instance size changed.**



---

### B4 (1 mark) - Quality-Speed Trade-off

**Method with the best balance of low gap and low time:** [ x ] TS [ ] GA [ ] Gurobi

**Justification (with numbers): Tabu Search provides the best balance between solution quality and computation time. It achieved an average gap of 10.25% with an average execution time of 2.57 seconds. Genetic Algorithm had a slightly higher gap of 10.84% and took 2.64 seconds on average. Although Gurobi provides optimal solutions, it requires more computation time. Therefore, Tabu Search is the better choice when both solution quality and speed are important.**


---

## Section C: Scalability Analysis (3 marks)

### C1 (1 mark) - Gap Heatmap (`gap_heatmap.png`)

- Highest TS gap: (size, difficulty) = (Large, Moderate) with 15.48%
- Highest GA gap: (size, difficulty) = (Large, Moderate) with 16.27%

**Interpretation: The heatmap shows that large instances with moderate difficulty had the highest average gaps for both algorithms. This suggests that this combination was the most challenging for Tabu Search and Genetic Algorithm. Genetic Algorithm reached a higher gap of 16.27%, compared to 15.48% for Tabu Search. Overall, Tabu Search handled this group slightly better.**


---

### C2 (1 mark) - Expected Scalability to Very Large Instances

**Method expected to scale better:** [ x ] TS [ ] GA

**Justification (algorithmic complexity and your observed results):Tabu Search is expected to scale slightly better based on our experimental results. Its average execution time was 2.57 seconds, compared to 2.64 seconds for Genetic Algorithm. Tabu Search improves one solution through neighborhood search, while Genetic Algorithm evaluates a population of solutions in each generation. This may lead to additional computational effort for Genetic Algorithm. However, the scalability of both methods depends on the problem size and parameter settings.**


---

### C3 (1 mark) - Validity of Gap Measurements When Gurobi Hits the Time Limit

- Instances where Gurobi did not prove optimality (from `gurobi_status`): 0 out of 144

**Effect on the validity of the gaps: Since Gurobi proved optimality for all 144 instances, the calculated optimality gaps are valid and can be used to compare the two metaheuristics with the optimal solutions. Therefore, none of the reported gaps is affected by a time limit or an unproven Gurobi solution.**


**Better benchmark: For instances where Gurobi cannot prove optimality, a better benchmark would be to use the best known lower bound and compare it with the solution obtained by each algorithm. This provides a more reliable evaluation than treating an unproven Gurobi solution as the optimal value.**


---

## Section D: Quality-Time Tradeoff Analysis (3 marks)

### D1 (1 mark) - 10-Second Time Budget (Medium Instances)

**Recommended method:** [ x ] TS [ ] GA

- Mean TS time / gap on medium instances: 3.12 s / 10.45%
- Mean GA time / gap on medium instances: 3.30 s / 11.01%

**Justification: Both methods meet the 10-second time limit for medium instances. However, Tabu Search is the better choice because it takes less time (3.12 seconds) and achieves a lower average gap (10.45%) than Genetic Algorithm, which takes 3.30 seconds with a gap of 11.01%. Therefore, Tabu Search provides better solution quality while also being slightly faster.**


---

### D2 (1 mark) - Quality Is the Top Priority

| Size | Recommended approach (TS / GA / Gurobi) | Justification (numbers) |
|---|---|---|
| Small | Gurobi | Gurobi proved optimality (0% gap), while TS had 8.95% and GA had 9.73%. |
| Medium | Gurobi | Gurobi proved optimality (0% gap), while TS had 10.45% and GA had 11.01%. |
| Large | Gurobi | Gurobi proved optimality (0% gap), while TS had 11.33% and GA had 11.78%. |

---

### D3 (1 mark) - Convergence Timing (3-5 convergence plots, pushed in `sample_convergence_plots/`)

**Selected plots:** 039_cflp_small_expensive_fac16_cli63, 080_cflp_medium_moderate_fac21_cli70, 136_cflp_large_expensive_fac26_cli67

| Instance | TS: iteration of best solution / total iterations | GA: generation of best solution / total generations |
|---|---|---|
| 039 (Small) | 8/8 | 4/4 |
| 080 (Medium) | 15/40 | 17/17 |
| 136 (Large) | 2/25 | 4/4 |

**What this implies for early stopping:The plots show that both algorithms can reach their best solutions at different stages of the search. For example, Tabu Search reached its best solution at iteration 2 in the large instance, out of 25 iterations. This suggests that early stopping could save computation time when the solution stops improving. However, the stopping rule should allow enough time for further improvements, especially in more challenging instances.**


---

## Section E: Algorithm Understanding (3 marks)

### E1 (1 mark) - Tabu Search: Tabu List and Aspiration Criterion

**How the tabu list prevents cycling: The tabu list stores recently performed moves and temporarily prevents the algorithm from reversing them. This helps Tabu Search avoid repeating the same solutions and getting stuck in a cycle. It also encourages the search to explore new solutions.**



**Role of the aspiration criterion: The aspiration criterion allows a tabu move if it leads to a solution better than the best solution found so far. This prevents the tabu list from blocking a useful move just because it is temporarily forbidden.**



**Concrete CFLP example** (a specific tabu move, and when aspiration would override it):

For example, in the CFLP problem, if a customer is reassigned from facility 1 to facility 2, the reverse move may be temporarily added to the tabu list to prevent the algorithm from repeating the same move. However, if reversing this move leads to a solution better than the best one found so far, the aspiration criterion allows it even though it is tabu.

In our experiment, instance 143 had a Gurobi optimal cost of 31,246.95. Tabu Search achieved a gap of 6.01%, while Genetic Algorithm achieved a gap of 7.15%. This shows that Tabu Search found a solution closer to the optimal result in this instance.

---

### E2 (1 mark) - Genetic Algorithm: Repair Operator and Crossover

**How the repair operator ensures feasibility, and what would happen without it:**

The repair operator checks the generated solutions and corrects constraint violations. In the CFLP problem, it helps ensure that each customer is assigned to an open facility and that the facility capacity is not exceeded. Without this step, the Genetic Algorithm could produce infeasible solutions, making the cost evaluation unreliable.

**How uniform crossover combines two parent CFLP solutions:**

Uniform crossover creates a child solution by randomly selecting genes from either parent. Each gene represents the facility assigned to a customer.

For example, if Parent 1 is [1, 1, 2, 2] and Parent 2 is [2, 1, 1, 2], a possible child could be [1, 1, 1, 2]. If this child violates a facility capacity constraint, the repair operator can adjust the assignments to make the solution feasible.

In our experiment, instance 080 (medium, moderate) provides a practical example of the Genetic Algorithm's performance. It reached a final cost of 16,428.19, with an optimality gap of 12.00%, by generation 17 out of 17 generations. The Gurobi optimal cost was 14,668.27. This result shows how the Genetic Algorithm improved its solution through successive generations.


---

### E3 (1 mark) - Trajectory-Based vs Population-Based Exploration

**Meaning for the exploration of the solution space:**
Tabu Search uses trajectory-based exploration, meaning it starts with one solution and improves it step by step by exploring its neighboring solutions. Genetic Algorithm uses population-based exploration, meaning it works with several solutions at the same time and combines them to create new solutions. This allows GA to explore different areas of the solution space, while TS focuses on improving one solution through successive moves.
In our experiment, Tabu Search achieved a slightly lower average gap (10.25%) than Genetic Algorithm (10.84%). This shows that TS performed slightly better under our experimental settings, although both methods use different exploration strategies.

| | Advantages for the CFLP | Disadvantages for the CFLP |
|---|---|---|
| Tabu Search (trajectory) | Focuses on improving a solution and can reach good solutions quickly. The tabu list also helps avoid repeating previous moves. | May focus too much on one area of the solution space and miss other promising solutions.|
| Genetic Algorithm (population) | Explores several solutions at the same time, which increases diversity and provides different possible facility assignments.| Requires more evaluations for the population and may need more time to improve the solutions.|

---

## Section F: Critical Reflection (3 marks)

### F1 (1 mark) – Most Important TS Hyperparameters

1. **Tabu Tenure (default = 10):** This determines how long a move's inverse remains forbidden in the tabu list. A value of 10 helps prevent the algorithm from repeating recent moves, while a very large value may restrict useful moves.

2. **Maximum Iterations (default = 200):** This sets the maximum number of search iterations. A higher value gives Tabu Search more opportunities to improve the solution, but it may also increase computation time.

3. **Maximum No-Improve Iterations (default = 40):** This allows the algorithm to stop early if no better solution is found for 40 consecutive iterations. It helps reduce unnecessary computation time when the search is no longer improving.

**What I would change and why:**

I would test a larger tabu tenure for more challenging instances to encourage wider exploration and reduce repeated moves. I would also experiment with different maximum no-improve values to determine whether allowing more search time improves solution quality enough to justify the additional computation time.

---

### F2 (1 mark) – Most Important GA Hyperparameters

1. **Population Size (default = 30):** This determines the number of candidate solutions in each generation. A larger population provides more diversity and explores more possible solutions, but increases computation time.

2. **Maximum Generations (default = 100):** This sets the maximum number of generations the algorithm can evolve. More generations give the GA additional opportunities to improve the solution, but require more runtime.

3. **Crossover Rate (default = 0.85):** This determines the probability of combining two parent solutions to produce offspring. A higher crossover rate allows more combinations of parent solutions and may help discover better solutions.

**Effect of increasing `population_size` / `max_generations` on quality and runtime:**

Increasing the population size allows the algorithm to explore more candidate solutions in each generation, while increasing the maximum number of generations gives it more opportunities to improve the solutions. Both changes may improve solution quality, but they also increase computation time. However, improvement is not guaranteed, as the algorithm may reach a point where additional generations provide little benefit. In our implementation, the algorithm can also stop early if no improvement occurs for 30 consecutive generations.

### F3 (1 mark) – Proposed Algorithmic Improvements

**Improvement for Tabu Search:**

I would improve Tabu Search by using an adaptive tabu tenure instead of keeping it fixed at 10 iterations. The tabu tenure could increase when the search repeatedly visits similar solutions and decrease when the search needs more flexibility. This may improve diversification, reduce cycling, and help the algorithm escape local optima. In our experiment, Tabu Search achieved an average optimality gap of 10.25% across 144 instances, showing good performance, but adaptive tenure could potentially improve solution quality further.

**Improvement for the Genetic Algorithm:**

I would improve the Genetic Algorithm by using an adaptive mutation rate instead of keeping it fixed at 0.10. The mutation rate could increase when the population stops improving and decrease when good solutions are being found. This may maintain population diversity and reduce premature convergence. In our experiment, the Genetic Algorithm achieved an average optimality gap of 10.84% across 144 instances, slightly higher than Tabu Search. Adaptive mutation could help the algorithm explore more promising solutions and improve its results.

## BONUS A: Tabu Search Improvement (+5%, optional)

*Leave this section empty if you do not attempt the bonus. See Section 8 of the guide. Your improved notebook (`StudentID_FirstName_LastName_Assignment2_IMPROVED.ipynb`) must be pushed to your repository.*

**(a) Screening results (small/moderate subset):**

| Enhancement tested | Mean gap before (%) | Mean gap after (%) | Improvement |
|---|---|---|---|
| Adaptive tenure | | | |
| Aspiration+ criterion | | | |
| Frequency-based memory | | | |
| Diversification restart | | | |

**(b) Selected enhancement and justification:**

[Name the enhancement you chose and explain why it gave the best improvement]

**(c) Full 144-instance results:**

| Metric | Original TS | Improved TS |
|---|---|---|
| Mean gap (%) | | |
| Mean runtime (s) | | |

**Improved results files (names in your repository):** ___________

---

## BONUS B: Genetic Algorithm Improvement (+5%, optional)

*Leave this section empty if you do not attempt the bonus.*

**(a) Screening results (small/moderate subset):**

| Enhancement tested | Mean gap before (%) | Mean gap after (%) | Improvement |
|---|---|---|---|
| Adaptive mutation | | | |
| Two-point crossover | | | |
| Memetic GA (TS + GA) | | | |
| Diversity preservation | | | |

**(b) Selected enhancement and justification:**

[Name the enhancement you chose and explain why it gave the best improvement]

**(c) Full 144-instance results:**

| Metric | Original GA | Improved GA |
|---|---|---|
| Mean gap (%) | | |
| Mean runtime (s) | | |

**Improved results files (names in your repository):** ___________

---

## Additional Comments (Optional)

[Any additional observations, challenges faced, or insights gained]

---

## Declaration

I hereby declare that:
- I have completed this assignment independently
- All numerical results are from MY experiments using MY student ID
- All analysis and interpretations are MY own work
- I have not copied results or answers from other students
- I understand the consequences of academic dishonesty

**Signature:** _______________________

**Date:** ___________________________

---

**END OF MY ANSWERS**
