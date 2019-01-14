
Fraud Transaction Model


## 1. Fan-out (single sender and multiple receivers)
  A suspicious subject account (the main account of the fraud transactions) sends (large or rounded amount of) money to other multiple accounts.

Parameters: 
- simulation step range (start - end)
- transaction scheduling model
  - simultaneous
  - sequential with the fixed interval
  - random

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856060819_image.png" width="320px">


## 2. Fan-in (multiple senders and single receiver)
  Suspicious accounts send a large or rounded amount of money to the subject account.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856097620_image.png" width="320px">


## 3. Cycle

 The group accounts send the same (or near) amount of money in sequence. Cycle fraud transactions starts with the subject account.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856154751_image.png" width="320px">




## 4 Bipartite
 Multiple accounts send money to other multiple accounts. The sender accounts may have unobvious relationships.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856187156_image.png" width="320px">


## 5. Stacked Bipartite
 Sequential bipartite patterns.

<img src="https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856218795_image.png" width="320px">

