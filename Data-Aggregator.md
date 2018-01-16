# Data Aggregator

## How it works

First of all we use for our blockchain simulation docker images. Each node is a single docker container. If you are not familiar with docker please read the docker section. 

Our docker images are separated into 2 groups. Group 1 consists of all Nodes which participate in the blockchain called eth_node. Group 2 consists of only one node called bootstrap. The bootstrap node is used for startup configuration only. We use it to connect all nodes of Group 1 into one blockchain. Therefore the bootstrap node is used as a reference point by all nodes of Group 1. This is implemented in the start_eth_node script, where each node connects to the bootstrap by executing the commands:  ``GETH_OPTS=${@/IPAddress/$BOOTSTRAP_IP}; geth $GETH_OPTS`` For further information about geth please go to the Geth section.

To participate in the same blockchain, all eth_nodes have the same genesis block, which can be found in the blockchain_files folder. The genesis block is the very first block in a blockchain containing all configurations as difficulty, gas limit ect. This block must be the same for all nodes in the blockchain. 

Now that all nodes are in the same blockchain, they can start mining and sending data to our API server. This is implemented in the node.py Python script. To access the blockchain information we use Web3. The connection to the server is established via websockets. 


## Docker

## Geth

We use geth to communicate with the blockchain. 
## Web3

## FSOC