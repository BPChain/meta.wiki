# Services

Services are responsible for the API-Server communication and state synchronization.
Directory: /src/app/services/

## Chain-selector

The Chain-selector service is responsible for providing the current chain selection by the user to other components. It also defines the ChainItem and ChainSelection interfaces. This is necessary to provide a consistent state between the chain-data-source-selector and the data-visualization-bar component. 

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

The data-retriever is responsible to fetch chain data from the API-server. It takes a target (protected Chains), a chain and a time span to fetch the correct data. If you have to get data from multiple chains (ChainSelection), the service joins them to one result in the getChainData() function. You can also load replay data with the data-retriever. This service also provides an interface for the chain data (ChainData).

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

The Parameter-configurator is used to control the chains. You can get the current state of the chains and start and stop them. The API-server provides configuration options for the chain that can be manipulated by using setChainParameters().

### Interface

```javascript
chainInfo(): Observable<string>
setChainParameters(parameters: object): Observable<string>
startChain(chainName: string, target: string): Observable<string>
stopChain(chainName: string, target: string): Observable<string>
```
## Recording-handler

The Recording-handler is responsible for starting and stopping recordings. It also provides functions to receive all recordings, the current recording state and triggers a replay. To trigger the replay the service provides an interface with all necessary replay data for the data-visualization-bar component.

### Interface

```javascript
replaying: boolean
recordingTimes: object
selectedRecordingChains: ChainSelection
```

## Scenario-configurator 

The Scenario-configurator is responsible for scenario uploads, creations and for the scenario selection by providing functions to receive scenario information.

### Interface

```javascript
upload(object): Observable<string>
createScenario(object): Observable<string>
getScenarios(): Observable<Object>
getScenario(id: string): Observable<Object>
```

## User-authentication

The User-authentication service provides functions to authenticate / logout the user and check the current state to automatically logout the user.

### Interface

```javascript
authenticate(username: string, password: string): Observable<boolean>
checkAuthenticationStatus(): Observable<string>
logout(): Observable<string>
```

# Components

The frontend is splitted into separate components. All components compose out of following files:
- HTML-file (responsible for the structure of the component)
- .ts-file (responsible for the logic of the component)
- .ts.spec-file (responsible for testing the component)
- .scss-file (responsible for styling the component)

The main database 

## Configuration-Bar (selection-bar)

### Parameter-setter

#### Scenario-selector

#### Scenario-creator

### Chain-data-source-selector

### Chain-recorder

### Chain-recorder-display

### File-reader

## Visualization-Bar (data-visualization-bar)

### Charts

#### Plotly-linechart

#### Plotly-barchart

# Styling

To style our components we use the Angular Material framework. Additionally to the already styled components we used SASS in combination with the local styling of Angular. Every component has a .scss-file in the directory that is used to style only this component. 
