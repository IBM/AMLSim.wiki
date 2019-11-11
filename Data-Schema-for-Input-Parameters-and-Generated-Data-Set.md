In order to generate your data set with AMLSim, you firstly prepare for the input parameter file to run the simulator. The specification for the input parameter file is as follows, and then the specification for generated data set as output is as follows. 

---
- [Input Files](#input-parameter-files)
  - [Account List](#account-list-accountscsv)
  - [Degree Distribution List](#degree-distribution-list-degreecsv)
  - [Alert Pattern List](#alert-pattern-list-alertpatternscsv)
  - [Transaction Type List](#transaction-type-list-transactiontypecsv)
- [Output Files](#output-files)
  - [Account List](#accounts-accountscsv)
  - [Transaction List](#transactions-txcsv-and-cash-transactions-cash_txcsv)
  - [Alert List](#alert-alertscsv)

---


# Input (Parameter) Files

## Account List (accounts.csv)
- `count` Number of accounts
- `min_balance` Minimum initial balance
- `max_balance` Maximum initial balance
- `start_day` The day when the account is opened
- `end_day` The day when the account is closed
- `country` Alpha-2 country code
- `business_type` business type
- `suspicious` Suspicious account or not (currently unused)
- `model` Account behavior model ID (See also `AbstractTransactionModel.java`)
  - 0: Single transactions
  - 1: Fan-out
  - 2: Fan-in
  - 3: Mutual
  - 4: Forward
  - 5: Periodical

## Degree Distribution List (degree.csv)
This CSV file has three columns with header names: `Count`, `In-degree` and `Out-degree`.
Each CSV row indicates how many account vertices with certain in(out)-degrees should be generated.

Here is an example of degree.csv.
```
Count,In-degree,Out-degree
0,2,2
1,1,1
2,2,2
```
From this parameter file, the transaction graph generator generates a directed graph with five vertices (accounts) and five edges. Two of five vertices has no outgoing edges and two of five vertices has no incoming edges (these two vertices might be same).

## AML Typology List (alertPatterns.csv)
- `count` Number of typologies (transaction sets)
- `type` Name of the transaction type (`fan_in`, `fan_out` or `cycle`...) as the AML typology
- `schedule_id` Transaction scheduling ID of the typology
  - 0: All accounts make transactions in order with the same interval
  - 1: All accounts make transactions in order with random intervals
  - 2: All accounts make transactions randomly
- `accounts`: Number of involved accounts
- `individual_amount` Initial individual transaction amount
- `aggregated_amount` Minimum aggregated (total) transaction amount
- `transaction_count` Minimum number of transactions
- `amount_difference` Proportion of the maximum difference of overall transaction amounts
- `period` Period of overall transactions (number of days)
- `amount_rounded` Proportion of the number of transactions with rounded amounts
- `orig_country` Whether the country of the originator account is suspicious
- `bene_country` Whether the country of the beneficiary account is suspicious
- `orig_business` Whether the business type of the originator account is suspicious
- `bene_business` Whether the business type of the beneficiary accuont is suspicious
- `is_sar` Whether the alert is fraud (True) or false alert (False)


## Transaction Type List (transactionType.csv)
This CSV file has two columns with header names: `Type`(transaction type name) and `Frequency`(relative frequency)
We currently support 4 types, WIRE, CREDIT, DEPOSIT, ACH and TRANSFER. but since we don't have real data, we only generate a transaction of the WIRE type. Since we don't want to confuse users of this AMLSim, we simply put "TRANSFER" as a default type of transactions. "TRANSFER" is just a symbol name indicating that someone sends money to someone else. 

Here is an example of transactionType.csv.
```
Type, Frequency
WIRE,5
CREDIT,10
DEPOSIT,10
```
In this case, the `WIRE` transaction will appear with the probability of **20%** (5 / (5+10+10) = 0.2).



# Output Files
The result data is generated as several CSV files.
- Account list (accounts.csv)
- Transaction list (transactions.csv)
- Alert account list
- Alert transaction list


## Output data schema definition
The data schema (columns and data types) can be defined by editing the data schema definition file (schema.json) under parameter file directory (paramFiles).


## Accounts (accounts.csv)

### CSV Schema (Column Names)
Note: **(optional)** columns will be added if the input account list file has the same column names.

  - `ACCOUNT_ID` Account ID (int)
  - `CUSTOMER_ID` Customer ID (string)
  - `INIT_BALANCE` Initial balance (float)
  - `START_DATE` Account opening date (int) (default is -1 since we don't use this value) 
  - `END_DATE` Account closing date (int) (default is -1 since we don't use this value) 
  - `COUNTRY` Country code (string)
  - `ACCOUNT_TYPE` Account type (string)
  - `IS_FRAUD` Whether this account is fraud (boolean)
  - `TX_BEHAVIOR_ID` Transaction behavior model code (int) ([Normal Transaction Model ID](https://github.com/IBM/AMLSim/wiki/Transaction-Model:-Normal-Behavior-Model)) ([Suspicious Model ID](https://github.com/IBM/AMLSim/wiki/Transaction-Model:-Alert-Model)) 
  - `FIRST_NAME` **(optional)** first name of the customer (string)
  - `LAST_NAME` **(optional)** last name of the customer (string)
  - `STREET_ADDR` **(optional)** detailed address including street name (string)
  - `CITY` **(optional)** city name (string)
  - `STATE` **(optional)** state name (string)
  - `ZIP` **(optional)** zip code (string)
  - `GENDER` **(optional)** gender (string)
  - `PHONE_NUMBER` **(optional)** phone number (string)
  - `BIRTH_DATE` **(optional)** birth date (string)
  - `SSN` **(optional)** social security number (string)
  - `LON` **(optional)** longitude of the address
  - `LAT` **(optional)** latitude of the address


### Example
![accounts.csv](images/schema/output/acct.png)


## Transactions (tx.csv) and Cash transactions (cash_tx.csv)

### CSV Schema (Column Names)
  - `TX_ID` Transaction ID (int)
  - `SENDER_ACCOUNT_ID` Sender ID (int)
  - `RECEIVER_ACCOUNT_ID` Receiver ID (int)
  - `TXN_SOURCE_TYPE_CODE` Transaction type (string)
  - `TX_TYPE` Number of aggregated transactions (should be 1)
  - `TX_AMOUNT` Transaction amount (float)
  - `TIMESTAMP` Simulation step when the transaction is done (int)
  - `IS_FRAUD` Whether this transaction is fraud (boolean)
  - `ALERT_ID` Alert ID which this transaction is involved in (int, -1 if this transaction is not alerted)

### Example
![transactions.csv](images/schema/output/tx.png)


## Alert (alerts.csv)
  - `ALERT_ID` Alert ID (int)
  - `ALERT_TYPE` Alert type (string)
  - `IS_FRAUD` Whether this alert is fraud (boolean)
  - `TX_ID` Transaction ID (int)
  - `SENDER_ACCOUNT_ID` Sender account ID (int)
  - `RECEIVER_ACCOUNT_ID` Receiver account ID (int)
  - `TX_TYPE` Transaction type (string)
  - `TX_AMOUNT` Transaction amount (float)
  - `TIMESTAMP` Date when the transaction is done (int)

### Example
![alert_accounts.csv](images/schema/output/alert_acct.png)
![alert_transactions.csv](images/schema/output/alert_tx.png)

