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

## External jar files in `jars` directory
Please download external jar files from the following sites.

- [MASON](https://cs.gmu.edu/~eclab/projects/mason/)
  - Download "mason18.zip" from the homepage and extract it.
- [PaySim](https://github.com/EdgarLopezPhD/PaySim)
  - Compile Java source files and generate a jar file.
- [Commons-Math](http://commons.apache.org/proper/commons-math/download_math.cgi) 3.6.1
  - Download "commons-math3-3.6.1-bin.tar.gz" and extract the following jar files.
    - commons-math3-3.6.1.jar
    - commons-math3-3.6.1-tests.jar
    - commons-math3-3.6.1-tools.jar
- dsiutils-2.4.2.jar
- fastutil-8.1.0.jar
- jsap-2.1.jar
- mysql-connector-java-5.1.46-bin.jar
- slf4j-api-1.7.25.jar
- sux4j-4.2.0.jar
- webgraph-3.6.1.jar

## Java packages and source files in `src` directory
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
