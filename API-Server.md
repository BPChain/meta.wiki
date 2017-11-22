# API-Server

## Database
We decided to use Apache Cassandra as our Database Management System. Cassandra has several advantages according to our use case. Because we mainly have analytical database requests, we prefer a column oriented DBMS. All data we receive and pass to the chainboard are formatted as JSON-objects, so a NoSQL based DBMS suits well for our purpose. Cassandra is the most popular column oriented NoSQL database management system.