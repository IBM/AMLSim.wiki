
# Definitions of "Alert" and "SAR" in AMLSim
In AMLSim, an alert is a group of transactions and accounts. Transactions of AML typologies form a characteristic graph.
An alert with reported fraudulent transactions and accounts is called **"SAR"** (Suspicious Activity Report).
Some alerts are SARs and others are not (called **"false alert"**).

All accounts involved in the SAR transactions are flagged SAR regardless of each of them is main account or not.
Accounts involved in no alert transactions or only false alert transactions are flagged non-SAR.

<img src="https://github.com/IBM/AMLSim/wiki/images/overview/sar_accounts.png" width="320px" alt="SAR-Accounts">

# Alert Parameter File
Alerts (or SARs) are defined at an alert parameter file (alertPatterns.csv) like this:

The first row must be the header (column names). Here is the column name list.
- `count`: Number of alerts to be generated.
- `type`: Typology of the transactions. Currently, it accepts `fan_in`, `fan_out` or `cycle`.
- `schedule_id`: Transaction scheduling model ID. It accepts 0(ordered and fixed interval), 1(ordered and random interval), or 2(unordered and random interval).
- `accounts`: Number of accounts involved.
- `individual_amount`: The minimum amount of each transaction.
- `aggregated_amount`: The minimum total amount of all transactions.
- `transaction_count`: The minimum number of total transactions.
- `amount_difference` (currently unused): The allowance of the margin of the error for all transaction amounts.
- `period`: The maximum range of simulation steps.
- `amount_rounded` (currently unused): The proportion of rounded transaction amounts.
- `orig_country` (currently unused): Whether the origins (senders) of transactions are in suspicious countries
- `bene_country` (currently unused): Whether the destinations (receivers) of transactions are in suspicious countries
- `orig_business` (currently unused): Whether the origins of transactions are engaged in a suspicious business
- `bene_business` (currently unused): Whether the destinations of transactions are engaged in a suspicious business
- `bank_id`: ID of the bank which involved accounts belong to (if absent, it allows bank-to-bank transactions)
- `is_sar`: Whether this alert is an actual SAR or not (false alert)

Here is an example of the alert parameter CSV file.
```
count,type,schedule_id,accounts,individual_amount,aggregated_amount,transaction_count,amount_difference,period,amount_rounded,orig_country,bene_country,orig_business,bene_business,bank_id,is_sar
20,fan_in,2,5,10,100,5,20,50,0.5,True,True,True,True,bank_a,False
20,cycle,2,3,10,100,5,20,50,0.5,True,True,True,True,,True
```
The second row describes 20 false alerts (fan-in) with following features.
- Five accounts are involved in each alert transaction set (four senders and one subject receiver).
- The number of transactions (`transaction_count`) is five.
- Each transaction amount (`individual_amount`) and the total transaction amount (`aggregated_amount`) are at least 10 and 100 respectively.
- All transactions in each alert finish in 30 days (`period`) and the scheduling policy (`schedule_id`) is random (2)
- All transactions in these typologies are conducted within the bank named "bank_a".
- All alerts are **false alert** (`is_sar` = False) and each subject account is not flagged as the SAR account in the alert.
- Properties `amount_difference` and `amount_rounded` are not yet supported and have no effect. 

The third row describes 20 SAR transactions forming triangles (cycles with three account vertices).
- Each alert transaction set has three accounts.
- Some transaction edges may connect accounts with different bank ID (`bank_id` is empty).
- All alerts are **SARs** (`is_sar` = True) and all involved accounts are also flagged as SAR.

The total number of SAR accounts is equal to the sum of populations of all SAR alerts.
In this example, the total number of SAR accounts is 60 (20 SAR alerts x 3 accounts per alert).
