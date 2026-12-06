# JUSTIFICATION — which route, and why

**Student:** Daurenuly Daulet

## 1. What was held identical

Within each comparison, all policies face the same shop and are scored by exact expected discounted return from the same starting stock in the continuing shop. Parts 1 and 3 set the common discount factor and pass the same ten seeds to the stochastic routes. Part 4 changes the fixed cost of placing an order and keeps the other shop parameters. The main comparison allows each method its supplied training budget. The budget study varies the days available to the two sample-based routes and reports the actual sweep days.

The implementation fills the Bellman backup, epsilon-greedy action selection, and the in-place Q-learning update. The supplied shop, drivers, scorer, and checks are used as provided. The Bellman checks passed for zero and constant value vectors and for selected actions with a nonconstant vector evaluated directly over demand outcomes. The Q-learning checks passed for greedy choice, legal random exploration and its mixture with greedy choice, and a temporal-difference update that modifies only one entry. These are checks of the component functions. Their coverage is limited to the cases exercised, so policy quality is assessed separately.

## 2. Why each route behaves as it does

**Order-up-to sweep.** Searching a small family of policies by simulation works well when a single target can express the right behavior. On the baseline shop every sweep chose level 4 and matched the optimum. A fixed fee favors placing fewer orders and buying more when an order is placed. At the chosen fee, value iteration orders up to 6 when stock is at most 2. A single-target rule cannot express both that trigger and that target. More simulation can improve selection among the supplied candidates, while the restriction on the policies remains.

**Value iteration.** The Bellman backup averages over all next-stock outcomes and adds the discounted continuation value to the expected immediate reward. The driver maximizes over legal orders and repeats the backup until the values settle. With a finite discounted model, this update contracts value differences, which explains why the method gives a stable benchmark without sampling shop days. Its guarantee depends on the model representing the actual demand and costs. Building or validating that model is a separate cost.

**Q-learning.** Each sampled day provides one temporal-difference target, combining observed profit and the discounted best legal action value at the next stock. Epsilon-greedy exploration gives less-tested actions a chance, and the declining per-pair step size reduces the influence of later individual samples. A calendar reset truncates data collection, so the final transition still uses a future value. With the fee, the learned policy can represent the ordering behavior that the sweep's family excludes, and its lower observed regret reflects that flexibility. Learning depends on repeated visits to useful state-action pairs. The finite-budget results cannot establish convergence or guarantee a steady improvement as the budget grows.

## 3. What was measured

The notebook fixes the seed list, discount factor, and supplied Q-learning settings. The learner uses the driver's visit-dependent step-size schedule and fixed exploration probability. The main tables give each sweep run 33,000 simulated days and each Q-learning run 100,000 days. Value iteration receives the table and uses zero simulated days. The results below are in tenge, with sample spread reported over ten runs for each stochastic route. Value iteration is deterministic.

| Shop | Route | Mean score | Score SD | Score range | Mean regret |
| --- | --- | ---: | ---: | --- | ---: |
| Baseline | Sweep | 8,460.2 | 0.0 | 8,460.2–8,460.2 | 0.0 |
| Baseline | Value iteration | 8,460.2 | — | — | 0.0 |
| Baseline | Q-learning | 8,421.0 | 41.5 | 8,341.5–8,460.2 | 39.2 |
| Fee of 200 | Sweep | 5,082.2 | 0.0 | 5,082.2–5,082.2 | 983.3 |
| Fee of 200 | Value iteration | 6,065.5 | — | — | 0.0 |
| Fee of 200 | Q-learning | 5,979.3 | 108.2 | 5,691.6–6,044.3 | 86.2 |

The exact sensitivity table in Part 4a shows that the best single-target policy loses 54.3 tenge at a fee of 50 and 983.3 tenge at a fee of 200. I used 200 for the full comparison because it makes the difference in ordering behavior and its cost visible while the optimum still has a positive return. Regret measures the shortfall from the optimum for the same shop in tenge, so it remains interpretable when the fee shifts all returns. Here it measures the quality of the final policy. The shared seeds give the stochastic methods a common set of replications and make it possible to inspect sensitivity to the draw.

The budget study below uses the fee shop and the same ten seeds. Q-learning uses the requested days. The sweep allocates complete episodes to each candidate level, so the actual days can fall short of the request, or exceed it at the smallest budget.

| Requested days | Sweep days used | Q-learning mean regret | Q-learning regret SD | Q-learning worst regret | Sweep mean regret | Sweep worst regret |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1,000 | 2,200 | 641.8 | 355.3 | 1,424.8 | 1,004.2 | 1,192.5 |
| 3,000 | 2,200 | 351.4 | 221.3 | 747.6 | 1,004.2 | 1,192.5 |
| 10,000 | 9,900 | 204.6 | 203.2 | 687.3 | 1,004.2 | 1,192.5 |
| 30,000 | 29,700 | 46.2 | 40.5 | 135.5 | 983.3 | 983.3 |
| 100,000 | 99,000 | 86.2 | 108.2 | 373.9 | 983.3 | 983.3 |

## 4. The choice, and what would reverse it

I recommend value iteration to a manager with a credible transition and reward model. In the fee shop it recovers the 983.3 tenge of discounted return left by the sweep and the 86.2 left on average by Q-learning. It needs zero simulated days because the table supplies the necessary information. The baseline sweep ties its score, so a manager who can simulate the baseline shop and wants a simple policy can use the sweep and avoid building the table.

With a meaningful delivery fee and no trusted model, I would favor Q-learning if the manager has a simulator or enough affordable experience under an exploration policy. At 30,000 days its mean regret was 46.2, versus 983.3 for the sweep at 29,700 days. This is close to a common sample budget and makes the value of the larger policy family visible. At the smallest requested budget, the learner had lower mean regret but higher worst observed regret than the sweep, which also used more days. A manager with little experience and a low tolerance for exploration could favor the simpler sweep where simulation is available and the single-target assumption is credible. When only live shop days are available, exploratory orders also carry real inventory and service costs, which should be weighed before deploying a learner.

## 5. What this comparison cannot settle

The baseline Q-learning shortfall of 39.2 is smaller than its across-seed score SD of 41.5. A single baseline run can match the optimum, so the mean describes this set of seeds better than it predicts any particular run. In the fee shop, the Q-learning score range stays above the main sweep score in the reported runs, but its mean regret rises from 46.2 at 30,000 days to 86.2 at 100,000. The variability in the budget table makes that difference insufficient evidence that additional experience generally hurts. The observed worst case is the worst of these seeds, rather than a guarantee about another run.

The test covers a synthetic, stationary one-product shop with immediate delivery. It does not establish performance with lead times, seasonal demand, or a misspecified transition model. The learner is tested at the supplied settings, so these results cannot rank alternative exploration and step-size schedules. The exact score evaluates the final policy and leaves out profit lost during training, model-building costs, and the real cost of obtaining shop days. Runtime measurements are specific to the session. To check how far the recommendation generalizes, I would repeat the matched-seed comparison on additional seed sets and test sensitivity to demand and model error before applying the ranking in a real store.

## 6. AI-use declaration

I used ChatGPT and Codex for this lab. Through chat, I asked for help interpreting the assignment, checking the deliverables against the rubric, and understanding the three approaches. The discussion covered what information each route needs, how the Bellman backup uses the transition table, and how Q-learning uses a sampled reward and the next stock level.

Codex drafted the decomposition, which I reviewed and approved before Codex committed it to my fork. Codex also wrote the Bellman backup, epsilon-greedy action selection, and Q-learning update in the marked notebook cells. It checked the functions locally against the instructor's tests and used the sensitivity table to select a delivery fee for the comparison. The shop, experiment drivers, scoring harness, and instructor checks came from the course repository.

I ran the notebook cells in Google Colab and exported the notebook with its saved outputs and the results file generated by the notebook. When Codex spotted the missing fee-sensitivity output in the first export, I reran the notebook and supplied the updated files. Codex checked the saved execution order and compared the reported scores, regret, and budget results with the JSON export. Codex also drafted this justification from the saved experiment outputs and provided a walkthrough of the implementation. The reported measurements are from my Colab run. I used no other AI tools for this lab.
