
Here is a description for Normal Agent (Account) Behavior Model.  Suspicious behavior model is described here. 

## 1. Single Transaction
- An account sends a transaction to another account in his/her neighborhood that is currently selected in a random way. 
  - Example: Purchase of living goods, regular rent payments, other expensive expenses such as cars
  - The originator or beneficiary can be an individual (typed "I") or a business account (typed "B"). 
- The account initially has a certain amount of money in its account called "INIT_BALANCE" (e.g.$1000) - which is determined by the initial stage of the simulator. Initial amounts are determined in a random way between specified amounts in the parameter file located at a file named "prop.ini" under the top directory of AMLSim. 

<img src="https://user-images.githubusercontent.com/7017528/51157051-86277b80-18c1-11e9-930a-e2f763f446f9.png" width="320px">

**TODO:** We need to answer the following questions and update this model 
- In the case of individual persons, people buy living goods every day with a debit card or credit card, send a living cost to their family with WIRE transaction on a monthly basis. There should be recurring behaviors. 
- In the case of business accounts, the amount should be larger than individual accounts. In the case of car dealers, they buy used cars and re-sell them. In that case, their transaction amount is larger and might be fluctuated based on their business situations. 
- In summary, each transaction amount and transaction frequency vary depending on whether it is individual or business.


## 2. Fan-out
- A trusted account sends transactions to other accounts in his/her neighborhoods. The order of the beneficiary accounts is currently determined in a random way.
  - Example: Company --> Employees (salary)
  - The originator or beneficiary can be an individual (typed "I") or a business account (typed "B").
  - The amount of each transaction is same (current balance of the originator divided by the number of neighbors).

<img src="https://user-images.githubusercontent.com/7017528/51157052-86277b80-18c1-11e9-8734-cc06ec9f6883.png" width="320px">


## 3. Fan-in
- A trusted account receives money from other accounts. The order of the originator accounts is currently determined in a random way.
  - Example 1: Citizen --> Government (taxes or public utility charges)
  - Example 2: Supporter --> Organization (donations)

<img src="https://user-images.githubusercontent.com/7017528/51157053-86277b80-18c1-11e9-9b60-e2fb7c1e0860.png" width="320px">


## 4. Mutual
- Two accounts send transactions to each other. It is near to a cycle transaction (one of alert transaction types), but each transaction does not fit the AML rules.
  - Transaction dates may have a significant difference (e.g. one month).
  - Example: Loan or debt.

<img src="https://user-images.githubusercontent.com/7017528/51157054-86c01200-18c1-11e9-920e-c3df99ea2e13.png" width="320px">


## 5. Forward
- When a (trusted) account receives money, it sends the same amount of money to another account immediately.

<img src="https://user-images.githubusercontent.com/7017528/51157055-86c01200-18c1-11e9-943f-f7885c5f4085.png" width="320px">



## 6. Periodical
- Send (almost) the same amount of money to the same account periodically (e.g. one month).
  - Ex. Allowance or salary
  - The originator and beneficiary should have close relationships.

<img src="https://user-images.githubusercontent.com/7017528/51157056-86c01200-18c1-11e9-8d78-1f06df968f06.png" width="320px">




