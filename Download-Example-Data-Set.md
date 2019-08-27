For ease of use, we provide a sample data set that you can use for your purposes such as performance evaluation, etc.  

** Disclaimer: Please note that all the generated data do not reflect real data. In order to align simulated data with real data, you need to tune all the simulation parameters. It would be helpful if communities could contribute to such efforts. 

Examples of data sets are located at [here](https://www.dropbox.com/sh/l3grpumqfgbxqak/AAC8YT4fdn0AYKhyZ5b3Ax16a?dl=0)

- [100vertices-10Kedges](#100-10k-100-accounts-10k-transactions): 100 accounts, 10K transactions
- [1Kvertices-100Kedges](#1k-100k-1k-accounts-100k-transactions): 1K accounts, 100K transactions
- [10Kvertices-1Medges](#10k-1m-10k-accounts-1m-transactions): 10K accounts, 1M transactions 
- [100Kvertices-10Medges](#100k-10m-100k-accounts-10m-transactions): 100K accounts, 10M transactions
- [1Mvertices-100Medges](#1m-100m-1m-accounts-100m-transactions) 1M accounts, 100M transactions

For future work, we will generate 1 billion-edge transaction. Based on our performance evaluation with the above data set, we assume that it would take a couple of days to generate such a gigantic data set. 

---
# Example Data Set  

Here is a list of example data set specially for performance evaluation. For your reference, we also added elapsed time to generate these data so that it would be helpful if you could execute AMLSim with your parameters. 

| Data Name | File Size (7-Zip) | Number of Vertices (Accounts) | Number of Edges (Transactions) | Number of Fraud Patterns (fan_in + fan_out + cycle) | AMLSim Execution Time (s) |
| -------- | -------- | --------: | --------: | --------| --------: |
| 100vertices-10Kedges | 149K | 100 | 10,000 | 1 (1 + 0 + 0) | 0.848 |
| 1Kvertices-100Kedges | 507K | 1,000 | 100,000 | 10 (3 + 3 + 4) | 13.594 |
| 10Kvertices-1Medges | 4.7M | 10,000 | 1,000,000 | 100 (30 + 30 + 40) | 201.505 |
| 100Kvertices-10Medges | 71MB | 100,000 | 10,000,000 | 1,000 (300 + 300 + 400) | 2100.421 |
| 1Mvertices-100Medges | 976MB | 1,000,000 | 100,000,000 | 10,000 (3,000 + 3,0000 + 4,000) | 18040.666 |

---

# Statistical Distributions

## 100vertices-10Kedges (100 accounts, 10K transactions)

| Number of Transactions for Each Step | Account Degree Distribution | WCC Size Distribution | 
| ---- | ---- | ---- |
| ![count](images/stat/100/count.png) | ![deg](images/stat/100/deg.png) | ![wcc](images/stat/100/wcc.png) |

| Clustering Coefficient Transition | Diameter and Average Path Length | Number of Alert Patterns | 
| ---- | ---- | ---- |
| ![cc](images/stat/100/cc.png) | ![diameter](images/stat/100/diameter.png) | ![alert](images/stat/100/alert.png) |


## 1Kvertices-100Kedges (1K accounts, 100K transactions)

| Number of Transactions for Each Step | Account Degree Distribution | WCC Size Distribution | 
| ---- | ---- | ---- |
| ![count](images/stat/1K/count.png) | ![deg](images/stat/1K/deg.png) | ![wcc](images/stat/1K/wcc.png) |

| Clustering Coefficient Transition | Diameter and Average Path Length | Number of Alert Patterns | 
| ---- | ---- | ---- |
| ![cc](images/stat/1K/cc.png) | ![diameter](images/stat/1K/diameter.png) | ![alert](images/stat/1K/alert.png) |



## 10Kvertices-1Medges (10K accounts, 1M transactions)

| Number of Transactions for Each Step | Account Degree Distribution | WCC Size Distribution | 
| ---- | ---- | ---- |
| ![count](images/stat/10K/count.png) | ![deg](images/stat/10K/deg.png) | ![wcc](images/stat/10K/wcc.png) |

| Clustering Coefficient Transition | Diameter and Average Path Length | Number of Alert Patterns | 
| ---- | ---- | ---- |
| ![cc](images/stat/10K/cc.png) | ![diameter](images/stat/10K/diameter.png) | ![alert](images/stat/10K/alert.png) |


## 100Kvertices-10Medges (100K accounts, 10M transactions)

| Number of Transactions for Each Step | Account Degree Distribution | WCC Size Distribution | 
| ---- | ---- | ---- |
| ![count](images/stat/10K/count.png) | ![deg](images/stat/10K/deg.png) | ![wcc](images/stat/10K/wcc.png) |

| Clustering Coefficient Transition | Diameter and Average Path Length | Number of Alert Patterns | 
| ---- | ---- | ---- |
| ![cc](images/stat/10K/cc.png) | ![diameter](images/stat/10K/diameter.png) | ![alert](images/stat/10K/alert.png) |


## 1Mvertices-100Medges (1M accounts, 100M transactions)

| Number of Transactions for Each Step | Account Degree Distribution | WCC Size Distribution | 
| ---- | ---- | ---- |
| ![count](images/stat/1M/count.png) | ![deg](images/stat/1M/deg.png) | ![wcc](images/stat/1M/wcc.png) |

| Clustering Coefficient Transition | Diameter and Average Path Length | Number of Alert Patterns | 
| ---- | ---- | ---- |
| ![cc](images/stat/1M/cc.png) | ![diameter](images/stat/1M/diameter.png) | ![alert](images/stat/1M/alert.png) |


---

# Execution Environment
- Hardware
  - CPU: Intel(R) Xeon(R) CPU E5-2660 0 @ 2.20GHz, total 16 cores (8 cores, 2 sockets)
  - RAM: 378GB DDR3 1333MHz
- Software
  - OS: CentOS release 6.7 (Final)
  - GCC: version 5.2.1 20150902 (Red Hat 5.2.1-2)
  - Python: 2.7.12
  - Java: 1.8.0_71 OpenJDK 64-Bit Server VM (build 25.71-b15, mixed mode)

