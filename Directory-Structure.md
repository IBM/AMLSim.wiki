File and Directory Structure

# Top Directory
- `bin/` Java class directory (You need to create this directory at first)
- `jars/` Directory for external jar files
- `outputs/` Directory for output CSV and image files
- `paramFiles/` Directory for parameter files for the transaction graph generator
- `sample/` Sample data
- `scripts/` Python and shell script files
- `src/` Java source directory
- `amlsim.properties` Java properties file for AMLSim
- `amount.properties`
- `convert.ini` Python properties file to convert generated files from AMLSim
- `janusgraph.properties` Java properties file to load a generated transaction file to JanusGraph
- `prop.ini` Python properties file for the transaction graph generator

---

## Java packages and classes
- `amlsim/` Java package for AMLSim
  - `model/` Transaction models (normal, cash and alert transactions)
     - `cash/` Cash transaction models
       - `CashModel.java` Base class of cash transaction models
       - `CashInModel.java` Cash-in (deposit) model
       - `CashOutModel.java` Cash-out (withdrawal) model
     - `fraud/` Alert (fraud) transaction models
       - `BipartiteTransactionModel.java` 
     - `normal/` Normal transaction models
  - `obsolete/` Place for obsolete (deprecated) classes  
  - `stat/` Java classes to compute statistical features of the transaction graph
    - `Diameter.java` Compute diameter and average distance of the transaction graph
  - `Account.java` Account (agent) class
  - `Alert.java` Alert (fraud) class
  - `AMLSim.java` AMLSim main class
  - `Branch.java` Branch of bank class
  - `FraudAccount.java` Fraud account class
  - `TransactionRepository.java` Transaction repository
