# Pooled Exploration Closes the Distributed Linear-Bandit Gap

How much exploration do agents need when learning from bandit feedback over a communication network?

For distributed adversarial linear bandits with finitely many actions, a mini-batch EXP2 algorithm that stabilizes the pooled loss estimate separates the cost of network communication from the cost of learning the loss vector. The resulting regret bound matches the lower bound up to logarithmic factors, with at most three real numbers communicated per action-space dimension per agent and round. A synchronized variant controls realized regret for all agents simultaneously against nonanticipating adaptive losses. The analysis explains why independent agents can share the exploration needed for stability as well as the variance reduction from pooling observations.

Keywords: distributed bandits, linear bandits, gossip, pooled exploration

[Paper](main.pdf) | [Supplement](supplement.pdf) | [Publication page](https://andotheror.github.io/p/pooled-exploration-closes-the-distributed-linear-bandit-gap.html) | [DOI](https://doi.org/10.5281/zenodo.25620323)
