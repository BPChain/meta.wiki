# API-Server

Clone repository:

```sh
git clone git@github.com:BPChain/api-server.git
cd api-server
```

Edit your `database/.env` file with your credentials like this:

```txt
#MongoDB Default Setup
MONGO_INITDB_ROOT_USERNAME=root
MONGO_INITDB_ROOT_PASSWORD=yourPassword

#MongoDB Create Admin
MONGO_ADD_USERADMIN_USERNAME=admin
MONGO_ADD_USERADMIN_PASSWORD=yourPassword

#MongoDB Create chainboarddb User
MONGO_ADD_CHAINBOARDDBUSER_USERNAME=chainboarddbuser
MONGO_ADD_CHAINBOARDDBUSER_PASSWORD=yourPassword

FRONTEND_ADMIN=superAdmin
FRONTEND_ADMIN_PASSWORD=yourPassword
```

Start database:

```sh
./initDatabase.sh
```

Create database users:

```sh
cd database/
./createDbUsers.sh
```

Start Server:

```sh
cd ..
initServer.sh
```

# Angular Frontend

```shellscript
git@github.com:BPChain/angular-frontend.git
cd angular-frontend
./initFrontend
```

Login credentials: 
- username: FRONTEND_ADMIN
- password: FRONTEND_ADMIN_PASSWORD

# Blockchain Network

Clone Controller

```sh
git clone https://github.com/BPChain/private-chain-controller.git
cd private-chain-controller
```

Build with:

```sh
./build.sh
```

Run with:

```sh
./runAll.sh
```
