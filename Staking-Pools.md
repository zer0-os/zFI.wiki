# zFi Staking Pools (zStake)

zFi staking pools are forked from [Illuvium v1 Staking](https://staking.illuvium.io/), this documentation will cover the high level usage and architecture of the staking pools, as well as drawbacks and other considerations.

The changes made to Illuvium Staking Pools was generally removal of code and genericism of variable names.
Chiefly the synthetic token creation was removed in favor of staking rewards only being in the base token which are distributed from an external wallet instead of being minted.

# Architecture

zStake consists of two contracts, the `zStakePoolFactory` and the `zStakeCorePool` which can be referred to as the "factory" and the "staking pool."
The factory has a parent relationship to the pools.

![image](https://user-images.githubusercontent.com/3459787/203133667-c33d4e04-cf95-44ca-82d1-3e8ec0af6d0d.png)

For a staking pool to operate it must be registered with a factory.

## Pool Weights

Each staking pool has a weight.
Based on the weight of a pool in relation to the sum of all pools registered to a factory, it receives a proportion of the rewards.

![image](https://user-images.githubusercontent.com/3459787/203134156-d9c70c37-ef8f-4f6a-ab7e-e4c50149493c.png)

At the factory level, a "reward per block" is set, and the "total weight" is derived from the weight of all staking pools.

At the pool level, a "weight" is set, and the "reward" is derived from it's weight in proportion to the factory's "total weight."


