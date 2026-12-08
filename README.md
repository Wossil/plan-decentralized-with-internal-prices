# Can Our Plants Plan for Themselves?

Coordinating a multi-plant manufacturer with internal prices instead of a central plan

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Wossil/decentralized-planning-with-internal-prices/blob/main/can_our_plants_plan_for_themselves.ipynb) · [Read the paper (PDF)](internal_prices.pdf) · [Problem statement (PDF)](problem_statement.pdf)

## The situation

A food manufacturer runs 25 plants that make three product lines. A central planning team builds one company-wide model and tells each plant exactly what to produce.

The plant managers want more control. They know their own lines and costs better than headquarters does. Leadership is open to it, but has one worry:

> If every plant plans for itself, will we still meet demand at the lowest total cost?

This project tests a middle path. Headquarters stops setting quantities and sets one internal price per product instead. Each plant plans independently around those prices, and headquarters adjusts the prices until total output matches demand.

## The answer

Yes, with a good price-update rule, and at a small, measurable cost.

- The prices converge fast. With a target-based (Polyak) update, the prices get within 1% of optimal in 6 rounds, and it takes 7 to 13 rounds whether there are 10 plants or 100.
- The update rule makes or breaks it. A fixed step never gets within 1%, and a shrinking step needs 264 rounds, about five years of weekly updates.
- Autonomy costs about 0.3% to 3%. Without knowing the optimal cost and without seeing plant costs, headquarters ends up with a plan 0.63% above optimal on the base case, and can certify that gap every round.

| Price-update rule | Rounds to get within 1% | After 300 rounds |
| --- | --- | --- |
| Fixed step (α = 0.05) | never | Stuck about 4% above optimal |
| Shrinking step (α = 0.5) | 264 | Within 0.02% |
| Polyak (target-based) | 6 | Exactly optimal prices |

![Convergence of the three price-update rules](convergence.png)

The catch: for problems this size, one central model still solves about 100× faster. The case for prices is autonomy, not speed.

## How it works

### What headquarters is trying to do

Plant $i$ can make $x_{ij}$ units of product $j$ at cost $c_{ij}$ per unit, up to $u_{ij}$ units of each product and $K_i$ units in total. The company needs exactly $d_j$ units of product $j$. A central planner would solve:

$$
\begin{aligned}
\min_{x} \quad & \sum_{i}\sum_{j} c_{ij}\,x_{ij} \\
\text{s.t.} \quad & \sum_{i} x_{ij} = d_j && \text{each product (demand)} \\
& \sum_{j} x_{ij} \le K_i && \text{each plant} \\
& 0 \le x_{ij} \le u_{ij}
\end{aligned}
$$

Only the demand constraints involve more than one plant. They're the only reason the plants need to coordinate at all.

### Replace the demand rule with prices

Headquarters charges plant output a price $\lambda_j$ per unit of product $j$:

$$
\begin{aligned}
L(x,\lambda) &= \sum_{i}\sum_{j} c_{ij}\,x_{ij} + \sum_{j} \lambda_j\Big(\sum_{i} x_{ij} - d_j\Big) \\
&= \sum_{i}\Big[\sum_{j} (c_{ij}+\lambda_j)\,x_{ij}\Big] - \lambda^\top d
\end{aligned}
$$

The bracketed term belongs to plant $i$ alone, so with prices fixed, every plant solves its own small problem using the adjusted cost $c_{ij} + \lambda_j$ and never sees the other plants. For any prices, the result is a lower bound on the best possible cost.

### How the prices move

$$
\lambda_j \;\leftarrow\; \lambda_j + \alpha_k\Big(\sum_{i} x_{ij} - d_j\Big)
$$

The update is just the demand mismatch. Overproduce a product and its price rises, so plants make less of it. Underproduce and the price falls.

## Removing the cheat

The Polyak rule uses the optimal cost as its target, which no real company knows. So each round, headquarters repairs the plants' proposals into a plan that meets demand, changing as few units as possible and without looking at plant costs. That repaired plan is real, so its cost is an upper bound, and it replaces the optimal cost as the Polyak target.

Now every round traps the optimum between two bounds, and the gap between them is certified without ever solving the central model.

![Upper and lower bounds closing in on the optimum](bounds.png)

| Plants | Rounds to certified 1% gap | Final certified gap |
| --- | --- | --- |
| 25 (base case, 3 products) | 17 | 0.63% |
| 10 | never | 1.82% |
| 25 | 93 | 0.54% |
| 50 | 25 | 0.26% |
| 100 | never | 2.77% |

The prices end up within about 0.1% of optimal. Nearly all of the remaining gap comes from the repair, which fixes the mismatch with the fewest changes instead of the cheapest ones, because headquarters can't see plant costs. That gap is the price of autonomy.

## The data

The company is fictional, but the data is structured like a real network:

- Plant sizes are lognormal: many mid-size plants and a few large ones.
- Costs are correlated: a product base cost plus a plant efficiency effect plus noise, so efficient plants are cheap across all products, and bigger plants tend to be cheaper.
- Demand is uneven: some products sell several times more than others.
- Every instance is feasible: demand is built from a plan that respects every plant's limits, using about 70% of total capacity.

## Future work

- Setup costs. Real plants pay a fixed cost to run a product line at all. That makes each plant's decision yes-or-no, and prices may no longer steer plants to the best plan.
- Uncertain demand. Demand is known exactly here. In reality it's a forecast that's usually off, so the plan needs to hold up when demand changes.
- A smarter repair. If plants shared limited cost information, such as a ranking of their cheapest products, the repair could close more of the gap without headquarters seeing full costs.
- Real data and larger networks. Calibrate the data to a real company, and solve plant problems in parallel for networks with hundreds of plants.

## Run it yourself

Click Open in Colab above and choose Runtime → Run all. Or locally:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook can_our_plants_plan_for_themselves.ipynb
```

The free Gurobi license that installs with `pip` covers every experiment here.

| File | What it holds |
| --- | --- |
| `can_our_plants_plan_for_themselves.ipynb` | Data, models, price loops, repair step, experiments and plots |
| `internal_prices.pdf` | Full write-up with the derivation |
| `problem_statement.pdf` | One-page problem statement |
| `requirements.txt` | Python packages |

---

*The company is fictional and all data is randomly generated with fixed seeds, so every result above is reproducible. Built by Rayan Ouassil, M.S. Operations Research Engineering, USC.*
