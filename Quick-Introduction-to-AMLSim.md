Here is a quick introduction on how you can run a series of processes in AMLSim. To understand each process in more details, you can check out pages for all the relevant components including transaction network generator, 


## Transaction Network Generator (Python)

### Python package requirements
- Python 3.7 (You can install the following packages with `pip3 install -r requirements.txt`)
  - NumPy
  - networkx 1.11 (2.x is not supported because of performance issues)
  - matplotlib
  - powerlaw
  - python-dateutil

### Launch the Python script
```bash
python scripts/transaction_graph_generator.py conf.json
```
- PropFile: Configuration file path (`prop.ini`) of the transaction graph generator
- DegreeFile: Degree distribution parameter file
- TransactionTypeFile: Transaction type parameter file

Example:
```bash
python scripts/transaction_relationship_generator.py prop.ini paramFiles/deg1K.csv paramFiles/tx_type.csv
```


### Input files
Please find the following files under `paramFiles` directory
- accounts.csv
  - Account parameter file
- alertPatterns.csv
  - Alert (fraud) transaction pattern parameter file
- degree.csv
  - Degree distribution parameter file
- transactionType.csv
  - Transaction distribution parameter file
- schema.json
  - Schema definition file for output CSV files

Configuration file
- conf.json


## Transaction Simulator (Java)

### Dependencies
Put all jar files of the following libraries to `jars` directory except `paysim.jar`.
- [MASON](https://cs.gmu.edu/~eclab/projects/mason/) version 18
- [Commons-Math](http://commons.apache.org/proper/commons-math/download_math.cgi) version 3.6.1
- [DSI Utilities](http://dsiutils.di.unimi.it/) version 2.5.4
- [fastutil](http://fastutil.di.unimi.it/) version 8.2.3
- [Sux for Java](http://sux.di.unimi.it/) version 4.2.0
- [JSAP](http://www.martiansoftware.com/jsap/) version 2.1
- [JSON-java](https://jar-download.com/artifacts/org.json/json/20180813) version 20180813
- [MySQL Connector for Java](https://dev.mysql.com/downloads/connector/j/5.1.html) version 5.1
- [SLF4J](https://www.slf4j.org/download.html) version 1.7.25
- [WebGraph](http://webgraph.di.unimi.it/) version 3.6.1
- [PaySim](https://github.com/EdgarLopezPhD/PaySim) Please use `paysim.jar` in `jars` directory.

### Build and launch AMLSim

Commands
```bash
sh scripts/build_AMLSim.sh
sh scripts/run_AMLSim.sh conf.json
```
- SimulationName: Simulation name
- Steps: Number of steps per simulation

Example:
```bash
sh scripts/run_AMLSim.sh conf.json
```


### Example: generate transaction CSV files from small sample parameter files
```bash
cd /path/to/AMLSim
python3 scripts/transaction_relationship_generator.py conf.json
sh scripts/run_AMLSim.sh conf.json
```


## Visualize a transaction subgraph of the specified alert
```bash
python3 scripts/visualize/plot_transaction_graph.py [TransactionLog] [AlertID]
```
- TransactionLog: Log CSV file path from AMLSim (e.g. `outputs/sample/sample_log.csv`)
- AlertID: An alert ID to be visualized as a transaction network


## Convert Transaction Log into input files of GPML
```bash
python3 scripts/convert_logs.py conf.json
```


## Load transaction graph edge list and case account file list to JanusGraph
1. First, please copy transaction `tx.csv` and case account ID list `case_accts.csv` files from the sample data directory to the `output` directory.
    ```bash
    cp /path/to/sample/1K/*.csv outputs/
    ```
1. Launch JanusGraph server
    ```bash
    cd /path/to/janusgraph-0.1.1-hadoop2/
    ./bin/janusgraph.sh start
    ```
1. Launch Groovy script to load transaction graph edge list and case account file list.
    ```bash
    cd /path/to/AMLSim
    /path/to/janusgraph-0.1.1-hadoop2/bin/gremlin.sh scripts/janusgraph/load_transaction_janusgraph.groovy
    ```
1. Then, run graph analytics on the JanusGraph.
    ```bash
    cd /path/to/janusgraph/scripts
    /path/to/janusgraph-0.1.1-hadoop2/bin/gremlin.sh egonet/ego_test.groovy
    ```


## Remove all log and image files from `outputs` directory
```bash
sh scripts/clean_logs.sh
```