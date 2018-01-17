# Data Aggregator

## How it works

For the simulation of a private blockchain we use docker containers. Each node is a single docker container. If you are not familiar with docker please read the docker section. 

Our docker images are separated into 2 groups. Group 1 consists of all Nodes which participate in the blockchain called eth_node. Group 2 consists of only one node called bootstrap. The bootstrap node is used for startup configuration only. We use it to connect all nodes of Group 1 into one blockchain. Therefore the bootstrap node is used as a reference point by all nodes of Group 1. This is implemented in the start_eth_node script, where each node connects to the bootstrap by executing the commands:  ``GETH_OPTS=${@/IPAddress/$BOOTSTRAP_IP}; geth $GETH_OPTS`` For further information about geth please go to the Geth section.

To participate in the same blockchain, all eth_nodes have the same genesis block, which can be found in the blockchain_files folder. The genesis block is the very first block in a blockchain containing all configurations as difficulty, gas limit ect. This block must be the same for all nodes in the blockchain. 

Now that all nodes are in the same blockchain, they can start mining and sending data to our API server. This is implemented in the node.py Python script. To access the blockchain information we use Web3. The connection to the server is established via websockets. 


## Docker

Docker makes it possible to create VMs which run OS independently. To create a docker image a Dockerfile is required which you can find in the Node folder. Mostly here are only setup commands as installing dependencies, but you can also see this line: ``FROM ethereum/client-go``

This line imports an existing docker image with all its dependencies. This image installs Geth automatically for us, which is very useful for the blockchain. 

You will also find a docker-compose file. Docker-compose is used when you want to use the same image multiple times, which is the case for us as we want to simulate multiple eth_nodes.

Important attributes are volumes, entrypoint and network.
- Volumes mount folders from the host system to the docker image, so files can be transferred easily, i.e ``      /home/jonas.cremerius/logging:/logging:rw `` mounts the folder ``/home/jonas.cremerius/logging`` on the host system to the folder ``/logging`` in the docker image. :rw describes the permissions, in this case read and write.

- Entrypoint defines which script should be run first when the setup is finished. In our case ``entrypoint: /root/files/start_eth_node.sh`` says that the script start_eth_node.sh should be executed after startup.

- Network creates a network where all docker images are connected with each other. This is very useful as we want all eth_nodes to be in the same network.

## Geth

A CLI to interact with the blockchain client to create accounts, tranfer money, mine, deploy smart contracts ect.
https://github.com/ethereum/go-ethereum/wiki/geth


## Web3.py

A python library to access the Geth console. So Web3 is just an interface between Python and Geth.
https://web3py.readthedocs.io/en/stable/index.html

## FSOC


## Deploying smart contracts