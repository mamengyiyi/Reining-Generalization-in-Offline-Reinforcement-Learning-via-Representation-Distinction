# Reining Generalization in Offline Reinforcement Learning via Representation Distinction

This repository contains the revised version of our paper published at [NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/802a4350ca4fced76b13b8b320af1543-Abstract-Conference.html).

In offline reinforcement learning, a critic can overgeneralize from actions in the dataset and assign high values to actions rarely or never observed in the same state. This can lead the policy to favor poorly supported actions.

We introduce **Representation Distinction (RD)**, an auxiliary objective that helps the critic distinguish between in-distribution and out-of-distribution state-action pairs in its learned feature space.

## Erratum

We have uploaded a revised version of the paper to clarify an implementation detail in the ablation study presented in Figure 7.

Due to differences in implementation versions, PDDDAW used a hard-switching schedule at 500k training steps in Hopper-expert-v2, Walker2d-expert-v2, and HalfCheetah-medium-v2, while a smooth tanh-based weighting schedule was used in the remaining three environments. Under the hard-switching schedule, PDDDAW shares the same training objective as PDD before the switching point. With identical random seeds and training procedures during this stage, their learning curves coincide for the first 500k training steps.

We have updated the corresponding experimental description in the revised manuscript to clarify this distinction. We apologize for the omission and any confusion it may have caused.
