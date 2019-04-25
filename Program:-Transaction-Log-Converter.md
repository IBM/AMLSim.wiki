Transaction log converter is a Python script to convert a raw log file from the simulator into a transaction list file for other applications such as [[Statistical Distribution Visualizer]] and GPML (Graph-Powered Machine Learning) process.


# Requirements
- NetworkX 1.10 (2.0 or later will not work)


# How to run
See [here](https://github.com/IBM/AMLSim/wiki/Running-AMLSim#launch-the-python-script) for more details.

```bash
python scripts/convert_logs.py [ConfFile] [TransactionLog]
```
- ConfFile: Configuration ini file for the data conversion (`convert.ini`)
- TransactionLog: Transaction log CSV file under `outputs/[SimulationName]/[SimulationName]_log.csv`
  - `SimulationName` is same as the first argument of the [[Transaction Simulator]] script (e.g. `sample`)

Example: 
```bash
python scripts/convert_logs.py convert.ini outputs/sample/sample_log.csv
```

