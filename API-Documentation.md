# api-server v1.0.0

api-server

- [Chains](#chains)
	- [Retrieve aggregated data for a chain](#retrieve-aggregated-data-for-a-chain)
	- [Get Chain Info](#get-chain-info)
	- [Set Chain Parameters](#set-chain-parameters)
	- [Store Chain Data](#store-chain-data)
	
- [Logs](#logs)
	- [Access Server Log](#access-server-log)
	
- [Recording](#recording)
	- [Cancel Recording](#cancel-recording)
	- [Get List of Recordings](#get-list-of-recordings)
	- [Check if currently recording](#check-if-currently-recording)
	- [Start Recording](#start-recording)
	- [Stop Recording](#stop-recording)
	
- [Scenario](#scenario)
	- [Manually define a scenario](#manually-define-a-scenario)
	- [Get all defined scenarios](#get-all-defined-scenarios)
	- [Upload a Scylla Log](#upload-a-scylla-log)
	
- [User](#user)
	- [Check Log In](#check-log-in)
	- [Create New User](#create-new-user)
	- [Log In](#log-in)
	- [Log Out](#log-out)
	


# Chains

## Retrieve aggregated data for a chain



	GET /chain/:accessibility(private|public)/:chainName


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| accessibility			| String			|  <p>Private or public</p>							|
| chainName			| String			|  <p>Name of the chain to retieve data for</p>							|
| startTime			| Number			| **optional** <p>Start time of timespan to get data for</p>							|
| endTime			| Number			| **optional** <p>End time of timespan to get data for</p>							|
| target			| Strign			|  <p>Target system the chain is running on</p>							|
| numberOfItems			| Number			| **optional** <p>Number of data entries to retrieve (max: 100000)</p>							|

## Get Chain Info



	GET /chain


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| fileName			| String			|  <p>Name of the uploaded scenario</p>							|
| description			| String			| **optional** <p>String desribing the scenario</p>							|
| payloadSize			| Number			|  <p>Payload size of each transaction</p>							|
| period			| Number			|  <p>The period time of transactions</p>							|
| numberOfNodes			| Number			|  <p>The number of nodes for this scenario</p>							|

## Set Chain Parameters



	POST /chain


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| parameters			| Object			|  <p>JSON-Object containing parameters to be set and their values. Can also contain a scenario name.</p>							|
| chainName			| String			|  <p>Name of the chain to configure</p>							|
| target			| String			|  <p>Target system the chain is running on</p>							|

## Store Chain Data



	POST /chain/private/:chainName


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| chainName			| String			|  <p>Name of the chain to store data for</p>							|
| data			| Object			|  <p>JSON object containing the chain data</p>							|
| data.hostId			| String			|  <p>Host Id of the node</p>							|
| data.chainName			| String			|  <p>Name of the running chain</p>							|
| data.target			| String			|  <p>Target system the node is running on</p>							|
| data.isMining			| Boolean			|  <p>Whether the node is mining or not</p>							|
| data.hashrate			| Number			|  <p>Hashrate of the node</p>							|
| data.avgBlocktime			| Number			|  <p>Average blocktime the node observed</p>							|
| data.blockSize			| Number			|  <p>Blocksize of the last blocks</p>							|
| data.avgDifficulty			| Number			|  <p>Average difficulty of the last blocks</p>							|
| data.avgTransactions			| Number			|  <p>Average transactions</p>							|
| data.cpuUsage			| Number			|  <p>CPU usage in percent</p>							|

# Logs

## Access Server Log



	GET /log


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| startTime			| Number			| **optional** <p>Start time of timespan to get data for as UTC timestamp</p>							|
| endTime			| Number			| **optional** <p>End time of timespan to get data for as UTC timestamp</p>							|
| numberOfItems			| Number			| **optional** <p>Number of data entries to retrieve (max: 100000)</p>							|
| logLevel			| String			| **optional** <p>Lowest Log level to be retrieved. Can be 'trace', 'debug', 'info', 'warn', 'error' or 'fatal'. Defaults to 'trace'.</p>							|

# Recording

## Cancel Recording



	POST /recordings/cancel


## Get List of Recordings



	GET /recordings


## Check if currently recording



	GET /recordings/isRecording


## Start Recording



	POST /recordings/start


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| name			| String			|  <p>Name of the recording that is to be started</p>							|

## Stop Recording



	POST /recordings/stop


# Scenario

## Manually define a scenario



	POST /scenarios


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| fileName			| String			|  <p>Name of the uploaded scenario</p>							|
| description			| String			| **optional** <p>String desribing the scenario</p>							|
| payloadSize			| Number			|  <p>Payload size of each transaction</p>							|
| period			| Number			|  <p>The period time of transactions</p>							|
| numberOfNodes			| Number			|  <p>The number of nodes for this scenario</p>							|

## Get all defined scenarios



	GET /scenarios


## Upload a Scylla Log



	POST /scenarios/upload


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| fileName			| String			|  <p>Name of the uploaded scenario</p>							|
| description			| String			| **optional** <p>String desribing the scenario</p>							|

# User

## Check Log In



	GET /user/check


## Create New User



	POST /user/create


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username			| String			|  <p>Unique username of user to create</p>							|
| password			| String			|  <p>Password for new user</p>							|

## Log In



	POST /user/login


### Parameters

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| username			| String			|  <p>Username to log in with</p>							|
| password			| String			|  <p>Password for user</p>							|

## Log Out



	POST /user/logout



