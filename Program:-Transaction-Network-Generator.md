Transaction network generator is a Python script to generate a network topology for the simulator.

# Workflow
1. Load an account parameter file and create all accounts.
1. Generate basic transaction network topology from a degree distribution parameter file.
1. Choose suspicious accounts with many neighbor accounts.
1. Add suspicious transactions among these suspicious accounts.
1. Output list files for accounts, transactions, and alerts.

## 1. Load an account parameter file and create all accounts

## 2. Generate basic transaction network topology from a degree distribution parameter file

## 3. Choose suspicious accounts with many neighbor accounts.
 


# How to run
See [here](https://github.com/IBM/AMLSim/wiki/Running-AMLSim#launch-the-python-script) for more details.
```
python scripts/transaction_graph_generator.py [PropFile] [DegreeFile] [TransactionTypeFile]
```
