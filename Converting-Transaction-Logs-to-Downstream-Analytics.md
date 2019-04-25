Transaction log converter is a Python script to convert a raw log file from the simulator into a transaction list file for other applications such as [[Statistical Distribution Visualizer]] and GPML (Graph-Powered Machine Learning) process.


# Requirements
- Python package
  - NetworkX 1.10 (2.0 or later will not work)


# How to run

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

After running this script, the following converted files can be found at the `outputs` directory. See [here](https://github.com/IBM/AMLSim/wiki/Data-Schema-for-Input-Parameters-and-Generated-Data-Set#output-files) for the schema of these files.
- `accounts.csv`: Account list
- `tx.csv`: Transaction list
- `alerts.csv`: Alert list

