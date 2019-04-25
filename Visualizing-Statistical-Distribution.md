Statistical distribution visualizer is a Python script to plot the following statistical distributions and transitions from the generated transaction graph. 
- Number of transactions for each step
- Account degree distribution
- Weakly connected component size distribution
- Clustering coefficient transition
- Diameter and average path length
- Number of total alert patterns


# Requirements
- [matplotlib](https://matplotlib.org/)
- [powerlaw](https://github.com/jeffalstott/powerlaw)

# How to use
```bash
python scripts/visualize/plot_distributions.py [TxCSV] [PropINI] [AlertParamCSV]
```
- `TxCSV`: Converted transaction CSV path with [[Transaction Log Converter]] (e.g. `outputs/tx.csv`)
- `PropINI`: Configuration file `prop.ini` (same configuration file of [Transaction Network Generator](https://github.com/IBM/AMLSim/wiki/Program:-Transaction-Network-Generator))
- `AlertParamCSV`: Parameter CSV file for alerts (e.g. `paramFiles/alertPatterns.csv`)


Example:
```bash
python scripts/visualize/plot_distributions.py outputs/tx.csv prop.ini paramFiles/alertPatterns.csv
```


# Results
After running this script, the following six image files can be found at `outputs` directory. See [here](https://github.com/IBM/AMLSim/wiki/Data-Set#statistical-distributions) for more examples.

|Description|Output Image|
| ---- | ---- |
| `count.png` <br> Number of transactions for each step. The x-axis indicates the simulation step, and the y-axis indicates the number of transactions at the step (log-scale). The blue line is the normal transactions, and the red line is the fraud transactions. |![count](images/stat/10K/count.png)|
| `deg.png` <br> Account degree (number of transactions) distribution (log-log scale). The x-axis indicates the degree of accounts and the y-axis indicates the number of transactions. The value `alpha` is the parameter of scale-free distribution. | ![deg](images/stat/10K/deg.png) |
| `wcc.png` <br> Weakly connected component (WCC) size distribution (log-log scale). The x-axis indicates the WCC size and the y-axis indicates the number of the WCCs. | ![wcc](images/stat/10K/wcc.png) |
| `cc.png` <br> Clustering coefficient transition of the transaction graph. The x-axis indicates the simulation step, and the y-axis indicates the clustering coefficient at the step. | ![cc](images/stat/10K/cc.png) |
| `diameter.png` <br> Diameter and average path length of the transaction graph. The x-axis indicates the simulation step, and the y-axis indicates the diameter (red line) or average path length (blue line). | ![diameter](images/stat/10K/diameter.png) |
| `alert.png` <br> Number of total alert patterns for each alert type. | ![alert](images/stat/10K/alert.png) |



