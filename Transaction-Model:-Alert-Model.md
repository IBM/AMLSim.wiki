This page describes AML typologies (alert and SAR models).
See [this page](https://github.com/IBM/AMLSim/wiki/Alerts-and-SARs) for the definition of "alert" and "SAR".

## Implementation
The Java implementation of all AML typologies (suspicious transaction models) is in the `src/amlsim/model/aml/` directory (`amlsim.model.aml` package).
- `AMLTypology.java`: The base class of SAR transaction typologies
- `FanOutTypology.java`: fan-out
- `FanInTypology.java`: fan-in
- `CycleTypology.java`: cycle
- `BipartiteTypology.java`: bipartite
- `StackTypology.java`: stacked bipartite
- `RandomTypology.java`: random transactions
- `ScatterGatherTypology.java`: scatter-gather (fan-out -> fan-in)
- `GatherScatterTypology.java`: gather-scatter (fan-in -> fan-out)

All subclasses must have these following methods:
- `getType`: Return transaction type description
- `setSchedule`: Set transaction schedules from the scheduling model ID
- `sendTransactions`: Create and send transactions within members of the alert.


## Parameters
- simulation step range (start - end)
- transaction scheduling model
  - simultaneous
  - sequential with the fixed interval
  - random

## 1. Fan-out (single sender and multiple receiver accounts)
 Implementation: `FanOutTypology.java`
  
 A suspicious account (the main account of the SAR transactions) sends (large or rounded amount of) money to other multiple accounts.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/fanout.png" width="320px" alt="Fan-out">


## 2. Fan-in (multiple sender and single receiver accounts)
 Implementation: `FanInTypology.java`

 Suspicious accounts send a large or rounded amount of money to the main account.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/fanin.png" width="320px" alt="Fan-in">

## 3. Cycle
 Implementation: `CycleTypology.java`

 The group accounts send the same (or near) amount of money in sequence. Cycle transactions start with the specified main account.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/cycle.png" width="320px" alt="Cycle">


## 4. Bipartite (currently under construction)
 Implementation: `BipartiteTypology.java`
  
 Multiple accounts send money to other multiple accounts. The sender accounts usually have unobvious relationships.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/bipartite.png" width="320px" alt="Bipartite">


## 5. Stacked Bipartite (currently under construction)
 Implementation: `StackTypology.java`
  
 Sequential bipartite patterns.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/stacked.png" width="320px" alt="Stacked bipartite">

## 6. Random (currently under construction)
 Implementation: `RandomTypology.java`
 
 Each account sends money to one of the neighboring members randomly.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/random.png" width="320px" alt="Random">

## 7. Scatter-Gather (currently under construction)
 Implementation: `ScatterGatherTypology.java`

 The main account distributes money to several members, and then these accounts send most of the received money to single account.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/scatter_gather.png" width="320px" alt="Scatter-Gather">

## 8. Gather-Scatter (currently under construction)
 Implementation: `GatherScatterTypology.java`

 Some of member accounts send money to the main account, and then the main account distributes most of the total received money to other members.

<img src="https://github.com/IBM/AMLSim/wiki/images/model/aml/gather_scatter.png" width="320px" alt="Gather-Scatter">

