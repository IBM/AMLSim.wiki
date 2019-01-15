
# Background
AMLSim is a multi-agent simulator for AML. It can generate sophisticated dynamic transaction networks with customizable transaction amount and behavior types of sender and receiver accounts and fraud groups.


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


## Transaction Network Generator
1. First, it Generates all accounts with attributes (e.g. country and business type).
2. Next, it constructs base transaction network from the degree distribution parameter file. 
3. It constructs a transaction network with suspicious patterns. 
  a. It creates a whole transaction network with accounts (vertices) and transactions (edges).
  b. It loads parameter files and adds properties to all accounts.

![tx_network](https://user-images.githubusercontent.com/7017528/51179182-27d1bb80-1908-11e9-99f4-7af5a6c868dc.png)


## Transaction Simulator
Determine destinations, timestamps, and amounts of transactions from parameter files and network structures with an agent-based simulation.
It creates account and fraud (alert) group objects at the beginning of simulations from the result of the network generator.
Fraud groups have involving account objects.
In each simulation step, accounts and fraud groups create transaction objects with timestamps and amounts.
The timestamp and amount are computed from the attributes of accounts like behavior model, business type and country.
Accounts in fraud groups perform transactions in a particular model.
