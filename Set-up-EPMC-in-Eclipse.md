This tutorial has been tested on the following distributions:
- Ubuntu 16.04 LTS, 64-bits
## Prerequisites

- Java Development Kit (JDK 8.0)
- Eclipse Oxegen
- Javacc plugin in Eclipse

## Configure ePMC in Eclipse
1. Import ePMC -> General -> Existing Projects to Workspace
2. Uncheck epmc (path/to/ePMC/main)
Then select epmc project:
3. Run configurations -> Arguments -> working directory -> workspace -> choose
 "epmc/main/target/classes"
4. Run configurations -> classpath -> user entries -> add jars -> choose all jar files
 in "epmc/lib"

5. Run configurations -> classpath > user entries > advanced options > add folders >
choose "epmc/main/target/classes"

## Run ePMC in Eclipse