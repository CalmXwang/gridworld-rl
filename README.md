# Learning a path through GridWorld

A Gymnasium agent starts in the top left of a 5 × 5 grid and has 50 steps to reach the opposite corner. Each step costs 0.1, walking into a wall costs another 0.2, and reaching the goal returns 10.

![Episode returns for Q-learning and REINFORCE](returns.png)

The [notebook](gridworld.ipynb) contrasts a random policy, tabular Q-learning and the REINFORCE policy gradient algorithm. It also plots greedy actions and varies the learning rate and discount factor.

## Ten-seed comparison

Each method trained for 300 episodes per seed with a discount factor of 0.99. Over the final 50 episodes, Q-learning averaged **9.18** reward per episode and REINFORCE averaged **8.22**. These are training returns on this grid. The learning rates were 0.1 and 0.01 respectively.

[Mean returns for all 300 episodes](returns.csv)

## Run locally

```sh
python -m pip install -r requirements.txt
jupyter lab gridworld.ipynb
```

Run the cells in order. The environment is defined in the notebook and requires no external data.
