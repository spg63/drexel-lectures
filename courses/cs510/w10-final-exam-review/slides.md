---
theme: drexel
title: "CS 510 · Final Exam Review"
aspectRatio: 16/9
canvasWidth: 980
layout: cover
kicker: CS 510 · Week 10
---

# Final Exam Review

Artificial intelligence

<small>Sean Grimes</small>

---

# Material covered

- **Cumulative:** everything on the midterm is fair game again
   - Agents, search (uninformed, informed, local), adversarial search, MCTS
- **Since the midterm:**
   - Constraint satisfaction problems
   - Markov decision processes
   - Reinforcement learning
   - Machine learning and neural networks
- Lectures, in-class exercises, and homework assignments
- Russell & Norvig: the chapters matching each lecture

<Aside label="How to use this deck">The first part is a quick pass. If anything in it feels unfamiliar, go back to the midterm review and the original lectures.</Aside>

<!--
Final is cumulative. The pre-midterm material gets one slide per topic here; the midterm review deck has the detail. Everything after the midterm gets the same treatment the midterm review gave the first half.
TODO(Sean): add R&N chapter/section numbers to match the syllabus edition if you want them listed like the midterm review did.
-->

---
layout: section
kicker: Part 1
---

# Before the midterm

The quick pass

---

# Agents

- **Rational agent:** always acts to maximize its expected performance measure, given its percepts so far
   - **Percept sequence:** everything the agent has ever perceived
- **PEAS:** Performance measure, Environment, Actuators, Sensors
   - Performance needs to be *measurable*: give numbers
- **Task environment** dimensions:
   - Fully / partially observable · single / multi-agent · deterministic / stochastic
   - Episodic / sequential · static / dynamic · discrete / continuous
- Hardest case: partially observable, multi-agent, stochastic, sequential, dynamic, continuous

<!--
Quick pass. They should be able to write a PEAS description with a measurable performance measure, and classify an environment along every dimension with a one-line justification for each. The "hardest environment" question came up on the midterm, so they've seen the reasoning: blindfolded ball dodging, the 9.859... degree steering wheel, etc.
-->

---

# Problem formulation and uninformed search

- A **problem**: state representation, initial state, actions, transition result, goal test, path cost
- The search builds an **implicit graph** from the start node with a successor function
- Which node comes off the **open list** next decides the algorithm:
   - **BFS:** shallowest first (FIFO)
   - **DFS:** deepest first (LIFO)
   - **Iterative deepening:** DFS with depth limit 1, 2, 3, …
   - **UCS:** cheapest path cost first; with every step cost 1 it *is* BFS
- Know completeness, optimality, time and space for each

<!--
Same story as the midterm: the generic search loop plus the open-list ordering produces each algorithm. UCS with unit costs behaves like BFS. Completeness and optimality: BFS complete, optimal for unit costs; DFS neither in infinite spaces; IDS complete, optimal for unit costs, DFS memory; UCS complete and optimal with positive costs.
-->

---

# Informed search

- **Greedy best-first:** order the open list by $f(n) = h(n)$
- **A\*:** order by $f(n) = g(n) + h(n)$
   - $g(n)$: cost so far · $h(n)$: estimated cost to the goal
- **Admissible** heuristic: never overestimates, $h(n) \le h^*(n)$
   - A\* with an admissible heuristic returns an optimal path
   - $h(n) = 0$ is admissible but useless: A\* degrades to UCS
- **Anytime algorithm:** can return its current best answer whenever time or memory runs out

<Aside label="Exam tip">Most common midterm mistakes: losing track of the open list, not giving the final path, and filling in more steps than the question asked for.</Aside>

<!--
f is the evaluation function; h is the heuristic. Students mix those up. Remind them of the A* trace from the midterm: write every open-list line with f values and the closed list, and stop when the goal is popped, not when it's generated.
-->

---

# Local search

- Works on **complete states**; the path to the goal doesn't matter
   - Very low memory: good for huge or infinite state spaces
- **Hill climbing:** always move to a better neighbor
   - Gets stuck at local maxima, plateaus, ridges
- **Simulated annealing:** sometimes accept a worse move
   - Probability of a bad move shrinks as the temperature $T$ cools
- **Local beam search:** keep $k$ states instead of one

<!--
Memory usage question from the midterm: local search is low space complexity, and the path is irrelevant. Simulated annealing: random successor; take it if better, otherwise with probability that decreases as T decreases.
-->

---

# Adversarial search and MCTS

- **Minimax:** assume the opponent plays optimally; back values up the tree
   - Max takes the largest child, Min takes the smallest
- **Alpha-beta pruning:** $\alpha$ = best value for Max so far (only goes up), $\beta$ = best for Min so far (only goes down)
   - Prune when $\alpha \ge \beta$; same answer as minimax, less work
- **Monte Carlo tree search:** selection, expansion, simulation (random playout), backpropagation
   - Tree policy balances good children against unexplored ones
   - **ε-greedy:** exploit with probability $1-\varepsilon$, explore with $\varepsilon$
   - **UCB1:** pick the child with the best upper confidence bound (limits regret)

<!--
Be ready to trace minimax and alpha-beta on a small tree: which branches get pruned and why. MCTS: know the four phases and the two tree policies. ε-greedy shows up again in RL, so this is a good bridge.
-->

---
layout: section
kicker: Part 2
---

# Constraint satisfaction problems

---
layout: split
ratio: 1.15fr 1fr
---

# What a CSP is

::left::

- A special kind of search problem for **identification**: the goal matters, not the path
- **Variables** $X_i$, each with a **domain** $D_i$
- **Constraints** say which combinations of values are allowed
   - **Unary:** one variable (just shrinks its domain)
   - **Binary:** two variables, e.g. $\text{SA} \neq \text{WA}$
   - **Soft** (preferences): costs, giving optimization problems
- **Constraint graph:** nodes are variables, arcs are binary constraints

::right::

<img src="/img/csp-graph.png" class="fig" style="max-height:290px" />

<div class="caption">Tasmania is an independent subproblem</div>

<!--
Planning vs identification: standard search cares about the path; a CSP only cares about the final assignment. Map coloring and Sudoku are the running examples. Finite domains of size d give O(d^n) complete assignments. The graph structure is what lets general-purpose algorithms do better than plain search.
-->

---

# Backtracking search

- **Standard search formulation:**
   - State = partial assignment; initial state = $\{\}$
   - Successor: assign a value to one unassigned variable
   - Goal: assignment is complete and satisfies every constraint
- Every solution sits at depth $n$, so use DFS
   - Naive: $b = (n-\ell)\,d$ at depth $\ell$, giving $n!\,d^{\,n}$ leaves
- **Backtracking** = DFS + fixed variable order + fail on violation
   - Order doesn't matter: assignments are commutative, so only $d^{\,n}$ leaves
   - Check constraints as you go (incremental goal test)

<!--
Two improvements turn DFS into backtracking: one variable at a time in a fixed order, and check constraints at each assignment. Then the improvements: filtering, ordering, structure. That's the outline of the next three slides.
-->

---

# Filtering: forward checking and arc consistency

- **Filtering:** track domains of unassigned variables, cross off bad values
- **Forward checking:** after each assignment, remove neighbor values that conflict with it
   - Doesn't catch everything: NT and SA can both be left with only blue
- **Arc** $X \to Y$ is **consistent** iff every $x$ in the tail has *some* $y$ in the head that works
   - Delete from the *tail*
   - If $X$ loses a value, recheck every arc pointing into $X$
- **Arc consistency** detects failure earlier than forward checking; $O(n^2 d^3)$
   - Afterward there may be one, many, or *zero* solutions left, and you may not know it

<Aside label="Exam tip">Be ready to trace filtering by hand: show the domains after each step.</Aside>

<!--
Forward checking only propagates from assigned to unassigned variables. Arc consistency propagates constraint to constraint. Downside: more computation per step. Arc consistency still runs inside backtracking search; it's not a solver by itself. Detecting all future failures is NP-hard (it would solve the CSP).
-->

---

# Ordering: MRV and LCV

- **Minimum remaining values (MRV):** branch on the variable with the fewest legal values left
   - a.k.a. *most constrained variable*; "fail fast"
   - Answers: *which variable next?*
- **Least constraining value (LCV):** try the value that rules out the fewest values in neighboring variables first
   - Answers: *in what order do I try this variable's values?*
   - Can cost extra computation (re-run filtering per candidate)
- Used together: MRV cuts depth before failure, LCV makes the first value tried more likely to work

<!--
Why min for variables but least for values? We have to assign every variable eventually, so find failures early. We only need one value to work, so try the most promising first. That asymmetry is a classic short-answer question.
-->

---

# Structure and local search for CSPs

- **Independent subproblems** (connected components): $O\big(\tfrac{n}{c}\, d^{\,c}\big)$
   - $n=80, d=2, c=20$: 4 billion years vs. 0.4 seconds
- **Tree-structured:** $O(n\,d^2)$
- **Cutset conditioning:** assign the cutset every way, solve the residual trees: $O\big(d^{\,c}(n-c)\,d^2\big)$
- **Min-conflicts:** start complete, pick a conflicted variable, give it the value that violates the fewest constraints
   - Hill climbing on # violated constraints
   - n-queens in near-constant time for huge $n$, with high probability

<!--
Structure: small cutset makes nearly-tree CSPs fast. Min-conflicts solves n-queens in near constant time for huge n with high probability, and most random CSPs too, except in a narrow range of the constraints-to-variables ratio.
Summary of CSPs: states are partial assignments, goal test is constraints, basic solver is backtracking, speedups are ordering, filtering, structure.
-->

---
layout: section
kicker: Part 3
---

# Markov decision processes

---

# MDPs: definition

- **Non-deterministic search:** actions don't always do what you planned
- An MDP has:
   - States $s \in S$, actions $a \in A$, a start state, maybe terminal states
   - **Transition function** $T(s,a,s') = P(s' \mid s,a)$: the model / dynamics
   - **Reward function** $R(s,a,s')$
- **Markov:** outcomes depend only on the current state, not the history
- Want a **policy** $\pi^*: S \to A$ that maximizes expected utility, not a plan
- Grid world: 80% intended direction, 10% each side; small **living reward** each step

<!--
Policy vs plan: in deterministic search we wanted a sequence of actions; with noise we need an action for every state. A policy is a reflex agent. Living reward drives behavior: very negative living reward makes the agent rush to any exit, even the -1.
-->

---
layout: split
ratio: 1fr 1.9fr
---

# MDP search trees

::left::

- An **expectimax-like** tree from every state
- $V$ lives at states
- $Q$ lives at q-states

::right::

<img src="/img/mdp-tree.svg" class="fig" style="max-height:340px" />

<!--
This picture is the key to every equation that follows. V lives at state nodes, Q lives at q-state nodes. Max at states, expectation at q-states. If they can draw this, they can write Bellman.
-->

---

# Discounting

- Prefer more reward, and prefer it sooner
- **Discount** $\gamma$: each step down the tree multiplies in $\gamma$ once

$$
U([r_0, r_1, r_2, \dots]) = r_0 + \gamma r_1 + \gamma^2 r_2 + \cdots
$$

- $\gamma = 0.5$: $U([1,2,3]) = 1 + 1 + 0.75 = 2.75 < U([3,2,1]) = 4.25$
- Infinite games need a fix:
   - **Finite horizon:** stop after $T$ steps (policy then depends on time left)
   - **Discounting** with $0 < \gamma < 1$: smaller $\gamma$ means a shorter-term focus
- Discounting also helps the algorithms converge

<!--
Walk through the gamma = 0.5 example. Recall the discounting quiz: with gamma = 1 the agent walks to the big exit; with gamma = 0.1 it takes the close small exit. Living reward and discount together shape the policy.
-->

---

# Optimal quantities and the Bellman equations

- $V^*(s)$: expected utility starting in $s$ and acting optimally
- $Q^*(s,a)$: expected utility after taking $a$ in $s$, then acting optimally
- $\pi^*(s)$: the optimal action from $s$

$$
V^*(s) = \max_a Q^*(s,a)
\qquad
Q^*(s,a) = \sum_{s'} T(s,a,s')\big[R(s,a,s') + \gamma V^*(s')\big]
$$

$$
V^*(s) = \max_a \sum_{s'} T(s,a,s')\big[R(s,a,s') + \gamma V^*(s')\big]
$$

- How to be optimal: take the correct first action, then keep being optimal

<!--
The Bellman equations are a one-step lookahead relationship among optimal values. Map them onto the tree: max at the state, sum weighted by T at the q-state, reward plus discounted value of the successor.
-->

---

# Value iteration and policy extraction

- Start with $V_0(s) = 0$ (no steps left, no reward); repeat until convergence:

$$
V_{k+1}(s) \leftarrow \max_a \sum_{s'} T(s,a,s')\big[R(s,a,s') + \gamma V_k(s')\big]
$$

- $O(S^2 A)$ per iteration; converges to the unique optimal values
   - $V_k$ = optimal value with $k$ steps left; the policy often converges before the values do
- **Policy extraction** from values needs a one-step lookahead (and $T$, $R$):
   - $\pi^*(s) = \arg\max_a \sum_{s'} T(s,a,s')\big[R + \gamma V^*(s')\big]$
- From Q-values it's trivial: $\pi^*(s) = \arg\max_a Q^*(s,a)$

<Aside label="Exam tip">Know how to run one or two iterations of value iteration by hand on a small grid.</Aside>

<!--
Lesson: actions are easier to pick from Q-values than from values. That lesson is the whole reason Q-learning exists, so flag it here.
-->

---

# Policy iteration

- **Policy evaluation:** compute $V^\pi$ for a fixed policy (no max, one action per state)

$$
V^{\pi}_{k+1}(s) \leftarrow \sum_{s'} T(s,\pi(s),s')\big[R(s,\pi(s),s') + \gamma V^{\pi}_k(s')\big]
$$

   - $O(S^2)$ per iteration, or solve it as a linear system
- **Policy improvement:** one-step lookahead using $V^\pi$ to choose a new policy
- Repeat until the policy stops changing: still optimal, often faster
- Value iteration vs. policy iteration: both compute the optimal values
   - VI updates values and (implicitly) the policy every pass
   - PI does cheap fixed-policy passes, then one expensive improvement step

<!--
Without the max, Bellman is linear. Each new policy is better than the last or we're done. Both methods are offline planning: they need T and R.
-->

---
layout: section
kicker: Part 4
---

# Reinforcement learning

---

# From planning to learning

- **Still an MDP** and still looking for $\pi(s)$, but now we **don't know $T$ or $R$**
   - Must actually act and learn from samples $(s, a, s', r)$
- Solving an MDP is **offline planning**; RL is **online learning**
- Ideas from the double-bandit game:
   - **Exploration:** try unknown actions to get information
   - **Exploitation:** eventually use what you know
   - **Regret:** you'll make mistakes while learning
   - **Sampling:** chance means you have to try things repeatedly
- **Passive** RL: policy is fixed, learn its values · **Active** RL: you choose the actions

<!--
Passive is "watching a movie": the policy is fixed and you're along for the ride. Active is "playing the video game": you make the decisions. Model-based vs model-free is the other axis.
-->

---

# Model-based learning

- **Step 1:** learn an empirical MDP from experience
   - Count outcomes $s'$ for each $(s,a)$; normalize to estimate $\hat{T}(s,a,s')$
   - Record $\hat{R}(s,a,s')$ when you see $(s,a,s')$
- **Step 2:** solve the learned MDP as if it were correct (value or policy iteration)
- Example: `C, east` observed 4 times, reaching D 3 times and A once
   - $\hat{T}(C, \text{east}, D) = 0.75$, $\hat{T}(C, \text{east}, A) = 0.25$
- Works because eventually you learn the right model

<!--
Expected-age analogy: model-based estimates P(A) from samples, then computes the expectation. Model-free averages the samples directly; it works because samples appear with the right frequencies.
-->

---

# Passive RL: direct evaluation

- Follow $\pi$; every time you visit a state, record the discounted sum of rewards that followed; average them
- Good:
   - Easy to understand; needs no knowledge of $T$ or $R$
   - Eventually correct, from samples alone
- Bad:
   - Ignores how states connect; each state learned separately
   - Slow
- Example ($\gamma=1$): B and E both lead to C, yet get +8 and −2

<!--
Using the four episodes from lecture: B = +8, C = +4, D = +10, E = -2, A = -10. If B and E both go to C under this policy, how can their values differ? Because direct evaluation never uses the connection. That's the motivation for TD.
-->

---

# Temporal difference (TD) learning

- Learn from every transition $(s, \pi(s), s', r)$, as it happens
- Move $V(s)$ toward the value of whatever successor actually occurred:

$$
\text{sample} = R(s,\pi(s),s') + \gamma V^{\pi}(s')
$$

$$
V^{\pi}(s) \leftarrow (1-\alpha)\,V^{\pi}(s) + \alpha \cdot \text{sample}
\;=\; V^{\pi}(s) + \alpha\big(\text{sample} - V^{\pi}(s)\big)
$$

- **Exponential moving average:** recent samples count more; the past is forgotten
   - Decreasing the learning rate $\alpha$ over time gives converging averages
- Still policy evaluation, and you can't extract a policy from $V$ without $T$ and $R$

<!--
TD mimics the Bellman update with running sample averages. The last bullet is the problem statement for Q-learning: learn Q-values instead and action selection becomes model-free too.
-->

---

# TD trace

$\gamma = 1$, $\alpha = 0.5$. All values start at 0 except $V(D) = 8$.

<v-clicks>

1. Observe `B, east, C, −2`
   - sample $= -2 + V(C) = -2 + 0 = -2$
   - $V(B) = 0.5 \cdot 0 + 0.5 \cdot (-2) = -1$
2. Observe `C, east, D, −2`
   - sample $= -2 + V(D) = -2 + 8 = 6$
   - $V(C) = 0.5 \cdot 0 + 0.5 \cdot 6 = 3$

</v-clicks>

<Aside label="Exam tip">Write the sample, then the update, for every transition. Only the state you left changes.</Aside>

<!--
Same numbers as the lecture example. Point out that V(D) didn't change: TD updates the state you came from, using the current estimate of where you landed.
-->

---

# Active RL: Q-learning

- You choose the actions now; goal is the optimal policy
- **Q-learning** = sample-based Q-value iteration. For each $(s,a,s',r)$:

$$
\text{sample} = r + \gamma \max_{a'} Q(s',a')
\qquad
Q(s,a) \leftarrow (1-\alpha)\,Q(s,a) + \alpha \cdot \text{sample}
$$

- **Q-table:** one row per state, one column per action; the policy is the max in each row
- **Off-policy:** converges to the optimal policy even if you act suboptimally
   - You have to explore enough
   - The learning rate must eventually get small, but not too quickly

<!--
Q-learning loop from lecture: initialize the table, pick an action from the table, execute, observe s' and r, update, repeat. Off-policy is the "amazing result": in the limit it doesn't matter how you select actions.
-->

---

# Exploration and regret

- **ε-greedy:** with probability $\varepsilon$ act randomly, else follow the current policy
   - Keeps thrashing once learning is done: lower $\varepsilon$ over time
- **Exploration function:** explore where badness isn't established yet
   - $f(u,n) = u + k/n$: an optimistic utility from value estimate $u$ and visit count $n$
   - Modified update: $Q(s,a) \leftarrow_{\alpha} R + \gamma \max_{a'} f\big(Q(s',a'), N(s',a')\big)$
   - The bonus propagates back to states that *lead* to unknown states
- **Regret:** total cost of your mistakes while learning vs. acting optimally all along
   - Random exploration and exploration functions both end up optimal; random has higher regret

<!--
Minimizing regret means optimally learning to be optimal, not just eventually being optimal. Tie back to UCB1 in MCTS: same exploration/exploitation tradeoff.
-->

---

# Approximate Q-learning

- Too many states to visit, or to store in a table: **generalize**
- Describe a state with **features** $f_i(s,a)$: distance to closest ghost, to closest dot, …

$$
Q(s,a) = w_1 f_1(s,a) + w_2 f_2(s,a) + \cdots + w_n f_n(s,a)
$$

$$
\text{difference} = \big[r + \gamma \max_{a'} Q(s',a')\big] - Q(s,a)
$$

$$
w_i \leftarrow w_i + \alpha \cdot \text{difference} \cdot f_i(s,a)
$$

- Good: experience is summed up in a few numbers
- Bad: states can share features but differ in value

<!--
Intuition for the weight update: if something unexpectedly bad happens, blame the features that were on, and avoid every state with those features. Compare to exact Q-learning: Q(s,a) <- Q(s,a) + alpha * difference.
-->

---
layout: figure
caption: "Atari from raw pixels: far too many states for any table, so a network maps state to one Q-value per action"
---

# Deep Q-Network = Q-learning + a neural network

<img src="/img/q-vs-dqn.svg" style="max-height:330px" />

<!--
84x84 pixels, 4 frames, 256 gray levels: no table can hold that. DQN (Mnih et al., Nature 2015) takes the state as input and outputs one Q-value per action. Professional-level play on most Atari games.
-->

---
layout: section
kicker: Part 5
---

# Machine learning and neural networks

---

# What machine learning is

- Improve at **task T**, measured by **performance P**, from **experience E**
   - Backgammon: T = play, P = games won, E = previous games
- Ways to learn:
   - **Supervised:** examples come with labels (handwriting, image classes)
   - **Unsupervised:** no labels; e.g. clustering into meaningful classes
   - **Reinforcement learning** · **Learning from demonstration**
- **Inductive learning:** given examples $\langle x, f(x) \rangle$, find a hypothesis $h \approx f$
   - $h$ is **consistent** if it agrees with $f$ on every training example

<!--
Curve-fitting example from lecture: many consistent hypotheses, of varying complexity. Be able to classify a scenario as supervised, unsupervised, RL, or demonstration.
-->

---

# From neurons to units

- **Neuron:** dendrites take weighted inputs, the soma sums them, the axon fires if the sum passes a threshold
- **Neural plasticity:** learning changes connection strength, not the number of neurons
- **Hebbian learning:** if $x_i$ keeps triggering $y$, strengthen the connection

$$
w_i \leftarrow w_i + \eta\, x_i\, y
$$

- **Artificial unit:** weighted sum plus bias weight, then an **activation function**
   - Step (threshold) · sigmoid $1/(1+e^{-x})$ · **ReLU** $\max(0,x)$, the most common today
   - The bias weight shifts where the threshold sits

<!--
Hebb's rule is the ancestor of a lot of learning algorithms. Sigmoid note: same shape as logistic regression. Sigmoid trace from lecture: (-0.06)(2.7) + (-2.5)(-8.6) + (1.4)(0.002) = 21.34, and the sigmoid of that is essentially 1.
-->

---
layout: split
ratio: 1.25fr 1fr
---

# Multilayer perceptrons and backprop

::left::

- **Backpropagation** (supervised):
   - Random initial weights; feed an example forward; compare with the target
   - Push the error back, layer by layer, using the **chain rule**
   - Repeat thousands to millions of times
- **Gradient descent:** $\nabla J$ points uphill, so step the other way
   - **SGD:** update after every training example
- Linear activations draw only straight boundaries, *however many layers*

::right::

<img src="/img/mlp.svg" class="fig" style="max-height:320px" />

<!--
The decision-boundary animation from lecture: each example nudges the boundary. Nonlinear activations are what let a network draw curved boundaries without changing the data itself.
-->

---

# Deep learning and the curse of dimensionality

- **Representation learning:** learn the features, don't hand-design them
   - Handcrafted features are slow to make, over-specified and incomplete, and redone per task
- **Deep** networks learn layers of increasing abstraction (edges → combinations of edges → objects)
- **Curse of dimensionality:** with $D$ features of 10 values each, full coverage needs $10^{D}$ samples
   - High-dimensional data is sparse; neighbors are far apart
   - A motivation for dimensionality reduction, done intelligently

<!--
1 feature in [0,9]: 10 samples. 2 features: 100. An image: millions of features, so complete coverage is impossible. Neural nets parameterize and learn a similarity kernel instead of relying on nearby examples.
-->

---
layout: split
ratio: 1.15fr 1fr
---

# Pre-training and autoencoders

::left::

- Why plain backprop struggles on deep nets:
   - **Diffusion of gradient:** error fades on its way back, so early layers barely train
   - Few labels, lots of unlabeled data; more local minima
- **Greedy layer-wise training:** train layer 1 unsupervised, freeze it, train layer 2 on its output, …
   - Then train a supervised top layer, then fine-tune everything
- Each layer is an **autoencoder:** compress, then reconstruct the input

::right::

<img src="/img/autoencoder.svg" class="fig" style="max-height:330px" />

<!--
The autoencoder is forced through a bottleneck, so it has to learn features that describe what the previous layer produced. Reconstruction error is the training signal; no labels required.
-->

---

# What to expect

- **Cumulative**, open notes and open book, open for multiple days (like the midterm). Open from Sunday 12/6, 8am until Wednesday 12/9, 11:59pm. 
- Short answer:
   - Explain terminology; advantages and problems of different approaches
   - Formulate problems: PEAS, task environments, CSP variables/domains/constraints
- Trace algorithm steps:
   - Search open lists, alpha-beta, CSP filtering, value iteration, TD and Q-learning updates
- True/false, multiple choice, matching
- Worth more than the midterm: study accordingly

<!--
TODO(Sean): confirm the logistics line (dates, window, open-notes policy) matches what's announced for this term. The W9 reminder slide said cumulative, open multiple days, open notes/book.
-->

---

# In-class exercises: weeks 1–5

| Week | Exercise | Form |
|---|---|---|
| 1 | Is AI possible? | [forms.gle/ZHyLqtXXv58z8JBw5](https://forms.gle/ZHyLqtXXv58z8JBw5) |
| 1 | PEAS: autonomous Mars rover | [forms.gle/1zBXwZBVjvE2b7Pp6](https://forms.gle/1zBXwZBVjvE2b7Pp6) |
| 2 | PEAS: autonomous Mars rover | [forms.gle/sxLMvQrpWJt3zdKa6](https://forms.gle/sxLMvQrpWJt3zdKa6) |
| 3 | Romanian railroad with UCS | [forms.gle/ZPkJHhvHQKgep5AG9](https://forms.gle/ZPkJHhvHQKgep5AG9) |
| 3 | Romanian railroad with A\* | [forms.gle/ERET4LiZvMrgzh1dA](https://forms.gle/ERET4LiZvMrgzh1dA) |
| 4 | Minimax on a game tree | [forms.gle/DBjHHUhmD8j5CsCG6](https://forms.gle/DBjHHUhmD8j5CsCG6) |
| 4 | Same tree, redone with alpha-beta | [forms.gle/UHsNeg9svutqrFqm8](https://forms.gle/UHsNeg9svutqrFqm8) |
| 5 | Airport placement on the Romania map | [forms.gle/6z3xMpoj35xFJwiBA](https://forms.gle/6z3xMpoj35xFJwiBA) |

<!--
Google Forms links pulled from the original lecture decks, in lecture order. Redo these as practice; they're the closest thing to exam questions we have.
-->

---

# In-class exercises: weeks 6–9

| Week | Exercise | Form |
|---|---|---|
| 6 | Backtracking search (skipped in class) | [forms.gle/7V7ConVNUrN1N5ze7](https://forms.gle/7V7ConVNUrN1N5ze7) |
| 6 | CSP review | [forms.gle/rrFUvf9oQH7bCDjc8](https://forms.gle/rrFUvf9oQH7bCDjc8) |
| 7 | Optimal values on a 2×2 grid | [forms.gle/4B1ghjAn8ZVRg7Ey5](https://forms.gle/4B1ghjAn8ZVRg7Ey5) |
| 7 | MDP take-home (watch the wording) | [forms.gle/EMo6hgzHSZfDKdqCA](https://forms.gle/EMo6hgzHSZfDKdqCA) |
| 8 | TD learning updates | [forms.gle/hXYMqHjGvHJsr5gL6](https://forms.gle/hXYMqHjGvHJsr5gL6) |
| 9 | Neural unit outputs | [forms.gle/d4FMWy4b2XUkPriY6](https://forms.gle/d4FMWy4b2XUkPriY6) |

<Aside label="Study tip">Redo the exercises before you look at your old answers. The trace-style ones are the closest thing to exam questions.</Aside>

<!--
Week 6's first exercise was skipped in class but the form still works. Week 7's second one was the take-home.
-->

---
layout: statement
kicker: Questions
hide: true
---

# What do you want to go over again?

Then Jeopardy.
