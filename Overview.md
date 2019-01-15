
# Background
PaySim (agent-based transaction simulator) selects action type, sender, receiver, and transaction amount randomly and it will never create graph structures.
We cannot generate transaction networks or patterns only adjusting parameter files.
We need to replace the randomness with more sophisticated behavior models.

# Approach
Generate transaction network structure in Python/NetworkX before running simulations.
- Define some suspicious patterns such as cycle, fan-in/out, common senders/receivers (non-obvious relationships)
Consider the whole transaction network structure as well as suspicious patterns.
- Timestamps and other transaction properties are key to suspicious patterns
- Generate suspicious groups consist of several clients
Make transaction simulation more deterministic
- Transaction amount, timestamp, sender, and receiver
- All transaction properties and sender/receivers should be defined at NetworkX


# Architecture
The simulator has two components: "Transaction Network Generator" and "Transaction Simulator"

## Transaction Network Generator
Generate all accounts with attributes (e.g. country and business type), transaction network topology from parameter files. It generates transaction networks with suspicious patterns. First, it creates a whole transaction network with accounts (vertices) and transactions (edges). Then, it inputs parameter files and sets properties to all accounts.

## Transaction Simulator
Determine destinations, timestamps, and amounts of transactions from parameter files and network structures with an agent-based simulation.
It creates account and fraud (alert) group objects at the beginning of simulations from the result of the network generator.
Fraud groups have involving account objects.
In each simulation step, accounts and fraud groups create transaction objects with timestamps and amounts.
The timestamp and amount are computed from the attributes of accounts like behavior model, business type and country.
Accounts in fraud groups perform transactions in a particular model.

