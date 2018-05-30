# Services

Services are responsible for the API-Server communication and state synchronization.
Directory: /src/app/services/

## Chain-selector

### Interfaces

#### ChainItem

```javascript
name: string,
target: string,
```

#### ChainSelection

```javascript
isEmpty(): boolean
```

#### ChainSelectorService

```javascript
selectedChains: ChainSelection
setSelectedChains(selectedChains: ChainSelection): void
```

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
#### DataRetrieverService

```javascript
getPublicChainApiData(chain: string, timeSpan: object): Observable<ChainData>
getPrivateChainApiData(chain: string, target: string, timeSpan: object): Observable<ChainData>
getChainData(selectedChains: ChainSelection, timeSpan): Observable<Array<ChainData>>
getReplayApiData(chain: string, target: string, startTime: string, endTime: string): Observable<object>
chainInfo(): Observable<string>
setChainParameters(parameters: object): Observable<string>
```

## Parameter-configurator

### Interface

```javascript
chainInfo(): Observable<string>
setChainParameters(parameters: object): Observable<string>
startChain(chainName: string, target: string): Observable<string>
stopChain(chainName: string, target: string): Observable<string>
switchChainTo(chainToStop: string, chainToStart: string, target: string): Observable<string>
```
## Recording-handler

### Interface

```javascript
replaying: boolean
recordingTimes: object
selectedRecordingChains: ChainSelection
```

## Scenario-configurator 

### Interface

```javascript
upload(object): Observable<string>
createScenario(object): Observable<string>
getScenarios(): Observable<Object>
getScenario(id: string): Observable<Object>
```

## User-authentication

### Interface

```javascript
authenticate(username: string, password: string): Observable<boolean>
checkAuthenticationStatus(): Observable<string>
logout(): Observable<string>
```

# Components
