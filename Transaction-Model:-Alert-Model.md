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

## 1. Fan-out (single sender and multiple receiver accounts)
  A suspicious subject account (the main account of the fraud transactions) sends (large or rounded amount of) money to other multiple accounts.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/alert/fanout.png" width="320px" alt="Fan-out">


## 2. Fan-in (multiple sender and single receiver accounts)
  Suspicious accounts send a large or rounded amount of money to the subject account.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/alert/fanin.png" width="320px" alt="Fan-in">

## 3. Cycle

 The group accounts send the same (or near) amount of money in sequence. Cycle fraud transactions start with the subject account.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/alert/cycle.png" width="320px" alt="Cycle">


## 4. Bipartite (Not yet supported)
 Multiple accounts send money to other multiple accounts. The sender accounts usually have unobvious relationships.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/alert/bipartite.png" width="320px" alt="Bipartite">


## 5. Stacked Bipartite (Not yet supported)
 Sequential bipartite patterns.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/alert/stacked.png" width="320px" alt="Stacked bipartite">

