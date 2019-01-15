
# Background
Transaction monitoring systems (TMS) such as Prime, Mantas, and Actimize issue "alerts" by the TMS rules. However, only 5% of issued alerts are actually "fraud" (SAR), and the rest of alerts are called "false alert." AMLSim generates alerts imitating such TMS rules with fraud labels for supervised learning, and users can use the generated data to evaluate their machine learning models to detect SAR alerts with higher accuracy.

It generates sophisticated dynamic transaction networks with customizable transaction amount and behavior types of sender and receiver accounts and fraud groups.


# Approach
First, it generates a transaction network in Python/NetworkX.
- It defines some alert (or fraud) transaction patterns such as cycle, fan-in/out, bipartite network with non-obvious relationships as well as the whole transaction network structure.
- It also generates timestamps, amounts and other transaction properties.
Then, it performs a transaction simulation.
- Each account sends money to the destination accounts determined in the transaction network generation.
- Some accounts involved in the alert transaction patterns send money to each other.

# Architecture
The simulator has two components: "Transaction Network Generator" and "Transaction Simulator"

![data_flow](https://user-images.githubusercontent.com/7017528/51179181-27392500-1908-11e9-9638-84de63181851.png)


## Transaction Graph Generator
1. First, it Generates all accounts with attributes (e.g. country and business type).
2. Next, it constructs the base transaction graph from the degree distribution parameter file. 
3. It constructs the whole transaction graph with alert transaction patterns. It creates a whole transaction graph with accounts (vertices) and transactions (edges) and then loads parameter files and adds properties to all accounts.

![tx_network](https://user-images.githubusercontent.com/7017528/51179312-7717ec00-1908-11e9-938f-840ba200514c.png)


## Transaction Simulator
Determine destinations, timestamps, and amounts of transactions from parameter files and graph structures with an agent-based simulation.
It constructs account and fraud (alert) group objects at the beginning of the simulation from the generated transaction graph with alert patterns.
In each simulation step, accounts and alerts make transactions with some properties such as the timestamp and amount. The timestamp and amount are computed from the attributes of accounts like behavior model, business type and country.
