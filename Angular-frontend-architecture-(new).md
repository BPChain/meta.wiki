# Services

Services are responsible for the API-Server communication and state synchronization.
Directory: /src/app/services/

## Chain-selector

### Interface

#### ChainItem

name: string,

target: string,

#### ChainSelection

isEmpty(): boolean

#### ChainSelectorService

selectedChains: ChainSelection

setSelectedChains(selectedChains: ChainSelection): void

## Data-retriever

### Interface


## Parameter-configurator

### Interface


## Recording-handler

### Interface


## Scenario-configurator 

### Interface


## User-authentication

### Interface


# Components
