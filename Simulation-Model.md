
# A. Normal Agent (Account) Behavior Model

## A1. Single transaction

- An account sends a large amount of money to another account.
  - Example: Purchase of a house, car or other expensive merchandises.
  - The originator or beneficiary can be a company or an institution.

## A2. Fine-grained model

- An account frequently sends money to another account with close relationships.
  - Example: FamilyCo-worker
  - The amount and date are defined randomly.

## A3. Fan-out

- A trusted account sends money to other accounts.
  - Example: Company --> Employees (salary)

## A4. Fan-in

- A trusted account receives money from other accounts.
  - Example 1: Citizen --> Government (taxes or public utility charges)
  - Example 2: Supporter --> Organization (donations)

## A5. Mutual

- Near to cycle, but each transaction does not fit the AML rules.
  - Transaction dates may have a great difference.
  - Loan or debt.

## A6. Forward

- When a (trusted) account receives money, it sends other accounts immediately.


## A7. Periodical

- Send (almost) the same amount of money to the same account periodically.
  - ex. Allowance or salary
  - The originator and beneficiary should have close relationships.




----------
# B. Fraud Transaction Model
![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856060819_image.png)


## B1. Fan-out (single sender and multiple receivers)
  A suspicious subject account (the main account of the fraud transactions) sends (large or rounded amount of) money to other multiple accounts.

Parameters: 

- simulation step range (start - end)
- transaction scheduling model
  - simultaneous
  - sequential with the fixed interval
  - random



![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856097620_image.png)


## B2. Fan-in (multiple senders and single receiver)
  Suspicious accounts send a large or rounded amount of money to the subject account.


## B3. Cycle

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856154751_image.png)


 The group accounts send same (or near) amount of money in sequence. Cycle fraud transactions starts with the subject account.



## B.4 n:m (to be implemented)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856187156_image.png)


 Multiple accounts send money to other multiple accounts. The sender accounts may have unobvious relationships.


## B5. Stacked n:m (to be implemented)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856218795_image.png)

 Sequential n:m patterns.





