An "alert" is issued by the rules of transaction monitoring system (TMS) such as Prime, Mantas, and Actimize. However, only 5% of alerts are actually "fraud" (SAR), and the rest of alerts are "false alert." AMLSim generates alerts with labels for supervised learning, and users can use the generated data to evaluate their machine learning models to detect SAR alerts.

# Definitions of "Alert" and "Fraud" in AMLSim
In AMLSim, an alert is a group of transactions and accounts. Transactions of an alert form a characteristic graph.
An alert with fraudulent transactions and accounts is called "fraud". Some alerts are frauds and others are not (called "false alert").


# Alert Parameter File
Alerts (or frauds) can be defined by editing alert parameter file (alertPatterns.csv) like this:
```
count,type,schedule_id,accounts,individual_amount,aggregated_amount,transaction_count,amount_difference,period,amount_rounded,orig_country,bene_country,orig_business,bene_business,is_fraud
20,fan-in,2,5,10,100,5,20,50,0.5,True,True,True,True,False
20,cycle,2,3,10,100,5,20,50,0.5,True,True,True,True,True
```

The first row is the header (column names). Here is the column name list.
- `count`: Number of alerts to be generated.
- `type`: Transaction type. Currently, it accepts `fan-in`, `fan-out` or `cycle`.
- `schedule_id`: Transaction scheduling model ID. It accepts 0(ordered and fixed interval), 1(ordered and random interval), or 2(unordered).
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
- `is_fraud`: Whether this alert is a fraud or not (false alert)

The second line describes 20 false alerts (fan-in).

The third line describes 20 fraud transactions forming triangles.



