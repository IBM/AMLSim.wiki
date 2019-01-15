# Input (Parameter) Files

## Account List (accounts.csv)

## Degree Distribution List (degree.csv)

## Alert Pattern List (alertPatterns.csv)

## Transaction Type List (transactionType.csv)

# Intermediate Files
Output files of the transaction graph generator. Some of them are used for the transaction simulator or other applications. See CSV files under `outputs` directory.
- accounts.csv
    - Accounts and their properties list (vertex list of transaction graph)
- transactions.csv
    - Transaction list (edge list of transaction graph)
- fraudgroup.csv
    - The account sets performing suspicious transactions

## accounts.csv
Vertex (account) list of the generated transaction network
- `id` Account ID
- `init_balance` Initial account balance
- `start` Date when the account opened
- `end` Date when the account closed
- `country` Country of the account
- `business` Business type of the account
- `suspicious` Whether the account is suspicious
- `fraud_id` Involving fraud transaction set ID

## transactions.csv
Edge (transaction) list of the generated transaction network
- `id` Transaction ID
- `src` Sender account ID
- `dst` Receiver account ID
- `amount` Transaction amount
- `date` Transaction date

## alerts.csv
Alert (suspicious) account and customer list
- `acctID` Account ID
- `custID` Customer name
- `category` Category code
- `escalated` Whether it is escalated to "suspicious case" (YES/NO)



# Output Files

## Transactions (tx.csv) and Cash transactions (cash_tx.csv)
  - Transaction ID
  - Sender ID
  - Receiver ID
  - Transaction type
  - Number of aggregated transactions (should be 1)
  - Transaction amount
  - Start simulation timestamp
  - End simulation timestamp

## Alerts (alerts.csv)
  - Alert ID
  - Transaction ID
  - Sender account ID
  - Sender customer ID
  - Transaction date (YYYYMMDD)
  - Alert type
  - Account organization type
  - Fraud or not

## Accounts (accounts.csv)
  - Account ID
  - Customer ID
  - Initial balance
  - Start timestamp
  - End timestamp
  - Country code
  - Business type
  - Suspicious flag
  - Fraud flag
  - modelID



