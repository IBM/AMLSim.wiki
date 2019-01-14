This page describes alert (fraud) transaction models. See [this page](https://github.com/IBM/AMLSim/wiki/Alerts-and-Frauds) for the definition of "alert" and "fraud".

## Implementation
The Java implementation of fraud transaction models is in the `src/amlsim/model/fraud/` directory (amlsim.model.fraud package).
- `FraudTransactionModel.java`: The base class of fraud transaction models
- `FanInTransactionModel.java`: fan-in
- `FanOutTransactionModel.java`: fan-out
- `CycleTransactionModel.java`: cycle
- `BipartiteTransactionModel.java`: bipartite
- `StackTransactionModel.java`: stacked bipartite
- `RandomTransactionModel.java`: random transactions

All alert model classes must have these following methods:
- `getType`: Return transaction type description
- `setSchedule`: Set transaction schedules from a schedule model ID
- `sendTransactions`: Create and send transactions within members of the alert.


## Parameters
- simulation step range (start - end)
- transaction scheduling model
  - simultaneous
  - sequential with the fixed interval
  - random

## 1. Fan-out (single sender and multiple receivers)
  A suspicious subject account (the main account of the fraud transactions) sends (large or rounded amount of) money to other multiple accounts.


<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856060819_image.png" width="320px">


## 2. Fan-in (multiple senders and single receiver)
  Suspicious accounts send a large or rounded amount of money to the subject account.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856097620_image.png" width="320px">


## 3. Cycle

 The group accounts send the same (or near) amount of money in sequence. Cycle fraud transactions start with the subject account.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856154751_image.png" width="320px">


## 4. Bipartite
 Multiple accounts send money to other multiple accounts. The sender accounts may have unobvious relationships.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856187156_image.png" width="320px">


## 5. Stacked Bipartite
 Sequential bipartite patterns.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856218795_image.png" width="320px">

