# Services

Services are responsible for the API-Server communication and state synchronization.
Directory: /src/app/services/

## Chain-selector

### Interfaces

#### ChainItem

name: string,

target: string,

#### ChainSelection

isEmpty(): boolean

#### ChainSelectorService

selectedChains: ChainSelection

setSelectedChains(selectedChains: ChainSelection): void

## Data-retriever

### Interfaces

#### ChainData

```javascript
access: string
avgBlocktime: Array<number>
avgDifficulty: Array<number>
avgGasPrice: Array<number>
avgHashrate: Array<number>
chainName: string
numberOfHosts: Array<number>
numberOfMiners: Array<number>
timestamp: Array<string>
target: string
```


## Parameter-configurator

### Interface


## Recording-handler

### Interface


## Scenario-configurator 

### Interface


## User-authentication

### Interface


# Components
