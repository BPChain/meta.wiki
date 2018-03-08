# Data Aggregator

## How it works

For the simulation of a private blockchain we use docker-containers. Each blockchain node is a single docker-container. If you are not familiar with docker please read the docker section. 

We have two different types of docker-images, however, they are constructed from the same dockerfile. The first type is the eth_node image. From it we construct the containers which participate in the blockchain. The second image called bootstrap creates the bootstrap container which is used for initial configuration of the blockchain only. We use it to connect all eth_node containers into one blockchain. For this the bootstrap node is used as a reference point. This is implemented in the start_eth_node script, where each node connects to the bootstrap node by executing the commands:  ``GETH_OPTS=${@/IPAddress/$BOOTSTRAP_IP}; geth $GETH_OPTS`` For further information about geth please go to the Geth section.

To participate in the same blockchain, all eth_nodes have the same genesis block, which can be found in the blockchain_files folder. The genesis block is the very first block in a blockchain containing all configurations as difficulty, gas limit,  etc. This block must be the same for all nodes in the blockchain. 

Now that all nodes are in the same blockchain, they can start mining and sending data to our API server. This is implemented in the node.py Python script. To access the blockchain information we use the Web3 library. The connection to the server is established via secure websockets. 


## Docker

Docker makes it possible to create lightweight VMs which run OS independently. To create a docker image a Dockerfile is required which you can find in the Node folder. Mostly here are only setup commands as installing dependencies, but you can also see this line: ``FROM ethereum/client-go``

This line imports an existing docker image with all its dependencies. This image installs Geth automatically for us, which is very useful for the blockchain. 

You will also find a docker-compose file. Docker-compose is used when you want to use the same image multiple times, which is the case for us as we want to simulate multiple eth_nodes.

Important attributes are volumes, entrypoint and network.
- Volumes mount folders from the host system to the docker image, so files can be transferred easily, i.e ``      /home/jonas.cremerius/logging:/logging:rw `` mounts the folder ``/home/jonas.cremerius/logging`` on the host system to the folder ``/logging`` in the docker image. :rw describes the permissions, in this case read and write.

- Entrypoint defines which script should be run first when the setup is finished. In our case ``entrypoint: /root/files/start_eth_node.sh`` says that the script start_eth_node.sh should be executed after startup.

- Network creates a network where all docker images are connected with each other. This is very useful as we want all eth_nodes to be in the same network.

This container based architecture of the blockchain allows us to quickly and dynamically change the number of nodes in our blockchain. Additionally it is OS independent and can easily be scaled on powerful hardware such as the FSOC-Lab. 

## Geth

A CLI to interact with the blockchain client to create accounts, tranfer ether (money), mine, deploy smart contracts, etc.
https://github.com/ethereum/go-ethereum/wiki/geth


## Web3.py

A python library to access the Geth console. So Web3 is just an interface between Python and Geth.
https://web3py.readthedocs.io/en/stable/index.html

## FSOC


## Deploying smart contracts


First go to https://remix.ethereum.org and write your smart contract. When finished go to ``Details`` on the right hand side. Go to web3 deploy and copy the code. Insert the code with the variable values into the geth console. 

Your contract will be mined now. To make the smart contract available to everyone the contracts abi and address needs to be shared. 

To get this information just call ``{contract.name}.abi`` and ``{contract.name}.address``. To finally publish the contract call ``var {contract.name} = eth.contract(ABI).at(Address)``

From now everyone can call ``var {contract.name} = eth.contract(ABI).at(Address)`` and gets a copy of the smart contract.

## Truffle
To use truffle please pull from the truffle branch.

Having run docker-compose you can access the nodes by typing the following command: ``docker exec -ti node_eth_node_1  /bin/bash``

Open the path root/files/EVAPCoin --> This is our truffle project

Please use only one node for deployment. This is the master node. Please use the master directory for the scripts only! Here you can just type in ``truffle migrate --network dev`` This will deploy the smart contract. 

Please remember the output of this command as it prints the address of the contract, e.g. ``EVAPCoin: 0xdad5694b171735c42e69f1424868ec2e6a3a4450``

Now the contract is deployed, so scripts can be started. On the master node you can use all scripts by typing truffle exec <script.name> --network dev

There is one exception for sendTransaction, it requires parameters. The first one is the reciever address and the second one is the value to be transferred, e.g. ``truffle exec sendTransaction.js 
"0xbe760ad03ea396f1f2fbc6664baacd913410345b" 10  --network dev``

On the slave node it is a little bit different. We always have to give one additional parameter which is the contracts address which should be as above ``EVAPCoin: 0xdad5694b171735c42e69f1424868ec2e6a3a4450``, e.g. the sendTransaction.js looks a bit different: ``truffle exec sendTransaction.js 0xdad5694b171735c42e69f1424868ec2e6a3a4450
"0xbe760ad03ea396f1f2fbc6664baacd913410345b" 10  --network dev``

Please note that if you changed the smart contract, you have to update the abi in the attachToContract.js. You get the abi by running the getAbi.js on the master. Just paste it into the script.

## Truffle execution

Just use the command docker-compose up --build
Then on each node execute the startSimulation script by typing ``node startSimulation.js [intervalInMs]``, e.g. ``node startSimulation.js 10000`` --> Now this node will send a transaction each 10 seconds.

That's it. The nodes won't start for a while when you just started the blockchain because the contract needs to be deployed. For that we need ether, so the node has to start mining. So be patient :)

After 3 minutes, everything should be up and running
