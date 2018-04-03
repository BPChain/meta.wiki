# Metrics

The metrics are used to illustrate the properties of different blockchain technologies. They can be used to compare different chains with more comprehensible indicators.

## Parameters

Parameters are values that can be measured simulating the blockchain.

### Blocktime

The blocktime defines the time it takes to mine or confirm a block. This parameter can only be read.

### Hashrate

The hashrate describes the number of hashes that can be calculated in a certain time span (1 sec).

### Fork length

### Difficulty

The difficulty describes the difficulty to mine a block. It varies over time to keep the average blocktime constant. The difficulty can be set but only in the genesis block.

### Costs / Hash

### Price / Transaction

### Reward / Confirmation

### Chain specific overtake factor

## Metrics

The metrics are values that combine parameters to be more comprehensible. 

### Efficiency

Depends on:
- Blocktime

Efficiency describes the average time a block needs to be confirmed / integrated into the Blockchain. To calculate the Efficiency we will average the Blocktimes over a certain time span. The Efficiency is directly proportional to the result.  

Efficiency ~ avgBlocktime

### Stability

Depends on:
- Blocktime

Stability describes the fluctuations of the blocktime. A higher deviation between the blocktimes leads to a worse stability. The stability refers to the standard deviation of the blocktimes indirectly proportional.

Stability ~ (1 / StandardDeviation( Blocktimes ))

### Time to consensus

Depends on:
- Fork length
- Blocktime

Time to consensus describes the time it needs until everyone knows about a new information stored in the blockchain. To calculate the time to consensus we multiply the average fork length with the average blocktime, because if the blocktime increases, the time to validate your transaction in the block increases. Consensus is only possible if a block is valid. To ensure this we add the fork length dependency. If the fork length increases, the number of blocks that have to be confirmed increases.

TimeToConsensus = Avg( ForkLength ) * Avg( Blocktime )

### Security

Depends on:
- Hashrate
- Costs / Hash
- Chain specific overtake factor

Security describes the difficulty to overtake the blockchain. It depends on the computing power you have to provide in combination with the percentage of nodes / computing power in the network you have to control to manipulate the chain.

Security = SpecificOvertakeValue * Avg( Hashrate ) * (costs / hash) / time

### Energy consumption
Depends on:
- Hashrate
- Costs / Hash

Energy consumption describes the power that is needed to run the blockchain for a specific time span.

Avg( Hashrate ) * time * cost / hash

### Transactions / min

Depends on:
- Blocktime
- Price / Transaction
- Reward / Confirmation

Transaction / min describes how many transactions can be stored within a minute according to the available currency, price and time to store.

## Comparison of different blockchain technologies

### Ethereum based chains

### Multichain

### Transaction focused chains

## Metrics framework
![Metrics](https://github.com/BPChain/meta/blob/master/pictures/metrics.png)
