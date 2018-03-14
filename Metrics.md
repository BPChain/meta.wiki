# Metrics

## Parameters

### Blocktime

### Hashrate

### Fork length

### Difficulty

### Costs / Hash

### Price / Transaction

### Reward / Confirmation

## Values

### Efficiency

Depends on:
- Blocktime

Efficiency describes the average time a block needs to confirm a block (average blocktime)

### Stability

Depends on:
- Blocktime

Stability describes the fluctuations of the blocktime. A higher variance between the blocktimes leads to a worse stability.

### Time to consensus

Depends on:
- Fork length
- Blocktime

Time to consensus describes the time it needs until everyone knows about a new information stored in the blockchain.

avgForkLength * avgBlocktime

### Security

Depends on:
- Hashrate
- Costs / Hash
- Chain specific factor for confirmation

Security describes the difficulty to overtake the blockchain.

specificValue * avgHashrate * (costs / hash) / time

### Energy consumption
Depends on:
- Hashrate
- Costs / Hash

Energy consumption describes the power that is needed to run the blockchain.

averageHashrate * time * cost / hash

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