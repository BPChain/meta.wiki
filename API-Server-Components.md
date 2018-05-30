# Server Components

The Server is separated into various componets all handling different tasks.
In some cases they communicate with each other or call methods in another component. 

## AuthenticationHandler

Holds the logic for user authentication, creation, login/logout and the user sessions.

### UserHandler

Handles user logic.

**PasswordHashGenerator**

Recieves a password in plaintext, returns a hash and a salt to store in the database.

**passwordEncryption**

Recieves a password and a salt to calculate whether the input password matches the one stored in the database.

**userSchema**

The mongoose database schema for storing and loading users.

**isUserPresent**

Method used to check whether a user matching a query is already present in the user table or not.

**insertUserPromise**

Inserts a user into the user table.

**createUser**

Checks whether the user to be created is already present in the database and then inserts it.

**createUserRoute**

A route used for user creation. Recieves the username and password in the request body.

**validateUser**

Checks whether a username is present in the database and then checks that the hashed and salted password matches the one in the database, i.e. that the correct password was provided.

### LoginLogoutHandler

Handles all the user session state and login/logout functionality.

**SessionCache**

A cache used for storing sessions.

**userSession**

The cache configured for storing user sessions, using a secret.

**checkUserSession**

Checks whether a user making a request is present in the session cache or not, i.e. is already logged in or not.

**authenticate**

A middleware for ensuring that certain requests can only be done by authenticated users.

**logout**

A route for logging out the requesting user and destroying the users' session.

**loginRouteFactory**

A route for logging the user in. Uses `UserHandler.validateUser()` to validate and then sets the session cache accordingly.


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