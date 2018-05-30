# Server Components

The Server is separated into various componets all handling different tasks.
In some cases they communicate with each other or call methods in another component.

## AuthenticationHandler

Holds the logic for user authentication, creation, login/logout and the user sessions.

### UserHandler

Handles user logic. The UserHandler is responsible for creating users and validating users, and therefore
handles the cryptographic procedures and the database access for the user table. It provides a route for creating new users.

### LoginLogoutHandler

Handles all the user session state and login/logout functionality.
The LoginLogoutHandler holds the user session cache and provides routes for login, logout, checking whether a user is logged in, as well as a middleware
to ensure that certain requests can only be done by authenticated users.

## DataStorageAccessor

### HandleGetStatisticsFactory

Factory method for route function for statistics api. Provides different filters for accessing chain data.

### DataRequests

Provides implementation of the different requests exposed by rhe HandleGetStatisticsFactory.

## LoggerHandler

### DisplayLogsFactory

### CreateLogger

### LogHTMLGenerator

### Schema

## PrivateChainConfigurator

### BlockchainController

### PrivateConfigurator

### FormatConverter

## PrivateChainDataCollector

### DataCollector

### ActiveChains

### BufferAggregator

### BufferAggregatorHelper

### CheckJsonContent

### DoubleBuffer

### EthereumSchema

### EthereumStorage

## PublicChainDataCollector

## ScyllaLogParser

### UploadFactory

### ScyllaParser

### ScyllaSchema

## FrontendRouting

## DatabaseConnector
