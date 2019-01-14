
# Definitions of "Alert" and "Fraud"
An "Alert" is a group of transactions and accounts. Transactions of an alert form a characteristic graph.
An alert with fraudulent transactions and accounts is called "Fraud". Some alerts are frauds and others are not (called "false alert").


# Parameter File: `alertPatterns.csv`
Alerts (or frauds) can be defined by editing alert parameter file (alertPatterns.csv) like this:
```
count,type,schedule_id,accounts,individual_amount,aggregated_amount,transaction_count,amount_difference,period,amount_rounded,orig_country,bene_country,orig_business,bene_business,is_fraud
20,fan-in,2,5,10,100,5,20,150,0.5,True,True,True,True,False
20,cycle,2,5,10,100,5,20,150,0.5,True,True,True,True,True
```

The first row is the header.

The second line describes 20 false alerts with the fan-in shape.

The third line describes 20 frauds forming cycles.



