Transaction simulator is a Java application to simulate banking transactions based on the generated transaction network and account information, and output transaction log data.


# Requirements

Put all jar files of the following libraries to `jars` directory.
- [MASON](https://cs.gmu.edu/~eclab/projects/mason/) version 18
- [Commons-Math](http://commons.apache.org/proper/commons-math/download_math.cgi) 3.6.1
- [PaySim](https://github.com/EdgarLopezPhD/PaySim) Please generate `paysim.jar` with the following commands
```
git clone https://github.com/EdgarLopezPhD/PaySim.git
cd PaySim
git checkout 62a29b77c28bd03e717a67c8ab975c671ba0080d
mkdir bin jars
cp /path/to/commons-math-3-3.6.1*.jar /path/to/mason.18.jar jars/
javac -d bin -cp "jars/*" src/paysim/*.java
cd bin
jar cf paysim.jar paysim
```

Then, run the following command to compile.
```bash
sh scripts/build_AMLSim.sh
```


# How to run
```bash
sh scripts/run_AMLSim.sh [SimulationName] [Steps]
```
- SimulationName: Simulation name
- Steps: Number of steps per simulation

Example:
```bash
sh scripts/run_AMLSim.sh sample 150
```
After running this script, the transaction log file can be found at `outputs/sample/sample_log.csv`.



