# DECOMPOSITION — the task in named parts, before any code

**Student:** Daurenuly Daulet

## 1. The subproblems

1. **Define the shop and experiment conditions.** Use the supplied shop to define legal orders, daily profit, and how demand changes the stock. Specify the baseline, the delivery-fee experiment, and the sample budgets.
2. **Search order-up-to policies.** Simulate each candidate target stock level and select a target using the supplied sweep. This route can reset and simulate the shop to compare candidates.
3. **Plan with value iteration.** Use the transition and reward tables to estimate the best return from each stock level and extract a legal ordering decision for each state.
4. **Learn from sampled days.** Use epsilon-greedy action selection and update the Q-table from observed transitions. At the end of training, extract a greedy ordering policy.
5. **Score policies and run comparisons.** Evaluate the policies under one exact scoring rule. Use the baseline, fee sensitivity, the selected fee, and the budget experiment to measure how policy quality and cost change.
6. **Defend a recommendation.** Use the recorded measurements and each route's information requirements to recommend a method for a particular manager and explain when that advice would change.

The three search methods each own the construction of their policies. The comparison owns evaluation, including the exact benchmark for regret, and the write-up owns interpretation. Together these parts cover policy construction, the baseline and sensitivity experiments, the sample-budget comparison, and the final recommendation.

## 2. Inputs, outputs and data flow

Let `N` be the number of stock levels and `A` the number of order quantities represented in the tables. Stock and order quantity are integers. A policy maps each of the `N` stock levels to one legal order.

| Subproblem | Inputs | Outputs and checks |
| --- | --- | --- |
| Define shop and experiment conditions | Supplied shop parameters, demand probabilities, starting stock, discount factor, experiment seeds, fee candidates, sample budgets | Shop configurations, simulator, and the stock-dependent legal action sets. Each demand distribution is normalized, and each configuration has a valid starting stock and at least one legal order per state. The model available to value iteration and the scorer comes from the same shop configuration as the simulator used by the sample-based methods. |
| Search order-up-to policies | Simulator, candidate integer target levels, seed, and sampling budget | A selected target and its policy, which orders `max(0, target - stock)`, plus the actual number of simulated days. Record any case in which the supplied sweep needs more days than requested to evaluate candidates. |
| Plan with value iteration | Transition probabilities `P` of shape `(A, N, N)`, reward table `R` of shape `(N, A)`, discount factor, legal actions, and the driver's stopping settings | Each backup maps a value vector of shape `(N,)` to action values of shape `(N, A)`. The driver extracts a legal policy and reports the work performed. If the driver fails to converge, investigate before using its output as the optimum. |
| Learn from sampled days | Simulator, legal actions, seed, day budget, discount factor, exploration probability, and supplied step-size schedule | An `(N, A)` Q-table updated from observed stock, order, reward, and next stock. Extract one greedy legal action per stock level and report the observed days and updates. Run the supplied checks on action selection and the update before training. |
| Score policies and run comparisons | Legal policies, matching shop configurations, common exact scorer, prescribed seeds and budgets, and per-route work counts | Discounted return from the common starting stock, regret relative to the converged value-iteration policy, spread across seeds for stochastic routes, and cost measures. Verify the policy is legal before scoring. Export the notebook's results as `results.json`. |
| Defend a recommendation | Notebook tables, `results.json`, route information requirements, and manager constraints | `JUSTIFICATION.md` with a recommendation, evidence tied to the fee and budget used, conditions that would reverse the choice, and limits of the comparison. Check each reported number against the notebook output. |

The shop configuration feeds all route runs and the scorer. Each route passes a policy and its work counts to the comparison. First compare the baseline policies. Then use the fee-sensitivity results to choose a positive delivery fee and compare all three routes on that shop. In the budget experiment, give the sweep and Q-learning the prescribed day budgets, showing the actual count where the sweep has a minimum. Value iteration remains the model-based reference. The scored tables feed the notebook output, the JSON export, and the written recommendation.

## 3. Constraints, assumptions and the reason for the split

- **Shop and evaluation.** The shop has one product, immediate replenishment, stationary demand, and lost sales. Morning stock is sufficient for a decision under these assumptions. Hold the shop, starting stock, discount factor, and scoring rule fixed within each comparison, and use the same prescribed ten seeds for the stochastic routes. Change only the fixed charge on days with a positive order in the fee experiment. Score the final policies by exact expected discounted return in the continuing shop.
- **Information and action constraints.** The sweep selects from a single-target family using the simulator. Value iteration uses the full shop model and maximizes over legal orders. Q-learning updates from individual simulated days and restricts both exploration and maximization to legal actions. A training episode's calendar cutoff is a truncation of the continuing shop, so the final sampled transition still has a continuation value.
- **Cost and interpretation.** Count simulated days separately from computational work. Value iteration can use zero simulated days because it receives the transition and reward tables. The scorer's access to the model is an evaluation assumption shared across policies. Compare seed-to-seed spread before interpreting small average differences. The experiment measures policy return and the work required to obtain the policy under the supplied conditions.

I considered splitting the work by experiment, with one subproblem for the baseline, one for the delivery fee, and one for the budget study. Each of those parts would then have to specify policy construction and evaluation again. A shared policy interface and scorer give each method one implementation and make it easier to identify what changed across runs. The sweep and Q-learning stay separate because the sweep needs repeatable trials for candidate policies, while Q-learning updates its decisions from transitions gathered during exploration.

The assumption with the greatest impact is that the supplied model and simulator represent the same stationary shop. If they disagree, the exact scorer can favor a policy for the modeled demand and costs while sampled experience reflects a different process. The measured regret and any recommendation based on it would then apply only to the modeled shop.
